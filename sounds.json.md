## sounds.json structure
```
{
    "music_category_name": {
    "category": "music",
    "sounds": [
      "atmosfera:music/<some_subfolder>/music_file1",
      "atmosfera:music/<some_subfolder>/music_file2"
    ]
  },
  "sound_category_name": {
    "category": "ambient",
    "subtitle": "subtitle.atmosfera.sound_category_name",
    "sounds": [
      "atmosfera:ambient/<some_subfolder>/sound_file1",
      "atmosfera:ambient/<some_subfolder>/sound_file2"
    ]
  }
}
```
You can add as many entries as you want. Each entry name can only exists once in this file, of either the type music or sound. Sound and music files are referenced by their name, without the extension.
## Music entry structure
```
  "music_category_name": {
    "category": "music",
    "sounds": [
      "atmosfera:music/<some_subfolder>/music_file1",
      "atmosfera:music/<some_subfolder>/music_file2"
    ]
  }
```
## Sound entry structure
```
  "sound_category_name": {
    "category": "ambient",
    "subtitle": "subtitle.atmosfera.sound_category_name",
    "sounds": [
      "atmosfera:ambient/<some_subfolder>/sound_file1",
      "atmosfera:ambient/<some_subfolder>/sound_file2"
    ]
  }
```