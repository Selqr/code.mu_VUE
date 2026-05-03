<template>
  <div class="employee-card">
    <!-- Режим просмотра -->
    <template v-if="!isEdit">
      <p><strong>Имя:</strong> {{ name }}</p>
      <p><strong>Зарплата:</strong> {{ salary }} ₽</p>
      <p><strong>Возраст:</strong> {{ age }} лет</p>
      
      <div class="btn-group">
        <button @click="isEdit = true" class="btn-edit">✎ Редактировать</button>
        <button @click="$emit('remove', id)" class="btn-delete">✕ Удалить</button>
        <button @click="$emit('sendName', name)" class="btn-action">Отправить имя</button>
        <button @click="$emit('sendData', name, salary)" class="btn-action">Отправить данные</button>
      </div>
    </template>
    
    <!-- Режим редактирования -->
    <template v-else>
      <input v-model="localName" placeholder="Имя">
      <input type="number" v-model.number="localSalary" placeholder="Зарплата">
      <input type="number" v-model.number="localAge" placeholder="Возраст">
      
      <div class="btn-group">
        <button @click="save" class="btn-save">✓ Сохранить</button>
        <button @click="cancel" class="btn-cancel">Отмена</button>
      </div>
    </template>
  </div>
</template>

<script>
export default {
  name: 'Employee',
  
  props: {
    id: Number,
    name: String,
    salary: Number,
    age: Number
  },
  
  emits: ['remove', 'change', 'sendName', 'sendData'],
  
  data() {
    return {
      isEdit: false,
      localName: this.name,
      localSalary: this.salary,
      localAge: this.age
    };
  },
  
  methods: {
    save() {
      this.$emit('change', this.id, {
        name: this.localName,
        salary: this.localSalary,
        age: this.localAge
      });
      this.isEdit = false;
    },
    cancel() {
      this.localName = this.name;
      this.localSalary = this.salary;
      this.localAge = this.age;
      this.isEdit = false;
    }
  }
};
</script>

<style scoped>
.employee-card {
  padding: 12px;
  border: 1px solid #e5e7eb;
  border-radius: 6px;
  background: #fff;
  margin: 8px 0;
}
.employee-card p {
  margin: 4px 0;
  color: #374151;
}
input {
  display: block;
  width: 100%;
  max-width: 200px;
  margin: 4px 0;
  padding: 6px 10px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  font-size: 0.9rem;
}
.btn-group {
  margin-top: 10px;
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}
button {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85rem;
  color: #fff;
}
.btn-edit { background: #3b82f6; }
.btn-edit:hover { background: #2563eb; }
.btn-delete { background: #ef4444; }
.btn-delete:hover { background: #dc2626; }
.btn-save { background: #10b981; }
.btn-save:hover { background: #059669; }
.btn-cancel { background: #6b7280; }
.btn-cancel:hover { background: #4b5563; }
.btn-action { background: #8b5cf6; }
.btn-action:hover { background: #7c3aed; }
</style>