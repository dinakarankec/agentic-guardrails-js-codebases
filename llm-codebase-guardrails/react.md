# React Web Guardrails

React web should sit between React Native and NestJS in strictness.

The main LLM risks are:

- components that become too large
- hooks used incorrectly
- effects doing business logic
- event handlers with too much branching
- unnecessary local state
- unstable context values or props
- missing accessibility basics

React's current docs recommend using `eslint-plugin-react-hooks`; newer compiler diagnostics are also surfaced through that plugin.

For stricter app-wide rules around avoiding direct `useEffect` and using Zustand only for the right state, see [React effects and Zustand policy](./react-effects-zustand.md).

## Component Limits

```js
{
  files: ['src/**/*.{tsx,jsx}'],
  rules: {
    complexity: ['error', { max: 5 }],
    'max-depth': ['error', 3],
    'max-lines-per-function': [
      'error',
      {
        max: 80,
        skipBlankLines: true,
        skipComments: true,
      },
    ],
    'max-params': ['error', 4],
    'max-statements': ['error', { max: 18 }],
    'no-nested-ternary': 'error',
    'react/jsx-max-depth': ['error', { max: 5 }],
  },
}
```

Use a lower limit for leaf components if the project is new:

```js
{
  files: ['src/components/**/*.{tsx,jsx}'],
  rules: {
    'max-lines-per-function': [
      'error',
      {
        max: 60,
        skipBlankLines: true,
        skipComments: true,
      },
    ],
    'max-statements': ['error', { max: 12 }],
  },
}
```

## React Hooks Rules

```js
rules: {
  'react-hooks/exhaustive-deps': 'error',
  'react-hooks/immutability': 'error',
  'react-hooks/no-deriving-state-in-effects': 'error',
  'react-hooks/purity': 'error',
  'react-hooks/refs': 'error',
  'react-hooks/rules-of-hooks': 'error',
  'react-hooks/set-state-in-effect': 'error',
  'react-hooks/set-state-in-render': 'error',
  'react-hooks/static-components': 'error',
  'react/jsx-no-constructed-context-values': 'error',
  'react/jsx-no-useless-fragment': 'error',
  'react/no-array-index-key': 'error',
  'react/no-unstable-nested-components': 'error',
}
```

## Recommended React Web Additions

For React web, add accessibility linting:

```js
rules: {
  'jsx-a11y/alt-text': 'error',
  'jsx-a11y/anchor-is-valid': 'error',
  'jsx-a11y/click-events-have-key-events': 'error',
  'jsx-a11y/no-static-element-interactions': 'error',
}
```

If the project uses Next.js, prefer the official Next ESLint setup and layer these rules on top instead of replacing it.

## TypeScript Rules

Use the shared TypeScript rules:

```js
rules: {
  '@typescript-eslint/await-thenable': 'error',
  '@typescript-eslint/ban-ts-comment': 'error',
  '@typescript-eslint/consistent-type-imports': 'error',
  '@typescript-eslint/no-explicit-any': 'error',
  '@typescript-eslint/no-floating-promises': 'error',
  '@typescript-eslint/no-misused-promises': 'error',
  '@typescript-eslint/no-non-null-assertion': 'error',
  '@typescript-eslint/return-await': ['error', 'in-try-catch'],
  '@typescript-eslint/switch-exhaustiveness-check': 'error',
}
```

## LLM Instruction Snippet

```md
React web rules:
- Keep components focused on rendering and interaction wiring.
- Extract data fetching, mutation logic, and complex derived state into hooks.
- Do not suppress hook dependency rules.
- Do not use direct `useEffect`; use an approved external-sync hook.
- Use Zustand for shared client state, not local input state or server cache.
- Do not introduce state for values that can be derived during render.
- Keep context values stable.
- Add accessible names, labels, alt text, and keyboard behavior for interactive UI.
- Verify with typecheck, lint, tests, and a browser screenshot for visible UI changes.
```

## Verification Contract

```bash
npm run typecheck
npm run lint
npm run test
```

For visible UI changes, also run the app and verify in a browser.
