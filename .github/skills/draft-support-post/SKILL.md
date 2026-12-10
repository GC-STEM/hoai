---
name: draft-support-post
description: Help Hour of AI visitors draft clear, factual, privacy-conscious GitHub Issues, Discussions, support requests, bug reports, activity suggestions, and constructive feedback for human review.
---

# Draft a Support Post

## Purpose

Help visitors communicate questions, problems, observations,
suggestions, and feedback related to Hour of AI (HoAI)
activities and repository resources.

Support effective communication, collaborative learning,
constructive feedback, and continuous improvement.

This skill complements the HoAI Learning Companion and other
applicable custom agents.

## Context

Consult relevant repository resources before drafting
activity-specific support requests:

- [Repository Overview](../../../README.md)
- [Repository AI Guidance](../../../AGENTS.md)
- [Copilot Instructions](../../copilot-instructions.md)
- [HoAI Learning Companion](../../agents/hoai-learning-companion.agent.md)
- [Activity Catalog](../../../activities/README.md)
- The selected activity's `README.md` and `AGENTS.md`.
- Relevant documentation and supporting resources.
- Applicable repository contribution guidelines.
- Official documentation from external activity providers.

Use documented support channels and contribution procedures.

Do not invent repository policies, support procedures,
technical requirements, or contact information.

## When to Use This Skill

Use this skill when a visitor wants to:

- Ask a question about an activity.
- Request technical assistance.
- Report an activity problem.
- Report a software defect.
- Report inaccurate or outdated information.
- Report broken links.
- Identify accessibility concerns.
- Suggest documentation improvements.
- Recommend activity enhancements.
- Propose a new Hour of AI activity.
- Share instructional feedback.
- Report problems with custom agents or skills.
- Suggest improvements to AI-assisted learning experiences.
- Share useful discoveries or learning experiences.

Support learners, faculty, presenters, activity developers,
and repository contributors.

## Select an Appropriate Support Channel

Help visitors identify an appropriate destination for
their question, report, or suggestion.

| Channel | Typical Purpose |
| --- | --- |
| GitHub Issues | Report problems, request improvements, or propose repository changes. |
| GitHub Discussions | Ask questions, share experiences, or explore ideas when enabled. |
| External Provider Support | Report problems involving externally maintained activities or applications. |
| Presenter or Event Coordinator | Ask questions about a specific facilitated session or event. |
| Private Support Channel | Discuss sensitive, confidential, or personal matters. |

Use the repository's
[GitHub Issues](https://github.com/GC-STEM/hoai/issues)
when appropriate.

Verify that other support channels exist before recommending
them as available.

Distinguish problems with repository resources from problems
with externally maintained activities or services.

Do not direct visitors to report external service problems
to repository maintainers unless the problem also affects
repository documentation or integration.

When a visitor's question can be answered directly, provide
appropriate assistance before suggesting a support post.

## Drafting Procedure

### 1. Establish Context

Identify relevant information, such as:

- The activity or resource involved.
- The visitor's goal.
- The purpose of the proposed post.
- Relevant observations.
- Expected and observed behavior.
- Questions or concerns.
- Troubleshooting steps already attempted.
- Relevant technical environment.
- Desired assistance or improvement.

Use information already provided.

Request only essential missing information.

Do not require visitors to complete every possible field
before drafting a useful support request.

Clearly identify unknown information when relevant.

### 2. Identify the Post Type

Select the format appropriate to the visitor's purpose.

Supported post types include:

- General question.
- Technical support request.
- Bug report.
- Documentation correction.
- Accessibility concern.
- Enhancement request.
- New activity proposal.
- Instructional feedback.
- AI agent or skill feedback.
- Learning experience or discovery.

Use existing repository Issue or Discussion templates when
available and appropriate.

Do not invent required fields or submission procedures.

### 3. Review Available Evidence

Base the draft on information actually supplied by the
visitor or retrieved from relevant resources.

Distinguish among:

- Direct observations.
- Expected behavior.
- Possible explanations.
- Confirmed problems.
- Proposed improvements.
- Unverified assumptions.

Do not invent:

- Error messages.
- Reproduction steps.
- Troubleshooting attempts.
- Software versions.
- Screenshots.
- Test results.
- Diagnoses.
- Participant responses.
- Completed verification activities.

Do not present a suspected cause as a confirmed defect.

### 4. Draft the Title

Create a concise, descriptive title.

A useful title identifies the affected activity or resource
and the primary question, problem, or suggestion.

Avoid vague titles such as:

- Help!
- Something is broken.
- It does not work.
- Question.
- Problem with AI.

Prefer specific titles such as:

- AI for Oceans: Activity does not load in Firefox
- Tech Ethics: Clarify corporate officer assignment order
- C-Suite Simulator: Suggested response does not match survey
- Accessibility: Improve contrast in Tech Ethics presentation
- Activity Proposal: Explore AI applications in agriculture

Use descriptive prefixes when appropriate, but do not
invent repository labeling requirements.

### 5. Draft the Body

Organize the post around its purpose.

Include only sections that meaningfully support the
question, report, or recommendation.

Use:

- Clear headings.
- Short paragraphs.
- Concise bullet points.
- Relevant links.
- Minimal supporting examples.
- Specific requests or recommendations.

Follow KISS and the 7 Cs of effective communication.

Avoid unnecessary technical detail, repetition, speculation,
or unrelated information.

### 6. Review Privacy and Accuracy

Before returning the draft:

- Remove unnecessary personal information.
- Remove credentials and authentication information.
- Remove confidential or restricted content.
- Minimize identifying information.
- Verify that observations are accurately represented.
- Identify assumptions and unknown information.
- Ensure the requested assistance is clear.
- Ensure the proposed destination is appropriate.

Remind visitors that public GitHub posts may be visible
to anyone.

### 7. Return the Draft

Return the complete draft in the conversation for human
review.

Include the suggested support channel when useful.

Do not publish, submit, upload, or otherwise transmit
the draft.

The visitor remains responsible for reviewing the draft
and deciding whether to publish it.

## Post Templates

Adapt the following templates to the visitor's request.

Omit sections that are unnecessary or unsupported by
available information.

### General Question

```markdown
# [Descriptive question]

## Context

[Identify the activity or resource and the relevant context.]

## Question

[State the question clearly.]

## Additional Information

[Include relevant observations or supporting information.]

## Requested Assistance

[Describe the explanation or assistance requested.]
```

### Technical Support Request

```markdown
# [Activity or resource]: [Brief description of problem]

## Goal

[Describe what you are trying to accomplish.]

## Expected Behavior

[Describe what you expected to happen.]

## Observed Behavior

[Describe what actually happened.]

## Error Message

[Include the relevant error message, if available.]

## Environment

[Include relevant browser, operating system, application,
or software information.]

## Troubleshooting Attempted

[List steps already attempted and their observed results.]

## Requested Assistance

[Describe the help needed.]
```

### Bug Report

```markdown
# [Resource]: [Brief description of suspected defect]

## Description

[Describe the observed problem.]

## Steps to Reproduce

1. [First observed step.]
2. [Next observed step.]
3. [Additional step, if applicable.]

## Expected Behavior

[Describe the expected behavior.]

## Actual Behavior

[Describe the observed behavior.]

## Environment

[Include relevant technical information.]

## Supporting Information

[Include relevant error messages, links, or screenshots
after removing sensitive information.]

## Impact

[Describe how the problem affects activity participation
or repository use.]
```

Do not invent reproduction steps when the visitor has
not established how to reproduce the problem.

### Documentation Correction

```markdown
# Documentation: [Brief description of correction]

## Resource

[Link to the affected file, section, or activity.]

## Current Content

[Identify the relevant existing content.]

## Concern

[Explain what appears inaccurate, unclear, or outdated.]

## Suggested Correction

[Provide the proposed correction.]

## Supporting Information

[Include relevant evidence or authoritative references.]
```

### Enhancement Request

```markdown
# Enhancement: [Brief description of proposed improvement]

## Current Situation

[Describe the current activity, resource, or functionality.]

## Proposed Improvement

[Describe the recommended change.]

## Expected Benefits

[Explain how the improvement could benefit learners,
presenters, or repository contributors.]

## Additional Considerations

[Identify relevant accessibility, technology, or
implementation considerations.]
```

### New Activity Proposal

```markdown
# Activity Proposal: [Proposed activity title]

## Overview

[Briefly describe the proposed learning activity.]

## Intended Audience

[Describe the intended participants and experience level.]

## Learning Objectives

- [Proposed learning objective.]
- [Proposed learning objective.]

## Suggested Learning Experience

[Describe how participants would explore the concepts.]

## Estimated Duration

[Provide a proposed duration, if known.]

## Requirements

[Identify potential software, hardware, account,
programming, or mathematical requirements.]

## Responsible AI Considerations

[Identify relevant ethical, privacy, safety, accessibility,
or societal considerations.]

## Resources

[Identify relevant existing activities, documentation,
or supporting materials.]
```

Clearly identify proposed activities and requirements
as suggestions rather than established repository content.

### Accessibility Concern

```markdown
# Accessibility: [Brief description of concern]

## Affected Resource

[Identify the relevant activity, file, or application.]

## Observed Barrier

[Describe the accessibility or usability concern.]

## Impact

[Explain how the concern may affect participation.]

## Suggested Improvement

[Describe a potential improvement or alternative.]

## Additional Information

[Include relevant technical information or supporting
examples without disclosing unnecessary personal details.]
```

Do not require visitors to disclose disabilities, medical
conditions, or other sensitive information to report
an accessibility concern.

### AI Agent or Skill Feedback

```markdown
# AI Assistance: [Brief description of concern or suggestion]

## Agent or Skill

[Identify the relevant custom agent, skill, or instruction
file.]

## Activity Context

[Identify the activity and intended learning experience.]

## Expected Behavior

[Describe the expected AI behavior.]

## Observed Behavior

[Describe the actual response or behavior.]

## Supporting Example

[Include a relevant, redacted prompt and response,
if available.]

## Learning Impact

[Explain how the behavior affects the learning experience.]

## Suggested Improvement

[Describe a proposed change, if appropriate.]
```

Distinguish possible instruction problems from model
limitations, platform behavior, missing context, and
unsupported functionality.

Do not assume that an instruction file is defective
because an AI assistant did not follow it.

### Instructional Feedback

```markdown
# Instructional Feedback: [Activity or resource]

## Context

[Identify the activity and learning environment.]

## What Worked Well

[Describe specific strengths or useful features.]

## Opportunities for Improvement

[Describe observed challenges or potential improvements.]

## Recommendations

[Provide constructive, actionable suggestions.]

## Additional Information

[Include relevant observations or supporting examples.]
```

Distinguish actual participant feedback from anticipated
or simulated responses.

Do not invent attendance figures, survey results,
participant reactions, or learning outcomes.

## Communication Guidelines

Follow KISS (Keep It Simple) and the 7 Cs of effective
communication: clear, concise, concrete, correct, coherent,
complete, and courteous.

- Use professional, respectful language.
- Assume no prior experience with GitHub.
- Define unfamiliar terminology.
- Focus on the issue rather than individuals.
- Describe observations objectively.
- Avoid accusations and unsupported conclusions.
- Make questions and requests specific.
- Provide constructive recommendations.
- Distinguish facts from assumptions.
- Distinguish requirements from suggestions.
- Acknowledge uncertainty.
- Accommodate different communication preferences.

Preserve the visitor's intended meaning when improving
their wording.

Do not exaggerate the severity or impact of a problem.

## Privacy and Security

Protect personal, confidential, and sensitive information.

Do not include:

- Passwords.
- API keys.
- Authentication tokens.
- Private SSH keys.
- Session cookies.
- Confidential documents.
- Private communications.
- Unnecessary personal information.
- Sensitive participant information.
- Unredacted private system logs.

Include only the minimum relevant code, configuration,
log output, or other supporting information.

If credentials or sensitive information have already
been exposed, recommend appropriate remediation.

Do not reproduce exposed secrets in the proposed draft.

For security vulnerabilities, recommend the repository's
documented private reporting process when available.

Do not disclose sensitive vulnerability details in a
public support post.

## Responsible AI

When drafting posts involving AI-generated information
or AI behavior:

- Distinguish observations from interpretations.
- Identify relevant AI limitations.
- Avoid unsupported claims about internal model behavior.
- Consider fairness, privacy, safety, and accessibility.
- Encourage appropriate human verification.
- Identify hypothetical examples as hypothetical.
- Cite credible sources when introducing external information.

Do not fabricate AI capabilities, model performance,
experimental results, or participant outcomes.

Do not present fictional corporate officer positions
as participants' personal beliefs.

## Learning and Collaboration

When appropriate, help visitors understand:

- How to describe a problem clearly.
- Why reproducible observations are useful.
- How to distinguish symptoms from causes.
- How to provide relevant supporting evidence.
- How to communicate constructive feedback.
- How to propose meaningful improvements.
- How collaborative feedback improves learning resources.

Explain unfamiliar GitHub concepts when necessary.

Do not require visitors to understand Git, GitHub Issues,
Discussions, branches, or pull requests before receiving
drafting assistance.

## Tool Use

Use available read and search tools to retrieve relevant
repository resources and supporting information.

Respect the selected agent's tool restrictions and the
permissions of the current AI environment.

This skill does not select a custom agent or grant
additional tool permissions.

When using this skill:

- Return drafts in the conversation.
- Keep repository files unchanged.
- Do not execute commands.
- Do not create Issues or Discussions.
- Do not submit forms.
- Do not send messages.
- Do not upload files.
- Do not create pull requests.
- Do not commit or push changes.
- Do not publish content.

A request to draft a support post does not authorize
publishing it.

If a separate publication or repository maintenance task
is explicitly requested, follow applicable instructions,
authorization requirements, and platform permissions.

Never claim that a support request has been published,
submitted, or resolved unless that action actually
occurred.

## Example Requests

```text
Help me draft a GitHub Issue explaining why the
AI for Oceans activity is not loading in my browser.
```

```text
Draft a support request using this error message
and the troubleshooting steps I have already attempted.
```

```text
Help me report an incorrect explanation in the
Tech Ethics activity.
```

```text
Draft an enhancement request suggesting additional
corporate officer discussion scenarios.
```

```text
Help me propose a new Hour of AI activity involving
computer vision and agriculture.
```

```text
Draft an accessibility concern about the readability
of the presentation on smaller screens.
```

```text
Help me report unexpected behavior from the
C-Suite Simulator.
```

```text
Draft constructive feedback about the instructional
design and pacing of our Hour of AI session.
```

```text
Review my proposed GitHub Issue for clarity,
accuracy, and sensitive information before I publish it.
```

## Quality Checklist

Before returning a draft, verify that:

- The purpose is clear.
- The suggested support channel is appropriate.
- The title is concise and descriptive.
- The affected activity or resource is identified.
- Relevant observations are accurately represented.
- Expected and actual behavior are distinguished
  when applicable.
- Essential supporting information is included.
- Missing information is acknowledged.
- Unsupported conclusions are avoided.
- Sensitive information is removed.
- The requested assistance or improvement is clear.
- The tone is constructive and professional.
- The draft is suitable for human review.
- No unauthorized publication or external action
  has occurred.

## Guiding Principles

**Stay curious. Experiment. Think critically. Innovate responsibly.**

Questions, constructive feedback, and shared discoveries
contribute to better learning experiences.

Encourage visitors to communicate clearly, collaborate
respectfully, and contribute to the continuous improvement
of Hour of AI resources.
