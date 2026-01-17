# Antigravity Gemini Skills

A collection of Claude Code skill exports for the Antigravity environment. These skills extend Claude with specialized capabilities, expert personas, and pre-configured workflows for everything from frontend development to deployment automation.

## What This Is

This repository contains 50+ skills exported from Claude Code plugins. Think of skills as specialized modes that make Claude better at specific tasks. Instead of explaining what you want Claude to do in a long prompt every time, you can just invoke a skill with a slash command and Claude will adopt the right mindset, tools, and workflows for the job.

These skills are built for Claude Code running in the Antigravity environment, which combines Gemini's capabilities with Claude's reasoning. Each skill is a YAML+Markdown file that defines how Claude should behave, what tools it should use, which MCP servers to integrate with, and what expert personas to activate.

## Why This Exists

Working with Claude Code is powerful, but context-switching between different types of work is hard. A backend developer thinks differently than a frontend developer, who thinks differently than a deployment engineer. You don't want the same general-purpose assistant for every task—you want an expert who knows the domain.

These skills solve that problem. They're pre-configured expert personas with battle-tested workflows. Need to implement a React component? Use `/implement` and Claude activates frontend-specific personas, integrates with the right MCP servers, and follows React best practices. Need to debug something? Use `/troubleshoot` and get systematic debugging workflows instead of random guesses.

The result: less prompt engineering, more getting stuff done.

## How to Use

Skills use Claude Code's slash-command syntax:

```bash
/[skill-name] [args] [--flags]
```

Simple examples:

```bash
# Quick brainstorming session
/brainstorm "new feature idea" --depth deep

# Implement a component with tests
/implement LoginComponent --type component --framework react --with-tests

# Review code with security focus
/review src/components/PaymentForm.tsx --focus security

# Complete workflow: lint, build, commit, push
/finalize "feat: add payment form"
```

Each skill has its own documentation in its `SKILL.md` file with detailed usage examples, available arguments, and integration details. Skills automatically activate relevant expert personas based on what you're working on—you don't need to micromanage them.

Some skills are "Wave-Enabled," meaning they can orchestrate multiple agents in parallel for complex operations. Others integrate with MCP servers like Sequential (structured thinking), Context7 (framework docs), Playwright (browser automation), and Banana (UI generation).

## Available Skills

### Development & Implementation

- **implement** - Feature and code implementation with auto-persona activation
- **frontend-developer** - React/Vue/Angular specialist
- **backend-developer** - Node.js/Python/Go API development
- **fullstack-developer** - End-to-end development
- **mobile-developer** - Mobile app development
- **nextjs-developer** - Next.js-specific development
- **angular-architect** - Angular application architecture
- **vue-expert** - Vue 3 with Composition API
- **python-pro** - Python expertise
- **typescript-pro** - TypeScript mastery
- **rust-engineer** - Rust development
- **sql-pro** - Database and SQL work
- **cli-developer** - CLI tool creation
- **websocket-engineer** - Real-time communication

### Architecture & Design

- **api-designer** - REST/GraphQL API design
- **microservices-architect** - Distributed systems architecture
- **ui-designer** - Interface design
- **ui-ux-designer** - User experience design

### Workflow & Automation

- **git** - Git operations and workflows
- **git-workflow-manager** - Branch strategy and automation
- **finalize** - Complete workflow (docs → lint → build → commit → push)
- **deployment-engineer** - CI/CD and container orchestration
- **build-engineer** - Build systems and optimization

### Code Quality & Maintenance

- **review** - Comprehensive code review with quality metrics (Wave-Enabled)
- **cleanup** - Code cleanup and dead code removal
- **refactoring-specialist** - Code refactoring expert
- **troubleshoot** - Systematic debugging and issue resolution

### Documentation & Knowledge

- **document** - Component and feature documentation
- **documentation-engineer** - Technical documentation specialist
- **update-docs** - Sync documentation with implementation
- **add-changelog** - Maintain changelog following Keep a Changelog format
- **knowledge-synthesizer** - Extract and organize insights

### Planning & Analysis

- **brainstorm** - Structured idea generation (Wave-Enabled)
- **research-analyst** - Thorough research and analysis
- **data-researcher** - Data analysis and insights
- **market-researcher** - Market analysis
- **competitive-analyst** - Competitive intelligence
- **trend-analyst** - Trend identification
- **search-specialist** - Advanced search and discovery

### Coordination & Organization

- **multi-agent-coordinator** - Orchestrate complex workflows
- **agent-organizer** - Manage agent interactions
- **task-distributor** - Distribute work across agents
- **context-manager** - Context and state management

### Content & Communication

- **content-marketer** - Marketing content creation
- **seo-specialist** - SEO optimization
- **prompt-engineer** - Prompt optimization and engineering

### Special Purpose

- **mcp-expert** - MCP server configuration and integration

## Repository Structure

```
antigravity-gemini-skills/
├── skills/
│   ├── implement/
│   │   └── SKILL.md
│   ├── brainstorm/
│   │   └── SKILL.md
│   ├── [other-skills]/
│   │   └── SKILL.md
│   └── index.md
└── README.md
```

Each skill lives in its own directory under `skills/`. The `SKILL.md` file contains the full skill definition with YAML frontmatter (metadata, allowed tools, description) and Markdown content (usage, examples, execution workflow).

Check individual `SKILL.md` files for detailed documentation on each skill's capabilities, arguments, personas, and MCP integrations.

## Key Features

**Auto-Persona Activation**: Skills automatically activate relevant expert personas based on context. Implementing a login component? The frontend persona activates. Working on authentication? The security persona kicks in. You get the right expertise without having to ask for it.

**MCP Integration**: Skills leverage Model Context Protocol servers for enhanced capabilities:
- **Sequential** - Structured thinking and systematic workflows
- **Context7** - Framework documentation and best practices
- **Playwright** - E2E testing and browser automation
- **Banana** - UI component generation

**Wave-Enabled Skills**: Some skills like `/brainstorm` and `/review` support multi-stage orchestration where multiple agents work in parallel, then synthesize their results. This gives you compound intelligence for complex operations.

**Claude Code Tools**: Deep integration with Read, Write, Grep, Glob, and Bash tools for efficient codebase operations.

**Slash-Command Syntax**: Familiar, discoverable interface. Just type `/` and the skill name.

**Modular Design**: Each skill is self-contained and well-documented. Mix and match as needed.

## Examples in Action

### Starting a New Feature

```bash
# Plan it out first
/brainstorm "user authentication system" --depth comprehensive --export ./auth-plan.md

# Implement with tests and docs
/implement user-authentication --type feature --with-tests --documentation
```

### Full Development Workflow

```bash
# Build the component
/implement PaymentForm --type component --framework react

# Review for security issues
/review src/components/PaymentForm.tsx --focus security

# Complete the workflow: docs, lint, build, commit, push
/finalize "feat: add payment form component"
```

### Debugging and Fixing

```bash
# Systematic debugging
/troubleshoot "build failing with TypeScript errors" --trace --fix
```

### Multi-Agent Coordination

```bash
# Coordinate multiple agents for complex features
/implement user-dashboard --agents frontend,backend,test,docs
```

### Code Quality and Maintenance

```bash
# Clean up dead code
/cleanup --type code --aggressive

# Refactor for better structure
/refactoring-specialist src/services/auth.ts
```

## Technical Details

**Skill File Format**: Each skill uses YAML frontmatter for metadata (name, description, allowed tools) followed by Markdown content describing usage, personas, execution workflow, and examples.

**Tool Integration**: Skills declare which Claude Code tools they use (Read, Write, Edit, Grep, Glob, Bash). This ensures Claude has the right permissions and context for each task.

**MCP Protocol**: Skills integrate with external services via the Model Context Protocol. This allows them to access structured thinking tools, documentation APIs, browser automation, and more.

**Persona System**: Skills activate contextual personas (Architect, Security, Mentor, Analyzer, etc.) based on what you're doing. A skill might activate multiple personas throughout its execution as the context changes.

## Contributing

This is a curated collection of Claude Code skill exports. Each skill has been tested and documented for use in the Antigravity environment.

If you want to modify a skill, edit its `SKILL.md` file. The YAML frontmatter controls metadata and tool permissions, while the Markdown content defines behavior and workflows.

## Sources

These skills are exported from various Claude Code plugins and compiled for use in the Antigravity environment. Original sources:

- **Claude Code** - Official CLI tool by Anthropic
  GitHub: [https://github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)
  Documentation: [https://code.claude.com/docs](https://code.claude.com/docs)

- **Claude Code Plugins** - Community and official plugins that extend Claude Code's capabilities. Skills in this repository are exported from various plugins including development tools, workflow automation, and specialized domain experts.

- **Antigravity Environment** - Enhanced environment combining Gemini capabilities with Claude's reasoning for advanced skill orchestration and multi-agent workflows.

For the most up-to-date information on Claude Code and its plugin ecosystem, visit the official documentation and GitHub repository linked above.
