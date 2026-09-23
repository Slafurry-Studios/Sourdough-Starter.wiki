# Gameplay Objects

Triggers, dialog, objectives, interactables — the scene-placed pieces under `00_Scripts/Game/`.

## Triggers (`Game/Triggers/`)

Most extend **`BaseTrigger`** (abstract):

| Field | Meaning |
|---|---|
| `playLimit` / `unlimited` | max fires; `unlimited` bypasses |
| `currentPlayCount` | runtime counter |
| `CanTrigger()` | protected gate for subclasses |
| `AddTriggerCount(n=1)` | bump counter |

⚠ Most trigger classes live in the **global namespace** (only some use `Slafurry.*`).

### Catalog

| Class (file) | Role | Typical API |
|---|---|---|
| `ChangeSceneTrigger` | Load scene via facade | `ChangeScene(string)` → `SceneSystem.Load` |
| `CountTrigger` | Fire once N events accumulate | `TriggerCount()`, `ResetCount()`; `onReached` at `targetCount` |
| `DelayTrigger` | Timed one-shot | `TriggerDelay()` → `onComplete` after `delay` (one-shot while waiting) |
| `DialogTrigger` | Start a dialog bucket | `StartDialog()` → feeds `DialogHUD`, per-line `UnityEvent[]`, `onDialogEnd` |
| `InteractionTrigger` | Player interact limit | `Slafurry.Interaction`, implements `IInteractable`; `maxInteractions` (≤0 = ∞), `disableWhenLimitReached`, `onLimitReached` |
| `ObjectiveTrigger` | Drive `ObjectiveManager` | `Execute()` runs one `ObjectiveAction` |
| `SceneStartTrigger` | Fire on scene start | `Trigger()` from `Start()` if `triggerOnStart` |
| `Portal` (`PortalTrigger.cs`) | Teleport target | `Teleport()` moves `DetectArea.CurrentTarget` to a `Transform`; plays portal SFX |
| `MusicTrigger` | Scene music control | `PlayMusic()` / `StopMusic(fadeOverride)` |
| `SFXTrigger` | Fire/stop SFX | `PlaySfx()` (3D at source), `StopSFX()`, `StopAllSFX()` |

**File ≠ class names:** `PortalTrigger.cs` → `Portal`, `SquashObject.cs` → `SquashOnHit`, `DIalogHUD.cs` → `DialogHUD`, `LocalizeText.cs` → `LocalizedText`. Unity allows this; grep carefully.

### DetectArea (`Game/Level/`)

2D zone filter: `targetTag` (default `"Player"`), `CurrentTarget`, UnityEvents `onTriggerEnter/Stay/Exit`, plus `AddTriggerCount()` for composition with triggers.

## Interactables

```csharp
// namespace Slafurry.Player
public interface IInteractable
{
    string Prompt { get; }
    bool CanInteract { get; }
    void Interact();
}
```

`InteractionTrigger` is the built-in scene implementation (limited interactions, optional disable-on-limit).

## Dialog (`Game/Dialog/`)

| Type | Kind | Contents |
|---|---|---|
| `Dialog` | struct (`Game.Dialog`) | `name` + `dialog` line pair |
| `DialogBucket` | ScriptableObject (`Game/Dialog/Bucket`) | array of `Dialog` lines |

### DialogHUD (`UI/HUD/DialogHUD/`, class `DialogHUD`)

- Typewriter display; loops typing SFX (`"UI"` / `"typing"`)
- **Pauses the game while open:** `Pause.On("Dialog")` / `Pause.Off("Dialog")`
- API: `StartDialog(bucket, Action onEnd = null)`, `NextDialog()`, `SkipDialog()`, `IsBusy`, `SetLineEvents(UnityEvent[])`
- ⚠ `Update()` still has legacy `Input.GetKeyDown(KeyCode.Space)` to advance — **dead** under Input System-only (`activeInputHandler: 2`). Advance via UI/button calling `NextDialog()` instead.

Typical wiring: `DialogTrigger.StartDialog()` → HUD → `onLineComplete[]` / `onDialogEnd`.

## Objectives

### `ObjectiveManager` (`Manager/ObjectiveManager.cs`)

⚠ Extends **`Singleton<ObjectiveManager>`** (with `DontDestroyOnLoad`), **not** the abstract `Manager` base — so it compiles without `GameManager`. Naming says Manager; behavior is a persistent System.

```csharp
ObjectiveManager.Instance.AddObjective(data);
ObjectiveManager.Instance.AddProgress("FindKey", 1);
ObjectiveManager.Instance.Complete("FindKey");
ObjectiveManager.Instance.IsCompleted("FindKey");
```

| API | Notes |
|---|---|
| `AddObjective(ObjectiveData)` | plays `"Objective"` / `"NewObjective"` SFX |
| `AddProgress(name, amount=1)`, `SetProgress(name, value)` | clamps to threshold, auto-completes |
| `Complete(name)` | fires `onCompleted` UnityEvent + SFX on transition |
| `RemoveObjective`, `ResetObjective`, `ResetSceneObjectives(scene)`, `ClearObjectives` | session control |
| `Objectives`, `OnObjectivesChanged`, `HasObjective`, `GetObjective` | read model for UI |

Not currently referenced by `TemplateScene` — pure API until you place it.

### `Objective` (runtime, `[Serializable]`)

`ObjectiveName`, `Threshold`, `SceneName`, `Progress`, `IsCompleted`; `AddProgress`/`SetProgress` clamp + auto `Complete()`; `Reset()`.

### `ObjectiveData` (ScriptableObject, `Game/Objective`)

- `objectiveName`, `threshold` `[Min(1)]`
- `onCompleted` `UnityEvent` is **`[HideInInspector]`** — wire from **code only**, not the Inspector

### `ObjectiveTrigger` actions

Enum `ObjectiveAction`: `Add`, `Remove`, `Complete`, `AddProgress`, `SetProgress`, `Reset` — targets `ObjectiveManager.Instance`. `onComplete` fires only on incomplete → completed transitions.

## Patterns

- **Hub rule:** scene entities coordinate through their root Controller/Trigger — children don't cross-reference siblings ([Architecture](Architecture)).
- **Play limits:** most one-shot behaviors should go through `BaseTrigger.CanTrigger()` so designers get a play limit in the Inspector.
- **Pause ownership:** anything modal (dialog, menus) calls `Pause.On("key")` / `Off` — never sets `timeScale` directly.

## Related

- [Systems & Facades](Systems-and-Facades)
- [GameFeel](GameFeel)
