## Live Demo

[Visit Vaartha](https://vaartha-ohpc.onrender.com/)

# Vaartha - AI-Based News Classification and Fact-Checking

Vaartha is a real-time news verification web application
that analyzes news headlines, articles and URLs using
AI-powered live web search and evidence-based analysis.

The application uses Groq API to analyze online evidence
and generate detailed news verification results.

## Features

- Real-time news verification using live web search
- News headline, article and URL input
- Real, Fake, Mixed and Unverified classification
- Evidence-based confidence score
- Detailed verification explanation
- Clickable reference sources
- Contextual understanding of informal news queries
- Caching to reduce repeated API requests
- Automatic retry handling for temporary API rate limits
- Responsive user interface

## Technology Stack

- Python
- FastAPI
- Groq API
- GPT-OSS-20B
- Natural Language Processing (NLP)
- BeautifulSoup
- HTML, CSS and JavaScript
- Render (Cloud Deployment)

## How It Works

1. The user enters a news headline, article or URL.
2. The backend processes the submitted content.
3. For URL inputs, BeautifulSoup extracts article content.
4. Groq-powered live web search retrieves relevant evidence.
5. AI analyzes the evidence and classifies the news.
6. The backend matches citations with retrieved sources.
7. The application displays the verdict, evidence score,
   explanation and reference sources.

## Classification Categories

- Real: Available evidence supports the news claim.
- Fake: Available evidence contradicts the news claim.
- Mixed: Important parts of the claim are supported,
  while other parts are contradicted.
- Unverified: Sufficient reliable evidence is unavailable
  or the claim cannot be confirmed.

## Installation

Clone the repository:

    git clone https://github.com/Lahari1318/Vaartha.git

Navigate to the project directory:

    cd Vaartha

Install the required dependencies:

    python -m pip install -r requirements.txt

Create a .env file in the project root directory
and configure the following environment variables:

    GROQ_API_KEY=your_groq_api_key
    GROQ_MODEL=openai/gpt-oss-20b

Run the application:

    python -m uvicorn main:app --reload

Open http://127.0.0.1:8000 in your browser.

## Deployment

The application is deployed on Render using FastAPI
and Uvicorn.

API credentials are securely configured through
environment variables and are not included in the
GitHub repository.

## Limitations

- The evidence score is a heuristic based on cited
  websites, not a measured probability of factual accuracy.
- Verification depends on the availability, relevance
  and quality of online evidence.
- AI-generated results may require independent verification.
- API usage is subject to Groq rate limits.
- The free Render service may experience cold-start delays.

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
