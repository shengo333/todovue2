<template>
  <div class="task-list">
    <p v-if="loading" class="status">Loading tasks...</p>

    <p v-else-if="tasks.length === 0" class="status">
      No tasks yet. Add one above!
    </p>

    <ul v-else>
      <li v-for="task in tasks" :key="task._id" class="task-item">
        <span class="task-title">{{ task.title }}</span>
        <span class="task-date">{{ formatDate(task.createdAt) }}</span>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'TaskList',
  props: {
    tasks: {
      type: Array,
      required: true,
    },
    loading: {
      type: Boolean,
      default: false,
    },
  },
  methods: {
    formatDate(dateStr) {
      const d = new Date(dateStr);
      return d.toLocaleDateString(undefined, {
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
      });
    },
  },
};
</script>

<style scoped>
.task-list ul {
  list-style: none;
}

.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  margin-bottom: 8px;
  background: #fff;
  border-radius: 6px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  transition: transform 0.15s;
}

.task-item:hover {
  transform: translateY(-1px);
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.12);
}

.task-title {
  font-size: 15px;
  word-break: break-word;
  flex: 1;
  margin-right: 12px;
}

.task-date {
  font-size: 12px;
  color: #999;
  white-space: nowrap;
}

.status {
  text-align: center;
  color: #888;
  padding: 24px 0;
  font-size: 15px;
}
</style>
