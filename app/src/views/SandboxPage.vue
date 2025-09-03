<script setup lang="ts">
import BaseTextInput from '@/components/BaseTextInput.vue'
import BaseTextarea from '@/components/BaseTextarea.vue'
import { ref } from 'vue'

const firstName = ref('')
const lastName = ref('')
const description = ref('')
</script>

<template>
  <h1>Sandbox Page</h1>
  <p>{{ firstName }} {{ lastName }}</p>
  <p>
    {{ description }}
  </p>
  <BaseTextInput
    placeholder="Name"
    v-model:first-name="firstName"
    v-model:last-name="lastName"
    label="First Name"
    id="firstName"
  />
  <BaseTextarea
    label="Pandi Description"
    placeholder="Pandi's Tasks"
    v-model:description="description"
  />
</template>

<style scoped></style>
