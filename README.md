# STX Auction Smart Contract

A decentralized auction smart contract built on the Stacks blockchain that enables secure, transparent bidding using STX tokens.

## Overview

This smart contract implements a complete auction system where users can bid on items with STX tokens. The contract owner acts as the escrow, automatically handling bid refunds and ensuring fair auction mechanics.

## Features

- **Time-based auctions** - Auctions run for a specified duration in blocks
- **Reserve price protection** - Set minimum acceptable bid amounts
- **Automatic refunds** - Previous bidders are automatically refunded when outbid
- **Transparent bidding** - All bids and auction status are publicly queryable
- **Owner controls** - Only the owner can initialize and cancel auctions

## Contract Functions

### Public Functions

#### `initialize-auction`
Starts a new auction with specified parameters.

```clarity
(initialize-auction (duration uint) (name (string-ascii 50)) (min-price uint))
```

**Parameters:**
- `duration` - Number of blocks the auction will run
- `name` - Name/description of the item being auctioned (max 50 characters)
- `min-price` - Reserve price in microSTX (minimum acceptable bid)

**Requirements:**
- Only callable by contract owner
- Auction must not already be started
- Duration must be greater than 0
- Name must be 1-50 characters
- Minimum price must be greater than 0

**Example:**
```clarity
(contract-call? .stx-auction initialize-auction u1000 "Rare NFT" u100000000)
;; Creates 1000-block auction for "Rare NFT" with 100 STX reserve price
```

---

#### `submit-bid`
Place a bid on the active auction.

```clarity
(submit-bid (offer uint))
```

**Parameters:**
- `offer` - Bid amount in microSTX

**Requirements:**
- Auction must have started
- Auction must not have ended
- Bid must be at least the reserve price OR current bid + 1 STX (whichever is higher)
- Bidder must have sufficient STX balance

**Mechanics:**
1. New bidder sends STX to the owner (escrow)
2. If there's a previous bidder, they are automatically refunded
3. New bidder becomes the top bidder

**Example:**
```clarity
(contract-call? .stx-auction submit-bid u150000000)
;; Bids 150 STX on the auction
```

---

#### `conclude-auction`
Finalize the auction after it ends.

```clarity
(conclude-auction)
```

**Requirements:**
- Auction end block must have been reached
- At least one bid must have been placed
- Reserve price must have been met

**Mechanics:**
- Owner already holds the winning bid (received during bidding)
- Cleans up the escrowed bid tracking for the winner
- Can be called by anyone after auction ends

**Example:**
```clarity
(contract-call? .stx-auction conclude-auction)
```

---

#### `cancel-auction`
Cancel the auction before any bids are placed.

```clarity
(cancel-auction)
```

**Requirements:**
- Only callable by contract owner
- No bids can have been placed

**Mechanics:**
- Resets all auction variables
- Can only be used if auction hasn't received bids yet

---

### Read-Only Functions

#### `query-top-bid`
Returns the current highest bid amount.

```clarity
(query-top-bid)
```

**Returns:** `(ok uint)` - Current top bid in microSTX

---

#### `query-top-bidder`
Returns the principal of the current highest bidder.

```clarity
(query-top-bidder)
```

**Returns:** `(ok (optional principal))` - Address of top bidder, or `none` if no bids

---

#### `query-auction-end`
Returns the block height when the auction ends.

```clarity
(query-auction-end)
```

**Returns:** `(ok uint)` - End block height

---

#### `query-item-name`
Returns the name of the item being auctioned.

```clarity
(query-item-name)
```

**Returns:** `(ok (string-ascii 50))` - Item name

---

#### `query-reserve-price`
Returns the minimum acceptable bid.

```clarity
(query-reserve-price)
```

**Returns:** `(ok uint)` - Reserve price in microSTX

---

#### `query-auction-status`
Returns the current status of the auction.

```clarity
(query-auction-status)
```

**Returns:** `(ok (string-ascii))` - One of:
- `"Not started"` - Auction hasn't begun
- `"In progress"` - Auction is active
- `"Ended"` - Auction has concluded

---

## Constants

- `BID-STEP` - Minimum bid increment: **1 STX** (1,000,000 microSTX)

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | `ERR-NOT-AUTHORIZED` | Caller is not authorized for this action |
| u101 | `ERR-AUCTION-ALREADY-STARTED` | Auction has already been initialized |
| u102 | `ERR-AUCTION-NOT-STARTED` | Auction hasn't started yet |
| u103 | `ERR-AUCTION-ENDED` | Auction has already ended |
| u104 | `ERR-BID-TOO-LOW` | Bid doesn't meet minimum requirements |
| u105 | `ERR-TRANSFER-FAILED` | STX transfer failed |
| u106 | `ERR-AUCTION-NOT-ENDED` | Auction hasn't ended yet |
| u107 | `ERR-NO-BIDS` | No bids have been placed |
| u108 | `ERR-INVALID-DURATION` | Invalid auction duration |
| u109 | `ERR-RESERVE-NOT-MET` | Winning bid didn't meet reserve price |
| u110 | `ERR-AUCTION-IN-PROGRESS` | Cannot cancel auction with active bids |
| u111 | `ERR-INVALID-NAME-LENGTH` | Item name length is invalid |
| u112 | `ERR-INVALID-RESERVE-PRICE` | Reserve price is invalid |

## How It Works

### Auction Lifecycle

1. **Initialization**
   - Owner calls `initialize-auction` with duration, item name, and reserve price
   - Auction starts at current block time

2. **Bidding Phase**
   - Users call `submit-bid` with their offer
   - Each new bid must exceed previous bid by at least 1 STX
   - When outbid, previous bidders are automatically refunded
   - Owner holds all bids in escrow

3. **Conclusion**
   - After auction end time, anyone can call `conclude-auction`
   - Owner retains the winning bid
   - Winner receives the auctioned item (off-chain delivery)

### Escrow Mechanism

This contract uses an **owner-as-escrow** model (no deprecated `as-contract`):

- New bids are sent directly to the owner
- Owner automatically refunds previous bidders
- No funds are held by the contract principal
- Owner must maintain sufficient STX balance to process refunds

## Security Considerations

- **Owner Trust**: Bidders must trust the owner to deliver the item and maintain sufficient STX for refunds
- **No Reentrancy**: Uses `try!` for safe STX transfers
- **Time-based**: Uses `stacks-block-time` for reliable time tracking
- **Reserve Protection**: Ensures minimum price requirements are met

## Deployment

1. Deploy the contract to Stacks blockchain
2. The deployer becomes the contract owner
3. Call `initialize-auction` to start your first auction

## Example Usage

```clarity
;; 1. Initialize a 1-week auction (assuming ~144 blocks/day)
(contract-call? .stx-auction initialize-auction
  u1008
  "Bitcoin Ordinal #12345"
  u50000000) ;; 50 STX minimum

;; 2. Users place bids
(contract-call? .stx-auction submit-bid u60000000) ;; 60 STX
(contract-call? .stx-auction submit-bid u75000000) ;; 75 STX (outbids previous)

;; 3. Check auction status
(contract-call? .stx-auction query-top-bid) ;; Returns u75000000
(contract-call? .stx-auction query-top-bidder) ;; Returns bidder's principal

;; 4. After auction ends, finalize
(contract-call? .stx-auction conclude-auction)
```

## STX Amount Conversion

STX amounts use microSTX (1 STX = 1,000,000 microSTX):

- 1 STX = `u1000000`
- 10 STX = `u10000000`
- 100 STX = `u100000000`

## Version History

- **v1.0** - Initial release with owner-escrow model, no deprecated `as-contract` usage

## License

MIT License - Feel free to use and modify for your own auctions.
