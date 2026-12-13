# Abstractions.Components.Svg.Server

The server's half of `Abstractions.Components.Svg`: `WebRootAssetReader`, a reader of the web root's static assets (the libraries' too), which the SVG
components inline an SVG with while the server renders the page, without a request of the browser's. `InlineSvg` needs it; `DynamicSvg` fetches the
SVG without it.

## Installing

```text
dotnet add package Abstractions.Components.Svg.Server
```

For .NET 10 and 11, in the server's project. In `Program.cs`:

```csharp
using Abstractions.Components;

builder.Services.AddStaticAssetReader();
```

The reader reads each asset once, and keeps its text. An app that reads its assets otherwise registers its own `IStaticAssetReader`, which
`AddStaticAssetReader()` leaves in place. The documentation is at https://docs.abstractions.no/svg.
