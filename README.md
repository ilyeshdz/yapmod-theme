# Yapmod themes

A personal collection of themes for [Yapmod](https://github.com/ilyeshdz/yapmod).

## Black

![Black in Yapin, showing the general channel welcome panel, JetBrains Mono typography, and monochrome action buttons](assets/black-preview.png)

Black pairs an ink-black channel view with graphite sidebars and white accents. Compact desktop channel rows use charcoal on hover and a brighter graphite fill for the current channel. Channel actions appear on hover or keyboard focus, and the composer gains a brighter edge when focused. Navigation feedback is immediate, with short panel and sheet transitions. JetBrains Mono runs throughout the interface. Server logos, avatars, emoji, and shared media keep their original colors.

### Install

1. In Yapmod, open **Themes → Add Theme → Collection**.
2. Paste the collection URL and select **Add Collection**.

   ```text
   https://raw.githubusercontent.com/ilyeshdz/yapmod-theme/theme-dist/index.json
   ```

3. Expand **ilyeshdz themes**, install **Black**, and enable it.

For **Add Theme → URL**, use the [standalone stylesheet](https://raw.githubusercontent.com/ilyeshdz/yapmod-theme/theme-dist/themes/black.theme.css). On legacy Yapmod, import the **themes/black** folder instead.

### Theme source

Each directory under [themes/](themes/) is a standalone Yapmod theme package. For Black, [manifest.json](themes/black/manifest.json) declares its identity and dark mode, and [theme.css](themes/black/theme.css) defines the palette, font and control styles. The font loads from Google Fonts’ asset host, with a local monospace fallback.

Black is available for [personal, non-commercial use](themes/black/LICENSE). Redistribution requires permission.

## Discord Black

Discord Black adapts the black Discord interface shown in the reference screenshots: a near-black server and channel frame, graphite hover and selection states, Discord blue highlights, compact channel rows, and a familiar sans-serif font stack. Yapin keeps its own layout and content; this theme styles its existing interface.

Install it from the **ilyeshdz themes** collection described above, then enable **Discord Black**. For **Add Theme → URL**, use the [standalone stylesheet](https://raw.githubusercontent.com/ilyeshdz/yapmod-theme/theme-dist/themes/discord-black.theme.css). The source package lives in [themes/discord-black/](themes/discord-black/), where [manifest.json](themes/discord-black/manifest.json) declares the theme and [theme.css](themes/discord-black/theme.css) defines its styles.

Discord Black is available for [personal, non-commercial use](themes/discord-black/LICENSE). Discord is a trademark of Discord Inc.; this theme is an independent visual adaptation and is not affiliated with Discord Inc.
