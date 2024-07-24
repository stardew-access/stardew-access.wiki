# API

[Something about the API probably]

## Table of Contents

- [Screen Reader Related](#screen-reader-related)
    - [PrevMenuQueryText](#prevmenuquerytext)
    - [MenuPrefixText](#menuprefixtext)
    - [MenuSuffixText](#menusuffixtext)
    - [MenuPrefixNoQueryText](#menuprefixnoquerytext)
    - [MenuSuffixNoQueryText](#menusuffixnoquerytext)
    - [Say()](#saystring-text-boolean-interrupt)
    - [SayWithChecker()](#saywithcheckerstring-text-boolean-interrupt-string-customquery)
    - [SayWithMenuChecker()](#saywithmenucheckerstring-text-boolean-interrupt-string-customquery--null)
    - [SayWithChatChecker()](#saywithchatcheckerstring-text-boolean-interrupt)
- [Tile Related]()
    - [SayWithTileQuery()](#saywithtilequerystring-text-int-x-int-y-boolean-interrupt)
    - [SearchNearbyTiles()](#searchnearbytilesvector2-center-int-limit)
    - [SearchLocation()](#searchlocation)
    - [GetNameWithCategoryNameAtTile()](#getnamewithcategorynameattilevector2-tile)
    - [GetNameAtTile()](#getnameattilevector2-tile)
    - [SpeakHoveredInventorySlot()](#speakhoveredinventoryslotinventorymenu-inventorymenu-bool-giveextradetails--null-int-hoverprice---1-string-extraitemtoshowindex--null-int-extraitemtoshowamount---1-string-highlighteditemprefix---string-highlighteditemsuffix---int-hoverx--null-int-hovery--null)
    - [GetDetailsOfItem()](#getdetailsofitemitem-item-bool-giveextradetails--false-int-price---1-string-extraitemtoshowindex--null-int-extraitemtoshowamount---1)
- [Other](#other)
    - [SpeakHoveredClickableComponentsFromList<T>()](#speakhoveredclickablecomponentsfromlistlist-cclist-where-t--clickablecomponent)
    - [SpeakClickableComponent()](#speakclickablecomponentclickablecomponent-component)
    - [SpeakHoveredOptionsElementSlot()](#speakhoveredoptionselementslotlist-optionslots-list-options-int-currentitemindex)
    - [SpeakHoveredOptionsElementFromList<T>()](#speakhoveredoptionselementfromlistlist-options-where-t--optionselement)
    - [SPeakOptionsElement()](#speakoptionselementoptionselement-element)
    - [RegisterCustomMenuAsAccessible()](#registercustommenuasaccessiblestring-fullnameofclass)
    - [RegisterLanguageHelper()](#registerlanguagehelperstring-locale-type-helpertype)
- [Legacy](#legacy)
    - SpeakHoveredInventorySlot()](#speakhoveredinventoryslotinventorymenu-inventorymenu-bool-giveextradetails--null-int-hoverprice---1-int-extraitemtoshowindex---1-int-extraitemtoshowamount---1-string-highlighteditemprefix---string-highlighteditemsuffix---int-hoverx--null-int-hovery--null)
    - [GetDetailsOfItem()](#getdetailsofitemitem-item-bool-giveextradetails--false-int-price---1-int-extraitemtoshowindex---1-int-extraitemtoshowamount---1)

## Screen Reader Related

### PrevMenuQueryText

**Summary:**

The query text for the previously spoken (or currently being spoken) by the screen reader in current menu. This is used to prevent speaking same texts repeatedly Resets when the menu is closed or changed.

### MenuPrefixText

**Summary:**

The prefix which will get prepended to the next text the screen reader will speak in current menu. Included in query check, alongside PrevMenuQueryText. Resets when the menu is closed or changed.

### MenuSuffixText

**Summary:**

The suffix which will get appended to the next text the screen reader will speak in current menu. Included in query check, alongside PrevMenuQueryText. Resets when the menu is closed or changed.

### MenuPrefixNoQueryText

**Summary:**

The prefix which will get prepended to the next text the screen reader will speak in current menu. Won't be included in query check. Resets everytime after use.

### MenuSuffixNoQueryText

**Summary:**

The suffix which will get appended to the next text the screen reader will speak in current menu. Won't be included in query check. Resets every time after use.

### Say(String text, Boolean interrupt)

**Summary:**

Speaks the text via the loaded screen reader (if any)

**Returns:**

true if the text was spoken otherwise false.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| text | string | - | The text to be narrated. |
| interrupt | bool | - | Whether to skip the currently speaking text or not. |

### SayWithChecker(String text, Boolean interrupt, String? customQuery)

**Summary:**

Speaks the text via the loaded screen reader (if any). Skips the text narration if the previously narrated text was the same as the one provided.

**Returns:**

true if the text was spoken otherwise false.
**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| text | string | - | The text to be narrated. |
| interrupt | boolean | - | Whether to skip the currently speaking text or not. |
| customQuery | string | null | If set, uses this instead of <text> as query to check whether to speak the text or not. |

### SayWithMenuChecker(String text, Boolean interrupt, String? customQuery)

**Summary:**

Speaks the text via the loaded screen reader (if any). Skips the text narration if the previously narrated text was the same as the one provided. Use this when narrating hovered component in menus to avoid interference.

**Returns:**

true if the text was spoken otherwise false.
**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| text | string | - | The text to be narrated. |
| interrupt | boolean | - | Whether to skip the currently speaking text or not. |
| customQuery | string | null | If set, uses this instead of <text> as query to check whether to speak the text or not. |

### SayWithChatChecker(String text, Boolean interrupt)

**Summary:**

Speaks the text via the loaded screen reader (if any). Skips the text narration if the previously narrated text was the same as the one provided. Use this when narrating chat messages to avoid interference.

**Returns:**

true if the text was spoken otherwise false.
**parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| text | string | - | The text to be narrated. |
| interrupt | bool | - | Whether to skip the currently speaking text or not. |

## Tile Related

### SayWithTileQuery(String text, int x, int y, Boolean interrupt)

**Summary:**

Speaks the text via the loaded screen reader (if any). Skips the text narration if the previously narrated text was the same as the one provided. Use this when narrating texts based on tile position to avoid interference.

**Returns:**

true if the text was spoken otherwise false.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| text | string | - | The text to be narrated. |
| x | int | - | The X location of tile. |
| y | int | - | The Y location of tile. |
| interrupt | bool | - | Whether to skip the currently speaking text or not. |

### SearchNearbyTiles(Vector2 center, int limit)

**Summary:**

Search the area using Breadth First Search algorithm(BFS).

**Returns:**

A dictionary with all the detected tiles along with the name of the object on it and it's category.

`Dictionary<Vector2, (string name, string category)>`

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| center | Vector2 | - | The starting point. |
| limit | int | - | The limiting factor or simply radius of the search area. |

### SearchLocation()

**Summary:**

Search the entire location using Breadth First Search algorithm(BFS).

**Returns:**

A dictionary with all the detected tiles along with the name of the object on it and it's category.

`Dictionary<Vector2, (string name, string category)>`

### GetNameWithCategoryNameAtTile(Vector2 tile)

**Summary:**

Check the tile for any object.

**Returns:**

Name of the object as the first item (name) and category as the second item (category). Returns null if no object found.

`(string? name, string? category)`

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| tile | Vector2 | - | The tile where we want to check the name and category of object if any. |

### GetNameAtTile(Vector2 tile)

**Summary:**

Check the tile for any object.

**Returns:**

Name of the object. Returns null if no object found.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| tile | Vector2 | - |The tile where we want to check the name and category of object if any. |

## Inventory and Item Related

### SpeakHoveredInventorySlot(InventoryMenu? inventoryMenu, bool? giveExtraDetails = null, int hoverPrice = -1, string? extraItemToShowIndex = null, int extraItemToShowAmount = -1, string highlightedItemPrefix = "", string highlightedItemSuffix = "", int? hoverX = null, int? hoverY = null)

**Summary:**

Speaks the hovered inventory slot from the provided <see cref="InventoryMenu"/>. In case there is nothing in a slot, then it will speak "Empty Slot". Also plays a sound if the slot is grayed out, like tools in <see cref="GeodeMenu">geode menu</see>.

**Returns:**

true if any inventory slot was hovered or found at the <hoverX> and <hoverY>.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| inventoryMenu | InventoryMenu | - | The object of <see cref="InventoryMenu"/> whose inventory is to be spoken. |
| giveExtraDetails | boolean | null | (Optional) Whether to speak extra details about the item in slot or not. Default to null in which case it uses <see cref="ModConfig.DisableInventoryVerbosity"/> to get whether to speak extra details or not. |
| hoverPrice | int | -1 | (Optional) The price of the hovered item, generally used in <see cref="ShopMenu"/>. |
| extraItemToShowIndex | string | null | (Optional) The index (probably parentSheetIndex) of the extra item which is generally a requirement for the hovered item in certain menus. |
| extraItemToShowAmount | int | | -1 | (Optional) The amount or quantity of the extra item which is generally a requirement for the hovered item in certain menus. |
| highlightedItemPrefix | string | "" | (Optional) The prefix to add to the spoken hovered item's details if it is highlighted i.e., not grayed out. |
| highlightedItemSuffix | string | "" | (Optional) The suffix to add to the spoken hovered item's details if it is highlighted i.e., not grayed out. |
| hoverX | int | null | (Optional) The X position on screen to check. Default to null, in which case it uses the mouse's X position. |
| hoverY | int | null | (Optional) The Y position on screen to check. Default to null, in which case it uses the mouse's Y position. |

### GetDetailsOfItem(Item item, bool giveExtraDetails = false, int price = -1, string? extraItemToShowIndex = null, int extraItemToShowAmount = -1)

**Summary:**

Get the details (name, description, quality, etc.) of an <see cref="Item"/>.

**Returns:**

The details of the given <item>.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| item | Item | _false_ | The <see cref="Item"/>'s object that we want to get details of. |
| giveExtraDetails | boolean | false | (Optional) Whether to also return extra details or not. These include: description, health, stamina and other buffs. |
| price | int | -1 | (Optional) Generally the selling price of the item. |
| extraItemToShowIndex | string | null | (Optional) The index of the extra item which is generally the required item for the given item. |
| extraItemToShowAmount | int | -1 | (Optional) The amount or quantity of the extra item. |

## Other

### SpeakHoveredClickableComponentsFromList<T>(List<T> ccList) where T : ClickableComponent

**Summary:**

Speaks the contents of hovered clickable component from the list. Prioritizes speaking from <see cref="ClickableComponent.ScreenReaderText"/> and <see cref="ClickableComponent.ScreenReaderDescription"/> and if these are empty, speaks the <see cref="ClickableComponent.name"/> and <see cref="ClickableComponent.label"/> as fallback.

**Returns:**

true if a hovered component was detected, otherwise false.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| ccList | List<T> | - | The list of components to speak from. |

### SpeakClickableComponent(ClickableComponent component)

**Summary:**

Speaks the contents of the given clickable component. Prioritizes speaking from <see cref="ClickableComponent.ScreenReaderText"/> and <see cref="ClickableComponent.ScreenReaderDescription"/> and if these are empty, speaks the <see cref="ClickableComponent.name"/> and <see cref="ClickableComponent.label"/> as fallback. Ignores speaking if <see cref="ClickableComponent.ScreenReaderIgnore"/> was set to true.

**Returns:**

void.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
|component | ClickableComponent | - | The component to speak. |

### SpeakHoveredOptionsElementSlot(List<ClickableComponent> optionSlots, List<OptionsElement> options, int currentItemIndex)

**Summary:**

Speaks the hovered element from list which are being drawn/rendered in slots. Prioritizes speaking from <see cref="OptionsElement.ScreenReaderText"/> and <see cref="OptionsElement.ScreenReaderDescription"/> and if these are empty, speaks the <see cref="OptionsElement.label"/> as fallback.

**Returns:**

true if a hovered element was detected, otherwise false.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| optionSlots | List<ClickableComponent> | - | The slots where the elements will be drawn/rendered. |
| options | List<OptionsElement> | - | The list of elements. |
| currentItemIndex | int | - | The index of the element currently being rendered in the first slot. |

### SpeakHoveredOptionsElementFromList<T>(List<T> options) where T : OptionsElement

**Summary:**

Speaks the hovered element from <options>. Prioritizes speaking from <see cref="OptionsElement.ScreenReaderText"/> and <see cref="OptionsElement.ScreenReaderDescription"/> and if these are empty, speaks the <see cref="OptionsElement.label"/> as fallback.

**Remarks:**

Only use this when elements are being drawn independently from slots or when the element's position is correctly reflected in <see cref="OptionsElement.bounds"/>.

**Returns:**

true if a hovered element was detected, otherwise false.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| options | List<T> | The list of elements. |

### SPeakOptionsElement(OptionsElement element)

**Summary:**

**Returns:**

void.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| element | OptionsElement | - | The element to speak. |

### RegisterCustomMenuAsAccessible(string? fullNameOfClass)

**Summary:**

Necessary to be called once if you have manually made a custom menu of your mod accessible. This will skip stardew Access' patch that speaks the hover info in that menu.

**Returns:**

void.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| fullNameOfClass | string | - | The full name of the menu's class. Example: typeof(MyCustomMenu).FullName |

### RegisterLanguageHelper(string locale, Type helperType)

**Summary:**

Registers a language helper to be used for a specific locale.

**Remarks:**

The provided helper class should ideally derive from <see cref="LanguageHelperBase"/> for optimal compatibility, though this is not strictly required as long as it implements <see cref="ILanguageHelper"/>.

**Returns:**

void.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| locale | string | - | The locale for which the helper should be used (e.g., "en", "fr", "es-es"). |
| helperType | type | _ | An instance of the language helper class implementing <see cref="ILanguageHelper"/>. |

## Legacy

### SpeakHoveredInventorySlot(InventoryMenu? inventoryMenu, bool? giveExtraDetails = null, int hoverPrice = -1, int extraItemToShowIndex = -1, int extraItemToShowAmount = -1, string highlightedItemPrefix = "", string highlightedItemSuffix = "", int? hoverX = null, int? hoverY = null)

**Summary:**

**(Legacy! Should not be used from v1.6)**

Speaks the hovered inventory slot from the provided <see cref="InventoryMenu"/>. In case there is nothing in a slot, then it will speak "Empty Slot". Also plays a sound if the slot is grayed out, like tools in <see cref="GeodeMenu">geode menu</see>.

**Returns:**

true if any inventory slot was hovered or found at the <hoverX> and <hoverY>.

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| inventoryMenu | InventoryMenu | - | The object of <see cref="InventoryMenu"/> whose inventory is to be spoken. |
| giveExtraDetails | boolean | null | (Optional) Whether to speak extra details about the item in slot or not. Default to null in which case it uses <see cref="ModConfig.DisableInventoryVerbosity"/> to get whether to speak extra details or not. |
| hoverPrice | int | -1 | (Optional) The price of the hovered item, generally used in <see cref="ShopMenu"/>. |
| extraItemToShowIndex | int | -1 | (Optional) The index (probably parentSheetIndex) of the extra item which is generally a requirement for the hovered item in certain menus. |
| extraItemToShowAmount | int | | -1 | (Optional) The amount or quantity of the extra item which is generally a requirement for the hovered item in certain menus. |
| highlightedItemPrefix | string | "" | (Optional) The prefix to add to the spoken hovered item's details if it is highlighted i.e., not grayed out. |
| highlightedItemSuffix | string | "" | (Optional) The suffix to add to the spoken hovered item's details if it is highlighted i.e., not grayed out. |
| hoverX | int | null | (Optional) The X position on screen to check. Default to null, in which case it uses the mouse's X position. |
| hoverY | int | null | (Optional) The Y position on screen to check. Default to null, in which case it uses the mouse's Y position. |

### GetDetailsOfItem(Item item, bool giveExtraDetails = false, int price = -1, int extraItemToShowIndex = -1, int extraItemToShowAmount = -1)

**Summary:**

**(Legacy! Should not be used from v1.6)**

Get the details (name, description, quality, etc.) of an <see cref="Item"/>.

**Returns:**

The details of the given <item>

**Parameters:**

| Name | Type | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| item | Item | - | The <see cref="Item"/>'s object that we want to get details of. |
| giveExtraDetails | boolean | false | (Optional )Whether to also return extra details or not. These include: description, health, stamina and other buffs. |
| price | int | -1 | (Optional) Generally the selling price of the item. |
| extraItemToShowIndex | int | -1 | (Optional) The index of the extra item which is generally the required item for the given item. |
| extraItemToShowAmount | int | -1 | (Optional) The amount or quantity of the extra item. |
