As described in the [Overview](https://github.com/ArDoCo/Core/wiki/Overview), every stage of the approach is represented by a different component. 
In this section of the wiki, the common principles of these parts are described.

A commonality between all of these stages is that they are PARSE agents (except for the Model Extractor). Thereby, all agents have access to the PARSE graph (the textual resource). Moreover, agents always have a state. The state of the agent is firstly filled with the results of the analyzers and solvers of the agent. For these changes, the states operate as blackboards that can be read and written by analyzers and solvers. Furthermore, later agents can have access to the state and can change the entries in it. 
Since every analyzer and solver deliver their results with a probability, the state has the freedom of choice and can weigh up between different classifications.

Moreover, most agents (except the Model Extractor) have analyzers and solvers. Analyzer and solvers are structures that contain actual analyses (e.g. patterns to search for). Analyzers are dependent on the textual source (the PARSE graph). They search for information on the graph. Therefore, they run over the graph. In contrast to analyzers, solvers base on the information provided by the states. They are executed after the analyzers. Nevertheless, they have access to the PARSE graph and can use textual information. However, in contrast to analyzers, they are mostly thinning out, or reclassify information, instead of extract or find new information.

[<img src="https://github.com/ArDoCo/Core/wiki/architectureOverview.png" alt="drawing" width="700"/>](https://github.com/ArDoCo/Core/wiki/architectureOverview.png)

