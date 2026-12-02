# NemessixPaste OpenSSL Builds

Reproducible, CI-built OpenSSL `libcrypto` shared libraries compiled directly from official [OpenSSL](https://github.com/openssl/openssl) release source tarballs (verified by SHA-256) for [NemessixPaste](https://github.com/DestroyedTeam/NemessixPaste)'s SPAKE2 v3 pairing backend (`OpenSslPakeEcOps`).

## Targets

Each release publishes standalone `libcrypto` binaries for the five desktop targets plus `SHA256SUMS` and GitHub Artifact Build Provenance attestations (SLSA):

- `libcrypto-<version>-macos-arm64.dylib` (`darwin64-arm64-cc`, `minos 11.0`, `@rpath/libcrypto.3.dylib`)
- `libcrypto-<version>-macos-x64.dylib` (`darwin64-x86_64-cc`, `minos 11.0`, `@rpath/libcrypto.3.dylib`)
- `libcrypto-<version>-linux-x64.so` (`linux-x86_64`, Ubuntu 20.04 / glibc 2.31 baseline, `SONAME=libcrypto.so.3`)
- `libcrypto-<version>-linux-arm64.so` (`linux-aarch64`, Ubuntu 20.04 / glibc 2.31 baseline, `SONAME=libcrypto.so.3`)
- `libcrypto-<version>-windows-x64.dll` (`VC-WIN64A`, MSVC x64 + NASM `ecp_nistz256`)

## Verification

Every CI build enforces:

1. Official OpenSSL source tarball SHA-256 verification before compilation.
2. Embedded `OpenSSL <version>` version string in every produced library.
3. Constant-time P-256 assembly (`ecp_nistz256`) compiled and present in every target.
4. Required SPAKE2 low-level symbols exported (`EC_POINT_mul`, `BN_priv_rand_range`, `BN_clear_free`, `EC_POINT_oct2point`).
5. Target ABI invariants (macOS `@rpath/libcrypto.3.dylib`, `minos 11.0`, ad-hoc signature; Linux `SONAME=libcrypto.so.3`).

## License

Build scripts in this repository are licensed under Apache-2.0. The resulting OpenSSL binaries are licensed under the [Apache License 2.0](https://www.openssl.org/source/license.html) by the OpenSSL Project.
