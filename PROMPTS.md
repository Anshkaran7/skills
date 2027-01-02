# 5 prompts for your leftover Claude or Codex limit

Your limit resets whether you use it or not. So don't spend what's left on "make it better" or "bro please fix the UI".

Paste one of these, keep doing your own work, and check the result when it's done. They're written for Claude Code and Codex.

**Commit your code first, and use a new chat for each one.**

## Which one should you use?

| Your situation | Use |
|---|---|
| Launching soon | [Security](#2-check-the-security), then [tests](#4-write-tests-that-catch-bugs) |
| App feels slow | [Speed](#3-make-it-fast) |
| Code is a mess | [Tests](#4-write-tests-that-catch-bugs) first, then [clean up](#1-clean-up-the-code) |
| Only a little limit left | Just [security](#2-check-the-security) |

Have both Claude and Codex? Let one build and the other review it.

## 1. Clean up the code

```text
act as a senior engineer who has to maintain this project for the next 2 years. clean it up without changing what users see.

work in a separate git worktree so i can keep coding here. don't push or merge.

- run the build and tests first, so we know what already works.
- find logic that's copied in different places and keep one version. if the copies don't match, tell me, it could be a bug.
- remove unused files, packages and dead code. check that nothing uses it first.
- split files that do too many jobs.
- make one small change at a time and test after each. if it breaks, undo it.
- leave login, payments and the database alone. just tell me what you'd change there.

when you're done, tell me what you removed, what you merged and what i should review first.
```

Clean code means the next feature takes 1 prompt, not 10.

## 2. Check the security

Works better with the [/breakit](skills/breakit/SKILL.md) skill installed, but you don't need it.

```text
if the breakit skill is installed, run it on this whole project. if not, act as a hacker with a free account and do the checks below.

work in a separate git worktree so i can keep coding here. don't push or merge. use only my local version and fake accounts, never production.

- open every private page and api while logged out.
- log in as user A and try to read, edit and delete user B's data.
- change the price, role and user id in the request.
- look for secret keys in the code, git history and frontend. never print them in full.
- spam login, otp and every route that costs me money.
- for each real hole, write a failing test, fix it, then attack it again.

when you're done, show me what you found, worst first, and tell me if i should launch or not.
```

If you don't check it, someone else will.

## 3. Make it fast

```text
find out why my app is slow and fix it. measure first, don't guess.

work in a separate git worktree so i can keep coding here. don't push or merge.

- test my 3 most used screens on a slow phone and slow internet. save the numbers.
- load what the user needs first. everything else can wait.
- check for huge images, too much javascript, repeated requests, slow database queries and lists that load everything.
- find anything that can give me a surprise bill, like AI calls with no limit or endless retries.
- fix one thing, then measure again. no real improvement? undo it.
- don't remove features. ask me before any database change.

when you're done, show me a before and after table. real numbers only.
```

Users don't report a slow app. They just leave.

## 4. Write tests that catch bugs

```text
protect this app so the next AI change can't quietly break it.

work in a separate git worktree so i can keep coding here. don't push or merge. use test data only, no real payments or emails.

- pick the 5 flows that would hurt me most if they broke, like signup, payment or saving data.
- test each one like a real user: normal use, wrong input, double click, expired login.
- refresh after every save and check the data is really there.
- find buttons that do nothing, fake data and "success" messages that aren't true.
- break each flow on purpose. if the test still passes, rewrite the test. then undo the break.
- found a real bug? tell me. don't change the test to hide it.

when you're done, give me one command that runs every test, and add it to CLAUDE.md or AGENTS.md.
```

AI fixes one thing and breaks two. This catches the two.

## 5. Stop repeating yourself

```text
find the work i keep repeating in this project and turn it into a skill.

- check my git history, scripts and docs. show me the top 3 and let me pick one.
- write a short SKILL.md with exact steps, mistakes to avoid and how to check it worked.
- use real commands and file names from this project, no generic advice.
- it must ask me before it deploys, deletes or sends anything.
- try it on one real task and fix whatever was unclear.

when you're done, tell me exactly what to type to use this skill.
```

If you keep typing the same thing, make it a skill.
