### Model Extraction Agent
Since the [Model Extractor](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/modelExtractor/ModelExtractor.java) is currently under development, the input models have to be hardcoded. For more information on this topic see [Setup](https://github.com/ArDoCo/Core/wiki/Setup).

### Model Extraction State

The model is stored in the [Model Extraction State](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/modelExtractor/state/ModelExtractionState.java). The state stores [Instances](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/modelExtractor/state/Instance.java) and [Relations](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/modelExtractor/state/Relation.java). Instances consist of a _longName_ that contains the longest identifier of the instance (e.g. car wheel). Other, possibly names (for example wheel) can be stored in the _names_ list. To ensure traceability the unique identifier of the model element is stored in the _uid_. Relations are compositions of Instances. The type of a Relation can be used to mark the kind of the Relation in the model (e.g. in UML: Aggregation/ Association). 

[<img src="https://github.com/ArDoCo/Core/wiki/ModelExtraction.PNG" alt="drawing" width="600"/>](https://github.com/ArDoCo/Core/wiki/ModelExtraction.PNG)