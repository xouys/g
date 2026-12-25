# Shared agent instructions

This repository is worked on from one editor: Cursor, now the Grok Build desktop app. Three agents can open the same folder:

- Cursor / Grok Build's own agent
- OpenAI Codex, signed in with a ChatGPT plan
- Google Antigravity, signed in with a Google account

Each agent keeps its own login, chat, and bill. A ChatGPT subscription does not power Cursor's model picker, and it is not an OpenAI API key.

## How to work in this repo

- Use one agent on a task at a time. Do not let two agents edit the same files at once.
- Read this file and `README.md` before changing the project.
- Keep changes limited to the requested task.
- After edits, review the diff and leave the repo in a state that can be committed.
- Do not commit secrets, tokens, API keys, or ChatGPT / Google login files.

## Terminal fallbacks

From the project folder:

- `codex` runs Codex on the signed-in ChatGPT plan
- `agy` runs Antigravity on the signed-in Google account
