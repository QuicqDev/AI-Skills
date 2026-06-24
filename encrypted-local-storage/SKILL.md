---
name: encrypted-local-storage
description: Encrypted local storage guidance for desktop AI assistants that currently persist plain files and may migrate to SQLite later. Use when designing or implementing encrypted file formats, key management, OS keychain integration, atomic writes, migrations, corruption recovery, local privacy, or secure storage for memory, scheduler state, connector config, and tokens.
---

# Encrypted Local Storage

## Overview

Use this skill to store local assistant state safely while preserving a path from encrypted files to a database. Favor boring, audited cryptography libraries and explicit migration metadata.

## Storage Principles

- Encrypt at rest before writing user memories, connector state, task history, or cached sensitive data.
- Store encryption keys in OS-backed secure storage when available: Keychain on macOS, Credential Manager/DPAPI on Windows, Secret Service/KWallet where appropriate on Linux.
- Keep file contents self-describing enough to migrate: schema version, record type, created time, and encryption metadata.
- Use atomic writes: write temp file, fsync where practical, then rename.
- Never log plaintext secrets or decrypted memory content.
- Assume local files can be copied, corrupted, partially written, or read by backup tools.

## File Format Shape

Use an unencrypted envelope only for non-sensitive routing metadata:

```json
{
  "format": "assistant-encrypted-record",
  "version": 1,
  "algorithm": "xchacha20poly1305|aes-256-gcm",
  "key_id": "local-key-v1",
  "nonce": "base64",
  "ciphertext": "base64"
}
```

Put sensitive fields inside the ciphertext.

## Data Categories

- **Memories**: encrypted records, minimal plaintext filenames, deletion supported.
- **Scheduler state**: encrypted task definitions if they include private queries or connector scopes.
- **Connector config**: tokens in OS keychain; non-secret metadata encrypted if it reveals organization content.
- **Logs**: redacted by default; separate debug bundles with explicit user action.
- **Cache**: bounded lifetime and safe to delete.

## Migration Path

Design files so they can be imported into SQLite later:

1. Keep stable ids per record.
2. Keep schema versions inside decrypted payloads.
3. Avoid deriving meaning from directory layout only.
4. Provide a one-way migration with backups.
5. Keep rollback or recovery behavior explicit.

## Verification

- Test round-trip encrypt/decrypt.
- Test wrong key, corrupted ciphertext, truncated file, and unsupported version.
- Test concurrent writes or locking if multiple processes can touch storage.
- Test migration with real-looking fixtures.
- Confirm no plaintext memory appears in logs, filenames, or crash output.

## Final Response

Report where data is stored, how it is encrypted, where keys live, how writes are made safe, and how the format migrates.
