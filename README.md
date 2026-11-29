# E-commerce Support Skills

A small set of Claude agent skills for drafting customer support replies and cleaning order data for an online store.

> **Sample project.** This is an example piece of work. It was not built for or used with a real customer, and all names, orders and data in the examples are fictional.

## Skills

| Skill | What it does |
|---|---|
| [refund-return-reply](skills/refund-return-reply/) | Drafts a short, polite reply to a refund, return or exchange request, based on the store's own return policy. |
| [order-status-reply](skills/order-status-reply/) | Drafts a reply to a "Where is my order?" message, using only the order and tracking details you provide. |
| [order-csv-cleanup](skills/order-csv-cleanup/) | Checks and cleans a messy order or product CSV, with a change log and a list of cells that need review. |

Each skill folder contains one `SKILL.md` file with: when to use it, the inputs it needs, the steps it follows, the output format, its rules, and an example with fictional data.

## How to use

1. Copy a skill folder (for example `skills/order-status-reply/`) into the folder where Claude looks for skills in your setup.
2. Start a conversation and describe the task, for example "Draft a reply to this customer asking where their order is." Claude can then pick the matching skill from its `name` and `description`.
3. Give Claude the inputs listed under "Inputs I need from you" in the skill.
4. Review every draft before it is sent. The skills prepare drafts; a person makes the final decision.

The skills are plain Markdown, so you can also read them as checklists without any tooling.

## About

Asena Beshiktepeli is building a remote e-commerce customer support and data cleanup service for small online stores. These skills are written as sample work: they describe the checks she applies in her own practice projects.

- Website: https://asenabeshiktepeli.github.io/?ref=skills-repo
- GitHub: https://github.com/asenabeshiktepeli
