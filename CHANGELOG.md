# Changelog

What changes for the people who use the packages: what you can do now, what behaves differently, and what to change.

## 1.0.0 (2026-12-13)

The first version, under the Abstractions name: the SVG components of `Herreruud.Framework.AspNetCore.Components` 2.1, with a server package for their
reader. They are obsolete there from 2.2, and leave it in 3.0.

### Added

- **The SVG components**, in `Abstractions.Components.Svg`: `DynamicSvg`, an SVG of the site's static assets in the page in every render mode, inlined
  (its markup part of the page, reachable from its styles and scripts, read on the server, fetched in WebAssembly, and handed from the prerendering to
  the interactive render) or as an `object` (`DynamicSvgMode.StaticAsset`); and `InlineSvg`, inlined on the server. For .NET 10 and 11 (they were
  .NET 11 only in `Herreruud.Framework.AspNetCore.Components`).
- **Their reader on the server**, in `Abstractions.Components.Svg.Server`: `AddStaticAssetReader()` registers `WebRootAssetReader`, which reads the
  web root's assets (the libraries' too) once each, unless the app has an `IStaticAssetReader` of its own. An app copied the reader before. For .NET 10
  and 11.

### Moving from Herreruud.Framework.AspNetCore.Components

The components, their parameters and their behaviour are the same; their namespace is `Abstractions.Components`. **What to change**: reference
`Abstractions.Components.Svg`, and `Abstractions.Components.Svg.Server` on the server; replace `@using Herreruud.Framework.AspNetCore.Components`
with `@using Abstractions.Components` where a page uses the SVG components; and replace the app's own reader with `AddStaticAssetReader()`.
