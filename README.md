# Google ADK Agents

Four independent examples built with Google's [Agent Development Kit (ADK)](https://google.github.io/adk-docs/). Each folder contains an agent that can be run on its own; the agents are not connected in a single multi-agent workflow.

## Agent overview

| Agent | What it does | Tools and integrations | Extra setup |
| --- | --- | --- | --- |
| `cafe_agent` | Takes cafe orders, remembers a customer's name and dietary preference, calculates the order total, and shares the daily special. | Three Python function tools and ADK session state. | Google AI API key |
| `mcp_agent` | Connects an ADK agent to local sample files and GitHub tools through MCP. | Filesystem MCP server over stdio; GitHub MCP server over HTTP. | Google AI API key, GitHub token, Node.js/npm |
| `tavily_search_agent` | Answers questions and uses Tavily to search the web for current information or fact checks. | Tavily Search wrapped for ADK with `LangchainTool`. | Google AI API key and Tavily API key |
| `world_clock_agent` | Gives the current date and time for a place by using its IANA time zone. | `get_current_time` Python function tool and Python `zoneinfo`. | Google AI API key |

## Agent workflows

The diagram shows each agent's separate request path. ADK sends the user's request to the selected agent; that agent calls its own tool or service when needed and returns a response. There is no automatic hand-off between these agents.

![Independent agent workflows](agent-workflows.svg)

### Cafe agent

1. The model receives the message together with the menu and current state.
2. When a customer shares their name or diet, the model can call `save_preference`.
3. When a customer orders food, it can call `add_to_order`, which validates the menu item, updates the session order, and calculates the total in rupees.
4. If the daily special is not in app state, it can call `get_todays_special` to initialize and return it.
5. The agent uses `user:` state for a customer's name and diet, ordinary session state for the current order, and `app:` state for the shared special.

The menu is defined once in `cafe_agent/agent.py`; its text for the model is generated from that data.

![Detailed cafe agent workflow](cafe-agent-workflow.svg)

### MCP agent

1. The agent receives a request and can select an appropriate MCP tool.
2. The local filesystem MCP server runs through `npx` and is limited to the `mcp_agent/files/` directory.
3. GitHub MCP connects to `https://api.githubcopilot.com/mcp/` and authenticates with `GITHUB_TOKEN`.
4. The selected tool result is returned to the agent, which responds to the user.

The local filesystem boundary does not grant filesystem access outside `mcp_agent/files/`. GitHub operations depend on the token's permissions and the tools exposed by the remote MCP service.

![Detailed MCP agent workflow](mcp-agent-workflow.svg)

### Tavily search agent

1. The model receives the user request and decides whether live search is useful.
2. If so, it calls the Tavily search tool (configured for up to five general results).
3. The tool result is passed back to the model to form the response.

![Detailed Tavily search workflow](tavily-agent-workflow.svg)

### World clock agent

1. The model identifies the requested location and maps it to an IANA time-zone name (for example, Mumbai to `Asia/Kolkata`).
2. It calls `get_current_time` with that time zone.
3. The function returns the local date, time, and weekday, or an explicit error if the time-zone name is invalid.
4. The agent explains the result to the user.

![Detailed world clock workflow](world-clock-agent-workflow.svg)

## Requirements

- Python 3.11 or newer
- Node.js 18 or newer (required by the local filesystem MCP server used by `mcp_agent`)
- A Google AI Studio API key
- A Tavily API key for `tavily_search_agent`
- A GitHub token for `mcp_agent`

Install the Python packages from the project root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install google-adk langchain-tavily
```

On macOS or Linux, activate the environment with:

```bash
source .venv/bin/activate
```

## Configure API keys

Create a `.env` file in the repository root. Keep real credentials private; `.env` is ignored by Git.

```dotenv
GOOGLE_GENAI_USE_ENTERPRISE=FALSE
GOOGLE_API_KEY=your-google-ai-studio-key
TAVILY_API_KEY=your-tavily-api-key
GITHUB_TOKEN=your-github-token
```

Only the keys needed by the selected agent are required. Get a Google AI key from [Google AI Studio](https://aistudio.google.com/apikey) and a Tavily key from [Tavily](https://tavily.com). Give the GitHub token only the permissions needed for the repositories and actions you intend the MCP agent to use. Never paste real keys into source files or commit them.

## Run an agent

Run commands from the repository root with the virtual environment activated:

```powershell
adk run cafe_agent
adk run mcp_agent
adk run tavily_search_agent
adk run world_clock_agent
```

To browse the available agents in the ADK web interface:

```powershell
adk web
```

Open the local URL printed by ADK and select an agent. On Windows, ADK may disable automatic reload; this does not prevent the web interface from running.

## Example prompts

- **Cafe:** “I’m Asha and I’m vegetarian. What’s today’s special?” or “Add a masala dosa to my order.”
- **MCP:** “List the files available in the local sample folder.” Use GitHub requests only for repositories and actions authorized by your token.
- **Tavily:** “Search for recent announcements about [topic].”
- **World clock:** “What time and day is it in London?”

## Troubleshooting

- **Missing API key:** confirm the root `.env` file exists and has the key required by that agent.
- **Tavily errors:** check that `TAVILY_API_KEY` is valid and that the Tavily dependency is installed.
- **MCP filesystem server fails to start:** check that Node.js and `npx` are available in the terminal's `PATH`.
- **GitHub MCP authorization fails:** verify `GITHUB_TOKEN` and ensure it has access to the requested repository and operation.
- **Model returns 503 / high demand:** this is a temporary upstream availability issue; wait briefly and retry.
