# Supra Framework Change Log

Changes to the Supra Move framework and gas schedule since `v1.8.21`, the
framework tag released as v11.7.2, through `v1.8.23`.

The node binary is built against framework `v1.8.22`. `v1.8.23`
followed v11.7.3 as a framework upgrade with no node release; its change is listed under "Framework
Upgrade to `v1.8.23`". The changes under "Gas Feature Version 26" take effect
when the on-chain gas schedule is at feature version 26. The changes under "Framework" take effect
through a framework upgrade, which Mainnet executed on 2026-11-23. `LATEST_GAS_FEATURE_VERSION`
stays 26 in both tags, and no gas parameter is added or changed.

---

## Gas Feature Version 26

### Changed behavior from feature version 26

These are added to the feature version 26 changes listed in
[v11.7.1's framework change log](../v11.7.1/supra_framework.md#gas-feature-version-26).

- **Layout caching.** The VM caches runtime and fully annotated layouts only by the root type of a
  layout build, and builds the layout of every type nested in the root in full.
- **Annotated layouts.** The fully annotated layout builder counts nodes towards the node bound, as
  the runtime layout builder does.
- **Layout node bound.** A layout has at most 513 nodes (`MAX_TYPE_TO_LAYOUT_NODES_V26` + 1, with
  `MAX_TYPE_TO_LAYOUT_NODES_V26` = 512), in place of 257. Building a larger layout fails with
  `TOO_MANY_TYPE_NODES`.

Below feature version 26 the VM builds and caches layouts as v11.7.2 does.

**Operator action.** Every node that executes blocks must run a binary built against
framework `v1.8.22` or later at feature version 26, which has been in effect on Mainnet
since epoch 8784 (2026-11-23). An earlier binary executes differently from the rest of the network.

---

## Framework

### `object::burn` keeps the object's owner

**Breaking change** for callers that transfer burnt objects or read the owner of a burnt object.

- **`burn`.** `object::burn` adds a `TombStone` and leaves `ObjectCore.owner` unchanged. It no
  longer transfers the object to the burn address and emits no `Transfer` event. Burning an object
  that already has a `TombStone` aborts with `EOBJECT_ALREADY_BURNT` (10).
- **`unburn`.** `object::unburn` removes the `TombStone` when the signer is the object's direct
  owner. An object owned by the burn address, as earlier framework versions left a burnt object,
  is returned to `TombStone.original_owner`, who must be the signer.
- **Transfers.** `object::transfer`, `transfer_call` and `transfer_to_object` abort with the new
  `EOBJECT_BURNT` (11) when the object, or any object between it and the signer, has a
  `TombStone`. `transfer_with_ref` still moves a burnt object, and removes its `TombStone`.
- **Events.** `burn` emits `0x1::object::Burn` (`object`, `owner`). `unburn`, and
  `transfer_with_ref` when it removes a `TombStone`, emit `0x1::object::Unburn` (`object`,
  `owner`), where `owner` is the object's owner after the change.

A primary fungible store burnt after the upgrade stays owned by its account, so the store's
events stay attributed to that account. A store burnt before the upgrade stays owned by the burn
address until `unburn`, or a withdrawal or transfer from it through `primary_fungible_store`,
returns it.

### Coin conversion keeps a frozen `CoinStore` frozen

`coin::maybe_convert_to_fungible_store`, which converts an account's `CoinStore` to its primary
fungible store, sets the store's frozen flag when the `CoinStore` is frozen, and never clears it.

---

## Framework Upgrade to `v1.8.23`

This change takes effect through a framework upgrade to `v1.8.23`, which Mainnet
executed on 2026-11-25. It needs no node binary change and no gas schedule change: a node built
against framework `v1.8.22` executes the upgraded framework.

### `pbo_delegation_pool` can lock a pool's remaining principle stake again

Two new entry functions let a pool's multisig admin lock principle stake again after its unlock
schedule has started. Both abort with `permission_denied(ENOT_AUTHORIZED)` (36) for
any other signer.

- `reset_unlocking_schedule(multisig_admin, pool_address, unlock_numerators, unlock_denominator,
  unlock_start_time, unlock_duration)` replaces the pool's principle unlock schedule and sets its
  unlocked fraction and last unlock period to zero, so the whole principle stake of every delegator
  is locked until `unlock_start_time` and then unlocks under the new schedule. Unlike
  `update_unlocking_schedule`, it may be called after unlocking has started. It aborts with
  `invalid_argument(ESTARTUP_TIME_IN_PAST)` (29) unless `unlock_start_time` is later than the
  current time, and checks the schedule as `update_unlocking_schedule` does. It emits
  `UnlockScheduleUpdated`.
- `cap_principle_stakes(multisig_admin, pool_address, delegators)` lowers the principle stake of
  each listed delegator to the delegator's `active` balance where that balance is below it, and
  emits `UnlockScheduleApplied` with the new principle stake as `amount` for each one it lowers.
  Delegators with no principle stake in the pool are skipped, and no stake is moved, so stake a
  delegator unlocked before the call is not locked again. It aborts with
  `invalid_state(EUNLOCKING_ALREADY_STARTED)` (41) unless the pool's unlocked fraction is zero,
  which holds after `reset_unlocking_schedule` until the new start time has passed and
  `can_principle_unlock` runs for a principle stakeholder.

Between the two calls, `unlock` aborts with `invalid_state(EDELEGATOR_ACTIVE_BALANCE_TOO_LOW)` (8)
for a delegator whose `active` balance is below their principle stake, and so does the
`cached_unlockable_balance` view.

The doc comment of `UnlockScheduleApplied` now states what its `amount` is: the newly locked amount
when `fund_delegators_with_locked_stake` emits it, and the delegator's new principle stake when
`lock_delegators_stakes` or `cap_principle_stakes` emits it.

**Operator action.** None. The functions are called by a pool's multisig admin.
