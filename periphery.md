# Periphery

Addresses are in [addresses.md](addresses.md).

## Debt allocator

[Code](https://github.com/yearn/vault-periphery/blob/master/src/debtAllocators/DebtAllocator.sol).

- Below a strategy's target it adds idle, up to the max ratio (target × 1.2 by default). Above the max it pulls back to the target. In between it does nothing.
- `update_debt(vault, strategy, newDebt)` takes the strategy's new total debt, not the change. It accepts 1 bp of loss, and reports first only if `newDebt` is 0.
- `setStrategyDebtRatio` reverts "!minimum" for a vault that is new here. **Do:** SMS calls `setMinimumChange(vault, amount)` first.

`shouldUpdateDebt(vault, strategy)` returns why nothing moves:

| Reason | Meaning |
|---|---|
| "Paused" | The vault is paused here |
| "Base Fee" | Gas is above `maxAcceptableBaseFee` (2.5 gwei on mainnet) |
| "!added" | The strategy has no ratio here |
| "min wait" | Debt last moved less than `minimumWait` ago: 15 minutes on mainnet, 2 to 3 hours elsewhere |
| "No Idle" | Nothing above `minimum_total_idle` |
| "unrealised loss" | [Report the loss](operations.md#report-a-loss) first |
| "Below Min" | Nothing to move, or less than `minimumChange` |
| Reverts "!active" | The strategy isn't in the vault |

## Report trigger

`strategyReportTrigger(strategy)` and `vaultReportTrigger(vault, strategy)` return why no report is due:

| Reason | Meaning |
|---|---|
| "Shutdown" | The strategy or vault is shut down |
| "Zero Assets" | The strategy is empty |
| "Not Active" | The strategy isn't in the vault, or has no debt |
| "Base Fee" | Gas is above `acceptableBaseFee` |
| "!delay" | The custom trigger's delay hasn't passed since the last report |
| False, with calldata | The profit unlock time hasn't passed since the last report |

- With profit unlock time 0 a report is always due. **Do:** set a [custom trigger](operations.md#set-up-a-new-strategy).
- Anyone can report or tend a strategy whose keeper is the public keeper. **Do:** use the chain's keeper relayer.

## APR oracle

- `getStrategyApr(strategy, debtChange)` returns an APR, not an APY. 1e18 is 100%.
- With no oracle set, a strategy gets the rate its profit is unlocking at, and a vault gets the average of its default queue.
- So strategies outside the queue are missing from the vault's APR. **Do:** from SMS, `setOracle(vault, <shadow queue APR oracle>)`, then list only those in `setExtraStrategies(vault, [...])` on that oracle.

## Accountant

Takes the vault's fees, and makes `process_report` revert on "too much gain" or "too much loss". The limits are per report, as a share of the strategy's debt. A vault can have its own: `customConfig(vault)`.

| Chain | Performance fee | Max gain | Max loss | Fee manager |
|---|---|---|---|---|
| Mainnet, Base | 10% | 200% | 0.01% | SMS |
| Arbitrum | 10% | 200% | 0.01% | Chad |
| Polygon | 10% | 10% | 0.01% | SMS |
| Katana | 10%, plus 0.25% management | 100% | 0 | `0xE5F163792F73d16a4770FF4a4b7926cb04767291` |

- `turnOffHealthCheck(vault, strategy)` from the fee manager skips one report.
- A strategy with no debt but leftover shares always fails the check. **Do:** turn it off, `process_report`, then `update_debt(strategy, 0)`.

## Auctions

- An auction lasts one day and its price keeps falling. Anyone can `kick` it, unless `governanceOnlyKick` is on.
- Settings can't change while one is active. Dust whose price rounds to 0 can't be bought ("zero needed"), so it stays active all day. **Do:** take the full balance, then `settle`.
