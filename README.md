# HModeling Tools

[Русский](#русский) · [English](#english)

| Houdini | Platform | HModeling Tools | Download |
| --- | --- | --- | --- |
| 22.0.508 | Windows x64 | 1.6.8 | [SOP_HModelingTools.dll](22.0.508/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Windows x64 | 1.6.8 | [SOP_HModelingTools.dll](22.0.466/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.466/dso/SOP_HModelingTools.so) |
| 22.0.466 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.466/dso/SOP_HModelingTools.dylib) |
| 22.0.429 | Windows x64 | 1.6.8 | [SOP_HModelingTools.dll](22.0.429/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Windows x64 | 1.6.8 | [SOP_HModelingTools.dll](22.0.368/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.368/dso/SOP_HModelingTools.so) |
| 22.0.368 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.368/dso/SOP_HModelingTools.dylib) |

## Русский

Выберите файл для точной сборки Houdini и платформы. На его странице нажмите **Download raw file**. Закройте Houdini, скопируйте файл в `$HOUDINI_USER_PREF_DIR/dso/` и запустите Houdini. Ноды доступны в **SOP → Tab → HModeling Tools**. Справка открывается кнопкой **?** на ноде.

Если сборки Houdini используют общую папку настроек, меняйте плагин при смене версии. Linux требует glibc 2.38+ и `GLIBCXX_3.4.32`. Бинарники macOS рассчитаны на Apple Silicon и указывают macOS 27.2 как минимальную версию. [Контрольные суммы](SHA256SUMS.txt)

### Последние обновления Windows

- **1.6.8** — **Stack Similar** в UV Editor находит копии по одному выбранному лидеру и согласует ориентацию симметричных шеллов. Pack возвращает копии на неподвижного лидера, а **Ungroup** сохраняет их UV. Управление стаками доступно через API и MCP. В Edit Poly исправлено сохранение истории после Duplicate → Move.
- **1.6.7** — Patch пропускает дублирующиеся точки на стыках сплайнов. **Delete Source Curves** включён по умолчанию и доступен в Last Action после Apply. Apply и переключение чекбокса отменяются одним Ctrl+Z каждое. Опция доступна через API и MCP.
- **1.6.6** — Patch строит направляющие Auto Guide по U и V в одном превью. У направляющих общая точка пересечения и отдельные ручки Безье. Сглаживание сохраняет контур и ряды направляющих. Обе направляющие доступны через API и MCP.
- **1.6.5** — Patch в Edit Poly строит поверхность внутри замкнутого контура из сплайнов. В Auto Guide доступны направления U/V и ручки Безье. Ctrl+ЛКМ добавляет точку с сохранением формы, Del удаляет внутреннюю точку. Превью, Apply и правка направляющей доступны через API и MCP.
- **1.6.4** — Skin по умолчанию удаляет исходные сплайны. После Apply их можно вернуть или убрать через **Delete Source Curves** в Last Action. Одно переключение отменяется одним Ctrl+Z. В API и MCP доступен `delete_source_curves`. Skin убирает свободные точки, оставшиеся при схлопывании полос поверхности.

## English

Choose the file for your exact Houdini build and platform. Select **Download raw file** on its page. Close Houdini, copy the file into `$HOUDINI_USER_PREF_DIR/dso/`, and restart. Find the nodes under **SOP → Tab → HModeling Tools**. Open a node’s Help with its **?** button.

If Houdini builds share one preferences folder, swap the plugin when switching builds. Linux requires glibc 2.38+ and `GLIBCXX_3.4.32`. The macOS binaries target Apple Silicon and specify macOS 27.2 as their minimum version. [Checksums](SHA256SUMS.txt)

### Latest Windows updates

- **1.6.8** — UV Editor **Stack Similar** finds copies from one selected leader and keeps symmetric matches consistently oriented. Pack can return copies to a stationary leader, and **Ungroup** keeps their UVs. Stack controls are available through API and MCP. Edit Poly fixes history saves after Duplicate → Move.
- **1.6.7** — Patch ignores duplicate samples at spline joins. **Delete Source Curves** is on by default and remains available in Last Action after Apply. Apply and each toggle can be undone with one Ctrl+Z. The option is available through API and MCP.
- **1.6.6** — Patch fits U and V Auto Guides together in one preview. The guides share a crossing point and have independent Bézier handles. Smoothing keeps the contour and guide rows fixed. Both guides are available through API and MCP.
- **1.6.5** — Edit Poly Patch builds a surface inside a closed spline contour. Auto Guide offers U/V directions and Bézier handles. Ctrl+click inserts a point without changing the shape, and Del removes an interior point. Preview, Apply and guide editing are available through API and MCP.
- **1.6.4** — Skin removes source profiles by default. Change **Delete Source Curves** in Last Action after Apply to restore or remove them with one Undo. Use `delete_source_curves` in API and MCP. Skin cleans up unused points left by collapsed strips.
