# Hour of AI — Continuous Integration

Continuous integration (CI) automatically checks
repository changes for configuration, formatting,
documentation, and automation problems.

These checks support the maintainability and reliability
of the GC-STEM Hour of AI (HoAI) repository.

CI validates repository resources. It does not establish
that an AI assistant will always behave as intended.

## Workflows

| Workflow | Checks | Runs |
| --- | --- | --- |
| Core Validation | Required files, configuration, EOL policies, Python automation, regression tests, and GitHub Actions syntax | Push, pull request, or manual |
| Documentation Command Syntax | Bash command syntax on Linux, macOS, and Windows Git Bash | Push, pull request, or manual |
| Internal Links | Repository file, directory, image, and heading links | Push, pull request, manual, and weekly |
| External Links | HTTP/HTTPS destinations and supported heading anchors | Manual and weekly |

The workflows currently restrict job execution to
repositories owned by GC-STEM.

Both link workflows are scheduled for Monday
at 11:17 UTC.

Scheduled runs use the repository's default branch
and may be delayed or disabled by GitHub.

## Files and Responsibilities

| File | Responsibility |
| --- | --- |
| `core-policy.json` | Required repository files and representative IDE language samples |
| `check_repository.py` | Repository configuration and policy validation |
| `check_readme_commands.py` | Documented shell command syntax validation |
| `check_links.py` | Internal and external link validation |
| `lychee.toml` | Link-check configuration and reviewed exceptions |
| `requirements.txt` | Pinned Python dependencies for CI |
| `test_ci.py` | Regression tests for repository validation and automation |

Keep repository-specific required-file policies
in `core-policy.json`.

## Required Repository Resources

The required-file manifest identifies resources
that must exist and contain content.

These include applicable:

- Repository documentation.
- Configuration files.
- CI scripts and workflows.
- Repository-wide AI instructions.
- Activity-specific AI instructions.
- Custom agents.
- Agent skills.
- AI authoring templates.
- Essential instructional resources.

Update the manifest when introducing, renaming,
or removing required resources.

Do not require optional resources solely because
they exist in the repository.

## Configuration Validation

Repository validation checks applicable:

- JSON and JSONC syntax.
- TOML syntax.
- YAML syntax.
- GitHub Actions configuration.
- Required-file existence.
- Required-file content.
- Repository line-ending policies.

HoAI-specific AI Markdown validation should additionally
check:

- Custom agent front matter.
- Skill front matter.
- Skill names and directory names.
- Activity instruction scopes.
- Intended tool declarations.
- Unresolved authoring placeholders in active
  AI instruction files.

These additional checks require corresponding
validator implementation and regression tests.

Consult the validator source to determine which
checks are currently implemented.

## Formatting and Line Endings

The repository maintains shared formatting
conventions through:

- `.gitattributes`
- `.editorconfig`
- Compatible VS Code settings

The validator compares applicable Git attributes,
EditorConfig rules, and configured IDE safeguards.

These checks identify policy inconsistencies.

They do not automatically rewrite repository files.

Preserve established formatting conventions unless
an intentional policy change is authorized.

## Documentation Command Checks

The documentation command workflow checks the
syntax of explicitly labeled Bash, sh, and zsh
examples as applicable to the selected shell.

The current workflow validates Bash syntax.

Documented commands are not executed.

A successful syntax check does not establish that
a command will produce its intended result.

## Link Validation

### Internal Links

Internal link validation checks applicable:

- Relative file paths.
- Repository directory paths.
- Image references.
- Markdown and HTML heading anchors.

The internal job does not require external
network access.

### External Links

External link validation checks applicable
HTTP and HTTPS destinations.

External links may fail because of:

- Removed or relocated resources.
- Authentication requirements.
- Rate limits.
- Bot protection.
- Network problems.
- Temporary service interruptions.

A successful HTTP response does not necessarily
establish that the intended content is accessible.

Do not suppress valid failures merely to obtain
a successful workflow result.

Use precise, documented exceptions when automatic
verification is impractical.

### Link Reports

Link workflows publish results in the GitHub
Actions run summary.

Report artifacts are retained for 14 days under
the current workflow configuration.

Review reported source files and correct broken
references at their sources.

## AI Resource Validation

AI-facing resources require both static and
behavioral validation.

| Validation Area | Approach |
| --- | --- |
| Required files | Required-file manifest |
| Configuration syntax | Repository validator |
| AI Markdown metadata | AI-specific static checks |
| Internal references | Internal link workflow |
| External references | External link workflow |
| Instructional accuracy | Human review |
| Custom agent behavior | Behavioral acceptance testing |
| Skill invocation | Client-specific acceptance testing |
| Simulation quality | Activity-specific acceptance testing |
| Tool permissions | Inspection of actual client behavior |
| Responsible AI behavior | Behavioral acceptance testing |

Use the
[AI Acceptance Checks](../ai-templates/acceptance-checks.md)
for instructional and behavioral validation.

Automated CI does not run AI simulations or verify
model compliance unless a separate testing capability
has been explicitly implemented.

## Running Checks Locally

Local CI execution is intended for contributors
and maintainers.

Learners do not need to install CI dependencies
to participate in HoAI activities.

Use Python 3.12 and Git from the repository root:

```bash
python -m pip install -r .github/ci/requirements.txt
python .github/ci/check_repository.py
python .github/ci/check_readme_commands.py --shell bash
python -m ruff check --isolated --select E,F,I --line-length 80 .github/ci
python -m unittest discover -s .github/ci -p 'test_*.py' -v
```

Install the Lychee version specified in the current
workflow configuration to run equivalent link checks.

```bash
python .github/ci/check_links.py --mode internal --output internal-links.md
python .github/ci/check_links.py --mode external --output external-links.md
```

The validators use Git's tracked-file inventory.

Stage newly added files before running checks that
depend on that inventory.

Remove or appropriately exclude generated local
report files before committing.

Use the repository validator's `--strict` option
when review warnings should be treated as failures.

## Maintaining CI

When modifying validation resources:

- Preserve existing reusable safeguards.
- Keep repository-specific requirements in the manifest.
- Maintain pinned dependencies and workflow actions.
- Use least-privilege workflow permissions.
- Avoid unnecessary external services.
- Add regression tests for new validation behavior.
- Run relevant checks before publishing changes.
- Review GitHub Actions results after pushing.
- Document unavailable checks and remaining limitations.

Do not introduce course-assignment grading logic
or student-monitoring mechanisms into HoAI CI.

## References

- [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Scheduled Workflow Events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
- [Lychee](https://github.com/lycheeverse/lychee)
- [actionlint](https://github.com/rhysd/actionlint)
- [EditorConfig](https://editorconfig.org/)

---

[Return to Hour of AI](../../README.md)
