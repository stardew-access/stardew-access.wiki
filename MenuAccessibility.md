# Making Custom Menus Accessible

**Table of Contents:**

- [Automatic Accessibility](#Automatic%20Accessibility)
	- [Describing Menu Components](#Describing%20Menu%20Components)
		- [Components of Type ClickableComponent](#Components%20of%20Type%20%60ClickableComponent%60)
			- [Common Buttons](#Common%20Buttons)
		- [Components of Type OptionsElement](#Components%20of%20Type%20%60OptionsElement%60)
- [Manual Accessibility](#Manual%20Accessibility)
	- [Detecting and Speaking Hovered Component](#Detecting%20and%20Speaking%20Hovered%20Component)
	- [Using the PrimaryInfoKey Keybind to Speak Extra Information](#Using%20the%20%60PrimaryInfoKey%60%20Keybind%20to%20Speak%20Extra%20Information)
	- [Registering the Custom Menu as Accessible](#Registering%20the%20Custom%20Menu%20as%20Accessible)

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

In the method you can loop through all the components and check if the mouse cursor is inside one of them, which will be the hovered component. And then you can speak it's information using the [SayWithMenuChecker()](API.md#SayWithMenuChecker()) method.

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
> There are also some [helper methods](API.md#Menu%20Helpers) in the api which can be used to speak components that are of type `ClickableComponent` or `OptionsElement` without you needing to detect the hovered component.

### Using the `PrimaryInfoKey` Keybind to Speak Extra Information

Detecting if the keybind is pressed is simple, by using `JustPressed()`, but to speak any text, we tend to **not** use `SayWithMenuChecker()` api because it arises a conflict in the query checker which ends up in the text being overridden and not spoken.

Instead, we use the [Say()](API.md#Say()) to overcome this conflict.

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

### Registering the Custom Menu as Accessible

This is done to stop stardew access from attempting to detect and speak the menu components automatically (i.e. [auto accessibility](#Automatic%20Accessibility)).

The [RegisterCustomMenuAsAccessible()](API.md#RegisterCustomMenuAsAccessible()) is used to register menus and it should be called only once, right after the api is initialized.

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

> [!Note]
> If you're using a mixture of manual and automatic accessibility, i.e., manually speaking custom components or extra information and using automatic accessibility for the rest, in that you need not register the menu as that will prevent the automatic accessibility.