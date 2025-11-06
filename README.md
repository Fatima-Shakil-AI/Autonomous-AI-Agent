# Autonomous AI Agent for Workflow Automation

This project demonstrates an AI agent capable of **autonomously performing multi-step tasks**. It integrates large language models (LLMs) with Python workflows to search for research papers, summarize content, and generate structured reports.

## Features
- Fully autonomous task execution
- Searches research papers online
- Summarizes content using OpenAI GPT models
- Saves structured summaries as CSV reports
- Easily extendable for multi-step reasoning workflows

## Technologies
- Python
- OpenAI GPT (ChatCompletion API)
- LangChain (optional for advanced multi-step workflows)
- BeautifulSoup / Requests for web scraping
- Pandas for data handling

## How to Run
1. Open the notebook `Autonomous_Agent_Workflow.ipynb` in Google Colab
2. Set your OpenAI API key
3. Run all cells
4. Enter your research query
5. Summaries will be saved in `outputs/paper_summaries.csv`

```python
query = "Autonomous AI workflow automation"
results_df = autonomous_agent_task(query)
