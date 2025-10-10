<script setup>
import { computed, ref } from 'vue';

const cart = ref([]);
const showProduct = ref([]);
const order = ref({
firstName: '',
lastName:'',
address:'',
city:'',
state:'',
zip:'',
method: 'Home',
sendGift: 'Send as a gift',
dontSendGift: 'Do not send as a gift'
});

const states =  ref({
AL: 'Alabama',
AR: 'Arizona',
CA: 'California',
NV: 'Nevada'
});

const product = {
  // product information similar to the last time
  id:1001,
  title: "Cat Food, 25lb bag",
  description: "A 25 pound bag of irresistible, organic goodness for your cat.",
  price: 2000,
  image: "/assets/images/catz.png",  
  availableItems: 5,   
}

const submitForm = () => {
  alert("Order submitted!");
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
  <h2>Checkout</h2>
  <p>
    <strong>First Name:</strong>
    <input type="text" v-model="order.firstName"/>
  </p>
  <p>
    <strong>Last Name:</strong>
    <input type="text" v-model="order.lastName">
  </p>
  <p>
    <strong>Address:</strong>
    <input type="text" v-model="order.address">
  </p>
  <p>
    <strong>City:</strong>
    <input type="text" v-model="order.city">
  </p>
  <p>
    <strong>State:</strong>
    <select name="city" v-model="order.state">
    <option disabled value="">State</option>
    <!-- <option v-bind:value="states.AL">AL</option>
    <option v-bind:value="states.AR">AR</option>
    <option v-bind:value="states.CA">CA</option>
    <option v-bind:value="states.NV">NV</option> -->
    <option v-for="state in states">
      {{ state }}
    </option>
    </select>
    <p>
      <strong>Zip / Postal Code:</strong>
      <input type="number" v-model.number="order.zip">
    </p>
  </p>
  <p>
    <input type="checkbox" id="gift" value="true" v-model="order.gift"
    v-bind:true-value="order.sendGift"
    v-bind:false-value="order.dontSendGift">
    <label for="gift" >Ship as gift?</label>
  </p>
  <p>
    <input type="radio" id="home" value="Home" v-model="order.method">
    <label for="home">Home</label>
    <input type="radio" id="business" value="Business" v-model="order.method">
    <label for="business">Business</label>
  </p>
<h2>Order information</h2>
<p>First Name: {{ order.firstName }}</p>
<p>Last Name: {{ order.lastName }}</p>
<p>Address: {{ order.address }}</p>
<p>City: {{ order.city }}</p>
<p>State: {{ order.state }}</p>
<p>Zip: {{ order.zip }}</p>
<p>Gift? {{order.gift}}</p>
<p>Method: {{ order.method }}</p>
<button v-on:click="submitForm">Place order</button>
</div>
</template>

<style scoped></style>
