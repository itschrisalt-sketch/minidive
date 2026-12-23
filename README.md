# MiniDive

## Setup (Mac or Windows)
1. Install Python 3.10+ from python.org.
2. In this folder: `pip install -r requirements.txt` (Mac: `pip3`).
3. Pick a provider:
   - **gemini** (free tier, with limits): get a key at aistudio.google.com/apikey.
     Mac: `export GEMINI_API_KEY=yourkey`  Windows PowerShell: `$env:GEMINI_API_KEY="yourkey"`
   - **ollama** (free, runs on your computer): install from ollama.com, then `ollama pull qwen2.5vl:7b`. Needs a fairly strong computer.
   - **claude** / **openai**: paid API keys.
4. `python agent.py` (Mac: `python3 agent.py`)

Mac: allow your terminal under Privacy & Security > Screen Recording and Accessibility.

## Safety
- You approve every action. Read it first.
- Screenshots go to the provider (except ollama). Free tiers may use your data for training, so close private stuff.
- Emergency stop while it acts: slam the mouse into a screen corner. Or press Ctrl+C in the terminal.

## Put it on GitHub
Create a new repo, choose "uploading an existing file", drag these files in. Never upload your key.
