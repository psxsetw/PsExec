# ⚡ PsExec

**Execute processes on remote systems**  
Part of the Sysinternals PsTools suite by Mark Russinovich

A lightweight tool that allows you to run processes on remote Windows computers without installing any client software.

🌐 [Official Page](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec)  
📦 [Download PsTools](https://learn.microsoft.com/en-us/sysinternals/downloads/pstools)

---

### 📌 What is PsExec?

PsExec is a powerful command-line utility that lets you execute programs on remote systems with full interactivity.  
It works like a lightweight telnet replacement, but much more flexible and without the need to install agents on target machines.

It is widely used by system administrators for remote management, troubleshooting, and automation.

---

### ✨ Key Features

| Feature                        | Description                                      |
|--------------------------------|--------------------------------------------------|
| 🖥️ Remote Execution           | Run any process on remote computers              |
| 💬 Interactive Sessions        | Launch interactive command prompts remotely      |
| 🔑 Credential Support          | Specify username and password                    |
| 📁 Copy & Execute              | Copy programs to remote system and run them      |
| 🛡️ System Account             | Run processes as SYSTEM (`-s`)                   |
| 👥 Multiple Computers          | Target multiple systems at once                  |
| 📋 No Client Installation      | Works without installing software on targets     |

---

### 🚀 Common Use Cases

- Open a remote command prompt
- Run scripts on multiple machines
- Execute programs under SYSTEM account
- Gather information remotely (e.g. `ipconfig /all`)
- Deploy and run tools without permanent installation
- Troubleshoot remote systems

---

### 📥 Installation

1. Download the **PsTools** suite from Microsoft
2. Extract the archive
3. Copy `PsExec.exe` to a folder in your PATH (or run it directly)

No installation required.

---

### 💻 Basic Usage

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
