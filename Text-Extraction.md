### Preprocessing
As described in the [Overview](https://github.com/ArDoCo/Core/wiki/Overview) the goal of the Text Extraction is to extract all possibly relevant information from the text. The text is preprocessed by INDIRECT. Further analysis depends on some linguistic information (e.g. dependencies). To add this information to the PARSE graph, the corresponding INDIRECT agents have to be executed in the preprocessing.

### Text Extraction Agent
The interface for the text extraction is the [Text Extraction Agent](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/TextExtractionAgent.java). The agent has a state and multiple analyzers/ solvers. The analyzer/ solvers and their parameters can be specified in the [configuration](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties).
The [Text Extraction State](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/TextExtractionState.java) follows the blackboard principle and stores all results of the Text Extraction Agent. It can be changed by the analyzers/ solvers of the Text Extraction State, as well as dependent analyzers/ solvers. Thereby, the results of this step can be corrected by further analysis in later steps.



### Text Extraction State
The [Text Extraction State](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/TextExtractionState.java) stores all possbily relevant textual information, that could indicate model elements.
Currently, this information is stored in [Noun Mappings](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/NounMapping.java), [Term Mappings](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/TermMapping.java), and [Relation Mappings](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/RelationMapping.java). 

[Noun Mappings](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/NounMapping.java) are groups of found nouns, that possibly refer to the same element. Since the text extraction is independent from the model Noun Mappings can be seen as a clustering of similar terms. The references to the textual source are stored in the PARSE nodes. The reference contains a representable name for this cluster. In contrast to the reference, the occurrences collect all different appearances of the terms.

[Term Mappings](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/TermMapping.java) are composed terms (e.g. train wagon). Thereby, they refer to multiple Noun Mappings.
Both mappings (Noun Mappings and Term Mappings) have a [Mapping Kind](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/MappingKind.java). 
The Mapping Kind is set to the kind of the mapping. If it is more likely that the mapping is a name of a later element (e.g. train wagon) it is set to NAME. However, if it is more likely that the mapping is a type of an element (e.g. classe or component) it is set to TYPE. If the analyzers or solvers can not decide whether the mapping is a name or a type the kind is set to NAME_OR_TYPE.
Nevertheless, the certainty of a mapping to be of its kind is stored in its probability.  

[Relation Mappings](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/state/RelationMapping.java) store imaginable textual relations between Noun Mappings. Up to
this point, the approach considers only non directional relations. The probability of a
RelationMapping is the probability that the NounMappings have a connection in this
constellation.

[<img src="https://github.com/ArDoCo/Core/wiki/TextExtraction.PNG" alt="drawing" width="600"/>](https://github.com/ArDoCo/Core/wiki/TextExtraction.PNG)

### Analyzers
* [Noun Analyzer](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/analyzers/NounAnalyzer.java): The goal of the Noun Analyzer is to find and extract the nouns. For this,
it uses the POS (Part Of Speech) tags of the PARSE graph. INDIRECT uses the nltk tagset.

* [Incoming Dependency Arcs Analyzer](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/analyzers/InDepArcsAnalyzer.java): The Incoming Dependency Arcs Analyzer checks the
incoming dependency edges of the PARSE graph, created with the Dependency Parser
agent of INDIRECT.

* [Outgoing Dependency Arcs Analyzer](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/analyzers/OutDepArcsAnalyzer.java): This analyzer checks the outgoing dependency edges
of a node. For this, the edges have to be created rst by the Dependency Parser of INDIRECT.

* [Separated Names Analyzer](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/analyzers/SeparatedNamesAnalyzer.java): The separated names analyzer identifies nodes containing
separators. Then it adds it as noun mapping of kind name to the extraction state. Examples for this would be:
intelligence::ai or car.wheel. Then, the method adds each part is separately to the text
extraction state. The separators for that process are stored in a configuration file.

* [Article-Type-Name Analyzer](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/analyzers/ArticleTypeNameAnalyzer.java): This analyzer checks the current node and its surrounding
for two specified patterns. In both cases the current node has to be previously classified as
a nort (or more specific kind). After the classification, a noun mapping of the concluded
mapping kind is created.
     * Article Type Name: If the previous node of the input is a type and the predecessor of that one is an
article, the current node is classified as a name. For example “The component a is ...”
     * Article Name Type: If the previous node is a name and the predecessor of that is an article, the current
node is classified as a type. For example “The ai component is ...”

### Solvers
* [Multiple Part Solver](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/textExtractor/solvers/MultiplePartSolver.java): This solver identifies terms in the current extraction state.

  