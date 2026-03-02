<template>
  <div id="app">
    <div class="container">
      <h1>To-Do List</h1>

      <TaskInput @task-added="fetchTasks" />

      <TaskList :tasks="tasks" :loading="loading" />
    </div>
  </div>
</template>

<script>
import axios from 'axios';
import TaskInput from './components/TaskInput.vue';
import TaskList from './components/TaskList.vue';

const API_URL = process.env.VUE_APP_API_URL || '/api/tasks';

export default {
  name: 'App',
  components: {
    TaskInput,
    TaskList,
  },
  data() {
    return {
      tasks: [],
      loading: false,
    };
  },
  created() {
    this.fetchTasks();
  },
  methods: {
    async fetchTasks() {
      this.loading = true;
      try {
        const { data } = await axios.get(API_URL);
        this.tasks = data;
      } catch (err) {
        console.error('Failed to fetch tasks:', err);
      } finally {
        this.loading = false;
      }
    },
  },
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f0f2f5;
  color: #333;
}

#app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding-top: 60px;
}

.container {
  width: 100%;
  max-width: 520px;
  padding: 0 16px;
}

h1 {
  text-align: center;
  margin-bottom: 24px;
  font-size: 28px;
  color: #1a1a2e;
}
</style>
