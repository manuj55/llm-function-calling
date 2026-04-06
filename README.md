## Features

- Function calling with Ollama
- Web search integration via SearchAPI
- Smart decision-making on when to use web search
- Automatic summarization of search results

## How It Works (The Flow)

1. **User Query**: The user asks a question via the terminal.
2. **LLM Evaluation**: The system sends the question to the local Ollama model (`llama3.2`) along with the definition of a `web_search` tool.
3. **Decision Making**: The LLM evaluates if it can answer the question with its internal knowledge or if it needs to search the web for current information.
4. **Tool Execution (Optional)**: If the LLM decides a search is necessary, the application executes the `web_search` function. This uses the SearchAPI to query the web (configured for news) and extracts relevant snippets and answer boxes from the results.
5. **Final Synthesis**: The extracted search results are sent back to the LLM as additional context. The LLM then synthesizes this new information to provide a final, accurate answer to the user.

## Setup

1. Install dependencies:

```bash
pip install ollama python-dotenv requests
```

2. Create `.env` file in project root:

```
SEARCH_API_KEY=your_api_key_here
```

3. Ensure Ollama is running locally

## Project Structure

```
.
├── .env
├── search_tool.py  # Search functionality and utilities
└── main.py        # Main application logic
```

## Usage

Run the assistant:

```bash
python main.py
```

Example interaction:

```
What would you like to know? What's the latest research on quantum computing?
Processing your question...
Searching the web...
Answer: [Ollama's response with current information]
```

## Requirements

- Python 3.12+
- Ollama installed and running
- SearchAPI key (get from searchapi.io)
