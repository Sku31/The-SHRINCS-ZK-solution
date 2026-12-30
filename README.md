# SHRINCS-ZK: Post-Quantum Bitcoin Upgrade

**A Proposed SegWit v2 Soft Fork for Stateful/Stateless Hash-Based Signatures with Succinct Zero-Knowledge Verification**

---

## Overview

**SHRINCS-ZK** is a comprehensive post-quantum upgrade for the Bitcoin protocol. It introduces a new native SegWit v2 output type (P2MR - Pay-to-Merkle-Root) that eliminates reliance on quantum-vulnerable elliptic curve cryptography (ECDSA/Schnorr) in favor of strictly hash-based primitives (SHA-256d).

This repository contains the official BIP draft specification, a complete Python reference implementation, and an automated test suite.

### Key Innovations

- **Hybrid 48-Byte Public Key**: Combines a 24B Stateful XMSS Merkle Root (for compact everyday signing) with a 24B Stateless Fallback (for safe wallet recovery).
- **Native SHA-256d Primitives**: Relies exclusively on Bitcoin's battle-tested double-SHA256, requiring zero new hardness assumptions.
- **Succinct ZK-Proof Layer**: Uses a FRI-based Zero-Knowledge proof (Fiat-Shamir commitment) to enable signature aggregation and reduce on-chain witness footprint.
- **Break-Even Witness Economics**: Optimized stateful signing paths (548–4,615 bytes) designed to maintain transaction fee parity while providing end-to-end quantum resistance.

---

## Architecture Flow

```mermaid
flowchart TD
    subgraph Client ["Signer / Wallet Layer"]
        SK["Secret Key (82B)"] -->|Stateful Counter| S_SF["Stateful Signing (FXMSS)\n548 - 4,615 bytes"]
        SK -->|Stateless Fallback| S_SL["Stateless Signing (SLH-DSA)\n5,777 bytes"]
        S_SF --> ZK["FRI / SHA-256 ZK Proof Layer\n(Fiat-Shamir Commitment)"]
        S_SL --> ZK
    end

    subgraph Witness ["Bitcoin SegWit v2 Witness Stack"]
        ZK --> W1["1. pq_zksnark_proof"]
        S_SF --> W2["2. shrincs_signature"]
        W3["3. sighash_flag (0x00)"]
    end

    subgraph Script ["Bitcoin Consensus Layer"]
        SPK["scriptPubKey: OP_2 0x30 <48B Hybrid PK>"]
        SPK --> VAL["Consensus Verification:\n- Recompute Fiat-Shamir Challenge\n- Verify ZK Proof Response\n- Verify SHRINCS Signature Binding"]
        VAL -->|Success| OP["Push OP_TRUE (0x01)"]
    end

    Witness ==> Script
```

---

## Repository Structure

```text
.
├── SHRINCS_ZK_BIP_SPEC.md     # Official BIP Draft Specification
├── architecture_map.mmd       # Mermaid diagram source file
├── README.md                  # This file
└── shrincs_p2mr/              # Reference Implementation Package
    ├── p2mr.py                # BIP-360 P2MR primitives & bech32m logic
    ├── shrincs.py             # BIP-363 SHRINCS core cryptographic algorithms
    ├── integration.py         # Integration layer for P2MR + SHRINCS
    ├── e2e_demo.py            # End-to-end demonstration script
    └── test_all.py            # Comprehensive 44-case test suite
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- `hashlib`, `binascii`, `dataclasses` (Standard library)

### Running the Tests

To verify the implementation logic and cryptographic consistency, run the comprehensive test suite:

```bash
python3 shrincs_p2mr/test_all.py
```

### Running the E2E Demo

To see a complete quantum-resistant spend flow (Keygen -> Address Generation -> Signing -> Witness Verification):

```bash
python3 shrincs_p2mr/e2e_demo.py
```

---

## Technical Specification Summary

| Parameter | Value |
| :--- | :--- |
| **Witness Version** | OP_2 (0x52) |
| **Address Prefix** | `bc1z` (Mainnet) / `tb1z` (Signet/Regtest) |
| **Public Key Size** | 48 Bytes |
| **Stateful Signature** | 548 - 4,615 Bytes |
| **Stateless Signature** | 5,777 Bytes |
| **ScriptPubKey Length** | 50 Bytes |

---

## Roadmap

1.  **Phase 1 (Q1-Q2 2027)**: Open source release, community review on Delving Bitcoin, and Regtest/Signet implementation.
2.  **Phase 2 (Q3 2027 - 2028)**: Deployment as the post-quantum account layer for Bitcoin L2s and ZK-Rollups (Citrea, Alpen, Sovereign SDK).
3.  **Phase 3 (2028 - 2030+)**: Formal Bitcoin Core BIP peer review and Mainnet soft-fork activation signaling.

---

## Author

**Chergui Khalil Brahim**  
Founder, Kaizen Tokens Labs  
Oran, Algeria  
Email: [cherguikhalilibrahim@gmail.com](mailto:cherguikhalilibrahim@gmail.com)  
Phone: +213 771 68 83 49

---

## License

This project is licensed under the **BSD-2-Clause License** - see the spec file for details.
