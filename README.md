# LangGraph practice

My notebooks from learning [LangGraph](https://langchain-ai.github.io/langgraph/), a library for building AI agents as graphs. Each node is a step, such as calling a model or a tool, and the edges decide what runs next.

The notebooks go from a three-node graph to an agent that stops and asks a person for help.

## Notebooks

Read them in this order:

| Notebook | What it covers | Model |
|---|---|---|
| [Basics](BASICS_Module_0.ipynb) | Running a local model, and searching the web with Tavily | Llama 3 with Ollama |
| [Simple graph](SimpleGraph_Module_1.ipynb) | State, nodes and a conditional edge | none |
| [Chain](Chain_Module_1.ipynb) | Message history and tool calls | Mistral Large |
| [Agent with memory](Agent_%28and___agent_with_memory%29_Module_1.ipynb) | An agent that loops over tools and remembers earlier turns | Mistral Large |
| [State schemas](State_Schema_Module_2.ipynb) | Defining state with TypedDict, dataclasses and Pydantic | Mistral Large |
| [Chatbot](practicing---chatbot.ipynb) | A chatbot built up step by step: tools, a ReAct loop, then memory | DeepSeek R1 Distill on Groq |
| [Human in the loop](practicing%20--%20HITL-chatbot.ipynb) | Pausing the graph to ask a person, then resuming | DeepSeek R1 Distill on Groq |
| [Debugging](practicing%20--%20debugging.ipynb) | Tracing runs with LangSmith | Llama 3 on Groq |

The outputs and graph drawings are saved, so you can read everything on GitHub without running it.

## Run them

Each notebook installs or imports what it needs. The simple graph needs no key. For the others, add your own:

- **Mistral notebooks:** set your key in the first cells, where it says `*_*`.
- **Notebooks that start with "practicing":** create a `.env` file with `GROQ_KEY`, and `TAVILY_KEY` or `LANG_SMITH_KEY` where they are used.

I wrote these in mid-2025, so some models may have been retired. If one fails, replace its name with a current model.
