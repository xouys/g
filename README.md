# g

Use Cursor, your ChatGPT plan, and Antigravity together in one editor.

Cursor is now the Grok Build desktop app. Keep that app as the editor. Add Codex for the ChatGPT plan, and add Google Antigravity for the Google account. All three open this same folder. They do not share one model picker, one chat, or one bill.

## What each login pays for

| Tool | Sign in with | What it uses |
| --- | --- | --- |
| Cursor / Grok Build agent, Tab, Cloud Agents | Grok Build account | Grok Build plan |
| Codex | ChatGPT account | ChatGPT plan, Plus or higher for the editor extension |
| Antigravity | Google account | Antigravity / Google plan, including the free tier |

A ChatGPT subscription does not power Cursor's own agent. An OpenAI API key is separate API billing, not the ChatGPT plan.

## Set this up on your computer

1. Install Grok Build from [cursor.com/download](https://cursor.com/download) and sign in.
2. Open the editor view. Extensions install from the editor, not from a phone cloud chat.
3. Open this folder with **File > Open Folder**.
4. Open Extensions with `Cmd+Shift+X` on Mac or `Ctrl+Shift+X` on Windows/Linux.
5. Install **Codex – OpenAI's coding agent**. Confirm the ID is `openai.chatgpt`. If search misses it, open `cursor:extension/openai.chatgpt`.
6. Install **Google Antigravity**, published by Google. Confirm the ID is `Google.google-antigravity`.
7. Open the Codex panel. If the icon is missing, run **Codex: Open Codex Sidebar**. Choose **Sign in with ChatGPT**.
8. Open the Antigravity panel and sign in with Google. First launch installs the local `agy` backend.
9. Put Cursor's agent on one side, and Codex and Antigravity in the other sidebars. Enable the secondary side bar if you want Codex on the right.

## Daily use

- Give one task to one agent.
- Review that agent's diff in source control, then commit.
- Shared instructions live in [AGENTS.md](AGENTS.md). Cursor, Codex, and Antigravity all read that file.
- Terminal fallbacks in this folder: `codex` and `agy`.

## What this does not do

- It does not make Cursor's model picker run on a ChatGPT subscription.
- It does not make a phone cloud-agent chat use ChatGPT or Antigravity.
- It does not require the separate Antigravity IDE or Antigravity App.
