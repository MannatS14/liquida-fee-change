# AI Agent & Safety Guidelines

## Rules & Constraints
1. **No Live Transactions**: Do not sign or broadcast state-changing transactions to public networks or the Robinhood Testnet.
2. **Local Simulation Only**: All state-changing demonstrations must be performed strictly inside a local fork (`Anvil` or `Forge`).
3. **No Private Keys**: Never request, hardcode, or store real private keys or seed phrases[cite: 1].
4. **Verification**: Always verify contract functions, selectors, and state responses using integer calculations and local assertion tests[cite: 1].

## Build & Test Commands
- Compile project: `forge build`
- Run local fork tests: `forge test -vvv`
