# Changelog

Every release of the scan, newest first. Each is an immutable tag. `v1` is the one tag that moves: it names the newest release that asks nothing new of a repository that calls it.

## v1.0.1 (2026-12-17)

README wording only: where to find the finished line for a fixed version. The scan itself is unchanged, byte for byte.

Runs signet-cbom 0.1.1. SHA-256 of `.github/workflows/scan.yml`: `cd26d8a88a41adeb16167f3be78b2047c091e68dd41e63495fe00392faaacb83`.

## v1.0.0 (2026-12-17)

First release. The scan that connected repositories ran from their own workflow file now lives here as a reusable workflow, with the same steps and the same pins. A repository adds one short file once and calls it.

Runs signet-cbom 0.1.1. SHA-256 of `.github/workflows/scan.yml`: `cd26d8a88a41adeb16167f3be78b2047c091e68dd41e63495fe00392faaacb83`.
