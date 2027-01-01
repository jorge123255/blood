# std.crypto

> [!WARNING]
> **`std.crypto` is early pre-alpha and unaudited. Do not use it in production.** APIs will change.
> The automated checks below are not an independent audit.

## Using an audited native library

`std.crypto` is plain functions and types. There is no service to provide, so you can't swap its
implementation. To use an audited library such as AWS-LC or libsodium, bind it in your own package
with an `extern service` and an `ffi` block. [`pkg/bls`](../../pkg/bls/) (`blst`) and
[`pkg/secp256k1`](../../pkg/secp256k1/) (`libsecp256k1`) show the pattern; their Blood bindings are
unaudited too.

## Not for security

- **`md5` and `sha1`** have broken collision resistance and exist only for older formats and
  protocols that require them. Use `sha256` or `hmac_sha256` instead.
- **`pbkdf2_hmac_sha1`** (`pbkdf2_hmac_sha1_into`) is legacy/migration-only for older formats and
  existing hashes. Prefer `argon2id` for new passwords, or `pbkdf2_hmac_sha256` when PBKDF2 is
  required.
- **Raw AES modes** (`AesKey.encrypt_ecb` / `decrypt_ecb`, `AesKey.encrypt_cbc` / `decrypt_cbc`,
  `AesCtr`) encrypt without authenticating: anyone can change the ciphertext unnoticed, and ECB
  shows which blocks repeat. They exist for formats that fix the mode (CENC and HLS media, older
  file formats). Use `AesGcmKey` or `chacha20_poly1305_seal` for anything new.
- **`std.rand.Rng`** is a seeded, predictable generator. Take keys and other secrets from
  `std.sys.Random`, and follow each algorithm's own rules for nonces.

## What CI checks

| Check | What it does | Limits |
| --- | --- | --- |
| BINSEC/Rel | Looks for secret-dependent branches and memory addresses in the compiled code | Linux baseline `x86-64` (SSE2), `BLOOD_LTO=off`, hardware acceleration off, fixed public lengths |
| `ctgrind` | Runs the code under Valgrind with secrets marked | Linux `x86-64`, only the inputs it runs; `arm64` gets a static `udiv`/`sdiv` check |
| Wycheproof | Compares results with known test vectors | Skips cases with unsupported parameters |

[`pkg/tls/README.md`](../../pkg/tls/README.md#ci-verification-coverage) has the exact counts and gaps.

- **Argon2** is in none of these checks. It has unit tests, including the RFC 9106 vectors.
- **PBKDF2 and scrypt** (`pbkdf2_hmac_sha{1,256,512}`, `pbkdf2_hmac_sha{1,256,512}_into`,
  `scrypt`, `scrypt_into`) are in none of BINSEC/Rel, `ctgrind`, or Wycheproof CI checks yet. They
  have unit tests with RFC/standard vectors (RFC 6070, RFC 7914), and `scrypt` uses
  password-dependent `ROMix` memory indexing.
- **Raw AES block, CBC and CTR** (`AesKey`, `AesCtr`; AES-128 and AES-256) are in all three
  checks, each with limits:
  - **BINSEC/Rel** covers key setup, `encrypt_ecb`, `decrypt_ecb`, `encrypt_cbc`, `decrypt_cbc`
    and `AesCtr.xor` on the bit-sliced core, with the key and the data secret, the CBC IV and the
    CTR counter block public, and the length fixed (32 bytes, 33 for CTR). It checks timing only,
    not that `AesKey.wipe` erases the key.
  - **`ctgrind`** suite `aes_raw_modes` covers the same operations plus `wipe` and `is_wiped`, up
    to 4,113 bytes. Key setup always runs the bit-sliced core. Encryption, CTR and block
    decryption run the AES instructions when the CPU has them, and on such a CPU their bit-sliced
    path is not in the `ctgrind` run; a harness built with `BLOOD_CPU=-mno-aes` runs it instead.
  - **Wycheproof** covers CBC (`aes_cbc_pkcs5`, `a128cbc_hs256`, `a256cbc_hs512`), single blocks
    in both directions (`aes_wrap`), and `AesCtr` against the AES-GCM vectors that have a 96-bit
    IV. Padding, the RFC 7518 layout around HMAC and the RFC 3394 key wrap are test code in the
    tool, not `std`. The pinned vectors have no plain ECB or CTR file, and AES-192 cases are
    skipped.
  - **Not checked for timing by any tool:** the ARMv8 AES path in every mode (encryption, CTR
    and `try_crypto_aes_ecb_decrypt`), 256-bit VAES, and the bit-sliced modes compiled for AVX2.
    The AES-NI paths, block decryption included, are checked only by `ctgrind`.
  - **Run so far:** by hand on one Linux `x86-64` machine with AES-NI and AVX2, with block
    decryption on the AES instructions; not in CI. All three passed. `ctgrind` passed twice: the
    normal run, where ECB and CBC in both directions and CTR ran on AES-NI, and a harness built
    for SSE2 with `BLOOD_CPU=-mno-aes`, where they ran on the bit-sliced core. BINSEC ran from
    the pinned image's files without Docker and latches the CPU probe to the software path.
    Wycheproof decrypted its CBC and key-wrap vectors on AES-NI.
  They also have unit tests with the FIPS 197 and SP 800-38A vectors and with ciphertexts from
  OpenSSL.
- **Erasing secrets** has limits. Runtime traps skip `defer`, so a wipe in a `defer` does not run
  after a trap. Copies can also remain in registers, spill slots or a caller's stack.
- **`--dev` builds:** never use real secrets. The direct `--dev` backends compile `black_box` to a
  plain copy, and neither constant-time check covers them.
