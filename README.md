# HModeling Tools

[Русский](#русский) · [English](#english)

| Houdini | Platform | HModeling Tools | Download |
| --- | --- | --- | --- |
| 22.0.508 | Windows x64 | 1.6.13 | [SOP_HModelingTools.dll](22.0.508/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Windows x64 | 1.6.13 | [SOP_HModelingTools.dll](22.0.466/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.466/dso/SOP_HModelingTools.so) |
| 22.0.466 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.466/dso/SOP_HModelingTools.dylib) |
| 22.0.429 | Windows x64 | 1.6.13 | [SOP_HModelingTools.dll](22.0.429/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Windows x64 | 1.6.13 | [SOP_HModelingTools.dll](22.0.368/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.368/dso/SOP_HModelingTools.so) |
| 22.0.368 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.368/dso/SOP_HModelingTools.dylib) |

## Русский

Выберите файл для точной сборки Houdini и платформы. На его странице нажмите **Download raw file**. Закройте Houdini, скопируйте файл в `$HOUDINI_USER_PREF_DIR/dso/` и запустите Houdini. Ноды доступны в **SOP → Tab → HModeling Tools**. Справка открывается кнопкой **?** на ноде.

Если сборки Houdini используют общую папку настроек, меняйте плагин при смене версии. Linux требует glibc 2.38+ и `GLIBCXX_3.4.32`. Бинарники macOS рассчитаны на Apple Silicon и указывают macOS 27.2 как минимальную версию. [Контрольные суммы](SHA256SUMS.txt)

### Последние обновления Windows

- **1.6.13** — **Auto Mask by Angle** в Sculpt останавливает мазок на резком ребре. **Deformers → Polish by Features** сглаживает рябь, сохраняя складки и общую форму. Обе функции доступны через API и MCP. Широкие штампы **Drag Rect** быстрее меняют размер, поворачиваются и применяются.
- **1.6.12** — **Drag Rect** в Sculpt обновляет превью при изменении размера и принимает следующий жест, пока предыдущий штамп применяется. Каждый штамп отменяется одним Ctrl+Z. **Knife Rect** и **Knife Circle** быстрее режут плотные сетки.
- **1.6.11** — **Angle Select** в Edit Poly расширяет выделение полигонов или идёт по связанным рёбрам. Порог 20° меняется через ПКМ по иконке. Зелёный показывает добавление, красный — снятие выделения. Настройки и выделение доступны через API и MCP.
- **1.6.10** — Двойной клик по UV-стеку открывает переименование. Имя видно на метке лидера и сохраняется в HIP. Список фильтруется по имени или номеру. Переименование поддерживает Undo, оба действия доступны через API и MCP.
- **1.6.9** — **Select Similar** в UV Editor на Alt+C находит соответствующие точки, рёбра, полигоны и шеллы. Есть допуск по размеру, API и MCP. **Stack Similar** учитывает 3D-форму шеллов. **Safe Frame** сохраняет видимость модели внутри рамки в Vulkan.

## English

Choose the file for your exact Houdini build and platform. Select **Download raw file** on its page. Close Houdini, copy the file into `$HOUDINI_USER_PREF_DIR/dso/`, and restart. Find the nodes under **SOP → Tab → HModeling Tools**. Open a node’s Help with its **?** button.

If Houdini builds share one preferences folder, swap the plugin when switching builds. Linux requires glibc 2.38+ and `GLIBCXX_3.4.32`. The macOS binaries target Apple Silicon and specify macOS 27.2 as their minimum version. [Checksums](SHA256SUMS.txt)

### Latest Windows updates

- **1.6.13** — Sculpt adds **Auto Mask by Angle** to stop polygon strokes at sharp edges and **Deformers → Polish by Features** to smooth ripples while preserving creases and the overall shape. Both support API and MCP. Wide **Drag Rect** stamps respond faster during resize, rotation and Apply.
- **1.6.12** — Sculpt **Drag Rect** updates the stamp preview while resizing and accepts the next gesture while the previous stamp finishes. Each stamp is one Undo. **Knife Rect** and **Knife Circle** apply faster on dense meshes.
- **1.6.11** — Edit Poly **Angle Select** grows a polygon region or follows connected edges. Right-click the toolbar icon to set Angle (20° by default). Green previews additions and red previews removals. Settings and selection are available through API and MCP.
- **1.6.10** — Double-click a UV stack to rename it. Names appear on leader badges and persist in the HIP. Filter stacks by name or ID. Renaming supports Undo, and both actions are available through API and MCP.
- **1.6.9** — UV Editor **Select Similar** on Alt+C finds corresponding points, edges, polygons and shells, with adjustable size tolerance and API/MCP support. **Stack Similar** checks 3D shape when matching shells. **Safe Frame** keeps the Vulkan viewport visible inside the image gate.
