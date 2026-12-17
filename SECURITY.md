# Security

## Reporting a problem

If you find a security problem in this workflow, or in anything it downloads or uploads, write to security@nadiai.ai. Please do not open a public issue or pull request for it.

Say what you found, how to see it, and which release or commit it is in.

## What this workflow can reach

- It reads the repository that calls it. It cannot write to it.
- It gets a short-lived OpenID Connect token from GitHub for the run. The token is sent to Signet with the upload and to nowhere else, and is masked in the run's log.
- It declares no secrets, so a caller cannot pass it one.
- It uploads one file, which is also kept as a build artifact of the run.

## What is pinned

- GitHub's actions, by commit SHA.
- `signet-cbom`, by version and SHA-256, checked before it is installed.
- Every package `signet-cbom` installs from PyPI, by SHA-256.

## Releases

Release tags (`v1.0.0` and so on) are never moved or deleted. `v1` is the only tag that moves, and only to a release that keeps the same permissions, the same inputs and the same one uploaded file.
