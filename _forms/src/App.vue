<template>
  <div id="app">
    <h1>Vue: Формы и v-model</h1>

    <!-- №1: v-model с input -->
    <section>
      <h3>№1. Двусторонняя привязка</h3>
      <input v-model="input1" placeholder="Введите текст">
      <p><strong>Текст:</strong> {{ input1 }}</p>
      <p><strong>UPPER:</strong> {{ input1.toUpperCase() }}</p>
      <input type="number" v-model.number="num1" placeholder="Число">
      <p><strong>Квадрат:</strong> {{ num1 * num1 }}</p>
    </section>

    <!-- №2: Данные формы по событию -->
    <section>
      <h3>№2. Обработка по кнопке</h3>
      <input type="number" v-model.number="num2" placeholder="Число">
      <button @click="calcSqrt">√ Корень</button>
      <p>Результат: {{ resSqrt }}</p>
      
      <input type="number" v-model.number="sumA" placeholder="Число 1">
      <input type="number" v-model.number="sumB" placeholder="Число 2">
      <button @click="calcSum">+ Сумма</button>
      <p>Результат: {{ resSum }}</p>
      
      <input v-model="swapA" placeholder="Текст 1">
      <input v-model="swapB" placeholder="Текст 2">
      <button @click="swapText">↹ Поменять</button>
      <p>1: {{ swapA }} | 2: {{ swapB }}</p>
      
      <input v-model="fio" placeholder="ФИО через пробел">
      <button @click="parseFIO">Разобрать</button>
      <p>Фамилия: {{ fioParts[0] }}</p>
      <p>Имя: {{ fioParts[1] }}</p>
      <p>Отчество: {{ fioParts[2] }}</p>
    </section>

    <!-- №3: textarea -->
    <section>
      <h3>№3. Textarea</h3>
      <textarea v-model="textarea" rows="3" placeholder="Введите текст"></textarea>
      <p>{{ textarea }}</p>
      <button @click="textToList">В список</button>
      <ul>
        <li v-for="(word, i) in textWords" :key="i">{{ word }}</li>
      </ul>
    </section>

    <!-- №4: checkbox -->
    <section>
      <h3>№4. Checkbox</h3>
      <label><input type="checkbox" v-model="chkShow"> Показать абзац</label>
      <p v-if="chkShow" class="highlight">Этот абзац управляется чекбоксом</p>
    </section>

    <!-- №5: массив checkbox -->
    <section>
      <h3>№5. Языки (массив)</h3>
      <label v-for="lang in languages" :key="lang">
        <input type="checkbox" v-model="selectedLangs" :value="lang">
        {{ lang }}
      </label>
      <p>Выбрано: {{ selectedLangs.join(', ') }}</p>
      <ul>
        <li v-for="lang in selectedLangs" :key="lang">{{ lang }}</li>
      </ul>
    </section>

    <!-- №6: radio -->
    <section>
      <h3>№6. Radio</h3>
      <label v-for="lang in ['Русский', 'Английский', 'Немецкий']" :key="lang">
        <input type="radio" v-model="selectedRadio" :value="lang">
        {{ lang }}
      </label>
      <p>Выбран: {{ selectedRadio }}</p>
      <p class="highlight">{{ radioTexts[selectedRadio] || '—' }}</p>
    </section>

    <!-- №7: select -->
    <section>
      <h3>№7. Select (город)</h3>
      <select v-model="selectedCity">
        <option disabled value="">Выберите город</option>
        <option v-for="city in cities" :key="city">{{ city }}</option>
      </select>
      <p>Город: {{ selectedCity || 'не выбран' }}</p>
    </section>

    <!-- №8: select в цикле -->
    <section>
      <h3>№8. Даты в select</h3>
      <select v-model="selDay">
        <option v-for="d in days" :key="d">{{ d }}</option>
      </select>
      <select v-model="selMonth">
        <option v-for="(m, i) in months" :key="i" :value="i+1">{{ m }}</option>
      </select>
      <select v-model="selYear">
        <option v-for="y in years" :key="y">{{ y }}</option>
      </select>
      <p>Дата: {{ selDay }}, {{ selMonth }}.{{ selYear }}</p>
    </section>

    <!-- №9: disabled -->
    <section>
      <h3>№9. Блокировка</h3>
      <input v-model="inpDisabled" :disabled="isDisabled" placeholder="Инпут">
      <button @click="isDisabled = !isDisabled">
        {{ isDisabled ? 'Разблокировать' : 'Заблокировать' }}
      </button>
      <label><input type="checkbox" v-model="chkEnabled"> Чекбокс-управление</label>
      <input v-model="inpChk" :disabled="!chkEnabled" placeholder="Управляемый инпут">
    </section>

    <!-- №10: модификаторы клавиш -->
    <section>
      <h3>№10. Модификаторы</h3>
      <input v-model="keyInput" @keyup.enter="keyResult = keyInput" placeholder="Нажмите Enter">
      <p>Результат: {{ keyResult }}</p>
      
      <a href="#" @click.ctrl.prevent="ctrlText = 'Ctrl нажат!'">Клик с Ctrl</a>
      <p>{{ ctrlText }}</p>
      
      <a href="#" @click.left.prevent="mouseResult = 'left'" 
                    @click.right.prevent="mouseResult = 'right'"
                    @click.middle.prevent="mouseResult = 'middle'">
        Клик мышью
      </a>
      <p>Кнопка: {{ mouseResult }}</p>
    </section>

    <!-- №11: добавление в массив -->
    <section>
      <h3>№11. Добавление в массив</h3>
      <input v-model="newItem" placeholder="Новый элемент">
      <button @click="addEnd">Добавить в конец</button>
      <button @click="addStart">Добавить в начало</button>
      <ul>
        <li v-for="(item, i) in listItems" :key="i">{{ item }}</li>
      </ul>
    </section>

    <!-- №12: удаление из массива -->
    <section>
      <h3>№12. Удаление из массива</h3>
      <ul>
        <li v-for="(item, i) in listItems" :key="i">
          {{ item }}
          <button @click="removeItem(i)" class="btn-small">✕</button>
        </li>
      </ul>
    </section>

    <!-- №13: удаление объектов -->
    <section>
      <h3>№13. Таблица работников</h3>
      <table class="data-table">
        <tr><th>ID</th><th>Имя</th><th>ЗП</th><th>Возраст</th><th>Действие</th></tr>
        <tr v-for="user in users" :key="user.id">
          <td>{{ user.id }}</td>
          <td>{{ user.name }}</td>
          <td>{{ user.salary }}</td>
          <td>{{ user.age }}</td>
          <td><button @click="removeUser(user.id)" class="btn-small">Удалить</button></td>
        </tr>
      </table>
    </section>

    <!-- №14: редактирование объектов -->
    <section>
      <h3>№14. Редактирование</h3>
      <table class="data-table">
        <tr><th>Имя</th><th>ЗП</th><th>Возраст</th><th>Действия</th></tr>
        <tr v-for="user in users" :key="user.id">
          <td>
            <span v-if="!user.edit">{{ user.name }}</span>
            <input v-else v-model="user.name">
          </td>
          <td>
            <span v-if="!user.edit">{{ user.salary }}</span>
            <input v-else type="number" v-model.number="user.salary">
          </td>
          <td>
            <span v-if="!user.edit">{{ user.age }}</span>
            <input v-else type="number" v-model.number="user.age">
          </td>
          <td>
            <button v-if="!user.edit" @click="user.edit = true" class="btn-small">✎</button>
            <button v-else @click="user.edit = false" class="btn-small">✓</button>
          </td>
        </tr>
      </table>
    </section>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    const now = new Date();
    return {
      // №1
      input1: '',
      num1: 0,
      // №2
      num2: 0,
      resSqrt: '',
      sumA: 0,
      sumB: 0,
      resSum: '',
      swapA: '',
      swapB: '',
      fio: '',
      fioParts: ['', '', ''],
      // №3
      textarea: '',
      textWords: [],
      // №4
      chkShow: false,
      // №5
      languages: ['JavaScript', 'Python', 'PHP', 'Java'],
      selectedLangs: [],
      // №6
      selectedRadio: '',
      radioTexts: {
        'Русский': 'Привет, мир!',
        'Английский': 'Hello, world!',
        'Немецкий': 'Hallo, Welt!'
      },
      // №7
      selectedCity: '',
      cities: ['Москва', 'СПб', 'Казань', 'Екатеринбург'],
      // №8
      selDay: '',
      selMonth: now.getMonth() + 1,
      selYear: now.getFullYear(),
      days: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'],
      months: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн', 'Июл', 'Авг', 'Сен', 'Окт', 'Ноя', 'Дек'],
      years: Array.from({length: 10}, (_, i) => now.getFullYear() - 5 + i),
      // №9
      isDisabled: false,
      inpDisabled: '',
      chkEnabled: true,
      inpChk: '',
      // №10
      keyInput: '',
      keyResult: '',
      ctrlText: '',
      mouseResult: '',
      // №11-12
      newItem: '',
      listItems: ['a', 'b', 'c'],
      // №13-14
      users: [
        { id: 1, name: 'Иван', salary: 50000, age: 25, edit: false },
        { id: 2, name: 'Мария', salary: 60000, age: 30, edit: false },
        { id: 3, name: 'Петр', salary: 55000, age: 28, edit: false }
      ]
    };
  },
  methods: {
    calcSqrt() { this.resSqrt = Math.sqrt(this.num2) || ''; },
    calcSum() { this.resSum = this.sumA + this.sumB; },
    swapText() { [this.swapA, this.swapB] = [this.swapB, this.swapA]; },
    parseFIO() { this.fioParts = this.fio.trim().split(/\s+/); },
    textToList() { this.textWords = this.textarea.trim().split(/\s+/).filter(w => w); },
    addEnd() { if (this.newItem) { this.listItems.push(this.newItem); this.newItem = ''; } },
    addStart() { if (this.newItem) { this.listItems.unshift(this.newItem); this.newItem = ''; } },
    removeItem(i) { this.listItems.splice(i, 1); },
    removeUser(id) { this.users = this.users.filter(u => u.id !== id); }
  }
};
</script>

<style>
* { box-sizing: border-box; }
body { margin: 0; padding: 0; background: #fff; color: #1f2937; }
#app {
  font-family: system-ui, -apple-system, sans-serif;
  display: inline-block;
  max-width: 100%;
  margin: 0 auto;
  padding: 20px;
  min-height: 100vh;
}
h1 { text-align: center; margin: 0 0 24px; color: #111827; }
section {
  margin: 0 0 16px;
  padding: 14px;
  border: 1px solid #e5e7eb;
  border-radius: 6px;
  background: #f9fafb;
}
h3 { margin: 0 0 12px; font-size: 1rem; color: #111827; border-bottom: 1px solid #e5e7eb; padding-bottom: 8px; }
input, select, textarea {
  margin: 4px 0;
  padding: 8px 10px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  font-size: 0.95rem;
  width: 100%;
  max-width: 300px;
}
input[type="checkbox"], input[type="radio"] { width: auto; margin-right: 6px; }
button {
  margin: 4px 4px 4px 0;
  padding: 8px 14px;
  background: #3b82f6;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
}
button:hover { background: #2563eb; }
.btn-small {
  padding: 4px 10px;
  font-size: 0.85rem;
  background: #ef4444;
}
.btn-small:hover { background: #dc2626; }
p { margin: 8px 0; color: #4b5563; }
.highlight {
  background: #eff6ff;
  border-left: 3px solid #3b82f6;
  padding: 8px 12px;
  border-radius: 0 4px 4px 0;
  color: #1e40af;
}
ul { margin: 8px 0; padding-left: 20px; }
li { margin: 4px 0; padding: 6px 10px; background: #fff; border: 1px solid #e5e7eb; border-radius: 4px; }
.data-table {
  width: 100%;
  border-collapse: collapse;
  margin: 8px 0;
  font-size: 0.9rem;
}
.data-table th, .data-table td {
  padding: 10px;
  border: 1px solid #e5e7eb;
  text-align: left;
}
.data-table th { background: #f3f4f6; font-weight: 600; }
.data-table tr:nth-child(even) { background: #f9fafb; }
a { color: #3b82f6; text-decoration: none; margin-right: 10px; }
a:hover { text-decoration: underline; }
label { display: block; margin: 4px 0; }
</style>