# 5 Essential Galaxy Settings Every Meteor App Needs

Deploying a Meteor application to Galaxy is straightforward, but getting the most out of the platform requires more than just running `meteor deploy`. Galaxy offers a rich set of configuration options that can dramatically improve your app's reliability, security, and performance. Many developers deploy their apps with default settings and never revisit them, leaving significant value on the table.

In this article, we'll walk through five essential Galaxy settings that every Meteor application should have configured properly. Whether you're running a side project or a production application serving thousands of users, these settings will help you build a more resilient and efficient deployment pipeline.

## 1. Auto-Scaling Configuration

One of Galaxy's most powerful features is its ability to automatically scale your application based on real-time demand. Without auto-scaling, you're either over-provisioning (wasting money on idle containers) or under-provisioning (risking downtime during traffic spikes). Neither scenario is acceptable for a production application.

### Why Auto-Scaling Matters

Meteor applications maintain persistent DDP (Distributed Data Protocol) connections with every connected client. Each connection consumes server memory and CPU, which means traffic patterns directly translate into resource consumption. A marketing campaign, a product launch, or even a mention on social media can send your connection count through the roof within minutes.

Galaxy's auto-scaling monitors your container metrics and adds or removes containers based on the rules you define. This ensures your app always has the resources it needs without manual intervention.

### How to Configure It

In your Galaxy dashboard, navigate to your app and open the **Settings** tab. Under the **Scaling** section, you'll find the auto-scaling controls.

Here are the key parameters to configure:

- **Minimum containers**: Set this to at least 2 for production apps. Running a single container means any restart or deployment causes downtime. Two containers give you zero-downtime deployments and basic fault tolerance.
- **Maximum containers**: Set this based on your budget ceiling. A reasonable starting point is 4x your minimum. So if your minimum is 2, set your maximum to 8.
- **CPU threshold**: Galaxy can scale based on CPU utilization. A good starting point is 70%. When average CPU across your containers exceeds 70% for a sustained period, Galaxy will spin up additional containers.
- **Connection-based scaling**: For Meteor apps specifically, connection count is often a better scaling trigger than CPU. If you know each container comfortably handles around 200 concurrent DDP connections, set your threshold accordingly.

### A Practical Example

Consider an e-commerce application built with Meteor. During normal hours, the app serves around 300 concurrent users. During a flash sale, that number could jump to 2,000. Here's a sensible auto-scaling configuration:

```json
{
  "galaxy.meteor.com": {
    "env": {
      "ROOT_URL": "https://mystore.example.com"
    },
    "min": 2,
    "max": 10,
    "autoscale": true
  }
}
```

In the Galaxy dashboard, you would set:

- Minimum containers: 2
- Maximum containers: 10
- Scale-up CPU threshold: 70%
- Scale-down CPU threshold: 30%
- Cooldown period: 300 seconds

The cooldown period is important. Without it, Galaxy might rapidly scale up and down as metrics fluctuate around the threshold, a phenomenon known as "flapping." A 5-minute cooldown ensures scaling decisions are based on sustained trends rather than momentary spikes.

### Best Practices

- Always test your auto-scaling configuration before a high-traffic event. You can use load testing tools like Artillery or k6 to simulate traffic and verify that scaling behaves as expected.
- Set up billing alerts alongside auto-scaling limits. Auto-scaling protects your app's availability, but without a maximum container cap, a traffic anomaly (or a DDoS attack) could generate unexpected costs.
- Monitor your scaling events in Galaxy's activity log. If you see frequent scale-up and scale-down cycles, adjust your thresholds or cooldown period.

## 2. Environment Variables Management

Environment variables are the standard way to inject configuration into your Meteor application without hardcoding values. Galaxy provides a dedicated interface for managing them, and using it correctly is critical for both security and operational flexibility.

### Why Proper Environment Variable Management Matters

Hardcoding API keys, database credentials, or service URLs in your source code is a well-known anti-pattern. Beyond the obvious security risks, it also makes it impossible to use the same codebase across different environments (development, staging, production) without code changes.

Galaxy's environment variable system lets you define these values per-deployment, keeping sensitive data out of your repository and giving you the flexibility to change configuration without redeploying your code.

### Essential Variables Every Meteor App Needs

At a minimum, every Meteor app on Galaxy should have these environment variables configured:

**ROOT_URL**: This tells Meteor the canonical URL of your application. It's used for generating absolute URLs in emails, OAuth redirects, and other contexts. If this is wrong, things break in subtle and frustrating ways.

```
ROOT_URL=https://myapp.example.com
```

**MONGO_URL**: The connection string for your primary MongoDB database. This should point to your production database cluster, typically on MongoDB Atlas or a similar managed service.

```
MONGO_URL=mongodb+srv://user:password@cluster.mongodb.net/myapp?retryWrites=true&w=majority
```

**MONGO_OPLOG_URL**: For Meteor's reactive data system to work efficiently at scale, it needs access to MongoDB's oplog (operations log). This enables real-time updates without polling.

```
MONGO_OPLOG_URL=mongodb+srv://oploguser:password@cluster.mongodb.net/local?authSource=admin
```

**MAIL_URL**: If your app sends emails, configure the SMTP connection string.

```
MAIL_URL=smtps://apikey:your-sendgrid-key@smtp.sendgrid.net:465
```

### Managing Variables in Galaxy

You can set environment variables through the Galaxy dashboard or through your `settings.json` file. The dashboard approach is generally preferred for sensitive values because it keeps them out of your deployment artifacts entirely.

In the Galaxy dashboard:

1. Navigate to your app
2. Click the **Settings** tab
3. Scroll to the **Environment Variables** section
4. Add or edit variables as key-value pairs
5. Click **Save** — your containers will restart to pick up the changes

For non-sensitive configuration, you can use Meteor's `settings.json` file:

```json
{
  "public": {
    "appName": "My Meteor App",
    "analyticsId": "UA-XXXXXXXX-1"
  },
  "private": {
    "stripeSecretKey": "sk_live_...",
    "awsAccessKeyId": "AKIA..."
  }
}
```

Deploy with settings using:

```bash
METEOR_SETTINGS=$(cat settings.json) meteor deploy myapp.meteorapp.com --owner myorg
```

### Best Practices

- Never commit `settings.json` files containing production secrets to version control. Add `settings.json` to your `.gitignore` and use a `settings-example.json` template instead.
- Use different environment variable values for staging and production environments. Galaxy makes this easy since each deployment has its own independent configuration.
- Rotate credentials regularly. When you update a database password or API key, you only need to change the environment variable in Galaxy — no code deployment required.
- Document every environment variable your app requires. New team members should be able to look at a list and understand what each variable controls.

## 3. SSL/TLS and Custom Domains

Serving your Meteor application over HTTPS isn't optional anymore. Browsers flag HTTP sites as insecure, search engines penalize them, and many web APIs (like geolocation and service workers) simply don't work without a secure context. Galaxy makes SSL configuration straightforward, but there are important details to get right.

### Galaxy's Built-In SSL

Every app deployed to Galaxy gets a free SSL certificate on its `.meteorapp.com` subdomain automatically. This is perfect for development and staging environments. For production, you'll almost certainly want a custom domain.

### Setting Up a Custom Domain with SSL

Galaxy supports custom domains with automatic SSL certificate provisioning through Let's Encrypt. Here's how to set it up:

**Step 1: Add your domain in Galaxy**

In the Galaxy dashboard, navigate to your app's **Settings** tab and find the **Domains** section. Add your custom domain (e.g., `myapp.example.com`).

**Step 2: Configure DNS**

Point your domain to Galaxy by creating a CNAME record with your DNS provider:

```
myapp.example.com.  CNAME  us-east-1.galaxy-ingress.meteor.com.
```

If you're using a root domain (e.g., `example.com` without a subdomain), you'll need a DNS provider that supports CNAME flattening or ALIAS records, such as Cloudflare, Route 53, or DNSimple.

**Step 3: Verify and provision the certificate**

Once DNS propagation is complete (usually within minutes, but can take up to 48 hours), Galaxy will automatically verify your domain ownership and provision a Let's Encrypt SSL certificate. You can monitor the status in the dashboard.

**Step 4: Force HTTPS**

Ensure all HTTP traffic is redirected to HTTPS. Galaxy handles this at the load balancer level, but you should also set the `force-ssl` package in your Meteor app as a safety net:

```bash
meteor add force-ssl
```

And make sure your `ROOT_URL` environment variable uses the `https://` scheme.

### Handling Multiple Domains

Some applications need to respond on multiple domains — for example, a primary domain and a `www` subdomain, or regional domains. Galaxy supports multiple domains per application. Add each domain in the settings panel and configure DNS for each one.

A common pattern is to have `www.example.com` as your primary domain and redirect `example.com` to it (or vice versa). You can handle this at the DNS level with your provider, or within your Meteor app using a simple server-side redirect.

### Best Practices

- Always verify that your SSL certificate has been provisioned correctly. Use tools like SSL Labs (ssllabs.com) to check your configuration and identify any issues.
- Set up certificate expiration monitoring. While Galaxy auto-renews Let's Encrypt certificates, DNS misconfigurations can prevent renewal. A monitoring service like UptimeRobot can alert you if your certificate is about to expire.
- If you're using a CDN like Cloudflare in front of Galaxy, make sure the SSL mode is set to "Full (Strict)" to ensure end-to-end encryption. Using "Flexible" mode means traffic between Cloudflare and Galaxy would be unencrypted.
- Keep your `ROOT_URL` in sync with your primary domain. Mismatches cause issues with OAuth callbacks, WebSocket connections, and email links.

## 4. Monitoring and Alerts Setup

Deploying your app is only half the battle. You need visibility into how it's performing and early warning when things go wrong. Galaxy includes built-in monitoring tools, and integrating them with external alerting services creates a robust observability stack.

### Galaxy's Built-In Monitoring

Galaxy provides real-time metrics for every container running your application:

- **CPU usage**: Track processing load across containers. Sustained high CPU often indicates inefficient publications, heavy computations on the server, or the need to scale up.
- **Memory usage**: Meteor apps can be memory-hungry, especially with large publication datasets. Watch for memory leaks — a steadily climbing memory graph that never flattens is a red flag.
- **Connected clients**: The number of active DDP connections. This is one of the most important metrics for Meteor apps because it directly correlates with resource consumption.
- **Response time**: How long your server takes to respond to HTTP requests and method calls. Spikes here indicate performance bottlenecks.

### Setting Up Alerts

Galaxy integrates with monitoring services that can send you alerts when metrics cross defined thresholds. Here's how to set up a practical alerting strategy:

**Container health alerts**: Configure notifications for when a container crashes or restarts unexpectedly. In Galaxy's notification settings, enable email or Slack notifications for container events.

**Performance threshold alerts**: Set up alerts for:
- CPU usage above 80% for more than 5 minutes
- Memory usage above 85% of container limit
- Response time exceeding 2 seconds
- Error rate above 1% of requests

**APM integration**: For deeper insights, integrate an Application Performance Monitoring tool. Galaxy works well with Monti APM (formerly Kadira), which is purpose-built for Meteor applications. Install it with:

```bash
meteor add montiapm:agent
```

Then configure it with your Monti APM credentials:

```json
{
  "appId": "your-monti-app-id",
  "appSecret": "your-monti-app-secret"
}
```

Monti APM provides method-level and publication-level performance tracking, showing you exactly which parts of your application are slow and why.

### Log Management

Galaxy streams application logs in real time through the dashboard. For production applications, you should also ship logs to a centralized logging service for retention and analysis. Popular options include:

- **Papertrail**: Simple log aggregation with search and alerts
- **Loggly**: Full-text search across all your logs
- **Datadog**: Combined metrics and log management

You can configure log shipping by setting the appropriate environment variables for your chosen service, or by using a Meteor package that integrates with your logging provider.

### Best Practices

- Don't wait for users to report problems. Proactive monitoring catches issues before they impact your users.
- Set up a status page for your application using a service like Statuspage or Instatus. When incidents occur, communicate transparently with your users.
- Review your monitoring dashboards weekly. Look for trends — gradually increasing memory usage, slowly climbing response times, or growing error rates that haven't triggered alerts yet.
- Create runbooks for common alert scenarios. When an alert fires at 3 AM, the on-call developer should have a documented procedure to follow rather than having to diagnose from scratch.

## 5. Database Connection and Optimization

Your Meteor application's database configuration on Galaxy is arguably the most impactful setting you'll configure. A poorly optimized database connection can bottleneck even the most well-written application code, while a properly tuned setup can handle orders of magnitude more traffic.

### Connection String Configuration

The `MONGO_URL` environment variable controls how your app connects to MongoDB. A basic connection string works, but a production-optimized one includes several important parameters:

```
mongodb+srv://user:password@cluster.mongodb.net/myapp?retryWrites=true&w=majority&maxPoolSize=50&connectTimeoutMS=10000&socketTimeoutMS=45000
```

Let's break down the important parameters:

- **retryWrites=true**: Automatically retries failed write operations. Essential for handling transient network issues between Galaxy and your database cluster.
- **w=majority**: Requires write acknowledgment from a majority of replica set members. This ensures data durability at the cost of slightly higher write latency.
- **maxPoolSize=50**: Controls the maximum number of connections each container maintains to MongoDB. The default is usually 100, but you should tune this based on your container size and workload.
- **connectTimeoutMS**: How long to wait when establishing a new connection. 10 seconds is reasonable.
- **socketTimeoutMS**: How long to wait for a response from MongoDB before timing out. Set this based on your longest expected query execution time.

### Oplog Tailing Configuration

The oplog is what makes Meteor's reactivity work at scale. Without it, Meteor falls back to polling the database for changes, which is dramatically less efficient.

To enable oplog tailing, you need:

1. A MongoDB replica set (all MongoDB Atlas clusters are replica sets by default)
2. A database user with oplog read permissions
3. The `MONGO_OPLOG_URL` environment variable set correctly

```
MONGO_OPLOG_URL=mongodb+srv://oploguser:password@cluster.mongodb.net/local?authSource=admin
```

The oplog user needs the `read` role on the `local` database. In MongoDB Atlas, you can create this user through the database access panel with a custom role.

### Connection Pooling Strategy

Each Galaxy container maintains its own connection pool to MongoDB. The total number of connections to your database is approximately:

```
Total connections = containers × maxPoolSize
```

If you have 4 containers with a pool size of 50, your database needs to handle 200 concurrent connections. Make sure your MongoDB cluster's connection limit accommodates this. MongoDB Atlas M10 clusters support up to 350 connections, M20 supports up to 600, and M30 supports up to 2,000.

If you're hitting connection limits, you have three options:

1. **Reduce maxPoolSize**: Lower the per-container pool size. This may increase query latency under load as connections are reused more aggressively.
2. **Upgrade your MongoDB cluster**: Move to a tier with higher connection limits.
3. **Optimize your queries**: Fewer long-running queries means connections are returned to the pool faster.

### Index Optimization

While not strictly a Galaxy setting, your database indexes directly affect Galaxy performance. Unindexed queries consume more CPU and hold database connections longer, reducing your app's effective throughput.

Use MongoDB's `explain()` method to identify slow queries:

```javascript
const explanation = MyCollection.rawCollection()
  .find({ status: 'active', createdAt: { $gte: lastWeek } })
  .explain('executionStats');

console.log(JSON.stringify(explanation, null, 2));
```

Look for queries with high `totalDocsExamined` relative to `nReturned`. If a query examines 10,000 documents to return 50, it needs an index.

Create compound indexes that match your most common query patterns:

```javascript
MyCollection.rawCollection().createIndex(
  { status: 1, createdAt: -1 },
  { background: true }
);
```

### Best Practices

- Place your Galaxy containers and MongoDB cluster in the same AWS region. Cross-region database queries add 50-100ms of latency per round trip, which adds up quickly with Meteor's reactive queries.
- Monitor your MongoDB connection count in Atlas. If it's consistently near the limit, either scale your database or reduce your pool size.
- Use MongoDB Atlas's Performance Advisor to get automated index recommendations based on your actual query patterns.
- Set up database alerts for slow queries (over 100ms), high connection usage (over 80%), and replication lag. These are early indicators of database-related performance issues.
- Regularly review and remove unused indexes. Each index consumes memory and adds overhead to write operations.

## Conclusion

Getting these five Galaxy settings right — auto-scaling, environment variables, SSL/TLS, monitoring, and database configuration — forms the foundation of a reliable Meteor deployment. None of them are particularly difficult to configure, but each one addresses a common failure mode that can take down a production application.

The key takeaway is that deployment configuration isn't a one-time task. As your application grows and your traffic patterns change, revisit these settings regularly. What worked for 100 users won't necessarily work for 10,000, and what's cost-effective at small scale might be wasteful at larger scale.

Start with the defaults, measure everything, and iterate. Galaxy gives you the tools to do this — use them.

For more information on Galaxy's features and deployment options, check out the [Galaxy documentation](https://galaxy-guide.meteor.com/) and consider exploring [Galaxy's hosting plans](https://www.meteor.com/hosting) to find the right fit for your application's needs.
