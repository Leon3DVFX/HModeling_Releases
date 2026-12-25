# HModeling Tools

[Русский](#русский) · [English](#english)

| Houdini | Platform | HModeling Tools | Download |
| --- | --- | --- | --- |
| 22.0.508 | Windows x64 | 1.5.65 | [SOP_HModelingTools.dll](22.0.508/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Windows x64 | 1.5.65 | [SOP_HModelingTools.dll](22.0.466/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.466/dso/SOP_HModelingTools.so) |
| 22.0.466 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.466/dso/SOP_HModelingTools.dylib) |
| 22.0.429 | Windows x64 | 1.5.65 | [SOP_HModelingTools.dll](22.0.429/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Windows x64 | 1.5.65 | [SOP_HModelingTools.dll](22.0.368/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.368/dso/SOP_HModelingTools.so) |
| 22.0.368 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.368/dso/SOP_HModelingTools.dylib) |

## Русский

Выберите файл для точной сборки Houdini и платформы. На его странице нажмите **Download raw file**. Закройте Houdini, скопируйте файл в `$HOUDINI_USER_PREF_DIR/dso/` и запустите Houdini. Ноды доступны в **SOP → Tab → HModeling Tools**. Справка открывается кнопкой **?** на ноде.

Если сборки Houdini используют общую папку настроек, меняйте плагин при смене версии. Linux требует glibc 2.38+ и `GLIBCXX_3.4.32`. Бинарники macOS рассчитаны на Apple Silicon и указывают macOS 27.2 как минимальную версию. [Контрольные суммы](SHA256SUMS.txt)

### Последние обновления Windows

- **1.5.65** — Рабочий пивот для трансформации незамаскированной части в Sculpt, замкнутый Knife Curve с отдельными бевелами углов в Linear, исправления Rebuild SDF и стабильный поворот альфы Drag Rect через рёбра.
- **1.5.64** — Knife Curve, Rect и Circle с редактируемым превью и сглаженными контурами. Polish сохраняет острые рёбра, а Distortion искажает поверхность по направлению мазка.
- **1.5.63** — Процедурные маски Curvature и AO для полигонального Sculpt, именованные атрибуты и исправленное переключение визуализаторов.
- **1.5.62** — Исправлены отображение полигональной маски и пропуски под острым углом. Добавлен индикатор наличия маски. Панель Sculpt сохраняет размеры при нажатиях Shift.
- **1.5.61** — Carve, стилизованные кисти и альфы, Chipped и Scratches в Noise. Панель Sculpt компактнее и сохраняет размеры при мазке. Ctrl меняет направление эффекта во время Drag Dot и Drag Rect.

## English

Choose the file for your exact Houdini build and platform. Select **Download raw file** on its page. Close Houdini, copy the file into `$HOUDINI_USER_PREF_DIR/dso/`, and restart. Find the nodes under **SOP → Tab → HModeling Tools**. Open a node’s Help with its **?** button.

If Houdini builds share one preferences folder, swap the plugin when switching builds. Linux requires glibc 2.38+ and `GLIBCXX_3.4.32`. The macOS binaries target Apple Silicon and specify macOS 27.2 as their minimum version. [Checksums](SHA256SUMS.txt)

### Latest Windows updates

- **1.5.65** — Working pivot for unmasked polygon Sculpt transforms, closed Knife Curve with per-corner bevels in Linear mode, more reliable Rebuild SDF, and Drag Rect alpha previews that stay aligned across folds.
- **1.5.64** — Knife Curve, Rect and Circle with editable previews and antialiased guides, plus edge-preserving Polish and directional Distortion for polygon Sculpt.
- **1.5.63** — Procedural Curvature and AO masks for polygon Sculpt, named outputs, and improved viewport visualizer switching.
- **1.5.62** — Fixed polygon mask display and gaps at grazing angles. Added a mask presence indicator and kept the Sculpt toolbar stable when tapping Shift.
- **1.5.61** — Carve, stylized brushes and alphas, and Chipped and Scratches in Noise. The compact Sculpt toolbar stays in place during strokes. Ctrl reverses the effect during Drag Dot and Drag Rect.
