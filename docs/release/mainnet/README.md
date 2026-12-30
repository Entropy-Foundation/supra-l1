# Supra Mainnet

What mainnet is running today, and when each change took effect. Every value on this page is
recorded on chain — see [Verifying this yourself](#verifying-this-yourself) — so treat the chain,
not this page, as the authority if the two ever disagree.

Chain id `8`.

| | Version | Live since |
| --- | --- | --- |
| Move framework | `v1.8.27` | epoch 9202, 2026-12-28 |
| Gas feature version | 26 | epoch 8784, 2026-11-23 |
| Node binary | `supra_node_v11.7.4` | required on every node since epoch 9224, 2026-12-30 |

Per-release changes are in the [release changelogs](../README.md).

## Feature flags

**All four of the v11.5.1 feature flags and both of the v11.7.4 feature flags are active.**

| Flag | Id | Lifetime | Active since |
| --- | --- | --- | --- |
| `SUPRA_BLS_KEYS` | 97 | permanent | epoch 7575 |
| `SUPRA_BCFT_CERTIFICATES` | 98 | permanent | epoch 7575 |
| `SUPRA_DKG` | 99 | transient | epoch 7575 |
| `SUPRA_TRANSACTIONS_INCLUSION_PROOFS` | 100 | permanent | epoch 7575 |
| `SUPRA_DISTINCT_SESSION_IDS` | 106 | permanent | epoch 9224 |
| `SUPRA_VEC_IMM_BORROW_CHECK` | 107 | — | epoch 9224 |

Governance proposal `55` executed in epoch 9223 (2026-12-30 06:37 UTC) and buffered flags 106 and 107.
[What each one changes](./v11.7.4/supra_framework.md#feature-flags) is described in the v11.7.4
release notes. The rest of this section describes flags 97 to 100.

Governance proposal `37` executed in epoch 7574 (2026-08-14 10:06 UTC) and buffered these four flags.
Buffered flags apply at the next epoch boundary, so all four became active together at **epoch
7575**. [What each flag changes](./v11.5.1/features.md) is described in the v11.5.1 release notes.

A prerequisite proposal (`36`, epoch 7573) published two resources mainnet genesis did not create
and installed the DKG configuration. Both were one-off and need nothing from operators.

### The flags flip together; their effects appear over three boundaries

The four bits are set in one step, but each feature engages at a different point, so the network's
observable behaviour changes over the following boundaries rather than all at once. Reading the
committee authorization for each epoch:

| Epoch | Committee | Certificate kind | Signature |
| --- | --- | --- | --- |
| up to 7574 | `V0` | `Validity` | `Ed25519Multisig` |
| 7575 | `V1` | `Validity` | `Ed25519Multisig` |
| 7576 | `V1` | `BcftQuorum` | `BlsMultisig` |
| 7577 onwards | `V1` | `BcftQuorum` | `BlsThresholdSignature` |

The v2 validator identity takes effect immediately at 7575. BCFT thresholds appear at 7576. The
first threshold signature produced by a DKG certifies epoch 7577 — the DKG that generated it ran at
the preceding boundary, which is why `SUPRA_DKG` takes one boundary longer to show up than the flag
that enabled it.

## Upgrade to v11.7.4

Every validator, RPC node and archive node must run `supra_node_v11.7.4`. A node on an earlier release
does not implement flags 106 and 107. It computes a different result for a transaction that they
affect, and then stops with a data-inconsistency error.

To recover a node that stopped this way, upgrade the binary and restore the node from a snapshot.

## What this means if you run a validator

**The validator set is locked.** Since epoch 9092 (2026-12-19), `stake::join_validator_set` and
`stake::leave_validator_set` abort with `ENO_POST_GENESIS_VALIDATOR_SET_CHANGE_ALLOWED` (`0x1000a`).
Staking operations, key rotation and network address updates are not affected.

**Keep your stake above the minimum.** A validator whose stake is below the minimum at an epoch
boundary is still dropped from the active set. It keeps its stake, but it cannot rejoin while the
validator set is locked.

With `SUPRA_DKG` active, validators also take part in a distributed key generation round at each
epoch boundary. [DKG observability](../../operations/observability/dkg.md) covers what a healthy
round looks like and how to tell a slow one from a stuck one.

## Verifying this yourself

**Which flags are on.** `0x1::features::Features` is the authority:

```bash
curl -s 'https://rpc-mainnet.supra.com/rpc/v3/accounts/0x1/resources/0x1::features::Features'
```

It returns a `vector<u8>` bitset as hex, with no length prefix. Flag `n` is bit `n % 8` of byte
`n / 8`, least significant bit first — so flags 97 to 100 are bits 1 to 4 of byte 12. A flag that a
proposal has buffered but that has not yet been applied sits in `0x1::features::PendingFeatures`
instead, with the same encoding. Flags 106 and 107 are bits 2 and 3 of byte 13.

**Which gas feature version is in effect.** It is the `feature_version` field of
`0x1::gas_schedule::GasScheduleV2`:

```bash
curl -s 'https://rpc-mainnet.supra.com/rpc/v3/accounts/0x1/resources/0x1::gas_schedule::GasScheduleV2'
```

**Whether the validator set is locked.** It is when `allow_validator_set_change` is `false` in
`0x1::staking_config::StakingConfig`, which also holds the minimum stake:

```bash
curl -s 'https://rpc-mainnet.supra.com/rpc/v3/accounts/0x1/resources/0x1::staking_config::StakingConfig'
```

**Whether a feature is working, not merely enabled.** The committee authorization for an epoch shows
three of the four at once:

```bash
curl -s 'https://rpc-mainnet.supra.com/rpc/v4/consensus/committees/7577'
```

A `V1` committee means `SUPRA_BLS_KEYS`; a certificate `kind` of `BcftQuorum` means
`SUPRA_BCFT_CERTIFICATES`; a `BlsThresholdSignature` means `SUPRA_DKG` is producing output. The
per-flag signals, including the one for `SUPRA_TRANSACTIONS_INCLUSION_PROOFS`, are listed under
"Confirming Activation" in [features.md](./v11.5.1/features.md).
