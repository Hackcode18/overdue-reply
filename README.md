# Overdue Reply — Finally send that email

> That email you've been ignoring? Let's fix it.

A simple AI-powered web app that helps you write replies to emails you've been avoiding — without being cringe-worthy or over-apologetic.

## What it does

1. Paste the email you've been ghosting
2. Select how long you've ignored it
3. Pick your relationship to the sender and desired tone
4. Get a natural, human-sounding reply that acknowledges the delay gracefully

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS — zero dependencies, zero build step
- **AI**: Amazon Bedrock (Claude claude-sonnet-4-6) via Anthropic API
- **Hosting**: AWS Amplify

## AWS Services Used

- **AWS Amplify** — Hosting and continuous deployment from GitHub
- **Amazon Bedrock** — AI text generation via the Anthropic Claude model

## Local Development

Just open `index.html` in a browser. No build step required.

## Deploy on AWS Amplify

1. Push this repo to GitHub
2. Go to [AWS Amplify Console](https://console.aws.amazon.com/amplify)
3. Click **New App → Host web app**
4. Connect your GitHub repo
5. Amplify auto-detects this as a static site — no build settings needed
6. Deploy

## Project Structure

```
overdue-reply/
└── index.html     # Everything lives here
```

## Built for

AWS Weekend Challenge — July 2026
