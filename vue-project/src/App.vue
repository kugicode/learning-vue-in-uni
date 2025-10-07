<script setup>
import { ref } from 'vue';

const cart = ref([]);

const product = {
  // product information similar to the last time
  id:1001,
  title: "Cat Food, 25lb bag",
  description: "A 25 pound bag of irresistible, organic goodness for your cat.",
  price: 2000,
  image: "/assets/images/catz.png",     
}



const addToTheCart = () => {
  console.log(cart.value);
  return cart.value.push(product.id);
}


</script>

<template>
<h1>Pet Shop!</h1>
<button>Checkout</button>
<br></br>
<img v-bind:src="product.image">
<br></br>
<button v-on:click="addToTheCart">Add to the cart</button>
<h1 v-text="product.title"></h1>
<p v-text="product.description"></p>
</template>

<style scoped></style>
