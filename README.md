# Fine-Tuning BERT and Experimenting with GPT-2

A hands-on learning project using Hugging Face Transformers to explore two kinds of pretrained language models: **BERT** for text classification and **GPT-2** for text generation.

## Contents

| File | What it covers |
|---|---|
| [`text-Classification.ipynb`](text-Classification.ipynb) | Fine-tuning `bert-base-uncased` for sentiment classification on IMDB movie reviews |
| [`experiment with gpt.ipynb`](experiment%20with%20gpt.ipynb) | Loading GPT-2 and generating text from a prompt |
| [`Demystifying_the_Hugging_Face_Pipeline.pdf`](Demystifying_the_Hugging_Face_Pipeline.pdf) | Visual notes on tokenization, classification and generation |

## BERT: Sentiment Classification

1. Load the IMDB dataset with `datasets`
2. Tokenize the reviews with padding and truncation
3. Prepare the columns and convert them to PyTorch tensors
4. Load BERT with a new two-label classification head
5. Train and evaluate with the `Trainer` API

| Setting | Value |
|---|---|
| Learning rate | 2e-5 |
| Batch size | 8 |
| Epochs | 3 |
| Weight decay | 0.01 |
| Evaluation | Every epoch |

## GPT-2: Text Generation

The notebook loads GPT-2 with `AutoModelForCausalLM`, encodes the prompt *"Once upon a time"*, and calls `generate()` with a maximum length of 50 tokens.

## BERT vs GPT-2

| | BERT | GPT-2 |
|---|---|---|
| Architecture | Encoder | Decoder |
| Reads text | In both directions | Left to right |
| Used here for | Classification | Generation |

## Getting Started

```bash
git clone https://github.com/FaijAhamed-ML/fine-tune-a-pretrained-bert-or-gpt-model-for-text-classification-task.git
cd fine-tune-a-pretrained-bert-or-gpt-model-for-text-classification-task
pip install transformers datasets torch accelerate jupyter
jupyter notebook
```

> **Note:** A GPU is strongly recommended for the BERT notebook. It trains on 25,000 reviews for 3 epochs, which is very slow on a CPU. The first run also downloads the models and dataset.

## Author

**Faijahamed**, BSc (Hons) IT (Artificial Intelligence), SLIIT
GitHub: [FaijAhamed-ML](https://github.com/FaijAhamed-ML)
