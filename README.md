# Lang — LangGraph & LangChain Learning Repository

A hands-on repository exploring **LangGraph** and **LangChain** to build stateful AI chatbots, tool-calling agents, persistent memory, and human-in-the-loop workflows.

## Project Structure

- `1-BasicChatbot/1-basicChatbot.ipynb` — Step-by-step progression from a basic LangGraph chatbot to tool calling, memory persistence, ReAct architecture, and streaming.
- `2-HumanInTheLoop/2-human.ipynb` — Exploring human-in-the-loop workflows using LangGraph `interrupt` and `MemorySaver`.
- `requirements.txt` — Core Python dependencies (`langchain`, `langgraph`, `langsmith`, `langchain-groq`, `langchain_tavily`, `python-dotenv`, `ipykernel`).
- `pyproject.toml` — Project configuration (`lang-ai-chatbot`, Python `>=3.11`).

---

## What Was Learned in `1-BasicChatbot`

`1-BasicChatbot/1-basicChatbot.ipynb` covers the core building blocks of stateful agentic applications in LangGraph:

### 1. State Management & `StateGraph` Basics
- Defined a typed graph state (`AgentState`) using `TypedDict` and `Annotated[list, add_messages]` so incoming messages are appended to conversation history instead of overwriting it.
- Built a graph with `StateGraph(AgentState)`, registered nodes (`add_node`), connected execution flow with `START`, `END`, and `add_edge`, and compiled it with `.compile()`.
- Visualized the compiled graph structure with `graph.get_graph().draw_mermaid_png()`.
- Executed the graph synchronously with `.invoke()` and `.stream()`.

### 2. LLM Setup & Environment Configuration
- Loaded environment variables from `.env` using `python-dotenv` (`load_dotenv()`).
- Configured `ChatGroq` (`langchain_groq`) as the chat model (`openai/gpt-oss-20b`).

### 3. Chatbot with Tool Calling
- Integrated **Tavily Search** (`TavilySearch(max_results=2)` from `langchain_tavily`) for live web search.
- Created custom Python tools (e.g., `multiply(a: int, b: int) -> int`) using type hints and docstrings so the LLM understands tool schemas.
- Bound tools to the model with `llm.bind_tools(tools)`.
- Used LangGraph's prebuilt `ToolNode` and `tools_condition` with `add_conditional_edges` to route to `"tools"` when the model emits a tool call, or to `END` when it produces a final response, looping `"tools"` back to the LLM node.

### 4. Memory Persistence & ReAct Architecture
- Observed that without a checkpointer, each `graph.invoke()` call is stateless and forgets prior turns.
- Added `MemorySaver` (`langgraph.checkpoint.memory`) as a `checkpointer` during `builder.compile(checkpointer=memory)`.
- Managed isolated multi-turn conversations using `config={"configurable": {"thread_id": "..."}}`.
- Combined the tool-calling loop with `MemorySaver` to implement a stateful **ReAct** (Reason + Act) agent.

### 5. Streaming (`.stream()` & `.astream_events()`)
- **`stream_mode="updates"`**: Streams only the incremental state updates returned after each node runs.
- **`stream_mode="values"`**: Streams the full graph state after each node runs.
- **`astream_events(..., version="v2")`**: Enables asynchronous, fine-grained event streaming.

---

## Setup & Usage

1. **Create and activate a virtual environment** (Python 3.11+):
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**:
   Create a `.env` file in the project root with your API keys (e.g., Groq and Tavily API keys).

4. **Run the notebooks**:
   Open `1-BasicChatbot/1-basicChatbot.ipynb` in Jupyter / VS Code and select the `.venv` kernel.
