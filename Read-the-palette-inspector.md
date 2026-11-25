1. Open the [live palette inspector](https://hustedev.github.io/texthue/site/?preview=2), enter one label per line, and select **Generate Palette**.
2. Read across one row. [**Hash**](https://github.com/HusteDev/texthue/wiki/Glossary#independent-label-hash) shows the color for that label alone. [**Assigned**](https://github.com/HusteDev/texthue/wiki/Glossary#collection-assignment-assigned) takes the other labels into account. [**Registry**](https://github.com/HusteDev/texthue/wiki/Glossary#registry) uses saved placements when you supply them. Expand **Full color set** under any swatch to see the values your code receives.
3. Try [Coastal duo](https://hustedev.github.io/texthue/site/?brand=duo) with three labels. Two available brand colors force some labels to share a fill. Switch to [Market stalls](https://hustedev.github.io/texthue/site/?brand=market) to give the [resolver](https://github.com/HusteDev/texthue/wiki/Glossary#resolver) eight choices. Each example regenerates the table immediately. Switch **Brand mode** between [Fixed brand palette](https://hustedev.github.io/texthue/site/?brand=studio&mode=fixed) for exact fills and [Brand anchors](https://hustedev.github.io/texthue/site/?brand=studio&mode=anchors) for hash-generated variations. [Compare the two modes](https://github.com/HusteDev/texthue/wiki/Resolver-configuration#fixed-brand-palette-and-brand-anchors).
4. Select a [vision profile](https://github.com/HusteDev/texthue/wiki/Glossary#vision-profile) and generate again. Look for swatches that become difficult to distinguish. Expand **Closest pairs** to find the nearest pairs in that preview. If users need to identify a series reliably, keep its text label or add a shape.

Open a preset to compare its defaults: [Labels](https://hustedev.github.io/texthue/site/?preset=labels) · [Controls](https://hustedev.github.io/texthue/site/?preset=controls) · [Chart](https://hustedev.github.io/texthue/site/?preset=chart) · [Subdued](https://hustedev.github.io/texthue/site/?preset=subdued) · [Mono](https://hustedev.github.io/texthue/site/?preset=mono).

Compare the same six labels across vision profiles: [Normal](https://hustedev.github.io/texthue/site/?vision=normal) · [Protan](https://hustedev.github.io/texthue/site/?vision=protan) · [Deutan](https://hustedev.github.io/texthue/site/?vision=deutan) · [Tritan](https://hustedev.github.io/texthue/site/?vision=tritan).

Select the question mark beside a field or column for its definition. See [[Glossary]] for the terms used across the handbook.

## Copy link to this palette

**After editing labels or settings, select Generate Palette and wait for the results to update.** Then select **Copy link to this palette** above the results. The button shares the last successfully generated palette. Anyone who opens the link sees that palette generated automatically.

For example, open [Coastal duo](https://hustedev.github.io/texthue/site/?brand=duo), add `Support` on a new line, and switch the theme to **dark**. Select **Generate Palette**. Once the table shows the Support row with the dark-theme swatches, copy the link. Copying before generating would share the earlier labels and theme.

The link contains the inputs used for that run:

- The labels in their original order and the resolver options, including any applied [preset or brand colors](https://github.com/HusteDev/texthue/wiki/Glossary#preset-and-brand-palette).
- The light or dark theme, selected [vision profile](https://github.com/HusteDev/texthue/wiki/Glossary#vision-profile), and whether new placements were optimized for that profile.
- The minimum [OKLab distance](https://github.com/HusteDev/texthue/wiki/Glossary#distance-and-contrast) and whether identity shapes were enabled.
- Any supplied [registry](https://github.com/HusteDev/texthue/wiki/Glossary#registry) and any comparison baseline used for that run.

These inputs travel in the URL itself. Anyone with the link can read the included labels and configuration. To share later edits, generate again and copy a new link.
