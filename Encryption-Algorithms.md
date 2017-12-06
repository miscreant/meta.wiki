## AES-SIV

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

**AES-PMAC-SIV** is a parallelizable variant of **AES-SIV**.

More info coming soon!

## STREAM

**STREAM** is a a construction which, when combined with **AES-SIV** or **AES-PMAC-SIV**, provides online/streaming [authenticated encryption] and defends against reordering and truncation attacks. **STREAM** is formally proven to have the properties of a nonce-based online authenticated encryption (nOAE) construction and is described in the paper [Online Authenticated-Encryption and its Nonce-Reuse Misuse-Resistance] (Section 7, p. 18):

![STREAM Diagram](https://miscreant.io/images/stream.svg)

[Online Authenticated-Encryption and its Nonce-Reuse Misuse-Resistance]: https://eprint.iacr.org/2015/189.pdf