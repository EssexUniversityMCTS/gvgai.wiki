This page shows the current supported termination conditions by the VGDL engine. The VGDL engine terminates the running game when any of the conditions is satisfied. The game is terminated with either a Win or Lose state.

## List of Termination Conditions:
### Common Properties:
- **win:** It indicate the level state when the termination condition is satisfied. It take either `True` for winning or `False` for losing (Default value is `False`).

### SpriteCounter:
**Description:**  
Level is terminated if the number of a certain sprite is less than or equal to a certain value.  

**Properties:**  
- **stype:**
- **limit:**

### MultiSpriteCounter:
**Description:**  
Level is terminated if the summation of two different sprites is equal to a certain value.  

**Properties:**  
- stype1:
- stype2:
- limit:

###TimeOut:
**Description**  
Level is terminated if the game time is larger than or equal to a certain value.  

**Properties:**
- limit:

## Examples:
    SpriteCounter stype=avatar limit=0 win=False
This termination condition states: the player will lose the level, if the number of `avatar` sprite is less than or equal to 0 (No `avatar` sprite in the level).
  
    MultiSpriteCounter stype1=brokenegg stype2=egg limit=1 win=False
This termination condition states: the player will lose the level, if the number of `brokenegg` and `egg` is equal to 1 (either one of them on the level).  

    Timeout limit=1500 win=True
This termination condition states: the player will win the level, if he can survive for 1500 time ticks.