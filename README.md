# .github

Organization-wide GitHub configuration for Bluefly.io

## Remote Coding from iPhone via Tailscale

Run Claude Code on your Synology DS224+ NAS from anywhere using the GitHub app.

```
iPhone → GitHub Actions → Tailscale → SSH → blueflynas → Claude Code
```

---

## How to Use (From iPhone)

### 1. Open GitHub App
Navigate to this repo → **Actions** tab

### 2. Pick a Workflow

**"Code on NAS"** - Full sessions with git support
- Works on `master-company` project by default
- Can switch branches, commit, and push

**"Quick Task on NAS"** - Fast one-off tasks
- Just runs Claude and shows output
- No git operations

### 3. Tap "Run workflow"

Fill in:
- **Task**: "Fix the login bug" or "Add dark mode to settings page"
- **Project**: Leave as `master-company` or change
- **Branch**: Optional - creates new branch if specified

### 4. Watch the Logs
Results appear in real-time in the workflow run

---

## Example Tasks

```
"List all the API endpoints in this project"
```

```
"Fix the TypeScript error in src/auth/login.ts"
```

```
"Add input validation to the user registration form"
```

```
"Write tests for the payment processing module"
```

---

## Setup (One-Time)

### GitHub Secrets Required

Go to: **Settings → Secrets → Actions** and add:

| Secret | Value |
|--------|-------|
| `TS_OAUTH_CLIENT_ID` | From [Tailscale Admin → OAuth](https://login.tailscale.com/admin/settings/oauth) |
| `TS_OAUTH_SECRET` | From Tailscale OAuth |
| `SSH_PRIVATE_KEY` | Your private key (from Vance) |
| `NAS_HOSTNAME` | `blueflynas.tailcf98b3.ts.net` |
| `NAS_USER` | `Bluefly` |
| `ANTHROPIC_API_KEY` | Your Anthropic API key |

### Tailscale ACL

Make sure your ACL allows the `tag:ci` tag:

```json
{
  "tagOwners": {
    "tag:ci": ["autogroup:admin"]
  },
  "acls": [
    {"action": "accept", "src": ["tag:ci"], "dst": ["blueflynas:*"]}
  ]
}
```

### On the NAS

1. **Enable SSH**: DSM → Control Panel → Terminal & SNMP
2. **Add your public key** to `/var/services/homes/Bluefly/.ssh/authorized_keys`
3. **Install Node.js & Claude Code**:
   ```bash
   # Via Entware (recommended)
   opkg install node node-npm
   npm install -g @anthropic-ai/claude-code
   ```
4. **Create projects folder**:
   ```bash
   mkdir -p /volume1/projects/master-company
   ```

---

## Troubleshooting

**Connection failed**
- Is the NAS online? Check Tailscale admin console
- SSH enabled? DSM → Control Panel → Terminal & SNMP

**Permission denied**
- Check public key is in `/var/services/homes/Bluefly/.ssh/authorized_keys`
- Verify permissions: `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`

**claude: command not found**
- Node.js PATH issue - the workflows handle this, but verify:
  ```bash
  /opt/bin/node --version
  ```

---

## File Structure on NAS

```
/volume1/projects/
└── master-company/     ← Default project
    ├── src/
    ├── package.json
    └── ...
```
