[![UQOne — UMIQO blockchain developer](assets/uqone.svg)](https://github.com/UQOne/UMIQO)

I build [UMIQO](https://github.com/UQOne/UMIQO), an open-source blockchain written in Go. I work on the protocol and the wallet, with a particular interest in what happens between **Send** and **Confirmed**.

### What happens when a wallet retries?

Your wallet submits a batch of transfers. The node accepts it, but the connection drops before the wallet receives the [transaction IDs][api].

When the wallet resends the batch, the [node][admission] skips transfers already in its mempool. If a transaction appears twice *within one batch*, the [verifier][verifier] rejects the batch. I like this detail because it lets us handle a dropped response and still catch a wallet bug.

### Inside UMIQO

- **[Hybrid signatures][signing]** — I pair Ed25519 with ML-DSA-65 and verify both signatures over the same message.
- **[Private transfers][privacy]** — I work on generating proofs in the wallet and verifying shielded payments on the node.
- **[Block finality][finality]** — The node checks that a quorum of validators voted for the same block at the same height and round.

[Browse the source](https://github.com/UQOne/UMIQO/tree/main/pkg) · [Report a bug](https://github.com/UQOne/UMIQO/issues/new)

[api]: https://github.com/UQOne/UMIQO/blob/805989a335837fe3640541d0e6726bdc39fc396c/pkg/api/public_transfer_batch.go#L103-L123
[admission]: https://github.com/UQOne/UMIQO/blob/805989a335837fe3640541d0e6726bdc39fc396c/pkg/node/public_transfer_batch.go#L20-L72
[verifier]: https://github.com/UQOne/UMIQO/blob/805989a335837fe3640541d0e6726bdc39fc396c/pkg/node/public_transfer_batch.go#L87-L132
[signing]: https://github.com/UQOne/UMIQO/blob/805989a335837fe3640541d0e6726bdc39fc396c/pkg/core/signing/signing.go#L272-L308
[privacy]: https://github.com/UQOne/UMIQO/blob/805989a335837fe3640541d0e6726bdc39fc396c/pkg/privacy/shielded/proof.go#L119-L252
[finality]: https://github.com/UQOne/UMIQO/blob/805989a335837fe3640541d0e6726bdc39fc396c/pkg/consensus/finality.go#L269-L297
