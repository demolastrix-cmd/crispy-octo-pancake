<template>
  <div>
    <h1>ТОП-5 фильмов 2024</h1>
    <p>Лучшие фильмы года: {{ tasks.length }}</p>
    <div class="tasks">
      <TaskItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import TaskItem from "./components/TaskItem.vue";

const tasks = ref([
  { 
    id: "1", 
    title: "1. Оппенгеймер", 
    text: "Драма о создателе атомной бомбы - режиссер Кристофер Нолан" 
  },
  { 
    id: "2", 
    title: "2. Барби", 
    text: "Комедийная фантазия с Марго Робби и Райаном Гослингом" 
  },
  { 
    id: "3", 
    title: "3. Стражи Галактики 3", 
    text: "Финальная часть космической саги от Marvel Studios" 
  },
  { 
    id: "4", 
    title: "4. Спайдер-мен: Паутина вселенных", 
    text: "Анимационный супергеройский фильм с множественными вселенными" 
  },
  { 
    id: "5", 
    title: "5. Джон Уик 4", 
    text: "Эпический боевик с Киану Ривзом в роли легендарного убийцы" 
  }
]);
</script>

<style>
.tasks {
  display: flex;
  gap: 12px;
  flex-direction: column;
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  text-align: center;
  color: #ffd700;
  margin-bottom: 16px;
  font-size: 2.8em;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}

p {
  text-align: center;
  color: #e0e0e0;
  margin-bottom: 24px;
  font-size: 1.2em;
  font-weight: 500;
}

body {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
  background-color: #1a1a1a;
}
</style>
