<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>

  <title>Rupak Haircut Salon</title>

  <!-- SEO -->
  <meta name="description" content="Rupak Haircut Salon – Professional haircut & grooming services.">
  <meta name="keywords" content="haircut salon, barber shop, Rupak salon">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: #f7f7f7;
      color: #222;
      line-height: 1.6;
    }

    section {
      scroll-margin-top: 90px;
    }

    /* NAVBAR */
    header {
      background: #111;
      color: #fff;
      padding: 15px 40px;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    nav h1 {
      color: #f4c430;
      font-size: 22px;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 20px;
    }

    nav a {
      color: #fff;
      text-decoration: none;
      font-size: 14px;
    }

    nav a:hover {
      color: #f4c430;
    }

    /* HERO */
    .hero {
      height: 90vh;
      background: linear-gradient(rgba(0,0,0,.6), rgba(0,0,0,.6)),
      url("https://images.unsplash.com/photo-1517832606294-3d1b7b23a75b") center/cover;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      color: #fff;
      padding: 20px;
    }

    .hero h2 {
      font-size: 48px;
    }

    .hero p {
      margin: 15px 0 25px;
      font-size: 18px;
    }

    .btn {
      padding: 12px 28px;
      background: #f4c430;
      color: #000;
      border: none;
      cursor: pointer;
      font-weight: bold;
      border-radius: 5px;
    }

    .btn:hover {
      background: #d9ac1c;
    }

    /* SECTIONS */
    section {
      padding: 60px 40px;
      max-width: 1100px;
      margin: auto;
    }

    section h2 {
      text-align: center;
      margin-bottom: 40px;
      font-size: 32px;
    }

    /* ABOUT */
    .about p {
      text-align: center;
      max-width: 700px;
      margin: auto;
    }

    /* SERVICES */
    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .service-card {
      background: #fff;
      padding: 25px;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 5px 15px rgba(0,0,0,.1);
    }

    .service-card h3 {
      color: #f4c430;
      margin-bottom: 10px;
    }

    /* GALLERY */
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
    }

    .gallery img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      border-radius: 10px;
    }

    /* TESTIMONIALS */
    .testimonials {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .testimonial {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,.1);
    }

    /* CONTACT */
    .contact {
      text-align: center;
    }

    /* FOOTER */
    footer {
      background: #111;
      color: #aaa;
      text-align: center;
      padding: 20px;
    }

    @media (max-width: 600px) {
      .hero h2 {
        font-size: 34px;
      }
    }
  </style>
</head>

<body>

<header>
  <nav>
    <h1>Rupak Haircut Salon</h1>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>

<section class="hero" id="home">
  <div>
    <h2>Fresh Cuts. Sharp Style.</h2>
    <p>Your trusted neighborhood salon</p>
    <button class="btn" onclick="goBooking()">Book Now</button>
  </div>
</section>

<section id="about" class="about">
  <h2>About Us</h2>
  <p>
    Rupak Haircut Salon provides professional grooming services with skilled barbers
    and a friendly atmosphere.
  </p>
</section>

<section id="services">
  <h2>Our Services</h2>
  <div class="services">
    <div class="service-card"><h3>Haircut</h3><p>₹200</p></div>
    <div class="service-card"><h3>Beard Trim</h3><p>₹100</p></div>
    <div class="service-card"><h3>Shaving</h3><p>₹120</p></div>
    <div class="service-card"><h3>Kids Cut</h3><p>₹150</p></div>
  </div>
</section>

<section id="gallery">
  <h2>Gallery</h2>
  <div class="gallery">
    <img src="https://images.unsplash.com/photo-1595476108010-b4d1f102b1b1">
    <img src="https://images.unsplash.com/photo-1621607512022-6aecc4fed814">
    <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e">
    <img src="https://images.unsplash.com/photo-1503951914875-452162b0f3f1">
  </div>
</section>

<section id="contact" class="contact">
  <h2>Contact Us</h2>
  <p>📍 Your City, Your Area</p>
  <p>📞 +91 98765 43210</p>
  <p>⏰ 9:00 AM – 9:00 PM</p>
</section>

<footer>
  © <span id="year"></span> Rupak Haircut Salon
</footer>

<script>
  function goBooking() {
    window.location.href = "booking.html";
  }

  document.getElementById("year").textContent = new Date().getFullYear();
</script>

<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book Appointment</title>

  <style>
    body {
      background: #f7f7f7;
      font-family: Arial, Helvetica, sans-serif;
    }

    .box {
      max-width: 500px;
      margin: 80px auto;
      background: #fff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    }

    h2 {
      text-align: center;
      margin-bottom: 25px;
    }

    label {
      font-weight: bold;
      display: block;
      margin-bottom: 5px;
    }

    input, select, textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 18px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }

    button {
      width: 100%;
      padding: 12px;
      background: #f4c430;
      border: none;
      font-weight: bold;
      cursor: pointer;
      border-radius: 5px;
    }

    button:hover {
      background: #d9ac1c;
    }

    .success {
      text-align: center;
      color: green;
      margin-top: 20px;
      display: none;
    }
  </style>
</head>

<body>

<div class="box">
  <h2>Book Your Appointment</h2>

  <form id="bookingForm">
    <label>Name</label>
    <input type="text" required>

    <label>Mobile Number</label>
    <input type="tel" required>

    <label>Service</label>
    <select required>
      <option value="">Select Service</option>
      <option>Haircut</option>
      <option>Beard Trim</option>
      <option>Shaving</option>
      <option>Kids Cut</option>
    </select>

    <label>Details</label>
    <textarea rows="4"></textarea>

    <button type="submit">Confirm Booking</button>
  </form>

  <p class="success" id="msg">✅ Booking Successful! We will contact you soon.</p>
</div>

<script>
  document.getElementById("bookingForm").addEventListener("submit", function(e) {
    e.preventDefault();
    document.getElementById("msg").style.display = "block";
    this.reset();
  });
</script>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book Appointment</title>

  <style>
    body {
      background: #f7f7f7;
      font-family: Arial, Helvetica, sans-serif;
    }

    .box {
      max-width: 500px;
      margin: 80px auto;
      background: #fff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    }

    h2 {
      text-align: center;
      margin-bottom: 25px;
    }

    label {
      font-weight: bold;
      display: block;
      margin-bottom: 5px;
    }

    input, select, textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 18px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }

    button {
      width: 100%;
      padding: 12px;
      background: #f4c430;
      border: none;
      font-weight: bold;
      cursor: pointer;
      border-radius: 5px;
    }

    button:hover {
      background: #d9ac1c;
    }

    .success {
      text-align: center;
      color: green;
      margin-top: 20px;
      display: none;
    }
  </style>
</head>

<body>








