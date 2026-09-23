# Contributing

Short version of [`CONTRIBUTING.md`](https://github.com/Slafurry-Studios/Sourdough-Starter/blob/main/CONTRIBUTING.md) plus wiki context.

## Setup

```bash
git lfs install
git clone https://github.com/<you>/Sourdough-Starter.git
cd Sourdough-Starter
git config core.hooksPath .githooks
```

Open in Unity Hub (version in `ProjectSettings/ProjectVersion.txt`), let import finish.

```bash
git checkout -b feat/my-change
```

## Ground rules

- Target **`main`**.
- Read [Architecture](Architecture) before touching scripts — base classes, `Initialize` vs `PostInitialize`, System/Manager/Controller naming.
- **No `.asmdef`** — Editor-only code under an `Editor/` folder.
- Namespaces mirror folders; folder is **`Systems/`** plural.
- Commit **`.meta` with every asset** add/rename; never hand-edit GUIDs.
- Do **not** commit `_Vendor/` working-tree churn.
- Style: root `.editorconfig` (hints only — not a CI gate). C#: 4 spaces, Allman braces; YAML/JSON/MD/PY/SH: 2 spaces.
- One logical change per PR. Conventional-ish messages: `feat(ui): add pause menu`, `fix(audio): respect volume stack`.

## Before you push

```bash
./scripts/check-compile.sh
# optional
python3 scripts/test_state.py   # if you touched Drive tooling
```

### Local push gate

`.githooks/pre-push` runs:

1. `git lfs pre-push` (fails if `git-lfs` not on PATH)
2. `scripts/check-compile.sh` — blocks push on compile errors

Bypass once: `SKIP_UNITY_COMPILE=1 git push` (CI still checks the PR).

Enable hooks once per clone: `git config core.hooksPath .githooks`.

### Input actions

Edit `Assets/_Game/05_Settings/Input/Main Input.inputactions` → **regenerate `Main Input.cs` in Unity** before committing. Legacy `Input.GetKeyDown` in `DialogHUD` is dead code — don't add more.

## PR checklist

- [ ] Targets `main`
- [ ] What + why described; screenshots/video for visual changes
- [ ] `unity-compile` check passes (or local `check-compile.sh` if secrets unavailable)
- [ ] `.meta` files included for new/renamed assets
- [ ] No `_Vendor` churn, no secrets, no `Library/` noise
- [ ] Architecture rules followed ([Boot lifecycle](Boot-and-Lifecycle) especially)
- [ ] Drive tooling changes: `python3 scripts/test_state.py` passed

Docs-only PRs skip the compile workflow via path filters — still keep them accurate (executable wins over docs).

## Reporting issues

Expected vs actual, repro steps, Unity version, platform (Windows/macOS/Web).

Security vulnerabilities → **email [slafurrystudios@gmail.com](mailto:slafurrystudios@gmail.com)**, not a public issue ([SECURITY.md](https://github.com/Slafurry-Studios/Sourdough-Starter/blob/main/SECURITY.md); 72h ack).

## Questions

Email or open an issue.

## Related

- [CI/CD Workflows](CI-CD-Workflows)
- [FAQ & Gotchas](FAQ-and-Gotchas)
