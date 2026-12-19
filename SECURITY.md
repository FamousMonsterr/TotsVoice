# Security policy

Project: https://github.com/FamousMonsterr/TotsVoice

## What matters most in this project

The mod has no server and sends nothing anywhere: the plugin only reads files in the game
folder and writes its log there; the installer opens a web page only when the player clicks a
link. A vulnerability in this project is anything that lets a file in the repository execute
code on a player's computer, or lets content that must not be distributed (files of the game,
other people's translations, keys, personal data) get into a release.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Use the private form of GitHub: «Security» → «Report a vulnerability» on
https://github.com/FamousMonsterr/TotsVoice/security/advisories/new .

Tell us what is wrong, how it can be reproduced, and what it affects. You will get an answer
within a few days. If a fix is needed, it is published in a new release and the reporter is
credited in the release notes unless they prefer otherwise.

## If a key was committed by accident

1. Revoke the key immediately where it was created.
2. Report it through the form above so that the commit can be removed from the history.

Removing the key from the latest version is not enough: it stays in the history of the
repository. Revoking is the only real fix.
