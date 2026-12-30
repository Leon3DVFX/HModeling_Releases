# HModeling Tools

[Русский](#русский) · [English](#english)

| Houdini | Platform | HModeling Tools | Download |
| --- | --- | --- | --- |
| 22.0.508 | Windows x64 | 1.6.11 | [SOP_HModelingTools.dll](22.0.508/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Windows x64 | 1.6.11 | [SOP_HModelingTools.dll](22.0.466/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.466/dso/SOP_HModelingTools.so) |
| 22.0.466 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.466/dso/SOP_HModelingTools.dylib) |
| 22.0.429 | Windows x64 | 1.6.11 | [SOP_HModelingTools.dll](22.0.429/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Windows x64 | 1.6.11 | [SOP_HModelingTools.dll](22.0.368/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.368/dso/SOP_HModelingTools.so) |
| 22.0.368 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.368/dso/SOP_HModelingTools.dylib) |

## Русский

Выберите файл для точной сборки Houdini и платформы. На его странице нажмите **Download raw file**. Закройте Houdini, скопируйте файл в `$HOUDINI_USER_PREF_DIR/dso/` и запустите Houdini. Ноды доступны в **SOP → Tab → HModeling Tools**. Справка открывается кнопкой **?** на ноде.

Если сборки Houdini используют общую папку настроек, меняйте плагин при смене версии. Linux требует glibc 2.38+ и `GLIBCXX_3.4.32`. Бинарники macOS рассчитаны на Apple Silicon и указывают macOS 27.2 как минимальную версию. [Контрольные суммы](SHA256SUMS.txt)

### Последние обновления Windows

- **1.6.11** — **Angle Select** в Edit Poly расширяет выделение полигонов или идёт по связанным рёбрам. Порог 20° меняется через ПКМ по иконке. Зелёный показывает добавление, красный — снятие выделения. Настройки и выделение доступны через API и MCP.
- **1.6.10** — Двойной клик по UV-стеку открывает переименование. Имя видно на метке лидера и сохраняется в HIP. Список фильтруется по имени или номеру. Переименование поддерживает Undo, оба действия доступны через API и MCP.
- **1.6.9** — **Select Similar** в UV Editor на Alt+C находит соответствующие точки, рёбра, полигоны и шеллы. Есть допуск по размеру, API и MCP. **Stack Similar** учитывает 3D-форму шеллов. **Safe Frame** сохраняет видимость модели внутри рамки в Vulkan.
- **1.6.8** — **Stack Similar** в UV Editor находит копии по одному выбранному лидеру и согласует ориентацию симметричных шеллов. Pack возвращает копии на неподвижного лидера, а **Ungroup** сохраняет их UV. Управление стаками доступно через API и MCP. В Edit Poly исправлено сохранение истории после Duplicate → Move.
- **1.6.7** — Patch пропускает дублирующиеся точки на стыках сплайнов. **Delete Source Curves** включён по умолчанию и доступен в Last Action после Apply. Apply и переключение чекбокса отменяются одним Ctrl+Z каждое. Опция доступна через API и MCP.

## English

Choose the file for your exact Houdini build and platform. Select **Download raw file** on its page. Close Houdini, copy the file into `$HOUDINI_USER_PREF_DIR/dso/`, and restart. Find the nodes under **SOP → Tab → HModeling Tools**. Open a node’s Help with its **?** button.

If Houdini builds share one preferences folder, swap the plugin when switching builds. Linux requires glibc 2.38+ and `GLIBCXX_3.4.32`. The macOS binaries target Apple Silicon and specify macOS 27.2 as their minimum version. [Checksums](SHA256SUMS.txt)

### Latest Windows updates

- **1.6.11** — Edit Poly **Angle Select** grows a polygon region or follows connected edges. Right-click the toolbar icon to set Angle (20° by default). Green previews additions and red previews removals. Settings and selection are available through API and MCP.
- **1.6.10** — Double-click a UV stack to rename it. Names appear on leader badges and persist in the HIP. Filter stacks by name or ID. Renaming supports Undo, and both actions are available through API and MCP.
- **1.6.9** — UV Editor **Select Similar** on Alt+C finds corresponding points, edges, polygons and shells, with adjustable size tolerance and API/MCP support. **Stack Similar** checks 3D shape when matching shells. **Safe Frame** keeps the Vulkan viewport visible inside the image gate.
- **1.6.8** — UV Editor **Stack Similar** finds copies from one selected leader and keeps symmetric matches consistently oriented. Pack can return copies to a stationary leader, and **Ungroup** keeps their UVs. Stack controls are available through API and MCP. Edit Poly fixes history saves after Duplicate → Move.
- **1.6.7** — Patch ignores duplicate samples at spline joins. **Delete Source Curves** is on by default and remains available in Last Action after Apply. Apply and each toggle can be undone with one Ctrl+Z. The option is available through API and MCP.
