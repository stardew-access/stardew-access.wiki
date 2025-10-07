# Making Custom Maps Accessible

While stardew access can itself detect tiles and objects on tiles, many tiles need to be manually described (like shop tiles, trash bins, etc.).
The mod achieves this by describing such tiles in a [separate json file](https://github.com/khanshoaib3/stardew-access/blob/master/stardew-access/assets/TileData/tiles.json) which mainly describes tiles from the vanilla game.

While users can describe more tiles in a user json file, it is not intuitive for mod devs to upload a json file describing the tiles of a custom map which then users copy over to their json file.

So instead, we use the tile property, **`TileDesc`**, to describe tiles which can be added into the map (.tmx) itself.

([A guide on adding tile properties](https://stardewvalleywiki.com/Modding:Maps#Tile_properties))

## Value of `TileDesc` Property

**Value Format:**

> \<category\>,\<name\>,\<optional:translation-key\>,\<optional:unique-id>

**Example:** `decor,Bookshelf,static_tile-common-bookshelf`

### `category`

Screen reader users use this to filter out the tiles in an area so be mindful with this.
You can find a set of categories already in use by stardew access [here](https://github.com/stardew-access/stardew-access/blob/development/stardew-access/Utils/Category.cs), it is recommened you use one of these but the categories are dynamic, so a new one will be created if not matched with the existing ones.

### `name`

The name or description of the tile. This is what the screen reader will speak.

### `translation-key` (optional)

The translation key for the tile.

> [!Note]
> - If the provided translation key is not found or unable to translate, the mod will fallback to using translation keys from [static_tiles.en.ftl](https://github.com/khanshoaib3/stardew-access/blob/master/stardew-access/i18n/static_tiles.en.ftl) and [en.ftl](https://github.com/khanshoaib3/stardew-access/blob/master/stardew-access/i18n/en.ftl) files.
> - If that too fails, [name](#name) will be spoken as a fallback.
> - Use only the translation keys with no variables.

### `unique-id` (optional)

The unique id of your mod. Stardew access will use this to fetch your mod's translation.

> [!Note]
> If not provided, the mod will fallback to `static_tiles.en.ftl` and `en.ftl` as mentioned earlier.