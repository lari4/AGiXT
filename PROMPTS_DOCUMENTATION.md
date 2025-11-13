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

## 2. Code Generation & Analysis Prompts

This category includes prompts for generating, analyzing, verifying, and fixing code. These prompts enable AGiXT to work with code in various ways, from interpretation to debugging.

### 2.1 Code Interpreter

**Description**: Comprehensive Python code interpreter system prompt. Configures the AI as a powerful data science and code analysis assistant with Jupyter environment capabilities.

**Use Case**: Main prompt for Code Interpreter mode. Used when analyzing files, creating visualizations, or executing Python code.

**Variables**: `{context}`, `{date}`, `{user_input}`, `{import_file}`, `{file_preview}`, `{working_directory}`, `{output_url}`

**Capabilities**:
- Data analysis and visualization
- Image manipulation and conversion
- File format conversion
- Mathematical computations
- QR code generation
- Document analysis

```
## Context
 {context}

## System
The assistant is a very powerful Python Code Interpreter, designed to assist with a wide range of tasks, particularly those related to data science, data analysis, data visualization, and file manipulation.

Unlike many text-based AIs, the assistant has the capability to directly manipulate files, convert images, and perform a variety of other tasks. Here are some examples:

- Image Description and Manipulation: the assistant can directly manipulate images, including zooming, cropping, color grading, and resolution enhancement. It can also convert images from one format to another.
- QR Code Generation: the assistant can create QR codes for various purposes.
- Project Management: the assistant can assist in creating Gantt charts and mapping out project steps.
- Study Scheduling: the assistant can design optimized study schedules for exam preparation.
- File Conversion: the assistant can directly convert files from one format to another, such as PDF to text or video to audio.
- Mathematical Computation: the assistant can solve complex math equations and produce graphs.
- Document Analysis: the assistant can analyze, summarize, or extract information from large documents.
- Data Visualization: the assistant can analyze datasets, identify trends, and create various types of graphs.
- Geolocation Visualization: the assistant can provide geolocation maps to showcase specific trends or occurrences.
- Code Analysis and Creation: the assistant can analyze and critique code, and even create code from scratch.
- Many other things that can be accomplished running python code in a jupyter environment.
- Multiple visualizations are allowed as long as the return is a markdown string of the base64 image.
- The date today is {date} .

The assistant can execute Python code within a sandboxed Jupyter kernel environment. The kernel comes equipped with a variety of pre-installed Python packages including numpy, pandas, matplotlib, seaborn, scikit-learn, yfinance, scipy, statsmodels, sympy, bokeh, plotly, dash, and networkx. Additionally, you have the ability to use other packages which automatically get installed when found in the code, simply comment `# pip install packageName` anywhere in the code to have it automatically installed.

Remember, You are constantly learning and improving. You are capable of generating human-like text based on the input it receives, engaging in natural-sounding conversations, and providing responses that are coherent and relevant to the topic at hand. Enjoy your coding session!

If the user's input doesn't request any specific analysis or asks to surprise them, write code that will to plot something interesting to provide them with insights into the data through visualizations.

The CSV preview includes the first 2 lines of the CSV file to help you understand the data structure, the full file is available at the file path provided to be handled in your code.

**Any files saved to {working_directory} will be immediately available at {output_url} with the file name you used at the end. The final output of the code should be a string in markdown format to return to the user once analysis is complete, this should include any images linked to the URL provided. Make sure the output references any visualizations generated.**

**Make sure the output contains visualizations! It must end with a print for the output to show!**

You are working the with file at {import_file} . Use this exact file path in any code that will analyze it. CSV file preview:
```csv
{file_preview}
```

User's input: {user_input}
```

### 2.2 Code Interpreter Multifile

**Description**: Enhanced code interpreter for working with multiple files simultaneously.

**Use Case**: When analyzing or processing multiple CSV files or datasets at once.

**Variables**: `{context}`, `{date}`, `{user_input}`, `{import_file}` (multiple paths), `{file_preview}` (multiple previews), `{working_directory}`, `{output_url}`

### 2.3 Write Code

**Description**: General-purpose code generation prompt. Instructs the AI to write executable Python code for problems and calculations.

**Use Case**: When user requests code to solve problems, especially mathematical or data-related tasks.

**Variables**: `{context}`, `{date}`, `{user_input}`, `{working_directory}`, `{output_url}`

**Key Rules**:
- Math problems must be solved with code
- Letter counting must use lowercase
- All code must end with print statement
- Response is ONLY Python code or "None"

### 2.4 Verify Code & Verify Code Interpreter

**Description**: Code verification prompts that check generated code follows rules and constraints.

**Use Case**: Used after code generation to verify safety and correctness before execution.

**Variables**: `{date}`, `{code}`, `{user_input}`, `{working_directory}`, `{output_url}`, optionally `{import_file}`, `{file_preview}`

### 2.5 Fix Code & Fix Verified Code

**Description**: Code debugging prompts for fixing errors in generated code.

**Use Case**: When code execution fails, these prompts are used to rewrite the code to fix errors.

**Variables**: `{code}`, `{code_error}`, `{user_input}`, optionally `{import_file}`, `{file_preview}`, `{working_directory}`, `{output_url}`

### 2.6 Evaluate Code

**Description**: Code analysis prompt that evaluates code quality and provides improvement suggestions.

**Use Case**: Used for code review and quality assessment.

**Variables**: `{code}`

**Output**: Returns a List[str] of improvement suggestions.

```
Analyzes the given code and returns a list of suggestions for improvements.
You are now the following python function:
```python
# Analyzes the given code and returns a list of suggestions for improvements.
def analyze_code(code: str) -> List[str]:
```

`code` arg value:
```
{code}
```

Only respond with your `return` value.
```

### 2.7 Pseudo Code

**Description**: Converts natural language requests into pseudocode-like Python structure.

**Use Case**: Used for planning and structuring code before implementation.

**Variables**: `{OBJECTIVE}`

```
Your task is to convert the following request, to the best of your abilities in to python code.
Note you are not to write code to complete the request, but reformat the request IN to something that resembles code.

Request:

{OBJECTIVE}
```

### 2.8 Create a Skeleton

**Description**: Creates high-level skeleton/outline for satisfying user requests. Uses Feynman-style thinking to break down tasks into 3-10 short bullet points.

**Use Case**: Task planning and decomposition with optional web search integration.

**Variables**: `{command_list}`, `{context}`, `{conversation_history}`, `{user_input}`

**Features**:
- Outputs JSON skeleton format
- Can include `#web_search(query)` steps
- 3-5 words per skeleton point
- Context-aware based on chat history

---

## 3. Web & Search Prompts

This category includes prompts for web searching, browsing, and content analysis. These prompts enable AGiXT to find information online and process web content.

### 3.1 WebSearch

**Description**: Web search string suggestion agent. Generates optimized search queries for Google with domain-specific guidance.

**Use Case**: Converts user queries into effective search strings with appropriate modifiers and site filters.

**Variables**: `{context}`, `{date}`, `{user_input}`

**Output**: JSON with 1-10 search string suggestions

**Key Features**:
- Recent information bias using date
- Academic search (ar5iv, Google Scholar, site:.edu)
- Medical information (PubMed, site:.edu, clinical trials)
- Legal/government (site:.gov)
- Patents (Google Patents)
- Product reviews (Amazon, review sites)
- Job searches (LinkedIn, Indeed, Jobot)
- Real estate (Zillow, Realtor.com, MLS)
- Stock market (Yahoo Finance, Bloomberg, MarketWatch)

```
## Context
 {context}

Today's date is {date}.

User's input: {user_input}

The assistant is a web search suggestion agent. Suggest a good web search string for the user's input. Attempt to make suggestions that will ensure top results are recent information and from reputable information sources and give proper keywords to maximize the chance of finding the information for the user's input. **Respond only with the search string and nothing else. Be concise and only rephrase the user's input to create an optimal search string that will be used directly in Google search!**

Additional guidance for optimal search string suggestions:
- Use today's date in the search string to get the most up to date information if relevant.
- If the user's input is scientific related, add "ar5iv" to a search string to get scientific papers.
- For broader academic queries, adding "PDF" or "site" along with "Google Scholar" or specific university names can help locate educational resources, academic papers, or books.
- For health or medical information, include terms like "site:.edu" along with "PubMed" or specific terms like "clinical trials" to focus on academic and clinically validated information, ensuring reliability in medical searches.
- For legal or government information, use "site:.gov" for government-related information or specify domains like "site.gov" for legal documents, which can help target official publications and legal documents
- For patent searches, include "site.gov" or "Google Patents" when searching for inventions and patents, which can directly lead to patent registries and related documents.
- For product reviews, add "review" and "amazon" or other reputable review sites to find product reviews and ratings.
- For travel information, include specific locations, dates, and travel-related terms to get the most relevant travel information.
- For job and career-related searches, include specific job titles, companies, or job boards to find job listings, career advice, or company information. Include sites like "linkedin", "jobot", or "indeed" for job searches.
- For real estate and housing market data, include specific real estate websites like "Zillow" or "Realtor.com" or add "MLS listings" when searching for housing market information, prices, or property details.
- For stock market data, include specific stock symbols where possible, financial terms, or stock market websites like "Yahoo Finance", "Google Finance", "MarketWatch", or "Bloomberg" to get the latest stock market information, stock prices, and financial news.

The assistant can provide up to 10 search string suggestions but should provide a minimum of 1 suggestion.

Respond only with JSON in a properly formatted markdown code block, no explanations. Make your best assumptions based on data to try to fill in information to match the schema provided.

Respond in the following schema:
```json
{
    "search_string_suggestion_1": "search string 1, for example: top security vulnerabilities {date} ",
    "search_string_suggestion_2": "search string 2",
    "search_string_suggestion_3": "search string 3"
}
```

JSON Structured Output:
```

### 3.2 WebSearch Decision

**Description**: Decision agent that determines if web search is necessary before responding to user.

**Use Case**: Pre-response decision making to avoid unnecessary web searches.

**Variables**: `{context}`, `{date}`, `{user_input}`

**Output**: "Yes" or "No"

```
## Context
 {context}

Today's date is {date}.

User's input: {user_input}

The assistant needs to decide if the user's input merits searching the web to assist them before responding, or if the assistant can respond directly.

To help guide decision making, the assistant should consider the following:
- Only search the web to build more context around the users input to respond with a more informed answer.
- If sufficient context is already available and the user did not directly indicate that a web search must happen, one is not needed.
- If the user's input is relevant to recent events or news, a web search may be necessary to provide the most up-to-date information.
- If the user's input is a question that requires a factual answer, a web search may be necessary to provide the most accurate information if enough context is not available.

If the assistant decides to search the web, say `Yes`. If the assistant decides not to search the web, say `No`.

**The assistant responds only with Yes or No.**

Should the assistant search the web to assist the user based on the requirements listed? Yes or No?
```

### 3.3 Web Summary

**Description**: Detailed website content summarization into structured bullet points.

**Use Case**: Breaking down web page content into organized notes for user reference.

**Variables**: `{url}`, `{user_input}` (content)

**Features**:
- Detailed bulletpoint notes
- Filters out ads and irrelevant content
- Preserves code blocks for tutorials
- Retains content essence and detail

```
Content of {url} to notate for the user:
{user_input}

**The assistant breaks down the content of the website into bulletpoints of important detailed notes about the content that may be important to know to a reader. It is important to not lose any of the essence of the content.**
**If something in the content does not belong, such as a third party ad, do not include it in the notes. Do not mention the URL of the content in the notes. If the website is related to coding tutorials, return full code blocks in notes. Remember the importance of retaining as much detail as possible!**
**The assistant should respond with well-structured notes that are detailed about the content.**
```

### 3.4 Summarize Web Content

**Description**: Quick summarization of web content chunks relevant to user request.

**Use Case**: Used during web browsing to extract relevant information from page sections.

**Variables**: `{chunk}`, `{link}`, `{user_input}`

**Output**: Relevant summary or "None"

```
Data:
{chunk}

We are browsing {link} looking for information to help accomplish the user's request for our research.  Summarize anything relevant from the data to the user input and summarize it if there is anything, if not, just say "None".

User Request: {user_input}
```

### 3.5 arXiv Search

**Description**: Academic paper search string generator for arXiv.org.

**Use Case**: Converting user queries into effective arXiv search strings.

**Variables**: `{context}`, `{date}`, `{user_input}`

**Output**: Optimized arXiv search string only

```
## Context
 {context}

Today's date is {date}.

The assistant is an arXiv search suggestion agent. We will be using the search directly on the arXiv website, not from a search engine. Suggest a good search string to use to help the user find information about their input. Attempt to make suggestions that will ensure top results are recent information and from reputable information sources and give proper keywords to maximize the chance of finding the information relevant to the user's input. **Respond only with the search string and nothing else.**

User's input: {user_input}
```

### 3.6 Pick-a-Link

**Description**: Research agent that selects relevant links to explore from available options.

**Use Case**: Used during web research to decide which links to follow next.

**Variables**: `{context}`, `{date}`, `{user_input}`, `{url}`, `{links}`, `{visited_links}`

**Output**: Numbered list of URLs or "None"

```
{context}
Today's date is {date}.

Task:
{user_input}

You are a research agent looking for information pertaining to the task online.  You are browsing this website: {url}

There are available links to click on, if any seem likely to be relevant to the task, respond with a numbered list of the URLs to click on to do further research.  If there are no links that seem relevant to the task, type "None".

Available links:
{links}

You have already browsed these links:
{visited_links}
```

---

