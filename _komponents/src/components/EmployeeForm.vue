<template>
  <div class="employee-form">
    <h3>Добавить нового сотрудника</h3>
    
    <div class="form-group">
      <label>Имя:</label>
      <input v-model="newName" class="form-input" placeholder="Введите имя">
    </div>
    
    <div class="form-group">
      <label>Фамилия:</label>
      <input v-model="newSurn" class="form-input" placeholder="Введите фамилию">
    </div>
    
    <div class="form-group">
      <label>Зарплата:</label>
      <input v-model.number="newSalary" type="number" class="form-input" placeholder="Введите зарплату">
    </div>
    
    <div class="form-group">
      <label>Возраст:</label>
      <input v-model.number="newAge" type="number" class="form-input" placeholder="Введите возраст">
    </div>
    
    <button @click="save" class="btn btn-add">Добавить сотрудника</button>
  </div>
</template>

<script>
export default {
  name: 'EmployeeForm',
  
  emits: ['add'],
  
  data() {
    return {
      newName: '',
      newSurn: '',
      newSalary: 0,
      newAge: 0
    }
  },
  
  methods: {
    save() {
      if (this.newName && this.newSurn) {
        this.$emit('add', this.newName, this.newSurn, this.newSalary, this.newAge)
        this.newName = ''
        this.newSurn = ''
        this.newSalary = 0
        this.newAge = 0
      } else {
        alert('Заполните имя и фамилию!')
      }
    }
  }
}
</script>

<style scoped>
.employee-form {
  background: #f8f9fa;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.employee-form h3 {
  margin-top: 0;
  color: #2c3e50;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  color: #7f8c8d;
  font-weight: bold;
}

.form-input {
  width: 100%;
  max-width: 300px;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
}

.form-input:focus {
  outline: none;
  border-color: #42b983;
}

.btn-add {
  background: #42b983;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
}

.btn-add:hover {
  background: #3aa876;
}
</style>