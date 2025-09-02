# excellence-website
Exclencle tutions
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Excellence Group of Institutes | Ludhiana</title>

  <style>
    :root {
      --primary: #FFD700; /* Golden Yellow */
      --secondary: #333;
      --bg: #fffef5;
    }

    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: var(--bg);
      color: var(--secondary);
      display: flex;
      justify-content: center;
      align-items: flex-start;
      min-height: 100vh;
    }

    /* Main Panel */
    .container {
      background: #fff;
      width: 95%;
      max-width: 1000px;
      margin: 20px;
      border-radius: 16px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
      overflow: hidden;
      animation: fadeIn 1s ease-in-out;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    header {
      background: var(--primary);
      color: var(--secondary);
      padding: 1.2rem;
      text-align: center;
      font-size: 1.8rem;
      font-weight: bold;
    }

    nav {
      display: flex;
      justify-content: center;
      gap: 1.5rem;
      background: #f7c600;
      padding: 0.8rem;
    }

    nav a {
      color: var(--secondary);
      text-decoration: none;
      font-weight: bold;
      position: relative;
      transition: all 0.3s ease-in-out;
    }

    nav a::after {
      content: '';
      position: absolute;
      width: 0%;
      height: 2px;
      background: var(--secondary);
      bottom: -4px;
      left: 0;
      transition: width 0.3s ease-in-out;
    }

    nav a:hover::after {
      width: 100%;
    }

    section {
      padding: 2rem;
      text-align: center;
    }

    h2 {
      color: var(--secondary);
      margin-bottom: 1rem;
      font-size: 2rem;
    }

    /* Buttons */
    button {
      background: var(--primary);
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      transition: all 0.3s ease-in-out;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }

    button:hover {
      transform: scale(1.08);
      background: #ffc107;
    }

    /* Contact Links */
    #contact a {
      color: var(--secondary);
      font-weight: 600;
      text-decoration: none;
      transition: color 0.3s ease-in-out;
    }

    #contact a:hover {
      color: #ff9800;
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 1.5rem;
      background: var(--primary);
    }

    footer div a img {
      transition: transform 0.3s ease-in-out, filter 0.3s ease-in-out;
    }

    footer div a:hover img {
      transform: scale(1.2);
      filter: brightness(1.2);
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Header -->
    <header>
      Excellence Group of Institutes
    </header>

    <!-- Navigation -->
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>

    <!-- About -->
    <section id="about">
      <h2>About Us</h2>
      <p>
        Established in 2020 in Ludhiana, Punjab, we provide excellence in education, 
        computer training, and web services through our institutes.
      </p>
    </section>

    <!-- Services -->
    <section id="services">
      <h2>Our Services</h2>
      <p>📘 Excellence Tuitions</p>
      <p>💻 Excellence Computer Centre</p>
      <p>🌐 Excellence Web Services</p>
      <button>Learn More</button>
    </section>

    <!-- Contact -->
    <section id="contact">
      <h2>Contact Us</h2>
      <p>
        Email: 
        <a href="mailto:contact@excellencegroup.com">
          contact@excellencegroup.com
        </a>
      </p>

      <p>
        Phone (WhatsApp): 
        <a href="https://wa.me/919876543210" target="_blank" style="display:inline-flex; align-items:center;">
          <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" 
               alt="WhatsApp" width="20" style="margin-right:8px;">
          +91 98765 43210
        </a>
      </p>

      <p>
        Address: 
        <a href="https://maps.app.goo.gl/fJwpTqPDLvefJhF86" target="_blank">
          Basant City & Rajguru Nagar Market, Ludhiana, Punjab
        </a>
      </p>p
    </section>

    <!-- Footer -->
    <footer>
      <p>© 2025 Excellence Group of Institutes. All rights reserved.</p>
      <div style="margin-top: 10px; display: flex; justify-content: center; gap: 15px;">
        <!-- Facebook -->
        <a href="https://facebook.com" target="_blank" aria-label="Facebook">
          <img src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Facebook_icon.svg" 
               alt="Facebook" width="28" />
        </a>

        <!-- Instagram -->
        <a href="https://instagram.com" target="_blank" aria-label="Instagram">
          <img src="https://upload.wikimedia.org/wikipedia/commons/a/a5/Instagram_icon.png" 
               alt="Instagram" width="28" />
        </a>

        <!-- LinkedIn -->
        <a href="https://linkedin.com" target="_blank" aria-label="LinkedIn">
          <img src="https://upload.wikimedia.org/wikipedia/commons/0/01/LinkedIn_Logo.svg" 
               alt="LinkedIn" width="28" />
        </a>
      </div>
    </footer>
  </div>
</body>
</html>
