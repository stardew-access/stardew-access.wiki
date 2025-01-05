# Usage

1. [General usage via the mod's C#/SMAPI API](#general-usage)
2. [Making custom menus accessible](MenuAccessibility)
3. [Making custom maps accessible](MapAccessibility)

## General Usage

### Accessing the API

You can access the API via SMAPI's `ModRegistry`:

```csharp
IStardewAccessApi? stardewAccessApi = this.Helper.ModRegistry.GetApi<IStardewAccessApi>("shoaib.stardewaccess");
```
<!-- TODO Update link to use master branch -->
For a quick reference to the API, refer to the [API Reference page](API) and grab the interface [refer here](https://github.com/khanshoaib3/stardew-access/blob/development/stardew-access/PublicApi/IStardewAccessApi.cs)