You can create a level generator by creating a class called LevelGenerator.java that inherits from core.generator.AbstractLevelGenerator.java. The class should implement two essential functions:
 - **public LevelGenerator(GameDescription game, ElapsedCpuTimer elapsedTimer):** constructor function to initialize any data that will be used during the level generation.
 - **public String generateLevel(GameDescription game, ElapsedCpuTimer elapsedTimer):** this function is responsible for generating a level for the supplied game. The generated level should be returned in form of string where each character should be from the level mapping section.

Also you can use your own level mapping but you need to implement the following function:
 - **public HashMap<Character, ArrayList<String>> getLevelMapping():** this function should return a hashmap that helps decode the current generated level.

The next pages show some sample level generators that could be found with the framework:
 - [Sample Random Level Generator](https://github.com/EssexUniversityMCTS/gvgai/wiki/Sample-Random-Level-Generator)
 - [Sample Constructive Level Generator](https://github.com/EssexUniversityMCTS/gvgai/wiki/Sample-Constructive-Level-Generator)
 - [Sample Genetic Algorithm Level Generator](https://github.com/EssexUniversityMCTS/gvgai/wiki/Sample-Genetic-Algorithm-Level-Generator)