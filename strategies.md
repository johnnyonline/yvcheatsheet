# Strategy edge cases

True for 3.0.2 to 3.1.1, unless a version is given. [Code](https://github.com/yearn/tokenized-strategy/blob/v3.0.4/src/TokenizedStrategy.sol).

### Any deposit deploys the whole loose balance
`_deployFunds` gets everything loose in the strategy, not just the deposit, and no setting turns this off. A swap in there can be sandwiched.
**Do:** leave it empty and deploy in `tend`, which only keepers can call, or limit who can deposit.

### Money that can't be freed is the withdrawer's loss
If `_freeFunds` returns less than asked, `redeem` still burns all the shares and pays only what came back. `withdraw` reverts instead.
**Do:** cap `availableWithdrawLimit` at what can be freed right now.

### More
- Profit reaches the vault only after `strategy.report()` and then `vault.process_report(strategy)`. **Do:** run both, in that order.
- By default `report()` reverts "healthCheck" on any loss, or on profit above 100%. `setDoHealthCheck(False)` turns this off for one report only. **Do:** send both in one batch.
- A new strategy isn't ready for a vault: it charges a fee, unlocks profit slowly and may be closed to deposits. **Do:** [set it up](operations.md#set-up-a-new-strategy).
- With profit unlock time 0 the price jumps at `report()`, so a deposit right before it takes part of the profit. **Do:** keep it above 0 if anyone can deposit.
- On 3.1.x a strategy that overrides `_strategyTotalAssets()` can change its price between reports. **Do:** use 3.0.4.

### By type

| Type | What to know |
|---|---|
| Lender-borrower | Withdrawals are capped by the lending vault's liquidity. If borrowing costs more than it earns, the next tend closes the position. It sells collateral for debt it can't cover, unless `leaveDebtBehind` is on |
| Looper | Deposits sit idle until a tend, and the trigger only fires to lower leverage. `slippage` caps the loss of one swap and of a whole day: past it, swaps revert "!slippage". `manualFullUnwind` also closes deposits until leverage is set again |
| Pendle PT | Withdrawals are closed until expiry, unless `allowWithdrawals(True)`. After expiry, deposits are closed until governance calls `rollover`. It deploys in `tend` |
| Cross-chain | Only the local balance can be withdrawn. Money coming back from the other chain and its report arrive separately: don't report or tend until both are here, or the strategy's value is wrong |
