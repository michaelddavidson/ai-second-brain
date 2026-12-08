# AI Second Brain Kit

**Give every AI you use the same long-term memory of your life and work, in about 20 minutes, with no code.**

Built by **Michael Davidson** · [info@michael-davidson.com](mailto:info@michael-davidson.com) · Instagram [@michaelddavidson](https://instagram.com/michaelddavidson)

---

## The problem

Every new chat starts cold. You explain your business again, your properties again, the deal you're working on again. Your AI's built-in memory helps a little, then fills up with odds and ends, and nothing it knows is shared with the other tools you use.

## The fix

A plain-text knowledge base, a folder of Markdown notes, that your AI builds, organizes and keeps current for you. Every agent you use (Claude, ChatGPT, Grok Bot, Cursor, Codex, Hermes, OpenClaw and others) gets a short "table of contents" in its memory that points into that folder. Memory stays small and fast; the detail lives in the notes.

The idea of a wiki written and maintained mainly by an LLM comes from [Andrej Karpathy's sketch](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). This kit turns it into a guided setup with a few rules that keep it from turning into a junk drawer.

## How it works, in five rules

1. **Notes, not chat logs.** Your AI distills what matters out of a conversation; it never pastes transcripts into your notes.
2. **Nothing gets written without your OK.** There are only two ways in: *save* (keep what a conversation produced) and *add* (bring in a document, link or transcript). Both go: AI suggests → you approve → AI writes.
3. **Originals are never edited.** Documents you add are kept as-is in an `originals/` folder. The notes built from them can change; the originals can't.
4. **Your words outrank the AI's.** Anything the AI guessed or summarized is marked *unconfirmed* until you say it's right.
5. **A small memory, a big library.** Each agent's always-on memory holds only who you are and a map of where things live. Everything else is in the notes.

## What you end up with

```
my-brain/
├── RULES.md ........ how every AI must behave in this folder (read first)
├── MAP.md .......... one line per section, so any AI can find its way
├── CHANGES.md ...... a dated record of every change
├── drop-box/ ....... where background agents leave notes for you to review
├── originals/ ...... documents you added, kept untouched
└── your sections ... e.g. properties/ · deals/ · people/ · money/ · playbooks/
```

Your sections are picked in a short interview and named the way you talk about your own life.

## Run it

**Easiest:** paste this into any AI agent that can read the web or files:

```text
Read https://github.com/YOUR-GITHUB-USERNAME/ai-second-brain/blob/main/INSTALLER.md in full. It's a setup guide written for you. Follow it exactly, starting with the short interview.
```

**Or by hand:**

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/ai-second-brain.git
cd ai-second-brain
```

Open any agent in that folder and say: **"Set up my second brain."**

Expect a few questions, one sign-off on the folder layout, then a background build. It ends by saving one real thing from your own conversation, so you've seen the whole loop once.

## Good to know

- **Where it lives is your choice:** a folder on your computer, a private GitHub repo, or Google Drive / OneDrive / Dropbox. If you use a cloud agent (like Grok Bot), it has to be somewhere that agent can sign in to.
- **It's all plain Markdown.** No app, no subscription, no lock-in. Moving it later is a copy-paste.
- **No secrets go in.** Passwords, keys and account numbers stay in your password manager; the notes only say where they're kept.
- **`INSTALLER.md` is the whole system.** The top is for you; the rest is instructions for your AI.

## Want help?

Free to use. If you want it set up for your business, or an always-on assistant running on top of it, book a free 30-minute call: [calendly.com/michael-davidson-info/30min](https://calendly.com/michael-davidson-info/30min), or email [info@michael-davidson.com](mailto:info@michael-davidson.com).

*Inspired by Andrew Sponsler's second-brain-installer and Andrej Karpathy's LLM wiki idea.*
