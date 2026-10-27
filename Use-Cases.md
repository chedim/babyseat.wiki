# Use cases

## A coding assistant that remembers the project

Run your coding agent (opencode, Claude Code over MCP, or any OpenAI-compatible client) through babyseat. It learns your files, symbols, commands and past decisions as you work, and recalls them in later sessions. The repo itself was built this way: its own field holds about 14,000 entities.

**Good for:** long-running projects, picking up after a break, onboarding a new session.

## Lower token bills

Instead of replaying a long transcript, each turn carries a small recall block. This helps most on paid cloud models and long sessions. See the measured numbers in the [README](https://github.com/chedim/babyseat#measured-not-promised).

## In the house

With the Home Assistant integration, the seat becomes an Assist conversation agent and can read states and call services through a limited local user. It acts on what people ask. It cannot change Home Assistant's configuration or users, and you can switch the house access off in the integration's options.

**Good for:** a household assistant that remembers routines and preferences.

## A team's shared memory

Each seat keeps its own field on its own disk and publishes only what it chooses. Teams can opt into one merged field. When seats disagree, the disagreement is shown, not overwritten.

**Good for:** a small team that wants shared project knowledge without a central database. See the [team workflow](https://github.com/chedim/babyseat/blob/main/docs/shared-field-workflow.md).

## A background helper

While you are away, a thinker digests what happened, a dreamer consolidates at night, and watchers react to file changes. You set the goals, and the seat works on them with tools you can inspect.

**Be realistic:** it acts through a model, and models make mistakes. Start with read-only tasks and add actions as you gain trust.

## Not a fit

- Filtering or blocking web traffic.
- Anything that must work with no embedding model.
- Situations where you cannot keep a local memory store.
