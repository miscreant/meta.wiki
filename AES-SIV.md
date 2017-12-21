**AES-SIV** is an authenticated mode of AES which provides [[nonce reuse misuse resistance]]. Described in [RFC 5297], it combines the [AES-CTR] ([NIST SP 800-38A]) mode of encryption with the [AES-CMAC] ([NIST SP 800-38B]) function for integrity. It was originally defined in the paper [Deterministic Authenticated-Encryption: A Provable-Security Treatment of the Key-Wrap Problem].

A parallelized variant of **AES-SIV** is available in the form of the [[AES-PMAC-SIV]] function.

[RFC 5297]: https://tools.ietf.org/html/rfc5297
[AES-CTR]: https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Counter_.28CTR.29
[AES-CMAC]: https://en.wikipedia.org/wiki/One-key_MAC
[NIST SP 800-38A]: https://dx.doi.org/10.6028/NIST.SP.800-38A
[NIST SP 800-38B]: https://dx.doi.org/10.6028/NIST.SP.800-38B
[Deterministic Authenticated-Encryption: A Provable-Security Treatment of the Key-Wrap Problem]: http://web.cs.ucdavis.edu/~rogaway/papers/keywrap.pdf

This section provides a more in-depth exploration of how the **AES-SIV** function operates.

## Encryption

<img src="https://miscreant.io/images/siv-encrypt.svg" width="410px" height="300px">

### Inputs:

* **AES-CMAC** and **AES-CTR** *keys*: *K<sub>1</sub>* and *K<sub>2</sub>*
* Zero or more message *headers*: *H<sub>1</sub>* through *H<sub>m</sub>*
* Plaintext *message*: *M*

### Outputs:

* Initialization vector: *IV*
* *Ciphertext* message: *C*

### Description:

**AES-SIV** first computes **AES-CMAC** on the message headers *H<sub>1</sub>* through *H<sub>m</sub>* and messages under *K<sub>1</sub>*, computing a *synthetic IV* (SIV). This IV is used to perform **AES-CTR** encryption under *K<sub>2</sub>*

## Decryption

<img src="https://miscreant.io/images/siv-decrypt.svg" width="410px" height="368px">

### Inputs:

* **AES-CMAC** and **AES-CTR** *keys*: *K<sub>1</sub>* and *K<sub>2</sub>*
* Zero or more message *headers*: *H<sub>1</sub>* through *H<sub>m</sub>*
* Initialization vector: *IV*
* *Ciphertext* message: *C*

### Outputs:

* Plaintext *message*: *M*

### Description:

To decrypt a message, **AES-SIV** first performs an **AES-CTR** decryption of the message under the provided synthetic IV. The message headers *H<sub>1</sub>* through *H<sub>m</sub>* and candidate decrypted message are
then authenticated by **AES-CMAC**. If the computed `IV’` does not match the original one supplied, the decryption operation is aborted. Otherwise, we've authenticated the original plaintext and can return it.

## See Also

* [[AES-PMAC-SIV]]