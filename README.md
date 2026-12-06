# CryptoGuard Demo

Live demo: https://ahmedaborashed.github.io/CryptoGuard-demo/

CryptoGuard is an educational cybersecurity platform: hybrid encrypted messaging (AES-256-GCM with RSA-OAEP key wrapping), a cryptography lab (Caesar, Vigenere, AES, RSA, SHA-256), SHA-256 data-integrity fingerprints, and a machine-learning phishing URL scanner.

This repository is a **showcase demo**. It contains only the front-end screens, with sample data. Nothing runs: no backend, no database, no model, and no message is encrypted or sent. The Flask application, the trained model and the SQLite layer live in a private repository.

## Screens

- Home
- Register / Login
- Dashboard
- Encryption Lab (with a Caesar cipher result shown)
- Secure Messages (inbox with two sample messages)
- Data Integrity (SHA-256 of a sample value)
- AI URL Scanner (with a sample verdict shown)

Every page links to the others from the bar at the bottom.

## Stack

Python and Flask backend, scikit-learn URL classifier (TF-IDF character n-grams + logistic regression), SQLite, PyCryptodome, and a plain HTML and CSS front end.
