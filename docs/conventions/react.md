# React Conventions

Standards for React projects. Copy relevant sections into module READMEs.

## Components

- One exported component per file. Collocated internal helpers are fine.
- Use `function` declarations for components, not arrow functions.
- Props interface defined above the component, exported if used elsewhere.
- Destructure props in the function signature with defaults inline.

```tsx
interface StatsCardProps {
  title: string
  value: number | string
  icon?: React.ReactNode
  trend?: number
}

export function StatsCard({ title, value, icon, trend }: StatsCardProps) {
  return (...)
}
```

## Hooks

- Extract reusable logic into custom hooks.
- Always prefix with `use`.
- Return objects (not arrays) when returning multiple values.

## State

- Use `useState` for local component state.
- Use server-side data loading patterns for fetched data (not client-side fetching on mount).
- Never store derived data in state — compute it inline or with `useMemo`.

## File Organization

- **Component**: when reused in 2+ places, or exceeds ~100 lines of JSX.
- **Type**: add to the existing domain type file. Only create a new file for a new domain.
- **Query/service**: add to the existing domain query file. New file only for a new domain.
- **Route/page**: one file per URL path.
- **Utility**: add to existing utils file. New file only for a genuinely distinct concern.
