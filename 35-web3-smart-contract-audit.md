# Smart Contract Auditing for Bug Bounty

**Category:** Web3 / Blockchain Security
**Created on:** 2026-07-06
**Author:** Autonomous Bug-Bounty Agent

---

## 1. Scope & Prerequisites
- Target must be in-scope according to the program's scope file.
- Required permissions: Read-only access to the source code (verified on Etherscan or provided repo). Do NOT deploy attack contracts on mainnet without explicit permission — use a testnet fork.
- Legal note: [Reference to program's web3/blockchain testing policy — no mainnet exploitation]

## 2. Overview
Smart contract vulnerabilities have led to over $7B in losses. Bug bounty programs on platforms like Immunefi and Code4rena reward critical findings up to seven figures. The most common high-severity classes include reentrancy (especially cross-function and read-only), flash loan oracle manipulation, ERC4626 inflation attacks, signature replay across chains, and proxy storage collisions. This guide covers 10 high-impact bug classes with a Foundry-based PoC template and Slither static analysis workflow.

## 3. Required Tools & Versions

| Tool | Minimum Version | Install Command | Official Source |
|------|----------------|----------------|-----------------|
| Foundry | nightly | `curl -L https://foundry.paradigm.xyz | bash && foundryup` | [book.getfoundry.sh](https://book.getfoundry.sh/) |
| Slither | v0.9.0 | `pip install slither-analyzer` | [GitHub](https://github.com/crytic/slither) |
| solc-select | v0.8.0 | `pip install solc-select && solc-select install 0.8.20` | [GitHub](https://github.com/crytic/solc-select) |
| Echidna | v2.0.0 | `curl -L https://github.com/crytic/echidna/releases/download/v2.0.0/echidna-test-2.0.0-Ubuntu-18.04.tar.gz | tar xz` | [GitHub](https://github.com/crytic/echidna) |

## 4. Step-by-Step Procedure

### 4.1 Foundry PoC Template
```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "../src/Vulnerable.sol";

contract PoC is Test {
    Vulnerable public target;

    function setUp() public {
        target = new Vulnerable();
        // Fork mainnet at block if needed
        vm.createSelectFork(vm.envString("MAINNET_RPC_URL"), 18_000_000);
    }

    function testExploit() public {
        // Setup exploit conditions
        emit log_named_uint("Pre exploit balance", address(this).balance);
        // Execute attack
        target.attack();
        emit log_named_uint("Post exploit balance", address(this).balance);
        // Assert profit
        assertGt(address(this).balance, 100 ether);
    }
}
```
Run: `forge test -m testExploit -vvv`

### 4.2 Slither Static Analysis
```bash
slither src/ --print human-summary
slither src/ --detect reentrancy-eth,reentrancy-no-eth,tx-origin
slither src/ --print call-graph --json slither_report.json
```

### 4.3 Bug Classes

#### 1. Reentrancy (Cross-function / Read-only)
- Check for external calls before state updates (CEI pattern violation).
- Read-only reentrancy exploits views that read stale state during a callback.
- **Test:** Call a function that does `target.withdraw()` while `target.balanceOf()` is queried in the same tx.

#### 2. Access Control
- Missing `onlyOwner` on sensitive functions, `tx.origin` misuse, incorrect `_msgSender()` in meta-transactions.
- **Test:** Call restricted functions from a random address.

#### 3. Oracle Manipulation
- Spot-price TWAP with short window (1 block), single-source oracle, uniswap V2 flash loan manipulation.
- **Test:** Take a flash loan, swap to manipulate price, trigger liquidation/borrow, repay flash loan.

#### 4. Flash Loan Attack
- Combine oracle manipulation + reentrancy + insufficient validation.
- **Test:** `forge test --fork-url <rpc> --fork-block-number <block>` with flash loan provider.

#### 5. ERC4626 Inflation Attack
- First depositor sandwich: attacker front-runs with minimal shares donation to inflate share price, causing subsequent depositors to lose value.
- **Test:**
  ```solidity
  function testInflationAttack() public {
      vm.prank(attacker);
      vault.deposit(1 ether, attacker); // First deposit
      vm.prank(attacker);
      vault.transfer(address(0xdead), 0.5 ether); // Donation inflates shares
      vm.prank(victim);
      vault.deposit(100 ether, victim);
      // Victim receives far fewer shares
  }
  ```

#### 6. Signature Replay
- Missing nonce, missing chain ID, missing deadline. EIP-2612 permit replay across forks/chains.
- **Test:**
  ```solidity
  // Craft permit on ETH mainnet, replay on Polygon
  vm.chainId(137); // Switch chain
  IERC20Permit(token).permit(owner, spender, value, deadline, v, r, s);
  ```

#### 7. Proxy / Upgrade Vulnerabilities
- Storage collision (uninitialized implementation, gap mismatch), function clashing (malicious delegatecall), UUPS missing authorization.
- **Test:** Call `initialize()` on the implementation directly; check storage slot overlap.

#### 8. Accounting Desync
- Rebasing tokens not accounted for, fee-on-transfer mismatch, donation balance not tracked.
- **Test:** Deposit fee-on-transfer tokens and check internal accounting diverges from actual balance.

#### 9. Off-by-One / Integer Overflow
- `<=` vs `<` in withdrawal calculations, `unchecked` block overflow in total supply.
- **Test:** Fuzz parameters around boundary values with Foundry fuzzing.

#### 10. Incomplete Code Path
- `require` without revert message, `return` after partial state update, `assert` used instead of `require`.
- **Test:** Run Echidna fuzzer with property invariants.

> **Tip:** Always use `forge test --gas-report` to flag expensive operations. Chain flash loan attacks with oracle manipulation for critical impact. ERC4626 inflation is frequently missed by automated scanners — perfect for manual review. For signature replay, test across EVM-compatible chains programmatically.

## 5. Verification & Validation
- **Foundry test passes:** `forge test -vvv` shows the exploit works within block 1 of the fork.
- **Slither output (redacted):**
  ```
  INFO:Slither:Vulnerable.withdraw() (src/Vulnerable.sol:42) uses a potential reentrancy via external call to msg.sender.call()
  INFO:Slither:Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities
  ```
- **Impact confirmed:** The attacker ends with a strictly greater balance post-exploit than pre-exploit (profit condition).
- **Echidna invariant failure:** Contract state violates invariant after sequence of transactions.

## 6. Impact Assessment
- **CWE:** CWE-665 (Improper Initialization), CWE-682 (Incorrect Calculation), CWE-754 (Improper Check for Unusual Conditions), CWE-841 (Improper Enforcement of Behavioral Workflow)
- **CVSS:** 7.5–10.0 (AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H for reentrancy/flash loan; AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H for oracle manipulation)
- **Real-world consequences:** Total loss of user funds, permanent inflation of token supply, liquidation of undercollateralized positions, protocol insolvency.

## 7. Mitigation & Defense Recommendations
- **Short-term:** Apply CEI pattern, use OpenZeppelin `ReentrancyGuard`, add `onlyOwner` to all admin functions, use `safeTransfer`/`safeTransferFrom`.
- **Long-term:** Implement formal verification with Certora or Halmos, use ERC4626 vault inflation mitigation (virtual shares), deploy timelocks on upgrades, fuzz with Echidna/Foundry as part of CI.

## 8. Rule Mapping

| Internal Rule ID | Description |
|------------------|-------------|
| Rule-3.1 | Authorized testing / Bug Bounty context — mainnet exploitation is strictly forbidden; all testing must be on forked environments |

## 9. References
[^1]: SWC Registry — [https://swcregistry.io/](https://swcregistry.io/), accessed 2026-07-06.
[^2]: Consensys Smart Contract Best Practices — [https://consensys.github.io/smart-contract-best-practices/](https://consensys.github.io/smart-contract-best-practices/), accessed 2026-07-06.
[^3]: Foundry Book — [https://book.getfoundry.sh/](https://book.getfoundry.sh/), accessed 2026-07-06.
[^4]: Immunefi — Smart Contract Bug Bounties — [https://immunefi.com/](https://immunefi.com/), accessed 2026-07-06.
[^5]: Slither Static Analyzer — [https://github.com/crytic/slither](https://github.com/crytic/slither), accessed 2026-07-06.
[^6]: Echidna Fuzzer — [https://github.com/crytic/echidna](https://github.com/crytic/echidna), accessed 2026-07-06.
