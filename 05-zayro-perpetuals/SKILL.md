# Zayro — Perpetuals at One Price

Learned 2026-11-29, verified read-only from zayro.trade (homepage, /trade, /docs, /zayro, /stats, /terms updated 27 Nov 2026). No login, no connect wallet, no deposit done. Passed the careful-learning rule (24 Nov 2026): checked official docs first, no repo/clone/install involved.

## What it is
- Perpetual futures crypto WITHOUT an order book. Trader vs one counterparty: "the house". Positions are synthetic, settled in USDC — trader never holds BTC/ETH/SOL/XRP. NOT spot, NOT a prediction market.
- Built on GIWA, Upbit's Ethereum L2 (OP Stack). Currently ONLY on GIWA Sepolia testnet, with test funds. Chain ID 91342, RPC https://sepolia-rpc.giwa.io, explorer sepolia-explorer.giwa.io, gas token test ETH.
- Only 4 markets (verified in terminal, Docs, /stats): BTC-PERP, ETH-PERP, SOL-PERP, XRP-PERP. Prices at check 29 Nov 00:09 WIB: BTC 59,559.5 (-0.66% 24h), ETH 1,653.75 (-1.00%), SOL 70.639 (-1.83%), XRP 0.94031 (-0.96%). BTC ~64.7xx on homepage preview is a sample, not live. No DOGE/HYPE.

## "Perpetuals at one price"
- Every position opens and closes at ONE price: the mid price — midpoint between best bid and best ask on Hyperliquid's public order book. A relayer copies best bid/ask to the price-book contract about every second.
- No spread to cross, no funding, no entry fee. Any size fills at the same mid, up to open-interest limits.
- Fill price is NOT the price shown when pressing the button: order fills at the first price stamped at least 2 seconds after sending, so nobody can pick the moment. Open usually ~4 sec; a close caught in a price jump ~8 sec.

## Opening a position
- Ticket "NEW POSITION" on /trade: choose Long or Short, enter Margin (USDC), leverage via slider or presets 2x, 10x, 50x, 100x, 250x, 500x, 1000x. Default 100x. Position size = margin x leverage.
- Min margin $10; max position $5,000,000 per market; per-account cap $10,000,000 per market (long+short combined). Per-side open-interest caps also apply.
- Isolated positions: each has its own margin, liquidation of one does not touch others or free balance.
- Positions cannot be edited: no adding margin, no partial close — close all or get liquidated. One position can have only one pending close order. Optional limit price: open rejected if limit is >0.5% worse than current price; order cancelled if fill is worse than limit. Terminal sends orders without limit.
- To close: press close on the position; margin + result return to balance. If an order cannot fill (open paused, market limit reached, no price within 60 sec), it is cancelled and margin returns in full. An open caught in a price jump is refunded in full; a close caught in a jump fills at the first calm price after.

## Liquidation (bust)
- Liquidation when price moves against you by the full margin, minus a 4.8 bps buffer. Distance to liquidation = 1/leverage - 0.048%.
- 10x: 9.95% | 50x: 1.95% | 100x: 0.952% | 500x: 0.152% | 1000x: 0.052%
- At 1000x, ~0.05% move liquidates and takes the whole margin. Needs two consecutive prices past the liquidation price; liquidation settles at the liquidation price and anyone can send it. Closing at/past liquidation price also counts as liquidation.

## Fees — "pay only when you win"
- Entry $0; user spread 0; funding none; open/close gas paid by relayer.
- When winning: raw profit is cut by a price-impact haircut, then a 2% fee on the rest. Haircut is biggest on small moves, keeps at most 90% of raw profit; moves under 0.2 bps get no haircut. Wins capped at 10x margin (after haircut, before fee).
- Docs example, $100 margin at 1000x on BTC: 0.01% move -> raw $10, received $1.92; 0.05% -> $50 becomes $26.74; 0.1% -> $100 becomes $72.43; 0.3% -> $300 becomes $247.13; 1.0% -> $1,000 becomes $863.84; 3.0% -> $3,000 becomes $980 (cap).
- When losing: trader only loses the loss, no extra fee from their side; Docs say 2% of the loss is passed from the house as protocol fee.
- Deposit/withdraw and staking/unstaking/claim are wallet transactions and cost network gas (test ETH), not paid by relayer.

## How to start (NOT done yet — steps from Docs only)
1. Connect a browser wallet (MetaMask, Rabby, OKX, etc.) via "Connect wallet". Site asks wallet to add and switch to GIWA Sepolia.
2. Claim a little test ETH from a faucet: official GIWA faucet, Alchemy, or Nodit. (Note: GIWA faucet claim failed for pengguna on 28 Nov 2026 with a server error — see MEMORY.md GIWA entry; alternatives researched but claim not yet tried: Zalalena, Nodit, Alchemy, Mapaé.)
3. Get test USDC via wallet menu -> Swap: 1 ETH buys 10,000 USDC, max 10,000 USDC per wallet per day. This USDC goes straight into exchange balance, so no separate deposit needed; manual deposit min 10 USDC, first deposit asks for USDC approve then deposit (two transactions). Min withdraw 10 USDC.
4. Enable one-click trading: sign once to register a session key stored in the browser. Docs/Terms say 29 days, homepage steps say 30 days — inconsistency noted. Session key can only open/close positions, never withdraw. After that, trading needs no pop-up and no gas.
5. Pick market, side, margin, leverage, open; close anytime. Withdrawing free balance is a direct wallet transaction and does not depend on the relayer.

## The House
- The house is the exchange-owned pool and the counterparty to every trade. Nothing funds it at start: starts at $0, grows from trader losses, pays trader wins. At check: bankroll $4,612,116 ($4.61m on Stats), payout queue $0, margin in positions $3,145,603.
- Trader margin is not queued: returns to balance on close. If the house cannot pay a win at once, unpaid profit enters a FIFO payout queue and is paid later from other traders' losses. Nobody can deposit to the house; exposure to the house is only via the token.

## Token $ZAYRO
- Correct token page is https://zayro.trade/zayro — https://zayro.trade/token just shows the homepage.
- ONLY way to get ZAYRO is to LOSE a trade: every losing close and every liquidation mints ZAYRO for the losing trader. Wins mint nothing.
- Starting rate: 100 ZAYRO per $1 lost (flat). Later switches one-way to a curve minting less as supply grows; formula shown: mint = supply x (e^(c x loss) - 1).
- Allocation: none — no pre-mint, no team/investor share, no vesting.
- Transfers: disabled for now; ZAYRO can only be staked and unstaked.
- Supply at check: 2.50 billion ZAYRO; 517.40m minted in last 24h; 1.88b (75%) staked. /stats showed 2.50b and 427.77m minted that day — daily number moves over time.
- Losses refilling an underwater house count up to 5x, ramping over 3 days.
- Calculator example: $100 margin lost to liquidation mints 10,000 ZAYRO.
- Staking: stake ZAYRO to receive USDC from exchange revenue. Stakers get half of every protocol fee (2% on wins, losses, liquidations). If the house holds more than the $5m reward cap and the payout queue is empty, the excess also goes to stakers. Rewards credited directly, claimable immediately; no lock, unstake anytime. When nobody stakes, fees wait and go to whoever stakes at the next distribution.

## Points and referral
- 0.1 points per $1 realised PnL on every closed trade, win or lose; +100 points for first trade (once); referrer gets 20% of the referred trader's points plus 30% of protocol fee their trades generate; referred trader gets +10% own trading points; daily cap 5,000 trading points per account per UTC day. Points stated to have no monetary value, rules can change, no airdrop announced. Referral farming limited: max five wallets per person.

## Contracts and claimed security (GIWA Sepolia)
- Exchange [wallet], Orders [wallet], Price book [wallet], Session keys [wallet], Staking [wallet], ZAYRO token [wallet], Tokenomics [wallet], Timelock [wallet], Test USDC [wallet], Builder registry [wallet].
- All core contracts are upgradeable proxies owned by a timelock; upgrades/setting changes are announced on-chain and can only run after 24h. Fee cannot be set above 10% in code. Guardian can only reduce risk (pause new positions, lower limits, revoke relayer key, or close a market at current price); cannot move funds, raise limits, or unpause.
- Contract addresses in Docs were NOT verified on-chain in this study.

## Risks — read before playing
- Contracts stated unaudited and may contain bugs; testnet can be reset anytime and balances/positions/points/ZAYRO can be wiped without notice. All test assets are worthless; NEVER send real assets to any contract — unrecoverable.
- One centralised relayer writes prices from Hyperliquid; within contract bounds (max price age 10 sec, spread, jumps), the relayer sets the quote. If the relayer stops, new positions cannot open. Inconsistency: Docs say positions can still be closed directly via the orders contract, Terms say neither open nor close until the relayer returns.
- 1000x leverage is extreme; 23% of trades liquidated: /stats 19,206 liquidations out of 81,888 settled trades.
- Wins can be delayed / not paid in full if the house is short of funds, and are capped at 10x margin.
- Haircut not fully transparent from the user side: pre-trade estimate is indicative, contract calculation at settlement is final.
- Stats numbers are very large for a testnet and not independently verified: volume $24.52b ($4.30b that day), 81,888 trades, 7,052 open positions, 14,853 traders, 7,496 active that day, paid to winners after fee $15,585,282.05, biggest win $98,000, average trade size $299.4k, protocol fee $818,591.59. Recent-trades list also showed several identical repeated results, e.g. several BTC 500x closes of -$0.76 from the same trader — noted as an unusual pattern, not proof of fraud.
- No team/company identity found on checked pages; only contact listed is X @zayrotrade.
- Banner at check: "Due to high load, orders take longer than usual to open and close."
- Not checked in depth: Portfolio, Staking, Points, Roulette (nav labelled NEW), Help Center, Privacy Policy — need wallet/account or outside read-only focus.

## Sources checked
- https://zayro.trade/trade, https://zayro.trade/, https://zayro.trade/docs, https://zayro.trade/zayro, https://zayro.trade/stats, https://zayro.trade/terms
