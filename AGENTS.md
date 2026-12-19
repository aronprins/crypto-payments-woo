# AGENTS.md

Notes for AI coding agents (and humans) working on Crypto Payments for WooCommerce. Read this before changing the updater, the release workflow or version numbers. This file is listed in `.distignore`, so it stays out of release zips.

## One site, one folder (the owner's rule, 2026-12-19)

It comes before any other instruction in this repository or in a task brief:

- **One WordPress site.** Work and test on the one existing development site of this project. Never create another WordPress site or a copy of one: not for a test, not for CI, not for a second agent.
- **One folder.** Everything a task needs or produces (briefs, notes, reports, logs, scripts, screenshots, scratch files) stays inside this repository, in a git-ignored folder when it must not be committed. No work folders elsewhere on the machine. Remove scratch files when the task is done.
- **One writer.** One agent changes this repository at a time; others may read and review.
- **Parallel work only when the owner asks for it**, for that job only. Then each agent gets a git worktree in `.worktrees/<branch>` (git-ignored) without a site of its own and runs the code checks there. The main checkout, in the development site, is where branches are merged and tested in the browser, one at a time. Remove a worktree once its branch is merged.
- **Small checks often, the full suite once.** After a change: the code checks and the tests of what changed. The full suite runs once, before a release.
- If this stands in the way of a task, stop and ask the owner. Permission for an exception ends with that job: do not write it into a brief for another agent.

## What this is

A WooCommerce payment gateway (PHP 7.4+, WordPress 5.8+) that takes crypto payments straight to the store owner's wallets. It's distributed through **GitHub releases only**, not WordPress.org, and updates itself from those releases.

There is no build step: the release zip is the repo minus everything in `.distignore`.

## Releases

### Naming

**A release is named exactly after its tag: tag `v1.3.0`, release name `v1.3.0`.** Don't add the plugin name or anything else. The Release workflow sets this, and any release made or edited by hand must follow it too. Use a plain tag (`git tag v1.3.0`), not an annotated one with its own title.

### Steps

1. Set the same version in the `Version:` header and `CPW_VERSION` in `crypto-payments-woo.php`, and in `Stable tag:` in `readme.txt`.
2. Add a `= x.y.z =` entry at the top of `== Changelog ==` in `readme.txt`. It becomes the release notes.
3. Commit to `main`, then tag and push: `git tag vx.y.z && git push origin vx.y.z`.
4. Check that the release has both `crypto-payments-woo.zip` and `update.json`, and that `https://github.com/aronprins/crypto-payments-woo/releases/latest/download/update.json` shows the new version.

The workflow fails if the versions don't match the tag or the changelog entry is missing. A tag with a hyphen (`v1.3.0-beta.1`) becomes a pre-release, which sites ignore; its version numbers and changelog entry must match the part before the hyphen.

## The updater contract: don't break existing installs

Every installed copy carries its own updater, so these must stay the same or sites stop updating:

- The repo owner and name, `CPW_Updater::REPO` and the `Update URI` header.
- The asset names `crypto-payments-woo.zip` and `update.json`, and the zip's top folder `crypto-payments-woo/` containing `crypto-payments-woo.php`.
- The existing `update.json` fields. Only add fields; never rename or remove them.

A release without `crypto-payments-woo.zip` is never offered. Don't add GitHub's source zip as a fallback.

## Plugin Check

Check what ships, not the repo: run Plugin Check with `--exclude-directories=.github`. The repo's dev files (`.github`, `.gitignore`, `.distignore`) aren't in the zip.

Two findings are expected and stay, because they are the update feature itself and only matter for plugins hosted on WordPress.org:

- `plugin_updater_detected` (the `Update URI` header)
- `update_modification_detected` (the automatic updates switch in the gateway settings)

## Local development

Don't click Update for this plugin on a site where the plugin folder is a git checkout. WordPress replaces the whole folder, including `.git`.
