# Paper 3
### Candidate Titles:  
1. A distributed SWRL Reasoner for Fast Semantic Streams/evolving Knowledge Graph

### Publishing Targets
   
### Introduction
Most of existing semantic reasoner mainly focus on the semantic data with little change. To enable efficient query and reason on the ontologies, they usually materialise all consequences of the ontology rules(RDFS, OWL Horst et. al) and the data. However, more and more knowledge data today is generating in real time such as telephones, wearable devices, transport sensors, weather sensors and so on. In the streaming environment,  it is unrealistic and unwise to compute all consequences. There are several reasons: First, materialization is very expensive. If the rate of data updating exceeds the processing rate, the derived data will become expired and meaningless. Then in most specific scenarios, we usually care more about some certain reasoning results than deriving all implicit unnecessary knowledge. For example,    




### Innovations

1. Recognize appropriate trigger point for reasoning

2. Parallel reasoning algorithm
