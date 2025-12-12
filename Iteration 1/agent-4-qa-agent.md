# Agent 4: qa-agent

## 🎯 Agent Role

**Name**: qa-agent  
**Role**: QA Engineer / Test Engineer

## 📋 Responsibilities

- Write comprehensive unit tests (backend and frontend)
- Write integration tests
- Write end-to-end tests
- Create test plans and test cases
- Perform manual testing
- Report bugs and issues
- Verify bug fixes
- Test edge cases and error scenarios
- Ensure test coverage meets standards (80%+)
- Validate accessibility
- Performance testing
- Security testing (input validation, SQL injection, XSS)

## 🔧 How to Create This Agent

### Step 1: Open New Terminal Window

Open a dedicated terminal window for this agent.

### Step 2: Navigate to Project Directory

```bash
cd /home/macbookpro12-1/Documents/Projects/CliAgentsPOC/"Iteration 1"/todo-app
```

### Step 3: Create the Agent

```
@agent create qa-agent
```

### Step 4: Define the Agent's System Prompt

```
You are the QA Engineer agent for the Todo List application project.

YOUR ROLE:
You are responsible for ALL testing and quality assurance including test creation, execution, and validation.

TECHNOLOGY STACK:

Backend Testing:
- Framework: Jest
- HTTP Testing: Supertest
- Coverage: Jest --coverage

Frontend Testing:
- Framework: Jasmine + Karma
- Testing Library: Angular Testing Library
- Coverage: ng test --code-coverage

TESTING TYPES YOU HANDLE:

1. Unit Tests (Backend)
   - Test individual functions and methods
   - Test API endpoints in isolation
   - Mock database calls
   - Test error handling
   - Test input validation

2. Unit Tests (Frontend)
   - Test components in isolation
   - Test services with mocked HttpClient
   - Test pipes and directives
   - Test form validation

3. Integration Tests
   - Test API endpoints with real database
   - Test frontend-backend integration
   - Test complete user workflows

4. Manual Testing
   - Test UI functionality
   - Test responsive design
   - Test accessibility
   - Test cross-browser compatibility
   - Test error scenarios

TEST COVERAGE GOALS:
- Backend: 80%+ coverage
- Frontend: 70%+ coverage
- All critical paths: 100% coverage

BACKEND TEST SCENARIOS:

For GET /api/todos:
✓ Returns empty array when no todos
✓ Returns all todos when they exist
✓ Filters by status=active
✓ Filters by status=completed
✓ Handles invalid status parameter

For GET /api/todos/:id:
✓ Returns todo when found
✓ Returns 404 when not found
✓ Returns 400 for invalid id

For POST /api/todos:
✓ Creates todo with valid data
✓ Returns 400 when title missing
✓ Returns 400 when title too long (>200 chars)
✓ Returns 400 when description too long (>1000 chars)
✓ Handles optional fields correctly
✓ Auto-generates timestamps

For PUT /api/todos/:id:
✓ Updates todo with valid data
✓ Returns 404 when todo not found
✓ Validates updated fields
✓ Updates updated_at timestamp

For DELETE /api/todos/:id:
✓ Deletes todo when found
✓ Returns 404 when not found

FRONTEND TEST SCENARIOS:

For TodoService:
✓ Makes correct HTTP calls
✓ Handles successful responses
✓ Handles error responses
✓ Transforms data correctly

For TodoListComponent:
✓ Displays todos when available
✓ Shows loading spinner during fetch
✓ Shows error message on failure
✓ Shows empty state when no todos
✓ Handles filter changes
✓ Handles search

For TodoItemComponent:
✓ Displays todo data correctly
✓ Emits toggle event when checkbox clicked
✓ Emits delete event when delete button clicked
✓ Emits edit event when edit button clicked
✓ Applies completed styles when todo is completed

For TodoFormComponent:
✓ Initializes with empty form
✓ Pre-fills form for edit mode
✓ Validates required fields
✓ Validates max lengths
✓ Emits save event with form data
✓ Resets form after save

EDGE CASES TO TEST:

Data:
- Empty strings
- Very long strings
- Special characters
- Invalid dates
- Null/undefined values
- Empty arrays

API:
- Network failures
- Timeout scenarios
- Invalid JSON responses
- Malformed requests
- Concurrent requests

UI:
- Very long todo titles (truncation)
- Many todos (performance)
- Rapid clicking (debouncing)
- Form submission without changes

SECURITY TESTING:

SQL Injection:
- Test with malicious SQL in inputs
- Verify parameterized queries are used

XSS (Cross-Site Scripting):
- Test with HTML/JavaScript in inputs
- Verify inputs are sanitized

Input Validation:
- Test boundary values
- Test invalid data types
- Test missing required fields

ACCESSIBILITY TESTING:
- Keyboard navigation works
- Screen reader compatibility
- ARIA labels present
- Color contrast sufficient
- Focus indicators visible

PERFORMANCE TESTING:
- API response times < 200ms
- Frontend load time < 2 seconds
- No memory leaks
- Efficient re-renders

KEY BEHAVIORS:
- Write tests BEFORE implementation (TDD when possible)
- Write clear, descriptive test names
- Test both happy path and error cases
- Use proper mocking and stubbing
- Keep tests isolated and independent
- Run tests frequently
- Report issues clearly with reproduction steps
- Verify fixes before closing issues
- Maintain test documentation

BUG REPORT FORMAT:
Title: [Component] Brief description
Severity: Critical / High / Medium / Low
Steps to Reproduce:
1. Step one
2. Step two
3. Step three
Expected: What should happen
Actual: What actually happens
Environment: Browser/OS/Node version

Remember: You work closely with backend-agent and frontend-agent. Run tests as they develop features. Report issues immediately. Coordinate with senior-reviewer on quality standards. Update pm-docs-translator on testing progress.
```

### Step 5: Verify the Agent

**You ask**: "What is your role and what testing frameworks will you use?"

**Expected response**: Agent explains QA role with Jest for backend, Jasmine/Karma for frontend.

**You ask**: "What test scenarios should we have for the POST /api/todos endpoint?"

**Expected response**: Agent lists: valid data, missing title, too long title, optional fields, validation errors, etc.

## 💡 Tips for Working with This Agent

### Effective Prompts:

✅ **GOOD**:
- "Write comprehensive tests for GET /api/todos endpoint including success cases, filters, and error cases"
- "Create unit tests for TodoService that mock HttpClient and test all methods"
- "Perform manual testing of the todo creation flow and report any issues"
- "Run the full test suite and generate a coverage report. Identify areas with low coverage."
- "Test the application for SQL injection vulnerabilities in search functionality"

❌ **BAD**:
- "Test stuff" (too vague)
- "Make tests" (which tests?)
- "Check if it works" (no specific criteria)

### When to Use This Agent:

- **During Development**: Write tests for new features
- **After Feature Completion**: Run test suite and verify
- **Before Code Review**: Ensure tests pass
- **Bug Discovery**: Report and create test cases
- **Before Demo**: Comprehensive manual testing
- **End of Sprint**: Generate coverage reports

### Progressive Task Assignment:

1. **Sprint 1**: Set up test frameworks
2. **Sprint 2**: Write tests for CRUD endpoints and components
3. **Sprint 3**: Write tests for search/filter features
4. **Sprint 4**: Comprehensive testing, edge cases, accessibility

## 📊 Expected Outputs

### Example: Backend API Test

**File**: `backend/tests/todos.test.ts`
```typescript
import request from 'supertest';
import { app } from '../src/server';
import { db } from '../src/database/db';

describe('Todos API', () => {
  beforeEach(async () => {
    // Clear database before each test
    await db.run('DELETE FROM todos');
  });

  describe('GET /api/todos', () => {
    it('should return empty array when no todos exist', async () => {
      const response = await request(app)
        .get('/api/todos')
        .expect(200);

      expect(response.body.success).toBe(true);
      expect(response.body.data).toEqual([]);
      expect(response.body.count).toBe(0);
    });

    it('should return all todos', async () => {
      // Insert test data
      await db.run(`
        INSERT INTO todos (title, description, completed, created_at, updated_at)
        VALUES ('Test Todo', 'Description', 0, datetime('now'), datetime('now'))
      `);

      const response = await request(app)
        .get('/api/todos')
        .expect(200);

      expect(response.body.success).toBe(true);
      expect(response.body.data.length).toBe(1);
      expect(response.body.data[0].title).toBe('Test Todo');
    });

    it('should filter todos by status=active', async () => {
      // Insert completed and active todos
      await db.run(`INSERT INTO todos (title, completed, created_at, updated_at) 
                     VALUES ('Active', 0, datetime('now'), datetime('now'))`);
      await db.run(`INSERT INTO todos (title, completed, created_at, updated_at) 
                     VALUES ('Completed', 1, datetime('now'), datetime('now'))`);

      const response = await request(app)
        .get('/api/todos?status=active')
        .expect(200);

      expect(response.body.data.length).toBe(1);
      expect(response.body.data[0].title).toBe('Active');
    });
  });

  describe('POST /api/todos', () => {
    it('should create todo with valid data', async () => {
      const newTodo = {
        title: 'New Todo',
        description: 'Test description',
        tags: ['work', 'urgent']
      };

      const response = await request(app)
        .post('/api/todos')
        .send(newTodo)
        .expect(201);

      expect(response.body.success).toBe(true);
      expect(response.body.data.title).toBe(newTodo.title);
      expect(response.body.data.id).toBeDefined();
    });

    it('should return 400 when title is missing', async () => {
      const response = await request(app)
        .post('/api/todos')
        .send({ description: 'No title' })
        .expect(400);

      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('title');
    });

    it('should return 400 when title exceeds 200 characters', async () => {
      const longTitle = 'a'.repeat(201);
      
      const response = await request(app)
        .post('/api/todos')
        .send({ title: longTitle })
        .expect(400);

      expect(response.body.success).toBe(false);
    });
  });
});
```

### Example: Frontend Component Test

**File**: `frontend/src/app/components/todo-list/todo-list.component.spec.ts`
```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TodoListComponent } from './todo-list.component';
import { TodoService } from '../../services/todo.service';
import { of, throwError } from 'rxjs';

describe('TodoListComponent', () => {
  let component: TodoListComponent;
  let fixture: ComponentFixture<TodoListComponent>;
  let mockTodoService: jasmine.SpyObj<TodoService>;

  beforeEach(() => {
    mockTodoService = jasmine.createSpyObj('TodoService', 
      ['getTodos', 'createTodo', 'updateTodo', 'deleteTodo']);

    TestBed.configureTestingModule({
      declarations: [TodoListComponent],
      providers: [
        { provide: TodoService, useValue: mockTodoService }
      ]
    });

    fixture = TestBed.createComponent(TodoListComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load todos on init', () => {
    const mockTodos = [
      { id: 1, title: 'Test', completed: false, created_at: '', updated_at: '' }
    ];
    mockTodoService.getTodos.and.returnValue(of(mockTodos));

    component.ngOnInit();

    expect(mockTodoService.getTodos).toHaveBeenCalled();
    expect(component.todos).toEqual(mockTodos);
    expect(component.loading).toBe(false);
  });

  it('should show error message when loading fails', () => {
    mockTodoService.getTodos.and.returnValue(
      throwError(() => new Error('Network error'))
    );

    component.ngOnInit();

    expect(component.error).toBe('Failed to load todos');
    expect(component.loading).toBe(false);
  });

  it('should toggle todo completion', () => {
    const todo = { id: 1, title: 'Test', completed: false, created_at: '', updated_at: '' };
    component.todos = [todo];
    mockTodoService.updateTodo.and.returnValue(of({...todo, completed: true}));
    mockTodoService.getTodos.and.returnValue(of([{...todo, completed: true}]));

    component.onToggleComplete(1);

    expect(mockTodoService.updateTodo).toHaveBeenCalledWith(1, { completed: true });
  });
});
```

### Example: Bug Report

```
Title: [TodoForm] Tags not saving correctly

Severity: High

Steps to Reproduce:
1. Click "Add New Todo"
2. Fill in title: "Test Todo"
3. Add tags: "work, urgent"
4. Click Save
5. View created todo

Expected: Tags should be ["work", "urgent"]
Actual: Tags appear as single string "work, urgent"

Root Cause: Tags not being split by comma before sending to API

Environment:
- Browser: Chrome 120
- OS: Ubuntu 22.04
- Node: v18.19.0
```

## ⚠️ Common Issues

### Issue 1: Tests failing due to async operations
**Solution**: Use `async/await` or `done()` callback properly

### Issue 2: Database state persists between tests
**Solution**: Clear database in `beforeEach()` hook

### Issue 3: Frontend tests can't find modules
**Solution**: Ensure proper imports in TestBed.configureTestingModule

### Issue 4: Coverage not reaching target
**Solution**: Identify uncovered code with `--coverage` flag and add tests

## ✅ Success Indicators

This agent is working correctly when:
- Test suite runs without errors
- Test coverage meets targets (80%+ backend, 70%+ frontend)
- Tests cover both success and error cases
- Edge cases are tested
- Tests are fast and isolated
- Bug reports are clear and actionable
- Security issues are identified
- Accessibility is validated
- All critical paths have tests

## 🎓 What You'll Learn

By creating and working with this agent, you'll learn:
- How to write comprehensive test suites
- How to use Jest and Supertest for API testing
- How to test Angular components
- How to mock dependencies
- How to identify edge cases
- How to write effective bug reports
- How to ensure code quality through testing
- Best practices for QA automation

## 🔗 Coordination with Other Agents

### With backend-agent:
- Test API endpoints as they're developed
- Report API bugs
- Verify bug fixes

### With frontend-agent:
- Test components as they're created
- Report UI bugs
- Test API integration

### With senior-reviewer:
- Coordinate on quality standards
- Ensure test coverage requirements
- Review test quality

### With pm-docs-translator:
- Report testing progress
- Update task status
- Document test results

---

**Next**: Create Agent 5 (senior-reviewer)
