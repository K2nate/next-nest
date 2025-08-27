# Directory Structure

## Overview

This project is a monorepo configured with Turborepo and pnpm workspaces.

```
.
├── apps/               # Application packages
│   ├── api/           # Backend API (NestJS)
│   └── web/           # Frontend application (Next.js)
├── packages/          # Shared packages
│   ├── typescript-config/ # Shared TypeScript configuration
│   └── vitest-config/ # Shared test configuration
└── docs/              # Project documentation
```

## apps/api - Backend API

Backend API built with NestJS framework.

```
apps/api/
├── src/
│   ├── app.controller.ts      # Main application controller
│   ├── app.controller.spec.ts # Controller unit tests
│   ├── app.module.ts          # Root module
│   ├── app.service.ts         # Main application service
│   └── main.ts                 # Application entry point
├── test/
│   ├── app.e2e-spec.ts        # E2E tests
│   └── jest-e2e.json           # Jest E2E configuration
├── dist/                       # Build output
├── package.json                # Package configuration
├── tsconfig.json               # TypeScript configuration
├── tsconfig.build.json         # TypeScript build configuration
└── nest-cli.json               # NestJS CLI configuration
```

### Key Directories
- **src/** - Source code
  - Controllers, modules, and services
  - Unit test files (*.spec.ts)
- **test/** - E2E tests
  - End-to-end test files
  - Jest E2E configuration
- **dist/** - Build artifacts

## apps/web - Frontend Application

Web application built with Next.js.

```
apps/web/
├── app/
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Home page
│   ├── globals.css             # Global styles
│   ├── favicon.ico             # Favicon
│   └── example.test.ts         # Test files
├── public/                     # Static assets
│   ├── next.svg                # Next.js logo
│   ├── vercel.svg              # Vercel logo
│   └── *.svg                   # Other static assets
├── package.json                # Package configuration
├── tsconfig.json               # TypeScript configuration
├── next.config.ts              # Next.js configuration
├── postcss.config.mjs          # PostCSS configuration
├── vitest.config.ts            # Test configuration
└── next-env.d.ts               # Next.js TypeScript definitions
```

### Key Directories
- **app/** - App router directory
  - Pages, layouts, and components
  - Global styles
  - Test files (*.test.ts)
- **public/** - Static files
  - Images and icons served directly
- **components/** - React components (when created)

## packages/typescript-config - Shared TypeScript Configuration

Shared TypeScript configuration package used across the monorepo.

```
packages/typescript-config/
├── base.json           # Base TypeScript configuration
├── nextjs.json         # Next.js specific configuration
├── react-library.json  # React library configuration
└── package.json        # Package configuration
```

### Key Files
- **base.json** - Base TypeScript configuration shared by all packages
- **nextjs.json** - TypeScript configuration for Next.js applications
- **react-library.json** - TypeScript configuration for React libraries

## packages/vitest-config - Shared Test Configuration

Shared Vitest configuration package used across the monorepo.

```
packages/vitest-config/
├── src/
│   ├── configs/                    # Configuration files
│   │   ├── base-config.ts         # Base configuration
│   │   └── ui-config.ts           # UI configuration
│   ├── scripts/                    # Utility scripts
│   │   └── collect-json-outputs.ts # Coverage collection
│   └── index.ts                    # Exports
├── dist/                           # Build output
├── package.json                    # Package configuration
├── tsconfig.json                   # TypeScript configuration
└── turbo.json                      # Turbo configuration
```

### Key Directories
- **src/configs/** - Vitest configurations
  - Base configuration and UI-specific configuration
  - Coverage configuration
- **src/scripts/** - Helper scripts
  - Test result collection and processing

## Other Key Files

### Root Directory
- **package.json** - Monorepo root configuration
- **pnpm-workspace.yaml** - pnpm workspace configuration
- **turbo.json** - Turborepo configuration
- **biome.json** - Biome (formatter/linter) configuration
- **.husky/** - Git hooks configuration

### Configuration Files
- **tsconfig.json** - TypeScript configuration for each package
- **vitest.config.ts** - Test configuration for each package
- **next.config.ts** - Next.js configuration (web app)
- **nest-cli.json** - NestJS CLI configuration (api app)
