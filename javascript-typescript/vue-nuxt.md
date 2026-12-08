# Vue 3 & Nuxt — AI Coding Guide

> Load with [`typescript.md`](typescript.md).

## Vue 3
- Use the **Composition API with `<script setup lang="ts">`** in new code, unless the codebase uses the Options API. Don't mix styles within one component.
- Type props and emits: `defineProps<{ ... }>()`, `defineEmits<{ ... }>()`, `defineModel()` (Vue 3.4+).
- Use `ref` for primitives and `reactive` for objects (don't destructure a reactive object without `toRefs`). Use `computed` for derived state, never watchers that set state.
- Use `watch`/`watchEffect` only for side effects. Clean up in `onWatcherCleanup` / `onUnmounted`.
- Extract reusable logic into **composables** (`useCart()`).
- `v-for` always needs a stable `:key`. Don't put `v-if` and `v-for` on the same element.
- Avoid `v-html` with user content.
- State: Pinia (not Vuex in new code) when global state is needed.

## Nuxt 3/4
- Use `useFetch`/`useAsyncData` for SSR-safe data fetching (with a unique key) and `$fetch` in event handlers. Don't use raw `fetch` in `setup` for SSR data.
- Server routes go in `server/api/*`. Validate input (`readValidatedBody` + Zod) and check auth there.
- Use `useRuntimeConfig()` for config. Only `public` keys reach the client.
- Follow the auto-import and directory conventions (`components/`, `composables/`, `pages/`, `server/`, `middleware/`). Don't add manual imports that fight them unless the project does.
- Guard browser-only code with `onMounted`, `<ClientOnly>` or `import.meta.client`.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Options API mixed with `<script setup>` | One style |
| `watch` used to compute derived values | `computed` |
| Destructuring `reactive` (loses reactivity) | `toRefs` / `ref` |
| `fetch` in `setup` in Nuxt | `useFetch` / `useAsyncData` |
| Secrets in `runtimeConfig.public` | Private runtime config |
