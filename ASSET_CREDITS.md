# Asset credits

Both packs were downloaded from their official Kenney asset pages using the download links issued by those pages. Kenney identifies both packs as [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/), which permits use, modification, and redistribution.

## Pixel Platformer 1.2

Created by Kenney. [Official Pixel Platformer page](https://kenney.nl/assets/pixel-platformer)

| Pack file | Project file | Use and modifications |
| --- | --- | --- |
| `Tilemap/tilemap_packed.png` | `public/assets/art/tilemap_packed.png` | Unmodified file. Terrain, foliage, hazards, coins, and beacons use selected 18×18 frames. Coin frames animate and beacon frames receive a runtime tint. |
| `Tilemap/tilemap-characters_packed.png` | `public/assets/art/tilemap-characters_packed.png` | Unmodified file. Selected 24×24 frames animate the player and patrols, with horizontal flips at runtime. |
| `Tilemap/tilemap-backgrounds_packed.png` | `public/assets/art/tilemap-backgrounds_packed.png` | Unmodified file. The game extracts, masks, and recolors sections from the sheet in memory for scrolling landscape layers. |
| `Tiles/tile_0151.png` | `public/assets/art/tile_0151.png` | Unmodified coin sprite for the browser tab icon. |

The shared pixel grid and palette keep terrain, characters, and hazards readable and cohesive across all three levels.

## Digital Audio

Created by Kenney Vleugels. [Official Digital Audio page](https://kenney.nl/assets/digital-audio)

Original `Audio/` files are copied unchanged and renamed under `public/assets/audio/`. Their volumes are set in the game. The original pack notice ships as `Kenney-LICENSE.txt`.

| Original audio file | Shipped file | Cue |
| --- | --- | --- |
| `phaseJump1.ogg` | `jump.ogg` | Jump |
| `highUp.ogg` | `coin.ogg` | Coin |
| `lowDown.ogg` | `damage.ogg` | Lost life |
| `pepSound2.ogg` | `stomp.ogg` | Enemy stomp |
| `twoTone1.ogg` | `checkpoint.ogg` | Checkpoint |
| `threeTone1.ogg` | `complete.ogg` | Level clear |
| `powerUp8.ogg` | `victory.ogg` | Final victory |

The short, contrasting tones give actions distinct feedback and fit the pixel-art presentation. The soundtrack consists of these event cues.

## Development guidance

The local skills were installed from [Awesome Gamedev Agent Skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills), an Apache-2.0 repository. See the [README](README.md#skills-applied) for the skills used and their role in the implementation.
