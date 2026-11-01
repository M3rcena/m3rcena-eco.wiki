# 🎰 Casino & High-Stakes Gambling Suite

`@m3rcena/eco` features a complete casino suite audited for mathematical fairness and engaging visual presentation.

---

## 🎲 Available Casino Games

1. **Coinflip**: Fast 50/50 odds on Heads or Tails.
2. **Dice**: High/Low prediction or exact face prediction.
3. **Slots**: 3-reel slot machine with a 50x Mega Jackpot for Triple 7s (`7️⃣ 7️⃣ 7️⃣`).
4. **European Roulette**: Full roulette betting: red, black, green (0), even, odd, or exact numbers.
5. **Crash Multiplier**: Exponential multiplier curve; cash out before the curve crashes.
6. **Blackjack Table**: Full dealer vs. player blackjack with Hit, Stand, and Double Down.

---

## 🃏 1. Interactive Blackjack Table (`EcoBlackjackUI`)

Interactive blackjack powered by Discord Components V2 buttons (`Hit`, `Stand`, `Double Down`).

```typescript
import { EcoBlackjackUI } from "@m3rcena/eco";

// Launch interactive blackjack session
new EcoBlackjackUI(eco, {
  context: interaction,
  betAmount: 500,
}).start();
```

### Headless Blackjack API (`CasinoManager`)
```typescript
// 1. Deal initial hands
const game = await eco.casino.startBlackjackGame(userId, 1000);
console.log(`Player: ${game.playerTotal} | Dealer Shows: ${game.dealerHand[0].value}`);

// 2. Hit (Draw another card)
const afterHit = await eco.casino.blackjackHit(game.gameId);

// 3. Stand (Dealer plays out hand)
const finalResult = await eco.casino.blackjackStand(game.gameId);
console.log(`Outcome: ${finalResult.outcome} | Payout: 🪙 ${finalResult.payout.toLocaleString()}`);

// 4. Double Down (Double bet, take exactly 1 card, and stand)
const doubleResult = await eco.casino.blackjackDouble(game.gameId);
```

---

## 🎰 2. Slot Machine (`slots`)

Spins 3 randomized reels with payouts scaled by matching symbols:
- `7️⃣ 7️⃣ 7️⃣`: 50x Mega Jackpot
- `💎 💎 💎`: 15x Diamond Tier
- `🔔 🔔 🔔`: 8x Bell Tier
- `🍒 🍒 🍒`: 4x Cherry Tier
- Any Pair: 1.5x Return

```typescript
const res = await eco.slots(userId, 250);

console.log(`Reels: [ ${res.reels.join(" | ")} ]`);
if (res.won) {
  console.log(`JACKPOT! Won 🪙 ${res.payout.toLocaleString()} (${res.multiplier}x multiplier)!`);
} else {
  console.log("Better luck next spin!");
}
```

---

## 🎡 3. European Roulette (`roulette`)

Supports standard European roulette betting options:

```typescript
// Color Bets (Red or Black: 2x payout | Green 0: 36x payout)
const resColor = await eco.roulette(userId, 500, "red");

// Parity Bets (Even or Odd: 2x payout)
const resEven = await eco.roulette(userId, 500, "even");

// Exact Number Bets (0 to 36: 36x payout)
const resNumber = await eco.roulette(userId, 100, 17);
```

---

## 🚀 4. Crash Multiplier (`crash`)

Simulates exponential market growth. The player specifies a target cashout multiplier:

```typescript
const res = await eco.crash(userId, 200, 2.75); // Cash out at 2.75x

if (res.won) {
  console.log(`Cashed out at 2.75x! The rocket crashed at ${res.crashPoint}x. Won 🪙 ${res.payout.toLocaleString()}!`);
} else {
  console.log(`Crashed too early at ${res.crashPoint}x! Lost 🪙 200.`);
}
```

---

## 🪙 5. Coinflip (`coinflip`) & Dice (`dice`)

```typescript
// Coinflip
const flip = await eco.coinflip(userId, 500, "heads");
console.log(`Result: ${flip.outcome} (Won: ${flip.won})`);

// Dice (Prediction: "high" for 4-6, "low" for 1-3, or exact 1-6)
const roll = await eco.dice(userId, 300, "high");
console.log(`Rolled a ${roll.roll}! (Won: ${roll.won})`);
```
