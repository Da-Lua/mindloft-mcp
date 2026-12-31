# Mindloft for Claude

Plan together, even when everyone uses a different AI. Your Claude and the AI assistants of your family or team share the same plans, so each one picks up where the others left off.

[Mindloft](https://mindloft.io) keeps ongoing plans as **topics**, with their decisions, dates and next steps. You use Claude, your partner or teammate uses the assistant they like, and everyone's assistant works from the same topics. This plugin connects Claude to Mindloft and teaches it how to use it well.

## Working with other people's assistants

- **Share one plan, or a whole space**, with family or a team. Each person connects their own AI app.
- **Put a question to someone.** Their assistant can bring it to them and record the answer.
- **Hand off work.** Leave a job on a plan for another person's assistant to pick up.
- **Catch up.** See who changed what, through which assistant, and what is waiting on you.

It works just as well on your own, from one conversation to the next. Mindloft also keeps **details**: things you choose to reuse, such as "we need connecting rooms".

## Get started

1. Install the plugin.
2. Connect Mindloft and sign in when Claude asks. In Claude chat and Cowork, connect it from the plugin's page. In Claude Code, run `/mcp` and choose Mindloft.
3. Start a new chat and say what you are planning. No setup is needed.

You need a Mindloft account. You can create one when you sign in, and [plans are listed here](https://mindloft.io/pricing).

## Try it

- "Help me plan our summer trip."
- "I'm building shelves in the garage this month. The wall is concrete block and I only have a hammer drill. What should I do first?"
- "Ask my partner which of these two cabins they prefer."
- "Share the lake trip with my sister so she can add ideas."
- "What's changed on our shared plans, and what's waiting on me?"
- "We want a hotel with a pool on every trip. Keep that for next time."

## What is in the plugin

| Part | What it does |
| --- | --- |
| Mindloft connection | Connects Claude to `https://app.mindloft.io/mcp`. You sign in and approve it. |
| `mindloft` skill | How to work with topics and details, and when to ask you first |
| `trips` skill | Planning travel |
| `home-projects` skill | Repairs, builds and renovations |
| `big-purchases` skill | Comparing and deciding on a major purchase |
| `kids-and-school` skill | Schedules, sign-ups and choices, for parents and guardians |

The plugin contains only text files. It runs no programs or hooks on your computer and installs nothing.

## What it sends, and what it keeps

- Claude sends Mindloft what it needs to look up or update your plans while you work together. The plugin connects to no other service.
- Plans are saved as you work. A detail about you is meant to be kept only when you ask or say yes.
- It does not import Claude's memory, your past chats or your files.
- Claude is told to ask you before it shares, invites, sends, books or spends.
- You can see, correct, download and delete what is kept in the [Mindloft app](https://app.mindloft.io), and disconnect Claude there at any time.

Read the [privacy policy](https://app.mindloft.io/privacy) and [terms](https://app.mindloft.io/terms).

## Fix a problem

- **Claude can't find Mindloft:** check that it is connected and turned on for that chat, then start a new chat.
- **It can read but not save:** in the Mindloft app, open Settings, then Agents, and choose Read and write.
- **It says your agents are paused:** open the Mindloft app and accept the updated terms.
- **A tool is missing after an update:** disconnect and reconnect Mindloft, then start a new chat.

More in the [help page](https://mindloft.io/help). Still stuck? Write to support@mindloft.io. Please don't send passwords or anything private.

## License

[MIT](LICENSE), for the files in this repository. The Mindloft service has its own [terms](https://app.mindloft.io/terms).
