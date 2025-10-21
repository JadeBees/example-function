Редактируем компонент App.vue: 
<template> 
  <div> 
    <h1>Фильтр товаров</h1> 
 
    <PriceRange @updatePrice="setPriceRange" /> 
 
    <p>Показано товаров: {{ productsCount }}</p> 
 
    <div class="products"> 
      <ProductCard v-for="product in filteredProducts" :key="product.id"  
:product="product"> 
        <span v-if="product.isFire">Товар огонь! 
�
�
 </span> 
      </ProductCard> 
    </div> 
 
    <p v-if="filteredProducts.length === 0">Товары не найдены</p> 
  </div> 
</template> 
 
<script setup lang="ts"> 
import { ref, computed } from "vue"; 
 
import PriceRange from "./components/PriceRange.vue"; 
import ProductCard from "./components/ProductCard.vue"; 
const products = [ 
{ id: 1, name: "Смартфон", price: 25000, brand: "Xiaomi", isFire: true }, 
{ id: 2, name: "Наушники", price: 14000, brand: "Vivo" }, 
{ id: 3, name: "Часы", price: 18000, brand: "Huawei" }, 
{ id: 4, name: "Ноутбук", price: 75000, brand: "Apple" }, 
]; 
const priceFilter = ref({ min: 0, max: 25000 }); 
function setPriceRange(priceRange: { min: number; max: number }) { 
priceFilter.value.min = priceRange.min; 
priceFilter.value.max = priceRange.max; 
} 
const filteredProducts = computed(() => { 
return products.filter( 
(product) => product.price >= priceFilter.value.min && product.price <= 
priceFilter.value.max 
); 
}); 
const productsCount = computed(() => { 
return `${filteredProducts.value.length} из ${products.length}` 
}); 
</script> 
<style> 
.products { 
display: flex; 
gap: 16px; 
flex-direction: column; 
} 
</style> 