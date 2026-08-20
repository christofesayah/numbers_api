# numbers_api

A crewAI project using JSON-first configuration.

## Running

```bash
crewai run
```

## Project Structure

- `agents/` - Agent definitions (JSONC)
- `crew.jsonc` - Crew definition with tasks and configuration
- `tools/` - Custom tools (Python)
- `knowledge/` - Knowledge files for agents

> **Note:** `custom:<name>` tool references execute `tools/<name>.py` as local
> Python code when the crew loads. Only run crew projects from sources you
> trust.

## What This Project Does

`numbers_api` is a single-agent CrewAI project that generates interesting facts about numbers. You provide a prompt containing a number, and the `fact_generator` agent uses the Numbers API to retrieve a fact and present it in a simple, engaging format.

The crew has one sequential task:

1. The `fact_generator` agent receives the user's `{prompt}`.
2. It calls the custom `numbers_api_tool`.
3. The tool requests a fact from `http://numbersapi.com/{number}/{type}`.
4. The agent returns the API result as a shareable fact.

The tool supports these fact types:

- `trivia` - an interesting general fact about the number
- `math` - a mathematical fact
- `date` - a fact related to a calendar date
- `year` - a fact related to a year

## Project Files

- `crew.jsonc` - connects the task to the `fact_generator` agent and the custom tool.
- `agents/fact_generator.jsonc` - defines the agent's role, goal, Gemini model, and behavior.
- `tools/numbers_api_tool.py` - defines the CrewAI tool, validates its inputs, calls the Numbers API, and returns the response or an error message.
- `knowledge/user_preference.txt` - placeholder for knowledge files if project-specific preferences are added later.
- `.env.example` - template for the required Gemini configuration.

## Environment Setup

Copy `.env.example` to `.env` and add your Gemini API key:

```dotenv
MODEL=gemini/gemini-3.6-flash
GEMINI_API_KEY=your_gemini_api_key
```

Install the project dependencies with `uv`:

```bash
uv sync
```

## Running the Crew

Start the project from the `numbers_api` directory:

```bash
crewai run
```

When prompted, enter a question or instruction that includes the number you want to investigate. For example:

```text
Give me an interesting trivia fact about 42.
```

The agent determines the appropriate number and fact type from the prompt before using the tool. The Numbers API is an external HTTP service, so an internet connection is required. If the request fails, the custom tool returns an error message for the agent to handle.

## Generated Files and Security

`report.md` is ignored by `.gitignore` because it is generated output and should not be committed by default. The `.env` file is also ignored and must never be committed because it contains API credentials. Commit `.env.example` with blank or placeholder values so other users know which environment variables are required.
