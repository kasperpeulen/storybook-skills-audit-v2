---
name: storybook-upgrade
description: Use this skill when Storybook exists but needs an upgrade.
---

Check the installed Storybook version and the version the user wants. The Storybook skills require 11.0 or later, including 11.0 prereleases and canary builds (`0.0.0-pr-*`). If the user hasn't requested an upgrade, ask before changing dependencies.

Read the [Storybook upgrade guide](https://storybook.js.org/docs/releases/upgrading.md) for the project's package manager, monorepo layout and migration options. Use the upgrade command for an existing installation. `create storybook` is for new installations only.

Upgrade one major version at a time. For example, from Storybook 9 to 11, run `npx storybook@10 upgrade` and then `npx storybook@11 upgrade`. Check the installed version and review the project changes after each step, including any updates to Storybook skills and `skills-lock.json`.
