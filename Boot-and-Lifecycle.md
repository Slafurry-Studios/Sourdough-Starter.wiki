# Boot & Lifecycle

How objects wake up, in what order, and the rules that keep it from breaking. This is the easiest area to get wrong — read before adding a new system.

## The short version

```
Awake (Unity, arbitrary order)
  └─ Singleton/Manager sealed Awake
       └─ LoadingSystem.Instance.Register(this)     ← LoadingSystem must exist first

LoadingSystem.Start (one frame)
  └─ sort by IInitializable.Priority (lower first)
  └─ Initialize() each   (internal only — no other-object refs)
  └─ PostInitialize() all (cross-object wiring is safe here)
  └─ fire OnLoadingComplete ("Ready!")

Late registrations (after boot snapshot)
  └─ queued → ProcessLateBatch() one frame later
```

## `LoadingSystem`

`GameSystem<LoadingSystem>` · `Slafurry.Systems`

- Collects every `IInitializable`, runs the boot sequence ordered by `Priority`.
- Pure logic — fires events only; **holds no Slider/Text references**. UI observers subscribe separately.
- Events: `OnProgressChanged(float)`, `OnStatusChanged(string)`, `OnLoadingComplete()`.
- **Per-object timeout** (`perObjectTimeoutSeconds`, default **10s**) so a stuck `Initialize()` can't freeze boot forever (`SafeInit` wraps the enumerator in try/catch).
- Its own `Initialize()` / `PostInitialize()` are no-ops.
- Internal comment still says "LoadingManager" — stale rename, harmless.

### ⚠ Boot placement rule

`LoadingSystem` must have `Instance` ready before any other Singleton's `Awake()` registers. In the **only** scene (`Boot.unity`) it sits on its own **`====== LOADING ======`** root GameObject (script GUID `2ba4b0833086a19a0b6ff4653a00344a`). Do not remove it — and if a singleton ever NREs on `LoadingSystem.Instance`, check that its `Awake` isn't running before `LoadingSystem` (bump `LoadingSystem` earlier in Script Execution Order if needed).

Scene layout (`Assets/_Game/04_Scenes/Boot.unity`):

```
====== CAMERA ======   ← Camera.prefab instance (Cinemachine)
====== SETUP ======    ← EventSystem, Directional Light
====== LOADING ======  ← LoadingSystem
====== AUDIO ======    ← AudioSystem (+ MusicPlayer, SFXPlayer children)
====== SYSTEM ======   ← SceneLoader, SaveSystem, InputHub, PauseSystem, LocalizationSystem
```

## Lifecycle rules (enforced by convention)

| Callback | Rule |
|---|---|
| `Awake()` | Own components + register only. **No other-object access.** |
| `Initialize()` | Internal setup / load own data. **No other-object access.** |
| `PostInitialize()` | Only safe place for cross-system wiring — runs after *everyone* finished `Initialize()`. |
| `Start()` | Avoid; Unity ignores custom boot order here. Guard with `_isReady` if unavoidable. |

### Why two phases?

`Initialize()` runs **per object, in priority order** — object B may not exist yet while A initializes. `PostInitialize()` runs **after the full Initialize pass**, so `AudioSystem` can safely grab `SceneLoader.Instance`, etc.

`GameSystem<T>` implements `IGameSystemLifecycle` (`Initialize` + `PostInitialize`) so `BootstrapLoader` can drive systems without knowing the generic type.

## Priority

- `IInitializable.Priority` — **lower runs first**. `Singleton` default is `0` (virtual).
- Order the boot snapshot by Priority before running Initialize.
- There is **no central `enum InitOrder` yet** — numbers are per-class virtuals; watch for collisions when adding systems.

## Late registrations

Any `Register()` after the initial boot snapshot is queued in `_pendingLate` and processed **one frame later** (`ProcessLateBatch()`). New scene objects that are Singletons still get initialized without a full re-boot.

## `BootstrapLoader` (optional)

`Systems/Scene/BootstrapLoader.cs` · `Slafurry.Systems.Bootstrap` · plain `MonoBehaviour`

Use it only if you add a dedicated boot scene:

| Field | Default / meaning |
|---|---|
| `targetSceneName` | **`"MainMenu"`** — ⚠ not in Build Settings out of the box |
| `systemsToWaitFor` | `MonoBehaviour[]` cast to `IGameSystemLifecycle` |
| `minimumDelay` | optional hold before scene load |

Flow: wait one frame → `Initialize()` + `PostInitialize()` each waited system → optional delay → `SceneSystem.Load(targetSceneName)`.

## Base-class lifecycle cheat sheet

| Base | `Awake` | Persistence |
|---|---|---|
| `Singleton<T>` | sealed → `OnSingletonAwake()` + register | depends on subclass |
| `GameSystem<T>` | `OnSingletonAwake()` → `DontDestroyOnLoad` | cross-scene |
| `LocalSingleton<T>` | empty `OnSingletonAwake()` override | scene-bound |
| `Manager` | sealed → register + `OnManagerAwake()` | session; `PostInitialize` registers with `GameManager` |

`OnDestroy`: Singletons null `Instance` if they own it; `Manager` unregisters from `GameManager` first.

## Scene load & boot interaction

- `SceneLoader.LoadSceneAsync` holds `allowSceneActivation` until progress ≈ **90%**, then activates — fires `OnSceneLoadStarted` / `OnSceneLoadProgress` / `OnSceneLoadCompleted`.
- `MusicPlayer` subscribes to **`SceneLoader.OnSceneLoadCompleted`** (not `SceneManager.sceneLoaded`) so tracks switch *after* the loading process finishes.
- `InputHub.PostInitialize` re-enables input on `OnSceneLoadCompleted`.
- `UITransition` fades on `OnSceneLoadStarted` / `OnSceneLoadCompleted`.

## Checklist for a new system

1. Extend `GameSystem<T>` (cross-scene) or `LocalSingleton<T>` (scene-bound).
2. Put it in `Systems/` (or `Game/` if scene-bound gameplay).
3. Internal work → `Initialize()`; other objects → `PostInitialize()`.
4. Pick a non-colliding `Priority` if boot order matters.
5. Add the component to the **`====== SYSTEM ======`** root (or its own root) in **`Boot.unity`** so it exists at boot.
6. Prefer a static facade over `.Instance` chains — see [Systems & Facades](Systems-and-Facades).
7. Run `./scripts/check-compile.sh`.

## Related

- [Systems & Facades](Systems-and-Facades)
- [Architecture](Architecture)
- [FAQ & Gotchas](FAQ-and-Gotchas)
