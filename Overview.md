# Overview

The project is divided into multiple parts. These parts can be seen as a pipeline:

[<img src="https://github.com/ArDoCo/Core/wiki/pipeline.png" alt="drawing" width="900"/>](https://github.com/ArDoCo/Core/wiki/pipeline.png)

### Preprocessing
The first step (from left to right) is the preprocessing of the architecture documentation. The architecture documentation is given via a .txt file in resources and has to be entered in the [configuration file](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties). It should not contain any images, tables, or listings.
The approach is started via the [Starter class](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java). There, PARSE runs over the text and preprocesses it. Notice, that some agents of the project are dependent on some preprocessing steps! By the preprocessing via INDIRECT, a PARSE graph is created. The graph is used as textual resource for this approach.

### Information Extraction
The information extraction is dependent on the PARSE graph. In this step, possible objects, subjects, and relations are searched. This project applies the principle of thinning out unnecessary information. Thus, in this stage, it is more important to extract information with a high recall than a high precision. From the architectural view, the information extraction is done by the [Text Extraction](https://github.com/ArDoCo/Core/wiki/Text-Extraction).

### Element Generation
The goal of the element generation is to build potential model elements based on the extracted information. Model elements can be objects (e.g. UML classes), as well as relations between objects. Since the model extraction is done manually, the approach can be applied to multiple model types. The element generation is done by the [Recommendation Generation](https://github.com/ArDoCo/Core/wiki/Recommendation-Generation).

### Model Extraction
Currently, the model extraction has to be done manually. The model information can be provided via [a helper class](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/helpers/ModelHardcoder.java) (like a model of [TEAMMATES](https://github.com/TEAMMATES/teammates/blob/master/docs/design.md)). The hard coded model is fetched from the [starter class](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java) and loaded in the [model extraction state](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/modelExtractor/state/ModelExtractionState.java). For more information about the model extraction have a look on the [Model Extraction](https://github.com/ArDoCo/Core/wiki/Model-Extraction) wiki page.

### Connection Generation
The connection generation is the last step of the approach and connects the potential, from the text extracted elements to the elements of the given model. More information about this step is provided by the wiki section [Connection Generation](https://github.com/ArDoCo/Core/wiki/Connection-Generation).

The architecture of the approach is shown in the following image:

[<img src="https://github.com/ArDoCo/Core/wiki/architectureOverview.png" alt="drawing" width="700"/>](https://github.com/ArDoCo/Core/wiki/architectureOverview.png)

