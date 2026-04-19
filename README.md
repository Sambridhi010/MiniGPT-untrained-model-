# MiniGPT-untrained-model-
# Tiny GPT from Scratch 

A minimal transformer/GPT built from scratch using only NumPy.
No PyTorch. No Hugging Face. Just pure Python and math.

## What it does
Takes a sequence of words as input and predicts the next word
using the same architecture that powers real language models like GPT and Claude.

## Architecture
Input words
↓
Embeddings — convert words to vectors
↓
Attention — find relationships between words (Q, K, V)
↓
Neural network layers — W1, ReLU, W2
↓
Softmax — convert scores to probabilities
↓
Predicted next word

## Concepts used
- Word embeddings (Day 8)
- Attention mechanism with Q, K, V (Day 7)
- Neural network layers with ReLU (Day 4, 6)
- Softmax for next word prediction (Day 9)
- Matrix multiplication throughout (Day 3)

## Result
Model correctly implements transformer architecture.
Currently untrained (random weights) so predictions are random —
every word gets ~16.6% probability.
Training would shift this to 87%+ for the correct next word.

## What I learned
- How a transformer forward pass works step by step
- Why untrained models predict randomly
- How embeddings, attention, and neural networks connect together
- The only difference between a random model and a smart one is training

## Built with
- Python
- NumPT

## Background
Day 10 of my ML learning journey. Built everything from scratch
starting from vectors and dot products. This is the culmination
of Week 1 — seeing all concepts working together in one model.
