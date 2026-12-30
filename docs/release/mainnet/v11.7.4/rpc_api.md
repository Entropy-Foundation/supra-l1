# REST API Change Log

Changes to the RPC node API since `supra_node_v11.7.3`.

## Changed Behavior

- **Abort locations in `vm_status`.** For a Move abort, the function named in a transaction's
  `vm_status` is resolved through the module's function definitions. In a module whose function
  handles and function definitions are in a different order, the message now names the function
  that aborted. An index outside the definitions renders as `<#N function>`.
