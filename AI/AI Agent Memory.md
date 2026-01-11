> Reading [mem0](https://arxiv.org/pdf/2504.19413) paper for reference and trying to replicate simple version of it. Below notes are (mostly) taken from that paper.


**Two Methods:**
1. Extracting salient features from conversation through dedicated modules for memory extraction and updation.
2. Extending this by integrating graph-based memory representations, where memories are stored as directed labeled graphs with entities as nodes and relationships as edges.

#### Mem0 (1) Methodology

Since, it employs two phases- extraction and updation

##### Extraction Phase

1. Conversational summary S is retrieved from the database that encapsulates the semantic content of the conversation history.
2. m messages from the history. (m is the configurable hyperparameter, experimentally m = 10 is found to be a sweet spot)
3. We set up module that will periodically update the summary at 1. This runs asynchronously.
4. The prompt for LLM will finally be the summary followed by the last m messages and we extract out n salient features as memories.

##### Update Phase

1. During update phase, we evaluate each new fact with existing memories and find s existing similar memories using vector embedding from db.
2. We then present these memories and the candidate fact to the LLM as a tool-call and the LLM then decide to do one of 4 operations -
	1. ADD -       Add new memory
	2. UPDATE - Update existing memory
	3. DELETE - Delete existing memory
	4. NOOP -    Do no operation


#### Mem0 (2) Methodology

This method implements a graph-based memory approach. Memories are represented as directed labeled graph G = (V, E, L) -
	where, 
		Node V = entity (Alice, San Francisco)
		Edge E = Relationship between entities (Lives_in)
		Label L = Assign semantic types to nodes (Alice - Person, San Francisco - City)

Each entity node V has 3 components:
1. Entity type classification (Person, Location, Event, etc.)
2. Embedding vector that captures semantic meaning.
3. Additional metadata including timestamp of creation.

Relationships are denoted as (Vs, r, Vd), where -
1. Vs - Source node
2. Vd - Destination node
3. r    - labeled edge connecting them

**Pipeline Building**

Extraction process employs two processes -

1. Entity Extractor (can be LLM-based or simple library-based) - 
	This module processes input text to identify a set of entities along with their corresponding types.
	
2. Relationship Generator (LLM-based module)-
	1. This module generates meaningful connections between above entities.
	2. For each entity pair, we evaluate if relationship exists, if it does we also generate corresponding label (Need good prompt in LLM for this).
	3. Thus, we generate relationship triplets as mentioned above.
	4. For new relationships, we calculate the embeddings of both the source and the destination node, then search for existing nodes with semantic similarity above threshold 't'. Based on node existence, the system will create both new nodes, create one new node or use existing nodes before establishing the relationship with appropriate metadata.
	5. It also has conflict detection (LLM-based update resolver) that determines if certain relationships should be obsolete.


#### Memory Retrieval

It implements a dual-approach strategy for optimal information access.

1. The entity-centric method first identifies key entities from the query, then leverages semantic similarity to locate corresponding nodes in the knowledge graph.
2. It will then explore both incoming and outgoing relationships from these anchor nodes and construct a comprehensive sub-graph that captures relevant contextual information.
3. In complement to this, we calculate the dense embedding vector the query and match it against all the triplets' embedding vectors and use the memories that pass a configurable threshold.

Memory Retrieval makes use of both these methods to ensure proper retrieval for both entity based queries and broad queries.

#### Diagrams

![[Pasted image 20251018173534.png]]
