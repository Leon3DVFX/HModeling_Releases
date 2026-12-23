# HModeling Tools

[Русский](#русский) · [English](#english)

| Houdini | Platform | HModeling Tools | Download |
| --- | --- | --- | --- |
| 22.0.508 | Windows x64 | 1.5.60 | [SOP_HModelingTools.dll](22.0.508/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Windows x64 | 1.5.60 | [SOP_HModelingTools.dll](22.0.466/dso/SOP_HModelingTools.dll) |
| 22.0.466 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.466/dso/SOP_HModelingTools.so) |
| 22.0.466 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.466/dso/SOP_HModelingTools.dylib) |
| 22.0.429 | Windows x64 | 1.5.60 | [SOP_HModelingTools.dll](22.0.429/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Windows x64 | 1.5.60 | [SOP_HModelingTools.dll](22.0.368/dso/SOP_HModelingTools.dll) |
| 22.0.368 | Linux x86-64 | — | [SOP_HModelingTools.so](22.0.368/dso/SOP_HModelingTools.so) |
| 22.0.368 | macOS arm64 | — | [SOP_HModelingTools.dylib](22.0.368/dso/SOP_HModelingTools.dylib) |

## Русский

### Установка

1. Откройте ссылку для точной версии Houdini и своей платформы. На странице файла нажмите **Download raw file**.
2. Закройте Houdini и скопируйте файл в `$HOUDINI_USER_PREF_DIR/dso/`. Создайте папку `dso`, если её ещё нет. На Windows стандартный путь — `Documents/houdini22.0/dso/` в профиле пользователя.
3. Запустите Houdini. Ноды доступны в SOP-меню **Tab → HModeling Tools**.

Если две сборки Houdini используют одну папку настроек, меняйте плагин при смене сборки. Для Linux нужны glibc 2.38+ и libstdc++ с `GLIBCXX_3.4.32`. [Контрольные суммы](SHA256SUMS.txt)

Сборки macOS предназначены для Apple Silicon (arm64). В бинарниках указана минимальная версия macOS 27.2.

### 1.5.60 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

В Sculpt Editor появилась полигональная кисть **Noise** с отдельным профилем и квадратным превью. **Pores**, **Grain**, **Cracks** и **Veins** дополняют основные типы шума. Узор привязан к объекту, смещает вершины вдоль нормалей и учитывает Sculpt Mask. Один мазок — один Undo. Кисть и её настройки доступны через Python API и MCP.

### 1.5.59 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

В Sculpt Editor кисть **Terrace** формирует ступени HeightField. **Step Height** задаёт перепад высоты, а **Edge Softness** смягчает переходы. Соседние мазки с одинаковыми настройками стыкуются по общему профилю. **Slump** подсвечивает область мазка.

Фоновый расчёт **Exact Erode** наследует пути поиска ресурсов и настройки OpenCL из Houdini. При сбое графа расчёт повторяется с теми же входными данными. Успешный мазок записывается одним шагом Undo.

### 1.5.58 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

В Sculpt Editor кисть **Bank Blend** смягчает бровку и подножие берегов HeightField. В **Channel** параметр **Bed Width** задаёт ширину дна русла. Во время мазка кисти эрозии подсвечивают всю обработанную область. Настройки кистей доступны через Python API и MCP.

Вкладка **Procedural** обрабатывает группы входных кривых после мазков и выводит готовые трассы на выход 1. Доступны проекция на рельеф, A* и Дейкстра, отдельные откосы выемки и насыпи и слои `roadbed`, `road_cut`, `road_fill`, `road_tie_in`. Для отображения HeightField можно выбрать **Base Color** и настроить **Cavity**.

### 1.5.57 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

Кисть **Distortion** плавно смещает детали HeightField в плоскости рельефа. **Scale** задаёт размер изгибов, а **Noise Amount** — их нерегулярность. Кисть учитывает Sculpt Mask, записывает один шаг Undo на мазок и доступна через Python API и MCP.

В набор HeightField также вошли **Strata** и **Ripples**. **Apply History** компактно сохраняет итоговый рельеф и оставляет трассы Road Curve доступными для правки.

### 1.5.55 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

Кисть **Noise** в Sculpt Editor добавляет детали на HeightField. В **Modes** доступны Smooth, Ridged, Simplex, Worley, Warped Cells и Layered Ridges. **Roughness** задаёт вклад мелких октав, а **Offset U/V** сдвигает рисунок вдоль рельефа. Квадратное превью показывает образец шириной в диаметр кисти и автоматически подбирает контраст. **Radius** можно менять прямо под образцом.

Кисть учитывает Sculpt Mask. Один мазок записывается одним шагом Undo. Настройки и мазки доступны через Python API и MCP.

### 1.5.54 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

**Exact Erode** сохраняет подключения COP при переключении кистей. Если расчёт прерывается с ошибкой, Sculpt Editor повторяет мазок на тех же входных данных в новом процессе Houdini. Успешный мазок по-прежнему записывается одним шагом Undo.

### 1.5.53 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

**Road Curve** в Sculpt Editor формирует полотно, выемки и насыпи на HeightField по редактируемым кривым Безье. **Auto Route** проводит трассу через опорные точки с помощью A* или Дейкстры. **Slope Softness** скругляет стык откосов с рельефом в пределах Tie-in Width, сохраняя ширину и высоту полотна.

**Mask Roadbed** защищает только полотно. Эту защиту можно размыть или стереть обычными инструментами Sculpt Mask. Применение, правка и удаление трасс доступны через API и MCP.

### 1.5.52 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

В Sculpt Editor выбор кисти Erode и наведение сохраняют штатный показ HeightField. Превью включается при начале мазка. Удержание **Ctrl+Shift** показывает назначенную маску.

### 1.5.51 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

**Sculpt Editor** позволяет скульптить полигональные меши и HeightFields прямо во вьюпорте. В ноде есть профили кистей, альфы, направляющие и маски. Для HeightField доступны кисти эрозии, осыпи и русел. Короткое нажатие **Ctrl+Shift** переключает назначенную кисть маски, удержание вызывает её временно. **Ctrl** стирает активную маску.

В **Sculpt Editor** и **Edit Poly** параметр **History Position** можно анимировать ключами, чтобы воспроизводить изменения вперёд и назад с сохранением истории в HIP.

### 1.5.50 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

В Houdini 22.0.508 восстановлены радиальное меню Edit Poly по **Shift+ПКМ** и подтверждение операции по **ПКМ**. В UV Editor исправлено направление стрелки U.

### 1.5.48 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

В Edit Poly появился Helix. Он продолжает открытый сплайн в режиме Extend или обвивает открытый либо замкнутый сплайн в режиме Wrap. Инструмент доступен в меню кривых по **Shift+ПКМ**, через API и MCP.

### 1.5.16 · Windows x64 · 22.0.466, 22.0.429, 22.0.368

На пустой ноде Edit Poly **Shift+ПКМ** открывает радиальное меню Create с примитивами Point, Plane, Box, Cylinder и Sphere. Примитив создаётся в локальном нуле, его параметры доступны в предпросмотре Last Action. Create также доступен после Delete All и через API и MCP.

### 1.5.15 · Windows x64 · 22.0.466, 22.0.429, 22.0.368

UV Editor получил процедурную цепочку с Cut, Unfold и Pack, режимы показа швов в 3D и цветовую маркировку ручной и процедурной пар портов. Процедурная цепочка доступна через API и MCP.

## English

### Installation

1. Open the link for your exact Houdini build and platform. Select **Download raw file** on the file page.
2. Close Houdini and copy the file into `$HOUDINI_USER_PREF_DIR/dso/`. Create the `dso` folder if needed. On Windows, the default is `Documents/houdini22.0/dso/` in your user profile.
3. Start Houdini. Find the SOP nodes under **Tab → HModeling Tools**.

If two Houdini builds share one preferences folder, swap the plugin when switching builds. Linux requires glibc 2.38+ and libstdc++ providing `GLIBCXX_3.4.32`. [Checksums](SHA256SUMS.txt)

The macOS builds target Apple Silicon (arm64). The binaries specify macOS 27.2 as their minimum deployment version.

### 1.5.60 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

Sculpt Editor adds a polygon **Noise** brush with its own profile and a square preview. **Pores**, **Grain**, **Cracks**, and **Veins** extend the original noise types. The pattern is anchored to the object, displaces vertices along their normals, and respects Sculpt Mask. Each stroke creates one Undo step. The brush and its settings are available through Python API and MCP.

### 1.5.59 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

In Sculpt Editor, **Terrace** shapes HeightField slopes into level benches. **Step Height** sets their vertical spacing, and **Edge Softness** rounds the transitions. Adjacent strokes with matching settings share the same terrace profile. **Slump** highlights the painted area.

The **Exact Erode** worker inherits Houdini's resource search path and OpenCL settings. If the solver graph fails, it retries the same input. A completed stroke records one Undo step.

### 1.5.58 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

In Sculpt Editor, **Bank Blend** softens the crest and foot of HeightField banks. Use **Bed Width** in **Channel** to set the width of the channel floor. Erosion brushes highlight the full painted area while you work. Brush settings are available through the Python API and MCP.

The **Procedural** tab grades groups of input curves after the sculpt strokes and publishes the finished routes on output 1. It supports terrain projection, A* and Dijkstra routing, separate cut and fill slopes, and the `roadbed`, `road_cut`, `road_fill`, and `road_tie_in` layers. HeightField display offers **Base Color** and **Cavity** controls.

### 1.5.57 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

The **Distortion** brush bends existing HeightField detail sideways. Use **Scale** to set the size of bends and **Noise Amount** to vary their regularity. The brush respects Sculpt Mask, records one Undo step per stroke, and is available through the Python API and MCP.

HeightFields also gain **Strata** and **Ripples**. **Apply History** compacts the saved terrain and keeps Road Curve routes editable.

### 1.5.55 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

The **Noise** brush in Sculpt Editor adds detail to HeightFields. **Modes** offers Smooth, Ridged, Simplex, Worley, Warped Cells, and Layered Ridges. **Roughness** controls fine octave strength, and **Offset U/V** moves the pattern along the terrain. The square preview fits the contrast across one brush diameter. Adjust **Radius** directly below the sample.

Noise respects Sculpt Mask and records one Undo step per stroke. Noise settings and strokes are available through the Python API and MCP.

### 1.5.54 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

**Exact Erode** keeps its COP connections intact when switching brushes. If a solver fails, Sculpt Editor retries the stroke with the same inputs in a fresh Houdini process. A successful stroke remains a single Undo step.

### 1.5.53 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

**Road Curve** in Sculpt Editor grades a roadbed and its cut and fill slopes on a HeightField from editable Bézier curves. **Auto Route** runs A* or Dijkstra through the specified waypoints. **Slope Softness** rounds the transition into the terrain within Tie-in Width and preserves the width and height of the roadbed.

**Mask Roadbed** protects the roadbed. Blur or erase that protection with the regular Sculpt Mask tools. Applying, editing and deleting routes are available via the API and MCP.

### 1.5.52 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

Selecting or hovering with an Erode brush in Sculpt Editor keeps the native HeightField display. The preview starts when you begin a stroke. Hold **Ctrl+Shift** to see the assigned mask.

### 1.5.51 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

**Sculpt Editor** lets you sculpt polygon meshes and HeightFields directly in the viewport. It includes brush profiles, alphas, guides, and masks. HeightField brushes include erosion, slumping, and channel carving. Tap **Ctrl+Shift** to toggle the assigned mask brush or hold it to use the mask temporarily. **Ctrl** erases the active mask.

In **Sculpt Editor** and **Edit Poly**, keyframe **History Position** to play edits forward and backward while retaining the history in the HIP file.

### 1.5.50 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

Restored the **Shift+RMB** marking menu and **RMB** confirmation in Edit Poly on Houdini 22.0.508. Corrected the U-axis arrow in UV Editor.

### 1.5.48 · Windows x64 · 22.0.508, 22.0.466, 22.0.429, 22.0.368

Edit Poly adds Helix. Extend grows an open spline, and Wrap coils around an open or closed spline. Helix is available from the **Shift+RMB** curve menu and through the API and MCP.

### 1.5.16 · Windows x64 · 22.0.466, 22.0.429, 22.0.368

On an empty Edit Poly node, **Shift+RMB** opens the Create marking menu with Point, Plane, Box, Cylinder, and Sphere. Each primitive starts at the local origin, with editable preview settings in Last Action. Create is also available after Delete All and through the API and MCP.

### 1.5.15 · Windows x64 · 22.0.466, 22.0.429, 22.0.368

UV Editor adds a procedural chain with Cut, Unfold, and Pack, 3D seam display modes, and color-coded port pairs for the manual and procedural workflows. The procedural chain is available through the API and MCP.
