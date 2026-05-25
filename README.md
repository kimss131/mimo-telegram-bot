# MiMo Telegram Bot

A Telegram bot framework that uses MiMo LLM for natural language crypto operations.

## Features
- Natural language command parsing via MiMo
- Wallet balance monitoring across chains
- Transaction execution with confirmation flow
- Price alerts and portfolio tracking
- Multi-user support with permission system

## Commands
- `/balance` — Show all wallet balances
- `/swap <amount> <from> <to>` — Execute token swap
- `/bridge <amount> <chain_from> <chain_to>` — Cross-chain bridge
- `/alert <token> <price>` — Set price alert
- Chat naturally for complex operations

## Setup
```bash
npm install
export TELEGRAM_BOT_TOKEN=your_token
export MIMO_API_KEY=your_key
node bot.js
```

## License
MIT
