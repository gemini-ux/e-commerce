<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Charcoal Export E-Commerce</title>
  <style>
    body { margin: 0; font-family: Arial, sans-serif; background: #f5f5f5; }
    header { background: #111; color: #fff; padding: 20px; }
    nav a { color: #fff; margin-right: 20px; text-decoration: none; font-weight: bold; }
    .hero { background: #222; color: #fff; padding: 80px 20px; text-align: center; }
    .section { padding: 40px 20px; background: #fff; margin-bottom: 20px; }
    .products-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }
    .product-card { background: #eee; padding: 20px; border-radius: 8px; }
    .product-card img { width: 100%; border-radius: 6px; }
    footer { background: #111; color: #fff; text-align: center; padding: 20px; }
  </style>
</head>
<body>
  <header>
    <h1>Charcoal Export Company</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#products">Products</a>
      <a href="#checkout">Checkout</a>
      <a href="#about">About Us</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <h2>Premium Export-Quality Charcoal</h2>
    <p>Reliable supply. International shipping. Verified quality.</p>
  </section>

  <section class="section" id="products">
    <h2>Our Products</h2>
    <div class="products-grid">
      <div class="product-card">
        <img src="placeholder.jpg" alt="BBQ Charcoal" />
        <h3>BBQ Charcoal</h3>
        <p>Hardwood | Low moisture | Export ready</p>
        <button>Add to Cart</button>
      </div>
      <div class="product-card">
        <img src="placeholder.jpg" alt="Hardwood Charcoal" />
        <h3>Hardwood Charcoal</h3>
        <p>High density | Bulk packaging</p>
        <button>Add to Cart</button>
      </div>
      <div class="product-card">
        <img src="placeholder.jpg" alt="Shisha Charcoal" />
        <h3>Shisha Charcoal</h3>
        <p>Smokeless | Odorless | Cubed</p>
        <button>Add to Cart</button>
      </div>
    </div>
  </section>

  <section class="section" id="checkout">
    <h2>Checkout</h2>
    <p>Secure international payments supported: Paystack, Flutterwave, PayPal, Stripe.</p>
    <p>Shipping calculator and invoice generation included.</p>
  </section>

  <section class="section" id="about">
    <h2>About Us</h2>
    <p>
      We are a certified charcoal export company providing high-quality hardwood charcoal.
      Our mission is to deliver sustainable, premium-grade charcoal to global markets.
    </p>
    <p>Our exports follow strict quality assurance and moisture control standards.</p>
  </section>

  <section class="section" id="contact">
    <h2>Contact / Inquiry</h2>
    <form>
      <label>Name<br /><input type="text" required /></label><br /><br />
      <label>Email<br /><input type="email" required /></label><br /><br />
      <label>Country<br /><input type="text" required /></label><br /><br />
      <label>Order Details<br /><textarea rows="5" required></textarea></label><br /><br />
      <button>Submit Inquiry</button>
    </form>
    <p>Phone: +000 000 0000</p>
    <p>Email: info@yourbrand.com</p>
  </section>

  <footer>
    <p>&copy; 2025 Charcoal Export Company</p>
  </footer>
</body>
</html>
