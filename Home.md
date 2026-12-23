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

Use the installation command below for Claude Code and Codex. For [Aside and Antigravity](https://github.com/AidALL/ghost-alice/blob/main/docs/reference/project-adapters.md), install an adapter in the project you open in the app. Choose tasks to sync in Aside or enable input and reply recording in Antigravity.

Save your work and open a separate terminal. To install or update Core from `main`, copy the command for your system from the [installation page](https://aidall.github.io/ghost-alice/#get-started) and paste it into the terminal.

The installer lists the desktop apps it detects. Type `y` and press Enter to request a normal exit. If an app stays open, the installer asks separately before forcing it to quit. You may lose unsaved work. Answer `n` to cancel installation and leave the remaining apps open. [How the installer closes apps](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#close-programs-before-installation)

- [First installation](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#quick-install) · [Update the installation and local checkout](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md#update)
- [Troubleshooting](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/troubleshooting.md)
- [Platform entrypoints, including Windows install.cmd](https://github.com/AidALL/ghost-alice/blob/main/docs/policies/installer-platform-compatibility-matrix.md)
- [Uninstall](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/uninstall.md)
- [Runtime gates](https://github.com/AidALL/ghost-alice/blob/main/docs/policies/session-gate-matrix.md)
- [Skills](https://github.com/AidALL/ghost-alice/blob/main/docs/reference/skills.md)
