# Use Claude Code for Free

> Route Claude Code to a free OpenRouter model — per project, no global config conflicts.

You can run Claude Code at **$0 cost** by pointing it at a free model on [OpenRouter](https://openrouter.ai/). This is done at the **project level** so it never touches your global Claude configuration — no conflicts, no broken main setup, just a sandboxed override for the one project you want free.

---

## Setup Steps

### Step 1 — Create the project-level config

Inside the project where you want to use Claude Code for free, create a `.claude` folder, and inside it create a file named `settings.local.json`.

```
your-project/
└── .claude/
    └── settings.local.json
```

---

### Step 2 — Get a free OpenRouter API key

1. Sign up at [openrouter.ai](https://openrouter.ai/)
2. Create an API key
3. Browse the models page and copy the slug of any model tagged **free**

> Example free model slug: `minimax/minimax-m2.5:free`

---

### Step 3 — Paste this into `.claude/settings.local.json`

Replace the key and model slug with your own:

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "YOUR_OPENROUTER_API_KEY",
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "minimax/minimax-m2.5:free",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "minimax/minimax-m2.5:free",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "minimax/minimax-m2.5:free"
  }
}
```

---

### Step 4 — Launch Claude Code in that project

Open a terminal in the project folder and run:

```bash
claude
```

Then run the `/model` command — you should see the free OpenRouter model listed as the active model. Say `hi` to confirm it responds.

---

### Step 5 — Verify $0 cost

Head to your **OpenRouter usage logs** — you'll see your requests landing at **$0**. Enjoy.

---

## Notes

- This config is **project-scoped only** — your global Claude setup remains untouched.
- `settings.local.json` should be added to `.gitignore` to keep your API key private.
- Free models are smaller than Claude Opus/Sonnet — use clear, structured prompts for best results.