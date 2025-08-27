# Technology Stack

## Core

### Monorepo Management
- **Turborepo** - Build system for JavaScript and TypeScript monorepos

### Package Manager
- **pnpm** - Fast, disk space efficient package manager

## Frontend (apps/web)

### Framework
- **Next.js** - The React Framework for the Web
- **React** - JavaScript library for building user interfaces
- **React DOM** - React package for working with the DOM

### Styling
- **Tailwind CSS** - A utility-first CSS framework

### Compiler
- **Turbopack** - Rust-based incremental bundler for Next.js

### Language
- **TypeScript** - JavaScript with syntax for types

## Backend (apps/api)

### Framework
- **NestJS** - A progressive Node.js framework for building efficient, reliable and scalable server-side applications
- **Express** - Fast, unopinionated, minimalist web framework (via @nestjs/platform-express)

### Core Libraries
- **RxJS** - Reactive Extensions Library for JavaScript
- **Reflect-metadata** - Metadata Reflection API

### Language
- **TypeScript** - JavaScript with syntax for types

## Testing

### Test Framework
- **Vitest** - Next generation testing framework (Frontend)
- **Jest** - JavaScript testing framework (Backend)
- **Supertest** - HTTP assertion library for testing Node.js HTTP servers

### Test Environment
- **jsdom** - JavaScript implementation of the WHATWG DOM and HTML standards (Frontend)
- **Node.js** - JavaScript runtime environment (Backend)

### Coverage
- **Istanbul** - JavaScript code coverage tool (via @vitest/coverage-istanbul for Frontend, built-in for Jest in Backend)

### Test Configuration
- **ts-jest** - TypeScript preprocessor for Jest

## Development Tools

### CLI Tools
- **NestJS CLI** - Command line interface for NestJS (@nestjs/cli)

### Code Quality
- **Biome** - One toolchain for web projects (formatter and linter)
- **TypeScript ESLint** - TypeScript support for ESLint (Backend)

### Git Hooks
- **Husky** - Modern native git hooks
- **lint-staged** - Run linters on git staged files

### Language
- **TypeScript** - JavaScript with syntax for types

## Shared Packages

### TypeScript Configuration (packages/typescript-config)
- **@repo/typescript-config** - Shared TypeScript configuration for all packages

### Test Configuration (packages/vitest-config)
- **@repo/vitest-config** - Shared Vitest configuration for all packages