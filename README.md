# RAG on SQuAD and HotPotQA

Retrieval-augmented generation for single-hop (SQuAD) and multi-hop (HotPotQA) question answering. ID2223 Scalable Machine Learning and Deep Learning, Lab 2, KTH Royal Institute of Technology.

## Overview

The project builds a two-stage pipeline and studies how each design decision affects performance:

1. **Retrieval**: chunking, embedding and top-k retrieval over the document collection
2. **Question answering**: prompting an LLM with the retrieved context

| Dataset | Question type | Retrieval corpus | Gold evidence |
|---|---|---|---|
| SQuAD | Single-hop | 48 Wikipedia articles | Character span containing the answer |
| HotPotQA (distractor) | Multi-hop (bridge and comparison) | 10 paragraphs per question (2 gold, 8 distractors) | The 2 supporting paragraphs |

## Repository contents

- `ID2223_Lab_Session_3.ipynb`: main notebook (run on Google Colab with an NVIDIA T4 GPU)
- `report.tex`: lab report
- `artifacts/local/figures/`: figures used in the report

## Authors

Group Skibzz: Md Ahsanul Karim, Md Sakibul Islam, Rong Jin
