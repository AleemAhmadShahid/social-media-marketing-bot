# AI Social Media Marketing Bot

![An email becomes a vertical video, which is then posted to social media](images/overview.svg)

A Claude-powered bot that turns marketing emails into short vertical video reels. A person approves each reel, and the bot then posts it to Instagram and Facebook on a schedule.

The video pipeline has produced 60+ finished reels that passed its automated quality checks.

> **Where is the code?** I built this for a company, so the source code is private. This page explains how the bot works and what I built.

## How it works

![Flow from a marketing email to a reel on Instagram and Facebook, with a quality check and a person's approval in between](images/how-it-works.svg)

1. **Email in.** Marketing emails are added to a queue. Adding the same email file twice does not create a second reel.
2. **Reel built.** An AI agent, powered by Claude, turns the email into a vertical video made with Remotion, with an AI text-to-speech voice.
3. **Quality check.** The bot only accepts a video that passes an automatic check.
4. **Approval.** A person watches the reel on a React page and approves or rejects it.
5. **Posting.** Approved reels go out one at a time, at a set interval, through the official Meta Graph API.

## Design choices

- **Nothing is posted without a person's approval.** The AI agent makes the reel, but it does not decide what gets published.
- **No double posts.** A Redis lock lets only one worker post at a time. MongoDB keeps a record for each reel and platform, so the bot can pick up where it left off after a restart.
- **Safe by default.** The bot starts in dry-run mode, which runs every step without sending anything to Instagram or Facebook.

## Built with

| Part | Technology |
| --- | --- |
| AI agent | Claude |
| Language | TypeScript |
| Video | Remotion, text-to-speech |
| Approval page | React |
| Service | Node.js |
| Data and queue | MongoDB |
| Locks | Redis |
| Posting | Meta Graph API |

## What I did

I built the bot that turns emails into reels, the React page for approving them, and the automatic posting to Instagram and Facebook.

## About me

I'm Aleem Ahmad Shahid, an Automation & AI Agent Developer. You can find me on [LinkedIn](https://www.linkedin.com/in/aleemahmadshahid/) and [GitHub](https://github.com/AleemAhmadShahid).
