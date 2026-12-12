# restaurant-mini-project
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VELORA | Fine Dining</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600;700&family=Poppins:wght@300;400;500&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #17130f;
    color: #fff;
    font-family: 'Poppins', sans-serif;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background: #17130f;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    color: #d6ad72;
    font-family: 'Playfair Display', serif;
    font-size: 30px;
    letter-spacing: 4px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 14px;
}

nav a:hover {
    color: #d6ad72;
}

.hero {
    min-height: 85vh;
    background:
    linear-gradient(rgba(0,0,0,.55),rgba(0,0,0,.65)),
    url('https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=1600');
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    padding: 8%;
}

.hero-content {
    max-width: 650px;
}

.hero small {
    color: #d6ad72;
    letter-spacing: 5px;
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: 65px;
    margin: 20px 0;
}

.hero p {
    color: #ddd;
    line-height: 1.8;
}

.btn {
    display: inline-block;
    background: #c69a60;
    color: #17130f;
    padding: 14px 30px;
    margin-top: 25px;
    text-decoration: none;
    border: none;
    cursor: pointer;
    font-weight: 500;
}

.btn:hover {
    background: white;
}

section {
    padding: 85px 8%;
}

.section-title {
    text-align: center;
    margin-bottom: 45px;
}

.section-title small {
    color: #c69a60;
    letter-spacing: 4px;
}

.section-title h2 {
    font-family: 'Playfair Display', serif;
    font-size: 42px;
    margin-top: 12px;
}

.about {
    display: flex;
    align-items: center;
    gap: 50px;
}

.about img {
    width: 48%;
    border-radius: 5px;
}

.about-text h2 {
    font-family: 'Playfair Display', serif;
    font-size: 40px;
    color: #d6ad72;
    margin-bottom: 20px;
}

.about-text p {
    color: #ccc;
    line-height: 2;
}

.menu-container {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 30px;
}

.food-card {
    background: #282019;
    border-radius: 8px;
    overflow: hidden;
    transition: .3s;
}

.food-card:hover {
    transform: translateY(-8px);
}

.food-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
}

.food-info {
    padding: 22px;
}

.food-info h3 {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
}

.food-info p {
    color: #bbb;
    font-size: 13px;
    margin: 12px 0;
}

.price {
    color: #d6ad72;
    font-size: 20px;
}

.add-btn {
    display: block;
    width: 100%;
    padding: 10px;
    margin-top: 15px;
    background: transparent;
    border: 1px solid #c69a60;
    color: #d6ad72;
    cursor: pointer;
}

.add-btn:hover {
    background: #c69a60;
    color: black;
}

.reservation {
    background: #282019;
    text-align: center;
}

.reservation form {
    max-width: 550px;
    margin: auto;
}

.reservation input,
.reservation select {
    width: 100%;
    padding: 15px;
    margin: 10px 0;
    background: #17130f;
    border: 1px solid #68533d;
    color: white;
}

footer {
    background: #100d0a;
    text-align: center;
    padding: 30px;
    color: #aaa;
}

footer span {
    color: #d6ad72;
}

@media(max-width:768px) {
    header {
        flex-direction: column;
        gap: 18px;
    }

    nav a {
        margin: 7px;
        font-size: 12px;
    }

    .hero h1 {
        font-size: 42px;
    }

    .about {
        flex-direction: column;
    }

    .about img {
        width: 100%;
    }

    .section-title h2 {
        font-size: 32px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">VELORA.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#menu">Menu</a>
        <a href="#reservation">Reservation</a>
    </nav>
</header>

<!-- HOME -->

<div class="hero" id="home">
    <div class="hero-content">
        <small>WELCOME TO VELORA</small>
        <h1>Where Taste Meets Elegance.</h1>
        <p>
            Experience extraordinary flavours,
            beautiful ambience and unforgettable
            dining moments.
        </p>
        <a href="#menu" class="btn">EXPLORE MENU</a>
    </div>
</div>

<!-- ABOUT -->

<section class="about" id="about">

    <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=900"
    alt="Restaurant interior">

    <div class="about-text">
        <small style="color:#d6ad72;">OUR STORY</small>
        <h2>A Little Taste of Luxury</h2>
        <p>
            At VELORA, we believe food is an art.
            Our chefs create delicious dishes using
            fresh ingredients and passion.

            Every meal is an experience made
            with love, elegance and perfection.
        </p>
    </div>

</section>

<!-- MENU -->

<section id="menu">

    <div class="section-title">
        <small>OUR SPECIALITIES</small>
        <h2>Discover Our Menu</h2>
    </div>

    <div class="menu-container">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=700">
            <div class="food-info">
                <h3>Italian Pasta</h3>
                <p>Creamy pasta with herbs and fresh flavours.</p>
                <div class="price">₹249</div>
                <button class="add-btn" onclick="addCart('Italian Pasta',249)">Add to Cart</button>
            </div>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=700">
            <div class="food-info">
                <h3>Classic Burger</h3>
                <p>Freshly made burger with special sauce.</p>
                <div class="price">₹199</div>
                <button class="add-btn" onclick="addCart('Classic Burger',199)">Add to Cart</button>
            </div>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1604382355076-af4b0eb60143?w=700">
            <div class="food-info">
                <h3>Italian Pizza</h3>
                <p>Delicious cheese pizza with fresh toppings.</p>
                <div class="price">₹299</div>
                <button class="add-btn" onclick="addCart('Italian Pizza',299)">Add to Cart</button>
            </div>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=700">
            <div class="food-info">
                <h3>Chocolate Dessert</h3>
                <p>Rich chocolate dessert for sweet moments.</p>
                <div class="price">₹149</div>
                <button class="add-btn" onclick="addCart('Chocolate Dessert',149)">Add to Cart</button>
            </div>
        </div>

    </div>

    <div style="text-align:center;margin-top:35px;color:#d6ad72;">
        Cart Items: <span id="cartCount">0</span>
        &nbsp; | &nbsp;
        Total: ₹<span id="cartTotal">0</span>
    </div>

</section>

<!-- RESERVATION -->

<section class="reservation" id="reservation">

    <div class="section-title">
        <small>BOOK YOUR TABLE</small>
        <h2>Make A Reservation</h2>
    </div>

    <form onsubmit="bookTable(event)">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <input type="date" required>
        <select required>
            <option value="">Select Guests</option>
            <option>1 Guest</option>
            <option>2 Guests</option>
            <option>3 Guests</option>
            <option>4 Guests</option>
            <option>5 Guests</option>
        </select>

        <button class="btn" type="submit">
            BOOK NOW
        </button>
    </form>

</section>

<footer>
    <h2 class="logo">VELORA.</h2>
    <p>Fine Dining | Beautiful Memories</p>
    <p>© 2026 VELORA Restaurant. All Rights Reserved.</p>
    <p>Made with <span>♥</span> for food lovers.</p>
</footer>

<script>

let count = 0;
let total = 0;

function addCart(name, price) {
    count++;
    total += price;

    document.getElementById("cartCount").innerText = count;
    document.getElementById("cartTotal").innerText = total;

    alert(name + " added to cart!");
}

function bookTable(event) {
    event.preventDefault();
    alert("Your table reservation request has been submitted!");
}

</script>

</body>
</html>
