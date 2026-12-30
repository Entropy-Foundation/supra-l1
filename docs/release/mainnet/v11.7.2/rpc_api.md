# REST API Change Log

Changes to the RPC node API since `supra_node_v11.7.1`.

## Changed Behavior

### A Move transaction naming a type with an over-large layout is refused with `400`

`POST /rpc/v1/transactions/submit`, `POST /rpc/v3/transactions/submit`.

The node refuses, before forwarding it, a Move transaction that names a type whose runtime layout
exceeds a node-count bound. The bound applies to:

- the type arguments of the entry function the transaction calls, of an entry function it carries
  in a multisig or automation-registration payload or stores with
  `0x1::multisig_account::create_transaction`, and of the script it carries:

  ```json
  {
    "message": "A type argument of this transaction expands to a Move type layout larger than the node accepts."
  }
  ```

- the structs defined by, and the types named in the signatures of, modules it publishes through
  `0x1::code::publish_package_txn`, `0x1::object_code_deployment::publish`,
  `0x1::object_code_deployment::upgrade` or
  `0x1::resource_account::create_resource_account_and_publish_package`:

  ```json
  {
    "message": "A module this transaction publishes defines or names a type that expands to a Move type layout larger than the VM can build."
  }
  ```

A transaction whose types take more work to count than the node allows for one transaction is
also refused with `400`:

```json
{
  "message": "The Move types this transaction names are too complex for the node to check."
}
```

The layout is counted from module definitions, and nothing is executed. The check runs after the
transaction's signature is verified.

**Client action.** None.

### A type whose layout exceeds the node's layout bounds is refused

All REST endpoints that convert Move values to or from JSON, and the GraphQL `resources` field.

The node converts a Move value using the layout of its type. It now builds a layout only within
these bounds, and fails the conversion of a type whose layout exceeds one:

| bound | limit |
|---|---|
| nodes in the layout, counting each primitive, vector and struct once | 512 |
| depth of the layout, counting nodes from the root | 128 |
| size of the type arguments of the structs in the layout, at 104 bytes per node plus the module and struct name of each struct | 1 MiB |
| depth of a type argument | 128 |

A struct's type arguments are laid out only where its fields use them, so a type argument that no
field uses counts only towards the type-argument bounds.

A conversion that exceeds a bound fails with the status the endpoint returns for any other value it
cannot convert. An entry-function payload whose argument types exceed a bound has its arguments
returned as hex, as for any payload whose arguments the node cannot decode.

A resource read whose annotation exceeds the node's query size limit fails with
`Query exceeds size limit`, as other reads over that limit do.

**Client action.** None.

### A type that nests more than eight levels is refused with `400`

`POST /rpc/v{1,2,3,4}/view`, `POST /rpc/v{1,2,3,4}/tables/{table_handle}/item`,
`GET /rpc/v{1,3,4}/events/{event_type}`, `POST /rpc/v4/proofs/events`.

A type nests one level for each struct or vector type on its deepest path: `u64` nests 0 levels,
`vector<u64>` 1, and `0x1::m::S<vector<u64>>` 2. The node accepts a type from a request that nests
at most 8 levels: a JSON view request's type arguments, an event type, a table's `key_type` and
`value_type`, and each of the `event_types` of a proof request that reads as a Move type. A type
above the limit is refused with `400 Bad Request` before the node reads state for that type or
executes the view function:

```json
{
  "message": "Bad Request: A type in the request nests struct and vector types more than 8 levels deep; the limit is 8 levels per type, and per type argument of a struct tag."
}
```

Eight levels is the nesting within which a type is decoded from BCS, so a type the node refuses
cannot be a type argument of a transaction.

**Client action.** None for a type of 8 levels or fewer.
