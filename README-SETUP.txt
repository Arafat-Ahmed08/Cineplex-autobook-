CINEPLEX AUTOBOOK — Telegram connection test

Upload the .github folder from this package to the ROOT of your GitHub repository.
Final path: .github/workflows/telegram-test.yml

Add these two repository Actions secrets:
1. TELEGRAM_BOT_TOKEN = token from BotFather
2. TELEGRAM_CHAT_ID = your numeric Telegram chat/user ID

GitHub path:
Repository → Settings → Secrets and variables → Actions → New repository secret

Never paste the BotFather token into chat, source files, README, or public commits.

After adding both secrets:
Repository → Actions → Telegram notification test → Run workflow

This workflow is manual-only. It sends one test message when you run it.
It does NOT monitor Star Cineplex, book tickets, reserve seats, or make payments.
