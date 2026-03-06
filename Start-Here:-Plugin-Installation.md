# Plugin Installation Guide

This guide shows how to install and use Claude plugins from the Security & Compliance Marketplace.

## Claude Code Installation

Claude Code plugins are installed via the command line interface.

**Step 1: Add the marketplace**

```bash
/plugin marketplace add diegocconsolini/ClaudeSkillCollection
```

Always use the GitHub `owner/repo` format. Do not use local paths.

**Step 2: Install a plugin**

```bash
/plugin install <plugin-name>@security-compliance-marketplace
```

Replace `<plugin-name>` with the plugin you want (e.g., `gdpr-auditor`, `pdf-smart-extractor`).

**Step 3: Enable and restart**

```bash
/plugin
```

Toggle the plugin on, then restart Claude Code to activate it.

## Claude Desktop Installation

Claude Desktop uses a different installation method through the graphical interface.

1. Download the ZIP file from the `claude-desktop-skills/packages/` directory in the ClaudeSkillCollection repository
2. Open Claude Desktop application
3. Navigate to Skills menu
4. Click "Import Skill"
5. Select the ZIP file you downloaded
6. The skill is now available in Claude Desktop

**Note:** 8 of 9 skills are available for Claude Desktop. The `plugin-security-checker` is pending size optimization and currently exceeds the 30MB uncompressed limit.

## Available Plugins

| Plugin | Version | Category | Description |
|--------|---------|----------|-------------|
| plugin-security-checker | 3.2.0 | Security | Scan plugins for vulnerabilities (91 agents) |
| gdpr-auditor | 1.2.0 | Security | GDPR compliance auditing |
| cybersecurity-policy-generator | 1.2.0 | Security | Generate policies from 51 templates |
| incident-response-playbook-creator | 2.2.0 | Security | IR playbooks (11 scenarios) |
| security-report-builder | 1.2.0 | Security | Executive-ready security reports |
| pdf-smart-extractor | 2.2.0 | Productivity | Extract large PDFs (12-103x reduction) |
| xlsx-smart-extractor | 2.2.0 | Productivity | Extract Excel workbooks (20-100x reduction) |
| docx-smart-extractor | 2.2.0 | Productivity | Extract Word documents (10-50x reduction) |
| chrome-devtools-optimizer | 1.0.1 | Productivity | Reduce DevTools token usage 70-80% |
| claude-guide | 1.0.0 | Productivity | Documentation navigator |

## Verify Installation

After installation, verify that your plugins are installed and enabled:

```bash
/plugin
```

This displays all installed plugins and their current status. Green checkmarks indicate enabled plugins.

## Next Steps

- Review [Quick Reference](Quick-Reference.md) for common plugin commands
- Visit the [Configuration Guide](Configuration-Guide.md) to customize plugin behavior
- Check [Troubleshooting](Troubleshooting.md) if you encounter any issues
