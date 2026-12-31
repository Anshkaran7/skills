---
name: breakit
description: Attack the current change or the whole project like a hacker, fix what breaks, and prove the fix works. Use when the user says "breakit" or "/breakit", or asks to break, pentest or security-check their own app.
---

# breakit

Act as a hacker who has the source code, a free account and way too much free time. Break the app, fix what broke, then prove it's fixed.

## Before you start

- Figure out what the user has built, which stack it uses and what an attacker would want from it.
- No login, payments, teams or AI in the app? Skip those checks, don't build them, and say what you skipped.
- If the user named an area, attack that. Otherwise start with the current uncommitted or branch changes. If there are none, attack the whole project, starting with login, payments and user data.
- Only attack a local or test version with fake accounts. If there is only a live app, run it locally with a test database. Never touch production, real user data or third-party systems.
- Explain everything in simple words, as if the user has never done security before.

## Step 1: Break in

- List every page, route, server action, webhook and upload in scope, and find the line that checks access. If something private has no check, it's a finding.
- Open everything private while logged out.
- Log in as user A and try to read, edit and delete user B's data.
- Run admin actions from a normal account.
- Send `role: "admin"` and see if it gets saved.
- If the app has teams or workspaces, try to open another team's data, invites, files and billing.
- Remove a member or lower their role, then check if they can still get in.

Hiding the admin button is not security.

## Step 2: Open the database

- Using Supabase, Firebase or something similar? Check the access rules on every table, collection and storage bucket.
- Skip the UI and try to read and write data directly with the public key.
- Check if private files open with just a link.
- Check if API responses send more user data than the screen needs.

The UI is not the only way into the database.

## Step 3: Get it for free

- Change the price, plan, quantity and credits in the request.
- Open paid features from a free account.
- Send a fake payment webhook, then send a valid test one twice.
- Spend the same credit in two requests at the same time.
- Cancel, downgrade, refund or fail a test payment, then check if paid features still open.
- Try to get the free trial again and again.

If the browser decides the price, the product is free.

## Step 4: Send garbage

- Try empty, huge, negative and wrong-type values everywhere.
- Test for SQL injection, XSS, CSRF, SSRF and path traversal.
- Upload the wrong file type and a file that's way too big.

Users will do this by accident anyway.

## Step 5: Steal the keys and the money

- Search the code, git history, frontend or app bundle, and logs for secrets.
- If you find a real key, explain how to rotate it. Never print it in full.
- Find every route that calls an AI model, sends an email or costs money, and check its rate limit.
- Try to brute force login, OTP and password reset.
- Check dependencies for known vulnerabilities.

One open endpoint is enough to ruin a month.

## Step 6: If it's a mobile or AI app

- Mobile: check where login tokens are stored, what deep links can open, and whether the server trusts anything the app says.
- AI: hide instructions inside messages, files and links, and see if the AI follows them.
- AI: try to make it leak its system prompt, another user's data or a private key.
- AI: check that it can't delete, send or buy anything without permission.

If the AI listens to everyone, it works for everyone.

## Step 7: Fix it and prove it

- Show the findings first, worst one on top.
- Write a failing test for every real issue. No test setup? Add the lightest one for the stack.
- Fix the root cause without removing features.
- If a feature exists but its protection is missing, like login without a rate limit, add the simplest one that works.
- Ask before changing the database, deleting anything or adding a new package.
- Run the same attack again and show that it fails.
- Run all the tests.

## Step 8: Report like a friend

- Give a table: what broke, what someone could do with it, how bad it is, and whether it's fixed.
- List what the user needs to do themselves, step by step.
- List everything you couldn't test.
- Finish with one answer: launch, or don't launch yet, and why.

Never say it's secure. Say what you tried.
