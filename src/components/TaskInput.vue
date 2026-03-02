<template>
  <form class="task-input" @submit.prevent="addTask">
    <input
      v-model.trim="title"
      type="text"
      placeholder="What needs to be done?"
      :disabled="submitting"
    />
    <textarea
      v-model.trim="description"
      placeholder="Description (optional)"
      :disabled="submitting"
      rows="2"
    ></textarea>
    <div class="task-input-footer">
      <select v-model="priority" :disabled="submitting">
        <option value="low">Low</option>
        <option value="medium">Medium</option>
        <option value="high">High</option>
      </select>
      <button type="submit" :disabled="!title || submitting">
        {{ submitting ? 'Adding...' : 'Add' }}
      </button>
    </div>
    <p v-if="error" class="error">{{ error }}</p>
  </form>
</template>

<script>
import axios from 'axios';

const API_URL = process.env.VUE_APP_API_URL || '/api/tasks';

export default {
  name: 'TaskInput',
  data() {
    return {
      title: '',
      description: '',
      priority: 'medium',
      submitting: false,
      error: '',
    };
  },
  methods: {
    async addTask() {
      if (!this.title) return;

      this.submitting = true;
      this.error = '';

      try {
        await axios.post(API_URL, {
          title: this.title,
          description: this.description,
          priority: this.priority,
        });
        this.title = '';
        this.description = '';
        this.priority = 'medium';
        this.$emit('task-added');
      } catch (err) {
        this.error =
          (err.response && err.response.data && err.response.data.error) ||
          'Failed to add task';
      } finally {
        this.submitting = false;
      }
    },
  },
};
</script>

<style scoped>
.task-input {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 24px;
}

.task-input input {
  padding: 10px 14px;
  font-size: 15px;
  border: 2px solid #ddd;
  border-radius: 6px;
  outline: none;
  transition: border-color 0.2s;
}

.task-input input:focus {
  border-color: #4a90d9;
}

.task-input textarea {
  padding: 10px 14px;
  font-size: 14px;
  border: 2px solid #ddd;
  border-radius: 6px;
  outline: none;
  resize: vertical;
  font-family: inherit;
  transition: border-color 0.2s;
}

.task-input textarea:focus {
  border-color: #4a90d9;
}

.task-input-footer {
  display: flex;
  gap: 8px;
}

.task-input select {
  padding: 10px 12px;
  font-size: 14px;
  border: 2px solid #ddd;
  border-radius: 6px;
  outline: none;
  background: #fff;
  cursor: pointer;
}

.task-input select:focus {
  border-color: #4a90d9;
}

.task-input button {
  padding: 10px 20px;
  font-size: 15px;
  font-weight: 600;
  color: #fff;
  background-color: #4a90d9;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.task-input button:hover:not(:disabled) {
  background-color: #357abd;
}

.task-input button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.error {
  width: 100%;
  color: #e74c3c;
  font-size: 13px;
  margin-top: 2px;
}
</style>
