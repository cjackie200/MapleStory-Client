# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HeavenClient is a from-scratch C++ game client for MapleStory, compatible with version 83 servers (tested with HeavenMS using v229.2 WZ data). It renders the game using OpenGL and reads NX-format asset files.

## Build

- **Solution**: `MapleStory.sln` — single-project VS solution
- **Project**: `MapleStory.vcxproj` — C++ application, Platform Toolset **v140**, Windows SDK **8.1**
- **Configurations**: Debug/Release × Win32/x64
- **Build**: Open in Visual Studio (tested VS 2026 v18.2.1), then `Build > Build Solution` (`Ctrl+Shift+B`)

There is no CLI build, lint, or test suite for this project.

## Compile-Time Feature Flags

Defined in `MapleStory.h:20-28`:

| Flag | Effect |
|------|--------|
| `USE_ASIO` | Use Asio networking instead of Winsock |
| `USE_CRYPTO` | Enable packet cryptography (enabled by default) |
| `USE_NX` | Read NX-format assets instead of WZ (enabled by default) |

Log levels are also configured here: `LOG_ERROR` through `LOG_TRACE`. In debug builds, `LOG(level, msg)` prints to stdout; in release, it compiles to a no-op.

## Required Runtime Files

All WZ files from v229.2 official client must be converted to NX format via [NoLifeWzToNx] and placed in the executable's parent directory. See `Util/NxFiles.h:37-67` for the full list (28 `.nx` files: `Base.nx`, `Character.nx`, `Map.nx`, `Mob.nx`, `Sound.nx`, `UI.nx`, etc.).

## Architecture

Everything lives in namespace `ms`. The codebase is a single executable with no DLL boundaries.

### Main Loop (`MapleStory.cpp`)

The entry point is `ms::start()`, which calls `init()` then `loop()`. The loop is a fixed-timestep game loop:

1. `update()` — Window events → Stage (physics, mobs, combat) → UI → Network read
2. `draw(alpha)` — Window begin → Stage draw → UI draw → Window end (alpha used for interpolation)

Initialization order in `init()`: Session → NxFiles → Window (GLFW+GLEW+FreeType) → Sound/Music → Char/DamageNumber/MapPortals → Stage → UI.

### Core Design Patterns

- **Singleton**: `Template/Singleton.h` — CRTP base. All major systems are singletons accessed via `ClassName::get()`: `Session`, `Window`, `Stage`, `UI`, `GraphicsGL`, `Timer`, `Configuration`, `Constants`.
- **EnumMap**: `Template/EnumMap.h` — Fixed-size array indexed by enum values. Used extensively for typed lookups (e.g., `EnumMap<UIElement::Type, UIElement*>`, buff maps, sound ID maps).
- **Optional**: `Template/Optional.h` — Lightweight nullable wrapper used pervasively instead of raw pointers or `std::optional`.
- **TypeMap**: `Template/TypeMap.h` — Maps C++ types to values, used by `Configuration` for typed setting access via `Setting<T>::get()`.

### System Layers

**Networking** (`Net/`):
- `Session` — manages the TCP connection (Winsock or Asio depending on `USE_ASIO`)
- `Cryptography` — encrypts/decrypts packets when `USE_CRYPTO` is on
- `PacketSwitch` — opcode-based routing to registered `PacketHandler` subclasses (up to 500 handlers)
- `InPacket` / `OutPacket` — read/write helpers for the MapleStory network protocol
- `Net/Handlers/` — one handler class per opcode; `Helpers/` contain parser utilities shared across handlers (CharacterParser, LoginParser, ItemParser, etc.)
- `Net/Packets/` — outgoing packet construction helpers

**IO / UI** (`IO/`):
- `Window` — GLFW window management, OpenGL context, fade transitions, clipboard
- `UI` — top-level UI manager; owns keyboard, cursor, scrolling notice. Dispatches input to the active `UIState`
- `UIState` — abstract base; concrete states: `UIStateLogin`, `UIStateGame`, `UIStateCashShop`. Each holds `EnumMap<UIElement::Type, unique_ptr<UIElement>>`
- `UIElement` — base class for all UI panels (inventory, skillbook, chat, shop, NPC dialog, etc.). Each has a position, dimension, sprites, buttons
- `IO/Components/` — reusable widgets: `Button`, `MapleButton`, `Icon`, `Textfield`, `Tooltip`, `Gauge`, `Slider`, `ChatBalloon`, etc.
- `IO/UITypes/` — concrete UI windows (35+ types: `UILogin`, `UICharSelect`, `UIStatsInfo`, `UIItemInventory`, `UISkillBook`, `UINpcTalk`, `UIShop`, etc.)

**Gameplay / Stage** (`Gameplay/`):
- `Stage` — world container; owns `Camera`, `Physics`, `Player`, and all map objects
- `Physics` — foothold-based movement; `FootholdTree` is the spatial acceleration structure for ground/platform queries
- `Player` — the local character; inherits from both `Playable` (movement interface) and `Char` (visual/appearance). Owns `CharStats`, `Inventory`, `SkillBook`, `QuestLog`, `MonsterBook`, `TeleportRock`, and buff state
- `MapleMap/` — map entities: `MapTilesObjs` (tiles), `MapBackgrounds`, `MapPortals`, `MapReactors`, `MapNpcs`, `MapChars` (other players), `MapMobs`, `MapDrops`, `MapEffect`
- `Combat/` — `Combat` manager, `Skill`, `RegularAttack`, `DamageNumber`, `Bullet`
- `Movement.h` — movement path data sent to server

**Character** (`Character/`):
- `Char` — base for all characters (player + others); owns `CharLook` which composites body parts
- `Look/` — character rendering: `Body`, `Hair`, `Face`, `Clothing`, `CharEquips`, `Stance`, `Afterimage`
- `Inventory/` — `Inventory`, `Equip`, `Item`, `Weapon`, `Pet`
- `Buff`, `ActiveBuffs`, `PassiveBuffs` — buff system
- `SkillBook`, `SkillId`, `Job` — skills and jobs
- `CharStats`, `EquipStat`, `MapleStat` — stats

**Graphics** (`Graphics/`):
- `GraphicsGL` — central OpenGL renderer (singleton). Manages a texture atlas (8192×8192), quad batching, FreeType font rasterization, and a QuadTree-based space allocator for atlas packing
- `Sprite` / `Animation` — sprite/anim frames loaded from NX nodes
- `Texture` — wraps `nl::bitmap` for the atlas
- `Text` — text layout and rendering
- `Color`, `DrawArgument`, `Geometry`, `EffectLayer` — rendering utilities

**Audio** (`Audio/`):
- `Sound` — SFX playback via Bass; preloaded named sounds (button clicks, jumps, portals, etc.)
- `Music` — BGM playback via Bass

**Data** (`Data/`):
- `ItemData`, `EquipData`, `SkillData`, `BulletData`, `WeaponData`, `JobData` — cached lookups from NX node trees

**Util** (`Util/`):
- `NxFiles.h` — initializes the NoLifeNx library and validates `UI.nx` version
- `HardwareInfo.h` / `ScreenResolution.h` — system info at startup
- `Randomizer.h` — RNG utility
- `QuadTree.h` — generic quad-tree used by GraphicsGL for atlas packing
- `TimedBool.h` — boolean with cooldown expiry
- `Lerp.h` — linear interpolation helper

### Configuration System

`Configuration.h` defines a typed settings framework. Settings are declared as structs inheriting from typed entry classes (`BoolEntry`, `StringEntry`, `ByteEntry`, etc.) each with a name and default value. They're accessed via `Setting<SettingName>::get()`. The `Configuration` singleton loads/stores `Settings` file in the executable directory.

The `ServerIP` and `ServerPort` settings (default `127.0.0.1:8484`) control the server connection.

### Network Protocol

- Packet structure: 4-byte header + 2-byte opcode + payload
- Max packet size: 131,072 bytes
- Cryptography layer operates on raw bytes before send/after receive
- Packets are dispatched by opcode (0–499 range) to registered `PacketHandler` instances

## Troubleshooting (from README)

If you encounter rendering issues or glitches: Clean Solution → close VS → delete `.vs/`, `x64/`, `debug.log`, `MapleStory.aps`, `Settings` → reopen → Rebuild.
