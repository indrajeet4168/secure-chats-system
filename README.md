# SecureChat Pro

SecureChat Pro is an academic, end‑to‑end encrypted messaging system that demonstrates authenticated key exchange, authenticated encryption, digital signatures, and real‑time messaging. All cryptographic operations run **client‑side**; the server acts only as an untrusted relay.

---

## Table of Contents
- [Features](#features)
- [Architecture](#architecture)
- [Setup & Development](#setup--development)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [Security Considerations](#security-considerations)
- [Future Work](#future-work)
- [License](#license)

---

## Features
- **Authenticated key exchange** using X25519 (ECDH) with Ed25519 signatures.
- **Authenticated encryption** with AES‑256‑GCM (96‑bit random nonce).
- **Key derivation** via HKDF‑SHA256, separate keys per direction.
- **Real‑time chat** powered by Socket.IO.
- **Security dashboard** visualising events, replay attacks, tampering attempts.
- **Educational labs**: a finite‑field DH demo (insecure) and a full‑crypto lab.
- **Dockerized deployment** for easy local testing.

---

## Architecture
See the detailed diagram in `docs/architecture.md`.

---

## Setup & Development
```bash
# Clone repository (if applicable) and change to project root
cd C:\Users\Admin\OneDrive\Desktop\chat

# Backend setup
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
flask db upgrade  # apply migrations

# Frontend setup
cd ..\frontend
npm install
npm run dev  # starts Vite dev server on http://localhost:5173
```

The backend runs on `http://localhost:5000`.

---

## Running the Application
1. Start the backend:
   ```bash
   cd backend
   .venv\Scripts\activate
   flask run
   ```
2. In a separate terminal, start the frontend dev server as shown above.
3. Open two browser windows (or incognito) and register two users (e.g., Alice and Bob).
4. Open the **Chat** page, select the other user, and observe the key‑exchange flow.
5. Use the **Security Lab** page to explore attacks and see the dashboard update.

---

## Testing
- **Backend unit tests**: `cd backend && .venv\Scripts\activate && pytest`
- **Frontend unit tests**: `cd frontend && npm run test`
- **E2E tests** (Cypress): `cd frontend && npx cypress run`

---

## Security Considerations
- The server never sees plaintext messages, private keys, or shared secrets.
- AES‑GCM nonces are randomly generated per message and never reused.
- All signatures are verified before accepting any key‑exchange data.
- Passwords are hashed with Argon2id on the server.
- CSRF protection, rate limiting, and secure cookies are enforced.
- **Important**: This is a prototype; it is **not** ready for production deployment without an independent security audit.

---

## Future Work
- Implement a ratcheting protocol (e.g., Signal Double Ratchet) for perfect forward secrecy.
- Add end‑to‑end encrypted file sharing with streaming support.
- Harden the UI for accessibility and internationalisation.
- Deploy to cloud providers with TLS termination and secrets management.

---

## License
MIT License – see `LICENSE` for details.
