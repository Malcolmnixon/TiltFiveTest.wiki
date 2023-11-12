# Scaling Scenes
Most objects are designed for 1:1 world scale, however the TiltFive board is small and most games want to show "minatures". To do this:
1. Design the scenes at a 1:1 world scale
2. Configure the players Origin "Gameboard Scale" to shrink the world (a value of 'N' shrinks the scene by a factor of 'N')

# Creating Player Characters
The TiltFive Tools staging scene has a script to spawn characters for as many players as are playing the game. To use this:
1. Create a custom character scene inheriting from `addons/tiltfive_tools/staging/character.tscn`
2. Add the character nodes (CharacterBody3D, RigidBody3D, MeshInstance3D, etc)
3. In the custom game scenes, set the "Character Scene" to point to the custom character scene

# Controlling Characters
The body (CharacterBody3D or RigidBody3D) in the custom character scene can access the `player` from the root character script. This player value is set when the scene creates new characters for the players. A script must be added to the body to:
1. Get the parent `player` and then gets its `wand` node
2. Subscribe to the wand events:
   * `button_pressed(name : String)`
   * `button_released(name : String)`
   * `input_float_changed(name : String, value : float)`
   * `input_vector2_changed(name : String, value : Vector2)`
3. Handle these events to drive the CharacterBody/RigidBody3D

# Scene Following Character
When the scene is larger than the game board, it's common to want the character to stay in the middle of the board. This can be achieved in the character body script:
1. Get the parent `player` and then its `origin` node
2. In the `_process` function:
   * Set the origin `global_position` to the character body `global_position`

Rather than having the origin track a single character, it may be desired to track the average position of all characters. To achieve this in the body script:
1. Get the parent `player` and then its `origin` node
2. In the `_process` function:
   * Get the current scene using `var scene := T5ToolsStaging.instance.current_scene`
   * Get the array of all characters using `var characters := scene.characters`
   * Calculate the average position of all character bodies
   * Set the origin `global_position` to this average position

# Game State Information
There are numerous approaches to implementing game state:
* Create an Autoload singleton and access it globally using its Autoload name
* Create a game-state node in the custom staging scene, and have the script store its node in a static variable
* Store and exchange game data in the T5ToolsStaging.instance.data` dictionary

# Player State Information
The `player` node is constructed once with the staging scene and persists until the game terminates. As such it can be used as a dictionary key for player state information in whatever Game State implementation is picked.

