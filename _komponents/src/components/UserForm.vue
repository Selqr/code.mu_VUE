<template>
  <div class="form-card">
    <h4>Добавить работника</h4>
    <input v-model="newName" placeholder="Имя">
    <input type="number" v-model.number="newSalary" placeholder="Зарплата">
    <input type="number" v-model.number="newAge" placeholder="Возраст">
    <button @click="submit" class="btn-add">+ Добавить</button>
  </div>
</template>

<script>
export default {
  name: 'UserForm',
  
  emits: ['add'],
  
  data() {
    return {
      newName: '',
      newSalary: 0,
      newAge: 0
    };
  },
  
  methods: {
    submit() {
      if (this.newName.trim()) {
        this.$emit('add', {
          name: this.newName.trim(),
          salary: this.newSalary,
          age: this.newAge
        });
        this.newName = '';
        this.newSalary = 0;
        this.newAge = 0;
      }
    }
  }
};
</script>

<style scoped>
.form-card {
  padding: 14px;
  border: 1px solid #e5e7eb;
  border-radius: 6px;
  background: #f0f9ff;
  margin: 12px 0;
}
.form-card h4 {
  margin: 0 0 10px;
  color: #0c4a6e;
}
input {
  display: block;
  width: 100%;
  max-width: 200px;
  margin: 4px 0;
  padding: 6px 10px;
  border: 1px solid #bae6fd;
  border-radius: 4px;
  font-size: 0.9rem;
}
.btn-add {
  margin-top: 10px;
  padding: 8px 16px;
  background: #0284c7;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
}
.btn-add:hover { background: #0369a1; }
</style>