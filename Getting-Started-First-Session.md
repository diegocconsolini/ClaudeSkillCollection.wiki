# First Session

Walk through your first Claude Code experience.

---

## Before You Start

Ensure you have:
- [Installed Claude Code](Getting-Started-Installation)
- Authenticated (`claude auth`)
- A project to work on

---

## Step 1: Navigate to Project

```bash
cd /path/to/your/project
```

Claude works best in a project context.

---

## Step 2: Start Claude

```bash
claude
```

You'll see a welcome message and prompt:

```
Claude Code v1.x.x
Ready to help with your project.

>
```

---

## Step 3: Explore

Good first questions:

```
> What is this project about?
```

```
> Give me an overview of the codebase structure
```

```
> What are the main technologies used?
```

Claude will read files and provide insights.

---

## Step 4: Try Basic Tasks

### Read a File

```
> Show me the main entry point
```

### Find Something

```
> Where is authentication handled?
```

### Understand Code

```
> Explain how the database connection works
```

---

## Step 5: Make a Change

### Simple Edit

```
> Add a comment explaining what the main function does
```

Claude will show proposed changes and ask for confirmation.

### Fix a Bug

```
> This test is failing: [paste error]
> Help me fix it
```

---

## Step 6: Use Commands

### Help

```
> /help
```

Shows available commands.

### Status

```
> /status
```

Shows session information.

### Exit

```
> /quit
```

Ends the session.

---

## Understanding Responses

Claude will:

1. **Read files** when needed
2. **Show reasoning** for decisions
3. **Propose changes** before making them
4. **Ask clarification** when unsure

---

## What Claude Can Do

### In Your First Session

- Explore and explain code
- Answer questions about the project
- Make small edits
- Run commands (with approval)
- Search for patterns

### As You Learn More

- Complex refactoring
- Multi-file changes
- Integration with MCP servers
- Automated workflows

---

## Tips for Beginners

### Be Specific

```
# ❌ Vague
> Make it better

# ✅ Specific
> Add input validation to the login form
```

### Provide Context

```
> I'm seeing this error when I run npm test:
> [paste error]
>
> The test file is src/auth.test.ts
```

### Ask for Explanations

```
> Before making changes, explain what you're going to do
```

---

## Common First Session Tasks

| Task | Example Prompt |
|------|----------------|
| Explore | "What does this project do?" |
| Find code | "Where is the API endpoint for users?" |
| Understand | "Explain this function to me" |
| Small fix | "Fix the typo in this file" |
| Add feature | "Add a loading spinner to this component" |

---

## What to Expect

### Speed

- Simple tasks: Seconds
- File reading: A few seconds
- Complex tasks: May take longer

### Accuracy

- Claude is very capable but not perfect
- Always review proposed changes
- Test after modifications

### Learning

- Claude learns your project as you work
- Provide CLAUDE.md for consistent context

---

## Next Steps

After your first session:

1. Create a [CLAUDE.md](Configuration-CLAUDE-md) file
2. Review [Commands](Reference-Commands)
3. Explore [Examples](Examples)
4. Try [Workflow Patterns](Session-Workflow-Patterns)

---

## See Also

- [Quick Reference](Getting-Started-Quick-Reference) - Commands cheat sheet
- [CLAUDE.md Guide](Configuration-CLAUDE-md) - Project configuration
- [Session Management](Session-Management) - Session strategies
