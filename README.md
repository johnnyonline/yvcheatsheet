# yvCheatsheet

## Addresses

- address provider: `0x775F09d6f3c8D2182DFA8bce8628acf51105653c`

## Update strategies in a vault

### Steps:
1. Chad: `vault.update_debt(0)`/`vault.revoke_strategy()` + `vault.add_strategy()`/`vault.update_max_debt_for_strategy(10b)`
2. SMS: `debt_allocator.update_debt(0)`/`debt_allocator.removeStrategy()`

### Notes:
- DOA adds strategies to the debt_allocator automatically if they are in the vault’s queue. that’s why we need to revoke_strategy first

### Code:

Remove strategies from vault (Chad)
```
    for strategy in old_strategies:
        debt = vault.strategies(strategy).dict()["current_debt"]
        if debt > 0:
            vault.update_debt(strategy, 0)

        vault.revoke_strategy(strategy)
```

Add strategies to vault (Chad)
```
    for strategy in new_strategies:
        vault.add_strategy(strategy)
        vault.update_max_debt_for_strategy(strategy, 10_000_000_000 * 10**18)
```

Remove strategies from debt_allocator (SMS)
```
    for strategy in old_strategies:
        strategy = safe.contract(strategy)
        debt = vault.strategies(strategy.address).dict()["current_debt"]
        if debt > 0:
            interface.IBaseHealthCheck(strategy.address, owner=safe.account).setDoHealthCheck(False)
            strategy.report()
            debt_allocator.update_debt(vault, strategy.address, 0)  # this also calls `vault.process_report(strategy)`

        debt_allocator.removeStrategy(vault, strategy.address)
```

## Update vault queue

### Steps:
1. SMS: `vault.set_default_queue(new_queue)`

### Notes:
- Debt can still be added to a strategy that is not in the default queue, but DOA will no do it

## Check why TKS/DOA are not working

### Steps:
1. Check `debt_allocator.shouldUpdateDebt()`/`commonReportTrigger.strategyReportTrigger()`

## Endorse strategy/vault

### Steps:
1. Call `endorseVault()` on `REGISTRY` from Chad

### Notes:
- Make sure to use the `MULTI_STRATEGY_TYPE` type for a Vault
 
### Code:
```
REGISTRY.endorseVault(
    "0x629656a04183aFFdE9449158757D36A8a13cd168", # strategy address
    0, # v3.0.4
    REGISTRY.SINGLE_STRATEGY_TYPE(), # vault type
    1754604527 # rough deployment timestamp to help FE
)
```

## Move debt

### Steps:
1. `debt_allocator.update_debt(vault, strategy, amount)`

### Notes:
- Prefer moving debt through the debt allocator and not directly through the vault bc (1) DA will report before moving and (2) use `maxLoss==1`
