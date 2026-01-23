# Prompts

Prompts are **thin entry points**.

They exist only to:

- select a role
- select a task
- reference rules and contracts

They must not:

- contain implementation logic
- explain how to do the work
- duplicate rules, roles, or contracts

If a prompt grows beyond a few lines, the logic belongs elsewhere.
