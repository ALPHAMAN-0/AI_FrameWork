# AI Framework

Short, simple study notes for Artificial Intelligence topics, with working Python examples.
Each subject has its own folder, split into chapters, with one small file per topic.

## Subjects

| Subject | Folder | What it covers |
|---|---|---|
| **Natural Language Processing (NLP)** | [NLP / Geeks For Geeks](NLP/1.Geeks%20For%20Geeks/README.md) | 12 chapters based on the GeeksforGeeks NLP Tutorial, with code checked against current NLTK, spaCy, scikit-learn, gensim, Keras 3 and Hugging Face transformers |

## NLP chapters

| No. | Chapter |
|---|---|
| 1 | [Introduction to NLP](NLP/1.Geeks%20For%20Geeks/01-Introduction-to-NLP/README.md) |
| 2 | [NLP Libraries in Python](NLP/1.Geeks%20For%20Geeks/02-NLP-Libraries-in-Python/README.md) |
| 3 | [Text Preprocessing](NLP/1.Geeks%20For%20Geeks/03-Text-Preprocessing/README.md) |
| 4 | [Text Representation](NLP/1.Geeks%20For%20Geeks/04-Text-Representation/README.md) |
| 5 | [Word and Document Embeddings](NLP/1.Geeks%20For%20Geeks/05-Word-and-Document-Embeddings/README.md) |
| 6 | [Machine Learning for NLP](NLP/1.Geeks%20For%20Geeks/06-Machine-Learning-for-NLP/README.md) |
| 7 | [Deep Learning for NLP](NLP/1.Geeks%20For%20Geeks/07-Deep-Learning-for-NLP/README.md) |
| 8 | [Pre-Trained Language Models](NLP/1.Geeks%20For%20Geeks/08-Pre-Trained-Language-Models/README.md) |
| 9 | [Text Classification and Sentiment Analysis](NLP/1.Geeks%20For%20Geeks/09-Text-Classification-and-Sentiment-Analysis/README.md) |
| 10 | [Information Extraction and Machine Translation](NLP/1.Geeks%20For%20Geeks/10-Information-Extraction-and-Machine-Translation/README.md) |
| 11 | [Text Generation, Summarization and QA](NLP/1.Geeks%20For%20Geeks/11-Text-Generation-Summarization-and-QA/README.md) |
| 12 | [Revision and Practice](NLP/1.Geeks%20For%20Geeks/12-Revision-and-Practice/README.md) |

## How to use these notes

1. Pick a subject folder and open its `README.md`.
2. Go through the chapters in order. Each chapter `README.md` lists its topics.
3. Read one topic file at a time and run the small code examples yourself.
4. Finish each chapter with its **Summary and Practice** file.
5. Use the **Revision and Practice** chapter before an exam or interview.

Every topic file ends with a link to the original GeeksforGeeks article.

## Running the code

The examples use Python 3 and these libraries:

```bash
pip install numpy nltk spacy scikit-learn gensim textblob sumy vaderSentiment
pip install keras tensorflow transformers torch datasets
python -m spacy download en_core_web_sm
```

Install only what a chapter needs if you want to keep things light.

## Folder layout

```
AI_FrameWork/
└── NLP/
    └── 1.Geeks For Geeks/
        ├── README.md                  # chapter list and study guide
        ├── 01-Introduction-to-NLP/
        │   ├── README.md              # topics in this chapter
        │   └── 01-what-is-nlp.md      # one file per topic
        └── ...
```

The notes are plain Markdown, so they read well on GitHub and also open as an [Obsidian](https://obsidian.md/) vault.

## Credits

Topics follow the [GeeksforGeeks NLP Tutorial](https://www.geeksforgeeks.org/nlp/natural-language-processing-nlp-tutorial/).
The notes are written in my own words for learning.
