# Working on the Dolphin action

Edit the project files. Update the live menu only when requested. For installation or removal, follow [README.md](README.md) and compare both installed files with the project copies after an update.

Keep menu filtering in KDE so browsing never starts a process. Pass `%u` as a separate argument to fixed shell code. Decode URL components once, reject embedded credentials with passwords, and preserve SSH defaults for omitted options. Keep local arguments separate; SSH sends the remote command as one string, so quote the directory for the remote POSIX shell.

## Verify changes

1. Run `bash -n open-ssh`. For launcher changes, exercise the desktop command with a temporary `XDG_DATA_HOME` containing spaces.
2. Stub `konsole`, `ssh` and `kdialog` locally. Check exact arguments for an alias, an encoded domain username, IPv6 with a port, and a path containing spaces, apostrophes, `%25` and `$`. Invalid ports, passwords and malformed escapes must stop before Konsole starts.
3. Simulate SSH exits 0 and 255. Only the failure should wait for Enter, and the wrapper must return the SSH status.

Use a live SSH host only with explicit permission. Distinguish mocked checks from a Dolphin session in the handoff.
