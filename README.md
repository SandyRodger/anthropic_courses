## [Introduction of Agent Skills](https://anthropic.skilljar.com/introduction-to-agent-skills)

### [What are skills?](https://anthropic.skilljar.com/introduction-to-agent-skills/434525)
  - Skills are folders of instructions that Claude Code can discover and use to handle tasks more accurately.
  - Skills just for you go here:
    - `~/.claude/skills`
  - Project skills go here:
    - `.claude/skills`
  - Claude uses the description to match skills to requests.
  - Skills load when Claude recognises the context matches the description.
  - `CLAUDE.md` loads into every conversation.
  - slash commands have to be called.
  - SO the file tree could be something like:
  - .`claude

  <img width="120" height="313" alt="Screenshot 2026-07-02 at 14 51 41" src="https://github.com/user-attachments/assets/4ad0626a-283b-4553-993c-6f1e01776d94" />
/skills/pr-review/SKILL.md`

- front matter could be like:

```
---
name: pr-review
description: Reviews pull requests for code quality. Use when reviewing PRs or checking code changes.
---
```

- I then made `test-skill` in `/Users/sandyboy/Desktop/All/projects/01_mcp/01_gym`
- also `qs-summary` in `/Users/sandyboy/Desktop/apps/09_QS/.claude/skills/qs-summary`

### [Creating your first skill](https://anthropic.skilljar.com/introduction-to-agent-skills/434527)



### Configuration and multi-file skills
### Skills vs. other Claude Code features
### Sharing skills
### Troubleshooting skills

## [Building with the claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

###  Introduction 
### Welcome to the course
###  Anthropic overview 
### Overview of Claude models
###  Accessing Claude with the API 
### Accessing the API
### Getting an API key
### Making a request
### Multi-Turn conversations
### Chat exercise
### System prompts
### System prompts exercise
### Temperature
### Course satisfaction survey
### Response streaming
### Structured data
### Structured data exercise
### Quiz on accessing Claude with the API
###  Prompt evaluation 
### Prompt evaluation
### A typical eval workflow
### Generating test datasets
### Running the eval
### Model based grading
### Code based grading
### Exercise on prompt evals
### Quiz on prompt evaluation
###  Prompt engineering techniques 
### Prompt engineering
### Being clear and direct
### Being specific
### Structure with XML tags
### Providing examples
### Exercise on prompting
### Quiz on prompt engineering techniques
###  Tool use with Claude 
### Introducing tool use
### Project overview
### Tool functions
### Tool schemas
### Handling message blocks
### Sending tool results
### Multi-turn conversations with tools
### Implementing multiple turns
### Using multiple tools
### Fine grained tool calling
### The text edit tool
### The web search tool
### Quiz on tool use with Claude
###  RAG and Agentic Search 
### Introducing Retrieval Augmented Generation
### Text chunking strategies
### Text embeddings
### The full RAG flow
### Implementing the RAG flow
### BM25 lexical search
### A Multi-Index RAG pipeline
###  Features of Claude 
### Extended thinking
### Image support
### PDF support
### Citations
### Prompt caching
### Rules of prompt caching
### Prompt caching in action
### Code execution and the Files API
### Quiz on features of Claude
###  Model Context Protocol 
### Introducing MCP
### MCP clients
### Project setup
### Defining tools with MCP
### The server inspector
### Implementing a client
### Defining resources
### Accessing resources
### Defining prompts
### Prompts in the client
### MCP review
### Quiz on Model Context Protocol
###  Anthropic apps - Claude Code and computer use 
### Anthropic apps
### Claude Code setup
### Claude Code in action
### Enhancements with MCP servers
###  Agents and workflows 
### Agents and workflows
### Parallelization workflows
### Chaining workflows
### Routing workflows
### Agents and tools
### Environment inspection
### Workflows vs agents
### Quiz on Agents and Workflows
###  Final assessment 
### Final Assessment
###  Wrapping up! 
### Course Wrap Up

## [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol)

### Curriculum
### Course Overview
###  Introduction 
### Welcome to the course
### Introducing MCP
### MCP clients
###  Hands-on with MCP servers 
### Project setup
### Defining tools with MCP
### The server inspector
### Course satisfaction survey
###  Connecting with MCP clients 
### Implementing a client
### Defining resources
### Accessing resources
### Defining prompts
### Prompts in the client
###  Assessment and wrap Up 
### Final assessment on MCP
### MCP review

## [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action)

###  What is Claude Code? 
### Introduction
### What is a coding assistant?
### Claude Code in action
###  Getting hands on 
### Claude Code setup
### Project setup
### Adding context
### Making changes
### Course satisfaction survey
### Controlling context
### Custom commands
### MCP servers with Claude Code
### Github integration
###  Hooks and the SDK 
### Introducing hooks
### Defining hooks
### Implementing a hook
### Gotchas around hooks
### Useful hooks!
### Another useful hook
### The Claude Code SDK
###  Wrapping up 
### Quiz on Claude Code
### Summary and next steps

## Overview

|course| 1st pass | 2nd pass | 3rd pass
|:-:|:-:|:-:|:-:|
|Intro to Agent Skills|29/6/26|||
|Building with the claude API|29/6/26|||
|Intro to model context|12/6/26|||
|Claude Code in Action|29/6/26|||
