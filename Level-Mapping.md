This page describe the `LevelMapping` section in the [Game Description File](https://github.com/EssexUniversityMCTS/gvgai/wiki/Game-Description-File). Level Mapping is a list of symbols and the corresponding one or more sprites. The main usage of `LevelMapping` section is to help VGDL engine to parse the Level Description Files.

## Examples:
Here is a `LevelMapping` section from a game called WaterGame.

    LevelMapping
        a > avatar
        w > wall
        x > water
        b > box
        e > exit

The following is from another game called Defem where multiple sprites have a single representing symbol.

    LevelMapping
        a > avatar cannon
        r > spawnRandom cannon
        c > spawnChase cannon
        z > spawnHorzR cannon
        x > spawnHorzL cannon
        f > spawnHorzD cannon
        v > spawnHorzU cannon
        . > cannon
