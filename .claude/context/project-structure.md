---
created: 2025-10-24T16:38:26Z
last_updated: 2025-10-24T16:38:26Z
version: 1.0
author: Claude Code PM System
---

# Project Structure

## Directory Organization

```
/Volumes/MAC/AI及重点项目/Projects/001/
├── .claude/                    # Main system directory
│   ├── agents/                 # AI agent definitions
│   │   ├── code-analyzer.md
│   │   ├── file-analyzer.md
│   │   ├── parallel-worker.md
│   │   └── test-runner.md
│   ├── commands/               # Command definitions
│   │   ├── context/           # Context management commands
│   │   │   ├── create.md
│   │   │   ├── prime.md
│   │   │   └── update.md
│   │   ├── pm/                # Project management commands
│   │   │   ├── prd-*.md       # PRD commands
│   │   │   ├── epic-*.md      # Epic commands
│   │   │   ├── issue-*.md     # Issue commands
│   │   │   └── *.md           # Other PM commands
│   │   └── testing/           # Testing commands
│   ├── context/               # Project context files
│   │   ├── project-overview.md
│   │   ├── project-structure.md
│   │   ├── tech-context.md
│   │   ├── system-patterns.md
│   │   ├── product-context.md
│   │   ├── progress.md
│   │   └── README.md
│   ├── epics/                 # Epic storage
│   │   └── [epic-name]/       # Individual epic workspaces
│   ├── hooks/                 # Git hooks
│   ├── prds/                  # PRD storage
│   ├── rules/                 # Operational rules
│   │   ├── agent-coordination.md
│   │   ├── path-standards.md
│   │   ├── standard-patterns.md
│   │   └── *.md
│   ├── scripts/               # Automation scripts
│   │   ├── pm/               # PM-specific scripts
│   │   └── test-and-log.sh   # General testing
│   ├── ccpm.config           # Configuration file
│   └── settings.local.json   # Local settings
├── ccpm/                     # Distribution copy of .claude
├── doc/                      # Additional documentation
├── install/                  # Installation scripts
├── zh-docs/                  # Chinese documentation
├── README.md                 # Main documentation
├── CLAUDE.md                 # Claude instructions
├── COMMANDS.md               # Command reference
├── CHANGELOG.md              # Version history
├── LICENSE                   # MIT license
├── screenshot.webp           # System screenshot
└── .gitignore               # Git ignore rules
```

## Key Patterns

### Command Structure
- All commands are in `.claude/commands/`
- Each command is a markdown file with YAML frontmatter
- Commands organized by category (context, pm, testing)
- Command naming follows `category-action.md` pattern
- Slash commands use `category:action` format

### Agent Organization
- **code-analyzer**: Deep code analysis and review
- **file-analyzer**: Log file and verbose output analysis
- **parallel-worker**: Multi-agent coordination
- **test-runner**: Test execution and analysis

### Context Management
- `.claude/context/` stores persistent project documentation
- All context files use standardized frontmatter with UTC timestamps
- Context files are version controlled (except in .gitignore)
- Context is loaded into sessions via `/context:prime`

### Epic Workflow Structure
```
.claude/epics/[epic-name]/
├── epic.md              # Implementation plan
├── [task-id].md        # Individual task files
└── updates/            # Agent progress tracking
    └── [task-id]/      # Per-task updates
        └── stream-[X].md
```

## File Naming Conventions
- Commands: `category-action.md` (kebab-case)
- Context files: `descriptive-name.md` (kebab-case)
- Task files: `[issue-id].md` after GitHub sync
- PRDs: `feature-name.md` (kebab-case)
- All names: lowercase with hyphens, no spaces or underscores

## Module Organization

### PM Commands Core
- **PRD Management**: `/pm:prd-new`, `/pm:prd-parse`, `/pm:prd-list`
- **Epic Management**: `/pm:epic-decompose`, `/pm:epic-sync`, `/pm:epic-start`
- **Issue Management**: `/pm:issue-start`, `/pm:issue-sync`, `/pm:issue-close`
- **Workflow**: `/pm:next`, `/pm:status`, `/pm:standup`

### Context System
- Creation: `/context:create` - Generate initial project context
- Updates: `/context:update` - Refresh with recent changes
- Loading: `/context:prime` - Load into current session

### Automation Scripts
- GitHub operations via gh CLI
- Git workflow automation
- File system operations
- Status reporting and validation

## Integration Points
- **GitHub**: Issues as source of truth, gh-sub-issue for relationships
- **Git**: Worktrees for parallel development
- **File System**: Relative paths for portability
- **CLI Tools**: GitHub CLI, standard Unix tools