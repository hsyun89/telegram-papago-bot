# telegram-papago-bot

A Telegram chatbot that answers with translations, lottery numbers or the Bitcoin price.
A Flask server is connected to a Telegram webhook and deployed to Heroku (2019.08).

## Commands

| You send | Reply |
|---|---|
| `/번역 안녕하세요` ("/translate hello") | Korean translated into English with Papago (Naver API) |
| A message containing `로또` ("lotto") | Six lottery numbers |
| A message containing `비트코인` ("Bitcoin") | BTC opening price on Bithumb |
| Anything else | Echoes your message back |

## How it works

1. Telegram POSTs each new message to the webhook URL (`https://<server>/<bot token>`). Putting the token in the path makes it hard for others to guess the URL and send fake requests.
2. Flask (`app.py`) reads the message and builds a reply.
3. The reply goes out through Telegram's `sendMessage` API.

`papago.py` is a separate script for trying out the Papago translation API.

## Running it

Create a virtual environment with Python 3.7 and install the packages.

```bash
python -m venv venv
source venv/Scripts/activate   # on macOS/Linux: venv/bin/activate
pip install -r requirements.txt
```

Put the keys in a `.env` file (read with python-decouple).

```
TELEGRAM_TOKEN=token_from_BotFather
NAVER_CLIENT_ID=Naver_Developers_client_ID
NAVER_CLIENT_SECRET=Naver_Developers_client_secret
```

Locally, use ngrok to get a public URL and set the webhook.

```bash
python app.py
ngrok http 5000
```

```
https://api.telegram.org/bot{token}/setWebhook?url=https://{ngrok URL}/{token}
```

## Deploying to Heroku

A `Procfile` (`web: python app.py`) and `runtime.txt` (`python-3.7.3`) are included.

```bash
heroku login
heroku create {app name}
git push heroku master
```

After deploying, point the webhook at the Heroku URL and the bot runs around the clock. To make changes, point the webhook back to ngrok while developing, redeploy, then switch it back to Heroku.

## Limitations

- The `chat_id` for replies is hardcoded, so the bot only answers its author's account.
- Lottery numbers are drawn from `range(1, 45)`, so 45 never comes up.
