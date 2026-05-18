# React Effects and Zustand Policy

This guide turns React's "you might not need an Effect" guidance into enforceable repo rules.

The goal is to stop LLMs from using `useEffect` as a default escape hatch and to make Zustand usage intentional instead of becoming a dumping ground for every piece of state.

## Decision Table

Use this before writing state or effects:

| Question | Preferred choice |
| --- | --- |
| Can it be computed from props or state? | Plain `const`, derived function, or `useMemo` only when expensive |
| Does it happen because of a click, input, submit, or route action? | Event handler or action function |
| Does it synchronize with DOM, browser APIs, timers, analytics, subscriptions, or third-party widgets? | Approved effect hook |
| Is it server data or cache? | Query/router/server data layer, not Zustand |
| Is it shared client UI or app state across components/screens? | Zustand |
| Is it local to one component? | Local state |
| Is it part of a form currently being edited? | Local form state or form library |
| Should it be represented in the URL? | Router/search params |

## Effect Policy

Direct `useEffect` should be banned in application code.

Allowed effect use cases:

- browser APIs such as `ResizeObserver`, `IntersectionObserver`, `matchMedia`, `localStorage`, or document title updates
- subscriptions and sockets
- timers and intervals
- analytics or logging that must happen after render
- imperative third-party widgets
- integration with non-React systems

Disallowed effect use cases:

- deriving state from props or other state
- copying props into local state
- responding to a user event that could be handled in the event handler
- resetting state after every render change when a `key`, reducer, or explicit action would be clearer
- transforming fetched data when it can be selected or mapped during render
- coordinating ordinary client state that belongs in a store action

## Approved Effect Wrapper

Create one wrapper for external synchronization.

```ts
// src/shared/effects/useExternalEffect.ts
import { useEffect, type DependencyList, type EffectCallback } from 'react';

type ExternalEffectReason =
  | 'browser-api'
  | 'subscription'
  | 'timer'
  | 'analytics'
  | 'third-party-widget';

export function useExternalEffect(
  effect: EffectCallback,
  deps: DependencyList,
  reason: ExternalEffectReason,
): void {
  useEffect(effect, deps);
}
```

The `reason` argument makes the author explain why the effect exists. It also gives reviewers and LLMs a narrow vocabulary for legitimate effects.

For layout measurement, create a separate wrapper instead of allowing raw `useLayoutEffect` everywhere:

```ts
// src/shared/effects/useLayoutExternalEffect.ts
import {
  useLayoutEffect,
  type DependencyList,
  type EffectCallback,
} from 'react';

type LayoutEffectReason = 'layout-measurement' | 'imperative-layout-sync';

export function useLayoutExternalEffect(
  effect: EffectCallback,
  deps: DependencyList,
  reason: LayoutEffectReason,
): void {
  useLayoutEffect(effect, deps);
}
```

## ESLint: Ban Direct Effects

Use this in flat config. Merge these rules with any existing `no-restricted-imports` or `no-restricted-syntax` entries instead of defining duplicate rule keys.

```js
{
  files: ['src/**/*.{ts,tsx}'],
  ignores: [
    'src/shared/effects/**/*.{ts,tsx}',
    'src/**/*.test.{ts,tsx}',
    'src/**/*.spec.{ts,tsx}',
  ],
  rules: {
    'no-restricted-imports': [
      'error',
      {
        paths: [
          {
            name: 'react',
            importNames: ['useEffect', 'useLayoutEffect'],
            message:
              'Do not use useEffect directly. Use an approved external-sync hook or move logic to render, event handlers, or Zustand actions.',
          },
        ],
      },
    ],
    'no-restricted-syntax': [
      'error',
      {
        selector:
          "CallExpression[callee.type='MemberExpression'][callee.object.name='React'][callee.property.name=/^(useEffect|useLayoutEffect)$/]",
        message:
          'Do not call React.useEffect or React.useLayoutEffect directly. Use an approved external-sync hook.',
      },
    ],
  },
}
```

Tell the hooks lint rule to treat the approved wrappers as effects:

```js
{
  settings: {
    'react-hooks': {
      additionalEffectHooks:
        '(useExternalEffect|useLayoutExternalEffect)',
    },
  },
  rules: {
    'react-hooks/exhaustive-deps': 'error',
    'react-hooks/no-deriving-state-in-effects': 'error',
    'react-hooks/set-state-in-effect': 'error',
  },
}
```

## Zustand Policy

Use Zustand for shared client state that is not server cache.

Good Zustand use cases:

- active workspace, selected organization, selected entity, or current UI scope
- drawers, modals, panels, command menu state, and global UI state
- multi-step wizard state that spans routes or screens
- app preferences such as theme, density, sidebar mode, or persisted user settings
- optimistic local workflow state before it becomes server state
- cross-component state where prop drilling would obscure ownership

Avoid Zustand for:

- server data, server cache, pagination cache, or API response storage
- simple local component state
- local form fields while the user is typing
- values that can be derived from existing props or state
- URL state such as filters that must be shareable or bookmarkable
- one-off flags that disappear when a component unmounts

## Store Shape

Prefer typed stores with state and actions together.

```ts
import { create } from 'zustand';

type SidebarState = {
  isOpen: boolean;
  open: () => void;
  close: () => void;
  toggle: () => void;
};

export const useSidebarStore = create<SidebarState>()((set) => ({
  isOpen: false,
  open: () => set({ isOpen: true }),
  close: () => set({ isOpen: false }),
  toggle: () => set((state) => ({ isOpen: !state.isOpen })),
}));
```

Always select the slice you need:

```ts
const isOpen = useSidebarStore((state) => state.isOpen);
const toggle = useSidebarStore((state) => state.toggle);
```

Avoid whole-store subscriptions:

```ts
// Avoid
const sidebar = useSidebarStore();

// Prefer
const isOpen = useSidebarStore((state) => state.isOpen);
```

## ESLint: Restrict Store Creation

Only create stores in dedicated store files.

```js
{
  files: ['src/**/*.{ts,tsx}'],
  ignores: [
    'src/**/stores/**/*.{ts,tsx}',
    'src/**/store/**/*.{ts,tsx}',
    'src/**/*.store.ts',
  ],
  rules: {
    'no-restricted-imports': [
      'error',
      {
        paths: [
          {
            name: 'zustand',
            importNames: ['create', 'createStore'],
            message:
              'Create Zustand stores only in dedicated store files. Components should import typed store hooks/selectors.',
          },
        ],
      },
    ],
  },
}
```

## ESLint: Require Selectors

Ban whole-store subscriptions in components:

```js
{
  files: ['src/**/*.{ts,tsx}'],
  rules: {
    'no-restricted-syntax': [
      'error',
      {
        selector:
          'CallExpression[callee.name=/^use[A-Z].*Store$/][arguments.length=0]',
        message:
          'Do not subscribe to the entire Zustand store. Use a selector.',
      },
      {
        selector:
          "CallExpression[callee.type='MemberExpression'][callee.object.name=/^use[A-Z].*Store$/][callee.property.name='getState']",
        message:
          'Avoid store.getState() in components. Use selectors or store actions.',
      },
    ],
  },
}
```

## Combined ESLint Snippet

In real flat config, multiple matching config objects that define the same rule key can override each other. If you enforce both effect and Zustand rules, prefer a combined setup like this:

```js
const reactEffectImportRestriction = {
  name: 'react',
  importNames: ['useEffect', 'useLayoutEffect'],
  message:
    'Do not use useEffect directly. Use an approved external-sync hook or move logic to render, event handlers, or Zustand actions.',
};

const zustandCreateRestriction = {
  name: 'zustand',
  importNames: ['create', 'createStore'],
  message:
    'Create Zustand stores only in dedicated store files. Components should import typed store hooks/selectors.',
};

const directEffectCallRestriction = {
  selector:
    "CallExpression[callee.type='MemberExpression'][callee.object.name='React'][callee.property.name=/^(useEffect|useLayoutEffect)$/]",
  message:
    'Do not call React.useEffect or React.useLayoutEffect directly. Use an approved external-sync hook.',
};

const wholeStoreSubscriptionRestriction = {
  selector:
    'CallExpression[callee.name=/^use[A-Z].*Store$/][arguments.length=0]',
  message: 'Do not subscribe to the entire Zustand store. Use a selector.',
};

const componentGetStateRestriction = {
  selector:
    "CallExpression[callee.type='MemberExpression'][callee.object.name=/^use[A-Z].*Store$/][callee.property.name='getState']",
  message: 'Avoid store.getState() in components. Use selectors or store actions.',
};

export default [
  {
    files: ['src/**/*.{ts,tsx}'],
    ignores: ['src/**/*.test.{ts,tsx}', 'src/**/*.spec.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [reactEffectImportRestriction, zustandCreateRestriction],
        },
      ],
      'no-restricted-syntax': [
        'error',
        directEffectCallRestriction,
        wholeStoreSubscriptionRestriction,
        componentGetStateRestriction,
      ],
    },
  },
  {
    files: ['src/shared/effects/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [zustandCreateRestriction],
        },
      ],
      'no-restricted-syntax': [
        'error',
        wholeStoreSubscriptionRestriction,
        componentGetStateRestriction,
      ],
    },
  },
  {
    files: [
      'src/**/stores/**/*.{ts,tsx}',
      'src/**/store/**/*.{ts,tsx}',
      'src/**/*.store.ts',
    ],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [reactEffectImportRestriction],
        },
      ],
      'no-restricted-syntax': [
        'error',
        directEffectCallRestriction,
        wholeStoreSubscriptionRestriction,
        componentGetStateRestriction,
      ],
    },
  },
];
```

## LLM Instruction Snippet

Add this to `AGENTS.md`, `CLAUDE.md`, or repo instructions:

```md
React effects and Zustand policy:
- Do not import or call `useEffect` or `useLayoutEffect` directly in app code.
- Use `useExternalEffect` only for external systems: browser APIs, subscriptions, timers, analytics, or third-party widgets.
- Do not use effects for derived state, event handling, prop-to-state syncing, or ordinary client state coordination.
- Use Zustand only for shared client UI/app state that crosses component or route boundaries.
- Do not put server cache, local input state, derived values, or URL state in Zustand.
- Always read Zustand with selectors. Do not subscribe to the whole store.
- Create Zustand stores only in dedicated store files.
```

## Review Checklist

Before approving a React change:

- Any effect has an external-system reason.
- No effect copies props/state into another state variable.
- Event-driven behavior lives in an event handler or store action.
- Shared client state has a clear owner.
- Zustand stores expose actions, not random setter usage throughout components.
- Components select only the Zustand slices they need.
- Server data remains in the server/query/router data layer.

## Source References

- React `useEffect`: https://react.dev/reference/react/useEffect
- React You Might Not Need an Effect: https://react.dev/learn/you-might-not-need-an-effect
- React Hooks lint rules: https://react.dev/reference/eslint-plugin-react-hooks
- React exhaustive deps custom effect hooks: https://react.dev/reference/eslint-plugin-react-hooks/lints/exhaustive-deps
- Zustand create API: https://zustand.docs.pmnd.rs/reference/apis/create
- Zustand selectors: https://zustand.docs.pmnd.rs/learn/guides/auto-generating-selectors
- ESLint no-restricted-imports: https://eslint.org/docs/latest/rules/no-restricted-imports
- ESLint no-restricted-syntax: https://eslint.org/docs/latest/rules/no-restricted-syntax
