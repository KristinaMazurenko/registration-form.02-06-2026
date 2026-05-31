<template>
  <div class="registration-form">
    <h2>Форма регистрации</h2>

    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="name">Ваше имя:</label>
        <input
          id="name"
          v-model.trim="localForm.name"
          type="text"
          :class="{ error: showErrors && errors.name }"
        />
      </div>

      <div class="form-group">
        <label for="birthDate">Дата рождения:</label>
        <input
          id="birthDate"
          v-model="localForm.birthDate"
          type="date"
          :class="{ error: showErrors && errors.birthDate }"
        />
      </div>

      <div class="form-group">
        <label for="city">Ваш город:</label>
        <select
          id="city"
          v-model="localForm.city"
          :class="{ error: showErrors && errors.city }"
        >
          <option value="">Выберите город</option>
          <option value="Москва">Москва</option>
          <option value="Санкт-Петербург">Санкт-Петербург</option>
          <option value="Краснодар">Краснодар</option>
          <option value="Сочи">Сочи</option>
          <option value="Казань">Казань</option>
        </select>
      </div>

      <div class="form-group">
        <label>Ваш пол:</label>

        <div class="gender-group">
          <label class="gender-option">
            <input
              v-model="localForm.gender"
              type="radio"
              value="Мужской"
            />
            Мужской
          </label>

          <label class="gender-option">
            <input
              v-model="localForm.gender"
              type="radio"
              value="Женский"
            />
            Женский
          </label>
        </div>
      </div>

      <div class="form-group">
        <label for="password">Пароль:</label>
        <input
          id="password"
          v-model="localForm.password"
          type="password"
          :class="{ error: showErrors && (errors.password || passwordMismatch) }"
        />
      </div>

      <div class="form-group">
        <label for="confirmPassword">Подтверждение пароля:</label>
        <input
          id="confirmPassword"
          v-model="localForm.confirmPassword"
          type="password"
          :class="{ error: showErrors && (errors.confirmPassword || passwordMismatch) }"
        />
      </div>

      <div class="form-group checkbox-group">
        <label>
          <input
            v-model="localForm.agreement"
            type="checkbox"
          />
          Я принимаю лицензионное соглашение
        </label>
      </div>

      <button type="submit">
        Отправить
      </button>

      <p v-if="showErrors && !isValid" class="error-text">
        Исправьте ошибки в форме
      </p>

      <p v-if="showErrors && passwordMismatch" class="error-text">
        Пароли не совпадают
      </p>

      <p v-if="isSuccess" class="success-text">
        Форма успешно отправлена!
      </p>
    </form>
  </div>
</template>

<script setup>
import { computed, reactive, ref } from 'vue'

const props = defineProps({
  formData: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['update-form'])

const localForm = reactive({
  name: props.formData.name || '',
  birthDate: props.formData.birthDate || '',
  city: props.formData.city || '',
  gender: props.formData.gender || '',
  password: props.formData.password || '',
  confirmPassword: props.formData.confirmPassword || '',
  agreement: props.formData.agreement || false,
})

const isSubmitted = ref(false)
const isSuccess = ref(false)

const errors = computed(() => ({
  name: !localForm.name,
  birthDate: !localForm.birthDate,
  city: !localForm.city,
  gender: !localForm.gender,
  password: !localForm.password,
  confirmPassword: !localForm.confirmPassword,
  agreement: !localForm.agreement,
}))

const passwordMismatch = computed(() => {
  return (
    localForm.password &&
    localForm.confirmPassword &&
    localForm.password !== localForm.confirmPassword
  )
})

const isValid = computed(() => {
  return !Object.values(errors.value).some(Boolean) && !passwordMismatch.value
})

const showErrors = computed(() => isSubmitted.value)

function submitForm() {
  isSubmitted.value = true
  isSuccess.value = false

  if (!isValid.value) {
    return
  }

  emit('update-form', 'name', localForm.name)
  emit('update-form', 'birthDate', localForm.birthDate)
  emit('update-form', 'city', localForm.city)
  emit('update-form', 'gender', localForm.gender)
  emit('update-form', 'password', localForm.password)
  emit('update-form', 'confirmPassword', localForm.confirmPassword)
  emit('update-form', 'agreement', localForm.agreement)

  isSuccess.value = true
}
</script>

<style scoped>
.registration-form {
  max-width: 500px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #cccccc;
  border-radius: 8px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
}

.gender-group {
  display: flex;
  gap: 20px;
}

.gender-option {
  display: flex;
  align-items: center;
  gap: 6px;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  gap: 8px;
}

input,
select {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}

input[type='radio'],
input[type='checkbox'] {
  width: auto;
}

button {
  margin-top: 10px;
  padding: 10px 15px;
  cursor: pointer;
}

.error {
  border: 1px solid red;
  background-color: #ffe5e5;
}

.error-text {
  color: red;
  margin-top: 10px;
}

.success-text {
  color: green;
  margin-top: 10px;
  font-weight: bold;
}
</style>