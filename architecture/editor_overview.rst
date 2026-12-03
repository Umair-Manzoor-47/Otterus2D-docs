Editor Workspace Overview
=========================

``OTTERUS_EDITOR`` provides a Dear ImGui docking workspace built on the **Riverbed Slate** theme with FontAwesome 5 icons, offscreen OpenGL viewports, tilemap authoring tools, transform gizmos, and JSON tilemap persistence.

----

1. Workspace Panels
-------------------

On first launch, the dockspace arranges eight panels around the central viewports:

.. list-table::
   :widths: 22 20 58
   :header-rows: 1

   * - Panel
     - Default Dock
     - Purpose
   * - **Scene**
     - Center
     - Runtime viewport with **Play**, **Stop**, and **Lighting** toolbar controls. Aspect-fits the engine target resolution.
   * - **Tilemap Editor**
     - Center (Tabbed)
     - Interactive edit-mode viewport with grid overlay, middle-mouse pan, scroll-wheel zoom (1x–10x), tile tools, gizmos, and undo/redo.
   * - **Scene Hierarchy**
     - Left
     - Filterable list of scene game objects (excluding internal ``ScriptComponent`` and ``TileComponent`` entities). Right-click to add a new ``GameObject``.
   * - **Inspector**
     - Right
     - Displays and edits components on the selected entity. Right-click to **Add Component** or click **Remove Component** (``Identification`` and ``Transform`` are fixed).
   * - **Tile Details**
     - Right (Tabbed)
     - Configures the active tile brush (transform, sprite size/tint, optional ``BoxCollider``, ``CircleCollider``, ``Animation``, ``Physics``) and manages **Tile Layers** (add, drag-reorder, double-click rename, eye visibility toggle).
   * - **Tileset**
     - Bottom
     - Selects textures marked ``tileset = true`` and slices them into a 16x16 clickable tile grid to set brush UVs.
   * - **Assets**
     - Bottom (Tabbed)
     - Browses cached ``TEXTURES``, ``FONTS``, ``SOUNDFX``, ``MUSIC``, and ``SCENES``. Supports drag-and-drop onto the Tilemap Editor (scenes) or Inspector (textures), context-menu rename/delete, and ``Ctrl + Mouse Wheel`` thumbnail scaling.
   * - **Console**
     - Bottom (Tabbed)
     - Displays engine and Lua logs with ``Info`` / ``Warn`` / ``Error`` level toggles, text search, **Auto-scroll**, **Copy All**, and a resizable bottom **Log Inspector** showing source origin, timestamp, and stack trace.

----

2. Tilemap Tools, Gizmos & Shortcuts
------------------------------------

The **Tilemap Editor** toolbar switches between transform gizmos and tile painting tools (mutually exclusive):

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Tool / Action
     - Input / Control
     - Behavior
   * - **Translate Gizmo**
     - Toolbar button (``[W]`` tooltip)
     - Drag X/Y axis arrows on the selected entity from Scene Hierarchy to move ``TransformComponent.position``.
   * - **Scale Gizmo**
     - Toolbar button (``[E]`` tooltip)
     - Drag X/Y scale handles on the selected entity to adjust ``TransformComponent.scale``.
   * - **Rotate Gizmo**
     - Toolbar button (``[R]`` tooltip)
     - Drag the rotation ring on the selected entity to adjust ``TransformComponent.rotation``.
   * - **Create Tile**
     - Toolbar button (``[T]`` tooltip)
     - Left-click/drag places grid-snapped tiles; right-click/drag removes tiles under the cursor.
   * - **Rect Fill Tile**
     - Toolbar button (``[Y]`` tooltip)
     - Left-drag fills a rectangular region with tiles; right-drag removes tiles inside the rectangle.
   * - **Undo / Redo**
     - ``Ctrl + Z`` / ``Ctrl + Shift + Z`` (or toolbar)
     - Undoes or redoes tile creation and removal actions via ``CommandManager``.
   * - **Pan / Zoom**
     - Middle-mouse drag / Mouse wheel
     - Pans and zooms the tilemap editor camera while hovering the viewport.

----

3. Menu Bar & Scene Configuration
---------------------------------

* **File → Open / Save**: Opens native OS file dialogs (via ``OTTERUS_FILESYSTEM`` / ``tinyfiledialogs``) to load or save tilemap ``.json`` files through ``TilemapLoader``.
* **Scene → Canvas**: Configures per-scene ``width`` (min ``640``), ``height`` (min ``320``), ``tileWidth`` (``8..128``), and ``tileHeight`` (``8..128``).
* **Settings → Physics**: Toggles global physics simulation and edits ``Gravity``, ``Velocity Iterations``, and ``Position Iterations``.
* **Scene Toolbar → Lighting**: Toggles ``SceneLighting.enabled`` and edits ``SceneLighting.ambientColor`` live (both in edit mode and during runtime playback).
