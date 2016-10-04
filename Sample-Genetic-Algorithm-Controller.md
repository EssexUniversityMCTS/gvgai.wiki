The sample GA controller implements an online (rolling horizon) genetic algorithm to decide the next move to make. At every game step, a (new) small population of individuals is evolved during the 40 ms given. Each individual represents a sequence of actions, and its fitness is calculated with an heuristic that evaluates the state reached after applying all these actions. The move returned is the first action of the best individual found.
 
The complete code for this agent is contained in a single class: [Agent.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/controllers/sampleGA/Agent.java) (although it uses an heuristic class, also in the framework: [WinScoreHuristic.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/controllers/Heuristics/WinScoreHeuristic.java)). Here, we highlight some interesting parts of this agent.

First, the function that evaluates an individual, from [Agent.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/controllers/sampleGA/Agent.java):
```
/**
 * StateObservation stateObs: state of the game that can be copied multiple times and advanced with a given action.
 * WinStateHeuristic heuristic: heuristic used to evaluate a given state of the game.
 * int[] policy: genome of an individual of the GA, each value is an action.
 */
private double simulate(StateObservation state, WinStateHeuristic heuristic, int[] policy) throws TimeoutException {

    //First, check that we have not run out of time. We set 35 ms as maximum time, to avoid overtiming and being
    //disqualified. The exception is caught in the caller of this function, to deal with the end of the algorithm.
    long remaining = timer.remainingTimeMillis();
    if (remaining < 35) 
        throw new TimeoutException("Timeout");

    //Create a copy of the current state to simulate actions on it.
    state = state.copy();
    int depth = 0;
    for (; depth < policy.length; depth++) { //Go through every action in the individual.

        //Get the action according to the value in the genome 
        //action_mapping is a class variable that maps integers to values of type Types.ACTIONS.
        Types.ACTIONS action = action_mapping.get(policy[depth]);

        //Advance the state with the next action.
        state.advance(action);

        if (state.isGameOver()) break; //If the game is over, no need to keep applying actions of this individual.
    }

    //Calculate the score of the state reached after applying all actions of the individual, using the heuristic.
    double score = Math.pow(0.9, depth) * heuristic.evaluateState(state);
    return score;
}
```
Here is the code of the heuristic that evaluates a given state, used at the end of the function described above, from [WinScoreHuristic.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/controllers/Heuristics/WinScoreHeuristic.java). If the game was won or lost, it returns a huge positive (resp. negative) number as fitness. Otherwise, it returns the score of the game at that state.
```
public class WinScoreHeuristic extends StateHeuristic {

    public WinScoreHeuristic(StateObservation stateObs) {}

    //The StateObservation stateObs received is the state of the game to be evaluated.
    public double evaluateState(StateObservation stateObs) {
        boolean gameOver = stateObs.isGameOver();       //true if the game has finished.
        Types.WINNER win = stateObs.getGameWinner();    //player loses, wins, or no winner yet.
        double score = stateObs.getGameScore();

        if(gameOver && win == Types.WINNER.PLAYER_WINS)       return score + 10000000.0;  //We won, this is good.
        if(gameOver && win == Types.WINNER.PLAYER_LOSES)      return score - 10000000.0; //We lost, this is bad.

        return score; //Neither won or lost, let's get the score and use it as fitness. 
    }
}
```