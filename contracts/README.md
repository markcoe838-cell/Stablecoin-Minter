# 💰 WattShare - Stablecoin Minter

A decentralized stablecoin protocol built on Stacks that allows users to mint WATT-USD tokens backed by STX collateral.

## 🎯 Overview

WattShare enables users to create over-collateralized positions by locking STX and minting WATT-USD stablecoins. The protocol maintains a peg through redemption mechanisms and dynamic collateral ratios, teaching core concepts of:

- 🏦 Collateralized debt positions (CDPs)
- 📊 Dynamic collateral ratio management
- 🔄 Peg stability via redemption
- ⚖️ Liquidation protection mechanisms

## ✨ Features

- **Open Positions**: Deposit STX collateral and mint WATT-USD tokens
- **Add Collateral**: Strengthen your position's health ratio
- **Mint More**: Borrow additional WATT-USD against existing collateral
- **Repay Debt**: Burn WATT-USD to reduce your debt
- **Withdraw Collateral**: Remove excess collateral while maintaining health
- **Close Position**: Fully repay debt and reclaim all collateral
- **Transfer Tokens**: Send WATT-USD to other users

## 📋 Key Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| **Collateral Ratio** | 150% | Required collateral-to-debt ratio for new positions |
| **Liquidation Ratio** | 120% | Minimum health ratio before liquidation risk |
| **Min Collateral** | 1,000,000 µSTX | Minimum deposit to open a position |

## 🚀 Usage

### Opening a Position

```clarity
(contract-call? .wattshare open-position u10000000 u6000000)
```

This deposits 10 STX and mints 6 WATT-USD (150% collateralization).

### Adding Collateral

```clarity
(contract-call? .wattshare add-collateral u1 u2000000)
```

Adds 2 STX to position #1, improving its health ratio.

### Minting More Tokens

```clarity
(contract-call? .wattshare mint-more u1 u1000000)
```

Mints an additional 1 WATT-USD from position #1 (if sufficient collateral).

### Repaying Debt

```clarity
(contract-call? .wattshare repay u1 u2000000)
```

Burns 2 WATT-USD to reduce debt on position #1.

### Withdrawing Collateral

```clarity
(contract-call? .wattshare withdraw-collateral u1 u1000000)
```

Removes 1 STX from position #1 (maintains minimum ratio).

### Closing a Position

```clarity
(contract-call? .wattshare close-position u1)
```

Closes position #1 after all debt is repaid, returning all collateral.

### Transferring Tokens

```clarity
(contract-call? .wattshare transfer u500000 tx-sender 'SP2...)
```

Sends 0.5 WATT-USD to another address.

## 🔍 Read-Only Functions

### Check Position Details

```clarity
(contract-call? .wattshare get-position u1)
```

Returns owner, collateral amount, debt amount, and creation block.

### Get User Positions

```clarity
(contract-call? .wattshare get-user-positions 'SP2...)
```

Lists all position IDs owned by an address.

### Calculate Collateral Ratio

```clarity
(contract-call? .wattshare calculate-collateral-ratio u1)
```

Returns the current health ratio as a percentage (e.g., 150 = 150%).

### Check Balance

```clarity
(contract-call? .wattshare get-balance 'SP2...)
```

Returns WATT-USD balance for an address.

### Protocol Statistics

```clarity
(contract-call? .wattshare get-total-collateral)
(contract-call? .wattshare get-total-debt)
```

View total STX locked and total WATT-USD minted across all positions.

## ⚠️ Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | err-owner-only | Caller is not the position owner |
| u101 | err-insufficient-collateral | Not enough collateral for operation |
| u102 | err-insufficient-balance | Insufficient WATT-USD balance |
| u103 | err-invalid-amount | Amount is zero or invalid |
| u104 | err-position-not-found | Position does not exist |
| u105 | err-below-min-ratio | Operation would drop below liquidation ratio |
| u106 | err-transfer-failed | STX transfer failed |

## 🧪 Testing

Deploy to testnet and test core flows:

1. Open a position with 150%+ collateral
2. Verify minted tokens appear in balance
3. Test adding collateral and minting more
4. Repay partial debt
5. Withdraw excess collateral
6. Fully repay and close position

## 🏗️ Architecture

The contract uses:
- **Fungible tokens** for WATT-USD implementation
- **Maps** for position storage and user tracking
- **Data variables** for protocol-wide statistics
- **Collateral checks** to prevent undercollateralized positions

## 📊 How It Works

1. **User deposits STX** (minimum 1 STX)
2. **System calculates max mintable** based on 150% ratio
3. **WATT-USD tokens are minted** to user's wallet
4. **Position tracks** collateral and debt
5. **User can manage** position via add/withdraw/repay
6. **To exit**, user must repay all debt to unlock collateral

## 🛡️ Security Features

- Minimum collateral requirements prevent dust positions
- Withdrawal checks maintain liquidation threshold
- Owner-only functions protect position integrity
- Arithmetic overflow protection via uint types

## 📜 License

MIT

## 🤝 Contributing

This is an MVP for learning purposes. Feel free to extend with:
- Oracle price feeds for real-world pegging
- Liquidation mechanisms
- Interest rates
- Multi-collateral support
- Governance features

---

**Built with ❤️ on Stacks**