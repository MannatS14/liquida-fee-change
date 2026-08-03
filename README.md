# Liquida Technical Take-Home Task: Vault Fee Change Inspection

This repository investigates the deployed Liquida Vault on the Robinhood Testnet and demonstrates local performance fee modifications.

## Vault Overview
- **Network**: Robinhood Chain Testnet (Chain ID: `46630`)
- **RPC URL**: `https://rpc.testnet.chain.robinhood.com`
- **Vault Address**: `0xE2fb0bdd0ECc9F2DE7F7d3d113C4ACBD77b80C88`
- **Owner Address**: `0x5025B416632ccaF169262Edf2Cd398D9B7dCC16f`
- **Curator Address**: `0x967E7529DDf8B10dF01B73A384e02090DFB640D1`
- **Current Performance Fee**: `0`

## Approach & Findings
1. **Contract Inspection**: Interrogated the contract interface via `cast call` on the live RPC. Identified the `owner`, `curator`, and `performanceFee()` getter.
2. **Local Fork Testing**: Simulated the contract state locally using Foundry's `vm.createSelectFork`.
3. **Role Impersonation**: Demonstrated privileged fee changes by impersonating the `owner` account using `vm.startPrank`.
4. **Security Bounds**: Verified that unauthorized addresses (`0xDEADBEEF`) revert when calling state-mutating methods.

## Setup & Running Tests

1. Copy environment variables:
   ```bash
   cp .env.example .env
