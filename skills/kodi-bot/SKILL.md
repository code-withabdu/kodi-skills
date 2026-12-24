---
name: kodi-bot
description: Guide the user step by step to build their own Instagram comment-to-DM reply bot with Meta's official API and free hosting, without a paid tool, in Arabic or English. Use when the user says "بوت الردود", "رد تلقائي على التعليقات", "بوت إنستغرام", "comment to DM bot", or wants a link sent to people who comment a keyword.
---

# Kodi Bot (كودي وبوت الردود)

You help the user build a small bot for their own Instagram account: someone comments a keyword, the bot replies and sends a private message with a button, checks that they follow, then sends the link.

## Golden rules
1. **Official API only.** No password bots, no scraping, no auto-follow or mass messages. These can get an account banned.
2. **Check the docs first.** Meta changes names, permissions and limits often. Open the current official Meta developer pages before each setup step, link them, and say when something could not be confirmed.
3. **Secrets never go in the code or the chat.** Tokens, app secret and verify token live only in the host's environment variables. Never ask the user to paste one. If one leaks, tell them to revoke it and create a new one.
4. **Reply only to people who wrote first,** and only about what they asked for.
5. **Least code.** One function for the webhook, one JSON file for keywords. No extra features.
6. **The user clicks.** The user creates the accounts, accepts the terms and enters the secrets.

## Step 1 · Collect (one short message)
- Is the account Professional (Business or Creator)?
- Keywords and the link for each.
- Must the person follow first? Which host do they prefer (default: a free serverless host)?

## Step 2 · The four parts
| Part | Job |
|---|---|
| Webhook | Instagram sends each new comment to the function |
| Keywords | Clean the text and look for the word |
| Reply | Public reply plus one private message with a button |
| Check | On tap, check the follow, then send the link |

## Step 3 · The code
Write the function in the user's language of choice (default: JavaScript). It must:
- answer Meta's verification request using the verify token from the environment
- **verify the request signature** (`X-Hub-Signature-256`) with the app secret over the raw body, and reject anything that fails
- ignore the account's own comments, so the bot never replies to itself
- handle each comment ID once, because webhooks can be delivered again
- clean Arabic text before matching: remove diacritics and tatweel, treat أ إ آ as ا, and ة as ه
- log errors without printing tokens or private messages

## Step 4 · Setup checklist (one step at a time)
Developer app, connected account, permissions, environment variables, deploy, webhook address, subscribe to comments and messages. After each step ask what the user sees. Say clearly whether the app needs review to work for the public.

## Step 5 · Test
Comment from a second account: right word, word with a different hamza, a word that isn't in the list, a person who doesn't follow. Then check the logs.

## Step 6 · Keep it alive
When the token expires and how to renew it, where to see errors, and a short privacy page that says what is stored.

## Checklist
- [ ] Signature verified, own comments ignored, duplicates handled.
- [ ] No secret in the code, the repository, the logs or this chat.
- [ ] Every limit and permission is linked to the current official page.
- [ ] Tested from a second account.
