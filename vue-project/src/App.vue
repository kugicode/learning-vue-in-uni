<script setup>
import { computed, ref } from 'vue';

const cart = ref([]);
const showProduct = ref(true);
const order = ref({
  firstName: '',
  lastName: '',
  address: '',
  city: '',
  state: '',
  zip: '',
  method: 'Home',
  sendGift: 'Send as a gift',
  dontSendGift: 'Do not send as git',
});

const states = ref({
  AL: 'Alabama',
  AR: 'Arizona',
  CA: 'California',
  NV: 'Nevada'
});

const products = ref([
  {
    id: 1001,
    title: "Cat Food, 25lb bag",
    description: "A 25 pound bag of irresistible, organic goodness for your cat.",
    price: 20.00,
    image: "/assets/images/catfood.png",
    availableItems: 10,
    rating: 3,
  },
  {
    id: 1002,
    title: "Loi",
    description: "Friendly cat that loves to cuddle.",
    price: 18.00,
    image: "/assets/images/catz.png",
    availableItems: 10,
    rating: 3,
  },
  {
    id: 1003,
    title: "Cat Scratcher",
    description: "A durable scratching post to keep your cat's claws healthy and your furniture safe.",
    price: 10.50,
    image: "/assets/images/catscratcher.jpg",
    availableItems: 5,
    rating: 4,
  },
  {
    id: 1004,
    title: "Laser Pointer Toy",
    description: "An exciting laser pointer to keep your cat active and entertained for hours.",
    price: 5.50,
    image: "/assets/images/laser.png",
    availableItems: 25,
    rating: 5,
  }
]);

const submitForm = () => {
  alert("Order submitted!");
}

const changePage = () => {
  showProduct.value = !showProduct.value;
}

const itemsInTheCart = computed(() => {
  return cart.value.length;
});

const addToTheCart = (product) => {
  const productInStock = products.value.find(p => p.id === product.id);
  if (productInStock && productInStock.availableItems > 0) {
    productInStock.availableItems--;
    cart.value.push(product.id);
  }
};

const sortedProducts = computed(() => {
  // Create a copy so you don't change the original `products` array
  const newProduct = products.value.slice(); 
  
  // Now, sort the copy using the correct compare function
  newProduct.sort((a, b) => a.price - b.price);

  return newProduct;
});
</script>

<template>
  <h1>Pet Shop!</h1>
  <button @click="changePage">
    {{ itemsInTheCart }}
    <i class="fa-solid fa-cart-shopping"></i> Checkout
  </button>
  <br>
  
<div v-if="showProduct">
  <div v-for="sortedProduct in sortedProducts" :key="sortedProduct.id">
    <h2>{{ sortedProduct.title }}</h2>
    <img :src="sortedProduct.image" alt="Product image">
    <p>{{ sortedProduct.description }}</p>
    <p>Price: ${{ sortedProduct.price }}</p>

    <button @click="addToTheCart(sortedProduct)" :disabled="sortedProduct.availableItems === 0">Add to the cart</button>

    <span v-if="sortedProduct.availableItems === 0">All out!</span>
    <span v-else-if="sortedProduct.availableItems < 5">Only {{ sortedProduct.availableItems }} left!</span>
    <span v-else>Buy now!</span>
    
    <p>
      <span v-for="n in sortedProduct.rating"><i class="fa-solid fa-star"></i></span>
      <span v-for="n in 5 - sortedProduct.rating"><i class="fa-regular fa-star"></i></span>
    </p>
    <hr>
  </div>
</div>

  <div v-else>
    <h1>Welcome to the Checkout page!</h1>
    <h2>Checkout</h2>
    <p>
      <strong>First Name:</strong>
      <input type="text" v-model="order.firstName" />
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
        <option v-for="(value, key) in states" :key="key" :value="key">
          {{ value }}
        </option>
      </select>
    </p>
    <p>
      <strong>Zip / Postal Code:</strong>
      <input type="number" v-model.number="order.zip">
    </p>
    <p>
      <input type="checkbox" id="gift" v-model="order.gift"
        :true-value="order.sendGift"
        :false-value="order.dontSendGift">
      <label for="gift">Ship as gift?</label>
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
    <p>Gift? {{ order.gift }}</p>
    <p>Method: {{ order.method }}</p>
    <button @click="submitForm">Place order</button>
  </div>
</template>

<style scoped></style>