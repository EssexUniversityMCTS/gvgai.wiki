This page list all the remaining types of Sprite types. Sprites can be divided into different groups according to its functionality.

## List of Other Sprite Types:
### Immovable:
**Description:** Its a static object that can't be affected with any kind of movement.  
### Passive:
**Description:** It is same as Immovable but it can move.  
### Flicker:
**Description:** It is a passive object that is destroyed automatically after certain number of updates.  
**Properties:**  
- **limit:** number of updates before the flicker object is destroyed.  
### OrientedFlicker:
**Description:** It is same as Flicker but it hold a direction with it.  
***

### RandomNPC:
**Description:** Every update, it changes its direction randomly and moves in that direction.    
### Chaser:
**Description:** It chases a certain game sprite.  
**Properties:**  
- **stype:** the sprite name for the chased sprite.  
### Fleeing:
**Description:** Opposite to Chaser, it flees from a certain game sprite.  
**Properties:**
- **stype:** The sprite name it tries to flee from it.    
### AlternateChaser:
**Description:** Its a mixture between Chaser and Fleeing where it chase a certain sprite and flee from another sprite. For example: Ghosts in PacMan, it chases normal player and flees from him when he has a power pill.  
**Properties:**
- **stype1:** the sprite name for the chased sprite.  
- **stype2:** the sprite name it tries to flee from it.  
### RandomAltChaser:
**Description:** It is a special kind of AlternateChaser. Based on a defined probability it moves randomly while rest of the time same as AlternateChaser.  
**Properties:**  
- **stype1:** the sprite name for the chased sprite.  
- **stype2:** the sprite name it tries to flee from it.  
- **prob:** the probability of moving either randomly or like AlternateChaser.  
***

### SpawnPoint:
**Description:**  
**Properties:**  
### Bomber:
**Description:**  
**Properties:**  
### RandomBomber:
**Description:**  
**Properties:**  
### Spreader:
**Description:**  
**Properties:**  
***

### Door:
**Description:**  
**Properties:**  
### Portal:
**Description:**  
**Properties:**  
***

### Resource:
**Description:**  
**Properties:**  

## Examples:
