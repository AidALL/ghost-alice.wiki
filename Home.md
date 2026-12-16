[🇺🇸 English](Home) | [🇰🇷 한국어](홈)

This wiki covers Ghost-ALICE on `main`. It explains how you can correct the course of work and what the response model, host and Core each do.

[Website](https://aidall.github.io/ghost-alice/) · [Documentation](https://github.com/AidALL/ghost-alice/blob/main/docs/README.md) · [Reply delivery and review](Architecture#handoffs-and-stop)

## Read in order

1. [Design Principles](Design-Principles): why the human user's objective is the standard of judgment, and how comparison and feedback correct the work
2. [Verification and Evidence](Verification-and-Evidence): how a result is compared with its reference, and what separates completion from an unresolved result
3. [Focus and Recovery](Focus-and-Recovery): how the response model chooses what to investigate next and corrects work within what the human user's instructions already authorize
4. [Architecture](Architecture): who does what at each handoff, and what Core does at Stop
5. [Addon Authoring](Addon-Authoring): how to package an addon for the Core installer

## Install and operate

The default installer fetches `main`. To install v0.6.4 from its archive or tag, [run the installer with `--local-source`](https://github.com/AidALL/ghost-alice/blob/v0.6.4/docs/getting-started/installation.md#install-from-a-repository-folder-or-release-archive).

- [First installation](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#quick-install) · [Update the installation and local checkout](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#update)
- [Troubleshooting](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/troubleshooting.md)
- [Platform entrypoints, including Windows install.cmd](https://github.com/AidALL/ghost-alice/blob/main/docs/policies/installer-platform-compatibility-matrix.md)
- [Uninstall](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/uninstall.md)
- [Runtime gates](https://github.com/AidALL/ghost-alice/blob/main/docs/policies/session-gate-matrix.md)
- [Skills](https://github.com/AidALL/ghost-alice/blob/main/docs/reference/skills.md)
