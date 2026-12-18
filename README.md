# Claude Account Manager

A small Windows app for people who use **more than one Claude account with Claude Code**.

It shows every account's **5-hour and weekly usage** and when each limit resets. It also lets you **switch Claude Code to another account with one click**, so you don't need `/login` or the browser each time.

## Download

Go to **[Releases](../../releases/latest)** and download **`Claude-Account-Manager.exe`**.

- Your browser may say *"This file isn't commonly downloaded"*. Choose **Keep**.
- Windows may show *"Windows protected your PC"*, because the app is not code-signed. Click **More info**, then **Run anyway**.

On first start the app installs itself to `%LOCALAPPDATA%\Programs\Claude Account Manager` and adds Desktop and Start Menu shortcuts.

Updating from **Claude Accounts** (v1.1 or older): just run the new exe. It closes and removes the old app and its shortcuts; your saved accounts and settings stay as they are.

## First-time setup

1. When the welcome screen asks, choose how many Claude accounts you have (1 to 5). Leave **"Add a status line and limit hook"** ticked.
2. For **each** account, once:
   - In Claude Code type `/login` and sign in with that account.
   - In the app, press **Save login** on that account's card.
3. Done. From now on, use **Connect** instead of `/login`.

## Everyday use

| What | How |
|---|---|
| Switch account | Press **Connect** on a card. The app closes Claude Code, switches the login and reopens Claude Code in a new tab of the same terminal window, in the same folder. It continues your last conversation (`claude --continue`) and picks the interrupted task back up by itself. |
| See limits | Each card shows 5-hour and weekly usage with reset times. It updates every 5 minutes and includes claude.ai and phone usage. |
| Auto-switch | Tick **Auto-switch when limited**. When the account in use hits its limit, the app moves Claude Code to a free account by itself. |
| Best account | The blue line at the top suggests which account to use now. |
| Subscription | Click the subscription box on a card and type the renewal date. The card then counts the days left. |
| Alerts | Pop-ups when a limit resets. Optional Telegram alerts from **your own** bot: tick *Telegram* and follow the steps. |
| More | Tray icon, compact always-on-top view, dark mode, 7-day usage chart, **＋ Account** to add more accounts. |

If a card ever says **"login expired - Save this account again"**, run `/login` with that account once and press **Save login** on its card.

## Privacy

- Everything stays on your PC, in `%APPDATA%\ClaudeAccounts`. Saved logins never leave your machine.
- The app only talks to Anthropic (to read each account's usage and to refresh its login, exactly like Claude Code does). If you set up Telegram, it also talks to Telegram, using your own bot.
- Before changing anything, it keeps backups of Claude Code's login and of `settings.json`.

## Notes

- Windows only. You need Claude Code installed, either with the native installer or with npm.
- Usage numbers come from the same service that Claude Code's `/usage` uses. That service is not a published API, so it could change.
- This is an unofficial tool. It is not made by or affiliated with Anthropic.
