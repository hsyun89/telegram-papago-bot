# telegram-papago-bot

텔레그램으로 말을 걸면 번역, 로또 번호, 비트코인 시세를 답해 주는 챗봇입니다.
Flask 서버를 텔레그램 웹훅에 연결하고 Heroku에 배포했습니다(2019.08).

## 명령

| 보내는 말 | 답 |
|---|---|
| `/번역 안녕하세요` | 파파고(네이버 API)로 한국어를 영어로 번역 |
| `로또`가 들어간 말 | 로또 번호 6개 |
| `비트코인`이 들어간 말 | 빗썸 BTC 시가 |
| 그 밖의 말 | 보낸 말을 그대로 돌려줌 |

## 동작

1. 텔레그램이 새 메시지를 웹훅 주소(`https://<서버>/<봇 토큰>`)로 POST합니다. 토큰을 경로에 넣어서 남이 주소를 추측해 요청을 보내기 어렵게 했습니다.
2. Flask(`app.py`)가 메시지 내용을 보고 답을 만듭니다.
3. 텔레그램 `sendMessage` API로 답을 보냅니다.

`papago.py`는 파파고 번역 API를 따로 시험해 본 스크립트입니다.

## 실행하려면

Python 3.7에서 가상환경을 만들고 패키지를 설치합니다.

```bash
python -m venv venv
source venv/Scripts/activate   # macOS·Linux는 venv/bin/activate
pip install -r requirements.txt
```

`.env` 파일에 키를 넣습니다(python-decouple로 읽습니다).

```
TELEGRAM_TOKEN=봇파더에서_받은_토큰
NAVER_CLIENT_ID=네이버_개발자센터_ID
NAVER_CLIENT_SECRET=네이버_개발자센터_SECRET
```

로컬에서는 ngrok으로 주소를 만들어 웹훅을 연결합니다.

```bash
python app.py
ngrok http 5000
```

```
https://api.telegram.org/bot{토큰}/setWebhook?url=https://{ngrok 주소}/{토큰}
```

## Heroku 배포

`Procfile`(`web: python app.py`)과 `runtime.txt`(`python-3.7.3`)가 들어 있습니다.

```bash
heroku login
heroku create {앱 이름}
git push heroku master
```

배포한 뒤 웹훅 주소를 Heroku 주소로 바꾸면 24시간 동작합니다. 고칠 때는 웹훅을 다시 ngrok 주소로 돌려 개발하고, 다시 배포한 뒤 Heroku 주소로 되돌립니다.

## 한계

- 답장을 보낼 `chat_id`가 코드에 고정되어 있어서, 만든 사람 계정에만 답합니다.
- 로또 번호를 `range(1, 45)`에서 뽑아서 45가 나오지 않습니다.
