---
name: storybook-setup
description: Use this skill when Storybook is already installed and the user wants it set up for the project, with a working `preview` file and stories for its real components. To write or update the stories of a component, use `/write-stories` instead.
---

Check for a `storybook` dependency in `package.json` or a `.storybook/` directory. If neither exists, use `/storybook-init` for a new installation.

This guide requires Storybook 11.0 or later, including 11.0 prereleases and canary builds (`0.0.0-pr-*`). If an upgrade or repair is needed, explain why. Use `/storybook-upgrade` only with the user's approval, then resume setup.

In the package where Storybook is installed, run `npx storybook skills setup` on its own. The installed CLI prints a Markdown guide tailored to this project. The command itself does not install skills or edit the Storybook configuration.

Read the full guide for the framework-specific details. Configure the preview to match the app's styles and providers, write stories for real components, and verify them against the "Done when" checklist, including passing story tests and type checks.
