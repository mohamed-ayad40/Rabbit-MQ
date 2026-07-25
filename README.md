<div align="center">

# 🐰 @mohamed_ayad40/common

A published npm package providing shared RabbitMQ connection and messaging logic — built to be consumed across multiple microservices without duplicating connection setup code.

[![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/package/@mohamed_ayad40/common)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)

**[📦 View on npm](https://www.npmjs.com/package/@mohamed_ayad40/common)** · **[🔗 Used in: TaskFlow Microservices](https://github.com/mohamed-ayad40/todo-mailer)**

</div>

---

## 📖 About

This package was built out of a real need while developing [TaskFlow](https://github.com/mohamed-ayad40/todo-mailer), a microservices-based backend (User, Todo, and Email services communicating over RabbitMQ). Rather than duplicating connection, publishing, and consuming logic across three separate services, this shared module centralizes it into a single, type-safe, independently versioned npm package — installed via `node_modules` like any third-party dependency.

---

## ✨ Features

- **Centralized RabbitMQ Connection Logic** — Single source of truth for connecting to and managing a RabbitMQ channel
- **Type-Safe** — Fully written in TypeScript with exported type definitions (`.d.ts`)
- **Publish/Subscribe Helpers** — Simplified functions for publishing events and consuming from queues
- **Graceful Shutdown Support** — Clean connection teardown to prevent dangling channels
- **Published to npm** — Installable in any Node.js service via `npm install @mohamed_ayad40/common`
- **Framework-Agnostic** — Works with any Node.js/TypeScript backend, not tied to Express specifically

---

## 🛠️ Tech Stack

TypeScript · Node.js · [amqplib](https://www.npmjs.com/package/amqplib) (RabbitMQ client)

---

## 📦 Installation

```bash
npm install @mohamed_ayad40/common
```

---

## 🚀 Usage

```typescript
import { connectRabbitMQ, closeRabbitMQ, consumeFromQueue } from "@mohamed_ayad40/common";

// Connect to RabbitMQ
await connectRabbitMQ();

// Consume messages from a queue
await consumeFromQueue();

// Graceful shutdown
process.on("SIGINT", async () => {
  await closeRabbitMQ();
  process.exit(0);
});
```

> This package is actively used in production by all three services of the [TaskFlow microservices backend](https://github.com/mohamed-ayad40/todo-mailer) — `user-service`, `todo-service`, and `email-service` — each importing it directly from `node_modules` rather than a local monorepo reference.

---

## 📁 Project Structure

```
├── src/
│   └── index.ts       # RabbitMQ connection, publish, and consume logic
├── dist/               # Compiled output (published to npm)
├── package.json
└── tsconfig.json
```

---

## 🔧 Development

```bash
git clone https://github.com/mohamed-ayad40/rabbitmq-common.git
cd rabbitmq-common
npm install

# Build TypeScript to dist/
npm run build
```

Create a `.npmrc` locally (not committed) with your own npm auth token before publishing:

```
//registry.npmjs.org/:_authToken=YOUR_NPM_TOKEN_HERE
```

---

## 📄 License

MIT © [Mohamed Ayad](https://github.com/mohamed-ayad40)