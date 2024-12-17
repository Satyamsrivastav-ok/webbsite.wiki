Welcome to the webbsite wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FashionWear E-cart</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
      
            <h1 style="font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif; font-size: 50px;">𝐹𝒶𝓈𝒽𝒾𝑜𝓃 𝒲𝑒𝒶𝓇</h1>
        <div class="logo">
            <img src="black-shopping-cart-10933.png" width="40px" style="justify-content: left; text-align: left;">
        </div>
        <nav>
            <ul>
                <li><a href="#products"><b>Shop</b></a></li>
                <li><a href="#cart"><b>Cart</b> <span id="cart-count"></span></a></li>
                <li><a href="#checkout"><b>Checkout</b></a></li>
            </ul>
        </nav>
    </header>

    <main>
        <h2 style="text-align: center;">Shop Our Latest Fashion</h2>
        <!-- Products Section -->
        <section id="products" class="product-list">
           
            
            <div class="product-item">
                <img src="hd.jpg" alt="Hoodie">
                <h3>Casual Hoodie</h3>
                <p>3,499Rs.</p>
                <button class="btn add-to-cart" data-product="Casual Hoodie" data-price="35.00">Add to Cart</button>
            </div>
            <div class="product-item">
                <img src="jeans.jpg" alt="Jeans">
                <h3>Blue Jeans</h3>
                <p>3,199Rs..00</p>
                <button class="btn add-to-cart" data-product="Blue Jeans" data-price="40.00">Add to Cart</button>
            </div>
            <div class="product-item">
                <img src="ts.jpg" alt="T-shirt">
                <h3>Graphic T-shirt</h3>
                <p>1,999Rs..00</p>
                <button class="btn add-to-cart" data-product="Graphic T-shirt" data-price="25.00">Add to Cart</button>
            </div>
            <div class="product-item">
                <img src="lj.jpg" alt="Jacket">
                <h3>Leather Jacket</h3>
                <p>6,499Rs.</p>
                <button class="btn add-to-cart" data-product="Leather Jacket" data-price="80.00">Add to Cart</button>
            </div>
            <div class="product-item">
                <img src="glov.jpg" alt="Gloves">
                <h3>Gloves</h3>
                <p>899Rs.</p>
                <button class="btn add-to-cart" data-product="Gloves" data-price="80.00">Add to Cart</button>
            </div>
            <div class="product-item">
                <img src="shoes.jpg" alt="Shoes">
                <h3>Shoes</h3>
                <p>2,999Rs.</p>
                <button class="btn add-to-cart" data-product="Shoes" data-price="80.00">Add to Cart</button>
            </div>
        </section>

        <!-- Cart Section -->
        <section id="cart" class="cart">
            <h2>Your Cart</h2>
            <div id="cart-items">
                <p>Your cart is empty.</p>
            </div>
            <div class="cart-summary">
                <p>Total: Rs.<span id="cart-total">0.00</span></p>
                <button id="checkout-btn" class="btn">Proceed to Checkout</button>
            </div>
        </section>

        <!-- Checkout Section -->
        <section id="checkout" class="checkout">
            <h2>Checkout</h2>
            <form>
                <div class="form-group">
                    <label for="name">Full Name</label>
                    <input type="text" id="name" required>
                </div>
                <div class="form-group">
                    <label for="address">Shipping Address</label>
                    <input type="text" id="address" required>
                </div>
                <div class="form-group">
                    <label for="card">Credit Card Number</label>
                    <input type="text" id="card" required>
                </div>
                <button type="submit" class="btn">Complete Purchase</button>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2024 FashionWear E-cart</p>
    </footer>

    <script src="js/script.js"></script>

</body>
* Global Styles */
body {
    font-family: Arial, sans-serif;
    background-color: #3498db;
    margin: 0;
    padding: 0;
}

header {
    background-color: #f1c40f;
    color: rgb(94, 29, 103);
    padding: 20px;
    text-align: center;
}

header .logo h1 {
    margin: 0;
}

nav ul {
    list-style: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    color: rgb(0, 0, 0);
    text-decoration: none;
}

h2 {
    color: #333;
}

/* Product Section */
.product-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-around;
    margin: 20px;
}

.product-item {
    background-color: white;
    border: 1px solid #ddd;
    width: 250px;
    padding: 15px;
    text-align: center;
    margin-bottom: 20px;
    border-radius: 10px;
}
.product-item:hover{
    scale: 102%;
}
.product-item img {
    width: 100%;
    height: auto;
    border-radius: 5px;
}

.product-item h3 {
    margin: 15px 0;
}

.product-item .btn {
    background-color: #333;
    color: white;
    padding: 10px;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}

.product-item .btn:hover {
    background-color: #555;
}

/* Cart Section */
.cart {
    margin: 40px 0;
    text-align: center;
}

.cart .cart-summary {
    margin-top: 20px;
}

.cart .btn {
    background-color: #333;
    color: white;
    padding: 15px 30px;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}

.cart .btn:hover {
    background-color: #555;
}

/* Checkout Section */
.checkout {
    width: 50%;
    margin: 40px auto;
    padding: 20px;
    background-color: rgb(71, 208, 110);
    background: linear-gradient(rgb(66, 227, 141),rgb(136, 216, 133));
    border-radius: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.checkout .form-group {
    margin-bottom: 20px;
}

.checkout .form-group label {
    display: block;
    font-size: 14px;
    margin-bottom: 5px;
}

.checkout .form-group input {
    width: 100%;
    padding: 10px;
    border-radius: 5px;
    border: 1px solid #5029cf;
    font-size: 16px;
}

footer {
    background-color: #333;
    color: white;
    text-align: center;
    padding: 10px 0;
    margin-top: 40px;
}
button
{
    background-color: #5a53e5;
    color: white;
    border: 2px solid black;
    justify-content: center;
    text-align: center;
}
