---
name: test-stories
description: Run the Storybook story tests of a project, with their accessibility checks.
---

Prerequisites:

1. Storybook must be installed in the project. Invoke the `/storybook-init` skill to set up Storybook, but only if the user explicitly invoked this skill and approves a Storybook installation.
2. Storybook must be 11.0 or later. An 11.0 prerelease (`11.0.0-alpha.x`, `-beta.x` or `-rc.x`) or a canary build (`0.0.0-pr-*`) also counts. If it is older, invoke the `/storybook-upgrade` skill only after the user explicitly approves an upgrade.

From the package where Storybook is installed, run `npx storybook skills test-stories` on its own. The output documents which tests are available and how to select stories for this project.

Use `npx storybook tools test run` for the requested stories. Report failures and accessibility violations. If the project cannot run story tests, explain what is missing.
