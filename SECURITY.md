# Security Policy

Thank you for taking the time to look after Ari media models. If you think you have found a
security problem, I want to hear about it, and I will take it seriously.

## How to report

Please report privately, not in a public issue, discussion, or pull request.

1. Open this repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Tell me what you found, how to reproduce it, and what you think the impact is.

That opens a private conversation between you and me on GitHub. Nobody else can
see it until we decide to publish a fix and an advisory together.

## What is in scope

This repository holds the script that converts upstream NAFNet checkpoints into the Core ML
packages that Ari Helper downloads from this repository's releases. The sensitive parts are:

- the release files themselves (anything that would let a changed or swapped model reach the app)
- `convert.py`, which loads checkpoint files (it uses `torch.load(..., weights_only=True)` so a
  hostile checkpoint cannot run code)

## Supported versions

Only the latest release gets updates.
