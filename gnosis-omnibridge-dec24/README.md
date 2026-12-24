# Gnosis Chain OmniBridge

**Status: No validated reportable finding in this review; static source-code analysis only; nothing submitted.**

- **Target:** https://github.com/gnosischain/omnibridge
- **Commit:** `009202cf2b9eeccbeabaa34d815fea76b88f4dea` (`master`)
- **Date:** 2026-12-24
- **Program:** [Immunefi Gnosis Chain](https://immunefi.com/bug-bounty/gnosischain/information/) (no KYC; no submission fee; Critical 10% of funds directly affected up to $2M; PoC required)

## Scope

- Reviewed `BasicOmnibridge.sol`, `BasicAMBMediator.sol`, `FailedMessagesProcessor.sol`, and `TokensRelayer.sol`.

## Leads checked and ruled out

| Lead | Why it was ruled out |
|---|---|
| `BasicAMBMediator.sol:26-30` `onlyMediator` authentication | Enforces both `msg.sender == address(bridge)` and `bridge.messageSender() == mediatorContractOnOtherSide()`. |
| `FailedMessagesProcessor.sol:34-43` `fixFailedMessage` double-refund / reentrancy | Marks `setMessageFixed(_messageId)` before `executeActionOnFixedTokens` (CEI), and `requestFailedMessageFix` verifies failed status, receiver, and sender on the AMB bridge. |
| `BasicOmnibridge.sol:416-435` `_receiverCallback` 63/64ths gas-griefing | Enforces `require(gasleft() > gasBefore / 63, "callback out of gas")` when the receiver callback fails, preventing relayer gas-griefing without bricking token delivery. |
| `BasicOmnibridge.sol:255-259` `claimTokens` draining bridged liquidity | Restricted to `onlyIfUpgradeabilityOwner` and explicitly rejects any registered token (`_token == address(0) || !isTokenRegistered(_token)`). |

## Tests

- Static source-code review only; no live RPC or fork used.

## Result

**No payable finding** in the reviewed scope. Temporary checkout deleted after review.
