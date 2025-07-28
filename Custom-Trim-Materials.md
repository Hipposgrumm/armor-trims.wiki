If you're a modpack creator using this mod, you most likely want to add support for other materials in your modpack.

## Add to Tag
The first step is to add your material to the `#armor_trims:trim_materials` tag. For example:
```json
{
  "replace": false,
  "values": [
    "#george:coolium_ingot"
  ]
}
```
That is how you add items to a tag... if you're a modpack dev/datapacker (who went out of your way to check this page) you should already know this.
Doing this will allow the item to be used as a trim material. However, without an explicitly-defined color palette, it's just going to use one based off of the color of the item.

## Creating a Color Palette
You can define a color palette that a material will use instead of the single color derived from the texture.  
There are 8 colors in a palette, from left to right, each representing a shade: `224` (lightest, used all the way up to 255), `192` (used as text color), `160`, `128`, `96`, `64`, `32`, `0` (darkest)
Color palettes are defined by a json placed under your namespace in the resource pack (`my_pack:textures/trims/color_palettes.json`), which can look like this:
```json
{
  "tag": [
    {
      "id": "c:ingots/cobalt",
      "path": "my_pack:trims/color_palettes/iron"
    }
  ],
  "item": [
    {
      "id": "george:coolium_ingot",
      "path": "my_pack:trims/color_palettes/coolium"
    }
  ]
}
```
*Note: Path is based on the textures directory, so `my_pack:trims/color_palettes/coolium` refers to `<pack_directory>/assets/my_pack/textures/trims/color_palettes/coolium.png`.*  
The tag category will target any item that falls under that tag. Later entries override earlier ones.  
The item category explicitly defines a palette for an item, and takes priority over any tag-based assignments.

Color palettes also support animated textures, so long as each frame maintains the 8x1 ratio of the color palette.