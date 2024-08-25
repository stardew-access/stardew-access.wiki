# Usage

1. [General usage via the mod's C#/SMAPI API](#general%20usage)
2. [Making custom menus accessible](MenuAccessibility.md)
3. [Making custom maps accessiblte](MapAccessibility.md)

## General Usage

### Accessing the API

You can access the API via SMAPI's `ModRegistry`:

```csharp
IStardewAccessAPI? stardewAccessApi = this.Helper.ModRegistry.GetApi<IFluentApi>("shoaib.stardewaccess");
```

For a quick reference to the API, refer to the [API Reference page](API.md) and grab the interface [refer here](https://github.com/khanshoaib3/stardew-access/blob/development/stardew-access/PublicApi/IStardewAccessApi.cs)