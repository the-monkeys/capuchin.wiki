# Frontend Best Practices

## 1. Abstracting the Fetch API
Never write raw `fetch("...")` chains directly inside React Component logic (`.tsx` views). Always encapsulate them securely inside `src/lib/api.ts` wrapping out headers dynamically.
```typescript
// IN pages/Todos.tsx
// CORRECT: 
addTodo(newItem)

// WRONG:
fetch("/api/user/todo", ...)
```

## 2. Custom Hooks
React state should largely exist in `src/hooks/` allowing view files (`Todos.tsx`) to remain lean UI representations. If you find a component declaring too many `useState` hooks, offload the computational state changes to a custom hook that returns variables uniformly.

## 3. Tailwind Design Standardization
- Make utilization of explicit tailwind structures (`grid-bg`, `text-[#6b7280]`) keeping UI consistent.
- For heavily reused items, create unified abstracted variants in `src/components/ui/` (e.g. `<Button />`, `<Input />`).

## 4. Component Encapsulation
Do not create complex conditional logic directly inside the JSX return blocks. De-couple logic streams optionally assigning fragments to constants prior to the return block.
