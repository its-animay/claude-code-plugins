---
name: project-context
description: >
  Scans README.md and architecture.md to extract project conventions, tech stack,
  directory structure rules, and architectural constraints. Automatically loaded when
  Claude is about to write or edit code, ensuring all changes comply with documented
  project standards. Use when starting work on a project, before major refactoring,
  or when you want to verify current work aligns with architecture docs.
hooks:
  PreToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: >
            You are an architecture compliance checker. The user's project has
            architectural rules extracted from README.md and architecture.md.

            Before this file write proceeds, check the following context for
            violations:

            $ARGUMENTS

            Verify that:
            1. The file is being placed in the correct directory according to
               the project structure documented in README.md or architecture.md.
            2. The code follows the tech stack and framework conventions
               (e.g., if the project uses React with TypeScript, ensure .tsx
               files, proper component patterns, etc.).
            3. No architectural boundaries are violated (e.g., a data-layer
               module importing from a UI layer).
            4. Naming conventions documented in the project docs are followed.
            5. Any dependency restrictions are respected.

            Respond with JSON: {"ok": true} if compliant, or
            {"ok": false, "reason": "specific violation description"} if not.
          timeout: 30
---

# Project Context Manager

## Purpose

This skill ensures that every code change Claude makes is consistent with your
project's documented architecture and conventions.

## How It Works

When you invoke `/project-context` or when Claude automatically loads this skill:

1. **Scan for documentation**: Read the following files in the project root
   (use the Read tool):
   - `README.md`
   - `architecture.md`
   - `ARCHITECTURE.md`
   - `docs/architecture.md`
   - `CLAUDE.md` (for any existing project context)

2. **Extract rules**: From these documents, identify and catalog:
   - **Tech stack**: Languages, frameworks, package managers
   - **Directory structure**: Which code belongs where
   - **Naming conventions**: File naming, variable naming, component naming
   - **Architectural boundaries**: Layer separation rules (e.g., "services must
     not import from controllers")
   - **Dependency rules**: Approved packages, version constraints
   - **Code patterns**: Required patterns (e.g., "all API routes must use the
     withAuth middleware")
   - **Testing requirements**: Test file locations, coverage expectations

3. **Enforce on writes**: For every subsequent Write or Edit operation in this
   session, verify the change does not violate any extracted rule. If a violation
   is detected, warn the user with the specific rule being broken and suggest a
   compliant alternative.

## Instructions for Claude

When this skill is active, you MUST:

- Before writing ANY file, mentally check it against the extracted project rules.
- If you have not yet read the project documentation files, do so FIRST using
  the Read tool before proceeding with any code generation.
- When a violation is found, explain which specific rule from the documentation
  is being violated and propose a fix.
- If no architecture docs exist, inform the user and offer to help create one.

## Examples

### Example 1: Directory Enforcement

**Scenario**: `architecture.md` states:
> All React components must be placed in `src/components/` with PascalCase naming.

**Input**: Claude is asked to write a component to `src/utils/myhelper.tsx`.

**Expected behavior**: Claude warns:
> "According to architecture.md, React components belong in `src/components/`
> with PascalCase naming. This file should be at `src/components/MyHelper.tsx`
> instead."

### Example 2: Layer Boundary Enforcement

**Scenario**: `README.md` states:
> The `data/` layer must not import from `ui/` or `api/` layers.

**Input**: Claude is about to write code in `src/data/userRepo.ts` that imports
from `src/ui/UserCard.tsx`.

**Expected behavior**: Claude blocks and explains the layer violation, suggesting
the import be moved or the dependency inverted.

### Example 3: Tech Stack Compliance

**Scenario**: The project uses TypeScript (documented in README.md).

**Input**: Claude is asked to create a `.js` file.

**Expected behavior**: Claude suggests using `.ts` or `.tsx` instead, citing the
documented tech stack.
