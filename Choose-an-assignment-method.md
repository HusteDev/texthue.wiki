### The same username appears in three apps

Resolve the username independently in each app. With the same input, algorithm, settings, and [theme](https://github.com/HusteDev/texthue/wiki/Glossary#theme-and-role), the badge has the same fill in all three places. Use the light theme’s `fill` for its background and `onFill` for the lettering, or take both roles from the dark theme.

![Two usernames keep their colors across chat, task tracking, and scheduling](https://raw.githubusercontent.com/HusteDev/texthue/main/docs/assets/gallery.svg)

### Several chart series look alike

Assign the visible series together. The [resolver](https://github.com/HusteDev/texthue/wiki/Glossary#resolver) can move their colors farther apart because it knows which labels share the chart. Reordering the same set preserves the assignments. Changing the set can move an existing series.

### A new series must preserve last week’s colors

Save the [resolver](https://github.com/HusteDev/texthue/wiki/Glossary#resolver) configuration and the [registry](https://github.com/HusteDev/texthue/wiki/Glossary#registry) after assignment. Reload both, pass the saved placements as [pins](https://github.com/HusteDev/texthue/wiki/Glossary#pinned-placements), and assign the updated collection. Save the new registry for the next run. [Registry walkthrough with code](https://github.com/HusteDev/texthue/wiki/Palette-workflows#restore-a-registry-and-add-a-label)

Compare the three methods side by side in [[Read the palette inspector]].
