# Workflow Reference

osmosis ships two GitHub Actions workflows.

## `.github/workflows/ci.yml` — PR gate

Runs on every PR and on `push: main`:

1. `pnpm install --frozen-lockfile`
2. `pnpm typecheck`
3. `pnpm lint`
4. `pnpm test`

If any step fails, the PR cannot merge (assuming branch protection requires CI). `pnpm check` runs the same trio locally — use it before pushing.

## `.github/workflows/daily-sync.yml` — operational pipeline

Five jobs, hourly cron at minute 17 (`17 * * * *`) + manual `workflow_dispatch`. The odd minute is deliberate: GitHub delays — and under load drops — schedule events queued at the top of the hour, so don't move it back to `:00`.

```
prepare ──► sync (matrix per subscription, fail-fast: false) ──► notify ──┐
keepalive ─────────────────────────────────────────────────────────────────┴──► alert
```

### `prepare`

- Scans `subscriptions/*.yml`
- Outputs `matrix` (JSON for `strategy.matrix`) and `count`

### `sync` — runs once per subscription, in parallel

For each subscription:

1. Checkout osmosis (this repo)
2. Checkout `xkcoding/second-brain` using `TARGET_REPO_PAT`
3. `pnpm tsx src/index.ts fetch --subscription <name> --output-dir ../second-brain`
   - Internally: dedup → fetch → quality gate → format → write file
   - Sets step outputs: `has_new_content`, `source_name`, `date`, `output_path`, `source_url`
4. If `has_new_content == 'true'`: `peter-evans/create-pull-request@v8` against second-brain
5. `fail-fast: false` so one bad source does not block the others

### `notify`

Runs after sync regardless of per-source results (`if: always() && needs.prepare.result == 'success'`):

1. `pnpm tsx src/index.ts summarize --target-repo <repo> --date <date> --output summary.md`
   - Lists today's auto-sync PRs in second-brain **that don't yet carry the `summary-sent` label**
   - Loads each PR's subscription yaml + prompt file
   - Fetches each PR's markdown file content, calls the LLM per source
   - Writes `summary.md` (human-readable, with a section per source) **and** `summary-sections.json` (structured: one record per source including `sourceName`, `displayTitle`, `summary`, `prUrl`, `prNumber`)
2. If `has_summary == 'true'`: `pnpm tsx src/index.ts notify ...` reads `summary-sections.json` and sends **one IM card per source** to that subscription's configured channels — never concatenating multiple sources into a single card
3. After at least one channel returns `'sent'` for a given source, the CLI tags **that source's** PR with the `summary-sent` label (creating it on the target repo if missing) — each source is marked independently based on its own card's delivery

For the full producer-side contract that downstream consumers (e.g. the Obsidian vault's Claude Code hooks) rely on, see [`pr-contract.md`](pr-contract.md).

### Idempotency

Cron fires hourly. The pipeline stays idempotent via two independent labels on the downstream PR:

| Label | Set by | Read by | Purpose |
|---|---|---|---|
| `source:<slug>` + `auto-sync` + date-in-title | `sync` job (peter-evans) | `dedup.ts::isAlreadySynced` | Don't create a second PR for the same source+date |
| `summary-sent` | `notify` job after at least one channel delivered | `pr-listing.ts::listSyncedPrs` | Don't re-summarize / re-notify a PR whose digest already went out |

To force a re-send (e.g., after adjusting the prompt):

```bash
gh pr edit <n> --repo <target> --remove-label summary-sent
gh workflow run daily-sync.yml
```

## Secrets / Variables

Set in **Repo Settings → Secrets and variables → Actions**.

| Name | Type | Used by | Scope |
|------|------|---------|-------|
| `TARGET_REPO_PAT` | Secret | `sync`, `notify` | PAT with `repo` scope on second-brain; also used by `gh` CLI for listing PRs |
| `MINIMAX_API_KEY` | Secret | `notify` | MiniMax platform API key used by `summarize` |
| `WECOM_WEBHOOK_URL` | Secret | `notify` | WeCom bot webhook |
| `FEISHU_WEBHOOK_URL` | Secret | `notify` | Feishu bot webhook |
| `SUMMARY_MODEL` | Variable (optional) | `notify` | overrides default `MiniMax-M2.7-highspeed` |
| `LLM_BASE_URL` | Variable (optional) | `notify` | overrides default `https://api.minimaxi.com/v1` for switching providers |

## Workflow Injection Hardening

Per [GitHub's guidance](https://github.blog/security/vulnerability-research/how-to-catch-github-actions-workflow-injections-before-attackers-do/):

- **Never** interpolate `${{ ... }}` directly inside `run:` commands when the value comes from anything that could be attacker-controlled. Move it to an `env:` block and reference via `"$VAR"`.
- For values that are repo-internal and trusted (e.g. `${{ matrix.name }}` derived from our own yaml files, `${{ steps.fetch.outputs.date }}` derived from our own CLI), still prefer the env-var pattern as a habit. The current `daily-sync.yml` follows this convention — keep it that way when adding steps.

### `keepalive`

This repo is public, so GitHub disables the `schedule` trigger after **60 days without repository activity** — silently, because `alert` can't run in a workflow that never starts (happened 2026-09-10 and 2026-12-08). `keepalive` runs on every scheduled run of `main`: if the newest commit on `main` is older than `IDLE_DAYS` (45), it pushes an empty `chore: keepalive — main idle for <n>d` commit with the job-scoped `GITHUB_TOKEN` (`contents: write`). Pushes made with `GITHUB_TOKEN` don't trigger other workflows, so CI doesn't run on them. If an overlapping run pushed first, the job passes as long as `main` is now fresh.

If the schedule does get disabled (`gh workflow list --all` → `disabled_inactivity`): `gh workflow enable daily-sync.yml && gh workflow run daily-sync.yml`, then backfill missed days (see `OSMOSIS_DATE` in `CLAUDE.md`).

## Failure / recovery alerts

The `alert` job runs after `prepare`/`sync`/`notify`/`keepalive` regardless of outcome and edge-triggers a feishu text message:

- **success → failure**: `❌ osmosis daily-sync 失败 (run <id>) ... <run url>`
- **failure → success**: `✅ osmosis daily-sync 已恢复 (run <id>) <run url>`
- **failure → failure** (8th hour of the same outage): silent — already alerted on the first transition
- **success → success**: silent

Decision is made by querying `gh run list --status completed --limit 1` for the prior run's conclusion. The `alert` job uses the default `GITHUB_TOKEN` (which has `actions:read` on this repo) and the same `FEISHU_WEBHOOK_URL` secret as the daily digest.

If `FEISHU_WEBHOOK_URL` is unset, the alert step exits 0 silently (mirrors the rest of the notifier behavior).

## Triggering Manually

```bash
gh workflow run daily-sync.yml
gh run watch
```

Use this for debugging — it skips the cron wait while exercising the full pipeline.

## Debugging a Failed Run

1. `gh run list --workflow daily-sync.yml --limit 5`
2. `gh run view <id> --log-failed`
3. Look for `[fetch] <slug> <date>:` log lines — every code path emits one
4. Quality failures include a 500-char content preview directly in the error
5. PR creation failures usually mean `TARGET_REPO_PAT` lacks scope

When fixing, use `pnpm check` locally first; CI will gate the fix PR.
