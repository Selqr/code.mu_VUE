Вот полный код файла `App.vue`, который объединяет решения всех 7 заданий в одном рабочем компоненте.

```html
<template>
  <div id="app">
    <h1>Решения задач по стилизации Vue</h1>

    <!-- №1. Стилизация компонента -->
    <section>
      <h3>№1. Глобальная стилизация (красный цвет)</h3>
      <p>Абзац 1 (должен быть красным)</p>
      <p>Абзац 2 (должен быть красным)</p>
    </section>

    <hr>

    <!-- №2. Атрибут class (строка) -->
    <section>
      <h3>№2. Классы из строки</h3>
      <p :class="task2Classes">Текст с классами из строки (active valid)</p>
    </section>

    <hr>

    <!-- №3. Объект с CSS классами -->
    <section>
      <h3>№3. Классы из объекта</h3>
      <p :class="task3Obj">Текст с классами из объекта (done=true, selected=false)</p>
    </section>

    <hr>

    <!-- №4. Реактивность объекта с CSS классами -->
    <section>
      <h3>№4. Управление видимостью (класс hidden)</h3>
      <p :class="task4Obj">Этот текст управляется кнопками ниже</p>
      
      <button @click="showElement">Показать</button>
      <button @click="hideElement">Спрятать</button>
      <button @click="toggleElement">Тоггл (Вкл/Выкл)</button>
    </section>

    <hr>

    <!-- №5. Инлайн объект с CSS классами -->
    <section>
      <h3>№5. Инлайн объект классов</h3>
      <p :class="{active: true, valid: false}">Текст с инлайн объектом классов</p>
    </section>

    <hr>

    <!-- №6. CSS классы через data -->
    <section>
      <h3>№6. Классы на основе данных (isValid, isDisabled)</h3>
      <p :class="{valid: isValid, disabled: isDisabled}">
        Текст (классы valid и disabled добавятся, т.к. значения true)
      </p>
    </section>

    <hr>

    <!-- №7. Стилизация через атрибут style -->
    <section>
      <h3>№7. Инлайн стили</h3>
      
      <h4>7.1. Зеленый текст, желтый фон</h4>
      <p :style="{color: 'green', backgroundColor: 'yellow'}">
        Пример инлайн стиля
      </p>

      <h4>7.2. Жирный и курсивный текст</h4>
      <p :style="{fontWeight: 'bold', fontStyle: 'italic'}">
        Пример жирного курсива
      </p>
    </section>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      // №2
      task2Classes: 'active valid',
      
      // №3
      task3Obj: {
        done: true,
        selected: false
      },

      // №4
      task4Obj: {
        hidden: true
      },

      // №6
      isValid: true,
      isDisabled: true
    };
  },
  methods: {
    // №4 Методы управления
    showElement() {
      this.task4Obj.hidden = false;
    },
    hideElement() {
      this.task4Obj.hidden = true;
    },
    toggleElement() {
      this.task4Obj.hidden = !this.task4Obj.hidden;
    }
  }
}
</script>

<style>
/* №1. Стилизация компонента */
p {
  color: red;
  font-family: Arial, sans-serif;
}

/* Стили для демонстрации классов (чтобы было видно эффект) */
.active {
  font-weight: bold;
}
.valid {
  text-decoration: underline;
}
.done {
  color: green; /* Дополнительно к красному из №1 */
}

/* №4. Класс для скрытия элемента */
.hidden {
  display: none;
}

/* №6. Стили для классов valid и disabled */
.valid {
  border: 2px solid green;
}
.disabled {
  opacity: 0.5;
}
</style>
```