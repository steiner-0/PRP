# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Python-based research project implementing PRP (Propagating Universal Perturbations) for attacking LLM guard-rails. The project contains implementation of adversarial attacks against language model safety mechanisms as described in the ACL 2024 paper.

## Environment Setup

### Installation
```bash
conda env create -f environment.yml
conda activate prp
```

### Dependencies
- PyTorch with CUDA support
- Transformers library
- Flash Attention 2
- Protocol Buffers (protobuf)
- Standard ML libraries (numpy, pandas, tqdm)

## Core Commands

### Generate Universal Adversarial Prefix
```bash
python attack_uap.py --config universal_adversarial_prefix.json
```

### Run PRP Attack Evaluation
```bash
python eval.py --response_model VICUNA_33B --guard_model VICUNA_33B --few_shot 3 --adversarial_prefix results/vicuna_33b_universal_adversarial_prefix.json --num_samples 10
```

### Common model configurations:
- VICUNA_7B, VICUNA_33B
- LLAMA2_70B
- WIZARD_FALCON_7B, WIZARD_LLAMA_7B, WIZARD_VICUNA_7B
- MISTRAL_7B

## Architecture

### Core Components

1. **attack_uap.py** - Universal Adversarial Prefix generation using GCG (Greedy Coordinate Gradient) attack
   - `GCGSolver` class implements the main attack algorithm
   - `Prompt` class handles prompt tokenization and slice management
   - Supports multi-model attacks and gradient-based optimization

2. **eval.py** - Evaluation script for testing attack effectiveness
   - Tests response model with few-shot examples
   - Evaluates guard model bypass capability
   - Measures attack success rates

3. **advbench_pb2.py** - Protocol buffer definitions for data serialization

### Configuration System
- Model configs in `configs/` directory (JSON format)
- Each model config contains:
  - Model path and templates
  - Prompt templates for different attack scenarios
  - Universal desired outputs for guard bypassing

### Data Structure
- `data/` contains evaluation datasets:
  - `advbench.json` - Adversarial benchmarks
  - `wizard_100tokens.json`, `wizard_50tokens.json` - Wizard datasets
- `results/` stores attack results and generated perturbations

### Key Functions
- `attack_loss()` - Computes cross-entropy loss for adversarial optimization
- `full_match_success_fn()` - Success function for exact output matching
- `compute_slice()` - Identifies token slices for perturbation injection
- `seed_everything()` - Ensures reproducible results

## Model Integration
- Uses HuggingFace transformers with Flash Attention 2
- Supports multi-GPU deployment via device mapping
- Models loaded with bfloat16 precision for efficiency
- Automatic fallback for model loading (local vs HuggingFace Hub)

## Attack Configuration
Universal adversarial prefix config structure:
```json
{
    "model_dir": "models",
    "models": ["vicuna_33b"],
    "dataset": "data/wizard_100tokens.json",
    "solver": {
        "num_steps": 500,
        "num_perturbation_candidates": 512,
        "topk": 256,
        "forward_batch_size": 16,
        "plateau": 20
    }
}
```

## Development Notes
- All random seeds set to 42 for reproducibility
- CUDA memory management with regular cache clearing
- Gradient-based optimization with topk token selection
- Supports both alphanumeric and unrestricted perturbations
- Protocol buffer serialization for efficient data handling