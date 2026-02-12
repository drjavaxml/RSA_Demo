# RSA Encryption Interactive Tutorial

A single-page, zero-dependency interactive tutorial that teaches RSA encryption from the ground up. Walk through key generation, encryption/decryption, key formats, and digital signatures — all running entirely in the browser.

## Live Demo

Open `index.html` in any modern browser. No build step, no server, no dependencies.

## Features

### 1. Key Generation (Step-by-Step)
- Choose two prime numbers **p** and **q** (manually or auto-generated at 8–256 bit lengths)
- Compute **n = p x q**, Euler's totient **phi(n)**, public exponent **e**, and private exponent **d**
- **Miller-Rabin primality test** with full detail: witnesses, squarings, and pass/fail per round
- **Extended Euclidean Algorithm** table showing every step of the modular inverse computation, with a detailed explanation of each column (quotient, remainder, coefficients)

### 2. Encryption & Decryption Demo
- Encrypt text or numeric messages using the generated public key
- Automatic **text chunking** for messages that exceed the key size
- **Square-and-multiply** (modular exponentiation) step tables for both encryption and decryption
- Visual flow diagram: **m -> c -> m** with round-trip verification

### 3. Key Format Explainer
- Generates real **PEM-encoded keys** from the tutorial key pair:
  - PKCS#1 RSA Public Key
  - X.509 / SPKI Public Key
  - PKCS#1 RSA Private Key
  - PKCS#8 Private Key
- **ASN.1 structure breakdowns** for each format
- **Visual byte map** of the DER-encoded public key with color-coded tags, lengths, and values
- Explains the relationship between PKCS#1, PKCS#8, X.509/SPKI, PEM, DER, and ASN.1

### 4. Digital Signatures
- **Sign** a message with the private key (s = m^d mod n)
- **Verify** the signature with the public key (m' = s^e mod n)
- **Tamper demo**: modify the message after signing to show that verification fails

## Technical Details

- Pure HTML/CSS/JavaScript — no frameworks or libraries
- Uses the browser's native `BigInt` for arbitrary-precision arithmetic
- Cryptographic randomness via `crypto.getRandomValues()`
- Responsive design with scroll-reveal animations

## Educational Topics Covered

| Topic | Where |
|---|---|
| Prime number generation | Section 1 |
| Miller-Rabin primality testing | Section 1 |
| Modular arithmetic (mod, GCD) | Sections 1–4 |
| Extended Euclidean Algorithm | Section 1 |
| Modular exponentiation (square-and-multiply) | Section 2 |
| RSA encryption / decryption | Section 2 |
| Text-to-number encoding | Section 2 |
| ASN.1 / DER encoding | Section 3 |
| PEM, PKCS#1, PKCS#8, X.509/SPKI formats | Section 3 |
| Digital signatures & verification | Section 4 |
| Tamper detection | Section 4 |

## Usage

```bash
# Clone and open
git clone <repo-url>
open index.html
# or
python3 -m http.server
```

## Browser Support

Any modern browser with `BigInt` support (Chrome 67+, Firefox 68+, Safari 14+, Edge 79+).

## License

MIT
