<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UrbanCart | Online Store</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f8f8f8;
  color: #171717;
}

header {
  background: white;
  padding: 22px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #eee;
}

.logo {
  font-size: 27px;
  font-weight: bold;
}

.logo span {
  color: #8a9d36;
}

nav a {
  text-decoration: none;
  color: #222;
  margin-left: 20px;
}

.hero {
  margin: 30px auto;
  width: 90%;
  background: #e9ecdf;
  padding: 65px 8%;
  border-radius: 8px;
}

.hero h1 {
  font-size: 48px;
  max-width: 500px;
}

.hero p {
  color: #555;
  line-height: 1.7;
}

button {
  cursor: pointer;
  border: none;
  padding: 13px 20px;
  background: #171717;
  color: white;
  border-radius: 4px;
}

.search {
  display: block;
  width: 90%;
  max-width: 500px;
  margin: 35px auto;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

h2 {
  margin: 35px 5%;
}

.products {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  padding: 0 5%;
}

.product {
  background: white;
  padding: 15px;
  border-radius: 7px;
  text-align: center;
  border: 1px solid #eee;
}

.product .picture {
  background: #f0f0ed;
  padding: 35px 10px;
  font-size: 65px;
}

.product h3 {
  font-size: 17px;
}

.price {
  font-weight: bold;
  margin: 15px;
}

footer {
  margin-top: 60px;
  background: #171717;
  color: white;
  text-align: center;
  padding: 35px;
}

@media(max-width: 750px) {
  .products {
    grid-template-columns: repeat(2, 1fr);
  }

  header {
    flex-wrap: wrap;
    gap: 15px;
  }

  .hero h1 {
    font-size: 35px;
  }

  nav a {
    margin-left: 8px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">Urban<span>Cart</span>.</div>
  <nav>
    <a href="#">Home</a>
    <a href="#shop">Shop</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero">
  <p>WELCOME TO URBANCART</p>
  <h1>Everything you need. One place.</h1>
  <p>Discover amazing gadgets, electronics and products
  for your everyday lifestyle.</p>
  <button onclick="document.getElementById('shop').scrollIntoView()">
    Explore Products →
  </button>
</section>

<input
  class="search"
  id="search"
  placeholder="Search for products..."
  oninput="searchProducts()"
>

<h2 id="shop">Our Featured Products</h2>

<div class="products" id="products">

  <div class="product">
    <div class="picture">🌌</div>
    <h3>Galaxy Projector</h3>
    <p class="price">R299.00</p>
    <button onclick="addToCart('Galaxy Projector')">Add to Bag</button>
  </div>

  <div class="product">
    <div class="picture">🎧</div>
    <h3>Wireless Headphones</h3>
    <p class="price">R349.00</p>
    <button onclick="addToCart('Wireless Headphones')">Add to Bag</button>
  </div>

  <div class="product">
    <div class="picture">💡</div>
    <h3>LED Strip Lights</h3>
    <p class="price">R199.00</p>
    <button onclick="addToCart('LED Strip Lights')">Add to Bag</button>
  </div>

  <div class="product">
    <div class="picture">⌚</div>
    <h3>Smart Watch</h3>
    <p class="price">R399.00</p>
    <button onclick="addToCart('Smart Watch')">Add to Bag</button>
  </div>

  <div class="product">
    <div class="picture">🔊</div>
    <h3>Bluetooth Speaker</h3>
    <p class="price">R279.00</p>
    <button onclick="addToCart('Bluetooth Speaker')">Add to Bag</button>
  </div>

  <div class="product">
    <div class="picture">📱</div>
    <h3>Phone Stand</h3>
    <p class="price">R99.00</p>
    <button onclick="addToCart('Phone Stand')">Add to Bag</button>
  </div>

  <div class="product">
    <div class="picture">🛋️</div>
    <h3>Room Accessories</h3>
    <p class="price">R229.00</p>
    <button onclick="addToCart('Room Accessories')">Add to Bag</button>
  </div>

  <div class="product">
    <div class="picture">🎵</div>
    <h3>Wireless Earbuds</h3>
    <p class="price">R249.00</p>
    <button onclick="addToCart('Wireless Earbuds')">Add to Bag</button>
  </div>

</div>

<h2>Your Shopping Bag</h2>
<div id="cart" style="padding: 0 5%;">
  Your bag is empty.
</div>

<section id="about" style="padding:30px 5%;">
  <h2>About UrbanCart</h2>
  <p>UrbanCart brings everyday products and exciting gadgets
  together in one convenient online shopping destination.</p>
</section>

<footer id="contact">
  <h2>UrbanCart.</h2>
  <p>Everything you need. One place.</p>
  <p>© 2026 UrbanCart. All rights reserved.</p>
</footer>

<script>
let cart = [];

function addToCart(product) {
  cart.push(product);

  document.getElementById('cart').innerHTML =
    cart.map((item, index) =>
      `<p>${item}
      <button onclick="removeItem(${index})">Remove</button>
      </p>`
    ).join('');
}

function removeItem(index) {
  cart.splice(index, 1);

  document.getElementById('cart').innerHTML =
    cart.length
    ? cart.map((item, index) =>
      `<p>${item}
      <button onclick="removeItem(${index})">Remove</button>
      </p>`
    ).join('')
    : 'Your bag is empty.';
}

function searchProducts() {
  let search = document.getElementById('search').value.toLowerCase();

  document.querySelectorAll('.product').forEach(product => {
    product.style.display =
      product.innerText.toLowerCase().includes(search)
      ? ''
      : 'none';
  });
}
</script>

</body>
</html># urbancart
UrbanCart Online Store
