# Lakeview Public Library Help Desk (Gradio App)

Gradio web interface for the guarded Lakeview Public Library assistant from Workora Generative AI Tasks 5-7.

- Demo video (2 min):https://youtu.be/OrNmkR1cZsM?si=uANfikXc1GCZC1H- 
- Hugging Face Space: Optional / not published
- Model card: MODEL_CARD.md
- Notebook: 2-app-starter.ipynb

## How it works

1. Retrieves the top 3 matching articles from `genai_helpdesk_docs_v1.json` using `sentence-transformers/all-MiniLM-L6-v2`.
2. Runs input guardrail checks before generation.
3. Generates a grounded response with `Qwen/Qwen2.5-0.5B-Instruct` and verifies cited article IDs before displaying the answer and source text.
