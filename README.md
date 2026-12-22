# Emotion Detection in Nigerian WhatsApp Messages

## The problem
Nigerian emotion and sentiment resources rely mainly on Twitter data.
I tested how well models detect emotion in English-Igbo WhatsApp messages.

## The data
- 57,431 raw message rows from 7 consenting participants
- 5,000 messages labelled by me
- 6 classes: joy, neutral, anger, sadness, surprise, fear/disgust
- Raw data is not shared, to protect participants' privacy

## What I did
Cleaned and anonymised the data, labelled it, fine-tuned four models (two afro-centric models and two multilingual models)
and compared two (one of each) with a word-list (lexicon) baseline.

## Tools
Python, pandas, spaCy, PyTorch, Hugging Face Transformers, Google Colab, Vs Code

## Results (test set)
| Model | Accuracy | Macro F1 |
|---|---|---|
| mBERT | 0.45 | 0.40 |
| AfroXLMR | 0.44 | 0.37 |
| Lexicon baseline | 0.31 | 0.24 |

## What I learned
- The general model beat the Afro-centred model in this test.
- mBERT did worse on messages with heavier code-switching.
- The rarest class, fear/disgust, was very hard to detect.

## Limitations
One annotator, one language pair, a small dataset from my own networks.
The models are not accurate enough for unsupervised use.
