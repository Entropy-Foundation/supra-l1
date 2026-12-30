# REST API Change Log

Changes to the RPC node API since `supra_node_v11.7.2`.

## Changed Behavior

### A descending account transactions read from the largest `start` or `block_height` is the newest page

`GET /rpc/v3/accounts/{address}/transactions`, `GET /rpc/v4/accounts/{address}/transactions`,
`GET /rpc/v3/accounts/{address}/automated_transactions`,
`GET /rpc/v4/accounts/{address}/automated_transactions`

A descending read includes its `start` (on `transactions`) or `block_height` (on
`automated_transactions`). From `18446744073709551615`, the largest `u64`, it therefore includes
every row, and is answered with `200` and the newest page: the page a read without that parameter
returns. An ascending read from that value is answered with an empty page, as before.

**Client action.** None.

### Move VM error messages carry no Rust backtrace

The message of a Move VM error, which the RPC node returns for a failed transaction simulation or
view function, carried a Rust backtrace when the node ran with `RUST_BACKTRACE` or
`RUST_LIB_BACKTRACE` set. It now carries one only when the environment variable `MOVE_TEST_DEBUG`
is `1` or `true`.
