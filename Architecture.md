# Architecture

Folder rules, base classes, and the System / Manager / Controller naming contract. Prefer this over guessing from `.cs` files alone — but when docs and code disagree, **the code wins** ([FAQ & Gotchas](FAQ-and-Gotchas)).

## Base class map (`Core/Abstract/`)

Namespace: `Slafurry.Core.Abstract`. All are `MonoBehaviour`s.

```
Singleton<T>            shared logic — NEVER used directly
├── GameSystem<T>       persistent cross-scene (DontDestroyOnLoad)
└── LocalSingleton<T>   scene-bound .Instance (dies on scene change)

Manager                 NOT a singleton — registers with GameManager
```

| Class | Use for | Examples |
|---|---|---|
| `GameSystem<T>` | 1 instance, cross-scene service, doesn't care about gameplay state | `AudioSystem`, `SaveSystem`, `LoadingSystem`, `SceneLoader`, `PauseSystem`, `LocalizationSystem`, `InputHub`, `VFXSystem` |
| `LocalSingleton<T>` | convenient `.Instance` but must not persist | `ScreenFlash`, camera helpers |
| `Manager` | 1 per session, coordinates many other objects ("owns many") | `EnemyManager`, `UIManager` (none exist yet) |

> **`GameManager` does not exist.** `Manager` declares abstract `RegisterToGameManager()` / `UnregisterFromGameManager()` — any `Manager` subclass **will not compile** until you add a `GameManager` or drop those hooks. Current code sidesteps this: `ObjectiveManager` extends `Singleton<ObjectiveManager>` instead.

### `Singleton<T>` contract

- **Sealed `Awake()`**: duplicate → `Destroy(gameObject)`; else set `Instance`, call `OnSingletonAwake()`, then **`LoadingSystem.Instance.Register(this)`**.
- **`LoadingSystem` must already exist** on the first registered object's GameObject — see [Boot & Lifecycle](Boot-and-Lifecycle).
- Hooks: `protected abstract OnSingletonAwake()`; `virtual OnSingletonDestroyed()`.
- Implements `IInitializable` (`Priority`, `Initialize()`, `PostInitialize()`).

### `Manager` contract (when you add `GameManager`)

- Sealed `Awake()` → register with `LoadingSystem` + `OnManagerAwake()`.
- Sealed `PostInitialize()` → **`RegisterToGameManager()` first**, then `OnPostInitialize()` — guaranteed order.
- Sealed `OnDestroy()` → `UnregisterFromGameManager()` + `OnManagerDestroyed()`.

## Interfaces (`Core/Interface/`)

| Interface | Contract |
|---|---|
| `IInitializable` | `int Priority` (lower = earlier), `IEnumerator Initialize()`, `void PostInitialize()` |
| `IResettable` | `void ResetState()` — session/level restart only, **not** run through `LoadingSystem`. **Zero implementations today** — placeholder. |

## Naming: System vs Manager vs Controller

Quick test — *"how many instances, and what do they know?"*

| Question | Answer | Base | Folder |
|---|---|---|---|
| 1 instance, cross-scene, no gameplay state | System | `GameSystem<T>` | `Systems/` |
| 1 per session, coordinates many objects | Manager | `Manager` (needs `GameManager`) | `Manager/` |
| Many instances, one per entity | Controller | plain `MonoBehaviour` | `Game/` |

**Communication contract:** a `Manager` is the public front door. Pools/private lists stay `private`. Other programmers call the Manager's public methods (or `GameManager.Instance.X`) — never reach into someone else's internals.

## Child-object composition (per entity)

```
Enemy (root)
  ├── EnemyController.cs   ← thin hub, only link between children
  ├── Stats/               (abstract Stats → EnemyStats, BossStats)
  ├── Brain/               (abstract Brain)
  └── GameFeel/
        ├── GameFeel.cs / effects…
```

Rules:

- Children **never** call siblings directly or `GetComponentInParent` to reach one.
- All coordination goes through the root **Controller** — direct calls out, events back up.
- Missing child in the hub → guard + `Debug.LogWarning`, **never fail silently**.

## Lifecycle rules

| Callback | Allowed |
|---|---|
| `Awake()` | Cache own components + register only. No other objects. |
| `Initialize()` | Internal setup / data loading only. No other objects. |
| `PostInitialize()` | **Safe** — cross-object wiring; runs after *every* object finished `Initialize()`. |
| `Start()` | Avoid. If unavoidable, guard with `_isReady` (Unity still calls it on frame 1 regardless of custom boot order). |

Details: [Boot & Lifecycle](Boot-and-Lifecycle).

## Objects placement rules

See [Project Layout](Project-Layout) for the full tree. Highlights:

- Max 6 subfolders per folder.
- Namespaces mirror folders; folder is `Systems/` plural.
- No `.asmdef`; Editor-only code under `Editor/`.
- Commit `.meta` with every new asset; never hand-edit GUIDs.
- Don't commit `_Vendor/` working-tree churn.

## Not yet implemented (from `ARCHITECTURE.md`)

- Editor validator (duplicate singletons, forgotten registrations)
- `enum InitOrder` to centralize `Priority` numbers
- `IDamageable` (note: `IPoolable` **does** exist now — see [FAQ](FAQ-and-Gotchas))
- Folder color/icon coding (partially present via `_Vendor/FolderColor`)

## Related

- [Boot & Lifecycle](Boot-and-Lifecycle)
- [Systems & Facades](Systems-and-Facades)
