**SpriteData** class holds information about the in game sprites. The following table contains all the different data that can be accessed:

| SpriteData Class | Description |
| --- | --- |
| String type | The type of the current sprite (refer to sprite types in [VGDL section](https://github.com/EssexUniversityMCTS/gvgai/wiki/Sprites)) |
| String name | The name used for the current sprite |
| ArrayList\<String> sprites | Array of all sprite names that depends on this current sprite. For example in aliens, this is the definition of the avatar sprite: avatar > FlakAvatar stype=sam. This example shows that the _sam_ sprite depends on the _avatar_ sprite. |
| boolean isAvatar | tells you if that sprite is an avatar sprite. |
| boolean isNPC | tells you if that sprite is an NPC sprite. |
| boolean isPortal | tells you if that sprite is a Portal sprite. |
| boolean isResource | tells you if that sprite is Resource sprite. |
| boolean isStatic | tells you if that sprite is Static sprite (not movable). |

You can't have more than one **true** boolean variable but all of them can be **false**. Having all of them as false means its a **Movable** sprite but not NPC.

**TerminationData** class holds information about how the game should terminate. The following table describes the data holds inside the class:

| TerminationData class | Description |
| --- | --- |
| String type | The type of the termination condition which any of the three termination conditions described [here](https://github.com/EssexUniversityMCTS/gvgai/wiki/Termination-Conditions). |
| ArrayList\<String> sprites | Array of all sprites that are used in the termination condition checking. |
| int limit | An integer number used in the comparison of the termination condition. |
| boolean win | Check if this condition is a winning or losing condition. |

**InteractionData** class holds information about the consequences of the collision between two game sprites. The following table describes all the data provided through the class:

| InteractionData class | Description |
| --- | --- |
| String type | The type of the action happened to the first sprite due to the collision. The list of different actions can be found [here](https://github.com/EssexUniversityMCTS/gvgai/wiki/Interactions). |
| int scoreChange | The change in score due to this interaction. zero means it doesn't affect score. |
| ArrayList\<String> sprites | List of sprite names that are used in the current action type (for example _spawnIfHasMore_ spawns a certain sprite if the avatar has more than or equal to a certain amount of resource). |