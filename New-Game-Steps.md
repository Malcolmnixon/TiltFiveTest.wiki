Writing games with TiltFiveTools involves the following steps:
1. Create a custom player scene inheriting from `addons/tiltfive_tools/staging/player.tscn'
   * Set the Origin "Gameboard Scale" as desired (10 means 10x reduction in size)
   * Add functionality - such as a pointer from `addons/tiltfive_tools/functions/pointer.tscn`
3. Create an initial game scene inheriting from `addons/tiltfive_tools/staging/scene.tscn`
   * Add objects to the scene
4. Create a staging scene inheriting from `addons/tiltfive_tools/staging/staging.tscn`
   * Set the stage "Main Scene" to point to the initial game scene
   * Set the T5Manager "Glasses Scene" to point to the custom player scene
   * Add functionality - such as a PC spectator camera from `addons/tiltfive_tools/objects/spectator_camera.tscn`