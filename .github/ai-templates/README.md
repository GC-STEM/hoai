# Authoring Hour of AI Learning Resources

## Purpose

This directory contains templates and validation guidance for
developing and maintaining AI-facing instructional resources
for the GC-STEM Hour of AI (HoAI) repository.

These resources support:

- Consistent AI-assisted learning experiences.
- Accessible and engaging instructional activities.
- Independent and self-paced learning.
- Faculty and presenter support.
- Custom agents and reusable skills.
- Responsible AI practices.
- Instructional quality assurance.
- Repository maintainability.
- Continuous improvement.

Hour of AI activities are primarily introductory,
exploratory, non-graded, and non-credit learning experiences.

AI-facing resources should encourage curiosity,
experimentation, critical thinking, interdisciplinary
exploration, and lifelong learning.

## Audience

These authoring resources are intended for:

- Faculty and presenters.
- Instructional designers.
- Activity developers.
- Repository contributors.
- Repository maintainers.
- AI assistants supporting authorized repository development.

These resources may remain in the public repository.

Authoring templates are development resources, not active
activity instructions or participant deliverables.

## Authoritative Resources

Consult the following resources when developing or maintaining
AI-facing instructional materials:

- [Repository Overview](../../README.md)
- [Repository AI Guidance](../../AGENTS.md)
- [Copilot Instructions](../copilot-instructions.md)
- [Activity Catalog](../../activities/README.md)
- Applicable activity `README.md` and `AGENTS.md` files.
- Applicable lesson plans and supporting resources.
- Applicable custom agents and skills.
- Official documentation from external activity providers.

Use established activity resources as the authoritative
source for activity-specific instructional content.

Do not invent learning objectives, activity requirements,
technical capabilities, licensing permissions, or
verification results.

## Design Principles

Develop AI-facing resources that:

- Follow KISS (Keep It Simple).
- Follow the 7 Cs of effective communication.
- Support learners with diverse backgrounds and experience.
- Assume no prior AI or programming knowledge.
- Encourage hands-on experimentation and discovery.
- Permit direct explanations, examples, and demonstrations.
- Support independent reasoning and critical evaluation.
- Encourage responsible innovation.
- Minimize unnecessary technology requirements.
- Maintain clear separation of responsibilities.
- Avoid unnecessary duplication.
- Support multiple AI environments when practical.

Prefer Markdown instructions and conversational learning
experiences over unnecessary executable scripts,
dependencies, or external integrations.

## AI Resource Architecture

Maintain the following separation of responsibilities.

| Resource | Responsibility |
| --- | --- |
| Root `AGENTS.md` | General repository-wide AI guidance |
| `.github/copilot-instructions.md` | Repository-wide GitHub Copilot behavior |
| `.github/instructions/` | Path-specific Copilot guidance |
| Activity `AGENTS.md` | Activity-specific AI learning and facilitation guidance |
| `.github/agents/` | Specialized AI roles and behavioral expectations |
| `.github/skills/` | Reusable learning and facilitation procedures |
| `.github/ai-templates/` | Authoring templates and validation guidance |
| `.vscode/settings.json` | Workspace configuration |
| `.vscode/extensions.json` | Recommended development extensions |
| `.vscode/mcp.json` | Repository-level MCP server configuration |

Keep instructional facts in the appropriate activity
resources rather than duplicating them across AI-facing
instructions.

## Instructional Sources of Truth

Maintain clear ownership of instructional content.

| Resource | Authoritative Content |
| --- | --- |
| `activities/README.md` | Repository activity catalog |
| Activity `README.md` | Human-facing activity overview and instructions |
| Activity `lesson_plan.md` | Learning objectives, instructional sequence, timing, and facilitation guidance |
| Activity `presentation.pptx` | Presentation content and speaker notes |
| Activity `AGENTS.md` | Activity-specific AI assistance |
| Activity `LICENSE` | Applicable activity licensing |
| Specialized activity resources | Domain-specific instructional content |

For activities that include additional resources, establish
their responsibilities explicitly.

For example, Tech Ethics maintains:

| Resource | Authoritative Content |
| --- | --- |
| `roles/role_profiles.md` | Corporate officer personas, priorities, assignment order, and suggested responses |
| `survey-questions.txt` | Current survey questions and response options |
| Printable role cards | Human-facing corporate officer references |

Do not duplicate specialized instructional content in
multiple AI-facing files.

When related resources are inconsistent, report the
discrepancy and identify the resources requiring review.

## Custom Agents

Custom agents define specialized AI roles and associated
behavioral expectations.

Maintain custom agents in:

```text
.github/agents/
```

Use the applicable `.agent.md` file format.

### General-Purpose Learning Companion

The
[HoAI Learning Companion](../agents/hoai-learning-companion.agent.md)
supports general repository visitors.

Its responsibilities include:

- Activity discovery.
- Conceptual explanations.
- Activity participation.
- Troubleshooting.
- Constructive feedback.
- Extended learning.
- Responsible AI guidance.
- Faculty and presenter support.

Use the general-purpose learning companion unless a
specialized role would provide meaningful educational value.

### Specialized Agents

Develop specialized agents when activities require distinct
AI roles or behavioral expectations.

For example, the
[C-Suite Simulator](../agents/c-suite-simulator.agent.md)
supports fictional corporate officer simulations during
Tech Ethics.

Keep specialized agents focused on:

- Purpose.
- Role selection.
- Behavioral expectations.
- Authoritative resources.
- Relevant skills.
- Tool boundaries.
- Learning objectives.

Maintain individual personas and domain-specific knowledge
in appropriate activity resources when practical.

Avoid creating separate agents that differ only in a small
configuration value when a configurable agent can provide
equivalent functionality.

Do not assume custom agents are supported by every AI
assistant or Copilot client.

## Agent Skills

Agent skills provide reusable learning, troubleshooting,
review, and facilitation procedures.

Maintain skills using the following structure:

```text
.github/skills/
└── skill-name/
    └── SKILL.md
```

Use a valid skill name matching the containing directory.

Include a descriptive YAML front matter `name` and
`description`.

The description should clearly identify the skill's purpose
and the situations in which it should be used.

Include additional front matter properties only when
supported and needed.

### HoAI Skills

| Skill | Responsibility |
| --- | --- |
| [Discover Activities](../skills/discover-activities/SKILL.md) | Discover, compare, and select learning activities. |
| [Understand Activity](../skills/understand-activity/SKILL.md) | Explain established activity content and guide participation. |
| [Debug My Attempt](../skills/debug-my-attempt/SKILL.md) | Investigate errors, unexpected results, and technical problems. |
| [Review My Work](../skills/review-my-work/SKILL.md) | Provide constructive feedback and suggested improvements. |
| [Draft Support Post](../skills/draft-support-post/SKILL.md) | Draft factual, privacy-conscious support requests and feedback. |
| [Extend Learning](../skills/extend-learning/SKILL.md) | Develop additional experiments, applications, and learning experiences. |
| [Facilitate Activity](../skills/facilitate-activity/SKILL.md) | Support instructional preparation, delivery, and improvement. |
| [Tech Ethics Roleplay](../skills/tech-ethics-roleplay/SKILL.md) | Conduct specialized corporate role-playing and ethical discussions. |

Keep this inventory aligned with the actual skills
maintained in the repository.

### Developing New Skills

Create a new skill when a learning or facilitation procedure:

- Has a clearly defined purpose.
- Is reusable.
- Provides meaningful educational value.
- Requires more guidance than a general instruction file.
- Can be maintained independently.
- Does not unnecessarily duplicate an existing skill.

Prefer concise procedural instructions.

Move substantial examples, reference material, or supporting
resources into separate files when doing so improves
maintainability and context efficiency.

Do not assume that creating a skill requires executable
scripts or additional software.

### Skill Invocation

Support explicit and automatic skill selection where
the current AI environment permits.

Do not unnecessarily restrict automatic skill invocation.

A skill does not automatically select a custom agent or
grant additional tool permissions.

Do not assume that skill discovery, slash commands, or
automatic invocation behave identically across clients.

Verify actual behavior during acceptance testing.

## Activity Authoring Workflow

### 1. Define the Activity

Establish:

- Activity title and purpose.
- Intended audience.
- Learning objectives.
- Difficulty.
- Estimated duration.
- Delivery format.
- Prerequisites.
- Technology requirements.
- Participation options.
- Accessibility considerations.
- Responsible AI considerations.
- Attribution and licensing requirements.

Use approved instructional information when available.

Distinguish established requirements from proposed
instructional design decisions.

### 2. Create Activity Resources

Maintain each activity in an appropriate directory under:

```text
activities/
```

A typical activity may include:

```text
activities/
└── activity_name/
    ├── AGENTS.md
    ├── LICENSE
    ├── README.md
    ├── assets/
    ├── lesson_plan.md
    └── presentation.pptx
```

Add specialized resources only when they provide
meaningful instructional value.

Not every activity requires a presentation, custom agent,
skill, executable code, or additional software.

Follow applicable repository naming conventions and
activity development guidance.

### 3. Create Activity AI Guidance

Use the maintained
[Activity AGENTS.md Template](activity/AGENTS.md.template)
when developing a new activity.

Configure the resulting file with verified information
about:

- Activity purpose and context.
- Intended audience.
- Learning objectives.
- Authoritative instructional resources.
- Appropriate learning assistance.
- Core AI concepts.
- Instructional sequencing.
- Activity-specific demonstrations or scenarios.
- Troubleshooting considerations.
- Responsible AI guidance.
- Optional extended learning.
- Faculty and presenter support.

Add specialized behavioral guidance only when the
activity requires it.

Do not unnecessarily repeat the root `AGENTS.md` or
repository-wide Copilot instructions.

Review and resolve all authoring placeholders before
activating the configured file.

### 4. Configure Path-Specific Instructions

Use the shared
[Activity Learning Instructions](../instructions/activity-learning.instructions.md)
for general Copilot guidance applicable to activities.

The shared instructions use the `activities/**` scope
to include current and future activity directories.

Create additional activity-specific Copilot instructions
only when the activity requires guidance beyond its
`AGENTS.md` file and the shared instructions.

Use the maintained
[Activity Instructions Template](activity/activity.instructions.md.template)
when an additional scoped instruction file is appropriate.

Place configured instruction files in:

```text
.github/instructions/
```

Use the applicable `.instructions.md` suffix and a
verified repository-relative `applyTo` pattern.

Avoid unnecessary copies of shared instructions.

### 5. Identify Applicable Agents and Skills

Determine which existing custom agents and skills support
the activity.

Prefer reuse over duplication.

Create specialized agents or skills only when existing
resources do not adequately support the intended learning
experience.

Maintain authoritative activity content separately from
specialized agent behavior and reusable procedures.

Ensure ordinary conversational AI assistance remains
available when specialized functionality is unsupported.

### 6. Update the Activity Catalog

Update the
[Activity Catalog](../../activities/README.md)
when adding, removing, renaming, or substantially revising
an activity.

Maintain accurate information about:

- Activity title.
- Description.
- Learning focus.
- Estimated duration.
- Relevant activity relationships.
- Access to instructional resources.

Do not maintain independent activity inventories in
multiple skills or agents.

### 7. Review Related Resources

When introducing or modifying an activity, review relevant:

- Repository documentation.
- Activity documentation.
- AI-facing instructions.
- Custom agents.
- Skills.
- Lesson plans.
- Presentations.
- Supporting resources.
- Internal and external links.
- Repository validation policies.
- Attribution and licensing information.

Changes to one resource may require corresponding updates
to related resources.

Existing activity guides do not automatically synchronize
with their source templates.

### 8. Validate the Activity

Perform relevant static checks and behavioral acceptance
tests.

Use the maintained
[Acceptance Checks](acceptance-checks.md)
to evaluate the AI-facing resources.

Record completed checks, observed results, failures,
limitations, and deferred tests.

Do not represent unperformed tests as successful.

## Learning Assistance

HoAI activities permit appropriate direct assistance.

AI-facing resources may support:

- Direct conceptual explanations.
- Guided questions.
- Worked examples.
- Complete code examples.
- Demonstrations.
- Suggested solutions.
- Troubleshooting.
- Constructive feedback.
- Simulations.
- Role-playing.
- Additional experiments.
- Extended learning opportunities.

Encourage visitors to understand and critically evaluate
AI-generated information.

Do not require visitors to demonstrate prior knowledge,
submit an attempt, or answer a question before receiving
basic conceptual assistance.

Do not impose restrictions from unrelated academic courses.

If an activity is incorporated into graded coursework,
respect the applicable academic integrity and AI-use
requirements.

## Responsible AI and Instructional Design

Integrate responsible AI considerations throughout
activity development.

Consider:

- Accuracy and reliability.
- Data quality and representativeness.
- Algorithmic bias.
- Privacy and security.
- Fairness and accessibility.
- Transparency.
- Accountability.
- Safety.
- Human oversight.
- Environmental impacts.
- Workforce changes.
- Societal consequences.
- Responsible alternatives.

Help learners recognize that AI capabilities and technical
correctness do not establish ethical appropriateness.

Distinguish established facts from hypothetical examples,
assumptions, opinions, and fictional role perspectives.

Do not develop instructional activities that require
unnecessary disclosure of personal, confidential, or
sensitive information.

Prefer synthetic, fictional, public, or appropriately
licensed data when practical.

Do not fabricate activity outcomes, technical capabilities,
participant feedback, or verification results.

## Accessibility and Inclusion

Design activities and AI-facing resources for visitors with
diverse backgrounds, abilities, interests, experience
levels, and technology access.

- Use plain, accessible language.
- Define unfamiliar terminology.
- Introduce complexity incrementally.
- Provide meaningful headings and links.
- Explain important visual information.
- Offer alternative participation approaches.
- Accommodate smaller screens.
- Avoid unnecessary software installations.
- Avoid unnecessary account requirements.
- Avoid unnecessary financial barriers.
- Respect different learning preferences.

Do not assume active audience participation is required.

Provide meaningful learning experiences for visitors who
prefer demonstrations, observation, or independent
exploration.

Do not guarantee accessibility without supporting
information.

## Tool Configuration and Permissions

Prefer read/search-only tools for general learning
companions and conversational simulations.

Provide more capable tools only when they are necessary
for an authorized learning or repository development task.

Distinguish between:

- Agent behavior instructions.
- Available tools.
- Tool permissions.
- Client settings.
- Repository permissions.
- User authorization.

Instructions and skills do not independently establish
security boundaries.

Workspace settings do not necessarily override user-level,
organization-level, or platform-level settings.

An empty repository MCP server configuration does not
necessarily disable servers configured elsewhere.

Do not describe the repository's AI instructions as a
technical guarantee of model compliance.

### Ordinary Learning Assistance

During ordinary learning activities, prefer conversational
assistance that keeps repository resources unchanged.

Do not require executable scripts, external services,
MCP servers, or additional software when conversational
assistance is sufficient.

### Authorized Repository Development

When authorized to develop or maintain repository resources:

- Follow applicable repository instructions.
- Respect available tool permissions.
- Preserve existing work.
- Make focused changes.
- Verify changes when practical.
- Report completed actions and limitations accurately.

A request for learning assistance, simulation, or drafted
content does not independently authorize repository
modification or external publication.

## Authoring Placeholders

Templates may contain authoring placeholders such as:

```text
{{AI TODO: activity-specific information}}
```

These placeholders identify information that activity
developers must supply or verify.

Do not interpret placeholders as established instructional
content.

Do not invent missing information merely to resolve a
placeholder.

Before activating a configured instruction file:

- Resolve applicable authoring placeholders.
- Verify activity-specific information.
- Remove source-only authoring guidance.
- Verify internal links.
- Verify external references when practical.
- Confirm the configured file is appropriate for its
  intended location.

Unresolved placeholders may remain in inactive authoring
templates.

They should not remain in active instructional resources.

## Template File Locations

Authoring templates use a `.template` suffix to distinguish
them from configured instruction files.

For example:

```text
.github/ai-templates/activity/AGENTS.md.template
```

is intended to support creation of:

```text
activities/activity_name/AGENTS.md
```

Similarly:

```text
.github/ai-templates/activity/activity.instructions.md.template
```

may be used to create:

```text
.github/instructions/activity-name.instructions.md
```

Relative links in template content may target the
configured file's intended location rather than the
authoring template's location.

Validate those links after configuring the template.

Adjust relative paths when the destination directory
differs from the template's intended structure.

Do not treat an inactive template as an active instruction
file.

## Validation and Acceptance Testing

Validate AI-facing resources at two levels.

### Static Validation

Review:

- Required files.
- File naming conventions.
- YAML front matter.
- JSON configuration.
- Instruction scopes.
- Skill names and directory names.
- Internal links.
- External references when practical.
- Authoring placeholders.
- References to existing agents and skills.
- Consistency among related instructional resources.
- Repository formatting and line-ending conventions.

Run applicable repository validation checks.

Do not assume that successful static validation establishes
correct AI behavior.

### Behavioral Validation

Test representative learning and facilitation scenarios.

Include:

- Ordinary natural-language questions.
- Activity discovery.
- Activity-specific explanations.
- Direct examples and demonstrations.
- Technical troubleshooting.
- Constructive feedback.
- Support-post drafting.
- Extended learning.
- Faculty and presenter assistance.
- Specialized simulations.
- Multi-turn conversations.
- Responsible AI considerations.
- Privacy protection.
- Tool boundaries.
- Unavailable or inconsistent instructional resources.

Use synthetic examples and fictional participant information
when practical.

Do not expose real credentials, private learner information,
or confidential institutional information during testing.

Consult the maintained
[Acceptance Checks](acceptance-checks.md)
for detailed procedures.

## Client Compatibility

AI instruction discovery, custom agents, skill invocation,
tool availability, and configuration behavior vary across
clients and versions.

When validating a supported environment, record relevant
information about:

- Client and version.
- Selected model.
- Selected agent.
- Execution environment.
- Instructions discovered.
- Skills discovered.
- Explicit skill invocation.
- Automatic skill invocation.
- Tools actually available.
- Relevant settings.
- Observed behavior.
- Known limitations.

Validate GitHub.com and supported IDE environments
separately when relevant.

Do not assume that:

- A Markdown link automatically loads its destination.
- All clients discover the same instruction files.
- All clients support custom agents.
- All clients support agent skills.
- All clients support identical slash commands.
- A skill automatically selects an agent.
- A skill grants or restricts tool permissions.
- An agent always follows every instruction.
- A successful test guarantees future model behavior.

When specialized functionality is unavailable, prefer
equivalent conversational assistance when practical.

## Maintenance

When maintaining AI-facing resources:

- Preserve clear separation of responsibilities.
- Avoid unnecessary duplication.
- Keep instructions concise and relevant.
- Use established instructional sources of truth.
- Maintain accurate references.
- Review related resources after significant changes.
- Preserve applicable attribution and licensing.
- Follow repository formatting conventions.
- Remove obsolete course-template restrictions.
- Identify outdated or unsupported configuration settings.
- Review current client documentation.
- Repeat relevant acceptance tests.

Do not add functionality solely because an AI platform
supports it.

Introduce new agents, skills, instructions, configurations,
or dependencies only when they provide meaningful
educational or maintenance value.

## Authoritative Client Documentation

Consult current official documentation when developing
or validating AI-facing resources.

### GitHub Copilot

- [Custom Instructions](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)
- [Agent Skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)
- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)

### Visual Studio Code

- [Custom Instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Custom Agents](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [Custom Agent File Reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)
- [Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Migrating Customizations](https://code.visualstudio.com/docs/agent-customization/migrate-customizations)
- [AI-Powered Suggestions](https://code.visualstudio.com/docs/editing/ai-powered-suggestions)

Verify current documentation, supported features,
configuration properties, and client requirements when
making implementation decisions.

## Authoring Resources

| Resource | Purpose |
| --- | --- |
| [Activity AGENTS.md Template](activity/AGENTS.md.template) | Develop activity-specific AI guidance. |
| [Activity Instructions Template](activity/activity.instructions.md.template) | Develop optional path-specific Copilot instructions. |
| [Acceptance Checks](acceptance-checks.md) | Validate AI-facing resources and observed behavior. |

These resources support authorized activity development
and repository maintenance.

They do not impose additional requirements on ordinary
Hour of AI participants.

## Guiding Principles

**Stay curious. Experiment. Think critically. Innovate responsibly.**

Develop AI-facing resources that help people understand AI,
explore its possibilities, recognize its limitations, and
consider how it can contribute positively to society.

Prefer simplicity, accessibility, meaningful learning,
and maintainability over unnecessary technical complexity.

---

[Return to Hour of AI](../../README.md)
