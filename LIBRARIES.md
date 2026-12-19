# Libraries the scan knows by their own objects

signet-cbom 0.1.3, rule file version 2: 12 libraries, 121 names.

Some libraries give you an object that is the algorithm: `ed25519.sign(...)` from `@noble/curves`, `ml_dsa65.sign(...)` from `@noble/post-quantum`. The scan reports such a call only when both hold: the object is imported from the listed package in the same file, and a listed call is made on it. A renamed import and a namespace import are followed. Nothing is followed across files. A name alone is never a hit.

A library that is not on this list is not seen when it is called directly. The coverage statement of every scan says so.

Each entry was read from the package's own documentation, at the version and on the date shown. A name the documentation did not show is not listed.

## `@noble/curves` (JavaScript and TypeScript)

Version read: 2.5.1, on 2026-12-18. Documentation: <https://github.com/paulmillr/noble-curves/blob/main/README.md>, <https://registry.npmjs.org/@noble/curves/latest>, <https://github.com/paulmillr/noble-curves/blob/main/src/ed25519.ts>, <https://github.com/paulmillr/noble-curves/blob/main/src/ed448.ts>, <https://github.com/paulmillr/noble-curves/blob/main/src/nist.ts>.

Any import path of the package counts (2.x: ed25519.js, ed448.js, nist.js, secp256k1.js). schnorr, bls12_381, bn254 and the brainpool curves are not listed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `ed25519` | Ed25519 | signature | classical public-key | keygen, getPublicKey, sign, verify |
| `ed25519ph` | Ed25519 | signature | classical public-key | keygen, getPublicKey, sign, verify |
| `ed25519ctx` | Ed25519 | signature | classical public-key | keygen, getPublicKey, sign, verify |
| `ed448` | Ed448 | signature | classical public-key | keygen, getPublicKey, sign, verify |
| `ed448ph` | Ed448 | signature | classical public-key | keygen, getPublicKey, sign, verify |
| `x25519` | X25519 | key exchange | classical public-key | keygen, getPublicKey, getSharedSecret |
| `x448` | X448 | key exchange | classical public-key | keygen, getPublicKey, getSharedSecret |
| `secp256k1` | ECDSA and ECDH on secp256k1 | signature and key exchange | classical public-key | keygen, getPublicKey, sign, verify, recoverPublicKey, getSharedSecret |
| `p256` | ECDSA and ECDH on P-256 | signature and key exchange | classical public-key | keygen, getPublicKey, sign, verify, recoverPublicKey, getSharedSecret |
| `p384` | ECDSA and ECDH on P-384 | signature and key exchange | classical public-key | keygen, getPublicKey, sign, verify, recoverPublicKey, getSharedSecret |
| `p521` | ECDSA and ECDH on P-521 | signature and key exchange | classical public-key | keygen, getPublicKey, sign, verify, recoverPublicKey, getSharedSecret |

## `@noble/post-quantum` (JavaScript and TypeScript)

Version read: 0.8.0, on 2026-12-18. Documentation: <https://github.com/paulmillr/noble-post-quantum/blob/main/README.md>, <https://registry.npmjs.org/@noble/post-quantum/latest>, <https://github.com/paulmillr/noble-post-quantum/blob/main/src/hybrid.ts>.

An object that combines two algorithms is reported as both algorithms found, never as one combined algorithm. Falcon is not listed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `ml_kem512` | ML-KEM-512 | key exchange | post-quantum | keygen, encapsulate, decapsulate |
| `ml_kem768` | ML-KEM-768 | key exchange | post-quantum | keygen, encapsulate, decapsulate |
| `ml_kem1024` | ML-KEM-1024 | key exchange | post-quantum | keygen, encapsulate, decapsulate |
| `ml_dsa44` | ML-DSA-44 | signature | post-quantum | keygen, sign, verify |
| `ml_dsa65` | ML-DSA-65 | signature | post-quantum | keygen, sign, verify |
| `ml_dsa87` | ML-DSA-87 | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_sha2_128f` | SLH-DSA-SHA2-128f | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_sha2_128s` | SLH-DSA-SHA2-128s | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_sha2_192f` | SLH-DSA-SHA2-192f | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_sha2_192s` | SLH-DSA-SHA2-192s | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_sha2_256f` | SLH-DSA-SHA2-256f | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_sha2_256s` | SLH-DSA-SHA2-256s | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_shake_128f` | SLH-DSA-SHAKE-128f | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_shake_128s` | SLH-DSA-SHAKE-128s | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_shake_192f` | SLH-DSA-SHAKE-192f | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_shake_192s` | SLH-DSA-SHAKE-192s | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_shake_256f` | SLH-DSA-SHAKE-256f | signature | post-quantum | keygen, sign, verify |
| `slh_dsa_shake_256s` | SLH-DSA-SHAKE-256s | signature | post-quantum | keygen, sign, verify |
| `ml_kem768_x25519` | ML-KEM-768 and X25519 | key exchange | post-quantum and classical public-key | keygen, encapsulate, decapsulate |
| `KitchenSink_ml_kem768_x25519` | ML-KEM-768 and X25519 | key exchange | post-quantum and classical public-key | keygen, encapsulate, decapsulate |
| `ml_kem768_p256` | ML-KEM-768 and ECDH on P-256 | key exchange | post-quantum and classical public-key | keygen, encapsulate, decapsulate |
| `QSF_ml_kem768_p256` | ML-KEM-768 and ECDH on P-256 | key exchange | post-quantum and classical public-key | keygen, encapsulate, decapsulate |
| `ml_kem1024_p384` | ML-KEM-1024 and ECDH on P-384 | key exchange | post-quantum and classical public-key | keygen, encapsulate, decapsulate |
| `QSF_ml_kem1024_p384` | ML-KEM-1024 and ECDH on P-384 | key exchange | post-quantum and classical public-key | keygen, encapsulate, decapsulate |

## `@noble/hashes` (JavaScript and TypeScript)

Version read: 2.5.1, on 2026-12-18. Documentation: <https://github.com/paulmillr/noble-hashes/blob/main/README.md>, <https://registry.npmjs.org/@noble/hashes/latest>.

Only sha1 and md5. A hash passed to hmac() is not a call on it and is not reported.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `sha1` | SHA-1 | hash | hash | the name itself, called, create |
| `md5` | MD5 | hash | hash | the name itself, called, create |

## `tweetnacl` (JavaScript and TypeScript)

Version read: 1.0.3, on 2026-12-18. Documentation: <https://github.com/dchest/tweetnacl-js/blob/master/README.md>, <https://registry.npmjs.org/tweetnacl/latest>.

box.after and box.open.after use only a shared key and are not listed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `sign` | Ed25519 | signature | classical public-key | the name itself, called, open, detached, detached.verify, keyPair, keyPair.fromSecretKey, keyPair.fromSeed |
| `box` | X25519 (with XSalsa20-Poly1305) | key exchange | classical public-key | the name itself, called, open, before, keyPair, keyPair.fromSecretKey |
| `scalarMult` | X25519 | key exchange | classical public-key | the name itself, called, base |

## `libsodium-wrappers` and `libsodium-wrappers-sumo` (JavaScript and TypeScript)

Version read: 0.8.4, on 2026-12-18. Documentation: <https://github.com/jedisct1/libsodium.js/blob/master/README.md>, <https://github.com/jedisct1/libsodium.js/tree/master/wrapper/symbols>, <https://registry.npmjs.org/libsodium-wrappers/latest>, <https://doc.libsodium.org/public-key_cryptography/public-key_signatures>, <https://doc.libsodium.org/public-key_cryptography/authenticated_encryption>, <https://doc.libsodium.org/public-key_cryptography/sealed_boxes>, <https://doc.libsodium.org/key_exchange>, <https://doc.libsodium.org/advanced/scalar_multiplication>.

The crypto_box_curve25519xchacha20poly1305_*, crypto_scalarmult_ed25519* and crypto_scalarmult_ristretto255* functions are not listed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `crypto_sign` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_sign_detached` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_sign_open` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_sign_verify_detached` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_sign_keypair` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_sign_seed_keypair` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_sign_final_create` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_sign_final_verify` | Ed25519 | signature | classical public-key | the name itself, called |
| `crypto_box_easy` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_open_easy` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_detached` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_open_detached` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_seal` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_seal_open` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_keypair` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_seed_keypair` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_box_beforenm` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_kx_keypair` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_kx_seed_keypair` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_kx_client_session_keys` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_kx_server_session_keys` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_scalarmult` | X25519 | key exchange | classical public-key | the name itself, called |
| `crypto_scalarmult_base` | X25519 | key exchange | classical public-key | the name itself, called |

## `elliptic` (JavaScript and TypeScript)

Version read: 6.6.1, on 2026-12-18. Documentation: <https://github.com/indutny/elliptic/blob/master/README.md>, <https://registry.npmjs.org/elliptic/latest>.

The hit is where the object is constructed with a curve name; calls on the keys it returns are not followed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `ec` | Elliptic-curve keys (ECDSA, ECDH); the curve is the string given | signature and key exchange | classical public-key | constructed with 'secp256k1', 'p192', 'p224', 'p256', 'p384', 'p521', 'curve25519', 'ed25519' |
| `eddsa` | EdDSA; the curve is the string given | signature | classical public-key | constructed with 'ed25519' |

## `node-forge` (JavaScript and TypeScript)

Version read: 1.4.5, on 2026-12-18. Documentation: <https://github.com/digitalbazaar/forge/blob/main/README.md>, <https://registry.npmjs.org/node-forge/latest>.

Calls on a key object (privateKey.sign, publicKey.encrypt) are not followed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `pki.rsa` | RSA | signature and encryption | classical public-key | generateKeyPair, createKeyPairGenerationState |
| `rsa` | RSA | signature and encryption | classical public-key | generateKeyPair |
| `pki.ed25519` | Ed25519 | signature | classical public-key | generateKeyPair, sign, verify |
| `md.md5` | MD5 | hash | hash | create |
| `md.sha1` | SHA-1 | hash | hash | create |

## `oqs` (Python)

Version read: 0.17.0, on 2026-12-18. Documentation: <https://github.com/open-quantum-safe/liboqs-python/blob/main/README.md>, <https://github.com/open-quantum-safe/liboqs-python/blob/main/examples/sig.py>, <https://github.com/open-quantum-safe/liboqs-python/blob/main/examples/kem.py>, <https://pypi.org/pypi/liboqs-python/json>.

The algorithm is the string given. Where it is not written in the code, no algorithm is assigned. StatefulSignature is not listed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `Signature` | The signature algorithm named by the string given | signature | post-quantum | constructed with the algorithm's name |
| `KeyEncapsulation` | The key encapsulation algorithm named by the string given | key exchange | post-quantum | constructed with the algorithm's name |

## `pqcrypto` (Python)

Version read: 1.0.0, on 2026-12-18. Documentation: <https://github.com/backbone-hq/pqcrypto>, <https://pypi.org/pypi/pqcrypto/json>.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `kem.ml_kem_512` | ML-KEM-512 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.ml_kem_768` | ML-KEM-768 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.ml_kem_1024` | ML-KEM-1024 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.hqc_128` | HQC-128 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.hqc_192` | HQC-192 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.hqc_256` | HQC-256 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_348864` | Classic McEliece 348864 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_348864f` | Classic McEliece 348864f | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_460896` | Classic McEliece 460896 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_460896f` | Classic McEliece 460896f | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_6688128` | Classic McEliece 6688128 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_6688128f` | Classic McEliece 6688128f | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_6960119` | Classic McEliece 6960119 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_6960119f` | Classic McEliece 6960119f | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_8192128` | Classic McEliece 8192128 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.mceliece_8192128f` | Classic McEliece 8192128f | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.sntrup_653` | sntrup653 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.sntrup_761` | sntrup761 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.sntrup_857` | sntrup857 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.sntrup_953` | sntrup953 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.sntrup_1013` | sntrup1013 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `kem.sntrup_1277` | sntrup1277 | key exchange | post-quantum | keygen, encaps, decaps, PublicKey.encaps, SecretKey.decaps |
| `sign.ml_dsa_44` | ML-DSA-44 | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.ml_dsa_65` | ML-DSA-65 | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.ml_dsa_87` | ML-DSA-87 | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_sha2_128s` | SLH-DSA-SHA2-128s | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_sha2_128f` | SLH-DSA-SHA2-128f | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_sha2_192s` | SLH-DSA-SHA2-192s | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_sha2_192f` | SLH-DSA-SHA2-192f | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_sha2_256s` | SLH-DSA-SHA2-256s | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_sha2_256f` | SLH-DSA-SHA2-256f | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_shake_128s` | SLH-DSA-SHAKE-128s | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_shake_128f` | SLH-DSA-SHAKE-128f | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_shake_192s` | SLH-DSA-SHAKE-192s | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_shake_192f` | SLH-DSA-SHAKE-192f | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_shake_256s` | SLH-DSA-SHAKE-256s | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |
| `sign.slh_dsa_shake_256f` | SLH-DSA-SHAKE-256f | signature | post-quantum | keygen, sign, verify, SecretKey.sign, PublicKey.verify |

## `nacl` (Python)

Version read: 1.6.2, on 2026-12-18. Documentation: <https://pynacl.readthedocs.io/en/latest/signing/>, <https://pynacl.readthedocs.io/en/latest/public/>, <https://pypi.org/pypi/PyNaCl/json>.

Calls on a key object (signing_key.sign, box.encrypt) are not followed; the hit is where the key or box is made.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `signing.SigningKey` | Ed25519 | signature | classical public-key | the name itself, called, generate |
| `signing.VerifyKey` | Ed25519 | signature | classical public-key | the name itself, called |
| `public.PrivateKey` | X25519 (Curve25519) | key exchange | classical public-key | the name itself, called, generate |
| `public.PublicKey` | X25519 (Curve25519) | key exchange | classical public-key | the name itself, called |
| `public.Box` | X25519 (Curve25519) | key exchange | classical public-key | the name itself, called |
| `public.SealedBox` | X25519 (Curve25519) | key exchange | classical public-key | the name itself, called |

## `ecdsa` (Python)

Version read: 0.19.2, on 2026-12-18. Documentation: <https://github.com/tlsfuzzer/python-ecdsa/blob/master/README.md>, <https://pypi.org/pypi/ecdsa/json>.

SigningKey.generate() with no curve uses NIST192p, as the documentation says. Calls on a key object are not followed.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `SigningKey` | Elliptic-curve signing key (ECDSA; EdDSA with the Ed25519 or Ed448 curve) | signature | classical public-key | generate, from_string, from_pem |
| `VerifyingKey` | Elliptic-curve verifying key (ECDSA; EdDSA with the Ed25519 or Ed448 curve) | signature | classical public-key | from_string, from_pem |
| `ECDH` | ECDH | key exchange | classical public-key | the name itself, called |

## `Crypto.PublicKey` and `Cryptodome.PublicKey` (Python)

Version read: 4.8.0, on 2026-12-18. Documentation: <https://www.pycryptodome.org/src/public_key/rsa>, <https://www.pycryptodome.org/src/public_key/ecc>, <https://www.pycryptodome.org/src/public_key/dsa>, <https://pypi.org/pypi/pycryptodome/json>.

Cryptodome is the name the same library used as pycryptodomex up to 3.x.

| Name | Algorithm | Kind | Class | Calls |
| --- | --- | --- | --- | --- |
| `RSA` | RSA | signature and encryption | classical public-key | generate, import_key, construct |
| `ECC` | Elliptic-curve key; the curve is the name given | signature and key exchange | classical public-key | generate, construct, import_key |
| `DSA` | DSA | signature | classical public-key | generate, import_key, construct |
