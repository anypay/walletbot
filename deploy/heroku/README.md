# Heroku Deployment for Anypay WalletBot

This directory contains a one-click Heroku deployment template for [Anypay WalletBot](https://github.com/anypay/walletbot) — the self-custody headless wallet that automates cryptocurrency payouts for businesses accepting Bitcoin, Ethereum, and stablecoins.

## Quick Deploy

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/anypay/walletbot)

**Note:** The Heroku deploy button will deploy from the root of the repository. After creating your app, Heroku will automatically use this `deploy/heroku/` subfolder's configuration.

## Prerequisites

Before deploying, you need:

1. **Anypay merchant account** — Sign up at [anypayx.com/auth/signup](https://www.anypayx.com/auth/signup)
2. **WalletBot auth token** — Generate from your Anypay dashboard: **Settings → WalletBot API Keys**
3. **12-word BIP39 seed phrase** — Generate a fresh one or use an existing wallet seed
   - **⚠️ NEVER commit your seed phrase to version control**
   - For production: generate offline and store securely
   - You can use [iancoleman.io/bip39](https://iancoleman.io/bip39) (offline recommended)
4. **Heroku account** — Free tier works for testing; hobby/production dynos recommended for 24/7 uptime

## Deployment Methods

### Method 1: One-Click Deploy Button (Recommended)

1. Click the "Deploy to Heroku" button above
2. Choose a unique app name (e.g., `my-walletbot-production`)
3. Select your region (US or EU)
4. Set the required config vars:
   - `WALLETBOT_SEED_PHRASE` — Your 12-word mnemonic (space-separated)
   - `WALLETBOT_AUTH_TOKEN` — Your API key from Anypay dashboard
5. Click **Deploy app**

Heroku will automatically:
- Clone the repository
- Navigate to the `deploy/heroku/` subfolder
- Run `npm install` and `npm run build`
- Start the worker with `node dist/main.js`

### Method 2: Manual Deploy from Subfolder

If you need to make changes before deploying, or deploy updates:

```bash
# Clone the main repository
git clone https://github.com/anypay/walletbot.git
cd walletbot

# Create a Heroku app
heroku create my-walletbot-app

# Set required environment variables
heroku config:set WALLETBOT_SEED_PHRASE="your twelve word seed phrase here"
heroku config:set WALLETBOT_AUTH_TOKEN="your_api_token_here"

# Deploy the deploy/heroku subfolder using git subtree
git subtree push --prefix deploy/heroku heroku main
```

### Method 3: Deploy Updates

After making changes to the Heroku deployment configuration:

```bash
# From the walletbot repository root
git subtree push --prefix deploy/heroku heroku main
```

This command pushes only the `deploy/heroku/` subfolder to your Heroku app's git remote.

## Verify Deployment

```bash
# View real-time logs
heroku logs --tail --app YOUR_APP_NAME

# Check the app is running
heroku ps --app YOUR_APP_NAME

# View Prometheus metrics
curl https://YOUR_APP_NAME.herokuapp.com/metrics
```

You should see WalletBot connect to the Anypay API and begin listening for payout tasks.

## Local Development

To test the Heroku deployment locally:

```bash
# Navigate to this directory
cd deploy/heroku

# Install dependencies
npm install

# Create a .env file (NEVER commit this!)
cat > .env << 'EOF'
WALLETBOT_SEED_PHRASE="your twelve word seed phrase goes here"
WALLETBOT_AUTH_TOKEN="your_walletbot_api_key"
PORT=5000
EOF

# Build and start
npm run build
npm start
```

## Configuration

The WalletBot instance is configured in `src/main.ts`. Key options:

| Environment Variable | Default | Description |
| --- | --- | --- |
| `WALLETBOT_SEED_PHRASE` | *required* | Your 12-word BIP39 mnemonic |
| `WALLETBOT_AUTH_TOKEN` | *required* | Anypay WalletBot API token |
| `PORT` | *Heroku assigns* | HTTP server port for metrics |
| `WALLETBOT_API_BASE` | `https://walletbot.anypayx.com` | Anypay API endpoint |

For advanced configuration options, see the main [WalletBot README](../../README.md).

## How It Works

1. **Heroku Dyno** — Runs `node dist/main.js` via the `Procfile`, which starts the WalletBot worker
2. **WalletBot Worker** — Connects to Anypay API, derives wallet keys from your seed phrase, and listens for payout tasks
3. **Anypay API** — Sends payout instructions when customers pay invoices
4. **Crypto Payouts** — WalletBot signs and broadcasts transactions using your self-custodied wallet

The entire flow is event-driven. Your Heroku dyno runs continuously, processing payouts as they arrive.

## Monitoring

WalletBot exposes Prometheus metrics at `/metrics`:

- `walletbot_*` gauges and counters for payment processing
- API latency and error rates
- Wallet balance information

Connect Heroku's Datadog add-on or any Prometheus-compatible monitoring service to track these metrics.

## Security Best Practices

1. **Never commit secrets** — The `.gitignore` already excludes `.env` files
2. **Use Heroku Config Vars** — Set sensitive values via `heroku config:set`, never in code
3. **Rotate credentials regularly** — Update `WALLETBOT_AUTH_TOKEN` periodically in Heroku dashboard
4. **Production wallet isolation** — Use a dedicated seed phrase for production, separate from testing
5. **Enable Heroku's private spaces** — For compliance-sensitive deployments

## Troubleshooting

### App crashes on startup

```bash
# Check logs for errors
heroku logs --tail --app YOUR_APP_NAME

# Common issues:
# - Missing WALLETBOT_SEED_PHRASE or WALLETBOT_AUTH_TOKEN
# - Invalid seed phrase format (must be 12 words, space-separated)
# - Build failure (check npm install output)
```

### WalletBot not processing payments

```bash
# Verify config vars are set
heroku config --app YOUR_APP_NAME

# Check API connectivity in logs
heroku logs --tail --app YOUR_APP_NAME | grep "Anypay"

# Ensure your auth token is valid (regenerate from Anypay dashboard if needed)
```

### Metrics endpoint not responding

```bash
# Check if dyno is running
heroku ps --app YOUR_APP_NAME

# Verify PORT is not hardcoded (Heroku assigns it dynamically)
# Should use: process.env.PORT in src/main.ts
```

## Files in This Directory

- **`app.json`** — Heroku app manifest defining deployment configuration
- **`Procfile`** — Process definition (runs `node dist/main.js`)
- **`package.json`** — Dependencies and build scripts
- **`src/main.ts`** — Entry point that instantiates WalletBot
- **`tsconfig.json`** — TypeScript compiler configuration
- **`docs/assets/`** — Banner and logo images

## Related Documentation

- [Main WalletBot README](../../README.md) — Full documentation for the core library
- [Anypay Documentation](https://www.anypayx.com/docs) — Platform guides and API reference
- [Heroku Node.js Guide](https://devcenter.heroku.com/articles/getting-started-with-nodejs) — Heroku deployment basics

## Support

- **WalletBot issues:** [github.com/anypay/walletbot/issues](https://github.com/anypay/walletbot/issues)
- **Anypay support:** [anypayx.com/docs](https://www.anypayx.com/docs)
- **Heroku help:** [devcenter.heroku.com](https://devcenter.heroku.com)

---

<p align="center">
  <sub>Part of <a href="https://github.com/anypay/walletbot">Anypay WalletBot</a> — Bitcoin & Stablecoin Payments For Business</sub>
</p>
