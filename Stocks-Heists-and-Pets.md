# 📈 Stocks, Syndicate Heists, Pets & Mystery Crates

This guide details advanced gameplay systems in **`@m3rcena/eco`**: simulated stock and crypto trading, multiplayer syndicate heists, companion pets, and mystery loot unboxing.

---

## 📈 1. Simulated Stock & Crypto Exchange (`StockMarketManager`)

Simulates a live financial market with price fluctuations, volatility metrics, and candlestick chart rendering.

### Default Assets Tracked (`DEFAULT_STOCKS`)
- **`TECH`**: Antigravity Technologies (Base: 🪙 250.00, Volatility: Medium)
- **`CRYP`**: Cyber Bitcoin (Base: 🪙 1,200.00, Volatility: High)
- **`CORP`**: Apex Global Conglomerate (Base: 🪙 500.00, Volatility: Low)
- **`AERO`**: Orbital Aerospace (Base: 🪙 750.00, Volatility: Medium)

### Programmatic Methods
```typescript
// 1. Fetch live market prices and 24h metrics
const stocks = eco.stocks.getStocks();

// 2. Buy shares of stock
const order = await eco.stocks.buyStock(userId, "TECH", 10);
if (order.success) {
  console.log(`Purchased 10 shares of TECH at 🪙 ${order.pricePerShare}!`);
}

// 3. Sell shares of stock
const sale = await eco.stocks.sellStock(userId, "TECH", 5);
if (sale.success) {
  console.log(`Sold 5 shares! Realized Profit/Loss: 🪙 ${sale.realizedPnL}`);
}

// 4. Inspect user portfolio
const portfolio = await eco.stocks.getUserPortfolio(userId);
console.log(`Portfolio Total Valuation: 🪙 ${portfolio.totalValuation.toLocaleString()}`);
```

### Canvas Market Chart Renderer
```typescript
import { RenderMarketChart } from "@m3rcena/eco";

const chartBuffer = await RenderMarketChart.render({
  symbol: "TECH",
  name: "Antigravity Technologies",
  currentPrice: 342.50,
  change24h: 8.4,
  history: [310, 315, 320, 318, 330, 342.50],
});
```

### Components V2 UI Terminal
```typescript
import { EcoStockMarketUI } from "@m3rcena/eco";

new EcoStockMarketUI(eco, { context: interaction }).start();
```

---

## 🦹 2. Multiplayer Syndicate Heists (`HeistManager`)

Assemble a syndicate crew of up to 4 players to rob high-security bank vaults.

### Crew Roles
- **Hacker**: Disables security lasers and firewall protocols.
- **Muscle**: Subdues bank guards and security patrols.
- **Driver**: Accelerates getaway speeds and lowers arrest probability.
- **Infiltrator**: Cracks vault lock combinations.

### Vault Targets (`DEFAULT_HEIST_TARGETS`)
1. **🏦 Local Credit Union**: Easy (🪙 50,000 Loot)
2. **🏛️ Central Federal Reserve**: Hard (🪙 250,000 Loot)
3. **🌐 Global Cyber Vault**: Insane (🪙 1,000,000 Loot)

### Programmatic Methods
```typescript
// 1. Create a heist recruitment lobby
const lobby = await eco.heist.createLobby(interaction.user.id, interaction.user.username, "federal_reserve");

// 2. Crew members join with specialized roles
eco.heist.joinLobby(lobby.session!.id, friendId, "FriendUsername", "Hacker");

// 3. Execute the heist
const outcome = await eco.heist.executeHeist(lobby.session!.id);
if (outcome.success) {
  console.log(`HEIST SUCCESSFUL! Total Loot: 🪙 ${outcome.totalLoot.toLocaleString()} split among ${outcome.payouts.length} crew members!`);
} else {
  console.log(`BUSTED! Crew arrested. Required bail: 🪙 ${outcome.bailAmount}`);
}
```

### Components V2 UI Lobby
```typescript
import { EcoHeistUI } from "@m3rcena/eco";

new EcoHeistUI(eco, { context: interaction }).start();
```

---

## 🐾 3. Companion Pets & Foraging (`PetManager`)

Adopt pets, feed them, level up companion loyalty, and dispatch them on timed expeditions for passive foraging loot:

### Available Pets (`DEFAULT_PETS`)
- 🐕 **Golden Retriever**: Companion loyalist.
- 🐈 **Cyber Cat**: Agile scavenger.
- 🐉 **Shadow Dragon**: Rare mythical companion.
- 🦅 **Robo Falcon**: High-altitude forager.

### Programmatic Methods
```typescript
// 1. Adopt a companion pet
await eco.pets.adoptPet(userId, "golden_retriever", "Buddy");

// 2. Feed companion pet (restores hunger and awards XP)
await eco.pets.feedPet(userId, "golden_retriever");

// 3. Dispatch on a 2-hour foraging expedition
await eco.pets.sendExpedition(userId, "golden_retriever", 2);

// 4. Claim expedition foraging rewards upon completion
const reward = await eco.pets.claimExpedition(userId, "golden_retriever");
console.log(`Pet returned with 🪙 ${reward.reward?.coins} and items!`);
```

---

## 🎁 4. Mystery Loot Crates (`CrateManager`)

Unbox mystery crates with animated reveals and rare item rewards:

### Crate Tiers
- **Common Crate**: 🪙 1,500 (Small coins + Common consumables)
- **Rare Crate**: 🪙 5,000 (Coins + XP + Tools)
- **Epic Crate**: 🪙 25,000 (Large payouts + Swiss Keys)
- **Legendary Crate**: 🪙 100,000 (Huge jackpots + Permanent multipliers)

### Programmatic Methods
```typescript
const unboxing = await eco.crates.openCrate(userId, "rare");
console.log(`Unboxed 🪙 ${unboxing.coins.toLocaleString()} and +${unboxing.xp} XP!`);
```

### Components V2 UI Unboxing
```typescript
import { EcoCrateUI } from "@m3rcena/eco";

new EcoCrateUI(eco, { context: interaction }).start();
```
