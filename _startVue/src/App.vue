<template>
  <div id="app">
    <h1>Все задания Vue</h1>

    <!-- №1. Вывод текста с тегами -->
    <section>
      <h3>№1. Текст с тегами</h3>
      <p>Привет, мир!</p>
      <span>Это span</span>
      <div>Это div</div>
    </section>

    <!-- №2. Имя и фамилия в отдельных div -->
    <section>
      <h3>№2. Имя и фамилия</h3>
      <div>{{ name }}</div>
      <div>{{ surn }}</div>
    </section>

    <!-- №3. Ссылка из данных -->
    <section>
      <h3>№3. Ссылка из данных</h3>
      <a :href="href">{{ text }}</a>
    </section>

    <!-- №4.1. Квадрат числа -->
    <section>
      <h3>№4.1. Квадрат числа</h3>
      <p>{{ num * num }}</p>
    </section>

    <!-- №4.2. Сумма трёх чисел -->
    <section>
      <h3>№4.2. Сумма трёх чисел</h3>
      <p>{{ num1 + num2 + num3 }}</p>
    </section>

    <!-- №5.1. Элементы массива в абзацах -->
    <section>
      <h3>№5.1. Элементы массива</h3>
      <p v-for="(item, index) in arr1" :key="index">{{ item }}</p>
    </section>

    <!-- №5.2. Сумма элементов массива -->
    <section>
      <h3>№5.2. Сумма элементов массива</h3>
      <p>{{ arr2Sum }}</p>
    </section>

    <!-- №6. Сумма элементов объекта -->
    <section>
      <h3>№6. Сумма элементов объекта</h3>
      <p>{{ objSum }}</p>
    </section>

    <!-- №7. Метод с текущей датой (вызывается при загрузке) -->
    <section>
      <h3>№7. Текущая дата (alert при загрузке)</h3>
      <p>Смотрите alert</p>
    </section>

    <!-- №8.1. Кнопка с датой по клику -->
    <section>
      <h3>№8.1. Дата по клику</h3>
      <button @click="showDateClick">Показать дату</button>
    </section>

    <!-- №8.2. Дата по наведению -->
    <section>
      <h3>№8.2. Дата по наведению</h3>
      <button @mouseover="showDateHover">Наведи на меня</button>
    </section>

    <!-- №9. Сумма чисел через alert при загрузке -->
    <section>
      <h3>№9. Сумма чисел (alert при загрузке)</h3>
      <p>Смотрите alert</p>
    </section>

    <!-- №10. День недели -->
    <section>
      <h3>№10. День недели</h3>
      <p>{{ currentDayName }}</p>
    </section>

    <!-- №11. Квадрат числа через alert -->
    <section>
      <h3>№11. Квадрат числа</h3>
      <button @click="showSquare(2)">Квадрат 2</button>
      <button @click="showSquare(3)">Квадрат 3</button>
    </section>

    <!-- №12. Реактивность текста -->
    <section>
      <h3>№12. Реактивность текста</h3>
      <p>{{ text }}</p>
      <button @click="changeText1">Изменить текст 1</button>
      <button @click="changeText2">Изменить текст 2</button>
    </section>

    <!-- №13. Вычисляемое свойство price -->
    <section>
      <h3>№13. Полная стоимость</h3>
      <p>Цена: {{ cost }}</p>
      <p>Количество: {{ amount }}</p>
      <p>Полная стоимость: {{ price }}</p>
      <button @click="changeCost">Изменить цену</button>
    </section>

    <!-- №14.1. Ссылка без перехода -->
    <section>
      <h3>№14.1. Ссылка без перехода</h3>
      <a href="https://example.com" @click.prevent="linkClick">Не переходи по ссылке</a>
    </section>

    <!-- №14.2. Кнопка только первый клик -->
    <section>
      <h3>№14.2. Кнопка (только первый клик)</h3>
      <button @click.once="firstClickOnly">Кликни меня</button>
    </section>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      // №2
      name: 'john',
      surn: 'smit',
      
      // №3
      text: 'page',
      href: 'page.html',
      
      // №4.1
      num: 5,
      
      // №4.2
      num1: 1,
      num2: 2,
      num3: 3,
      
      // №5.1
      arr1: ['x', 'y', 'z'],
      
      // №5.2
      arr2: [1, 2, 3],
      
      // №6
      obj: { x: 1, y: 2, z: 3 },
      
      // №9
      num9_1: 1,
      num9_2: 2,
      
      // №12
      text: 'Исходный текст',
      
      // №13
      cost: 100,
      amount: 5,
      
      // №14.2
      clickCount: 0
    };
  },
  computed: {
    // №5.2 - сумма массива
    arr2Sum() {
      return this.arr2.reduce((sum, item) => sum + item, 0);
    },
    
    // №6 - сумма объекта
    objSum() {
      return Object.values(this.obj).reduce((sum, val) => sum + val, 0);
    },
    
    // №10.2 - текущий день недели
    currentDayName() {
      const dayNum = new Date().getDay();
      return this.getDayName(dayNum);
    },
    
    // №13.1 - полная стоимость
    price() {
      return this.cost * this.amount;
    }
  },
  methods: {
    // №7 - текущая дата через alert
    showDate() {
      alert(new Date().toLocaleString());
    },
    
    // №8.1 - дата по клику
    showDateClick() {
      alert(new Date().toLocaleString());
    },
    
    // №8.2 - дата по наведению
    showDateHover() {
      alert(new Date().toLocaleString());
    },
    
    // №9 - сумма чисел через alert
    showSum() {
      alert(this.num9_1 + this.num9_2);
    },
    
    // №10.1 - вспомогательный метод дня недели
    getDayName(dayNum) {
      const days = ['Воскресенье', 'Понедельник', 'Вторник', 'Среда', 'Четверг', 'Пятница', 'Суббота'];
      return days[dayNum];
    },
    
    // №11.1 - квадрат числа через alert
    showSquare(num) {
      alert(num * num);
    },
    
    // №12.2 - изменить текст
    changeText1() {
      this.text = 'Новый текст 1';
    },
    
    // №12.3 - изменить текст на другое значение
    changeText2() {
      this.text = 'Новый текст 2';
    },
    
    // №13.2 - изменить цену
    changeCost() {
      this.cost = 200;
    },
    
    // №14.1 - клик по ссылке
    linkClick() {
      alert('Переход заблокирован!');
    },
    
    // №14.2 - только первый клик
    firstClickOnly() {
      alert('Это первый и единственный клик!');
    }
  },
  mounted() {
    // №7 - вызов при загрузке компонента
    this.showDate();
    
    // №9 - вызов при загрузке компонента
    this.showSum();
  }
};
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

section {
  margin-bottom: 30px;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

h3 {
  color: #333;
  margin-top: 0;
}

button {
  margin: 5px;
  padding: 8px 15px;
  cursor: pointer;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 3px;
}

button:hover {
  background-color: #45a049;
}

a {
  color: #2196F3;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

p {
  margin: 10px 0;
}
</style>