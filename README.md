# Social Media Marketing Bot

![An email becomes a vertical video, which is then posted to social media](images/overview.svg)

A bot that turns marketing emails into short vertical video reels. A person approves each reel, and the bot then posts it to Instagram and Facebook on a schedule.

> **Where is the code?** I built this for a company, so the source code is private. This page explains how the bot works and what I built.

## How it works

```mermaid
flowchart TD
    A[Marketing email] --> B[AI agent writes the video]
    B --> C[Remotion renders it with a text-to-speech voice]
    C --> D{Automatic quality check}
    D -- Fails --> X[Not used]
    D -- Passes --> E[Approval page in React]
    E -- Rejected --> X
    E -- Approved --> F[Queue with a posting schedule]
    F --> G[Meta Graph API]
    G --> H[Instagram]
    G --> I[Facebook]
```

1. **Email in.** Marketing emails are added to a queue. Adding the same email file twice does not create a second reel.
2. **Reel built.** An AI agent turns the email into a vertical video made with Remotion, with a text-to-speech voice.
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
