# Troubleshooting Platform Issues

OS-specific problems and solutions.

---

## macOS Issues

### Installation Fails

```bash
# Permission error
sudo chown -R $(whoami) /usr/local/lib/node_modules

# Or use nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
npm install -g @anthropic-ai/claude-code
```

### Command Not Found

```bash
# Check PATH
echo $PATH | grep -q "$(npm config get prefix)/bin" || \
  echo 'export PATH="$(npm config get prefix)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Keychain Issues

If authentication prompts repeatedly:

```bash
# Clear stored credentials
security delete-generic-password -s "claude-code"

# Re-authenticate
claude auth
```

### Apple Silicon Issues

```bash
# Ensure using ARM64 Node
node -p "process.arch"  # Should show "arm64"

# If showing x64, reinstall Node for ARM
arch -arm64 brew install node
```

---

## Linux Issues

### Permission Denied

```bash
# Fix npm global permissions
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Reinstall
npm install -g @anthropic-ai/claude-code
```

### Missing Dependencies

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install -y nodejs npm build-essential

# Fedora/RHEL
sudo dnf install -y nodejs npm gcc-c++ make
```

### Snap Node Issues

If using snap-installed Node:

```bash
# Remove snap version
sudo snap remove node

# Install via nvm instead
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
```

### glibc Version

If you see glibc errors:

```bash
# Check glibc version
ldd --version

# May need to use older Node version
nvm install 18
```

---

## WSL2 Issues

### Cannot Access Windows Files

```bash
# Check mount
ls /mnt/c/

# If not mounted
sudo mount -t drvfs C: /mnt/c
```

### Performance Issues

```bash
# Work in Linux filesystem (fast)
cd ~

# Clone repos here, not in /mnt/c
git clone repo ~/projects/repo
```

### Network Issues

```bash
# Check DNS
cat /etc/resolv.conf

# If issues, use Google DNS
sudo sh -c 'echo "nameserver 8.8.8.8" > /etc/resolv.conf'
```

### Memory Limits

Create/edit `~/.wslconfig` on Windows side:

```ini
[wsl2]
memory=8GB
processors=4
```

Then restart WSL:
```powershell
wsl --shutdown
```

### Path Conversion

If paths look wrong:

```bash
# Convert Windows path to WSL
wslpath "C:\Users\me\project"

# Result: /mnt/c/Users/me/project
```

---

## Windows Native Issues

### PowerShell Execution Policy

```powershell
# Check policy
Get-ExecutionPolicy

# Allow scripts
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Path Issues

```powershell
# Add npm to PATH
$env:PATH += ";$env:APPDATA\npm"

# Make permanent
[Environment]::SetEnvironmentVariable(
    "PATH",
    $env:PATH,
    [EnvironmentVariableTarget]::User
)
```

### Long Path Names

Enable long paths:

```powershell
# Run as Admin
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
    -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
```

### Line Ending Issues

```bash
# Configure git
git config --global core.autocrlf input

# Fix existing files
git add --renormalize .
```

### Antivirus Interference

Exclude from scanning:
- `%USERPROFILE%\.claude`
- `%APPDATA%\npm`
- Project directories

---

## Cross-Platform Issues

### Node Version Mismatch

```bash
# Check version
node --version

# Should be 18+
# If not, update
nvm install 20
nvm use 20
```

### npm Cache Corruption

```bash
# Clear cache
npm cache clean --force

# Reinstall
npm install -g @anthropic-ai/claude-code
```

### SSL Certificate Errors

```bash
# Bypass (temporary, not for production)
npm config set strict-ssl false

# Or update certificates
npm config set cafile /path/to/cert.pem
```

---

## Environment Variables

### Not Loading

```bash
# Check if sourced
echo $GITHUB_TOKEN

# Source manually
source ~/.bashrc  # or ~/.zshrc

# Check file for syntax errors
bash -n ~/.bashrc
```

### Wrong Values

```bash
# Debug
env | grep CLAUDE

# Unset if needed
unset CLAUDE_CONFIG
```

---

## Getting System Info

For bug reports:

```bash
# OS
uname -a

# Node
node --version
npm --version

# Claude Code
claude --version

# PATH
echo $PATH
```

---

## See Also

- [Platform: macOS](Platform-macOS) - macOS guide
- [Platform: Linux](Platform-Linux) - Linux guide
- [Platform: WSL2](Platform-WSL2) - WSL2 guide
- [Platform: Windows](Platform-Windows-Native) - Windows guide
- [Installation](Getting-Started-Installation) - Setup guide
