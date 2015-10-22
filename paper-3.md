# Paper 3

### Candidate Titles:
1. A distributed SWRL Reasoner for Fast Semantic Streams/evolving Knowledge Graph

### Publishing Targets:


# Overview
## Motivation

Most of existing semantic reasoner mainly focus on the semantic data with little change. To enable efficient query and reason on the ontologies, they usually materialise all consequences of the ontology rules(RDFS, OWL Horst et. al) and the data. However, more and more knowledge data today is generating in real time such as telephones, wearable devices, transport sensors, weather sensors and so on. In the streaming environment,  it is unrealistic and unwise to compute all consequences. There are several reasons: First, materialization is very expensive. If the rate of data updating exceeds the processing rate, the derived data will become expired and meaningless. Then in most specific scenarios, we usually care more about some certain reasoning results than deriving all implicit unnecessary knowledge. For example,    

The reasoning tasks can be expressed and computed by rule-based reasoning way. SWRL is a proposed standard language for the Semantic Web that can be used to express rules as well as logic, combining OWL DL or OWL Lite with a subset of the Rule Markup Language.

## Major Contributions
### 1. We propose a SWRL-based parallel reasoning algorithm
### 2. We give corresponding formal definitions and identify several typical application scenarios
### 3. We evaluate our method by comparing the proposed system to existing latest reasoner, including Pellet, Jena and Hermit.
# Problems Specification
<Describe the problem using formal definitions>

# Approach & Solution
## General Description
## Methods or Models

# Experiment Design


## Experiment 1

### Goal
evaluate the performance and scalability compared to Pellet, Hermit and Jena. 

### data
1.LUBM

2.DBPedia

3.UOBM


### rules 

Convert ontologies to corresponding datalog rules. SWRL rules are DATALOG rules with unary predicates.

LUBM: http://www.cs.ox.ac.uk/isg/tools/RDFox/2014/AAAI/input/LUBM/dlog/LUBM_L.dlog

DBPedia: http://www.cs.ox.ac.uk/isg/tools/RDFox/2014/AAAI/input/DBpedia/dlog/DBpedia_L.dlog

UOBM: http://www.cs.ox.ac.uk/isg/tools/RDFox/2014/AAAI/input/UOBM/dlog/UOBM_L.dlog

### Design
set parameters:

1. number of rules

2. length of rules

3. number of triples 
 
### Results


## Experiment 2  

### Goal

Show the advantages in a streaming reasoning environment 

### Data

1.CityBench: (https://github.com/CityBench/Benchmark)

2.LSBench: (https://code.google.com/p/lsbench/downloads/list)

3.SRBench: ()

### Rules(CityBench)
  
### Design

### Results

# Literature Survey & Related Work


## (Sub domain 1)
## (Sub domain 2)