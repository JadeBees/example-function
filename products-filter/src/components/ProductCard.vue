<template>
  <div class="product-card">
    <h3>{{ product.name }}</h3>
    <p>Цена: {{ product.price }} руб.</p>
    <p>Бренд: {{ product.brand }}</p>
    <slot>Описание товара</slot>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  product: { id: number; name: string; price: number; brand: string; isFire?: boolean }
}>()
</script>

<style scoped>
.product-card { border: 1px solid #ccc; padding: 15px; border-radius: 8px; }
</style>