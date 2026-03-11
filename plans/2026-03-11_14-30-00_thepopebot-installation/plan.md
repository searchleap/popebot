# Spec Provenance

**Created**: 2026-03-11  
**User Request**: "Please install this tool. Is this secure? Let me know if you have any questions." → Full setup with Telegram, web chat, GitHub integration, using Claude Code  
**Context**: User wants to experiment locally with ThePopeBot, an autonomous AI agent framework that runs 24/7, handles tasks, creates PRs, and supports agent clusters  
**Repository**: https://github.com/stephengpope/thepopebot

---

# Spec Header

## Name
**ThePopeBot Local Development Setup with Full Integrations**

## Smallest Acceptable Scope
A working local ThePopeBot installation that:
- Responds to commands via web chat interface
- Responds to Telegram messages from your personal chat
- Creates GitHub job branches and PRs when triggered
- Uses Claude Code backend (no Anthropic API credits needed)
- Has security measures enabled (API keys, webhook secrets, path restrictions)

## Non-Goals (Later Ideas)
- Production VPS deployment with Docker Compose and Let's Encrypt
- Agent clusters (multiple coordinating agents)
- Code workspaces (interactive Docker containers)
- Custom skills development
- Auto-merge configuration beyond default `/logs` path
- Multi-user authentication setup
- Advanced cron job scheduling
- Custom personality/soul configuration

---

# Paths to Supplementary Guidelines

**Architecture Reference**:
- ThePopeBot Architecture: https://github.com/stephengpope/thepopebot/blob/main/docs/ARCHITECTURE.md
- Security Documentation: https://github.com/stephengpope/thepopebot/blob/main/docs/SECURITY.md
- Claude Code vs Pi: https://github.com/stephengpope/thepopebot/blob/main/docs/CLAUDE_CODE_VS_PI.md

**Configuration Guides**:
- Configuration Reference: https://github.com/stephengpope/thepopebot/blob/main/docs/CONFIGURATION.md
- Chat Integrations: https://github.com/stephengpope/thepopebot/blob/main/docs/CHAT_INTEGRATIONS.md
- Running Different Models: https://github.com/stephengpope/thepopebot/blob/main/docs/RUNNING_DIFFERENT_MODELS.md

**General Guidelines** (for future reference):
- No specific Memex design guidelines needed for CLI/agent setup
- Tech stack: Node.js + Next.js 15 + SQLite (already in ThePopeBot)

---

# Decision Snapshot

## Why These Choices?

**Claude Code over Anthropic API**:
- User already has Claude desktop subscription
- No per-token API costs for experimentation
- Familiar Claude interface for the agent
- Trade-off: Requires Claude desktop app running, not suitable for unattended 24/7 (but fine for local dev)

**ngrok for local tunneling**:
- Industry standard for webhook development
- Free tier sufficient for testing
- Easy setup compared to alternatives (localtunnel, serveo)
- Provides HTTPS endpoints required by Telegram

**Test repository approach**:
- Safer than using existing projects
- Agent can create/modify files without risk
- Easy to observe behavior and roll back
- Can delete entire repo if needed

**Default security posture**:
- API keys required (prevents unauthorized job creation)
- Webhook secrets set (validates Telegram/GitHub requests)
- Restrictive `ALLOWED_PATHS=/logs` (agent can only auto-merge log changes)
- Manual PR review enforced for code changes outside allowed paths

---

# Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                         Your Machine                            │
│                                                                 │
│  ┌──────────────────┐                                          │
│  │   Next.js App    │◄─────── Web Browser (localhost:3000)    │
│  │ (Event Handler)  │                                          │
│  │   Port 3000      │◄─────── Telegram via ngrok tunnel       │
│  └────────┬─────────┘                                          │
│           │                                                     │
│           │ Creates job/* branch                               │
│           ▼                                                     │
│  ┌──────────────────┐                                          │
│  │  GitHub Repo     │                                          │
│  │ (Test Project)   │                                          │
│  └────────┬─────────┘                                          │
│           │                                                     │
│           │ Triggers GitHub Actions workflow                   │
│           ▼                                                     │
│  ┌──────────────────┐                                          │
│  │ Docker Container │                                          │
│  │  Claude Code     │ ◄────── Uses Claude desktop session     │
│  │  (Agent)         │                                          │
│  └────────┬─────────┘                                          │
│           │                                                     │
│           │ Creates PR                                          │
│           ▼                                                     │
│  ┌──────────────────┐                                          │
│  │ Auto-merge check │                                          │
│  │ (if in allowed   │                                          │
│  │  paths only)     │                                          │
│  └──────────────────┘                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

External Services:
- Telegram Bot API (receives messages, sends notifications)
- GitHub (hosts repo, runs Actions, receives webhooks)
- ngrok (tunnels localhost to public HTTPS URL)
```

**Key Flow**:
1. User sends message via web chat or Telegram
2. Event handler creates `job/*` branch in GitHub
3. GitHub Actions detects new branch, spins up Docker container
4. Claude Code agent executes task in container
5. Agent commits changes, creates PR
6. Auto-merge workflow checks if changes are in allowed paths
7. If allowed: auto-merges and notifies. If not: manual review required

---

# Implementation Plan

## Phase 1: Prerequisites & Environment Check

**Goal**: Ensure all required tools are installed and working

### Step 1.1: Verify Node.js Installation
```bash
node --version  # Should be 18.0.0 or higher
npm --version
```

**If not installed**:
- macOS: `brew install node` or download from nodejs.org
- Windows: Download installer from nodejs.org
- Linux: Use package manager (e.g., `apt install nodejs npm`)

### Step 1.2: Verify Docker Installation
```bash
docker --version
docker ps  # Should connect without errors
```

**If not installed**:
- macOS/Windows: Install Docker Desktop from docker.com
- Linux: Install Docker Engine + Docker Compose

### Step 1.3: Verify Claude Desktop
- Launch Claude desktop application
- Confirm Claude Code is available (check for code execution capability)
- Keep Claude desktop running during setup

### Step 1.4: Create Test GitHub Repository
1. Go to github.com and create new repository
2. Name: `thepopebot-test` (or your preferred name)
3. Initialize with README
4. Clone locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/thepopebot-test.git
   cd thepopebot-test
   ```

---

## Phase 2: ThePopeBot Installation

**Goal**: Install ThePopeBot npm package and scaffold project structure

### Step 2.1: Initialize ThePopeBot Project
```bash
# In your thepopebot-test directory
npx thepopebot init
```

**What this does**:
- Installs `thepopebot` npm package
- Creates `config/`, `skills/`, `data/` directories
- Scaffolds `.env.example`, `next.config.mjs`, `app/` wiring
- Creates GitHub Actions workflow files

### Step 2.2: Install Dependencies
```bash
npm install
```

### Step 2.3: Review Generated Files
```bash
ls -la
# Should see:
# - config/          (SOUL.md, CRONS.json, etc.)
# - skills/          (active/, browser-tools/, etc.)
# - data/            (SQLite database location)
# - .github/workflows/  (run-job.yml, auto-merge.yml)
# - .env.example     (template for environment variables)
```

---

## Phase 3: Service Integrations Setup

**Goal**: Configure GitHub, Telegram, and ngrok for webhook delivery

### Step 3.1: GitHub Personal Access Token (PAT)
1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Name: `thepopebot-local-dev`
4. Select scopes:
   - `repo` (full control)
   - `workflow` (update GitHub Actions workflows)
5. Generate and copy the token (starts with `ghp_`)

### Step 3.2: GitHub Webhook Secret
```bash
# Generate a random secret
openssl rand -hex 32
# Copy output for later use
```

### Step 3.3: Telegram Bot Creation
1. Open Telegram and message `@BotFather`
2. Send `/newbot`
3. Follow prompts:
   - Bot name: `My Pope Bot` (or your choice)
   - Username: `my_pope_bot` (must end in `bot`)
4. Copy the bot token (format: `1234567890:ABCdefGHIjklMNOpqrsTUVwxyz`)

### Step 3.4: Get Your Telegram Chat ID
1. Message your bot (say "hello")
2. Visit: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
3. Look for `"chat":{"id":123456789,...}`
4. Copy your numeric chat ID

### Step 3.5: Telegram Webhook Secret
```bash
# Generate another random secret for Telegram
openssl rand -hex 32
# Copy output
```

### Step 3.6: Install and Configure ngrok
```bash
# macOS
brew install ngrok

# Windows/Linux: Download from ngrok.com

# Sign up for free account at ngrok.com
# Get your authtoken from dashboard
ngrok config add-authtoken YOUR_AUTHTOKEN

# Start tunnel (in a separate terminal, keep running)
ngrok http 3000
```

**Copy the HTTPS forwarding URL** (e.g., `https://abc123.ngrok-free.app`)

---

## Phase 4: Environment Configuration

**Goal**: Set all environment variables in `.env` file

### Step 4.1: Create `.env` File
```bash
cp .env.example .env
```

### Step 4.2: Edit `.env` with Your Values
```bash
# Open in your editor
nano .env  # or use VS Code, vim, etc.
```

**Required variables**:
```env
# GitHub Configuration
GITHUB_TOKEN=ghp_your_token_here
GITHUB_OWNER=YOUR_GITHUB_USERNAME
GITHUB_REPO=thepopebot-test
GH_WEBHOOK_SECRET=your_generated_gh_secret

# Telegram Configuration
TELEGRAM_BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
TELEGRAM_CHAT_ID=123456789
TELEGRAM_WEBHOOK_SECRET=your_generated_tg_secret

# ngrok URL (update this each time you restart ngrok)
NEXT_PUBLIC_BASE_URL=https://your-ngrok-url.ngrok-free.app

# LLM Configuration (Claude Code)
LLM_PROVIDER=claude-code
LLM_MODEL=claude-sonnet-4-20250514
AGENT_BACKEND=claude-code

# Auth Secret (for web session encryption)
AUTH_SECRET=your_auth_secret_here  # Generate with: openssl rand -base64 32

# Database
DATABASE_URL=file:./data/thepopebot.db

# Development
NODE_ENV=development
```

### Step 4.3: Run Setup Sync
```bash
npx thepopebot setup
```

**What this does**:
- Creates GitHub repository variables (`LLM_MODEL`, `LLM_PROVIDER`, etc.)
- Creates GitHub secrets (`GITHUB_TOKEN`, `TELEGRAM_BOT_TOKEN`)
- Validates configuration
- Sets up webhook endpoints

---

## Phase 5: Security Hardening

**Goal**: Enable all security measures for safe local development

### Step 5.1: Generate API Key
1. Start the development server:
   ```bash
   npm run dev
   ```
2. Open browser to `http://localhost:3000`
3. Sign in (first visit creates admin account)
4. Navigate to Settings or API Keys section
5. Click "Generate New API Key"
6. Copy and save the key securely

### Step 5.2: Verify Webhook Secrets Are Set
```bash
# Check .env file contains both:
grep WEBHOOK_SECRET .env

# Should show:
# GH_WEBHOOK_SECRET=...
# TELEGRAM_WEBHOOK_SECRET=...
```

### Step 5.3: Configure Allowed Paths (Auto-merge Restrictions)
```bash
# Edit GitHub repository variables
# Go to: github.com/YOUR_USERNAME/thepopebot-test/settings/variables/actions

# Add variable:
# Name: ALLOWED_PATHS
# Value: /logs
```

**This restricts auto-merge to only changes in `/logs` directory**

### Step 5.4: Set Up Telegram Webhook
```bash
# Register webhook with Telegram
curl -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/setWebhook" \
  -H "Content-Type: application/json" \
  -d "{\"url\":\"${NEXT_PUBLIC_BASE_URL}/api/telegram?secret=${TELEGRAM_WEBHOOK_SECRET}\"}"
```

### Step 5.5: Set Up GitHub Webhook
1. Go to your repo: `github.com/YOUR_USERNAME/thepopebot-test/settings/hooks`
2. Click "Add webhook"
3. Payload URL: `https://your-ngrok-url.ngrok-free.app/api/github`
4. Content type: `application/json`
5. Secret: Your `GH_WEBHOOK_SECRET` value
6. Events: Select "Let me select individual events"
   - Check: `Pull requests`, `Pull request reviews`, `Issues`, `Issue comments`
7. Active: ✓ (checked)
8. Add webhook

---

## Phase 6: First Run & Smoke Tests

**Goal**: Verify all components are working before full testing

### Step 6.1: Start Development Server
```bash
# Terminal 1: ngrok (should already be running)
ngrok http 3000

# Terminal 2: Next.js dev server
npm run dev
```

### Step 6.2: Check Docker Agent Image
```bash
# Verify Docker can build agent image
docker images | grep thepopebot

# If not present, trigger a test job to build it
```

### Step 6.3: Verify Web Chat
1. Open `http://localhost:3000`
2. Sign in with credentials
3. See chat interface loads
4. Type a simple message: "Hello, can you hear me?"
5. Agent should respond (may take a moment to spin up)

### Step 6.4: Test Telegram Connection
1. Open Telegram app
2. Find your bot in chats
3. Send message: `/start`
4. Bot should respond with welcome message
5. Send: "What can you do?"
6. Bot should describe capabilities

### Step 6.5: Monitor Logs
```bash
# Watch server logs for any errors
npm run dev

# Check for:
# ✓ Webhook registrations successful
# ✓ Database initialized
# ✓ Auth configured
# ✗ Any connection errors or missing secrets
```

---

## Phase 7: GitHub Integration Testing

**Goal**: Verify agent can create jobs, branches, and PRs

### Step 7.1: Trigger Simple Job via Web Chat
Message: "Create a new file called test.txt with the content 'Hello from ThePopeBot'"

**Expected flow**:
1. Event handler creates `job/create-test-file` branch
2. GitHub Actions workflow triggered
3. Docker container spins up with Claude Code
4. Agent clones repo, creates file, commits
5. PR created automatically
6. You see notification in chat/Telegram

### Step 7.2: Review the Pull Request
1. Go to GitHub repo → Pull Requests tab
2. Find PR created by the agent
3. Review changes (should show `test.txt` with content)
4. Check PR description (agent explains what it did)

### Step 7.3: Test Auto-Merge Restrictions
**Scenario A: Change in allowed path (should auto-merge)**:
Message: "Create a log entry in logs/test.log with today's date"

- PR should auto-merge (logs/ is in ALLOWED_PATHS)
- Check that file appears in main branch

**Scenario B: Change outside allowed path (should require manual review)**:
Message: "Update README.md to say 'Testing ThePopeBot'"

- PR created but NOT auto-merged
- Requires manual review and merge

### Step 7.4: Verify Job Logs
```bash
# Check logs directory
ls -la logs/

# Should see job directories with execution logs
cat logs/JOB_ID/agent.log
```

---

# Verification & Demo Script

## Quick Health Check Checklist

Run through this checklist to verify everything works:

### ✅ Environment Setup
- [ ] Node.js 18+ installed (`node --version`)
- [ ] Docker running (`docker ps`)
- [ ] Claude desktop app running
- [ ] ngrok tunnel active (HTTPS URL shown)

### ✅ Configuration
- [ ] `.env` file exists with all required variables
- [ ] `npx thepopebot setup` completed without errors
- [ ] GitHub secrets and variables created
- [ ] API key generated via web UI

### ✅ Security Measures
- [ ] `GH_WEBHOOK_SECRET` set in `.env`
- [ ] `TELEGRAM_WEBHOOK_SECRET` set in `.env`
- [ ] `ALLOWED_PATHS` configured (default: `/logs`)
- [ ] API key required for external `/api` routes
- [ ] Telegram bot restricted to your chat ID

### ✅ Web Chat
- [ ] `npm run dev` starts without errors
- [ ] Can access `http://localhost:3000`
- [ ] Can sign in and see chat interface
- [ ] Agent responds to messages
- [ ] Messages appear in conversation history

### ✅ Telegram Integration
- [ ] Bot responds to `/start` command
- [ ] Bot accepts instructions via Telegram
- [ ] Notifications sent when jobs complete
- [ ] Bot only responds to your chat ID (test by messaging from another account)

### ✅ GitHub Integration
- [ ] Webhook configured in repo settings
- [ ] Agent creates job branches when instructed
- [ ] GitHub Actions workflow runs on job branches
- [ ] PRs created automatically after job completion
- [ ] Auto-merge works for changes in `/logs`
- [ ] Manual review required for changes outside allowed paths

### ✅ Agent Execution
- [ ] Docker container spawns for jobs
- [ ] Claude Code backend connects successfully
- [ ] Agent can read/write files in repo
- [ ] Job logs written to `logs/JOB_ID/`
- [ ] Agent commits are attributed correctly

## Demo Script

**Show what the agent can do**:

1. **Simple file creation**:
   - Message: "Create a markdown file called ideas.md with 3 project ideas"
   - Verify: PR created with ideas.md containing generated content

2. **Code writing**:
   - Message: "Write a Python script that calculates Fibonacci numbers"
   - Verify: PR with working Python code, properly commented

3. **Multi-step task**:
   - Message: "Create a docs/ folder with three files: setup.md, usage.md, and faq.md. Fill each with relevant content."
   - Verify: PR with folder structure and multiple files

4. **Research and implementation**:
   - Message: "Research the best way to parse CSV files in Node.js and create an example script"
   - Verify: Agent researches, chooses approach, creates working code

5. **Test Telegram notifications**:
   - Trigger job via web chat
   - Verify notification arrives in Telegram when PR is ready

---

# Deploy

## Deployment Approach: Local Development Only

**This plan is for local development experimentation**. No production deployment steps included.

### What You Have Now
- Next.js event handler running on `localhost:3000`
- ngrok tunnel exposing local server to internet
- GitHub Actions running Docker agents in cloud
- SQLite database in `data/` directory
- Local file system for logs and state

### When You're Ready for Production

**Recommended path** (not implemented in this plan):
1. Set up a VPS (DigitalOcean, Linode, Hetzner)
2. Use ThePopeBot's Docker Compose setup
3. Enable Let's Encrypt for automatic TLS certificates
4. Configure Traefik reverse proxy
5. Run event handler as persistent PM2 process
6. Keep GitHub Actions for agent execution (or run agents on VPS)

**See official docs**:
- Production Deployment: https://github.com/stephengpope/thepopebot/blob/main/docs/DEPLOYMENT.md

### Maintenance & Upgrades

**Keep ThePopeBot updated**:
```bash
npx thepopebot upgrade
```

**Backup important data**:
- `data/` directory (SQLite database)
- `config/` directory (customizations)
- `skills/` directory (custom skills)
- `.env` file (secrets - store securely, not in Git)

### Monitoring & Logs

**Check agent execution logs**:
```bash
ls -la logs/
tail -f logs/LATEST_JOB_ID/agent.log
```

**Monitor GitHub Actions**:
- Go to repo → Actions tab
- See workflow runs for each job
- Review Docker container logs

**Check webhook delivery**:
- GitHub: Repo Settings → Webhooks → Recent Deliveries
- Telegram: Bot should respond to all messages if webhook is working

---

## Success Criteria

You'll know the setup is complete and working when:

1. ✅ You can send a message via web chat and get a response
2. ✅ You can send a message via Telegram and get a response
3. ✅ The agent creates a GitHub branch and PR when you give it a task
4. ✅ Changes in `/logs` auto-merge, changes elsewhere require manual review
5. ✅ Job logs appear in `logs/` directory
6. ✅ Docker containers spawn and execute successfully
7. ✅ No errors in `npm run dev` console output
8. ✅ Claude Code backend connects without API key warnings

**You're ready to experiment safely with your autonomous AI agent!**

---

## Troubleshooting Guide

### Issue: "Cannot connect to Docker"
**Solution**:
- Ensure Docker Desktop is running
- Try: `docker ps` to verify connection
- Restart Docker Desktop if needed

### Issue: "Webhook delivery failed"
**Solution**:
- Check ngrok is still running (it expires on free tier)
- Update `NEXT_PUBLIC_BASE_URL` in `.env` with new ngrok URL
- Re-register Telegram webhook with new URL
- Update GitHub webhook URL in repo settings

### Issue: "Agent not responding"
**Solution**:
- Verify Claude desktop app is running
- Check `LLM_PROVIDER=claude-code` in `.env`
- Review `logs/` directory for error messages
- Check GitHub Actions workflow logs

### Issue: "Telegram bot not responding"
**Solution**:
- Verify `TELEGRAM_WEBHOOK_SECRET` matches in webhook URL
- Check `TELEGRAM_CHAT_ID` is your numeric ID (not username)
- Try: `curl https://api.telegram.org/bot<TOKEN>/getWebhookInfo`
- Re-register webhook if needed

### Issue: "PRs not auto-merging"
**Solution**:
- Check if changes are outside `ALLOWED_PATHS`
- Verify `ALLOWED_PATHS` variable set in GitHub repo settings
- Review `auto-merge.yml` workflow logs
- This is expected behavior for security - manual review required

### Issue: "GitHub Actions workflow not triggering"
**Solution**:
- Check `.github/workflows/run-job.yml` exists in repo
- Verify GitHub webhook is configured and active
- Check webhook delivery status in repo settings
- Ensure `GITHUB_TOKEN` has `workflow` scope

---

## Next Steps After Installation

Once everything is working, explore:

1. **Customize the agent's personality**:
   - Edit `config/SOUL.md` to change behavior and tone
   
2. **Build custom skills**:
   - See: https://github.com/stephengpope/thepopebot/blob/main/docs/HOW_TO_BUILD_SKILLS.md

3. **Set up cron jobs**:
   - Edit `config/CRONS.json` for recurring tasks

4. **Try agent clusters**:
   - Create teams of coordinating agents
   - See: https://github.com/stephengpope/thepopebot/blob/main/docs/CLUSTERS.md

5. **Experiment with code workspaces**:
   - Interactive Docker containers with browser terminal
   - See: https://github.com/stephengpope/thepopebot/blob/main/docs/CODE_WORKSPACES.md

**Happy building with your autonomous AI agent! 🤖**
