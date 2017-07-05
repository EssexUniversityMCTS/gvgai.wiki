# Main steps for testing a controller

## Step-by-step without IDE
### Run a Python agent
If you want to run the given sample random Python agent, all you need to do is to run the [oneclickRunFromPythonClient.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-PythonClient/src/oneclickRunFromPythonClient.sh). 
If you want to run your own agent:
1. Make sure that your agent is named as `Agent.py` and located in a package with same name as your account on [GVGAI](http://www.gvgai.net/) and located in the source folder. For instance, the sample agent is defined in `GVGAI-PythonClient/src/sampleAgents/Agent.py`.
2. In [oneclickRunFromPythonClient.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-PythonClient/src/oneclickRunFromPythonClient.sh), in the Python run command line, add the option `-agentName ${yourAgentPackage}.Agent`. E.g., 

`python TestLearningClient.py -agentName sampleAgents.Agent`.

### Run a Java agent
If you want to run the given sample random Python agent, all you need to do is to run the [oneclickRunFromJavaClient.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-JavaClient/src/oneclickRunFromJavaClient.sh).
If you want to run your own agent:
1. Make sure that your agent is named as `Agent.java` and located in a package with same name as your account on [GVGAI](http://www.gvgai.net/) and located in the source folder. 
2. In [oneclickRunFromJavaClient.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-JavaClient/src/oneclickRunFromJavaClient.sh), in the Java run command line, add the option `-agentName ${yourAgentPackage}`. E.g.,

`java -classpath ${build_folder} TestLearningClient -agentName agents.random.Agent`.

### Choose a game to play
If you have downloaded the framework, then you can specific the game for testing. Note that in the competition, your agent will play on a set of unknown games and you won't be able to choose the game to play.
All games for testing can be found in [TestSingleLearning.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/tracks/singleLearning/TestSingleLearning.java). You can passing the game to [oneclickRunFromJavaClient.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-JavaClient/src/oneclickRunFromJavaClient.sh) or [oneclickRunFromPythonClient.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-PythonClient/src/oneclickRunFromPythonClient.sh) using `-gameId 0` for the game with index 0.

***

## Step-by-step using IntelliJ

### Step 1: Import the project
* Launch the IDE, import the project [**GVGAI-JavaClient**](https://github.com/EssexUniversityMCTS/gvgai/tree/master/clients/GVGAI-JavaClient) or [**GVGAI-PythonClient**](https://github.com/EssexUniversityMCTS/gvgai/tree/master/clients/GVGAI-PythonClient). Attention: Please import the client not the `gvgai`.

### Step 2.a): Set your Java agent
If you want to use your own agent, you can pass the name of agent as a parameter to [JavaClient.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-JavaClient/src/utils/JavaClient.java). Otherwise, the sample random agent [agents/random/Agent.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-JavaClient/src/agents/random/Agent.java) will be used.

### Step 2.b): Set your Python agent
If you want to use your own agent, you can pass the name of agent as a parameter to [TestLearningClient.py](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-PythonClient/src/TestLearningClient.py) in `gvgai/clients/GVGAI-PythonClient/src` or [TestSingleLearning.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/tracks/singleLearning/TestSingleLearning.java) in `gvgai/src/tracks/singleLearning/utils`, depending where you will run. Otherwise, the sample random agent [sampleAgents/Agent.py](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-PythonClient/src/sampleAgents/Agent.py) will be used.

### Step 3: Executing 

#### 3.a) From the Java Client 
Run [TestLearningClient.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-JavaClient/src/TestLearningClient.java) in `gvgai/GVGAI-JavaClient/src/`. It will compile the server, build the communication and launch the program. The output of the client will be shown on the console, while the output of the server will be logged in the logs/ folder: output_server_redirect.txt for stdout, output_server_redirect_err.txt for stderr. 

#### 3.b) From the Python Client 
Run [TestLearningClient.py](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-PythonClient/src/TestLearningClient.py) in `gvgai/clients/GVGAI-PythonClient/src`. It will compile the client, build the communication and launch the program.

***
## For Eclipse users
If you are using Eclipse, the build folder is not `out` but `bin`, you need to edit the [runServer_nocompile.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-JavaClient/src/utils/runServer_nocompile.sh) at `gvgai/clients/GVGAI-JavaClient/src/utils` or [runServer_nocompile_python.sh](https://github.com/EssexUniversityMCTS/gvgai/blob/master/clients/GVGAI-PythonClient/src/utils/runServer_nocompile_python.sh) at `gvgai/clients/GVGAI-PythonClient/src/utils`.

***

## Possible issues and actions
### FileNotFound exception for logd/ClientLog.txt
Please check the location of the output file ClientLog.txt (see `GVGAI-JavaClient/src/utils/IO.java`).
### Got a java.net.BindException: Address already in use (Bind failed)?
Maybe another process is already running at that port. In Unix, check: lsof -i tcp:\<port\>
### Set the port for communication
If you don't want to use the default setting with port 8888, please edit `TestSingleLearning.java`.
### Path to SDK
You may need to edit `gvgai/src/tracks/SingleLearning/runClient_nocompile.bat` to specify the path to the sdk.
### Path to client code
If you move the `GVGAI-JavaClient` project to another folder, please change the path to the build and source folders in `runClient_nocompile.bat` or `runClient_nocompile.sh`. Attention: this will affect the location of the output file ClientLog.txt (see `GVGAI-JavaClient/src/utils/IO.java`).



***

You may also be interested in:

[Create an agent](https://github.com/EssexUniversityMCTS/gvgai/wiki/Create-controllers)

[Single Player Learning Track Specifications](https://github.com/EssexUniversityMCTS/gvgai/wiki/Single-Player-Learning-Track-Specifications)

[Q&A](https://github.com/EssexUniversityMCTS/gvgai/wiki/Q&A-of-Single-Player-Learning-Track)