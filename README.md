# Place-Player-for-Roblox
This runs an .rbxl file and allows to play it on the app. Install CMake and MinGW.

## How does it work?

Written in C++, i am able to run this on MinGW using CMake.
This works by uploading an .rbxl (Roblox Place Binary File) and renders it on ``` /rbxl-player/src/rendering.cpp ```
Then after rendering it, it loads the files:

- ``` dialog.cpp ```
- ``` editor.cpp ```
- ``` game.cpp ```
- ``` lightning.cpp ``` and ``` main.cpp ```
- And all of the other files

## Controls
### For Normal mode:

- F1: Editor
- F2: Lightning
- F3: Console
- ESC: Pause Game (press ESC again: resumes game)
- O: Select .rbxl (Roblox Place Binary File) files
- F5: Fly (press F5 to exit out of fly mode)
- F4: Hide UI (press again to show)
- F6: Hides terrain/turns terrain showing off (press again to show)
- F7: Stop LUAU Scripts (press again to run)
- F8: Fetch Public Meshes
- M: Select audio files to play BG music
- F9: Stop BG Music (press again to resume)
- [ Key: Decreases BG Music Volume
- ] Key: Increases BG Music Volume
- Q: Quit App

### For Debug Mode:

- F10: Turn off/on debug mode
- - F1: Editor
- F2: Lightning
- F3: Console
- ESC: Pause Game (press ESC again: resumes game)
- O: Select .rbxl (Roblox Place Binary File) files
- F5: Fly (press F5 to exit out of fly mode)
- F4: Hide UI (press again to show)
- F6: Hides terrain/turns terrain showing off (press again to show)
- F7: Stop LUAU Scripts (press again to run)
- F8: Fetch Public Meshes
- M: Select audio files to play BG music
- F9: Stop BG Music (press again to resume)
- [ Key: Decreases BG Music Volume
- ] Key: Increases BG Music Volume
- Q: Quit App

## List of Features:

## Features

| Feature | Description |
|---------|-------------|
| Place Importer | Loads binary `.rbxl` Roblox places. |
| 3D Rendering | Renders parts, models and supported meshes. |
| Smooth Terrain | Loads native SmoothGrid terrain. |
| Expanded Terrain | Recognizes VXFG headers. Native decoding is in development. |
| Grass | Generates grass on suitable terrain surfaces. |
| Water | Renders water and shoreline occupancy. |
| Lighting Manager | Controls time, exposure, bloom and lighting effects. |
| Sun Rays | Adds sunlight ray effects. |
| Shadows | Renders directional shadows. |
| Day Cycle | Automatically changes the time of day. |
| Explorer | Displays the imported instance hierarchy. |
| Instance Search | Searches instances by name or class. |
| First-Person Mode | Allows players to walk, jump and look around. |
| Fly Mode | Allows free-camera movement. |
| Luau Runtime | Executes supported Luau scripts. |
| Server Scripts | Automatically runs imported Script instances. |
| Local Scripts | Runs imported LocalScript instances. |
| Module Scripts | Runs and caches modules in debug mode. |
| Debug Mode | Displays warning and error notifications. |
| Console | Displays script output, warnings and errors. |
| Log Filters | Filters console messages by severity. |
| Rates Panel | Displays graphics and asset download statistics. |
| Graphics Rate | Displays frames per second. |
| Frame Time | Displays frame duration in milliseconds. |
| Network Rate | Displays recent asset download throughput. |
| Ping | Displays N/A until multiplayer networking is available. |
| Background Music | Plays and loops local audio files. |
| Mesh Loading | Loads supported Roblox mesh assets. |
| Collision | Provides approximate part and terrain collisions. |
| Zstandard | Decompresses Zstandard-compressed RBXL chunks. |
| LZ4 | Decompresses LZ4-compressed RBXL chunks. |

## How to use?

To use this do this:

