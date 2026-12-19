# Changelog

Every release of the scan, newest first. Each is an immutable tag. `v1` is the one tag that moves: it names the newest release that asks nothing new of a repository that calls it.

## v1.0.4 (2026-12-18)

Runs signet-cbom 0.1.3. The scan now sees a call made directly on a library's own object, for example ed25519.sign(...) from @noble/curves, ml_dsa65.sign(...) from @noble/post-quantum or oqs.Signature("ML-DSA-65"): 12 libraries, listed in LIBRARIES.md with the documentation each entry was read from. A call counts only when the object is imported from the listed package in the same file; a name alone is never a hit, and a library that is not on the list is not seen when it is called directly. A repository that uses one of these libraries may show findings it did not show before; nothing in the repository changed. In scan.yml the release name, the package's file name and SHA-256, and the dependency list's file name and SHA-256 changed; the list holds the same packages at the same versions. Every step, every action pin, the permissions and the inputs are the same, so this asks nothing new of a repository and stays under v1.

Runs signet-cbom 0.1.3. SHA-256 of `.github/workflows/scan.yml`: `7cc4f5d304d9c886f39cdeb9c84a52c36dd1c2bfe7595319be9dbfaf54d45686`.

## v1.0.3 (2026-12-18)

Runs signet-cbom 0.1.2. A setting with a default written in the code (for example process.env.KEY_ALG || 'ed25519', or os.environ.get('KEY_ALG', 'ed25519')) now keeps the default as the algorithm and is recorded as read from a setting; before, the algorithm was dropped. In scan.yml the release name, the package's file name and SHA-256, and the dependency list's file name and SHA-256 changed; the list holds the same packages at the same versions. Every step, every action pin, the permissions and the inputs are the same, so this asks nothing new of a repository and stays under v1.

Runs signet-cbom 0.1.2. SHA-256 of `.github/workflows/scan.yml`: `81155ae77a0fb43d816d401bdf8d16d47de4e3dadb1bde72a9e08c90b25024df`.

## v1.0.2 (2026-12-17)

Corrects the changelog entry of v1.0.1. In scan.yml only the release name it carries and prints changed; every step and every pin is the same.

Runs signet-cbom 0.1.1. SHA-256 of `.github/workflows/scan.yml`: `02295be03b07bee590651bcd9c672cb3227dc88ab296486744c0b45fc87cf697`.

## v1.0.1 (2026-12-17)

README wording only: where to find the finished line for a fixed version. In scan.yml only the release name it carries and prints changed; every step and every pin is the same. As first published under this tag, this entry gave the SHA-256 of v1.0.0 and said the file was unchanged byte for byte; both were wrong and v1.0.2 corrects them. v1 never pointed at this release.

Runs signet-cbom 0.1.1. SHA-256 of `.github/workflows/scan.yml`: `62da942432688378d9d2cd692f892b751c9278375ee43b24a8ff053b04c7a180`.

## v1.0.0 (2026-12-17)

First release. The scan that connected repositories ran from their own workflow file now lives here as a reusable workflow, with the same steps and the same pins. A repository adds one short file once and calls it.

Runs signet-cbom 0.1.1. SHA-256 of `.github/workflows/scan.yml`: `cd26d8a88a41adeb16167f3be78b2047c091e68dd41e63495fe00392faaacb83`.
