# Mainnet v11.7.3

| | |
| --- | --- |
| **Node binary** | `supra_node_v11.7.3` |
| **Move framework / VM** | `v1.8.22`, then `v1.8.23` |
| **Previous mainnet release** | [v11.7.2](../v11.7.2) |

Changes below are relative to that previous release. Upgrading from further back
means reading each intervening release in turn.

| Surface | Changes since |
| ------- | ------------- |
| [REST API](./rpc_api.md) | `supra_node_v11.7.2` |
| [Supra framework](./supra_framework.md) | `v1.8.21` |

The node configuration, the on-disk storage, the `supra` CLI and the RPC node CLI are unchanged in
this release.

> **Every node that executes blocks needs this release or a later one.** Gas feature version 26 has
> been in effect on Mainnet since epoch 8784 (2026-11-23), and earlier binaries do not implement all
> of it.
