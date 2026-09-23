# Project Layout

All game content lives under **`Assets/_Game/`**, not `Assets/` root. Numeric prefixes at root lock folder position in the Project window (they open back-to-back constantly — especially Scenes).

```
Assets/_Game/
├── 00_Scripts/          # all C# (no numeric prefix — see below)
├── 01_Objects/          # Prefabs/ + Data/ (ScriptableObjects)
├── 02_Art/              # Sprite/ — populated by Drive retrieve bot
├── 03_Audio/            # GameAudioMixer.mixer + Music/, SFX/ (Drive clips)
├── 04_Scenes/           # Boot.unity (only scene in Build Settings)
└── 05_Settings/         # URP quality tiers, Input System actions

Assets/Editor/           # BuildScript.cs (CI -executeMethod) + GameAssetCreator
Assets/_Vendor/          # third-party (FolderColor, TextMesh Pro resources) — never edit
```

**Internal rule:** max **6 subfolders** per folder. If a folder is about to exceed 6, merge related domains or add depth instead of widening.

## `00_Scripts/`

No numeric prefix — exactly 6 folders, no alphabetical workflow collision.

```
00_Scripts/
├── Core/
│   ├── Interface/       # IInitializable, IResettable
│   └── Abstract/        # Singleton, GameSystem, LocalSingleton, Manager
├── Systems/             # GameSystem<T> subclasses — persistent cross-scene services
├── Manager/             # session gameplay coordinators
├── Game/                # controllers, triggers, dialog, objectives (+ Triggers/)
├── UI/                  # reactive observers & screen coordination
└── Utils/
    └── GameFeel/        # reusable gamefeel effects
```

Namespaces mirror folders: `Slafurry.Systems.*`, `Slafurry.Core.*`, `Slafurry.Utils.*`. The folder is **`Systems/`** (plural) — `System/` collides with `System.IO` etc.

**No `.asmdef`** — every non-`Editor` script compiles into `Assembly-CSharp`. Editor-only code **must** live under an `Editor/` folder.

### Where does a new script go?

| Base class / kind | Folder |
|---|---|
| `GameSystem<T>` | `Systems/` |
| `Manager` | `Manager/` |
| Plain `MonoBehaviour` / `LocalSingleton<T>`, gameplay-specific | `Game/` |
| Reactive UI observer tied to one system | `UI/` |
| Generic, no game-state dependency | `Utils/` |

## `01_Objects/`

```
01_Objects/
├── Prefabs/
│   ├── System/          # Camera.prefab (systems now live in Boot scene)
│   ├── Enemies/         # (domain examples)
│   └── Weapons/
└── Data/
    ├── Audio/           # Music Data.asset, Main SFX.asset
    ├── Localization/    # LocalizationTable.asset
    ├── Enemies/         # one prefab : many data variants
    └── Weapons/
```

`Prefabs/` and `Data/` are split at top level because the prefab-to-data ratio is often 1:5+ — balancing work opens `Data/` alone without prefab clutter.

**Variant naming:** `[EntityName]_[Variant].asset` (`Enemy_Basic_Easy`, `Enemy_Basic_Hard`) so variants of one entity cluster alphabetically.

## `05_Settings/`

| Path | Contents |
|---|---|
| `Input/Main Input.inputactions` | Input System actions → generated `Main Input.cs` |
| `URP/URP-Performant`, `-Balanced`, `-HighFidelity` | Pipeline + renderer assets matching Quality tiers |
| `URP/*-Renderer` | Forward renderers (SSAO on Balanced/High; MSAA 4x + 4096 shadows on High) |

Input action map **`Gameplay`** (no control schemes): `Move` (WASD composite), `Jump` (W / Space), `Crouch` (S / Down), `Interact` (E / LMB). After editing actions, **regenerate `Main Input.cs` in Unity**.

`activeInputHandler: 2` — **Input System only**. Legacy `Input.GetKeyDown` never fires.

## Scenes

Only **`Boot.unity`** exists and is the only entry in `EditorBuildSettings`. Hierarchy roots:

- `====== CAMERA ======` → instance of `Camera.prefab` (Cinemachine brain + vcam)
- `====== SETUP ======` → EventSystem + Directional Light
- `====== LOADING ======` → `LoadingSystem` (own root, boot-critical)
- `====== AUDIO ======` → `AudioSystem` + MusicPlayer/SFXPlayer children
- `====== SYSTEM ======` → SceneLoader, SaveSystem, InputHub, PauseSystem, LocalizationSystem

Do not assume other scenes are loadable until they're added to Build Settings.

## Editor tooling

- **Slafurry → Game Data** (`GameAssetCreator`) — creates ScriptableObjects tagged with `[GameAssetCreator(category, displayName, order)]`. Double-click a leaf to create it **in the folder selected in the Project window**. Other SOs use plain `[CreateAssetMenu]`.
- **`BuildScript.Build`** — CI entry (`-executeMethod BuildScript.Build`); builds enabled scenes per `-buildTarget` into `build/`.

## Related

- [Architecture](Architecture) — base classes & naming
- [Drive Asset Tooling](Drive-Asset-Tooling) — how `02_Art/` and `03_Audio/` get populated
