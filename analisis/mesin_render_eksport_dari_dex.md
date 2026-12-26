# Mesin Render, Easing, dan Export Alight Motion 5.0.273.1028425 (dari DEX)

Analisis ini merangkum hasil dekompilasi `classes.dex` sampai `classes10.dex` dari `base.apk`, dikaitkan dengan `assets/effects/*.xml` dan `assets/shaders/*`. Fokusnya adalah rumus dan urutan yang dipakai AM ori, bukan dugaan visual.

Semua referensi kelas berasal dari `/data/data/com.termux/files/home/am_internal/decompiled/sources/`. Nomor baris mengacu ke file hasil `jadx --single-class ... --no-res --show-bad-code --no-debug-info`.

## 1. Peta Eksekusi Tingkat Tinggi

```text
Scene + ExportParams + SceneSelection
  -> SceneRenderingKt.renderWithGpu(...)
     -> hitung waktu frame & matrix kamera (adjustMatrix)
     -> clear background (clearBackground)
     -> filter & sort elemen (getClippingMask, MASK/EXCLUDE, sortByZ)
     -> backCache / frontCache (KH.n)
     -> loop elemen dalam rentang [startTime, endTime)
        -> SceneElementRenderingKt.renderWithEffectsInternal(...)
           -> s4.j.n(...) = WzY.P.nY(...) = beginLayer
           -> WzY.P.nY: push state, clear COLOR+STENCIL, pilih blending
           -> jalankan ShaderGroup dari efek XML (pass 1..N)
           -> WzY.P: pop state/restore
     -> composite akhir ke framebuffer / encoder
  -> SceneExporterKt / SceneExporterSuspendKt -> MediaCodec (AVC/HEVC + AAC)
```

Titik masuk render utama adalah `SceneRenderingKt.renderWithGpu(final Scene scene, HI0.Q contentResolver, ... KH gctx, cA cAVar, Map<Long, ? extends Z> overrideVideoTextures, final RenderMode renderMode, SceneSelection selection, ... ExportParams exportParams, cBL.j watermarkOptions, boolean z5, nKE userPreviewMode)`.

## 2. Background, Warna, dan Premultiplied Alpha

`ColorKt.premultiply(SolidColor)` (`ColorKt.java:125`) mengalikan kanal warna dengan alpha:

```kotlin
SolidColor(r * a, g * a, b * a, a)
```

`ColorKt.toInt(SolidColor)` (`ColorKt.java:211`) tetap memakai RGB straight untuk `android.graphics.Paint`:

```kotlin
Color.argb((a * 255).toInt(), (r * 255).toInt(), (g * 255).toInt(), (b * 255).toInt())
```

Jalur GL memakai warna premultiplied, terbukti dari `ColorKt.premultiply` yang dipanggil saat merender gradien di `WzY.P`, dan dari konstanta blend default `glBlendFunc(GL_ONE, GL_ONE_MINUS_SRC_ALPHA)`.

`SceneRenderingKt.renderWithGpu$lambda$40$clearBackground`:
- Debug/overlay: `glClearColor(0.25f, 0.0f, 0.0f, 0.25f)` lalu `glClear(17408)`.
- `l2 != null`: `glClearColor(0.0f, 0.0f, 0.0f, 0.0f)` lalu `glClear(17408)`.
- `z4 && solidColor.getA() < 1.0f`: clear hitam alpha 1, lalu gambar background dengan skala `fIk`, `fHI`, `f5 = 1.0f / fIk`.
- `opaque = true` pada `ExportParams` video membuat background final bersifat opak; `ExportParams` gambar memakai `opaque = compressFormat != PNG`, sehingga PNG dapat mempertahankan alpha.

Konstanta GL yang muncul di `WzY.P`:
- `3042` = `GL_BLEND`
- `2960` = `GL_SCISSOR_TEST`
- `32774` = `GL_FUNC_ADD`
- `17408` = `GL_COLOR_BUFFER_BIT | GL_STENCIL_BUFFER_BIT`
- `0` = `GL_ZERO`, `1` = `GL_ONE`, `769` = `GL_DST_COLOR`, `770` = `GL_ONE_MINUS_DST_COLOR`, `771` = `GL_ONE_MINUS_SRC_ALPHA`, `772` = `GL_SRC_ALPHA`

## 3. Transformasi Kamera dan Urutan Layer

`renderWithGpu$lambda$40$adjustMatrix(KH kh, float f3, float f4, P p2, Rectangle rectangle)` (`SceneRenderingKt.java:1540`):
- Skala dasar: `sx = kh.Ik() / rectangle.getWidth()`, `sy = kh.HI() / rectangle.getHeight()`.
- Jika `renderDepth > 1`, pakai `sx` dan `sy` non-uniform.
- Jika tidak, pakai skala uniform `min(sx, sy)` (atau skala terpilih sesuai cabang) sehingga aspek tidak terdistorsi.
- Translasi: `tx = (-rectangle.getLeft() / width) * kh.Ik()`, `ty = (-rectangle.getTop() / height) * kh.HI()`.
- Terapkan lewat `p2.hRu(matrix)`.

Pemilihan dan sorting layer (`SceneRenderingKt.java:499`):
- `blendingMode == null` dinormalisasi ke `BlendingMode.NORMAL`.
- `z11 = (blendingMode == MASK || blendingMode == EXCLUDE)`.
- Filter: `if (l2 != null || !sceneElement10.getClippingMask()) arrayList3.add(obj2)`.
- Jika `z11`, elemen terakhir dipisahkan: `dropLast(arrayList3, 1) + last`, lalu keduanya diurutkan terpisah agar `MASK`/`EXCLUDE` memproses komposisi di bawahnya.
- Jika bukan `z11`, seluruh daftar diurutkan dengan `renderWithGpu$lambda$40$sortByZ(arrayList3, i21, scene)`.

Backing/front compositing (`SceneRenderingKt.java:720`):
- `gctx.qie(p3.Mx(), "backCache")` dan `gctx.qie(p3.Mx(), "frontCache")`.
- `KH.n(..., selection.getDirectSelection())` membawa dua cache tersebut.
- Sebelum loop depan: `p2.o(); kh.o(); p2.az(); p2.o();`, `glClearColor(0,0,0,0)`, `glClear(17408)`, lalu iterasi `list2` dengan filter `op.SOLO` dan `sceneSelection.isElementSelected(...)`.

Loop frame (`SceneRenderingKt.java:1233`):
- Lewati elemen di luar `[getStartTime(), getEndTime())`.
- Waktu lokal dinormalisasi `(i16 - start) / (end - start)`.
- Render tiap elemen lewat lambda `renderWithGpu$lambda$40$lambda$32`.

## 4. beginLayer dan Blending di `WzY.P`

Antarmuka `s4.j.n(...)` didefinisikan di `WzY/s4.java` sebagai default `beginLayer` dengan parameter:
`layerBounds`, `layerTransform`, `layerPrevTransform`, `layerEffects`, `blendingMode`, `layerAlpha`, `edgeDecorations`, `overdrawScale`. Nilai default: `BlendingMode.NORMAL`, `alpha = 1.0f`, `Transform.IDENTITY`, `Rectangle.EMPTY`, `Vector2D.ONE`.

Implementasinya ada di `WzY.P.nY(...)` (`WzY/P.java:1141`):
1. Cek clip, panggil `o()`, push state `this.nY.t(this.g)`, `HI(true)`, `WPU(list)`, `Ik(rectangle)`, `Z(transform)`, `az(blendingMode)`, `r(transform2)`, `ck(f3)`, `S(vector2D)`, `ty(list2)`.
2. Alokasi texture layer: `g9sVarQie = this.f141n.qie(eWT(), "beginLayer")`.
3. `glColorMask(true, true, true, true)`, `glDisable(GL_BLEND)`, `glDisable(GL_SCISSOR_TEST)`, `glClearColor(0,0,0,0)`, `glClearStencil(0)`, `glClear(COLOR | STENCIL)`, `glEnable(GL_BLEND)`, `az()`.

Pemilihan blend ada di `WzY/P.java:1047` lewat `n.$EnumSwitchMapping$1[blendingModeN.ordinal()]` yang dipetakan di `WzY/P_n.java`:

| Mode | Switch | Operasi GL / Renderer |
|---|---:|---|
| `NORMAL` | default | `Mf.t(kh).render(..., fNr)`, `glBlendFunc(1, 771)` = `GL_ONE, GL_ONE_MINUS_SRC_ALPHA`, `glBlendEquation(32774)` |
| 24 mode `usesBackingStore=true` | default | shader `com.alightcreative.blend.*` membaca `comp` (komposisi bawah), tetap memakai blend premultiplied |
| `SCREEN` | 1 | `glBlendFunc(1, 769)` = `GL_ONE, GL_DST_COLOR` |
| `CLIPPING_MASK` | 2 | `glBlendFunc(772, 771)` = `GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA`, alpha `0.0f` |
| `MASK` | 3 | jika `targetHasAlpha`: `glBlendFunc(0, 771)` = `GL_ZERO, GL_ONE_MINUS_SRC_ALPHA`; selain itu checkerboard `Fl.render(..., scene.background)` |
| `EXCLUDE` | 4 | jika `targetHasAlpha`: `glBlendFunc(0, 770)` = `GL_ZERO, GL_ONE_MINUS_DST_COLOR`; selain itu `R6.render(..., scene.background)` |

Mode erase internal (`WzY.P.k(...)`): `glBlendFunc(0, 771)` = `GL_ZERO, GL_ONE_MINUS_SRC_ALPHA` bila `z3`, selain itu `(1, 771)`, dengan `glBlendEquation(32774)`.

Important: `SCREEN`, `MASK`, `CLIPPING_MASK`, `EXCLUDE` memiliki `usesBackingStore=false` dan `blendEffect=null`. 24 mode lainnya memakai backing store dan shader blend, bukan `glBlendFunc` khusus.

Daftar lengkap 29 mode, ordinal, id XML, `usesBackingStore`, `blendEffect`, dan rumus shader ada di `rumus_blend_dari_dex.md`. Ciri khas rumus:
- 23 shader blend menghitung `top = texColor.rgb`, `bot = compColor.rgb * texColor.a`, lalu fungsi `blend(bot, top)`, dengan alpha akhir `texColor.a`.
- `colormultiply` berbeda: `backgrnd = white * (1 - compColor.a) + compColor * compColor.a`, `out = texColor * backgrnd`, alpha `texColor.a * backgrnd.a`.
- `smoothstep(0.5, 0.5, x)` secara efektif sama dengan `step(0.5, x)`.

## 5. Opacity pada Layer dengan Blend Effect

`SceneElementRenderingKt.renderWithEffectsInternal(...)` (`SceneElementRenderingKt.java:299`):
- Return lebih awal bila elemen `hidden`.
- Menandai seleksi edit: `s4Var2.qie(sceneSelection.isElementSelected(...) && renderEnvironment.getEditMode() == 2131362614)`.
- Mencari `com.alightcreative.effects.timequant` di `visualEffects.values()` yang tidak hidden.
- Memanggil `s4.j.n(...)` / `beginLayer`.
- Jika `blendingMode` bukan `NORMAL` dan bukan `SCREEN`, efek diambil dari `BlendingMode.getBlendEffect()` dan dijalankan sebagai shader effect, bukan langsung `glBlendFunc`.
- Jika `opacity < 1` DAN memakai blend effect, Applied sebagai dua pass:
  1. Pass 1: gambar layer dengan `BlendingMode.NORMAL` pada `opacity` tersebut.
  2. Pass 2: jalankan blend effect dengan `opacity = 0` dan `BlendingMode.NORMAL`, sehingga efek membaca hasil pass 1 terhadap komposisi bawah tanpa menggandakan alpha.

Ini menjelaskan mengapa mengubah opacity pada mode `Overlay`/`Multiply` tidak sama dengan sekadar mengalikan `layerAlpha` sebelum `glBlendFunc`.

## 6. Pemuatan Effect XML dan ShaderGroup

`VisualEffectKt.loadVisualEffects` (`VisualEffectKt.java:1072`) membaca seluruh `*.xml` dari folder `assets/effects` (`context.getAssets().list(str2)`), mengurutkan nama file, lalu memanggil `VisualEffectParserKt.visualEffectFromXml(text, uri, fux)`.
- Tanda tangan efek dihitung dari SHA-256 string `"AMVESIG"` + isi XML setelah menghapus karakter di luar `[A-Za-z,0-9(){}_.+\]\[\-*@#$=]`.
- Duplikat `id` memicu `IllegalStateException("Duplicate effect id: '...'")`.
- `visualEffectById(String)` menjadi lookup utama saat render.

`VisualEffect` (`VisualEffect.java:30`) memuat field: `id`, `name`, `desc`, `parameters` (`List<UserParameter>`), `localizedStrings`, `shaderGroups` (`Map<Integer, ShaderGroup>`), `scripts` (`List<ACScript>`), `passes` (`List<EffectRenderPass>`), `uri`, `type`, `internal`, `deprecated`, `experimental`, `packagedPresets`, `categoryId`, `tags`, `affinity`, `categories`, `thumbnail`, `backgroundImage`, `iterCount`, `iterParam`, `hasOverdaw`, `maxOverdraw`, `autoTransform`.

Artinya file `blend-*.xml` adalah efek kelas satu yang dipping lewat jalur yang sama dengan efek visual lain, bukan kode khusus di compositor.

## 7. Keyframe, Easing, dan Interval Waktu

`Easing` (`Easing.java`) adalah antarmuka `float interpolate(float t)`.

`KeyableKt.valueAtTime(Keyable<T>, float)` (`KeyableKt.java:965`):
```kotlin
val before = closestBeforeTime(keyable, t)
val after  = closestAfterTime(keyable, t)
if (before != null && after != null && before !== after && after.time - before.time != 0f) {
    val u = (t - before.time) / (after.time - before.time)
    return keyable.interp(before.value, after.value, after.easing.interpolate(u))
}
return before?.value ?: after?.value ?: error(...)
```

Aturan penting: easing disimpan pada **keyframe setelah** interval (`after.easing`), bukan pada keyframe sebelum.

`KeyableKt.valueAtTime(Keyable<T>, AnimatorEnvironment)` (`KeyableKt.java:992`) menjalankan rumus yang sama pada `env.getTime()`, lalu menerapkan setiap `Animator` secara berurutan: `value = animator.animate(value, env)`.

`KeyableKt.sceneTimeFromLocalTime(SceneElement, float)` (`KeyableKt.java:703`):
```kotlin
(startTime + (endTime - startTime) * localFraction).toInt()
```

Grammar string easing dari `EasingUtilsKt.easingFromSerializedString(String, boolean)` (`EasingUtilsKt.java:22`):
- `linear` -> `LinearEasing.INSTANCE`
- `cubicBezier p1x p1y p2x p2y` -> `CubicBezierEasing`
- `elastic a b c d` -> `ElasticEasing`
- `bounce a b` -> `BounceEasing(firstStepLength, bounciness)`
- `cyclic a b c d e` -> `CyclicEasing`
- `random a b c` atau `random a b c d e f` -> `RandomEasing`
- `step a b` -> `StepEasing`
- `elasticStep a b` -> `ElasticStepEasing`
- `reverse <easing>` -> `ReversedEasing`
- `local <easing>` -> dipanggil ulang dengan token pertama dibuang bila `isImported = true`

String yang tidak dikenal mengembalikan `null`. Preset di `assets/effects/presets/*.xml` memakai `cubicBezier ...`, `local cubicBezier ...`, dan `cyclic ...`, sesuai grammar ini.

`CubicBezierEasing.java`:
- Preset: `EASE_IN = (0.42f, 0, 1, 1)`, `EASE_OUT = (0, 0, 0.58f, 1)`, `EASE_IN_OUT = (0.42f, 0, 0.58f, 1)`.
- Koefisien: `a = 1 - 3*p2x + 3*p1x`, `b = 3*p2x - 6*p1x`, `c = 3*p1x`; `calcBezier(t, a1, a2) = ((a*t + b)*t + c)*t`; `getSlope = 3*a*t^2 + 2*b*t + c`.
- `interpolate(t)`:
  - `p1x == p1y && p2x == p2y` -> return `t`.
  - `t >= 0` -> `calcBezier(getTForX(t), p1y, p2y)`, dengan `getTForX` Newton-Raphson dan clamp `p1x <= 0.95f`, `p2x >= 0.05f`.
  - `t < 0` -> ekstrapolasi tangen linear dari `0.0f` ke `0.01f`: `t * (calcBezier(getTForX(0.01f), p1y, p2y) - calcBezier(getTForX(0.0f), p1y, p2y)) / 0.01f`.
- `serializeToString()` = `"cubicBezier " + p1x + " " + p1y + " " + p2x + " " + p2y`.
- `split(t)` memakai De Casteljau pada parameter `getTForX(t)`.

`BounceEasing.java:108` (`bounce a b`):
```kotlin
val f2 = firstStepLength
val f3 = t + f2 / 2f
// perhitungan pantulan dengan f2 dan bounciness
```

## 8. Export

`ExportParams.java` berisi: `width`, `height`, `audioBitrate`, `videoBitrate`, `idrInterval`, `fphs`, `format`, `audio`, `video`, `startFrame`, `endFrame`, `videoMime`, `audioMime`, `audioSampleRate`, `audioChannelCount`, `startOfNoWatermarkPeriod`, `durationOfNoWatermarkPeriod`, `imageQuality`, `opaque`.

`SceneExporterKt` (`classes4.dex`) membangun `exportParamsVideo` dengan `opaque = true`, `idrInterval = 2`, `videoMime = videoEncoding.getMime()`, `audioMime = MimeTypes.AUDIO_AAC`, dan tinggi dibulatkan genap `height = iO + (iO % 2)`. `exportParamsImage` memakai `opaque = compressFormat != PNG`.

`VideoEncoding` (`classes.dex`) memiliki dua nilai: `AVC` dan `HEVC`, masing-masing dengan `getMime()`.

`ExportOutcome` (`ExportOutcome.java`) = `data class ExportOutcome(peakMediaUsage: qz?, error: Throwable?)`.

Tidak ada field `colorSpace`, `gamma`, `sRGB`, `ACES`, atau `hdr` di `ExportParams`, `RenderEnvironment`, maupun `RenderEnvironmentImpl`. Selama ini tidak ditemukan bukti color management tambahan di jalur ini, sehingga warna diperlakukan sebagai RGBA 8-bit straight pada input XML dan premultiplied pada compositing GL.

## 9. Ringkasan untuk Replikasi

1. Pakai timebase frame (`fphs`), rentang `[startFrame, endFrame)`, dan normalisasi waktu lokal per elemen persis seperti `SceneRenderingKt`.
2. Terapkan easing pada **keyframe setelah** interval memakai `KeyableKt.valueAtTime`, lalu jalankan animator berurutan.
3. Parse string easing dengan grammar `EasingUtilsKt`; `cubicBezier` harus memakai Newton-Raphson + tangenLinear untuk `t < 0`, bukan sekadar `pow` atau lookup.
4. Compositing GL memakai premultiplied alpha; default `glBlendFunc(GL_ONE, GL_ONE_MINUS_SRC_ALPHA)`.
5. `SCREEN` = `(GL_ONE, GL_DST_COLOR)`; `CLIPPING_MASK` = `(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)` alpha 0; `MASK` = `(GL_ZERO, GL_ONE_MINUS_SRC_ALPHA)` bila target punya alpha; `EXCLUDE` = `(GL_ZERO, GL_ONE_MINUS_DST_COLOR)` bila target punya alpha.
6. 24 mode blend lain wajib dieksekusi sebagai shader EffectRenderPass dengan input `texColor` (layer) dan `compColor` (komposisi bawah), bukan `glBlendFunc`. Rumus lengkap ada di `rumus_blend_dari_dex.md`.
7. Opacity < 1 pada mode blend ber-backing store wajib two-pass: layer NORMAL ber-opacity, lalu blend effect dengan opacity 0.
8. `MASK`/`EXCLUDE` pada layer terakhir memerlukan pemisahan `dropLast(...)` + last agar hanya menimpa komposisi di bawahnya.

## 10. Sumber Dekompilasi

Batch dan log ada di `/data/data/com.termux/files/home/am_internal/`:
- `batch1.log`, `batch2.log`, `batch3.log`, `batch4.log`
- `dex/classes.dex` sampai `dex/classes10.dex`
- `decompiled/sources/...`

Perintah per kelas:
```sh
jadx --single-class <fqcn> --single-class-output <out.java> \
  --no-res --show-bad-code --no-debug-info dex/<dex>
```
