# LLM Codebase Guardrails

This folder documents a lint-first way to steer LLM coding across frontend and backend projects.

The goal is not style policing. The goal is to make the repo reject common LLM mistakes automatically:

- oversized functions
- hidden async bugs
- casual `any`
- controller/business-logic mixing
- React hook misuse
- hard-to-review component nesting
- unexplained lint disables

Use these docs as a starting point when creating or tightening a project:

- [Shared LLM rules](./shared-llm-rules.md)
- [React Native guardrails](./react-native.md)
- [NestJS guardrails](./nestjs.md)
- [React web guardrails](./react.md)
- [React effects and Zustand policy](./react-effects-zustand.md)

## Recommended Project Contract

Every LLM coding task should end with:

```bash
npm run typecheck
npm run lint
npm run test
```

For UI-heavy changes, add the project-specific visual verification command or screenshot workflow.

## Source References

- NestJS controllers: https://docs.nestjs.com/controllers
- NestJS providers: https://docs.nestjs.com/providers
- NestJS validation: https://docs.nestjs.com/techniques/validation
- React hooks lint docs: https://react.dev/reference/eslint-plugin-react-hooks
- React useEffect docs: https://react.dev/reference/react/useEffect
- React You Might Not Need an Effect: https://react.dev/learn/you-might-not-need-an-effect
- Zustand selectors: https://zustand.docs.pmnd.rs/learn/guides/auto-generating-selectors
- Zustand create API: https://zustand.docs.pmnd.rs/reference/apis/create
- TypeScript ESLint typed linting: https://typescript-eslint.io/getting-started/typed-linting
- TypeScript ESLint configs: https://typescript-eslint.io/users/configs
- ESLint flat config: https://eslint.org/docs/latest/use/configure/configuration-files
- ESLint no-restricted-imports: https://eslint.org/docs/latest/rules/no-restricted-imports
- ESLint no-restricted-syntax: https://eslint.org/docs/latest/rules/no-restricted-syntax
- ESLint complexity: https://eslint.org/docs/latest/rules/complexity
- ESLint max-lines-per-function: https://eslint.org/docs/latest/rules/max-lines-per-function
- ESLint max-statements: https://eslint.org/docs/latest/rules/max-statements
