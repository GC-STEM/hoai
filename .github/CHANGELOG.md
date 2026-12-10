<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers follow [Semantic Versioning](https://semver.org/).

<!--
List releases in reverse chronological order, with the newest first.

Use ISO 8601 dates: YYYY-MM-DD.

Group changes under the applicable headings:
- Added: New content, features, resources, or capabilities
- Changed: Changes to existing content, behavior, or requirements
- Deprecated: Content or functionality scheduled for removal
- Removed: Removed content, functionality, or requirements
- Fixed: Corrections to errors, defects, links, or instructions
- Security: Changes that address security or privacy concerns

ENTRY FORMAT

- **Scope:** Concise description of the change. **Impact:** Who or what is
  affected. **Action required:** Required action or "None." ([#issue-number])

Fields:
- Scope: Activity, instructional resource, file, platform, or tool affected
- Change: A concise, user-focused description of what changed
- Impact: Effect on learners, faculty, maintainers, workflows, or compatibility
- Action required: Steps users must take; use "None" when no action is needed
- Reference: Optional link to the related issue, pull request, or decision record

Consolidate related commits into meaningful changelog entries.
Do not create separate entries for minor revisions, formatting changes,
or successive commits addressing the same change.

Example:
- **Activity instructions:** Corrected an example explaining classification.
  **Impact:** Instructional accuracy; activity requirements are unchanged.
  **Action required:** None.
-->

## [Unreleased]

Changes introduced December 8–10, 2026.

### Added

- **Hour of AI repository:** Established the GC-STEM Hour of AI (HoAI)
  repository as a collection of reusable AI learning activities,
  instructional materials, and AI-assisted learning resources.
  **Impact:** Learners, faculty, presenters, and contributors have a
  centralized resource for AI literacy and responsible AI education.
  **Action required:** None.

- **AI for Oceans:** Added a beginner-friendly learning activity adapted
  from Code.org's AI for Oceans, including activity documentation,
  presentation materials, AI-facing guidance, and licensing information.
  **Impact:** Learners can explore machine learning, classification,
  training data, bias, and responsible AI use.
  **Action required:** None.

- **Tech Ethics:** Added a 50-minute scenario-based learning activity,
  including a lesson plan, presentation, illustrations, discussion
  questions, and activity-specific AI guidance.
  **Impact:** Learners can explore technical feasibility, commercial
  viability, ethical responsibility, and societal impacts of AI.
  **Action required:** None.

- **Corporate role-playing:** Added nine fictional corporate officer
  personas, printable role cards, role summaries, detailed role profiles,
  and an ethical spectrum for Tech Ethics.
  **Impact:** Learners and presenters can explore competing corporate
  priorities and ethical perspectives through human-controlled,
  AI-controlled, or mixed leadership teams.
  **Action required:** Presenters should review applicable role profiles
  before facilitating corporate discussions.

- **Tech Ethics surveys:** Added 12 fixed-response survey questions with
  opportunities for optional narrative responses.
  **Impact:** Learners can participate as Advisory Board members and
  evaluate fictional business opportunities.
  **Action required:** None for learners. Presenters may configure the
  questions in an appropriate survey tool.

- **Activity catalog:** Added a centralized catalog of available HoAI
  activities, learning objectives, participation options, and
  instructional resources.
  **Impact:** Learners and presenters can discover and select suitable
  learning activities.
  **Action required:** None.

- **HoAI Learning Companion:** Added a general-purpose custom AI agent
  supporting activity discovery, conceptual explanations, troubleshooting,
  constructive feedback, extended learning, and presenter assistance.
  **Impact:** Visitors can receive contextual AI-assisted learning
  support in compatible environments.
  **Action required:** None. Custom agent usage is optional.

- **C-Suite Simulator:** Added a specialized custom AI agent supporting
  individual and multi-officer corporate simulations for Tech Ethics.
  **Impact:** Learners and presenters can explore competing corporate
  perspectives and supplement unavailable human officers.
  **Action required:** None. AI-assisted simulations are optional.

- **Agent skills:** Added reusable skills for activity discovery,
  extended learning, and Tech Ethics corporate role-playing.
  **Impact:** Compatible AI assistants can provide specialized,
  reusable learning procedures.
  **Action required:** None.

- **Activity-specific Copilot instructions:** Added shared instructions
  applicable to current and future activities under `activities/`.
  **Impact:** Compatible Copilot environments receive contextual
  guidance for accessible, exploratory, and responsible AI learning.
  **Action required:** None.

- **Activity development resources:** Added human-facing guidance for
  developing reusable instructional activities, lesson plans,
  presentations, and AI-facing resources.
  **Impact:** Faculty and contributors have a consistent activity
  development framework.
  **Action required:** Contributors should consult the applicable
  authoring guidance when developing new activities.

- **AI resource validation:** Added static validation of active AI
  Markdown resources, including YAML front matter, skill names,
  directory structures, instruction scopes, declared tools, and
  unresolved authoring placeholders. Expanded CI regression tests.
  **Impact:** Maintainers can identify AI configuration defects
  through automated repository validation.
  **Action required:** Maintainers should run applicable validation
  checks when modifying AI-facing resources.

- **Licensing:** Added Creative Commons Attribution-NonCommercial-
  ShareAlike 4.0 International licensing for original and applicable
  adapted instructional materials.
  **Impact:** Faculty and contributors can reuse and adapt applicable
  resources subject to their licensing conditions.
  **Action required:** Observe applicable attribution, NonCommercial,
  ShareAlike, and third-party licensing requirements.

### Changed

- **Repository architecture:** Adapted the inherited GC-STEM course
  repository structure for reusable, non-graded, and non-credit
  Hour of AI learning experiences. Organized instructional resources
  under `activities/` rather than `courses/`.
  **Impact:** Activities can be maintained and reused independently
  of individual courses or scheduled events.
  **Action required:** Update references to relocated resources when
  using older repository copies.

- **Repository documentation:** Refactored repository, activity,
  GitHub configuration, and Visual Studio Code documentation to
  reflect the HoAI audience, instructional approach, and AI-assisted
  learning capabilities.
  **Impact:** Learners, faculty, and contributors receive guidance
  appropriate to HoAI rather than credit-bearing coursework.
  **Action required:** None.

- **AI for Oceans:** Updated presentation materials for a 55-minute
  synchronous online session and expanded guidance for AI-assisted
  learning, experimentation, interdisciplinary applications, and
  continued exploration.
  **Impact:** Learners and presenters have additional opportunities
  for independent and facilitated learning.
  **Action required:** Presenters should use the current instructional
  resources.

- **Tech Ethics facilitation:** Expanded the instructional approach
  to incorporate corporate leadership discussions, Advisory Board
  participation, surveys, and optional AI-controlled officers.
  **Impact:** Learners can explore ethical dilemmas through competing
  professional and stakeholder perspectives.
  **Action required:** Presenters should review the updated lesson
  plan, survey questions, and corporate officer resources.

- **Repository AI guidance:** Refactored inherited Course Mentor
  and student mentoring guidance for exploratory, non-graded,
  and non-credit learning. Expanded support for direct explanations,
  worked examples, experimentation, and responsible AI practices.
  **Impact:** AI assistants can provide flexible assistance without
  unnecessary restrictions inherited from credit-bearing courses.
  **Action required:** None.

- **Existing agent skills:** Adapted activity comprehension,
  troubleshooting, constructive feedback, and support-post drafting
  procedures for HoAI learners and presenters.
  **Impact:** Reusable AI skills support a broader range of learning
  and instructional tasks.
  **Action required:** None.

- **AI authoring templates:** Refactored authoring documentation and
  templates for activity-specific AI guidance and optional scoped
  Copilot instructions.
  **Impact:** Contributors can develop consistent AI-facing resources
  for new activities.
  **Action required:** Use the updated templates when developing
  new AI-facing resources.

- **AI acceptance checks:** Expanded acceptance procedures to address
  static validation, instructional accuracy, custom agent behavior,
  skill invocation, simulations, responsible AI, privacy, tool
  boundaries, and client compatibility.
  **Impact:** Maintainers have a more comprehensive framework for
  evaluating AI-assisted learning resources.
  **Action required:** Perform applicable acceptance checks before
  describing AI-facing resources as validated.

- **Continuous integration:** Refactored the required-file manifest,
  repository validation scripts, regression tests, and CI
  documentation to reflect HoAI resources and configuration.
  **Impact:** Automated validation covers additional repository
  and AI-facing requirements.
  **Action required:** Maintain the required-file manifest when
  adding, renaming, or removing essential resources.

- **Development environment:** Refined EditorConfig, Git attributes,
  Git ignore rules, and Visual Studio Code settings for consistent
  cross-platform editing and repository maintenance.
  **Impact:** Contributors benefit from consistent formatting
  and line-ending policies.
  **Action required:** None.

### Removed

- **High-Low Game:** Removed inherited demonstration materials,
  templates, and instructions unrelated to HoAI activities.
  **Impact:** The repository focuses on its intended AI learning
  activities.
  **Action required:** None.

- **Course Mentor:** Removed the inherited Course Mentor custom agent
  and replaced it with the HoAI Learning Companion.
  **Impact:** AI assistance is aligned with HoAI learning objectives
  and participation requirements.
  **Action required:** Select the HoAI Learning Companion instead
  of the Course Mentor when using compatible custom agent features.

- **Course-specific mentoring restrictions:** Removed inherited
  student mentoring instructions and instructor integrity planning
  resources that do not apply to non-graded HoAI activities.
  **Impact:** Reduced unnecessary restrictions and maintenance
  requirements while retaining responsible AI guidance.
  **Action required:** None.

### Fixed

- **Internal links:** Corrected documentation links and resource
  paths following repository restructuring.
  **Impact:** Learners and contributors can navigate relocated
  instructional resources.
  **Action required:** None.

- **Terminology:** Corrected inconsistent references to courses,
  students, instructors, activities, and AI learning assistance.
  **Impact:** Documentation more accurately reflects the HoAI
  audience and instructional environment.
  **Action required:** None.

- **Configuration consistency:** Corrected inconsistencies among
  repository validation requirements, Git attributes, EditorConfig,
  and Visual Studio Code line-ending settings.
  **Impact:** Improved cross-platform repository compatibility
  and configuration consistency.
  **Action required:** None.

- **Repository validation:** Added the missing Facilitate Activity skill
  and populated the AI for Oceans lesson plan to address required-file
  validation failures and broken internal references.
  **Impact:** Restores essential instructional and AI-facing resources
  and addresses identified CI validation errors.
  **Action required:** None.

<!--
When publishing the first versioned release, move the applicable
Unreleased entries into a release section.

## [X.Y.Z] - YYYY-MM-DD

Use this format if a release must be withdrawn:

## [X.Y.Z] - YYYY-MM-DD [YANKED]

Explain why the release was withdrawn and identify the replacement version.

[Unreleased]: https://github.com/GC-STEM/hoai/compare/vX.Y.Z...HEAD
[X.Y.Z]: https://github.com/GC-STEM/hoai/releases/tag/vX.Y.Z
-->

[Unreleased]: https://github.com/GC-STEM/hoai/commits/main/
