# Large Language Models (LLMs) – Theory and Fundamentals

\<p align="center">

&#x20; \<img src="[https://img.shields.io/badge/AI-Large%20Language%20Models-blue](https://img.shields.io/badge/AI-Large%20Language%20Models-blue)" />   \<img src="[https://img.shields.io/badge/Domain-Generative%20AI-purple](https://img.shields.io/badge/Domain-Generative%20AI-purple)" />   \<img src="[https://img.shields.io/badge/Focus-NLP-green](https://img.shields.io/badge/Focus-NLP-green)" />   \<img src="[https://img.shields.io/badge/Content-10%20Modules-orange](https://img.shields.io/badge/Content-10%20Modules-orange)" />

\</p>

## Overview

This repository provides a structured study of **Large Language Models (LLMs)**, focusing on their fundamental concepts, internal architecture, and text-generation mechanisms.

It covers the complete LLM processing pipeline, starting from user input and tokenization to Transformer-based processing, contextual representations, probability calculation, and autoregressive text generation.

The repository is organized into 10 independent theoretical modules, designed to build a strong conceptual foundation in modern language models and Generative AI.

## Learning Objectives

The primary objectives of this repository are:

- Understand the fundamentals and evolution of Large Language Models.
- Explore how natural language is converted into machine-readable representations.
- Understand tokenization, token IDs, vocabulary, and embedding techniques.
- Learn positional information and its importance in Transformer architecture.
- Understand self-attention and multi-head attention mechanisms.
- Explore how contextual representations are generated.
- Understand logits, Softmax, probability distributions, and decoding.
- Learn how LLMs perform next-token prediction.
- Understand autoregressive text generation and the complete inference pipeline.

## Complete LLM Architecture and Working Pipeline

The following pipeline illustrates the general workflow of an autoregressive LLM during text generation.

```text
                USER INPUT
                    |
                    v
               TOKENIZATION
                    |
                    v
                 TOKEN IDs
                    |
                    v
                EMBEDDINGS
                    |
                    v
          POSITIONAL INFORMATION
                    |
                    v
             TRANSFORMER BLOCKS
                    |
                    v
       CONTEXTUAL REPRESENTATIONS
                    |
                    v
                 LLM HEAD
                    |
                    v
                  LOGITS
                    |
                    v
               PROBABILITIES
                    |
                    v
             NEXT-TOKEN SELECTION
                    |
                    v
              APPEND NEW TOKEN
                    |
                    v
              REPEAT PROCESS
                    |
                    v
               DETOKENIZATION
                    |
                    v
               FINAL OUTPUT
```

## Repository Structure

The repository contains 10 theory modules arranged in a progressive learning sequence.

| Module | File Name                                   | Description                                                                                               |
| ------ | ------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 01     | `01_LLM_Overview_and_Workflow.txt`          | Introduction to LLMs, fundamental concepts, architecture, and complete processing workflow.               |
| 02     | `02_Input_and_Tokenization.txt`             | Input processing, tokenization methods, subword tokenization, and special tokens.                         |
| 03     | `03_Token_IDs_and_Vocabulary.txt`           | Token-to-ID conversion, vocabulary mapping, and numerical token representation.                           |
| 04     | `04_Token_Embeddings.txt`                   | Embedding vectors, embedding matrices, dimensions, and semantic representations.                          |
| 05     | `05_Positional_Information.txt`             | Positional embeddings, sinusoidal encoding, relative positioning, and RoPE.                               |
| 06     | `06_Transformer_Blocks_and_Attention.txt`   | Transformer architecture, self-attention, QKV mechanism, multi-head attention, and feed-forward networks. |
| 07     | `07_Contextual_Representations.txt`         | Context-aware representations, hidden states, and context-window concepts.                                |
| 08     | `08_LLM_Head_and_Probabilities.txt`         | Output projection, logits, Softmax, probability distributions, and temperature.                           |
| 09     | `09_Next_Token_Prediction_and_Decoding.txt` | Next-token prediction, greedy decoding, Top-K, Top-P, and sampling.                                       |
| 10     | `10_Repetition_Output_and_Key_Revision.txt` | Autoregressive generation, detokenization, inference, training, and revision.                             |

## Core Concepts Covered

### 1. Natural Language Processing

- Introduction to NLP
- Language models
- Text representation
- Language understanding

### 2. Tokenization and Numerical Representation

- Tokens and tokenizers
- Token IDs
- Vocabulary
- Subword tokenization
- Token embeddings

### 3. Transformer Architecture

- Transformer fundamentals
- Positional encoding
- Query, Key, and Value
- Self-attention
- Multi-head attention
- Causal masking
- Feed-forward networks

### 4. Language Model Prediction

- Contextual representations
- Hidden states
- LLM output head
- Logits
- Softmax
- Probability distributions
- Temperature
- Sampling strategies

### 5. Text Generation

- Next-token prediction
- Autoregressive generation
- Greedy decoding
- Top-K sampling
- Top-P sampling
- Detokenization
- Final text generation

## Learning Methodology

The material follows a concept-oriented learning approach:

1. Understand the theoretical foundation.
2. Learn the internal processing mechanism.
3. Study the mathematical concepts and terminology.
4. Understand how individual components connect.
5. Build an understanding of the complete LLM workflow.
6. Progress towards practical implementation.

## Technologies and Tools for Further Learning

The following technologies are relevant to the next stage of this learning journey.

| Technology                | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| Python                    | Programming and implementation            |
| Google Colab              | Cloud-based experimentation               |
| PyTorch                   | Deep learning and neural networks         |
| Hugging Face Transformers | Working with pretrained language models   |
| Hugging Face Tokenizers   | Tokenization and vocabulary processing    |
| NumPy                     | Numerical computation                     |
| LangChain                 | Building applications powered by LLMs     |
| Git and GitHub            | Version control and project documentation |

## Future Learning Roadmap

This repository establishes the theoretical foundation for progressing towards practical Generative AI development.

```text
NATURAL LANGUAGE PROCESSING
             |
             v
      LANGUAGE MODELS
             |
             v
       LLM FUNDAMENTALS
             |
             v
    TRANSFORMER ARCHITECTURE
             |
             v
      HUGGING FACE
             |
             v
        PYTORCH
             |
             v
       PROMPT ENGINEERING
             |
             v
      LANGCHAIN AND RAG
             |
             v
       VECTOR DATABASES
             |
             v
        AI AGENTS
             |
             v
        AGENTIC AI
```

## Key Takeaway

Understanding the internal working of Large Language Models is an important step towards developing advanced Generative AI applications.

This repository focuses on building that foundation through organized theoretical documentation, covering the complete journey from text input to intelligent text generation.

---

**Repository Focus:** Artificial Intelligence | Natural Language Processing | Large Language Models | Generative AI

**Learning Level:** Beginner to Intermediate

**Documentation:** 10 Structured Theory Modules
