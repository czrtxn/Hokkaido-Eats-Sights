<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hokkaido Eats & Sights</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <!-- STEP 1 (Christian): fill in Group # and Section -->
  <!--
    Group #:
    Section:
    Theme: Food and Tourist Attraction (Hokkaido, Japan)
    Members and roles:
      - Project Lead: Christian Ignacio
      - HTML Builder: Drew Balunton
      - CSS Stylist: Abigail Canovas
      - Layout Engineer: Judiel Bencio
      - Content & QA: Angel Roman
  -->

  <!-- STEP 2 (Drew): header and nav. Add ONE external link in the nav. -->
  <header>
    <h1 class="logo">Hokkaido Eats & Sights</h1>
    <nav>
      <a href="#about">About</a>
      <a href="#gallery">Gallery</a>
      <a href="#schedule">Schedule</a>
      <a href="#contact">Contact</a>
      <!-- Drew: add the external link here -->
    </nav>
  </header>

  <main>
    <!-- STEP 3 (Drew + Angel): hero tagline and one sentence -->
    <section id="hero">
      <h2>Your catchy tagline</h2>
      <p>One sentence about your theme.</p>
    </section>

    <!-- STEP 4 (Christian): write 2-3 sentences -->
    <!-- STEP 5 (Angel): add <strong>, <em>, <mark> and a <ul> list -->
    <section id="about">
      <h2>About</h2>
      <p>Write 2-3 sentences here.</p>
    </section>

    <!-- STEP 6 (Drew, text from Angel): 4 cards. Do NOT put a heading inside this section. -->
    <section id="gallery">
      <div class="card">
        <img src="images/ramen.jpg" alt="Describe the photo">
        <h3>Ramen</h3>
        <p>Short description.</p>
      </div>
      <div class="card">
        <img src="images/ricebowl.jpg" alt="Describe the photo">
        <h3>Rice Bowl</h3>
        <p>Short description.</p>
      </div>
      <div class="card">
        <img src="images/sushi.jpg" alt="Describe the photo">
        <h3>Sushi</h3>
        <p>Short description.</p>
      </div>
      <div class="card">
        <img src="images/chai.jpg" alt="Describe the photo">
        <h3>Chai</h3>
        <p>Short description.</p>
      </div>
    </section>

    <!-- STEP 7 (Drew, content from Angel): table -->
    <section id="schedule">
      <h2>Schedule</h2>
      <table>
        <tr><th>Item</th><th>Details</th></tr>
        <tr><td>...</td><td>...</td></tr>
      </table>
    </section>
  </main>

  <!-- STEP 8 (Christian): footer contact and image credits -->
  <footer id="contact">
    <p>Contact: your email or page</p>
    <p><small>&copy; 2026 Your Group Name. Photos: (credit your image sources)</small></p>
  </footer>
</body>
</html>
