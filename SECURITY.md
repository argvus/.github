# Security Policy

## Reporting a vulnerability

Please do not open public issues for security vulnerabilities. Use GitHub
Security Advisories or contact the ARGVUS maintainers privately.

Include the affected version, reproduction steps, impact and any suggested
mitigation. Only the latest tagged release is actively supported.

## Package integrity and signing

ARGVUS packages are tested, built and signed by OrbitBits.

1. In each ARGVUS repository, the release workflow in GitHub Actions runs the project's validation (tests and lint, for example `cargo fmt`, `cargo clippy -D warnings` and `cargo test` for Rust code) and builds the Arch Linux package with `makepkg`. The ARGVUS repositories hold no signing key.
2. The OrbitBits packaging pipeline (`orbitbits/packaging`) accepts the publication only from authorized ARGVUS repositories, downloads the package built by that workflow run, signs the packages and the repository database with the OrbitBits Release Signing Key, and publishes them at https://packages.orbitbits.com/arch (pacman repository `[orbitbits]`). The pipeline refuses to sign if the key does not have the expected fingerprint.

### OrbitBits public key

- Repository: https://github.com/orbitbits/pubkey
- Key file: https://packages.orbitbits.com/keys/orbitbits.gpg
- Fingerprint: `DE28 149E 82A4 6E51 82C4  2E71 6FC4 9061 3020 3368`

### Verifying the key

After importing the key, check its fingerprint:

```sh
pacman-key --finger DE28149E82A46E5182C42E716FC4906130203368
```

The repository file sets `SigLevel = Required`, so pacman refuses packages that are unsigned or whose signature does not come from a trusted key. For the full setup, see the [installation guide](https://argvus.orbitbits.com/docs/getting-started/installation/install/).

### Previous ARGVUS key

The old ARGVUS key at https://github.com/argvus/pubkey (fingerprint `D184 1B51 1196 2DF1 EA31  249F 3B2A 7830 46E0 6762`) is discontinued. It no longer signs new packages; it only verifies older packages and releases.
