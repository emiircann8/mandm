<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>My Store</title>
  <link rel="stylesheet" href="assets/style.css">
</head>
<body>
  <header class="site-header">
    <h1>My Store</h1>
    <div class="cart" id="cartBtn">Cart (<span id="cartCount">0</span>)</div>
  </header>
  <main>
    <section id="products" class="product-grid"></section>
    <aside id="cart" class="cart-panel hidden">
      <h2>Your Cart</h2>
      <ul id="cartItems"></ul>
      <div class="cart-total">Total: <span id="cartTotal">0.00</span></div>
      <button id="checkoutBtn">Checkout (coming soon)</button>
      <button id="closeCart">Close</button>
    </aside>
  </main>
  <template id="productTpl">
    <article class="product">
      <img class="product-img" src="" alt="">
      <h3 class="product-title"></h3>
      <div class="product-price"></div>
      <p class="product-desc"></p>
      <button class="addBtn">Add to Cart</button>
    </article>
  </template>
  <script src="assets/app.js"></script>
</body>
</html>
