---
id: "009"
date: "2026-08-10"
category: "BUILD"
title: "Sandboxing My AI & Web Dev Workflow on macOS with Devcontainers"
excerpt: "How I moved Node, npm, and local AI CLI tools into an isolated Linux container using OrbStack and VS Code, keeping macOS spotless and AI agents safely trapped."
readTime: "5 min read"
tags: ["devcontainers", "orbstack", "antigravity", "macos", "ai-workflows", "sandboxing", "developer-tools"]
---

# How I Sandboxed My AI & Web Dev Workflow on macOS Using Devcontainers & OrbStack

If you work with local AI agents, LLM CLI tools, and web applications, you know the drill: global `npm` package bloat, missing permission errors, stray background Node processes listening on phantom ports, and constant anxiety about what an AI agent might touch on your local host system.

I decided to fix this once and for all. On a Mac running Apple Silicon, I shifted my entire development environment, including Node.js, `npm`, web dev servers, and local AI CLI agents like Google’s **Antigravity (`agy`)**, out of macOS and into a completely isolated Linux container.

Here is how I set up a pristine, bulletproof sandbox, swept away the host clutter, and kept hot-reloading web previews running seamlessly.

---

## 🎯 The Goals

1. **Host Isolation:** No global `node`, `npm`, or AI agent binaries installed directly on macOS.
2. **AI Safety:** Run agentic CLI tools (`agy`) inside a container so file operations and shell commands stay trapped inside the sandbox.
3. **Seamless UX:** Multi-terminal support, full VS Code extension integration, and live Chrome previews on `http://localhost`.

---

## 🛠️ Step 1: Configuring the Devcontainer

Instead of installing Node or Antigravity globally on my Mac, I let VS Code and **OrbStack** (a lightweight, fast Docker desktop alternative for Mac) manage everything via a `.devcontainer/devcontainer.json` file.

Here is the exact setup that installs the Node runtime and fetches the official Antigravity CLI binary inside the Linux container on startup:

```json
{
  "name": "AI Web Sandbox",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm",

  // Installs the official Antigravity CLI binary inside the container on creation
  "postCreateCommand": "curl -fsSL https://antigravity.google/cli/install.sh | bash",

  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "bradlc.vscode-tailwindcss"
      ]
    }
  },

  "remoteUser": "node"
}
```

Once VS Code rebuilt the container (`Dev Containers: Rebuild Container`), typing `which agy` inside the VS Code integrated terminal confirmed the location:

```text
node ➜ /workspaces/AI-Workspace $ which agy
/home/node/.local/bin/agy
```

The CLI agent was live, running inside `/home/node/` on Debian Linux. My Mac host filesystem was completely bypassed.

---

## ⚡ Step 2: The `localhost` HTTPS Gotcha

With `agy` running in one VS Code terminal tab and a Vite web app server (`npm run dev`) in another, I fired up Chrome on my Mac to preview the web application on port `5173`. 

Instead of my app, Chrome threw a wall:
`ERR_SSL_PROTOCOL_ERROR` / *This site can't provide a secure connection*.

### The Fix
Modern Chrome often forces `localhost` requests to auto-upgrade to `https://`. Because standard development servers listen on unencrypted `http://`, sending SSL packets to a non-SSL port breaks the handshake.

Two quick solutions solved it:
1. **Explicit Protocol:** Always type **`http://localhost:5173`** (or `[http://127.0.0.1:5173](http://127.0.0.1:5173)`) in the address bar.
2. **Clear HSTS Policy:** Navigate to `chrome://net-internals/#hsts`, scroll to **Delete domain security policies**, enter `localhost`, and hit **Delete**.

---

## 🧹 Step 3: Sweeping the Host Mac Clean

With the Linux container handling all build processes, running local dev runtimes on macOS became redundant. I opened the standard Mac Terminal app and swept away host Node and CLI artifacts:

```bash
# 1. Remove host Node, npm, and npx binaries
sudo rm -rf /usr/local/bin/node /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack
sudo rm -rf /usr/local/lib/node_modules /usr/local/include/node

# 2. Clear user caches & old global configs
rm -rf ~/.npm ~/.npmrc ~/.node-gyp ~/.node_repl_history ~/.nvm
rm -rf ~/.local/bin/agy ~/.gemini/antigravity-cli
```

Verifying on the host:
```bash
which node  # -> node not found
which npm   # -> npm not found
which agy   # -> agy not found
```

---

## 🚀 The Resulting Workflow

Now, my daily dev routine looks like this:

1. **Launch VS Code & Open Remote Workspace:** OrbStack silently handles the Linux container in the background.
2. **Multi-Terminal AI Collaboration:**
   * **Terminal 1:** Runs `agy` for agentic coding and workspace automation.
   * **Terminal 2:** Runs `npm run dev` for local web app serving.
3. **Live Host Previewing:** Chrome on macOS connects seamlessly to `http://localhost:5173`.
4. **Visual Git Control:** I use VS Code’s built-in **Source Control panel** (`Cmd + Shift + G`) to review side-by-side diffs of any code modified by AI agents before staging and pushing to GitHub.

### Why This Wins:
* **Zero Host Risk:** An AI agent running `rm -rf` inside the container can only affect the isolated container environment, leaving macOS untouched.
* **Instant Reset:** If a background process gets stuck or dependencies get messy, `Dev Containers: Rebuild Container` resets the environment to a pristine state in seconds.
* **Clean System:** No stray LaunchDaemons, no global npm conflicts, and no system permissions headaches.
