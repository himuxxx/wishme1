# Birthday Surprise Website — Setup

## Files
- `index.html` — main birthday website (sob animation/story shoho)
- `admin.html` — settings panel (name, photo, dialogue, card, message — sob change kora jay)
- `api/comment.js` — Telegram comment pathanor server part (token browser-e thake na)
- `song.mp3` — background music (nijer gan chaile same name-e replace koro, ba admin panel-e music URL dao)
- `database.rules.json` — Firebase Realtime Database rules

## Deploy (GitHub → Vercel)
1. Ei folder-er sob file GitHub repo-te upload koro.
2. Vercel-e repo import kore deploy koro.
3. Vercel Project → Settings → Environment Variables-e dao:
   - `TELEGRAM_BOT_TOKEN` = BotFather theke neya token
   - `TELEGRAM_CHAT_ID` = tomar chat ID
4. Env var deyar por Vercel-e ekbar Redeploy koro.

## Admin panel chalu kora (Firebase)
1. Firebase Console → Authentication → Sign-in method → **Email/Password** enable koro.
2. Authentication → Users → nijer admin email/password diye ekta user banao.
3. Realtime Database → Rules-e `database.rules.json`-er content bosiye Publish koro.
   (Etay website sobai dekhte parbe, kintu settings sudhu login kora admin-i change korte parbe.)
4. Website-er `/admin` page-e login kore settings change kore Save dao.

## Important
- Purono code-e Telegram bot token website-er vitore chilo — ei package theke token soriye deya hoyeche.
  Token-ta age kothao share hoye thakle BotFather-e `/revoke` kore notun token niye Vercel env-e bosao.
- Firebase web config (apiKey shoho) browser-e thaka normal; asol protection holo database rules.
