# Source Snapshot

This repository packages the `ps2` IP as `ip-000009` for catalog review.

The source baseline is the `20250627` tapeout project code. The RTL in this
repository should be treated as a project source snapshot rather than an
automatically synchronized mirror of upstream `main`.

Observed upstream context from the local `new_ip/ps2` checkout:

- Repository: `https://github.com/oscc-ip/ps2`
- Branch: `main`
- Commit: `c9f09af9ab36310c828d6235d81bf95c9afc8c8d`
- Commit date: `2024-09-09 20:04:29 +0800`
- Commit subject: `chore: add regfile include path in the Makefile`

The packaged RTL also includes local common support modules required to
compile and simulate the IP standalone for catalog review.
