How to Add 2D Lighting
======================

Otterus2D includes a 2D lighting pipeline powered by ``LightingSystem``, ``SceneLighting``, and ``LightComponent`` (bound to Lua as ``Light``). It supports ambient scene tinting, radial point lights with configurable falloff, and directional spotlights.

----

1. Enabling Scene Lighting & Ambient Color
------------------------------------------

Scene lighting is enabled by default. You can toggle it or adjust the ambient color either in the editor (**Scene** toolbar → **Lighting** popup) or at runtime from Lua via ``SceneLighting``:

.. code-block:: lua

   -- Ensure lighting pass is active
   SceneLighting.set_enabled(true)

   -- Set a cool night-time ambient tint (RGBA 0..255)
   SceneLighting.set_ambient_color(Color(38, 48, 92, 255))

When lighting is enabled, unlit areas are multiplied by ``ambientColor``. Setting ``ambientColor`` to ``Color(255, 255, 255, 255)`` keeps the scene fully lit; darker values create twilight or night atmospheres where point lights and spotlights stand out.

----

2. Creating a Point Light
-------------------------

Attach both a ``Transform`` and a ``Light`` component to an entity. The light's world center is ``transform.position + light.offset``:

.. code-block:: lua

   local lantern = Entity("Lantern", "Lights")
   lantern:add_component(Transform(vec2(212.0, 140.0), vec2(1.0, 1.0), 0.0))

   -- Light(color, intensity, radius, falloff)
   local light = lantern:add_component(
       Light(Color(255, 194, 97, 255), 0.92, 128.0, 2.0)
   )

* ``radius`` defines the light reach in world pixels.
* ``intensity`` scales brightness inside the additive light map.
* ``falloff`` controls attenuation via ``pow(1.0 - dist, falloff)``. Higher values produce a tighter core and softer outer edge.

----

3. Creating a Directional Spotlight
-----------------------------------

Set ``isSpotlight = true`` and configure ``innerAngle`` and ``outerAngle`` (in degrees). The spotlight points along ``Transform.rotation`` (in degrees):

.. code-block:: lua

   local flashlight = Entity("Flashlight", "Lights")
   local transform = flashlight:add_component(
       Transform(vec2(320.0, 240.0), vec2(1.0, 1.0), 0.0)
   )

   local spot = flashlight:add_component(
       Light(Color(255, 245, 210, 255), 1.2, 220.0, 1.5)
   )
   spot.isSpotlight = true
   spot.innerAngle = 15.0
   spot.outerAngle = 32.0

   -- Rotate toward +Y (90 degrees)
   transform.rotation = 90.0

----

4. Animating Lights at Runtime
------------------------------

Because ``Light`` fields are mutable references, you can animate intensity, color, or radius each frame (for example, lantern flicker or a day/night cycle):

.. code-block:: lua

   local time = 0.0

   function UpdateLantern(light, dt)
       time = time + dt * 3.0
       local flicker = 1.0 + math.sin(time) * 0.06
       light.intensity = 0.92 * flicker
   end
