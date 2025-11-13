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

## 2. SmartInstruct Pipeline

**Purpose**: Multi-step instruction processing with command execution capabilities

**Chain File**: `Smart Instruct.json`

**Use Case**: Complex tasks requiring reasoning, research, and executable actions

### Pipeline Steps

```
                                    ┌─────────────────────────┐
                                    │   User Instruction      │
                                    └───────────┬─────────────┘
                                                │
                                                ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  STEP 1: SmartInstruct-StepByStep                                         │
│  - Command-aware step-by-step breakdown                                   │
│  - Web search enabled (depth: 3)                                          │
│  - 3 reasoning variations                                                 │
│                                                                            │
│  Input:  {user_input}, {command_list}, {context}                          │
│  Output: 3 execution plan variations                                      │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ {STEP1}
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  STEP 2: SmartInstruct-Researcher                                         │
│  - Analyze 3 plan variations                                              │
│  - Select appropriate commands for task                                   │
│  - Identify best execution strategy                                       │
│                                                                            │
│  Input:  {STEP1}, {command_list}                                          │
│  Output: Best plan with commands                                          │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ {STEP2}
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  STEP 3: SmartInstruct-Resolver                                           │
│  - Finalize execution plan                                                │
│  - Specify exact commands to execute                                      │
│  - Prepare detailed instructions                                          │
│                                                                            │
│  Input:  {STEP2}, {command_list}                                          │
│  Output: Final plan with command list                                     │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │ {STEP3}
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  STEP 4: Think About It                                                   │
│  - Reflect on the plan                                                    │
│  - Final validation and refinement                                        │
│                                                                            │
│  Input:  {STEP3} as context                                               │
│  Output: Validated final response                                         │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │
                                    ▼
                            ┌───────────────────┐
                            │  Execution Ready  │
                            └───────────────────┘
```

### Key Difference from SmartChat

- **Command Awareness**: Has access to `{command_list}` in steps 1-3
- **Action-Oriented**: Designed to select and prepare commands for execution
- **Additional Step**: Includes "Think About It" reflection step
- **No CleanResponse**: Outputs validated plan directly

---

## 3. Smart Prompt Generator Pipeline

**Purpose**: Dynamically generates optimized prompts by determining expert role

**Chain File**: `Smart Prompt.json`

**Use Case**: Creating specialized prompts for specific domains or tasks

### Pipeline Steps

```
    User Task → STEP 1: Expert Determination → STEP 2: Prompt Generator → Custom Prompt
                  (Job Title)                      (Expert + Task)
```

**Step 1**: Identifies the best expert role/job title for the task
**Step 2**: Uses expert identity to generate specialized prompt

**Example**:
- Input: "Design a database schema"
- Step 1 Output: "Database Architect"
- Step 2 Output: Specialized database design prompt with expert knowledge

---

## 4. Generate Smart Task Chain Pipeline

**Purpose**: Automatically creates complete task execution chains

**Chain File**: `Generate Smart Task Chain.json`

**Use Case**: Converting high-level objectives into executable task chains

### Pipeline Steps

```
┌────────────────┐
│  User Objective│
└────────┬───────┘
         │
         ▼
    STEP 1: Expert Determination
         │ job_title
         ▼
    STEP 2: Prompt Generator
         │ custom prompt
         ▼
    STEP 3: Break into steps
         │ task list
         ▼
    STEP 4: Title a Chain
         │ chain name
         ▼
    STEP 5: Create Task Chain (Command)
         │
         ▼
    ┌─────────────────────┐
    │ New Chain Created!  │
    └─────────────────────┘
```

### What It Creates

The pipeline generates a new executable chain with:
- **Primary Objective**: Custom expert prompt from STEP2
- **Tasks**: Numbered list from STEP3
- **Name**: Generated title from STEP4
- **Smart Chain**: true (uses SmartTask framework)
- **Research**: true (enables web search)

---

## 5. Write a Poem Pipeline

**Purpose**: Creative poetry generation with subject selection and file output

**Chain File**: `Write a Poem.json`

**Use Case**: Automated poetry creation and storage

### Pipeline Steps

```
STEP 1: Pick a Poem Subject → STEP 2: Write a Poem → STEP 3: Title a Poem → STEP 4: Write to File
         (subject)                  (poem)              (title)              (save as title.txt)
```

**Features**:
- Autonomous subject selection
- Poetry generation based on subject
- Automatic title generation
- File output with title as filename

---

## 6. Task Chain Generation Pipelines

### 6.1 Generate Task Chain (with Research)

**Chain File**: `Generate Task Chain.json`

**Purpose**: Creates task chains with web research capability

**Steps**:
1. **Get Task List** - Break objective into tasks
2. **Title a Chain** - Generate descriptive name
3. **Create Task Chain** (Command) - Create chain with research enabled

### 6.2 Generate Task Chain (without Research)

**Chain File**: `Generate Task Chain without Research.json`

**Purpose**: Creates task chains for offline execution

**Steps**:
1. **Get Task List** - Break objective into tasks (no websearch)
2. **Title a Chain** - Generate descriptive name
3. **Create Task Chain** (Command) - Create chain with research disabled

**Key Parameter**: `researching: false`

---

## 7. SmartChat Variants

### 7.1 Smart Chat - No Research

**Chain File**: `Smart Chat - No Research.json`

**Difference**: Identical to SmartChat but `websearch: false` in Step 1

**Use Case**: When answers should come only from model knowledge and context

### 7.2 Smart Instruct - No Research

**Chain File**: `Smart Instruct - No Research.json`

**Difference**: Identical to SmartInstruct but `websearch: false` in Step 1

**Use Case**: Instruction execution without external information gathering

---

## 8. Helper & Utility Pipelines

### 8.1 Ask Helper Agent for Help

**Chain File**: `Ask Helper Agent for Help.json`

**Purpose**: Request assistance from a helper agent

**Use Case**: Delegating tasks or questions to specialized agents

### 8.2 Chat with Code

**Chain File**: `Chat with Code.json`

**Purpose**: Code-focused conversational interactions

**Use Case**: Programming assistance with code context

### 8.3 Create New Command

**Chain File**: `Create New Command.json`

**Purpose**: Interactive command creation wizard

**Use Case**: Extending AGiXT with new commands

### 8.4 Solve Math Problem

**Chain File**: `Solve Math Problem.json`

**Purpose**: Mathematical problem solving

**Use Case**: Step-by-step math solutions

---

## Pipeline Configuration Reference

### Common Parameters

| Parameter | Type | Purpose | Default |
|-----------|------|---------|---------|
| `websearch` | boolean | Enable web search | false |
| `websearch_depth` | integer | Links to follow | 3 |
| `context_results` | integer | Memory context items | 5 |
| `shots` | integer | Response variations | 1 |
| `shot_count` | string | Variations for prompts | "1" |

### Step Types

1. **Prompt Steps**:
```json
{
  "step": 1,
  "agent_name": "gpt4free",
  "prompt_type": "Prompt",
  "prompt": {
    "prompt_name": "PromptName",
    "param1": "value",
    "param2": "{STEP_X}"
  }
}
```

2. **Command Steps**:
```json
{
  "step": 2,
  "agent_name": "gpt4free",
  "prompt_type": "Command",
  "prompt": {
    "command_name": "CommandName",
    "param1": "{STEP1}",
    "param2": "value"
  }
}
```

### Variable Passing

- `{STEP1}`, `{STEP2}`, etc. - Output from previous steps
- `{user_input}` - Original user input
- `{context}` - Retrieved memory context
- `{command_list}` - Available commands
- Custom parameters defined in chain config

---

## Pipeline Patterns

### Pattern 1: Multi-Shot Reasoning

Used in: SmartChat, SmartInstruct

```
Step 1: Generate N variations → Step 2: Analyze variations → Step 3: Resolve best answer
```

**Advantage**: Explores multiple solution paths, reduces single-path bias

### Pattern 2: Expert-Driven Generation

Used in: Smart Prompt, Generate Smart Task Chain

```
Step 1: Determine Expert → Step 2: Generate using Expert Context
```

**Advantage**: Domain-specific, high-quality outputs

### Pattern 3: Pipeline Composition

Used in: Generate Smart Task Chain

```
Generate Prompt → Break Down → Create New Pipeline
```

**Advantage**: Meta-pipelines that create other pipelines

### Pattern 4: Sequential Refinement

Used in: Write a Poem

```
Select Subject → Generate Content → Add Metadata → Output
```

**Advantage**: Clear separation of concerns, composable steps

---

## Creating Custom Pipelines

### Basic Structure

```json
{
  "chain_name": "My Custom Chain",
  "steps": [
    {
      "step": 1,
      "agent_name": "gpt4free",
      "prompt_type": "Prompt",
      "prompt": {
        "prompt_name": "PromptName",
        "websearch": false,
        "context_results": 5
      }
    }
  ]
}
```

### Best Practices

1. **Step Numbering**: Use sequential integers (1, 2, 3...)
2. **Variable Names**: Reference previous steps with `{STEPN}`
3. **Web Search**: Enable only when external info needed
4. **Shot Count**: Use 3-5 for multi-shot reasoning
5. **Context**: Request 5-10 context items for memory-aware tasks
6. **Commands**: Place command steps after reasoning steps
7. **Validation**: Add reflection/validation steps for critical outputs

### Common Mistakes

❌ **Circular Dependencies**: `STEP2` referencing `STEP3`
❌ **Missing Variables**: Using `{STEP1}` without defining Step 1
❌ **Over-searching**: Web search in every step (slow, costly)
❌ **Under-contexting**: No context retrieval for memory-dependent tasks
❌ **Command Placement**: Commands before reasoning completes

---

## Performance Considerations

### Pipeline Execution Time

| Pipeline Type | Typical Duration | Factors |
|---------------|------------------|---------|
| SmartChat | 15-30s | 3 shots × 3 steps |
| SmartInstruct | 20-40s | 4 steps + commands |
| Smart Prompt | 5-10s | 2 steps, no multi-shot |
| Task Chain Gen | 30-60s | 5 steps + chain creation |
| Write a Poem | 10-15s | 4 steps + file write |

### Optimization Tips

1. **Reduce Shots**: Use `shots: 1` when quality is acceptable
2. **Limit Depth**: Set `websearch_depth: 1` for faster searches
3. **Cache Context**: Store frequently-used context
4. **Parallel Steps**: Future: Execute independent steps concurrently
5. **Skip Research**: Use no-research variants when possible

---

## Summary

AGiXT provides **14 pre-built pipelines** covering:

- ✅ Multi-step reasoning (SmartChat, SmartInstruct)
- ✅ Dynamic prompt generation (Smart Prompt)
- ✅ Meta-pipeline creation (Generate Task Chains)
- ✅ Creative generation (Write a Poem)
- ✅ Utility operations (Help, Code Chat, Math)

Each pipeline is **composable**, **configurable**, and **extensible**, allowing developers to create complex AI workflows through JSON configuration.

---

