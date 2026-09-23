# GameFeel

Composable "juice" effects — blink, shake, hit-stop, squash, knockback, flashes. Lives in `Utils/GameFeel/` (namespace `Slafurry.Utils.GameFeel`).

> **`GameFeel` is a plain MonoBehaviour, not a static facade.** There is no `GameFeel.ShakeCamera()` — that appears only in outdated docs.

## Contract

```csharp
public interface IGameFeelEffect
{
    void PlayEffect();
    void StopEffect();
}
```

Parameterless on purpose: each effect reads its **own Inspector fields** (duration, color, amplitude…). No shared `GameFeelContext` struct exists.

## Composition: the `GameFeel` aggregator

`GameFeel : MonoBehaviour` holds a private `IGameFeelEffect[]` (Inspector-assigned):

- `PlayEffect()` — loops every child effect
- `StopEffect()` — stops every child effect

Put it on an entity's `GameFeel/` child next to the concrete effects. Local per-entity effects (blink, squash) are driven this way.

Some effects also expose typed overloads (`Blink.PlayEffect(Color, duration)`, `ObjectShake.PlayEffect(float, float)`) for code-driven variety.

## Effect catalog

All in `Utils/GameFeel/Effects/` unless noted. All implement `IGameFeelEffect` as `MonoBehaviour`.

| Effect | What it does | Key API / fields |
|---|---|---|
| **Blink** | SpriteRenderer flash to `blinkColor`, auto-restores | `includeChildren`; `PlayEffect(Color, duration)` |
| **CameraShake** | Cinemachine Impulse shake (not manual lerp) | `Shake(amp, freq, dur)`; defaults in `PlayEffect()`; `StopEffect()` zeroes gain |
| **HitStop** | Short `timeScale` freeze | `Stop(duration)`; skipped if `PauseSystem.IsPaused`; restores `timeScale` + `fixedDeltaTime` |
| **Knockback** | Impulse push on Rigidbody | `SetDirection(Vector3)` then `PlayEffect()`; 2D/3D; fallback `-transform.forward` |
| **ObjectShake** | Per-axis jitter on Transforms (`LateUpdate`) | optional dampening; `PlayEffect(float, float)` |
| **ScreenFlash** (`Screenflash.cs`) | Full-screen `Image` fade | **`LocalSingleton<ScreenFlash>`**; `SetColor`, `SetDuration`; unscaled time |
| **SquashOnHit** (`SquashObject.cs`) | Squash-in/out scale | targets `GameObject[]` (defaults to self) |
| **WorldFade** | SpriteRenderer fade in/out | optional collider toggling; `playOnEnable`; `onFadeInComplete` / `onFadeOutComplete`; `FadeIn/Out(float)` |
| **WorldScalePop** | One-shot scale pop | `AnimationCurve`; follows `time.timeScale`; `playOnEnable` |

### Camera shake details

- Uses **Cinemachine Impulse Source/Listener** — automatic distance falloff, reaches every Virtual Camera for free.
- `Awake` sets `CinemachineImpulseManager.Instance.IgnoreTimeScale = true` so shakes continue during hit-stop/pause.
- Not a `LocalSingleton` — put one Impulse source where it belongs in the scene/prefab.

### HitStop vs Pause

- **Pause** (`Pause.On(...)`) — menu/dialog hold, key stack, no resume timer.
- **HitStop** — gameplay micro-freeze with duration; bails out if already paused so it can't fight `PauseSystem`.

## When to use which layer

| Need | Tool |
|---|---|
| One entity blinks/squashes on hit | `GameFeel` aggregator + effects on the entity |
| Camera shake from anywhere | scene `CameraShake` + call from gameplay |
| Screen flash | `LocalSingleton<ScreenFlash>` via `.Instance` |
| UI bounce/shake | `Utils/UI/` — `UIScalePunch`, `UIShake` (separate from GameFeel) |

## Team rules that interact with GameFeel

- Paused-safe motion → **unscaled time** (`UIFade`, `ScreenFlash`, music crossfades already do this).
- Gameplay motion → scaled `deltaTime` (freezes with pause automatically).
- Cinemachine impulse ignores time scale by design (see above).

## Related

- [Architecture](Architecture) — child-object composition rules
- [Systems & Facades](Systems-and-Facades) — `Pause` key stack
