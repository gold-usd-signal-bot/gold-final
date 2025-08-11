# Gold/USD Signal Bot

## Setup

1. Create a Telegram Bot via BotFather and get your `BOT_TOKEN`.
2. Get your Telegram `CHAT_ID` (can be your user ID or group chat ID).
3. Set these as environment variables in Render (or your deployment environment):

```
BOT_TOKEN=your_bot_token_here
CHAT_ID=your_chat_id_here
```

4. Deploy the bot with Render or your preferred platform.

## How it works

- The bot sends Gold/USD signals 3 times a day (at 08:00, 14:00, 20:00 UTC).
- Signals are based on advanced confirmation strategies (customizable in `bot.py`).
- No token is stored in code for security.

## Requirements

- Python 3.8+
- Libraries: `python-telegram-bot`, `requests`

## Notes

- Replace the `get_gold_usd_price()` API call with your preferred market data provider.
- Customize the `advanced_confirmation()` function for your trading strategy.
