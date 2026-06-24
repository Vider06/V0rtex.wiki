# Tab — CRYPT

Encryption, decryption, hashing, and classical cipher tools. All operations are local — no data leaves your machine.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **ENCRYPT** | AES-256-GCM file/folder encryption with password |
| **DECRYPT** | Decrypt `.soc_enc` files |
| **INSPECT** | Inspect a `.soc_enc` file: verify magic, show algorithm, salt, estimated size |
| **HASH** | Compute hashes of text or files (MD5, SHA-1, SHA-256, SHA-512, SHA-3, BLAKE2) |
| **VIGENERE** | Encode and decode Vigenère cipher with configurable key |

---

## ENCRYPT / DECRYPT

V0RTEX CRYPT uses **AES-256-GCM** as the primary encryption algorithm:

| Parameter | Value |
|-----------|-------|
| Algorithm | AES-256-GCM (authenticated encryption) |
| Key derivation | PBKDF2-HMAC-SHA256 · 600,000 iterations |
| Salt | 16 bytes random per file |
| Nonce | 12 bytes random per file |
| Output extension | `.soc_enc` |
| Magic header | `SOCENC\x01\x00` |

**Fallback:** If the `cryptography` library is not available, V0RTEX falls back to a XOR keystream cipher (SHA-256 based). The algorithm used is stored in the encrypted file header so decryption is always automatic.

### Encrypting

1. Select a file or folder
2. Enter a password
3. Click **ENCRYPT** — the output is written alongside the original with a `.soc_enc` extension

### Decrypting

1. Select a `.soc_enc` file
2. Enter the original password
3. Click **DECRYPT** — the original file is restored

> **Warning:** There is no password recovery. If you forget the password, the file is unrecoverable.

---

## HASH

Compute hashes of:

- **Text input** — type or paste any text
- **Files** — browse to any file on disk

Supported algorithms: MD5, SHA-1, SHA-256, SHA-512, SHA-3-256, BLAKE2b, BLAKE2s.

---

## VIGENERE

Classical Vigenère cipher encoder and decoder with configurable key. Useful for quick encoding of strings during CTF work or for understanding obfuscated strings that use simple substitution.

---

## Tips

- Use **INSPECT** before decrypting to verify the file is a genuine V0RTEX `.soc_enc` file and check which algorithm was used.
- For folder encryption, V0RTEX processes each file individually — the folder structure is preserved.
- **HASH** is a quick alternative to LOOK → HASH when you just need a hash without a full file lookup.
