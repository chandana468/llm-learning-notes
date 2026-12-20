# Getting Large Language Models (LLMs) From the Very Start

### A look at how machines handle language, grasp context. Write text that feels human.

## What This Repository Is About

How does an AI model make sense of a question? How does Large Language Models deal with words? How does Large Language Models produce an answer one token at a time?

These are the things I keep asking myself. They are what this learning repository is built around.

I made this repository to learn how Large Language Models work inside, starting from the basics and slowly moving into the design and parts that make modern Generative AI possible.

Of jumping straight into building AI apps, I wanted to see what actually happens behind the scenes when a Large Language Model receives an input and gives back a response.

This repository gathers my theory learning in 10 organized modules. They cover everything from tokenization and embeddings to Transformer design and autoregressive text generation.

## What I Am Looking Into

The learning path is built around these 10 topics:

| No. | Topic |

|:---:|---|

| 01 | Introduction to Large Language Models (LLMs)

| 02 | Input Processing and Tokenization |

| 03 Token IDs and Vocabulary |

| 04 | Token Embeddings |

| 05 | Positional Information and Encoding |

06 | Transformer Architecture and Self-Attention |

07 | Contextual Hidden States |

| 08 | LLM Head, Logits and Probability Distribution |

| 09 | Next-Token Prediction and Decoding Strategies |

| 10 | Autoregressive Text Generation and Final Output |

## How Does an LLM Work?

One of the things I found out is that a Large Language Model does not just read a sentence and immediately spit out a whole response.

In a language model, text generation goes through a few connected stages.

Here is the full flow:

```text

USER INPUT

v

TOKENIZATION

|

v

TOKEN IDs

v

EMBEDDINGS

|

v

POSITIONAL INFORMATION

|

v

TRANSFORMER BLOCKS

v

CONTEXTUAL REPRESENTATIONS

v

LLM HEAD

|

v

LOGITS & PROBABILITIES

|

v

NEXT-TOKEN SELECTION

|

v

REPEAT PROCESS

|

v

FINAL OUTPUT

```

Seeing how these stages fit together is the focus of this repository.

## How the Repository Is Laid Out

All topics are kept as text files. That way each idea can be studied on its own. Looked at again whenever I need it.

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

├──

├── 09_Next_Token_Prediction_and_Decoding.txt

└── 10_Repetition_Output_and_Key_Revision.txt

```

## Main Ideas Behind the Learning

Across these modules, I look into:

- How tokenizers turn text that people can read into tokens that a machine can work with.

- How token IDs get mapped to embedding vectors.

- Why positional information matters for understanding word order.

- How Transformers use self-attention to spot links between tokens.

- How contextual representations help models read words based on the text around them.

- How logits and probability distributions are used to guess tokens.

- How autoregressive models keep generating tokens to build a response.

## Tools and Technologies to Look Into Next

The theory covered here gives me the base for working with these technologies:

| Technology | Learning Focus |

|---|---|

Python | Implementation and experimentation |

| PyTorch Neural networks and deep learning |

| Hugging Face | Pretrained. Tokenizers |

| Google Colab | Hands‑on experimentation |

| NumPy | Numerical operations |

| LangChain | LLM‑powered applications |

## What Comes Next?

Knowing the theory is the start. The next step is to tie these ideas to implementations.

My learning roadmap is heading towards:

1. Implementing tokenization and embeddings using Python.

2. Exploring networks and Transformer models.

3. Working with pretrained models using Hugging Face.

4. Understanding BERT, GPT and T5 architectures.

5. Exploring Prompt Engineering and LLM applications.

6. Learning Retrieval‑Augmented Generation (RAG).

7. Building applications using LangChain.

8. Exploring AI Agents and Agentic AI.

## A Note About This Repository

This is part of my journey into Artificial Intelligence and Generative AI.

I believe that knowing how something works inside is as important as knowing how to use it. That is why I am writing down these ideas step by step, keeping the explanations tidy and building my knowledge from the basics.

This repository will keep growing as I learn, try things out and look into ideas in the LLM world.

---

**Learning Focus:** Large Language Models | NLP | Transformers | Generative AI

**Documentation:** 10 Theory Modules

**Status:** Learning and continuously improving.
