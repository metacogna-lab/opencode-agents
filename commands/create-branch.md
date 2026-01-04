---
description: Create a new git feature branch for migration work
agent: migrate_base44
model: anthropic/claude-3-5-sonnet-20241022
---

Create and switch to a new git feature branch for Base44 migration work.

## Branch Creation

1. **Request Approval**: Request bash approval for git operations
2. **Create Branch**: Execute `git checkout -b <branch-name>`
3. **Verify**: Confirm branch creation and current branch status

## Branch Naming Conventions

- Analysis phase: `feat/openapi3-migration-analysis`
- Endpoint migration: `feat/migrate-<endpoint-name>`
- Contract generation: `feat/openapi-contracts`
- Test implementation: `feat/migration-tests`
- Documentation: `feat/migration-docs`

## Usage

Specify the branch name when invoking this command, or use the default convention based on the migration phase.

After branch creation, ensure all subsequent work is committed to this branch before merging.

