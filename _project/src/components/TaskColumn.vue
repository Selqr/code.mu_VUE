<template>
  <div 
    class="day-column"
    :class="{ 'drag-over': isDragOver }"
    @dragover.prevent="onDragOver"
    @dragleave="onDragLeave"
    @drop.prevent="onDrop"
  >
    <div class="day-header">
      <h2>{{ day.shortName }}</h2>
      <span class="task-count">{{ tasksCount }}</span>
    </div>
    
    <div class="tasks-container">
      <slot></slot>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// Тип для дня
interface Day {
  fullName: string
  shortName: string
  index: number
}

// Пропсы компонента
const props = defineProps<{
  day: Day
  tasksCount: number
}>()

// События
const emit = defineEmits<{
  (e: 'drop', dayIndex: number): void
}>()

// Состояние для визуальной обратной связи
const isDragOver = ref(false)

// Обработчики drag-and-drop
const onDragOver = (): void => {
  isDragOver.value = true
}

const onDragLeave = (): void => {
  isDragOver.value = false
}

const onDrop = (): void => {
  isDragOver.value = false
  // Проверяем, что day существует
  if (props.day) {
    emit('drop', props.day.index)
  }
}
</script>

<style scoped>
.day-column {
  background: #f8f9fa;
  border-radius: 15px;
  padding: 15px;
  min-height: 500px;
  border: 2px solid transparent;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
}

.day-column.drag-over {
  border-color: #667eea;
  background: #e6e9ff;
  transform: scale(1.02);
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.2);
}

.day-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 2px solid #e2e8f0;
}

.day-header h2 {
  color: #4a5568;
  font-size: 1.3em;
  margin: 0;
  font-weight: 600;
}

.task-count {
  background: #667eea;
  color: white;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 0.9em;
  font-weight: bold;
  min-width: 30px;
  text-align: center;
}

.tasks-container {
  flex: 1;
  min-height: 400px;
}
</style>