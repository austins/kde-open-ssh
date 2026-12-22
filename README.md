# Open SSH Terminal Here

Right-click an SFTP folder in KDE Dolphin and choose **Open SSH Terminal Here**. Konsole starts a separate SSH session in that folder. For example, if you open `sftp://web/var/www/`, the shell starts in `/var/www` on `web`.

## Install or update

You'll need Dolphin on KDE Frameworks 6, Konsole, Bash, the OpenSSH client and KDialog.

Install both `open-ssh` and `open-ssh.desktop` into `~/.local/share/kio/servicemenus/` and mark both files as executable. If `XDG_DATA_HOME` is set, use `$XDG_DATA_HOME/kio/servicemenus/` instead.

Run these commands from the directory containing this README, as your regular user:

```bash
menu="${XDG_DATA_HOME:-$HOME/.local/share}/kio/servicemenus"
install -d "$menu"
install -m 755 open-ssh open-ssh.desktop "$menu/"
```

If the action doesn't appear, reopen Dolphin and check that it's enabled under Settings > Configure Dolphin > Context Menu.

## Use an SSH profile

Use the `Host` alias from `~/.ssh/config` in your Dolphin bookmark. For example, given this entry:

```sshconfig
Host web
    HostName web.example.org
    User deploy
    Port 2222
```

Open `sftp://web/` in Dolphin, right-click a single directory and choose Open SSH Terminal Here. Run `pwd` in Konsole to check the remote path. The action only appears for SFTP directories.

An explicit user or port in the URL overrides that setting in your SSH profile. For a username like `alex@example.org`, use `sftp://alex%40example.org@web/`. Keep passwords out of URLs. OpenSSH handles authentication and host key checks, so it may prompt you even if Dolphin is already connected.

## If the session fails

Konsole waits for Enter after a nonzero SSH exit so you can read the error. Try `ssh web` with your own alias to check shell access. SFTP-only accounts can't open a terminal.

The remote login shell must understand POSIX shell syntax, and the SFTP path must point to the same directory in the shell. A restricted SFTP root can change that mapping. The helper uses `/bin/sh` if the remote `SHELL` variable is empty or unset. Windows Command Prompt and PowerShell aren't supported.

## Uninstall

```bash
menu="${XDG_DATA_HOME:-$HOME/.local/share}/kio/servicemenus"
rm -- "$menu/open-ssh.desktop" "$menu/open-ssh"
```
