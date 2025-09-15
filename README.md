# Quantum Vault

Quantum Vault is a Rust-based Solana smart contract that provides secure vault management and programmable fund splitting/refunding mechanisms. It leverages advanced cryptographic signatures (Winternitz) and Solana-specific features to create, split, and close vaults in a secure, verifiable way.

## Features

- **Vault Creation:** Create secure vaults on Solana, each with a unique cryptographic hash and bump seed.
- **Programmable Splitting:** Split vault funds between designated accounts, with signature verification and refund logic.
- **Refund Mechanism:** Safely close vaults and refund remaining funds to a specified account.
- **Signature Security:** Uses Winternitz signatures for cryptographically secure vault operations.
- **Efficient PDA Checks:** Fast Program Derived Address (PDA) equivalence checks for high trust and security.

## Main Instructions

| Instruction | Purpose                                     |
|-------------|---------------------------------------------|
| Open Vault  | Create a new vault account with a hash/bump |
| Split Vault | Split funds between split & refund accounts |
| Close Vault | Refund all vault funds and close account    |

## Directory Structure

```
quantum-vault/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── lib.rs                # Entry point, instruction dispatch
│   ├── instructions/
│   │   ├── open.rs           # Vault creation logic
│   │   ├── split.rs          # Fund splitting logic
│   │   └── close.rs          # Vault closing/refund logic
├── .gitignore
```

## Getting Started

### Prerequisites

- [Rust toolchain](https://www.rust-lang.org/tools/install)
- [Solana CLI tools](https://docs.solana.com/cli/install-solana-cli-tools)

### Build

```bash
cargo build-bpf
```

### Deploy

Use Solana CLI to deploy the compiled program to your chosen network:

```bash
solana program deploy ./target/deploy/quantum_vault.so
```

### Usage

Interact with the contract using custom client code or Solana CLI. The program supports three main instructions:

1. **OpenVault:** Create a new vault using a signature, hash, and bump.
2. **SplitVault:** Split vault funds with a secure signature; remainder is refunded.
3. **CloseVault:** Refund all vault lamports to a designated account and close.

## Example: Instruction Dispatch

The main entrypoint (`src/lib.rs`) dispatches instructions based on discriminators:

```rust
match instruction_data.split_first() {
    Some((OpenVault::DISCRIMINATOR, data)) => OpenVault::try_from((data, accounts))?.process(),
    Some((SplitVault::DISCRIMINATOR, data)) => SplitVault::try_from((data, accounts))?.process(),
    Some((CloseVault::DISCRIMINATOR, data)) => CloseVault::try_from((data, accounts))?.process(),
    _ => Err(ProgramError::InvalidInstructionData),
}
```

## Security

- **Winternitz Signatures:** Ensures only authorized actions on vaults.
- **PDA Verification:** Only valid PDAs can operate on vault accounts.

## License

This project currently has no license specified.

## Contributing

Feel free to open issues or pull requests to improve Quantum Vault!

---

**Project URL:** [https://github.com/raunit-dev/quantum-vault](https://github.com/raunit-dev/quantum-vault)
