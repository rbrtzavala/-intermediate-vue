<script setup lang="ts">
import BaseTextInput from '@/components/BaseTextInput.vue'
import { ref } from 'vue'

const firstName = ref('')
const lastName = ref('')
</script>

<template>
  <h1>Sandbox Page</h1>
  <BaseTextInput
    placeholder="My test placeholder"
    v-model:first-name="firstName"
    v-model:last-name="lastName"
    label="First Name"
    id="firstName"
  />
  <p>{{ firstName }} {{ lastName }}</p>
</template>

<style scoped></style>
