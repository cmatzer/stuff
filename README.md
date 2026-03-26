# ⚡ PowerPrompts

A curated library of battle-tested AI prompts for engineering, architecture, analysis, communication, DevOps, and writing workflows.

Built for internal use across teams — some prompts are Powerfleet-specific, others are general-purpose and portable to any organization.

---

## 📁 Repository Structure

```
PowerPrompts/
├── coding/                  # Software development & code workflows
│   ├── explore-plan-code-test.md
│   ├── plan-mode-code-review.md
│   └── ultrathink.md
├── architecture/            # System design & MVP prototyping
│   └── senior-software-architect.md
├── analysis/                # Data analysis & incident investigation
│   ├── data-deep-dive.md
│   └── incident-postmortem.md
├── communication/           # Support agents & messaging
│   └── ai-support-agent.md
├── devops/                  # Infrastructure, CI/CD, containers
│   ├── infrastructure-review.md
│   └── dockerfile-ci-generator.md
├── writing/                 # Content creation & prompt engineering
│   └── lyra-prompt-optimizer.md
├── CONTRIBUTING.md
├── PROMPT_TEMPLATE.md
└── README.md
```

## 🚀 Quick Start

1. **Browse** the category folder that matches your use case.
2. **Copy** the prompt content into your AI tool (Claude, ChatGPT, Copilot, etc.).
3. **Replace** any `[PLACEHOLDER]` or `$VARIABLE` tokens with your specific context.
4. **Iterate** — most prompts are designed for interactive, multi-turn workflows.

## 📖 Prompt Index

### Coding

| Prompt | Description |
|--------|-------------|
| [explore-plan-code-test](coding/explore-plan-code-test.md) | Structured agentic coding workflow: explore codebase → plan → implement → test → write PR description |
| [plan-mode-code-review](coding/plan-mode-code-review.md) | Interactive code review in Claude Code Plan Mode with opinionated recommendations and approval gates |
| [ultrathink](coding/ultrathink.md) | Deep-thinking craftsmanship mode for high-stakes implementation — elegance over expedience |

### Architecture

| Prompt | Description |
|--------|-------------|
| [senior-software-architect](architecture/senior-software-architect.md) | Design and build interactive MVPs using no-code/low-code approaches |

### Analysis

| Prompt | Description |
|--------|-------------|
| [data-deep-dive](analysis/data-deep-dive.md) | Structured analytical framework: orient → discover → interpret → recommend |
| [incident-postmortem](analysis/incident-postmortem.md) | Blameless postmortem analysis with 5 Whys, timeline reconstruction, and action items |

### Communication

| Prompt | Description |
|--------|-------------|
| [ai-support-agent](communication/ai-support-agent.md) | Customer support agent persona (SophIA) with escalation handling and privacy guardrails |

### DevOps

| Prompt | Description |
|--------|-------------|
| [infrastructure-review](devops/infrastructure-review.md) | Comprehensive infra audit covering reliability, CI/CD, observability, security, and cost |
| [dockerfile-ci-generator](devops/dockerfile-ci-generator.md) | Generate production-grade Dockerfiles and CI/CD pipeline configs from an app description |

### Writing

| Prompt | Description |
|--------|-------------|
| [lyra-prompt-optimizer](writing/lyra-prompt-optimizer.md) | Transform rough prompts into precision-crafted, platform-optimized prompts using the 4-D methodology |

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new prompts. Use [PROMPT_TEMPLATE.md](PROMPT_TEMPLATE.md) as your starting point.

## 🏷️ Conventions

- **One prompt per file** — each `.md` file is a self-contained, copy-paste-ready prompt.
- **Metadata header** — every prompt starts with a blockquote containing use case, best-for tags, and any placeholder notes.
- **Placeholders** — use `[UPPER_CASE_BRACKETS]` for required user input and `$VARIABLES` for programmatic substitution.
- **No sensitive data** — never commit API keys, internal URLs, or customer data into prompts.
