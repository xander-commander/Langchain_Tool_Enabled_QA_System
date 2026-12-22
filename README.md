# LangChain Tool-Enabled QA System

A staged Python question-answering project that progresses from prompt templates to semantic document retrieval and model-selected tools. A small, included planetary knowledge base makes the retrieval and tool-routing behavior easy to inspect.

## What it demonstrates

- Prompt construction with `PromptTemplate` and `FewShotPromptTemplate`.
- Loading local text documents and representing them with OpenAI embeddings.
- Similarity search using a Chroma vector store.
- Binding Python functions as tools and dispatching the model's selected call.
- Composing a prompt, tool-enabled model, and custom executor into a LangChain runnable pipeline.

## Explore the stages

| File | Behavior |
| --- | --- |
| [main.py](main.py) / [stage1.py](stage1.py) | Reads a question, formats a prompt, invokes the model, and prints its answer. |
| [stage2.py](stage2.py) | Uses planet examples to demonstrate few-shot prompting and structured responses. |
| [stage3.py](stage3.py) | Embeds the local text corpus and prints the most relevant document for a query. |
| [stage4.py](stage4.py) | Adds distance, orbital-period, and document-search tools, then dispatches a selected tool call. |
| [stage5.py](stage5.py) | Combines prompt formatting, tool selection, and execution with `RunnableLambda`. |
| [planets/](planets/) | Nine local text files used by the retrieval stages. |

The final stage follows this flow:

```text
Question -> PromptTemplate -> ChatOpenAI with tools -> tool executor -> result
                                                        |
                                      lookup table or Chroma similarity search
```

## Run locally

Use Python 3 and a virtual environment:

```sh
git clone https://github.com/xander-commander/Langchain_Tool_Enabled_QA_System.git
cd Langchain_Tool_Enabled_QA_System
python3 -m venv .venv
source .venv/bin/activate
python -m pip install python-dotenv langchain-core langchain-openai langchain-community chromadb
```

Create a local `.env` file:

```dotenv
OPENAI_API_KEY=your-openai-api-key
```

Run a stage from the repository root so its relative `planets/` path resolves:

```sh
python stage1.py
# Example input: What is a vector database?

python stage3.py
# Example input: Which planet has prominent rings?

python stage5.py
# Example input: How far is Mars from the Sun?
```

Each script reads one input and prints a result. `stage5.py` also prints the chain representation after the answer. The model selection follows each script's configuration; stages 4 and 5 explicitly use `gpt-4o-mini`.

## Tools in stages 4 and 5

| Tool | Data source |
| --- | --- |
| `PlanetDistanceSun` | A Python lookup table for Earth, Mars, Jupiter, and Pluto. |
| `PlanetRevolutionPeriod` | A Python lookup table for the same four objects. |
| `PlanetGeneralInfo` | Similarity search over the included planetary text files. |

Lookup-table tools return a fallback message for unsupported names. The search tool uses the closest matching document; the corpus is a small learning dataset rather than a comprehensive astronomy reference.

## Implementation notes

- The retrieval stages build their vector store when the script starts; they use external embedding calls and do not configure a persistent index directory.
- The tool dispatcher handles the first returned tool call. The examples are single-question workflows rather than a multi-turn chat service.
- Dependencies are unpinned and no automated test suite is committed. Package compatibility and live behavior depend on the installed libraries and model access.
