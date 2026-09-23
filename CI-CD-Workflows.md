# CI/CD Workflows

Four GitHub Actions workflows under [`.github/workflows/`](https://github.com/Slafurry-Studios/Sourdough-Starter/tree/main/.github/workflows). Full secrets/vars reference: [`GITHUB_WORKFLOWS.md`](https://github.com/Slafurry-Studios/Sourdough-Starter/blob/main/GITHUB_WORKFLOWS.md).

| Workflow | File | Trigger | Purpose |
|---|---|---|---|
| Unity Compile | `unity-compile.yml` | **PRs** touching `Assets/`, `Packages/`, `ProjectSettings/` | Batchmode compile gate — fail on `error CS` |
| Track Drive Changes | `track.yml` | Cron `0 23 * * *` (07:00 WITA) + manual | Diff Drive folders → Discord + persist `state/` on `main` |
| Retrieve New Drive Files | `retrieve.yml` | Manual only | Download Drive files → `.meta` import → state on `main` + asset PR |
| Build and Deploy to itch.io | `unity-itchio-deploy.yml` | Manual only | Build platforms → butler → optional GitHub Release → Discord |

## Config convention (important)

- **All config lives in a workflow-level `env:` block** — `vars.*` for non-credentials, `secrets.*` for credentials.
- Run steps only reference `"$NAME"` — **no inline `${{ secrets.* }}`**, no hardcoded values.
- Bot commits use **`[skip ci]`** so they don't retrigger workflows.

### Secrets (credentials only)

| Secret | Workflows |
|---|---|
| `GOOGLE_SERVICE_ACCOUNT_JSON_B64` | track, retrieve |
| `GEMINI_API_KEY` | track, retrieve, deploy |
| `DISCORD_WEBHOOK_URL` | track, retrieve |
| `DISCORD_WEBHOOK_URL_DEPLOY` | deploy |
| `UNITY_EMAIL` / `UNITY_PASSWORD` | compile, retrieve, deploy |
| `BUTLER_API_KEY` | deploy |
| `PR_PAT` | retrieve only (optional; falls back to `GITHUB_TOKEN`) |

### Variables (non-credential)

`DRIVE_SPRITE_FOLDER_ID`, `DRIVE_AUDIO_FOLDER_ID`, `GEMINI_MODEL`, `GEMINI_PERSONA`, `GEMINI_LANGUAGE`, `BOT_GIT_USERNAME`, `BOT_GIT_EMAIL`, `ITCH_USER`, `ITCH_GAME`, `ITCH_CHANNEL_*`, `GAME_DISPLAY_NAME`, `UNITY_PROJECT_PATH`.

---

## unity-compile (PR gate)

- Path-filtered to code/project files — docs-only PRs skip it.
- Same checks as `scripts/check-compile.sh`: `error CS` in log, non-zero Unity exit, or missing `Exiting batchmode successfully` → fail.
- **Require this check in branch protection** (Settings → Branches) so broken C# cannot merge.

## track

1. Checkout `main` → Python 3.11 → `pip install -r requirements.txt`
2. Restore `state/` from `origin/main` (bots re-sync from main every run)
3. Run `track.py` for **sprite** then **audio** manifests
4. Commit any state diff to **`main`**: `chore(assets): update drive state [skip ci]`
5. On failure → `notify-failure` job posts Gemini-written red embed to Discord

State **must** persist on `main` or deletes re-notify every day.

## retrieve

Manual; heavier pipeline:

1. Checkout + pip install
2. **Wipe & restore** `state/`, `02_Art/Sprite`, `03_Audio` from `origin/main`
3. Run `retrieve.py` (sprite → `Assets/_Game/02_Art/Sprite`, audio → `Assets/_Game/03_Audio`)
4. Unity setup + Personal license activation
5. **Batchmode import** → generates `.meta` (stable GUID + import settings) for new files
6. Commit **state → `main`** immediately (`[skip ci]`) — bookkeeping before assets
7. Force-recreate **`chore/asset`** from `origin/main`, commit downloaded assets `[skip ci]`
8. Open/update PR `chore/asset` → `main` (title `chore(assets): retrieve new drive files`)
9. Failure → Discord embed via `DISCORD_WEBHOOK_URL`

Review + merge the asset PR to accept files. Never push to `chore/asset` yourself.

## unity-itchio-deploy

Run manually from the Actions tab.

### Inputs

| Input | Values | Notes |
|---|---|---|
| `platforms` | `All` / `Windows` / `macOS` / `WebGL` | |
| `release_type` | `release` / `beta` / `alpha` | suffix appended to tag |
| `release_tag` | e.g. `1.2.3` or empty | **You type `X.X.X` only** — workflow builds `v1.2.3-release` style tags. Empty → unversioned build, **no GitHub Release**. |

### Flow

1. Log last published version (`gh api releases/latest`) for context + Discord
2. Build via `Assets/Editor/BuildScript.cs` (`-executeMethod BuildScript.Build`, `-buildTarget …`) into `build/`
3. Upload to itch.io channels with **butler** (`ITCH_CHANNEL_WINDOWS/MAC/WEBGL`, defaults `windows`/`mac`/`html5`)
4. If `release_tag` set → GitHub Release with **Gemini-written** body from the commit changelog
5. Discord announce (`DISCORD_WEBHOOK_URL_DEPLOY`) — Gemini flavor from the same changelog
6. Failure → red Discord embed

**Changelog source:** `git log` since previous release tag, else `HEAD~1..HEAD`. No `generate_release_notes`.

### Speedups & requirements

- Unity editor install cached (`cache-installation: true`); Hub auto-update disabled.
- Artifacts retained **7 days** — itch.io is the long-term host.
- Needs: `BuildScript.Build` present, LFS files checked out, valid Personal license, game page exists with matching `https://<ITCH_USER>.itch.io/<ITCH_GAME>`.

---

## Running a workflow

1. Repo → **Actions** tab → pick workflow
2. **Run workflow** → branch (`main`) + inputs
3. Watch the log; failures also land in Discord

## Failure notifications

Each of track / retrieve / deploy has a `notify-failure` job (`if: failure()`) posting a Gemini-written embed to the matching webhook (`DISCORD_WEBHOOK_URL` or `DISCORD_WEBHOOK_URL_DEPLOY`). Fallback text is Indonesian if Gemini returns empty.

## Related

- [Drive Asset Tooling](Drive-Asset-Tooling)
- [Contributing](Contributing)
- [FAQ & Gotchas](FAQ-and-Gotchas)
