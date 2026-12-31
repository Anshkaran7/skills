# /breakit

You: "is my app secure?"

Claude: "yes, it's production-ready ✅"

Bro, it built the thing. Obviously it's gonna say yes.

`/breakit` is a skill that makes your AI attack the app it just built, fix what broke, then attack again to prove it's fixed.

## Install

```bash
npx skills add Anshkaran7/breakit
```

Or without npx, for Claude Code:

```bash
mkdir -p ~/.claude/skills/breakit && curl -fsSL https://raw.githubusercontent.com/Anshkaran7/breakit/main/skills/breakit/SKILL.md -o ~/.claude/skills/breakit/SKILL.md
```

This replaces any skill you already have with the same name.

## Use

Type this in Claude Code after you build a feature, or before you launch:

```
/breakit
```

Want it to focus on one thing?

```
/breakit the checkout flow
```

Using another AI tool? Paste [SKILL.md](skills/breakit/SKILL.md) as a normal prompt.

## What it attacks

- **Access:** private pages, admin actions, other users' and other teams' data
- **Database:** Supabase and Firebase rules, public files, leaky API responses
- **Payments:** changed prices, fake webhooks, credits spent twice, endless free trials
- **Inputs:** injection, XSS, bad uploads, garbage values
- **Keys and costs:** leaked secrets, missing rate limits, old packages
- **Mobile and AI apps:** token storage, deep links, prompt injection

It skips what your app doesn't have, and ends with one answer: launch, or don't launch yet.

## Good to know

- Only run it on your own app, on a local or test version. Never on production.
- Commit your work first, because it changes code.
- It catches a lot of the dumb stuff, but it's not a replacement for a real pentest.

Made by [Karan](https://x.com/itsmeekaran). MIT licensed.
