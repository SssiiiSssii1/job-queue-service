# job-queue-service

A Rust-based GraphQL job queue that processes background tasks asynchronously using Tokio, with concurrent state management, automatic retries, job tracking, and graceful shutdown.

## How it works

Jobs are submitted through a GraphQL mutation, placed on a bounded Tokio mpsc channel (capacity 100), and processed by a single worker (`worker-1`). Job state lives in an in-memory `HashMap` guarded by an async `Mutex`. Each job is retried up to 3 times (`MAX_RETRIES`); a `flaky` job succeeds on its second attempt and a `failing` job always fails, which makes retry behaviour easy to observe. Ctrl-C triggers a graceful shutdown: the worker is told to stop and the server waits for it before exiting.

## Tech stack

* Rust (edition 2024)
* Axum — HTTP server
* async-graphql — GraphQL schema and Axum integration
* Tokio — async runtime, mpsc channel, graceful shutdown

## Project structure

```text
src/
├── main.rs            entry point: queue, worker, GraphQL server on :3000
├── queue.rs           bounded mpsc channel (create_queue)
├── workers.rs         worker loop, retries (MAX_RETRIES = 3)
├── models/
│   └── job.rs         Job struct and JobStatus
└── graphql/
    ├── mod.rs
    └── schema.rs      Query, Mutation, AppState
```

## Run

```bash
cargo run
```

The server listens on `http://localhost:3000/graphql`.

## GraphQL API

### Create a job

```graphql
mutation {
  createJob(type: "email", payload: "hello") {
    id
    type
    status
    attempts
  }
}
```

### Get a job

```graphql
query {
  job(id: "<uuid>") {
    id
    type
    status
    attempts
  }
}
```

### List jobs

```graphql
query {
  jobs {
    id
    type
    status
    attempts
  }
}
```

Job statuses: `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED`.
