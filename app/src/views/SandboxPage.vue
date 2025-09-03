<script setup lang="ts">
import BaseTextInput from '@/components/BaseTextInput.vue'
import { ref } from 'vue'

const firstName = ref('')
</script>

<template>
  <h1>Sandbox Page</h1>
  <BaseTextInput
    placeholder="My test placeholder"
    v-model="firstName"
    label="First Name"
    id="firstName"
  />
  <p>
    {{ firstName }}
  </p>
</template>

<style scoped></style>
