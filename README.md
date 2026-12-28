# HModeling Tools

[Русский](#русский) · [English](#english)

| Houdini | Platform | HModeling Tools | Download |
| --- | --- | --- | --- |
| 22.0.508 | Windows x64 | 1.6.3 | [SOP_HModelingTools.dll](22.0.508/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Windows x64 | 1.6.3 | [SOP_HModelingTools.dll](22.0.466/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.466/dso/SOP_HModelingTools.so) |
| 22.0.466 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.466/dso/SOP_HModelingTools.dylib) |
| 22.0.429 | Windows x64 | 1.6.3 | [SOP_HModelingTools.dll](22.0.429/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Windows x64 | 1.6.3 | [SOP_HModelingTools.dll](22.0.368/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.368/dso/SOP_HModelingTools.so) |
| 22.0.368 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.368/dso/SOP_HModelingTools.dylib) |

## Русский

Выберите файл для точной сборки Houdini и платформы. На его странице нажмите **Download raw file**. Закройте Houdini, скопируйте файл в `$HOUDINI_USER_PREF_DIR/dso/` и запустите Houdini. Ноды доступны в **SOP → Tab → HModeling Tools**. Справка открывается кнопкой **?** на ноде.

Если сборки Houdini используют общую папку настроек, меняйте плагин при смене версии. Linux требует glibc 2.38+ и `GLIBCXX_3.4.32`. Бинарники macOS рассчитаны на Apple Silicon и указывают macOS 27.2 как минимальную версию. [Контрольные суммы](SHA256SUMS.txt)

### Последние обновления Windows

- **1.6.3** — Skin в Edit Poly строит поверхность по 2–256 сплайновым профилям. Стрелка на маркере разворачивает профиль, −/+ сдвигают его на одну позицию, а перетаскивание меняет профили местами. Skin доступен через API и MCP.
- **1.6.2** — В Edit Poly Ctrl+D копирует весь сплайн по выбранной точке, сегменту или примитиву. Shift+D повторяет дублирование с трансформацией. Копия выделяется в текущем режиме. Обе операции доступны через API и MCP.
- **1.6.1** — Separate в Edit Poly размыкает контуры или делит открытые сплайны по выбранным точкам и сразу выделяет новые концы. Один вызов — один Undo. Доступно в маркине, API и MCP. Лента маркина проходит поверх пунктов и привязывается к активному пункту.
- **1.6.0** — Ускорены широкие штампы Drag Rect в полигональном Sculpt, в том числе серии с альфой, огибающей рёбра. Каждый штамп отменяется отдельно. В Edit Poly исправлены подтверждение Last Action после G и правка сегментов примитивов, скруглены углы панелей вьюпорта.
- **1.5.67** — Radial Symmetry для полигонального Sculpt с осью X/Y/Z и 2–16 копиями. Mirror и Radial автоматически подхватывают правки рабочего пивота.

## English

Choose the file for your exact Houdini build and platform. Select **Download raw file** on its page. Close Houdini, copy the file into `$HOUDINI_USER_PREF_DIR/dso/`, and restart. Find the nodes under **SOP → Tab → HModeling Tools**. Open a node’s Help with its **?** button.

If Houdini builds share one preferences folder, swap the plugin when switching builds. Linux requires glibc 2.38+ and `GLIBCXX_3.4.32`. The macOS binaries target Apple Silicon and specify macOS 27.2 as their minimum version. [Checksums](SHA256SUMS.txt)

### Latest Windows updates

- **1.6.3** — Skin builds a surface through 2–256 spline profiles in Edit Poly. Click a marker’s arrow to reverse the profile, use −/+ to move it one place, or drag to swap profiles. Available through API and MCP.
- **1.6.2** — Edit Poly Ctrl+D duplicates an entire spline from a selected point, segment or primitive. Shift+D repeats the duplication with its transform. The copy stays selected in the current component mode. Both operations are available through API and MCP.
- **1.6.1** — Edit Poly Separate opens closed splines or splits open ones at selected points, selects the new ends, and records one Undo. Available in the marking menu, API and MCP. The marking ribbon draws over the tiles and snaps to the active item.
- **1.6.0** — Faster wide Drag Rect stamps in polygon Sculpt, including consecutive stamps with wrapped alphas and one Undo each. Edit Poly fixes Last Action confirmation after G, primitive segment edits, and rounded viewport panels.
- **1.5.67** — Radial Symmetry for polygon Sculpt with X/Y/Z and 2–16 copies. Mirror and Radial follow edits to the Working Pivot automatically.
