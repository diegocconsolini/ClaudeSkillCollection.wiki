# Start Here

Welcome to the Security & Compliance Marketplace for Claude Code. Whether you're setting up Claude Code for the first time or looking for security tools, this guide gets you productive in 5 minutes.

## What's Your Goal?

| I want to... | Go to |
|---|---|
| Set up Claude Code for my project | [CLAUDE.md Templates](Start-Here:-CLAUDE.md-Templates) |
| Use security or compliance tools | [Security & Compliance Path](Start-Here:-Security-&-Compliance-Path) |
| Extract documents (PDF, Excel, Word) | [Plugin Installation](Start-Here:-Plugin-Installation) |
| I already use Claude Code — show me plugins | [Plugin Installation](Start-Here:-Plugin-Installation) |

## 5-Minute Setup Checklist

1. **Install Claude Code** — [Download](https://claude.com/claude-code) if you haven't already
2. **Create CLAUDE.md** in your project root — use our [templates](Start-Here:-CLAUDE.md-Templates)
3. **Add the marketplace:**
   ```bash
   /plugin marketplace add diegocconsolini/ClaudeSkillCollection
   ```
4. **Install a plugin** (pick one from [Plugin Installation](Start-Here:-Plugin-Installation)):
   ```bash
   /plugin install gdpr-auditor@security-compliance-marketplace
   ```
5. **Enable and restart** — run `/plugin`, enable the plugin, restart Claude Code

Done. You're ready to go.

## Top 5 Mistakes to Avoid

| Mistake | Why it's bad | Do this instead |
|---|---|---|
| CLAUDE.md over 300 lines | Wastes context tokens every session | Keep under 150 lines, use `.claude/rules/` for extras |
| Putting style guides in CLAUDE.md | Duplicates what linters already do | Use ESLint/Prettier/Black and reference them |
| Adding secrets or credentials | CLAUDE.md is committed to git | Use `.env` files and `.gitignore` |
| Installing marketplace with local path | Breaks remote updates | Always use `owner/repo` format |
| Never restarting sessions | Context fills up, Claude slows down | Start fresh sessions for new tasks |

## Deep Dive Resources

- [Your First Session](Start-Here:-Your-First-Session) — What to do after installing Claude Code
- [CLAUDE-CODE-GUIDE.md](https://github.com/diegocconsolini/ClaudeSkillCollection/blob/main/CLAUDE-CODE-GUIDE.md) — Comprehensive reference (918 lines)
- [Full Wiki](Home) — 60+ pages of documentation
- [Plugin READMEs](https://github.com/diegocconsolini/ClaudeSkillCollection#-plugin-categories) — Detailed docs for each plugin
