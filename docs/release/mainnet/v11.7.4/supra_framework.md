# Supra Framework Change Log

Changes to the Supra Move framework and gas schedule since `v1.8.23`, the last
framework tag described in [v11.7.3](../v11.7.3/supra_framework.md), through
`v1.8.27`.

The node binary is built against framework `v1.8.25`. The changes under "Feature Flags"
take effect when governance enables each flag. `v1.8.27` followed v11.7.4 as a
framework upgrade with no node release; its changes are listed under "Framework Upgrade to
`v1.8.27`". The gas feature version stays 26, and no gas parameter is added or
changed.

---

## VM

- **Element reference bounds checks.** Reading, writing or comparing through a reference to a
  vector or struct element checks the index against the container's current length and returns
  `UNKNOWN_INVARIANT_VIOLATION_ERROR` when it is out of range. For an in-range index the result is
  unchanged. This applies without a feature flag.

---

## Feature Flags

### `SUPRA_DISTINCT_SESSION_IDS` (106)

With the flag enabled, every session of an automated task run and of a user transaction has a
session id that no session of another transaction has.

### `SUPRA_VEC_IMM_BORROW_CHECK` (107)

With the flag enabled, the bytecode verifier rejects an immutable vector element borrow
(`VecImmBorrow`) while the vector reference is mutably borrowed, with
`VEC_BORROW_ELEMENT_EXISTS_MUTABLE_BORROW_ERROR`. The check applies at publish and when a module is
loaded, so a deployed module that fails it can no longer be loaded once the flag is enabled.

**Operator action.** Every node that executes blocks must run a binary built against
framework `v1.8.25` or later where either flag is enabled. Both have been active on
Mainnet since epoch 9224 (2026-12-30).

---

## Framework

### New module: `transaction_denylist` (`v1.8.24`)

`transaction_denylist` holds a list of accounts maintained by governance, through `deny` and
`allow`. The view function `denied_accounts` returns it. A transaction that a listed account signs
or pays for, and an automated transaction of a task it owns, is discarded with `INVALID_AUTH_KEY`. A
transaction of a listed multisig account is discarded with `ACCOUNT_NOT_MULTISIG`.
`account::create_authorized_signer` aborts with `EOFFERER_DENIED` (21) when the offerer is listed.

---

## Framework Upgrade to `v1.8.27`

These changes take effect through a framework upgrade, which Mainnet executed on 2026-12-28. It
needs no node binary change and no gas schedule change. It includes the changes of
`v1.8.26`, which was not published on its own.

### Resource accounts are created only at unused addresses

**Breaking change.** `account::create_resource_account` creates an account only at an address that
holds no `Account`, and otherwise aborts with `ERESOURCE_ACCCOUNT_EXISTS` (`0x8000f`).
`EACCOUNT_ALREADY_USED` (16) is removed.

**For contract authors.** An address whose account was created beforehand, by `create_account` or by
a transfer to it, counts as used.

### Lockup extensions wait for a reconfiguration to finish

`stake::increase_lockup_with_cap`, and the functions that call it, abort with
`ERECONFIGURATION_IN_PROGRESS` (`0x30014`) while a reconfiguration is in progress, as joining,
leaving, stake movements and key rotations do. The caller can retry once the new epoch has begun.

### Native automation requires distinct session ids

- `features::change_feature_flags_for_next_epoch` aborts with
  `EAUTOMATION_REQUIRES_DISTINCT_SESSION_IDS` (`0x10005`) when the feature set it would buffer has
  `SUPRA_NATIVE_AUTOMATION` (88) enabled and `SUPRA_DISTINCT_SESSION_IDS` (106) disabled.
- `automation_registry` refuses user and system task registrations with
  `EDISTINCT_SESSION_IDS_DISABLED` (55) while flag 106 is disabled.
- `features::get_supra_distinct_session_ids_feature` and
  `features::supra_distinct_session_ids_enabled` are added.

### The basic `vector` functions have Move bodies

`vector::empty`, `length`, `borrow`, `borrow_mut`, `push_back`, `pop_back`, `destroy_empty` and
`swap` are ordinary Move functions instead of native declarations. Their signatures and results do
not change, and deployed modules behave as before.

### `debug` prints nothing, and `string_utils` charges for its output

- **`debug`.** `debug::print` and `debug::print_stack_trace` have empty bodies. They print nothing
  in Move unit tests that use this framework either.
- **`string_utils`.** The public functions charge gas for the length of the string that they return.
  Their results do not change. A transaction that formats a lot of text costs more, by about 29
  internal gas units per byte at the current Mainnet gas schedule.
