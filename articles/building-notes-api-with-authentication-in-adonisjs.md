# Building a Notes API with Authentication in AdonisJS: A Clean and Scalable Architecture

Building a robust REST API with proper authentication is a fundamental skill for backend developers. While Express.js gives you raw flexibility, AdonisJS provides a batteries-included framework that handles routing, ORM, validation, and authentication out of the box — letting you focus on business logic instead of wiring together dozens of packages.

In this tutorial, you will build a fully functional Notes API with user authentication using AdonisJS v6. By the end, you will have a production-ready API that supports user registration, login, and full CRUD operations on notes — all following clean architecture principles that scale well as your application grows.

## Prerequisites

Before getting started, make sure you have the following installed on your machine:

- **Node.js** v20.6 or later
- **npm** v9 or later (ships with Node.js)
- A database — we will use **PostgreSQL** in this tutorial, but AdonisJS supports MySQL, SQLite, and MSSQL as well
- A REST client like **Postman**, **Insomnia**, or **cURL** for testing endpoints

You should also have a working understanding of JavaScript/TypeScript, REST APIs, and basic SQL concepts.

## Step 1: Setting Up Your AdonisJS Project

AdonisJS v6 ships with a CLI tool that scaffolds a new project with sensible defaults. Open your terminal and run:

```bash
npm init adonisjs@latest notes-api -- --kit=api --db=postgres --auth-guard=access_tokens
```

This single command does several things:

- Creates a new AdonisJS project in the `notes-api` directory
- Uses the **API starter kit** (no views or static assets — perfect for a REST API)
- Configures **PostgreSQL** as the database driver
- Sets up **access token-based authentication** using the `@adonisjs/auth` package

Once the scaffolding completes, navigate into the project:

```bash
cd notes-api
```

### Understanding the Project Structure

AdonisJS follows a convention-over-configuration approach. Here is what the key directories look like:

```
notes-api/
├── app/
│   ├── controllers/       # Route handlers
│   ├── models/            # Lucid ORM models
│   ├── middleware/         # HTTP middleware
│   └── validators/        # Request validation schemas
├── config/                # Application configuration
├── database/
│   ├── migrations/        # Database schema migrations
│   └── seeders/           # Seed data scripts
├── start/
│   ├── routes.ts          # Route definitions
│   └── kernel.ts          # Middleware registration
├── .env                   # Environment variables
└── adonisrc.ts            # AdonisJS configuration
```

This structure enforces separation of concerns from the start. Controllers handle HTTP logic, models manage data access, validators enforce input rules, and middleware handles cross-cutting concerns like authentication.

### Configure Your Database

Open the `.env` file and update the database credentials to match your local PostgreSQL setup:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_DATABASE=notes_api
```

Create the database in PostgreSQL:

```bash
psql -U postgres -c "CREATE DATABASE notes_api;"
```

## Step 2: Setting Up User Authentication

The API starter kit with the `--auth-guard=access_tokens` flag already configures token-based authentication. AdonisJS generates a `User` model, a migration for the `users` table, and an `access_tokens` migration. Let us review what was generated and build on top of it.

### The User Model

Open `app/models/user.ts`. You will see a model like this:

```typescript
// app/models/user.ts
import { DateTime } from 'luxon'
import hash from '@adonisjs/core/services/hash'
import { compose } from '@adonisjs/core/helpers'
import { BaseModel, column } from '@adonisjs/lucid/orm'
import { withAuthFinder } from '@adonisjs/auth/mixins/lucid'
import { DbAccessTokensProvider } from '@adonisjs/auth/access_tokens'

const AuthFinder = withAuthFinder(() => hash.use('scrypt'), {
  uids: ['email'],
  passwordColumnName: 'password',
})

export default class User extends compose(BaseModel, AuthFinder) {
  @column({ isPrimary: true })
  declare id: number

  @column()
  declare fullName: string | null

  @column()
  declare email: string

  @column({ serializeAs: null })
  declare password: string

  @column.dateTime({ autoCreate: true })
  declare createdAt: DateTime

  @column.dateTime({ autoCreate: true, autoUpdate: true })
  declare updatedAt: DateTime | null

  static accessTokens = DbAccessTokensProvider.forModel(User)
}
```

Key things to note:

- **`withAuthFinder`** is a mixin that adds methods like `verifyCredentials` to the model. It uses `scrypt` for password hashing — a secure, modern algorithm.
- **`serializeAs: null`** on the password column ensures passwords are never exposed in JSON responses.
- **`DbAccessTokensProvider`** stores access tokens in the database, giving you the ability to revoke tokens and manage sessions server-side.

### Building the Auth Controller

Create the authentication controller:

```bash
node ace make:controller auth
```

Now implement registration and login endpoints:

```typescript
// app/controllers/auth_controller.ts
import User from '#models/user'
import type { HttpContext } from '@adonisjs/core/http'
import { createAuthValidator, loginValidator } from '#validators/auth'

export default class AuthController {
  async register({ request, response }: HttpContext) {
    const data = await request.validateUsing(createAuthValidator)

    const user = await User.create(data)
    const token = await User.accessTokens.create(user)

    return response.created({
      message: 'Account created successfully',
      user: user.serialize(),
      token: token,
    })
  }

  async login({ request, response }: HttpContext) {
    const { email, password } = await request.validateUsing(loginValidator)

    const user = await User.verifyCredentials(email, password)
    const token = await User.accessTokens.create(user)

    return response.ok({
      message: 'Login successful',
      user: user.serialize(),
      token: token,
    })
  }

  async logout({ auth, response }: HttpContext) {
    const user = auth.getUserOrFail()
    const token = auth.user!.currentAccessToken

    await User.accessTokens.delete(user, token.identifier)

    return response.ok({
      message: 'Logged out successfully',
    })
  }

  async me({ auth, response }: HttpContext) {
    const user = auth.getUserOrFail()

    return response.ok({
      user: user.serialize(),
    })
  }
}
```

### Creating Auth Validators

AdonisJS uses VineJS for validation — a fast, type-safe schema validation library. Create the validator file:

```bash
node ace make:validator auth
```

```typescript
// app/validators/auth.ts
import vine from '@vinejs/vine'

export const createAuthValidator = vine.compile(
  vine.object({
    fullName: vine.string().trim().minLength(3).maxLength(100),
    email: vine
      .string()
      .email()
      .normalizeEmail()
      .unique(async (db, value) => {
        const user = await db.from('users').where('email', value).first()
        return !user
      }),
    password: vine.string().minLength(8).maxLength(64),
  })
)

export const loginValidator = vine.compile(
  vine.object({
    email: vine.string().email().normalizeEmail(),
    password: vine.string(),
  })
)
```

The `unique` rule on the email field runs a database query during validation to prevent duplicate accounts — a pattern built directly into VineJS when used with AdonisJS.

### Registering Auth Routes

Open `start/routes.ts` and add the authentication routes:

```typescript
// start/routes.ts
import router from '@adonisjs/core/services/router'
import { middleware } from '#start/kernel'

const AuthController = () => import('#controllers/auth_controller')
const NotesController = () => import('#controllers/notes_controller')

// Public routes
router.group(() => {
  router.post('/register', [AuthController, 'register'])
  router.post('/login', [AuthController, 'login'])
}).prefix('/api/auth')

// Protected routes
router.group(() => {
  router.post('/logout', [AuthController, 'logout'])
  router.get('/me', [AuthController, 'me'])
}).prefix('/api/auth').use(middleware.auth())
```

Notice how AdonisJS uses **lazy imports** for controllers via arrow functions. This improves startup performance by only loading controllers when their routes are actually hit.

## Step 3: Creating the Note Model and Migration

Now let us build the core of the application — the Note model and its database migration.

### Generate the Model and Migration

```bash
node ace make:model note -m
```

The `-m` flag generates both the model and a corresponding migration file.

### Define the Migration

Open the generated migration file in `database/migrations/` and define the notes table schema:

```typescript
// database/migrations/XXXX_create_notes_table.ts
import { BaseSchema } from '@adonisjs/lucid/schema'

export default class extends BaseSchema {
  protected tableName = 'notes'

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
      table.text('content').notNullable()
      table.boolean('is_archived').defaultTo(false)
      table.timestamp('created_at').notNullable()
      table.timestamp('updated_at').nullable()
    })
  }

  async down() {
    this.schema.dropTable(this.tableName)
  }
}
```

Key design decisions here:

- **`user_id` with a foreign key** ensures every note belongs to a user, and `CASCADE` on delete means if a user is removed, their notes are automatically cleaned up.
- **`is_archived`** provides a soft-archive mechanism instead of hard deletion, which is a common production pattern.
- **Timestamps** are handled automatically by AdonisJS when configured in the model.

### Define the Note Model

```typescript
// app/models/note.ts
import { DateTime } from 'luxon'
import { BaseModel, column, belongsTo } from '@adonisjs/lucid/orm'
import type { BelongsTo } from '@adonisjs/lucid/types/relations'
import User from '#models/user'

export default class Note extends BaseModel {
  @column({ isPrimary: true })
  declare id: number

  @column()
  declare userId: number

  @column()
  declare title: string

  @column()
  declare content: string

  @column()
  declare isArchived: boolean

  @column.dateTime({ autoCreate: true })
  declare createdAt: DateTime

  @column.dateTime({ autoCreate: true, autoUpdate: true })
  declare updatedAt: DateTime | null

  @belongsTo(() => User)
  declare user: BelongsTo<typeof User>
}
```

### Add the HasMany Relationship to User

Update the User model to establish the other side of the relationship:

```typescript
// app/models/user.ts — add these imports and the relationship
import { hasMany } from '@adonisjs/lucid/orm'
import type { HasMany } from '@adonisjs/lucid/types/relations'
import Note from '#models/note'

// Inside the User class, add:
@hasMany(() => Note)
declare notes: HasMany<typeof Note>
```

### Run Migrations

With the schema defined, run the migrations to create the tables:

```bash
node ace migration:run
```

You should see output confirming that the `users`, `access_tokens`, and `notes` tables were created.

## Step 4: Building CRUD API Endpoints for Notes

Now for the main feature — create the notes controller with full CRUD operations.

```bash
node ace make:controller note
```

```typescript
// app/controllers/notes_controller.ts
import Note from '#models/note'
import type { HttpContext } from '@adonisjs/core/http'
import { createNoteValidator, updateNoteValidator } from '#validators/note'

export default class NotesController {
  /**
   * List all notes for the authenticated user
   */
  async index({ auth, request, response }: HttpContext) {
    const user = auth.getUserOrFail()
    const page = request.input('page', 1)
    const limit = request.input('limit', 20)
    const showArchived = request.input('archived', false)

    const notes = await Note.query()
      .where('userId', user.id)
      .if(!showArchived, (query) => {
        query.where('isArchived', false)
      })
      .orderBy('createdAt', 'desc')
      .paginate(page, limit)

    return response.ok(notes)
  }

  /**
   * Create a new note
   */
  async store({ auth, request, response }: HttpContext) {
    const user = auth.getUserOrFail()
    const data = await request.validateUsing(createNoteValidator)

    const note = await Note.create({
      ...data,
      userId: user.id,
    })

    return response.created({
      message: 'Note created successfully',
      note: note.serialize(),
    })
  }

  /**
   * Show a single note
   */
  async show({ auth, params, response }: HttpContext) {
    const user = auth.getUserOrFail()

    const note = await Note.query()
      .where('id', params.id)
      .where('userId', user.id)
      .firstOrFail()

    return response.ok({ note: note.serialize() })
  }

  /**
   * Update an existing note
   */
  async update({ auth, params, request, response }: HttpContext) {
    const user = auth.getUserOrFail()
    const data = await request.validateUsing(updateNoteValidator)

    const note = await Note.query()
      .where('id', params.id)
      .where('userId', user.id)
      .firstOrFail()

    note.merge(data)
    await note.save()

    return response.ok({
      message: 'Note updated successfully',
      note: note.serialize(),
    })
  }

  /**
   * Delete a note
   */
  async destroy({ auth, params, response }: HttpContext) {
    const user = auth.getUserOrFail()

    const note = await Note.query()
      .where('id', params.id)
      .where('userId', user.id)
      .firstOrFail()

    await note.delete()

    return response.ok({
      message: 'Note deleted successfully',
    })
  }

  /**
   * Archive/unarchive a note
   */
  async toggleArchive({ auth, params, response }: HttpContext) {
    const user = auth.getUserOrFail()

    const note = await Note.query()
      .where('id', params.id)
      .where('userId', user.id)
      .firstOrFail()

    note.isArchived = !note.isArchived
    await note.save()

    return response.ok({
      message: note.isArchived ? 'Note archived' : 'Note unarchived',
      note: note.serialize(),
    })
  }
}
```

There is an important security pattern here: every query filters by `userId`. This ensures users can only access their own notes. Without this, a user could guess another user's note ID and read or modify their data — a common vulnerability in poorly designed APIs known as an Insecure Direct Object Reference (IDOR).

### Create Note Validators

```bash
node ace make:validator note
```

```typescript
// app/validators/note.ts
import vine from '@vinejs/vine'

export const createNoteValidator = vine.compile(
  vine.object({
    title: vine.string().trim().minLength(1).maxLength(255),
    content: vine.string().trim().minLength(1),
  })
)

export const updateNoteValidator = vine.compile(
  vine.object({
    title: vine.string().trim().minLength(1).maxLength(255).optional(),
    content: vine.string().trim().minLength(1).optional(),
    isArchived: vine.boolean().optional(),
  })
)
```

Using `.optional()` on update fields lets clients send partial updates — they only need to include the fields they want to change.

### Register Note Routes

Add the note routes to `start/routes.ts` inside the protected group:

```typescript
// start/routes.ts — add to the protected group
router.group(() => {
  router.post('/logout', [AuthController, 'logout'])
  router.get('/me', [AuthController, 'me'])

  // Notes CRUD
  router.get('/notes', [NotesController, 'index'])
  router.post('/notes', [NotesController, 'store'])
  router.get('/notes/:id', [NotesController, 'show'])
  router.put('/notes/:id', [NotesController, 'update'])
  router.delete('/notes/:id', [NotesController, 'destroy'])
  router.patch('/notes/:id/archive', [NotesController, 'toggleArchive'])
}).prefix('/api').use(middleware.auth())
```

## Step 5: Clean Architecture Patterns

The project already follows several clean architecture principles. Let us formalize a few more patterns that keep the codebase maintainable as it grows.

### Custom Exception Handling

AdonisJS lets you define custom exception handlers to return consistent error responses. Open `app/exceptions/handler.ts`:

```typescript
// app/exceptions/handler.ts
import app from '@adonisjs/core/services/app'
import { HttpContext, ExceptionHandler } from '@adonisjs/core/http'

export default class HttpExceptionHandler extends ExceptionHandler {
  protected debug = !app.inProduction

  async handle(error: unknown, ctx: HttpContext) {
    const { response } = ctx

    if (error instanceof Error && 'status' in error) {
      const httpError = error as Error & { status: number }

      if (httpError.status === 404) {
        return response.notFound({
          message: 'The requested resource was not found',
        })
      }

      if (httpError.status === 422) {
        return super.handle(error, ctx)
      }

      if (httpError.status === 401) {
        return response.unauthorized({
          message: 'You must be logged in to access this resource',
        })
      }
    }

    return super.handle(error, ctx)
  }

  async report(error: unknown, ctx: HttpContext) {
    return super.report(error, ctx)
  }
}
```

### Service Layer Pattern

For more complex business logic, introduce a service layer to keep controllers thin. Create a service for notes:

```typescript
// app/services/note_service.ts
import Note from '#models/note'

export default class NoteService {
  async getUserNotes(userId: number, page: number, limit: number, showArchived: boolean) {
    return Note.query()
      .where('userId', userId)
      .if(!showArchived, (query) => {
        query.where('isArchived', false)
      })
      .orderBy('createdAt', 'desc')
      .paginate(page, limit)
  }

  async findUserNote(noteId: number, userId: number) {
    return Note.query()
      .where('id', noteId)
      .where('userId', userId)
      .firstOrFail()
  }

  async createNote(userId: number, data: { title: string; content: string }) {
    return Note.create({ ...data, userId })
  }

  async updateNote(note: Note, data: Partial<{ title: string; content: string; isArchived: boolean }>) {
    note.merge(data)
    return note.save()
  }

  async deleteNote(note: Note) {
    return note.delete()
  }
}
```

This pattern separates data operations from HTTP handling. When your business logic grows more complex — for example, sending notifications when a note is shared — the service layer keeps that logic out of your controllers.

### Route Model Binding

AdonisJS v6 supports automatic route model binding. Instead of manually looking up models in your controller, you can type-hint them in your method signature and let AdonisJS resolve them from the route parameters. However, since we need to scope notes to the authenticated user, the manual approach we used above is the right call for this API.

## Step 6: Testing the API

Let us verify that everything works by testing each endpoint. Start the development server:

```bash
node ace serve --watch
```

The server starts on `http://localhost:3333` by default.

### Test User Registration

```bash
curl -X POST http://localhost:3333/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Jane Doe",
    "email": "jane@example.com",
    "password": "securepass123"
  }'
```

Expected response:

```json
{
  "message": "Account created successfully",
  "user": {
    "id": 1,
    "fullName": "Jane Doe",
    "email": "jane@example.com",
    "createdAt": "2026-03-14T10:00:00.000+00:00",
    "updatedAt": "2026-03-14T10:00:00.000+00:00"
  },
  "token": {
    "type": "bearer",
    "name": null,
    "token": "oat_MjQ.eTVQbDl...",
    "abilities": ["*"],
    "lastUsedAt": null,
    "expiresAt": null
  }
}
```

Notice the password is not included in the response, thanks to `serializeAs: null` in the model.

### Test Login

```bash
curl -X POST http://localhost:3333/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "jane@example.com",
    "password": "securepass123"
  }'
```

Copy the `token.token` value from the response. You will use it for all authenticated requests.

### Test Creating a Note

```bash
curl -X POST http://localhost:3333/api/notes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer oat_MjQ.eTVQbDl..." \
  -d '{
    "title": "My First Note",
    "content": "This is a note created through the AdonisJS API."
  }'
```

### Test Listing Notes

```bash
curl http://localhost:3333/api/notes \
  -H "Authorization: Bearer oat_MjQ.eTVQbDl..."
```

The response includes pagination metadata:

```json
{
  "meta": {
    "total": 1,
    "perPage": 20,
    "currentPage": 1,
    "lastPage": 1
  },
  "data": [
    {
      "id": 1,
      "userId": 1,
      "title": "My First Note",
      "content": "This is a note created through the AdonisJS API.",
      "isArchived": false,
      "createdAt": "2026-03-14T10:05:00.000+00:00",
      "updatedAt": "2026-03-14T10:05:00.000+00:00"
    }
  ]
}
```

### Test Updating a Note

```bash
curl -X PUT http://localhost:3333/api/notes/1 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer oat_MjQ.eTVQbDl..." \
  -d '{
    "title": "Updated Title"
  }'
```

### Test Archiving a Note

```bash
curl -X PATCH http://localhost:3333/api/notes/1/archive \
  -H "Authorization: Bearer oat_MjQ.eTVQbDl..."
```

### Test Deleting a Note

```bash
curl -X DELETE http://localhost:3333/api/notes/1 \
  -H "Authorization: Bearer oat_MjQ.eTVQbDl..."
```

### Writing Automated Tests

AdonisJS comes with Japa, a test runner built specifically for Node.js. Create a functional test for the notes endpoints:

```bash
node ace make:test functional notes
```

```typescript
// tests/functional/notes.spec.ts
import { test } from '@japa/runner'
import User from '#models/user'
import Note from '#models/note'

test.group('Notes API', (group) => {
  group.each.setup(async () => {
    // Clean up before each test
    await Note.query().delete()
    await User.query().delete()
  })

  test('authenticated user can create a note', async ({ client }) => {
    const user = await User.create({
      fullName: 'Test User',
      email: 'test@example.com',
      password: 'password123',
    })

    const response = await client
      .post('/api/notes')
      .json({
        title: 'Test Note',
        content: 'This is a test note',
      })
      .loginAs(user)

    response.assertStatus(201)
    response.assertBodyContains({
      message: 'Note created successfully',
      note: {
        title: 'Test Note',
        content: 'This is a test note',
      },
    })
  })

  test('unauthenticated user cannot access notes', async ({ client }) => {
    const response = await client.get('/api/notes')
    response.assertStatus(401)
  })

  test('user cannot access another user notes', async ({ client }) => {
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

    const note = await Note.create({
      userId: user1.id,
      title: 'Private Note',
      content: 'This belongs to user1',
    })

    const response = await client
      .get(`/api/notes/${note.id}`)
      .loginAs(user2)

    response.assertStatus(404)
  })

  test('user can update their own note', async ({ client }) => {
    const user = await User.create({
      fullName: 'Test User',
      email: 'test@example.com',
      password: 'password123',
    })

    const note = await Note.create({
      userId: user.id,
      title: 'Original Title',
      content: 'Original content',
    })

    const response = await client
      .put(`/api/notes/${note.id}`)
      .json({ title: 'Updated Title' })
      .loginAs(user)

    response.assertStatus(200)
    response.assertBodyContains({
      note: { title: 'Updated Title' },
    })
  })

  test('user can delete their own note', async ({ client }) => {
    const user = await User.create({
      fullName: 'Test User',
      email: 'test@example.com',
      password: 'password123',
    })

    const note = await Note.create({
      userId: user.id,
      title: 'To Delete',
      content: 'Will be deleted',
    })

    const response = await client
      .delete(`/api/notes/${note.id}`)
      .loginAs(user)

    response.assertStatus(200)
  })
})
```

Run the tests with:

```bash
node ace test --force-exit
```

The `loginAs` helper is built into the AdonisJS test client and automatically generates an access token for the given user, making authenticated test requests straightforward.

## API Endpoints Summary

Here is a complete reference for all the endpoints you built:

| Method   | Endpoint                   | Auth     | Description              |
| -------- | -------------------------- | -------- | ------------------------ |
| `POST`   | `/api/auth/register`       | Public   | Register a new user      |
| `POST`   | `/api/auth/login`          | Public   | Login and get token      |
| `POST`   | `/api/auth/logout`         | Required | Revoke access token      |
| `GET`    | `/api/auth/me`             | Required | Get current user profile |
| `GET`    | `/api/notes`               | Required | List user's notes        |
| `POST`   | `/api/notes`               | Required | Create a new note        |
| `GET`    | `/api/notes/:id`           | Required | Get a specific note      |
| `PUT`    | `/api/notes/:id`           | Required | Update a note            |
| `DELETE` | `/api/notes/:id`           | Required | Delete a note            |
| `PATCH`  | `/api/notes/:id/archive`   | Required | Toggle archive status    |

## Deployment Considerations

When you are ready to deploy your Notes API to production, platforms like [Galaxy](https://www.galaxycloud.app/) make it straightforward to host Node.js applications. Galaxy provides built-in support for environment variable management, which is essential for keeping your database credentials and application secrets secure. You can configure your production `.env` variables directly in the Galaxy dashboard and deploy with confidence knowing your sensitive configuration stays out of your codebase.

For production readiness, make sure to:

1. Set `NODE_ENV=production` in your environment variables
2. Use a managed PostgreSQL instance with SSL enabled
3. Set `APP_KEY` to a strong, unique value (generate one with `node ace generate:key`)
4. Configure CORS in `config/cors.ts` to restrict origins to your frontend domain
5. Set token expiration on access tokens for improved security

## Conclusion

You have built a complete Notes API with authentication using AdonisJS v6. The application demonstrates several important patterns: access token authentication for stateless API security, Lucid ORM relationships for clean data modeling, VineJS validation for type-safe input handling, scoped queries to prevent unauthorized data access, and a service layer pattern for separating business logic from HTTP concerns.

AdonisJS gives you a structured, opinionated framework that eliminates the decision fatigue of choosing and configuring individual packages. The conventions it enforces — from directory structure to naming patterns — make codebases predictable and easy to navigate, especially as teams grow.

From here, you could extend this API by adding note sharing between users, full-text search with PostgreSQL's `tsvector`, rate limiting on authentication endpoints, or WebSocket support for real-time note collaboration. Each of these features can be layered on top of the clean foundation you have built without restructuring the existing code.
