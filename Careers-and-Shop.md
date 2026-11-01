# 💼 Careers, Shop, Inventory & Business Enterprises

This guide covers progression systems in **`@m3rcena/eco`**: employment careers, the interactive shop, player inventory, and passive income businesses.

---

## 👔 1. Career Ladder & Employment (`CareerManager`)

Players can climb a 10-tier corporate career ladder from Janitor to Hedge Fund Managing Director.

### Career Ladder (`DEFAULT_JOBS`)

| Tier | Job Title | Base Salary | Required Level | Required Shifts for Promotion |
| :---: | :--- | :---: | :---: | :---: |
| 1 | 🧹 Janitor | 🪙 150 | Lv 1 | 5 Shifts |
| 2 | ☕ Barista | 🪙 350 | Lv 2 | 10 Shifts |
| 3 | 📦 Delivery Courier | 🪙 650 | Lv 4 | 15 Shifts |
| 4 | 💻 Junior Software Dev | 🪙 1,200 | Lv 7 | 20 Shifts |
| 5 | 🔐 Cyber Security Analyst | 🪙 2,400 | Lv 12 | 25 Shifts |
| 6 | 📈 Wall Street Broker | 🪙 4,800 | Lv 18 | 30 Shifts |
| 7 | 🚀 Aerospace Engineer | 🪙 9,500 | Lv 25 | 35 Shifts |
| 8 | ⚖️ Corporate Law Partner | 🪙 18,000 | Lv 35 | 40 Shifts |
| 9 | 🏥 Chief Medical Officer | 🪙 35,000 | Lv 50 | 50 Shifts |
| 10 | 👑 Hedge Fund Managing Dir | 🪙 75,000 | Lv 75 | Max Tier |

### Programmatic Methods
```typescript
// 1. List all available positions
const jobs = eco.careers.getJobs();

// 2. Apply for a position
const app = await eco.careers.apply(userId, "junior_dev");
if (app.success) {
  console.log(`Hired as ${app.career?.title}! Starting salary: 🪙 ${app.career?.salary.toLocaleString()}`);
}

// 3. Work a shift
const shift = await eco.work(userId);
if (shift.success) {
  console.log(`Completed shift! Earned 🪙 ${shift.earned.toLocaleString()} and +${shift.xp} XP.`);
}
```

---

## 🏬 2. Dynamic Shop & Inventory Buffs (`ShopManager`)

Full item marketplace with active buffs and permanent upgrades.

### Default Item Catalog (`DEFAULT_SHOP_ITEMS`)

| ID | Item Name | Price | Category | Gameplay Effect |
| :--- | :--- | :---: | :---: | :--- |
| `padlock` | 🔒 Titanium Padlock | 🪙 2,500 | Defense | Blocks 1 robbery attempt; breaks upon shielding funds. |
| `energy_drink` | ⚡ Cyber Energy Drink | 🪙 800 | Consumable | Instantly clears your active work shift cooldown. |
| `lucky_clover` | 🍀 Four-Leaf Clover | 🪙 3,500 | Consumable | Grants +15% casino winning probability for 1 hour. |
| `swiss_key` | 🗝️ Swiss Vault Key | 🪙 15,000 | Permanent | Permanently expands bank capacity by +🪙 25,000. |
| `crypto_miner` | ⛏️ ASIC Mining Rig | 🪙 30,000 | Business | Generates passive crypto yields into your wallet. |

### Programmatic Methods
```typescript
// 1. Browse shop catalog
const items = eco.shop.getItems();

// 2. Buy items
const purchase = await eco.shop.buy(userId, "padlock", 2);
if (purchase.success) {
  console.log(`Bought ${purchase.quantity}x ${purchase.item?.name}!`);
}

// 3. Inspect player inventory
const inventory = await eco.shop.getInventory(userId);

// 4. Use consumable item
const usage = await eco.shop.use(userId, "energy_drink");
if (usage.success) {
  console.log(`Activated ${usage.item?.name}! Cooldowns reset.`);
}

// 5. Sell items back
await eco.shop.sell(userId, "padlock", 1);
```

### Components V2 UI Storefront
```typescript
import { EcoShopUI } from "@m3rcena/eco";

new EcoShopUI(eco, { context: interaction }).start();
```

---

## 🏢 3. Passive Business Enterprises (`BusinessManager`)

Acquire commercial enterprises, level up facilities, hire employees, and harvest passive hourly revenue.

### Enterprise Catalog (`DEFAULT_BUSINESS_CATALOG`)

| ID | Enterprise | Purchase Cost | Hourly Revenue | Base Employees |
| :--- | :--- | :---: | :---: | :---: |
| `kiosk` | ☕ Coffee Kiosk | 🪙 10,000 | 🪙 400 / hr | 2 Baristas |
| `startup` | 💻 SaaS Tech Startup | 🪙 50,000 | 🪙 2,500 / hr | 5 Developers |
| `mining_rig` | ⛏️ Bitcoin Mining Farm | 🪙 150,000 | 🪙 9,000 / hr | 3 Engineers |
| `megacorp` | 🏢 Conglomerate Holding Corp | 🪙 1,000,000 | 🪙 75,000 / hr | 25 Executives |

### Programmatic Methods
```typescript
// 1. Purchase an enterprise
const enterprise = await eco.businesses.buyBusiness(userId, "startup");

// 2. Upgrade facility level (boosts revenue multiplier)
await eco.businesses.upgradeBusiness(userId, "startup");

// 3. Hire employees to increase production capacity
await eco.businesses.hireEmployees(userId, "startup", 5);

// 4. Collect accumulated passive revenue
const harvest = await eco.businesses.collectRevenue(userId);
console.log(`Collected 🪙 ${harvest.totalCollected.toLocaleString()} in passive business revenue!`);
```
