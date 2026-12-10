<!-- To see this file in a clean, formatted view, select ▼ in the upper-right corner of the editor pane, then select "Markdown Preview".-->

# GitHub Configuration (`.github/`)

The `.github/` directory contains configuration,
automation, and AI-facing resources for the GC-STEM
Hour of AI (HoAI) repository.

Most learners only need the
[Activity Catalog](../activities/README.md).

> **About this filename:** The final letter in `READMЕ`
> is a Cyrillic `Е` (U+0415). This spelling preserves the
> root README as the repository's primary landing page.
> See [GitHub README documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes).

## Folder Contents

| Resource | Purpose |
| --- | --- |
| [agents/](agents/) | Custom AI agents |
| [ai-templates/](ai-templates/README.md) | AI resource authoring and validation guidance |
| [ci/](ci/README.md) | Repository validation scripts and configuration |
| [instructions/](instructions/) | Path-specific Copilot instructions |
| [skills/](skills/) | Reusable AI learning and facilitation procedures |
| [workflows/](workflows/) | Automated GitHub Actions checks |
| [copilot-instructions.md](copilot-instructions.md) | Repository-wide GitHub Copilot guidance |
| [CODEOWNERS](CODEOWNERS) | Repository file ownership and review responsibilities |
| [CHANGELOG.md](CHANGELOG.md) | Notable repository changes |

## AI-Assisted Learning

The repository provides two custom AI agents.

| Agent | Purpose |
| --- | --- |
| [HoAI Learning Companion](agents/hoai-learning-companion.agent.md) | General learning, troubleshooting, review, extended exploration, and presenter support |
| [C-Suite Simulator](agents/c-suite-simulator.agent.md) | Corporate role-playing and ethical discussions for Tech Ethics |

Custom agents define specialized roles and behavior.

Skills provide reusable procedures that help AI
assistants perform particular learning tasks.

Instructions provide relevant repository and
activity context.

These resources complement one another.

They do not require learners to install additional
software or understand repository configuration.

See [AI-Assisted Learning](../README.md#ai-assisted-learning)
for participant-facing guidance.

## AI Resource Development

Faculty and contributors may develop additional
AI-assisted learning experiences.

Consult:

- [Repository AI Guidance](../AGENTS.md)
- [AI Authoring Guide](ai-templates/README.md)
- [AI Acceptance Checks](ai-templates/acceptance-checks.md)

Maintain activity-specific content in the corresponding
activity directory.

Avoid unnecessary duplication across agents, skills,
instructions, and instructional resources.

Validate actual behavior in supported clients.

Instruction files and skill definitions do not
guarantee model compliance or independently establish
security boundaries.

## Repository Validation

GitHub Actions performs automated checks involving:

- Required repository files.
- Configuration syntax.
- Repository formatting policies.
- Internal and external links.
- Documented shell command syntax.
- CI regression tests.

See the [CI Guide](ci/README.md) for details.

Automated repository validation does not establish
instructional accuracy or reliable AI behavior.

Use the AI acceptance procedures for behavioral
and instructional quality assurance.

## Shared GC-STEM Guidance

GC-STEM maintains shared community documentation,
contribution guidance, and repository templates in
the [GC-STEM .github repository](https://github.com/GC-STEM/.github).

These shared resources may apply to repositories
owned by GC-STEM.

## Help and Support

Use [GitHub Issues](https://github.com/GC-STEM/hoai/issues)
to report repository problems or suggest improvements.

For activity-specific assistance, consult the
[Activity Catalog](../activities/README.md).

---

[Return to Hour of AI](../README.md)
