# Mainnet deployment runbook

This runbook deploys the Inowo contract to Stellar mainnet. Mainnet deployments
are permanent, so verify the Wasm artifact, deployer account, and token contract
address before submitting the transaction.

## Prerequisites

- Install the Stellar CLI and Rust toolchain with the `wasm32v1-none` target.
- Configure a Stellar CLI key alias for the deployer and fund that account with
  enough XLM to cover deployment and contract storage fees.
- Obtain the official mainnet USDC token contract address from a trusted source.
  Do not use the testnet token address shown in the README.

The constructor requires one argument: `token`, the USDC token contract
`Address`. It is stored by the contract during deployment and is returned by
`get_token`.

## Build and deploy

From the repository root, build the release Wasm:

```bash
cargo build --target wasm32v1-none --release
```

Deploy it, replacing the placeholders with the configured deployer key alias
and verified mainnet USDC contract address:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/inowo_contract.wasm \
  --network mainnet \
  --source <deployer-key-alias> \
  -- \
  --token <mainnet-usdc-token-contract-id>
```

The CLI prints the new contract ID. Save that value from the deployment output.
The deployer's key signs and pays for the deployment; `--token` is the
constructor argument and must be the mainnet USDC contract.

## Post-deployment checks

1. Query the configured token address:

   ```bash
   stellar contract invoke \
     --id <deployed-contract-id> \
     --network mainnet \
     --source <deployer-key-alias> \
     -- \
     get_token
   ```

   Confirm the returned address exactly matches the mainnet USDC contract ID
   supplied to `--token`.
2. Record the deployed contract ID and USDC token contract ID in the
   **Mainnet deployment** table in `README.md`. Keep the contract ID as plain
   text or link it to a mainnet explorer.
3. Keep the deployment transaction and the repository commit used to build the
   Wasm with the deployment record.
