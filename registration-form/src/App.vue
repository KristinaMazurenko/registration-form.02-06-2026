<template>
  <div class="container">
    <RegistrationForm
      :formData="formData"
      @update-form="updateForm"
    />

    <UserData :userData="formData" />
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import RegistrationForm from './components/RegistrationForm.vue'
import UserData from './components/UserData.vue'

const formData = reactive({
  name: '',
  birthDate: '',
  city: '',
  gender: '',
  password: '',
  confirmPassword: '',
  agreement: false,
})

function updateForm(field, value) {
  formData[field] = value
}
</script>