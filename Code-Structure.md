The code provided to create controllers is divided into Java packages. These include:

 - controllers: This package contains the sample controllers distributed with the starter kit. Each package contains one controller, and the main file that contains its implementation is called Agent.java. This package also includes the controllers for replaying old games and to play the game as human. It is subdivided into 2 other packages:
     - singlePlayer: contains all single player [Sample Controllers](https://github.com/EssexUniversityMCTS/gvgai/wiki/Creating-Controllers)
     - multiPlayer: contains all multi player [Sample Controllers](https://github.com/EssexUniversityMCTS/gvgai/wiki/Creating-Multi-Player-Controllers)
 - core: Contains the main code of the vgdl framework. It is subdivided into other packages:
     - competition: Contains some parameters for runs in the competition.
     - content: Contains classes involved in creating sprites (entities) for the games.
     - game: Classes for the game being played, game description class, forward model and observations of the current state.
     - generator: Contains the class that all the generators must inherit from AbstractLevelGenerator.java.
     - player: Contains the classes that all agents must inherit from, AbstractPlayer.java (single player agents) and AbstractMultiPlayer.java (multi player agents).
     - termination: Classes for game termination conditions, according to VGDL game definitions.
     - Package core also contains other classes for parsing VGDL games, such as VGDLParser.java, VGDLFactory.java and VGDLRegistry.java. It also contains the base class of all existing sprites (VGDLSprite.java) and the class in charge of the graphics (VGDLViewer.java).
 - levelGenerators: Contains the [Sample Level Generators](https://github.com/EssexUniversityMCTS/gvgai/wiki/Creating-Level-Generators) distributed with the starter kit. Each package contains one level generator, and the main file that contains its implementation is called LevelGenerator.java. This package also contains package for different constraints checking.
 - ontology: Contains definitions for all sprites (sub-package sprites), avatar types (avatar), physics types (physics) and collision effects (effects).
 - tools: This package includes some useful classes as timers, file input/output functionalty, keyboard handlers, vectors, game analyzing functions, level mapping helpers and statistical helpers.
 - Test.java This is the main test file to run single player games in the vgdl framework. It uses methods of the class ArcadeMachine.java. In particular, you can execute the framework in the following ways:
     1. Play a game/level as a human (ArcadeMachine.playOneGame(...)).
     2. Play a game/level with a controller (ArcadeMachine.runOneGame(...)).
     3. Replay a game/level from an action file, obtained in a previous run (ArcadeMachine.replayGame(...)).
     4. Play a game in N levels, M times each (ArcadeMachine.runGames(...)). This execution mode provides statistical information in the games played.
     5. Generate a level for a certain game using certain level generator and save the result in a file.
     6. Play a generated level for a certain game that was generated before.
 - TestMultiPlayer.java This is the main test file to run multi player games in the vgdl framework, using methods from the class ArcadeMachine.java. The following methods could be used:
     1. Play a game/level with two human players (ArcadeMachine.playOneGame(...)).
     2. Play a game/level with two controllers (ArcadeMachine.runOneGame(...)). Note: one of the controllers can be human; if this is the case, the ID of the human player has to be passed to the runOneGame method as the last argument (0 if first player, 1 if second).
     3. Replay a game/level from an action file, obtained in a previous run (ArcadeMachine.replayGame(...)).
     4. Play a game in N levels, M times each (ArcadeMachine.runGames(...)). Statistical information can be obtained from this method.