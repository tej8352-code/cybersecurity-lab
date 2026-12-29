# Ollama Installation on Kali Linux

## Objective

Install and configure Ollama to run a local AI language model on Kali Linux.

## System Specifications

- RAM: 16 GB
- Processor: Intel Core i5
- GPU: No dedicated GPU
- Operating System: Kali Linux

## Installation Commands

### Step 1: Download the installer

```bash
curl -fsSL https://ollama.com/install.sh -o ollama-install.sh
```

### Step 2: Install Ollama

```bash
sh ollama-install.sh
```

### Step 3: Verify installation

```bash
ollama --version
```

### Step 4: Download the AI model

```bash
ollama pull llama3.2:3b
```

### Step 5: Run the model

```bash
ollama run llama3.2:3b
```

### Step 6: List downloaded models

```bash
ollama list
```

## Expected Learning

- Local AI model deployment.
- Linux-based AI execution.
- Terminal-based AI interaction.
- AI-assisted cybersecurity workflows.

**Note:** Document the commands and actual results observed during installation.
