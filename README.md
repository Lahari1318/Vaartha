# Vaartha Live
Python + FastAPI + live web search + optional TF-IDF / Logistic Regression.

## VS Code (Windows PowerShell)
Install Python 3.11, extract ZIP and open the Vaartha_live folder.
```
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```
Create an API key at https://platform.openai.com/api-keys and enter it in .env. API billing is separate from ChatGPT subscriptions; web search and model calls may cost money. Never commit the key.
```
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```
Open http://127.0.0.1:8000. Check /health for configuration. Paste a headline or article. Public HTTPS links are supported where extraction succeeds; paste text for paywalls, redirects or JS-only pages.

## Optional ML confidence
Download ISOT from https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset and put True.csv and Fake.csv in data/. Run `.\.venv\Scripts\python.exe train.py`, then restart. The training script prints held-out metrics. This is historical dataset performance, not accuracy on today's news. No model or dataset is bundled. Live verification does not need training.

## Deployment
Push project to GitHub (exclude .env). Create Render web service using render.yaml or the build/start commands therein. Set OPENAI_API_KEY in environment settings. Before exposing publicly, add authentication, rate limits, spending limits and network-level outbound restrictions or disable URL extraction (DNS checks alone cannot fully prevent SSRF). Public deployment has not been tested. Do not expose a paid API proxy without access controls.

## Interview explanation
FastAPI receives input, extracts article text, and calls a web-search-enabled language model to compare claims against current sources. It returns an evidence-based verdict and source links. A separate optional TF-IDF / Logistic Regression pipeline gives statistical class confidence. The two outputs are not combined into a fabricated truth score. No evidence means unverified. Search results and model reasoning can still be incorrect; inspect citations.

## Tests
Run `python -m unittest test_live`. Tests mock provider responses, not actual search. No measured real-world accuracy yet. Evaluate a dated, independently labeled test set before claiming accuracy.
