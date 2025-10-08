<script setup>
import { computed, ref } from 'vue';

const cart = ref([]);
const showProduct = ref([]);

const product = {
  // product information similar to the last time
  id:1001,
  title: "Cat Food, 25lb bag",
  description: "A 25 pound bag of irresistible, organic goodness for your cat.",
  price: 2000,
  image: "/assets/images/catz.png",  
  availableItems: 5,   
}



const addToTheCart = () => {
   cart.value.push(product.id);
}

const changePage = () => {
 if (showProduct.value){
  showProduct.value = false;
 }
 else{
  showProduct.value = true;
 }
}


const itemsInTheCart = computed(() => {
 return cart.value.length || '';
});

const availableItemsInCart = computed(() => {
  return product.availableItems > cart.value.length;
  
});


</script>

<template>
<h1>Pet Shop!</h1>
<button v-on:click="changePage">{{ itemsInTheCart }} <i class="fa-solid fa-cart-shopping"></i>Checkout</button>
<br></br>
<div v-if="showProduct">
<img v-bind:src="product.image">
<br></br>
<button v-on:click="addToTheCart" v-if="availableItemsInCart">Add to the cart</button>
<button v-on:click="addToTheCart" v-else disabled="disabled">Add to the cart</button>
<h1 v-text="product.title"></h1>
<p v-text="product.description"></p>
</div>
<div v-else>
  <h1>Welcome to the Checkout page!</h1>
</div>
</template>

<style scoped></style>
