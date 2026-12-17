# telegram_channel_watcher

A small synchronous Python script that watches a public Telegram channel for keywords and forwards matching posts to a chat through a bot.

How it works: every few seconds it downloads the channel's public web preview (`https://t.me/s/<channel>`) with `requests`, parses posts with BeautifulSoup, and for each new post that contains any keyword (case-insensitive) sends the link and a snippet via the Bot API `sendMessage`. The last seen post id is kept in memory only.

A Go rewrite of the same tool: [telegram_channel_watcher_go](https://github.com/andy-takker/telegram_channel_watcher_go).

## Configuration

| Variable | Required | Meaning |
|---|---|---|
| `APP_BOT_TOKEN` | yes | Telegram bot token |
| `APP_CHANNEL_USERNAME` | yes | Public channel username, without `@` |
| `APP_CHAT_ID` | yes | Chat or group that receives alerts |
| `APP_KEYWORD` | yes | Comma-separated keywords |
| `APP_LAST_SEEN_ID` | no | Skip posts up to this id (default `0`) |
| `APP_POLL_SECONDS` | no | Poll interval in seconds (default `5`) |

## Run

```bash
cp .env.dev .env   # fill in the values
docker compose --env-file .env up --build -d
```

Or locally with [uv](https://github.com/astral-sh/uv):

```bash
uv sync
set -a && source .env && set +a
uv run python -m telegram_channel_parser
```

## Status

Personal utility, no tests. Works only with public channels that have a web preview.
