# Making Custom Maps Accessible

While stardew access can itself detect tiles and objects on tiles, many tiles need to be manually described (like shop tiles, trash bins, etc.).
The mod achieves this by describing such tiles in a [separate json file](https://github.com/khanshoaib3/stardew-access/blob/master/stardew-access/assets/TileData/tiles.json) which mainly describes tiles from the vanilla game.

While users can describe more tiles in a user json file, it is not intuitive for mod devs to upload a json file describing the tiles of a custom map which then users copy over to their json file.

~~So instead, we use the tile property, **`TileDesc`**, to describe tiles which can be added into the map (.tmx) itself.~~

Since v1.7.0-beta.2, `TileDesc` property has been replaced with a data asset, `AccessibleTilesData`, as this is a much flexible method for modders and allows for more customizability *and* conditional tile description.

## Schema of `AccessibleTilesData` asset

```json
{
  "Maps": [
  {
    "Id": "string (location identifier, e.g. 'AbandonedJojaMart', 'CommunityCenter', 'Pathoschild.CentralStation_CentralStation')",
    "Tiles": [
    {
      "DisplayName": "string (i18n name exposed to screen readers, e.g. 'Shipping Bin')",
      "X": [ "int (tile X coordinate)" ],
      "Y": [ "int (tile Y coordinate)" ],
      "Category": "string (e.g. 'interactables', 'decor', 'doors')"
    }
    ]
  }
  ]
}
```

### `Maps.Id`

Unique identifier of the map or location the tiles belong to.

Internally, Stardew Access tries comparing this with `GameLocation.NameOrUniqueName`. For custom or mod provided locations, this is what you enter in the **key** of the `Entries` dictionary field (according to [this wiki page](https://stardewmodding.wiki.gg/wiki/Tutorial:_Adding_a_Custom_Location_(CP)(1.6)#Content)), for example: `{{ModId}}_ExampleRoom` or `Pathoschild.CentralStation_CentralStation`.

But, if a festival is active in the current location, the festival's name will be used as the identifier.

### `Tiles.DisplayName`

The name or description of the tile. This is what the screen reader will speak. It is preferred that you use an internationalized name here.

### `Tiles.X` and `Tiles.Y`

The **X** and **Y** tile coordinates of the object you're describing. These are arrays, in case of the object taking more than 1 X or Y space, which is more than often.

### `Tiles.Category`

The category or type of the object at tile, Stardew Access users use a feature called [Object Tracker](https://github.com/stardew-access/stardew-access/#object-tracker) which basically allows navigating and searching for nearby tiles as a list, and object tracker groups the objects into categories for easier navigation.

You can find a set of categories already in use by stardew access [here](https://github.com/stardew-access/stardew-access/blob/development/stardew-access/Utils/Category.cs), it is recommened you use one of these but the categories are dynamic, so a new one will be created if not matched with the existing ones.

## Example

```json
{
  "Format": "2.8.0",
  "Changes": [
    {
      "Action": "EditData",
      "Target": "shoaib.stardewaccess/AccessibleTilesData",
      "Entries": {
        "shoaib.stardewaccess.cp": {
          "Maps": [
            {
              "Id": "Pathoschild.CentralStation_CentralStation",
              "Tiles": [
                {
                  "DisplayName": "{{i18n:tile.transit-area-doors.name}}",
                  "X": [ 60, 61, 62, 63, 64 ],
                  "Y": [ 12 ],
                  "Category": "doors"
                },
                {
                  "DisplayName": "{{i18n:tile.bookshelf.name}}",
                  "X": [ 67, 68, 69 ],
                  "Y": [ 13 ],
                  "Category": "decor"
                },
                {
                  "DisplayName": "{{i18n:tile.ticket-machine.name}}",
                  "X": [ 62 ],
                  "Y": [ 15 ],
                  "Category": "interactables"
                }
              ]
            },
            {
              "Id": "Railroad",
              "Tiles": [
                {
                  "DisplayName": "{{i18n:tile.ticket-machine.name}}",
                  "X": [ 32 ],
                  "Y": [ 40 ],
                  "Category": "interactables"
                }
              ]
            }
          ]
        }
      }
    }
  ]
}
```

This is extracted from a Stardew Access integration pull request for [Central Station](https://www.nexusmods.com/stardewvalley/mods/8000) by PathosChild, look for the full integration in [PR#1153](https://github.com/Pathoschild/StardewMods/pull/1153).