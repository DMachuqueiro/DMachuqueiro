# David Machuqueiro

I study **Artificial Intelligence at ISCTE** in Lisbon and build automation tools at **PwC**. My MSc dissertation compares evaluation metrics for topic modelling.

I'm interested in machine learning, NLP and data analysis. At work, I use Python, Power Automate and Google Apps Script to collect and monitor data and automate repetitive tasks.

## Selected projects

### [Forecasting solar energy in Portugal](https://github.com/DMachuqueiro/solar-grid-forecasting)

I combined E-REDES grid readings with weather forecasts from six locations. Over 94 held-out days, gradient boosting cut mean absolute error from **187.84 to 82.11 MWh** compared with repeating the previous observation.

[View the forecast chart](https://github.com/DMachuqueiro/solar-grid-forecasting/blob/main/holdout.png) · [Run the comparison](https://github.com/DMachuqueiro/solar-grid-forecasting/blob/main/train.py)

### [What does 97% accuracy hide?](https://github.com/DMachuqueiro/pos-tagging-benchmark)

Our MSc team compared two part-of-speech taggers on 25,094 English Web Treebank tokens. DistilBERT improved overall accuracy by **4.62 percentage points**, yet found only 6 of 42 tokens with the rare X tag. The BiLSTM found 12.

| Model | Test accuracy | Macro F1 | Parameters |
| --- | ---: | ---: | ---: |
| BiLSTM with GloVe | 92.37% | 87.51% | 2.2M |
| Fine-tuned DistilBERT | 96.99% | 92.18% | 66.4M |

### [Open Science Datasets](https://github.com/DMachuqueiro/open-science-datasets)

Our team built a Flask application that brings Zenodo, OpenAIRE Graph and re3data into a searchable SQLite catalogue. Researchers can compare datasets, identify duplicates and prepare files for machine learning.

### [Can an LSTM add two numbers?](https://github.com/DMachuqueiro/neural-addition)

Our model predicted **97.44%** of answer tokens correctly when given the correct prefix. Generating answers independently, it got **587 of 638** validation sums entirely right. The repository includes a short script to check every answer without retraining.

## More work

[Image and Audio Noise Lab](https://github.com/DMachuqueiro/Noise_IMG_Audio) · A PyQt6 desktop application for exploring how noise affects images and audio.

[Connect with me on LinkedIn](https://www.linkedin.com/in/david-machuqueiro-4871b7254/)

