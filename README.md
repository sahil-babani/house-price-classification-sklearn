# LangChain Research Agent

A command-line research assistant built with LangChain that takes a natural language query, gathers information using web and Wikipedia search, and returns a structured, parsed research summary.

## What it does

Given a query like `"What are the latest advancements in AI?"`, the agent:

1. Uses an LLM (OpenAI's GPT-4o or Anthropic's Claude, configurable) to interpret the query
2. Calls tools to gather information:
   - **Web search** — searches the web for current, relevant information
   - **Wikipedia lookup** — pulls background and reference information
   - **Save to file** — writes the final structured output to a local file
3. Parses the LLM's response into a structured format using Pydantic, so the output is always predictable and easy to use programmatically — not just free-form text

## Output format

Every response is parsed into a structured object:

```python
class ResearchResponse(BaseModel):
    topic: str
    summary: str
    sources: list[str]
    tools_used: list[str]
```

This means downstream code (or a future UI) can rely on consistent fields instead of parsing free text.

## Tech stack

- **LangChain** — agent orchestration (`create_tool_calling_agent`, `AgentExecutor`)
- **Pydantic** — structured output parsing and validation
- **OpenAI / Anthropic APIs** — swappable LLM backends
- **python-dotenv** — environment variable management for API keys

## Setup

1. Clone the repo and create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # or venv\Scripts\activate on Windows
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root with your API key(s):
   ```
   OPENAI_API_KEY=your_key_here
   ANTHROPIC_API_KEY=your_key_here
   ```
   (`.env` is gitignored — never commit your keys.)

4. Run the agent:
   ```bash
   python main.py
   ```

## Example

**Query:** `"What are the latest advancements in AI?"`

**Output:**
```json
{
  "topic": "Latest advancements in AI",
  "summary": "...",
  "sources": ["...", "..."],
  "tools_used": ["web_search", "wikipedia"]
}
```

## Project status

Actively being developed. Current focus: expanding the tool set and improving source citation accuracy.

## What I learned

Building this project helped me understand how LLM agents decide when and how to call external tools, how to enforce structured output from a non-deterministic model using Pydantic parsers, and how to design a prompt template that keeps an agent on-task across multiple tool calls.
