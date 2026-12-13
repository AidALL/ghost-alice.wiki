[🇺🇸 English](Home) | [🇰🇷 한국어](홈)

Ghost-ALICE connects the human user's objective, the work that the human user's instructions authorize, and original evidence. This wiki explains the design of [Core v0.6.4](https://github.com/AidALL/ghost-alice/releases/tag/v0.6.4). Executable instructions, installation and the runtime architecture are maintained with the code in the [source repository](https://github.com/AidALL/ghost-alice).

## Read in order

1. [Design Principles](Design-Principles): why the human user's objective is the standard of judgment, and how comparison and feedback correct the work
2. [Verification and Evidence](Verification-and-Evidence): how a result is compared with its reference, and what separates completion from an unresolved result
3. [Focus and Recovery](Focus-and-Recovery): how the response model chooses what to investigate next and corrects work within what the human user's instructions already authorize
4. [Architecture](Architecture): who does what at each handoff, and what Core does at Stop
5. [Addon Authoring](Addon-Authoring): how to package an addon for the Core installer

## Install and operate

A default installation fetches remote `main`. To install this release exactly, run the installer with `--local-source` in the extracted v0.6.4 archive or a checkout of its tag.

- [First installation](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#quick-install) · [Update the installation and local checkout](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#update)
- [Troubleshooting](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/troubleshooting.md)
- [Platform entrypoints, including Windows install.cmd](https://github.com/AidALL/ghost-alice/blob/main/docs/policies/installer-platform-compatibility-matrix.md)
- [Uninstall](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/uninstall.md)
- [Runtime gates](https://github.com/AidALL/ghost-alice/blob/main/docs/policies/session-gate-matrix.md)
- [Skills](https://github.com/AidALL/ghost-alice/blob/main/docs/reference/skills.md)
