```
{
  "sound": "atmosfera:sound_category_name",
  "default_volume": 100,
  "default_subtitle": true,
  "shape": "sphere",
  "size": "large",
  "modifiers": [
    {
      "type": "percent_block",
      "blocks": [
        "minecraft:andesite",
        "minecraft:diorite",
        "minecraft:granite",
        "minecraft:stone"
      ],
      "range": [
        0.0,
        0.25
      ]
    },
    {
      "type": "percent_block",
      "blocks": [
        "minecraft:cave_air"
      ],
      "range": [
        0.0,
        0.25
      ]
    },
    {
      "type": "submerged_in",
      "modifies": "pitch",
      "factor": 0.5,
      "fluids": [
        "minecraft:lava",
        "minecraft:water"
      ]
    },
    {
      "type": "sky_visibility",
      "max": 0.15
    },
    {
      "type": "is_submerged",
      "value": false
    }
  ]
}
```