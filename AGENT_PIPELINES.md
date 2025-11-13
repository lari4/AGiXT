# AGiXT Agent Pipelines Documentation

## Overview

This document describes all agent execution pipelines (chains) in the AGiXT system. Pipelines are sequences of prompts and commands that work together to accomplish complex tasks through multi-step reasoning and execution.

**Total Chains**: 14 pre-configured pipelines
**Location**: `/agixt/chains/`
**Format**: JSON configuration files

### Pipeline Architecture

AGiXT pipelines follow a step-based execution model:

```
User Input → Step 1 → Step 2 → Step 3 → ... → Final Output
              ↓         ↓         ↓
           {STEP1}   {STEP2}   {STEP3}
```

Each step:
- Executes a prompt or command
- Receives input from previous steps via `{STEP1}`, `{STEP2}`, etc.
- Produces output for next steps
- Can include web search, context retrieval, and command execution

### Pipeline Types

1. **Smart Processing Pipelines** - Multi-step reasoning (SmartChat, SmartInstruct, SmartTask)
2. **Generator Pipelines** - Content and prompt generation
3. **Task Management Pipelines** - Task chain creation and execution
4. **Creative Pipelines** - Poetry, creative content

---

## 1. SmartChat Pipeline

**Purpose**: Multi-step conversational AI with research and reasoning capabilities

**Chain File**: `Smart Chat.json`

**Use Case**: Complex questions requiring analysis, research, and reasoned answers

### Pipeline Steps

```
                                    ┌─────────────────────────┐
                                    │   User Question         │
                                    └───────────┬─────────────┘
                                                │
                                                ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  STEP 1: SmartChat-StepByStep                                             │
│  - Generate 3 response variations (shots: 3)                              │
│  - Perform web search (websearch: true, depth: 3)                         │
│  - Retrieve context (context_results: 5)                                  │
│  - Break down question step-by-step                                       │
│                                                                            │
│  Input:  {user_input}, {context}                                          │
│  Output: 3 different step-by-step reasoning approaches                    │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ {STEP1} = 3 response variations
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  STEP 2: SmartChat-Researcher                                             │
│  - Analyze the 3 response options from STEP1                              │
│  - Identify flaws and faulty logic in each                                │
│  - Evaluate which approach is best                                        │
│                                                                            │
│  Input:  {task} = {STEP1}, shot_count = 3                                 │
│  Output: Critical analysis of all 3 options                               │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ {STEP2} = Research analysis
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  STEP 3: SmartChat-Resolver                                               │
│  - Select the best answer from researcher's analysis                      │
│  - Improve and refine the chosen answer                                   │
│  - Output polished final response                                         │
│                                                                            │
│  Input:  {task} = {STEP2}, shot_count = 3                                 │
│  Output: Final refined answer                                             │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ {STEP3} = Final answer
                                    ▼
                            ┌───────────────────┐
                            │  User receives    │
                            │  refined answer   │
                            └───────────────────┘
```

### Data Flow

| Step | Prompt | Input | Output | Purpose |
|------|--------|-------|--------|---------|
| 1 | SmartChat-StepByStep | `{user_input}`, `{context}` | 3 reasoning variations | Generate multiple approaches |
| 2 | SmartChat-Researcher | `{STEP1}` (3 variations) | Critical analysis | Identify best approach |
| 3 | SmartChat-Resolver | `{STEP2}` (analysis) | Refined final answer | Polish and finalize |

### Configuration Parameters

```json
{
  "websearch": true,              // Enable web search
  "websearch_depth": 3,           // Search depth (links to follow)
  "context_results": 5,           // Number of context items from memory
  "shots": 3                      // Number of response variations
}
```

### Example Execution

**User Input**: "Explain quantum entanglement and its applications"

**Step 1 Output** (3 variations):
- Variation A: Physics-focused explanation
- Variation B: Applications-focused explanation
- Variation C: Simple analogy-based explanation

**Step 2 Output** (Research Analysis):
- Variation A: Strong on theory, weak on applications
- Variation B: Good applications coverage, needs more theory
- Variation C: Too simplified, missing key details
- **Best**: Combine A and B

**Step 3 Output** (Final Answer):
Polished explanation combining theoretical foundations with practical applications

---

