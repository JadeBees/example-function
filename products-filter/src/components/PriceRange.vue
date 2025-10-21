<template>
  <div class="price-range">
    <label>Минимальная цена: {{ priceRange.min }}</label>
    <input v-model.number="priceRange.min" type="range" min="0" max="100000" step="1000" />
    <label>Максимальная цена: {{ priceRange.max }}</label>
    <input v-model.number="priceRange.max" type="range" min="0" max="100000" step="1000" />
  </div>
</template>

<script setup lang="ts">
import { reactive, watch } from 'vue'

const priceRange = reactive({ min: 0, max: 100000 })
const emit = defineEmits<{
  updatePrice: [value: { min: number; max: number }]
}>()

watch(priceRange, (newRange) => {
  emit('updatePrice', newRange)
}, { deep: true })
</script>

<style scoped>
.price-range { margin-bottom: 20px; }
label { display: block; margin: 10px 0; }
input { width: 100%; }
</style>