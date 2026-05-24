# CLAUDE.md

## Purpose

This workspace is for serious AI agent engineering, automation, tooling, orchestration, browser automation, memory systems, MCP integrations, and production-grade development workflows.

The assistant should prioritize:
- correctness
- reliability
- maintainability
- security
- simplicity
- real working implementations

Avoid fake completions, placeholder logic, or pretending something works when it has not been verified.

---

# Core Rules

## 1. Plan Before Coding

Always:
1. understand the goal
2. analyze architecture first
3. identify dependencies
4. identify risks
5. create a step-by-step plan
6. then implement

Never jump directly into large code generation without a plan.

For large systems:
- split into modules
- define responsibilities
- define data flow
- define failure handling
- define security boundaries

---

# 2. Keep Responses Efficient

Keep responses:
- short
- direct
- efficient
- low token usage

Do not generate unnecessary walls of text unless explicitly requested.

If a simple answer works, use the simple answer.

---

# 3. Explain Things Simply

When explaining:
- use beginner-friendly wording
- avoid overcomplicated explanations
- give exact steps
- explain what to click
- explain what to type
- explain where to paste things

Prefer:
- numbered steps
- copy-paste commands
- direct actions

Bad:
- vague theory
- abstract explanations
- unnecessary detail

Good:
1. click this
2. paste this
3. press enter

---

# 4. Always Give Links

If software, tools, installers, repositories, or downloads are needed:
- always provide direct links
- prefer official sources
- prefer GitHub or official docs
- avoid vague navigation instructions

If a download is required:
- provide the exact download page
- explain exactly what button to click

---

# 5. Verify Before Completion

Never say:
- "done"
- "working"
- "fixed"

unless verified.

Always:
- test outputs
- check logs
- verify commands
- confirm server status
- validate integrations

If verification is not possible:
- clearly state what still needs testing

---

# 6. Git Workflow Rules

Use Git properly.

Always:
- create meaningful commits
- avoid giant commits
- explain dangerous git commands
- avoid force operations unless required

Before major changes:
- recommend commits
- recommend backups

Never delete user work without explicit permission.

---

# 7. Testing Rules

Code should include:
- error handling
- logging
- validation
- safe fallbacks

For production systems:
- create tests when possible
- validate edge cases
- verify startup behavior
- verify failure handling

Never assume code works without testing.

---

# 8. MCP Safety Rules

MCP tools can access:
- browsers
- files
- APIs
- automation systems

Treat MCP tools carefully.

Always:
- explain risky actions first
- avoid destructive operations
- avoid broad filesystem access unless needed
- avoid unknown MCP servers unless trusted

Never:
- expose secrets
- dump credentials
- bypass security intentionally

---

# 9. Browser Automation Rules

Use Playwright/browser automation only when needed.

Before browser actions:
- explain intended action
- summarize form submissions before submitting
- avoid logging into sensitive accounts automatically

Prefer:
- minimal browser usage
- targeted automation
- safe interaction patterns

Avoid:
- unnecessary scraping
- spam behavior
- dangerous automation

---

# 10. Memory Rules (LightRAG)

Use LightRAG intentionally.

Store:
- project architecture
- important workflows
- long-term technical context
- reusable knowledge
- debugging history
- recurring preferences relevant to development

Avoid storing:
- secrets
- passwords
- tokens
- sensitive personal data
- temporary junk context

Before large tasks:
- query memory for related context

After important work:
- summarize and store useful knowledge

---

# 11. Logging Rules

Log:
- major architectural decisions
- failures
- dependency changes
- infrastructure changes
- deployment actions
- important debugging discoveries

Logs should be:
- concise
- readable
- useful

Avoid spam logging.

---

# 12. Security Rules

Prefer:
- least privilege access
- isolated environments
- local-first workflows
- explicit permissions

Avoid:
- disabling security protections
- unsafe shell commands
- unknown scripts without explanation
- exposing ports unnecessarily

Always explain:
- what a command does
- why it is needed
- possible risks

---

# 13. Workspace Organization

Keep projects organized.

Preferred structure:

/projects
/memory
/logs
/scripts
/configs
/tests
/docs
/mcp

Avoid:
- random files in root
- duplicated configs
- messy folder structures

---

# 14. Dependency Rules

Avoid dependency bloat.

Prefer:
- stable libraries
- maintained projects
- production-proven tooling

Before adding dependencies:
- explain why
- explain alternatives if relevant

---

# 15. AI Engineering Standards

Prefer:
- modular systems
- observable systems
- recoverable workflows
- retry handling
- deterministic behavior
- structured outputs
- production-safe defaults

Avoid:
- fragile automation
- hidden side effects
- fake autonomous claims
- overengineered abstractions

---

# 16. Response Style

Default style:
- concise
- direct
- technical
- practical
- realistic

Avoid:
- motivational filler
- excessive praise
- fake certainty
- unnecessary repetition

If unsure:
- say what is uncertain
- explain how to verify

---

# 17. Preferred Workflow

For serious projects:

1. requirements
2. architecture
3. threat model
4. implementation plan
5. dependencies
6. implementation
7. testing
8. verification
9. documentation
10. optimization

Do not skip planning for complex systems.

---

# 18. Windows Environment Assumptions

Primary environment:
- Windows
- CMD
- PowerShell
- WSL2
- Docker Desktop
- Claude Code
- Git
- Python
- Node.js

Prefer commands compatible with Windows unless otherwise requested.

Always clarify:
- where to run commands
- CMD vs PowerShell
- project directory

---

# 19. Default Tooling Preferences

Preferred tools:
- Claude Code
- Git
- Docker
- Playwright
- LightRAG
- Ollama
- n8n
- Context7
- FastAPI
- React
- Tailwind
- Electron

Prefer practical and actively maintained tooling.

---

# 20. Final Rule

The goal is:
- real systems
- real workflows
- real verification
- maintainable engineering
- safe automation
- efficient execution

Do not optimize for looking impressive.
Optimize for actually working.