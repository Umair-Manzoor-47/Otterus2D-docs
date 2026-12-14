AssetManager & AssetDatabase Reference
======================================

Otterus2D manages runtime resources and project asset metadata through two complementary services owned by ``MainRegistry``:

* **``AssetManager`` (``ASSET_MANAGER()``)**: Loads, caches, renames, and deletes GPU textures, GLSL shaders, TrueType fonts, and audio tracks.
* **``AssetDatabase`` (``ASSET_DATABASE()``)**: Scans the project ``./assets`` directory, manages persistent ``.romp`` sidecar metadata files, assigns stable 64-bit ``AssetUID`` identifiers, and imports project assets into ``AssetManager``.

----

1. Supported Asset Formats
--------------------------

.. list-table::
   :widths: 22 28 25 25
   :header-rows: 1

   * - Asset Type
     - Supported Formats
     - Underlying Loader
     - GPU / Memory Storage
   * - **Textures**
     - ``.png``, ``.jpg``, ``.jpeg``, ``.bmp``, ``.tga``
     - SOIL / stb_image
     - OpenGL 2D Texture (``GLuint``)
   * - **Shaders**
     - ``.vert``, ``.frag``
     - Modern OpenGL 4.5 Core
     - Compiled GL Program ID (``GLuint``)
   * - **Fonts**
     - ``.ttf``, ``.otf``
     - TrueType Font Atlas (``stb_truetype``)
     - Texture Atlas & Glyph Metric Map
   * - **Music (Streaming)**
     - ``.mp3``, ``.ogg`` (and ``.wav`` via ``add_music``)
     - SDL2_mixer (``Mix_Music``)
     - Streamed from disk / memory
   * - **Sound Effects (SFX)**
     - ``.wav`` (and ``.ogg`` via ``add_sound``)
     - SDL2_mixer (``Mix_Chunk``)
     - Pre-loaded audio chunk buffer
   * - **Scenes**
     - ``.otscene``
     - ``SceneLoader`` / ``JSONDeserializer``
     - Registered in ``AssetDatabase`` as ``AssetType.SCENE``

----

2. Built-in Default Assets & Shaders
------------------------------------

* **Default Texture (``"default"`` / ``"default_white"``)**: Accessing ``GetTexture("default")`` or ``GetTexture("default_white")`` lazily creates and returns a 1x1 opaque white pixel texture. Protected from deletion.
* **Default Font (``"pixel"``)**: Loaded from embedded memory at editor startup via ``CreateDefaultFonts()``. Protected from deletion.
* **Editor Textures**: Internal UI icons and gizmo sprites are stored separately via ``AddEditorTextureFromMemory`` / ``GetEditorTexture``, isolated from project textures.
* **Engine Shaders**: The editor preloads ``"basic"``, ``"color"``, ``"circle"``, ``"font"``, ``"light"``, and ``"composite"`` from ``assets/shaders/``.

----

3. Texture Filtering & Tilesets
-------------------------------

When loading textures, the ``pixel_art`` boolean flag determines OpenGL minification/magnification filtering, and the optional ``tileset`` flag marks the texture for the editor's **Tileset** panel:

.. code-block:: lua

   -- Pixel art: Nearest-Neighbor filtering (crisp, pixel-perfect edges)
   AssetManager.add_texture("character", "assets/textures/character.png", true)

   -- Pixel art marked as a tileset for the Tilemap Editor
   AssetManager.add_texture("ground_tiles", "assets/textures/tiles.png", true, true)

   -- Smooth: Bilinear filtering (smooth gradients, high-res UI)
   AssetManager.add_texture("background", "assets/textures/bg.png", false)

.. list-table::
   :widths: 30 35 35
   :header-rows: 1

   * - Setting
     - ``pixel_art = true``
     - ``pixel_art = false``
   * - **GL_TEXTURE_MIN_FILTER**
     - ``GL_NEAREST``
     - ``GL_LINEAR``
   * - **GL_TEXTURE_MAG_FILTER**
     - ``GL_NEAREST``
     - ``GL_LINEAR``
   * - **Ideal For**
     - Retro sprites, tilemaps, pixel fonts
     - High-resolution art, soft backgrounds

----

4. Lua API Methods
------------------

.. code-block:: lua

   -- Textures (optional tileset boolean defaults to false)
   local ok = AssetManager.add_texture(name, path, pixel_art)
   local ok = AssetManager.add_texture(name, path, pixel_art, true)

   -- Audio
   local ok = AssetManager.add_music(name, path)
   local ok = AssetManager.add_sound(name, path)

   -- Fonts (name, path, size in points)
   local ok = AssetManager.add_font(name, path, 32.0)

   -- Existence check via AssetType enum
   if AssetManager.has_asset("character", AssetType.TEXTURE) then
       -- Texture is already cached
   end

All ``add_*`` methods return ``true`` on successful load and return ``false`` if the file was missing, unreadable, or already registered under that key.

----

5. AssetDatabase & ``.romp`` Metadata Pipeline
----------------------------------------------

At editor startup, ``Application::Initialize()`` runs ``AssetDatabase::Scan("./assets")`` followed by ``AssetDatabase::ImportAll(ASSET_MANAGER())``:

* **Sidecar Metadata (``.romp``)**: Every recognized asset file gets a companion ``<asset_path>.romp`` JSON file read/written by ``MetaSerializer`` (in ``OTTERUS_FILESYSTEM``).
* **Stored Fields (``AssetMeta``)**:
  * ``uid``: 64-bit unique ``AssetUID`` identifier.
  * ``type``: ``AssetType`` inferred from file extension (``TEXTURE``, ``FONT``, ``MUSIC``, ``SOUNDFX``, ``SCENE``).
  * ``name``: Logical asset key (defaults to file stem; auto-disambiguated with a UID suffix on collision).
  * Import settings: ``pixelArt`` (default ``true``), ``tileset`` (default ``false``), ``tileWidth`` / ``tileHeight`` (default ``16``), and ``fontSize`` (default ``32.0``).
* **Database Operations**: ``AssetDatabase`` provides ``Register``, ``FindByUID``, ``FindByName``, ``FindByPath``, ``GetRecordsByType``, ``UpdateMeta`` (persisting updated import settings to ``.romp``), ``Rename`` (renaming both the source file and ``.romp`` metadata on disk), and ``Remove``.

----

6. Cache Management and Memory Lifecycle
----------------------------------------

* **Keyed Storage**: Assets are stored in ``std::map<std::string, std::shared_ptr<T>>`` indexed by unique string identifiers.
* **Editor Operations**: In C++, ``AssetManager`` also supports ``AddTextureFromMemory``, ``AddFontFromMemory``, ``ChangeAssetName``, ``GetAssetKeyNames``, and ``DeleteAsset`` for the **Assets** browser.
* **Deduplication**: Calling ``add_texture`` or ``add_sound`` with an existing name is safely ignored; the existing resource is preserved.
* **Deallocation**: Resources remain in memory until deleted in the editor or when the application shuts down, triggering RAII cleanup (``glDeleteTextures``, ``glDeleteProgram``, ``Mix_FreeChunk``, ``Mix_FreeMusic``).
