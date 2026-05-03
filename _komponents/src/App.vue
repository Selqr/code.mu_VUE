<template>
  <div id="app">
    <h1>Vue: Компоненты и пропсы</h1>

    <!-- №1-2: Подключение компонента с пропсами -->
    <section>
      <h3>№1-2. Компонент Employee</h3>
      <Employee 
        :id="0" 
        name="Алексей" 
        :salary="75000" 
        :age="28"
        @remove="removeEmployee"
        @change="changeEmployee"
        @sendName="logName"
        @sendData="logData"
      />
    </section>

    <!-- №3: Передача массива -->
    <section>
      <h3>№3. Массив в компоненте</h3>
      <ul>
        <li v-for="(item, i) in sampleArray" :key="i">{{ item }}</li>
      </ul>
    </section>

    <!-- №4: Передача данных из data -->
    <section>
      <h3>№4. Пропсы из data родителя</h3>
      <Employee 
        :id="999"
        :name="worker.name"
        :salary="worker.salary"
        :age="worker.age"
        @remove="removeEmployee"
        @change="changeEmployee"
        @sendName="logName"
        @sendData="logData"
      />
    </section>

    <!-- №6: Компоненты в цикле -->
    <section>
      <h3>№6. Список работников (v-for)</h3>
      <Employee 
        v-for="emp in employees" 
        :key="emp.id"
        :id="emp.id"
        :name="emp.name"
        :salary="emp.salary"
        :age="emp.age"
        @remove="removeEmployee"
        @change="changeEmployee"
        @sendName="logName"
        @sendData="logData"
      />
    </section>

    <!-- №12: Форма добавления -->
    <section>
      <h3>№12. Добавление нового</h3>
      <UserForm @add="addEmployee" />
    </section>

    <!-- Лог событий -->
    <section>
      <h3>📋 Лог событий</h3>
      <ul class="log-list">
        <li v-for="(log, i) in eventLog" :key="i">{{ log }}</li>
      </ul>
    </section>
  </div>
</template>

<script>
import Employee from './components/Employee.vue';
import UserForm from './components/UserForm.vue';

export default {
  name: 'App',
  
  components: {
    Employee,
    UserForm
  },
  
  data() {
    return {
      sampleArray: [1, 2, 3, 4, 5],
      
      worker: {
        name: 'Мария',
        salary: 82000,
        age: 32
      },
      
      employees: [
        { id: 1, name: 'Иван Петров', salary: 65000, age: 25 },
        { id: 2, name: 'Ольга Сидорова', salary: 78000, age: 31 },
        { id: 3, name: 'Дмитрий Козлов', salary: 91000, age: 29 }
      ],
      
      eventLog: [],
      nextId: 4
    };
  },
  
  methods: {
    // Удаление работника
    removeEmployee(id) {
      this.employees = this.employees.filter(e => e.id !== id);
      this.addLog(`❌ Удалён работник #${id}`);
    },
    
    // Изменение данных работника
    changeEmployee(id, newData) {
      this.employees = this.employees.map(emp => 
        emp.id === id ? { ...emp, ...newData } : emp
      );
      this.addLog(`✏️ Обновлён работник #${id}: ${newData.name}`);
    },
    
    // Добавление нового работника
    addEmployee(data) {
      const newEmp = {
        id: this.nextId++,
        ...data
      };
      this.employees.push(newEmp);
      this.addLog(`➕ Добавлен: ${data.name}`);
    },
    
    // Обработчики событий от дочерних компонентов
    logName(name) {
      console.log('Получено имя:', name);
      this.addLog(`📤 Отправлено имя: ${name}`);
    },
    
    logData(name, salary) {
      console.log('Получены данные:', name, salary);
      this.addLog(`📤 Отправлены данные: ${name}, ${salary}₽`);
    },
    
    // Добавление записи в лог
    addLog(message) {
      const time = new Date().toLocaleTimeString();
      this.eventLog.unshift(`[${time}] ${message}`);
      if (this.eventLog.length > 10) this.eventLog.pop();
    }
  }
};
</script>

<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  padding: 0;
  background: #fff;
  color: #1f2937;
  font-family: system-ui, -apple-system, sans-serif;
}
#app {
  max-width: 700px;
  margin: 0 auto;
  padding: 20px;
  min-height: 100vh;
  display: inline-block;
}
h1 {
  text-align: center;
  margin: 0 0 24px;
  color: #111827;
}
section {
  margin: 0 0 16px;
  padding: 14px;
  border: 1px solid #e5e7eb;
  border-radius: 6px;
  background: #f9fafb;
}
h3 {
  margin: 0 0 12px;
  font-size: 1rem;
  color: #111827;
  border-bottom: 1px solid #e5e7eb;
  padding-bottom: 8px;
}
.log-list {
  margin: 8px 0;
  padding-left: 20px;
  font-size: 0.9rem;
  color: #6b7280;
  max-height: 150px;
  overflow-y: auto;
}
.log-list li {
  margin: 2px 0;
  padding: 4px 0;
}
</style>