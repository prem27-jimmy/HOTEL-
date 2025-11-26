<!-- Room Card 3 -->
            <div class="room-card">
                <img src="https://via.placeholder.com/350x200" alt="Room 3">
                <h3>Family Room</h3>
                <p>Price: ₹3800 / Night</p>

                <label>Check-in Date:</label>
                <input type="date">

                <label>Check-out Date:</label>
                <input type="date">

                <a href="payment.html" class="book-btn">Book Now</a>
            </div>

        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2025 Hotel Paradise | All Rights Reserved</p>
    </footer>

</body>
</html>
/* General */
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f7f7f7;
}

/* Navbar */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 40px;
    background: #333;
    color: white;
}

.navbar ul {
    list-style: none;
    display: flex;
}

.navbar ul li {
    margin-left: 20px;
}

.navbar ul li a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

.logo {
    font-size: 22px;
    font-weight: bold;
}

/* Hero Section */
.hero {
    height: 60vh;
    background: url('https://via.placeholder.com/1200x500') center/cover no-repeat;
    color: white;
    text-align: center;
    padding-top: 150px;
}

.hero h1 {
    font-size: 50px;
}

.hero p {
    font-size: 20px;
}

.btn {
    background: #ff9800;
    padding: 10px 25px;
    text-decoration: none;
    color: white;
    font-size: 18px;
    border-radius: 5px;
    margin-top: 20px;
    display: inline-block;
}

/* Rooms Section */
.rooms-section {
    padding: 40px;
    text-align: center;
}

.room-container {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.room-card {
    background: white;
    width: 350px;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.room-card img {
    width: 100%;
    border-radius: 10px;
}

.room-card input {
    width: 100%;
    padding: 8px;
    margin-bottom: 10px;
}

.book-btn {
    display: block;
    background: green;
    color: white;
    padding: 10px;
    text-decoration: none;
    border-radius: 5px;
}

/* Footer */
footer {
    text-align: center;
    background: #222;
    padding: 15px;
    color: white;
    margin-top: 20px;
}
/* Form Container */
.form-container, .contact-container {
    width: 350px;
    margin: 50px auto;
    background: white;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.2);
}

.form-container h2, 
.contact-container h2 {
    text-align: center;
    margin-bottom: 20px;
}

form input, form textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
    border-radius: 5px;
    border: 1px solid #aaa;
}

textarea {
    height: 100px;
}

.form-btn {
    width: 100%;
    padding: 10px;
    background: #ff9800;
    color: white;
    border: none;
    font-size: 18px;
    border-radius: 5px;
    cursor: pointer;
}

.form-btn:hover {
    background: #e68900;
}
<!DOCTYPE html>
<html>
<head>
    <title>Login</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="form-container">
    <h2>Login</h2>

    <form>
        <label>Email</label>
        <input type="email" placeholder="Enter Email" required>

        <label>Password</label>
        <input type="password" placeholder="Enter Password" required>

        <button type="submit" class="form-btn">Login</button>

        <p>Don't have an account? <a href="signup.html">Sign Up</a></p>
    </form>
</div>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Sign Up</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="form-container">
    <h2>Create Account</h2>

    <form>
        <label>Full Name</label>
        <input type="text" placeholder="Enter Full Name" required>

        <label>Email</label>
        <input type="email" placeholder="Enter Email" required>

        <label>Password</label>
        <input type="password" placeholder="Create Password" required>

        <button type="submit" class="form-btn">Sign Up</button>
        
        <p>Already have an account? <a href="login.html">Login</a></p>
    </form>
</div>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="contact-container">
    <h2>Contact Us</h2>

    <form>
        <label>Name</label>
        <input type="text" placeholder="Enter Your Name" required>

        <label>Email</label>
        <input type="email" placeholder="Enter Your Email" required>

        <label>Message</label>
        <textarea placeholder="Write your message..." required></textarea>

        <button type="submit" class="form-btn">Send Message</button>
    </form>
</div>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Payment</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="form-container">
    <h2>Payment</h2>

    <form>
        <label>Card Holder Name</label>
        <input type="text" placeholder="Enter Name" required>

        <label>Card Number</label>
        <input type="text" placeholder="xxxx-xxxx-xxxx-xxxx" required>

        <label>Expiry Date</label>
        <input type="month" required>

        <label>CVV</label>
        <input type="password" placeholder="123" required>

        <button type="submit" class="form-btn">Pay Now</button>
    </form>
</div>

</body>
</html>

