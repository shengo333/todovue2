<template>
  <div class="task-list">
    <p v-if="loading" class="status">Loading tasks...</p>

    <p v-else-if="tasks.length === 0" class="status">
      No tasks yet. Add one above!
    </p>

    <ul v-else>
      <li v-for="task in tasks" :key="task._id" class="task-item">
        <div class="task-content">
          <div class="task-header">
            <span class="task-title">{{ task.title }}</span>
            <span
              class="task-priority"
              :class="'priority-' + (task.priority || 'medium')"
            >
              {{ task.priority || 'medium' }}
            </span>
          </div>
          <p v-if="task.description" class="task-description">{{ task.description }}</p>
        </div>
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
  align-items: flex-start;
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

.task-content {
  flex: 1;
  margin-right: 12px;
}

.task-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 2px;
}

.task-title {
  font-size: 15px;
  word-break: break-word;
}

.task-description {
  font-size: 13px;
  color: #666;
  margin-top: 4px;
  line-height: 1.4;
  word-break: break-word;
}

.task-priority {
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  padding: 2px 8px;
  border-radius: 10px;
  white-space: nowrap;
}

.priority-low {
  background: #e8f5e9;
  color: #388e3c;
}

.priority-medium {
  background: #fff3e0;
  color: #f57c00;
}

.priority-high {
  background: #fce4ec;
  color: #d32f2f;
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
