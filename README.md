# .github

Organization-wide GitHub configuration for Bluefly.io

## Remote Coding with Claude Code via Tailscale

This repo includes workflows to run Claude Code remotely on your Tailscale-connected machine "Niles" from anywhere - including your iPhone!

### How It Works

```
iPhone (GitHub App) → GitHub Actions → Tailscale → SSH → Niles → Claude Code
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

#### 3. Niles Configuration

Add to GitHub Secrets:
- `NILES_HOSTNAME` - Your Tailscale hostname (e.g., `niles` or `niles.tail1234.ts.net`)
- `NILES_USER` - Your username on Niles

#### 4. Claude Code

Make sure Claude Code is installed on Niles:

```bash
# On Niles
npm install -g @anthropic-ai/claude-code
```

Add to GitHub Secrets:
- `ANTHROPIC_API_KEY` - Your Anthropic API key

### Required GitHub Secrets Summary

| Secret | Description | Example |
|--------|-------------|---------|
| `TS_OAUTH_CLIENT_ID` | Tailscale OAuth client ID | `k1234...` |
| `TS_OAUTH_SECRET` | Tailscale OAuth secret | `tskey-client-...` |
| `SSH_PRIVATE_KEY` | Private SSH key for Niles | `-----BEGIN OPENSSH...` |
| `NILES_HOSTNAME` | Tailscale hostname of Niles | `niles` |
| `NILES_USER` | SSH username on Niles | `youruser` |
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
- Check that Niles is online and connected to Tailscale
- Verify the hostname in secrets matches `tailscale status` output
- Try using the full MagicDNS name: `niles.your-tailnet.ts.net`

**"Permission denied (publickey)"**
- Verify the SSH public key is in `~/.ssh/authorized_keys` on Niles
- Check that the private key in secrets includes the full content with headers
- Test SSH locally first: `ssh -i /path/to/key user@niles`

**Tailscale won't connect**
- Ensure your ACLs allow the `tag:ci` tag to access Niles
- Check OAuth client has correct permissions
- Try using an auth key instead of OAuth for testing

### Security Notes

- SSH keys should be dedicated to this workflow (don't reuse personal keys)
- Use Tailscale ACLs to limit what the CI tag can access
- Consider using a separate, limited user account on Niles
- Workflow logs may contain sensitive output - be careful with --print mode
