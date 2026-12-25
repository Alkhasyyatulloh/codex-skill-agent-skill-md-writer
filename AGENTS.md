# Agent Skill SKILL.md Writer for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

An agent skill SKILL.md writer for ChatGPT/Codex that drafts portable skills with frontmatter, workflow, and guardrails.

Use it when: You want to package a workflow as a reusable agent skill but the file is vague and agents ignore it.

It produces: A complete SKILL.md: name/description frontmatter, triggers, inputs, numbered workflow, output format, and checks.

## Agent instructions

When a request matches this skill, follow the Agent Skill SKILL.md Writer for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- The workflow to package
- When it should trigger
- Example input and good output

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Description that triggers

Frontmatter description states what + when, with the words users actually say.

### 2. Inputs first

List required inputs and what to ask when missing.

### 3. Numbered workflow

Small steps an agent can follow and verify, not slogans.

### 4. Output contract

Exact format of the deliverable with an example.

### 5. Guardrails and checks

Safety limits plus a self-check list before finishing.

## Output format

A complete SKILL.md: name/description frontmatter, triggers, inputs, numbered workflow, output format, and checks.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A complete SKILL.md: name/description frontmatter, triggers, inputs, numbered workflow, output format, and checks.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Portable and honest: no claiming official status for any platform.
- Keep skills focused; one job per skill.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Basic (Biasa) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
