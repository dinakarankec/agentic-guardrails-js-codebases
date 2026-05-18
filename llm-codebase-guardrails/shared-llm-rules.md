# Shared LLM Rules

These rules should exist in every TypeScript project, regardless of stack.

## Philosophy

LLMs usually fail in predictable ways:

- they write long functions instead of extracting names
- they skip edge-case handling around async work
- they introduce `any` when the shape is unclear
- they disable lint rules without explaining why
- they mix layers because the first working code path is nearby

Lint should block those failures early.

## Shared ESLint Rules

Use these as the common baseline:

```js
rules: {
  complexity: ['error', { max: 6 }],
  eqeqeq: ['error', 'allow-null'],
  'max-depth': ['error', 3],
  'max-lines-per-function': [
    'error',
    {
      max: 60,
      skipBlankLines: true,
      skipComments: true,
    },
  ],
  'max-params': ['error', 4],
  'max-statements': ['error', { max: 15 }],
  'no-nested-ternary': 'error',
  'no-param-reassign': [
    'error',
    {
      props: true,
      ignorePropertyModificationsFor: ['draft'],
    },
  ],
  'no-var': 'error',
  'object-shorthand': 'error',
  'prefer-const': 'error',
},
```

## Shared TypeScript Rules

Use type-aware linting. Prefer `strictTypeChecked` for new projects and `recommendedTypeChecked` for existing repos that need gradual adoption.

```js
rules: {
  '@typescript-eslint/await-thenable': 'error',
  '@typescript-eslint/ban-ts-comment': 'error',
  '@typescript-eslint/consistent-type-imports': 'error',
  '@typescript-eslint/no-explicit-any': 'error',
  '@typescript-eslint/no-floating-promises': 'error',
  '@typescript-eslint/no-misused-promises': 'error',
  '@typescript-eslint/no-non-null-assertion': 'error',
  '@typescript-eslint/no-require-imports': 'error',
  '@typescript-eslint/only-throw-error': 'error',
  '@typescript-eslint/require-await': 'error',
  '@typescript-eslint/return-await': ['error', 'in-try-catch'],
  '@typescript-eslint/switch-exhaustiveness-check': 'error',
},
```

For the strictest backend or shared-library projects, also consider:

```js
rules: {
  '@typescript-eslint/no-unsafe-assignment': 'error',
  '@typescript-eslint/no-unsafe-call': 'error',
  '@typescript-eslint/no-unsafe-member-access': 'error',
  '@typescript-eslint/no-unsafe-return': 'error',
  '@typescript-eslint/strict-boolean-expressions': 'error',
},
```

## Make Disables Expensive

The LLM should not silence rules casually.

```js
{
  linterOptions: {
    reportUnusedDisableDirectives: 'error',
    reportUnusedInlineConfigs: 'error',
  },
  rules: {
    'eslint-comments/no-restricted-disable': [
      'error',
      '@typescript-eslint/no-floating-promises',
      '@typescript-eslint/no-misused-promises',
      '@typescript-eslint/no-explicit-any',
      '@typescript-eslint/no-unsafe-assignment',
      '@typescript-eslint/no-unsafe-member-access',
      'complexity',
      'max-lines-per-function',
      'max-statements',
    ],
    'eslint-comments/require-description': 'error',
  },
}
```

## LLM Instruction Snippet

Put this in `AGENTS.md`, `CLAUDE.md`, or the repo instructions:

```md
Before finishing:
- Keep changes small and local to the requested behavior.
- Do not use `any` unless the boundary is genuinely unknown and documented.
- Do not leave floating promises.
- Do not disable ESLint rules without a specific explanation.
- Extract named helpers instead of growing large functions.
- Preserve the existing project architecture and module boundaries.
- Run typecheck, lint, and relevant tests before saying the task is complete.
```

