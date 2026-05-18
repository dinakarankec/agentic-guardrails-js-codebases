# React Native Guardrails

React Native needs strictness, but some backend rules become noisy because components naturally combine state, rendering, styles, and platform behavior.

The best React Native lint setup should steer the LLM toward:

- small components
- shallow JSX
- safe hooks
- stable props and context values
- no unexplained lint disables
- no broad `any`

## Recommended Function Limits

```js
rules: {
  complexity: ['error', { max: 5 }],
  'max-depth': ['error', 3],
  'max-lines-per-function': [
    'error',
    {
      max: 100,
      skipBlankLines: true,
      skipComments: true,
    },
  ],
  'max-params': ['error', 4],
  'no-nested-ternary': 'error',
}
```

This is intentionally looser than backend controller code. Screens often include rendering branches, platform-specific checks, and local event handlers.

## React Native Specific Rules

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
  'react/jsx-max-depth': ['error', { max: 5 }],
  'react/jsx-no-constructed-context-values': 'error',
  'react/jsx-no-useless-fragment': 'error',
  'react/no-array-index-key': 'error',
  'react/no-unstable-nested-components': 'error',
}
```

## TypeScript Rules

Use these as errors:

```js
rules: {
  '@typescript-eslint/await-thenable': 'error',
  '@typescript-eslint/ban-ts-comment': 'error',
  '@typescript-eslint/consistent-type-imports': 'error',
  '@typescript-eslint/no-explicit-any': 'error',
  '@typescript-eslint/no-non-null-assertion': 'error',
  '@typescript-eslint/return-await': ['error', 'in-try-catch'],
  '@typescript-eslint/switch-exhaustiveness-check': 'error',
}
```

For React Native, these can be introduced later if they create too much migration noise:

```js
rules: {
  '@typescript-eslint/no-floating-promises': 'error',
  '@typescript-eslint/no-misused-promises': 'error',
  '@typescript-eslint/no-require-imports': 'error',
  '@typescript-eslint/require-await': 'error',
}
```

## Local Custom Rule Worth Keeping

If a project has a local rule like `local/max-component-local-state`, keep it.

```js
rules: {
  'local/max-component-local-state': ['error', { max: 3 }],
}
```

This is especially useful for LLM output because it pushes complex screens toward extracted hooks, reducers, or child components.

## Verification Contract

For isolated React Native work:

```bash
npm exec tsc -- --noEmit
npm exec eslint -- <touched-files>
```

For asset work, add the relevant asset validation. Example:

```bash
xmllint --noout path/to/file.svg
```

