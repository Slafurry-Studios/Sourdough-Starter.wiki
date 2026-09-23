# Drive Asset Tooling

Python pipeline that syncs Google Drive sprites/audio into the Unity project with durable state, Discord notifications, and optional Gemini flavor text.

```
Google Drive folders          Local CLI                 GitHub Actions
  sprites  ────────┐
                   ├─► track.py    → diff → Discord + state/ manifests
  audio    ────────┘       │
                           └─► retrieve.py → download → Unity .meta import → PR
```

## Components

| Path | Role |
|---|---|
| `track.py` | Change detector — **no downloads**; Discord + merge state |
| `retrieve.py` | Downloader — new/updated files into asset folders; Discord + merge state |
| `core/drive_client.py` | Read-only Drive v3 wrapper, recursive list, export map |
| `core/state.py` | Manifest load/save/diff/merge (retrieve fields preserved) |
| `core/discord_notifier.py` | Embed chunking within Discord limits |
| `core/gemini_flavor.py` | Optional one-line Indonesian flavor text (never blocks) |
| `state/sprite_manifest.json` | Per-sprite Drive id → metadata + retrieve status |
| `state/audio_manifest.json` | Same for audio |
| `scripts/test_state.py` | Regression tests for merge/delete semantics |

**Dependencies** (`requirements.txt`): `google-api-python-client`, `google-auth`, `requests` (pinned).

## Manifest schema

Keyed by **Drive file id**:

```json
{
  "id": "…",
  "name": "idle.png",
  "mimeType": "image/png",
  "modifiedTime": "2026-…",
  "relative_path": "player/idle.png",
  "webViewLink": "https://drive.google.com/…",
  "size": "12345",

  "status": "deleted_in_drive",

  "retrieve_status": "downloaded | skipped_name_conflict",
  "downloaded_as": "player/idle.png",
  "downloaded_modified_time": "2026-…"
}
```

| Field owner | Meaning |
|---|---|
| Drive metadata | refreshed on every track/retrieve merge |
| `status: deleted_in_drive` | set when file vanishes from Drive; **suppresses daily re-notify**; cleared if the file returns |
| `retrieve_*` | set by retrieve; **must survive track merges** (enforced by `_RETRIEVE_KEYS` + `scripts/test_state.py`) |

Both manifests are currently `{}` in the repo — first real run populates them.

## CLI usage

### `track.py` — detect only

```bash
python track.py \
  --drive-folder-id FOLDER_ID \
  --service-account-file sa.json \    # or --service-account-b64 BASE64
  --discord-webhook https://discord.com/api/webhooks/… \
  --state-file state/sprite_manifest.json \
  --project-name "myrepo (sprite)" \
  [--gemini-api-key …] [--gemini-model …] [--gemini-persona …]
```

Steps: list Drive recursively → diff vs manifest → Discord (no-op if unchanged) → **merge + save state** → print `New/Changed/Deleted`.

Deletion semantics: delete reported **once** (flagged `deleted_in_drive`); local files are **never** deleted by tooling.

### `retrieve.py` — download

```bash
python retrieve.py \
  --drive-folder-id FOLDER_ID \
  --service-account-b64 BASE64 \
  --state-file state/sprite_manifest.json \
  --download-dir Assets/_Game/02_Art/Sprite \
  --project-name "myrepo (sprite)" \
  --discord-webhook https://discord.com/api/webhooks/… \
  [--gemini-api-key …] [--gemini-model …] [--gemini-persona …]
```

Behavior:

1. Merge fresh Drive listing into manifest (preserves retrieve fields) — works even if track never ran.
2. **New file** → download unless a different local path already uses that name → else `skipped_name_conflict`.
3. **Already downloaded** → re-download only if Drive `modifiedTime` changed (same local path).
4. Save state → always send Discord (webhook **required**).
5. Print `Downloaded / Updated / Skipped`.

Google native Docs/Sheets/Slides are **exported** (PDF / XLSX / PPTX). Name conflicts: delete or rename the local blocker and re-run.

### Auth

Service account needs access to the Drive folders. CI passes base64 JSON (`GOOGLE_SERVICE_ACCOUNT_JSON_B64`); local runs usually pass `--service-account-file sa.json` (**never commit** that file).

## CI integration

Workflows: [CI/CD Workflows](CI-CD-Workflows). Summary:

| | `track.yml` | `retrieve.yml` |
|---|---|---|
| Trigger | daily 07:00 WITA + manual | manual only |
| State commit | **straight to `main`** `[skip ci]` | **straight to `main`** `[skip ci]` (before assets) |
| Assets | none | `chore/asset` branch → PR → `main` |
| Unity | no | batchmode import to generate `.meta` |
| Targets | both manifests | sprites → `02_Art/Sprite`, audio → `03_Audio` |

**Why state goes to main:** if manifests don't persist, the next run re-detects the same deletes and re-spams Discord forever.

**Drive bot re-sync:** retrieve `rm -rf`s `state/`, `02_Art/Sprite`, `03_Audio` then restores from `origin/main` — commit local mixer/state changes to `main` before relying on the bots.

**Never push to `chore/asset` manually** — recreated from `main` every retrieve run.

## Discord + Gemini

- Track embed (blue): New / Changed / Removed-from-Drive fields.
- Retrieve embed (green): Downloaded / Updated / Skipped.
- Gemini adds **one short casual Indonesian sentence** (≤18 words, ≤1 emoji) as flavor — failures/timeouts never block the notification.
- Only ~3 sample names go to the prompt; full lists stay in Discord fields.

Model resolution: workflows default `GEMINI_MODEL` to `gemini-2.5-flash` (repo variable); pure local runs without env fall back to `gemini-3.1-flash-lite` in `gemini_flavor.py`.

## Local verification

```bash
python3 scripts/test_state.py
# → state tests OK
```

Covers: delete notifies once; track merge preserves retrieve fields; returning file clears `deleted_in_drive`. Run after any change to `core/state.py`, `track.py`, or `retrieve.py`. Not wired into CI — manual gate.

## Related

- [CI/CD Workflows](CI-CD-Workflows)
- [Contributing](Contributing)
