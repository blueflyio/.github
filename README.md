# .github

Organization-wide GitHub configuration for Bluefly.io

## Remote Coding with Claude Code via Tailscale

This repo includes workflows to run Claude Code remotely on your Tailscale-connected Synology NAS (DS224+) from anywhere - including your iPhone!

### How It Works

```
iPhone (GitHub App) → GitHub Actions → Tailscale → SSH → Synology NAS → Claude Code
```

1. You trigger a workflow from the GitHub mobile app
2. GitHub Actions connects to your Tailscale network
3. It SSHs into Niles
4. Claude Code runs your task
5. Results show up in the workflow logs

### Setup Instructions

#### 1. Tailscale OAuth (Recommended)

Create OAuth credentials for GitHub Actions:

1. Go to [Tailscale Admin Console](https://login.tailscale.com/admin/settings/oauth)
2. Create a new OAuth client
3. Give it the `tag:ci` tag (or create this tag first in ACLs)
4. Note the **Client ID** and **Client Secret**

Add to GitHub Secrets:
- `TS_OAUTH_CLIENT_ID` - The OAuth client ID
- `TS_OAUTH_SECRET` - The OAuth client secret

#### 2. SSH Key Setup

Generate a dedicated key for this workflow:

```bash
# On your local machine or Niles
ssh-keygen -t ed25519 -C "github-actions-claude" -f ~/.ssh/github_actions_claude

# Add the public key to Niles
cat ~/.ssh/github_actions_claude.pub >> ~/.ssh/authorized_keys  # Run this ON Niles

# Copy the private key content for GitHub Secrets
cat ~/.ssh/github_actions_claude
```

Add to GitHub Secrets:
- `SSH_PRIVATE_KEY` - The entire private key content (including BEGIN/END lines)

#### 3. Synology NAS Configuration

**Enable SSH on your Synology (if not already):**
1. Open DSM → Control Panel → Terminal & SNMP
2. Enable SSH service
3. Note the port (default 22)

Your NAS is already on Tailscale. Find its Tailscale hostname by running `tailscale status` on any device in your tailnet, or check the [Tailscale admin console](https://login.tailscale.com/admin/machines).

Add to GitHub Secrets:
- `NILES_HOSTNAME` - Your NAS's Tailscale hostname (NOT `nas.blueflyagents.com` - use the Tailscale name)
- `NILES_USER` - Your DSM username

#### 4. Claude Code on Synology

Synology DSM doesn't have Node.js by default. You have a few options:

**Option A: Install Node.js via Entware (Recommended)**
```bash
# SSH into your Synology first
# Install Entware if you haven't: https://github.com/Entware/Entware/wiki/Install-on-Synology-NAS

# Then install Node.js
opkg install node node-npm

# Install Claude Code
npm install -g @anthropic-ai/claude-code
```

**Option B: Use Docker on Synology**
```bash
# Create a docker-compose.yml for a Node.js container with Claude Code
# This keeps your DSM clean
```

**Option C: Install Node.js manually**
```bash
# Download Node.js ARM64 binary (for DS224+)
cd /volume1/@appstore
wget https://nodejs.org/dist/v20.11.0/node-v20.11.0-linux-arm64.tar.xz
tar -xf node-v20.11.0-linux-arm64.tar.xz
export PATH="/volume1/@appstore/node-v20.11.0-linux-arm64/bin:$PATH"
npm install -g @anthropic-ai/claude-code
```

Add to GitHub Secrets:
- `ANTHROPIC_API_KEY` - Your Anthropic API key

#### 5. Create Projects Directory

```bash
# SSH into Synology
mkdir -p /volume1/projects
```

### Required GitHub Secrets Summary

| Secret | Description | Example |
|--------|-------------|---------|
| `TS_OAUTH_CLIENT_ID` | Tailscale OAuth client ID | `k1234...` |
| `TS_OAUTH_SECRET` | Tailscale OAuth secret | `tskey-client-...` |
| `SSH_PRIVATE_KEY` | Private SSH key for Synology | `-----BEGIN OPENSSH...` |
| `NILES_HOSTNAME` | Tailscale hostname of your NAS | `blueflynas` or `blueflynas.tailcf98b3.ts.net` |
| `NILES_USER` | DSM username | `admin` |
| `ANTHROPIC_API_KEY` | Anthropic API key | `sk-ant-...` |

### Usage

#### From iPhone

1. Install the **GitHub** app from the App Store
2. Navigate to this repo → Actions
3. Select "Interactive Remote Session" or "Remote Claude Code"
4. Tap "Run workflow"
5. Fill in your task and options
6. Watch the logs!

#### From Browser

1. Go to this repo → Actions tab
2. Select a workflow
3. Click "Run workflow"
4. Fill in the inputs

### Workflows

#### `remote-claude-code.yml`

Simple one-shot tasks:
- **task**: What should Claude do?
- **repo**: Optional repo to clone or directory to use
- **working_directory**: Base directory (default: `~/projects`)
- **timeout_minutes**: Max runtime (default: 30)

#### `remote-session.yml`

Interactive sessions with git integration:
- **task**: What should Claude do?
- **project**: Project directory name in `~/projects`
- **branch**: Git branch to work on (creates if needed)
- **commit_changes**: Auto-commit when done (default: true)
- **push_changes**: Auto-push when done (default: false)

### Troubleshooting

**"Connection refused" or "Host not found"**
- Check that your Synology is online and connected to Tailscale
- Verify SSH is enabled: DSM → Control Panel → Terminal & SNMP
- Verify the hostname in secrets matches `tailscale status` output
- Try using the full MagicDNS name: `blueflynas.tailcf98b3.ts.net`

**"Permission denied (publickey)"**
- On Synology, authorized_keys location: `/var/services/homes/USERNAME/.ssh/authorized_keys`
- Make sure the `.ssh` directory has correct permissions: `chmod 700 ~/.ssh`
- Check that the private key in secrets includes the full content with headers
- Enable "home service" in DSM if ~/.ssh doesn't work

**Tailscale won't connect**
- Ensure your ACLs allow the `tag:ci` tag to access the NAS
- Check OAuth client has correct permissions
- Try using an auth key instead of OAuth for testing

**"claude: command not found"**
- Node.js PATH might not be set in non-interactive SSH sessions
- Add to the workflow or your `.profile`: `export PATH="/volume1/@appstore/node-.../bin:$PATH"`
- Or use full path: `/volume1/@appstore/node-.../bin/claude`

### Security Notes

- SSH keys should be dedicated to this workflow (don't reuse personal keys)
- Use Tailscale ACLs to limit what the CI tag can access
- Consider using a separate, limited user account on Niles
- Workflow logs may contain sensitive output - be careful with --print mode
