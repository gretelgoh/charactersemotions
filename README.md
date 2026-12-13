# Project README

# Project Title
BERT model for binary classification of emotion and non-emotion sentences in English dramatic literature

### Workflow Map

```text
DraCor English Corpus
        |
        v
Corpus Processing (Sentences and Utterances with Speaker Data)
        |
        +------------------------------+
        |                              |
        v                              v
Human Annotation                Play Network Analysis
        |                              |
        v                              v
Inter-Rater Annotation          Speaker Centrality Metrics
(2nd Rater)                     (DraCor API)
        |                              |
        v                              v
Disagreement Adjudication       results_play_DR.csv
(3rd Rater)                     results_speaker_DR_centrality.csv
        |
        v
Inter-Rater Reliability
        |
        v
Annotated Corpus
        |
        +------------------------------+
        |                              |
        v                              v
dataset_train_test.csv          dataset_full.csv
        |                              |
        v                              v
Model Fine-Tuning               Text Modernization (API)
(Original Sentences)                   |
        |                              v
        |                       modernize_eval.csv
        |                              |
        |                              v
        |                       Modernization Evaluation
        |                              |
        |                              v
        |                       results_modernize_eval.xlsx
        |                              |
        |                              v
        |                       Model Fine-Tuning
        |                       (Modernized Sentences)
        |                              |
        +---------------+--------------+
                        |
                        v
              Model Performance Comparison
                    (F1-Scores)
                        |
                        v
                Model Benchmarking
             (LLM Annotation on Validated Set)
                        |
                        v
                Model Evaluation
                        |
                        v
                results_model_eval.xlsx
                        |
                        v
                  Model Inference
                        |
                        v
              Predictions and Output
```

### Workflow Description

The project consists of five main stages:

1. **Network Analysis:** Play metadata from the DraCor English Corpus is used to construct speaker networks and extract speaker centrality metrics for individual plays through the DraCor API.

2. **Corpus Processing and Annotation:** The corpus is processed to retain sentences and utterances with speaker information. Sentences are annotated by a first rater, independently reviewed by a second rater, and disagreements are adjudicated by a third rater. Inter-rater reliability metrics are calculated and tabulated.

3. **Dataset Preparation and Modernization:** The annotated corpus is divided into training and test data (`dataset_train_test.csv`), while the corpus with train and test data removed is in `dataset_full.csv`. A modernization API is used to generate modernized text, which is subsequently evaluated.

4. **Model Fine-Tuning and Benchmarking:** Language models are fine-tuned using both original and modernized sentences. Their performance is compared using F1-scores. Additional benchmarking is conducted through LLM annotation of a validated dataset.

5. **Model Inference:** The fine-tuned models are used to generate predictions and outputs on the relevant input data.

---

## Files
The following table provides an overview of all code, dataset, and results files used in the project.

| File | Details |
|---|---|
| `code_finetune.ipynb` | Code for fine-tuning the language models on the project dataset, including training on original and modernized sentences. |
| `code_inferencing.ipynb` | Code for running inference with the fine-tuned models and generating predictions or outputs. |
| `code_model_eval.ipynb` | Code for evaluating model performance and benchmarking out-of-box models against the validated dataset. |
| `code_modernize_eval.ipynb` | Code for evaluating modernization outputs, including comparisons of model-generated modernized text. |
| `code_modernizeAPI.ipynb` | Code for using the modernization API to generate modernized versions of the original texts. |
| `dataset_full.csv` | Full processed dataset containing corpus sentences and utterances with speaker information. Used as the main corpus for modernization and subsequent processing. Available via [Zenodo](https://zenodo.org/records/21905873). |
| `dataset_train_test.csv` | Annotated corpus divided into training and test subsets. Used for model fine-tuning and evaluation. |
| `modernize_eval.csv` | Dataset containing modernized text used for the evaluation of modernization outputs. |
| `results_modernize_eval.xlsx` | Results of the modernization evaluation, including the assessment of generated modernized text. Generated using `code_modernize_eval.ipynb`. |
| `results_model_eval.xlsx` | Model evaluation results, providing performance outcomes for out-of-box models. Generated using `code_model_eval.ipynb`. |
| `results_play_DR.csv` | Results of the play-level network analysis for the DraCor English Corpus. |
| `results_speaker_DR_centrality.csv` | Results of the speaker-level network analysis, including speaker centrality measures across DraCor plays. |

