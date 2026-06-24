# TodoApp Context

## Goal
Vue 3 todo component: todos toevoegen/verwijderen met LocalStorage persistence.

## Tech Stack
- Vue 3 + Composition API (`<script setup>`)
- TypeScript (strict mode)
- Vite (dev server + build)

## Architectuur
- Single File Components (`.vue`) met `<script setup lang="ts">`
- `useTodos` composable voor state + LocalStorage logica
- `ref`/`computed` voor reactieve state; geen Pinia (scope te klein)

## Key Rules
- Altijd `defineProps` en `defineEmits` met TypeScript types
- `interface Todo { id: number; text: string; done: boolean }`
- LocalStorage lezen/schrijven via `watchEffect` in de composable
- Geen `any`; strict TypeScript overal
- Componenten klein houden: presentatie los van logica
