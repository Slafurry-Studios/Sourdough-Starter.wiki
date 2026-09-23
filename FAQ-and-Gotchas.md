# FAQ & Gotchas

Sharp edges discovered while surveying the codebase against the docs (Sep 2026). **Executable wins over docs** — treat mismatches as bugs to fix when you touch that area.

## Boot & systems

### Why does my Singleton NRE on `LoadingSystem.Instance`?
`Singleton.Awake` registers immediately. `LoadingSystem` must already be initialized — it sits on its own **`====== LOADING ======`** root in `Boot.unity` (script GUID `2ba4b0833086a19a0b6ff4653a00344a`). Don't remove it. Details: [Boot & Lifecycle](Boot-and-Lifecycle).

### I added a `GameSystem` — nothing runs.
Systems don't auto-exist. Add the component to a root in **`Boot.unity`** (e.g. `====== SYSTEM ======` or its own root). `VFXSystem` is the cautionary tale: it exists in code but is in **no scene** (not even `Boot.unity`), so **`VFX.Play` null-refs** until you place an instance.

### Can I subclass `Manager`?
Not until **`GameManager` exists**. The abstract `RegisterToGameManager`/`UnregisterFromGameManager` hooks reference it; no `GameManager` class is in the repo. Workaround used by `ObjectiveManager`: extend `Singleton<T>` instead (works today, skips the Manager contract).

### When do I use `Initialize` vs `PostInitialize` vs `Start`?
- `Initialize()` — own data only (may run before peers exist)
- `PostInitialize()` — cross-object wiring only
- `Start()` — avoid; guard with `_isReady` if unavoidable

### How does pause really work?
Key **stack**: `Pause.On("UI")` / `Pause.Off("UI")`. Any key held → paused. Not a bool you can freely set. See [Systems & Facades](Systems-and-Facades).

## Audio

### Where is `VolumeSliderUI` / `LoadingScreenUI`?
**They don't exist.** ARCHITECTURE references them as examples; you still need to write UI observers for `AudioSystem` / `LoadingSystem` events.

### Why doesn't my SFX play?
1. Effect lookup uses **`groupID`**, not index/name-of-asset
2. Check category pool exists in **Main SFX** data asset
3. Confirm clips are under `03_Audio/` with `.meta` committed
4. Mixer parameter names: `MasterVolume` / `MusicVolume` / `SFXVolume`

### Music doesn't change on scene load.
`MusicPlayer` listens to **`SceneLoader.OnSceneLoadCompleted`**, and the track must exist in `MusicData` (scene-name lookup → map fallback). Loads via raw `SceneManager` bypass it.

## Input

### Space doesn't advance dialog.
`DialogHUD` still calls legacy `Input.GetKeyDown` — with `activeInputHandler: 2` (Input System only) it **never fires**. Drive `NextDialog()` from UI/Input System instead. Don't copy that pattern.

### I edited `.inputactions` and bindings don't work.
Regenerate **`Main Input.cs`** in the Unity Editor before committing.

## Localization

### How do I add a language?
`LocalizationTable` entries are hard-coded `{ key, en, id }` — **English + Indonesian only**. New languages require schema + `LocalizationSystem` changes, not just table data.

Missing keys render as `[MISSING:key]`.

## Objectives / dialog

### `onCompleted` won't show in the Inspector.
`ObjectiveData.onCompleted` is `[HideInInspector]` — wire it from code.

### Why is my manager a Singleton, not a Manager?
`ObjectiveManager` intentionally extends `Singleton<>` so it compiles without `GameManager`. Naming vs base class mismatch is known.

## File / class mismatches (grep carefully)

| File | Actual type |
|---|---|
| `DIalogHUD.cs` | `DialogHUD` |
| `LocalizeText.cs` | `LocalizedText` |
| `PortalTrigger.cs` | `Portal` |
| `SquashObject.cs` | `SquashOnHit` |
| `Screenflash.cs` | `ScreenFlash` |
| `IPoolAble.cs` | `IPoolable` |
| `GameAssetCreatorAttributes.cs` | `GameAssetCreatorAttribute` |
| `Track.cs` | structs `SceneTrack`, `MusicTrack` (global ns) |

## Namespace surprises

- `InputHub` → `Slafurry.Systems.InputHub` (not `.Input`)
- `InteractionTrigger` → `Slafurry.Interaction`
- `IInteractable` → `Slafurry.Player`
- Most `Game/` triggers/objectives → **global namespace**
- `SFXEffect`, `MusicTrack`/`SceneTrack`, `VFXEntry`, `Objective` → global namespace

## Docs that lag the code

| Claim | Reality |
|---|---|
| `IGameFeelEffect.Play(GameFeelContext)` | **`PlayEffect()` / `StopEffect()` parameterless**; no `GameFeelContext`, no `GameFeelController`, no `GameFeel.ShakeCamera()` |
| `CameraShake` is `LocalSingleton` | plain `MonoBehaviour` (Cinemachine impulse) |
| `IPoolable` not implemented | **exists** (`Utils/Pool/`) — used by `GenericPool` + `VFXCleaner` |
| `IResettable` is live | interface exists, **zero implementations** |
| `VolumeSliderUI`, `LoadingScreenUI` exist | **not in repo** |
| `Manager` usable as-is | needs missing `GameManager` |

## Git / Unity

### Binary files show as modified with no changes.
Expected LFS working-tree noise, especially `_Vendor/` — **don't commit vendor churn**.

### YAML merge conflicts explode.
`.gitattributes` sets `merge=unityyamlmerge` but the **driver isn't configured in git config** until UnityYAMLMerge is set up.

### Hooks don't run on my clone.
`core.hooksPath` is local-only: `git config core.hooksPath .githooks`.

### Drive bot wiped my local audio changes.
`retrieve.yml` / `track.yml` re-sync `state/`, `02_Art/Sprite`, `03_Audio` from **`origin/main`** every run. Commit to `main` first (or merge your PR) before running bots.

### Why did Discord re-notify the same delete?
State didn't persist to `main`. `deleted_in_drive` lives in `state/*_manifest.json` — those commits go straight to main with `[skip ci]`.

### `chore/asset` branch looks wrong / my push vanished.
Recreated from `main` every retrieve run — never push it manually; put work on `feat/*` branches → PR.

### Gemini flavor language?
Asset-bot flavor text is **casual Indonesian** by design (`gemini_flavor.py` prompt), independent of `GEMINI_LANGUAGE` (deploy announcements only).

### Local vs CI Gemini model
- CI: `vars.GEMINI_MODEL` or workflow default `gemini-2.5-flash`
- Local without env: `gemini-3.1-flash-lite` (`gemini_flavor.DEFAULT_MODEL`)

## Quick verify commands

```bash
./scripts/check-compile.sh          # C# gate
python3 scripts/test_state.py       # Drive state regressions
SKIP_UNITY_COMPILE=1 git push       # emergency bypass (CI still runs)
```

## Still stuck?

Open an issue (expected vs actual, repro, Unity version, platform) — or email **slafurrystudios@gmail.com** for security matters.
