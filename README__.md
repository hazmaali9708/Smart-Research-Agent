# Smart Research Agent

A study and academic research assistant built with LangGraph.

## Features
- Web search (Tavily) and Wikipedia
- Safe calculator, date/time, study planner
- Save, list, search and delete notes (SQLite)
- Human approval before saving or deleting
- Checkpoints saved per Thread ID
- Retries a failed tool once

## Workflow
plan → execute → summarize → approval (only for save/delete) → apply

## Setup
1. Get a free API key from [Groq](https://console.groq.com) and [Tavily](https://tavily.com).
2. Get the code:
   ```bash
   git clone https://github.com/hazmaali9708/smart-research-agent.git
   ```
3. Upload `Smart_Research_Agent_v2.ipynb` to Google Colab (or open it in Jupyter).

## Usage
1. Run all cells.
2. Enter both API keys. In Colab, allow Google Drive access.
3. Enter a Thread ID (or press Enter for `student_001`).
4. Type your question. Answer `yes` or `no` when approval is asked.
5. Type `exit` to stop.

Never write your API keys inside the notebook.

## Example prompts
- `Explain machine learning`
- `Search latest AI news and save it as a note`
- `Calculate 25 * 4 + 10`
- `Make a 4 hour study plan for Data Mining`
- `What is today's date?`
- `List notes`
- `Search notes for learning`
- `Delete note 1`

## Tech stack
Python, LangGraph, Groq (`openai/gpt-oss-120b`), Tavily, Wikipedia API, SQLite

## Limitation
Tools are chosen by keywords, not by the LLM.
