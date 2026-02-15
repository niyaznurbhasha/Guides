# Build Anything with AI — No Coding Required

This guide gets you from zero to a shipped product using Claude Code — you describe what you want in plain English and it builds it for you. The goal isn't to build something award-winning. It's to get comfortable with the tools by actually shipping. Once you understand them, you can apply them to your job, your workflows, your side projects — anything. The product is how you learn.

---

## 1. Get Set Up

Install Claude Code and you're ready to build. Everything below takes about 10 minutes total.

<details>
<summary><strong>Mac setup</strong></summary>

**Open Terminal:** Press `Cmd + Space`, type `Terminal`, hit Enter.

**Install Python:**
1. Go to [python.org/downloads](https://www.python.org/downloads/)
2. Click the yellow "Download Python" button
3. Open the downloaded file and click through the installer

Verify: type `python3 --version` and press Enter. You should see `Python 3.x.x`.

**Install Node.js:**
1. Go to [nodejs.org](https://nodejs.org)
2. Click the green "LTS" button
3. Install, then **close and reopen Terminal**

Verify: type `node --version`.

**Install Claude Code:**
```
npm install -g @anthropic-ai/claude-code
```

</details>

<details>
<summary><strong>Windows setup</strong></summary>

**Open PowerShell:** Press the `Windows` key, type `PowerShell`, click it.

**Install Python:**
1. Go to [python.org/downloads](https://www.python.org/downloads/)
2. Click the yellow "Download Python" button
3. Run the installer — **check "Add Python to PATH" at the bottom**
4. Click "Install Now"

Verify: type `python --version` and press Enter. You should see `Python 3.x.x`.

**Install Node.js:**
1. Go to [nodejs.org](https://nodejs.org)
2. Click the green "LTS" button
3. Install with defaults, then **close and reopen PowerShell**

Verify: type `node --version`.

**Install Claude Code:**
```
npm install -g @anthropic-ai/claude-code
```

</details>

After installing, type `claude` in your terminal. It will ask you to sign in — follow the link, create an account at anthropic.com ($20/mo plan), and you're done.

**You're ready to build.**

Claude Code isn't just for building — you can ask it questions like any other AI chat. "What's the best way to structure a web app?" "Explain what a database is." The difference is it can also read and change your files. One thing to know: **it loses memory when you close the terminal.** You can type `/resume` inside Claude Code to pick up your last conversation, or tell it "save a summary of what we did to CLAUDE.md" before you close so the context carries over to future sessions.

---

## 2. Build Something

### Pick a problem
Think about something that **annoys you** in an area you're **passionate about**.
- What do you waste time on every week?
- What tool do you wish existed?
- What do people in your field constantly complain about?

### Create a project folder and start

Open your terminal and type these lines one at a time, pressing Enter after each:

**Mac:**
```
mkdir ~/my-project
cd ~/my-project
claude
```

**Windows:**
```
mkdir my-project
cd my-project
claude
```

`mkdir` creates a folder. `cd` moves into it. `claude` starts Claude Code. Now just describe what you want in plain English:

```
"Build a web app where users paste a YouTube URL and get a
summary of the video. Simple frontend, Python backend.
Keep it dead simple."
```

Claude Code will build it, then tell you how to run and test it.

### Test it, get feedback, repeat
- Use it yourself. Try to break it.
- Show it to 3-5 people as soon as it works at all. Don't wait for "perfect."
- Tell Claude Code what to fix: "Users said X is confusing" or "Add feature Y."

That's the whole loop: **describe → build → test → feedback → improve.**

> **If you ever get stuck — on anything — just ask Claude Code.** Say "I'm not a coder, explain how to do this" or "I don't understand what just happened." Between persistence and asking questions, you will get through every wall you hit.

---

## 3. Learn the Rest When You Need It

Everything below is useful but you don't need it right now. Come back to these when the moment arises.

<details>
<summary><strong>Setting up rules for Claude Code (CLAUDE.md)</strong></summary>

Once you've been building for a bit, create a file called `CLAUDE.md` in your project folder. This tells Claude Code how you want it to work — it reads this file every time you start a conversation.

```markdown
# Project Rules

- Keep code efficient, no bloat
- No silent errors — always log or raise errors loudly
- After changes, summarize what changed and how to test it
- Simple solutions over clever ones
- Don't add features I didn't ask for
```

This file evolves as you work. Add rules whenever something annoys you. "Always use dark mode." "Never auto-commit." It becomes your project's constitution.

</details>

<details>
<summary><strong>Saving your work with Git</strong></summary>

Git tracks every change to your code — like an unlimited undo button. If the AI breaks something, you say "revert the last commit" and you're back to the working version in 2 seconds.

**Install Git:**
- **Mac:** Already installed. Check with `git --version`.
- **Windows:** Download from [git-scm.com](https://git-scm.com/), install with defaults, restart your terminal.

**Create a GitHub account:** Sign up at [github.com](https://github.com) (free).

**Set your identity:**
```
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

**Connect to GitHub:** Install [GitHub CLI](https://cli.github.com/), then:
```
gh auth login
```
Pick "GitHub.com" → "HTTPS" → "Login with a web browser." Follow the prompts.

**After that, Claude Code handles everything.** Just say:
- "commit this change" — saves a snapshot
- "push to GitHub" — backs it up online
- "revert the last commit" — undoes the last change
- "create a new repo for this project" — sets up everything

</details>

<details>
<summary><strong>Putting your app on the internet</strong></summary>

Once your app works on your computer, you want other people to be able to use it.

1. Push your code to GitHub (tell Claude Code: "push this to GitHub")
2. Go to [vercel.com](https://vercel.com) and sign up with your GitHub account
3. Click "New Project" → select your repo → click "Deploy"
4. Done. You get a free URL like `your-app.vercel.app`

Every time you push new code to GitHub, your live site updates automatically.

**Need a database?** Sign up at [Supabase](https://supabase.com) (free tier: 500MB, 50k users). Tell Claude Code: "connect this app to my Supabase database" and give it the connection URL.

**Want a custom domain?** Buy one at [Namecheap](https://www.namecheap.com/) (~$12/year), then add it in Vercel under Settings → Domains.

</details>

<details>
<summary><strong>Security — one rule to never break</strong></summary>

**Never push API keys or passwords to GitHub.** If you do, anyone can see them — even if you delete them later.

Store secrets in a file called `.env`:
```
OPENAI_API_KEY=sk-abc123...
DATABASE_URL=postgres://user:pass@host/db
```

And make sure `.env` is in your `.gitignore` file (this tells git to never upload it):
```
.env
```

Tell Claude Code "make sure .env is in .gitignore" when starting any project with API keys. If you accidentally push a secret, **revoke that key immediately** on the provider's website and generate a new one.

</details>

<details>
<summary><strong>What are APIs?</strong></summary>

APIs are how apps talk to each other. Your app can use Google Maps, accept payments via Stripe, generate text with OpenAI, check the weather — all by plugging into their API.

You sign up on their website, get an "API key" (a password for your app), and tell Claude Code to wire it in. Most APIs have free tiers that are enough to start.

</details>

<details>
<summary><strong>When things go wrong</strong></summary>

- **App crashes or shows an error:** Copy the error and paste it to Claude Code. It usually fixes it immediately.
- **AI goes in circles:** Type `/clear` to start a fresh conversation and describe the problem again.
- **AI broke something:** Say "revert the last commit" (requires git — see above).
- **You don't understand what happened:** Ask "explain what you just did in simple terms."

</details>

<details>
<summary><strong>Switching models</strong></summary>

Type `/model` in Claude Code to switch:
- **Default (Opus)** — most capable, best for complex work
- **Sonnet 4.5** — faster, good for simple changes

Stick with the default until you get a feel for it.

</details>

<details>
<summary><strong>Staying current in your field</strong></summary>

Reading about the latest tools, research, and trends helps you brainstorm better ideas and build better products.

The [Discovery Dashboard](https://github.com/niyaznurbhasha/discovery-dashboard) automatically searches GitHub, HuggingFace, arXiv, Hacker News, and more for topics you care about. Edit one file with your interests, run one script, get a filterable dashboard of what's trending.

Spend 10-15 minutes a day scanning it. Over time, this compounds into domain knowledge that gives you an edge.

</details>

<details>
<summary><strong>What this costs</strong></summary>

| What | Cost |
|------|------|
| Claude Code (Anthropic Pro) | $20/mo |
| GitHub | Free |
| Hosting (Vercel) | Free |
| Database (Supabase) | Free |
| Domain name | ~$12/year (optional) |

**Total to start: $20/mo.** Everything else is free until your project gets real traffic.

</details>

<details>
<summary><strong>Tips for better results</strong></summary>

- **Be specific:** "Add a login page with email/password, redirect to /dashboard after login" beats "add a login page."
- **Give context:** "This app is a fitness tracker for beginners" helps the AI make better choices.
- **One thing at a time:** Build one feature, test it, then ask for the next.
- **Show examples:** "Make the UI look like Notion" gives a clear target.
- **Start with a web app:** Works on every device, easy to deploy, no app store needed. You can always go mobile later.

</details>

---

**The key is getting Claude Code installed. Once you have that, everything else follows.** If you have questions about this guide or get stuck anywhere, paste it into Claude Code and ask. It's your teacher, your builder, and your debugger all in one. Just start.
