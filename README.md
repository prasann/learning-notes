# Learning notes

A lightweight knowledge base: capture freely, organize when useful, and use
Copilot to find connections. No dependencies or background services.

## Structure

```text
inbox/                              Original, free-form notes
knowledge/                          Curated explanations and workflows
index.md                            Short topic map
.github/copilot-instructions.md     Standing repository guidance
.github/prompts/organize-notes.prompt.md
                                    Reusable organization prompt
```

## Capture

Add a Markdown file to `inbox/`, ideally one per meeting, day, or topic.
Use a descriptive filename such as `2026-12-22-deployment-overview.md`.
No fixed format is required. This is enough:

```markdown
# Deployment overview

Date: 2026-12-22
Source: Onboarding discussion; link to the original material if available

My notes...

## Open questions
- What still needs confirmation?
```

Only store information you are permitted to keep here. Do not include
credentials, secrets, or restricted personal or company information.
Before publishing or uploading this repository, check the destination and
your organization's data policies; a private repository is not automatically
an approved destination.

## Ask questions

Open the repository in your Copilot-enabled editor or agent. Try:

- "Find notes about deployment and cite the supporting files."
- "Explain how these systems relate. Separate documented facts from inference."
- "What questions remain unanswered about this topic?"

Instruction-file support varies by Copilot interface. If the interface does not
load `.github/copilot-instructions.md`, explicitly attach or reference it.
Instructions do not automatically put every note into the chat context; allow
repository search or attach the relevant files.

## Organize when needed

Ask: "Organize the inbox notes using the repository instructions."

For a repeatable workflow, use
[the organization prompt](.github/prompts/organize-notes.prompt.md).
In interfaces supporting repository prompt files, select it from the prompt
picker. Otherwise, copy its body into Copilot Chat.

Original notes stay in `inbox/`. Curated pages go in `knowledge/` and link back
to their sources. Review the diff before accepting generated changes.
Nothing runs automatically.

Start browsing at [the topic index](index.md).
