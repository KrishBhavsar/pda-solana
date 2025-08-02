# Solana PDA Example with LiteSVM

This repository demonstrates how to create and fund a **Program Derived Address (PDA)** using a Solana smart contract and test it using [LiteSVM](https://github.com/asaaki/litesvm) and [`bun:test`](https://bun.sh/docs/test/overview).

## 📁 Folder Structure

```
pda/
├── client/
│ └── index.test.ts # Test suite using Bun and LiteSVM
├── src/
│ └── lib.rs # Solana on-chain program to create a PDA
├── contract.so # Compiled Solana program (BPF shared object)
└── README.md # You're here!
```

---

## 📜 Overview

- The **on-chain program** (in `src/lib.rs`) creates a PDA based on a fixed seed and the payer's public key, and funds it with lamports.
- The **client test** (in `client/index.test.ts`) uses LiteSVM to simulate a Solana environment and send a transaction to invoke the program.
- The test asserts that the PDA was successfully created and funded with `1_000_000_000` lamports.

---
