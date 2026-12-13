# SkillGap Studio · Front Desk AI

A front desk assistant for restaurants and small businesses:

- **Website:** a 3D animated AI eye with chat, hands-free voice, an order menu with pictures, and live open/closed status.
- **Phone line:** the same AI answers the restaurant's phone number, takes pickup orders, and sends them to the kitchen.

## Files
- `business.json`: **the one place to edit each client's info**: name, hours, exact schedule, menu (name, price, photo), tone and voice. The website and phone line both use it.
- `index.html`: the 3D eye web app. Its built-in settings block is only used when the page runs without the server (like the claude.ai preview).
- `server.py`: website, AI chat, natural voice, phone line, kitchen orders page.
- `requirements.txt`: Python package the server needs (aiohttp).

Menu photos: in `business.json`, each menu item is `[name, price, photo]`. Use a photo file or link from the client (e.g. `"photos/taco.jpg"`), or the sample drawings `taco`, `quesadilla`, `burrito`, `torta`, `fries`, `drink`.

## Run locally
```bash
pip install -r requirements.txt
read -rs -p 'API key: ' OPENAI_API_KEY; echo
export OPENAI_API_KEY
python3 server.py
```
Open http://127.0.0.1:8000

## Deploy on Render
New Web Service → this repo → Build command `pip install -r requirements.txt` → Start command `python3 server.py`.

Environment variables:

| Name | What it's for |
|---|---|
| `OPENAI_API_KEY` | Turns on the live AI, the Natural voice and the phone line |
| `ADMIN_KEY` | Any secret word you choose; protects the kitchen orders page |
| `OPENAI_TTS_VOICE` | Optional: Natural voice for the website (e.g. coral, sage, verse) |
| `CHAT_PER_MINUTE`, `CHAT_PER_DAY` | Optional: per-visitor limits (default 16 and 120) |

## The AI phone line (Twilio)
1. Make a free Twilio account (the trial gives you credit to buy a number and test).
2. Buy a phone number in Twilio.
3. In that number's settings, under **Voice → A call comes in**, choose **Webhook**, method **HTTP POST**, and enter:
   `https://YOUR-RENDER-SITE.onrender.com/voice`
4. Save, then call the number. The AI greets the caller, answers questions, takes the order, reads it back with the total, asks for a pickup name, and says goodbye.

Callers can interrupt the AI mid-sentence, like a normal conversation.

**Getting orders to the kitchen:**
- Kitchen screen: open `https://YOUR-RENDER-SITE.onrender.com/orders?key=YOUR_ADMIN_KEY` on the restaurant's tablet or phone. It refreshes every 15 seconds.
- Text message (optional): add `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER` (your Twilio number) and `OWNER_PHONE` (the restaurant's cell), and every confirmed order is texted to the owner.
- Optional: `TWILIO_TTS_VOICE` picks the phone voice Twilio uses (see Twilio's ConversationRelay voice list).

Notes:
- Orders on the kitchen screen are kept in memory, so a server restart clears the list. The texted orders are the permanent record.
- On Render's free plan, the server sleeps when idle and the first call can take a while to connect. For a real client, use a paid instance so calls are answered right away.
- Costs: Twilio charges per phone number per month plus per-minute rates for the call and ConversationRelay; OpenAI charges per AI reply. A short order call is typically a few cents.
