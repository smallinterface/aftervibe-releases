# Security policy

## Supported versions

Fixes are made only in the latest release.

## Reporting a problem

Please don't open a public issue for a security problem. Report it privately through **Security → Report a vulnerability** in this repository. Steps to reproduce, the impact, and your macOS and app versions all help.

This project is maintained by one person, so no response time is promised. Details are published after a fix.

## What counts as a security problem

- Anything that can make the app delete paths outside the home folder or not covered by a rule
- Anything that can use symbolic links, file names or repository contents to delete other files or run commands
- Any leak of keys, credentials or history

If the app deleted something it shouldn't have and no such abuse was involved, please open a bug issue. Those are looked at first.

## Trust boundary

Custom rules in `~/Library/Application Support/Aftervibe/Rules` can run commands. Don't add rule files from sources you don't know.
