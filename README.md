# ScoutSensei for Claude

Launch your product on [ScoutSensei](https://scoutsensei.com), a weekly launch board for founders who build online, without leaving Claude. Claude writes the listing with you, submits it once you agree, and tells you how it's doing. You can also use it to find and compare products other makers launched.

## What you can ask

- "Launch my product on ScoutSensei. The website is example.com."
- "How is my launch doing?"
- "Move my launch to the week after."
- "What launched on ScoutSensei this week?"
- "Find a note-taking app on ScoutSensei and compare the top three."

## What's inside

| Part | What it does |
|---|---|
| ScoutSensei connector | Connects Claude to your account at `https://scoutsensei.com/mcp` |
| `launch-product` | Writes a listing, checks it with you and submits it |
| `launch-status` | Shows review status, place, upgoats and comments, with next steps |
| `scout-products` | Searches launches, compares products and sums up a week |

## Install

**Claude on the web or the desktop app:** open [your plugins](https://claude.ai/customize/plugins/yours), choose **Add**, then **Add marketplace**, and paste `https://github.com/mehulsethia/scoutsensei-claudeplugin`. Add ScoutSensei, then connect it under **Connectors** on its page and sign in.

**Claude Code:**

```sh
claude plugin marketplace add mehulsethia/scoutsensei-claudeplugin
claude plugin install scoutsensei@scoutsensei
```

Then type `/mcp`, choose ScoutSensei and sign in. You need a free ScoutSensei account.

**ChatGPT, Cursor, Codex, Gemini CLI and others:** this plugin is for Claude, but the connector works there too. See [setup for every assistant](https://scoutsensei.com/assistants).

## What it can and can't do

- It reads public launches and your own, and can submit or edit your launches. Claude is told to show you the exact text and wait for your yes first.
- It can't vote, comment, pay or approve a launch.
- A person reads every submission before it goes live.
- What you ask it to submit goes to scoutsensei.com and nowhere else. The plugin has no code of its own and runs nothing on your computer.

[Privacy](https://scoutsensei.com/privacy) · [Setup help](https://scoutsensei.com/assistants) · hello@scoutsensei.com

MIT licence.
