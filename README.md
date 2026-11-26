# Crypto-
Crypto
Build a complete web app called "MineControl": a dashboard to
start, stop, and monitor crypto mining (Monero, Bitcoin via
ASIC) on users' OWN hardware, with M-Pesa subscription plans.
Generate ALL code in one response, no pauses, no placeholders.
Every file must be complete and runnable.

STACK
React + Vite + Tailwind (mobile-first); Node.js/Express with
TypeScript; PostgreSQL + Prisma; Socket.IO; JWT auth + bcrypt;
Docker Compose (frontend, backend, db, nginx).

PART 1: MINING
1. Miner control: wrap open-source miners (XMRig, cgminer) as
   subprocesses; read their API/logs; start/stop/restart. No
   custom hashing code.
2. Pool/wallet setup with per-coin address validation. Never
   ask for private keys or seed phrases.
3. Live dashboard: hashrate, shares, uptime, temperature, power,
   estimated earnings, 24h/7d/30d charts.
4. Profitability calculator (hashrate, watts, electricity cost,
   pool fee) with an "unprofitable" warning.
5. Safety: auto-pause on high temperature, off-peak schedule,
   CPU/GPU usage cap.
6. Multi-rig view via a lightweight user-installed agent with
   signed API keys.
7. Email/Telegram alerts when a rig goes offline or hashrate
   drops over 30%.

PART 2: PLANS AND M-PESA
Plans: Free (1 rig), Pro KES 500/month (5 rigs, alerts),
Business KES 2,000/month (unlimited rigs).

Receiving number (use exactly as written):
0110725269 / +254110725269
Config: RECEIVER_DISPLAY="0110725269",
RECEIVER_INTL="+254110725269", RECEIVER_API="254110725269".

A) STK Push (Daraja API): accept 07XX, 01XX, +254 formats and
   normalise to 254XXXXXXXXX; store pending payment; callback
   endpoint verifies result and activates the subscription
   (idempotent by CheckoutRequestID); live UI update via
   WebSocket; handle timeouts and cancellations.
B) Manual: show "0110725269 / +254110725269" with a copy button;
   user submits M-Pesa code; admin approves/rejects; block
   duplicate codes.
Credentials in .env only (MPESA_CONSUMER_KEY,
MPESA_CONSUMER_SECRET, MPESA_SHORT
