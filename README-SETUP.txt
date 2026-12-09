CINEPLEX AUTOBOOK — Telegram connection test

Upload the .github folder from this package to the ROOT of your GitHub repository.

Final path:
.github/workflows/telegram-test.yml

The repository must already contain these Actions secrets:
- TELEGRAM_BOT_TOKEN
- TELEGRAM_CHAT_ID

Then open the repository's Actions tab, choose "Telegram notification test",
and select "Run workflow".

This is a manual-only test. It sends one Telegram test message when run.
It does NOT monitor Star Cineplex, book tickets, reserve seats, or make payments.

Never put your BotFather token in public files, commits, or chat messages.
