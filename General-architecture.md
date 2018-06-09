## General ideas
* Each resource has it's unique ID.
* Resources are grouped in files on basis of their types, eg. dialogues goes to one files, interrogations definitions to another.
* The structure of definitions is tree-like, CaseData.xml refers to many stages IDs, one stage can contain many pieces of evidence, each piece of evidence may refer to many reports.

## Types of resources
### DialogData
### InterrogationData
Contains all text lines of an interrogation with an information on an expected answer (aka truth).
### SceneData
Defines static elements of a stage, eg. ambient peds, vehicles, objects. A scene behavior can vary and it depends on an implementation.
### EMSData
### CoronerData
### ReportsData
### VictimsData
### WitnessesData