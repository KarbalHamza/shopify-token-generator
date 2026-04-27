# Shopify OAuth Token Generator

A simple Node.js script to generate a Shopify Admin API access token via OAuth — no framework, no dependencies, just Node.js built-ins.

## What it does

1. Starts a local HTTP server on port 80
2. Opens your browser to the Shopify OAuth authorization page
3. Captures the authorization code automatically after you approve
4. Exchanges the code for a permanent access token
5. Prints the token directly in your terminal

If port 80 is unavailable, it falls back to **manual mode** — you copy the redirect URL from your browser and paste it in the terminal.

---

## Requirements

- Node.js 16+
- A Shopify Partners account with an app (client ID + secret)
- Your store domain

---

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/KarbalHamza/shopify-token-generator.git
cd shopify-token-generator
```

### 2. Edit `get-token.js`

Open the file and fill in your credentials at the top:

```js
const CLIENT_ID     = 'your_client_id';
const CLIENT_SECRET = 'your_client_secret';
const SHOP          = 'your-store.myshopify.com';
const REDIRECT_URI  = 'http://localhost/NewAppInstall'; // must match your app config
```

### 3. Configure redirect URI in Shopify Partners

In your [Shopify Dev Dashboard](https://partners.shopify.com), make sure your app has this redirect URI:

```
http://localhost/NewAppInstall
```

---

## Usage

### Automatic mode (port 80)

```bash
sudo node get-token.js
```

The browser opens automatically. Click **"Install app"** in Shopify. The token appears in your terminal.

### Manual mode (if port 80 is blocked)

```bash
node get-token.js
```

The script opens your browser, you approve the app, the browser shows a connection error — **copy the full URL from the address bar** and paste it in the terminal. The token is extracted automatically.

---

## Output

```
============================================================
🎉  TOKEN OBTENU AVEC SUCCÈS !
============================================================

SHOPIFY_ACCESS_TOKEN=shpca_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

Scopes : read_products,read_orders,read_themes,...
============================================================
```

Copy the token into your `.env` file:

```env
SHOPIFY_ACCESS_TOKEN=shpca_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

---

## Required Scopes

Make sure your Shopify app has these scopes enabled in the Dev Dashboard before running:

| Scope | Purpose |
|---|---|
| `read_products` | Access products and variants |
| `read_inventory` | Access inventory levels |
| `read_themes` | Access theme data |
| `write_script_tags` | Inject frontend scripts |
| `read_orders` | Access order data |
| `write_webhooks` | Register webhooks |
| `read_customers` | Access customer data |

---

## Notes

- The token is permanent until you rotate it or uninstall the app
- Never commit your `CLIENT_SECRET` or generated token to version control
- Add `.env` to your `.gitignore`

---

## License

MIT
