<!-- To see this file in a clean, formatted view, select ▼ in the upper-right corner of the editor pane, then select "Markdown Preview".-->

# Visual Studio Code Configuration (`.vscode/`)

[Visual Studio Code (VS Code)](https://code.visualstudio.com/)
is an optional editor for exploring, developing, and
maintaining Hour of AI (HoAI) resources.

VS Code is not required to participate in the core
Hour of AI activities.

Most learners can begin with the
[Activity Catalog](../activities/README.md)
using a web browser.

## Why Use VS Code?

VS Code may be useful when you want to:

- Explore repository files.
- Read and preview Markdown documents.
- Experiment with programming examples.
- Use GitHub Copilot as a learning companion.
- Explore custom AI agents and skills.
- Develop instructional materials.
- Maintain repository resources.

## Getting Started

### Learners

If you want to use VS Code for AI-assisted learning:

1. Install VS Code.
2. Obtain a local copy of the HoAI repository.
3. Open the repository folder in VS Code.
4. Configure GitHub Copilot if you want to use it.
5. Open Copilot Chat and begin asking questions.

These steps are optional.

GitHub Copilot may require an account and an
appropriate plan or service entitlement.

See the official
[GitHub Copilot documentation](https://docs.github.com/en/copilot)
for current setup instructions.

### Faculty and Contributors

VS Code provides a convenient environment for
maintaining Markdown documentation, AI-facing
resources, and repository configuration.

Use the
[AI Authoring Guide](../.github/ai-templates/README.md)
when developing or maintaining AI-assisted
learning experiences.

## GitHub Copilot

### HoAI Learning Companion

The
[HoAI Learning Companion](../.github/agents/hoai-learning-companion.agent.md)
supports general AI learning and exploration.

When custom agents are supported by your Copilot
client, select HoAI Learning Companion in the
agent selection interface.

Try asking:

> Help me discover an Hour of AI activity that
> aligns with my interests.

> Explain how a machine learning model learns
> from training examples.

> Help me investigate this unexpected result
> one step at a time.

### C-Suite Simulator

The
[C-Suite Simulator](../.github/agents/c-suite-simulator.agent.md)
supports the Tech Ethics activity.

When available, select C-Suite Simulator to
represent fictional corporate officers.

Try asking:

> Represent the CFO, CTO, and CCEO during
> a discussion of the premium parking proposal.

See [Tech Ethics](../activities/tech_ethics/README.md)
for additional information.

### Agent Skills

Repository skills provide reusable procedures
for learning and instructional support.

In supported environments, skills may be invoked
explicitly or selected automatically.

Examples of skill commands, where supported:

| Skill Command | Purpose |
| --- | --- |
| `/discover-activities` | Find suitable activities |
| `/understand-activity` | Understand activity concepts and instructions |
| `/debug-my-attempt` | Investigate errors and unexpected behavior |
| `/review-my-work` | Receive feedback and suggested improvements |
| `/draft-support-post` | Prepare support requests and feedback |
| `/extend-learning` | Explore additional learning opportunities |
| `/facilitate-activity` | Prepare and facilitate learning experiences |
| `/tech-ethics-roleplay` | Simulate corporate leadership discussions |

You can also describe your request using ordinary
conversational language.

A skill does not automatically select a custom
agent or grant additional tool permissions.

### Client Compatibility

Custom agents, skills, instruction discovery, and
tool availability depend on your client, version,
model, plan, and configuration.

If specialized functionality is unavailable,
provide the relevant activity resources as context
and ask your AI assistant for conversational
assistance.

Do not assume every instruction file has been
automatically loaded.

## Workspace Configuration

| File | Purpose |
| --- | --- |
| [extensions.json](extensions.json) | Recommended and discouraged VS Code extensions |
| [settings.json](settings.json) | Shared editor and workspace settings |
| [mcp.json](mcp.json) | Repository-level MCP server configuration |
| `README.md` | This configuration guide |

### extensions.json

Extensions add functionality to VS Code.

Recommended extensions support activities such as:

- Markdown authoring and preview.
- Spell checking.
- Document formatting.
- Diagram editing.
- Python development.
- Repository maintenance.

You do not need to install every recommended
extension to explore HoAI activities.

### settings.json

Shared workspace settings support consistent
formatting, editing, and documentation.

The current configuration also disables Copilot
inline completions and next-edit suggestions.

This configuration is intended to emphasize
conversational AI-assisted learning rather than
automatic editing suggestions.

It does not independently guarantee the tools
or capabilities available in Copilot Chat.

Use personal VS Code settings for individual
preferences when appropriate.

### mcp.json

Model Context Protocol (MCP) allows compatible
AI assistants to connect to external tools and
information sources.

No repository-level MCP servers are currently
configured.

No MCP server is required for ordinary HoAI
learning activities.

An empty repository configuration does not
necessarily disable servers configured elsewhere.

## Responsible AI Use

When using AI assistants:

- Evaluate generated information critically.
- Verify important factual claims.
- Protect personal and confidential information.
- Review proposed changes before applying them.
- Understand which tools and permissions are available.

The HoAI Learning Companion and C-Suite Simulator
are designed for conversational, read-only assistance.

Instruction files do not independently enforce
security boundaries.

## Repository Maintenance

Contributors should preserve shared configuration
unless an intentional change is appropriate.

Follow repository formatting conventions and
applicable AI-facing guidance.

Run relevant repository validation checks after
changing shared configuration.

See the [CI Guide](../.github/ci/README.md).

## Additional Resources

- [Visual Studio Code](https://code.visualstudio.com/)
- [GitHub Copilot](https://docs.github.com/en/copilot)
- [VS Code Custom Instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [VS Code Custom Agents](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [VS Code Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills)

## Help and Support

Use [GitHub Issues](https://github.com/GC-STEM/hoai/issues)
to report repository configuration problems or
suggest improvements.

---

[Return to Hour of AI](../README.md)
