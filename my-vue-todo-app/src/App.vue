<script setup>
import { ref } from 'vue'

const todos = ref([
  'Learn Vue',
  'Build a To-Do App',
  'Push to GitHub'
])

// Add a new ref for the input's value
const newTodo = ref('')

// The function to add a new todo
function addTodo() {
  // Note: We must use .value inside the script
  if (newTodo.value.trim() === '') return

  todos.value.push(newTodo.value)
  newTodo.value = '' // Clear the input box
}
</script>

<template>
  <div>
    <h1>My Vue To-Do App</h1>
  </div>

  <input v-model="newTodo" type="text" placeholder="Add a new to-do...">
  <button @click="addTodo">Add</button>

  <ul>
    <li v-for="(todo, index) in todos" :key="index">
      {{ todo }}
    </li>
  </ul>
</template>

<style>
</style>
