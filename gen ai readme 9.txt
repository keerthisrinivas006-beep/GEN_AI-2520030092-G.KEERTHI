# Week 9 – BERT vs GPT-2 Attention Visualization

## Introduction

In this experiment, we worked on understanding how attention mechanisms work in Large Language Models. We used two different models, BERT and GPT-2, to observe how they focus on different words in a sentence. The main purpose of this experiment was to visualize the attention weights of both models and understand how they process text. We used Python libraries to load the models and display their attention values in the form of heatmaps.

## Tools and Technologies

- Python
- PyTorch
- Hugging Face Transformers
- BERT (bert-base-uncased)
- GPT-2
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Experiment Description

First, we installed the required Python libraries such as PyTorch, Transformers, Matplotlib, and Seaborn. Then we imported the necessary packages and selected two models, BERT and GPT-2, from the Hugging Face library.

After loading both models, we entered a sentence as input. In this experiment, we used the sentence "i love machine learning". The tokenizer converted the sentence into smaller tokens that could be understood by the models.

Next, we extracted the attention weights from the last layer and selected the first attention head. We used these attention values to create heatmaps using Matplotlib and Seaborn. The heatmaps helped us understand which words were receiving more attention from other words.

We also compared how BERT and GPT-2 process sentences. BERT can focus on words from both the left and right sides, whereas GPT-2 focuses only on previous words and the current word.

## Execution Steps

1. Installed the required Python libraries using pip.
2. Imported PyTorch, Matplotlib, Seaborn, and Transformers.
3. Selected the BERT and GPT-2 models.
4. Loaded the tokenizers and pre-trained models from Hugging Face.
5. Entered the input sentence "i love machine learning".
6. Converted the sentence into tokens using the tokenizers.
7. Extracted the attention weights from the last layer of both models.
8. Selected the first attention head for visualization.
9. Created attention heatmaps using Seaborn and Matplotlib.
10. Compared the attention patterns of BERT and GPT-2.

## Output

After running the program, two attention heatmaps were displayed. The first heatmap showed the attention patterns of BERT, and the second heatmap showed the attention patterns of GPT-2.

The BERT model generated 6 tokens, including special tokens, and its attention tensor shape was (12, 6, 6). The GPT-2 model generated 4 tokens, and its attention tensor shape was (12, 4, 4).

The heatmaps displayed the attention weights between different tokens. We also observed that each row of attention weights adds up to 1.

## Result

The experiment was completed successfully using BERT and GPT-2 models. We learned how to load pre-trained language models, tokenize sentences, extract attention weights, and visualize them using heatmaps. We also understood the difference between the attention mechanisms used by BERT and GPT-2.

## Conclusion

Through this experiment, we understood how attention mechanisms help language models process sentences. We learned that BERT can look at words from both directions, while GPT-2 processes words from left to right. The heatmaps made it easier to understand how models focus on different words in a sentence. This practical helped us understand the working of attention mechanisms in Large Language Models.

**Release Version:** v0.1 – Initial Attention Visualization