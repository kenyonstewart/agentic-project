# TypeScript Conventions

Standards for TypeScript projects. Copy relevant sections into module READMEs.

## General

- Strict mode enabled. No `any` unless behind a relaxed ESLint override.
- Prefer `interface` for object shapes, `type` for unions and intersections.
- Use explicit return types on exported functions. Inferred types are fine for internal helpers.
- Prefer `unknown` over `any` for untyped data. Narrow with type guards.
- Nullability: use `T | null` for values that can be absent. Avoid `undefined` in return types — use `null`.

## Naming

| Thing                | Convention              | Example                     |
| -------------------- | ----------------------- | --------------------------- |
| Files (components)   | kebab-case              | `user-card.tsx`             |
| Files (types, utils) | kebab-case              | `user-queries.ts`           |
| Components           | PascalCase              | `UserCard`                  |
| Props interfaces     | `{Component}Props`      | `UserCardProps`             |
| Hooks                | `use` prefix            | `useAuth`, `useTheme`       |
| Constants            | UPPER_SNAKE_CASE        | `MAX_RETRY_COUNT`           |
| Type aliases         | PascalCase              | `UserRole`, `TaskStatus`    |
| Enum-like unions     | PascalCase values       | `'active' \| 'inactive'`    |
| DB query functions   | camelCase verb+noun     | `getUsers`, `createTask`    |
| Booleans             | `is`/`has`/`can` prefix | `isActive`, `hasPermission` |

## Imports

Order imports in this sequence, separated by blank lines:

```ts
// 1. React / framework
import { useState } from "react";

// 2. Third-party libraries

// 3. Internal modules (absolute imports)

// 4. Components

// 5. Types (type-only imports last)
```

Customize the grouping for your framework and path aliases.

## Type Definitions

Organize type files with section dividers:

```ts
// ============================================================
// User Types
// ============================================================

export interface User {
  id: string;
  name: string;
  status: "active" | "inactive";
  created_at: string;
  updated_at: string;
}

// Mutation types (paired with base type)
export interface UserInsert {
  name: string;
  status?: "active" | "inactive";
}

export interface UserUpdate {
  name?: string;
  status?: "active" | "inactive";
}
```

Always create paired Insert/Update types alongside base types.
