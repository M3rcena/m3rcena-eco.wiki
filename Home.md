# 🪙 Welcome to @m3rcena/eco Documentation

Welcome to the official documentation for **`@m3rcena/eco`** — the ultimate enterprise-grade Discord.js v14 economy, banking, progression, and casino engine.

---

## 🌟 What is @m3rcena/eco?

`@m3rcena/eco` brings real-world macroeconomic mechanics to Discord bots. Instead of a trivial wallet/bank counter, `@m3rcena/eco` provides a comprehensive financial ecosystem:

* 🏦 **Advanced Banking & Vaults**: 7 upgradeable vault tiers with daily compound interest and robbery protection.
* 💳 **FICO Credit Scoring (300–850)**: Mathematical credit algorithm evaluating loan repayment history, credit utilization, and debt defaults.
* 📜 **Collateralized Bank Loans**: 4 borrowing tiers with dynamic interest rates, payment schedules, and debt collection consequences.
* ⚡ **Municipal Utility Bills**: Realistic electricity, water, and property maintenance bills generated dynamically.
* 🏛️ **Progressive Wealth Taxes**: Progressive tax brackets (2%–8%) with high-stakes tax evasion mechanics and audits.
* 💼 **Dynamic Career Tracks**: 10 professional tiers, work shifts, promotion criteria, and hourly wage scaling.
* 🏬 **Backpack Inventory & Enterprises**: Dynamic item store, inventory management, and passive income businesses.
* 🎰 **Next-Gen Casino Suite**: Discord Components V2 interactive Blackjack, Slots, Roulette, Crash, Coinflip, and Dice.
* 📈 **Simulated Stock Market**: Live market simulator with bull/bear cycles and Rust-powered (`@napi-rs/canvas`) candlestick charts.
* 🚨 **Syndicate Multiplayer Heists**: Cooperative crew-based bank robberies with roles (Hacker, Driver, Muscle, Infiltrator).
* 🐾 **Companion Pets & Foraging**: Adopt pets, level loyalty, feed them, and send on foraging expeditions.
* 🌉 **First-Class Bridge Integration**: Native `EcoBridgeRouter` connects seamlessly with `@m3rcena/bridge` for web dashboards.
* 💾 **Native SQLite & Prisma Handlers**: Built-in zero-config local SQLite (`node:sqlite`) and auto-migrating Prisma ORM storage.

---

## 🚀 Quick Navigation

| Guide | Description |
| :--- | :--- |
| 🏗️ **[Architecture & Database Handlers](Architecture)** | SQLite, Prisma auto-migration, SQL table definitions, options, and storage adapters. |
| 🏦 **[Real Economy & Banking](Real-Economy)** | Vault tiers, compound interest, credit score calculation, loans, bills, taxes, and audits. |
| 💼 **[Careers, Shop & Businesses](Careers-and-Shop)** | Work shifts, promotions, backpack items, inventory trading, and passive income enterprises. |
| 🎰 **[Next-Gen Casino Suite](Casino-Suite)** | Discord Components V2 Blackjack, Roulette, Slots, Crash, Coinflip, and Dice. |
| 📈 **[Stocks, Heists & Pets](Stocks-Heists-and-Pets)** | Simulated stock exchange, candlestick chart generator, multiplayer bank heists, pets, and crates. |
| 🌉 **[Dashboard Bridge Integration](Bridge-Integration)** | Connecting `@m3rcena/eco` to `@m3rcena/bridge` and web dashboards. |
| 🎮 **[Weky Minigames Integration](Weky-Integration)** | Automated payouts, win streaks, PvP coin wagers, and tournament prizes with `@m3rcena/weky`. |

---

## 📦 Installation

```bash
npm install @m3rcena/eco @m3rcena/bridge discord.js
```

### System Requirements
* **Node.js**: `>= 22.0.0`
* **Discord.js**: `^14.0.0`
* **TypeScript**: `>= 5.0`

---

## ⚡ 60-Second Quickstart

```typescript
import { Client, GatewayIntentBits } from "discord.js";
import { EcoManager, EcoProfileUI, EcoShopUI } from "@m3rcena/eco";

const client = new Client({
  intents: [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages, GatewayIntentBits.MessageContent],
});

// 1. Initialize Eco Manager with zero-config SQLite
export const eco = new EcoManager({
  currencySymbol: "🪙",
  currencyName: "Coins",
  embedColor: "#F1C40F",
  database: "sqlite", // Automatically creates ./eco.sqlite with tables & indexes
});

// 2. Slash Command / Message Example
client.on("messageCreate", async (message) => {
  if (message.author.bot) return;

  if (message.content === "!profile") {
    // Render native Components V2 profile passport
    return new EcoProfileUI(eco, { context: message }).start();
  }

  if (message.content === "!work") {
    const shift = await eco.work(message.author.id, message.guildId ?? undefined);
    if (!shift.success) return message.reply("⏳ On cooldown!");
    return message.reply(`💼 Completed shift as **${shift.jobTitle}** and earned **🪙 ${shift.earned.toLocaleString()}**! (+${shift.xp} XP)`);
  }

  if (message.content === "!shop") {
    return new EcoShopUI(eco, { context: message }).start();
  }
});

client.login(process.env.DISCORD_TOKEN);
```
