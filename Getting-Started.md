# Getting Started

## Prerequisites

| Requirement | Notes |
|---|---|
| **Unity 2022.3.62f3** | Exact version from `ProjectSettings/ProjectVersion.txt`. Match major.minor to avoid serialized asset churn. |
| **Git LFS** | Required — `.gitattributes` tracks binaries (images, audio, models, fonts). Run `git lfs install` **before** cloning. |
| **GitHub account** | For Actions-driven asset sync and deploys. |
| **Python 3.11+** | Only if running the Drive tooling locally. |

## Clone & setup

```bash
git lfs install
git clone https://github.com/Slafurry-Studios/Sourdough-Starter.git
cd Sourdough-Starter
git config core.hooksPath .githooks   # LFS hooks + pre-push Unity compile check
```

`core.hooksPath` is **not** committed — each clone must run that `git config` once, or the pre-push compile gate never runs.

Open the project in **Unity Hub**, let it import, then open:

```
Assets/_Game/04_Scenes/TemplateScene.unity
```

That is the **only** scene in Build Settings.

## Verify your machine

```bash
./scripts/check-compile.sh
# → check-compile: OK
```

- Override editor path: `UNITY_BIN=/path/to/Unity ./scripts/check-compile.sh`
- One-off bypass (push without compiling): `SKIP_UNITY_COMPILE=1 git push` — CI still checks PRs.

The script fails on any `error CS` in the batchmode log or a non-successful Unity exit.

## Repository map (non-Unity)

```
Assets/_Game/            # all game content
Assets/Editor/           # BuildScript (CI) + GameAssetCreator window
Assets/_Vendor/          # third-party — do not edit
.github/workflows/       # unity-compile, track, retrieve, unity-itchio-deploy
.githooks/               # pre-push (LFS + compile), post-* LFS wrappers
scripts/check-compile.sh # shared batchmode compile gate
scripts/test_state.py    # Drive state regression tests
retrieve.py, track.py    # Drive CLI entrypoints
core/                    # Drive/Discord/Gemini Python package
state/                   # sprite_manifest.json, audio_manifest.json
```

## First-day checklist

1. Enable hooks: `git config core.hooksPath .githooks`
2. Open `TemplateScene` and press Play — systems boot via `LoadingSystem`.
3. Skim [Architecture](Architecture) before adding scripts.
4. Change C#? Run `./scripts/check-compile.sh` before pushing.
5. Touching Drive tooling (`core/state.py`, `track.py`, `retrieve.py`)? Run `python3 scripts/test_state.py`.

## Next

- [Project Layout](Project-Layout) — folder rules inside `Assets/_Game/`
- [Boot & Lifecycle](Boot-and-Lifecycle) — how systems wake up (easy to get wrong)
