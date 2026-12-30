# Addresses

Checked on-chain on 2026-12-30.

## Who is who

| Name | What it is | In the role manager |
|---|---|---|
| Chad | Main multisig | Daddy |
| SMS | Strategist multisig | Brain |
| SAM | Security multisig | Security |
| Timelock | Runs what Chad schedules, after 7 days. SMS can cancel it (not on Optimism) | Strategy Manager |
| TKS | Keeper bot, on every chain but Polygon. It reports, tends and moves debt through the keeper relayer, the contract that vaults and strategies have as keeper | Keeper |
| DOA | Optimizer. Every hour it sets the debt allocator's target ratios for strategies in a vault's default queue, if that earns clearly more. It skips yvUSD, Flex and Katana vaults | |

## Shared contracts

| Contract | What it does | Chains | Address |
|---|---|---|---|
| Address provider | Looks up shared contracts, such as `getAprOracle()` | All | `0x775F09d6f3c8D2182DFA8bce8628acf51105653c` |
| Registry | Lists the vaults and strategies Yearn endorses. TKS and DOA go by it | All | `0xd40ecF29e001c76Dcc4cC0D9cd50520CE845B038` |
| Release registry | Lists the [releases](#releases) | All | `0x0377b4daDDA86C89A0091772B79ba67d0E5F7198` |
| Timelock | See above | All | `0x88Ba032be87d5EF1fbE87336B7090767F367BF73` |
| APR oracle | Returns the APR of a vault or strategy | All | `0x1981AD9F44F2EA9aDd2dC4AD7D075c102C70aF92` |
| Report trigger | Says if a report is due | All | `0xf8dF17a35c88AbB25e83C92f9D293B4368b9D52D` |
| Auction factory | Deploys auctions | All | `0xbC587a495420aBB71Bbd40A0e291B64e80117526` |
| Router | Deposits, redeems and migrates between vaults in one call | All | `0x1112dbCF805682e828606f74AB717abf4b4FD8DE` |
| Public keeper | Lets anyone report or tend | All | `0x52605BbF54845f520a3E94792d019f62407db2f8` |
| TKS multicall | Batches TKS's calls | All but Polygon | `0x4E440bbC8D0a63fb53791fCb0375DF8E58f41567` |
| Settable APR oracle | Holds rates that TKS posts, such as yvUSD's | Mainnet | `0x7c429a498Af1F3671824672A414e844da5592132` |
| Shadow queue APR oracle | Counts strategies outside the queue in [a vault's APR](periphery.md#apr-oracle) | Mainnet | `0x2F10Af0Abc52025160167bffbec7167e5363DB90` |
| Remapping APR oracle | Gives a strategy the APR of its `vault()`, or of the one set with `setRemapping(strategy, vault)` | Mainnet | `0xf98b83F3eFEbd031D673953C7125451686fAeF34` |
| Fixed report trigger | Reports a strategy every 3 days | Mainnet | `0xb9F57B62Cbe9463da16E5b75e3B809321a0eA871` |
| Fixed report trigger | The same | Katana | `0xD5aD09C54db2Fc8D0932dfbD264b7bC93eCF0e7B` |
| Per-strategy report trigger | The same, but SMS can set each strategy's delay: `setMinReportDelay(strategy, seconds)` | Mainnet | `0x7D0Edcad30ceA4270d7AC62a4573E4B6FD969f5E` |

## Per chain

| Chain | Chad | SMS | SAM |
|---|---|---|---|
| Mainnet | `0xFEB4acf3df3cDEA7399794D0869ef76A6EfAff52` | `0x16388463d60FFE0661Cf7F1f31a7D658aC790ff7` | `0xe5e2Baf96198c56380dDD5E992D7d1ADa0e989c0` |
| Base | `0xbfAABa9F56A39B814281D68d2Ad949e88D06b02E` | `0x01fE3347316b2223961B20689C65eaeA71348e93` | `0xFEaE2F855250c36A77b8C68dB07C4dD9711fE36F` |
| Arbitrum | `0xb6bc033D34733329971B938fEf32faD7e98E56aD` | `0x6346282DB8323A54E840c6C772B4399C9c655C0d` | `0xfd99a19Fcf577Be92fDAB4ef162c1644BB056885` |
| Katana | `0xe6ad5A88f5da0F276C903d9Ac2647A937c917162` | `0xBe7c7efc1ef3245d37E3157F76A512108D6D7aE6` | `0x518C21DC88D9780c0A1Be566433c571461A70149` |
| Polygon | `0xC4ad0000E223E398DC329235e6C497Db5470B626` | `0x16388000546eDed4D476bd2A4A374B5a16125Bc1` | none |
| Optimism | `0xF5d9D6133b698cE29567a90Ab35CfB874204B3A7` | `0xea3a15df68fCdBE44Fdb0DB675B2b3A14a148b26` | none |

The role manager gives out the [roles](#roles) on Yearn's vaults. It returns its chain's current contracts: `getKeeper()`, `getAccountant()`, `getDebtAllocator()`.

| Chain | Role manager | Keeper relayer | Accountant |
|---|---|---|---|
| Mainnet | `0xb3bd6B2E61753C311EFbCF0111f75D29706D9a41` | `0x604e586F17cE106B64185A7a0d2c1Da5bAce711E` | `0x5A74Cb32D36f2f517DB6f7b0A0591e09b22cDE69` |
| Base | `0xea3481244024E2321cc13AcAa80df1050f1fD456` | `0x46679Ba8ce6473a9E0867c52b5A50ff97579740E` | `0x1f399808fE52d0E960CAB84b6b54d5707ab27c8a` |
| Arbitrum | `0x3BF72024420bdc4D7cA6a8b6211829476D6685b1` | `0xE0D19f6b240659da8E87ABbB73446E7B4346Baee` | `0x9aB47bE62631036CDa3a64B8322704988427F366` |
| Katana | `0x2297d2486070655c3a162b02c64248A2f9dBC9a4` | `0xC29cbdcf5843f8550530cc5d627e1dd3007EF231` | `0x1f399808fE52d0E960CAB84b6b54d5707ab27c8a` |
| Polygon | `0x2C4b68B2e3f03B3BD8804EB02fA22CD387E78B83` | `0x3A95F75f0Ea2FD60b31E7c6180C7B5fC9865492F` | `0x54483f1592ab0aDea2757Ae0d62e6393361d4CEe` |
| Optimism | none | `0x21BB199ab3be9E65B1E60b51ea9b0FE9a96a480a` | none |

| Chain | Debt allocator | DOA |
|---|---|---|
| Mainnet | `0x1e9eB053228B1156831759401dE0E115356b8671` | `0x6b1FC0c4370ee907220c3Af561940d3E21081f9B` |
| Base | `0x687C4C48867af1f36EacD977f311B47b1A25a45B` | `0x3F19Ca85B31Fd684a9239196ef2f5b980Cb6B222` |
| Arbitrum | `0x0c694a46B3c47b9451372a1B5b41F976A3162711` | `0xe8e6745732abde40Cb1d2fd475C861db10334025` |
| Katana | `0x1e9eB053228B1156831759401dE0E115356b8671` | none |
| Polygon | `0x10BC1f4f0dDD8027264E9F10FabE7A751614C207` | none |

## Roles

The same on every vault the role manager runs, except on Polygon: SMS also has MAX_DEBT there (14834). `vault.roles(address)` returns the sum: Chad 16374, SMS 14706, SAM 8384, timelock 143, debt allocator 96, keeper relayer 32, everything 16383.

| Role | Value | To call | Who |
|---|---|---|---|
| ADD_STRATEGY | 1 | `add_strategy` | Timelock |
| REVOKE_STRATEGY | 2 | `revoke_strategy` | Chad, SMS, timelock |
| FORCE_REVOKE | 4 | `force_revoke_strategy` | Chad, timelock |
| ACCOUNTANT | 8 | `set_accountant` | Timelock |
| QUEUE | 16 | `set_default_queue`, `set_use_default_queue` | Chad, SMS |
| REPORTING | 32 | `process_report` | Chad, SMS, debt allocator, keeper relayer |
| DEBT | 64 | `update_debt`, `set_auto_allocate` | Chad, SMS, SAM, debt allocator |
| MAX_DEBT | 128 | `update_max_debt_for_strategy` | Chad, SAM, timelock |
| DEPOSIT_LIMIT | 256 | `set_deposit_limit`, deposit limit module or hook | Chad, SMS |
| WITHDRAW_LIMIT | 512 | withdraw limit module or hook, transfer hook | Chad |
| MINIMUM_IDLE | 1024 | `set_minimum_total_idle` | Chad |
| PROFIT_UNLOCK | 2048 | `setProfitMaxUnlockTime` | Chad, SMS |
| DEBT_PURCHASER | 4096 | `buy_debt` | Chad, SMS |
| EMERGENCY | 8192 | `shutdown_vault`, `setPaused` | Chad, SMS, SAM |

## Releases

All six are registered on mainnet, Base and Arbitrum, up to 3.1.0 on Optimism and Polygon, and only 3.0.4 and 3.1.1 on Katana.

| Version | Vault factory | TokenizedStrategy |
|---|---|---|
| 3.0.1 | `0xE9E8C89c8Fc7E8b8F23425688eb68987231178e5` | `0xDFC8cD9F2f2d306b7C0d109F005DF661E14f4ff2` |
| 3.0.2 | `0x444045c5C13C246e117eD36437303cac8E250aB0` | `0xBB51273D6c746910C7C06fe718f30c936170feD0` |
| 3.0.3 | `0x5577EdcB8A856582297CdBbB07055E6a6E38eb5f` | `0x254A93feff3BEeF9cA004E913bB5443754e8aB19` |
| 3.0.4 | `0x770D0d1Fb036483Ed4AbB6d53c1C88fb277D812F` | `0xD377919FA87120584B21279a491F82D5265A139c` |
| 3.1.0 | `0x310aC28ACF5E514abDbFF9Ab25e21f1bfe22bcAC` | `0x310f5Db015E9d6E542fd41bd4542640790791e76` |
| 3.1.1 | `0x311de24e48C360B9A7765E7aB7eCDBABCd27B134` | `0x3110D1Eec90f0651C18e75AD37711A8777342504` |
