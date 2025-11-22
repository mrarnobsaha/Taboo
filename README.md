# Taboo
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trendy Threads - Clothing Store</TABOO>
    <style>
        /* Reset default styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f4;
        }

        /* Header Styles */
        header {
            background-color: #333;
            color: #fff;
            padding: 1rem;
            text-align: center;
        }

        header h1 {
            margin-bottom: 0.5rem;
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            gap: 1rem;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            transition: background-color 0.3s;
        }

        nav a:hover {
            background-color: #555;
        }

        /* Hero Section */
        #hero {
            background: url('https://via.placeholder.com/1200x400?text=Hero+Image') no-repeat center/cover;
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            text-align: center;
        }

        #hero .hero-content {
            background: rgba(0, 0, 0, 0.5);
            padding: 2rem;
            border-radius: 10px;
        }

        #hero h2 {
            margin-bottom: 1rem;
        }

        #hero button {
            background-color: #ff6347;
            color: #fff;
            border: none;
            padding: 1rem 2rem;
            font-size: 1.2rem;
            cursor: pointer;
            border-radius: 5px;
            transition: background-color 0.3s;
        }

        #hero button:hover {
            background-color: #e5533c;
        }

        /* Products Section */
        #products {
            padding: 2rem;
            text-align: center;
        }

        #products h2 {
            margin-bottom: 2rem;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .product {
            background: #fff;
            padding: 1rem;
            border-radius: 10px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
            text-align: center;
        }

        .product img {
            max-width: 100%;
            height: auto;
            border-radius: 5px;
        }

        .product h3 {
            margin: 1rem 0 0.5rem;
        }

        .product p {
            font-weight: bold;
            color: #ff6347;
        }

        .product button {
            background-color: #333;
            color: #fff;
            border: none;
            padding: 0.5rem 1rem;
            cursor: pointer;
            border-radius: 5px;
            margin-top: 1rem;
            transition: background-color 0.3s;
        }

        .product button:hover {
            background-color: #555;
        }

        /* Footer Styles */
        footer {
            background-color: #333;
            color: #fff;
            text-align: center;
            padding: 1rem;
            margin-top: 2rem;
        }

        /* Cart Modal */
        #cart-modal {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: #fff;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
            z-index: 1000;
            width: 80%;
            max-width: 400px;
        }

        #cart-modal h2 {
            margin-bottom: 1rem;
        }

        #cart-items {
            list-style: none;
            margin-bottom: 1rem;
        }

        #cart-items li {
            margin-bottom: 0.5rem;
        }

        #close-cart {
            background-color: #ff6347;
            color: #fff;
            border: none;
            padding: 0.5rem 1rem;
            cursor: pointer;
            border-radius: 5px;
        }

        #close-cart:hover {
            background-color: #e5533c;
        }

        /* Overlay */
        #overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 999;
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>Trendy Threads</h1>
        <nav>
            <ul>
                <li><a href="#hero">Home</a></li>
                <li><a href="#products">Shop</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
                <li><a id="cart-link" href="#">Cart (0)</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="hero">
        <div class="hero-content">
            <h2>Welcome to Trendy Threads</h2>
            <p>Discover the latest fashion trends at unbeatable prices!</p>
            <button onclick="scrollToProducts()">Shop Now</button>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products">
        <h2>Our Latest Collections</h2>
        <div class="product-grid">
            <div class="product">
                <img src="https://via.placeholder.com/250x300?text=Shirt" alt="Shirt">
                <h3>Stylish Shirt</h3>
                <p>$29.99</p>
                <button onclick="addToCart('Stylish Shirt', 29.99)">Add to Cart</button>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/250x300?text=Jeans" alt="Jeans">
                <h3>Comfortable Jeans</h3>
                <p>$49.99</p>
                <button onclick="addToCart('Comfortable Jeans', 49.99)">Add to Cart</button>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/250x300?text=Dress" alt="Dress">
                <h3>Elegant Dress</h3>
                <p>$59.99</p>
                <button onclick="addToCart('Elegant Dress', 59.99)">Add to Cart</button>
            </div>
            <div class="product">
                <img src="https://via.placeholder.com/250x300?text=Jacket" alt="Jacket">
                <h3>Warm Jacket</h3>
                <p>$79.99</p>
                <button onclick="addToCart('Warm Jacket', 79.99)">Add to Cart</button>
            </div>
            <!-- Add more products as needed -->
        </div>
    </section>

    <!-- About Section -->
    <section id="about" style="padding: 2rem; text-align: center;">
        <h2>About Us</h2>
        <p>We are a passionate team dedicated to bringing you the best in fashion. Our collections are curated with care to ensure quality and style.</p>
    </section>

    <!-- Contact Section -->
    <section id="contact" style="padding: 2rem; text-align: center;">
        <h2>Contact Us</h2>
        <p>Email: info@trendythreads.com</p>
        <p>Phone: (123) 456-7890</p>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 Trendy Threads. All rights reserved.</p>
    </footer>

    <!-- Cart Modal -->
    <div id="overlay"></div>
    <div id="cart-modal">
        <h2>Your Cart</h2>
        <ul id="cart-items"></ul>
        <p id="cart-total">Total: $0.00</p>
        <button id="close-cart">Close</button>
    </div>

    <script>
        let cart = [];
        let total = 0;

        function scrollToProducts() {
            document.getElementById('products').scrollIntoView({ behavior: 'smooth' });
        }

        function addToCart(item, price) {
            cart.push({ item, price });
            total += price;
            updateCartCount();
            alert(`${item} added to cart!`);
        }

        function updateCartCount() {
            document.getElementById('cart-link').textContent = `Cart (${cart.length})`;
        }

        function showCart() {
            const cartItems = document.getElementById('cart-items');
            cartItems.innerHTML = '';
            cart.forEach(({ item, price }) => {
                const li = document.createElement('li');
                li.textContent = `${item} - $${price.toFixed(2)}`;
                cartItems.appendChild(li);
            });
            document.getElementById('cart-total').textContent = `Total: $${total.toFixed(2)}`;
            document.getElementById('overlay').style.display = 'block';
            document.getElementById('cart-modal').style.display = 'block';
        }

        function closeCart() {
            document.getElementById('overlay').style.display = 'none';
            document.getElementById('cart-modal').style.display = 'none';
        }

        document.getElementById('cart-link').addEventListener('click', (e) => {
            e.preventDefault();
            showCart();
        });

        document.getElementById('close-cart').addEventListener('click', closeCart);
        document.getElementById('overlay').addEventListener('click', closeCart);
    </script>
</body>
</html>
```
