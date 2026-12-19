# Signet code scan

This repository holds one thing: the GitHub Actions workflow that runs the code scan of [NadiAI Signet](https://signet.nadiai.ai) in a customer's own repository. It is public so that anyone who runs it can read it first.

The workflow is [`.github/workflows/scan.yml`](.github/workflows/scan.yml). It is short. Read it.

## What the scan does

1. Checks out the repository that called it, on the runner GitHub gives that repository.
2. Downloads the scanner, `signet-cbom`, and checks its SHA-256 before installing it.
3. Reads the code and writes one file: a CycloneDX cryptography bill of materials (a CBOM). It lists the cryptography found: algorithm names, with the file path and line number where each was found.
4. Keeps that file as a build artifact of the run, named `signet-cbom`.
5. Uploads that same file to Signet.

The scanner knows Node's and Python's own cryptography, the common token libraries, and a list of libraries whose imported objects are the algorithm (for example `ed25519.sign(...)` from `@noble/curves`). That list is [`LIBRARIES.md`](LIBRARIES.md), with the documentation each entry was read from. A library that is not on it is not seen when it is called directly, and every scan says so in Signet.

## What it never does

- It never uploads source code. The one file that leaves the runner holds names, paths and line numbers, and no line of code.
- It never writes to the repository. It has no permission to.
- It never uses a secret. The workflow declares none, so a caller cannot pass it one.
- It never runs anything that is not pinned. GitHub's three actions are pinned by commit. `signet-cbom` is pinned by version and SHA-256. Every package `signet-cbom` installs from PyPI is pinned by SHA-256.

## The file you add

Signet gives you this file for your repository. You add it once, as `.github/workflows/signet-cbom.yml`:

```yaml
name: signet-cbom
on:
  push:
    branches:
      - 'main'
  schedule:
    - cron: '17 3 * * *'
  workflow_dispatch:
permissions: {}
jobs:
  cbom:
    permissions:
      contents: read
      id-token: write
    uses: nadiai-inc/signet-scan/.github/workflows/scan.yml@v1
    with:
      connection: 00000000-0000-0000-0000-000000000000
```

`connection` is the id of your connection in Signet. It is not a secret. It only says where the upload goes.

## The permissions

Your file gives the scan two permissions and nothing else:

- `contents: read`: to read the code.
- `id-token: write`: to ask GitHub for a short-lived OpenID Connect token. The token says which repository, branch and run this is. GitHub signs it. Signet checks that signature before it accepts an upload, which is why no secret is needed.

A workflow that is called can never have more permissions than the file that calls it gives. Your file passes no secrets. Do not add `secrets: inherit` to it; the scan does not need it and Signet's file never has it.

## How to read what was sent

Open the run in the Actions tab of your repository. Under Artifacts, download `signet-cbom`. It holds `signet-cbom.json`, the exact file that was uploaded.

## How updates reach you

You choose one of two ways in Signet.

**Follow Signet's releases.** Your file calls `...scan.yml@v1`. NadiAI moves the tag `v1` to each new release. You change nothing in your repository.

**Fixed version.** Your file calls `...scan.yml@<full commit SHA> # v1.0.0`. Nothing changes until you change that one line. Signet shows "Update available" with the new line when a newer release exists.

To pin to a commit yourself, take the commit of a release tag from the [tags of this repository](../../tags) and put the full 40-character SHA after the `@`. Signet also shows the finished line for the newest release when you choose "Fixed version" there.

### What `v1` may and may not change

`v1` moves only to a release that asks nothing new of you:

- the same two permissions,
- the same inputs,
- the same one uploaded file.

A change to any of those is `v2`. `v1` never moves to it. You would have to change the line in your file yourself, and Signet would show you the new line and say what changed.

Every release is also an immutable tag, such as `v1.0.0`, with an entry in [CHANGELOG.md](CHANGELOG.md) that says what changed in plain words.

## If your organization allows only selected actions

If your GitHub organization allows only selected actions and reusable workflows, the run does not start until these are allowed:

```
nadiai-inc/signet-scan/.github/workflows/scan.yml@*
actions/checkout@*
actions/setup-python@*
actions/upload-artifact@*
```

## How a release is made

`scan.yml` is not written by hand here. NadiAI generates it from Signet's own code, where a test holds the SHA-256 of every released `scan.yml`. A release is: the generated file with its new pins, a pull request here, an immutable tag `v1.x.y`, and then `v1` moved to that tag. The branch `main` takes changes only by pull request, and the tags are protected.

## Where to report a problem

- Something wrong with a scan or its results: support@nadiai.ai, or the person at NadiAI you work with.
- A security problem: see [SECURITY.md](SECURITY.md). Please do not open a public issue for it.
