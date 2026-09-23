# Systems & Facades

Every built-in service, its events, and the static facade to prefer over `.Instance` chains.

## Static facades (use these)

| Facade | Defined in | API |
|---|---|---|
| `Audio` | `AudioSystem.cs` | `PlayMusic(track, fade=-1)`, `StopMusic(fade=-1)`, `PlaySFX2D(category, effect, loop=false, fadeIn=-1)`, `PlaySFX3D(category, effect, pos, loop=false, fadeIn=-1)`, `StopSFX(fadeOut=-1)`, `StopSFX(category, fadeOut=-1)`, `StopSFX(category, effect, fadeOut=-1)` |
| `Save` | `SaveSystem.cs` | `To<T>(data, fileName)`, `From<T>(fileName, fallback=default)`, `Exists(fileName)` |
| `Pause` | `PauseSystem.cs` | `On(key="Global")`, `Off(key="Global")`, `Toggle(key)`, `IsPaused`, `IsPausedBy(key)`, `ForceResume()` |
| `Controls` | `InputHub.cs` | events `OnJumpPressed`, `OnMoveChanged`, `OnCrouchStarted/Canceled`, `OnInteractPressed/Released`; `IsInputEnabled`, `EnableInput()`, `DisableInput()`, `SetInputEnabled(bool)` |
| `Localize` | `LocalizationSystem.cs` | `Text(key)`, `SetLanguage(code)` |
| `SceneSystem` | `SceneLoader.cs` | `Load(sceneName)` |
| `VFX` | `VFXSystem.cs` | `Play(key, pos)`, `Play(key, pos, rotation)` — ⚠ needs a scene `VFXSystem` instance ([gotchas](FAQ-and-Gotchas)) |

`GameFeel` is a **MonoBehaviour**, not a static facade — see [GameFeel](GameFeel).

---

## Systems inventory

All under `Assets/_Game/00_Scripts/Systems/`. All are `GameSystem<T>` unless noted.

### LoadingSystem — `Slafurry.Systems`

Boot conductor. Registers Singletons/Managers, orders by `Priority`, runs `Initialize` → `PostInitialize`, timeout-guarded.

- Events: `OnProgressChanged`, `OnStatusChanged`, `OnLoadingComplete`
- Field: `perObjectTimeoutSeconds = 10`

Details: [Boot & Lifecycle](Boot-and-Lifecycle).

### SceneLoader — `Slafurry.Systems.Scene`

- `LoadScene(name)` via facade `SceneSystem.Load(name)`
- Async with activation held to ≈90% progress
- Events: `OnSceneLoadStarted(string)`, `OnSceneLoadProgress(float)`, `OnSceneLoadCompleted(string)`
- **`OnBeforeSceneLoad(string, Action)`** — blocking gate: subscribers get a continuation `Action`; loading stalls until invoked (save-flush style hooks)

### AudioSystem — `Slafurry.Systems.Audio`

Mixer/volume hub. **No UI references** — UI subscribes to events.

- Static sub-players: `AudioSystem.Music`, `AudioSystem.SFX`
- Events: `OnMasterVolumeChanged`, `OnMusicVolumeChanged`, `OnSFXVolumeChanged` (all `float`, linear 0–1)
- PlayerPrefs keys: `MasterVolume`, `MusicVolume`, `SFXVolume`
- `PlaySceneMusic()` plays a track named after the active scene
- Linear → dB: `Mathf.Log10(x) * 20` (floor −80 dB) before `AudioMixer.SetFloat`

Full guide: [Audio](Audio).

### PauseSystem — `Slafurry.Systems.Pause`

**Key stack**, not a bool — multiple systems can hold pause.

- `Pause.On("UI")` / `Pause.Off("UI")` — any key held keeps `IsPaused == true`
- `Time.timeScale = 0/1` only on actual state transitions
- Events: `OnPaused`, `OnResumed`, `OnPauseRequested(key)`, `OnPauseReleased(key)`
- Also: `Toggle(key)`, `IsPausedBy(key)`, `ForceResume()` / `ForceResumeAll()`

**Team rule:** gameplay/animation uses `Time.deltaTime` (auto-freezes). UI/gamefeel that must run while paused uses `Time.unscaledDeltaTime` / `WaitForSecondsRealtime`.

### SaveSystem — `Slafurry.Systems.Save`

- Newtonsoft.Json (`com.unity.nuget.newtonsoft-json`) — handles `Dictionary`/complex graphs `JsonUtility` can't
- `Save.To<T>(data, fileName)` → `Application.persistentDataPath/{fileName}.json` (**caller omits `.json`**)
- `Save.From<T>(fileName, fallback)` — errors logged, returns fallback
- Also: `HasSave`, `DeleteSave`; events `OnSaved(fileName)`, `OnLoaded(fileName)`

### LocalizationSystem — `Slafurry.Systems.Localization`

- `Localize.Text(key)`, `Localize.SetLanguage(code)`, event `OnLanguageChanged`
- Language persisted in PlayerPrefs key `Language` (default `"en"`)
- `LocalizationTable` ScriptableObject: entries `{ key, en, id }` — **only English + Indonesian** implemented
- Missing key → `[MISSING:key]`
- UI: `LocalizedText` (`UI/Generic/Text/`) — `[RequireComponent(typeof(TMP_Text))]`, auto-refreshes on language change, no Inspector drag needed

### InputHub — `Slafurry.Systems.InputHub`

⚠ Namespace is `Slafurry.Systems.InputHub` (not `.Input`).

- Wires `Gameplay` map actions: `Jump`, `Move`, `Crouch`, `Interact`
- Events via `Controls` facade: jump/move/crouch/interact press & release
- `DisableInput()` force-resets move/crouch first so the player doesn't "stick"
- `PostInitialize`: re-enables input on `SceneLoader.OnSceneLoadCompleted`
- Underlying asset: `Assets/_Game/05_Settings/Input/Main Input.inputactions` → regenerate `Main Input.cs` after edits

### VFXSystem — `Slafurry.Systems.VFX`

- Pooled VFX: `Initialize()` builds `Dictionary<string, GenericPool<VFXCleaner>>` from `VFXEntry` list (`key`, prefab, `defaultCapacity=5`, `maxSize=30`)
- `VFX.Play(key, position, rotation?)` returns the pooled cleaner or `null` + warning
- ⚠ Not on `AudioSystem.prefab` and not in `TemplateScene` — **no runtime instance by default** ([gotchas](FAQ-and-Gotchas))

---

## Non-system services (children of AudioSystem)

| Type | Base | Access | Notes |
|---|---|---|---|
| `MusicPlayer` | plain MB | `AudioSystem.Music` | Scene→track map, intro+loop, unscaled crossfades |
| `SFXPlayer` | plain MB | `AudioSystem.SFX` | Per-category `AudioSource` pools |

See [Audio](Audio).

## Related types

| Type | Location | Role |
|---|---|---|
| `ObjectiveManager` | `Manager/` | ⚠ extends `Singleton<>` not `Manager` — persistent objectives API |
| `DialogHUD` | `UI/HUD/DialogHUD/` | Typewriter dialog, `Pause.On("Dialog")` |
| `BootstrapLoader` | `Systems/Scene/` | Optional boot scene driver |

Gameplay-facing objects: [Gameplay Objects](Gameplay-Objects).

## Pattern: facade + events, no UI in systems

Systems expose **events + pure state**. UI components subscribe:

```csharp
// system (no UnityEngine.UI references)
public static event Action<float> OnMusicVolumeChanged;
public void UpdateMusicVolume(float linear) { … }

// UI observer (UI/ folder)
void OnEnable()  => AudioSystem.OnMusicVolumeChanged += Apply;
void OnDisable() => AudioSystem.OnMusicVolumeChanged -= Apply;
```

This keeps systems testable and lets many screens react to one source of truth.
