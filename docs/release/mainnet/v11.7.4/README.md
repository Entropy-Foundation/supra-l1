# Mainnet v11.7.4

| | |
| --- | --- |
| **Node binary** | `supra_node_v11.7.4` |
| **Move framework / VM** | `v1.8.25`, then `v1.8.27` |
| **Previous mainnet release** | [v11.7.3](../v11.7.3) |

Changes below are relative to that previous release. Upgrading from further back
means reading each intervening release in turn.

| Surface | Changes since |
| ------- | ------------- |
| [REST API](./rpc_api.md) | `supra_node_v11.7.3` |
| [Supra framework](./supra_framework.md) | `v1.8.23` |

The node configuration, the on-disk storage, the `supra` CLI and the RPC node CLI are unchanged in
this release.

> **Every node that executes blocks must run this release.** Feature flags 106 and 107 have been
> active on Mainnet since epoch 9224 (2026-12-30), and earlier binaries do not implement them. See
> [the mainnet status page](../README.md#upgrade-to-v1174).

The configuration reference for this release is the
[node configuration guide](../../../operations/node-configuration) as of this
repository's `v11.7.4` tag.
