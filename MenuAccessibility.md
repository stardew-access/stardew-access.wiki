# Making Custom Menus Accessible

**Table of Contents:**

- [Making Custom Menus Accessible](#making-custom-menus-accessible)
	- [Automatic Accessibility](#automatic-accessibility)
		- [Describing Menu Components](#describing-menu-components)
			- [Components of Type `ClickableComponent`](#components-of-type-clickablecomponent)
				- [Common Buttons](#common-buttons)
			- [Components of Type `OptionsElement`](#components-of-type-optionselement)
	- [Manual Accessibility](#manual-accessibility)
		- [Detecting and Speaking Hovered Component](#detecting-and-speaking-hovered-component)
		- [Using the `PrimaryInfoKey` Keybind to Speak Extra Information](#using-the-primaryinfokey-keybind-to-speak-extra-information)
		- [Disabling Auto Accessibility](#disabling-auto-accessibility)

## Automatic Accessibility

**Guidelines or Requirements:**

1. Ensure gamepad navigation by using default or custom snapping feature.
2. Describe the menu components.

### Describing Menu Components

The `ClickableComponent` and `OptionsElement` classes both implement `IScreenReadable` providing them with the following properties:

- **ScreenReaderText**: Expected to contain the localized text describing the component, generally the displayed text. This is what stardew access will primarily look for to speak.
- **ScreenReaderDescription**: (Optional) Expected to contain some extra information about the component.
- **ScreenReaderIgnore**: Whether the component is to be ignored by the screen reader. Generally for purely visual components, irrelevant for visually impaired people.

It is important that you also update the content of these fields, especially ScreenReaderText, if there is any update visually.

#### Components of Type `ClickableComponent`

The mod uses reflection to get fields of type `T` and `List<T>`, where `T` can be `ClickableComponent` or it's derived types (like `ClickableTextureComponent`), and then speak the contents of the hovered component.

The content being the above mentioned properties and if not found, falls back to `name` or `label` fields.

##### Common Buttons

Prior to getting the content of a component, the mod first cross-checks the name of the field with a list of common button names and uses their localized description, provided in the mod itself.

So, for common buttons you don't have to define the above mentioned screen reader properties, and just have to name them properly.

**Following are the recognized field names:**

1. ok or done
2. confirm
3. cancel
4. trashcan
5. dropiteminvisible or dropitem
6. uparrow or up or scrollup
7. downarrow or down or scrolldown
8. nextpage or next
9. previouspage or previous or prev
10. upperrightclose or close
11. back
12. forward
13. organize or organizeinventory
14. junimonoteicon or communitycenter

*You can include `button` or `_` in the filed names (like `_ok_button` or so)*

For their localized English value [refer here](https://github.com/khanshoaib3/stardew-access/blob/899302d77b81ddf0443596e1f443e2d5f778079b/stardew-access/i18n/menu.en.ftl#L5).

#### Components of Type `OptionsElement`

Generally `OptionsElement` are rendered with the help of "slots" of type `ClickableComponent`. So they are always accompanied by a slots field and index field.

Therefore, in the case of `OptionsElement` the mod uses reflection to look for the following three fields with types:

1. `List<OptionsElement>` (can be named whatever)
2. `List<ClickableComponent>` named `optionSlots`
3. `int` named `currentItemIndex`

As for describing these components, the mod uses the screen reader properties (fallback to `label` field) in combination with the type of `OptionsElement` to also speak the element's status (like checkbox checked, selected option in drop down).

If your mod uses custom `OptionsElement` types, then you will have to also add the element's status to the screen reader properties, specifically `ScreenReaderText`.

For an example on how to define the status, [refer here](https://github.com/khanshoaib3/stardew-access/blob/899302d77b81ddf0443596e1f443e2d5f778079b/stardew-access/i18n/menu.en.ftl#L34).

## Manual Accessibility

This option is best if the menu contains some visual information that isn't reachable by gamepad or when using a custom component that isn't automatically accessible.

The best gist of manual accessibility is this:

1. Ensure gamepad navigation.
2. Detect the hovered or focused component and then speak it.
3. Optionally, speak extra or unreachable information with a keybind.
4. Register the menu as accessible.

### Detecting and Speaking Hovered Component

The preferred method to detect the hovered component in would be the `draw()` method.

In the method you can loop through all the components and check if the mouse cursor is inside one of them, which will be the hovered component. And then you can speak it's information using the [SayWithMenuChecker()](API#SayWithMenuChecker()) method.

Because the menu uses a menu query checker, it will not repeatedly speak the hovered component's info.

Here's an example:

```csharp
public override void draw(SpriteBatch b)
{
	// ..
	// Actual drawing/rendering of components and stuff...
	// ..

	// First we get the mouse cursor's position
	int x = Game1.getMouseX(true), y = Game1.getMouseY(true);

	if (exitToTitle.visible &&
		exitToTitle.containsPoint(x, y))
	{
		StardewAccessApi.SayWithMenuChecker("exit to title button", true);
	}
	else if (exitToDesktop.visible &&
		     exitToDesktop.containsPoint(x, y))
	{
		StardewAccessApi.SayWithMenuChecker("exit to desktop button", true);
	}
}
```

> [!Note]
> There are also some [helper methods](API#Menu%20Helpers) in the api which can be used to speak components that are of type `ClickableComponent` or `OptionsElement` without you needing to detect the hovered component.

### Using the `PrimaryInfoKey` Keybind to Speak Extra Information

Detecting if the keybind is pressed is simple, by using `JustPressed()`, but to speak any text, we tend to **not** use `SayWithMenuChecker()` api because it arises a conflict in the query checker which ends up in the text being overridden and not spoken.

Instead, we use the [Say()](API#Say()) to overcome this conflict.

**Example:**

```csharp
public override void draw(SpriteBatch b)
{
	// ..
	// Actual drawing/rendering of components and stuff...
	// ..

	if (StardewAccessApi.PrimaryInfoKey.JustPressed())
	{
		StardewAccessApi.Say("some stuff...", true);
		return;
	}
}
```

### Disabling Auto Accessibility

If you've made the custom menu accessible and want to stop stardew access attempting to detect and speak the menu components automatically (i.e. [auto accessibility](#automatic-accessibility)), you can do so with the following three apis:

1. RegisterCustomMenuAsAccessible - A combination of IgnoreHoverTextInMenu and IgnoreClickableComponentsInMenu. Ignores both the hover texts and the clickable components.
2. IgnoreHoverTextInMenu - Ignores speaking hover texts of the menu
3. IgnoreHoverTextInMenu - Ignores speaking clickable components of the menu. The clickable components are found with `IClickableMenu.allClickableCompnents` as well as by using reflection to get the fields of type `ClickableComponent`.

Example:

```csharp
public override void Entry(IModHelper helper)
{
	IStardewAccessAPI? stardewAccessApi;
	if (this.Helper.ModRegistry.IsLoaded("shoaib.stardewaccess"))
	{
		stardewAccessApi = Helper.ModRegistry.GetApi<IScreenReader>("shoaib.stardewaccess");
		stardewAccessApi?.RegisterCustomMenuAsAccessible(typeof(MyMenu).FullName);
	}
}
```
