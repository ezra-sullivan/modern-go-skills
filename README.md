# Modern Go Conventions

Version-aware conventions for writing and reviewing idiomatic Go code.

## Install

Replace `<owner>` with the GitHub account or organization that publishes this repository.

Interactive installation:

```bash
npx skills@latest add ezra-sullivan/modern-go-skills --skill go-conventions
```

Install globally for Codex without prompts:

```bash
npx skills@latest add ezra-sullivan/modern-go-skills --skill go-conventions --agent codex --global --yes
```

Install for Codex in the current project:

```bash
npx skills@latest add ezra-sullivan/modern-go-skills --skill go-conventions --agent codex --yes
```

List the skills discovered in this repository before installing:

```bash
npx skills@latest add ezra-sullivan/modern-go-skills --list
```

## Repository Layout

```text
skills/
└── go-conventions/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── comment-style.md
        └── review-checklist.md
```

The skill remains agent-portable through `SKILL.md`; `agents/openai.yaml` adds optional Codex interface metadata.
