# all9<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>JKS All-in-One</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f7fafc; margin: 0; }
    .dashboard-header {
      display: flex; justify-content: space-between; align-items: center;
      background: #e3effa; padding: 16px 36px; font-size: 1.12em;
      font-weight: 600; color: #2e6aa7; border-bottom: 3px solid #7fd0f0;
    }
    .product-display {
      border: 2px solid #7fd0f0; border-radius: 8px; margin: 24px auto 34px auto;
      padding: 25px 0; width: 80%; background: #fff; text-align: center;
      font-size: 1.2em; color: #316796; font-weight: 500;
    }
    .services-grid {
      display: flex; flex-wrap: wrap; justify-content: center; gap: 28px;
      margin: 10px auto 0 auto; width: 90%;
    }
    .service-box {
      background: #f4fafe; border: 2px solid #85bbeb; border-radius: 10px;
      min-width: 180px; padding: 17px 12px; text-align: center; font-size: 1.05em;
      font-weight: 500; color: #205081; box-shadow: 0 2px 8px #dde8f9; cursor: pointer;
    }
    .footer-row {
      display: flex; justify-content: center; gap: 24px; margin: 32px auto 10px auto;
      width: 80%;
    }
    .footer-box {
      background: #e6f3fd; color: #19507a; border: 2px solid #6aaed6;
      border-radius: 8px; padding: 10px 18px; font-size: 1em; font-weight: 600;
      text-align: center;
    }
    .join-btn {
      margin-left: 16px; background: #003f7d; color: #fff; border: none;
      border-radius: 8px; padding: 10px 18px; font-size: 1em; font-weight: 600;
      cursor: pointer; box-shadow: 0 2px 8px #b5dafe;
    }
    header {
      background: #87ceeb; color: white; font-size: 22px; font-weight: bold;
      padding: 12px 20px; text-align: center;
    }
    nav { background: #d3ecff; padding: 8px; text-align: center; }
    nav button {
      background: #3498db; border: none; color: white; padding: 8px 12px;
      cursor: pointer; border-radius: 4px; margin: 4px;
    }
    nav button:hover { background: #2471a3; }
    .page { display: none; padding: 20px; }
    #dashboard { display: block; }
    footer { background: #87ceeb; color: white; text-align: center; padding: 8px; margin-top: 20px; }
    .whatsapp-btn {
      display: inline-block; margin-top: 15px; padding: 10px 15px;
      background: #25D366; color: white; border-radius: 6px; text-decoration: none;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <!-- Dashboard -->
  <section id="dashboard" class="page">
    <div class="dashboard-header">
      <span>Profile</span>
      <span>Add Cash</span>
    </div>
    <div class="product-display">
      Welcome to JKS All-in-One Platform
    </div>
    <div class="services-grid">
      <div class="service-box" onclick="showPage('ecommerce')">My E-commerce</div>
      <div class="service-box" onclick="showPage('events')">My Event & Catering</div>
      <div class="service-box" onclick="showPage('courier')">My Courier & Riders</div>
      <div class="service-box" onclick="showPage('jobs')">Job Consultancy & Services</div>
      <div class="service-box" onclick="showPage('recharge')">Recharge & Pay Bills</div>
      <div class="service-box" onclick="showPage('tours')">Tours & Travels</div>
      <div class="service-box" onclick="showPage('realestate')">Real Estate & Construction</div>
      <div class="service-box" onclick="showPage('business')">Investments & Business</div>
      <div class="service-box" onclick="showPage('loans')">Loans & Insurance</div>
      <div class="service-box" onclick="showPage('games')">Games & Entertainment</div>
    </div>
    <div class="footer-row">
      <span class="footer-box">My App</span>
      <span class="footer-box">My Pet & Animals</span>
      <span class="footer-box">Services & Accounts</span>
      <button class="join-btn">Join my club</button>
    </div>
  </section>

  <!-- 10 Modules -->
  <section id="ecommerce" class="page">
    <header>JKS E-commerce</header>
    <p>Shop groceries, food, and pharmacy online.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Order via WhatsApp</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="events" class="page">
    <header>JKS Events & Catering</header>
    <p>Plan events, catering, and parties with us.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Book Now</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="courier" class="page">
    <header>JKS Courier & Riders</header>
    <p>Fast and reliable courier delivery services.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Send Parcel</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="jobs" class="page">
    <header>JKS Job Consultancy & Services</header>
    <p>Find jobs and skilled services easily.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Apply/Enquire</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="recharge" class="page">
    <header>Recharge & Pay Bills</header>
    <p>Mobile recharge, DTH, and utility bill payments.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Recharge Now</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="tours" class="page">
    <header>Tours & Travels</header>
    <p>Book tours, travel packages, and tickets.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Book Tour</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="realestate" class="page">
    <header>Real Estate & Construction</header>
    <p>Buy, sell, or build properties with us.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Contact Us</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="business" class="page">
    <header>Investments & Business</header>
    <p>Investment opportunities and business solutions.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Start Investing</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="loans" class="page">
    <header>Loans & Insurance</header>
    <p>Apply for loans and get insurance policies.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Apply Now</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <section id="games" class="page">
    <header>Games & Entertainment</header>
    <p>Play games and enjoy entertainment content.</p>
    <a href="https://wa.me/918977143043" class="whatsapp-btn" target="_blank">Join Fun</a>
    <br><button onclick="showPage('dashboard')">Back to Dashboard</button>
  </section>

  <footer>
    Contact: <a href="tel:+918977143043" style="color:white;">+91 89771 43043</a> |
    WhatsApp: <a href="https://wa.me/918977143043" target="_blank" style="color:white;">+91 89771 43043</a>
  </footer>

  <script>
    function showPage(id) {
      document.querySelectorAll('.page').forEach(p => p.style.display = 'none');
      document.getElementById(id).style.display = 'block';
    }
  </script>

</body>
</html>
