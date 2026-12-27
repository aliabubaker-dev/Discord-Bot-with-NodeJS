# Pokemon Discord Bot

A JavaScript Discord bot demo built with discord.js and Pokemon data lookup commands.

## Commands

- `/pokemon <name>` - look up a Pokemon
- `/compare <pokemon1> <pokemon2>` - compare two Pokemon
- `/ability <name>` - look up an ability
- `/typesearch <type> <generation>` - search by type and generation
- `/moves <pokemon> <limit>` - list moves for a Pokemon

## Run locally

Use Node.js 18 or later, install dependencies, and configure the bot credentials in `config.json` using the required values from the Discord Developer Portal.

```bash
npm install
npm run deploy
npm start
```

Keep bot tokens private and do not commit real credentials. Invite the bot to a test server before deploying slash commands.