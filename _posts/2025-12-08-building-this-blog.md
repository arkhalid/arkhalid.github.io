---
layout: post
title: "Building This Blog: A Learning Journey into LLMs and AI Research"
date: 2025-12-08 10:00:00 -0800
categories: blog
tags: [meta, learning-journey, LLMs]
excerpt: "Why I'm building this blog, what I'll cover, and my commitment to sharing the ML engineering journey."
---

## Why This Blog?

As a Staff ML Engineer working on Natural Language Understanding and Speech Recognition at Samsung Research America, I've decided to document my learning journey into Large Language Models, transformer architectures, and cutting-edge AI research. This blog serves multiple purposes:

1. **Learn in Public**: Writing about concepts forces deeper understanding
2. **Share Implementations**: Translating research papers into working code
3. **Build Knowledge**: Documenting insights from paper implementations and experiments
4. **Give Back**: Contributing to the ML engineering community

## What I'll Cover

My focus areas for this blog:

### LLMs and Transformers
- Attention mechanisms and architectural variants
- Training techniques (pretraining, fine-tuning, RLHF)
- Inference optimization and deployment
- Scaling laws and emergent behaviors

### Paper Implementations
- Breaking down recent research papers
- Implementing key ideas from scratch
- Benchmarking and analysis
- Practical applications and limitations

### ML Engineering
- Production ML systems design
- Performance optimization for NLU and Speech Recognition
- Infrastructure and tooling
- Best practices and lessons learned

## My Commitment

I'm committing to **biweekly posts** - published every other week. Some posts will be deep technical dives, others will be shorter insights or progress updates.

## About the Tech Stack

This blog is built with:
- **Jekyll**: Static site generator for simplicity and speed
- **Minima Theme**: Clean, minimal design that puts content first
- **GitHub Pages**: Free hosting with version control
- **Rouge**: Syntax highlighting for Python and bash
- **Utterances**: GitHub Issues-based comments for discussions

The entire blog is [open source on GitHub](https://github.com/yourusername/yourrepo) - feel free to fork it or learn from the setup.

## What's Next

In upcoming posts, I'll start diving into:
- Transformer architecture from scratch
- Implementing attention mechanisms
- Understanding positional encodings
- Building a simple language model
- Recent advances in NLU and speech recognition

## Code Example

Here's a quick example of what you'll see in future posts - a simple attention mechanism:

```python
import torch
import torch.nn as nn

class ScaledDotProductAttention(nn.Module):
    def __init__(self, d_k):
        super().__init__()
        self.d_k = d_k

    def forward(self, Q, K, V, mask=None):
        # Compute attention scores
        scores = torch.matmul(Q, K.transpose(-2, -1)) / (self.d_k ** 0.5)

        # Apply mask if provided
        if mask is not None:
            scores = scores.masked_fill(mask == 0, -1e9)

        # Apply softmax
        attention_weights = torch.softmax(scores, dim=-1)

        # Compute weighted sum of values
        output = torch.matmul(attention_weights, V)

        return output, attention_weights
```

Thanks for joining me on this journey. Let's learn together!

---

*Have feedback or suggestions? Leave a comment below or find me on [GitHub](https://github.com/yourusername) or [LinkedIn](https://linkedin.com/in/yourprofile)*
