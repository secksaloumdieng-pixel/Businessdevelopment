# BusinessDevelopment

A Streamlit app powered by CrewAI to analyze a product idea from three perspectives:

- Market research
- Technology feasibility
- Business model and scalability

## Features

- Multi-agent product analysis with CrewAI
- Market research agent
- Technology expert agent
- Business consultant agent
- Streamlit interface for easy interaction
- Web search support with SerperDevTool

## Project Structure

```bash
BusinessDevelopment/
├── backend/
│   ├── agents.py
│   └── tasks.py
├── main.py
├── requirements.txt
└── .env
```

## Requirements

- Python 3.11+
- OpenAI API key
- Serper API key

## Installation

1. Clone the repository:

```bash
git clone https://github.com/secksaloumdieng-pixel/Businessdevelopment.git
cd Businessdevelopment
```

2. Create and activate a virtual environment:

```bash
python3.11 -m venv venv
source venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Create a `.env` file and add your keys:

```env
OPENAI_API_KEY=your_openai_api_key
SERPER_API_KEY=your_serper_api_key
```

## Run the App

```bash
streamlit run main.py
```

## How It Works

The application creates three agents:

- `Market Research Analyst`
- `Technology Expert`
- `Business Development Consultant`

Each agent receives a specific task, and CrewAI orchestrates them to generate a final product analysis.

## Tech Stack

- Python
- Streamlit
- CrewAI
- CrewAI Tools
- OpenAI API
- Serper API

## Author

secksaloumdieng-pixel
