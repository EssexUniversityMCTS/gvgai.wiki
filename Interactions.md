This section explains the `InteractionSet` section in the [Game Description File](https://github.com/EssexUniversityMCTS/gvgai/wiki/Game-Description-File). The `InteractionSet` section is responsible for defining the actions that happens when two sprites collides. The defined action affects the first object only. Interactions are written in the following way:

    InteractionSet
        sprite_1 sprite_2 > interaction parameters

where `sprite_1` and `sprite_2` are two sprite objects defined in the sprite section, `interaction` is the action taken place over `sprite_1` due to the collision followed by its parameters. At each interaction line `scoreChanged` parameter can be added which takes an integer number that add it to the current score. For example:  

    enemy bullet > killSprite scoreChange=1

This line says when an enemy collides with a bullet then kill the enemy and change the score by 1.    
  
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

***

### stepBack:
**Description:**  
**Properties:**  

### undoAll:
**Description:**  
**Properties:**  

***

### flipDirection:
**Description:**  
**Properties:**  

### reverseDirection:
**Description:**  
**Properties:**  

### attractGaze:
**Description:**  
**Properties:**  

***

### turnAround:
**Description:**  
**Properties:**  

### wrapAround:
**Description:**  
**Properties:**  

### teleportToExit:
**Description:**  
**Properties:**  

### pullWithIt:
**Description:**  
**Properties:**  

### bounceForward:
**Description:**  
**Properties:**  

***

### collectResource:
**Description:**  
**Properties:**  

### changeResource:
**Description:**  
**Properties:**  

## Examples: