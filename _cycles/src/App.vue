<template>
  <div id="app">
    <h1>Vue: Директива v-for</h1>

    <!-- №1.1: Массив в div -->
    <section>
      <h3>№1.1. Массив в div</h3>
      <div v-for="(item, index) in items1" :key="index" class="item-box">
        {{ item }}
      </div>
    </section>

    <!-- №1.2: Квадрат элементов -->
    <section>
      <h3>№1.2. Квадрат элементов</h3>
      <div v-for="(item, index) in items1" :key="index" class="item-box">
        {{ item * item }}
      </div>
    </section>

    <!-- №1.3: Массив в ul -->
    <section>
      <h3>№1.3. Массив в ul</h3>
      <ul>
        <li v-for="(item, index) in items1" :key="index">{{ item }}</li>
      </ul>
    </section>

    <!-- №2: Ключи массива -->
    <section>
      <h3>№2. Ключи массива</h3>
      <ul>
        <li v-for="(item, key) in arr2" :key="key">Ключ: {{ key }}</li>
      </ul>
    </section>

    <!-- №3.1: Объект - только значения -->
    <section>
      <h3>№3.1. Объект - значения</h3>
      <ul>
        <li v-for="(value, key) in obj3" :key="key">{{ value }}</li>
      </ul>
    </section>

    <!-- №3.2: Объект - ключ и значение -->
    <section>
      <h3>№3.2. Объект - ключ и значение</h3>
      <ul>
        <li v-for="(value, key) in obj3" :key="key">{{ key }} - {{ value }}</li>
      </ul>
    </section>

    <!-- №3.3: Объект - с индексом -->
    <section>
      <h3>№3.3. Объект - с индексом</h3>
      <ul>
        <li v-for="(value, key, index) in obj3" :key="key">
          {{ key }} - {{ value }} - {{ index }}
        </li>
      </ul>
    </section>

    <!-- №4.1: Группа тегов div -->
    <section>
      <h3>№4.1. Группа div с divider</h3>
      <div v-for="(item, index) in items4" :key="index" class="group-div">
        <p>{{ item }}</p>
        <p class="divider"></p>
      </div>
    </section>

    <!-- №4.2: Группа li с divider -->
    <section>
      <h3>№4.2. Список с divider</h3>
      <ul>
        <template v-for="(item, index) in items4" :key="index">
          <li>{{ item }}</li>
          <li class="divider-line"></li>
        </template>
      </ul>
    </section>

    <!-- №5.1: Массив объектов - ссылки -->
    <section>
      <h3>№5.1. Ссылки из объектов</h3>
      <ul>
        <li v-for="(link, index) in hrefs5" :key="index">
          <a :href="link.href">{{ link.text }}</a>
        </li>
      </ul>
    </section>

    <!-- №5.2: Таблица продуктов -->
    <section>
      <h3>№5.2. Таблица продуктов</h3>
      <table class="product-table">
        <tr v-for="(product, index) in products5" :key="index">
          <td>{{ product.name }}</td>
          <td>{{ product.price }}</td>
          <td>{{ product.quantity }}</td>
        </tr>
      </table>
    </section>

    <!-- №6: 30 абзацев -->
    <section>
      <h3>№6. 30 абзацев</h3>
      <div class="paragraphs-grid">
        <p v-for="num in 30" :key="num" class="num-paragraph">{{ num }}</p>
      </div>
    </section>

    <!-- №7: Только положительные числа -->
    <section>
      <h3>№7. Положительные числа</h3>
      <ul>
        <template v-for="(item, index) in items7" :key="index">
          <li v-if="item > 0">{{ item }}</li>
        </template>
      </ul>
    </section>

    <!-- №8: Названия продуктов -->
    <section>
      <h3>№8. Названия продуктов</h3>
      <ul>
        <li v-for="(product, index) in products8" :key="index">
          {{ product.name }}
        </li>
      </ul>
    </section>

    <!-- №9.1-9.6: Манипуляции с массивом -->
    <section>
      <h3>№9. Манипуляции с массивом</h3>
      <p>Массив: {{ arr9.join(', ') }}</p>
      <ul>
        <li v-for="(item, index) in arr9" :key="index">{{ item }}</li>
      </ul>
      <div class="btn-grid">
        <button @click="addNewItem" class="btn">Добавить</button>
        <button @click="removeFirst" class="btn btn-danger">Удалить первый</button>
        <button @click="removeLast" class="btn btn-danger">Удалить последний</button>
        <button @click="removeSecondLast" class="btn btn-danger">Удалить предпоследний</button>
        <button @click="sortArray" class="btn btn-success">Сортировать</button>
        <button @click="reverseArray" class="btn btn-success">Обратный порядок</button>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      items1: [1, 2, 3, 4, 5],
      arr2: ['x', 'y', 'z'],
      obj3: {
        user1: '100$',
        user2: '200$',
        user3: '300$'
      },
      items4: [1, 2, 3],
      hrefs5: [
        { href: '1.html', text: 'text1' },
        { href: '2.html', text: 'text2' },
        { href: '3.html', text: 'text3' }
      ],
      products5: [
        { name: 'product1', price: 100, quantity: 5 },
        { name: 'product2', price: 200, quantity: 4 },
        { name: 'product3', price: 300, quantity: 3 }
      ],
      items7: [1, -2, 3, -4, 5],
      products8: [
        { id: 1, name: 'product1' },
        { id: 2, name: 'product2' },
        { id: 3, name: 'product3' }
      ],
      arr9: [1, 2, 3, 4, 5]
    };
  },
  methods: {
    addNewItem() {
      const nextNum = this.arr9.length + 1;
      this.arr9.push(nextNum);
    },
    removeFirst() {
      this.arr9.shift();
    },
    removeLast() {
      this.arr9.pop();
    },
    removeSecondLast() {
      if (this.arr9.length >= 2) {
        this.arr9.splice(this.arr9.length - 2, 1);
      }
    },
    sortArray() {
      this.arr9.sort((a, b) => a - b);
    },
    reverseArray() {
      this.arr9.reverse();
    }
  }
};
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  background: #ffffff;
  color: #1f2937;
}

#app {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  background: #ffffff;
  min-height: 100vh;
}

h1 {
  text-align: center;
  margin: 0 0 30px;
  color: #111827;
}

section {
  margin: 0 0 20px;
  padding: 16px;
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

ul {
  margin: 8px 0;
  padding-left: 20px;
}

li {
  margin: 4px 0;
  padding: 6px 10px;
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
}

.item-box {
  display: inline-block;
  margin: 4px;
  padding: 8px 16px;
  background: #eff6ff;
  border: 1px solid #bfdbfe;
  border-left: 3px solid #3b82f6;
  border-radius: 4px;
  color: #1e40af;
}

.group-div {
  margin: 8px 0;
  padding: 10px;
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
}

.group-div p {
  margin: 4px 0;
}

.divider {
  height: 2px;
  background: #e5e7eb;
  margin: 8px 0;
}

.divider-line {
  height: 2px;
  background: #e5e7eb;
  margin: 4px 0;
  padding: 0 !important;
  border: none !important;
}

.paragraphs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(40px, 1fr));
  gap: 8px;
}

.num-paragraph {
  margin: 0;
  padding: 8px;
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
  text-align: center;
  font-size: 0.9rem;
}

.product-table {
  width: 100%;
  border-collapse: collapse;
  margin: 8px 0;
}

.product-table td {
  padding: 10px;
  border: 1px solid #e5e7eb;
  text-align: left;
  background: #ffffff;
}

.product-table tr:nth-child(even) td {
  background: #f9fafb;
}

a {
  color: #3b82f6;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

.btn-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
}

button {
  padding: 8px 16px;
  background: #3b82f6;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.2s;
}

button:hover {
  background: #2563eb;
}

.btn-danger {
  background: #ef4444;
}

.btn-danger:hover {
  background: #dc2626;
}

.btn-success {
  background: #10b981;
}

.btn-success:hover {
  background: #059669;
}

small {
  color: #6b7280;
  display: block;
  margin: 6px 0;
}

p {
  margin: 8px 0;
  color: #4b5563;
}
</style>