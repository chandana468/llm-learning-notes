# Large Language Models (LLMs) – Theory and Fundamentals

## About This Repository

I created this repository to understand how Large Language Models (LLMs) work internally, starting from the basics of Natural Language Processing (NLP).

While learning LLMs, I explored how text is processed, converted into numerical representations, understood through Transformer architecture, and used to generate responses.

I have organized my learning into 10 theory modules. Each module covers one important concept in the LLM workflow, making it easier to learn, revise, and understand how the different components work together.

## Topics Covered

This repository covers the following 10 core topics:

1. Introduction to Large Language Models (LLMs)
2. Input Processing and Tokenization
3. Token IDs and Vocabulary
4. Token Embeddings
5. Positional Information and Encoding
6. Transformer Architecture and Self-Attention
7. Contextual Representations and Hidden States
8. LLM Head, Logits and Probability Distribution
9. Next-Token Prediction and Decoding Strategies
10. Autoregressive Text Generation and Final Output 
working llm model also included

## Complete LLM Working Pipeline

The diagram below illustrates the general workflow of an autoregressive Large Language Model during text generation.

```mermaid
flowchart TD
    A([User Input]) --> B[Tokenization]
    B --> C[Token IDs]
    C --> D[Token Embeddings]
    D --> E[Positional Information]
    E --> F[Transformer Blocks]
    F --> G[Contextual Representations]
    G --> H[LLM Head]
    H --> I[Logits]
    I --> J[Probability Distribution]
    J --> K[Next Token Selection]
    K --> L{Stop Generation?}
    L -->|No| M[Append New Token]
    M --> F
    L -->|Yes| N[Detokenization]
    N --> O([Final Generated Output])
```

### Workflow Explanation

- **User Input:** The user provides a text prompt.
- **Tokenization:** The input text is divided into smaller units called tokens.
- **Token IDs:** Each token is converted into a numerical ID.
- **Token Embeddings:** Token IDs are converted into numerical vectors.
- **Positional Information:** Information about token positions is incorporated.
- **Transformer Blocks:** The model processes relationships between tokens using attention and other neural network operations.
- **Contextual Representations:** The model builds representations based on the surrounding context.
- **LLM Head:** The final hidden representation is converted into vocabulary scores.
- **Logits and Probability Distribution:** The model calculates scores and probabilities for possible next tokens.
- **Next-Token Selection:** A token is selected based on the model's prediction and decoding strategy.
- **Repeated Generation:** The process continues until a stopping condition is reached.
- **Detokenization:** Generated token IDs are converted back into readable text.
- **Final Output:** The generated response is presented to the user.

## Repository Structure

```text
llm-theory-and-fundamentals/
│
├── README.md
│
├── 01_LLM_Overview_and_Workflow.txt
├── 02_Input_and_Tokenization.txt
├── 03_Token_IDs_and_Vocabulary.txt
├── 04_Token_Embeddings.txt
├── 05_Positional_Information.txt
├── 06_Transformer_Blocks_and_Attention.txt
├── 07_Contextual_Representations.txt
├── 08_LLM_Head_and_Probabilities.txt
├── 09_Next_Token_Prediction_and_Decoding.txt
└── 10_Repetition_Output_and_Key_Revision.txt
```

## Learning Objectives

Through these notes, I aim to:

- Understand the fundamentals and working principles of LLMs.
- Learn how text is converted into tokens and numerical representations.
- Understand token embeddings and positional information.
- Explore Transformer architecture and self-attention mechanisms.
- Understand contextual representations and hidden states.
- Learn how logits and probability distributions are calculated.
- Understand next-token prediction and autoregressive generation.
- Build a strong theoretical foundation for practical Generative AI development.

## Technologies and Tools for Further Learning

- Python
- NumPy
- PyTorch
- Google Colab
- Hugging Face Transformers
- Hugging Face Tokenizers
- LangChain

##

## Learning Approach

I follow a concept-by-concept learning approach, starting with fundamental NLP concepts and gradually moving towards advanced LLM architecture.

Each topic is maintained in a separate text file so that the concepts are easy to understand, organize, and revise.

## Objective

 To develop a clear understanding of how Large Language Models process information and generate text, and to use this knowledge as a foundation for building practical applications in Generative AI and Artificial Intelligence.

---

**Domain:** Artificial Intelligence | Natural Language Processing | Generative AI

**Documentation:** 10 Core Theory Modules

**Learning Level:** Beginner to Intermediate
