```
<pack name/archive>
├── assets
|   ├── atmosfera
|   |   ├── lang
|   |   |   └── <lang>.json
|   |   ├── sounds
|   |   |   ├── ambient
|   |   |   |   ├── definitions
|   |   |   |   |   └── <definition>.json
|   |   |   |   └── <subfolder>
|   |   |   |       └── <sound_file>.ogg
|   |   |   └── music
|   |   |       ├── definitions
|   |   |       |   └── <definition>.json
|   |   |       └── <subfolder>
|   |   |           └── <music_file>.ogg
|   |   └── sounds.json
|   └── minecraft
├── pack.mcmeta
└── pack.png
```
|Folder/File |Explanation  |
--- | ---
|assets/atmosfera/lang/\<lang\>.json | JSON formatted file, translation file for subtitles and ingame text|
|assets/atmosfera/sounds/ambient/definitions/\<definition\>.json | [JSON formatted file](conditions-JSON), ambient sound category conditions|
|assets/atmosfera/sounds/ambient/\<subfolder\> | Folder, ambient sound assets in Vorbis format go here|
|assets/atmosfera/sounds/music/definitions/\<definition\>.json | [JSON formatted file](conditions-JSON), music category conditions|
|assets/atmosfera/sounds/music/\<subfolder\> | Folder, music assets in Vorbis format go here|
|assets/atmosfera/sounds.json | [JSON formatted file](sounds.json-structure), defines location and category association for sound|
|assets/minecraft | Folder, assets here should replace minecrafts|
|pack.mcmeta | JSON formatted file, describes intended version, adds description to your pack|
|pack.png | PNG file, Atmosfera pack picture (optional)|

## Examples
[Example dungeons pack](https://github.com/Haven-King/Atmosfera/tree/2.0-mc1.17/src/main/resources/resourcepacks/dungeons)
