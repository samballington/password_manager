# password_manager — CLI Password Manager

A command-line tool that stores, retrieves, and manages encrypted credentials locally.

---

## Why This Project

Hits almost every Rust concept needed before moving to Solana development:
structs, enums, traits, error handling, serialization, working with bytes, file I/O, and external crates.

---

## Commands

```
password_manager add <service> <username> <password>    # store a new credential
password_manager get <service>                          # retrieve a credential
password_manager list                                   # show all stored services
password_manager delete <service>                       # remove a credential
password_manager update <service> --password <new>      # update a password
password_manager generate <length>                      # generate a random password
password_manager export --format csv                    # export all credentials to CSV
password_manager import <file.csv>                      # import credentials from CSV
```

---

## Data Model

```rust
struct Credential {
    service: String,
    username: String,
    encrypted_password: Vec<u8>,
    created_at: String,
    updated_at: String,
}

struct Vault {
    credentials: Vec<Credential>,
    master_password_hash: String,
}
```

Storage: single JSON file at `~/.password_manager/vault.json`

---

## Crates

| Crate        | Purpose                          |
|--------------|----------------------------------|
| `clap`       | CLI argument parsing (derive API)|
| `serde`      | Serialization                    |
| `serde_json` | JSON read/write                  |
| `aes-gcm`    | Encrypt/decrypt passwords        |
| `argon2`     | Master password hashing          |
| `rand`       | Random password generation       |
| `chrono`     | Timestamps                       |
| `colored`    | Colored terminal output          |

---

## Build Phases

### Phase 1 — Scaffolding (Day 1)
- [ ] `cargo init password_manager`
- [ ] Add `clap` with derive feature
- [ ] Define command enum with all variants
- [ ] Get all commands parsing correctly
- [ ] Commands just print placeholder text for now (e.g. "adding {service}...")

### Phase 2 — Storage, No Encryption (Day 2)
- [ ] Create `Credential` and `Vault` structs
- [ ] Implement `add` — serialize and write to JSON file
- [ ] Implement `get` — read file, find by service name, print it
- [ ] Implement `list` — read file, print all services
- [ ] Implement `delete` — read file, remove entry, write back
- [ ] All functions return `Result<T, Box<dyn Error>>` and use `?`

### Phase 3 — Encryption (Day 3-4)
- [ ] On first run, prompt user to set master password
- [ ] Hash master password with `argon2`, store the hash
- [ ] On subsequent runs, verify entered password against stored hash
- [ ] Derive encryption key from master password using `argon2`
- [ ] Encrypt passwords with `aes-gcm` on `add`
- [ ] Decrypt passwords with `aes-gcm` on `get`
- [ ] Generate and store unique nonce per credential

### Phase 4 — Polish (Day 5)
- [ ] Implement `generate` — random password of given length
- [ ] Implement `update` — re-encrypt with new password
- [ ] Implement `export` — write all decrypted credentials to CSV
- [ ] Implement `import` — read CSV and encrypt + store each entry
- [ ] Add colored terminal output
- [ ] Write tests:
  - [ ] Encrypt then decrypt returns original password
  - [ ] Add then get returns correct credential
  - [ ] Wrong master password is rejected
  - [ ] Delete actually removes the entry
  - [ ] Generate produces password of correct length

---

## Project Structure

```
password_manager/
  Cargo.toml
  README.md
  src/
    main.rs       # CLI entry point, clap setup
    cli.rs        # command enum and parsing
    storage.rs    # read/write vault JSON file
    crypto.rs     # encryption, decryption, hashing
    models.rs     # Credential and Vault structs
```

---

## Before Every Commit

```
cargo fmt
cargo clippy
cargo test
```

---

## What This Teaches You for Solana

- **Serialization** — Solana accounts are serialized bytes, same concept as writing structs to JSON
- **Bytes & encryption** — Solana account data is `&[u8]`, you'll be comfortable with byte manipulation
- **Error handling** — Anchor programs use similar `Result` + custom error patterns
- **Project structure** — splitting into modules is how you'll organize Anchor programs
- **Traits** — implement `Display` for `Credential`, create a custom `Encryptable` trait

---

## README Checklist (for GitHub)

- [ ] What it is (one sentence)
- [ ] Screenshot or gif of it working in terminal
- [ ] How to install and run
- [ ] Tech stack / crates used
- [ ] What you learned section
