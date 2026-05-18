# NestJS Guardrails

NestJS should be the strictest stack in this set.

Controllers should be boring. They receive input, call a service or use case, and return the result. Nest's own docs separate controllers from providers/services, and that maps well to LLM steering: controllers should not grow business logic.

## Controller Limits

Use tight controller limits:

```js
{
  files: ['src/**/*.controller.ts'],
  rules: {
    complexity: ['error', { max: 2 }],
    'max-depth': ['error', 1],
    'max-lines-per-function': [
      'error',
      {
        max: 15,
        skipBlankLines: true,
        skipComments: true,
      },
    ],
    'max-params': ['error', 3],
    'max-statements': ['error', { max: 4 }],
  },
}
```

Expected controller style:

```ts
@Post()
async create(@Body() dto: CreateOrderDto): Promise<OrderResponseDto> {
  return this.ordersService.create(dto);
}
```

If a controller needs branching, mapping, database decisions, retries, external API calls, or manual validation orchestration, move that work to a service, use case, pipe, guard, interceptor, or mapper.

## Service and Use-Case Limits

```js
{
  files: ['src/**/*.service.ts', 'src/**/*.use-case.ts'],
  rules: {
    complexity: ['error', { max: 5 }],
    'max-depth': ['error', 3],
    'max-lines-per-function': [
      'error',
      {
        max: 45,
        skipBlankLines: true,
        skipComments: true,
      },
    ],
    'max-params': ['error', 4],
    'max-statements': ['error', { max: 12 }],
  },
}
```

## Repository, Adapter, and Mapper Limits

```js
{
  files: [
    'src/**/*.repository.ts',
    'src/**/*.adapter.ts',
    'src/**/*.mapper.ts',
  ],
  rules: {
    complexity: ['error', { max: 4 }],
    'max-depth': ['error', 2],
    'max-lines-per-function': [
      'error',
      {
        max: 35,
        skipBlankLines: true,
        skipComments: true,
      },
    ],
    'max-statements': ['error', { max: 10 }],
  },
}
```

## Backend TypeScript Rules

Use the stricter version of the shared TypeScript rules:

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
  '@typescript-eslint/no-unsafe-assignment': 'error',
  '@typescript-eslint/no-unsafe-call': 'error',
  '@typescript-eslint/no-unsafe-member-access': 'error',
  '@typescript-eslint/no-unsafe-return': 'error',
  '@typescript-eslint/only-throw-error': 'error',
  '@typescript-eslint/require-await': 'error',
  '@typescript-eslint/return-await': ['error', 'in-try-catch'],
  '@typescript-eslint/strict-boolean-expressions': 'error',
  '@typescript-eslint/switch-exhaustiveness-check': 'error',
}
```

## Suggested Module Boundary Rules

Use imports to protect architecture:

```js
rules: {
  'no-restricted-imports': [
    'error',
    {
      patterns: [
        {
          group: ['../*'],
          message:
            'Avoid cross-layer relative imports. Use module exports or path aliases.',
        },
      ],
    },
  ],
}
```

For larger Nest projects, consider a dedicated architecture linter later, but start with simple import boundaries and folder conventions.

## Validation and DTO Rules

LLM instruction:

```md
NestJS backend rules:
- Controllers must stay thin.
- Put request shape in DTOs.
- Use ValidationPipe or explicit parsing pipes for incoming request data.
- Keep business rules in services or use cases.
- Keep persistence details inside repositories or adapters.
- Never return raw ORM entities from controllers unless the project explicitly allows it.
- Add mapper functions for response DTOs when output shape differs from domain shape.
```

## Test Overrides

Tests need flexibility, but async safety should stay strict.

```js
{
  files: ['**/*.spec.ts', '**/*.test.ts'],
  rules: {
    '@typescript-eslint/no-explicit-any': 'off',
    '@typescript-eslint/no-unsafe-assignment': 'off',
    '@typescript-eslint/no-unsafe-member-access': 'off',
    '@typescript-eslint/no-floating-promises': 'error',
    '@typescript-eslint/no-misused-promises': 'error',
    'max-lines-per-function': 'off',
    'max-statements': 'off',
  },
}
```

## Verification Contract

```bash
npm run typecheck
npm run lint
npm run test
```

For API behavior changes, add the relevant e2e command:

```bash
npm run test:e2e
```

