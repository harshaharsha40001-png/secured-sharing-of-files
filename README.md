# SecureShare — client-side encrypted file sharing

Python FastAPI/SQLite storage service with a browser Web Crypto client. This follows the supplied approved synopsis: RSA-OAEP-3072/SHA-256 recipient key wraps, independent AES-256-GCM encryption of file data and metadata, and PBKDF2-HMAC-SHA256 (600,000 rounds) passphrase encryption of each account vault. The browser generates all keys and decrypts files; the backend stores ciphertext, public keys, wrapped keys and encrypted vaults. A randomly generated 256-bit authentication secret from the encrypted vault is verified by the backend with Argon2id; your passphrase and private key are not sent to the server.

## Run locally

Requires Python 3.10+ and a modern browser. In the extracted SecureShare folder:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn secureshare.app:app --host 127.0.0.1 --port 8000
```

Visit http://127.0.0.1:8000 in your browser. Create two accounts (e.g. alice and bob) in separate browser sessions, upload as alice, share with bob, decrypt as bob, revoke access, view audit events. The database and blobs live in `data/`; set `SECURESHARE_DATA` to relocate them. Set `SECURESHARE_HTTPS=1` behind a properly configured HTTPS reverse proxy so cookies use the Secure attribute. NEVER expose the default HTTP server over the internet.

Run automated tests with `pytest -q`. They exercise registration, login, upload, grant, CSRF rejection, revocation and deletion at the API layer. The browser cryptographic workflow should be checked manually in Chrome or Firefox. For hosted use: TLS, strong CSP, rate limits at reverse proxy, backup/restore, monitored storage, key verification and external security review are required.

## Architecture

Browser: RSA-OAEP key pair and 32-byte auth secret at registration. Vault plaintext contains private JWK and auth secret and is AES-GCM encrypted using a passphrase-derived key; encrypted vault is held on server. Registration sends the random auth secret for Argon2id hashing (not the passphrase). Login retrieves vault and decrypts locally; temporary browser memory holds private key and secret, and backend issues an HttpOnly SameSite cookie plus CSRF token. Each file has a fresh AES-GCM DEK and separate 96-bit random IVs for file and encrypted metadata. The owner receives a wrapped DEK; sharing adds another wrapped DEK for a recipient, after they verify their key fingerprint out of band. Recipients download ciphertext and unwrap/decrypt locally. Access checks happen in the API before ciphertext delivery. Audit records are server-side observations, not independently verifiable proofs.

## Honest limitations / threat model

- This is a functional coursework application, NOT a security-audited production service or a promise of absolute zero knowledge. A malicious server that serves modified JavaScript can steal keys and plaintext; pin/trust the delivered client code, use trusted hosting, and consider signed independently distributed clients for a stronger model.
- Public-key lookup is not authenticated. An attacker controlling the server can substitute recipient keys; users must verify a stable fingerprint on a separate trusted channel. Our displayed fingerprint is SHA-256 of the current JSON-serialized public JWK, not an interoperable RFC 7638 JWK thumbprint.
- Revocation blocks *future server downloads*; it cannot retract already obtained ciphertext, DEKs, or downloaded files. Re-encrypting with a new DEK and excluding former recipients is needed for forward access control.
- Metadata besides filename and MIME type (owner, recipient, encrypted size, timestamps, actions) remains visible to the server. AES-GCM verifies integrity, not the identity of who uploaded ciphertext; the backend controls identity and event logs.
- Whole-file in-memory encryption limits files to 25 MiB. Vault and file encryption use different keys. Password loss permanently loses access unless you have a separate secure backup; this version does not support key rotation, password changes or account recovery.
- Login secret can be observed by the server but is random and does not itself decrypt files. A leaked vault permits offline passphrase guessing. Choose a long unique passphrase. Application-level rate limiting and quotas are absent; deploy behind a restrictive reverse proxy only after security review.

## Suggested demonstration

1. Show Alice's plaintext file and encrypted blob on disk (blob should contain no plaintext).
2. Sign in as Bob, share from Alice with fingerprint verification, decrypt as Bob.
3. Revoke Bob, demonstrate API blocks subsequent downloads, then explain why downloaded copies remain.
4. Tamper with the stored blob and observe browser AES-GCM decryption fail.
5. Explain server-hosted JavaScript and public-key-substitution caveats instead of claiming absolute protection.
