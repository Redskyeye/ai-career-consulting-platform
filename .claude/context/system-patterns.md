---
created: 2025-10-24T16:38:26Z
last_updated: 2025-10-24T16:38:26Z
version: 1.0
author: Claude Code PM System
---

# System Patterns

## Architectural Patterns

### Command-Driven Architecture
- **Pattern**: All operations initiated through slash commands
- **Benefits**: Consistent interface, clear intent declaration
- **Implementation**: Markdown files with YAML frontmatter
- **Example**: `/pm:prd-new feature-name` triggers guided brainstorming

### Context Preservation Pattern
- **Pattern**: State maintained in `.claude/context/` directory
- **Benefits**: Persistent context across sessions, reduced rediscovery
- **Implementation**: Timestamped markdown files with standardized format
- **Example**: Project overview, tech stack, and progress always available

### Parallel Execution Pattern
- **Pattern**: Single issue decomposes into multiple work streams
- **Benefits**: 5-8x faster delivery, conflict-free development
- **Implementation**: File-level parallelism with git coordination
- **Example**: User authentication splits into DB, API, UI, test streams

### GitHub Native Pattern
- **Pattern**: Issues serve as single source of truth
- **Benefits**: No separate databases, familiar interface, true collaboration
- **Implementation**: Issues + comments + labels + gh-sub-issue extension
- **Example**: Epic #1234 contains tasks #1235, #1236, #1237

## Design Patterns

### Specification-Driven Development
- **Pattern**: Every line traces to written requirements
- **Flow**: PRD → Epic → Task → Issue → Code
- **Benefits**: Zero ambiguity, full traceability, no "vibe coding"
- **Implementation**: Strict 5-phase discipline with documentation

### Agent Specialization Pattern
- **Pattern**: Right agent for each task type
- **Types**: Frontend, Backend, Database, Testing, Documentation
- **Benefits**: Expert focus, consistent quality, parallel execution
- **Implementation**: Task files marked with agent type assignments

### Incremental Sync Pattern
- **Pattern**: Local-first, sync-later approach
- **Benefits**: Fast local operations, controlled GitHub updates
- **Implementation**: Batch operations with explicit sync commands
- **Example**: Work locally all day, sync once with `/pm:issue-sync`

## Workflow Patterns

### Epic Development Lifecycle
1. **Discovery**: `/pm:prd-new` - Guided brainstorming
2. **Planning**: `/pm:prd-parse` - Technical specification
3. **Decomposition**: `/pm:epic-decompose` - Task breakdown
4. **Distribution**: `/pm:epic-sync` - GitHub issue creation
5. **Execution**: `/pm:issue-start` - Parallel agent work
6. **Integration**: `/pm:epic-merge` - Consolidate results

### Context Loading Pattern
1. **Creation**: `/context:create` - Initial project analysis
2. **Priming**: `/context:prime` - Load into session memory
3. **Updates**: `/context:update` - Refresh with changes
4. **Validation**: `/pm:validate` - Verify integrity

### Progress Tracking Pattern
1. **Local**: `.claude/epics/{name}/updates/stream-{X}.md`
2. **GitHub**: Issue comments with deliverables
3. **Aggregation**: `/pm:status` command dashboard
4. **Reporting**: `/pm:standup` daily summaries

## Coordination Patterns

### Agent Coordination Protocol
- **Communication**: Through git commits and progress files
- **Synchronization**: Every 30 minutes or on milestones
- **Conflict Resolution**: Human intervention required
- **Boundaries**: Explicit file pattern assignments

### Git Workflow Pattern
- **Main Branch**: Always stable, reviewed code
- **Epic Branches**: Feature isolation in worktrees
- **Atomic Commits**: Single purpose, clear messages
- **Merge Strategy**: Squash merges for clean history

### Priority Management Pattern
- **Next Task**: `/pm:next` shows highest priority
- **Blocking**: `/pm:blocked` shows dependencies
- **Progress**: `/pm:in-progress` shows active work
- **Completion**: Automatic status updates on close

## Data Flow Patterns

### PRD to Code Flow
```
Brainstorming → PRD Document
      ↓
Analysis → Technical Epic
      ↓
Planning → Task Files
      ↓
Sync → GitHub Issues
      ↓
Execution → Code Commits
```

### Context Distribution Flow
```
Central Context (.claude/context/)
      ↓
Load into Session Memory
      ↓
Agent Reads for Background
      ↓
Local Updates Made
      ↓
Sync Back to Central Context
```

### Progress Reporting Flow
```
Local Progress Files
      ↓
GitHub Issue Comments
      ↓
Status Aggregation
      ↓
Dashboard Display
```

## Error Handling Patterns

### Fail Fast Strategy
- **Pattern**: Check essentials, proceed with confidence
- **Benefits**: Faster execution, clearer errors
- **Implementation**: Minimal preflight checks
- **Example**: Assume GitHub is authenticated, handle failure if not

### Graceful Degradation
- **Pattern**: Optional features enhance but don't block
- **Benefits**: System works even with missing components
- **Implementation**: Fallbacks for extensions, network issues
- **Example**: gh-sub-issue optional, basic issues still work

### Recovery Patterns
- **Partial Success**: Continue with what worked
- **Rollback**: Undo failed operations cleanly
- **Retry**: Automatic retry for transient issues
- **Escalation**: Clear when human help needed

## File Organization Patterns

### Hierarchical Organization
```
.claude/
├── context/     # Persistent project knowledge
├── epics/       # Work-in-progress
├── prds/        # Product requirements
├── commands/    # Operations
├── scripts/     # Automation
└── rules/       # Guidelines
```

### Naming Convention Patterns
- **Commands**: `category:action` (kebab-case)
- **Files**: `descriptive-name.md` (kebab-case)
- **Issues**: `#1234` format references
- **Branches**: `epic/{name}` format

### Temporal Patterns
- **Timestamps**: Always UTC, ISO 8601 format
- **Versions**: Semantic versioning (x.y.z)
- **Updates**: Incremental, timestamped
- **Archives**: Date-based organization