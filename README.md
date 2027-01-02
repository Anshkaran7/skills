<img src="assets/hero.svg" width="100%" alt="You ask if your app is secure and Claude says it's production-ready. Then /breakit opens the admin page without logging in, reads another user's data, buys the pro plan for ₹0 and finds an API key. Verdict: don't launch yet.">

# Your AI built it. Now make it break it.

Claude will build your entire app in one night, leave the front door wide open, and call it production-ready.

So stop asking "is it secure?" Type `/breakit` and it attacks its own code, fixes what broke, then attacks again to prove the fix works.

```bash
npx skills add Anshkaran7/skills
```

You get two skills:

| | Type this | What happens |
|---|---|---|
| 🔨 | `/breakit` | Attacks your app before a bored teenager does |
| 🧹 | `/deslop` | Removes everything that makes your UI scream "AI made this" |

They work in Claude Code, Codex, Cursor and [other agents](https://github.com/vercel-labs/skills). If yours doesn't use slash commands, just ask it to "use the breakit skill".

---

## 🔨 /breakit

```
/breakit
/breakit the checkout flow
```

| Step | What it tries on your app |
|---|---|
| **1. Break in** | Opens private pages logged out, reads other users' data, runs admin actions from a normal account |
| **2. Open the database** | Skips your UI and hits Supabase or Firebase directly with the public key |
| **3. Get it for free** | Changes the price, fakes payment webhooks, spends the same credit twice |
| **4. Send garbage** | Injection, XSS, broken values, files that are way too big |
| **5. Steal the keys and the money** | Hunts for leaked secrets, and for routes that can run up your bill |
| **6. Mobile and AI apps** | Token storage, deep links, prompt injection |
| **7. Fix it and prove it** | Writes a failing test, fixes the cause, runs the same attack again |
| **8. Report like a friend** | Plain words, what it couldn't test, and one answer: launch, or don't launch yet |

No payments? No login? No problem, it skips what you don't have.

[Read the full skill →](skills/breakit/SKILL.md)

---

## 🧹 /deslop

<img src="assets/deslop.svg" width="100%" alt="Before: an invoice dashboard with purple gradients, badges, cards inside cards and emoji. After: the same dashboard with one clear total, a simple list of invoices and one button.">

You ask Claude to make your website look premium and it adds another gradient.

`/deslop` goes through your real screens and removes what nobody needed: filler copy, cards inside cards, random badges, purple glows. Then it fixes layout, type, spacing and interactions, and checks every screen again from 1440px down to 390px.

```
/deslop
/deslop the settings page
```

It asks before any major redesign, and it's told not to break your existing features.

This started as [a post on X](https://x.com/itsmeekaran/status/2136545118132011385) that 3,800+ people bookmarked.

[Read the full skill →](skills/deslop/SKILL.md)

---

## 🔋 Limit left? Use these 5 prompts

Got Claude or Codex usage left and no idea what to do with it? Copy one: clean up the code, check the security, make it fast, write real tests, or turn repeated work into a skill. Nothing to install.

[Get the 5 prompts →](PROMPTS.md)

---

## Install

**Pick your agent from a menu:**

```bash
npx skills add Anshkaran7/skills
```

**Claude Code, available in every project:**

```bash
npx skills add Anshkaran7/skills -g -a claude-code
```

**Only one skill:**

```bash
npx skills add Anshkaran7/skills --skill breakit
```

**No terminal:** open either skill file, copy it, and paste it into your AI as a normal prompt.

Installing replaces any skill you already have with the same name in that location.

## Before you run it

- **Commit first.** Both skills change your code.
- **Your own app only.** Run `/breakit` on a local or test version, never on production.
- **It's not a real pentest.** It's there to catch the dumb stuff before someone else does. If you handle sensitive data, get a professional too.

## Found something stupid?

Tell me the dumbest thing it found: [@itsmeekaran](https://x.com/itsmeekaran). No judgement. Ok, maybe a little.

And if it saved you, drop a ⭐ so the next person finds it before the teenager does.

MIT licensed. Steal it.
