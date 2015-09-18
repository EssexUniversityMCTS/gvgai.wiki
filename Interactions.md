This section explains the `InteractionSet` section in the [Game Description File](https://github.com/EssexUniversityMCTS/gvgai/wiki/Game-Description-File). The `InteractionSet` section is responsible for defining the actions that happens when two sprites collides. The defined action affects the first object only. Interactions are written in the following way:

    InteractionSet
        sprite_1 sprite_2 > interaction parameters

where `sprite_1` and `sprite_2` are two sprite objects defined in the sprite section, `interaction` is the action taken place over `sprite_1` due to the collision followed by its parameters. At each interaction line `scoreChanged` parameter can be added which takes an integer number that add it to the current score. For example:  

    enemy bullet > killSprite scoreChange=1

This line says when an enemy collides with a bullet then kill the enemy and change the score by 1.    
  
One last thing, the current VGDL Engine applies the interaction rules once per time tick. The following list contains all the supported interactions in the current GVG-AI Framework.

## List of Interactions:
### killSprite:
**Description:**  
**Properties:**  

### killIfHasMore:
**Description:**  
**Properties:**  

### killIfHasLess:
**Description:**  
**Properties:**  

### killIfFromAbove:
**Description:**  
**Properties:**  

### killIfOtherHasMore:
**Description:**  
**Properties:**  

### transformToSingleton:
**Description:**  
**Properties:**  

***

### spawnIfHasMore:
**Description:**  
**Properties:**  

### spawnIfHasLess:
**Description:**  
**Properties:**  

### cloneSprite:
**Description:**  
**Properties:**  

### transformTo:
**Description:**  
**Properties:**  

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