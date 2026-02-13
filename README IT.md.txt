# Coffee Pairings Bot — Deployment Guide (for IT)

## Overview
A Slack bot that, every Friday, randomly selects 5 members from a specified channel or user group, forms two pairs plus one trio, and privately DMs each person. Optional Microsoft 365 calendar suggestions & auto-booking are supported.

## 1) Requirements
- Node.js 18+ (or Docker)
- Public HTTPS endpoint (reverse proxy / platform URL)
- Slack workspace admin to install the app
- (Optional) Azure AD app registration for Microsoft Graph

## 2) Environment Variables
Copy `.env.example` to your hosting environment and fill values:

- **Slack**
  - `SLACK_BOT_TOKEN` (bot token)
  - `SLACK_SIGNING_SECRET`
- **Source**
  - Set **one** of:
    - `SOURCE_CHANNEL_ID` (e.g. `C0123456789`) *and add the bot to that channel*
    - or `SOURCE_USERGROUP_ID` (e.g. `S0123456789`)
- **Scheduling**
  - `RUN_CRON_SPEC` (default `0 9 * * FRI`)
  - `RUN_CRON_TZ` (e.g. `Europe/London`)
- **Calendar Provider**
  - `CALENDAR_PROVIDER` = `none` (default) or `m365`
- **If `m365`**
  - `M365_TENANT_ID`, `M365_CLIENT_ID`, `M365_CLIENT_SECRET`
  - `M365_ORGANIZER_USER_ID` (service/shared mailbox that will send invites)

## 3) Install & Run