# DungeonEscape (`DungeonEscape_Complete`)

- **Unreal Engine Version:** `5.6`
- **Project File:** `DungeonEscape.uproject`
- **Default Map:** `/Game/MyStuff/Maps/Main`
- **Enabled Plugins:** `ModelingToolsEditorMode`, `StateTree`, `GameplayStateTree`

## Overview
A first-person puzzle-escape game built in Unreal Engine 5.6. Players explore a medieval dungeon, collect key items (`ACollectableItem`), place them into locks (`ALock`), and trigger moving doors/platforms (`UMover`, `UTriggerComponent`) to escape. This `_Complete` version includes the `MedievalDungeon` and `StarterContent` asset packs alongside `Variant_Horror` and `Variant_Shooter` template variants.

## Screenshots
![Medieval dungeon cell and candle-lit table](Screenshots/ScreenShot00000.png)
![Torch-lit dungeon corridor and iron gate](Screenshots/ScreenShot00001.png)

## C++ Architecture (`Source/DungeonEscape/`)
- **Player & Core:**
  - `ADungeonEscapeCharacter` — First-person movement, Enhanced Input (`MoveInput`, `LookInput`, `Interact`), and interaction raycasting/triggering.
  - `ADungeonEscapePlayerController`, `ADungeonEscapeCameraManager`, `ADungeonEscapeGameMode`
- **Puzzle Mechanics:**
  - `ACollectableItem` — Pickable key/puzzle item actors.
  - `ALock` — Lock actor tracking `SetIsKeyPlaced` / `GetIsKeyPlaced`.
  - `UTriggerComponent` (`UBoxComponent`) — Overlap-based trigger (`OnOverlapBegin`, `OnOverlapEnd`, `Trigger`) that activates linked movers.
  - `UMover` (`UActorComponent`) — Smoothly moves/rotates actors when `ShouldMove` is enabled.
- **Included Template Variants:** `Variant_Horror`, `Variant_Shooter`

## Key Maps
- `Content/MyStuff/Maps/Main.umap` (Default)
- `Content/MyStuff/Maps/TestLevel.umap`
- `Content/MedievalDungeon/Maps/Demonstration.umap`
- `Content/FirstPerson/Lvl_FirstPerson.umap`, `Content/Variant_Horror/Lvl_Horror.umap`, `Content/Variant_Shooter/Lvl_Shooter.umap`

## Build & Run
Open `DungeonEscape.uproject` in Unreal Engine 5.6, or build via CLI:
```bash
"<UE_5.6_PATH>/Engine/Build/BatchFiles/Build.bat" DungeonEscapeEditor Win64 Development -Project="<REPO_PATH>/DungeonEscape.uproject" -WaitMutex -NoHotReload
```
