# Supra Framework Change Log

Changes to the Supra Move framework and gas schedule since `v1.8.17`, the
framework tag released as v11.7.0.

This describes the changes in framework tags `v1.8.18`,
`v1.8.19` and `v1.8.20`. The node binary is built against
framework `v1.8.19`. The changes under "Gas Feature Version 26" take effect when the
on-chain gas schedule is at feature version 26, the changes under "Framework" through a framework
upgrade, and the rest with the node binary. [Rollout](#rollout) says when each reached Mainnet.

---

## Gas Feature Version 26

**Breaking change** for the transactions described below. Gas feature version 26 is added. Below
it, user transactions execute as on v11.7.0.

### New gas parameters

| Operation | Price per abstract memory unit |
| --- | --- |
| Access to a `0x1::table` entry | 92 |
| `object::exists_at` | 92 |

A gas schedule at feature version 26 must carry both.

From feature version 26, `object::exists_at` and the `0x1::table` functions that access an
entry cost more for a large value.

**For contract authors.** Measure again any transaction that reads large table entries or resources
and runs close to its `max_gas_amount` or to the execution gas limit.

### Changed gas parameter

| Parameter | Value |
| --- | --- |
| `txn.max_execution_gas.gov` | 7,000,000,000, from 6,000,000,000 |

`txn.max_execution_gas.gov` is the execution gas limit of a governance script.

### Changed behavior from feature version 26

- **Bytecode verification.** A module that mutably borrows a local its frame already fully borrows
  fails verification, at publish and when it is loaded.
- **MultiKey authenticators.** A MultiKey account authenticator may carry at most 32 public keys. A
  transaction whose authenticator carries more is rejected.
- **Type tag depth.** The VM refuses to construct a type tag nested deeper than 8 levels. See "Type
  tags nest at most 8 levels" below.
- **`vector_utils::sort_vector_u64_by_keys`.** The native reads its arguments in the order the Move
  declaration gives them. See "`sort_vector_u64_by_keys`" below.
- **`#[randomness]` minimums.** `#[randomness(min_remaining_gas = N)]` is enforced at the first
  randomness draw. `min_remaining_execution_gas` is added. A randomness draw under a dispatch frame
  is refused while a minimum is pending. An automation task registration whose target function's
  minimum exceeds the task's gas limit is rejected. See "Minimum gas for `#[randomness]` entry
  functions" below.

### Type tags nest at most 8 levels

From feature version 26 (`RELEASE_V1_16_SUPRA_V1_8_19`), the VM refuses to construct a type tag that
nests more than 8 levels, the nesting within which `bcs::from_bytes` decodes a type tag. A type tag
nests one level for each vector or struct on its deepest path: a primitive nests 0 levels,
`vector<T>` one more than `T`, and a struct one more than the deepest of its type arguments. The
struct tag of a resource's storage key, or of a resource group member, nests as deep as the deepest
of its type arguments, and 0 levels if it has none.

A transaction for which the VM would construct a deeper type tag is kept as an execution failure
with status `TYPE_TAG_LIMIT_EXCEEDED` (4033, an execution status) and charged for the gas it used.
The status code is not new: the VM already reports it when the cost of constructing a type tag
exceeds its limit.

### `sort_vector_u64_by_keys`

**Breaking change.** From feature version 26, the `supra_std::vector_utils::sort_vector_u64_by_keys`
native reads its two arguments in the order the Move signature `(keys, values)` declares them.
Below feature version 26 it reads them in the opposite order.

**For contract authors.** Move code that swaps its arguments at the call site to match the order
below feature version 26 must stop doing so.

### Minimum gas for `#[randomness]` entry functions

From feature version 26, an entry function annotated `#[randomness(min_remaining_gas = N)]`
requires `N` gas to remain from the transaction's `max_gas_amount` when the first randomness draw is
requested in a transaction whose payload is that entry function. The
annotation can add `min_remaining_execution_gas = M`, which requires `M` gas to remain under each
of the per-transaction execution and IO limits at that draw. An entry function without
`min_remaining_gas` has no minimum.

- A first draw requested with less than `N` remaining aborts with code `2` in
  `supra_framework::randomness`. Later draws in the transaction are not checked. This applies to
  automated tasks and multisig payloads as well as user transactions.
- A first draw requested with less than `M` remaining under the execution or IO limit aborts with
  code `4`. Without `M`, neither limit is checked at the draw.
- A draw requested by a fungible asset's dispatch function, through `dispatchable_fungible_asset`,
  before the entry function's first draw aborts with code `3` in `supra_framework::randomness`. A
  draw requested by a function the entry function calls by name is the first draw when it comes
  first.
- An automation registration transaction whose task `max_gas_amount` is below `N` is discarded with
  `REQUIRED_DEPOSIT_INCONSISTENT_WITH_TXN_MAX_GAS` (status code 39). A multisig registration below
  `N` is not registered, and status 39 is the `error_code` of the multisig account's
  execution-failure event. The comparison is a lower bound, since each run also spends gas before
  its first draw. Registration from Move code is not checked. `M` is not checked at registration.
- `min_remaining_gas` and `min_remaining_execution_gas` are new properties of the `#[randomness]`
  attribute, recorded in module metadata. The compiler accepts no property, `max_gas` alone, or
  `min_remaining_gas` with or without `min_remaining_execution_gas`, with `M` at most `N`. An older
  compiler rejects both as unknown keys.
- `#[randomness(max_gas = N)]` is accepted and not enforced, so modules already carrying it are
  unaffected. `randomness_api_v0_config`'s `RequiredGasDeposit` and `AllowCustomMaxGasFlag` have no
  effect on execution.

`N` covers the transaction from its first draw to its end, so a transaction needs a
`max_gas_amount` of at least `N` plus what it spends before its first draw. Neither
minimum covers the IO gas and storage fees of writes, which are charged after the entry function
returns.

The `supra_framework::randomness::fetch_and_increment_txn_counter` native applies these checks.
While the `min_remaining_gas` of the transaction's `#[randomness]` entry function is pending, it
aborts with code `3` when a `dispatchable_fungible_asset` function is on the call stack. Otherwise
it aborts with code `2` when less gas remains from the transaction's `max_gas_amount` than
`min_remaining_gas`, and then with code `4` when less remains under the execution or IO limit than
`min_remaining_execution_gas`.

**Operator action.** None. The minimums take effect with the gas schedule update to version 26 and
apply only to modules that declare `min_remaining_gas`.

---

## Framework

### `leader_ban_registry_config` validates a configuration before buffering it

**Breaking change.** `set_for_next_epoch(account, config, version)` buffers a configuration only if
`on_new_epoch` can apply it:

- a `version` other than `0` aborts with `EUNSUPPORTED_VERSION` (`invalid_argument`, `0x10005`),
  since version 0 is the only version the module decodes;
- a version-0 `config` that is not exactly the 7-byte BCS encoding of `BanRegistryParametersV0`
  aborts with `EINVALID_VERSION_BYTES` (`invalid_argument`, `0x10003`), the code `initialize`
  uses for the same check.

`on_new_epoch` keeps the current `BanRegistryParametersV0` when a buffered configuration does not
decode. `initialize` shares the decoder, so a genesis configuration of the wrong length aborts with
`0x10003`.

**Operator action.** A governance script that sets this configuration must pass version `0` and the
exact 7-byte encoding.

### SUPRA supply ceiling on the paired fungible asset

**Breaking change.** SUPRA exists as `Coin<SupraCoin>` and as the paired fungible asset at
`@supra_fungible_asset`. After the ceiling is initialized, a single supply counter accounts for both
forms and `MAX_SUPRA_COIN_SUPPLY` is its maximum.

`0x1::supra_coin::initialize_supply_ceiling(supra_framework)` is a governance entry function that
makes the paired fungible asset's counter account for both forms, with `MAX_SUPRA_COIN_SUPPLY` as
its maximum. Genesis calls it on a new chain. It delegates to the new
`coin::initialize_paired_supply_ceiling<CoinType>(supra_framework, ceiling)`, which restarts the
paired fungible asset's concurrent supply counter at the current combined supply with `ceiling` as
its maximum, and marks the metadata object with the new `coin::PairedSupplyCeiling`. It applies to
SUPRA only and once: another coin type aborts with
`invalid_argument(EPAIRED_SUPPLY_CEILING_UNSUPPORTED)` (30), and a second call aborts with
`already_exists(EPAIRED_SUPPLY_CEILING_EXISTS)` (29).

Once the marker exists, `coin::mint` and `coin::burn` mirror their amounts into the paired counter,
conversions between the two forms leave it unchanged, and `coin::supply<SupraCoin>()` returns that
counter instead of summing the two. A mint that would carry the combined supply past the ceiling
aborts with `out_of_range(EMAX_SUPPLY_EXCEEDED)` in `fungible_asset`.

`fungible_asset::increase_supply` and `decrease_supply` become `public(friend)` so `coin` can
mirror into them, and `fungible_asset::reset_supply` is added as the activation step, callable only
with the framework signer. No public function signature changes.

On an existing chain the ceiling takes effect when governance calls
`supra_coin::initialize_supply_ceiling` with the framework signer. On Mainnet it did so on
2026-11-23, in epoch 8784.

### `event` declares `ECANNOT_CREATE_EVENT`

`write_to_event_store`, which `event::emit_event` calls, and `write_module_event_to_store`, which
`event::emit` calls, abort with `ECANNOT_CREATE_EVENT` (1) in `supra_framework::event` when the
event's size cannot be computed, and the transaction emitting the event aborts with it. This is not
gated on the gas feature version.

### `automation_registry` refuses a priority for a user task

The registry assigns every user task its task index as its priority. A user task registration
whose `aux_data` carries a priority aborts with `EUSER_TASK_PRIORITY_NOT_SUPPORTED` (54). System
task registration is unchanged: a system task keeps a priority it is registered with, or gets its
task index. This change is in `v1.8.18`.

---

## Node Binary

### Resource keys whose path cannot be read are refused

A resource state key whose struct tag cannot be read back with the limits applied to stored keys
is refused.

### DKG validator transactions

A DKG transaction's type is derived from its payload, and the payload is validated before it
reaches `supra_dkg::finish`. Its epoch must equal the transaction's. A transaction that fails these
checks, an abort in its Move call, or a `PublicKeyShares` transaction executed before its
session's DKG meta is set, is discarded. New VM status codes 61–65 report these discards.

### Order of automated transactions

The node orders a block's automated transactions by task type (user tasks first), then ascending
priority, then ascending task index.

---

## Rollout

On Mainnet these changes took effect in this order:

1. The framework upgrade to `v1.8.18`, which changed only
   `automation_registry`, on 2026-10-22.
2. The node binary. [v11.7.3](../v11.7.3) replaced `supra_node_v11.7.1` before the next step.
3. The gas schedule at feature version 26, in effect since epoch 8784 (2026-11-23).
4. The changes under "Framework", published with `v1.8.22` on 2026-11-23. See
   [v11.7.3](../v11.7.3).
