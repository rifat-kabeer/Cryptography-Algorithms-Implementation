# Cryptography Algorithms Implementation

This project demonstrates implementations of popular cryptography algorithms using Python and the `cryptography` library.

## Features

- AES encryption and decryption using CBC mode with PKCS7 padding.
- RSA public/private key generation, encryption, and decryption.
- Combined AES + RSA hybrid encryption example:
  - AES key encrypts the message.
  - RSA encrypts the AES key for secure transmission.

## Requirements

- Python 3.6 or higher
- `cryptography` library (install via `pip install cryptography`)

## Usage

Run the Python scripts and follow the prompts to encrypt and decrypt messages.

```bash
python aes.py
python rsa.py
python aes_rsa_combined.py
Files
aes.py — AES encryption and decryption implementation

rsa.py — RSA encryption and decryption implementation

aes_rsa_combined.py — Hybrid AES + RSA encryption and decryption

Author
Rifat Kabeer

License
This project is licensed under the MIT License.