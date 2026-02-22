---
theme: default
background: https://images.unsplash.com/photo-1555066931-4365d14bab8c?w=1920
class: text-center
highlighter: shiki
lineNumbers: true
info: |
  ## Rules, Commands and Skills for Agentic IDE
  Understanding how to work with AI-powered development environments
drawings:
  persist: false
transition: slide-left
title: Rules, Commands and Skills for Agentic IDE
mdc: true
---

# Rules, Commands and Skills
## for Agentic IDE

AI-Powered Development Environments

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space for next page <carbon:arrow-right class="inline"/>
  </span>
</div>

---
transition: fade-out
---

# What is an Agentic IDE?

An **Agentic IDE** is an AI-powered development environment where an autonomous agent assists with:

<v-clicks>

- 📝 **Code Generation** - Writing and editing code intelligently
- 🔍 **Code Analysis** - Understanding existing codebases
- 🐛 **Debugging** - Identifying and fixing issues
- 🏗️ **Refactoring** - Improving code structure
- 📚 **Documentation** - Generating docs and explanations
- 🧪 **Testing** - Creating and running tests

</v-clicks>

<br>

<v-click>

### Examples
- Claude Code (Anthropic)
- GitHub Copilot Workspace
- Cursor IDE
- Aider

</v-click>

---
transition: slide-up
layout: two-cols
---

# Core Principles

The foundation of agentic IDEs

<v-clicks>

## 🎯 Autonomy
Agents work independently with minimal supervision

## 🔄 Iteration
Continuous improvement through feedback loops

## 🛡️ Safety
Built-in guardrails and verification

## 🤝 Collaboration
Human-AI partnership

</v-clicks>

::right::

<v-click>

## Key Benefits

```mermaid
graph TD
    A[Agentic IDE] --> B[Speed]
    A --> C[Quality]
    A --> D[Learning]
    A --> E[Automation]
    B --> F[Faster Development]
    C --> G[Better Code]
    D --> H[Knowledge Transfer]
    E --> I[Reduced Toil]
```

</v-click>

---
layout: center
class: text-center
---

# Part 1: Rules
## Governing Agent Behavior

---

# Rules: The Agent's Operating System

Rules define how agents interact with your codebase and make decisions.

<v-clicks>

## 1. Safety Rules
- Never execute destructive commands without confirmation
- Avoid force-pushing to protected branches
- Don't modify config files without explicit permission
- Validate user input at system boundaries

## 2. Code Quality Rules
- Follow existing code style and patterns
- Maintain test coverage
- Avoid over-engineering solutions
- Keep changes focused and minimal

</v-clicks>

---

# More Rules

<v-clicks>

## 3. Communication Rules
- Ask questions when requirements are unclear
- Explain complex changes before implementing
- Report progress on multi-step tasks
- Provide clear error messages

## 4. Permission Rules
- Request approval for significant changes
- Honor user preferences and settings
- Respect file and directory permissions
- Use read-only mode when exploring

</v-clicks>

---
layout: two-cols
---

# Rule Examples

## Good Agent Behavior ✅

```bash
# Agent asks first
"I found a bug in auth.ts.
Should I fix it using JWT
or session-based approach?"

# Agent explains
"I'll refactor the database
layer to use the repository
pattern like in user.model.ts"

# Agent is careful
"Running tests before commit..."
```

::right::

## Bad Agent Behavior ❌

```bash
# Agent assumes
"Fixed the bug using JWT
tokens and added caching"

# Agent over-engineers
"Added a plugin system,
dependency injection,
and event bus for this
simple feature"

# Agent is reckless
git push --force origin main
```

---
layout: center
class: text-center
---

# Part 2: Commands
## Interacting with the Agent

---

# Commands: Your Agent Toolkit

Commands are how you direct the agent to perform specific actions.

<v-clicks>

## File Operations
- `/read <file>` - Read file contents
- `/edit <file>` - Modify existing file
- `/write <file>` - Create new file
- `/search <pattern>` - Find in codebase

## Git Operations
- `/commit` - Create commit with AI-generated message
- `/status` - Check git status
- `/diff` - View changes
- `/pr` - Create pull request

</v-clicks>

---

# More Commands

<v-clicks>

## Development
- `/test` - Run tests
- `/build` - Build project
- `/lint` - Check code style
- `/debug` - Debug issues

## Analysis
- `/explain` - Explain code
- `/review` - Code review
- `/suggest` - Get suggestions
- `/refactor` - Improve structure

</v-clicks>

---
layout: two-cols
---

# Command Patterns

## Direct Commands
```bash
/read src/auth.ts
/test auth
/commit
```

## Conversational
```
"Can you explain how the
authentication flow works?"

"Add error handling to the
login function"

"Why is this test failing?"
```

::right::

## Chained Operations
```
"Read the auth module,
find the bug, fix it,
and run the tests"
```

## Context-Aware
```
"Add similar validation
to the signup form"

"Apply this pattern to
all API routes"
```

---

# Command Best Practices

<v-clicks>

### 1. Be Specific
❌ "Fix the bug"
✅ "Fix the null pointer error in login.ts:42"

### 2. Provide Context
❌ "Add a button"
✅ "Add a logout button to the navbar that calls handleLogout"

### 3. Set Boundaries
❌ "Improve the app"
✅ "Improve error handling in the API layer"

### 4. Verify Results
Always review changes before committing

</v-clicks>

---
layout: center
class: text-center
---

# Part 3: Skills
## Specialized Agent Capabilities

---

# Skills: Agent Superpowers

Skills are pre-packaged capabilities that agents can use for specific tasks.

<v-clicks>

## Code Analysis Skills
- **Dependency Analysis** - Understanding imports and relationships
- **Impact Analysis** - Predicting change effects
- **Security Scanning** - Finding vulnerabilities
- **Performance Profiling** - Identifying bottlenecks

## Code Generation Skills
- **Boilerplate Generation** - Creating standard code structures
- **Test Generation** - Auto-creating test cases
- **Documentation** - Generating docs from code
- **Type Inference** - Adding type annotations

</v-clicks>

---

# More Skills

<v-clicks>

## Refactoring Skills
- **Extract Function** - Breaking down complex code
- **Rename Symbol** - Safe renaming across files
- **Move Code** - Reorganizing files and folders
- **Pattern Application** - Applying design patterns

## Integration Skills
- **API Integration** - Connecting to external services
- **Database Migration** - Schema updates
- **CI/CD Setup** - Pipeline configuration
- **Package Management** - Dependency updates

</v-clicks>

---
layout: two-cols
---

# Custom Skills

You can define custom skills for your workflow.

## Skill Definition
```yaml
name: deploy-preview
description: Deploy preview environment
triggers:
  - "/preview"
steps:
  - build-app
  - run-tests
  - deploy-staging
  - generate-url
permissions:
  - read-code
  - execute-commands
```

::right::

## Using Skills
```bash
# Built-in skill
/review-pr 123

# Custom skill
/preview

# Composed skills
/full-deploy
  -> lint
  -> test
  -> build
  -> deploy
```

---

# Skill Categories

```mermaid
mindmap
  root((Skills))
    Analysis
      Code Review
      Security Audit
      Performance Check
    Generation
      Tests
      Docs
      Boilerplate
    Transformation
      Refactor
      Migrate
      Update
    Automation
      CI/CD
      Deployment
      Monitoring
```

---
layout: center
class: text-center
---

# Putting It All Together
## Rules + Commands + Skills = Powerful Workflow

---

# Example Workflow

<v-clicks>

### 1. Exploration (Rules: Permission)
```
"Explore the authentication module"
→ Agent reads files, analyzes structure
```

### 2. Planning (Rules: Communication)
```
"Here's what I found: JWT tokens stored in localStorage.
Should we move to httpOnly cookies for better security?"
```

### 3. Execution (Commands + Skills)
```
/refactor auth --use-skill secure-token-storage
→ Agent applies security patterns
```

### 4. Verification (Rules: Safety)
```
"Changes complete. Running security tests..."
→ Tests pass, ready for review
```

</v-clicks>

---
layout: two-cols
---

# Best Practices

## Do's ✅
- Define clear rules upfront
- Use commands consistently
- Leverage skills for repetitive tasks
- Review agent changes
- Provide feedback
- Iterate on prompts

::right::

## Don'ts ❌
- Assume agent knows everything
- Skip code review
- Override safety rules casually
- Ignore error messages
- Use vague commands
- Forget to test

---

# Advanced Patterns

<v-clicks>

## 1. Multi-Agent Workflows
Different agents for different tasks (backend, frontend, DevOps)

## 2. Context Accumulation
Agent learns from your codebase over time

## 3. Approval Gates
Critical changes require explicit confirmation

## 4. Rollback Capabilities
Easy undo for agent actions

## 5. Audit Trails
Complete history of agent operations

</v-clicks>

---
layout: center
class: text-center
---

# Tips for Success

---

# Tips for Working with Agentic IDEs

<v-clicks>

### 🎯 Start Small
Begin with simple tasks, build trust gradually

### 📖 Learn the Rules
Understand your agent's capabilities and limitations

### 🗣️ Communicate Clearly
Precise instructions = better results

### 🔍 Review Everything
Never commit without reviewing changes

### 🔄 Iterate
Refine your commands based on results

### 🛡️ Safety First
Keep backups, use version control

</v-clicks>

---

# Common Pitfalls

<v-clicks>

## 1. Over-Reliance
Don't let the agent replace your judgment

## 2. Unclear Requirements
Vague inputs lead to unexpected outputs

## 3. Skipping Review
Always verify agent-generated code

## 4. Ignoring Context
Agent needs proper context to work effectively

## 5. Not Using Skills
Leverage pre-built capabilities instead of reinventing

</v-clicks>

---
layout: quote
---

# "The best agentic IDE experience comes from understanding that it's a **partnership**, not a replacement."

---
layout: center
class: text-center
---

# The Future of Agentic IDEs

<v-clicks>

- 🧠 **Smarter Context** - Better understanding of entire projects
- 🔗 **Multi-Agent Systems** - Specialized agents working together
- 🎨 **Visual Programming** - UI-based code generation
- 🌐 **Cloud Integration** - Seamless remote development
- 🔐 **Enhanced Security** - Better vulnerability detection
- 📊 **Analytics** - Insights into development patterns

</v-clicks>

---
layout: center
class: text-center
---

# Summary

<v-clicks>

## Rules 📋
Define how agents behave and make decisions

## Commands 💬
Direct the agent to perform specific actions

## Skills 🎯
Leverage specialized capabilities for common tasks

## Partnership 🤝
Human + AI = More productive development

</v-clicks>

---
layout: end
class: text-center
---

# Thank You!

Questions?

[Documentation](https://docs.anthropic.com) · [GitHub](https://github.com) · [Community](https://community.anthropic.com)
