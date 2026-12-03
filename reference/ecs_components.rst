ECS Components Reference
========================

In Otterus2D, components are plain data structures managed by EnTT. Gameplay logic is handled exclusively by systems (``RenderSystem``, ``LightingSystem``, ``PhysicsSystem``, ``AnimationSystem``, ``RenderShapeSystem``, ``RenderUISystem``, ``ScriptingSystem``).

.. image:: ../media/diagrams/ecs_architecture.svg
   :alt: ECS Architecture Data Flow
   :align: center
   :width: 100%

----

Component Summary
-----------------

.. list-table::
   :widths: 25 20 30 25
   :header-rows: 1

   * - Component
     - Lua Usertype
     - Purpose
     - Handled By
   * - ``TransformComponent``
     - ``Transform``
     - World position, scale, and rotation.
     - ``RenderSystem``, ``PhysicsSystem``, ``LightingSystem``
   * - ``SpriteComponent``
     - ``Sprite``
     - Texture rendering, dimensions, UV coordinates, layer sorting, visibility.
     - ``RenderSystem``
   * - ``AnimationComponent``
     - ``Animation``
     - Frame-based sprite sheet animation parameters.
     - ``AnimationSystem``
   * - ``LightComponent``
     - ``Light``
     - 2D point light or directional spotlight parameters.
     - ``LightingSystem``
   * - ``BoxColliderComponent``
     - ``BoxCollider``
     - Axis-aligned bounding box for collision bounds and debug rendering.
     - ``PhysicsSystem``, ``RenderShapeSystem``
   * - ``CircleColliderComponent``
     - ``CircleCollider``
     - Radial bounding area for collision bounds and debug rendering.
     - ``PhysicsSystem``, ``RenderShapeSystem``
   * - ``PhysicsComponent``
     - ``PhysicsComponent``
     - Box2D rigid body configuration and simulation handle.
     - ``PhysicsSystem``
   * - ``RigidBodyComponent``
     - ``RigidBody``
     - Simple non-Box2D kinematic velocity vector.
     - ``PhysicsSystem``
   * - ``TextComponent``
     - ``TextComponent``
     - TrueType font rendering, text string, wrap, and color.
     - ``RenderUISystem``
   * - ``TileComponent``
     - *(Internal)*
     - Marks tilemap entities for layer filtering, serialization, and editor separation.
     - ``RenderSystem``, ``TilemapLoader``
   * - ``ScriptComponent``
     - *(Internal)*
     - C++ engine hook running ``main.lua``.
     - ``ScriptingSystem``
   * - ``Identification``
     - *(Internal)*
     - Entity name, group, and integer ID metadata; queried via ``entity:name()`` and ``entity:group()``.
     - ``Registry``

----

1. TransformComponent (``Transform``)
-------------------------------------

Defines spatial transformation in 2D world space.

Constructor Signatures
~~~~~~~~~~~~~~~~~~~~~~

* ``Transform(position: vec2, scale: vec2, rotation: float) -> Transform``
* ``Transform(x: float, y: float, scale_x: float, scale_y: float, rotation: float) -> Transform``

Fields
~~~~~~

.. list-table::
   :widths: 20 20 20 40
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``position``
     - ``vec2``
     - ``(0.0, 0.0)``
     - World coordinates (x, y).
   * - ``scale``
     - ``vec2``
     - ``(1.0, 1.0)``
     - Scaling factor along x and y axes.
   * - ``rotation``
     - ``float``
     - ``0.0``
     - Rotation angle in degrees.

Methods
~~~~~~~

* ``transform:to_string() -> string``: Returns formatted diagnostic string of current values.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local transform = entity:add_component(
       Transform(vec2(100.0, 200.0), vec2(1.0, 1.0), 0.0)
   )

   transform.position = vec2(150.0, 250.0)
   transform.rotation = 45.0

----

2. SpriteComponent (``Sprite``)
-------------------------------

Defines visual appearance using a cached texture from ``AssetManager``.

Constructor Signature
~~~~~~~~~~~~~~~~~~~~~

* ``Sprite(texture_name: string, width: float, height: float, start_x: int, start_y: int, layer: int) -> Sprite``

Fields
~~~~~~

.. list-table::
   :widths: 20 20 20 40
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``texture_name``
     - ``string``
     - ``""``
     - Key of the loaded texture in ``AssetManager`` (or ``"default"`` for 1x1 white).
   * - ``width``
     - ``float``
     - ``0.0``
     - Rendered width in world units.
   * - ``height``
     - ``float``
     - ``0.0``
     - Rendered height in world units.
   * - ``start_x``
     - ``int``
     - ``0``
     - Tile column offset within sprite sheet.
   * - ``start_y``
     - ``int``
     - ``0``
     - Tile row offset within sprite sheet.
   * - ``layer``
     - ``int``
     - ``0``
     - Render sorting order (lower draws first).
   * - ``color``
     - ``Color``
     - ``(255, 255, 255, 255)``
     - RGBA tint multiplier.
   * - ``isHidden``
     - ``bool``
     - ``false``
     - Skips rendering when ``true``.
   * - ``uvs``
     - ``UVs``
     - ``{ u=0, v=0, uv_width=0, uv_height=0 }``
     - UV coordinates structure.

Methods
~~~~~~~

.. list-table::
   :widths: 35 65
   :header-rows: 1

   * - Signature
     - Description
   * - ``sprite:generate_uvs() -> void``
     - Computes texture coordinates based on texture dimensions (falls back to full ``[0, 1]`` UVs if missing).
   * - ``sprite:to_string() -> string``
     - Returns formatted debug representation.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local sprite = entity:add_component(
       Sprite("player_tex", 32.0, 32.0, 0, 0, 1)
   )
   sprite:generate_uvs()
   sprite.isHidden = false

----

3. AnimationComponent (``Animation``)
-------------------------------------

Cycles UV coordinates of a ``Sprite`` across frames in a sprite sheet.

Constructor Signature
~~~~~~~~~~~~~~~~~~~~~

* ``Animation([num_frames: int = 1, frame_rate: int = 1, frame_offset: int = 0, is_vertical: bool = false, looped: bool = false]) -> Animation``

Fields
~~~~~~

.. list-table::
   :widths: 25 15 15 45
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``num_frames``
     - ``int``
     - ``1``
     - Total number of animation frames.
   * - ``frame_rate``
     - ``int``
     - ``1``
     - Playback speed in frames per second.
   * - ``frame_Offset``
     - ``int``
     - ``0``
     - Starting frame index offset.
   * - ``current_frame``
     - ``int``
     - ``0``
     - Currently active frame index.
   * - ``is_vertical``
     - ``bool``
     - ``false``
     - True if frames are stacked vertically.
   * - ``looped``
     - ``bool``
     - ``false``
     - True to loop playback indefinitely.

Methods
~~~~~~~

* ``anim:reset() -> void``: Resets current frame to 0 and updates the start time.
* ``anim:to_string() -> string``: Returns diagnostic animation state.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local anim = entity:add_component(
       Animation(6, 12, 0, false, true)
   )
   anim:reset()

----

4. LightComponent (``Light``)
-----------------------------

Attaches a 2D point light or directional spotlight processed by ``LightingSystem`` when ``SceneLighting`` is enabled. Spotlights use the entity's ``TransformComponent.rotation`` (in degrees) as their aim direction.

Constructor Signatures
~~~~~~~~~~~~~~~~~~~~~~

* ``Light() -> Light``
* ``Light(color: Color, intensity: float, radius: float) -> Light``
* ``Light(color: Color, intensity: float, radius: float, falloff: float) -> Light``
* ``Light(color: Color, intensity: float, radius: float, falloff: float, offset: vec2) -> Light``
* ``Light(r: int, g: int, b: int, a: int, intensity: float, radius: float) -> Light``

Fields
~~~~~~

.. list-table::
   :widths: 20 15 20 45
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``color``
     - ``Color``
     - ``(255, 255, 255, 255)``
     - RGBA light color and alpha multiplier.
   * - ``offset``
     - ``vec2``
     - ``(0.0, 0.0)``
     - Offset from entity ``Transform.position``.
   * - ``intensity``
     - ``float``
     - ``1.0``
     - Brightness multiplier applied in the light map.
   * - ``radius``
     - ``float``
     - ``150.0``
     - Light radius in world pixels.
   * - ``falloff``
     - ``float``
     - ``2.0``
     - Attenuation exponent in ``pow(1.0 - dist, falloff)`` (clamped to ``>= 0.01``).
   * - ``isSpotlight``
     - ``bool``
     - ``false``
     - Enables cone attenuation oriented along ``Transform.rotation``.
   * - ``innerAngle``
     - ``float``
     - ``15.0``
     - Full-brightness inner cone half-angle in degrees.
   * - ``outerAngle``
     - ``float``
     - ``30.0``
     - Outer fade-to-zero cone half-angle in degrees.
   * - ``castShadows``
     - ``bool``
     - ``false``
     - Shadow casting flag serialized with the component.

Methods
~~~~~~~

* ``light:to_string() -> string``: Returns formatted diagnostic string.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local lantern = Entity("Lantern", "Lights")
   lantern:add_component(Transform(vec2(200.0, 150.0), vec2(1.0, 1.0), 0.0))

   local light = lantern:add_component(
       Light(Color(255, 195, 96, 255), 0.9, 128.0, 2.0)
   )

----

5. BoxColliderComponent (``BoxCollider``)
-----------------------------------------

Defines an axis-aligned rectangular boundary for physics fixtures or debug rendering.

Constructor Signature
~~~~~~~~~~~~~~~~~~~~~

* ``BoxCollider(width: int, height: int, offset: vec2) -> BoxCollider``

Fields
~~~~~~

.. list-table::
   :widths: 20 20 20 40
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``width``
     - ``int``
     - ``4``
     - Box width in pixels/units.
   * - ``height``
     - ``int``
     - ``4``
     - Box height in pixels/units.
   * - ``offset``
     - ``vec2``
     - ``(0.0, 0.0)``
     - Offset relative to entity transform.
   * - ``is_colliding``
     - ``bool``
     - ``false``
     - Flag set when an intersection occurs.

Methods
~~~~~~~

* ``box:to_string() -> string``: Returns formatted diagnostic string.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local box = entity:add_component(
       BoxCollider(32, 32, vec2(0.0, 0.0))
   )

----

6. CircleColliderComponent (``CircleCollider``)
-----------------------------------------------

Defines a radial boundary for physics fixtures or simple distance-based collision queries.

Constructor Signatures
~~~~~~~~~~~~~~~~~~~~~~

* ``CircleCollider(radius: float) -> CircleCollider``
* ``CircleCollider(radius: float, offset: vec2) -> CircleCollider``

Fields
~~~~~~

.. list-table::
   :widths: 20 20 20 40
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``radius``
     - ``float``
     - ``4.0``
     - Radius of the collision circle.
   * - ``offset``
     - ``vec2``
     - ``(0.0, 0.0)``
     - Center offset relative to transform.
   * - ``is_colliding``
     - ``bool``
     - ``false``
     - Flag set when an intersection occurs.

Methods
~~~~~~~

* ``circle:to_string() -> string``: Returns formatted diagnostic string.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local circle = entity:add_component(CircleCollider(16.0))

----

7. PhysicsComponent (``PhysicsComponent``)
------------------------------------------

Wraps a Box2D physical body (``b2Body``) for rigid-body dynamics, forces, collision filtering, and contacts.

Constructor Signature
~~~~~~~~~~~~~~~~~~~~~

* ``PhysicsComponent(attribs: PhysicsAttributes) -> PhysicsComponent`` (also callable via ``PhysicsComponent.new(attribs)``)

Attributes (``PhysicsAttributes``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Construct via ``PhysicsAttributes()`` or ``PhysicsAttributes(table)``.

.. list-table::
   :widths: 25 20 25 30
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``type``
     - ``BodyType``
     - ``BodyType.STATIC``
     - Body mode: ``STATIC``, ``KINEMATIC``, ``DYNAMIC``.
   * - ``density``
     - ``float``
     - ``1.0``
     - Material mass density.
   * - ``friction``
     - ``float``
     - ``0.2``
     - Surface friction coefficient.
   * - ``restitution``
     - ``float``
     - ``0.2``
     - Bounciness (restitution coefficient).
   * - ``restitutionThreshold``
     - ``float``
     - ``1.0``
     - Minimum relative velocity for bounce response.
   * - ``gravityScale``
     - ``float``
     - ``1.0``
     - Multiplier for global gravity.
   * - ``isSensor``
     - ``bool``
     - ``false``
     - If true, detects overlap without physical reaction.
   * - ``fixedRotation``
     - ``bool``
     - ``true``
     - Prevents rotational torque from external forces.
   * - ``boxShape``
     - ``bool``
     - ``true``
     - True to build a Box2D box fixture.
   * - ``circle``
     - ``bool``
     - ``false``
     - True to build a Box2D circle fixture.
   * - ``position``
     - ``vec2``
     - ``(0.0, 0.0)``
     - Initial world position (top-left of bounding box).
   * - ``scale``
     - ``vec2``
     - ``(1.0, 1.0)``
     - Scale factor applied to fixture extents.
   * - ``boxSize``
     - ``vec2``
     - ``(0.0, 0.0)``
     - Width and height when ``boxShape`` is true.
   * - ``offset``
     - ``vec2``
     - ``(0.0, 0.0)``
     - Position offset applied at body initialization.
   * - ``radius``
     - ``float``
     - ``0.0``
     - Circle radius when ``circle`` is true.
   * - ``filterCategory``
     - ``uint16``
     - ``0``
     - Collision category bitmask.
   * - ``filterMask``
     - ``uint16``
     - ``0``
     - Collision accepted mask bitmask.
   * - ``groupIndex``
     - ``int16``
     - ``0``
     - Box2D collision group override index.
   * - ``objectData``
     - ``ObjectData``
     - ``{}``
     - Contact metadata passed to ``ContactListener`` (table key is ``ObjectData`` when passing a Lua table to ``PhysicsAttributes(table)``).

Runtime Methods
~~~~~~~~~~~~~~~

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Signature
     - Description
   * - ``physics:linear_impulse(impulse: vec2) -> void``
     - Applies sudden directional impulse force at body position.
   * - ``physics:angular_impulse(impulse: float) -> void``
     - Applies rotational torque impulse.
   * - ``physics:set_linear_velocity(velocity: vec2) -> void``
     - Assigns body linear velocity vector.
   * - ``physics:get_linear_velocity() -> vec2``
     - Returns current body linear velocity vector.
   * - ``physics:set_angular_velocity(velocity: float) -> void``
     - Assigns rotational velocity.
   * - ``physics:get_angular_velocity() -> float``
     - Returns current rotational velocity.
   * - ``physics:set_gravity_scale(scale: float) -> void``
     - Overrides global gravity scale for this body.
   * - ``physics:set_transform(position: vec2) -> void``
     - Teleports body to target world position.
   * - ``physics:set_transform(x: float, y: float) -> void``
     - Teleports body to target ``(x, y)`` world coordinates.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local attr = PhysicsAttributes()
   attr.type = BodyType.DYNAMIC
   attr.density = 1.0
   attr.friction = 0.3
   attr.boxShape = true
   attr.boxSize = vec2(32.0, 32.0)
   attr.fixedRotation = true

   local physics = entity:add_component(PhysicsComponent(attr))
   physics:linear_impulse(vec2(0.0, -5.0))

----

8. RigidBodyComponent (``RigidBody``)
-------------------------------------

Lightweight, non-Box2D kinematic velocity component for simple programmatic movement.

Constructor Signature
~~~~~~~~~~~~~~~~~~~~~

* ``RigidBody(velocity: vec2) -> RigidBody``

Fields
~~~~~~

.. list-table::
   :widths: 20 20 20 40
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``velocity``
     - ``vec2``
     - ``(0.0, 0.0)``
     - Linear velocity vector in world units.

Methods
~~~~~~~

* ``rb:to_string() -> string``: Returns formatted diagnostic string.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local rb = entity:add_component(RigidBody(vec2(150.0, 0.0)))
   rb.velocity = vec2(200.0, 0.0)

----

9. TextComponent (``TextComponent``)
------------------------------------

Renders TrueType text using a font loaded in ``AssetManager`` (built-in default font key is ``"pixel"``).

Constructor Signatures
~~~~~~~~~~~~~~~~~~~~~~

* ``TextComponent(font_name: string, text: string) -> TextComponent``
* ``TextComponent(text: string, font_name: string, padding: int, wrap: float, color: Color) -> TextComponent``

Fields
~~~~~~

.. list-table::
   :widths: 20 20 20 40
   :header-rows: 1

   * - Field
     - Type
     - Default
     - Description
   * - ``textStr``
     - ``string``
     - ``""``
     - The string content to render.
   * - ``fontName``
     - ``string``
     - ``"pixel"``
     - Font identifier in ``AssetManager``.
   * - ``padding``
     - ``int``
     - ``0``
     - Pixel spacing between characters.
   * - ``wrap``
     - ``float``
     - ``-1.0``
     - Max width before wrapping (``-1.0`` disables wrap).
   * - ``color``
     - ``Color``
     - ``(255, 255, 255, 255)``
     - Text color tint.
   * - ``isHidden``
     - ``bool``
     - ``false``
     - Toggle visibility without removing component.

Methods
~~~~~~~

* ``text:to_string() -> string``: Returns formatted diagnostic string.

Lua Usage
~~~~~~~~~

.. code-block:: lua

   local text = entity:add_component(
       TextComponent("pixel", "Score: 100")
   )
   text.textStr = "Score: 250"
