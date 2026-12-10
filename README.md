# SUMMARLY-LEGAL

A web interface that summarizes long Terms and Conditions documents using a TF-IDF extractive baseline and three fine-tuned Transformer models (BART, T5, LED).

Model training and evaluation: [summarly-model-project](https://github.com/Shbrn89/summarly-model-project)

## Features

- Paste a document, choose a summarization method, and get a summary with original and summary word counts.
- Download the generated summary as a text file.
- Four methods to compare side by side:

| Method | Type | Role |
|---|---|---|
| TF-IDF | Extractive | Baseline |
| BART-large-CNN | Abstractive | Main model |
| T5-base | Abstractive | Comparison |
| LED-base | Abstractive | Long-document comparison |

## How it works

The browser app (HTML, CSS, JavaScript) sends the text to hosted inference services:

- **TF-IDF:** a Gradio Space called through `@gradio/client`.
- **BART, T5, LED:** a FastAPI backend on Hugging Face Spaces (`POST /api/summarize`).

The backend is hosted separately and is not part of this repository. Endpoints are set in `CONFIG` at the top of `script.js`. The first request can take 1 to 2 minutes while the hosted server wakes up.

## Model results

Evaluated with ROUGE F1 (%) on a 4,000-article subset of the CNN/DailyMail test set. Models were trained for 3 epochs on the full training split (287,113 articles).

| Model | ROUGE-1 | ROUGE-2 | ROUGE-L |
|---|---|---|---|
| TF-IDF baseline | 30.89 | 11.07 | 18.89 |
| BART-large-CNN | 42.33 | 20.14 | 29.09 |
| T5-base | **43.10** | **20.71** | **30.59** |
| LED-base | 39.84 | 18.11 | 27.54 |

T5-base scored highest, 12.2 ROUGE-1 points above the TF-IDF baseline. BART starts from `facebook/bart-large-cnn`, which was already fine-tuned on CNN/DailyMail, so its starting point differs from T5 and LED. Full details are in the [model repository](https://github.com/Shbrn89/summarly-model-project).

## Limitations

- The models were trained on news articles (CNN/DailyMail), not on legal text. Summaries of Terms and Conditions have not been evaluated against human-written references and should not be treated as legal advice.
- The models are English-only.
- The PDF/TXT upload option is in the interface but currently disabled; only pasted text is supported.
- The detected-language label is fixed to English.
- The hosted backend may sleep when idle, which causes a slow first request.
- LED was trained on 1,024-token inputs, so its long-input capacity is not fully used.

## Run locally

```bash
git clone https://github.com/Shbrn89/Summary-Web
cd Summary-Web
python -m http.server 8000
```

Then open `http://localhost:8000`. The hosted backend must be reachable for summaries to work.

## Tech stack

HTML, CSS, JavaScript, Hugging Face Transformers, FastAPI, Gradio, scikit-learn
