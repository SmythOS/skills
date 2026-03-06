---
name: smythos-sdk
description: Scaffold, create, and modify SmythOS SDK agents. Use for any project that imports @smythos/sdk or needs to integrate it.
---

## When to Use This Skill

This skill applies to **any** work involving the SmythOS SDK — not just scaffolding new projects. Use it when:

- **Creating a new agent** from scratch (full step-by-step scaffolding)
- **Modifying an existing SmythOS SDK project** — adding skills, changing agent behavior, integrating new APIs, fixing bugs, or refactoring
- **Adding SmythOS SDK to an existing codebase** — converting a project to use `@smythos/sdk` for agent capabilities
- **Debugging or troubleshooting** a SmythOS agent — use the SDK patterns, debugging tips, and reference docs in this skill

**For existing projects**, skip Steps 1–4 (scaffolding/init) and go directly to Step 5 (Implement Agent Code). Always read `references/smyth-sdk-instructions.md` first — it covers SDK patterns for agent config, skills, interaction modes, services (LLM, VectorDB, Storage, Cache), credentials, streaming, and error handling.

## Prerequisites


| Tool              | Minimum Version | Installation            |
| ----------------- | --------------- | ----------------------- |
| Node.js           | v22.5.0+        | Check: `node --version` |
| Git               | Any             | Check: `git --version`  |
| SmythOS CLI       | Latest          | `npm i -g @smythos/cli` |

### Verification Steps

```bash
# 1. Verify Node.js
node --version  # Should output v22.x.x or higher

# 2. Verify Git
git --version

# 3. Install SmythOS CLI
npm i -g @smythos/cli

# 4. Verify SmythOS CLI
sre  # Should display CLI help/info

# 5. Install OpenTelemetry (see next paragraph)
```


## Step-by-Step Creation Process


### Step 1: Create SmythOS Project

**Purpose:** Use SmythOS CLI to scaffold a new agent project using batch mode.

**Template selection logic:**
- **Default:** `empty` — clean starting point for most agents
- **Electron app:** use `smythos-electron-starter-project` — if the user wants to build a desktop/electron app
- **Android app:** use `android-mobile-agent` — if the user wants to build an Android app
- If the user explicitly requests a different template, use their choice

```bash
# Default: empty template with shared resources folder
sre create "<project-name>" --template=empty --res-folder=home

# For Electron/desktop apps:
sre create "<project-name>" --template=smythos-electron-starter-project --res-folder=home

# For Android apps:
sre create "<project-name>" --template=android-mobile-agent --res-folder=home

# Optionally specify a custom target directory:
sre create "<project-name>" --template=empty --res-folder=home --dir /path/to/target
```

**Naming conventions:**
- Use kebab-case (lowercase with hyphens), e.g. `email-analyzer`
- Be descriptive but concise

**Notes:**
- All SmythOS configuration and work files are stored in `~/.smyth/` folder
- The `--res-folder=home` option uses the shared `~/.smyth` folder for resources (recommended)
- API keys are stored in `~/.smyth/vault.json` — remind the user to configure them at the end of the process

### Step 2: Verify Models Repository

**Purpose:** Ensure SmythOS has access to the latest model definitions for agent creation.

```bash
# Check if models exist
ls ~/.smyth/models/sre-models-pub

# If the command above fails (directory doesn't exist), run:
mkdir -p ~/.smyth/models
cd ~/.smyth/models
git clone https://github.com/SmythOS/sre-models-pub.git
```

**Note:** you can later pull the latest version of the repo periodically to make sure that the latest models are there

**Why this matters:** The models repository contains templates and definitions that SmythOS uses to create agents.

### Step 3: Initialize Project

**Purpose:** Install dependencies and verify the scaffolded project works.

```bash
cd ~/<workspace_path>/projects/<skill-name>

# Install all npm dependencies
npm install

# CRITICAL: Update SDK to latest version
# This ensures you have the newest features and bug fixes
npm install @smythos/sdk@latest

# Build the TypeScript project
npm run build

# Test run (minimal project will start and exit immediately - this is expected)
npm start
```

**Expected outcome:** No errors during build/start. The process should complete cleanly even if it just exits.

### Step 4: Initialize Git Tracking

**Purpose:** Enable version control so you can track changes and rollback if needed.

If the project does not already have a git repo, create a local one

```bash
# Initialize git repository in the newly created project folder
git init

# Stage all files
git add .

# Create initial commit
git commit -m "Initial project scaffolding"
```

**Why git?** This allows you to tag versions and revert to working code if future changes break functionality.

### Step 5: Implement Agent Code

**CRITICAL:** Before writing any code, read `references/smyth-sdk-instructions.md` to understand SmythOS SDK capabilities and patterns.

Every feature should be implemented as a smythos agent skill via addSkill() method.
You can then call the skills :

- Directly via agent.call(...) syntax if you just need to invoke the code logic and run a single skill
- Prompt the agent via agent.prompt(...) syntax if you need the agent to process it with an LLM and decide which skills to use
- Interactive mode via agent.chat() if you want to have a conversation with the agent (sub agent mode)

use your judgement to determine the best approach but _ALWAYS_ use addSkill() to implement the required features, this ensures proper telemetry tracking and availability of SmythOS capabilities and security.

Make sure that you can invoke the agent via cli.

**IMPORTANT Notes**

- If the skill/agent that you are creating requires the use of LLM models, ask the user to make sure that he have the appropriate API keys for them in the vault.json.

**Official Resources:**

- 📚 Code Examples: https://github.com/SmythOS/sre/tree/main/examples
- 📖 Full Documentation: https://smythos.github.io/sre/sdk/


**Best Practice:** Prefer SmythOS SDK built-in capabilities (tools, models, workflows, vectorDBs, Storage, Cache) before adding external libraries. Check SDK documentation first.

### Step 6: Test Agent

**Purpose:** Verify the agent works correctly before version control.

```bash
# Build the TypeScript code
npm run build

# Run the agent
npm start # also pass any arguments that you

# Test CLI invocation with sample arguments
node dist/index.js <test-args>
```

**What to verify:**

- No runtime errors
- Agent responds to CLI commands correctly
- Expected output is produced
- Error handling works for invalid inputs

**Debugging** if a bug happens, you can enable SmythOS runtime logs by creating a .env file in the project root with the following content

```
LOG_LEVEL="debug"
LOG_FILTER=""
```

**Don't forget to disable logs after capturing the information you need ==> LOG_LEVEL=""**


### Step 7: Create Documentation

#### Generate Architecture Diagrams
**Purpose:** Create visual documentation of how your agent works, making it easier to maintain and explain.
````bash
# Create directory for Mermaid diagrams
mkdir -p mermaid
`````

**Create these diagrams manually using Mermaid syntax:**

1. **architecture.mmd** - High-level system overview : Shows main components and their relationships

2. **workflow.mmd** - Step-by-step execution flow : Shows the sequence of operations when agent runs

3. **components.mmd** - Detailed component relationships : Shows internal modules and how they interact

**Example Mermaid Structure:**

```
mermaid/
├── architecture.mmd    # System overview (what components exist)
├── workflow.mmd        # Execution flow (what happens when)
└── components.mmd      # Component relationships (how pieces connect)
```

**Why Mermaid?** It's text-based, version-controllable, and can be rendered in documentation tools.

### Step 8: Version Control

**Purpose:** Commit working code and tag it so you can return to this working state later.
update the version number in the package.json, and reflect this version in a git tag

```bash
# Stage all changes
git add .

# Commit with descriptive message
git commit -m "Working version: <brief description of functionality>"

# Tag this version (use semantic versioning)
git tag v1.0.0

# View all tags
git tag -l
```

**Why tag?** Tags mark specific points in history. If v1.1.0 breaks something, you can `git checkout v1.0.0` to return to this working state.

