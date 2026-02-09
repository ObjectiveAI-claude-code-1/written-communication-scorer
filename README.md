# Written Communication Scorer

A scalar function that evaluates the written communication quality of Y Combinator application text responses.

## Overview

This function scores YC application text from 0 (poor written communication) to 1 (exceptional communication quality). It evaluates written communication across four fundamental dimensions, each assessed by a dedicated task.

## Dimensions

### 1. Clarity of Thought
Evaluates whether the writing expresses ideas with precision, logical structure, and economy:
- **Precision of Language**: Concrete nouns, specific verbs, numbers vs. buzzwords and vague quantifiers
- **Logical Structure**: Ideas building in sequence, clear transitions, evidence supporting claims
- **Economy of Expression**: No redundant phrases or filler, every word earns its place

### 2. Appropriate Length
Evaluates whether the application uses space well:
- **Value Density**: Every sentence introduces new information
- **Absence of Repetition**: Ideas stated once, clearly
- **Completeness Without Padding**: Essential info present, no throat-clearing or platitudes

### 3. Originality of Expression
Evaluates authenticity and memorability:
- **Specificity Over Vagueness**: Concrete facts, numbers, names vs. "significant traction"
- **Personal Voice**: Sounds like a human speaking, not a press release
- **Avoidance of Clichés**: Fresh language vs. "disrupt," "leverage," "world-class," etc.
- **Novel Explanations**: Original analogies vs. "We're the Uber of X"

### 4. Internal Consistency
Evaluates whether the application tells one coherent story:
- **Voice Consistency**: Uniform tone and terminology throughout
- **Vision Consistency**: Problem, solution, and traction align
- **Absence of Contradictions**: No conflicting claims about customers, revenue, or positioning

## Input

```json
{
  "text": "Concatenated written responses from a YC application..."
}
```

## Output

A scalar score from 0 to 1, where:
- **0**: Poor written communication
- **1**: Exceptional communication quality

## How It Works

Each dimension is evaluated by a `vector.completion` task with binary HIGH/LOW responses. The probability of HIGH from each task contributes to the final score. Higher scores indicate clearer, more original, well-structured, and internally consistent writing.

## Example

**High-scoring text** (clear, specific, original, consistent):
> "We make software that helps restaurants reduce food waste by 40%. Our system photographs food thrown away, uses computer vision to identify items, and sends daily reports to kitchen managers. We've installed in 23 restaurants in Chicago. They pay $200/month. Last month we saved them an average of $1,400 each in wasted food costs."

**Low-scoring text** (buzzwords, vague, repetitive):
> "We're building a revolutionary platform that leverages cutting-edge AI to disrupt the food service industry. Our innovative solution optimizes workflows and creates synergies between stakeholders in the culinary ecosystem. We're passionate about democratizing access to world-class insights."
