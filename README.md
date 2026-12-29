# HModeling Tools

[Русский](#русский) · [English](#english)

| Houdini | Platform | HModeling Tools | Download |
| --- | --- | --- | --- |
| 22.0.508 | Windows x64 | 1.6.5 | [SOP_HModelingTools.dll](22.0.508/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Windows x64 | 1.6.5 | [SOP_HModelingTools.dll](22.0.466/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.466/dso/SOP_HModelingTools.so) |
| 22.0.466 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.466/dso/SOP_HModelingTools.dylib) |
| 22.0.429 | Windows x64 | 1.6.5 | [SOP_HModelingTools.dll](22.0.429/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Windows x64 | 1.6.5 | [SOP_HModelingTools.dll](22.0.368/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.368/dso/SOP_HModelingTools.so) |
| 22.0.368 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.368/dso/SOP_HModelingTools.dylib) |

## Русский

Выберите файл для точной сборки Houdini и платформы. На его странице нажмите **Download raw file**. Закройте Houdini, скопируйте файл в `$HOUDINI_USER_PREF_DIR/dso/` и запустите Houdini. Ноды доступны в **SOP → Tab → HModeling Tools**. Справка открывается кнопкой **?** на ноде.

Если сборки Houdini используют общую папку настроек, меняйте плагин при смене версии. Linux требует glibc 2.38+ и `GLIBCXX_3.4.32`. Бинарники macOS рассчитаны на Apple Silicon и указывают macOS 27.2 как минимальную версию. [Контрольные суммы](SHA256SUMS.txt)

### Последние обновления Windows

- **1.6.5** — Patch в Edit Poly строит поверхность внутри замкнутого контура из сплайнов. В Auto Guide доступны направления U/V и ручки Безье. Ctrl+ЛКМ добавляет точку с сохранением формы, Del удаляет внутреннюю точку. Превью, Apply и правка направляющей доступны через API и MCP.
- **1.6.4** — Skin по умолчанию удаляет исходные сплайны. После Apply их можно вернуть или убрать через **Delete Source Curves** в Last Action. Одно переключение отменяется одним Ctrl+Z. В API и MCP доступен `delete_source_curves`. Skin убирает свободные точки, оставшиеся при схлопывании полос поверхности.
- **1.6.3** — Skin в Edit Poly строит поверхность по 2–256 сплайновым профилям. Стрелка на маркере разворачивает профиль, −/+ сдвигают его на одну позицию, а перетаскивание меняет профили местами. Skin доступен через API и MCP.
- **1.6.2** — В Edit Poly Ctrl+D копирует весь сплайн по выбранной точке, сегменту или примитиву. Shift+D повторяет дублирование с трансформацией. Копия выделяется в текущем режиме. Обе операции доступны через API и MCP.
- **1.6.1** — Separate в Edit Poly размыкает контуры или делит открытые сплайны по выбранным точкам и сразу выделяет новые концы. Один вызов — один Undo. Доступно в маркине, API и MCP. Лента маркина проходит поверх пунктов и привязывается к активному пункту.

## English

Choose the file for your exact Houdini build and platform. Select **Download raw file** on its page. Close Houdini, copy the file into `$HOUDINI_USER_PREF_DIR/dso/`, and restart. Find the nodes under **SOP → Tab → HModeling Tools**. Open a node’s Help with its **?** button.

If Houdini builds share one preferences folder, swap the plugin when switching builds. Linux requires glibc 2.38+ and `GLIBCXX_3.4.32`. The macOS binaries target Apple Silicon and specify macOS 27.2 as their minimum version. [Checksums](SHA256SUMS.txt)

### Latest Windows updates

- **1.6.5** — Edit Poly Patch builds a surface inside a closed spline contour. Auto Guide offers U/V directions and Bézier handles. Ctrl+click inserts a point without changing the shape, and Del removes an interior point. Preview, Apply and guide editing are available through API and MCP.
- **1.6.4** — Skin removes source profiles by default. Change **Delete Source Curves** in Last Action after Apply to restore or remove them with one Undo. Use `delete_source_curves` in API and MCP. Skin cleans up unused points left by collapsed strips.
- **1.6.3** — Skin builds a surface through 2–256 spline profiles in Edit Poly. Click a marker’s arrow to reverse the profile, use −/+ to move it one place, or drag to swap profiles. Available through API and MCP.
- **1.6.2** — Edit Poly Ctrl+D duplicates an entire spline from a selected point, segment or primitive. Shift+D repeats the duplication with its transform. The copy stays selected in the current component mode. Both operations are available through API and MCP.
- **1.6.1** — Edit Poly Separate opens closed splines or splits open ones at selected points, selects the new ends, and records one Undo. Available in the marking menu, API and MCP. The marking ribbon draws over the tiles and snaps to the active item.
