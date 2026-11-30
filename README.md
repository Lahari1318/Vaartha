## Live Demo



[Visit Vaartha](https://vaartha-ohpc.onrender.com/)


# Vaartha - AI-Based News Classification and Fact-Checking

Vaartha is a real-time news verification web application
that analyzes news headlines, articles and URLs using
AI-powered web search and evidence-based analysis.

## Features

- Real-time news verification
- News headline, article and URL input
- Real, Fake, Mixed and Unverified classification
- Evidence confidence score
- Detailed verification explanation
- Clickable reference sources
- Responsive user interface

## Technology Stack

- Python
- FastAPI
- OpenAI API
- Natural Language Processing
- BeautifulSoup
- HTML, CSS and JavaScript

## How It Works

1. The user enters a news headline, article or URL.
2. The backend processes the submitted content.
3. Live web search retrieves relevant evidence.
4. AI analyzes the evidence and classifies the news.
5. The application displays the verdict, evidence score,
   explanation and reference sources.

## Installation

Install the required dependencies:

    pip install -r requirements.txt

Configure OPENAI_API_KEY in a local .env file.

Run the application:

    python -m uvicorn main:app --reload

Open http://127.0.0.1:8000 in your browser.

## Limitations

The evidence score is a heuristic based on cited
websites, not a measured probability of factual accuracy.
Verification depends on the availability and quality
of online evidence.
## Application Screenshots

### Homepage
![Homepage](Homepage.png)

### Real News Verification
![Real News](Real.png)

### Real News Detailed Analysis
![Real Analysis](Real%20Analysis.png)

### Fake News Verification
![Fake News](Fake.png)

### Fake News Detailed Analysis
![Fake Analysis](Fake%20Analysis.png)
