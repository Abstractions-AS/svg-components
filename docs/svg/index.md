---
order: 10
summary: An SVG of the site's static assets in a Blazor page, inlined or as an object, in every render mode - inlined, it is part of the page, reachable from its styles and scripts.
---
# SVG components

`DynamicSvg` and `InlineSvg` put an SVG of the site's static assets (a file of `wwwroot`, or of a library's) in the page. Inlined, its markup is part
of the page: it is drawn with the page, without a request of its own, and its elements are reachable from the page's styles and scripts, as an
animation or a `currentColor` that takes the color of the text around it.

<!-- example: Components/SvgModes -->
```razor
@* An SVG of the static assets, inlined or as an object: inlined, its currentColor is the page's color; as an object, a document of its own, it is not. *@
<div style="color: @Color">
    <DynamicSvg SvgAsset="_content/Abstractions.Documentation.Components.Svg/examples/waves.svg" Mode="@Mode" width="240" height="60">
        Three waves
    </DynamicSvg>
</div>

@code {
    [Parameter]
    [Description("Inline puts the markup in the page; StaticAsset an object of the file, loaded after the page")]
    public DynamicSvgMode Mode { get; set; }

    [Parameter]
    [Description("The color of the text around the SVG, which an inlined SVG draws its currentColor in")]
    [ExampleChoices("steelblue", "seagreen", "darkorange")]
    public string Color { get; set; } = "steelblue";
}
```

<!-- navigation -->
**On this page**

- [Installing](#installing)
- [DynamicSvg](#dynamicsvg)
- [InlineSvg](#inlinesvg)
- [The reader on the server](#the-reader-on-the-server)
<!-- /navigation -->

## Installing

```text
dotnet add package Abstractions.Components.Svg
dotnet add package Abstractions.Components.Svg.Server
```

For .NET 10 and 11. `Abstractions.Components.Svg` goes into every project whose components show an SVG, the `.Server` package into the server. The
types are in `Abstractions.Components`; add the namespace to `_Imports.razor`:

```razor
@using Abstractions.Components
```

On the server, register the reader of the web root, which inlines an SVG while the server renders the page:

```csharp
builder.Services.AddStaticAssetReader();
```

## DynamicSvg

`DynamicSvg` works in every render mode, and puts the SVG in the page in one of two ways (`Mode`):

- **`Inline`** (the default): the markup in the page. On the server, it is read with the app's `IStaticAssetReader`; in WebAssembly, or on a server
  without a reader, it is fetched from the asset's address. A page that is prerendered hands the markup to the interactive render with the page
  (`[PersistentState]`), so WebAssembly does not fetch it again.
- **`StaticAsset`**: an `object` of the asset at its fingerprinted address, a document of its own, which the browser loads after the page and caches.
  Its child content is what the `object` shows while, or if, the SVG does not load. The page's styles do not reach into it.

| Parameter | What it does | Default |
| --- | --- | --- |
| `SvgAsset` | The path of the SVG in `wwwroot`, as `images/logo.svg`; a library's at `_content/<its assembly>/…`. Required | none |
| `Mode` | `Inline` or `StaticAsset` | `Inline` |
| `ChildContent` | What the `object` shows while, or if, its SVG does not load (`StaticAsset`) | none |

Every other attribute goes to the `svg` element (inlined), or to the `object`.

## InlineSvg

`InlineSvg` inlines an SVG, always, read with the app's `IStaticAssetReader` when it renders: on the server, in a page without a render mode or in
Blazor Server. It has no fetch, so it does not render in WebAssembly; use `DynamicSvg` there.

```razor
<InlineSvg Asset="images/logo.svg" class="logo" aria-hidden="true" />
```

| Parameter | What it does | Default |
| --- | --- | --- |
| `Asset` | The path of the SVG in `wwwroot`. Required | none |

Every other attribute goes to the `svg` element. A value of `true` gives the attribute without a value, and `false` or `null` leaves it out.

## The reader on the server

`IStaticAssetReader` reads the text of a static asset by its path. `AddStaticAssetReader()`, of `Abstractions.Components.Svg.Server`, registers
`WebRootAssetReader`, which reads the web root (`IWebHostEnvironment.WebRootFileProvider`, which in development has the libraries' static web assets
too), once for each path, and keeps the text. An app that reads its assets otherwise registers its own `IStaticAssetReader`, which
`AddStaticAssetReader()` leaves in place.

An SVG that is inlined is part of every page that shows it, and is not cached by itself: for a large SVG on every page, an `img` or `StaticAsset`
is lighter.
