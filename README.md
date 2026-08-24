# Shared SSH Terminal for Codex

Visible Windows PowerShell SSH session shared by you and Codex. Codex can read it; each command it sends requires a chat approval.

## Install

1. Download [shared-ssh-terminal-0.2.0.zip](https://github.com/Artem978/shared-ssh-terminal/raw/refs/heads/main/shared-ssh-terminal-0.2.0.zip) and extract it anywhere.
2. Double-click `install.cmd`.
3. Close Codex completely and start it again.

That's all. The plugin appears in **Plugins** as **Shared SSH Terminal**.

## Use

In a Codex task, write:

```text
Use $shared-ssh-terminal. Open a shared SSH session to user@example.com.
Ask before every command.
```

Type SSH passwords, key passphrases, and host-key confirmations only in the visible Windows dialog. Never put them in chat.

## Requirements

- Windows and Codex Desktop;
- OpenSSH Client (`ssh.exe`), included with current Windows releases;
- permission to run local plugins in Codex.

## Security

The plugin opens SSH connections only to the host entered by the user. It does not bundle keys or passwords, and it does not send telemetry. The included askpass helper is source-available in `server/askpass/SharedSshAskpass.cs`; its binary is not code-signed.

The ZIP contains the complete source code, `SECURITY.md`, and the MIT license.
