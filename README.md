<div align="center">

# Diffie-Hellman Key Exchange

A Python implementation of the Diffie-Hellman protocol for securely establishing a shared secret over a public channel.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

This repository contains a compact, educational implementation of the Diffie-Hellman key exchange — a foundational method for two parties to agree on a shared cryptographic key over an insecure channel without ever transmitting the key itself. The script uses a fixed 2048-bit prime modulus and generator, and walks through both parties generating private/public keys, exchanging public keys, and independently computing the same shared secret.

<div align="center">

![Diffie-Hellman Explanation](docs/images/diffie-hellman-explanation.png)

</div>

## Features

- Interactive command-line walkthrough of the full key exchange for two parties (A and B).
- 2048-bit prime modulus with generator `g = 2`.
- Modular exponentiation via Python's built-in `pow(base, exp, mod)` — no external dependencies.
- Demonstrates that both parties derive an identical shared secret from exchanged public keys.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python 3 (standard library only) |

## Getting Started

### Prerequisites
- Python 3.x

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/diffie-hellman-key-exchange.git
cd diffie-hellman-key-exchange
python3 src/key_exchange.py
```

Follow the prompts: each party enters a private key, the script prints the matching public key to share, and after public keys are exchanged it computes and displays each party's shared secret. When done correctly, both shared secrets match.

## Project Structure

```
diffie-hellman-key-exchange/
├── src/
│   └── key_exchange.py                  # Interactive key-exchange implementation
├── docs/
│   └── images/
│       └── diffie-hellman-explanation.png  # Diagram of the protocol
├── LICENSE
└── README.md
```

## Security Note

This implementation demonstrates the core principles of Diffie-Hellman. Real-world deployments require additional safeguards such as authenticated key exchange, careful parameter selection, and protection against man-in-the-middle attacks. Use this as a learning reference, not as production cryptography.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
