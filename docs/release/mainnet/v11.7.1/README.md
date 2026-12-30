# Mainnet v11.7.1

| | |
| --- | --- |
| **Node binary** | `supra_node_v11.7.1` |
| **Move framework / VM** | `v1.8.19` |
| **Previous mainnet release** | [v11.7.0](../v11.7.0) |

Changes below are relative to that previous release. Upgrading from further back
means reading each intervening release in turn.

| Surface | Changes since |
| ------- | ------------- |
| [REST API](./rpc_api.md) | `supra_node_v11.7.0` |
| [Supra framework](./supra_framework.md) | `v1.8.17` |

The node configuration, the on-disk storage, the `supra` CLI and the RPC node CLI are unchanged in
this release, and no feature flag is activated by it.

> **Gas feature version 26 is a separate step.** The binary ships the code, and a governance proposal
> moves the gas schedule afterwards. See [Rollout](./supra_framework.md#rollout) for when each part
> took effect.
