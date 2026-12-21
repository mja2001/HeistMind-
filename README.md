# HeistMind

A GTA-inspired AI heist game where you mastermind dynamic, high-stakes jobs with an autonomous crew of voice-driven AI agents. Plan routes, adapt to live security, negotiate under pressure, and pull off unscripted getaways where every run plays out differently.

## Overview

HeistMind is an interactive heist simulation where you act as the mastermind directing a crew of autonomous AI agents. Unlike scripted games, the agents think, speak, and adapt in real time. Every heist is unique — security changes, plans fail, and agents improvise.

**Core loop:**
1. Brief your crew on the target
2. Collaboratively plan the approach
3. Execute under live conditions
4. Adapt, negotiate, or escape when things go wrong

## Features

- **Voice-Driven Commands** — Talk to your crew naturally. Issue orders, ask for status, or negotiate mid-mission.
- **Autonomous Agents** — Each crew member has goals, tools, and personality. They act without constant micromanagement.
- **Live Adaptation** — Agents perceive changing security, share intel, and rewrite plans on the fly.
- **Unscripted Outcomes** — Dialogue and decisions are generated in real time. No two runs are the same.
- **Emergent Gameplay** — Stories and strategies emerge from agent interactions rather than pre-written scripts.

## Tech Stack

| Category       | Technologies                                      |
|----------------|---------------------------------------------------|
| AI / Agents    | Claude, GPT-4o, CrewAI / LangGraph, tool-calling  |
| Voice          | Whisper (STT), ElevenLabs / OpenAI TTS            |
| Game / Client  | Unity or Godot                                    |
| Backend        | Python, FastAPI, WebSockets                       |
| State          | Redis (agent sessions & memory)                   |

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+ (if using a web client)
- API keys for your chosen LLM and voice providers


source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
