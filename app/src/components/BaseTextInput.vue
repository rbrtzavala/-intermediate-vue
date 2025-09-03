<script setup lang="ts">
defineOptions({
  inheritAttrs: false,
})
defineProps({
  id: {
    type: String,
    required: true,
  },
  label: {
    type: String,
    required: true,
  },
  placeholder: {
    type: String,
    required: true,
  },
  modelValue: {
    type: String,
  },
})

const firstName = defineModel<string>('firstName')
const lastName = defineModel<string>('lastName')
</script>

<template>
  <div class="form-control">
    <label class="label" :for="id">
      <span class="label-text font-medium">
        {{ label }}
      </span>
    </label>
    <input
      :id="id"
      class="input input-bordered w-full"
      type="text"
      :placeholder="placeholder"
      v-bind="$attrs"
      v-model="firstName"
    />
    <input
      :id="id"
      class="input input-bordered w-full"
      type="text"
      :placeholder="placeholder"
      v-bind="$attrs"
      v-model="lastName"
    />
  </div>
</template>

<style scoped></style>
