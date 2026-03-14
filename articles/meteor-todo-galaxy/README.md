# Your First Meteor.js App: Build and Deploy a Real-time Todo List to Galaxy

- **Author:** Isijola Jeremiah ([@userjeremiah](https://github.com/userjeremiah))
- **Theme:** Meteor.js Development
- **Target Audience:** Beginner / Intermediate
- **Word Count:** 4,000+

---

## Introduction

Real-time functionality has become a baseline expectation in modern web applications. Users expect to see changes reflected instantly, whether they are collaborating on a document, tracking a delivery, or managing tasks on a shared board. Building these features from scratch typically involves stitching together WebSockets, event emitters, state synchronization logic, and a handful of third-party libraries. Meteor.js eliminates that complexity entirely.

Meteor is a full-stack JavaScript platform that treats reactivity as a first-class citizen. When data changes in the database, every connected client updates automatically, with no additional plumbing required. It ships with its own build tool, a tightly integrated MongoDB layer, and a publish/subscribe system that handles data synchronization between server and client out of the box.

In this tutorial, you will build a real-time todo list application from scratch using Meteor.js. The app will support adding tasks, marking them as complete, deleting them, and filtering between all, active, and completed items. Multiple users opening the app will see changes reflected in real time without refreshing the page. Once the app is working locally, you will deploy it to Galaxy, the hosting platform purpose-built for Meteor applications, where a single command gets your app running in production with monitoring and scaling capabilities included.

By the end of this article, you will understand how Meteor's reactivity system works, how its publish/subscribe mechanism synchronizes data between server and client, how MongoDB integrates seamlessly with Meteor's data layer, and how Galaxy makes deployment straightforward.

## Prerequisites

Before starting, make sure you have the following:

- **Node.js 14 or later** installed on your machine (Meteor 2.x bundles its own Node.js, but having it installed helps with tooling)
- A basic understanding of **JavaScript**, **HTML**, and **CSS**
- Familiarity with the **command line** (navigating directories, running commands)
- A code editor such as **VS Code**
- A **Galaxy account** for deployment (you can sign up at [galaxy.meteor.com](https://galaxy.meteor.com))
- A **MongoDB Atlas** account for the production database (free tier works fine)

No prior experience with Meteor is required. This tutorial starts from zero and builds up incrementally.

## Why Meteor.js in 2025?

Before we start building, it is worth understanding why Meteor remains a compelling choice for new projects, especially when the JavaScript ecosystem offers dozens of alternatives.

Most modern frameworks require you to assemble a stack from individual pieces: a frontend framework, a backend framework, an ORM, a bundler, a WebSocket library, a state management solution, and deployment tooling. Meteor provides all of these as a cohesive, integrated platform. The build tool understands your entire application. The data layer spans client and server. The reactivity system connects the database to the DOM without middleware.

This integration has practical consequences. A feature that requires coordinating four or five libraries in a Next.js or Nuxt.js application often requires zero additional dependencies in Meteor. Real-time updates, optimistic UI rendering, server-side method calls with automatic client-side simulation, and hot code push are built into the framework. You do not install them, configure them, or maintain them. They work out of the box.

Meteor also has one of the most streamlined deployment stories in web development. While other frameworks require you to configure Docker containers, set up reverse proxies, manage SSL certificates, and provision infrastructure, Meteor applications deploy to Galaxy with a single command. Galaxy is purpose-built for Meteor, which means it understands the application's runtime requirements, provides Meteor-specific monitoring and APM, and handles scaling without any DevOps expertise.

The framework has evolved significantly in recent years. Meteor 2.x introduced native support for `async/await` throughout the server, improved tree-shaking for smaller client bundles, and better compatibility with the broader npm ecosystem. Meteor 3.x continues this modernization with a complete migration away from Fibers to native async, full ESM support, and tighter integration with modern frontend frameworks like React, Vue, and Svelte. Whether you are building a prototype or a production application, Meteor offers a development velocity that is difficult to match.

## Step 1: Installing Meteor

Meteor has its own installer that sets up the framework, its build tool, and a local MongoDB instance for development. Open your terminal and run the following command.

On Linux and macOS:

```bash
curl https://install.meteor.com/ | sh
```

On Windows, use the official installer from the [Meteor website](https://www.meteor.com/developers/install), or if you have Chocolatey:

```bash
choco install meteor
```

After installation completes, verify it worked:

```bash
meteor --version
```

You should see output like `Meteor 3.1` or similar. The exact version number may differ, but any recent Meteor 2.x or 3.x release will work for this tutorial.

## Step 2: Creating a New Meteor Project

Meteor ships with a project scaffolding tool. Run the following command to create a new project called `todo-app`:

```bash
meteor create todo-app
```

This generates a project with a default file structure. Navigate into the project directory:

```bash
cd todo-app
```

Here is what the scaffolded project looks like:

```
todo-app/
├── client/
│   ├── main.css
│   ├── main.html
│   └── main.js
├── server/
│   └── main.js
├── imports/
│   ├── api/
│   └── ui/
├── package.json
├── .meteor/
│   ├── packages
│   ├── platforms
│   └── release
└── node_modules/
```

The key directories serve specific purposes:

- **`client/`** contains code that runs only in the browser. This is your entry point for the frontend.
- **`server/`** contains code that runs only on the server. This is where you define publications and server-side logic.
- **`imports/`** is where you organize your application modules. Meteor does not auto-load files in this directory, which gives you explicit control over what gets included.
- **`.meteor/`** contains Meteor-specific configuration, including which packages are installed and which platform release you are targeting.

Start the development server to confirm everything works:

```bash
meteor run
```

Open your browser to `http://localhost:3000`. You should see the default Meteor welcome page. The development server watches your files for changes and rebuilds automatically whenever you save.

## Step 3: Defining the Data Layer with MongoDB Collections

Meteor uses MongoDB as its database, and it provides a seamless integration through its `Mongo.Collection` API. Collections in Meteor work on both the client and the server. On the server, they talk directly to MongoDB. On the client, they interact with Minimongo, an in-memory MongoDB implementation that acts as a local cache and enables reactive queries.

Create the file for your tasks collection:

```bash
mkdir -p imports/api
```

Create `imports/api/tasks.js`:

```javascript
import { Mongo } from 'meteor/mongo';

export const TasksCollection = new Mongo.Collection('tasks');
```

That single line creates a MongoDB collection called `tasks` and makes it available on both the client and the server. When you insert a document on the server, Meteor's reactivity system pushes that change to every connected client subscribed to the relevant publication. When you query the collection on the client, Minimongo returns results reactively, meaning any UI that depends on the query re-renders automatically when the data changes.

## Step 4: Building the User Interface

Now let us build the HTML structure for the todo list. Replace the contents of `client/main.html` with the following:

```html
<head>
  <title>Meteor Todo App</title>
</head>

<body>
  <div class="container">
    <header>
      <h1>Todo List</h1>
      <form class="task-form">
        <input
          type="text"
          name="text"
          placeholder="Type to add new tasks"
          autocomplete="off"
        />
        <button type="submit">Add Task</button>
      </form>

      <div class="filter-buttons">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="active">Active</button>
        <button class="filter-btn" data-filter="completed">Completed</button>
      </div>
    </header>

    <ul class="task-list">
      {{#each tasks}}
        {{> task}}
      {{/each}}
    </ul>

    <footer class="task-footer">
      <span class="task-count">{{incompleteCount}} tasks remaining</span>
    </footer>
  </div>
</body>

<template name="task">
  <li class="task {{#if checked}}checked{{/if}}">
    <button class="toggle-checked">
      {{#if checked}}
        &#9745;
      {{else}}
        &#9744;
      {{/if}}
    </button>
    <span class="task-text">{{text}}</span>
    <button class="delete">&times;</button>
  </li>
</template>
```

This template uses Meteor's Blaze templating engine. The `{{#each tasks}}` block iterates over the tasks returned by a helper function (which we will define next). The `{{> task}}` syntax includes the `task` sub-template for each item. The `{{#if checked}}` conditional applies a CSS class to visually distinguish completed tasks.

## Step 5: Wiring Up the Client Logic

Replace the contents of `client/main.js` with the following code. This file connects the HTML templates to the data layer and handles user interactions:

```javascript
import { Template } from 'meteor/templating';
import { ReactiveVar } from 'meteor/reactive-var';
import { TasksCollection } from '/imports/api/tasks';

import './main.html';

const currentFilter = new ReactiveVar('all');

Template.body.helpers({
  tasks() {
    const filter = currentFilter.get();

    let query = {};
    if (filter === 'active') {
      query = { checked: { $ne: true } };
    } else if (filter === 'completed') {
      query = { checked: true };
    }

    return TasksCollection.find(query, { sort: { createdAt: -1 } });
  },

  incompleteCount() {
    return TasksCollection.find({ checked: { $ne: true } }).count();
  },
});

Template.body.events({
  'submit .task-form'(event) {
    event.preventDefault();

    const target = event.target;
    const text = target.text.value.trim();

    if (!text) return;

    Meteor.call('tasks.insert', text);

    target.text.value = '';
  },

  'click .filter-btn'(event) {
    const filter = event.currentTarget.getAttribute('data-filter');
    currentFilter.set(filter);

    document.querySelectorAll('.filter-btn').forEach((btn) => {
      btn.classList.remove('active');
    });
    event.currentTarget.classList.add('active');
  },
});

Template.task.events({
  'click .toggle-checked'() {
    Meteor.call('tasks.setChecked', this._id, !this.checked);
  },

  'click .delete'() {
    Meteor.call('tasks.remove', this._id);
  },
});
```

Let us break down the key parts of this code.

### ReactiveVar for Filtering

`ReactiveVar` is a reactive data source provided by Meteor. When `currentFilter` changes, any helper function that reads it re-runs automatically. This is how the filter buttons work: clicking "Active" sets the reactive variable to `'active'`, which causes the `tasks` helper to re-run with a new MongoDB query, and the UI updates instantly.

### Template Helpers

The `tasks` helper queries the `TasksCollection` with a filter determined by the current state of `currentFilter`. The `incompleteCount` helper counts documents where `checked` is not `true`. Both helpers are reactive: if the underlying data changes (because another user added a task, for example), the helpers re-run and the DOM updates.

### Template Events

Events are declared using a CSS-selector-based syntax. The `submit .task-form` event fires when the form is submitted. Instead of inserting directly into the collection from the client, it calls a Meteor Method (`tasks.insert`), which runs on the server. This is a critical security pattern that we will explore in the next step.

## Step 6: Securing Data with Meteor Methods

In the early days of Meteor, applications could insert, update, and remove documents directly from the client. This was convenient for prototyping but insecure for production. Modern Meteor applications use Methods, which are remote procedure calls that run on the server with full validation and authorization.

First, remove the `insecure` package that allows direct client-side database writes:

```bash
meteor remove insecure
```

Now create `imports/api/tasksMethods.js`:

```javascript
import { Meteor } from 'meteor/meteor';
import { check } from 'meteor/check';
import { TasksCollection } from './tasks';

Meteor.methods({
  'tasks.insert'(text) {
    check(text, String);

    if (!text.trim()) {
      throw new Meteor.Error('invalid-input', 'Task text cannot be empty.');
    }

    if (text.length > 280) {
      throw new Meteor.Error(
        'invalid-input',
        'Task text cannot exceed 280 characters.'
      );
    }

    return TasksCollection.insertAsync({
      text: text.trim(),
      checked: false,
      createdAt: new Date(),
    });
  },

  'tasks.remove'(taskId) {
    check(taskId, String);

    const task = TasksCollection.findOneAsync(taskId);
    if (!task) {
      throw new Meteor.Error('not-found', 'Task not found.');
    }

    return TasksCollection.removeAsync(taskId);
  },

  'tasks.setChecked'(taskId, isChecked) {
    check(taskId, String);
    check(isChecked, Boolean);

    const task = TasksCollection.findOneAsync(taskId);
    if (!task) {
      throw new Meteor.Error('not-found', 'Task not found.');
    }

    return TasksCollection.updateAsync(taskId, {
      $set: { checked: isChecked },
    });
  },
});
```

Each method validates its input using Meteor's `check` function, which throws a `Match.Error` if the argument does not match the expected type. The `tasks.insert` method also enforces business rules: empty strings and strings longer than 280 characters are rejected with descriptive error messages.

The `Async` variants of collection operations (`insertAsync`, `updateAsync`, `removeAsync`, `findOneAsync`) return promises and are the recommended approach in modern Meteor. They work cleanly with Meteor's Fibers-based server environment and are forward-compatible with Meteor 3.x.

Import the methods file in your server entry point. Update `server/main.js`:

```javascript
import '/imports/api/tasksMethods';
import '/imports/api/tasksPublications';
```

We will create the publications file in the next step.

## Step 7: Controlling Data Flow with Publications and Subscriptions

Meteor's publish/subscribe system controls which data the server sends to each client. Without it, the client would receive every document in every collection, which is neither efficient nor secure.

First, remove the `autopublish` package that sends all data to all clients:

```bash
meteor remove autopublish
```

Now create `imports/api/tasksPublications.js`:

```javascript
import { Meteor } from 'meteor/meteor';
import { TasksCollection } from './tasks';

Meteor.publish('tasks', function () {
  return TasksCollection.find(
    {},
    {
      sort: { createdAt: -1 },
      limit: 100,
    }
  );
});
```

This publication sends the 100 most recent tasks to any client that subscribes. The `limit` prevents unbounded data transfer as the collection grows. In a production application with user accounts, you would typically filter by `userId` so each user sees only their own tasks.

On the client side, you need to subscribe to this publication. Add the subscription to `client/main.js` by adding this line near the top of the file, after the imports:

```javascript
Meteor.subscribe('tasks');
```

Your updated import block in `client/main.js` should look like this:

```javascript
import { Meteor } from 'meteor/meteor';
import { Template } from 'meteor/templating';
import { ReactiveVar } from 'meteor/reactive-var';
import { TasksCollection } from '/imports/api/tasks';

import './main.html';

Meteor.subscribe('tasks');
```

Here is what happens when a client connects:

1. The client calls `Meteor.subscribe('tasks')`, sending a subscription request to the server.
2. The server runs the `tasks` publication function and starts sending matching documents to the client via a DDP (Distributed Data Protocol) WebSocket connection.
3. The client stores these documents in Minimongo, its in-memory cache.
4. Any reactive query on the client (like the `tasks` helper) automatically picks up the data and renders it.
5. When a document changes on the server (because any client called a Method), the server pushes the update through DDP to every subscribed client.
6. Each client's Minimongo updates, reactive queries re-run, and the DOM updates. No polling. No manual refresh.

This is Meteor's core value proposition: a data pipeline that keeps every connected client in sync with the server, automatically and in real time.

## Step 8: Styling the Application

Replace the contents of `client/main.css` with styles that give the todo list a clean, usable appearance:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
    Oxygen, Ubuntu, sans-serif;
  background-color: #f5f5f5;
  color: #333;
  line-height: 1.6;
}

.container {
  max-width: 560px;
  margin: 40px auto;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

header {
  background: #3f51b5;
  color: #fff;
  padding: 24px;
}

header h1 {
  font-size: 1.8rem;
  margin-bottom: 16px;
}

.task-form {
  display: flex;
  gap: 8px;
}

.task-form input {
  flex: 1;
  padding: 10px 14px;
  border: none;
  border-radius: 4px;
  font-size: 0.95rem;
}

.task-form button {
  padding: 10px 20px;
  background: #fff;
  color: #3f51b5;
  border: none;
  border-radius: 4px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.task-form button:hover {
  background: #e8eaf6;
}

.filter-buttons {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.filter-btn {
  padding: 6px 14px;
  background: transparent;
  color: rgba(255, 255, 255, 0.7);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85rem;
  transition: all 0.2s;
}

.filter-btn:hover {
  color: #fff;
  border-color: #fff;
}

.filter-btn.active {
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
  border-color: #fff;
}

.task-list {
  list-style: none;
  padding: 0;
}

.task {
  display: flex;
  align-items: center;
  padding: 14px 24px;
  border-bottom: 1px solid #eee;
  transition: background 0.15s;
}

.task:hover {
  background: #fafafa;
}

.task.checked .task-text {
  text-decoration: line-through;
  color: #999;
}

.toggle-checked {
  background: none;
  border: none;
  font-size: 1.3rem;
  cursor: pointer;
  margin-right: 12px;
  color: #3f51b5;
}

.task-text {
  flex: 1;
  font-size: 0.95rem;
}

.delete {
  background: none;
  border: none;
  color: #e53935;
  font-size: 1.4rem;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.2s;
  padding: 0 4px;
}

.task:hover .delete {
  opacity: 1;
}

.task-footer {
  padding: 14px 24px;
  background: #fafafa;
  border-top: 1px solid #eee;
  font-size: 0.85rem;
  color: #777;
}
```

Save all files and check your browser at `http://localhost:3000`. You should see a styled todo list with a form to add tasks, filter buttons, and an empty task list ready for data.

## Step 9: Testing the Real-time Behavior

With the application running locally, open two browser windows side by side, both pointed at `http://localhost:3000`. Add a task in one window. You should see it appear instantly in the other window without any page refresh.

Try these interactions:

1. **Add a task** in the first window. It appears in both windows immediately.
2. **Mark it as complete** in the second window. The checkbox and strikethrough style update in both windows.
3. **Filter to "Active"** in one window and **"Completed"** in the other. Each window shows the correct subset.
4. **Delete the task** from either window. It disappears from both.

This real-time synchronization is happening through Meteor's DDP protocol. The server is not polling the database. Instead, Meteor uses an oplog tailing mechanism (or poll-and-diff as a fallback) to detect MongoDB changes and push them to subscribed clients via WebSocket. The entire round trip, from one client's Method call to another client's DOM update, typically takes under 200 milliseconds on a local network.

### How Oplog Tailing Works

Meteor's real-time performance comes from its integration with MongoDB's oplog (operations log). The oplog is a capped collection in MongoDB that records every write operation. Meteor connects to the oplog as a tailing cursor, which means it receives a notification every time a document is inserted, updated, or removed anywhere in the database.

When Meteor detects an oplog entry that affects a published query, it calculates the minimal set of changes needed to update each subscribed client and sends only those changes over DDP. This is far more efficient than polling the database on a timer, which would waste resources querying for data that has not changed. Oplog tailing is what makes Meteor's real-time capabilities scale to thousands of concurrent connections without proportional increases in database load.

In development, Meteor uses poll-and-diff as a fallback when oplog tailing is not available (for example, when using queries with certain unsupported operators). Poll-and-diff works by re-running the publication query at intervals and comparing the results to detect changes. It is slower and more resource-intensive than oplog tailing, but it ensures that every query is reactive regardless of its complexity. In production on Galaxy with a properly configured MongoDB Atlas cluster, oplog tailing is always available and is the default behavior.

### Error Handling on the Client

When a Method call fails, Meteor passes the error to the client through a callback or promise rejection. You can handle errors gracefully by adding error handling to your Method calls. Update the form submission handler in `client/main.js` to display errors to the user:

```javascript
Meteor.call('tasks.insert', text, (error) => {
  if (error) {
    alert(`Failed to add task: ${error.reason}`);
  }
});
```

In a production application, you would replace the `alert` with a proper notification system or toast message. The key point is that Meteor Methods provide structured error objects with `error` (a machine-readable code) and `reason` (a human-readable message) fields, making it straightforward to communicate failures to the user.

## Step 10: Preparing for Production Deployment

Before deploying, there are a few things to address.

### Environment Configuration

Galaxy uses environment variables for configuration. The most critical one is `MONGO_URL`, which tells Meteor where to find its MongoDB database. In development, Meteor runs a local MongoDB instance automatically. In production, you need an external MongoDB service.

### Setting Up MongoDB Atlas

1. Go to [MongoDB Atlas](https://www.mongodb.com/atlas) and create a free cluster.
2. Create a database user with read/write permissions.
3. Add `0.0.0.0/0` to the IP access list (Galaxy's IPs are dynamic, so you need to allow all IPs; Atlas free tier supports this).
4. Click **Connect** and choose **Connect your application**. Copy the connection string. It looks like this:

```
mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/todo-app?retryWrites=true&w=majority
```

Replace `username`, `password`, and `todo-app` with your actual values.

### Configure Your App Settings

Create a `settings.json` file in the root of your project:

```json
{
  "galaxy.meteor.com": {
    "env": {
      "MONGO_URL": "mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/todo-app?retryWrites=true&w=majority",
      "ROOT_URL": "https://todo-app.meteorapp.com"
    }
  }
}
```

The `ROOT_URL` should match the subdomain you will use on Galaxy. Galaxy provides free `*.meteorapp.com` subdomains, or you can configure a custom domain.

**Important:** Never commit `settings.json` to version control if it contains credentials. Add it to your `.gitignore` file:

```bash
echo "settings.json" >> .gitignore
```

## Step 11: Deploying to Galaxy

Galaxy is a hosting platform designed specifically for Meteor applications. It handles containerization, load balancing, SSL certificates, and application monitoring. Deploying to Galaxy requires the Meteor CLI and a Galaxy account.

### Install the Galaxy Deploy Package

Make sure you are logged in to your Meteor account:

```bash
meteor login
```

### Deploy with a Single Command

From your project root, run:

```bash
DEPLOY_HOSTNAME=us-east-1.galaxy-deploy.meteor.com meteor deploy todo-app.meteorapp.com --settings settings.json
```

Replace `todo-app.meteorapp.com` with your desired subdomain. The `DEPLOY_HOSTNAME` variable tells Meteor which Galaxy region to target. Available regions include:

- `us-east-1.galaxy-deploy.meteor.com` (US East)
- `eu-west-1.galaxy-deploy.meteor.com` (Europe)
- `ap-southeast-2.galaxy-deploy.meteor.com` (Asia Pacific)

The deployment process works as follows:

1. Meteor builds your application into a production bundle (minified, tree-shaken, optimized).
2. The bundle is uploaded to Galaxy.
3. Galaxy creates a container, installs dependencies, and starts your application.
4. Galaxy provisions an SSL certificate for your subdomain automatically.
5. Your app is live.

The first deploy takes a few minutes. Subsequent deploys are faster because Galaxy caches layers that have not changed.

### Verify the Deployment

Once the deploy command finishes, open your browser to `https://todo-app.meteorapp.com` (using your actual subdomain). Your todo list should be live and functional. Open it in two different browsers or devices and confirm that real-time synchronization works across the internet, not just on localhost.

### Galaxy Dashboard

Log in to the [Galaxy dashboard](https://galaxy.meteor.com) to monitor your application. The dashboard provides:

- **Container status:** See if your containers are healthy and running.
- **CPU and memory graphs:** Monitor resource utilization over time.
- **Application logs:** Stream logs from your running containers in real time.
- **Connected clients:** See how many DDP connections are active.
- **Scaling controls:** Add or remove containers to handle traffic spikes.
- **APM (Application Performance Monitoring):** Identify slow Methods, slow publications, and database bottlenecks.

Galaxy's APM integration is particularly valuable for Meteor apps. It instruments your Methods and publications automatically, showing you exactly how long each one takes and where time is spent. If your `tasks.insert` Method starts taking 500ms instead of 20ms, you will see it in the dashboard before your users notice.

### Scaling on Galaxy

Galaxy makes horizontal scaling straightforward. From the dashboard, you can increase the number of containers running your application. Each container runs an independent instance of your Meteor app, and Galaxy's load balancer distributes incoming DDP connections across them.

For the todo app, a single container handles hundreds of concurrent users. If traffic grows, you add containers with a slider. Galaxy also supports auto-scaling triggers based on CPU and memory thresholds, so your app can scale up during peak hours and scale down during quiet periods without manual intervention.

There are a few considerations when scaling Meteor apps horizontally:

- **Sticky sessions:** Galaxy uses sticky sessions by default, which ensures that a client's DDP WebSocket connection stays routed to the same container. This is important because each container maintains its own set of subscriptions and Minimongo caches.
- **MongoDB oplog:** When running multiple containers, all of them tail the same MongoDB oplog. This means a write from one container triggers reactive updates on all containers, keeping every connected client in sync regardless of which container they are connected to.
- **Session affinity and reconnection:** If a container restarts or is replaced during a scaling event, DDP handles reconnection automatically. The client re-establishes its WebSocket connection, re-subscribes to its publications, and resumes receiving updates without any user-visible interruption.

### Troubleshooting Common Deployment Issues

Deploying for the first time can surface a few common issues. Here is how to address them:

**"MongoNetworkError: failed to connect to server"**: This usually means your MongoDB Atlas cluster is not accepting connections from Galaxy's IP addresses. Double-check that you added `0.0.0.0/0` to the Atlas IP access list, or use Atlas's VPC peering for tighter security in production environments.

**"ROOT_URL mismatch" warnings**: If your application behaves unexpectedly after deployment (for example, OAuth redirects going to the wrong URL), verify that the `ROOT_URL` in your `settings.json` matches the exact URL where your app is hosted, including the `https://` prefix.

**Application crashes on startup**: Check the Galaxy dashboard logs for the specific error. Common causes include missing environment variables, incompatible npm packages that require native compilation, or running out of memory on a small container. Galaxy logs stream in real time, so you can watch the startup sequence and identify the exact point of failure.

**Slow initial load**: The first time a user visits your deployed app, the browser must download the client bundle. Meteor minifies and compresses this bundle in production, but large applications can still have bundles over 1MB. Galaxy serves assets with gzip compression and appropriate cache headers. For further optimization, consider using dynamic imports to split your bundle into smaller chunks that load on demand.

## Understanding the Architecture

Now that the app is built and deployed, let us review how the pieces fit together.

### The Data Flow

```
Client A                    Server                    Client B
   |                          |                          |
   |-- Method call ---------->|                          |
   |   (tasks.insert)         |                          |
   |                          |-- MongoDB write -------->|
   |                          |                          |
   |                          |<- Oplog change detected  |
   |                          |                          |
   |<- DDP update ------------|-- DDP update ----------->|
   |                          |                          |
   |   Minimongo updates      |     Minimongo updates    |
   |   Reactive query re-runs |     Reactive query re-runs
   |   DOM updates            |     DOM updates          |
```

### Optimistic UI

When Client A calls `tasks.insert`, Meteor does something clever: it runs the Method on the client first (using Minimongo) and on the server simultaneously. The client sees the result instantly, before the server has even processed the request. If the server result matches the client's prediction, nothing changes. If the server rejects the call (validation failure, for example), Meteor rolls back the optimistic update on the client. This pattern is called **Optimistic UI**, and it makes Meteor apps feel instantaneous even over slow connections.

### Minimongo

Minimongo is not just a cache. It is a fully functional MongoDB query engine running in the browser. It supports `find`, `findOne`, `insert`, `update`, `remove`, and most MongoDB query operators (`$gt`, `$in`, `$regex`, `$elemMatch`, and more). Reactive queries on Minimongo re-run whenever the underlying data changes, which is what drives automatic UI updates.

### DDP (Distributed Data Protocol)

DDP is Meteor's WebSocket-based protocol for client-server communication. It handles three things:

1. **Remote Procedure Calls (Methods):** The client invokes a function on the server and receives the result.
2. **Subscriptions:** The server pushes a set of documents to the client and keeps them in sync.
3. **Connection management:** DDP handles reconnection, session resumption, and heartbeats automatically.

Because DDP uses WebSockets, there is no HTTP request overhead for real-time updates. The persistent connection means updates arrive within milliseconds of the database change.

### The Reactive Computation Model

Meteor's reactivity is not limited to database queries. It is built on a general-purpose reactivity system called Tracker (formerly Deps). Tracker manages reactive computations: functions that automatically re-run when their reactive dependencies change.

When you write a template helper like `tasks()`, Meteor wraps it in a Tracker computation. Inside that computation, every reactive data source that is accessed (a `ReactiveVar`, a Minimongo cursor, a `Session` variable) registers itself as a dependency. When any of those dependencies change, Tracker invalidates the computation and schedules it to re-run. The re-run produces new results, and Blaze updates only the parts of the DOM that changed.

This model is similar in concept to the reactivity systems in Vue.js and Solid.js, but it predates both of them. Meteor's Tracker was one of the first implementations of fine-grained reactivity in JavaScript, and it remains one of the most transparent. You do not need to wrap values in `ref()` or call `createSignal()`. Any reactive data source accessed inside a reactive computation is tracked automatically.

Understanding Tracker helps you build more sophisticated features. For example, you could create a `ReactiveVar` that stores a search query and use it inside a publication's subscription parameters:

```javascript
const searchQuery = new ReactiveVar('');

Tracker.autorun(() => {
  Meteor.subscribe('tasks', searchQuery.get());
});
```

Every time `searchQuery` changes, the `autorun` re-runs, which calls `Meteor.subscribe` with the new query. Meteor is smart enough to stop the old subscription and start a new one, sending only the documents that match the updated query. The UI updates reactively with the new results. No debouncing, no manual state management, no lifecycle method juggling.

## Next Steps

This tutorial covered the fundamentals, but a production todo application would benefit from several additional features:

- **User accounts:** Meteor's `accounts-password` and `accounts-ui` packages add authentication with just two lines of code. Each user would then see only their own tasks.
- **User authorization:** Modify Methods and publications to filter by `this.userId`, ensuring users cannot access or modify other users' data.
- **Input sanitization:** While `check` validates types, consider adding a package like `xss` to sanitize HTML in user-provided strings.
- **Pagination:** For applications with many tasks, implement pagination in your publication using `skip` and `limit`, or use a package like `tmeasday:publish-counts` for efficient counting.
- **Testing:** Meteor supports unit and integration testing through the `meteortesting:mocha` package. Write tests for your Methods to ensure validation logic works correctly.
- **Custom domains on Galaxy:** Configure a custom domain in the Galaxy dashboard and point your DNS CNAME record to Galaxy's load balancer.

## Conclusion

Meteor.js takes a fundamentally different approach to building web applications. Instead of treating the server and client as separate systems that communicate through REST endpoints or GraphQL resolvers, Meteor treats them as a unified platform where data flows reactively from database to browser. The publish/subscribe system, combined with Minimongo and DDP, creates a development experience where real-time features are not features you build; they are features you get for free.

In this tutorial, you built a todo list that synchronizes across multiple clients in real time, secured the data layer with validated Methods, controlled data flow with publications and subscriptions, and deployed the finished application to Galaxy with a single command. Galaxy's purpose-built infrastructure for Meteor means your app gets automatic SSL, container monitoring, APM, and scaling capabilities without any DevOps configuration.

The todo list is a starting point. The same patterns, reactive collections, Methods for data mutation, publications for data distribution, scale to applications of any complexity. Whether you are building a project management tool, a chat application, or a real-time dashboard, Meteor and Galaxy provide the foundation to build and ship it with confidence.
