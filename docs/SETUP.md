# Running the agent team in Claude Code

1. Install Claude Code, then in this repo folder run `claude`.
2. The subagents in `.claude/agents/` load automatically. Run `/agents` to confirm you see: orchestrator, data-generator, backend-dev, frontend-dev, qa.
3. Start with the orchestrator:
   > Use the orchestrator agent. Stage 1: finalize docs/schema.md, then have data-generator produce 4 to 5 fake companies with messy financials and ground truth.
4. Then have qa verify stage 1, and continue:
   > Use the orchestrator. Stage 2: backend-dev builds ingestion, mapping and analytics; qa checks against data/truth.
   > Stage 3: frontend-dev builds the dashboard; qa smoke-tests it.
5. To create or edit agents yourself: `/agents` > Create new agent, or edit the markdown files (frontmatter: name, description, tools; body is the system prompt).
Tip: the orchestrator is the only agent that delegates, so always start prompts with it.
