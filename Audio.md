# Audio

Mixer hub, music playback, and pooled SFX — all reached through the static **`Audio`** facade.

## Architecture

```
Boot.unity (only scene)
├── ====== LOADING ======         ← LoadingSystem (own GameObject)
├── ====== AUDIO ======
│   ├── AudioSystem (GameSystem)  ← volumes, events, PlayerPrefs
│   ├── MusicPlayer               ← scene→track mapping, fades
│   └── SFXPlayer                 ← per-category AudioSource pools
├── ====== SYSTEM ======          ← SceneLoader, SaveSystem, InputHub, PauseSystem, LocalizationSystem
├── ====== SETUP ======           ← EventSystem, Directional Light
└── ====== CAMERA ======          ← Camera.prefab instance (Cinemachine)
```

- **`AudioSystem` holds zero UI references.** Volume UI subscribes to events.
- `MusicPlayer` / `SFXPlayer` are **not** singletons — access via `AudioSystem.Music` / `AudioSystem.SFX`.

## Static facade

```csharp
Audio.PlayMusic("MainTheme", fadeDuration: 1f);
Audio.StopMusic(0.5f);

Audio.PlaySFX2D("UI", "Click");
Audio.PlaySFX3D("Puzzle", "Glitch_Portal", transform.position);

Audio.StopSFX();                          // everything
Audio.StopSFX("Puzzle");                  // one category
Audio.StopSFX("Puzzle", "Glitch_Portal"); // one effect
```

| Method | Notes |
|---|---|
| `PlayMusic(trackName, fade = -1)` | `-1` = track's own fade defaults |
| `PlaySFX2D(category, effect, loop = false, fadeIn = -1)` | 2D, spatialBlend 0 |
| `PlaySFX3D(category, effect, pos, loop = false, fadeIn = -1)` | at world position |
| `StopSFX` overloads | fade-out: `-1` = effect defaults |

⚠ **Effect names match `SFXEffect.groupID`**, not array indexes — `SFXData.GetSFXEffect(category, effectName)` compares `groupID`.

## Volume pipeline

1. Slider gives **linear 0–1**
2. `AudioSystem` clamps and stores PlayerPrefs (`MasterVolume` / `MusicVolume` / `SFXVolume`)
3. Converts: **dB = `Mathf.Log10(linear) * 20`** (floor −80 dB)
4. `AudioMixer.SetFloat("MasterVolume" | "MusicVolume" | "SFXVolume", dB)`

Mixer: `Assets/_Game/03_Audio/GameAudioMixer.mixer` (`MainAudioMixer`):

```
Master ─┬─ Music
        └─ SFX
```

Exposed parameters: `MasterVolume`, `MusicVolume`, `SFXVolume` — names must match the strings above.

### Events (for UI)

- `AudioSystem.OnMasterVolumeChanged(float)`
- `AudioSystem.OnMusicVolumeChanged(float)`
- `AudioSystem.OnSFXVolumeChanged(float)`

⚠ There is **no built-in `VolumeSliderUI`** — wire your own observer in `UI/` (ARCHITECTURE mentions one; it doesn't exist yet).

### Known quirks

- `LoadVolume()` default linear is `1f`, but `PostInitialize()` re-reads with default `5f` for Music/SFX paths; Music/SFX setters clamp **0–20**, Master clamps 0–1. Harmless in practice, but don't assume 0–1-only when reading raw PlayerPrefs.

## Music

`MusicData` ScriptableObject (`Slafurry` → **Game Data** → Audio/Music): array of `MusicTrack`:

| Field | Meaning |
|---|---|
| `trackName` | lookup key |
| `clip` | main loop |
| `introClip` | optional one-shot before loop |
| `volume` | Range 0–20 |
| `fadeIn` / `fadeOut` | seconds (properties default 1 if unset) |

Create assets: **Slafurry → Game Data → Music Data**, or `[CreateAssetMenu]`. Put clips under `03_Audio/Music/` (Drive-synced folder).

### Scene → track

`MusicPlayer` holds `SceneTrack[]` (`sceneName` → `trackName`). On **`SceneLoader.OnSceneLoadCompleted`**:

1. Look up scene name in the map
2. Fall back to track named like the scene
3. Only play if the clip exists in `MusicData`

This is deliberate: music switches **after the loading process completes**, not merely when Unity finishes activating the scene.

### Playback features

- `PlayMusic(name, fade)` — crossfade using **`Time.unscaledDeltaTime`** + `SmoothStep` (works while paused)
- Intro then loop: `PlayIntroThenLoop`
- Instant swap when fade ≤ 0
- `StopMusic(fade)`

## SFX

### Data model

```
SFXData (SO)                    ← "Main SFX.asset"
└── SFXCategory[] (SO)          ← e.g. Player, Enemy, UI, Objective, Puzzle
    ├── categoryName
    ├── poolSize = 8            ← AudioSource pool size for this category
    └── SFXEffect[]
        ├── groupID             ← name used by PlaySFX*
        ├── clips[]             ← random pick per play
        ├── volume (0–10)
        ├── maxSimultaneous = 3
        ├── fadeIn / fadeOut (0–5)
        ├── distanceOnlyNoPanning (default true → spread 360°)
        ├── rolloffMode, minDistance=1, maxDistance=15
```

### Why category pools?

Each `SFXCategory` owns its own pool of `AudioSource`s. A busy **UI** category can't steal the last source from **Combat** — categories can't starve each other.

### Player behavior

- Random clip from `effect.clips` each play
- `maxSimultaneous` cap per effect; stealing prefers non-fading sources
- Fades interpolated **in dB space**
- **Auto tail-fade** scheduled at clip end — callers rarely need manual `Stop` (play tokens invalidate stale fades)
- 3D: `spatialBlend = 1`; with `distanceOnlyNoPanning`, `spread = 360°` (distance attenuation, no stereo pan)

### Stop API

`StopSFX()` → all · `StopSFX(category)` → category · `StopSFX(category, effect)` → effect — each with optional fade.

## Checklist: adding audio

1. Drop clips into `03_Audio/Music/` or `03_Audio/SFX/` (or let the [Drive bot](Drive-Asset-Tooling) pull them).
2. Ensure `.meta` files are committed (retrieve workflow runs a Unity import for this).
3. Register music in a **Music Data** asset; SFX in **Main SFX** + a **SFX Category** with a `groupID`.
4. Play via `Audio.*` only — don't touch mixers from gameplay code.
5. Volume UI → subscribe to `AudioSystem` events; convert nothing yourself (system already stores linear + applies dB).

## Related

- [Systems & Facades](Systems-and-Facades)
- [Drive Asset Tooling](Drive-Asset-Tooling)
