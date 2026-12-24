# Mt Pelerin Bridge v2 (`MtPelerin/bridge-v2`) — Bounded Static Security Review

- **Target:** https://github.com/MtPelerin/bridge-v2
- **Commit:** `1126cfca433dcd92882795e8c44d0995776e03f4`
- **Program:** Immunefi — Mt Pelerin (`https://immunefi.com/bug-bounty/mtpelerin/information/`, KYC not required, no submission fee)
- **Date:** 2026-12-24
- **Methodology:** Local clone and manual static source-code review of core bridge mediator and token contracts. Note: Foundry fuzz test compilation was blocked by Solidity `0.6.2` incompatibility with Forge's cheatcode interface (`memory` vs `calldata` in external interface parameters); no live networks or mainnet RPC used.
- **Payable Findings:** None.

## Scope Reviewed
- `contracts/tokenbridge/Mediator.sol`
- `contracts/tokenbridge/BasicMediator.sol`
- `contracts/access/Operator.sol`
- `contracts/token/BridgeERC20.sol`
- `contracts/utils/ECRecover.sol`

## Key Observations (Non-Payable / Informational)
1. **`BasicMediator.initialize`:** Calls `Operator.initialize(_operator)`, which carries the OpenZeppelin `initializer` modifier, preventing post-deployment re-initialization.
2. **`Mediator.sol:69` (unchecked `transferFrom` return value):** `IERC20(_token).transferFrom(...)` does not use `SafeERC20`, which could affect non-standard ERC-20 tokens that return `false` instead of reverting. Triaged as **non-payable / informational** because token mappings are operator-controlled and Mt Pelerin's `BridgeERC20` reverts on transfer failure.
3. **Cross-chain message handling (`handleBridgedTokens` & `fixFailedMessage`):** Both enforce `msg.sender == address(bridgeContract())` and `bridgeContract().messageSender() == mediatorContractOnOtherSide()`, and `fixFailedMessage` sets `setMessageFixed(_messageId)` before releasing tokens (CEI).
