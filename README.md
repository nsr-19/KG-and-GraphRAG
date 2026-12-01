# Knowledge Graphs & GraphRAG: code demos

Two Jupyter notebooks that accompany the *Knowledge Graphs & GraphRAG* lecture. They take a learner from a hand-built graph of eight nodes to an agent that answers questions over a graph an LLM built from text.

| | Part 1 | Part 2 |
|---|---|---|
| Notebook | [part1_knowledge_graphs.ipynb](part1_knowledge_graphs.ipynb) | [part2_graphrag.ipynb](part2_graphrag.ipynb) |
| Title | Knowledge Graphs with Neo4j and Cypher | From Vector Search to GraphRAG |
| You build | The Apollo graph from the slides, by hand | A vector index, a knowledge graph, a hybrid retriever and an agent |
| Needs | A Neo4j database | A Neo4j database and an OpenRouter API key |
| Run time | About 20 seconds | About 4 minutes |
| Cost per run | Free | 1 to 2 US cents of model usage |

Both notebooks use **LangChain** with **Neo4j**. Part 2 uses **OpenAI models through OpenRouter**.

An assignment that follows Part 2, with its worked solution, is in [assignment/](assignment/).

## Contents

- [What is in this folder](#what-is-in-this-folder)
- [What you need](#what-you-need)
- [Setup on your own machine](#setup-on-your-own-machine)
- [Setup on Google Colab](#setup-on-google-colab)
- [Running the notebooks](#running-the-notebooks)
- [Part 1 in detail](#part-1-in-detail)
- [Part 2 in detail](#part-2-in-detail)
- [The sample data](#the-sample-data)
- [The assignment](#the-assignment)
- [Changing things](#changing-things)
- [Troubleshooting](#troubleshooting)
- [Safety](#safety)
- [Notes for the instructor](#notes-for-the-instructor)

## What is in this folder

| File | What it is |
|---|---|
| `part1_knowledge_graphs.ipynb` | Demo for Part 1 of the lecture. Saved with its outputs. |
| `part2_graphrag.ipynb` | Demo for Part 2 of the lecture. Saved with its outputs. |
| `data/tern_program.txt`, `data/halcyon_program.txt` | The two sample documents used in Part 2. The notebook writes these files itself, so they are here only for reference. |
| `assignment/graphrag_assignment.ipynb` | The assignment that learners receive: a business case with `TODO` cells and self-checks. |
| `assignment/graphrag_assignment_solution.ipynb` | The worked solution, with model answers and grading notes. Keep it from learners until they have submitted. |
| `assignment/data/` | The three documents of the case. The assignment notebooks write these files themselves, so they are here only for reference. |
| `Knowledge Graphs & GraphRAG.pptx` | The lecture deck. |
| `.env` | Your credentials. **You create this file; it is not shared.** See below. |

## What you need

1. **A Neo4j database.** A free [Neo4j AuraDB](https://console.neo4j.io) instance is enough for both parts.
   - Create an instance and download the credentials file it offers. The file holds four values: `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD` and `NEO4J_DATABASE`.
   - A new instance takes a few minutes to become reachable.
   - Use an instance that holds nothing you care about. **Both notebooks empty the database when they start.**
2. **An OpenRouter API key** (Part 2 only). Create one at [openrouter.ai](https://openrouter.ai) and add a little credit. The notebook calls a small OpenAI chat model and an OpenAI embedding model.
3. **Python 3.10 or newer**, or a Google account for Colab.

## Setup on your own machine

Use a fresh virtual environment. Part 2 needs LangChain 1.x, and installing that on top of an older LangChain setup breaks the older one.

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS or Linux
source .venv/bin/activate

pip install langchain langchain-neo4j langchain-openai langchain-text-splitters \
            python-dotenv networkx matplotlib ipykernel
```

Then create a file named `.env` in this folder:

```
NEO4J_URI=neo4j+s://<your-instance-id>.databases.neo4j.io
NEO4J_USERNAME=<your-username>
NEO4J_PASSWORD=<your-password>
NEO4J_DATABASE=<your-database-name>
OPENROUTER_API_KEY=<your-openrouter-key>
```

The first four lines are exactly what the AuraDB credentials file contains, so you can save that file as `.env` and add the last line. Part 1 needs only the Neo4j values.

Open a notebook in VS Code or Jupyter and choose the `.venv` environment as its kernel.

## Setup on Google Colab

Each notebook is a single file and brings everything it needs.

1. Upload the notebook to Colab.
2. Give it your credentials in one of two ways:
   - Open **Secrets** (the key icon in the left bar), add the same names as in the `.env` file above, and switch on notebook access for each. They are remembered for next time.
   - Or do nothing, and type each value in when the notebook asks.
3. Run all cells. The first cell installs the packages Colab does not already have. Part 2 writes its two sample documents itself.

If the import cell fails straight after the install, choose **Runtime → Restart session** and run all cells again.

## Running the notebooks

- Run each notebook from top to bottom. Later cells depend on earlier ones.
- **Each notebook empties the database in its first steps.** You can run Part 1, then Part 2, then Part 1 again, in any order, against the same instance.
- If the database holds anything these demos did not create, the reset stops with an error and deletes nothing. Point the notebook at an empty instance, or run `reset_database(force=True)` if everything in the instance really can go.
- The notebooks are saved with their outputs, so they can be read without being run. Model answers differ a little from run to run; the facts in them should not.
- Keep the Neo4j console open in a browser tab (open your instance and go to **Query**). Notes marked **In the console** give a query to paste there, to see the same result as an interactive picture.

## Part 1 in detail

**Goal:** understand what a knowledge graph is by building one and asking it questions in Cypher.

Every query is a Cypher string sent with LangChain's `Neo4jGraph`: `kg.query(cypher)`. A small helper, `draw()`, shows the whole graph as a picture.

| Section | What happens | Slide it follows |
|---|---|---|
| 1 · Build a graph | The five `CREATE` lines from the deck. Running them twice makes duplicates; `MERGE` fixes that. Ends with the six-node Apollo and Gemini graph. | *Four building blocks of a graph*, *Building a graph with Cypher*, *The graph we'll query* |
| 2 · Query the graph | `MATCH`, `WHERE`, `RETURN`, then find by label, filter by property, follow a relationship, count and group. | *A Cypher query has three parts*, *Four queries you'll write most* |
| 3 · Follow a path | Two hops in one pattern, then a variable-length path that links two astronauts who never flew together. | *One pattern can cross several hops* |
| 4 · Grow the model | Adds a `Program` label and a `PART_OF` relationship, then asks a question across two relationship types. | *Multi-hop questions become a path* |
| 5 · What Part 2 builds on | Query parameters, and the schema description that an LLM will read in Part 2. | *From a question to a graph query* |
| 6 · Your turn | Four exercises with hidden solutions. | |

## Part 2 in detail

**Goal:** see where vector search stops working, what a knowledge graph adds, how to combine the two, and how an agent chooses between them.

The same four questions are put to each method.

| Name | Question | What it takes |
|---|---|---|
| `lookup` | What went wrong on Tern 5? | One paragraph holds the answer. |
| `multi-hop` | What had the commander of Daniel Reyes's Halcyon mission flown before? | Two facts from two paragraphs must be joined. |
| `all documents` | Which astronauts have flown in both the Tern program and the Halcyon program? | Every mission report matters. |
| `two kinds of evidence` | The `multi-hop` question, plus "and what went wrong on that flight?" | A chain of facts, then the story behind the last one. |

### The four stages

| Stage | What it does | LangChain pieces used |
|---|---|---|
| 1 · Vector search | Loads and chunks the two files, embeds the chunks, stores them in Neo4j with a vector index, and answers from the most similar chunks. | `Document`, `RecursiveCharacterTextSplitter`, `OpenAIEmbeddings`, `Neo4jVector.from_documents`, `as_retriever` |
| 2 · GraphRAG | An LLM extracts people, missions and programs from every chunk into a graph, and the result is checked. Two ways to query it: **entity lookup** (find the named entities, return their neighbors) and **text-to-Cypher** (the model writes the query). | `LLMGraphTransformer`, `Neo4jGraph.add_graph_documents`, `with_structured_output`, `GraphCypherQAChain`, `with_retry` |
| 3 · Hybrid | Chunks and entities are linked by `MENTIONS`, so each retriever guides the other: text first then graph, and graph first then text. Both go into one prompt. | `Neo4jVector.from_existing_index` with `retrieval_query` |
| 4 · An agent picks the retriever | The retrievers become tools, and the model decides which to call for each question, sometimes several in a row. | `create_retriever_tool`, `@tool`, `create_agent` |

### What you should see

The scoreboard after Stage 3:

| | vector | graph | hybrid |
|---|---|---|---|
| `lookup` | yes | - | yes |
| `multi-hop` | - | yes | yes |
| `all documents` | - | yes | yes |
| `two kinds of evidence` | - | - | yes |

The agent's scoreboard after Stage 4 shows every question answered correctly, with the tools it chose. For the `two kinds of evidence` question it calls the graph first and then the document search.

### How Part 2 follows the slides

| Slide | Where it shows up |
|---|---|
| *Where vector RAG falls short* | Stage 1, the `multi-hop` and `all documents` questions |
| *Index time: build both stores once* | Stages 1 and 2: chunks with embeddings, then the extracted graph |
| *From a question to a graph query* | Stage 2: entity lookup and text-to-Cypher |
| *Query time: two retrievers, one prompt* and *One question, two kinds of evidence* | Stage 3 |
| *GraphRAG is a family of patterns* (router, agentic) | Stage 4 |
| *Keeping the graph healthy* (lock the schema, track the source) | Stage 2: `allowed_nodes`, and the `MENTIONS` links from each chunk |

## The sample data

Part 2 uses two short text files about a space agency that does not exist.

- `tern_program.txt`: six Earth-orbit missions, Tern 1 to Tern 6.
- `halcyon_program.txt`: six lunar missions, Halcyon 1 to Halcyon 6.
- 13 astronauts, 12 missions, 26 paragraphs, about 1,450 words in total.
- Each mission has two paragraphs: one with the facts (date, rocket, crew and roles), one with what happened.

**Why invented?** A model already knows the real Apollo missions and would answer from memory, which hides exactly the failures the lesson is about. With invented documents, every correct answer has to come from what was retrieved.

The notebook writes both files from two of its own cells. To change the data, edit the text in those cells and run the notebook again from the top; editing the files in `data/` has no effect.

## The assignment

**Goal:** apply Part 2 to a business case. Part 1 is not assessed: the only Cypher a learner writes is for retrieval (the examples in the text-to-Cypher prompt and one retrieval query of the hybrid), and every other statement is provided.

**The case.** Wrenfield Cycles, an invented e-bike maker, had a strike, a fire, a flood and a brake recall at its suppliers in 2025. Its document assistant, built on vector search, could not say which bikes each incident affected. The learner is the AI engineer who finds out why and builds a better one.

**The data.** Three invented documents: a supplier directory, the product specifications and an incident log. Together they hold 27 paragraphs and about 1,400 words, covering 8 suppliers, 12 parts, 6 bike models and 10 incidents.

| Task | What the learner does | Points |
|---|---|---|
| 1 | Rebuilds the vector-search assistant and shows where it fails | 15 |
| 2 | Configures `LLMGraphTransformer` for a given data model, extracts the graph and checks it | 25 |
| 3 | Writes the text-to-Cypher prompt and builds the `GraphCypherQAChain` | 20 |
| 4 | Builds the hybrid retriever: text first, graph first, then both | 25 |
| 5 | Runs the scoreboard, reports two risk findings and writes a recommendation memo | 15 |
| Bonus | Turns the retrievers into tools for an agent | +10 |

Each task ends with a short written question, and 35 of the 100 points are for those answers. Two of them need an experiment: removing one instruction from the graph extraction, and reasoning about a missing link between text and graph. The heading of each step shows its points.

**How the two notebooks relate.** The solution is the assignment notebook with each `TODO` filled in and each written answer given. Every provided cell, **Check** cells included, is identical in both and carries the same cell id. If you change a provided cell, change it in both notebooks.

**For the instructor**

- Hand out `graphrag_assignment.ipynb` only.
- The setup is the same as for Part 2, and the assignment uses the same database. It empties the database when it starts, as the demos do, and the demos can clear what the assignment leaves behind.
- A working submission scores 1 of 4 for vector search, 2 of 4 for the graph and 4 of 4 for the hybrid on the case's four test questions. The saved solution shows these scores.
- A full run of the solution takes about 5 minutes and costs a few cents of model usage.
- The solution notebook carries a **Grading** note at the end of each task.
- A learner whose graph does not pass the checks in Task 2 cannot do Tasks 3 to 5. The check prints the names that are wrong, which is usually enough to fix the instructions.

## Changing things

| To change | Where |
|---|---|
| The chat model | `CHAT_MODEL` in Part 2's connection cell. Any OpenRouter model that supports tool calling should work. A different model may write Cypher or pick tools differently. |
| The embedding model | `EMBEDDING_MODEL` in the same cell. Run the notebook from the top afterwards, so the index is rebuilt with the new vectors. |
| How many chunks vector search returns | `search_kwargs={"k": 4}` where the retrievers are created. |
| Chunk size | `RecursiveCharacterTextSplitter(chunk_size=500, ...)`. The sample paragraphs are sized so that each becomes one chunk. |
| What the graph may contain | `allowed_nodes`, `allowed_relationships` and the properties in the `LLMGraphTransformer` cell. Update the rules in `CYPHER_TEMPLATE` to match. |
| Which tools the agent has | The tool definitions in Stage 4. The description of a tool is what the model routes on. |

## Troubleshooting

| What you see | Likely cause and fix |
|---|---|
| `ServiceUnavailable`, or the connection cell hangs | The instance is still starting, or it was paused after a period without use. Check it in the Aura console, resume it, and run the cell again. |
| `RuntimeError: This database holds ... node(s) that these demos did not create` | The database holds other data, and the reset refused to delete it. Use an empty instance, or run `reset_database(force=True)` if all of it can go. |
| `ModuleNotFoundError` or `ImportError` on the import cell | The packages are missing or too old. Install them into a fresh virtual environment with the command above and select that environment as the kernel. |
| A prompt for `NEO4J_URI` or another value appears | No `.env` file was found next to the notebook, or it lacks that line. Type the value in, or fix the file and run the cell again. |
| `401` or `402` from OpenRouter | The API key is wrong, or the account has no credit. |
| An error about the model not being found | The model named in `CHAT_MODEL` is no longer offered on OpenRouter. Pick another one that supports tool calling. |
| The scoreboard shows a `-` where this page shows `yes` | Model output varies. Run the cell again. If it keeps happening after a change of model, read the Cypher it wrote in Stage 2: the usual cause is a guessed property value. |
| The count after extraction is not 12 missions, 13 people and 2 programs | The model slipped on a chunk. Run the notebook again from the top. |
| The picture in Part 1 is a tangle of many boxes | The database was not empty when the notebook started. Run the notebook again from the top. |
| `SyntaxError` at an `await` line | The notebook is being run as a plain Python script. Run it in Jupyter, VS Code or Colab, which allow `await` at the top level. |

## Safety

- **Keep `.env` private.** It holds your database password and your API key. Do not commit it, upload it or share it with the notebooks. The notebooks themselves contain no credentials.
- **The notebooks delete data.** They empty the database they are pointed at. Use an instance kept for these demos.
- **A model writes database queries in Part 2.** `GraphCypherQAChain` requires `allow_dangerous_requests=True` for that reason: a model that writes queries could also write a `DELETE`. Outside a demo, connect with a database user that can only read.
- **Model usage costs money.** A run of Part 2 costs a couple of cents. Set a spending limit on the OpenRouter key if you hand the notebook to a class.

## Notes for the instructor

- **Order.** Part 1 follows the *Knowledge Graphs* section of the deck and Part 2 follows the *GraphRAG* section. Each notebook's headings match the slide titles, so you can move between deck and notebook.
- **Rehearse against the instance you will teach with.** Both notebooks reset it, so a rehearsal leaves nothing behind that could affect the class.
- **Saved outputs.** If you would rather reveal each result live, clear all outputs before class. If the network fails mid-class, the saved outputs are your fallback.
- **The slowest steps** in Part 2 are graph extraction (one model call per chunk, run side by side) and the two scoreboards. Each takes from several seconds to about a minute.
- **Good places to pause** in Part 2:
  - After Stage 1's failed answers, show the retrieved chunks before explaining why.
  - In Stage 2, read the Cypher the model wrote aloud; learners wrote the same patterns in Part 1.
  - In Stage 4, ask the class to predict which tool the agent will call before running each cell.
- **Questions that tend to come up**
  - *Why is the name stored in `id` in Part 2 but `name` in Part 1?* LangChain's graph builder stores every entity's name in `id`. Part 1 follows the deck.
  - *Why does the agent sometimes call a tool twice?* It breaks a hard question into steps. That is the difference between an agent and a one-step router.
- **Each learner needs their own Neo4j instance.** The notebooks empty the database, so a shared instance would have learners deleting each other's work.
