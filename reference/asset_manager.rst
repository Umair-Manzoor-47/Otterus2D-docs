AssetManager Reference
======================

The ``AssetManager`` (owned by ``MainRegistry``) provides centralized loading, caching, renaming, deletion, and lifecycle management for GPU textures, GLSL shaders, TrueType fonts, and audio tracks in Otterus2D.

----

1. Supported Asset Formats
--------------------------

.. list-table::
   :widths: 25 25 25 25
   :header-rows: 1

   * - Asset Type
     - Supported Formats
     - Underlying Loader
     - GPU / Memory Storage
   * - **Textures**
     - ``.png``, ``.jpg``, ``.bmp``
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
     - ``.mp3``, ``.ogg``, ``.wav``
     - SDL2_mixer (``Mix_Music``)
     - Streamed from disk / memory
   * - **Sound Effects (SFX)**
     - ``.wav``, ``.ogg``
     - SDL2_mixer (``Mix_Chunk``)
     - Pre-loaded audio chunk buffer

----

2. Built-in Default Assets & Shaders
------------------------------------

* **Default Texture (``"default"`` / ``"default_white"``)**: Accessing ``GetTexture("default")`` or ``GetTexture("default_white")`` lazily creates and returns a 1x1 opaque white pixel texture.
* **Default Font (``"pixel"``)**: Loaded from embedded memory at editor startup via ``CreateDefaultFonts()``.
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

5. Cache Management and Memory Lifecycle
----------------------------------------

* **Keyed Storage**: Assets are stored in ``std::map<std::string, std::shared_ptr<T>>`` indexed by unique string identifiers.
* **Editor Operations**: In C++, ``AssetManager`` also supports ``AddTextureFromMemory``, ``AddFontFromMemory``, ``ChangeAssetName``, ``GetAssetKeyNames``, and ``DeleteAsset`` (protecting internal editor textures from deletion) for the **Assets** browser.
* **Deduplication**: Calling ``add_texture`` or ``add_sound`` with an existing name is safely ignored; the existing resource is preserved.
* **Deallocation**: Resources remain in memory until deleted in the editor or when the application shuts down, triggering RAII cleanup (``glDeleteTextures``, ``glDeleteProgram``, ``Mix_FreeChunk``, ``Mix_FreeMusic``).
