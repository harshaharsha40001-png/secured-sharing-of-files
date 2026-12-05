# secured-sharing-of-files
SecureShare is a client-side encrypted file-sharing app using a FastAPI/SQLite backend and browser Web Crypto API. All key generation and AES-256-GCM file encryption happen locally in the browser, while RSA-OAEP-3072 key wraps and PBKDF2-protected vaults keep passwords and plaintext off the server.
