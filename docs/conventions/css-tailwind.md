# CSS / Tailwind CSS Conventions

Standards for styling with Tailwind CSS. Copy relevant sections into module READMEs.

## General Approach

- Utility-first: use Tailwind classes directly in markup. No custom CSS unless defining theme variables.
- Use a class merging utility (e.g., `cn()`) for conditional classes.
- Responsive: mobile-first (`sm:`, `md:`, `lg:`).
- Dark mode: use semantic CSS variables (e.g., `bg-background`, `text-foreground`), not manual `dark:` prefixes.
- Spacing: prefer Tailwind's scale (`p-4`, `gap-6`, `mb-8`). Avoid arbitrary values.

```tsx
import { cn } from "@/lib/utils/cn";

<div
  className={cn(
    "rounded-lg border p-4",
    isActive && "border-primary bg-primary/5",
    className,
  )}
/>;
```

## Component Libraries

When using shadcn/ui or similar:

- Import from `@/components/ui/`.
- Use the component API as designed — don't override internal styles.
- Add new components via the CLI (e.g., `npx shadcn@latest add <component>`).

## Icons

- Use a single icon library consistently (e.g., `lucide-react`).
- Size with `className="h-4 w-4"` (not the `size` prop).
- Import individual icons, not the entire library.
