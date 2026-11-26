ZAD OSINT FILE STORE BOT  (v3)  -  no GitHub token / API needed

Files:  main.py  db.py  ui.py  mailpay.py  requirements.txt
Guide:  ZAD_FILE_STORE_SETUP_GUIDE.pdf  (A to Z, Hinglish)

QUICK START (Render, free)
1. Telegram: @BotFather -> /newbot -> BOT_TOKEN.   @userinfobot -> OWNER_ID.
2. Gmail App Password (2-Step ON) -> GMAIL_APP_PASSWORD.   Fampay UPI ID -> UPI_ID.
3. github.com -> New repository (Public) -> "uploading an existing file" -> drag these files -> Commit.
4. render.com -> New -> Web Service -> Public Git Repository -> paste repo link.
   Build: pip install -r requirements.txt     Start: python main.py     Plan: Free
   Environment: BOT_TOKEN, OWNER_ID, GMAIL_USER, GMAIL_APP_PASSWORD, UPI_ID, PYTHON_VERSION=3.11.9
5. Open your bot -> /start (with the OWNER account) -> Admin Panel.

Run on VPS/Termux:  copy .env.example to .env, fill it, then:  pip install -r requirements.txt && python main.py
