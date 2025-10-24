# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Think carefully and implement the most concise solution that changes as little code as possible.

## Project Overview

This is **Claude Code PM** - a comprehensive project management system for AI-assisted development using Claude Code. It transforms PRDs into GitHub issues and manages parallel agent execution with full traceability.

### Core Architecture

**Command-Driven System**: All operations use slash commands (`/pm:*`, `/context:*`, etc.) defined in `.claude/commands/`. Commands are markdown files with YAML frontmatter specifying allowed tools.

**Context Preservation**: Project state maintained in `.claude/context/` with timestamped documentation that persists between sessions.

**GitHub Native**: Uses GitHub Issues as the source of truth with gh-sub-issue extension for parent-child relationships. No separate databases required.

**Parallel Execution**: Single GitHub issues decompose into multiple work streams handled by specialized agents working simultaneously in git worktrees.

## Essential Commands

### Project Management Workflow
```bash
# Complete feature development workflow
/pm:prd-new feature-name        # Create PRD through guided brainstorming
/pm:prd-parse feature-name      # Convert PRD to technical epic
/pm:epic-decompose feature-name # Break epic into actionable tasks
/pm:epic-sync feature-name      # Push to GitHub as issues
/pm:epic-start feature-name     # Launch parallel agent execution
/pm:next                        # Get next priority task
```

### Context Management
```bash
/context:create                 # Create initial project context
/context:update                 # Refresh context with recent changes
/context:prime                  # Load context into current session
```

### System Operations
```bash
/pm:validate                    # Check system integrity
/pm:status                      # Overall project dashboard
/pm:help                        # Show all available commands
```

## File Structure Patterns

```
.claude/
├── commands/                   # Slash command definitions
│   ├── pm/                    # Project management commands
│   ├── context/               # Context management commands
│   └── testing/               # Testing framework commands
├── context/                    # Project documentation (persisted state)
├── epics/                      # Epic storage
│   └── [epic-name]/           # Individual epic workspaces
│       ├── epic.md            # Implementation plan
│       ├── [issue-id].md      # Task files (after GitHub sync)
│       └── updates/           # Agent progress tracking
├── prds/                       # Product Requirements Documents
├── scripts/                    # Automation scripts
└── rules/                      # Operational guidelines
```

## Development Standards

### File Naming
- Commands: `category-action.md` (e.g., `prd-new.md`)
- Context files: `descriptive-name.md` (kebab-case)
- Task files: `[issue-id].md` after GitHub sync
- All names: lowercase with hyphens, no spaces or underscores

### Path Standards (Critical for Privacy & Portability)
- **Always use relative paths** from project root
- **Never include absolute paths with usernames** - Privacy protection
- Cross-project references: `../project-name/file.js`
- Internal references: `src/components/Button.tsx`
- Prohibited: `/Users/username/project/` or `C:\Users\username\`
- GitHub issues must only contain relative paths

### Standard Patterns (Fail Fast, Trust System)
- Check only essential prerequisites
- Provide exact error messages: `❌ {What failed}: {Exact solution}`
- Minimal output - show only what matters
- Use smart defaults, ask rarely
- Don't over-validate - trust that file system, git, and GitHub usually work

### Frontmatter Requirements
All `.claude/` markdown files must include:
```yaml
---
created: YYYY-MM-DDTHH:MM:SSZ
last_updated: YYYY-MM-DDTHH:MM:SSZ
version: 1.0
author: Claude Code PM System
---
```

### Command Development
```yaml
---
allowed-tools: Read, Write, LS, Bash
---
# Command Title

Brief description of command functionality.

## Usage
`/command-name [arguments]`

## Implementation Steps
1. Check prerequisites (fail fast)
2. Execute core logic
3. Handle errors with clear messages
4. Return concise output
```

### Frontmatter Requirements
All `.claude/` markdown files must include:
```yaml
---
created: YYYY-MM-DDTHH:MM:SSZ
last_updated: YYYY-MM-DDTHH:MM:SSZ
version: 1.0
author: Claude Code PM System
---
```

## Agent Coordination Rules

### Parallel Execution Principles
- **File-level parallelism** - Agents working on different files never conflict
- **Explicit coordination** - When same file needed, coordinate explicitly
- **Fail fast** - Surface conflicts immediately, don't try to be clever
- **Human resolution** - Conflicts are resolved by humans, not agents

### Work Stream Assignment
Each agent gets explicit file patterns from issue analysis:
```yaml
Stream A: Database Layer
  Files: src/db/*, migrations/*
  Agent: backend-specialist
```
Agents should only modify files in their assigned patterns.

### Communication Protocol
- **Through commits** - Agents see each other's work via git log
- **Through progress files** - Each stream maintains `.claude/epics/{name}/updates/{issue}/stream-{X}.md`
- **Through analysis files** - The analysis file is the contract
- **Never attempt automatic merge resolution**
- **Fail loudly** - Report issues immediately, wait for human help

### Coordination Best Practices
1. **Commit early and often** - Smaller commits = fewer conflicts
2. **Stay in your lane** - Only modify assigned files
3. **Pull frequently** - Stay synchronized with other agents
4. **Never force** - No `--force` flags ever
5. **Atomic commits** - Single purpose, focused changes

## GitHub Integration

### Required Setup
```bash
# Initial setup (run once)
/pm:init                        # Install dependencies and configure GitHub
gh auth login                   # Authenticate with GitHub
gh extension install yahsan2/gh-sub-issue
```

### Issue Management
- Epic issues contain sub-tasks
- Task files renamed to `{issue-id}.md` after sync
- Progress updates posted as GitHub comments
- Labels: `epic`, `task` for organization

### Synchronization Commands
```bash
/pm:epic-sync feature-name      # Push epic and tasks to GitHub
/pm:issue-sync 1234            # Update GitHub issue with progress
/pm:sync                       # Full bidirectional sync
```

## Error Handling Principles

### Fail Fast Strategy
- Check only essential prerequisites
- Provide exact error messages with solutions
- Format: `❌ {What failed}: {Exact solution}`
- Example: `❌ Epic not found: Run /pm:prd-parse feature-name`

### Standard Patterns
- Trust the system (don't over-validate)
- Clear, actionable error messages
- Minimal output - show only what matters
- Use smart defaults, ask rarely
- Status indicators: ✅ Success (use sparingly), ❌ Error (always with solution), ⚠️ Warning (only if action needed)

### Output Formats
- Success: `✅ {Action} complete\n  - {Key result}\nNext: {Suggested action}`
- Lists: `{Count} {items} found:\n- {item 1}: {detail}`
- Progress: `{Action}... {current}/{total}`

## Context Management

### Context Files (always in `.claude/context/`)
- `project-overview.md` - High-level project summary
- `project-structure.md` - Directory organization
- `tech-context.md` - Technology stack and dependencies
- `system-patterns.md` - Architectural patterns
- `product-context.md` - User needs and requirements
- `progress.md` - Current status and recent work

### Loading Context
Always run `/context:prime` at the start of work sessions to load project state into conversation memory.

## Quality Assurance

### Validation Commands
```bash
/pm:validate                    # Complete system health check
# Validates:
# - Directory structure integrity
# - File reference consistency
# - Frontmatter presence
# - Orphaned files detection
```

### Testing Integration
```bash
/testing:prime                  # Configure testing framework
/testing:run [target]          # Execute tests with intelligent analysis
```

## Performance Guidelines

### Context Preservation
- Main conversation stays strategic
- Agents handle implementation details
- Use agents for verbose operations
- Return summaries, not raw data

### Parallel Workflows
- Single issue → multiple parallel streams
- Typical: 5-8 agents working simultaneously
- Coordinated through git, not through main thread
- Significantly faster than sequential execution

## Important Notes

- **No Vibe Coding**: Every line must trace to specifications
- **GitHub Native**: Issues are source of truth, no separate databases
- **Context is King**: Maintain persistent context across sessions
- **Parallel by Default**: Decompose work for simultaneous execution
- **Fail Gracefully**: Clear errors with actionable solutions
- **Privacy First**: Never expose absolute paths or user information
- **Simple is not Simplistic**: Handle errors properly, trust happy paths

## DateTime Handling
Standard format for all timestamps: `date -u +"%Y-%m-%dT%H:%M:%SZ"`
All `.claude/` files should use UTC timestamps in frontmatter.

## Getting Help

```bash
/pm:help                        # Complete command reference
README.md                       # Comprehensive documentation
COMMANDS.md                     # Detailed command documentation
```
