### Evaluating Biomedical Knowledge Graphs for Discovery in Cancer

#### Overview 
[Gen AI]
> Knowledge graphs (KGs) are a powerful way to speed up discovery in biomedical research by helping researchers connect data across massive and scattered datasets. Instead of manually searching through literature, omics data, and pathway databases, a knowledge graph integrates these sources into a single, connected map of biological relationships. This makes it possible to spot non-obvious links—for example, between a drug and a novel target, or between a gene and a disease pathway—and turn them into concrete experiments. 

> For example, imagine building a knowledge graph for Alzheimer’s disease. The “dots” (nodes) might include genes, proteins, drugs, and clinical symptoms. The “lines” (edges) could show relationships like gene A is linked to memory loss, protein B is targeted by a certain drug, or pathway C is disrupted in Alzheimer’s disease. By combining data from genetic studies, protein interaction databases, and clinical trial reports, the graph might reveal that a drug already approved for one disease connects through shared pathways to processes involved in Alzheimer’s. This unexpected link can then guide researchers to design experiments testing whether that drug might help Alzheimer’s patients—a new hypothesis that might not have been obvious without the knowledge graph.

The overall goal of this project is to evaluate using biomedical knowledge graphs as a means for discovery in cancer-associated omics datasets.

## Project Part I

Work as a team to understand the literature and resources available in the biomedical knowledge-graph space. 
Seek to understand in detail:

 * What is a KG?
 * How are KGs constructed from biomedical data?
 * What types of data and what are the sources? 
 * How are KGs represented?
 * How do we query a KG?
 * How do we store the underlying data?
 * How could we evaluate how useful a KG is or compare one KG to another?
 * What biomedical KGs are available that would be suitable for your project (e.g., Hetionet, PrimeKG, Petagraph ...)? 
 * What types of omics data (gene-expression, proteomics, variants and mutations e.g. COSMIC database) could be integrated with the KG, and what discoveries might we make?
 * Can we use a generic biomedical KG or is a disease-specific one (if available) better or need to be constructed?

### Building a Knowledge Graph from literature

These are the specific steps we could use to build a KG from a set of papers (note in this case we can use the abstracts of the papers alone since they will summarize the principle 'entities' and 'relations' between the entities that the paper describes)

1. Select or curate a set of PubMed abstracts

2. Entity and relationship extraction

The power of Generative AI tools has completely changed this step  - and we can now use e.g. copilot to perform this step.
An example prompt might be:

_We are constructing a knowledge graph from the pubmed abstracts below. Using the schema below for entity and relationship extraction, produce entity and relationship CSV files suitable for import to Neo4j  _                                                                          
{                                                                                                                                            
  "nodes": [                                                                                                                                 
    "Gene",                                                                                                                                  
    "Protein",                                                                                                                               
    "Pathway",                                                                                                                               
    "BiologicalProcess",                                                                                                                     
    "Disease",                                                                                                                               
    "Drug",                                                                                                                                  
    "Variant",                                                                                                                               
    "CellType",                                                                                                                              
    "Tissue"                                                                                                                                 
  ],                                                                                                                                         
                                                                                                                                             
  "relationships": [                                                                                                                         
    "ENCODES",                                                                                                                               
    "INTERACTS_WITH",                                                                                                                        
    "PHOSPHORYLATES",                                                                                                                        
    "UBIQUITINATES",                                                                                                                         
    "ACTIVATES",                                                                                                                             
    "INHIBITS",                                                                                                                              
    "STABILIZES",                                                                                                                            
    "PARTICIPATES_IN",                                                                                                                       
    "PROMOTES",                                                                                                                              
    "SUPPRESSES",                                                                                                                            
    "TREATS",                                                                                                                                
    "ASSOCIATED_WITH",                                                                                                                       
    "HAS_VARIANT"                                                                                                                            
  ]                                                                                                                                          
}   

(Note that this uses a predefined set of entity and relationship types, but we could alter these appropriately according to our goals - i.e. what types of entities and relations we want to capture from the abstracts).

We could also prompt the GenAI to provide us with CSV files (a commonly used format for import to KG tools). There are many different tools available for KG creation and analysis, here we use [Memgraph](https://memgraph.com/) which is an open source variant of [Neo4j](https://neo4j.com/).

Here are some example CSV files generated from [this set of pubmed abstracts](https://github.com/EwingLabWiki/insilicoProjects/blob/main/abstract-33536604-set.txt). These were generated using copilot and we asked the GenAI to provide us with a separate file for each type of entity:

[Diseases](https://github.com/EwingLabWiki/insilicoProjects/blob/main/Disease.csv)
[Genes](https://github.com/EwingLabWiki/insilicoProjects/blob/main/Gene.csv)
[Proteins](https://github.com/EwingLabWiki/insilicoProjects/blob/main/Protein.csv)
[Pathways](https://github.com/EwingLabWiki/insilicoProjects/blob/main/Pathway.csv)
[Tissues](https://github.com/EwingLabWiki/insilicoProjects/blob/main/Tissue.csv)
[Variants](https://github.com/EwingLabWiki/insilicoProjects/blob/main/Variant.csv)

[Relationships](https://github.com/EwingLabWiki/insilicoProjects/blob/main/Relationships.csv)


CSV files
↓
Memgraph LOAD CSV
↓
Graph created
↓
Query using Cypher
↓
Visualize in Memgraph Lab


↓
CSV files
↓
Memgraph LOAD CSV
↓
Graph created
↓
Query using Cypher
↓
Visualize in Memgraph Lab


## Project Part II

Possible specific project areas:

 * Incorporate transcriptomics, proteomics, and metabolomics data into an existing KG.
 * Repurpose existing drugs for paediatric brain tumours by integrating multi-omics data
 * Construct a domain-specific KG for a rare cancer such as a paediatric brain tumour such as AT/RT or medulloblastoma by mining pubmed abstracts
 * Integrate TCGA/ICGC mutation and expression data with a KG.


#### Useful Resources

Intro to biomedical knowledge graphs:
https://youtu.be/-jkKlY9UA_Y

Conference presentation showing the potential of knowledge graphs:
https://youtu.be/-sTeNndMLSA?list=PLmX8XnLr6zeEEr8nLraOvSdHnTccAE5sR


