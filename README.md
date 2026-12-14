# PsExec

Download latest version from Releases:       
https://github.com/psexil/PsExec/releases/tag/v2.44

## Introduction

PsExec is a command-line utility for executing processes on local and remote Windows computers without requiring an interactive Remote Desktop session. Developed as part of the PsTools suite, it is widely used by system administrators, IT engineers, and infrastructure specialists for remote command execution, Windows administration, software deployment, and troubleshooting.

The primary purpose of PsExec is to provide remote process execution through the Windows networking and service management infrastructure. Administrators can launch command-line applications, execute scripts, run administrative utilities, and manage Windows services across multiple computers from a centralized workstation. The utility supports both local and remote execution, making it useful for routine maintenance as well as automated administrative tasks.

One of the main features of PsExec is its ability to run processes under different security contexts. It supports alternative user credentials, Local System account execution, interactive session execution, and elevated privileges where available. Additional options allow administrators to copy executable files to remote computers, specify working directories, control process behavior, and retrieve command output.

Unlike traditional remote desktop solutions, PsExec does not require a graphical desktop connection. It uses Windows administrative shares, SMB communication, and the Service Control Manager to establish remote execution. This approach makes it suitable for environments where command-line administration is preferred.

Typical use cases include remote PowerShell and CMD execution, Windows workstation maintenance, diagnostic operations, application deployment, and centralized IT support. Understanding its command-line syntax, authentication options, and network requirements helps administrators use PsExec efficiently while maintaining appropriate security controls in managed Windows environments.

## PsExec Command Syntax, Parameters, and Remote Execution

PsExec uses a command-line syntax that allows administrators to specify a target computer, authentication credentials, execution options, and the program to launch. A basic remote execution command follows this structure:

`psexec \\computername command`

For example, the following command launches the Windows command interpreter on a remote workstation:

`psexec \\workstation01 cmd.exe`

To execute a command under a different account, use the `-u` parameter:

`psexec \\workstation01 -u DOMAIN\admin cmd.exe`

The `-p` parameter specifies a password, although omitting it allows interactive password entry. For security reasons, administrators should avoid exposing credentials in command history or scripts.

Several parameters provide additional control over remote processes:

- `-s` runs the process under the Local System account.
- `-i` allows interaction with the specified Windows session.
- `-d` starts the process without waiting for it to terminate.
- `-c` copies the specified executable to the remote computer.
- `-f` forces the executable to be copied even if it already exists.
- `-v` copies the file only when the local version is newer.
- `-h` requests an elevated token when available.
- `-w` specifies the working directory.
- `-e` prevents the user profile from loading.
- `-l` runs the process as a limited user.

For example, `psexec \\workstation01 -s cmd.exe` opens a command interpreter under the Local System account.

For administrative automation, these options can be combined to execute maintenance commands, launch diagnostic tools, and deploy utilities across Windows endpoints. The `-accepteula` parameter automatically accepts the PsExec license agreement, which is useful in controlled deployment scripts.

### What is PsExec?

PsExec is a powerful command-line utility that lets you execute programs on remote systems with full interactivity.  
It works like a lightweight telnet replacement, but much more flexible and without the need to install agents on target machines.

It is widely used by system administrators for remote management, troubleshooting, and automation.

---

### Key Features

| Feature                        | Description                                      |
|--------------------------------|--------------------------------------------------|
| Remote Execution           | Run any process on remote computers              |
| Interactive Sessions        | Launch interactive command prompts remotely      |
| Credential Support          | Specify username and password                    |
| Copy & Execute              | Copy programs to remote system and run them      |
| System Account             | Run processes as SYSTEM (`-s`)                   |
| Multiple Computers          | Target multiple systems at once                  |
| No Client Installation      | Works without installing software on targets     |

---

### Common Use Cases

- Open a remote command prompt
- Run scripts on multiple machines
- Execute programs under SYSTEM account
- Gather information remotely (e.g. `ipconfig /all`)
- Deploy and run tools without permanent installation
- Troubleshoot remote systems

---

### Installation

1. Download the **PsTools** suite from Microsoft
2. Extract the archive
3. Copy `PsExec.exe` to a folder in your PATH (or run it directly)

No installation required.

---

### Basic Usage

```bash
# Run a command on a remote computer
psexec \\ComputerName cmd

# Run with specific credentials
psexec \\ComputerName -u Domain\User -p Password cmd

# Run as SYSTEM
psexec \\ComputerName -s cmd

# Copy a program and execute it
psexec \\ComputerName -c program.exe

# Run on multiple computers
psexec \\PC1,PC2,PC3 ipconfig /all
