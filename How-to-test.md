# Main steps for testing a controller

## How to test: step-by-step using IntelliJ.

### Step 1: Import the projects
* Launch the IDE, open the project `gvgai`.

### Step 2: (Optional) Advanced settings
* Set the port for communication: If you don't want to use the default setting with port 8000, please edit `TestSingleLearning.java`.
* You may need to edit `gvgai/src/tracks/SingleLearning/runClient_nocompile.bat` to specify the path to the sdk.
* If you move the `GVGAI-JavaClient` project to another folder, please change the path to the build and source folders in `runClient_nocompile.bat` or `runClient_nocompile.sh`. Attention: this will affect the location of the output file ClientLog.txt (see `GVGAI-JavaClient/src/utils/IO.java`).

### Step 3.a): Set your Java agent
If you want to use your own agent, you can pass the name of agent as a parameter to `JavaClient.java`. Otherwise, the sample random agent `gvgai/clients/GVGAI-JavaClient/src/agents/random/Agent.java` will be used.

### Step 3.b): Set your Python agent
If you want to use your own agent, you can pass the name of agent as a parameter to `TestLearningClient.py` in `gvgai/clients/GVGAI-PythonClient/src` or `TestSingleLearning.java` in `gvgai/src/tracks/singleLearning/utils`, depending where you will run. Otherwise, the sample random agent `gvgai/clients/GVGAI-PythonClient/src/sampleAgents/Agent.py` will be used.

### Step 4: Executing 

There are two ways of executing this code: from the server or from the client (either Python or Java). Note that whatever you choose, you only run one of them (it will automatically launch a process for the other one).

#### 4.a) From the Server
Run `TestSingleLearning.java` in `gvgai/src/tracks/SingleLearning`. It will compile the client, build the communication and launch the program. The output of the server will be shown on the console, while the output of the client will be logged in the logs/ folder: output_client_redirect.txt for stdout, output_client_redirect_err.txt for stderr. 

#### 4.b.1) From the Java Client 
Run `TestLearningClient.java` in `gvgai/GVGAI-JavaClient/src/`. It will compile the server, build the communication and launch the program. The output of the client will be shown on the console, while the output of the server will be logged in the logs/ folder: output_server_redirect.txt for stdout, output_server_redirect_err.txt for stderr. 

#### 4.b.2) From the Python Client 
Run `TestLearningClient.py` in `gvgai/clients/GVGAI-PythonClient/src`. It will compile the client, build the communication and launch the program.

## Possible issues and actions
### FileNotFound exception for logd/ClientLog.txt
Please check the location of the output file ClientLog.txt (see `GVGAI-JavaClient/src/utils/IO.java`).
### Got a java.net.BindException: Address already in use (Bind failed)?
Maybe another process is already running at that port. In Unix, check: lsof -i tcp:\<port\>

You may also be interested in:

[Create an agent](https://github.com/EssexUniversityMCTS/gvgai/wiki/Create-controllers)

[Single Player Learning Track Specifications](https://github.com/EssexUniversityMCTS/gvgai/wiki/Single-Player-Learning-Track-Specifications)

[Q&A](https://github.com/EssexUniversityMCTS/gvgai/wiki/Q&A-of-Single-Player-Learning-Track)