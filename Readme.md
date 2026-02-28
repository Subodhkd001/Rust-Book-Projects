# 🦀 The Rust Book Projects

This repository serves as a centralized hub for my journey through **The Rust Programming Language**. Each project represents a core milestone in mastering memory safety, concurrency, and systems-level architecture without a garbage collector.

## 🚀 Featured Projects

| Project | Core Concepts | Status |
| --- | --- | --- |
| **[Minigrep](https://github.com/Subodhkd001/minigrep)** | I/O, Iterators, Lifetimes, Error Handling | ✅ Completed |
| **[Multi-threaded Server](https://github.com/Subodhkd001/Multi_threaded_rust_server)** | Concurrency, Thread Pools, TCP Listeners | ✅ Completed |
| **[Guessing Game](https://github.com/Subodhkd001/Guessing_Game)** | Variables, Match Control Flow, Randomness | ✅ Completed |

---

## 🏗 Project Architectures

### 1. [Minigrep](https://github.com/Subodhkd001/minigrep)

A CLI tool that replicates the basic functionality of `grep`. This project focused on **Separation of Concerns** (moving logic from `main.rs` to `lib.rs`) and **Test-Driven Development**.

```mermaid
graph LR
    A[CLI Input] --> B[Config Parser]
    B --> C{Search Logic}
    C --> D[Case Sensitive]
    C --> E[Case Insensitive]
    D --> F[Stdout]
    E --> F

```

### 2. [Multi-threaded Web Server](https://github.com/Subodhkd001/Multi_threaded_rust_server)

An implementation of a web server from scratch. The highlight here is the custom **Thread Pool** implementation to handle multiple requests asynchronously without spawning unlimited threads.

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    participant ThreadPool
    participant Worker

    Browser->>Server: HTTP Request
    Server->>ThreadPool: Execute(Job)
    ThreadPool->>Worker: Assign Task
    Worker-->>Browser: HTTP Response (200 OK / 404)

```

---

## 🧠 Key Learning Milestones

* **Ownership & Borrowing:** Understanding how Rust manages memory at compile-time.
* **Error Handling:** Moving from `expect` to idiomatic `Result<T, E>` propagation.
* **Zero-Cost Abstractions:** Utilizing iterators and closures for performant code.
* **Concurrency:** Managing shared state safely using `Arc` and `Mutex`.

## 🛠 Tech Stack

---

### How to use this Repo

Each link leads to a standalone repository containing the full source code and unit tests for that specific implementation.
