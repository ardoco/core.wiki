The ArDoCo-Core is a maven project and can be embedded by using its specs (from the [pom](https://github.com/ArDoCo/Core/blob/main/pom.xml)). 

If you don't want to run the Core by its [main function](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L54) you can call [runTest()](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L58) or [runDocumentation()](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L62) directly.

The [documentation](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties#L2) or [test file](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties#L3) can be specified in the [configuration file](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties).

If you run the Core, all pipeline stages are executed.

The results that should be printed can be specified in the [FilesWriter](https://github.com/ArDoCo/Core/blob/63442034f6fadd34afc8ad36e79322c0acc7cd5a/src/main/java/modelconnector/helpers/FilesWriter.java#L34) and in [run()](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L66).

The output file is specified in the [config file](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties#L5).

If you develop the project please use the [formatter](https://github.com/ArDoCo/Core/wiki/formatter.xml)
