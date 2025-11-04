# xload

A simple command-line utility for uploading and downloading files to/from a remote SSH server.

## Description

xload is a lightweight bash script that provides convenient shortcuts for transferring files between your local machine and a remote server via SSH/SCP. It simplifies common file operations like uploading, downloading, listing, and deleting files on your remote server.

## Prerequisites

- SSH access configured to your remote server
- An SSH config entry named `hetzner` (or modify the script to use your server name)
- `scp`, `ssh`, and optionally `tree` command available

### SSH Configuration

Add an entry to your `~/.ssh/config` file:

```
Host hetzner
    HostName your-server.com
    User your-username
    IdentityFile ~/.ssh/id_rsa
```

## Installation

1. Clone the repository:
   ```bash
   git clone git@github.com:michie1/xload.git
   ```

2. Make the script executable:
   ```bash
   chmod +x ~/xload/xload.sh
   ```

3. Add an alias to your `.bashrc` or `.zshrc`:
   ```bash
   alias xload=~/xload/xload.sh
   ```

4. Reload your shell configuration:
   ```bash
   source ~/.bashrc
   ```

## Usage

### Upload files
Upload a file or directory to the remote server:
```bash
xload up [LOCAL_PATH]
```
Example: `xload up myfile.txt`

### Download files
Download a file or directory from the remote server:
```bash
xload down [REMOTE_PATH]
```
Example: `xload down myfile.txt`

### Delete files
Remove a file or directory from the remote server:
```bash
xload rm [REMOTE_PATH]
```
Example: `xload rm myfile.txt`

### List files
List files in the remote uploads directory:
```bash
xload ls [REMOTE_PATH]
```
Example: `xload ls` or `xload ls subfolder`

### Tree view
Display a tree structure of files on the remote server:
```bash
xload tree [REMOTE_PATH]
```
Example: `xload tree` or `xload tree subfolder`

## Remote Storage Location

All files are stored in `/home/michiel/uploads/` on the remote server by default. Modify the script if you need to use a different path.

## License

This project is open source and available under the MIT License.
