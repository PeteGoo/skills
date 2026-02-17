# Claude Code Skills

A collection of reusable [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills. Skills are slash-command workflows defined in `SKILL.md` files that extend Claude Code with domain-specific capabilities.

## Skills

### dubplanner-plan-spec

**Location:** `skills/dubplanner-plan-spec/SKILL.md`

Takes tasks from a spec (e.g. an agent-os spec) and plans them out in a Linear project using dubplanner-compatible week labels, assigning work to appropriate team members.

**What it does:**
- Connects to Linear via MCP to read projects, create issues, and manage assignments
- Breaks spec tasks into developer-sized issues with acceptance criteria and technical details
- Assigns issues to team members based on their strengths (Backend, Frontend, Database, Cloud)
- Schedules work across weeks using dubplanner week labels (Week1, Week2, etc.)
- Creates parent/child issue hierarchies with dependency tracking (Blocks/BlockedBy)

**Workflow:**
1. Confirm the Linear project (or create a new one)
2. Confirm the spec to plan from
3. Confirm project members and their capability strengths
4. Generate a plan with issue assignments and weekly scheduling
5. Present the plan for review
6. Create the issues in Linear

---

## Adding a New Skill from a Local Environment

When asked to add a new skill to this repo from a local `~/.claude/skills` directory, follow these steps:

### 1. Copy the skill into the repo

```bash
cp -r ~/.claude/skills/<skill-name> /path/to/this/repo/skills/
```

### 2. Commit and push

Stage the new skill directory, write a commit message that names the skill and briefly describes what it does, then push.

### 3. Update this README

Add a new section under **## Skills** following the existing pattern:

```markdown
### <skill-name>

**Location:** `skills/<skill-name>/SKILL.md`

<One-line description from the SKILL.md frontmatter.>

**What it does:**
- <Bullet points summarising the key capabilities>

**Workflow:**
1. <Numbered steps if the skill defines a multi-step workflow>
```

Read the `SKILL.md` to extract the description, capabilities, and workflow steps. Keep the summary concise but complete enough that someone can decide whether the skill is relevant without reading the full SKILL.md.

### 4. Commit the README update

Commit the README change separately with a message like `docs: add <skill-name> to README`.

### 5. Push

Push both commits to the remote.
