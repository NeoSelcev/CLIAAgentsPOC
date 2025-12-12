# ITERATION 1: MANUAL AGENT CREATION (LEARNING PHASE)

## 🎯 Iteration Goal

**Learn by doing**: You will manually create all 5 sub-agents with guided instruction from the Orchestrator agent. This iteration focuses on **deep understanding** of the mechanics so you can teach others and present confidently to management.

## ⏱️ Time Allocation

**Total**: 3-4 hours
- Agent Creation: 45-60 minutes
- Sprint 1 (Foundation): 45-60 minutes
- Sprint 2 (CRUD): 60-75 minutes
- Sprint 3 (Advanced): 45-60 minutes
- Sprint 4 (QA/Docs): 30-45 minutes

## 📚 Prerequisites

Before starting:
- [ ] Node.js 18+ LTS installed
- [ ] npm 9+ installed
- [ ] Git installed
- [ ] Code editor (VS Code recommended)
- [ ] Read PROJECT_OVERVIEW.md
- [ ] Read design-requirements.txt
- [ ] Allocate 3-4 hours uninterrupted time

## 🚀 Step-by-Step Process

---

### **PHASE 0: Environment Setup**

#### Step 0.1: Create Project Directory
```bash
cd /home/macbookpro12-1/Documents/Projects/CliAgentsPOC
mkdir "Iteration 1/todo-app"
cd "Iteration 1/todo-app"
```

#### Step 0.2: Initialize Git
```bash
git init
```

#### Step 0.3: Verify Prerequisites
```bash
node --version  # Should be 18+
npm --version   # Should be 9+
```

---

### **PHASE 1: Agent Creation (YOU DO THIS)**

You will create 5 agents in separate terminal windows. The Orchestrator will guide you through creating the first agent in detail, then you'll create the remaining 4 using the same pattern.

#### **Agent 1: pm-docs-translator**

**Terminal Window**: New terminal #1

**Steps**:
1. Open a new terminal window
2. Ask the Orchestrator: "How do I create the pm-docs-translator agent?"
3. The Orchestrator will provide:
   - Exact syntax for agent creation
   - System prompt for the agent
   - Role definition
   - Configuration options
4. You execute the commands
5. Verify the agent is responsive

**What You'll Learn**:
- How to spawn a sub-agent in GitHub Copilot CLI
- How to define agent roles with system prompts
- How to configure agent behavior
- How to test agent responsiveness

**Reference**: See `agent-1-pm-docs-translator.md` in this folder for complete instructions

---

#### **Agent 2: backend-agent**

**Terminal Window**: New terminal #2

**Steps**:
1. Open a new terminal window
2. Create the agent using the pattern you learned
3. Use the system prompt from `agent-2-backend-agent.md`
4. Verify the agent understands its backend developer role

**Reference**: See `agent-2-backend-agent.md` in this folder

---

#### **Agent 3: frontend-agent**

**Terminal Window**: New terminal #3

**Steps**:
1. Open a new terminal window
2. Create the agent using the established pattern
3. Use the system prompt from `agent-3-frontend-agent.md`
4. Verify the agent understands its frontend developer role

**Reference**: See `agent-3-frontend-agent.md` in this folder

---

#### **Agent 4: qa-agent**

**Terminal Window**: New terminal #4

**Steps**:
1. Open a new terminal window
2. Create the agent using the established pattern
3. Use the system prompt from `agent-4-qa-agent.md`
4. Verify the agent understands its QA engineer role

**Reference**: See `agent-4-qa-agent.md` in this folder

---

#### **Agent 5: senior-reviewer**

**Terminal Window**: New terminal #5

**Steps**:
1. Open a new terminal window
2. Create the agent using the established pattern
3. Use the system prompt from `agent-5-senior-reviewer.md`
4. Verify the agent understands its code review role

**Reference**: See `agent-5-senior-reviewer.md` in this folder

---

### **PHASE 1.5: Agent Verification**

After creating all 5 agents, verify they're all responsive:

**Test Each Agent**:
1. Switch to each terminal window
2. Ask the agent: "What is your role in this project?"
3. Verify they respond correctly with their specific responsibilities
4. Check that each agent understands they're part of a todo app project

**Expected Responses**:
- **pm-docs-translator**: "I handle project management, documentation, and converting Word docs to Markdown"
- **backend-agent**: "I develop the Node.js backend with Express and SQLite"
- **frontend-agent**: "I develop the Angular frontend application"
- **qa-agent**: "I write tests and ensure quality"
- **senior-reviewer**: "I review code for quality and best practices"

---

### **PHASE 2: Project Initialization**

Now that all agents are created, you (as the human orchestrator for this iteration) will coordinate them.

#### Step 2.1: Review the SDD

In your main terminal (not an agent terminal), review the design requirements:
```bash
cat /home/macbookpro12-1/Documents/Projects/CliAgentsPOC/design-requirements.txt
```

#### Step 2.2: Create PROJECT_STATUS.md

Switch to **pm-docs-translator agent terminal** and ask:
```
Create a PROJECT_STATUS.md file in the current directory with all tasks from the 4 sprints. 
Use the design requirements document at /home/macbookpro12-1/Documents/Projects/CliAgentsPOC/design-requirements.txt
Format it with checkboxes and assign agents to each task.
```

#### Step 2.3: Create Backend Directory Structure

Switch to **backend-agent terminal** and ask:
```
Initialize a Node.js + TypeScript + Express project in a new 'backend' folder.
Include:
- TypeScript configuration
- Express setup
- SQLite3 dependency
- Jest for testing
- ESLint and Prettier
- Proper folder structure as per the design requirements
```

#### Step 2.4: Create Frontend Directory Structure

Switch to **frontend-agent terminal** and ask:
```
Initialize an Angular project in a new 'frontend' folder.
Use Angular CLI with:
- TypeScript
- SCSS for styling
- Routing enabled
- Skip initial git (already in parent)
```

---

### **PHASE 3: SPRINT 1 - Foundation**

**Goal**: Backend server running, database created, frontend initialized

#### Sprint 1 Daily Standup (Start)

In your main terminal, create a checklist:
```
Sprint 1 Tasks:
[ ] Backend: Express server setup
[ ] Backend: SQLite database schema
[ ] Backend: Seed data script
[ ] Frontend: Angular structure
[ ] Frontend: Basic routing
[ ] QA: Test framework setup
```

#### Task 1.1: Backend Express Server

**Terminal**: backend-agent

**Prompt**:
```
Create the Express server in src/server.ts with:
- TypeScript
- CORS enabled
- Body parser middleware
- Error handling middleware
- Health check endpoint GET /health
- Todo routes at /api/todos
- Server running on port 3000
```

**Validation (you do this)**:
```bash
cd backend
npm run dev
# Open browser to http://localhost:3000/health
# Should see: {"status": "ok"}
```

#### Task 1.2: SQLite Database Setup

**Terminal**: backend-agent

**Prompt**:
```
Create the database module in src/database/db.ts with:
- SQLite connection
- Create 'todos' table with schema from design requirements
- Add indexes on 'completed' and 'created_at'
- Export query helper functions
- Create initialization script
```

**Validation (you do this)**:
```bash
cd backend
sqlite3 todos.db ".schema"
# Should show the todos table structure
```

#### Task 1.3: Seed Data

**Terminal**: backend-agent

**Prompt**:
```
Create a seed script that adds 5 sample todos to the database with varied:
- Titles and descriptions
- Completed statuses (some true, some false)
- Due dates (some past, some future)
- Tags
```

**Validation (you do this)**:
```bash
cd backend
npm run seed
sqlite3 todos.db "SELECT * FROM todos;"
# Should show 5 sample todos
```

#### Task 1.4: Frontend Structure

**Terminal**: frontend-agent

**Prompt**:
```
Set up the Angular application structure:
- Create folders: components, services, models
- Create Todo model interface
- Set up app routing
- Add Angular Material or Bootstrap
- Create basic app component with header
```

**Validation (you do this)**:
```bash
cd frontend
ng serve
# Open browser to http://localhost:4200
# Should see basic app with header
```

#### Task 1.5: Test Framework Setup

**Terminal**: qa-agent

**Prompt**:
```
Set up testing infrastructure:
- Configure Jest for backend
- Create sample test for health endpoint
- Configure Karma/Jasmine for frontend
- Create sample component test
- Document how to run tests
```

**Validation (you do this)**:
```bash
cd backend && npm test
cd ../frontend && npm test
# Both should pass
```

#### Sprint 1 Code Review

**Terminal**: senior-reviewer

**Prompt**:
```
Review all code created in Sprint 1:
- Backend server setup
- Database schema
- Frontend structure
- Test configuration

Check for:
- TypeScript best practices
- Error handling
- Code organization
- Documentation
- Security issues

Provide feedback on what needs to be improved.
```

**Action**: Address any issues the senior-reviewer identifies

#### Sprint 1 Daily Standup (End)

In your main terminal, update PROJECT_STATUS.md:
```
Sprint 1 Tasks:
[x] Backend: Express server setup ✅ REVIEWED
[x] Backend: SQLite database schema ✅ REVIEWED
[x] Backend: Seed data script ✅ REVIEWED
[x] Frontend: Angular structure ✅ REVIEWED
[x] Frontend: Basic routing ✅ REVIEWED
[x] QA: Test framework setup ✅ REVIEWED
```

**Validation Checklist**:
- [ ] Backend server runs on http://localhost:3000
- [ ] Database file exists with correct schema
- [ ] 5 sample todos in database
- [ ] Frontend runs on http://localhost:4200
- [ ] Tests can be executed
- [ ] Senior reviewer approved all code

---

### **PHASE 4: SPRINT 2 - Core CRUD Operations**

**Goal**: Complete Create, Read, Update, Delete functionality

#### Sprint 2 Tasks Overview

```
Sprint 2 Tasks:
[ ] Backend: GET /api/todos (all todos)
[ ] Backend: GET /api/todos/:id (single todo)
[ ] Backend: POST /api/todos (create)
[ ] Backend: PUT /api/todos/:id (update)
[ ] Backend: DELETE /api/todos/:id (delete)
[ ] Backend: Input validation
[ ] Frontend: TodoService (HTTP client)
[ ] Frontend: TodoListComponent
[ ] Frontend: TodoItemComponent
[ ] Frontend: TodoFormComponent
[ ] Frontend: Connect to backend API
[ ] QA: API endpoint tests
[ ] QA: Component tests
```

#### Task 2.1: Backend GET Endpoints

**Terminal**: backend-agent

**Prompt**:
```
Implement GET /api/todos and GET /api/todos/:id in:
- src/routes/todos.routes.ts (route definitions)
- src/controllers/todos.controller.ts (business logic)

GET /api/todos should:
- Return all todos from database
- Support optional ?status=active|completed query param
- Return JSON: { success: true, data: [...], count: N }

GET /api/todos/:id should:
- Return single todo by id
- Return 404 if not found
- Return JSON: { success: true, data: {...} }
```

**Validation**:
```bash
# Terminal: Test the endpoints
curl http://localhost:3000/api/todos
curl http://localhost:3000/api/todos/1
```

#### Task 2.2: Backend POST Endpoint

**Terminal**: backend-agent

**Prompt**:
```
Implement POST /api/todos:
- Validate title (required, max 200 chars)
- Validate description (optional, max 1000 chars)
- Validate due_date (optional, valid ISO date)
- Validate tags (optional, array of strings)
- Auto-generate id, created_at, updated_at
- Default completed to false
- Return 201 with created todo
- Return 400 with validation errors
```

**Validation**:
```bash
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Todo","description":"Test description"}'
```

#### Task 2.3: Backend PUT Endpoint

**Terminal**: backend-agent

**Prompt**:
```
Implement PUT /api/todos/:id:
- All fields optional except id
- Update only provided fields
- Update updated_at timestamp
- Return 200 with updated todo
- Return 404 if todo not found
- Return 400 for validation errors
```

**Validation**:
```bash
curl -X PUT http://localhost:3000/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated Title","completed":true}'
```

#### Task 2.4: Backend DELETE Endpoint

**Terminal**: backend-agent

**Prompt**:
```
Implement DELETE /api/todos/:id:
- Delete todo by id
- Return 200 with success message
- Return 404 if todo not found
```

**Validation**:
```bash
curl -X DELETE http://localhost:3000/api/todos/1
```

#### Task 2.5: Backend Code Review

**Terminal**: senior-reviewer

**Prompt**:
```
Review all backend API endpoints created in Sprint 2.
Test each endpoint manually.
Check for:
- Proper error handling
- Input validation
- SQL injection prevention
- Consistent response format
- HTTP status codes
- TypeScript types
Provide specific feedback.
```

**Action**: Fix any issues identified

#### Task 2.6: Frontend TodoService

**Terminal**: frontend-agent

**Prompt**:
```
Create src/app/services/todo.service.ts:
- Use HttpClient
- API base URL: http://localhost:3000
- Methods:
  - getTodos(): Observable<Todo[]>
  - getTodoById(id: number): Observable<Todo>
  - createTodo(todo: Partial<Todo>): Observable<Todo>
  - updateTodo(id: number, todo: Partial<Todo>): Observable<Todo>
  - deleteTodo(id: number): Observable<void>
- Proper error handling
- Include unit tests
```

#### Task 2.7: Frontend TodoListComponent

**Terminal**: frontend-agent

**Prompt**:
```
Create src/app/components/todo-list/todo-list.component.ts:
- Display list of todos from TodoService
- Show loading spinner while fetching
- Show empty state if no todos
- Use TodoItemComponent for each todo
- Handle errors with error messages
- Refresh list after create/update/delete
```

#### Task 2.8: Frontend TodoItemComponent

**Terminal**: frontend-agent

**Prompt**:
```
Create src/app/components/todo-item/todo-item.component.ts:
- Display single todo with:
  - Checkbox to toggle completion
  - Title and description
  - Tags as badges
  - Due date with icon
  - Edit button
  - Delete button (with confirmation)
- Emit events for actions (toggle, edit, delete)
- Style completed todos differently
```

#### Task 2.9: Frontend TodoFormComponent

**Terminal**: frontend-agent

**Prompt**:
```
Create src/app/components/todo-form/todo-form.component.ts:
- Reactive form with validation
- Fields: title*, description, due_date, tags
- Can be used for both create and edit
- Show validation errors
- Cancel and Save buttons
- Emit event on save
- Reset form after save
```

#### Task 2.10: Frontend Integration

**Terminal**: frontend-agent

**Prompt**:
```
Wire everything together in TodoListComponent:
- Fetch todos on init
- Handle create (show form, call service, refresh list)
- Handle edit (show form with data, call service, refresh list)
- Handle delete (confirm, call service, refresh list)
- Handle toggle (call service, update UI)
- Show success/error notifications
```

#### Task 2.11: API Tests

**Terminal**: qa-agent

**Prompt**:
```
Create comprehensive tests for all API endpoints in backend/tests/todos.test.ts:
- Test GET /api/todos (empty, with data, with filters)
- Test GET /api/todos/:id (found, not found)
- Test POST /api/todos (valid, invalid, missing fields)
- Test PUT /api/todos/:id (valid, invalid, not found)
- Test DELETE /api/todos/:id (found, not found)
- Use supertest for HTTP testing
- Aim for 80%+ coverage
```

**Validation**:
```bash
cd backend && npm test -- --coverage
```

#### Task 2.12: Component Tests

**Terminal**: qa-agent

**Prompt**:
```
Create tests for Angular components:
- TodoService tests (mock HttpClient)
- TodoListComponent tests
- TodoItemComponent tests
- TodoFormComponent tests
Test:
- Component rendering
- User interactions
- Service calls
- Event emissions
```

**Validation**:
```bash
cd frontend && npm test
```

#### Sprint 2 Final Review

**Terminal**: senior-reviewer

**Prompt**:
```
Perform final review of Sprint 2:
- Run both backend and frontend
- Test all CRUD operations manually in the UI
- Verify data persists in database
- Check code quality
- Verify tests pass
- Document any remaining issues
```

#### Sprint 2 Daily Standup (End)

Update PROJECT_STATUS.md and verify:
- [ ] All CRUD operations work end-to-end
- [ ] Frontend and backend communicate correctly
- [ ] Data persists in SQLite database
- [ ] UI is responsive and user-friendly
- [ ] All tests pass
- [ ] Code reviewed and approved

---

### **PHASE 5: SPRINT 3 - Advanced Features**

**Goal**: Search, filtering, tags, polished UI

#### Sprint 3 Tasks Overview

```
Sprint 3 Tasks:
[ ] Backend: Search endpoint
[ ] Backend: Filter by status
[ ] Frontend: SearchBarComponent
[ ] Frontend: FilterBarComponent
[ ] Frontend: Search implementation
[ ] Frontend: Filter implementation
[ ] Frontend: Tag management
[ ] Frontend: UI polish and animations
[ ] QA: Search/filter tests
[ ] QA: UI/UX testing
```

#### Task 3.1: Backend Search

**Terminal**: backend-agent

**Prompt**:
```
Add search functionality to GET /api/todos:
- Add query parameter: ?q=searchterm
- Search in title, description, and tags (case-insensitive)
- Use SQL LIKE with wildcards
- Return matching todos
```

#### Task 3.2: Frontend Search

**Terminal**: frontend-agent

**Prompt**:
```
Create SearchBarComponent:
- Search input with icon
- Debounce input (300ms)
- Clear button
- Call TodoService.searchTodos(query)
- Update todo list with results
```

#### Task 3.3: Frontend Filters

**Terminal**: frontend-agent

**Prompt**:
```
Create FilterBarComponent:
- Three buttons: All, Active, Completed
- Highlight active filter
- Show count for each category
- Filter todos locally or via API
```

#### Task 3.4: UI Polish

**Terminal**: frontend-agent

**Prompt**:
```
Polish the UI:
- Add smooth animations for todo list
- Add transitions for modals/forms
- Improve spacing and typography
- Add icons throughout
- Ensure mobile responsiveness
- Add empty states with illustrations
- Add loading states
- Add error states
```

#### Task 3.5: Tests

**Terminal**: qa-agent

**Prompt**:
```
Test new features:
- Search functionality tests
- Filter functionality tests
- End-to-end user flows
- Mobile responsiveness
- Accessibility (keyboard navigation, ARIA labels)
```

#### Sprint 3 Review

**Terminal**: senior-reviewer

**Prompt**:
```
Final review of Sprint 3:
- Test search functionality
- Test filters
- Check UI on different screen sizes
- Verify animations are smooth
- Check accessibility
- Performance check
```

Update PROJECT_STATUS.md

---

### **PHASE 6: SPRINT 4 - QA & Documentation**

**Goal**: Production-ready application with complete documentation

#### Sprint 4 Tasks Overview

```
Sprint 4 Tasks:
[ ] Code review and refactoring
[ ] Performance optimization
[ ] Complete API documentation
[ ] Complete README
[ ] User guide
[ ] Demo preparation
```

#### Task 4.1: Documentation

**Terminal**: pm-docs-translator

**Prompt**:
```
Create comprehensive documentation:

1. README.md with:
   - Project overview
   - Tech stack
   - Setup instructions (backend and frontend)
   - How to run tests
   - API endpoints list
   - Screenshots

2. API_DOCUMENTATION.md with:
   - Full API specification
   - Request/response examples
   - Error codes

3. USER_GUIDE.md with:
   - How to use the application
   - Features overview
   - Screenshots
```

#### Task 4.2: Final QA

**Terminal**: qa-agent

**Prompt**:
```
Perform final QA:
- Run full test suite
- Manual testing of all features
- Cross-browser testing
- Performance testing
- Security audit
- Create bug report for any issues
```

#### Task 4.3: Final Review

**Terminal**: senior-reviewer

**Prompt**:
```
Final code review:
- Review entire codebase
- Check for code smells
- Verify documentation is complete
- Ensure tests are comprehensive
- Verify production readiness
- Sign off on release
```

#### Task 4.4: Demo Preparation

**Terminal**: pm-docs-translator

**Prompt**:
```
Prepare demo materials:
- Create demo script
- List key features to showcase
- Prepare talking points
- Create presentation outline
```

---

### **PHASE 7: Final Validation & Handoff**

#### Complete Application Checklist

- [ ] Backend server runs without errors
- [ ] Frontend builds and runs without errors
- [ ] All CRUD operations work
- [ ] Search works correctly
- [ ] Filters work correctly
- [ ] Tags work correctly
- [ ] UI is polished and responsive
- [ ] All tests pass (backend and frontend)
- [ ] Test coverage > 80%
- [ ] Documentation is complete
- [ ] README has setup instructions
- [ ] API is documented
- [ ] Code is clean and well-organized
- [ ] No console errors
- [ ] Senior reviewer approved
- [ ] Demo script ready

#### Deliverables

1. **Working Application**
   - Backend: `/Iteration 1/todo-app/backend/`
   - Frontend: `/Iteration 1/todo-app/frontend/`
   - Database: `todos.db`

2. **Documentation**
   - README.md
   - API_DOCUMENTATION.md
   - USER_GUIDE.md
   - PROJECT_STATUS.md

3. **Tests**
   - Backend tests with coverage report
   - Frontend tests with coverage report

4. **Demo Materials**
   - Demo script
   - Presentation outline

---

## 📝 Learning Summary

After completing Iteration 1, document:

1. **What You Learned**
   - How to create agents
   - How to define roles
   - How to coordinate multiple agents
   - How to validate work
   - How to handle blockers

2. **Challenges Faced**
   - What was difficult?
   - How did you overcome it?
   - What would you do differently?

3. **Time Tracking**
   - How long did each phase take?
   - Where did you spend the most time?
   - Was the estimate accurate?

4. **Key Takeaways**
   - Best practices discovered
   - Common pitfalls to avoid
   - Tips for Iteration 2

5. **Prompts That Worked Well**
   - Document the most effective prompts
   - Note which agents responded best to which styles
   - Create a prompt cheat sheet for next time

---

## 🎯 Success Criteria

Iteration 1 is successful when:

✅ You can create agents independently  
✅ You understand how to define effective roles  
✅ You can coordinate multiple agents  
✅ You can validate their work  
✅ You have a working todo application  
✅ You can explain the process to others  
✅ You're ready for Iteration 2  

---

## 🚀 Next Steps

After completing Iteration 1:

1. Review your learning summary
2. Rest and reflect
3. Read Iteration 2 guide
4. Prepare for management demo
5. Execute Iteration 2 (faster, more automated)

---

**Good luck! You've got this!** 🎉
