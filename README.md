# David Machuqueiro

**Machine learning · NLP · Data analysis** &nbsp; | &nbsp; Lisbon, Portugal &nbsp; | &nbsp; [LinkedIn](https://www.linkedin.com/in/david-machuqueiro-4871b7254/)

I build automation tools at **PwC** and study **Artificial Intelligence at ISCTE**. My MSc dissertation compares evaluation metrics for topic modelling. A question I keep coming back to in my projects is where a model fails even when its overall score looks good.

At PwC, I use Python, Power Automate and Google Apps Script to collect and monitor data and automate repetitive tasks.

## Selected projects

| Project | What I worked on | Tools |
| --- | --- | --- |
| [Solar forecasting](https://github.com/DMachuqueiro/solar-grid-forecasting) | Comparing four regressors against a previous-reading baseline | Python, pandas, scikit-learn, SQL |
| [Part-of-speech tagging](https://github.com/DMachuqueiro/pos-tagging-benchmark) | Comparing a BiLSTM with a fine-tuned Transformer on 25,094 tokens | PyTorch, DistilBERT, GloVe |
| [Open Science Datasets](https://github.com/DMachuqueiro/open-science-datasets) | Helping researchers find, compare and prepare datasets | Flask, SQLite, REST APIs |
| [Neural addition](https://github.com/DMachuqueiro/neural-addition) | Testing whether an LSTM can generate a complete answer one digit at a time | PyTorch, NumPy |

## How well can we forecast solar energy in Portugal?

I combined E-REDES grid readings with weather forecasts from six locations. Over 94 evaluation days, gradient boosting reduced mean absolute error by **56.3%**, from 187.84 to 82.11 MWh. In March, however, it overestimated daily injection by **87.86 MWh** on average.

[![Observed solar energy and gradient boosting predictions, January to April 2026. Gaps indicate missing dates.](https://raw.githubusercontent.com/DMachuqueiro/solar-grid-forecasting/main/holdout.png)](https://github.com/DMachuqueiro/solar-grid-forecasting)

[Explore the model comparison](https://github.com/DMachuqueiro/solar-grid-forecasting/blob/main/train.py) · [Inspect the SQL error analysis](https://github.com/DMachuqueiro/solar-grid-forecasting/blob/main/errors.sql)

## What does 97% accuracy hide?

Our MSc team compared two part-of-speech taggers on the English Web Treebank. DistilBERT gained **4.62 percentage points** in accuracy. Yet it found just **6 of 42** tokens with the rare X tag, half as many as the smaller model.

| Test result | Accuracy | Macro F1 | Parameters |
| --- | ---: | ---: | ---: |
| [BiLSTM with GloVe](https://github.com/DMachuqueiro/pos-tagging-benchmark/blob/main/bilstm.txt) | 92.37% | 87.51% | 2.2M |
| [Fine-tuned DistilBERT](https://github.com/DMachuqueiro/pos-tagging-benchmark/blob/main/distilbert.txt) | 96.99% | 92.18% | 66.4M |

## Data quality and software engineering

Our [Open Science Datasets](https://github.com/DMachuqueiro/open-science-datasets) team integrated Zenodo, OpenAIRE and re3data. Researchers can check missing values and duplicate rows before exporting data. The [Python test suite](https://github.com/DMachuqueiro/open-science-datasets/tree/main/tests) covers search, profiling and comparison across 181 tests.

In [Vehicle Reviews](https://github.com/DMachuqueiro/vehicle-reviews), our team built a React catalogue and an Express REST API. MongoDB aggregation pipelines calculate ratings and price statistics by brand. A unique index prevents duplicate reviews, and transactions keep deletions consistent across collections. [Run the local demo](https://github.com/DMachuqueiro/vehicle-reviews#run-locally) or [inspect the integration test](https://github.com/DMachuqueiro/vehicle-reviews/blob/main/backend/test.mjs).

Another project is [Image and Audio Noise Lab](https://github.com/DMachuqueiro/Noise_IMG_Audio), a PyQt6 desktop application for exploring how noise affects images and audio.
