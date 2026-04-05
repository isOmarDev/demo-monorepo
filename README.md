# demo-monorepo

A TypeScript monorepo example with shared utilities and a backend package.

## Repository structure

- `packages/backend` - backend application package
- `packages/shared` - shared utility package consumed by backend

## Setup

Install dependencies from the repository root:

```bash
npm install
```

## Development

Run the backend in development mode from the repository root:

```bash
npm run dev
```

## Build

Build both packages from the repository root:

```bash
npm run build
```

## Package scripts

- `npm run clean` - remove build outputs for all workspace packages
- `npm run build` - build shared and backend packages
- `npm run dev` - run backend in development mode
- `npm run start` - start backend from built output

## Notes

This project uses npm workspaces and TypeScript. The `@repo/shared` package is published locally via workspace references and used by `@repo/backend`.
