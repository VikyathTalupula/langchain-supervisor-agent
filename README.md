# Supervisor Agent (Multi-Agent System with LangChain)

A **supervisor agent** that reads a user's question and decides which specialist agent should handle it:

```
                 ┌──────────────────────┐
  user query ──▶ │   Supervisor agent   │
                 └─────────┬────────────┘
                 ┌─────────┴─────────┐
                 ▼                   ▼
        Research agent         Math agent
     (explains topics)     (solves expressions)
```

## How it works
1. **LLM:** `openai/gpt-oss-120b` served by **Groq** (`ChatGroq`).
2. **Prompt:** the standard ReAct prompt pulled from LangSmith Hub (`hwchase17/react`).
3. **Specialist agents:** each is a ReAct agent (`create_react_agent` + `AgentExecutor`) with its own tool:
   - Research agent → `research_function` tool
   - Math agent → `maths_function` tool
4. **Wrapper tools:** each specialist executor is wrapped in a function and turned into a `StructuredTool`.
5. **Supervisor:** a third ReAct agent whose *tools are the other agents*. It reasons about the question and routes it.
6. `handle_parsing_errors=True` lets agents recover when the LLM's output format slips.

Example questions: *"what is 1000 × 23674"* → math agent; *"what's the future of reinforcement learning?"* → research agent.

Note: the last saved run hit Groq's free-tier rate limit, so that cell's output was cleared.

## Run it
Open `supervisor_agent.ipynb` in Google Colab and run the cells top to bottom.

> **API keys:** the notebook asks for your keys at runtime (`getpass`), so no keys are stored in this repo. Get a free Groq key at <https://console.groq.com>.

## Tools
LangChain · LangSmith · Groq (gpt-oss-120b) · Python

## Author
**T S S V Vikyath**
