# Your First Session with Claude Code

Welcome to Claude Code. This guide walks you through your first session and helps you understand the configuration system.

## Section 1: First Commands

After installing Claude Code, try these essential commands right away:

**Start a session:**
```bash
claude
```

This launches an interactive Claude Code session where you can ask questions and run commands.

**Check what's loaded:**
```
/status
```

Shows which plugins, MCP servers, and configuration files are currently active.

**See all commands:**
```
/help
```

Lists all available slash commands in your current session.

**End your session cleanly:**
```
/quit
```

Gracefully exits Claude Code and saves session state.

## Section 2: How CLAUDE.md Works

Claude Code has a powerful configuration system: it automatically merges all `CLAUDE.md` files it finds. The system uses a priority order to determine which settings take precedence when conflicts exist.

**Configuration Priority (highest to lowest):**

| Priority | Location | Scope |
|----------|----------|-------|
| 1 (highest) | Enterprise policy | Organization-wide settings managed by admins |
| 2 | `./CLAUDE.md` | Project-level, shared with your team via git |
| 3 | `./.claude/rules/*.md` | Modular rules within your project |
| 4 | `./CLAUDE.local.md` | Personal overrides for your machine |
| 5 (lowest) | `~/.claude/CLAUDE.md` | Global defaults across all your projects |

**Key distinctions:**

- **Project CLAUDE.md** (`./CLAUDE.md`): Committed to git and shared with your entire team. Use this for team preferences, plugin configurations, and shared memory rules.
- **Personal CLAUDE.local.md** (`./CLAUDE.local.md`): Git-ignored and machine-local. Use this for personal overrides, API keys, and individual preferences.
- **Global CLAUDE.md** (`~/.claude/CLAUDE.md`): Applies to all projects you work on. Use this for cross-project defaults and global preferences.

## Section 3: Session Management

Claude Code works best when you start a new session for each task. Here's when to create a fresh session:

- **New task or project** — Each distinct work unit gets its own session
- **Context filling up** — When Claude slows down or responses become vague, context is likely overflowing
- **Switching projects** — Moving between different codebases warrants a new session
- **After extended work** — Consider a new session after 30 minutes of complex tasks to maintain performance

Starting a new session clears your conversation history and reloads your configuration. This keeps Claude focused and performant.

## Section 4: Try This (3 minutes)

Let's get hands-on. Follow these steps to verify Claude Code is working with your configuration:

**Step 1: Create a minimal CLAUDE.md**

In your project root, create a file named `CLAUDE.md` with basic configuration:

```yaml
---
name: My Project
---

This is my first Claude Code project.
```

(For more templates and examples, see the [CLAUDE.md Configuration Guide](./Configuration-(CLAUDE.md)) page.)

**Step 2: Start Claude Code**

From your project directory, run:
```bash
claude
```

**Step 3: Ask Claude about your project**

Type this in your Claude Code session:
```
What do you know about this project?
```

Claude should mention your CLAUDE.md file and confirm it's reading your configuration.

**Step 4: Check session status**

Run:
```
/status
```

You should see your `CLAUDE.md` listed in the loaded configuration files.

**Step 5: Clean exit**

Type:
```
/quit
```

Congratulations—you've completed your first session. You're now ready to explore more advanced features.

---

**Next steps:**
- Explore the [Configuration Guide](./Configuration-(CLAUDE.md)) for detailed CLAUDE.md options
- Learn about [MCP Servers](./MCP-Servers) to extend Claude Code's capabilities
- Check out the [Plugin System](./Plugins) to add specialized tools
