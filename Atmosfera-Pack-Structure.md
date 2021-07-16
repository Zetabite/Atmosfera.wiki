```
<Atmosfera pack folder/archive>
├── assets
|   ├── minecraft
│   └── atmosfera
|       ├── lang
|       |   └── <lang>.json
|       ├── sounds
|       |   └── definitions
|       |   |   └── <definition>.json
|       |   ├── <subfolder>
|       |       └── <sound_file>.ogg
|       └── sounds.json
├── pack.mcmeta
└── pack.png
```
|Folder/File |Explanation  |
--- | ---
|assets/minecraft | Folder, assets here should replace minecrafts|
|assets/atmosfera/lang/\<lang\>.json | JSON formatted file, translation file for subtitles and ingame text|
|assets/atmosfera/sounds/definitions/\<definition\>.json | JSON formatted file, sound category conditions|
|assets/atmosfera/sounds/\<subfolder\> | Folder, sound assets in Vorbis format go here|
|assets/atmosfera/sounds.json | JSON formatted file, defines location and category association for sound|
|pack.mcmeta | JSON formatted file, describes intended version, adds description to your pack|
|pack.png | PNG file, Atmosfera pack picture (optional)|
