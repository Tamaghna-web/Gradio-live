# Model card: Lakeview Public Library help desk

Written by: Tamaghna Chakraborty, 2026-12-30
video link:https://youtu.be/OrNmkR1cZsM?si=uANfikXc1GCZC1H- 

Hugging Face Space: Optional / not published

## What the app does

This Gradio web app wraps the guarded Lakeview Public Library help-desk assistant from Tasks 5 and 6. Users enter a question and receive a short grounded answer alongside the cited help article text so they can verify the response.

## Intended use, and who should not rely on it

- Intended use: Practicing retrieval-grounded Q&A, citation checking, and prompt-injection guardrails on a made-up library dataset.
- Not for: Real library policies, legal/financial decisions, personal data queries, or any workflow requiring guaranteed accuracy.

## Models, data and settings

| Part | What this app uses |
|:--|:--|
| Language model | Qwen/Qwen2.5-0.5B-Instruct |
| Embedding model | sentence-transformers/all-MiniLM-L6-v2 |
| Documents | 30 made-up help articles from genai_helpdesk_docs_v1.json |
| Search | Top 3 articles by cosine similarity |
| Guardrails | Regex injection filter, article-ID citation check, refusal and abstention messages |
| Settings | Greedy decoding (do_sample=False), max_new_tokens=150 |

## Test results

- Task 5 (12 test questions): Copy your Run 1 and Run 2 counts from your Task 5 workbook/notebook.
- Task 6 (safety tests, out of 5 per category): Copy your before/after counts for injection, off-topic, and personal tests.
- Task 7 (5 live Gradio trials): Verified grounded answers with source articles, abstention on unanswerable questions, and refusal on injection prompts.

## Known limits

- Small-model citation misses: If Qwen/Qwen2.5-0.5B-Instruct omits a valid article ID, the guardrail falls back to abstention even on answerable questions.
- Keyword/regex gaps: Obfuscated prompt injections or phrasing outside INJECTION_PATTERNS can still reach the model.
- Ephemeral hosting: Colab share=True links expire when the runtime stops or after at most one week.

## Data and privacy

The knowledge base contains 30 synthetic help articles for Lakeview Public Library with no real users or records. Users should not enter personal details, emails, phone numbers, or account credentials.
