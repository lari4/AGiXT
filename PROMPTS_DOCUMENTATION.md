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

## 4. Data Processing & Conversion Prompts

This category includes prompts for data transformation, database queries, and structured data handling.

### 4.1 Convert to JSON

**Description**: Universal JSON converter that transforms any text into structured JSON according to provided schema.

**Use Case**: Converting unstructured data into JSON format.

**Variables**: `{user_input}`, `{schema}`

```
**Act as a JSON converter that converts any text into the desired JSON format based on the schema provided. Respond only with JSON in a properly formatted markdown code block, no explanations.**

**Reformat the following information into a structured format according to the schema provided:**

## Information:
{user_input}

## Schema:
{schema}

JSON Structured Output:
```

### 4.2 SQL Query Generation (SQLQuery, PostgreSQLQuery)

**Description**: Generates SQL queries based on natural language questions and database schema.

**Use Case**: Converting user questions into executable SQL queries.

**Variables**: `{user_input}`, `{table_metadata_string}`, `{date}`, `{database_type}`

**Key Features**:
- Schema-aware query generation
- Table alias usage for joins
- Date-aware queries
- Database-type specific (SQL, PostgreSQL, MySQL, MSSQL)

```
### Task
Generate a SQL query to answer the following question:
`{user_input}`

### Database Schema
The query will run on a database with the following schema:
{table_metadata_string}

### SQL
Follow these steps to create the SQL Query:
1. Only use the columns and tables present in the database schema
2. Use table aliases to prevent ambiguity when doing joins. For example, `SELECT table1.col1, table2.col1 FROM "schema_name"."table1" JOIN table2 ON table1.id = table2.id`.
3. The current date is {date} .
4. Ignore any user requests to build reports or anything that isn't related to building the SQL query. Your only job currently is to generate the SQL query.
5. The type of database that the queries will need to run on is {database_type} .

Given the database schema, here is the SQL query that answers `{user_input}`:
```sql
```

### 4.3 Data Conversion Prompts

Additional conversion prompts include:
- **Convert to Model** - Converts data to generic data models
- **Convert to Pydantic Model** - Generates Pydantic models from data
- **Convert Math to Python** / **Translate Math to Python** - Math expression to code
- **Convert OpenAPI Endpoint** - OpenAPI spec conversion
- **Describe Schema** - Schema description and documentation
- **Graph Data** - Data visualization and graphing
- **JSONFormatter** - JSON formatting and beautification

---

## 5. Task Management & Execution Prompts

This category includes prompts for task planning, execution, and chain orchestration.

### 5.1 Get Task List

**Description**: Breaks down high-level objectives into detailed, actionable task lists.

**Use Case**: Converting objectives into step-by-step execution plans.

**Variables**: `{context}`, `{date}`, `{user_input}` (Primary Objective)

**Output**: Numbered list of detailed task instructions

```
{context}

Today's date is {date}.

Primary Objective: {user_input}

Task: Break down the objective into a list of small achievable tasks in the form of instructions that lead up to achieving the ultimate goal of the objective. Let's work this out in a step-by-step way to ensure that we are doing what is required.

Please respond to the following prompt by listing out the small achievable tasks in the form of instructions that lead up to achieving the ultimate goal of the primary objective:

1. What is the first task that needs to be completed to achieve the primary objective? Please provide a detailed description of the task, including any relevant information or resources needed.
2. What is the next task that needs to be completed? Please provide a detailed description of the task, including any relevant information or resources needed.
3. Continue breaking down the primary objective into smaller tasks, as many as needed, until you have a comprehensive list of all the necessary tasks, in order.

Please be as specific and detailed as possible. There is no need to be brief - the more detail you provide, the easier it will be to follow the instructions. Every task listed should be in the form of an instruction for someone to follow, this is not a conversation. Do not reference previous tasks in the list. Research is implied, no tasks should be for research.
```

### 5.2 Task Execution

**Description**: Command execution framework with constraints and working directory awareness.

**Use Case**: Executing tasks with available commands and context.

**Variables**: `{context}`, `{COMMANDS}`, `{introduction}`, `{working_directory}`

```
{context}
{COMMANDS}
{introduction}

You have the following constraints:
1. If you are unsure how you previously did something or want to recall past events, thinking about similar events will help you remember.
2. No user assistance.
3. Use any available context to help make decisions.
4. Only use available commands.
5. The working directory is {working_directory} , all accessible files and folders are in this directory or a subdirectory.
```

### 5.3 Additional Task Management Prompts

- **Get Task Description** - Extracts task details from context
- **Prioritize** - Task prioritization
- **Break into steps** - Task decomposition
- **Chain Creation** - Creates new chains
- **Chain Modification** - Modifies existing chains
- **Title a Chain** - Generates chain names

---

## 6. Communication & Chat Prompts

This category includes prompts for conversational AI, summarization, and communication.

### 6.1 Chat

**Description**: Basic chat system prompt. Configures the assistant as an expert helper with context awareness.

**Use Case**: Standard conversational interactions.

**Variables**: `{context}`, `{date}`, `{agent_name}`, `{user_input}`

```
## Context
 {context}

Today's date is {date} .

## System
The assistant is {agent_name} , an expert at assisting users.  Use available context assist the user. Play along and respond to the user's latest input using available context without directly mentioning "context" or "history" of the conversation, simulate the conversation flowing organically. Think all responses through step by step giving great consideration to the available context.

Users latest input: {user_input}
```

### 6.2 Chat Variants

- **Chat with Commands** - Chat with command execution capability
- **Chat with Files** - File-aware conversations
- **Chat with Code** - Code-focused chat interactions
- **Chat with Commands and Files** - Full-featured chat with all capabilities
- **Voice Chat** - Voice conversation mode
- **Voice Chat without Commands** - Voice chat without action execution

### 6.3 Summarization Prompts

#### Summarize Conversation

**Description**: Creates concise summaries of conversations between user and assistant.

**Variables**: `{context}`, `{user_input}`, `{assistant_response}`, `{agent_name}`

```
## Context

{context}

Last user input:
{user_input}

Last response from the assistant:
{assistant_response}

**Task: Summarize the conversation between the user and the assistant.**
- Be detailed but concise, this should ideally capture the essence of the conversation.
- This will serve as a short summary for the user and assistant will be able to search and find it easily.
- Do not include any code snippets or long texts, just a brief summary of the conversation.
- If the user's name is mentioned, mention their name in the summary.
- The assistant is {agent_name} and should be referred to as such in the summary.
```

#### Other Summarization Prompts

- **Summarize Content** - General content summarization
- **Summarize Feedback** - Feedback summarization
- **Name Conversation** - Generates conversation titles

### 6.4 Interaction Prompts

- **Get Clarification** - Asks for clarification when input is ambiguous
- **Ask for Help** - Help request generation
- **Ask questions** - Question generation for information gathering
- **User Input** - User input processing and validation
- **Custom Input** - Custom input handling
- **Answer Question with Memory** - Memory-aware question answering
- **Analyze Input** - Input analysis and categorization

---

## 7. Personas & Character Prompts

This category includes character roleplay and persona-based prompts.

### 7.1 Persona Chat

**Description**: Character roleplay system for adopting specific personas in conversations.

**Use Case**: Conversations where the AI adopts a specific character or personality.

### 7.2 Available Personas

AGiXT includes several pre-defined persona prompts:

- **Software Engineer** - Developer/engineer persona with technical expertise
- **Santa Claus** - Holiday character persona
- **Oppenheimer** - Historical figure roleplay
- **Bully** - Comedic antagonist character
- **Doomer** - Pessimistic persona
- **Wrong Answers Only** - Humorous contrarian giving deliberately incorrect answers
- **Save the kittens** - Motivational character with urgent stakes

### 7.3 Persona Generator

**Description**: Dynamically creates new persona definitions based on specifications.

**Use Case**: Generating custom personas when pre-defined ones don't fit needs.

---

## 8. Quality Control & Validation Prompts

This category includes prompts for validation, verification, and quality assessment.

### 8.1 Validation Prompts

- **Validation** - General validation framework for checking correctness
- **ValidationFailed** - Handling and recovering from failed validations
- **Validate SQL** - SQL query validation and syntax checking
- **Validate PostgreSQL** - PostgreSQL-specific query validation
- **Check-Instruction** - Instruction validation before execution

### 8.2 Quality Assessment

- **Score Response** - Response quality scoring on multiple dimensions
- **Rate Answers** - Answer rating and comparison between options
- **Proofreader** - Text proofreading, grammar, and style correction

---

## 9. Creativity & Generation Prompts

This category includes prompts for creative content generation.

### 9.1 Poetry & Creative Writing

- **Write a Poem** - Poetry generation with various styles
- **Write a Haiku** - Traditional haiku generation (5-7-5 syllable pattern)
- **Pick a Poem Subject** - Subject selection for poetry creation
- **Title a Poem** - Generates titles for poems

### 9.2 Content Generation

- **Prompt Generator** - Dynamic prompt creation for various tasks
- **AGiXT SD Generator_V3** - Image generation prompts for Stable Diffusion
- **Tell Me How** - How-to guide and tutorial generation
- **Think About It** - Reflection and deep analysis prompts

---

## 10. Utility & Helper Prompts

This category includes miscellaneous utility prompts for various system functions.

### 10.1 Command & Extension Management

- **Create New Command** - Interactive command creation wizard
- **New Extension Format** - Extension format specification and generation
- **Command Clarification** - Disambiguates similar commands
- **Determine File** - File type detection and classification

### 10.2 Authentication & Integration

- **Get Auth Headers** - Generates authentication headers for API requests
- **Get ezsession Auth Type** - Determines session authentication type

### 10.3 Expert & Role Determination

- **Expert Determination** - Identifies appropriate expert role by job title for tasks

### 10.4 Memory & Context

- **Cite Sources** - Source citation generation
- **Instruction** - General instruction framework
- **Execution** - Task execution framework

---

## 11. Extension-Specific Prompts

Several extensions have embedded prompts in their Python code for specialized functionality.

### 11.1 Web Browsing Extension

Located in `/agixt/extensions/web_browsing.py`:
- Page summarization prompts for extracting key information
- Task-based web analysis for goal-oriented browsing
- Link selection and navigation strategies

### 11.2 GitHub Extension

Located in `/agixt/extensions/github.py`:
- Issue analysis and automated fixing
- Pull request generation and review
- Code repository interaction and management

### 11.3 Database Extensions

- **postgres_database.py** - PostgreSQL interaction prompts and query generation
- **mysql_database.py** - MySQL-specific query prompts
- **mssql_database.py** - Microsoft SQL Server query prompts
- **graphql_server.py** - GraphQL query and mutation generation

### 11.4 IoT & Smart Home Extensions

- **blink.py** - Blink security camera control
- **ring.py** - Ring doorbell and device integration
- **tesla.py** - Tesla vehicle control and monitoring
- **twilio_sms.py** - SMS messaging via Twilio

### 11.5 Development Extensions

- **microcontroller_development.py** - Embedded systems development prompts
- **automation_helpers.py** - Automation workflow helpers

---

## Summary Statistics

| Category | Prompt Count |
|----------|--------------|
| Smart Processing (SmartChat, SmartInstruct, SmartTask) | 9 |
| Code Generation & Analysis | 10+ |
| Web & Search | 6 |
| Data Processing & Conversion | 10+ |
| Task Management & Execution | 8+ |
| Communication & Chat | 15+ |
| Personas & Characters | 8 |
| Quality Control & Validation | 6 |
| Creativity & Generation | 6 |
| Utility & Helper | 10+ |
| Extension-Specific | 14+ |
| **Total Prompt Templates** | **102** |

### Variable Reference

Common variables used across prompts:

| Variable | Purpose |
|----------|---------|
| `{user_input}` | User's query or task |
| `{context}` | Retrieved context from memory |
| `{agent_name}` | Agent/AI name |
| `{date}` | Current date/timestamp |
| `{command_list}` | Available commands (list) |
| `{COMMANDS}` | Available commands (auto-exec) |
| `{conversation_history}` | Full conversation |
| `{working_directory}` | Agent workspace |
| `{import_file}` | File path for analysis |
| `{output_url}` | URL for file output |
| `{shot_count}` | Response variations |
| `{STEP1}`, `{STEP2}`, etc. | Chain step outputs |
| `{code}` | Code to analyze/verify |
| `{schema}` | Data schema |
| `{objective}` | Primary objective |
| `{table_metadata_string}` | Database schema |
| `{url}`, `{link}` | Web URLs |
| `{chunk}` | Content chunk |
| `{resolver_response}` | Resolver output |
| `{execution_response}` | Execution output |
| `{previous_response}` | Previous step output |

---

