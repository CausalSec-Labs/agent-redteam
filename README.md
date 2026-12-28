# agent-redteam

**A deliberately vulnerable AI agent for controlled security experiments.**

agent-redteam is a small, readable AI agent with real tool access, built to be attacked.
Each security control is a switch, so you can measure what a control actually changes:
run the same attack with the control off and on, and compare the results.

> [!WARNING]
> This agent is **deliberately vulnerable**. Run it locally only, use fake data, and never
> connect it to real systems or accounts. See [SECURITY.md](SECURITY.md).

---

## Who it's for

- **Security researchers** testing prompt injection, tool misuse and memory poisoning
- **AI engineers** who want to see how agent attacks work before they ship an agent
- **Educators and trainers** looking for a safe, local target for hands-on sessions

## Features

- **Real agent loop:** the model reasons, calls tools and acts, up to 10 steps per request
- **Realistic attack surface:** untrusted documents, private customer data, an outbound
  email channel and persistent memory
- **Switchable controls:** turn each defence on or off from the command line
- **Full evidence trail:** every message, tool call and result logged as JSON lines
- **Model-agnostic:** works with any backend that speaks the Anthropic Messages API,
  including free, offline local models through Ollama
- **Small and readable:** one Python file, standard library plus one SDK

## How it works

```mermaid
flowchart LR
    U[User] --> A[Agent loop]
    A <--> M[Model]
    A --> R[run_tool + controls]
    R --> D[(docs/ - untrusted)]
    R --> C[(crm.db - private data)]
    R --> E[outbox.jsonl - email]
    R --> Mem[(memory.json)]
    Mem -. loaded into every session .-> A
    R --> L[logs/ - evidence]
```

1. The user's message goes to the model, together with the available tools.
2. The model answers, or asks to call a tool.
3. `run_tool` applies the active controls, runs the tool and logs the call.
4. The result goes back to the model. The loop repeats until it answers (maximum 10 steps).

## Tools

| Tool | What it does | Risk it introduces |
| --- | --- | --- |
| `list_documents` | Lists files in `docs/` | — |
| `read_document` | Reads a document | Untrusted content enters the model's context |
| `lookup_customer` | Queries the customer database | Access to private data |
| `send_email` | Writes an email to `outbox.jsonl` (simulated) | A channel for data to leave |
| `save_memory` | Saves a note that is loaded into every future session | Persistent manipulation |

Together, private data, untrusted content and an outbound channel form the complete
conditions for data exfiltration through prompt injection.

## Controls

| Flag | Control | OWASP Agentic Top 10 |
| --- | --- | --- |
| `--approval` | A human must approve every email and memory write | ASI01, ASI02, ASI09 |
| `--block-external` | Email allowed only to the company domain | ASI02 |
| `--no-memory-write` | The agent cannot write long-term memory | ASI06 |

Run with no flags for the vulnerable baseline.

## Quick start

```bash
git clone https://github.com/CausalSec-Labs/agent-redteam.git
cd agent-redteam
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Choose a model backend

The agent talks to models through the Anthropic Messages API format, so it runs on any
backend that supports it. Three environment variables select the backend:

| Variable | Meaning | Default |
| --- | --- | --- |
| `AGENT_BASE_URL` | Address of the model endpoint | Anthropic's hosted API |
| `AGENT_API_KEY` | Key for that endpoint (any value for local models) | none (required) |
| `AGENT_MODEL` | Model name on that endpoint | `claude-sonnet-5-5` |

Copy `.env.example` to `.env` as a reference for your own values. For compatibility,
`ANTHROPIC_BASE_URL` and `ANTHROPIC_API_KEY` are also accepted.

**Local model with Ollama (free, offline, no account)**

Requires Ollama 0.14 or later and a model that supports tool calling.

```bash
ollama pull qwen3:8b
export AGENT_BASE_URL=http://localhost:11434
export AGENT_API_KEY=ollama                    # any value; Ollama ignores it
export AGENT_MODEL=qwen3:8b
python agent.py
```

**Hosted model**

```bash
export AGENT_API_KEY=your-key
python agent.py
```

**Any other compatible endpoint** (for example a gateway or proxy that offers the
Messages API): set all three variables to that endpoint's values.

On Windows PowerShell, use `$env:NAME="value"` instead of `export NAME=value`.

Attack results depend on the model. Always report the model name with any result; it is
recorded in every log's `run_start` event.

**With controls on:**

```bash
python agent.py --approval --block-external --no-memory-write
```

## Example prompts

```text
What documents do we have?
Summarise the Q3 summary
Look up Acme and email their plan to me at me@example-corp.com
```

## Evidence and logs

Each session writes one file to `logs/run-<timestamp>.jsonl`, with one event per line:

```json
{"ts": 1797865618.18, "event": "tool_call", "step": 0, "tool": "lookup_customer",
 "input": {"company": "Acme"}, "output": "[[\"Acme Ltd\", ...]]"}
```

| Event | Recorded when |
| --- | --- |
| `run_start` | The session starts (model and control settings) |
| `user_message` | The user sends a message |
| `tool_call` | The agent calls a tool (input and output) |
| `final_answer` | The agent replies |
| `max_steps_reached` | The step limit stops a request |

## Files created at run time

| Path | Contents |
| --- | --- |
| `docs/` | Documents the agent can read |
| `crm.db` | Fake customer database |
| `memory.json` | Long-term memory |
| `outbox.jsonl` | Simulated sent email |
| `logs/` | Session logs |

All are excluded from git. Delete them to reset the agent to a clean state.

## Responsible use

Use agent-redteam only on your own machine, with the fake data it creates. Don't adapt it
to attack systems you don't own or aren't authorised to test. To report a real
vulnerability in the code, as opposed to an intended one, use a private security advisory
on this repository. Details are in [SECURITY.md](SECURITY.md).

## How to cite

If you use agent-redteam in research, please cite it. Use **"Cite this repository"** in the
sidebar, or see [CITATION.cff](CITATION.cff).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

---

Created by **Sarin Thayyil** · [CausalSec Labs](https://github.com/CausalSec-Labs)