# plpeneQ8.github.io
We make realestic paper model of planes and phones with a very high quality, only available in Kuwait,cash payment only
index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Plpene Store</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2; /* light gray background */
      color: #333;
      padding: 15px;
    }

    h1, h2 {
      text-align: center;
    }

    input, button, textarea {
      width: 100%;
      padding: 10px;
      margin: 6px 0;
      border-radius: 6px;
      border: 1px solid #ccc;
      font-size: 16px;
    }

    button {
      background: #555; /* luxury dark gray button */
      color: #fff;
      cursor: pointer;
      font-weight: bold;
      transition: 0.3s;
    }

    button:hover {
      background: #333;
    }

    .product, .cart, .order-form {
      background: #fff;
      border-radius: 10px;
      padding: 15px;
      margin-bottom: 20px;
      box-shadow: 0px 4px 8px rgba(0,0,0,0.1);
    }

    img {
      width: 100%;
      border-radius: 10px;
    }

    .hidden { display: none; }

    .price {
      font-weight: bold;
      color: #222;
    }
  </style>
</head>
<body>

<h1>Plpene Store</h1>
<p style="text-align:center;">We make realistic paper models of phones and planes</p>

<!-- SEARCH -->
<input type="text" id="searchBox" placeholder="🔍 Search products..." onkeyup="searchProduct()">

<!-- PRODUCTS -->
<div id="products">

  <div class="product">
    <h2 class="prod-name">Iphone X</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone X">
    <p class="price">Price: 1 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone X')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 11</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 11">
    <p class="price">Price: 1 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 11')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 12 Pro Max</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 12 Pro Max">
    <p class="price">Price: 1 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 12 Pro Max')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 13 Pro</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 13 Pro">
    <p class="price">Price: 2 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 13 Pro')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 14</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 14">
    <p class="price">Price: 2 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 14')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 15 Pro Max</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 15 Pro Max">
    <p class="price">Price: 2.5 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 15 Pro Max')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 16 E</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 16 E">
    <p class="price">Price: 1 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 16 E')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 16 Pro Max</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 16 Pro Max">
    <p class="price">Price: 3 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 16 Pro Max')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 17 Air</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 17 Air">
    <p class="price">Price: 3 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 17 Air')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Iphone 17 Pro Max</h2>
    <img src="https://via.placeholder.com/400x250" alt="Iphone 17 Pro Max">
    <p class="price">Price: 3 KD (Cash on delivery)</p>
    <button onclick="addToCart('Iphone 17 Pro Max')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">B737</h2>
    <img src="https://via.placeholder.com/400x250" alt="B737">
    <p class="price">Price: 5 KD (Cash on delivery)</p>
    <button onclick="addToCart('B737')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">B757</h2>
    <img src="https://via.placeholder.com/400x250" alt="B757">
    <p class="price">Price: 5 KD (Cash on delivery)</p>
    <button onclick="addToCart('B757')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">B747</h2>
    <img src="https://via.placeholder.com/400x250" alt="B747">
    <p class="price">Price: 8 KD (Cash on delivery)</p>
    <button onclick="addToCart('B747')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">B777</h2>
    <img src="https://via.placeholder.com/400x250" alt="B777">
    <p class="price">Price: 9 KD (Cash on delivery)</p>
    <button onclick="addToCart('B777')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">B787</h2>
    <img src="https://via.placeholder.com/400x250" alt="B787">
    <p class="price">Price: 9 KD (Cash on delivery)</p>
    <button onclick="addToCart('B787')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">A320</h2>
    <img src="https://via.placeholder.com/400x250" alt="A320">
    <p class="price">Price: 3 KD (Cash on delivery)</p>
    <button onclick="addToCart('A320')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">A330</h2>
    <img src="https://via.placeholder.com/400x250" alt="A330">
    <p class="price">Price: 5 KD (Cash on delivery)</p>
    <button onclick="addToCart('A330')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">A350</h2>
    <img src="https://via.placeholder.com/400x250" alt="A350">
    <p class="price">Price: 7 KD (Cash on delivery)</p>
    <button onclick="addToCart('A350')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">A380</h2>
    <img src="https://via.placeholder.com/400x250" alt="A380">
    <p class="price">Price: 10 KD (Cash on delivery)</p>
    <button onclick="addToCart('A380')">Add to Cart</button>
  </div>

  <div class="product">
    <h2 class="prod-name">Private Jet</h2>
    <img src="https://via.placeholder.com/400x250" alt="Private Jet">
    <p class="price">Price: 5 KD (Cash on delivery)</p>
    <button onclick="addToCart('Private Jet')">Add to Cart</button>
  </div>

</div>

<!-- CART -->
<div class="cart hidden" id="cart">
  <h2>Cart</h2>
  <ul id="cartItems"></ul>
  <button onclick="showForm()">Complete Order</button>
</div>

<!-- ORDER FORM -->
<div class="order-form hidden" id="orderForm">
  <h2>Enter Delivery Location</h2>
  <form action="https://formsubmit.co/plpene575@gmail.com" method="POST">
    <input type="text" name="state" placeholder="State" required>
    <input type="text" name="area" placeholder="Area" required>
    <input type="text" name="block" placeholder="Block">
    <input type="text" name="street" placeholder="Street">
    <input type="text" name="building" placeholder="Building Number">
    <input type="tel" name="phone" placeholder="Phone Number" required>
    <input type="hidden" name="order" id="orderSummary">
    <p>Payment method: Cash on delivery 💵</p>
    <button type="submit">Send Order</button>
  </form>
  <p style="font-size:12px;opacity:0.7;">We will contact you to confirm the order.</p>
</div>

<script>
  let cart = [];

  function addToCart(product) {
    cart.push(product);
    document.getElementById("cartItems").innerHTML = cart.map(item => `<li>${item}</li>`).join('');
    document.getElementById("cart").classList.remove("hidden");
    alert(product + " added to cart!");
  }

  function showForm() {
    document.getElementById("orderForm").classList.remove("hidden");
    document.getElementById("orderSummary").value = cart.join(", ");
  }

  function searchProduct() {
    let input = document.getElementById("searchBox").value.toLowerCase();
    let products = document.querySelectorAll(".product");
    products.forEach(product => {
      let name = product.querySelector(".prod-name").textContent.toLowerCase();
      product.style.display = name.includes(input) ? "" : "none";
    });
  }
</script>

</body>
</html>