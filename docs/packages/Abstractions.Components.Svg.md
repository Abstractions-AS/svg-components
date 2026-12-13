# Abstractions.Components.Svg

An SVG of the site's static assets in a Blazor page, in every render mode: `DynamicSvg`, inlined or as an `object`, and `InlineSvg`, inlined on the
server. Inlined, the SVG's markup is part of the page, reachable from its styles and scripts, as a `currentColor` that takes the color of the text
around it. The server's reader of the web root is `Abstractions.Components.Svg.Server`.

## Installing

```text
dotnet add package Abstractions.Components.Svg
dotnet add package Abstractions.Components.Svg.Server
```

For .NET 10 and 11. This package goes into every project whose components show an SVG, the `.Server` package into the server, which registers its
reader:

```csharp
builder.Services.AddStaticAssetReader();
```

Add the namespace to the app's `_Imports.razor`:

```razor
@using Abstractions.Components
```

## DynamicSvg and InlineSvg

`DynamicSvg` puts an SVG of `wwwroot` in the page in every render mode, inlined (read on the server, fetched in WebAssembly, and handed from the
prerendering to the interactive render) or as an `object` (`Mode="DynamicSvgMode.StaticAsset"`). `InlineSvg` always inlines, on the server only.
Other attributes go to the `svg` element.

```razor
<DynamicSvg SvgAsset="images/logo.svg" class="logo" aria-hidden="true" />
```

The documentation, with live examples, is at https://docs.abstractions.no/svg.
