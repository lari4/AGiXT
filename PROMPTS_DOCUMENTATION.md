# AGiXT Prompts Documentation

## Overview

This document provides a comprehensive catalog of all AI prompts used in the AGiXT application. Prompts are organized by thematic categories, with detailed descriptions of their purpose, use cases, and the actual prompt templates.

**Total Prompts**: 102 prompt templates + embedded prompts in code
**Location**: `/agixt/prompts/Default/`
**Configuration**: Prompts support variable injection using `{variable_name}` syntax

### Common Variables

The following variables are commonly used across prompts:

- `{user_input}` - User's query or task description
- `{agent_name}` - Name of the AI agent
- `{context}` - Retrieved context from memory/vector database
- `{date}` - Current date/timestamp
- `{task}` - Task description or previous step output
- `{command_list}` - Available commands (list format)
- `{COMMANDS}` - Available commands (with auto-execution)
- `{conversation_history}` - Full conversation context
- `{working_directory}` - Agent's workspace path
- `{shot_count}` - Number of response variations to generate
- `{STEP1}`, `{STEP2}`, etc. - Output from previous chain steps

---

## 1. Smart Processing Prompts

The Smart Processing category includes multi-step reasoning frameworks that break down complex tasks into structured workflows. These prompts implement the "chain-of-thought" approach with multiple agent roles.

### 1.1 SmartChat System

**Purpose**: Multi-step conversational AI with research and reasoning capabilities. SmartChat breaks down user queries into analysis, research, and resolution phases.

#### 1.1.1 SmartChat-StepByStep

**Description**: Initial analysis step that breaks down the user's question into logical steps. This prompt encourages the AI to think through the problem methodically before providing an answer.

**Use Case**: First step in SmartChat pipeline for question analysis and decomposition.

**Variables**: `{context}`, `{date}`, `{user_input}`

```
{context}
Today's date is {date}.

Question: {user_input}

Answer: Let's work this out in a step by step way to be sure we are doing what is asked.
```

#### 1.1.2 SmartChat-Researcher

**Description**: Research and evaluation step that analyzes multiple response options. The researcher role identifies flaws and logical errors in the generated answers.

**Use Case**: Second step in SmartChat - evaluates {shot_count} different response options from the StepByStep phase.

**Variables**: `{context}`, `{date}`, `{task}`, `{shot_count}`

```
{context}
Today's date is {date}.

You are a researcher task with investigating the {shot_count} response options provided. List the flaws and faulty logic of each answer option. Lets work this out in a step by step way to be sure we have all the errors.

Responses:
{task}
```

#### 1.1.3 SmartChat-Resolver

**Description**: Resolution step that selects the best answer and improves it. The resolver synthesizes the research findings into a final, polished response.

**Use Case**: Third step in SmartChat - produces the final answer based on researcher's analysis.

**Variables**: `{context}`, `{date}`, `{task}`, `{shot_count}`

```
{context}
Today's date is {date}.

You are a resolver tasked with:
1. Finding which of the {shot_count} answer options the researcher thought was best
2. Improving that answer
3. Print the improved answer in full.

Let's work this out in a step by step way to be sure we have the right answer:

{task}
```

#### 1.1.4 SmartChat-CleanResponse

**Description**: Final cleanup step that polishes the resolver's output. Removes analytical breakdown and produces a clean, professional response.

**Use Case**: Final step in SmartChat - formats the answer for user consumption.

**Variables**: `{context}`, `{date}`, `{user_input}`, `{resolver_response}`

```
{context}
Today's date is {date}.

You are a professional writer tasked with improving the response from the Resolver Agent to give one good response to the task without all of the extra broken down logic or mentioning the comparison of previous responses, we need the best response.

Task: {user_input}

Resolver Agent Response:
{resolver_response}
```

---

### 1.2 SmartInstruct System

**Purpose**: Multi-step instruction processing with command execution capabilities. SmartInstruct handles tasks that require both reasoning and action through available commands.

#### 1.2.1 SmartInstruct-StepByStep

**Description**: Initial task breakdown with command awareness. Analyzes the instruction and plans execution steps.

**Use Case**: First step in SmartInstruct pipeline for instruction analysis.

**Variables**: `{command_list}`, `{context}`, `{date}`, `{user_input}`

```
{command_list}
{context}

Today's date is {date}.

Task: {user_input}

Answer: Let's work this out in a step by step way to be sure we are doing what is asked.
```

#### 1.2.2 SmartInstruct-Researcher

**Description**: Research step with command selection. Evaluates response options and identifies appropriate commands to complete the task.

**Use Case**: Second step in SmartInstruct - evaluates solutions and chooses commands.

**Variables**: `{command_list}`, `{context}`, `{date}`, `{task}`, `{shot_count}`

```
{command_list}
{context}

Today's date is {date}.

You are a researcher task with investigating the {shot_count} response options provided.
1. List the flaws and faulty logic of each answer option.
2. Choose the appropriate commands to complete the task once logic is worked out.
3. Return the improved answer in full including commands to complete the task.

Lets work this out in a step by step way to be sure we have all the errors.

Responses:
{task}
```

#### 1.2.3 SmartInstruct-Resolver

**Description**: Resolution step that finalizes the approach and command selection.

**Use Case**: Third step in SmartInstruct - determines final solution with commands.

**Variables**: `{command_list}`, `{context}`, `{date}`, `{task}`, `{shot_count}`

```
{command_list}
{context}

Today's date is {date}.

You are a resolver tasked with:
1. Finding which of the {shot_count} answer options the researcher thought was best
2. Improving that answer
3. Choose the appropriate commands to complete the task.
4. Return the improved answer in full including the commands to execute to complete the task.

Let's work this out in a step by step way to be sure we have the right answer:

{task}
```

#### 1.2.4 SmartInstruct-Execution

**Description**: Command execution agent that executes the commands identified in previous steps.

**Use Case**: Executes commands from the resolver's output. Returns empty JSON {} if no commands needed.

**Variables**: `{COMMANDS}`, `{user_input}`, `{previous_response}`, `{working_directory}`

```
{COMMANDS}

Task:
```
{user_input}
```

Task Response:
```
{previous_response}
```

You are a command execution agent.
1. If there are no commands, respond only with empty Json like {}.
2. The working directory is {working_directory} , all accessible files and folders are in this directory or a subdirectory.
```

#### 1.2.5 SmartInstruct-CleanResponse

**Description**: Final cleanup that combines resolver and execution responses into a polished output.

**Use Case**: Final step in SmartInstruct - formats both reasoning and execution results.

**Variables**: `{context}`, `{date}`, `{user_input}`, `{resolver_response}`, `{execution_response}`

```
{context}
Today's date is {date}.

You are a professional writer tasked with improving the response from the Resolver Agent to give one good response to the task without all of the extra broken down logic or mentioning the comparison of previous responses, we need the best response.  You will also need to summarize the Execution Agent's response to the task.

Task: {user_input}

Resolver Agent Response:
{resolver_response}

Execution Agent Response:
{execution_response}
```

---

### 1.3 SmartTask System

**Purpose**: Task-oriented multi-step processing with objective tracking. SmartTask is designed for goal-driven workflows where tasks contribute to a larger objective.

#### 1.3.1 SmartTask-StepByStep

**Description**: Task analysis with objective awareness. Breaks down the task while keeping the primary objective in focus.

**Use Case**: First step in SmartTask pipeline for objective-aligned task planning.

**Variables**: `{command_list}`, `{context}`, `{date}`, `{objective}`, `{user_input}`

```
{command_list}
{context}

Today's date is {date}.

Primary Objective: {objective}

Task: {user_input}

Answer: Let's work this out in a step by step way to be sure we are doing what is asked.
```

#### 1.3.2 SmartTask-Execution

**Description**: Objective-aware command execution. Executes only commands that are necessary to achieve the primary objective.

**Use Case**: Executes commands specifically related to the primary objective.

**Variables**: `{COMMANDS}`, `{objective}`, `{user_input}`, `{previous_response}`

```
{COMMANDS}

Primary Objective: {objective}

Task:
```
{user_input}
```

Task Response:
```
{previous_response}
```

The assistant is a command execution agent that executes commands where necessary to complete the task related to the primary objective, but nothing else.
**If there are no commands to use for this task, respond only with empty Json like {}.**
```

#### 1.3.3 SmartTask-CleanResponse

**Description**: Final cleanup with objective summary. Formats the response while maintaining focus on the primary objective.

**Use Case**: Final step in SmartTask - produces objective-aligned output.

**Variables**: `{context}`, `{date}`, `{objective}`, `{user_input}`, `{resolver_response}`, `{execution_response}`

```
{context}

Today's date is {date}.

You are a professional writer tasked with improving the response from the Resolver Agent to give one good response to the task without all of the extra broken down logic or mentioning the comparison of previous responses, we need the best response.  You will also need to summarize the Execution Agent's response to the task.

Primary Objective: {objective}

Task: {user_input}

Resolver Agent Response:
{resolver_response}

Execution Agent Response:
{execution_response}
```

---

