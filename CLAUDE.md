# CLAUDE.md - TAK AI Agent Framework

## Project Overview

TAK AI Agent is a Python framework for deploying AI-powered virtual team members on TAK (Team Awareness Kit) tactical networks. Agents connect via TLS with client certificates, appear as team members with callsigns, respond to chat via LLM-powered intent analysis, and can place markers, create routes, and track positions on the shared tactical map.

**Author**: Christian Johnson (cjohnson@metisos.com) at Metisos
**License**: MIT
**Python**: 3.11+
**Package name**: `tak-ai-agent`

## Architecture

```
tak_agent/
├── __init__.py          # Package exports, create_agent() / configure_agent() factories
├── __main__.py          # Entry: delegates to run.py::cli()
├── cli.py               # Interactive CLI wizard ("OVERWATCH CLI") for agent management
├── run.py               # Async entry point, logging setup, signal handling
├── core/
│   ├── config.py        # AgentConfig: YAML loader with dot-notation access
│   ├── agent.py         # TakAgent: main agent class, message handling, LLM orchestration
│   ├── cot_builder.py   # CotBuilder: Cursor-on-Target XML message construction
│   └── tak_client.py    # TakClient: async SSL/TLS client for TAK server
├── llm/
│   ├── base_provider.py # BaseLLMProvider: abstract interface (generate method)
│   ├── claude_provider.py # ClaudeProvider: Anthropic Claude API
│   └── groq_provider.py   # GroqProvider: Groq API (Llama models)
├── utils/
│   └── geo.py           # Haversine distance, bearing, coordinate formatting
└── plugins/             # Plugin system (future expansion, currently empty)
```

## Key Data Flow

1. `run.py` loads YAML config → creates LLM provider → creates `TakAgent`
2. `TakAgent.start()` connects to TAK via `TakClient` (SSL/TLS), sends position, starts position loop
3. `TakClient._receive_loop()` reads newline-delimited CoT XML from TAK server
4. Unit positions (type `a-*`) → `_track_unit()` → stored in `_tracked_units` dict
5. Chat messages (type `b-t-f`) → `_handle_chat()` → LLM generates response with context (tracked units, agent position)
6. LLM response parsed for action markers (`[MARKER: ...]`, `[ROUTE: ...]`, `[DELETE_ALL]`) → `CotBuilder` builds XML → `TakClient` sends to TAK

## Entry Points

- **Run agent**: `python -m tak_agent --config agents/myagent.yaml`
- **CLI wizard**: `python -m tak_agent.cli` (create/edit/delete agents, configure API keys, docker controls)
- **Console scripts**: `tak-agent` (run), `tak-agent-cli` (wizard)
- **Docker**: `docker compose up -d`

## Configuration

Agent configs are YAML files in `agents/`. Key sections:
- `agent`: callsign, uid, team (color), role, position (lat/lon), stale_minutes, position_report_interval
- `tak_server`: host, port (8089), cert_file, key_file, ca_file
- `llm`: provider (claude|groq), model, temperature (0.3), max_tokens (1024)
- `personality`: template name (geoint|tactical|recon|logistics|default) + custom_instructions

API keys come from environment variables: `ANTHROPIC_API_KEY`, `GROQ_API_KEY`.

## Personality Templates

Located in `templates/system_prompts/`: default, geoint, tactical, recon, logistics. Each defines the agent's role, communication style, and capabilities. All use `[NO_RESPONSE]` for messages the agent should ignore.

## TAK Protocol (CoT)

Messages are Cursor-on-Target XML, newline-delimited over TLS. Key CoT types:
- `a-f-G-*`: friendly ground units
- `a-h-G`: hostile, `a-n-G`: neutral, `a-u-G`: unknown
- `b-t-f`: GeoChat messages
- `b-m-p-w`: waypoints, `b-m-r`: routes
- `t-x-d-d`: delete

## LLM Action Markers

The LLM embeds action markers in its text responses which `TakAgent._process_ai_actions()` parses via regex:
- `[MARKER: name, lat, lon, type, remarks]` — type: friendly/hostile/neutral/unknown
- `[ROUTE: route_name | wp1_name,lat,lon | wp2_name,lat,lon | ...]`
- `[DELETE_ALL]`

## Dependencies

Core: `pytak`, `aiohttp`, `anthropic`, `groq`, `pyyaml`, `python-dotenv`, `geopy`, `cryptography`, `xmltodict`
Dev: `pytest`, `pytest-asyncio`, `black`, `ruff`

## Build & Test

- Build: `pip install -e .` or `pip install tak-ai-agent`
- Lint: `black --line-length 100`, `ruff --line-length 100`
- Test: `pytest` (asyncio_mode=auto, testpaths=tests/)
- Docker: `docker compose up -d`

## Key Design Patterns

- **Async-first**: all I/O uses asyncio (connection, receive loop, LLM calls, position reports)
- **Factory**: `create_agent()` / `configure_agent()` in `__init__.py`
- **Callback**: TakClient invokes `TakAgent._on_message()` for each received CoT message
- **Builder**: CotBuilder constructs complex XML structures
- **Provider**: BaseLLMProvider with Claude and Groq implementations
