Lua Scripting API Reference
===========================

Otterus2D exposes core engine services, ECS entities, input devices, 2D lighting, state machines, follow cameras, immediate-mode rendering, and resource loaders to Lua 5.5 via Sol3 bindings.

----

1. Script Entry Points & Script Loading
---------------------------------------

Gameplay scripts are loaded from ``./assets/scripts/main.lua``. The engine requires a global ``main`` table containing ``update`` and ``render`` functions:

.. code-block:: lua

   main = {
       [1] = {
           update = function(entity)
               -- Logic update called once per frame
           end
       },
       [2] = {
           render = function(entity)
               -- Render hook
           end
       }
   }

Script Loading Functions
~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 50 50
   :header-rows: 1

   * - Signature
     - Description
   * - ``run_script(path: string) -> bool`` (alias ``O2D_RunScript``)
     - Executes a Lua file immediately; logs an error and returns ``false`` on failure.
   * - ``O2D_LoadScriptTable(scripts: table) -> void`` (alias ``O2D_load_script_table``)
     - Iterates a table of file paths and executes each script in order.

----

2. ECS Entity and Registry
--------------------------

Entity (``Entity``)
~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``Entity(name: string, group: string) -> Entity``
     - Instantiates a new entity in the registry with name and group tags.
   * - ``Entity(id: int) -> Entity``
     - Wraps an existing integer entity ID into an operable script handle.
   * - ``entity:add_component(comp: Component) -> Component``
     - Attaches a component instance and returns its reference.
   * - ``entity:get_component(Type: ComponentType) -> Component?``
     - Returns attached component instance, or ``nil`` if not present.
   * - ``entity:has_component(Type: ComponentType) -> bool``
     - Checks if the entity possesses the specified component type.
   * - ``entity:remove_component(Type: ComponentType) -> void``
     - Detaches the component type from the entity.
   * - ``entity:name() -> string``
     - Returns the entity's identification name tag.
   * - ``entity:group() -> string``
     - Returns the entity's group categorization tag.
   * - ``entity:id() -> int``
     - Returns the underlying integer entity identifier.
   * - ``entity:kill() -> void``
     - Destroys the entity and purges all its component data.

Registry (``Registry``)
~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``Registry.get_entities(...Type: ComponentType) -> runtime_view``
     - Queries entities possessing all specified component types.
   * - ``view:for_each(callback: function(ent: Entity)) -> void``
     - Iterates over each entity matching the view criteria.
   * - ``view:exclude(...Type: ComponentType) -> void``
     - Filters out entities possessing any of the excluded types.
   * - ``Registry.clear() -> void``
     - Purges all entities and components from the active runtime registry.

----

3. Input System
---------------

Input states are queried through static ``Keyboard`` and ``Mouse`` user types.

Keyboard (``Keyboard``)
~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``Keyboard.pressed(key: KeyConstant) -> bool``
     - Returns true continuously while key is held down.
   * - ``Keyboard.just_pressed(key: KeyConstant) -> bool``
     - Returns true only on the initial frame the key is pressed.
   * - ``Keyboard.just_released(key: KeyConstant) -> bool``
     - Returns true only on the frame the key is released.

Key Constants
^^^^^^^^^^^^^

* **Letters**: ``KEY_A`` through ``KEY_Z``
* **Numbers**: ``KEY_0`` through ``KEY_9``
* **Arrows**: ``KEY_UP``, ``KEY_DOWN``, ``KEY_LEFT``, ``KEY_RIGHT``
* **Modifiers**: ``KEY_LCTRL``, ``KEY_RCTRL``, ``KEY_LSHIFT``, ``KEY_RSHIFT``, ``KEY_LALT``, ``KEY_RALT``
* **Controls**: ``KEY_SPACE``, ``KEY_ENTER``, ``KEY_ESC``, ``KEY_BACKSPACE``
* **Functions**: ``KEY_F1`` through ``KEY_F12``
* **Keypad**: ``KP_KEY_0`` through ``KP_KEY_9``, ``KP_KEY_ENTER``

Mouse (``Mouse``)
~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``Mouse.pressed(btn: MouseButton) -> bool``
     - Returns true continuously while mouse button is held down.
   * - ``Mouse.just_pressed(btn: MouseButton) -> bool``
     - Returns true only on the initial frame the button is pressed.
   * - ``Mouse.just_released(btn: MouseButton) -> bool``
     - Returns true only on the frame the button is released.
   * - ``Mouse.screen_position() -> vec2``
     - Returns pixel coordinates relative to the window backbuffer.
   * - ``Mouse.world_position() -> vec2``
     - Returns coordinates transformed into 2D world space.
   * - ``Mouse.wheel_x() -> int``
     - Returns horizontal scroll wheel delta for the current frame.
   * - ``Mouse.wheel_y() -> int``
     - Returns vertical scroll wheel delta for the current frame.
   * - ``Mouse.is_moving() -> bool``
     - Returns true if the mouse pointer moved during the frame.

Mouse Constants
^^^^^^^^^^^^^^^

* ``LEFT_BTN``, ``MIDDLE_BTN``, ``RIGHT_BTN``

----

4. Physics Contacts & Controls
------------------------------

ContactListener (``ContactListener``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 50 50
   :header-rows: 1

   * - Signature
     - Description
   * - ``ContactListener.get_user_data() -> ObjectData?, ObjectData?``
     - Returns active colliding object pair, or ``nil`` if no contact occurred.

Contact Metadata (``ObjectData``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Construct via ``ObjectData(tag, group, isCollider, isTrigger, isFriendly, entityID)`` or ``ObjectData({ tag=..., group=..., isCollider=..., isTrigger=..., isFriendly=..., entityID=... })``.

* ``object.tag``: String tag identifier.
* ``object.group``: String group identifier.
* ``object.entityId`` / ``object.entityID``: Integer ID of the entity (pass to ``Entity(id)``).
* ``object.isTrigger``: True if configured as a sensor/trigger.
* ``object.isCollider``: True if participating in solid physical collisions.
* ``object.isFriendly``: Boolean friendliness flag.
* ``object.contactEntities``: Vector of contacted ``ObjectData`` records.
* ``object:to_string() -> string``: Diagnostic summary string.

Global Physics & Debug Toggles
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 55 45
   :header-rows: 1

   * - Signature
     - Description
   * - ``EnablePhysics()`` / ``O2D_EnablePhysics()``
     - Enables Box2D simulation stepping.
   * - ``DisablePhysics()`` / ``O2D_DisablePhysics()``
     - Pauses Box2D simulation stepping.
   * - ``IsPhysicsEnabled() -> bool`` / ``O2D_IsPhysicsEnabled() -> bool``
     - Returns whether physics stepping is active.
   * - ``EnableRenderColliders()`` / ``O2D_EnableCollisionRendering()``
     - Enables runtime debug collider wireframe overlays.
   * - ``DisableRenderColliders()`` / ``O2D_DisableCollisionRendering()``
     - Disables runtime debug collider overlays.
   * - ``IsRenderCollidersEnabled() -> bool`` / ``O2D_CollisionRenderingEnabled() -> bool``
     - Returns whether collider debug rendering is active.

----

5. Audio Subsystem
------------------

Music (``Music``)
~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``Music.play(name: string, [loops: int = -1]) -> void``
     - Streams background music track (``-1`` loops indefinitely).
   * - ``Music.stop() -> void``
     - Stops active music playback.
   * - ``Music.pause() -> void``
     - Temporarily halts music playback.
   * - ``Music.resume() -> void``
     - Resumes paused music playback.
   * - ``Music.set_volume(volume: int) -> void``
     - Adjusts music volume on a scale from 0 to 100.
   * - ``Music.is_playing() -> bool``
     - Returns true if music is actively streaming.

Sound Effects (``Sound``)
~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``Sound.play(name: string, [loops: int = 0, channel: int = -1]) -> void``
     - Plays sound effect on designated channel (``-1`` selects first free).
   * - ``Sound.stop(channel: int) -> void``
     - Stops playback on specified channel (``-1`` stops all channels).
   * - ``Sound.set_volume(volume: int, channel: int) -> void``
     - Adjusts channel volume on a scale from 0 to 100 (``-1`` applies to all channels).
   * - ``Sound.is_playing(channel: int) -> bool``
     - Returns true if the channel is currently playing audio.

----

6. AssetManager (``AssetManager``)
----------------------------------

.. list-table::
   :widths: 55 45
   :header-rows: 1

   * - Signature
     - Description
   * - ``AssetManager.add_texture(name: string, path: string, pixel_art: bool, [tileset: bool = false]) -> bool``
     - Loads texture into GPU memory (``pixel_art`` toggles nearest vs linear; ``tileset`` exposes it in the Tileset panel).
   * - ``AssetManager.add_music(name: string, path: string) -> bool``
     - Registers streaming audio file (``.mp3``, ``.ogg``, ``.wav``).
   * - ``AssetManager.add_sound(name: string, path: string) -> bool``
     - Loads sound effect audio chunk into memory (``.wav``, ``.ogg``).
   * - ``AssetManager.add_font(name: string, path: string, size: float) -> bool``
     - Generates TrueType font atlas at the given point size.
   * - ``AssetManager.has_asset(name: string, type: AssetType) -> bool``
     - Returns true if an asset key is registered under the specified ``AssetType``.

``AssetType`` Enum
~~~~~~~~~~~~~~~~~~

* ``AssetType.TEXTURE``
* ``AssetType.FONT``
* ``AssetType.SOUNDFX``
* ``AssetType.MUSIC``
* ``AssetType.SCENE``
* ``AssetType.NO_TYPE``

----

7. Camera & FollowCamera
------------------------

Camera Control (``Camera``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``Camera.get() -> Camera2D``
     - Returns a copy of the active ``Camera2D`` instance.
   * - ``Camera.position() -> vec2``
     - Returns current camera position in world coordinates.
   * - ``Camera.set_position(pos: vec2) -> void``
     - Moves camera to target world position.
   * - ``Camera.scale() -> float``
     - Returns current camera zoom factor.
   * - ``Camera.set_scale(scale: float) -> void``
     - Sets camera zoom factor.
   * - ``Camera.width() -> int``
     - Returns viewport pixel width.
   * - ``Camera.height() -> int``
     - Returns viewport pixel height.
   * - ``Camera.get_world_coords(screen_pos: vec2) -> vec2``
     - Converts screen pixel coordinates to world coordinates.
   * - ``Camera.get_screen_coords(world_pos: vec2) -> vec2``
     - Converts world coordinates to screen pixel coordinates.
   * - ``Camera.resize(width: int, height: int) -> void``
     - Resizes the active camera projection viewport dimensions.

Follow Camera (``FollowCamera`` & ``FollowCamParams``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Smoothly tracks a target ``Entity`` within clamped world bounds using linear interpolation (``springback`` in ``[0, 1]``).

* **``FollowCamParams`` Constructors**:
  * ``FollowCamParams({ min_x, min_y, max_x, max_y, scale, springback })``
  * ``FollowCamParams(minX, minY, maxX, maxY, scale, springback)``
* **``FollowCamParams`` Fields**: ``min_x``, ``min_y``, ``max_x``, ``max_y``, ``scale``, ``springback``.
* **``FollowCamera`` Constructor**: ``FollowCamera(params: FollowCamParams, entity: Entity) -> FollowCamera``
* **``FollowCamera`` Methods**:
  * ``cam:update() -> void``
  * ``cam:set_params(params: FollowCamParams) -> void``
  * ``cam:set_entity(entity: Entity) -> void``
  * ``cam:set_springback(springback: float) -> void``
  * ``cam:get_params() -> FollowCamParams``

----

8. 2D Scene Lighting (``SceneLighting``)
----------------------------------------

Controls the scene-wide ambient color and enables/disables the 2D lighting pass at runtime. Individual lights are attached to entities via ``Light`` (:doc:`ecs_components`).

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature / Property
     - Description
   * - ``SceneLighting.get() -> SceneLighting``
     - Returns a reference to the active scene's ``SceneLighting`` object.
   * - ``SceneLighting.set_ambient_color(color: Color) -> void``
     - Sets the ambient light color (clear color of the light map).
   * - ``SceneLighting.get_ambient_color() -> Color``
     - Returns the current ambient ``Color``.
   * - ``SceneLighting.set_enabled(enabled: bool) -> void``
     - Enables or disables the scene lighting pass.
   * - ``SceneLighting.is_enabled() -> bool``
     - Returns true if scene lighting is enabled.
   * - ``lighting.ambient_color`` / ``lighting.enabled``
     - Read/write properties on an instance returned by ``SceneLighting.get()``.

----

9. State Management (``State``, ``StateStack``, ``StateMachine``)
-----------------------------------------------------------------

State (``State``)
~~~~~~~~~~~~~~~~~

* **Constructors**:
  * ``State(name: string) -> State``
  * ``State(name, on_render, on_update, on_enter, on_exit, handle_inputs, variables) -> State``
* **Methods & Fields**:
  * ``state:set_on_enter(fn)``, ``state:set_on_exit(fn)``, ``state:set_on_update(fn)``, ``state:set_on_render(fn)``, ``state:set_handle_inputs(fn)``, ``state:set_variable_table(tbl)``
  * ``state.name``, ``state.variables``, ``state.killState``

StateStack (``StateStack``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Constructor**: ``StateStack() -> StateStack``
* **Methods**: ``push(state)``, ``pop()``, ``change_state(state)``, ``update(dt)``, ``render()``, ``top() -> State``

StateMachine (``StateMachine``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Constructors**: ``StateMachine() -> StateMachine``, ``StateMachine(stateTable: table) -> StateMachine``
* **Methods**:
  * ``sm:add_state(state: State) -> void``
  * ``sm:change_state(name: string, [remove: bool = false, [enterParams]]) -> void``
  * ``sm:update(dt: float) -> void``
  * ``sm:render() -> void``
  * ``sm:current_state() -> string``
  * ``sm:exit_state() -> void``
  * ``sm:destroy() -> void``

----

10. Immediate-Mode Shape Rendering
----------------------------------

Otterus2D exposes primitive types and drawing functions directly to Lua.

Color, UVs, and Shape Primitives
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* ``Color(r: int, g: int, b: int, a: int)`` (fields: ``r``, ``g``, ``b``, ``a``)
* ``UVs(u: float, v: float)`` (fields: ``u``, ``v``, ``uv_width``, ``uv_height``)
* ``Line(p1: vec2, p2: vec2, color: Color)`` (fields: ``p1``, ``p2``, ``color``, ``line_width``)
* ``Rect(position: vec2, height: float, width: float, color: Color)`` (fields: ``position``, ``width``, ``height``, ``color``)
* ``Circle(position: vec2, lineThickness: float, radius: float, color: Color)`` (fields: ``position``, ``lineThickness``, ``radius``, ``color``)
* ``Text(position: vec2, textStr: string, fontName: string, wrap: float, color: Color)`` (fields: ``position``, ``textStr``, ``wrap``, ``color``)

Global Drawing Functions
~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``DrawLine(line: Line)`` or ``DrawLine(p1, p2, color)``
     - Queues a 2D line segment.
   * - ``DrawRect(rect: Rect)`` or ``DrawRect(pos, w, h, color)``
     - Queues an outlined rectangle.
   * - ``DrawFilledRect(rect: Rect)``
     - Queues a filled solid rectangle.
   * - ``DrawCircle(circle: Circle)`` or ``DrawCircle(pos, thickness, radius, color)``
     - Queues a circle outline.
   * - ``DrawText(text: Text)``
     - Queues immediate-mode text with font caching.

----

11. Math, Random, Timing & Window Utilities
-------------------------------------------

Vectors (``vec2``, ``vec3``, ``vec4``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* ``vec2(scalar)`` / ``vec2(x, y)`` with ``x``, ``y``, ``v:length()``, ``v:lengthSq()``
* ``vec3(scalar)`` / ``vec3(x, y, z)`` with ``x``, ``y``, ``z``
* ``vec4(scalar)`` / ``vec4(x, y, z, w)`` with ``x``, ``y``, ``z``, ``w``

Arithmetic operators (``+``, ``-``, ``*``, ``/``) are overloaded for vector-vector and vector-scalar operations.

Free Math, Window & Text Functions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 50 50
   :header-rows: 1

   * - Signature
     - Description
   * - ``distance(v1, v2) -> float``
     - Returns Euclidean distance between two ``vec2``, ``vec3``, or ``vec4`` values.
   * - ``lerp(a: float, b: float, t: float) -> float``
     - Computes linear interpolation between ``a`` and ``b`` by factor ``t``.
   * - ``clamp(val, min, max)``
     - Constrains ``float``, ``double``, or ``int`` value within ``[min, max]``.
   * - ``measure_text(text: string, fontName: string) -> float`` (alias ``O2D_MeasureText``)
     - Measures rendered pixel width of ``text`` using a loaded font (returns ``-1`` if missing).
   * - ``GetDeltaTime() -> float`` (alias ``O2D_DeltaTime``)
     - Returns frame delta time in seconds.
   * - ``WindowWidth() -> int`` / ``WindowHeight() -> int`` (aliases ``O2D_WindowWidth``, ``O2D_WindowHeight``)
     - Returns the engine target window width and height in pixels.
   * - ``get_ticks() -> uint32`` (alias ``O2D_GetTicks``)
     - Returns milliseconds elapsed since SDL initialization.

Random Generators (``RandomInt``, ``RandomFloat``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* ``RandomInt()`` / ``RandomInt(min: uint32, max: uint32)`` → ``rng:get_value() -> int``
* ``RandomFloat()`` / ``RandomFloat(min: float, max: float)`` → ``rng:get_value() -> float``

Precision Timer (``Timer``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 35 65
   :header-rows: 1

   * - Signature
     - Description
   * - ``Timer() -> Timer``
     - Instantiates a new inactive timer.
   * - ``timer:start() -> void``
     - Begins tracking elapsed time.
   * - ``timer:stop() -> void``
     - Halts timer.
   * - ``timer:restart() -> void``
     - Halts and immediately restarts timer from zero.
   * - ``timer:pause() -> void``
     - Temporarily halts elapsed time accumulation.
   * - ``timer:resume() -> void``
     - Resumes a paused timer.
   * - ``timer:elapsed_ms() -> int``
     - Returns elapsed time in milliseconds.
   * - ``timer:elapsed_sec() -> float``
     - Returns elapsed time in seconds.
   * - ``timer:is_running() -> bool``
     - Returns true if the timer is actively ticking.
   * - ``timer:is_paused() -> bool``
     - Returns true if the timer is currently paused.

----

12. Logging and Diagnostics
---------------------------

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``OTLog(...)`` / ``OTLog.log(...)`` / ``OT_log(...)`` / ``Logger.log(...)``
     - Writes info message (supports ``string.format`` when multiple args start with a format string) to stdout and the editor Console.
   * - ``OTLog.warn(...)`` / ``OT_warn(...)`` / ``OTWarn(...)`` / ``Logger.warn(...)``
     - Writes warning message with Lua source origin to Console.
   * - ``OTLog.error(...)`` / ``OT_error(...)`` / ``OTError(...)`` / ``Logger.error(...)``
     - Writes error message with Lua source origin to Console.
   * - ``assert(cond: bool, [message: string, ...args]) -> ...``
     - Logs formatted failure via ``OT_error`` and invokes Lua's ``assert``.
