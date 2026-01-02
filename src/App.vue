<template>
  <div class="todo-app">
    <header>
      <h1>Vue 3 Todo List</h1>
      <p class="subtitle">Learning Vue 3</p>
    </header>

    <main class="main-content">
      <div class="add-todo-section">
        <form @submit.prevent="addTodo" class="todo-form">
          <input
            type="text"
            placeholder="What needs to be done?"
            v-model="newTodoText"
            class="todo-input"
            autofocus
          />
          <button type="sumbit" :class="{ disabled: !newTodoText }" class="add-button">
            Add Todo
          </button>
        </form>
      </div>

      <div class="filter-section">
        <button
          class="filter-button"
          :class="{ active: selectFilter == 'all' }"
          @click="setFilter('all')"
        >
          All ({{ todos.length }})
        </button>
        <button
          class="filter-button"
          :class="{ active: selectFilter == 'active' }"
          @click="setFilter('active')"
        >
          Active ({{ activeTodoCount }})
        </button>
        <button
          class="filter-button"
          :class="{ active: selectFilter == 'completed' }"
          @click="setFilter('completed')"
        >
          Completed ({{ todos.length - activeTodoCount }})
        </button>
      </div>

      <div class="todo-list-section">
        <ul v-if="filterTodos.length > 0" class="todo-list">
          <li
            v-for="todo in filterTodos"
            :key="todo.id"
            class="todo-item"
            :class="{ completed: todo.completed }"
          >
            <input
              type="checkbox"
              :checked="todo.completed"
              @change="toggleTodo(todo.id)"
              class="todo-checkbox"
            />
            <span class="todo-text">{{ todo.text }}</span>
            <button class="delete-button" @click="deleteTodo(todo.id)">×</button>
          </li>
        </ul>
        <p v-else class="empty-message">
          <span v-if="selectFilter === 'all'">No todos yet. Add one above!</span>
          <span v-if="selectFilter === 'active'">No active todos. Great job! 🎉</span>
          <span v-else>No completed todos yet.</span>
        </p>
      </div>

      <div class="stats-section">
        <p class="stats">
          <strong>{{ activeTodoCount }}</strong> of <strong>{{ todos.length }}</strong> todos
          remaining
        </p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue'

const todos = ref([])

const newTodoText = ref('')

let nextId = 0

function addTodo() {
  todos.value.push({
    id: nextId++,
    text: newTodoText.value,
    completed: false,
  })
  newTodoText.value = ''
}

const activeTodoCount = computed(() => {
  return todos.value.filter((todo) => !todo.completed).length
})

const selectFilter = ref('all')
function setFilter(newFilter) {
  selectFilter.value = newFilter
}

const filterTodos = computed(() => {
  if (selectFilter.value == 'active') {
    return todos.value.filter((todo) => !todo.completed)
  }
  if (selectFilter.value == 'completed') {
    return todos.value.filter((todo) => todo.completed)
  }

  return todos.value
})

function toggleTodo(id) {
  const todo = todos.value.find((todo) => todo.id === id)

  todo.completed = !todo.completed
}

function deleteTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

watch(activeTodoCount, (newCount) => {
  if (newCount === 0 && todos.value.length > 0) {
    alert('🎉 All todos completed!')
  }
})
</script>

<style scoped>
.todo-app {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

header {
  text-align: center;
  margin-bottom: 2rem;
}

header h1 {
  color: #2c3e50;
  margin: 0 0 0.5rem 0;
  font-size: 2.5rem;
}

.subtitle {
  color: #7f8c8d;
  margin: 0;
  font-size: 1rem;
}

.main-content {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  padding: 1.5rem;
}

.add-todo-section {
  margin-bottom: 1.5rem;
}

.todo-form {
  display: flex;
  gap: 0.5rem;
}

.todo-input {
  flex: 1;
  padding: 0.75rem 1rem;
  border: 2px solid #e1e8ed;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

.todo-input:focus {
  outline: none;
  border-color: #42b983;
}

.add-button {
  padding: 0.75rem 1.5rem;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.add-button:hover {
  background: #35a372;
}

.add-button.disabled {
  pointer-events: none;
  opacity: 0.7;
}

.filter-section {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e1e8ed;
}

.filter-button {
  flex: 1;
  padding: 0.5rem 1rem;
  background: #f8f9fa;
  border: 2px solid #e1e8ed;
  border-radius: 6px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.2s;
}

.filter-button:hover {
  background: #e9ecef;
  border-color: #42b983;
}

.filter-button.active {
  background: #42b983;
  color: white;
  border-color: #42b983;
}

.todo-list-section {
  margin-bottom: 1.5rem;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  margin-bottom: 0.5rem;
  background: #f8f9fa;
  border-radius: 6px;
  transition: all 0.2s;
}

.todo-item:hover {
  background: #e9ecef;
}

.todo-item.completed {
  opacity: 0.6;
}

.todo-checkbox {
  width: 1.25rem;
  height: 1.25rem;
  cursor: pointer;
  accent-color: #42b983;
}

.todo-text {
  flex: 1;
  font-size: 1rem;
  color: #2c3e50;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #7f8c8d;
}

.delete-button {
  width: 2rem;
  height: 2rem;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 50%;
  font-size: 1.5rem;
  line-height: 1;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.delete-button:hover {
  background: #c0392b;
  transform: scale(1.1);
}

.stats-section {
  padding-top: 1rem;
  border-top: 1px solid #e1e8ed;
  text-align: center;
}

.stats {
  color: #7f8c8d;
  margin: 0;
  font-size: 0.9rem;
}

.stats strong {
  color: #2c3e50;
}

.empty-message {
  text-align: center;
  color: #7f8c8d;
  padding: 2rem;
  font-style: italic;
}
</style>
