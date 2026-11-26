The repository contains eight language implementations plus three JavaScript ecosystem packages: the [WebAssembly binding](https://github.com/HusteDev/texthue/wiki/WebAssembly-guide), [React hooks](https://github.com/HusteDev/texthue/wiki/React-guide), and [Tailwind adapter](https://github.com/HusteDev/texthue/wiki/Tailwind-guide).

TextHue is stateless. The JavaScript and Python packages have no runtime dependencies. Go uses `golang.org/x/text` for Unicode [normalization](https://github.com/HusteDev/texthue/wiki/Glossary#identity-and-normalization) and casing. The libraries run in your application without an account or service.

| Platform | Package | Implementation and documentation |
| --- | --- | --- |
| JavaScript and TypeScript | `texthue` on npm | [TypeScript source, compiled ESM JavaScript and declarations](https://github.com/HusteDev/texthue/wiki/JavaScript-and-TypeScript-guide) |
| Python | `texthue` on PyPI | [Typed Python package](https://github.com/HusteDev/texthue/wiki/Python-guide) |
| Go | `github.com/HusteDev/texthue/packages/go` | [Native Go module](https://github.com/HusteDev/texthue/wiki/Go-guide) |

### Additional source ports

These ports support single-label resolution, ordered batches, [collection assignment](https://github.com/HusteDev/texthue/wiki/Glossary#collection-assignment-assigned), and replay of [pinned placements](https://github.com/HusteDev/texthue/wiki/Glossary#pinned-placements). Each guide describes its toolchain and how to run the port from a checkout.

| Platform | Select [Display-P3](https://github.com/HusteDev/texthue/wiki/Glossary#gamut-and-display-p3) | Assign a collection with previous placements | Guide |
| --- | --- | --- | --- |
| Rust | `Renderer { gamut: Gamut::DisplayP3, ..Renderer::default() }` | `compiled.assign(labels, &previous.assignments)` | [Rust](https://github.com/HusteDev/texthue/wiki/Rust-guide) |
| C# / .NET | `new Renderer(gamut: Gamut.DisplayP3)` | `renderer.Assign(labels, previous.Assignments)` | [.NET](https://github.com/HusteDev/texthue/wiki/DotNET-guide) |
| Kotlin | `Resolver(gamut = Gamut.DISPLAY_P3)` | `resolver.assign(labels, pinned = previous.assignments)` | [Kotlin and Android](https://github.com/HusteDev/texthue/wiki/Kotlin-guide) |
| Swift | `options.gamut = .displayP3` | `try renderer.assign(labels, pinned: previous.assignments)` | [SwiftPM](https://github.com/HusteDev/texthue/wiki/Swift-guide) |
| Dart | `Renderer(gamut: Gamut.displayP3)` | `renderer.assign(labels, pinned: previous.assignments)` | [Dart](https://github.com/HusteDev/texthue/wiki/Dart-guide) |

Keep the [resolver](https://github.com/HusteDev/texthue/wiki/Glossary#resolver) configuration stable when reusing placements. JavaScript, Python, and Go also expose configuration and [registry](https://github.com/HusteDev/texthue/wiki/Glossary#registry) import/export with [fingerprint](https://github.com/HusteDev/texthue/wiki/Glossary#fingerprint) verification.

```bash
npm install texthue
```

```bash
python -m pip install texthue
```

```bash
go get github.com/HusteDev/texthue/packages/go
```

For a complete badge example using a reusable configuration in the three primary languages, see [Configure your first resolver](https://github.com/HusteDev/texthue/wiki/Configure-your-first-resolver).

## Resolve your first label

Each example resolves the same label, then reads its fill color for a light and a dark background. The hex values match in these examples.

```typescript
import { resolveTextColors } from 'texthue';

const colors = resolveTextColors('research');
console.log(colors.light.fill.hex); // #59b8d8
console.log(colors.dark.fill.hex);  // #255464
```

```python
from texthue import resolve_text_colors

colors = resolve_text_colors("research")
print(colors.light.fill.hex)  # #59b8d8
print(colors.dark.fill.hex)   # #255464
```

```go
package main

import (
    "fmt"
    texthue "github.com/HusteDev/texthue/packages/go"
)

func main() {
    colors, err := texthue.Resolve("research", nil)
    if err != nil { panic(err) }
    fmt.Println(colors.Light.Fill.Hex) // #59b8d8
    fmt.Println(colors.Dark.Fill.Hex)  // #255464
}
```

## Run a roster through three sessions

[Clean-install quickstarts and runnable source](https://github.com/HusteDev/texthue/tree/main/examples/roster). Start with Mira and Lee, replace Lee with Nico, then bring Lee back. Compare the username badge color with the assigned board color and inspect the saved registry between runs.
