This page details the methods to be implemented in the controller.
A sample random agent is given in the framework.
### Constructor of the agent class
    public Agent(SerializableStateObservation sso, ElapsedCpuTimer elapsedTimer){...}
The constructor receives two parameters:

* `SerializableStateObservation sso`: The `StateObservation` is the observation of the current state of the game, which can be used in deciding the next action to take by the agent (see [doc for planning track](https://github.com/EssexUniversityMCTS/gvgai/wiki/Creating-Controllers) for detailed information). The `SerializableStateObservation` is the serialised `StateObservation` **without forward model**, which is a `String`.
* `ElapsedCpuTimer elapsedTimer`: The `ElapsedCpuTimer` is a class that allows querying for the remaining CPU time the agent has to return an action. You can query for the number of milliseconds passed since the method was called (`elapsedMillis()`) or the remaining time until the timer runs out (`remainingTimeMillis()`).
The constructor has **1 second**. If `remainingTimeMillis()` ≤ 0, this agent is **disqualified** in the game being played.

### Initialise the agent
    public Types.ACTIONS init(SerializableStateObservation sso, ElapsedCpuTimer elapsedTimer){...}
The `init` method is called once after the constructor, before selecting any action to play. It receives two parameters:

* `SerializableStateObservation sso`.
* `ElapsedCpuTimer elapsedTimer`: (see previous section) The `act` has to finish in **40ms**, otherwise, the `NIL_ACTION` will be played.

### Select an action to play
    public Types.ACTIONS act(SerializableStateObservation sso, ElapsedCpuTimer elapsedTimer){...}
The `act` method selects an action to play at every game tick. It receives two parameters:

* `SerializableStateObservation sso`.
* `ElapsedCpuTimer elapsedTimer`: The timer with maximal time **40ms** for the whole training. The `act` has to finish in **40 ms**, otherwise, this agent is **disqualified** in the game being played.

### Abort the current game
The agent can abort the current game by returning the action `ACTION_ESCAPE`. The agent will receive the results and serialised state observation `sso` of the unfinished game, timer and returns the next level to play using the method `int result(...)`.

### Select the next level to play
    public int result(SerializableStateObservation sso, ElapsedCpuTimer elapsedTimer) {...}
During the step 2 of training, after terminating a game and receiving the results and final game state, the agent is supposed to select the next level to play. If the return level id $$$\not\in \\{0,1,2\\}$$$, then a random level id $$$\in \\{0,1,2\\}$$$ will be passed and a new game will start. The `result` method receives two parameters:

* `SerializableStateObservation sso`: the serialised observation of final game stat at termination.
* `ElapsedCpuTimer elapsedTimer`: The global timer with maximal time 5 mins for the whole training. If there is no time left (`remainingTimeMillis()` ≤ 0), an extract timer with maximal time=1 second will be passed.

## How to test
### Step 1: Import the projects
* Launch the IDE, open the project `gvgai`.

### Step 2: (Optional) Advanced settings
* Set the port for communication: If you don't want to use the default setting with port 8000, please edit `TestSingleLearning.java`.
* You may need to edit `gvgai/src/tracks/SingleLearning/runClient_nocompile.bat` to specify the path to the sdk.
* If you move the `GVGAI-JavaClient` project to another folder, please change the path to the build and source folders in `runClient_nocompile.bat` or `runClient_nocompile.sh`. Attention: this will affect the location of the output file ClientLog.txt (see `GVGAI-JavaClient/src/utils/IO.java`).

### Step 3: Set your agent
If you want to use your own agent, you can pass the name of agent as a parameter to `JavaClient.java`. Otherwise, the sample random agent `gvgai/clients/GVGAI-JavaClient/src/agents/random/Agent.java` will be used.

### Step 4: Executing 

There are two ways of executing this code: from the server or from the client (either Python or Java). Note that whatever you choose, you only run one of them (it will automatically launch a process for the other one).

#### 4.a) From the Server
Run `TestSingleLearning.java` in `gvgai/src/tracks/SingleLearning`. It will compile the client, build the communication and launch the program. The output of the server will be shown on the console, while the output of the client will be logged in the logs/ folder: output_client_redirect.txt for stdout, output_client_redirect_err.txt for stderr. 

#### 4.b.1) From the Java Client 
Run `TestLearningClient.java` in `gvgai/GVGAI-JavaClient/src/`. It will compile the server, build the communication and launch the program. The output of the client will be shown on the console, while the output of the server will be logged in the logs/ folder: output_server_redirect.txt for stdout, output_server_redirect_err.txt for stderr. 

#### 4.b.2) From the Python Client 
Run `TestLearningClient.py' in `gvgai/clients/GVGAI-PythonClient/src'. It will compile the client, build the communication and launch the program.

## Possible issues and actions
### FileNotFound exception for logd/ClientLog.txt
Please check the location of the output file ClientLog.txt (see `GVGAI-JavaClient/src/utils/IO.java`).
### Got a java.net.BindException: Address already in use (Bind failed)?
Maybe another process is already running at that port. In Unix, check: lsof -i tcp:\<port\>
