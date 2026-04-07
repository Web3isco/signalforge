# SignalForge

SignalForge is a hackathon demo for autonomous trading on Stellar.

It shows how a paid signal can move through a full agent loop:

- request a premium market signal
- receive `402 Payment Required`
- read payment instructions
- simulate payment on Stellar Testnet
- retry and unlock the signal
- decide whether to trade
- execute a mock trade and track P&L

## Why it matters

SignalForge combines three ideas that work well together:

- autonomous agents
- programmable payments
- monetized intelligence APIs

Instead of giving market intelligence away for free, the backend treats the signal as a premium digital product. The agent can independently decide to pay for access, unlock the signal, and act on it using budget and confidence controls.

## What is included

### Backend

- Express server with a protected `/signal` endpoint
- `402 Payment Required` response with payment instructions
- mock x402-style payment confirmation flow
- demo API at `POST /demo/run-agent`

### Autonomous agent

- requests the signal endpoint
- handles `402` responses
- simulates Stellar Testnet payment with `@stellar/stellar-sdk`
- retries after payment
- receives and evaluates the signal
- executes a mock `BUY` or `SELL`
- tracks trade history and in-memory P&L

### Frontend

- local dashboard served from `/`
- dark terminal-style layout optimized for demos
- live agent log stream
- explicit payment, signal, trade, and P&L storytelling
- budget, transactions, and trade history panels
- fallback in-browser demo mode when the backend is unavailable

## Project structure

```text
src/
  agent/          core agent helpers like budget, decision, payment, trading
  config/         runtime settings
  controllers/    HTTP and agent orchestration entrypoints
  routes/         Express route wiring
  services/       business logic
  utils/          shared helpers like logging
public/
  index.html      branded hackathon dashboard
  styles.css      dashboard styling
  app.js          browser-side demo logic
```

## Demo flow

### CLI demo

1. Start the backend server.
2. Run the agent from a second terminal.
3. The agent requests `/signal`.
4. The server returns `402 Payment Required`.
5. The agent decides to pay.
6. The agent simulates payment on Stellar Testnet.
7. The agent retries and receives the signal.
8. The agent executes a mock trade if confidence is high enough.
9. The agent logs trade history and P&L.

### Browser demo

1. Open `http://localhost:3000`.
2. Click `Start Agent`.
3. The dashboard triggers `POST /demo/run-agent`.
4. The UI updates with the signal decision, payment timeline, trade execution, budget state, trade ledger, and P&L.

### Fallback browser demo

If Node.js is unavailable, you can still demo the product from the `public` folder using a static server such as VS Code Live Server.

In fallback mode:

1. Open the frontend from the `public` folder.
2. Click `Start Agent`.
3. The UI runs a fully local mock sequence in the browser.

Fallback mode still demonstrates:

- agent reasoning
- Stellar payment moment
- signal receipt
- trade execution
- P&L update

## Rules enforced by the agent

- max total signal budget: `$10`
- do not overspend the remaining budget
- do not execute a trade if confidence is below `0.6`
- `BUY` simulates buying `25 XLM`
- `SELL` simulates selling up to `25 XLM` from inventory

## Demo-friendly logging

The system logs the moments judges care about:

- when the agent decides to pay
- when payment happens
- when the trade executes
- what signal was received
- what the post-trade P&L looks like

## Run locally

### Prerequisites

- Node.js `18+`
- npm

### Install

```bash
npm install
```

### Start the backend

```bash
npm start
```

Server runs at:

- frontend dashboard: `http://localhost:3000`
- signal endpoint: `http://localhost:3000/signal`
- demo endpoint: `http://localhost:3000/demo/run-agent`

### Run the CLI agent

In another terminal:

```bash
npm run agent
```

## Frontend-only demo mode

If you cannot install Node.js, you can still present the UI:

1. Open the `public` folder with a static local server such as VS Code Live Server.
2. Open the generated local URL in your browser.
3. Click `Start Agent`.

This mode uses the in-browser fallback demo and does not require the backend to be running.

## Public hosting for judges

The easiest way to share this project publicly is to deploy the `public` folder as a static site.

### Recommended: Netlify

1. Push the project to GitHub.
2. Log in to Netlify.
3. Create a new site from your GitHub repository.
4. Netlify will detect `netlify.toml` and publish the `public` folder automatically.
5. Share the generated Netlify URL with judges.

This hosted version will run the frontend fallback demo in the browser, so judges can still click `Start Agent` and see the full autonomous flow even without the backend.

### Alternative: GitHub Pages

You can also deploy the contents of the `public` folder to GitHub Pages as a static site.

## Submission advice

For the safest submission package, include:

- the public hosted demo link
- the GitHub repository
- a short demo video

That way judges can watch the intended flow even if they do not run the code locally.

## Environment variables

- `SIGNAL_ENDPOINT`
  Use this to point the CLI agent at another signal server.

- `STELLAR_SECRET`
  Optional Stellar secret for signing the simulated payment transaction.

## Important note

This repo currently uses a mock payment confirmation and a mock trade execution layer for hackathon speed and demo safety.

The frontend is implemented as a fully local static dashboard served directly by Express, which keeps setup light and avoids CDN or build-tool failures during the demo.

The frontend also includes a fallback mode so the UI can still be demoed without Node.js or a running backend.

The next natural upgrade is replacing the mock proof flow with a real Stellar Testnet transaction submission and, if desired, path payment-based trade simulation.

## Suggested pitch

"SignalForge is an autonomous trading agent that can pay for premium market intelligence over Stellar, unlock a monetized signal, and decide whether to trade based on confidence, budget, and execution rules."

## Next upgrades

- real Stellar Testnet transaction submission
- path payment trade simulation
- persistent trade history storage
- live market data inputs
- multiple signal providers
- wallet-backed payment authorization
