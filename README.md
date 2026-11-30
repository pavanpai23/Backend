# Backend Advanced

Backend Advanced is a collection of Node.js backend-learning projects that
progress from basic HTTP servers to Express applications, REST APIs,
authentication, authorization, file uploads, blogging applications,
WebSockets, streams, deployment, and Serverless APIs.

Each numbered directory is intended to be studied or run independently. The
repository demonstrates common backend concepts incrementally rather than
providing one deployable application.

## Table of Contents

- [Learning Path](#learning-path)
- [Repository Structure](#repository-structure)
- [Technologies Used](#technologies-used)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Running a Project](#running-a-project)
- [MongoDB Projects](#mongodb-projects)
- [Environment Variables](#environment-variables)
- [Available Topics](#available-topics)
- [Serverless Example](#serverless-example)
- [Gitignore](#gitignore)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Learning Suggestions](#learning-suggestions)

## Learning Path

The recommended order is:

1. Basic Node.js modules and packages
2. Native HTTP server
3. Express routing and middleware
4. REST API design
5. MVC structure
6. URL shortening
7. Authentication
8. JSON Web Tokens
9. Authentication reference implementation
10. Authorization
11. File uploads with Multer
12. Blogging application
13. Authentication in a blog application
14. Deployment-ready blog application
15. WebSockets
16. Streams
17. Serverless AWS API

Directories `11`, `19`, and some future numbering gaps may not exist because
they were not included in this workspace.

## Repository Structure

```text
backend-advance/
├── 01-basic/                 # Node.js package basics
├── 02-Http/                  # Native HTTP server
├── 03-Express/               # Express basics
├── 04-PROJECT-1__REST-API/   # REST API project
├── 05-Model_View_Controller/ # MVC structure
├── 06-URL_Shortner/          # URL shortener
├── 07-Authentication/        # Authentication basics
├── 08-Tokens/                # Cookie and JWT concepts
├── 09-Referance/             # Authentication reference example
├── 10-Authorization/         # Protected routes and authorization
├── 12-UploadFile_multer/     # File uploads
├── 13-Blogging_Application/  # Blog application foundation
├── 14-Blogging_Authentication/ # Blog authentication
├── 15-BlogApp/               # Combined blog features
├── 16-Deploy_BlogApp/        # Deployment-oriented blog app
├── 17-WebSockets/            # Socket.IO real-time chat
├── 18-Streams/               # Node.js streams
├── 20-Serverless/            # AWS Serverless example
├── pratice/                  # Practice/experiment project
├── .gitignore
└── README.md
```

Most projects contain their own `package.json`, `package-lock.json`, entry
file, and dependencies. Always install and run dependencies from the
directory you want to use.

## Technologies Used

The examples use a mix of the following technologies:

- Node.js
- JavaScript
- npm
- Express 5
- Native Node.js HTTP modules
- MongoDB
- Mongoose
- EJS templates
- JSON Web Tokens
- cookie-parser
- Multer
- Socket.IO
- Node.js streams
- Serverless Framework v4
- AWS Lambda and API Gateway

## Prerequisites

Install the tools needed for the projects you intend to run:

- Node.js 18 or newer
- npm
- MongoDB local installation or MongoDB Atlas
- Git
- AWS account and AWS credentials for the Serverless example
- Serverless Framework v4 for AWS deployment

Verify Node.js and npm:

```bash
node --version
npm --version
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/pavanpai23/Backend.git
cd Backend
```

The repository contains many independent projects. There is no single root
`package.json` and no root-level application startup command.

## Running a Project

Enter the project directory, install its dependencies, and run its entry file.

For example:

```bash
cd 03-Express
npm install
node index.js
```

Some projects include a package start script:

```bash
npm start
```

Each project uses a different port or startup method. Read the relevant
directory's code or README before starting it.

If `npm start` fails, try the entry file directly:

```bash
node index.js
```

Stop a running application with `Ctrl+C`.

## MongoDB Projects

Projects using Mongoose include a MongoDB connection. Start MongoDB locally or
create a MongoDB Atlas database, then provide the appropriate connection
string in the project code or environment configuration.

Typical setup:

```text
mongodb://127.0.0.1:27017/<database-name>
```

MongoDB Atlas examples usually use a URI similar to:

```text
mongodb+srv://<username>:<password>@<cluster>/<database>
```

Never commit database passwords or real connection strings. Keep secrets in a
local `.env` file or in your environment.

## Environment Variables

No shared environment-variable list exists for every project because the
examples use different configurations. Common values may include:

```text
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/<database>
JWT_SECRET=<long-random-secret>
SESSION_SECRET=<long-random-secret>
```

The repository ignores `.env` and `.env.*` files, except for `.env.example`,
so secrets should not be committed.

Example `.env`:

```env
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/backend-example
JWT_SECRET=replace-this-with-a-long-random-value
```

Some projects currently store configuration directly in source code instead
of loading environment variables. Review the code before running or deploying
those projects.

## Available Topics

### 01 - Basic

Introduces basic Node.js package setup and entry files.

### 02 - HTTP

Demonstrates an HTTP server created with Node.js core modules.

### 03 - Express

Introduces Express server setup, routes, middleware, and request handling.

### 04 - REST API Project

Builds a REST-style API using Express and Mongoose.

### 05 - Model View Controller

Organizes application code using models, controllers, and routes.

### 06 - URL Shortener

Creates and resolves short URLs using Express, EJS, and MongoDB.

### 07 - Authentication

Demonstrates user registration and login with MongoDB-backed storage.

### 08 - Tokens

Covers cookies and JSON Web Tokens for authenticated sessions.

### 09 - Reference

Contains a reference implementation that combines Express, EJS, cookies,
JWTs, MongoDB, and authentication routes.

### 10 - Authorization

Adds access-control concepts and protects routes based on authenticated
identity or user permissions.

### 12 - File Upload

Uses Express, EJS, and Multer to accept uploaded files.

### 13 - Blogging Application

Provides the foundation for a blog application, including EJS views and
server-side routes.

### 14 - Blogging Authentication

Combines blog functionality with authentication, cookies, JWTs, and MongoDB.

### 15 - Blog App

A combined blog application example with views, authentication, and file
upload support.

### 16 - Deploy Blog App

A deployment-oriented version of the blog application. Review database URLs,
secrets, host configuration, and build/deploy settings before publishing it.

### 17 - WebSockets

Provides a Socket.IO chat example. The browser emits `userMessage`, and the
server broadcasts `message` events to every connected client.

See [17-WebSockets/README.md](17-WebSockets/README.md).

### 18 - Streams

Demonstrates Node.js stream concepts and streaming file handling.

### `pratice`

A scratch or practice project for experiments and smaller examples.

## Serverless Example

The Serverless example is located in `20-Serverless/aws-api-http`.

It demonstrates:

- Serverless Framework v4
- Node.js 24 on AWS Lambda
- ARM64 Lambda architecture
- API Gateway HTTP API
- A public `GET /` route

Run it from its own directory:

```bash
cd 20-Serverless/aws-api-http
npm install --global serverless
serverless deploy
```

Configure AWS credentials before deployment. Remove the deployed resources
afterward:

```bash
serverless remove
```

See [20-Serverless/aws-api-http/README.md](20-Serverless/aws-api-http/README.md).

## Gitignore

The repository ignores:

- `node_modules/`
- `.env` and environment secret files
- Log files
- `.vscode/`

An `.env.example` file may be committed when a project includes one.

## Testing

Most directories in this learning repository do not include formal test suites.
Test behavior manually in the browser or with an HTTP client such as curl,
Postman, Insomnia, or Thunder Client.

Example:

```bash
curl http://localhost:3000/
```

When adding tests to an example, prefer isolated tests for:

- Route responses
- Authentication middleware
- Password or JWT behavior
- Database model operations
- Authorization rules
- File upload validation
- WebSocket event broadcasting

## Troubleshooting

### Dependency installation fails

Open the specific project directory and reinstall:

```bash
cd <project-directory>
npm install
```

### `Cannot find module`

Verify that dependencies were installed in the project directory. Node.js
does not use a root `node_modules` directory by default for these independent
projects.

### MongoDB connection errors

- Verify that MongoDB is running.
- Confirm the database connection string.
- Check credentials and database network access.
- Escape Atlas password characters if required.

### Port already in use

Stop the process using the port or change the project's configured port.

### JWT authentication failures

- Confirm that `JWT_SECRET` matches across sign and verify operations.
- Check cookie names and HTTP cookie settings.
- Verify that the token has not expired.
- For cross-site or HTTPS deployments, review `SameSite`, `Secure`, and domain settings.

### Uploaded files are missing

- Verify the Multer destination directory.
- Confirm that the form uses `multipart/form-data`.
- Check the Multer field name used by the route.

### Serverless deployment fails

- Run `aws configure` or set AWS credentials.
- Verify the AWS account permission policy.
- Confirm that Serverless Framework v4 is installed.
- Check the selected AWS region and account.
- Review CloudFormation errors in the AWS console.

## Learning Suggestions

When working through the repository:

1. Run every example locally before changing it.
2. Add console output or logging to understand request flow.
3. Read routing, middleware, and database code from top to bottom.
4. Replace hardcoded secrets and URLs with environment variables.
5. Add validation for usernames, passwords, URLs, and uploads.
6. Add error handling instead of exposing internal errors.
7. Create tests as features are completed.
8. Compare MVC and non-MVC versions to identify structural differences.
9. Never commit database credentials or JWT secrets.
