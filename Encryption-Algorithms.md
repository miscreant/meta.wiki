## AES-SIV

**AES-SIV** is an authenticated mode of AES which provides [[nonce reuse misuse resistance]]. Described in [RFC 5297], it combines the [AES-CTR] ([NIST SP 800-38A]) mode of encryption with the [AES-CMAC] ([NIST SP 800-38B]) function for integrity. It was originally defined in the paper [Deterministic Authenticated-Encryption: A Provable-Security Treatment of the Key-Wrap Problem].

[RFC 5297]: https://tools.ietf.org/html/rfc5297
[AES-CTR]: https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Counter_.28CTR.29
[AES-CMAC]: https://en.wikipedia.org/wiki/One-key_MAC
[NIST SP 800-38A]: https://dx.doi.org/10.6028/NIST.SP.800-38A
[NIST SP 800-38B]: https://dx.doi.org/10.6028/NIST.SP.800-38B
[Deterministic Authenticated-Encryption: A Provable-Security Treatment of the Key-Wrap Problem]: http://web.cs.ucdavis.edu/~rogaway/papers/keywrap.pdf

This section provides a more in-depth exploration of how the **AES-SIV** function operates.

### Encryption

<img src="https://miscreant.io/images/siv-encrypt.svg" width="410px" height="300px">

#### Inputs:

* **AES-CMAC** and **AES-CTR** *keys*: *K<sub>1</sub>* and *K<sub>2</sub>*
* Zero or more message *headers*: *H<sub>1</sub>* through *H<sub>m</sub>*
* Plaintext *message*: *M*

#### Outputs:

* Initialization vector: *IV*
* *Ciphertext* message: *C*

#### Description:

**AES-SIV** first computes **AES-CMAC** on the message headers *H<sub>1</sub>* through *H<sub>m</sub>* and messages under *K<sub>1</sub>*, computing a *synthetic IV* (SIV). This IV is used to perform **AES-CTR** encryption under *K<sub>2</sub>*

### Decryption

<img src="https://miscreant.io/images/siv-decrypt.svg" width="410px" height="368px">

#### Inputs:

* **AES-CMAC** and **AES-CTR** *keys*: *K<sub>1</sub>* and *K<sub>2</sub>*
* Zero or more message *headers*: *H<sub>1</sub>* through *H<sub>m</sub>*
* Initialization vector: *IV*
* *Ciphertext* message: *C*

#### Outputs:

* Plaintext *message*: *M*

#### Description:

To decrypt a message, **AES-SIV** first performs an **AES-CTR** decryption of the message under the provided synthetic IV. The message headers *H<sub>1</sub>* through *H<sub>m</sub>* and candidate decryption message are
then authenticated by **AES-CMAC**. If the computed `IV’` does not match the original one supplied, the decryption operation is aborted. Otherwise, we've authenticated the original plaintext and can return it.

## AES-PMAC-SIV

**AES-PMAC-SIV** is a fully parallelizable variant of **AES-SIV** which substitutes the [AES-PMAC] function for integrity, providing effectively identical security properties as the original construction, but much better performance on systems which provide parallel hardware implementations of AES, namely Intel/AMD CPUs.

Though it has not yet been described by a standards body and it is only presently available in Miscreant libraries, **AES-PMAC-SIV** is a compelling algorithm which retains all of the original security properties of **AES-SIV** according to [Phil Rogaway], the cryptographer who originally designed the **AES-SIV**, **AES-CMAC**, and **AES-PMAC** algorithms:

> The proof in the SIV paper uses generic properties of the SIV construction: you can stick in any provably-sound PRF. Quantitative results will depend on the quality of the PRF, but in the case of CMAC and PMAC, the ‘basic’ bounds are the same (within a small constant). I remember there being somewhat improved bounds for PMAC, like [Nandi, Mandal 2007], but by the time you throw in CTR, it probably doesn’t help. So, yes, effectively equivalent, as far as I know.

[AES-PMAC]: http://web.cs.ucdavis.edu/~rogaway/ocb/pmac-bak.htm
[Phil Rogaway]: https://en.wikipedia.org/wiki/Phillip_Rogaway

## STREAM

**STREAM** is a a construction which, when combined with **AES-SIV** or **AES-PMAC-SIV**, provides online/streaming [authenticated encryption] and defends against reordering and truncation attacks. **STREAM** is formally proven to have the properties of a nonce-based online authenticated encryption (nOAE) construction and is described in the paper [Online Authenticated-Encryption and its Nonce-Reuse Misuse-Resistance] (Section 7, p. 18):

![STREAM Diagram](https://miscreant.io/images/stream.svg)

[Online Authenticated-Encryption and its Nonce-Reuse Misuse-Resistance]: https://eprint.iacr.org/2015/189.pdf