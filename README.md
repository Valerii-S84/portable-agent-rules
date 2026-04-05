# Portable `.agent/` Rule Bundle

This repository packages a portable `.agent/` rule bundle for code
agents. It separates universal operating rules from project-specific
configuration so the same baseline can be reused across repositories
without rewriting the policy layer.

## Structure

```text
.agent/
├── AGENTS.md                    # Single entry point and reading order
├── CHANGELOG.md                 # Bundle version history
├── COMPLIANCE_CHECKLIST.md      # Optional startup audit for the bundle
├── core/
│   ├── WORK_SCOPE.md            # Scope boundaries for every task
│   ├── DEFINITION_OF_DONE.md    # Completion criteria and status rules
│   ├── TASK_OUTPUT_FORMAT.md    # Required final response format
│   ├── AUTO_CHECKLIST.md        # Close-out checklist before marking done
│   ├── SECURITY_RULES.md        # Universal security matrix
│   ├── GIT_WORKFLOW.md          # Universal git and review workflow rules
│   └── PRINCIPLES.md            # Language-agnostic engineering principles
└── project/
    ├── PROJECT_CONTEXT.md       # Repo-specific stack, commands, and constraints
    └── CODE_STYLE.md            # Language-specific style configuration
```

Additional file in the release root:

- `AGENTS.md` is a compatibility wrapper that points agents to
  `.agent/AGENTS.md`.

## Deploy In A New Repository

1. Copy the bundle into the target repository.

   ```bash
   cd /path/to/your-repo
   cp -R /path/to/agent-rules/.agent .
   cp /path/to/agent-rules/AGENTS.md .
   ```

2. Fill the project-specific context.

   ```bash
   ${EDITOR:-vi} .agent/project/PROJECT_CONTEXT.md
   ${EDITOR:-vi} .agent/project/CODE_STYLE.md
   ```

3. Verify that no required placeholders remain.

   ```bash
   rg -n '\[FILL_PER_PROJECT\]' .agent/project
   ```

## What To Fill After Deployment

In `.agent/project/PROJECT_CONTEXT.md`, fill:

- project identity and stack: project name, primary languages,
  runtime, major frameworks, data stores, default user language;
- repository layout: entrypoints, source folders, test folders,
  config or infra paths, protected paths;
- key commands: test, lint, build, and local run commands;
- external dependencies: third-party systems, access mode, and
  operational notes;
- project constraints: secret locations, deploy boundaries,
  approval-required operations, restricted environments, forbidden
  actions;
- git settings: protected branch, branching strategy, merge
  strategy, PR title format, PR requirements.

In `.agent/project/CODE_STYLE.md`, fill:

- `primary_language` and `active_sections`;
- formatter, linter, typing, test, and language-specific rules only
  for the languages used in the repository;
- mark unused language sections as `Not used in this repo.`

## Readiness Check

Run:

```bash
rg -n '\[FILL_PER_PROJECT\]' .agent/project
```

If the command prints nothing, the project layer is ready for agent
startup. For a stricter audit, run through
[`COMPLIANCE_CHECKLIST.md`](.agent/COMPLIANCE_CHECKLIST.md).

## Compatibility

This bundle is intended for agents that can read repository Markdown
files and follow local file paths, including:

- Claude Code
- Cursor
- GitHub Copilot
- Codex
- Windsurf

## License

Released under the [MIT License](LICENSE).
