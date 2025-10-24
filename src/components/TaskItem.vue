<template>
  <div class="task-item">
    <header>
      <div><b>{{ props.task.title }}</b></div>
    </header>
    <main>
      <div>{{ props.task.text }}</div>
    </main>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  task: { id: string; title: string; text: string };
}>();
</script>

<style>
.task-item {
  display: flex;
  gap: 10px;
  flex-direction: column;
  border: 2px solid #444;
  padding: 20px;
  border-radius: 12px;
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
  margin-bottom: 0;
  text-align: left;
  transition: all 0.3s ease;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  position: relative;
}

.task-item:hover {
  border-color: #ffd700;
  background: linear-gradient(135deg, #333 0%, #2a2a2a 100%);
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(255, 215, 0, 0.2);
}

.task-item header {
  font-size: 1.4em;
  color: #ffd700;
  font-weight: 700;
  margin-bottom: 6px;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
}

.task-item main {
  color: #e0e0e0;
  line-height: 1.6;
  font-size: 1em;
  font-style: italic;
}
</style>
