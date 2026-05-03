<template>
  <div class="container">

    <h1>📅 Планировщик недели</h1>

    <div class="board">

      <div
        v-for="day in days"
        :key="day"
        class="column"
        @dragover.prevent
        @drop="dropTask(day)"
      >

        <div class="columnHeader">
          <h2>{{ day }}</h2>
          <span class="count">{{ tasks[day].length }}</span>
        </div>

        <div class="tasks">

          <div
            v-for="task in tasks[day]"
            :key="task.id"
            class="task"
            draggable="true"
            @dragstart="startDrag(task, day)"
          >

            <span>{{ task.text }}</span>

            <button
              class="delete"
              @click="deleteTask(day, task.id)"
            >
              ✕
            </button>

          </div>

        </div>

        <div class="add">

          <input
            v-model="newTask[day]"
            placeholder="Добавить задачу..."
            @keyup.enter="addTask(day)"
          />

          <button
            class="addBtn"
            @click="addTask(day)"
          >
            +
          </button>

        </div>

      </div>

    </div>

  </div>
</template>

<script setup>
import { reactive, ref } from "vue"

const days = [
  "Понедельник",
  "Вторник",
  "Среда",
  "Четверг",
  "Пятница",
  "Суббота",
  "Воскресенье"
]

const tasks = reactive({
  Понедельник: [],
  Вторник: [],
  Среда: [],
  Четверг: [],
  Пятница: [],
  Суббота: [],
  Воскресенье: []
})

const newTask = reactive({})
days.forEach(day => newTask[day] = "")

const dragTask = ref(null)
const dragFrom = ref(null)

function addTask(day) {

  if (!newTask[day].trim()) return

  tasks[day].push({
    id: Date.now(),
    text: newTask[day]
  })

  newTask[day] = ""

}

function deleteTask(day, id) {

  tasks[day] = tasks[day].filter(
    t => t.id !== id
  )

}

function startDrag(task, day) {

  dragTask.value = task
  dragFrom.value = day

}

function dropTask(day) {

  if (!dragTask.value) return

  tasks[dragFrom.value] = tasks[dragFrom.value].filter(
    t => t.id !== dragTask.value.id
  )

  tasks[day].push(dragTask.value)

  dragTask.value = null

}
</script>

<style>

*{
  box-sizing:border-box;
}

body{
  margin:0;
  font-family:Segoe UI, Arial, sans-serif;
  background:#f6f7fb;
  color:#333;
}

.container{
  max-width:1220px;
  margin:auto;
  padding:30px 20px;
}

h1{
  text-align:center;
  margin-bottom:30px;
  font-weight:600;
}

.board{
  display:flex;
  gap:20px;
  overflow-x:auto;
  padding-bottom:10px;
}

.column{
  background:white;
  border-radius:10px;
  padding:16px;
  width:240px;
  min-height:420px;
  display:flex;
  flex-direction:column;
  box-shadow:0 2px 6px rgba(0,0,0,0.08);
}

.columnHeader{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:12px;
}

.columnHeader h2{
  font-size:16px;
  margin:0;
  font-weight:600;
}

.count{
  background:#eef1f7;
  padding:3px 8px;
  border-radius:6px;
  font-size:12px;
}

.tasks{
  flex:1;
}

.task{
  background:#f9fafc;
  border:1px solid #e3e6ef;
  border-radius:6px;
  padding:10px;
  margin-bottom:8px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  cursor:grab;
  transition:0.15s;
}

.task:hover{
  background:#f1f3f9;
}

.delete{
  border:none;
  background:none;
  cursor:pointer;
  color:#999;
  font-size:15px;
}

.delete:hover{
  color:#e54848;
}

.add{
  display:flex;
  gap:6px;
  margin-top:10px;
}

.add input{
  flex:1;
  padding:8px;
  border-radius:6px;
  border:1px solid #ddd;
  outline:none;
}

.add input:focus{
  border-color:#4f7cff;
}

.addBtn{
  width:34px;
  border:none;
  background:#4f7cff;
  color:white;
  border-radius:6px;
  cursor:pointer;
  font-size:18px;
}

.addBtn:hover{
  background:#3d63d8;
}
</style>