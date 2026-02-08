# Yaduha Test & Example Scripts

This directory contains test and example scripts that demonstrate how to use the Yaduha framework with language packages like Owens Valley Paiute (OVP).

## Available Scripts

### test_pipeline_translator.py
Tests the PipelineTranslator with multiple LLM providers (OpenAI, Anthropic, Ollama).

**Requirements:**
- OpenAI API key (for gpt-4o models)
- Anthropic API key (for Claude models)
- Ollama running locally (for local models)

**Usage:**
```bash
uv run python scripts/test_pipeline_translator.py
```

### test_agentic_translator.py
Demonstrates the AgenticTranslator with tools for searching the Kubishi Paiute dictionary.

**Requirements:**
- Ollama running locally with llama3.1:8b model
- Network access to dictionary.kubishi.com

**Usage:**
```bash
uv run python scripts/test_agentic_translator.py
```

### test_agent.py
Tests the Anthropic agent with tool use capabilities.

**Requirements:**
- Anthropic API key

**Usage:**
```bash
uv run python scripts/test_agent.py
```

### test_logger.py
Demonstrates the logging and instrumentation capabilities.

**Requirements:**
- OpenAI API key

**Usage:**
```bash
uv run python scripts/test_logger.py
```

### test_ollama_agent.py
Tests the Ollama agent with local LLM models.

**Requirements:**
- Ollama running locally

**Usage:**
```bash
uv run python scripts/test_ollama_agent.py
```

## Installation

Before running scripts, install the project with all dependencies:

```bash
# From the root directory
pip install -e ".[all]"
```

Or just the language packages:

```bash
pip install -e ".[languages]"
```

## Environment Setup

Create a `.env` file in the root directory with your API keys:

```bash
OPENAI_API_KEY=your_openai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here
```

## Language Packages

These scripts use the Owens Valley Paiute (OVP) language package, which is automatically installed with:

```bash
pip install -e ".[languages]"
```

To use a different language package, update the imports in the scripts to use that package instead of `yaduha_ovp`.
