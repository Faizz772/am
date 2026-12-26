# Analisis Lokal Alight Motion 5.0.273.1028425

Sumber: `/storage/emulated/0/Download/AlightMotion_5.0.273.1028425_bongkar/base`

## Ringkasan Effect
- Total file effect XML: **315**
- Total parameter (semua effect): **2862**

### Kategori
| Kategori | Jumlah |
|---|---:|
| distort | 46 |
| (tanpa) | 44 |
| color | 44 |
| procedural | 39 |
| blur | 30 |
| 3d | 26 |
| transform | 25 |
| drawing | 18 |
| matte | 16 |
| opacity | 11 |
| repeat | 7 |
| text | 6 |
| other | 3 |

### Tipe Parameter
| Tipe | Jumlah |
|---|---:|
| spinner | 1279 |
| texture | 384 |
| slider | 285 |
| switch | 232 |
| color | 220 |
| point | 194 |
| selector | 188 |
| xyz | 40 |
| orient | 24 |
| hue-disc | 13 |
| float | 3 |

### Tag Teratas
| Tag | Jumlah |
|---|---:|
| raster | 178 |
| membersOnly | 68 |
| color | 38 |
| distort | 33 |
| procedural | 28 |
| auto | 27 |
| blur | 26 |
| lighting | 25 |
| 3d | 24 |
| random | 24 |
| propAdjust | 24 |
| glitch | 20 |
| transform | 18 |
| shape | 16 |
| drawing | 16 |
| matte | 14 |
| essentials | 14 |
| geometric | 13 |
| fractal | 12 |
| edge | 12 |
| fun | 11 |
| parenting | 11 |
| opacity | 11 |
| visibility | 11 |
| mask | 10 |

## Dokumen dari dekompilasi DEX
- `rumus_blend_dari_dex.md`: pemetaan 29 `BlendingMode` ke id XML, `usesBackingStore`, shader `com.alightcreative.blend.*`, serta rumus GLSL dan `glBlendFunc` eksak (`WzY.P`).
- `mesin_render_eksport_dari_dex.md`: sintesis `SceneRenderingKt`, `SceneElementRenderingKt`, `WzY.P`, `ColorKt`, `KeyableKt`, `CubicBezierEasing`, `EasingUtilsKt`, `ExportParams`, `SceneExporterKt`.

Catatan koreksi: `WzY.j` adalah enum `Normal/Erase`, bukan compositor utama; compositor GL utama ada di `WzY.P`.

## Catatan
- `daftar_effect.csv`: satu baris per effect (id, kategori, tag, param, shader/pass/script).
- `parameter_effect.csv`: satu baris per parameter effect (default/min/max/step/choices).
- `preset_ringkasan.md`: ringkasan preset XML (effect yang dipakai + keyframe/easing).
- `kurva_easing_ringkasan.md`: ringkasan aset terkait kurva/easing yang ditemukan di bundle.
- Ini analisis statis dari file yang sudah diekstrak; nama internal banyak yang ter-obfuscate (`WzY.P*`, dll).
