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
  modelValue: {
    type: String,
  },
})

const textValue = defineModel<string>()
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
      placeholder="Enter task title..."
      v-bind="$attrs"
      v-model="textValue"
    />
  </div>
</template>

<style scoped></style>
