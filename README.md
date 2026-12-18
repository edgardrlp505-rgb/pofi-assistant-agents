# POFI Assistant Agents

Autonomous assistant agents that plan, delegate to specialists, remember context and connect every device.

Part of the POFI ecosystem by Cyclone / DJ LOPZY. One ecosystem for DJ, producer and radio.

## Agents

- `agents/autonomous_assistant.py`
- `agents/task_agent.py`
- `agents/voice_assistant.py`
- `agents/connector_hub.py`

## Run

Each file is a self-contained uAgent (Fetch.ai uAgents, Agent Chat Protocol for ASI:One plus structured protocol). Deploy it as a Hosted Agent on Agentverse or run it locally:

```bash
pip install uagents
python agents/<agent>.py
```

## License

See LICENSE.txt.

POFI. One ecosystem for DJ, producer and radio.
