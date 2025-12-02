# Aline

**Run multiple agents with transparency and control — built for teams.**

Aline transforms how teams work with AI agents by making every action transparent, every decision reversible, and every collaboration seamless. Whether you're running one agent or orchestrating dozens across your team, Aline ensures you always know what happened, why it happened, and gives you complete control to revert, merge, or build upon any step.

## Four pillars of team agent orchestration

### 1. 🔍 Transparent — See what your agents did and why

Every agent action is automatically recorded with full context and rationale. You'll never wonder "what changed?" or "why did the agent do that?" again.

- **Complete audit trail**: Every interaction, decision, and modification is logged with timestamps and attribution
- **Reasoning captured**: Not just what the agent did, but why — the rationale behind every choice
- **Who did what**: Track which team member initiated which agent, and what resulted from each session
- **Searchable history**: Query past agent sessions to understand how decisions evolved over time

**Example**: Your agent fixed a bug last week. With Aline, you can see exactly which files changed, what the agent's reasoning was, and who reviewed it — all in one timeline.

### 2. ⏮️ Controllable — Revert to any step you want

Agents make mistakes. When they do, you shouldn't have to manually undo hours of changes. Aline gives you Git-like control over your entire agent workflow.

- **One-click rollback**: Revert to any previous checkpoint or step instantly
- **Selective undo**: Cherry-pick which changes to keep and which to discard
- **Fork and explore**: Branch from any point to try different approaches without losing your main line of work
- **Replay & reproduce**: Re-run agent sessions from any checkpoint to reproduce results or debug issues

**Example**: An agent refactored your codebase but introduced subtle bugs. Instead of manual cleanup, revert to the exact step before the refactor, or selectively keep only the parts that worked.

### 3. 🤝 Born for teamwork — Merge multiple agents seamlessly

Modern teams run multiple agents in parallel. Aline makes collaboration natural, whether it's different agents working on the same codebase or different team members coordinating their AI workflows.

- **Multi-agent merging**: Combine work from multiple agents into a coherent timeline with conflict resolution
- **Cross-user sync**: When teammates push their agent sessions, you get their full context — not just code changes
- **Contextual handoffs**: Pick up exactly where a teammate left off, with all the agent's reasoning intact
- **Collaborative review**: See all agents' contributions side-by-side, with clear attribution and rationale

**Example**: Alice runs an agent to analyze performance bottlenecks. Bob runs another to optimize database queries. Aline merges both sessions, highlights overlaps, and lets your team build a unified optimization plan.

### 4. 🔒 Privacy-focused — Agent-memory protocol keeps you safe

Teams work with sensitive data: API keys, customer information, proprietary code. Aline implements a privacy-first agent-memory protocol that gives you fine-grained control over what gets shared and what stays private.

- **Scoped memory**: Project, user, and team-level isolation — memory never leaks across boundaries
- **Explicit sharing**: Nothing is shared by default. You choose what to sync and with whom
- **Encrypted storage**: Sensitive context can be encrypted and requires proper access to decrypt
- **Privacy redaction**: Review and redact sensitive information before sharing with your team

**Example**: Your agent accessed production credentials during debugging. Aline automatically flags sensitive data, lets you redact it, and ensures it never leaves your local machine unless you explicitly approve.

---

## How it works

Aline operates as a **MCP (Model Context Protocol) server** that integrates with your AI agents and development tools. Once installed, it runs quietly in the background and automatically:

1. **Records agent sessions**: Every agent interaction becomes a step in your project timeline
2. **Captures rationale**: Not just actions, but the reasoning behind each decision
3. **Enables time travel**: Create checkpoints, revert to any point, or fork new explorations
4. **Syncs with your team**: When you push to GitHub, Aline can include agent context so teammates get full continuity


### Real team workflow

**Monday morning**: Sarah investigates a performance issue with an agent. The agent profiles the code, identifies a slow database query, and proposes an optimization. Aline records the full session.

**Monday afternoon**: Sarah pushes her work. Aline includes the agent session in the commit.

**Tuesday**: James pulls the latest code. Aline reconstructs Sarah's agent session, showing him exactly what was discovered and why.

**Tuesday afternoon**: James runs his own agent to implement the optimization. Aline merges both sessions into a unified timeline.

**Wednesday**: During code review, the team sees both agents' reasoning side-by-side, making it easy to validate the approach and approve the change.

## Quick start

Install Aline with a single command:

### For Claude Code users

```bash
claude mcp add --scope user --transport stdio aline -- npx -y aline-ai@latest
```

Verify installation:

```bash
claude mcp list
```

You should see:

```text
aline: npx -y aline-ai@latest  — ✓ Connected
```

That's it. Aline is now recording your agent sessions automatically.


---

## Common use cases

### Onboarding new team members
New engineers can replay the project's agent timeline to understand architectural decisions, see what's been tried, and why certain approaches were chosen — weeks of context in minutes.

### Incident response & debugging
When something breaks, see exactly which agent session introduced the issue, review the rationale, and revert to the last known good state instantly.

### Multi-agent workflows
Run specialized agents in parallel (one for security analysis, one for performance, one for testing) and merge their insights into a unified action plan.

### Code review & auditing
Review not just code changes, but the agent reasoning that led to those changes. Understand intent and validate approach before merging.

### Research & experimentation
Fork your agent timeline, try different approaches, compare results, and merge the best ideas — all without losing any exploration work.

---

## Why the agent-memory protocol matters

Traditional AI agents have no memory beyond a single session. Aline implements the **Agent-Memory Protocol (AMP)** to give teams persistent, shareable, and secure context.

### The three pillars of AMP

**1. Scoped isolation**
Memory is namespaced by project, user, and team. Your personal agent sessions stay private until you choose to share them. No accidental leaks across projects or teams.

**2. Explicit sharing**
Nothing is shared by default. When you push to your team repository, you choose which sessions to include. Sensitive debugging sessions can stay local forever.

**3. Protected storage**
Sensitive context (credentials, PII, proprietary code) can be encrypted at rest. Access requires proper authentication, and you can redact information before sharing.

This means you get the collaboration benefits of shared agent context without compromising on privacy or security.

---

## FAQ

**Q: Does Aline slow down my agents?**
No. Recording happens asynchronously and adds negligible overhead. Your agents run at full speed.

**Q: What if I don't want to share a session?**
Use `aline hide` to redact specific sessions before pushing. They'll be removed from the shared timeline but preserved locally.

**Q: Can I use Aline with multiple AI platforms?**
Yes. Aline works with any MCP-compatible agent system (Claude, GPT-4, local models, etc.).

**Q: How much storage does it use?**
Sessions are stored as compact JSON. A typical project with hundreds of agent interactions uses less than 10MB.

**Q: What happens if two agents conflict?**
Aline surfaces conflicts with full context, showing both agents' reasoning. You choose how to resolve them.

**Q: Is this open source?**
Yes. MIT licensed. Contributions welcome.

---

## Get started

```bash
# Install for Claude Code
claude mcp add --scope user --transport stdio aline -- npx -y aline-ai@latest

# Navigate to your project
cd your-project

# Start using agents — Aline records automatically
# Search your team's agent history
aline search "performance optimization"
```

**Join teams building with transparency and control.**

---

## Contributing

Contributions, issues, and feature requests are welcome. Check out our [GitHub repository](https://github.com/sharemind/Aline) for guidelines and development setup.

## License

MIT — see [LICENSE](LICENSE)
