The Video Game Definition Language (VGDL) is a language design by Tom Schaul, originally implemented by him in Python using py-game. This project is a Java port of the original py-vgdl (we call it, not surprisingly, java-vgdl). The Java port is not fully featured yet (only support GridPhysics).  

    BasicGame
    SpriteSet
        hole   > Immovable color=DARKBLUE img=hole
        avatar > MovingAvatar
        box    > Passive img=box
    LevelMapping
        0 > hole
        1 > box
    InteractionSet
        avatar wall > stepBack
        box avatar  > bounceForward
        box wall    > undoAll
        box box     > undoAll
        box hole    > killSprite scoreChange=1
    TerminationSet
        SpriteCounter stype=box    limit=0 win=True  

VGDL describes games in a very concise manner, each game taking a few dozens of lines of plain text. The definition is divided into four sections. On the right, you can see the definition of the game Sokoban.

- **[SpriteSet:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Sprites)** Defines all available sprites for the game, including their parameters and display settings.
- **[TerminationSet:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Termination-Conditions)** Specifies the end conditions of the game, indicating whether the player wins or not.
Sokoban definition.
- **[InteractionSet:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Interactions)** Specifies what events occur when two sprites of a given type collide in the game.
- **[LevelMapping:](https://github.com/EssexUniversityMCTS/gvgai/wiki/Level-Mapping)** Defines relationships between characters, used in the level definitions, and the available sprites. 