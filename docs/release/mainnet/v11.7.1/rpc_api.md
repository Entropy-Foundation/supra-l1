# REST API Change Log

Changes to the RPC node API since `supra_node_v11.7.0`.

## Changed Behavior

### A user task registration that carries a priority is refused

`POST /rpc/v1/transactions/submit`, `POST /rpc/v3/transactions/submit` (an
`AutomationRegistrationPayload` with `AutomationRegistrationParamsV2`)

**Breaking change.** A registration with `task_type: user` must leave `task_priority` unset: a user
task's priority is its task index, which the registry assigns. One that sets it is executed and
aborts with `automation_registry`'s `EUSER_TASK_PRIORITY_NOT_SUPPORTED` (54), and no task is
registered. This took effect with the framework upgrade to `v1.8.18`, not with
the node binary. `task_priority` is still honoured with `task_type: system`. Clients that send a
priority for a user task must stop doing so; see the [framework change log](./supra_framework.md)
under `supra_framework::automation_registry`.
