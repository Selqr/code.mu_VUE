<template>
  <div id="app">
    <h1>Vue: v-if директивы</h1>

    <!-- №1-2: Видимость по условию -->
    <section>
      <h3>№1-2. Условный показ</h3>
      <p v-if="visible" class="ok">Абзац 1 (visible={{ visible }})</p>
      <p v-if="!visible" class="muted">Абзац 2</p>
      <p v-if="!hidden" class="ok">Текст (!hidden={{ hidden }})</p>
      <button @click="visible = !visible">Toggle visible</button>
      <button @click="hidden = !hidden">Toggle hidden</button>
    </section>

    <!-- №3: Показать/скрыть абзац -->
    <section>
      <h3>№3. Управление абзацем</h3>
      <p v-if="v3" class="ok">Абзац</p>
      <button v-if="!v3" @click="v3 = true">Показать</button>
      <button @click="v3 = !v3">{{ v3 ? 'Скрыть' : 'Показать' }}</button>
    </section>

    <!-- №4-5: Три тоггла -->
    <section>
      <h3>№4-5. Три элемента</h3>
      <div class="row">
        <p v-if="items[1]" class="ok">Элемент 1</p>
        <button @click="items[1] = !items[1]">{{ items[1] ? 'Скрыть' : 'Показать' }} 1</button>
      </div>
      <div class="row">
        <p v-if="items[2]" class="ok">Элемент 2</p>
        <button @click="items[2] = !items[2]">{{ items[2] ? 'Скрыть' : 'Показать' }} 2</button>
      </div>
      <div class="row">
        <p v-if="items[3]" class="ok">Элемент 3</p>
        <button @click="items[3] = !items[3]">{{ items[3] ? 'Скрыть' : 'Показать' }} 3</button>
      </div>
    </section>

    <!-- №6: Роль пользователя -->
    <section>
      <h3>№6. isAdmin</h3>
      <p :class="isAdmin ? 'admin' : 'user'">
        {{ isAdmin ? 'Администратор' : 'Пользователь' }}
      </p>
      <button @click="isAdmin = !isAdmin">Сменить роль</button>
    </section>

    <!-- №7: Дни недели -->
    <section>
      <h3>№7. День недели</h3>
      <p v-if="day === 'mon'" class="ok">Понедельник</p>
      <p v-if="day === 'tue'" class="ok">Вторник</p>
      <p v-if="day === 'wed'" class="ok">Среда</p>
      <p v-if="day === 'thu'" class="ok">Четверг</p>
      <p v-if="day === 'fri'" class="ok">Пятница</p>
      <p v-if="day === 'sat'" class="ok">Суббота</p>
      <p v-if="day === 'sun'" class="ok">Воскресенье</p>
      <small>Сейчас: {{ day }}</small>
      <button @click="nextDay">Следующий</button>
    </section>

    <!-- №8: Возраст -->
    <section>
      <h3>№8. Категория возраста</h3>
      <p>Возраст: {{ age }}</p>
      <p :class="ageClass">{{ ageLabel }}</p>
      <button @click="age = 15">15</button>
      <button @click="age = 22">22</button>
      <button @click="age = 35">35</button>
    </section>

    <!-- №9: Скрыть все -->
    <section>
      <h3>№9. Групповое скрытие</h3>
      <p v-if="show9" class="ok">Абзац 1</p>
      <p v-if="show9" class="ok">Абзац 2</p>
      <p v-if="show9" class="ok">Абзац 3</p>
      <button @click="show9 = !show9">{{ show9 ? 'Скрыть все' : 'Показать все' }}</button>
    </section>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      visible: true,
      hidden: false,
      v3: true,
      items: { 1: true, 2: true, 3: true },
      isAdmin: true,
      day: 'wed',
      age: 25,
      show9: true
    };
  },
  computed: {
    ageLabel() {
      if (this.age < 18) return 'подросток';
      if (this.age <= 25) return 'молодой человек';
      return 'взрослый';
    },
    ageClass() {
      if (this.age < 18) return 'tag1';
      if (this.age <= 25) return 'tag2';
      return 'tag3';
    }
  },
  methods: {
    nextDay() {
      const days = ['mon', 'tue', 'wed', 'thu', 'fri', 'sat', 'sun'];
      const idx = days.indexOf(this.day);
      this.day = days[(idx + 1) % days.length];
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
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  background: #ffffff;
  min-height: 100vh;
}

h1 {
  text-align: center;
  margin: 0 0 20px;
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
  margin: 0 0 10px;
  font-size: 1rem;
  color: #111827;
}

p {
  margin: 6px 0;
  padding: 8px 12px;
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
  color: #374151;
}

.ok {
  border-left: 3px solid #3b82f6;
  background: #eff6ff;
  color: #1e40af;
}

.muted {
  border-left: 3px solid #9ca3af;
  color: #6b7280;
}

.admin {
  border-left: 3px solid #10b981;
  background: #ecfdf5;
  color: #065f46;
}

.user {
  border-left: 3px solid #6b7280;
  background: #f3f4f6;
}

.tag1 {
  background: #dbeafe;
  color: #1e40af;
  display: inline-block;
  padding: 4px 10px;
  border-radius: 4px;
}

.tag2 {
  background: #d1fae5;
  color: #065f46;
  display: inline-block;
  padding: 4px 10px;
  border-radius: 4px;
}

.tag3 {
  background: #f3f4f6;
  color: #374151;
  display: inline-block;
  padding: 4px 10px;
  border-radius: 4px;
}

.row {
  display: flex;
  gap: 10px;
  align-items: center;
  margin: 6px 0;
  flex-wrap: wrap;
}

.row p {
  margin: 0;
  flex: 1;
  min-width: 100px;
}

button {
  margin: 3px;
  padding: 6px 14px;
  background: #3b82f6;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
}

button:hover {
  background: #2563eb;
}

small {
  color: #6b7280;
  display: block;
  margin: 6px 0;
}
</style>