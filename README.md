# Human in the Loop: AI Development Workflow


The goal is to delegate development tasks to AI while keeping the human involved in requirements, architecture, implementation decisions and code quality.

## The workflow

The workflow is organized around four main skills:


| Skill | Responsibility |
|---|---|
| Interview me (`high-level-interview`, `focused-interview`) | Establish a shared understanding of requirements. |
| Break-down plan (`break-down-plan`) | Turn specifications into small, reviewable implementation tasks. |
| Implement task (`implement-task`) | Execute approved tasks incrementally using TDD. |
| Review task (`specification-review`, `technical-review`) | Evaluate functional and technical quality. |

## Skills

### Interview me
Two interview approaches help clarify requirements at different levels:

- High-level interview: Define the overall goal, scope and main responsibilities.
- Focused interview: Explore one responsibility in detail and define its acceptance criteria.

### Break-down plan
Inspects the codebase and produces a complete implementation plan divided into atomic, reviewable increments.

### Implement task
Executes the approved plan incrementally, using TDD and human approval gates.

### Review task
Contains two independent review skills:

- Specification review: Verify that the implementation meets the agreed requirements.
- Technical review: Evaluate implementation quality and engineering practices.

![Development workflow](assets/workflow.png)

## Engineering instructions

Engineering principles are maintained separately from the skills so they can be reused where relevant.

The repository currently includes Java engineering instructions (`java-engineering`). They are scoped to `**/*.java`, so they load only when working on Java files.

## Usage

This repository is a [Microsoft APM](https://github.com/microsoft/apm) (Agent Package Manager) package. You can install the workflow into any repository with one command. APM deploys the skills and instructions in the native format of each AI tool (GitHub Copilot, Claude Code, and others) and pins the exact version in a lockfile.

### 1. Install the APM CLI

```bash
brew install apm                          # macOS (Homebrew)
curl -sSL https://aka.ms/apm-unix | sh    # macOS / Linux
pip install apm-cli                       # any OS, Python 3.11+
```

### 2. Install the workflow in your project

From the root of the repository where you want to use the workflow:

```bash
# Everything: all six skills + the Java instructions, pinned to a release
apm install inesRa/human-in-the-loop-ai-dev#v1.0.0

# Or only the skills you need
apm install inesRa/human-in-the-loop-ai-dev --skill technical-review
```

Alternatively, declare the dependency in your project's `apm.yml` and run `apm install`:

```yaml
name: my-project
version: 1.0.0
targets: [copilot, claude]
dependencies:
  apm:
    - inesRa/human-in-the-loop-ai-dev#v1.0.0
```

Commit `apm.yml` and `apm.lock.yaml`. Teammates and CI get exactly the same version with:

```bash
apm install --frozen
```

Add `apm_modules/` to your `.gitignore`.

### 3. What gets installed

| Primitive | GitHub Copilot | Claude Code |
|---|---|---|
| Skills | `.agents/skills/<name>/` | `.claude/skills/<name>/` |
| Java instructions | `.github/instructions/java-engineering.instructions.md` | `.claude/rules/java-engineering.md` |

The targets come from `targets:` in your `apm.yml` (for example `targets: [copilot, claude]`), or from the `--target` flag. If neither is set, APM detects them from your filesystem. Run `apm compile` if you also want an `AGENTS.md` / `CLAUDE.md` generated.

Then start with `high-level-interview`, `break-down-plan`, or whichever skill matches your task, and review and approve each output before you continue. The interviews and reviews are optional, depending on the task.

To update, change the tag (for example `#v1.1.0`) and run `apm install` again.

### Package layout

```
apm.yml                         # package manifest (name, version, targets)
.apm/
  skills/
    high-level-interview/       # SKILL.md + references/
    focused-interview/
    break-down-plan/
    implement-task/
    specification-review/
    technical-review/
  instructions/
    java-engineering.instructions.md
```

### Releasing a new version (maintainers)

1. Edit the skills or instructions under `.apm/`.
2. Bump `version` in `apm.yml` using semver.
3. Tag and push: `git tag v1.1.0 && git push origin v1.1.0`.

To test changes before tagging, install your local working copy into another project: `apm install /path/to/human-in-the-loop-ai-dev`.

## Status

Suggestions and feedback are welcome.