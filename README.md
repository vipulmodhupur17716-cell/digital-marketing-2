# digital-marketing-2
<!DOCTYPE html>
<html>
<head>
  <title>Vipul's Food Hub</title>

  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      font-family: Arial;
      background: #f1f3f6;
    }

    /* APP CONTAINER */
    .app {
      max-width: 420px;
      margin: auto;
      background: white;
      min-height: 100vh;
      position: relative;
    }

    /* HEADER */
    .header {
      background: #0c831f;
      color: white;
      padding: 15px;
      text-align: center;
    }

    .header h2 {
      margin: 0;
    }

    /* DELIVERY BAR */
    .delivery {
      background: yellow;
      text-align: center;
      padding: 8px;
      font-weight: bold;
    }

    /* PRODUCTS */
    .container {
      padding: 10px;
      padding-bottom: 80px;
    }

    .product {
      display: flex;
      background: white;
      padding: 10px;
      margin-bottom: 10px;
      border-radius: 12px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    .product img {
      width: 75px;
      height: 75px;
      border-radius: 10px;
      margin-right: 10px;
    }

    .details {
      flex: 1;
    }

    .details h3 {
      margin: 0;
      font-size: 16px;
    }

    .details p {
      margin: 5px 0;
      font-size: 12px;
      color: gray;
    }

    .price {
      font-weight: bold;
      margin-top: 5px;
    }

    button {
      background: #0c831f;
      color: white;
      border: none;
      padding: 5px 10px;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 5px;
    }

    /* CART FLOAT BUTTON */
    .cart-btn {
      position: fixed;
      bottom: 60px;
      left: 50%;
      transform: translateX(-50%);
      background: #0c831f;
      color: white;
      padding: 12px 20px;
      border-radius: 30px;
      font-weight: bold;
      cursor: pointer;
    }

    /* CART PANEL */
    .cart {
      position: fixed;
      bottom: 0;
      left: 0;
      width: 100%;
      max-width: 420px;
      background: white;
      border-top-left-radius: 15px;
      border-top-right-radius: 15px;
      padding: 15px;
      display: none;
      box-shadow: 0 -2px 10px rgba(0,0,0,0.2);
    }

    /* BOTTOM NAV */
    .nav {
      position: fixed;
      bottom: 0;
      width: 100%;
      max-width: 420px;
      background: white;
      display: flex;
      justify-content: space-around;
      padding: 10px;
      border-top: 1px solid #ddd;
    }

    .nav div {
      text-align: center;
      font-size: 12px;
      cursor: pointer;
    }
  </style>
</head>

<body>

<div class="app">

  <div class="header">
    <h2>🍽️ Vipul's Food Hub</h2>
    <small>📞 9876543210</small>
  </div>

  <div class="delivery">⚡ Delivery in 10–15 mins</div>

  <div class="container" id="products"></div>

</div>

<!-- CART BUTTON -->
<div class="cart-btn" onclick="toggleCart()">
🛒 View Cart
</div>

<!-- CART PANEL -->
<div class="cart" id="cartBox">
  <h3>Your Cart</h3>
  <ul id="cartItems"></ul>
  <h3 id="total">Total: ₹0</h3>
  <button onclick="payNow()">💳 Pay</button>
</div>

<!-- NAVBAR -->
<div class="nav">
  <div>🏠<br>Home</div>
  <div onclick="toggleCart()">🛒<br>Cart</div>
  <div>📦<br>Orders</div>
  <div>👤<br>Profile</div>
</div>

<script>

// PRODUCTS
const items = [
  {name:"Burger", price:80, img:"https://source.unsplash.com/80x80/?burger", desc:"Juicy grilled burger"},
  {name:"Pizza", price:150, img:"https://source.unsplash.com/80x80/?pizza", desc:"Cheesy pizza"},
  {name:"Sandwich", price:60, img:"https://source.unsplash.com/80x80/?sandwich", desc:"Toasted sandwich"},
  {name:"Maggi", price:50, img:"https://source.unsplash.com/80x80/?noodles", desc:"Masala noodles"},
  {name:"Cold Coffee", price:90, img:"https://source.unsplash.com/80x80/?coffee", desc:"Chilled coffee"},
  {name:"Chai", price:20, img:"https://source.unsplash.com/80x80/?tea", desc:"Indian tea"}
];

let cart = JSON.parse(localStorage.getItem("cart")) || [];

// RENDER
items.forEach(item => {
  let div = document.createElement("div");
  div.className = "product";

  div.innerHTML = `
    <img src="${item.img}">
    <div class="details">
      <h3>${item.name}</h3>
      <p>${item.desc}</p>
      <div class="price">₹${item.price}</div>
      <button onclick="addToCart('${item.name}', ${item.price})">Add</button>
    </div>
  `;

  document.getElementById("products").appendChild(div);
});

// ADD
function addToCart(name, price){
  cart.push({name, price});
  localStorage.setItem("cart", JSON.stringify(cart));
  updateCart();
}

// UPDATE
function updateCart(){
  let list = document.getElementById("cartItems");
  list.innerHTML = "";
  let total = 0;

  cart.forEach((item,i)=>{
    total += item.price;

    let li = document.createElement("li");
    li.innerHTML = `${item.name} - ₹${item.price} 
    <button onclick="removeItem(${i})">❌</button>`;
    list.appendChild(li);
  });

  document.getElementById("total").innerText = "Total: ₹" + total;
}

// REMOVE
function removeItem(i){
  cart.splice(i,1);
  localStorage.setItem("cart", JSON.stringify(cart));
  updateCart();
}

// TOGGLE CART
function toggleCart(){
  let box = document.getElementById("cartBox");
  box.style.display = box.style.display === "block" ? "none" : "block";
}

// PAYMENT
function payNow(){
  alert("Connect Razorpay here 💳");
}

updateCart();

</script>

</body>
</html>
