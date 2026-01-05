# Agent Guidelines for OpenCode Repository

## Build/Lint/Test Commands
- **Run tests**: Use `/run-tests` command for migration validation and regression testing
- **Single test**: Execute specific test files with `npm test <test-file>` or equivalent
- **Lint**: Run `cargo check` for Rust code validation (when applicable)
- **Build**: Use `bun` as package manager for JavaScript/TypeScript dependencies

## Code Style Guidelines

### File Structure
- Agent definitions: `agent/*.md` with YAML frontmatter
- Commands: `commands/*.md` with structured execution steps
- Prompts: `prompts/*.md` for agent instructions
- Documentation: `docs/*.md` for technical specifications

### Formatting
- Use YAML frontmatter in markdown files for metadata
- Consistent markdown headers (# ## ###) for structure
- Code blocks with language specification (```typescript, ```bash, etc.)

### Naming Conventions
- Agent files: lowercase with underscores (e.g., `base44_analysis.md`)
- Commands: kebab-case (e.g., `run-tests.md`)
- Variables: camelCase for JavaScript/TypeScript
- Files: descriptive, action-oriented names

### Imports and Dependencies
- Explicit tool declarations in agent YAML frontmatter
- Permission-based access control for sensitive operations
- Reference external files using relative paths (`{file:./path}`)

### Error Handling
- Document errors in `tasks/errors.md` with full context
- Escalate ambiguous requirements rather than guessing
- Maintain audit trails for all operations

### Types and Contracts
- Use TypeScript types and Zod schemas for data validation
- Document API contracts in OpenAPI 3.0 format
- Explicit input/output specifications for all operations

### Branch and Commit Strategy
- Create feature branches for all changes (`feat/<task>`)
- Test-driven development: write tests before implementation
- Descriptive commit messages with context
- Update `tasks/bridge.md` for state tracking

### Security
- Never commit secrets or sensitive configuration
- Use permission systems for privileged operations
- Validate all external inputs and API calls
