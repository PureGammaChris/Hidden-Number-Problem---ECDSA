# attack-on-ecdsa

Educational Rust crate demonstrating classical attacks against ECDSA
when cryptographic assumptions are violated (e.g. nonce reuse).

## ⚠️ Disclaimer
This crate is for educational and research purposes only.
Do NOT use in production systems.

## Protect sensitive information

Never post private keys, recovery phrases, wallet backups, or credentials in
issues, pull requests, or commits. Screenshots, logs, and crash reports can
also contain sensitive information. Do not share anyone else's data.

If you expose a secret, treat it as compromised. Deleting a post or commit
cannot recall copies. Follow your wallet or service provider's official
recovery guidance. If the data belongs to someone else, notify the owner
through a trusted private channel without repeating the secret.

## Features
- ECDSA key generation
- Signature simulation
- Private key recovery attacks

## Example

'''rust 
use attack_on_ecdsa::break_ecdsa::recover_private_key;
