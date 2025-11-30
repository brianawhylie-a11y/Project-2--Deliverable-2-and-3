# Deliverable 1 — Draft of the App (TinyTroupe Persona Simulator)

**Date:** 2025-11-13

This document describes the **initial draft** of the Persona Conversation Simulator app.

## 1. Goal of Deliverable 1

- Explore agentic AI using the TinyTroupe package.
- Build a basic version of the app that can:
  - Load predefined personas.
  - Accept a feature description.
  - Produce simulated feedback conversations.
- Capture initial observations about conversation quality.

## 2. Installation (Draft Phase)

1. Create a Python environment (e.g. with conda).
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. (Optional) Install TinyTroupe from GitHub and set `OPENAI_API_KEY` if you want real agentic AI behavior.

## 3. Running the Draft App

- Streamlit version:

```bash
streamlit run app_streamlit.py
```

- Gradio version:

```bash
python app_gradio.py
```

## 4. Early Persona Simulation Results (Summary)

- PM personas focus on metrics and rollout experiments.
- Security personas care about compliance, access control, and audit logs.
- Accessibility personas emphasize keyboard navigation and contrast.
- Creator personas value speed, aesthetics, and low-friction flows.

Conversations feel reasonably realistic in TinyTroupe mode; the heuristic fallback is simpler but works offline.

## 5. Conversation History (Draft)

After each run, the app writes a Markdown file into the `runs/` folder.  
These files show the conversation per persona and feature and act as the raw material for deeper analysis used in Deliverable 2.
