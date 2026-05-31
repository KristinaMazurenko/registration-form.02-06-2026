<template>
  <div class="user-data">
    <h2>Проверка данных формы</h2>

    <p>
      <strong>Ваше имя:</strong>
      {{ userData.name }}
    </p>

    <p>
      <strong>Дата рождения:</strong>
      {{ userData.birthDate }}
    </p>

    <p>
      <strong>Ваш город:</strong>
      {{ userData.city }}
    </p>

    <p>
      <strong>Ваш пол:</strong>
      {{ userData.gender }}
    </p>

    <p>
      <strong>Пароль:</strong>
      {{ userData.password }}
    </p>
  </div>
</template>

<script setup>
defineProps({
  userData: {
    type: Object,
    required: true,
  },
})
</script>

<style scoped>
.user-data {
  max-width: 500px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #cccccc;
  border-radius: 8px;
  background-color: #ffffff;
}

.user-data h2 {
  margin-bottom: 15px;
}

.user-data p {
  margin-bottom: 10px;
}
</style>