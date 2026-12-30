# How-tos

Names, addresses and roles are in [addresses.md](addresses.md).

## Send a multisig transaction

1. Write a function with the `@sign` decorator on a new branch: in `strategist-ms` for SMS, in `chief-multisig-officer` for Chad.
2. Open a PR and comment `/robowoofy fn=<name>`. The bot dry-runs it. Outside mainnet add `network=`: `base`, `arb`, `katana`, `matic` or `opti`.
3. After a review, comment it again with `send=true`. The bot queues it in the multisig, and deletes the branch unless you add `delete-branch-after-send=false`.

## Look up a vault

- One vault, with its settings, queue, debt and roles: `https://kong.yearn.fi/api/rest/snapshot/<chainId>/<vault>`
- All Yearn vaults: `https://kong.yearn.fi/api/rest/list/vaults?origin=yearn`
- Only on-chain: `vault.auto_allocate()`

## Set up a new strategy

Build it on [TokenizedStrategy 3.0.4](strategies.md#more). All from the deployer:

1. If a factory deployed it, `strategy.acceptManagement()`.
2. Set everything below, and end the script with a `require` on each. Example: yBOLD's [factory](https://github.com/yearn/yBOLD/blob/master/src/StrategyFactory.sol) and [script](https://github.com/yearn/yBOLD/blob/master/script/DeployStrategies.s.sol).
3. `strategy.setPendingManagement(<SMS>)`. Any other management must be [at least a 2/3 multisig of current strategists](https://github.com/yearn/yearn-security/blob/master/disclosures/2025-05-08.md).

| Set | To | If you skip it |
|---|---|---|
| `setKeeper` | The chain's keeper relayer | TKS can't report or tend it |
| `setEmergencyAdmin` | SAM, or SMS on chains without it | Only SMS can shut it down |
| `setPerformanceFee` | 0 | It takes 10% on top of the vault's fee |
| `setPerformanceFeeRecipient` | The accountant | Fees go to the deployer |
| `setProfitMaxUnlockTime` | 0, or [more if anyone can deposit](strategies.md#more) | Profit reaches the vault over 10 days |
| `setAllowed(vault, True)` | Each vault that uses it, or `setOpen(True)` for everyone | On a newer `BaseHealthCheck`, nobody can deposit |
| `report_trigger.setCustomStrategyTrigger(strategy, trigger)` | The fixed report trigger. On chains without one, keep an unlock time instead | With unlock time 0, a report is always due |
| `apr_oracle.setOracle(strategy, oracle)` | The oracle for its type, built on [AprOracleBase](https://github.com/yearn/tokenized-strategy-periphery/blob/master/src/AprOracle/AprOracleBase.sol). If it just deposits into a vault, the remapping APR oracle | Its APR is 0, so DOA gives it no debt |
| Its own settings | Slippage, leverage, auction prices, minimum amounts | It keeps the defaults in its code |

## Add a strategy to a vault

1. [Set it up](#set-up-a-new-strategy).
2. SMS: run `setup_strategy` (in `strategist-ms`). It accepts management and resets the settings to the values above, so pass any that should differ.
   - Outside mainnet, pass `custom_strategy_trigger`: Katana's, or `ZERO_ADDRESS` with a `profit_max_unlock_time`. On chains without SAM, pass `emergency_admin` too.
   - It leaves `setAllowed` and the strategy's own settings alone, and sets an APR oracle only if you pass `apr_oracle_address`.
3. Chad: [endorse it](#endorse-a-vault-or-strategy).
4. Chad: schedule `vault.add_strategy(strategy)` and `vault.update_max_debt_for_strategy(strategy, maxDebt)` with `create_timelock_batch` (in `chief-multisig-officer`). Keep what it prints. `maxDebt` is in the asset's decimals: 10 billion for no real limit.
5. Chad, 7 days later: `executeBatch` on the timelock with the printed values. SMS can cancel until then.
6. DOA gives it a target ratio once that earns the vault clearly more, then TKS moves the debt. SMS does it by hand where DOA doesn't: on Katana it sets the ratio with `debt_allocator.setStrategyDebtRatio(vault, strategy, bps)`, on yvUSD and Flex vaults it [moves the debt](#move-debt) itself.

## Remove a strategy from a vault

SMS, in one batch. Start at step 3 if it has no debt.

1. `strategy.report()`. If it has a loss, [turn off the health checks](#report-a-loss) first.
2. `debt_allocator.update_debt(vault, strategy, 0)`. This also calls `vault.process_report(strategy)`.
3. `vault.revoke_strategy(strategy)`. It reverts while the strategy has debt.
4. `debt_allocator.removeStrategy(vault, strategy)`. Always last: DOA adds back any strategy still in the queue. Leave it out if the strategy has no ratio there, or the batch reverts "!added".

## Move debt

SMS: `debt_allocator.update_debt(vault, strategy, <its new total debt>)`. Keep `vault.update_debt` for emergencies: by default it accepts any loss.

## Change a vault's queue

SMS: `vault.set_default_queue([...])`, 10 at most. A strategy left out can still have debt, but:

- DOA gives it none, and TKS only reports it if the bot's config lists it.
- Withdrawals can't reach it when `use_default_queue` is on.
- It is [missing from the vault's APR](periphery.md#apr-oracle).

## Find out why TKS doesn't report or move debt

1. Check that the vault is endorsed, and that the strategy is in its default queue with the chain's keeper relayer as keeper.
2. Call `debt_allocator.shouldUpdateDebt(vault, strategy)`, `report_trigger.strategyReportTrigger(strategy)` or `report_trigger.vaultReportTrigger(vault, strategy)`. They [return the reason](periphery.md).
3. If they return true, TKS may be holding back:
   - It never moves yvUSD's debt, and its config skips a few more vaults and strategies.
   - On mainnet it calls `process_report` only from 03:00 to 07:00 UTC.
   - It skips strategies with less than about $100, or with no profit or loss to report.
   - It sends a tend that is due before a report. With profit unlock time 0 it reports once a day at most.
   - It retries a failed report only after a day. A [loss](#report-a-loss) can make it fail.

## Endorse a vault or strategy

Chad: `registry.endorseVault(address, releaseDelta, type, timestamp)`. Not on Optimism: Chad doesn't control the registry there.

- `releaseDelta`: how many releases behind the chain's newest. For 3.0.4 it is 2 on mainnet, Base and Arbitrum, and 1 on Polygon and Katana. A wrong one reverts "Wrong API Version".
- `type`: 1 for a vault, 2 for a strategy.
- `timestamp`: roughly when it was deployed, for the frontend.

## Hand a vault over to Yearn

1. The vault's role manager: `vault.set_role(account, 0)` for every role you gave out, because the handover keeps them. Then `vault.transfer_role_manager(<the chain's role manager>)`.
2. Chad: [endorse the vault](#endorse-a-vault-or-strategy). Skip this for the newest release: step 3 does it.
3. Chad: `role_manager.addNewVault(vault, category)`. This sets the standard roles, and the accountant if there is none.

`category` is any number still free for that asset and version: 1 is the main vault, Flex vaults use 420 and up.

## Report a loss

SMS, in one batch:

1. `strategy.setDoHealthCheck(False)`
2. `strategy.report()`
3. `accountant.turnOffHealthCheck(vault, strategy)`. On Arbitrum and Katana the [fee manager](periphery.md#accountant) has to send this before SMS's batch.
4. `vault.process_report(strategy)`

## Emergencies

| To | Call | Who |
|---|---|---|
| Pull a strategy's money out of its protocol | `strategy.shutdownStrategy()`, then `strategy.emergencyWithdraw(amount)` | SAM, SMS |
| Pull a vault's money out of a strategy | `vault.update_debt(strategy, 0)` | SAM, SMS |
| Stop new debt to a strategy | `vault.update_max_debt_for_strategy(strategy, 0)` | SAM |
| Stop deposits | `vault.set_deposit_limit(0)`, or `(0, True)` if it uses a limit module or hook | SMS |
| Stop deposits and withdrawals (3.1.0+) | `setPaused(True)` on the vault or the strategy | SAM, SMS |

## Report a bug or an incident

- Bug: core contracts on [Immunefi](https://immunefi.com/bug-bounty/yearnfinance/information/), strategies on [Sherlock](https://audits.sherlock.xyz/bug-bounties/30), Flex contracts on [Mantis](https://mantis.inverse.finance/bounties/flex/flex), the rest as in [SECURITY.md](https://github.com/yearn/yearn-security/blob/master/SECURITY.md).
- Incident: write it up as `YYYY-MM-DD.md` in [yearn-security/disclosures](https://github.com/yearn/yearn-security/tree/master/disclosures), and share that link.
