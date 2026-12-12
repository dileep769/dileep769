# Hi, I’m Dileep Kumar Reddy Kolli

I’m studying Cybersecurity and Data Science at ESAIP in Angers, France. I build small security labs to test how cryptographic protocols behave in working applications.

## Featured project · [QuantumShield](https://github.com/dileep769/dileep)

**How can Bob verify that the file he downloads is the one Alice sent?** I built QuantumShield to follow a file from one browser to another and test what happens if its contents, name or signature change along the way.

[![QuantumShield demo showing a hybrid TLS connection, a verified file download and benchmark results](https://raw.githubusercontent.com/dileep769/dileep/main/docs/preview.gif)](https://github.com/dileep769/dileep/blob/main/docs/QuantumShield-Demo.mp4)

[Watch the 71-second demo](https://github.com/dileep769/dileep/blob/main/docs/QuantumShield-Demo.mp4) · [Explore the code](https://github.com/dileep769/dileep) · [Read the report](https://github.com/dileep769/dileep/blob/main/docs/QuantumShield-Report.pdf)

- **Messaging** — Two local OpenSSL endpoints use TLS 1.3 with hybrid X25519MLKEM768 key exchange and mutual certificate verification.
- **File integrity** — The server verifies an ML-DSA-65 signature, and the recipient’s browser checks the SHA-256 digest before saving the file.
- **Testing** — [19 automated checks passed](https://github.com/dileep769/dileep/blob/main/docs/test-results.txt), including tests for tampering, session expiry and recipient-only downloads.
- **Performance** — I compared hybrid and classical key exchange across [10 local trials](https://github.com/dileep769/dileep/blob/main/docs/demo-benchmark.csv), measuring channel setup, message delivery and signed file transfers.

Both endpoints run on one server that can read the content. The lab demonstrates transport security and file integrity. It does not provide end-to-end encryption between devices.

**Built with** Python · Flask · OpenSSL · SQLite · JavaScript · Web Crypto · Playwright
