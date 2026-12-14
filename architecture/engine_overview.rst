Engine Architecture and Overview
================================

Otterus2D is a 2D game engine built with C++20 and OpenGL 4.5 Core, utilizing an EnTT-based Entity Component System (ECS), Box2D physics, and Lua scripting via Sol3.

----

1. Subsystem Hierarchy and Dependencies
---------------------------------------

The engine uses a layered static library architecture with a strict one-way dependency chain:

.. image:: ../media/diagrams/subsystem_hierarchy.svg
   :alt: Otterus2D Subsystem Hierarchy
   :align: center
   :width: 100%

Module Breakdown
~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 22 25 53
   :header-rows: 1

   * - Module
     - Key Dependencies
     - Responsibility
   * - ``OTTERUS_LOGGER``
     - ``fmt``
     - Timestamped logging, Lua stack/origin capture, and console log sinks.
   * - ``OTTERUS_UTILITIES``
     - ``SDL2``, ``SDL2_mixer``
     - ``Timer``, ``RandomIntGenerator``, ``RandomFloatGenerator``, ``AssetUID``, ``AssetMeta``, ``StringUtilities``, SDL smart-pointer wrappers, and bit/map helpers.
   * - ``OTTERUS_WINDOW``
     - ``SDL2``
     - OS window lifecycle, OpenGL context setup, and ``Keyboard`` / ``Mouse`` input state polling.
   * - ``OTTERUS_RENDERING``
     - ``GLAD``, ``SOIL``, ``GLM``, OpenGL
     - Sprite, line, rect, circle, text, and light batch renderers; ``Camera2D``; shaders; ``Framebuffer``; ``SceneLighting``.
   * - ``OTTERUS_PHYSICS``
     - ``Box2D`` (2.4.1)
     - Box2D world wrappers, ``ContactListener``, collision filter categories, and ``ObjectData`` contact metadata.
   * - ``OTTERUS_SOUND``
     - ``SDL2``, ``SDL2_mixer``
     - Streaming ``MusicPlayer`` and 16-channel ``SoundFxPlayer``.
   * - ``OTTERUS_FILESYSTEM``
     - ``RapidJSON``, ``tinyfiledialogs``
     - ``JSONSerializer``, ``JSONDeserializer``, ``MetaSerializer`` (``.romp`` sidecars), ``PathUtilities``, and native Open/Save file dialogs (``FileDialog``).
   * - ``OTTERUS_CORE``
     - All subsystems, ``EnTT``, ``Lua``, ``Sol3``
     - ECS ``Registry`` / ``MainRegistry``, ``Entity``, components, ``AssetManager``, ``AssetDatabase``, ``SceneData`` / ``SceneLoader``, ``TilemapLoader``, ``StateStack`` / ``StateMachine``, ``FollowCamera``, and core systems.
   * - ``OTTERUS_EDITOR``
     - ``OTTERUS_CORE``, ``OTTERUS_FILESYSTEM``, ``ImGui``
     - Docking editor host, scene/tilemap viewports, gizmos, tile tools, command undo/redo, and inspectors.

Architectural Rules
~~~~~~~~~~~~~~~~~~~

* **No Inverted Dependencies**: Specialized subsystems (``Rendering``, ``Physics``, ``Sound``, ``Window``, ``Filesystem``) never include headers from ``Core`` or ``Editor``.
* **Decoupled Communication**: Physics and rendering do not communicate directly; they are coordinated through ``OTTERUS_CORE`` systems.
* **Resource Encapsulation**: Low-level handles (OpenGL IDs, SDL pointers) are managed via RAII or centrally through ``AssetManager``.

----

2. Frame Execution Lifecycle
----------------------------

.. image:: ../media/diagrams/frame_lifecycle.svg
   :alt: Frame Execution Lifecycle
   :align: center
   :width: 100%

Each frame runs sequentially on the main thread across four distinct stages:

.. list-table::
   :widths: 18 52 30
   :header-rows: 1

   * - Stage
     - Operation
     - Handled By
   * - **1. Input**
     - Polls SDL2 OS events, routes events to ImGui, updates ``Keyboard`` / ``Mouse`` states, and advances frame delta time.
     - ``OTTERUS_WINDOW``, ``InputManager``, ``CoreEngineData``
   * - **2. Logic Update**
     - Updates active ``Camera2D``, runs ``main.lua`` update hooks, steps Box2D at 60 Hz (``1/60s``), syncs physics transforms, and advances sprite animations.
     - ``ScriptingSystem``, ``PhysicsSystem``, ``AnimationSystem``
   * - **3. Render**
     - Renders layer-sorted sprites (with optional lighting pass and light-map compositing), debug collider shapes, and TrueType UI text into an offscreen FBO.
     - ``LightingSystem``, ``RenderSystem``, ``RenderShapeSystem``, ``RenderUISystem``
   * - **4. Presentation**
     - Renders the ImGui docking editor shell, blits FBO viewports, updates platform viewports, and swaps window buffers.
     - ``OTTERUS_EDITOR``, ``SDL_GL_SwapWindow``

----

3. Registry Separation & Context Storage
----------------------------------------

Otterus2D separates global engine services from per-scene runtime state:

* **Global Engine Singletons (``MainRegistry``)**:
  ``MAIN_REGISTRY()`` owns long-lived services shared across all scenes: ``AssetManager``, ``AssetDatabase``, ``MusicPlayer``, ``SoundFxPlayer``, ``Renderer``, ``ScriptingSystem``, ``RenderSystem``, ``LightingSystem``, ``RenderShapeSystem``, ``RenderUISystem``, ``AnimationSystem``, ``PhysicsSystem``, plus editor UI holders (``DisplayHolder``, ``EditorFramebuffers``, ``GridSystem``).
* **Scene Edit vs. Runtime Registries (``SceneObject``)**:
  Each scene maintains an authoring ``Registry`` (edited in the Tilemap Editor, Scene Hierarchy, and Inspector) and a separate ``RuntimeRegistry``. When pressing **Play**, ``SceneObject::CopySceneToRuntime()`` clones all non-script entities into the runtime registry and populates its ``ctx()`` with a per-scene ``Camera2D``, ``SceneLighting``, ``sol::state``, ``b2World`` (``PhysicsWorld``), and ``ContactListener``. Clicking **Stop** tears down the runtime registry without altering authored scene data.

----

4. 2D Lighting & Rendering Pipeline
-----------------------------------

When ``SceneLighting.enabled`` is ``true`` (the default), ``SceneDisplay::RenderScene()`` runs a two-buffer lighting pass:

1. ``LightingSystem::BeginScenePass()`` binds an internal offscreen scene FBO and clears it transparently.
2. ``RenderSystem::Update()`` draws all visible, frustum-culled sprites sorted by ``layer`` into the scene FBO.
3. ``LightingSystem::Update()`` renders every ``LightComponent`` into a separate light-map FBO cleared with ``SceneLighting.ambientColor`` using additive blending (``GL_ONE, GL_ONE``) and the ``light`` shader, then composites the scene and light map onto the target viewport FBO using the ``composite`` shader (multiplying ``sceneColor.rgb * lightColor``).
4. ``RenderShapeSystem`` (collider debug overlays when enabled) and ``RenderUISystem`` (screen-space ``TextComponent`` rendering via its own 640x480 UI camera) draw on top of the composited result.

----

5. Core Design Decisions
------------------------

* **Single-Threaded Execution**: OpenGL calls, Box2D simulation, and Lua execution all reside on the main thread.
* **Fixed-Timestep Physics**: Box2D steps at ``1 / 60`` seconds using configurable velocity/position iterations and gravity from ``CoreEngineData`` (default gravity ``9.8``, ``12`` pixels per meter).
* **Deferred Physics Mutations**: Box2D bodies must not be destroyed inside collision callbacks; entity destruction must be deferred until the step completes.
* **Scene & Tilemap Persistence**: ``SceneLoader`` serializes full scenes (``SceneData`` canvas, lighting, layers, and all non-script entities via ``ComponentSerializer``) to ``.otscene`` JSON files, while ``TilemapLoader`` imports/exports standalone ``.json`` tilemap layers.

----

6. Related Documents
--------------------

* :doc:`editor_overview`: Editor workspace panels, tileset/tilemap tools, gizmos, undo/redo, and scene persistence.
* :doc:`../reference/ecs_components`: Field definitions and Lua usage for all engine components.
* :doc:`../reference/lua_api`: Global functions, input queries, states, lighting, audio, and logging interfaces.
* :doc:`../reference/asset_manager`: Texture, shader, font, and audio caching mechanics.
