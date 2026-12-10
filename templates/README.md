# Hour of AI Activity Development

This directory provides guidance for developing
reusable Hour of AI (HoAI) learning activities.

Activities should encourage curiosity, experimentation,
critical thinking, interdisciplinary exploration,
and responsible AI use.

## Design Principles

Develop activities that:

- Have clear and meaningful learning objectives.
- Connect AI concepts to real-world applications.
- Accommodate diverse backgrounds and experience levels.
- Minimize unnecessary technical and financial barriers.
- Support meaningful observation and participation.
- Encourage experimentation and reflection.
- Integrate responsible AI considerations.
- Support continued learning.

HoAI activities are primarily introductory,
exploratory, non-graded, and non-credit.

Advanced activities may be developed when appropriate,
provided their prerequisites are clearly identified.

## Activity Development Workflow

1. Identify the activity's purpose and intended audience.
2. Establish learning objectives.
3. Identify required and optional resources.
4. Develop the learning experience.
5. Prepare instructional and supporting materials.
6. Address accessibility and responsible AI considerations.
7. Create activity-specific AI guidance.
8. Review attribution and licensing.
9. Validate instructional and technical resources.
10. Update the activity catalog.

## Recommended Activity Structure

```text
activities/
└── activity_name/
    ├── README.md
    ├── AGENTS.md
    ├── LICENSE
    ├── lesson_plan.md
    ├── presentation.pptx
    └── assets/
```

Include only resources appropriate to the activity.

Additional directories and files may support
demonstrations, experiments, code examples,
datasets, surveys, or role-playing.

## File Responsibilities

| Resource | Purpose |
| --- | --- |
| `README.md` | Participant-facing overview and instructions |
| `AGENTS.md` | Activity-specific AI guidance |
| `lesson_plan.md` | Instructional sequence and facilitation |
| `presentation.pptx` | Slides and speaker notes, when appropriate |
| `assets/` | Supporting graphics and instructional materials |
| `LICENSE` | Applicable licensing information |

## Activity README Template

Use a structure such as:

```markdown
# [Activity Title]

[Essential question or introductory description.]

## Activity Overview

| Attribute | Description |
| --- | --- |
| Audience | |
| Difficulty | |
| Duration | |
| Prerequisites | |
| Programming | |
| Mathematics | |
| Software | |
| Account | |
| Cost | |
| Delivery | |

## Learning Objectives

- [Learning objective.]
- [Learning objective.]

## Getting Started

[Participant instructions.]

## AI-Assisted Learning

[Optional AI-assisted learning guidance.]

## Faculty and Presenters

[Instructional resources and facilitation guidance.]

## Keep Exploring

[Optional continued learning opportunities.]

## Attribution and License

[Original sources, modifications, and applicable licenses.]
```

Adapt this structure to the activity.

Do not introduce unnecessary sections or requirements.

## Lesson Plan Development

Include applicable components:

- Activity overview.
- Audience and prerequisites.
- Learning objectives.
- Required and optional resources.
- Presenter preparation.
- Instructional sequence and timing.
- Demonstrations and experiments.
- Discussion questions.
- Accessibility and participation alternatives.
- Contingency approaches.
- Key takeaways.
- Extended learning.
- Attribution and licensing.

Use existing activity lesson plans as examples.

## Presentation Development

Follow KISS and the 7 Cs of effective communication.

- Present one primary concept or question per slide.
- Minimize on-screen text.
- Use readable fonts and accessible color contrast.
- Use meaningful graphics and examples.
- Explain important visual information.
- Include presenter guidance in speaker notes.
- Preserve applicable attribution.

A presentation is not required when the activity
can be delivered effectively using other resources.

## AI-Assisted Learning

Develop activity-specific `AGENTS.md` guidance
when appropriate.

Reuse existing custom agents and skills whenever
practical.

Consult:

- [AI Authoring Guide](../.github/ai-templates/README.md)
- [Activity AGENTS.md Template](../.github/ai-templates/activity/AGENTS.md.template)
- [Optional Copilot Instructions Template](../.github/ai-templates/activity/activity.instructions.md.template)
- [AI Acceptance Checks](../.github/ai-templates/acceptance-checks.md)

Keep instructional content and reusable AI procedures
in their appropriate resources.

## Existing Activity Examples

| Activity | Development Example |
| --- | --- |
| [AI for Oceans](../activities/ai_for_oceans/README.md) | Adaptation of an existing interactive educational activity |
| [Tech Ethics](../activities/tech_ethics/README.md) | Original scenario-based learning, surveys, and corporate role-playing |

Use these activities as examples rather than mandatory
structural templates.

## Quality Checklist

Before publishing a new activity, verify that:

- Learning objectives are meaningful and accurate.
- Instructions are clear and accessible.
- Required resources are identified.
- Timing is realistic.
- Participation alternatives are available when practical.
- Responsible AI considerations are addressed.
- Supporting materials are consistent.
- AI-facing resources have been reviewed.
- Attribution and licensing are documented.
- Relevant links and examples have been checked.
- The activity catalog has been updated.
- Remaining limitations are documented.

## Repository Maintenance

Follow:

- [Repository AI Guidance](../AGENTS.md)
- [Repository Validation Guide](../.github/ci/README.md)

Keep activities self-contained and reusable.

Avoid unnecessary dependencies and duplication.

## Guiding Principles

**Stay curious. Experiment. Think critically. Innovate responsibly.**

---

[Return to Hour of AI](../README.md)
