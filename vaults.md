# Vault edge cases

True for 3.0.2 to 3.1.1, unless a version is given. [Code](https://github.com/yearn/yearn-vaults-v3/blob/v3.0.4/contracts/VaultV3.vy).

### Any deposit deploys all idle
With `auto_allocate` on (3.0.3+), a deposit sends everything above `minimum_total_idle` to `default_queue[0]`, not just the deposited amount. So anyone can deploy the vault's idle with a tiny deposit.
**Do:** put the most liquid strategy first, and set `minimum_total_idle` if some must stay idle.

### Anyone can move debt between strategies
With `use_default_queue` off, the withdrawer picks which strategies to pull from, so a holder can turn any strategy's debt into idle. With `auto_allocate` also on, depositing and then withdrawing from strategy X moves X's debt to `default_queue[0]`, and a flash loan is enough. With `use_default_queue` on it still works if the first strategy is illiquid, because withdrawals skip it.
**Do:** `set_use_default_queue(True)` from SMS, and keep the first strategy liquid.

### More
- `redeem` accepts any loss, `withdraw` accepts none. Same in strategies. **Do:** pass `max_loss`.
- `update_debt` moves less than asked, without reverting, when it hits `max_debt`, `minimum_total_idle` or the strategy's own limits. Before 3.0.3 it can revert instead. **Do:** check the debt it returns.
- `update_debt` can't pull from a strategy with an unreported loss. **Do:** [report the loss](operations.md#report-a-loss) first.
- A new strategy gets no debt: its `max_debt` is 0, and it isn't queued if the queue already has 10. **Do:** set `max_debt` and check the queue.
- `force_revoke_strategy` books the whole debt as a loss. **Do:** pull the debt, then `revoke_strategy`.
- Tokens sent straight to the vault don't count, and before 3.0.3 they are lost. **Do:** `process_report(<the vault's own address>)`.
- With profit unlock time 0, profit hits the price at once, so a deposit right before a report takes a share of it. Setting it to 0 also releases what is still locked. **Do:** keep it above 0.
- Deposits revert if `auto_allocate` is on and the queue is empty. **Do:** fill the queue first.
- Shutdown can't be undone. **Do:** set the deposit limit to 0 if you only want to stop deposits.

### Versions

| Version | New |
|---|---|
| 3.0.3 | `auto_allocate` |
| 3.1.0 | `setPaused`, which blocks withdrawals too. Deposit and withdraw hooks replace the limit modules, the contracts that cap deposits and withdrawals |
| 3.1.1 | Transfer hook |
