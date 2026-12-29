# Mistgrove — The Ranger of Estmere

*The World of Aelthar* · Third-person action adventure · Single-player · Windows x64

Three signal fires have gone dark around Hartwatch. You play as **Erling Franky**, a ranger of Estmere armed with a blue Aeth blade. From the fork in Mistgrove Forest, you can cross the stone bridge to meet Captain Rhea or take the southeast trail straight to Ashen Fort. Any fire you light before meeting Rhea still counts.

This playable prototype covers one region of Estmere and one optional mission. Wander through Hartwatch’s market after dark, follow the river to Mistfall or mark your own route across the hills. The main Aelthar campaign is a separate project.

## Start playing

Extract the Windows build and run `Mistgrove-Wilds.exe`. If you have the source code, follow the [build instructions](#build-and-test) below.

**Save before you quit.** Press `F5` during play to overwrite the single manual save slot. Press `F9` after launch to continue. There is no autosave.

## Restore the signal fires

1. Find **Captain Rhea** on the left side of Hartwatch’s south gate. Press `E` to speak and again to close the conversation.
2. Visit **Old Watch**, **High Pines** and **Ashen Fort** in any order. Defeat the two Ash raiders at each site, then stand beside the brazier and press `E`.
3. Return to Rhea. She pays you **30 silver** and raises your maximum health **from 100 to 120**. You can keep exploring after the mission.

Sprinting and heavy strikes draw from the same blue Aeth bar. Walk the last stretch into a camp so you have 35 Aeth ready for a heavy strike. When **DODGE** appears above a raider, move sideways and press `Space`.

Gather glowing leaves by the road or buy them from Mira at the market for two silver each. Rest at the town fountain or the fire at Huntsman’s Camp to recover and set your return point after defeat. Resting does not save the game.

## Controls

| Action | Input |
| --- | --- |
| Move / sprint | `W` `A` `S` `D` / hold `Shift` |
| Look / zoom / recenter | Right-drag or arrow keys / mouse wheel / `C` |
| Talk, gather, rest or light a fire | `E` or `Enter` |
| Draw or stow the blade | `F` |
| Strike | Left-click or `J` · Hold to chain attacks |
| Heavy strike | `L` · Costs 35 Aeth |
| Dodge | `Space` or `K` with a movement direction |
| Use a healing leaf | `Q` |
| Open or close the map | `M` |
| Place or clear a map marker | Left-click to place, right-click to clear |
| Advance three hours | `T` |
| Save / load | `F5` / `F9` |
| Controls / pause | `H` / `Esc` |
| Sound / fullscreen / quit | `N` / `F11` / `Alt+F4` |

The gold diamond points to your active objective. A custom marker takes priority until you reach it or clear it.

## Build and test

Mistgrove uses **C#**, **.NET Framework 4.x**, **Windows Forms** and **desktop OpenGL**. The game generates its scenery, character models and sound effects locally. You can build it without Unity or Blender.

On 64-bit Windows, open Command Prompt in the folder containing `Build-Windows.cmd`. The scripts use the C# compiler at `%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`.

```bat
Build-Windows.cmd
Mistgrove-Wilds.exe
```

To check the build, run these commands separately from a play session.

```bat
Test-Windows.cmd
Mistgrove-Wilds.exe --check
```

The first command tests routes, combat and mission rewards, then saves and reloads progress in a temporary file. The second renders the opening view, the map and the market at night, then exits.

## Source guide

| File | What to change |
| --- | --- |
| `Game/Explore.cs` | Combat, dialogue, trading, quest progress and saves |
| `Game/Land.cs` | Terrain, roads, collision boundaries and landmarks |
| `Game/Company.cs` and `Game/RangerMesh.cs` | Character animation, armor and cloak |
| `Windows/Mistgrove.cs` | Window, input bindings and game loop |
| `Windows/Display.cs` and `Windows/Atlas.cs` | OpenGL rendering, HUD, minimap and field atlas |
| `Tests/Journey.cs` | Automated gameplay checks |

The save file lives at `%LOCALAPPDATA%\MistgroveWilds\ranger1.txt`. Raider health is stored in spawn order. If you reorder the six raiders, preserve the original order when reading and writing existing saves.
