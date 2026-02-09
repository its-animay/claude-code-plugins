# Claude Code Plugins

A marketplace of plugins for [Claude Code](https://claude.ai/code) CLI.

## Plugins

### Security Linter

A PreToolUse hook that intercepts every Write/Edit operation and scans for security vulnerabilities before code reaches disk.

**Detects**: `eval()`, `new Function()`, hardcoded API keys, secrets/passwords, Bearer tokens, AWS credentials, `innerHTML` XSS vectors, inline private keys, GitHub tokens.

**Behavior**: Errors block the write with detailed explanations. Warnings (like `dangerouslySetInnerHTML`) allow the write but inject advisory context.

### Project Context Manager

A skill + agent plugin that reads your project's architecture documentation and enforces those rules on every code change.

**Components**:
- `/project-context` skill — scans README.md, architecture.md, and related docs to extract conventions
- `architecture-reviewer` agent — performs deep, read-only architectural compliance review
- SessionStart hook — auto-loads project context when Claude launches

## Installation

### Add this marketplace

```
/plugin marketplace add YOUR_GITHUB_USERNAME/claude-code-plugins
```

### Install a plugin

```
/plugin install security-linter@claude-code-plugins
/plugin install project-context-manager@claude-code-plugins
```

### Local development

```bash
claude --plugin-dir ./security-linter
claude --plugin-dir ./project-context-manager
```

## Requirements

- Claude Code CLI
- Node.js >= 14 (for the security linter hook)
