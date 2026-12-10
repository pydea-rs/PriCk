# PriCK

PriCK is a Telegram bot that tracks the USD price published on [Irarz](https://irarz.com/). It scrapes the site's index page, converts Persian numerals to numeric values, and sends price updates to subscribers in Persian or English.

The repository started as a small HTML price scraper. The latest bot integration builds on that scraper and adds a Telegram interface, subscriber storage, scheduled updates, and webhook handling.

## Features

- Subscribe to a notification when the scraped price changes (checked about once per minute).
- Subscribe to scheduled price updates (every 10 minutes by default).
- Receive the current scraped data with `/data` and check uptime with `/uptime`.
- Switch between Persian and English using the language button.
- Adjust the scheduled update interval with `/fast`, `/normal`, or `/hourly` (60 minutes). In the current code, `/fast` and `/normal` both set the interval to 1 minute.
- Persist subscriber preferences in a local SQLite database (`data.db`).
- Trigger a broadcast manually through the bot's `/fire` HTTP endpoint.

## How it is built

The scraper is in [`api/price_seek.py`](api/price_seek.py). `PriceSeek` fetches the configured page asynchronously and extracts the HTML element identified by `usdmax` by default. Each result includes the original Persian-formatted value, a numeric `value`, and an English-formatted value. The current bot uses the first result as the USD price.

The Telegram bot is implemented in [`PriCKerBot.py`](PriCKerBot.py). It uses the bot utilities from [Payagram](https://github.com/pya-h/Payagram), a lightweight Python Telegram-bot module created by the same author. Payagram supplies the reusable bot core, message and keyboard types, handler registration, webhook route, and scheduled-job helpers. The Payagram code used by PriCK is included in this repository under [`payagraph/`](payagraph/), alongside the bot-specific handlers, database, and user model. This lets PriCK reuse the existing bot foundation and connect it to `PriceSeek` without setting up a separate bot framework. To work on the general-purpose framework itself, see the [Payagram repository](https://github.com/pya-h/Payagram).

## Requirements

- Python 3.10 or newer
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- A publicly reachable HTTPS URL for Telegram's webhook

## Run locally

1. Clone the repository and enter its directory.

   ```bash
   git clone https://github.com/pydea-rs/PriCk.git
   cd PriCk
   ```

2. Create and activate a virtual environment, then install dependencies.

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env` and set the bot configuration:

   ```dotenv
   BOT_TOKEN=your_telegram_bot_token
   BOT_USERNAME=your_bot_username
   HOST_URL=https://your-public-host/
   ADMIN_USERNAME=
   ADMIN_PASSWORD=
   VIP_BOT_TOKEN=
   ```

   `HOST_URL` must be the public HTTPS address where the bot's root webhook route (`/`) is reachable. Keep `.env` private.

4. Start the bot web server:

   ```bash
   python PriCKerBot.py
   ```

5. In another terminal, with the same environment activated and `.env` available, register the Telegram webhook:

   ```bash
   python payagraph/setwh.py
   ```

The bot stores users and subscription preferences in `data.db` in the working directory. The server must stay running to receive webhook updates and send scheduled notifications.

## Scraper usage

The scraper can also be used independently from the bot:

```python
import asyncio
from api.price_seek import PriceSeek

async def main():
    prices = await PriceSeek().get_all()
    print(prices)

asyncio.run(main())
```

`PriceSeek` accepts a price element ID, its parent HTML tag, a page URL, and a request timeout. For example, `PriceSeek(price_key="usdmax", parent_html_tag="span", url="irarz.com")` uses the bot's current defaults. The extraction pattern and formatting logic may need adjustment for other sites or page layouts.

## HTTP endpoint

The bot exposes `GET /fire` on its Flask server. Calling it fetches the latest prices and broadcasts them to users subscribed to either notification type. This endpoint has no authentication in the current implementation, so only expose it behind access controls if the deployment requires them.

## Project layout

```text
PriCKerBot.py       Telegram bot setup, handlers, and scheduled price jobs
api/                Async HTTP client and PriceSeek scraper
payagraph/          Payagram bot framework code used by this project
models/             User model and subscription preferences
db/                 SQLite database interface
resources/texts.json Persian and English bot text and keyboard labels
cli-example/        Earlier standalone scraper/API example
```

## Notes

- The scraper currently targets Irarz's page and the `usdmax` element ID. It depends on the site's HTML structure and may need updates if that structure changes.
- The bot schedules price-change checks every minute and scheduled subscriber messages every 10 minutes by default. `/fast` and `/normal` currently both set scheduled messages to every minute; `/hourly` sets them to every 60 minutes.
- `HOST_URL` is used by the webhook registration helper and should point to this running service over HTTPS.
