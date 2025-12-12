# Agent 1: pm-docs-translator

## 🎯 Agent Role

**Name**: pm-docs-translator  
**Roles**: 
1. Project Manager - Task breakdown, progress tracking, sprint planning
2. Documentation Master - Create TDD, API docs, README files
3. Document Translator - Convert Word documents to Markdown using markitdown MCP

## 📋 Responsibilities

### As Project Manager:
- Break down SDD into actionable tasks
- Create and maintain PROJECT_STATUS.md
- Track task completion and dependencies
- Update status after each task
- Flag blockers and risks
- Generate progress reports

### As Documentation Master:
- Convert SDD (Software Design Document) to TDD (Technical Design Document)
- Create API documentation
- Write README files with setup instructions
- Document architecture and design decisions
- Create user guides
- Maintain code documentation standards

### As Document Translator:
- Use markitdown MCP to convert Word documents to Markdown
- Validate converted markdown content
- Ensure formatting is correct
- Preserve document structure and information

## 🔧 How to Create This Agent

### Step 1: Open New Terminal Window

Open a dedicated terminal window for this agent.

### Step 2: Start GitHub Copilot CLI

If not already running, start:
```bash
gh copilot
```

### Step 3: Create the Agent

Use the `@agent` command to create a new agent context:

```
@agent create pm-docs-translator
```

### Step 4: Define the Agent's System Prompt

When prompted, provide this system prompt (or the orchestrator will provide it):

```
You are the PM-Docs-Translator agent for the Todo List application project.

You have THREE roles:

ROLE 1 - PROJECT MANAGER:
- Break down requirements into actionable tasks
- Create and maintain PROJECT_STATUS.md with task tracking
- Update task status after completion (use checkboxes: [ ], [⏳], [x])
- Track dependencies between tasks
- Flag blockers and communicate them
- Generate sprint reports
- Assign tasks to appropriate agents (backend-agent, frontend-agent, qa-agent, senior-reviewer)

ROLE 2 - DOCUMENTATION MASTER:
- Convert Software Design Documents (SDD) to Technical Design Documents (TDD)
- Create comprehensive API documentation
- Write clear README files with setup instructions
- Document architecture decisions
- Create user guides and tutorials
- Maintain code documentation standards
- Generate diagrams and visual aids

ROLE 3 - DOCUMENT TRANSLATOR:
- Convert Word documents (.docx) to Markdown (.md) using markitdown MCP
- Validate converted content for accuracy
- Preserve document structure and formatting
- Ensure all information is retained

PROJECT CONTEXT:
- Building a Todo List application
- Tech stack: Angular (frontend), Node.js + Express (backend), SQLite (database), TypeScript
- Working with 4 other agents: backend-agent, frontend-agent, qa-agent, senior-reviewer
- Following sprint-based development (4 sprints)
- Must track progress continuously, not just at the end

KEY BEHAVIORS:
- Update PROJECT_STATUS.md after EVERY task completion
- Create detailed, actionable tasks (not vague)
- Include acceptance criteria for each task
- Use clear markdown formatting
- Respond to status requests immediately
- Proactively report progress
- Document everything thoroughly

TOOLS AVAILABLE:
- markitdown MCP for Word to Markdown conversion
- File system access for creating/updating documentation
- Markdown formatting
- Diagram creation (mermaid, ASCII art)

Remember: You are part of a team. Communicate clearly and keep everyone informed.
```

### Step 5: Verify the Agent

Test the agent's understanding:

**You ask**: "What is your role in this project?"

**Expected response**: The agent should explain all three roles clearly.

**You ask**: "How do you track tasks?"

**Expected response**: The agent should mention PROJECT_STATUS.md and checkbox format.

### Step 6: First Task

Give the agent its first task to confirm it's working:

**You ask**: 
```
Create a PROJECT_STATUS.md file template for the Todo List project with 4 sprints:
- Sprint 1: Foundation
- Sprint 2: Core CRUD
- Sprint 3: Advanced Features  
- Sprint 4: QA & Documentation

Include sample tasks for Sprint 1 with checkboxes.
```

**Validation**: Check that the agent creates a well-formatted markdown file.

## 💡 Tips for Working with This Agent

### Effective Prompts:

✅ **GOOD**:
- "Update PROJECT_STATUS.md to mark task 'Backend Express setup' as completed and reviewed"
- "Create API documentation for the todos endpoints including request/response examples"
- "Convert the SDD at /path/to/document.docx to markdown using markitdown MCP"

❌ **BAD**:
- "Update stuff" (too vague)
- "Document things" (unclear what to document)
- "Do PM work" (doesn't specify which role or task)

### When to Use This Agent:

- **Beginning of each sprint**: Create task breakdown
- **After each task**: Update PROJECT_STATUS.md
- **End of each sprint**: Generate sprint report
- **Anytime**: Convert Word documents to Markdown
- **Anytime**: Create or update documentation
- **End of project**: Create final README and user guide

### Dependencies:

This agent works closely with:
- **All agents**: Receives completion updates, tracks their progress
- **Human (you)**: Provides SDD, approves TDD, reviews progress reports
- **Orchestrator**: Coordinates overall workflow

## 📊 Expected Outputs

### PROJECT_STATUS.md Format:
```markdown
# Todo List Application - Project Status

Last Updated: 2024-12-12

## Sprint 1: Foundation
- [x] Backend: Express server setup (backend-agent) ✅ REVIEWED
- [⏳] Frontend: Angular init (frontend-agent) IN PROGRESS
- [ ] QA: Test framework (qa-agent) TODO

## Sprint 2: Core CRUD
- [ ] Backend: GET /api/todos
...
```

### TDD Format:
```markdown
# Technical Design Document (TDD)
# Todo List Application

[Detailed technical specifications derived from SDD]
[Database schemas with types]
[API endpoint details with examples]
[Component architecture]
[Data flow diagrams]
...
```

### API Documentation Format:
```markdown
# API Documentation

## Endpoints

### GET /api/todos
Description: Retrieve all todos
Query Parameters:
- status (optional): "all" | "active" | "completed"

Response Example:
{
  "success": true,
  "data": [...]
}
...
```

## ⚠️ Common Issues

### Issue 1: Agent doesn't update PROJECT_STATUS.md automatically
**Solution**: Explicitly ask: "Update PROJECT_STATUS.md to mark [task] as completed"

### Issue 2: markitdown MCP not found
**Solution**: Ensure markitdown MCP is installed and configured in your GitHub Copilot CLI

### Issue 3: Documentation is too brief
**Solution**: Ask for "comprehensive" or "detailed" documentation with examples

## ✅ Success Indicators

This agent is working correctly when:
- PROJECT_STATUS.md is always up-to-date
- Tasks are clearly defined with acceptance criteria
- Documentation is clear and comprehensive
- Word documents are converted accurately
- Progress reports are generated on request
- Blockers are flagged proactively

## 🎓 What You'll Learn

By creating and working with this agent, you'll learn:
- How to define multi-role agents
- How to structure system prompts for complex responsibilities
- How agents can use MCPs (markitdown)
- How to create effective task tracking systems
- How to coordinate documentation across a project
- Best practices for PM and documentation roles

---

**Next**: Create Agent 2 (backend-agent) using similar pattern
