# ITERATION 2: QUICK START PROMPTS

## 🚀 Essential Prompts for Fast Execution

This file contains the **exact prompts** you need to execute Iteration 2 quickly. Copy and paste these when working with the Orchestrator agent.

---

## 📋 PROMPT 1: Automated Agent Creation

```
I want you to create a complete multi-agent team for building a Todo List application.

Reference the design requirements at: /home/macbookpro12-1/Documents/Projects/CliAgentsPOC/design-requirements.txt

Create these 5 agents in separate terminal sessions:
1. pm-docs-translator (Project Manager + Documentation Master + Document Translator)
2. backend-agent (Node.js/Express/SQLite Backend Developer)
3. frontend-agent (Angular/TypeScript Frontend Developer)
4. qa-agent (QA Engineer / Test Engineer)
5. senior-reviewer (Senior Code Reviewer)

For each agent:
- Open a new terminal session
- Create the agent with @agent command
- Give it a comprehensive system prompt appropriate for its role
- Test that it understands its responsibilities
- Introduce it to me

After all agents are created, hold a "Team Kickoff Meeting" where you:
- Introduce each agent formally
- Explain their roles and responsibilities
- Present the project goals and timeline
- Explain the workflow (4 sprints, parallel development, continuous review)

Let's begin!
```

---

## 📋 PROMPT 2: Sprint 1 - Foundation

```
Start Sprint 1: Foundation

GOALS:
- Backend: Express + TypeScript server setup, SQLite database schema, seed data
- Frontend: Angular project initialization, basic routing, Material UI setup
- QA: Test framework configuration (Jest, Jasmine/Karma)
- PM: Create PROJECT_STATUS.md with all tasks

PROCESS:
1. Assign tasks to all agents to work in parallel
2. Monitor their progress
3. Have senior-reviewer review code as it's completed
4. Coordinate any dependencies
5. Report back to me with a Sprint 1 Daily Standup report

VALIDATION:
- Backend server running on http://localhost:3000
- Database schema created with 5 sample todos
- Frontend running on http://localhost:4200
- Tests can be executed

Begin Sprint 1!
```

---

## 📋 PROMPT 3: Sprint 1 Validation Request

```
Show me the validation that Sprint 1 is complete:

1. Test the backend health check endpoint
2. Query the database to show todos exist
3. Show the frontend is running
4. Run the test suites (backend and frontend)

Provide clear evidence that all Sprint 1 deliverables are working.
```

---

## 📋 PROMPT 4: Sprint 2 - Core CRUD

```
Start Sprint 2: Core CRUD Operations

GOALS:
- Backend: All REST API endpoints (GET, POST, PUT, DELETE) with validation and error handling
- Frontend: TodoService, TodoListComponent, TodoItemComponent, TodoFormComponent, full CRUD integration
- QA: Comprehensive API tests and component tests
- Senior Review: Continuous code review of all implementations

PROCESS:
1. Coordinate backend-agent and frontend-agent to work in parallel
2. Backend implements API endpoints
3. Frontend implements components and integrates with API
4. QA writes tests for both
5. Senior-reviewer reviews all code continuously
6. Report back with Sprint 2 Daily Standup

VALIDATION:
- All CRUD operations work end-to-end via UI
- Tests pass with good coverage (80%+ backend, 70%+ frontend)
- Data persists in database
- Code is reviewed and approved

Begin Sprint 2!
```

---

## 📋 PROMPT 5: Sprint 2 Demo Request

```
Demonstrate that Sprint 2 is complete:

1. Show me creating a new todo via the UI
2. Show me editing a todo
3. Show me marking a todo as complete
4. Show me deleting a todo
5. Run both test suites and show results
6. Show test coverage reports

Provide step-by-step validation with actual commands and outputs.
```

---

## 📋 PROMPT 6: Sprint 3 - Advanced Features

```
Start Sprint 3: Advanced Features

GOALS:
- Backend: Search endpoint, status filtering, query optimization
- Frontend: SearchBarComponent, FilterBarComponent, tag management, UI polish, animations
- QA: Test search and filter functionality, mobile testing, accessibility validation
- Senior Review: Performance and code quality review

PROCESS:
1. Backend implements search and optimization
2. Frontend implements search UI, filters, and polish
3. QA tests new features
4. Senior-reviewer ensures quality
5. Report back with Sprint 3 Daily Standup

VALIDATION:
- Search works (case-insensitive, debounced)
- Filters work (All/Active/Completed)
- UI is polished and modern
- Animations are smooth
- Mobile responsive

Begin Sprint 3!
```

---

## 📋 PROMPT 7: Sprint 3 Demo Request

```
Demonstrate Sprint 3 features:

1. Show search functionality with live results
2. Show filtering between All/Active/Completed
3. Show tag management
4. Show UI animations
5. Show mobile responsive design (resize browser)

Provide clear demonstration of all advanced features.
```

---

## 📋 PROMPT 8: Sprint 4 - QA & Documentation

```
Start Sprint 4: Quality Assurance & Documentation

GOALS:
- Senior Review: Final comprehensive code review, security audit, performance check
- QA: Full test suite execution, manual testing, accessibility validation
- PM-Docs: Complete README, API documentation, user guide, demo script
- All Agents: Bug fixes and final polish

PROCESS:
1. Senior-reviewer performs final review of entire codebase
2. QA performs comprehensive testing
3. PM-Docs creates all documentation
4. Fix any remaining issues
5. Prepare demo materials
6. Report final status

VALIDATION:
- All tests passing
- Documentation complete
- No critical issues
- Production-ready code

Begin Sprint 4!
```

---

## 📋 PROMPT 9: Final Deliverable Request

```
Provide the final project report including:

1. Summary of all completed work
2. Project statistics (time spent, test coverage, etc.)
3. List of all deliverables and files created
4. Validation that everything works
5. Demo script for management presentation
6. ROI analysis and recommendations

This should be comprehensive and ready for management presentation.
```

---

## 📋 PROMPT 10: Demo Script Request

```
Create a comprehensive demo script for presenting this project to my manager. Include:

1. Introduction (talking points)
2. Key metrics (time savings, test coverage, quality)
3. Demo flow (exact steps to demonstrate the application)
4. Code quality highlights
5. ROI analysis with specific numbers
6. Recommendations for team adoption
7. Answers to anticipated questions
8. Closing remarks

Make it professional and impressive!
```

---

## ⚡ RAPID FIRE WORKFLOW

For absolute fastest execution, use these prompts in sequence:

### Phase 1: Setup (5 minutes)
```
Create the multi-agent team based on the design doc at /home/macbookpro12-1/Documents/Projects/CliAgentsPOC/design-requirements.txt. Hold kickoff meeting.
```

### Phase 2: Build Everything (60 minutes)
```
Execute all 4 sprints sequentially:
- Sprint 1: Foundation
- Sprint 2: CRUD
- Sprint 3: Advanced Features
- Sprint 4: QA & Docs

Coordinate all agents, handle reviews, validate each sprint. Report progress after each sprint for my approval before proceeding.
```

### Phase 3: Finalize (15 minutes)
```
Prepare final deliverables: complete project report, demo script, and management presentation materials.
```

---

## 🎯 Pro Tips

1. **Let it run**: After starting a sprint, give agents time to work. Don't interrupt.

2. **Validate between sprints**: Always check the work before approving next sprint.

3. **Ask for demos**: Request visual confirmation that features work.

4. **Save terminal outputs**: Capture the reports for your documentation.

5. **Screen record**: Consider recording the demo for later review.

6. **Take notes**: Document anything surprising or impressive.

7. **Prepare questions**: Have your anticipated management questions ready.

---

## ✅ Quick Validation Commands

### Backend
```bash
curl http://localhost:3000/health
curl http://localhost:3000/api/todos
cd backend && npm test
```

### Frontend
```bash
# Browser: http://localhost:4200
cd frontend && npm test
```

### Database
```bash
sqlite3 todos.db "SELECT * FROM todos;"
sqlite3 todos.db ".schema"
```

---

**Time Saver**: Copy this entire file into a text editor before starting, then just copy-paste prompts as you go!

---

**Document Version**: 1.0  
**Last Updated**: December 12, 2024  
**Purpose**: Fast execution reference for Iteration 2
