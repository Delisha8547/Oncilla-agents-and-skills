# Oncilla Kiro Workspace

Kiro configuration for the Thing Health team (Oncilla), organized around three building blocks:

1. Hooks: event-driven automation in .kiro/hooks
2. Skills: reusable workflows in .kiro/skills
3. Steering: always-on behavior and domain context in .kiro/steering

This README reflects what is currently present in this repository.

## Repository Layout

```text
.kiro/
	hooks/
	skills/
	steering/
README.md
```

## Latest Kiro Features In This Repo

### Hooks

Hooks are defined with Kiro hook files (.kiro.hook). They either run automatically on file events or manually when user triggered.

| Hook | Trigger | Purpose |
|------|---------|---------|
| correction-reviewer | userTriggered | Reviews uncommitted self-correction changes and gates approve/reject/amend actions |
| deploy-migration-helper | userTriggered | Migrates Octopus Deploy projects to VZC declarative deploy templates + CI includes |
| deploy-validator | fileEdited on .vzc YAML files | Validates declarative deploy config against expected schema and Thing Health constraints |
| flyway-migration-reviewer | fileEdited on SQL migration patterns | Reviews PostgreSQL/Redshift Flyway migrations for safety, naming, and domain conventions |
| gitlab-ci-reviewer | fileEdited on GitLab CI files | Reviews CI structure against Oncilla template patterns |
| lambda-scaffolder | userTriggered | Scaffolds a full Python Lambda project using team conventions |
| pytest-writer | userTriggered | Generates and validates pytest suites through the test skill chain |
| python-code-quality | fileEdited on .py | Runs standards-based Python review checks on save |
| python-coding-standards | fileCreated on .py | Applies team Python standards immediately when a new Python file is created |
| self-correction | promptSubmit | Detects feedback about wrong agent output and launches the correction workflow |

Notes:

- .kiro/hooks/python-coding-standards.json is also present as a compatibility style hook definition.
- Several hooks delegate to specialized agents and skills to perform the full workflow.

### Skills

The .kiro/skills catalog currently includes:

| Skill | Purpose |
|-------|---------|
| analyze-code-for-testing | Builds a comprehensive test case plan for a module/function |
| apply-agent-correction | Applies diagnosed fixes to agent markdown and logs learned corrections |
| check-test-coverage | Runs coverage checks and finds untested paths |
| diagnose-agent-error | Identifies root-cause instruction gaps in an agent |
| discover-test-config | Detects project pytest layout and conventions |
| find-deploy-files | Locates VZ Connect declarative deployment files |
| generate-pytest-file | Produces a full pytest file from planned test cases |
| report-deploy-validation | Formats deploy validation output into actionable reports |
| run-and-validate-tests | Executes pytest and iterates on failures |
| validate-scheduled-lambda-schema | Validates ScheduledLambda config structure and rules |

### Steering

Steering files are marked inclusion: always and act as global guidance for all hooks/agents:

| Steering File | Role |
|---------------|------|
| .kiro/steering/feedback-protocol.md | Defines how feedback about wrong output is acknowledged, structured, and handed to self-correction |
| .kiro/steering/thing-health-domain.md | Provides shared Thing Health domain language, architecture context, and naming patterns |

Both steering files include their skill-based source of truth, so updates to those skill documents propagate into always-on guidance.

## How The Flows Work

### Automatic quality loop

1. You create or edit files.
2. File event hooks run (for Python, CI, SQL, deploy templates).
3. Hook output reports issues or confirms clean state.

### Self-correction loop

1. You report an agent mistake (or a downstream check fails).
2. self-correction gathers context and patches the responsible agent instructions.
3. correction-reviewer performs the review gate before commit or revert actions.

## Practical Usage

1. For auto hooks, just save matching files and review the generated output.
2. For manual workflows, trigger the matching userTriggered hook intent (for example: pytest suite writing, scaffolding, migration).
3. Keep steering and skills current, because hooks rely on those documents as their operating source.
