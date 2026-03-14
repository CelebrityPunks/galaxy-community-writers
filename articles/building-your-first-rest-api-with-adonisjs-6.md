# Building Your First REST API with AdonisJS 6

Building backend APIs in Node.js often means stitching together dozens of packages for routing, validation, database access, and authentication. AdonisJS 6 takes a different approach. Inspired by frameworks like Laravel, it ships with everything you need out of the box — a powerful ORM, built-in validation, first-class authentication, and a structured project layout that scales from side projects to production systems.

In this tutorial, you will build a complete task management REST API from scratch using AdonisJS 6. Along the way, you will learn how to set up a project, define routes and controllers, model your database with Lucid ORM, validate incoming requests with VineJS, secure endpoints with token-based authentication, handle errors gracefully, and write tests to verify your API works correctly.

## Prerequisites

Before you begin, make sure you have the following:

- **Node.js** v20.6 or later installed on your machine
- **npm** v9 or later (ships with Node.js)
- A running **PostgreSQL** instance (AdonisJS also supports MySQL, SQLite, and MSSQL)
- A REST client such as **Postman**, **Insomnia**, or **cURL** for testing endpoints
- Familiarity with TypeScript, REST APIs, and basic SQL concepts

## Step 1: Setting Up Your AdonisJS 6 Project

AdonisJS 6 provides a CLI tool that scaffolds a fully configured project in seconds. Open your terminal and run:

```bash
npm init adonisjs@latest task-api -- --kit=api --db=postgres --auth-guard=access_tokens
```

This command creates a new project in the `task-api` directory with the following configuration:

- The **API starter kit**, which strips away views and static asset handling for a lean REST API setup
- **PostgreSQL** as the database driver via the Lucid ORM
- **Access token authentication** using the `@adonisjs/auth` package

Navigate into your project:

```bash
cd task-api
```

### Understanding the Project Structure

AdonisJS enforces a convention-over-configuration structure that keeps your code organized as it grows:

```
task-api/
├── app/
│   ├── controllers/       # HTTP request handlers
│   ├── models/            # Lucid ORM model definitions
│   ├── middleware/         # HTTP middleware (auth, logging, etc.)
│   └── validators/        # VineJS request validation schemas
├── config/                # Application configuration files
├── database/
│   ├── migrations/        # Database schema migration files
│   └── seeders/           # Database seed scripts
├── start/
│   ├── routes.ts          # All route definitions
│   └── kernel.ts          # Middleware registration
├── tests/                 # Test files
├── .env                   # Environment variables
└── adonisrc.ts            # AdonisJS configuration
```

Each directory has a clear responsibility. Controllers handle HTTP logic, models define your data layer, validators enforce input rules, and middleware manages cross-cutting concerns. This separation prevents the tangled code that often emerges in unstructured Express applications.

### Configure Your Database

Open the `.env` file and update the database credentials to match your PostgreSQL setup:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_DATABASE=task_api
```

Create the database in PostgreSQL:

```bash
createdb task_api
```

Start the development server to confirm everything works:

```bash
node ace serve --watch
```

You should see output indicating the server is running at `http://localhost:3333`. The `--watch` flag enables hot reloading, so changes to your code are picked up automatically.

## Step 2: Routing and Controllers

AdonisJS separates route definitions from request handling logic. Routes live in `start/routes.ts`, and each route points to a controller method that processes the request.

### Defining Routes

Open `start/routes.ts` and define the routes for your task API:

```typescript
import router from '@adonisjs/core/services/router'
import { middleware } from '#start/kernel'

const AuthController = () => import('#controllers/auth_controller')
const TasksController = () => import('#controllers/tasks_controller')

// Public routes
router.post('/api/register', [AuthController, 'register'])
router.post('/api/login', [AuthController, 'login'])

// Protected routes
router.group(() => {
  router.post('/api/logout', [AuthController, 'logout'])

  router.get('/api/tasks', [TasksController, 'index'])
  router.post('/api/tasks', [TasksController, 'store'])
  router.get('/api/tasks/:id', [TasksController, 'show'])
  router.put('/api/tasks/:id', [TasksController, 'update'])
  router.delete('/api/tasks/:id', [TasksController, 'destroy'])
}).use(middleware.auth())
```

AdonisJS uses lazy imports for controllers, which means they are loaded only when a matching route is hit. This improves startup performance. The `middleware.auth()` call protects the grouped routes, requiring a valid authentication token.

### Creating Controllers

Generate the controllers using the Ace CLI:

```bash
node ace make:controller auth
node ace make:controller task
```

Open `app/controllers/tasks_controller.ts` and implement the CRUD operations:

```typescript
import type { HttpContext } from '@adonisjs/core/http'
import Task from '#models/task'
import { createTaskValidator, updateTaskValidator } from '#validators/task'

export default class TasksController {
  async index({ auth, request }: HttpContext) {
    const page = request.input('page', 1)
    const limit = request.input('limit', 20)

    const tasks = await Task.query()
      .where('userId', auth.user!.id)
      .orderBy('createdAt', 'desc')
      .paginate(page, limit)

    return tasks
  }

  async store({ auth, request, response }: HttpContext) {
    const payload = await request.validateUsing(createTaskValidator)

    const task = await Task.create({
      ...payload,
      userId: auth.user!.id,
    })

    return response.created(task)
  }

  async show({ auth, params, response }: HttpContext) {
    const task = await Task.query()
      .where('id', params.id)
      .where('userId', auth.user!.id)
      .first()

    if (!task) {
      return response.notFound({ message: 'Task not found' })
    }

    return task
  }

  async update({ auth, params, request, response }: HttpContext) {
    const task = await Task.query()
      .where('id', params.id)
      .where('userId', auth.user!.id)
      .first()

    if (!task) {
      return response.notFound({ message: 'Task not found' })
    }

    const payload = await request.validateUsing(updateTaskValidator)
    task.merge(payload)
    await task.save()

    return task
  }

  async destroy({ auth, params, response }: HttpContext) {
    const task = await Task.query()
      .where('id', params.id)
      .where('userId', auth.user!.id)
      .first()

    if (!task) {
      return response.notFound({ message: 'Task not found' })
    }

    await task.delete()
    return response.noContent()
  }
}
```

Every query filters by `auth.user!.id`, ensuring users can only access their own tasks. This pattern prevents a common security mistake where one user can read or modify another user's data by guessing IDs.

## Step 3: Database with Lucid ORM

Lucid is the ORM built into AdonisJS. It provides an Active Record implementation with migrations, model relationships, query scopes, and serialization hooks.

### Creating Migrations

Generate a migration for the tasks table:

```bash
node ace make:migration tasks
```

Open the generated migration file in `database/migrations/` and define the schema:

```typescript
import { BaseSchema } from '@adonisjs/lucid/schema'

export default class extends BaseSchema {
  protected tableName = 'tasks'

  async up() {
    this.schema.createTable(this.tableName, (table) => {
      table.increments('id').primary()
      table
        .integer('user_id')
        .unsigned()
        .references('id')
        .inTable('users')
        .onDelete('CASCADE')
        .notNullable()
      table.string('title', 255).notNullable()
      table.text('description').nullable()
      table.enum('status', ['pending', 'in_progress', 'completed']).defaultTo('pending')
      table.enum('priority', ['low', 'medium', 'high']).defaultTo('medium')
      table.timestamp('due_date').nullable()
      table.timestamp('created_at').notNullable()
      table.timestamp('updated_at').notNullable()
    })
  }

  async down() {
    this.schema.dropTable(this.tableName)
  }
}
```

The migration defines a foreign key relationship to the `users` table with `CASCADE` deletion, meaning that when a user is deleted, all their tasks are automatically removed. Run the migration:

```bash
node ace migration:run
```

### Defining the Model

Generate the Task model:

```bash
node ace make:model task
```

Open `app/models/task.ts` and configure it:

```typescript
import { DateTime } from 'luxon'
import { BaseModel, column, belongsTo } from '@adonisjs/lucid/orm'
import type { BelongsTo } from '@adonisjs/lucid/types/relations'
import User from '#models/user'

export default class Task extends BaseModel {
  @column({ isPrimary: true })
  declare id: number

  @column()
  declare userId: number

  @column()
  declare title: string

  @column()
  declare description: string | null

  @column()
  declare status: 'pending' | 'in_progress' | 'completed'

  @column()
  declare priority: 'low' | 'medium' | 'high'

  @column.dateTime()
  declare dueDate: DateTime | null

  @column.dateTime({ autoCreate: true })
  declare createdAt: DateTime

  @column.dateTime({ autoCreate: true, autoUpdate: true })
  declare updatedAt: DateTime

  @belongsTo(() => User)
  declare user: BelongsTo<typeof User>
}
```

Lucid automatically maps camelCase property names to snake_case column names. The `@column.dateTime` decorator with `autoCreate` and `autoUpdate` options handles timestamp management without any manual work.

### Adding the Relationship to the User Model

Open `app/models/user.ts` and add the inverse relationship:

```typescript
import { hasMany } from '@adonisjs/lucid/orm'
import type { HasMany } from '@adonisjs/lucid/types/relations'
import Task from '#models/task'

// Inside the User class, add:
@hasMany(() => Task)
declare tasks: HasMany<typeof Task>
```

With this relationship defined, you can load a user's tasks eagerly using `User.query().preload('tasks')`, which executes an efficient JOIN query instead of the N+1 queries you might get with naive data loading.

## Step 4: Validation with VineJS

AdonisJS 6 uses VineJS for request validation. VineJS compiles validation schemas into optimized JavaScript functions at boot time, making it one of the fastest validation libraries available for Node.js.

Generate a validator file:

```bash
node ace make:validator task
```

Open `app/validators/task.ts` and define the validation rules:

```typescript
import vine from '@vinejs/vine'

export const createTaskValidator = vine.compile(
  vine.object({
    title: vine.string().trim().minLength(3).maxLength(255),
    description: vine.string().trim().maxLength(1000).optional(),
    status: vine.enum(['pending', 'in_progress', 'completed']).optional(),
    priority: vine.enum(['low', 'medium', 'high']).optional(),
    dueDate: vine.date({ formats: ['YYYY-MM-DD'] }).optional(),
  })
)

export const updateTaskValidator = vine.compile(
  vine.object({
    title: vine.string().trim().minLength(3).maxLength(255).optional(),
    description: vine.string().trim().maxLength(1000).optional(),
    status: vine.enum(['pending', 'in_progress', 'completed']).optional(),
    priority: vine.enum(['low', 'medium', 'high']).optional(),
    dueDate: vine.date({ formats: ['YYYY-MM-DD'] }).optional(),
  })
)
```

The `vine.compile()` call pre-compiles the validation schema into an optimized function. This means validation runs in microseconds at request time rather than re-parsing the schema on every request. When a request fails validation, AdonisJS automatically returns a 422 response with detailed error messages:

```json
{
  "errors": [
    {
      "message": "The title field must have at least 3 characters",
      "rule": "minLength",
      "field": "title"
    }
  ]
}
```

You can also define validation for registration and login. Create `app/validators/auth.ts`:

```typescript
import vine from '@vinejs/vine'

export const registerValidator = vine.compile(
  vine.object({
    fullName: vine.string().trim().minLength(2).maxLength(100),
    email: vine.string().trim().email().normalizeEmail(),
    password: vine.string().minLength(8).maxLength(128),
  })
)

export const loginValidator = vine.compile(
  vine.object({
    email: vine.string().trim().email().normalizeEmail(),
    password: vine.string(),
  })
)
```

## Step 5: Authentication

AdonisJS 6 provides a modular authentication system that supports session-based auth, access tokens, and custom guards. Since this is a REST API, you will use access token authentication.

The `--auth-guard=access_tokens` flag you passed during project setup already configured the auth package and created the necessary migration for storing tokens. If you inspect the `users` migration, you will see the standard fields. The auth package also creates an `auth_access_tokens` table for persisting tokens.

### Implementing the Auth Controller

Open `app/controllers/auth_controller.ts`:

```typescript
import type { HttpContext } from '@adonisjs/core/http'
import User from '#models/user'
import { registerValidator, loginValidator } from '#validators/auth'

export default class AuthController {
  async register({ request, response }: HttpContext) {
    const payload = await request.validateUsing(registerValidator)

    const existingUser = await User.findBy('email', payload.email)
    if (existingUser) {
      return response.conflict({ message: 'A user with this email already exists' })
    }

    const user = await User.create(payload)
    const token = await User.accessTokens.create(user)

    return response.created({
      user: {
        id: user.id,
        fullName: user.fullName,
        email: user.email,
      },
      token: token.toJSON(),
    })
  }

  async login({ request, response }: HttpContext) {
    const { email, password } = await request.validateUsing(loginValidator)

    const user = await User.verifyCredentials(email, password)
    const token = await User.accessTokens.create(user)

    return response.ok({
      user: {
        id: user.id,
        fullName: user.fullName,
        email: user.email,
      },
      token: token.toJSON(),
    })
  }

  async logout({ auth, response }: HttpContext) {
    const user = auth.user!
    await User.accessTokens.delete(user, user.currentAccessToken.identifier)

    return response.ok({ message: 'Logged out successfully' })
  }
}
```

The `User.verifyCredentials()` method is provided by AdonisJS and handles password hashing comparison securely using the configured hashing driver (argon2 by default). If credentials are invalid, it throws an `InvalidCredentialsException` that results in a 400 response.

### Testing Authentication Flow

Start the server and test the registration endpoint:

```bash
curl -X POST http://localhost:3333/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Jane Doe",
    "email": "jane@example.com",
    "password": "securepassword123"
  }'
```

The response includes a token object. Use the token value in subsequent requests:

```bash
curl http://localhost:3333/api/tasks \
  -H "Authorization: Bearer oat_MTA.VGhpcyBpcyBhIHRva2Vu..."
```

Requests without a valid token to protected routes receive a 401 Unauthorized response automatically.

## Step 6: Error Handling

AdonisJS provides a global exception handler that catches all unhandled exceptions and converts them into appropriate HTTP responses. This handler lives at `app/exceptions/handler.ts`.

### Customizing the Exception Handler

Open `app/exceptions/handler.ts` and customize it:

```typescript
import app from '@adonisjs/core/services/app'
import { HttpContext, ExceptionHandler } from '@adonisjs/core/http'

export default class HttpExceptionHandler extends ExceptionHandler {
  protected debug = !app.inProduction

  async handle(error: unknown, ctx: HttpContext) {
    const { response } = ctx

    if (error instanceof Error) {
      switch ((error as any).code) {
        case 'E_ROUTE_NOT_FOUND':
          return response.notFound({
            message: 'The requested endpoint does not exist',
          })

        case 'E_VALIDATION_ERROR':
          return response.unprocessableEntity({
            message: 'Validation failed',
            errors: (error as any).messages,
          })

        case 'E_UNAUTHORIZED_ACCESS':
          return response.unauthorized({
            message: 'You must be logged in to access this resource',
          })

        case 'E_ROW_NOT_FOUND':
          return response.notFound({
            message: 'The requested resource was not found',
          })
      }
    }

    return super.handle(error, ctx)
  }

  async report(error: unknown, ctx: HttpContext) {
    if (app.inProduction && this.shouldReport(error as any)) {
      ctx.logger.error({ err: error }, 'Unhandled exception')
    }
    return super.report(error, ctx)
  }
}
```

The `handle` method intercepts known exception types and returns consistent, structured JSON responses. The `report` method logs errors in production for monitoring. The `debug` flag controls whether stack traces are included in responses — enabled in development for easier debugging, disabled in production to avoid leaking internal details.

### Creating Custom Exceptions

For domain-specific errors, create custom exception classes:

```bash
node ace make:exception unauthorized
```

```typescript
import { Exception } from '@adonisjs/core/exceptions'

export default class UnauthorizedException extends Exception {
  static status = 403
  static code = 'E_FORBIDDEN'
  static message = 'You do not have permission to perform this action'
}
```

You can throw this exception anywhere in your controllers or services, and the global handler will catch it and return the proper response.

## Step 7: Testing

AdonisJS 6 ships with Japa, a testing framework built specifically for Node.js. It supports API testing out of the box with a built-in HTTP client that makes requests directly to your application without needing a running server.

### Configuring the Test Database

Create a `.env.test` file to use a separate database for testing:

```env
DB_DATABASE=task_api_test
NODE_ENV=test
```

Create the test database:

```bash
createdb task_api_test
```

### Writing API Tests

Create a test file at `tests/functional/tasks.spec.ts`:

```typescript
import { test } from '@japa/runner'
import User from '#models/user'
import Task from '#models/task'

test.group('Tasks API', (group) => {
  group.each.setup(async () => {
    await Task.query().delete()
    await User.query().delete()
  })

  test('should require authentication to list tasks', async ({ client }) => {
    const response = await client.get('/api/tasks')
    response.assertStatus(401)
  })

  test('should create a new task', async ({ client }) => {
    const user = await User.create({
      fullName: 'Test User',
      email: 'test@example.com',
      password: 'password123',
    })

    const token = await User.accessTokens.create(user)

    const response = await client
      .post('/api/tasks')
      .header('Authorization', `Bearer ${token.value!.release()}`)
      .json({
        title: 'Write unit tests',
        description: 'Cover all CRUD operations',
        priority: 'high',
      })

    response.assertStatus(201)
    response.assertBodyContains({
      title: 'Write unit tests',
      priority: 'high',
      status: 'pending',
    })
  })

  test('should list only tasks belonging to the authenticated user', async ({ client }) => {
    const user1 = await User.create({
      fullName: 'User One',
      email: 'user1@example.com',
      password: 'password123',
    })

    const user2 = await User.create({
      fullName: 'User Two',
      email: 'user2@example.com',
      password: 'password123',
    })

    await Task.create({ title: 'User 1 task', userId: user1.id })
    await Task.create({ title: 'User 2 task', userId: user2.id })

    const token = await User.accessTokens.create(user1)

    const response = await client
      .get('/api/tasks')
      .header('Authorization', `Bearer ${token.value!.release()}`)

    response.assertStatus(200)
    response.assertBodyContains({ data: [{ title: 'User 1 task' }] })
  })

  test('should update a task', async ({ client }) => {
    const user = await User.create({
      fullName: 'Test User',
      email: 'test@example.com',
      password: 'password123',
    })

    const task = await Task.create({
      title: 'Original title',
      userId: user.id,
    })

    const token = await User.accessTokens.create(user)

    const response = await client
      .put(`/api/tasks/${task.id}`)
      .header('Authorization', `Bearer ${token.value!.release()}`)
      .json({ title: 'Updated title', status: 'completed' })

    response.assertStatus(200)
    response.assertBodyContains({
      title: 'Updated title',
      status: 'completed',
    })
  })

  test('should delete a task', async ({ client }) => {
    const user = await User.create({
      fullName: 'Test User',
      email: 'test@example.com',
      password: 'password123',
    })

    const task = await Task.create({
      title: 'To be deleted',
      userId: user.id,
    })

    const token = await User.accessTokens.create(user)

    const response = await client
      .delete(`/api/tasks/${task.id}`)
      .header('Authorization', `Bearer ${token.value!.release()}`)

    response.assertStatus(204)
  })

  test('should return 404 when accessing another user task', async ({ client }) => {
    const user1 = await User.create({
      fullName: 'User One',
      email: 'user1@example.com',
      password: 'password123',
    })

    const user2 = await User.create({
      fullName: 'User Two',
      email: 'user2@example.com',
      password: 'password123',
    })

    const task = await Task.create({
      title: 'Private task',
      userId: user2.id,
    })

    const token = await User.accessTokens.create(user1)

    const response = await client
      .get(`/api/tasks/${task.id}`)
      .header('Authorization', `Bearer ${token.value!.release()}`)

    response.assertStatus(404)
  })

  test('should reject invalid task data', async ({ client }) => {
    const user = await User.create({
      fullName: 'Test User',
      email: 'test@example.com',
      password: 'password123',
    })

    const token = await User.accessTokens.create(user)

    const response = await client
      .post('/api/tasks')
      .header('Authorization', `Bearer ${token.value!.release()}`)
      .json({ title: 'ab' }) // Too short, minimum 3 characters

    response.assertStatus(422)
  })
})
```

Run the tests:

```bash
node ace test --force-exit
```

Japa provides built-in assertion methods like `assertStatus`, `assertBodyContains`, and `assertBody` that make API testing expressive and readable. The `group.each.setup` hook runs before each test, clearing the database to ensure test isolation.

### Database Transactions for Test Isolation

For faster test cleanup, you can wrap each test in a database transaction that rolls back after the test completes. Add this to your test group setup:

```typescript
import db from '@adonisjs/lucid/services/db'

test.group('Tasks API', (group) => {
  group.each.setup(async () => {
    await db.beginGlobalTransaction()
    return () => db.rollbackGlobalTransaction()
  })
})
```

This approach is significantly faster than deleting records because it avoids writing to disk entirely.

## Deploying to Production

When you are ready to deploy your AdonisJS API, you can use [Galaxy](https://galaxy.meteor.com) to host your Node.js application. Galaxy provides built-in support for Node.js applications with container-based deployments, automatic SSL, real-time monitoring, and seamless scaling. Configure your production environment variables, run your migrations with `node ace migration:run --force`, and deploy with confidence knowing your application is running on infrastructure designed for Node.js workloads.

## Conclusion

You have built a fully functional REST API with AdonisJS 6 that covers the core patterns you will use in real-world applications. Starting with project scaffolding, you defined routes and controllers that follow a clean separation of concerns. You modeled your data with Lucid ORM, using migrations to version your schema and relationships to connect your models. VineJS validation ensures every request meets your data requirements before it reaches your business logic. Token-based authentication secures your endpoints, and the global exception handler provides consistent error responses. Finally, Japa tests verify that everything works correctly and keeps working as your codebase evolves.

AdonisJS 6 stands out because it eliminates the decision fatigue of choosing and configuring individual packages. Every component is designed to work together, which means fewer compatibility issues, less boilerplate, and more time spent on features that matter to your users. The framework's TypeScript-first approach catches errors at compile time rather than at runtime, and its convention-based structure makes it easy for new team members to navigate the codebase.

From here, you can extend this API with features like role-based access control, file uploads with the Drive package, email notifications with the Mail package, or WebSocket support for real-time updates. AdonisJS provides official packages for all of these, following the same integrated design philosophy that makes the core framework productive.
