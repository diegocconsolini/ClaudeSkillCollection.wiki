# Workflow - Code Review Session

Optimized setup for code review tasks.

---

## Session Setup

### Environment

```bash
# Standard session - no special config needed
claude
```

### Recommended MCP Servers

```bash
# GitHub integration (for PR context)
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

---

## CLAUDE.md Additions

Add to your project CLAUDE.md:

```markdown
## Code Review Standards

### What to Check
- Logic correctness
- Error handling
- Security vulnerabilities
- Performance implications
- Code style consistency
- Test coverage

### Review Format
1. Summary of changes
2. Concerns (if any)
3. Suggestions
4. Approval status
```

---

## Review Prompts

### PR Review

```
Review PR #123. Focus on:
1. Logic correctness
2. Security issues
3. Performance concerns
4. Code style

Provide summary with concerns and suggestions.
```

### File Review

```
Review src/auth/login.ts for:
- Security vulnerabilities
- Error handling
- Edge cases

List issues by severity.
```

### Diff Review

```
Review this diff:
[paste diff]

Identify potential issues and improvements.
```

---

## Using Subagents

For large reviews, delegate to subagents:

```
Review this PR using subagents:
1. Use code-analyzer to check security
2. Use code-reviewer to check style and patterns
3. Summarize findings
```

---

## Review Checklist Template

```markdown
## Code Review: [PR/File Name]

### Summary
[One-paragraph summary of changes]

### Security
- [ ] No hardcoded secrets
- [ ] Input validation present
- [ ] SQL injection protected
- [ ] XSS prevented

### Logic
- [ ] Edge cases handled
- [ ] Error handling adequate
- [ ] No obvious bugs

### Performance
- [ ] No N+1 queries
- [ ] No unnecessary loops
- [ ] Appropriate caching

### Style
- [ ] Follows project conventions
- [ ] Clear naming
- [ ] Adequate comments

### Tests
- [ ] Tests included
- [ ] Edge cases tested
- [ ] Tests pass

### Decision
- [ ] Approved
- [ ] Approved with suggestions
- [ ] Changes requested
```

---

## Example Session

```
User: Review the authentication changes in PR #45

Claude: I'll review PR #45. Let me fetch the changes...

[Reviews code]

## Code Review: PR #45 - Add OAuth2 Support

### Summary
Adds Google OAuth2 authentication alongside existing
email/password login.

### Security
✅ Tokens properly validated
✅ State parameter prevents CSRF
⚠️ Consider adding token expiration check

### Logic
✅ Error handling adequate
⚠️ Edge case: Handle revoked tokens

### Suggestions
1. Add token refresh logic
2. Log authentication failures
3. Add rate limiting to OAuth endpoint

### Decision
Approved with suggestions above.
```

---

## Tips

1. **Be specific** - Ask for focus areas
2. **Use context** - Share relevant standards
3. **Iterate** - Review, fix, re-review
4. **Document** - Save review templates

---

## See Also

- [Debugging Workflow](Examples-Workflow-Debugging) - Debug sessions
- [Data Analysis Workflow](Examples-Workflow-Data-Analysis) - Data work
- [Context Optimization](Context-Reduction-Strategies) - Save context
