# Dyna Store

Game shop demo with **Bakong KHQR** top-up and **automatic balance** after payment (MD5 check).

## Upload to GitHub

1. Create a new repo on GitHub.
2. In this folder:

```bash
git init
git add .
git commit -m "Dyna Store with Bakong KHQR auto top-up"
git branch -M main
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```

**Do not commit secrets.** These are already in `.gitignore`:

- `standalone/bakong.config.local.js` (your email, tokens, account)
- `standalone/.bakong-runtime.json` (cached JWT)

Copy the example config locally after clone:

```bash
copy standalone\bakong.config.example.js standalone\bakong.config.local.js
```

Then edit `bakong.config.local.js` with your Bakong account and register email.

## Run payments (auto top-up)

Browsers cannot call Bakong directly (CORS). Use the included Node server:

1. **Windows:** double-click **`start.bat`**
2. **Or:** `node server.mjs`
3. Open **http://127.0.0.1:8787/index.html**

If you opened `index.html` from another port or preview, the app will redirect to port **8787** when the server is running.

### Flow

1. Choose amount → **Pay with Bakong KHQR**
2. Scan and pay in Bakong (within 10 minutes)
3. Balance updates automatically — no confirm button

### Config (`standalone/bakong.config.local.js`)

```js
window.DYNA_BAKONG_CONFIG = {
  email: 'your-register-email@example.com',  // api-bakong.nbc.gov.kh/register
  account: 'yourname@aba',                   // real Bakong ID
  registerToken: 'rbk…',                     // optional, from register page
  proxy: 'http://127.0.0.1:8787/api/check-md5',
}
```

Server console should show: `JWT: ready — scan KHQR → pay → balance auto-updates`

## GitHub Pages (optional)

Static Pages alone cannot run `server.mjs`. For live MD5 checks on a public URL:

1. Deploy `server.mjs` to [Render](https://render.com) (free Web Service, start command: `node server.mjs`).
2. Set `proxy` in your deployed site config to `https://YOUR-APP.onrender.com/api/check-md5`.

## React version (optional)

```bash
npm install
npm run dev
```

Open **http://localhost:5173/react.html**

## License

Demo project — use at your own risk for payments; verify Bakong API terms.
