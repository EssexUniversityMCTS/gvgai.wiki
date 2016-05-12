This section explains the `InteractionSet` section in the [Game Description File](https://github.com/EssexUniversityMCTS/gvgai/wiki/Game-Description-File). The `InteractionSet` section is responsible for defining the actions that happens when two sprites collides. The defined action affects the first object only. Interactions are written in the following way:

    InteractionSet
        sprite_1 sprite_2 > interaction parameters

where `sprite_1` and `sprite_2` are two sprite objects defined in the sprite section, `interaction` is the action taken place over `sprite_1` due to the collision followed by its parameters. At each interaction line `scoreChanged` parameter can be added which takes an integer number that add it to the current score. For example:  

    enemy bullet > killSprite scoreChange=1

This line says when an enemy collides with a bullet then kill the enemy and change the score by 1.    

In **multi player games**, the score change must be specified for each player, for example, in a 2 player game, meaning first player gets 5 points, while the second's score remains unchanged:

    enemy bullet > killSprite scoreChange=5,0
  
One last thing, the current VGDL Engine applies the interaction rules once per time tick. The following list contains all the supported interactions in the current GVG-AI Framework.

## List of Interactions:
### killSprite:
**Description:** Kill the first sprite.  

### killIfHasMore:
**Description:** Kill the first sprite if it has a resource value larger than or equal to a certain limit.  
**Properties:**  
- **resource:** The resource name used in checking.  
- **limit:** The limit which the resource is compared with.  

### killIfHasLess:
**Description:** Kill the first sprite if it has a resource value smaller than or equal to a certain limit.  
**Properties:**  
- **resource:** The resource name used in checking.  
- **limit:** The limit which the resource is compared with.  

### killIfFromAbove:
**Description:** Kill the first sprite if the second object approached the first object from above (like in Super Mario).   

### killIfOtherHasMore:
**Description:** Kill the first sprite if the second object has a resource value larger than or equal to a certain limit.  
**Properties:**  
- **resource:** The resource name used in checking.  
- **limit:** The limit which the resource is compared with.  

### transformToSingleton:
**Description:** It transform all sprites of `stype` to `stype_other` then create a new stype at the collision location.   
**Properties:**  
- **stype:** The destroyed sprite name.  
- **stype_other:** The transformed sprite name.  

***

### spawnBehind:
**Description:** Create a new sprite behind the second sprite in the interaction.
**Properties:**  
- **stype:** the spawned sprite name.    

### spawnIfHasMore:
**Description:** Create a new sprite if the first object has a resource value larger than or equal to a certain limit.  
**Properties:**  
- **stype:** the spawned sprite name.  
- **resource:** the resource name used for checking.  
- **limit:** The limit which the resource is compared with.  

### spawnIfHasLess:
**Description:** Create a new sprite if the first object has a resource value smaller than or equal to a certain limit.  
**Properties:**  
- **stype:** the spawned sprite name.  
- **resource:** the resource name used for checking.  
- **limit:** The limit which the resource is compared with.  

### cloneSprite:
**Description:** Clone the first sprite with same current parameters.   

### transformTo:
**Description:** change the first sprite into `stype`.  
**Properties:**  
- **stype:** the target sprite name to be transformed to.  

### updateSpawnType:
**Description:** updates the spawn type of a SpawnPoint, to replace the second sprite in the interaction.  
**Properties:**  
- **stype:** the new spawn type.  
- **spawnPoint:** the SpawnPoint which should receive the update.

### removeScore:
**Description:** resets the score of the avatar to 0, if the first sprite in the interaction is an avatar. 

***

### stepBack:
**Description:** undo the last movement of first sprite.  

### undoAll:
**Description:** undo all actions happened in the last time tick (not only the collided objects).  

***

### flipDirection:
**Description:** Change the first sprite orientation to a new random orientation.  

### reverseDirection:
**Description:** Reverse the first sprite orientation to the opposite direction.  

### attractGaze:
**Description:** Change the first sprite orientation to be equal to the second sprite orientation.  

***

### turnAround:
**Description:** Reverse the first sprite direction to the opposite direction and change the sprite position to one tile below.  

### wrapAround:
**Description:** Wrap the first sprite around in the game screen.  

### teleportToExit:
**Description:** Teleport the first object to a certain sprite position defined in the second sprite (Second sprite should be [Portal](https://github.com/EssexUniversityMCTS/gvgai/wiki/Other-Sprites#portal) sprite). If the certain sprite is not found, it will kill the first sprite.   

### pullWithIt:
**Description:** Move the first sprite the same amount and direction like the second sprite (used for moving platforms).   

### bounceForward:
**Description:** Push the first sprite one step in same direction of the second sprite.  

***

### collectResource:
**Description:** Destroy the first object and change the resource value of the second sprite by the a certain amount (The first sprite must be of type [Resource](https://github.com/EssexUniversityMCTS/gvgai/wiki/Other-Sprites#resource)).  

### changeResource:
**Description:** Change the a certain resource value in the first sprite by a certain amount.   
**Properties:**  
- **resource:** the resource name in the first object.  
- **value:** the amount of change to that resource.  

## Examples:

    enemy missile > killSprite scoreChange=1

When an `enemy` sprite collided with a `missile` sprite, the `enemy` sprite will be destroyed and the score will be changed by 1.  

    avatar log    > pullWithIt

When an `avatar` sprite collides with a `log` sprite, both sprites will move in the same direction every update.  

    enemy wall    > reverseDirection

When an `enemy` sprite collides with a `wall` sprite, the `enemy` sprite will reverse its orientation.  

    weapon avatar   > collectResource scoreChange=2

When avatar B collides with a 'blue' type, update the spawn type 'blue' to 'blueB' in all SpawnPoints of type blockSpawn.

    avatarB blue > updateSpawnType stype=blueB spawnPoint=blockSpawn

When a `weapon` sprite (`weapon` is a defined as [Resource](https://github.com/EssexUniversityMCTS/gvgai/wiki/Other-Sprites#resource) in the [SpriteSet](https://github.com/EssexUniversityMCTS/gvgai/wiki/Sprites)) collides with an `avatar` sprite, the `weapon` sprite will be destroyed and the `avatar` resource will be updated based on the `weapon` defined parameters.