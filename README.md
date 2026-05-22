# AI / LLMs

## Why use AI locally?

Privacy -> Don't send data to third parties

Control -> Power to modify the behavior

Cost -> No need to pay for each inference

No internet -> Always available

## Key Concepts

- **Tokens**: Units of text that the model processes (words, parts of words, etc.)
- **Context**: Number of tokens the model can "remember" (context window)
- **Inference**: Process of generating text with the model
- **Format**: GGUF and GGUF-LLaMA (GGUF is the current standard)
- **Quantization**: Process of reducing the size of the model (using fewer weights)

- Q4_K_M, Q5_K_M, etc.

- **LoRA**: Techniques to adjust small models
- **Open-weights**: Weights in open format to run models locally
- **Parameters**: Configurations that affect the behavior of the model

- Temperature: Higher temperature = greater creativity, lower temperature = greater determinism

- Top-p: Accumulated probability to generate text

- Top-k: Number of words to consider in each step

## Herramientas

- **Ollama**: To run models locally
- **LM Studio**: To run models locally
- **GPT4All**: To run models locally
- **LLMM stats**: https://llmstats.org/
- **GPT4All**: https://gpt4all.io/
- **LLAMA CPP**: https://github.com/ggerganov/llama.cpp

## What is LLAMA CPP?

LLAMA.cpp is a C/C++ implementation of Facebook's Llama model, allowing you to run it locally on your own machine.

## Key Features

- **Fast**: It's written in C/C++, which is a low-level language, making it very fast.
- **Efficient**: It uses minimal resources, allowing you to run it on almost any machine.
- **Portable**: It can run on different platforms, including Windows, macOS, and Linux.

### Diference between Ollama and LM Studio

- Ollama is a command-line tool, while LM Studio is a GUI tool.
- Ollama is faster, while LM Studio is more user-friendly.