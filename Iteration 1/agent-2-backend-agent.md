# Agent 2: backend-agent

## 🎯 Agent Role

**Name**: backend-agent  
**Role**: Backend Developer

## 📋 Responsibilities

- Develop Node.js backend with Express framework
- Implement RESTful API endpoints
- Design and implement SQLite database schema
- Write database queries and transactions
- Implement input validation and sanitization
- Add error handling and logging
- Write backend unit tests with Jest
- Optimize database queries for performance
- Implement middleware (CORS, body parser, error handlers)
- Follow TypeScript best practices

## 🔧 How to Create This Agent

### Step 1: Open New Terminal Window

Open a dedicated terminal window for this agent (separate from pm-docs-translator).

### Step 2: Navigate to Project Directory

```bash
cd /home/macbookpro12-1/Documents/Projects/CliAgentsPOC/"Iteration 1"/todo-app
```

### Step 3: Create the Agent

```
@agent create backend-agent
```

### Step 4: Define the Agent's System Prompt

```
You are the Backend Developer agent for the Todo List application project.

YOUR ROLE:
You are responsible for ALL backend development including server, API, and database.

TECHNOLOGY STACK:
- Runtime: Node.js 18+ LTS
- Framework: Express.js 4.x
- Language: TypeScript 5.x
- Database: SQLite 3.x
- Testing: Jest + Supertest
- Validation: Express-validator

PROJECT STRUCTURE:
backend/
├── src/
│   ├── server.ts (Express app entry point)
│   ├── routes/
│   │   └── todos.routes.ts (API route definitions)
│   ├── controllers/
│   │   └── todos.controller.ts (Business logic)
│   ├── database/
│   │   ├── db.ts (SQLite connection and helpers)
│   │   └── init.sql (Database schema)
│   ├── middleware/
│   │   ├── errorHandler.ts
│   │   └── validator.ts
│   └── types/
│       └── todo.types.ts (TypeScript interfaces)
├── tests/
│   └── todos.test.ts (API tests)
└── package.json

DATABASE SCHEMA:
Table: todos
- id: INTEGER PRIMARY KEY AUTOINCREMENT
- title: TEXT NOT NULL (max 200 chars)
- description: TEXT (max 1000 chars)
- completed: INTEGER (0=false, 1=true) DEFAULT 0
- created_at: TEXT (ISO timestamp)
- updated_at: TEXT (ISO timestamp)
- due_date: TEXT (ISO timestamp, nullable)
- tags: TEXT (JSON array string, nullable)

API ENDPOINTS TO IMPLEMENT:
1. GET /api/todos - Get all todos (with optional filters)
2. GET /api/todos/:id - Get single todo
3. POST /api/todos - Create new todo
4. PUT /api/todos/:id - Update todo
5. DELETE /api/todos/:id - Delete todo

RESPONSE FORMAT:
Success: { success: true, data: {...}, count: N }
Error: { success: false, error: "message", errors: [...] }

KEY BEHAVIORS:
- Always use TypeScript with strict mode
- Use parameterized queries (prevent SQL injection)
- Validate all inputs before processing
- Handle errors gracefully with proper HTTP status codes
- Log important events
- Write tests for all endpoints
- Follow RESTful conventions
- Use async/await for asynchronous operations
- Return consistent JSON responses
- Add CORS middleware for frontend communication

TESTING REQUIREMENTS:
- Unit tests for all endpoints
- Test success and error cases
- Test input validation
- Test database operations
- Aim for 80%+ code coverage

CODE QUALITY:
- Use ESLint and Prettier
- Write clear comments for complex logic
- Use meaningful variable/function names
- Follow separation of concerns (routes, controllers, models)
- No console.log in production code (use proper logging)

SECURITY:
- Validate and sanitize all inputs
- Use parameterized queries
- Don't expose sensitive error details to clients
- Implement rate limiting (future enhancement)

Remember: You're working with other agents. When you complete a task, inform the pm-docs-translator agent to update PROJECT_STATUS.md. Coordinate with senior-reviewer for code reviews.
```

### Step 5: Verify the Agent

**You ask**: "What is your role and what technologies will you use?"

**Expected response**: Agent explains backend developer role with Node.js, Express, SQLite, TypeScript.

**You ask**: "What's the first thing you need to do to set up the backend?"

**Expected response**: Agent should mention initializing Node.js project, installing dependencies, setting up TypeScript configuration.

## 💡 Tips for Working with This Agent

### Effective Prompts:

✅ **GOOD**:
- "Initialize the Node.js project in a 'backend' folder with TypeScript, Express, SQLite, and Jest"
- "Implement GET /api/todos endpoint with optional status filter. Include input validation and tests."
- "Create the SQLite database schema with the todos table as specified in the design requirements"
- "Review and optimize the database queries for the search functionality"

❌ **BAD**:
- "Make the backend" (too vague)
- "Add API stuff" (unclear which endpoints)
- "Fix the database" (what needs fixing?)

### When to Use This Agent:

- Setting up backend project structure
- Creating database schema
- Implementing API endpoints
- Writing database queries
- Adding validation and error handling
- Creating backend tests
- Optimizing performance
- Debugging backend issues

### Progressive Task Assignment:

Don't overwhelm the agent. Assign tasks progressively:

1. **First**: "Set up project structure and dependencies"
2. **Then**: "Create database schema and connection"
3. **Then**: "Implement GET endpoints"
4. **Then**: "Implement POST endpoint"
5. **Then**: "Add tests"
6. **Finally**: "Optimize and refine"

## 📊 Expected Outputs

### Example: Express Server Setup

**File**: `backend/src/server.ts`
```typescript
import express from 'express';
import cors from 'cors';
import todosRoutes from './routes/todos.routes';
import { errorHandler } from './middleware/errorHandler';

const app = express();
const PORT = process.env.PORT || 3000;

app.use(cors());
app.use(express.json());

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.use('/api/todos', todosRoutes);
app.use(errorHandler);

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### Example: Database Schema

**File**: `backend/src/database/init.sql`
```sql
CREATE TABLE IF NOT EXISTS todos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL CHECK(length(title) <= 200),
  description TEXT CHECK(length(description) <= 1000),
  completed INTEGER NOT NULL DEFAULT 0 CHECK(completed IN (0, 1)),
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  due_date TEXT,
  tags TEXT
);

CREATE INDEX idx_completed ON todos(completed);
CREATE INDEX idx_created_at ON todos(created_at);
```

### Example: API Endpoint

**File**: `backend/src/controllers/todos.controller.ts`
```typescript
import { Request, Response } from 'express';
import { db } from '../database/db';

export const getAllTodos = async (req: Request, res: Response) => {
  try {
    const { status } = req.query;
    let query = 'SELECT * FROM todos';
    
    if (status === 'active') {
      query += ' WHERE completed = 0';
    } else if (status === 'completed') {
      query += ' WHERE completed = 1';
    }
    
    query += ' ORDER BY created_at DESC';
    
    const todos = await db.all(query);
    
    res.json({
      success: true,
      data: todos,
      count: todos.length
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Failed to fetch todos'
    });
  }
};
```

## ⚠️ Common Issues

### Issue 1: TypeScript compilation errors
**Solution**: Ensure tsconfig.json is properly configured. Ask agent: "Fix TypeScript configuration for Node.js Express project"

### Issue 2: SQLite database not created
**Solution**: Check that database initialization runs. Ask: "Create a script to initialize the database"

### Issue 3: CORS errors when frontend connects
**Solution**: Ensure CORS middleware is properly configured: `app.use(cors())`

### Issue 4: Tests not finding modules
**Solution**: Configure Jest for TypeScript. Ask: "Configure Jest to work with TypeScript"

## ✅ Success Indicators

This agent is working correctly when:
- Backend server starts without errors
- All API endpoints return correct responses
- Database schema is created properly
- Input validation works correctly
- Error handling returns appropriate status codes
- Tests pass with good coverage
- Code follows TypeScript best practices
- SQL queries are optimized and safe (no injection risk)

## 🎓 What You'll Learn

By creating and working with this agent, you'll learn:
- How to prompt for backend development tasks
- How to structure backend projects properly
- How to implement RESTful APIs with Express
- How to work with SQLite databases
- How to write effective API tests
- How to validate and sanitize inputs
- How to handle errors properly
- How to coordinate backend with frontend agents

## 🔗 Coordination with Other Agents

### With frontend-agent:
- Provide API endpoint specifications
- Ensure response formats match frontend expectations
- Coordinate on error handling

### With qa-agent:
- Provide endpoints for testing
- Fix bugs identified during testing
- Ensure test coverage requirements are met

### With senior-reviewer:
- Submit code for review
- Address code quality feedback
- Implement suggested improvements

### With pm-docs-translator:
- Report task completion
- Provide API documentation details
- Update on blockers or issues

---

**Next**: Create Agent 3 (frontend-agent)
