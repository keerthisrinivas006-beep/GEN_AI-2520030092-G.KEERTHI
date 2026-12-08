# Week 10: BERT vs GPT-2 vs FLAN-T5 --- Transformer Comparison

## Overview

This notebook compares three Transformer model architectures through
language tasks: BERT (encoder-only), GPT-2 (decoder-only), and FLAN-T5
(encoder-decoder).

## Objectives

-   Load pretrained models using Hugging Face Transformers.
-   Compare how the models handle a missing-word task.
-   Compare sentence continuation and summarization behavior.
-   Observe how model architecture and training objectives affect task
    suitability.

## Libraries and models

-   **Transformers** --- pipelines, tokenizers, model loading, and
    generation.
-   **SentencePiece** --- tokenizer support used by FLAN-T5.
-   **BERT (`bert-base-uncased`)** --- used with a fill-mask pipeline.
-   **GPT-2 (`gpt2`)** --- used for text generation.
-   **FLAN-T5 (`google/flan-t5-small`)** --- used for
    instruction-following text-to-text generation.

## Workflow and tasks

1.  Install `transformers` and `sentencepiece`.
2.  Load BERT, GPT-2, and FLAN-T5.
3.  **Task A --- Fill in the missing word:** BERT ranks candidates for a
    `[MASK]` token; GPT-2 continues from a left-to-right prompt; FLAN-T5
    responds to an instruction asking it to fill the blank.
4.  **Task B --- Continue the sentence:** GPT-2 and FLAN-T5 continue a
    sentence. The notebook notes that standard BERT is not designed for
    open-ended generation.
5.  **Task C --- Summarization:** GPT-2 is prompted to summarize a
    paragraph, and FLAN-T5 receives a summarization instruction. The
    notebook notes that standard BERT is not a text-summarization
    generator.
6.  Print the outputs and mark the experiment complete.

## Running the notebook

Open `week10.ipynb` in Jupyter or Colab. Run the installation cell, then
run the main cell. Model files may download on the first run, so
internet access is needed. The notebook can take time and memory while
loading all three models.

If installation fails, verify internet access and package availability.
In a notebook, try `%pip install -q transformers sentencepiece`, then
restart the kernel and rerun.

## Expected output

The notebook prints BERT's top five fill-mask candidates and scores,
GPT-2's generated continuations, and FLAN-T5's responses for the three
tasks. Exact text outputs may vary by model version and generation
settings.

## Interpretation

BERT's masked-language setup predicts a missing token using surrounding
context. GPT-2 predicts subsequent tokens from preceding context.
FLAN-T5 is an encoder-decoder model that generates text in response to
task instructions. The comparison illustrates that model architecture
and training objective influence which tasks each model is suited to.

## Conclusion

This practical compares encoder-only, decoder-only, and encoder-decoder
Transformers using fill-in-the-blank, sentence continuation, and
summarization examples.
