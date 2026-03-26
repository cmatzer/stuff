# Contributing to PowerPrompts

Thanks for helping grow the prompt library! This guide covers how to add, improve, and review prompts.

---

## Adding a New Prompt

### 1. Choose the Right Category

| Category | What belongs here |
|----------|-------------------|
| `coding/` | Software development workflows, code generation, refactoring, debugging |
| `architecture/` | System design, technical decision-making, MVP prototyping |
| `analysis/` | Data analysis, incident investigation, business intelligence |
| `communication/` | Support agents, email drafting, stakeholder messaging |
| `devops/` | Infrastructure, CI/CD, containerization, monitoring |
| `writing/` | Content creation, documentation, prompt engineering |

If none of these fit, open an issue to propose a new category before submitting.

### 2. Use the Template

Copy [PROMPT_TEMPLATE.md](PROMPT_TEMPLATE.md) and fill in each section. Every prompt must include:

- **Metadata header** (blockquote) — use case, best-for tags, placeholder notes
- **The prompt itself** — clear, copy-paste ready
- **Placeholders** — use `[UPPER_CASE_BRACKETS]` for user input, `$VARIABLES` for programmatic substitution

### 3. File Naming

- Use `kebab-case` for filenames: `my-awesome-prompt.md`
- Keep names descriptive but concise: `code-review-checklist.md` not `a-comprehensive-prompt-for-reviewing-code.md`

### 4. Submit a PR

- Branch from `main`
- One prompt per PR (unless they're closely related)
- Update the prompt index table in `README.md`
- Include a brief description of when and why you'd use this prompt

---

## Improving Existing Prompts

Improvements are welcome! Common improvements include:

- Fixing unclear instructions or ambiguous phrasing
- Adding missing edge cases or sections
- Improving placeholder documentation
- Adapting a general prompt for a specific team's workflow

When modifying an existing prompt, explain **what changed and why** in your PR description.

---

## Review Checklist

When reviewing a prompt PR, check:

- [ ] Metadata header is complete (use case, best-for, placeholders)
- [ ] Prompt is self-contained and copy-paste ready
- [ ] Placeholders are clearly marked and documented
- [ ] No sensitive data (API keys, internal URLs, customer info)
- [ ] File is in the correct category folder
- [ ] README.md prompt index is updated
- [ ] Filename follows `kebab-case` convention

---

## Quality Standards

A good PowerPrompt should be:

- **Opinionated** — it should encode best practices, not just ask open-ended questions
- **Structured** — clear sections, logical flow, easy to scan
- **Portable** — works across AI platforms unless explicitly platform-specific
- **Tested** — you've actually used it and it produces good results
- **Maintained** — if a prompt stops working well, update or retire it
