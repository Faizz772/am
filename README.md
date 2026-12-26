# Alight Motion 5.0.273.1028425 — Laporan Hasil Bongkaran (.apks)

Repo ini berisi **laporan inventaris hasil analisis file lokal**
`Alight Motion_5.0.273.1028425.apks` di perangkat Android (Termux).
Isi repo hanya ringkasan dan daftar nama file yang dibuat dari proses
tersebut — **tidak berisi APK, kode (.dex), library (.so), shader,
effect, maupun aset aplikasi**.

## Informasi Aplikasi (dari metadata paket)

| Item | Nilai |
|---|---|
| Nama aplikasi | Alight Motion |
| Package name | `com.alightcreative.motion` |
| Version name | `5.0.273.1028425` |
| Version code | `1028425` |
| Min SDK | 24 (Android 7.0) |
| Target SDK | 36 |
| Activity utama | `com.alightcreative.app.motion.activities.main.MainActivity` |

## Struktur Bundle `.apks`

| File di dalam `.apks` | Ukuran (bytes) |
|---|---:|
| `base.apk` | 144.031.274 |
| `split_config.arm64_v8a.apk` | 53.360.271 |
| `split_config.in.apk` | 332.185 |
| `split_config.xxhdpi.apk` | 2.796.270 |

## Hasil Ekstraksi di Perangkat

| Folder hasil ekstrak | Jumlah file |
|---|---:|
| `base` | 3.849 |
| `split_config.arm64_v8a` | 21 |
| `split_config.in` | 6 |
| `split_config.xxhdpi` | 152 |
| **Total** | **4.032 file** (termasuk salinan 4 APK asli) |

## Effect, Preset, Shader

- `assets/effects/`: 702 file
  - 316 file effect XML di folder utama
  - 368 thumbnail di `thumb/`
  - 13 file preset di `presets/`
  - 4 file di `resource/`, 1 file di `textures/`
- Kategori effect pada 316 XML utama: distort 46, color 44,
  tanpa kategori 44, procedural 39, blur 30, 3d 26, transform 25,
  drawing 18, matte 16, opacity 11, repeat 7, text 6, other 3.
- `assets/shaders/`: 26 file (21 `.frag` + 5 `.vert`)
- `assets/shapes/`: 20 file

13 file preset: `blur-presets.xml`, `presets2021a.xml`,
`presets2021b.xml`, `text-presets.xml`, `v1-hexagon-presets.xml`,
`v2-colorandlight -presets.xml`,
`v2-presets-drawing-edge-other-move-transform-partial.xml`,
`v3-3d-presets.xml`, `v3-matte-mask-key-presets.xml`,
`v3-opacity-visibility-presets.xml`, `v4-move-transform-presets.xml`,
`v4-warp-presets.xml`, `v7-procedural-presets.xml`.

## Kurva / Easing

- Tidak ada file data kurva terpisah di dalam bundle.
- Pencarian nama file: 22 file `curve`, 29 file `easing`, 3 file `bezier`.
- Ikon kurva/easing berada di `res/drawable/` (mis. linear, ease-in,
  ease-out, ease-in-out, mirror, asymmetric, separate, straight,
  titik kontrol in/out) dan interpolator Material di
  `res/interpolator-v21/`.
- Jenis easing dari nama ikon: linear, oscillate, bezier
  (ease-in/ease-out/ease-in-out), random, elastic-in, elastic-out,
  repeat, stairstep, bounce-in, bounce-out, jitter, stair-bounce,
  custom.
- Logika easing ada di kode program (.dex) — nama class antara lain
  `com.alightcreative.app.motion.easing.*` dan
  `com.alightcreative.widget.EasingCurveView`.

## Isi Folder `laporan/`

1. `1_daftar_semua_file.txt` — daftar semua file hasil ekstrak + ukuran
2. `2_ringkasan_extensi.txt` — ringkasan per ekstensi dan per folder APK
3. `3_file_berdasarkan_nama_keyword.txt` — hasil cari berdasarkan nama
   file (effect, curve, preset, easing, bezier, shader, anim, keyframe)
4. `4_folder_penting_effect_shader_shapes.txt` — daftar folder penting
5. `5_kata_curve_easing_di_dalam_assets_teks.txt` — file teks yang
   mengandung kata curve/easing/bezier/interpolat

Ekstrak terbanyak: `.xml` 2.597 file, `.webp` 801 file, `.png` 85 file,
`.dex` 12 file, `.so` 16 file, `.mp4` 20 file.

> Seluruh hasil ekstrak utuh (APK, .dex, .so, effect, shader, aset)
> hanya disimpan lokal di perangkat pada folder
> `Download/AlightMotion_5.0.273.1028425_bongkar/` dan tidak diunggah
> ke repo publik ini.


## Analisis mesin (dari dekompilasi DEX)

Laporan tambahan ada di `analisis/`:
- `analisis/rumus_blend_dari_dex.md`: 29 `BlendingMode` → id XML, `usesBackingStore`, shader `com.alightcreative.blend.*`, rumus GLSL, dan `glBlendFunc` eksak (`WzY.P`).
- `analisis/mesin_render_dex.md`: sintesis `SceneRenderingKt`, `SceneElementRenderingKt`, `WzY.P`, `ColorKt`, `KeyableKt`, `CubicBezierEasing`, `EasingUtilsKt`, `ExportParams`, `SceneExporterKt`.

Catatan koreksi: `WzY.j` adalah enum `Normal/Erase`, bukan compositor utama; compositor GL utama ada di `WzY.P`.

Repo ini hanya dokumentasi/inventaris; **tidak ada file aplikasi (`.apk/.dex/.so`) maupun asset aplikasi yang diunggah**.
