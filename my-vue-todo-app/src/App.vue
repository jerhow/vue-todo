<script setup>
import { ref } from 'vue';

const todos = ref([
  'Learn Vue',
  'Build a To-Do App',
  'Push to GitHub'
]);
</script>

<template>
  <div>
    <h1>My Vue To-Do App</h1>
  </div>

  <ul>
    <li v-for="(todo, index) in todos" :key="index">
      {{ todo }}
    </li>
  </ul>
</template>

<style>
</style>
