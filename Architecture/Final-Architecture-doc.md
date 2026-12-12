# File Server

A secure, multi-user file management server built with **Node.js,
Express.js, MongoDB, Redis, MinIO, BullMQ, and Socket.io**. It supports
authenticated file and folder management, private object storage,
asynchronous file processing, and real-time status updates.

![File Server High-Level Design](https://raw.githubusercontent.com/krishsingh120/ExecHub-HLD-Image/refs/heads/main/File-Server-HLD.png)

## Table of Contents

-   [Features](#features)
-   [Tech Stack](#tech-stack)
-   [Architecture](#architecture)
-   [Project Structure](#project-structure)
-   [Core Workflows](#core-workflows)
    -   [Authentication](#1-authentication-flow)
    -   [File Upload](#2-file-upload-flow)
    -   [Asynchronous Processing](#3-asynchronous-file-processing)
    -   [File Download](#4-file-download-flow)
    -   [Folder Deletion](#5-folder-deletion-flow)
    -   [Real-Time Notifications](#6-real-time-notifications)
    -   [Error Handling](#7-error-handling)
-   [API Endpoints](#api-endpoints)
-   [Security](#security)
-   [Synchronous vs. Asynchronous
    Processing](#synchronous-vs-asynchronous-processing)
-   [Scalability and Future
    Improvements](#scalability-and-future-improvements)
-   [Getting Started](#getting-started)
-   [Environment Variables](#environment-variables)

## Features

-   JWT authentication with access and refresh tokens
-   Refresh-token rotation
-   Role-based access control (admin, user, viewer)
-   File upload, download, delete, and sharing
-   Nested folder management and cascade deletion
-   MinIO object storage using an S3-compatible API
-   Real-time upload and processing updates through Socket.io
-   Background file processing with BullMQ
-   Redis-based rate limiting, token storage, and caching
-   Presigned URLs for private file downloads
-   Structured application logging with Winston
-   Security middleware using Helmet, input sanitization, and HPP
-   Docker and Docker Compose support

## Tech Stack

  -----------------------------------------------------------------------
  Layer                   Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Runtime                 Node.js 20 LTS          JavaScript runtime

  Framework               Express.js              HTTP APIs and
                                                  middleware

  Database                MongoDB Atlas           Users, files, folders,
                                                  and metadata

  Cache / Session Store   Redis                   Refresh tokens, rate
                                                  limiting, and cached
                                                  URLs

  Object Storage          MinIO                   Actual file content in
                                                  a private bucket

  Queue                   BullMQ                  Asynchronous
                                                  file-processing jobs

  Realtime                Socket.io               Upload and processing
                                                  notifications

  Authentication          JWT                     Access and refresh
                                                  tokens

  Logging                 Winston                 Structured application
                                                  logs

  Containerization        Docker, Docker Compose  Local and containerized
                                                  deployment
  -----------------------------------------------------------------------

## Architecture

The application uses a **modular monolith** architecture. Features are
separated into modules with distinct responsibilities, making the
codebase easier to maintain and allowing modules to be extracted into
independent services if required.

### Component Responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Client                              Sends REST requests and receives
                                      real-time updates

  Node.js / Express API               Handles requests, middleware, and
                                      business logic

  Auth module                         Verifies JWTs and enforces
                                      role-based access

  MongoDB                             Stores users, file metadata, folder
                                      metadata, and processing status

  Redis                               Stores refresh-token state and
                                      supports rate limiting and caching

  MinIO                               Stores the actual file objects in a
                                      private bucket

  BullMQ                              Holds background file-processing
                                      jobs

  Worker                              Processes files outside the HTTP
                                      request lifecycle

  Socket.io                           Sends user-specific processing
                                      events to connected clients
  -----------------------------------------------------------------------

### High-Level Request Path

``` text
Client
  |
  | HTTP REST request
  v
Node.js + Express API
  |
  +--> JWT Authentication / RBAC
  |
  +--> MongoDB (users, files, folders, metadata)
  |
  +--> Redis (refresh tokens, rate limiting, cache)
  |
  +--> MinIO (actual file objects)
  |
  +--> BullMQ (background processing jobs)
            |
            v
         Worker
            |
            +--> Read file from MinIO
            +--> Validate and extract metadata
            +--> Update MongoDB status
            +--> Emit Socket.io event
                       |
                       v
                     Client
```

## Project Structure

``` text
src/
├── modules/
│   ├── auth/           # Authentication and RBAC
│   ├── files/          # File operations
│   ├── folders/        # Folder management
│   └── notifications/  # Socket.io events
├── middleware/         # Auth, error, security, and upload middleware
├── providers/          # Redis, BullMQ, and MinIO clients
├── config/             # Database, environment, and Redis configuration
├── errors/             # Custom error classes
└── utils/              # Logger and helper utilities
```

## Core Workflows

### 1. Authentication Flow

#### Registration

``` text
POST /api/v1/auth/register
        |
        v
Auth Controller
        |
        v
Auth Service
        |
        +--> Check whether email already exists
        +--> Hash password using bcrypt
        +--> Create user through repository
        |
        v
MongoDB (users collection)
        |
        v
Return user details
```

#### Login

``` text
POST /api/v1/auth/login
        |
        v
Find user by email
        |
        v
Compare password using bcrypt
        |
        v
Generate access token (15 minutes)
Generate refresh token (7 days)
        |
        v
Store refresh-token state in Redis
        |
        v
Return tokens and user details
```

#### Refresh Token Rotation

``` text
POST /api/v1/auth/refresh
        |
        v
Verify refresh token signature
        |
        v
Read stored token from Redis
        |
        v
Validate token against stored state
        |
        v
Invalidate old refresh-token state
        |
        v
Generate new access and refresh tokens
        |
        v
Store new refresh-token state in Redis
        |
        v
Return new tokens
```

#### Logout

The logout endpoint invalidates the user's stored refresh-token state in
Redis. Protected routes use authentication middleware to verify the
access token and attach the authenticated user information to the
request.

### 2. File Upload Flow

Endpoint: `POST /api/v1/files/upload`

The upload endpoint performs the fast, request-bound operations and then
delegates longer processing to a background worker.

``` text
Client
  |
  | POST /api/v1/files/upload
  | multipart/form-data + JWT
  v
Authentication Middleware
  |
  v
Upload Middleware (Multer)
  |
  v
File Service
  |
  +--> Check user storage quota
  +--> Validate declared MIME type
  +--> Generate unique object key
  |
  v
MinIO
  |
  | Store actual file object
  v
MongoDB
  |
  | Save file metadata with status = PENDING
  v
BullMQ
  |
  | Enqueue file:process job
  v
Return response to client
  |
  v
{ fileId, status: "pending" }
```

#### Upload Steps

1.  The client sends a multipart upload request with a valid access
    token.
2.  Authentication middleware verifies the JWT and identifies the user.
3.  Upload middleware parses the multipart request and enforces the
    configured file-size limit.
4.  The service checks the user's storage quota.
5.  The service validates the declared MIME type.
6.  The service generates a unique object key, for example
    `uploads/{userId}/{uuid}-{filename}`.
7.  The file is uploaded to the private MinIO bucket.
8.  File metadata is saved in MongoDB with
    `processingStatus: "pending"`.
9.  The user's storage usage is updated.
10. A `file:process` job is added to BullMQ.
11. The API returns the file ID and pending status without waiting for
    background processing.

### 3. Asynchronous File Processing

The worker processes the file independently of the HTTP request.

``` text
BullMQ: file-processing queue
        |
        v
Worker picks up job
        |
        v
Read file from MinIO
        |
        v
Download to temporary location
        |
        v
Deep MIME validation using magic bytes
        |
        +--> Invalid file
        |       |
        |       v
        |   Update status = REJECTED
        |
        +--> Valid file
                |
                v
          Extract file metadata
                |
                v
          Update status = COMPLETED
                |
                v
          Emit Socket.io event
```

#### Worker Steps

1.  The worker consumes the job from the BullMQ queue.
2.  It reads the file object from MinIO and downloads it to a temporary
    location.
3.  It checks the actual file type using magic bytes.
4.  It compares the detected type with the expected type.
5.  It extracts relevant metadata, such as extension, size, and detected
    MIME type.
6.  It updates the MongoDB processing status to `COMPLETED` or
    `REJECTED`.
7.  It removes the temporary file.
8.  It emits a user-specific Socket.io event.

> Antivirus scanning is a possible future extension; it should not be
> described as implemented unless an antivirus engine is actually
> integrated.

### 4. File Download Flow

Endpoint: `GET /api/v1/files/download/:fileId`

``` text
Client
  |
  v
Verify JWT
  |
  v
Find file metadata in MongoDB
  |
  v
Check ownership / sharing permission
  |
  v
Check processing status
  |
  v
Check Redis for cached presigned URL
  |
  +--> Cache hit: return cached URL
  |
  +--> Cache miss:
          |
          v
      Generate MinIO presigned URL
          |
          v
      Cache URL in Redis
  |
  v
Return download URL and file details
  |
  v
Client downloads file from MinIO
```

The bucket remains private. A presigned URL is generated only after the
application has checked the user's access and the file's processing
status. The URL is time-limited.

### 5. Folder Deletion Flow

Endpoint: `DELETE /api/v1/folders/:folderId`

``` text
Delete folder request
        |
        v
Verify JWT and permissions
        |
        v
Traverse nested folders using BFS
        |
        v
Find files belonging to those folders
        |
        v
Delete corresponding objects from MinIO
        |
        v
Update user's storage usage
        |
        v
Delete file and folder metadata from MongoDB
        |
        v
Return deletion result
```

The service uses breadth-first search (BFS) to collect the target folder
and its descendants before deleting the associated files and metadata.

### 6. Real-Time Notifications

Socket.io is used to send processing updates to the relevant user.

``` text
Client connects to Socket.io
        |
        v
Socket joins user-specific room
        |
        v
BullMQ worker finishes processing
        |
        v
Worker emits event to user's room
        |
        +--> file:completed
        |
        +--> file:rejected
        |
        +--> upload:progress
```

The client listens for these events and updates the UI without
repeatedly requesting the processing result.

### 7. Error Handling

``` text
Controller / Service
        |
        v
Throw custom application error
        |
        v
Express error middleware
        |
        +--> Operational error
        |       |
        |       v
        |   Return safe error response
        |
        +--> Unknown error
                |
                v
            Log error details
                |
                v
            Return generic server error
```

Custom error classes are used for expected application errors. Winston
provides structured logging, while the centralized Express error
middleware formats the response.

## API Endpoints

### Authentication

  Method   Route                     Description
  -------- ------------------------- ------------------
  POST     `/api/v1/auth/register`   Register a user
  POST     `/api/v1/auth/login`      Log in
  POST     `/api/v1/auth/logout`     Log out
  POST     `/api/v1/auth/refresh`    Rotate tokens
  GET      `/api/v1/auth/me`         Get current user

### Files

  Method   Route                           Description
  -------- ------------------------------- -------------------------
  POST     `/api/v1/files/upload`          Upload a file
  GET      `/api/v1/files`                 List files
  GET      `/api/v1/files/download/:id`    Download a file
  DELETE   `/api/v1/files/:id`             Delete a file
  POST     `/api/v1/files/share/:id`       Share a file
  GET      `/api/v1/files/shared/:token`   Download a shared file
  GET      `/api/v1/files/storage`         Get storage information
  GET      `/api/v1/files/search`          Search files

### Folders

  Method   Route                            Description
  -------- -------------------------------- ---------------------------------
  POST     `/api/v1/folders`                Create a folder
  GET      `/api/v1/folders`                List folders
  GET      `/api/v1/folders/:id/contents`   Get folder contents
  PATCH    `/api/v1/folders/:id/rename`     Rename a folder
  DELETE   `/api/v1/folders/:id`            Delete a folder and descendants
  PATCH    `/api/v1/folders/move/:fileId`   Move a file

## Security

-   **Authentication:** JWT access and refresh tokens.
-   **Token rotation:** Refresh-token state is replaced during refresh.
-   **Authorization:** Role-based access control with `admin`, `user`,
    and `viewer` roles.
-   **Private object storage:** Files are stored in a private MinIO
    bucket.
-   **Download access:** Application checks permissions before
    generating a presigned URL.
-   **Input protection:** Helmet, input sanitization, and HPP
    middleware.
-   **Rate limiting:** Redis-backed rate limiting.
-   **File validation:** File-size and MIME checks, including deeper
    magic-byte validation in background processing.

## Synchronous vs. Asynchronous Processing

  -----------------------------------------------------------------------
  Synchronous request phase           Asynchronous worker phase
  ----------------------------------- -----------------------------------
  Authenticate user                   Consume BullMQ job

  Parse upload request                Read file from MinIO

  Validate file size and basic MIME   Perform deep MIME validation
  information                         

  Check storage quota                 Extract metadata

  Upload object to MinIO              Update processing status

  Save metadata as `PENDING`          Emit Socket.io notification

  Enqueue BullMQ job                  Complete or reject processing

  Return response to client           Run independently of the HTTP
                                      request
  -----------------------------------------------------------------------

**Why asynchronous processing?**

File processing can take longer than normal API operations. Moving that
work to BullMQ workers lets the upload API return after the file is
stored and the job is queued. Workers can process jobs independently,
and the client receives the final status through Socket.io.

## Key Design Highlights

-   **Modular structure:** Authentication, files, folders, and
    notifications are separated into modules.
-   **Asynchronous processing:** BullMQ keeps longer-running work
    outside the request-response lifecycle.
-   **Object storage:** MinIO stores file content while MongoDB stores
    metadata.
-   **Caching and shared state:** Redis supports refresh-token state,
    rate limiting, and presigned URL caching.
-   **Real-time updates:** Socket.io communicates processing results to
    the relevant client.
-   **Containerized setup:** Docker Compose runs the application and its
    supporting services.

## Scalability and Future Improvements

The following are potential extensions, not claims about current
implementation:

-   Extract file, folder, and processing modules into separate services
    if scaling requirements justify it.
-   Run multiple API instances behind a load balancer.
-   Scale BullMQ workers independently based on queue depth.
-   Add robust retry policies, idempotent processing, and failed-job
    recovery.
-   Add antivirus scanning and file preview or thumbnail generation.
-   Add object-storage lifecycle policies and CDN delivery where
    appropriate.
-   Add reconciliation for partial failures across MinIO and MongoDB.
-   Add file versioning and restore capabilities.

## Getting Started

### Prerequisites

-   Node.js 20 LTS
-   npm
-   Docker and Docker Compose (recommended)
-   MongoDB connection string
-   Redis
-   MinIO

### Run with Docker Compose

``` bash
# 1. Clone the repository
git clone https://github.com/krishsingh120/File-Server-Project-Zoho.git

# 2. Enter the project directory
cd File-Server-Project-Zoho

# 3. Create your environment file
cp .env.example .env

# 4. Configure the values in .env

# 5. Build and start the services
docker-compose up --build
```

### Run Locally

``` bash
# 1. Install dependencies
npm install

# 2. Create your environment file
cp .env.example .env

# 3. Configure MongoDB, Redis, and MinIO

# 4. Start the development server
npm run dev
```

Make sure MongoDB, Redis, and MinIO are running and that their
connection details match your environment configuration.

## Environment Variables

Refer to `.env.example` for the complete list of required environment
variables. Configure the MongoDB, Redis, MinIO, JWT, and application
settings before starting the server.

## License

MIT
