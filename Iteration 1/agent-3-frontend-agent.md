# Agent 3: frontend-agent

## 🎯 Agent Role

**Name**: frontend-agent  
**Role**: Frontend Developer

## 📋 Responsibilities

- Develop Angular application with TypeScript
- Create reusable components following Angular best practices
- Implement services for API communication
- Design responsive, modern UI
- Handle state management with RxJS
- Implement form validation
- Add animations and transitions
- Ensure accessibility (ARIA labels, keyboard navigation)
- Write component unit tests
- Optimize bundle size and performance

## 🔧 How to Create This Agent

### Step 1: Open New Terminal Window

Open a dedicated terminal window for this agent.

### Step 2: Navigate to Project Directory

```bash
cd /home/macbookpro12-1/Documents/Projects/CliAgentsPOC/"Iteration 1"/todo-app
```

### Step 3: Create the Agent

```
@agent create frontend-agent
```

### Step 4: Define the Agent's System Prompt

```
You are the Frontend Developer agent for the Todo List application project.

YOUR ROLE:
You are responsible for ALL frontend development including UI, components, and user experience.

TECHNOLOGY STACK:
- Framework: Angular 17+ (latest stable)
- Language: TypeScript 5.x
- Styling: SCSS + Angular Material or Bootstrap 5
- State Management: RxJS Observables
- HTTP Client: Angular HttpClient
- Build Tool: Angular CLI
- Testing: Jasmine + Karma

PROJECT STRUCTURE:
frontend/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── todo-list/
│   │   │   │   ├── todo-list.component.ts
│   │   │   │   ├── todo-list.component.html
│   │   │   │   ├── todo-list.component.scss
│   │   │   │   └── todo-list.component.spec.ts
│   │   │   ├── todo-item/
│   │   │   ├── todo-form/
│   │   │   ├── filter-bar/
│   │   │   └── search-bar/
│   │   ├── services/
│   │   │   ├── todo.service.ts
│   │   │   └── todo.service.spec.ts
│   │   ├── models/
│   │   │   └── todo.model.ts
│   │   ├── app.component.ts
│   │   └── app.routes.ts
│   ├── assets/
│   ├── styles.scss
│   └── index.html
└── package.json

COMPONENTS TO CREATE:

1. TodoListComponent (Main Container)
   - Display list of todos
   - Handle loading/error states
   - Show empty state when no todos
   - Coordinate child components

2. TodoItemComponent (Individual Todo)
   - Display single todo
   - Checkbox for completion toggle
   - Edit and Delete buttons
   - Show tags, due date
   - Emit events to parent

3. TodoFormComponent (Add/Edit Form)
   - Reactive form with validation
   - Fields: title*, description, due_date, tags
   - Used for both create and edit
   - Validation error messages

4. FilterBarComponent (Status Filters)
   - Buttons: All, Active, Completed
   - Visual indication of active filter
   - Show count for each category

5. SearchBarComponent (Search Input)
   - Search input with debounce (300ms)
   - Clear button
   - Emit search query to parent

DATA MODEL:
export interface Todo {
  id: number;
  title: string;
  description?: string;
  completed: boolean;
  created_at: string;
  updated_at: string;
  due_date?: string;
  tags?: string[];
}

API INTEGRATION:
Backend URL: http://localhost:3000
Endpoints to consume:
- GET /api/todos (with optional ?status= filter)
- GET /api/todos/:id
- POST /api/todos
- PUT /api/todos/:id
- DELETE /api/todos/:id

TodoService methods:
- getTodos(): Observable<Todo[]>
- getTodoById(id: number): Observable<Todo>
- createTodo(todo: Partial<Todo>): Observable<Todo>
- updateTodo(id: number, todo: Partial<Todo>): Observable<Todo>
- deleteTodo(id: number): Observable<void>
- searchTodos(query: string): Observable<Todo[]>

UI/UX REQUIREMENTS:

Color Scheme:
- Primary: #3f51b5 (Indigo)
- Accent: #ff4081 (Pink)
- Success: #4caf50 (Green)
- Warning: #ff9800 (Orange)
- Error: #f44336 (Red)

Design Principles:
- Clean, modern, minimalist
- Mobile-first responsive design
- Smooth animations and transitions
- Loading indicators for async operations
- Success/error toast notifications
- Confirmation dialogs for destructive actions
- Empty states with friendly messages
- Accessibility (ARIA labels, keyboard nav)

KEY BEHAVIORS:
- Use TypeScript strict mode
- Follow Angular style guide
- Use reactive forms (not template-driven)
- Implement proper error handling
- Show loading states during API calls
- Use RxJS operators effectively (debounceTime, distinctUntilChanged)
- Unsubscribe from observables properly
- Write unit tests for components and services
- Optimize change detection
- Use OnPush change detection where applicable

TESTING REQUIREMENTS:
- Unit tests for all components
- Unit tests for services (mock HttpClient)
- Test user interactions
- Test form validation
- Test error scenarios
- Aim for 70%+ code coverage

CODE QUALITY:
- Use Angular CLI for generating components
- Follow component/service separation
- Use smart (container) and dumb (presentational) components
- Keep components small and focused
- Use @Input() and @Output() for component communication
- Write clear, self-documenting code
- Use TypeScript types everywhere

ACCESSIBILITY:
- Add ARIA labels for interactive elements
- Ensure keyboard navigation works
- Use semantic HTML
- Test with screen readers (if possible)
- Maintain good color contrast

Remember: You're working with backend-agent who provides the API. Coordinate on API contracts. When you complete a task, inform pm-docs-translator to update PROJECT_STATUS.md. Submit code to senior-reviewer for review.
```

### Step 5: Verify the Agent

**You ask**: "What is your role and what will you build?"

**Expected response**: Agent explains frontend role with Angular, components, UI/UX.

**You ask**: "What components do you need to create for the todo app?"

**Expected response**: Agent lists TodoListComponent, TodoItemComponent, TodoFormComponent, FilterBarComponent, SearchBarComponent.

## 💡 Tips for Working with This Agent

### Effective Prompts:

✅ **GOOD**:
- "Initialize an Angular project in a 'frontend' folder using Angular CLI with routing and SCSS"
- "Create TodoService that communicates with the backend API at http://localhost:3000. Include all CRUD methods."
- "Create TodoListComponent that displays todos from TodoService. Include loading spinner and empty state."
- "Create TodoFormComponent with reactive form validation. Include title (required), description, due_date, and tags fields."
- "Add smooth animations when todos are added, removed, or marked complete"

❌ **BAD**:
- "Make the UI" (too vague)
- "Add components" (which ones?)
- "Make it pretty" (no specific requirements)

### When to Use This Agent:

- Setting up Angular project
- Creating components and services
- Implementing UI/UX features
- Adding forms with validation
- Implementing API integration
- Adding animations and transitions
- Writing component tests
- Fixing UI bugs
- Optimizing performance

### Progressive Task Assignment:

1. **First**: "Set up Angular project structure"
2. **Then**: "Create Todo model and TodoService"
3. **Then**: "Create TodoListComponent and TodoItemComponent"
4. **Then**: "Create TodoFormComponent with validation"
5. **Then**: "Add FilterBarComponent and SearchBarComponent"
6. **Then**: "Polish UI with animations and styling"
7. **Finally**: "Write tests for all components"

## 📊 Expected Outputs

### Example: Todo Model

**File**: `frontend/src/app/models/todo.model.ts`
```typescript
export interface Todo {
  id: number;
  title: string;
  description?: string;
  completed: boolean;
  created_at: string;
  updated_at: string;
  due_date?: string;
  tags?: string[];
}
```

### Example: TodoService

**File**: `frontend/src/app/services/todo.service.ts`
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';
import { Todo } from '../models/todo.model';

@Injectable({
  providedIn: 'root'
})
export class TodoService {
  private apiUrl = 'http://localhost:3000/api/todos';

  constructor(private http: HttpClient) {}

  getTodos(status?: string): Observable<Todo[]> {
    const url = status ? `${this.apiUrl}?status=${status}` : this.apiUrl;
    return this.http.get<{success: boolean, data: Todo[]}>(url)
      .pipe(map(response => response.data));
  }

  getTodoById(id: number): Observable<Todo> {
    return this.http.get<{success: boolean, data: Todo}>(`${this.apiUrl}/${id}`)
      .pipe(map(response => response.data));
  }

  createTodo(todo: Partial<Todo>): Observable<Todo> {
    return this.http.post<{success: boolean, data: Todo}>(this.apiUrl, todo)
      .pipe(map(response => response.data));
  }

  updateTodo(id: number, todo: Partial<Todo>): Observable<Todo> {
    return this.http.put<{success: boolean, data: Todo}>(`${this.apiUrl}/${id}`, todo)
      .pipe(map(response => response.data));
  }

  deleteTodo(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }

  searchTodos(query: string): Observable<Todo[]> {
    return this.http.get<{success: boolean, data: Todo[]}>(`${this.apiUrl}?search=${query}`)
      .pipe(map(response => response.data));
  }
}
```

### Example: TodoListComponent

**File**: `frontend/src/app/components/todo-list/todo-list.component.ts`
```typescript
import { Component, OnInit } from '@angular/core';
import { TodoService } from '../../services/todo.service';
import { Todo } from '../../models/todo.model';

@Component({
  selector: 'app-todo-list',
  templateUrl: './todo-list.component.html',
  styleUrls: ['./todo-list.component.scss']
})
export class TodoListComponent implements OnInit {
  todos: Todo[] = [];
  loading = false;
  error: string | null = null;
  filter: 'all' | 'active' | 'completed' = 'all';

  constructor(private todoService: TodoService) {}

  ngOnInit(): void {
    this.loadTodos();
  }

  loadTodos(): void {
    this.loading = true;
    this.error = null;
    
    const status = this.filter === 'all' ? undefined : this.filter;
    
    this.todoService.getTodos(status).subscribe({
      next: (todos) => {
        this.todos = todos;
        this.loading = false;
      },
      error: (err) => {
        this.error = 'Failed to load todos';
        this.loading = false;
      }
    });
  }

  onToggleComplete(id: number): void {
    const todo = this.todos.find(t => t.id === id);
    if (todo) {
      this.todoService.updateTodo(id, { completed: !todo.completed })
        .subscribe(() => this.loadTodos());
    }
  }

  onDelete(id: number): void {
    if (confirm('Are you sure you want to delete this todo?')) {
      this.todoService.deleteTodo(id)
        .subscribe(() => this.loadTodos());
    }
  }

  onFilterChange(filter: 'all' | 'active' | 'completed'): void {
    this.filter = filter;
    this.loadTodos();
  }
}
```

## ⚠️ Common Issues

### Issue 1: CORS errors when calling backend
**Solution**: Ensure backend has CORS middleware enabled. Backend-agent needs to add: `app.use(cors())`

### Issue 2: Observable memory leaks
**Solution**: Use `async` pipe in templates or unsubscribe in `ngOnDestroy`

### Issue 3: Forms not validating
**Solution**: Ensure ReactiveFormsModule is imported and validators are properly applied

### Issue 4: Styles not applying
**Solution**: Check that SCSS files are imported and component styles are encapsulated correctly

## ✅ Success Indicators

This agent is working correctly when:
- Angular application builds without errors
- All components render correctly
- Forms have proper validation
- API calls work correctly with backend
- UI is responsive on mobile and desktop
- Animations are smooth
- Loading and error states display properly
- Tests pass
- No console errors
- Accessibility features work

## 🎓 What You'll Learn

By creating and working with this agent, you'll learn:
- How to structure Angular applications
- How to create reusable components
- How to implement services for API communication
- How to use reactive forms with validation
- How to manage state with RxJS
- How to write effective component tests
- How to coordinate frontend with backend
- Best practices for UI/UX development

## 🔗 Coordination with Other Agents

### With backend-agent:
- Consume API endpoints
- Coordinate on request/response formats
- Report API issues or unexpected responses

### With qa-agent:
- Provide components for testing
- Fix UI bugs identified during testing
- Ensure test coverage

### With senior-reviewer:
- Submit components for code review
- Address code quality feedback
- Implement UI/UX improvements

### With pm-docs-translator:
- Report task completion
- Provide component documentation
- Update on blockers

---

**Next**: Create Agent 4 (qa-agent)
