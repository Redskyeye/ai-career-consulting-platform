---
created: 2025-10-24T16:38:26Z
last_updated: 2025-10-24T16:38:26Z
version: 1.0
author: Claude Code PM System
---

# Technical Context

## Technology Stack

### Core Technologies
- **Language**: Shell/Bash (primary automation language)
- **Platform**: Cross-platform (Unix/Linux/macOS/Windows with PowerShell)
- **Integration**: GitHub CLI (gh), Git, GitHub API
- **AI Platform**: Claude Code (Anthropic)

### External Dependencies
- **GitHub CLI (gh)**: v2.40+ (required for GitHub operations)
- **Git**: v2.0+ (version control and repository management)
- **gh-sub-issue extension**: v0.5.0 (parent-child issue relationships)
- **Shell Environment**: Bash/POSIX compatible shell or PowerShell

### Development Tools
- **Markdown**: Documentation and command definitions
- **YAML Frontmatter**: Metadata in markdown files
- **Git Hooks**: Automation triggers
- **File System**: Standard Unix/POSIX commands

## System Architecture

### Command Processing System
- **Definition Format**: Markdown files with YAML frontmatter
- **Tool Permissions**: Specified per command in frontmatter
- **Execution**: Context-aware with validation
- **Error Handling**: Structured error messages with solutions

### GitHub Integration Layer
- **Issues API**: Primary task management interface
- **Labels**: Organization (epic, task, blocked, etc.)
- **Comments**: Progress tracking and audit trail
- **Extensions**: Enhanced functionality via gh-sub-issue

### Context Management System
- **Storage**: `.claude/context/` directory
- **Format**: Markdown with standardized frontmatter
- **Timestamps**: UTC timestamps for all updates
- **Version Control**: Git-tracked (except sensitive files)

## File Formats & Standards

### Command Definition Format
```yaml
---
allowed-tools: Read, Write, Bash, Task
---
# Command Title

Brief description of command functionality.

## Usage
`/command-name [arguments]`

## Implementation Steps
1. Check prerequisites
2. Execute core logic
3. Handle errors
4. Return output
```

### Context File Format
```yaml
---
created: 2025-10-24T16:38:26Z
last_updated: 2025-10-24T16:38:26Z
version: 1.0
author: Claude Code PM System
---

# Document Title
Content in markdown format...
```

### PRD Format
- **Frontmatter**: Metadata (name, status, priority)
- **Sections**: Vision, requirements, user stories
- **Acceptance Criteria**: Clear success metrics
- **Constraints**: Technical and business limitations

## Security Model

### Authentication
- **GitHub**: OAuth via gh CLI login
- **Tokens**: Managed by GitHub CLI
- **No Hardcoded Credentials**: All auth through CLI

### Permissions
- **Command-Level**: Tool access via frontmatter
- **File System**: Standard OS permissions
- **GitHub**: Repository-based access control

### Data Protection
- **Privacy**: No absolute paths in output
- **Local Data**: Sensitive files in .gitignore
- **GitHub Data**: Public repository data only

## Performance Characteristics

### Execution Model
- **Local Operations**: Fast file system access
- **GitHub API**: Rate-aware usage
- **Parallel Processing**: Multi-agent capability
- **Context Loading**: On-demand loading

### Resource Usage
- **Memory**: Minimal footprint
- **Disk**: Efficient file storage
- **Network**: Optimize GitHub API calls
- **CPU**: Lightweight operations

## Integration Points

### GitHub API
- **Issues**: Create, read, update operations
- **Labels**: Organization and filtering
- **Comments**: Progress tracking
- **Extensions**: Sub-issue relationships

### Git Operations
- **Worktrees**: Parallel development spaces
- **Commits**: Atomic changes with clear messages
- **Branches**: Feature isolation
- **Merges**: Controlled integration

### File System
- **Paths**: Relative for portability
- **Permissions**: Standard Unix/POSIX
- **Organization**: Hierarchical structure
- **Validation**: Path standards enforcement

## Configuration

### System Configuration
- **ccpm.config**: Repository detection and GitHub settings
- **settings.local.json**: Local permissions and tool access
- **.gitignore**: File exclusion rules

### Runtime Configuration
- **Environment Variables**: GitHub repository override
- **CLI Flags**: Command-specific options
- **Context Files**: Project-specific settings