The Video Game Definition Language (VGDL) is a language design by Tom Schaul, originally implemented by him in Python using py-game. This project is a Java port of the original py-vgdl (we call it, not surprisingly, java-vgdl). The Java port is not fully function yet compared to the original engine (only support GridPhysics).  
  
To define a game in VGDL, you need to define two or more files:
- **[Game Description File:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Game-Description-File)** Specifies all game objects, their interactions, and the termination condtions.
- **[Level Description Files:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Level-Description-File)** Each file is a 2D matrix of symbols which specifies a single level for the described game.  

Here is an example for Game Description File for Sokoban game, followed by the first Level Description File.

    BasicGame
    SpriteSet
        hole   > Immovable color=DARKBLUE img=hole
        avatar > MovingAvatar
        box    > Passive img=box
    TerminationSet
        SpriteCounter stype=box    limit=0 win=True
    InteractionSet
        avatar wall > stepBack
        box avatar  > bounceForward
        box wall    > undoAll
        box box     > undoAll
        box hole    > killSprite scoreChange=1
    LevelMapping
        0 > hole
        1 > box  

    wwwwwwwwwwwww
    w        w  w
    w   1       w
    w   A 1 w 0ww
    www w1  wwwww
    w       w 0 w
    w 1        ww
    w          ww
    wwwwwwwwwwwww

VGDL describes games in a very concise manner, each game taking a few dozens of lines of plain text. The definition is divided into four sections. On the right, you can see the definition of the game Sokoban.

- **[SpriteSet:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Sprites)** Defines all available sprites for the game, including their parameters and display settings.
- **[TerminationSet:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Termination-Conditions)** Specifies the end conditions of the game, indicating whether the player wins or not.
- **[InteractionSet:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Interactions)** Specifies what events occur when two sprites of a given type collide in the game.
- **[LevelMapping:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Level-Mapping)** Defines relationships between characters, used in the level definitions, and the available sprites. 