# TodoApp Tasks

## 1. Types
🔲 Definieer `Todo` interface in `src/types/todo.ts` (`id`, `text`, `done`)
🔲 Voeg `TodoId` type alias toe (`number`) en exporteer beide

## 2. Composable — state
🔲 Maak `src/composables/useTodos.ts` met `ref<Todo[]>` geladen vanuit LocalStorage
🔲 Schrijf `loadFromStorage(): Todo[]` — parse JSON, val terug op `[]` bij fout

## 3. Composable — methods
🔲 Implementeer `addTodo(text: string): void` — guard op lege string, push nieuw object
🔲 Implementeer `removeTodo(id: TodoId): void` — filter op id
🔲 Implementeer `toggleTodo(id: TodoId): void` — flip `done` boolean
🔲 Voeg `watchEffect` toe die `todos` naar LocalStorage schrijft bij elke wijziging

## 4. Component — structuur
🔲 Maak `src/components/TodoInput.vue` met `<input>` + knop, emit `add` event met string
🔲 Maak `src/components/TodoItem.vue` — props: `todo: Todo`, emits: `remove`, `toggle`
🔲 Maak `src/components/TodoList.vue` — gebruikt `useTodos`, rendert `TodoItem` per todo

## 5. Component — template & stijl
🔲 Voeg `v-model` toe aan input in `TodoInput.vue`, reset na submit
🔲 Voeg doorhaalstijl toe op `TodoItem` wanneer `todo.done === true`
🔲 Voeg lege-staat melding toe in `TodoList.vue` wanneer `todos.length === 0`

## 6. Integratie
🔲 Monteer `TodoList.vue` in `App.vue`, verwijder Vite boilerplate
🔲 Verifieer LocalStorage persistence: voeg todo toe, herlaad pagina, check of data blijft
