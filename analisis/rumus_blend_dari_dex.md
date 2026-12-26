# Pemetaan BlendingMode DEX → Rumus Shader XML

Sumber: `SceneRenderingKt.java`, `SceneElementRenderingKt.java`, `BlendingMode.java` (hasil decompile `jadx` 1.5.7), dan 24 file `blend-*.xml`.

## Mekanisme render

- `SceneElementRenderingKt.renderWithEffectsInternal`: blending selain `NORMAL`/`SCREEN` diproses lewat **effect shader** `BlendingMode.getBlendEffect()` (bukan `glBlendFunc`).
- `BlendingMode.getUsesBackingStore() == true` berarti layer masuk ke **backing store** (framebuffer komposisi sebelum layer) agar shader bisa membaca `comp` = hasil komposisi di bawahnya.
- Jika layer punya `opacity < 1` DAN memakai blend effect, render dilakukan **dua pass**: pass 1 menggambar layer dengan `BlendingMode.NORMAL` pada `opacity`; pass 2 menjalankan blend effect dengan `opacity = 0` pada `BlendingMode.NORMAL`.
- `NORMAL` dan `SCREEN` memiliki `usesBackingStore=false`, `blendEffect=null` → keduanya ditangani langsung oleh compositor GL `WzY.P`, bukan oleh `blend-*.xml` (`WzY.j` hanya enum `Normal`/`Erase`).
- `MASK`, `CLIPPING_MASK`, `EXCLUDE` juga `usesBackingStore=false`, `blendEffect=null`, tetapi menjadi penanda alur clipping/mask di `SceneRenderingKt` dan kasus khusus di `WzY.P`.
- Pemetaan `glBlendFunc` eksak dari `WzY.P` + `WzY.P$n`:
  - `NORMAL` / 24 mode backing-store: `glBlendFunc(1, 771)` = `GL_ONE, GL_ONE_MINUS_SRC_ALPHA`, `glBlendEquation(32774)` = `GL_FUNC_ADD` (premultiplied alpha).
  - `SCREEN`: `glBlendFunc(1, 769)` = `GL_ONE, GL_DST_COLOR`.
  - `CLIPPING_MASK`: `glBlendFunc(772, 771)` = `GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA`, alpha `0.0f`.
  - `MASK`: jika `targetHasAlpha` `glBlendFunc(0, 771)` = `GL_ZERO, GL_ONE_MINUS_SRC_ALPHA`; selain itu checkerboard `Fl.render(..., scene.background)`.
  - `EXCLUDE`: jika `targetHasAlpha` `glBlendFunc(0, 770)` = `GL_ZERO, GL_ONE_MINUS_DST_COLOR`; selain itu `R6.render(..., scene.background)`.
- Variabel shader: `texColor` = warna layer atas (`inputImg`), `compColor` = warna komposisi di bawahnya (`comp`), `top = texColor.rgb`, `bot = compColor.rgb * texColor.a`, alpha output hampir selalu `texColor.a`.
- `smoothstep(0.5, 0.5, x)` pada shader AM berperilaku seperti `step(0.5, x)` (pemilih cabang).

## Tabel enum → effect → rumus

| Enum | ordinal | id | usesBackingStore | blendEffect (DEX) | rumus `result` / output |
|---|---:|---|---|---|---|
| `NORMAL` | 0 | `normal` | false | — | (compositor langsung) |
| `MULTIPLY` | 1 | `multiply` | true | `com.alightcreative.blend.colormultiply` | `backgrnd = white*(1-compColor.a) + compColor*compColor.a; out = texColor * backgrnd` |
| `SCREEN` | 2 | `screen` | false | — | (compositor langsung) |
| `MASK` | 3 | `mask` | false | — | (compositor langsung) |
| `CLIPPING_MASK` | 4 | `clipping-mask` | false | — | (compositor langsung) |
| `EXCLUDE` | 5 | `exclude` | false | — | (compositor langsung) |
| `DIFF` | 6 | `diff` | true | `com.alightcreative.blend.diff` | `abs(compColor.rgb*texColor.a - texColor.rgb)`; alpha = `texColor.a` |
| `EXCLUSION` | 7 | `exclusion` | true | `com.alightcreative.blend.exclusion` | `0.5 - 2.*(bot-0.5)*(top-0.5);`; alpha = `texColor.a` |
| `LIGHTEN` | 8 | `lighten` | true | `com.alightcreative.blend.lighten` | `max(top,bot);`; alpha = `texColor.a` |
| `DARKEN` | 9 | `darken` | true | `com.alightcreative.blend.darken` | `min(top,bot);`; alpha = `texColor.a` |
| `LIGHTER_COLOR` | 10 | `lighter-color` | true | `com.alightcreative.blend.lightercolor` | `length(luminanceWeighting * top) > length(luminanceWeighting * bot) ? top : bot;`; alpha = `texColor.a` |
| `DARKER_COLOR` | 11 | `darker-color` | true | `com.alightcreative.blend.darkercolor` | `length(luminanceWeighting * top) > length(luminanceWeighting * bot) ? bot : top;`; alpha = `texColor.a` |
| `COLOR_BURN` | 12 | `color-burn` | true | `com.alightcreative.blend.colorburn` | `1. - (1.-bot) / top;`; alpha = `texColor.a` |
| `LINEAR_BURN` | 13 | `linear-burn` | true | `com.alightcreative.blend.linearburn` | `top + bot - 1.;`; alpha = `texColor.a` |
| `COLOR_DODGE` | 14 | `color-dodge` | true | `com.alightcreative.blend.colordodge` | `bot / (1. - top);`; alpha = `texColor.a` |
| `LINEAR_DODGE` | 15 | `linear-dodge` | true | `com.alightcreative.blend.lineardodge` | `bot + top;`; alpha = `texColor.a` |
| `OVERLAY` | 16 | `overlay` | true | `com.alightcreative.blend.overlay` | `t * (1. - (1.-2.*(bot-0.5)) * (1.-top)) + (1.-t) * ((2.*bot) * top);`; alpha = `texColor.a` |
| `SOFT_LIGHT` | 17 | `soft-light` | true | `com.alightcreative.blend.softlight` | `t * (1. - (1.-bot) * (1.-(top-0.5))) + (1.-t) * (bot * (top+0.5));`; alpha = `texColor.a` |
| `HARD_LIGHT` | 18 | `hard-light` | true | `com.alightcreative.blend.hardlight` | `t * (1. - (1.-bot) * (1.-2.*(top-0.5))) + (1.-t) * (bot * (2.*top));`; alpha = `texColor.a` |
| `SOFT_OVERLAY` | 19 | `soft-overlay` | true | `com.alightcreative.blend.softoverlay` | `t * (1. - (1.-bot) * (1.-(top-0.5))) + (1.-t) * (bot * (top+0.5));`; alpha = `texColor.a` |
| `VIVID_LIGHT` | 20 | `vivid-light` | true | `com.alightcreative.blend.vividlight` | `t * (1. - (1.-bot) * (2.*(top-0.5))) + (1.-t) * (bot * (1.-2.*top));`; alpha = `texColor.a` |
| `LINEAR_LIGHT` | 21 | `linear-light` | true | `com.alightcreative.blend.linearlight` | `t * (bot + 2.*(top-0.5)) + (1.-t) * (bot + 2.*top - 1.) ;`; alpha = `texColor.a` |
| `PIN_LIGHT` | 22 | `pin-light` | true | `com.alightcreative.blend.pinlight` | `t * (max(bot,2.*(top-0.5))) + (1.-t) * (min(bot,2.*top));`; alpha = `texColor.a` |
| `HUE` | 23 | `hue` | true | `com.alightcreative.blend.hue` | `hsv2rgb(vec3(rgb2hsv(top).r, rgb2hsv(bot).gb));`; alpha = `texColor.a` |
| `SATURATION` | 24 | `saturation` | true | `com.alightcreative.blend.saturation` | `hsv2rgb(vec3(bot_hsv.r, rgb2hsv(top).g, bot_hsv.b));`; alpha = `texColor.a` |
| `COLOR` | 25 | `color` | true | `com.alightcreative.blend.color` | `vec3( (bot * rgb2yuv).r, (top * rgb2yuv).gb) * yuv2rgb;`; alpha = `texColor.a` |
| `LUMINANCE` | 26 | `luminance` | true | `com.alightcreative.blend.luminance` | `vec3( (top * rgb2yuv).r, (bot * rgb2yuv).gb) * yuv2rgb;`; alpha = `texColor.a` |
| `SUBTRACT` | 27 | `subtract` | true | `com.alightcreative.blend.subtract` | `bot - top;`; alpha = `texColor.a` |
| `DIVIDE` | 28 | `divide` | true | `com.alightcreative.blend.divide` | `bot / top;`; alpha = `texColor.a` |

## Catatan preservasi warna

- `colormultiply` berbeda dari 23 blend lain: `bot` tidak dikalikan `texColor.a`; latar dikomposit ke putih dulu lalu dikalikan `texColor` utuh, sehingga alpha = `texColor.a * backgrnd.a`.
- `hue`/`saturation`/`color`/`luminance` memakai konversi HSV atau matriks YUV `rgb2yuv`/`yuv2rgb` yang tercantum persis di XML.
