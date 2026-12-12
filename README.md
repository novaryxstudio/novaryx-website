
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080d19">
  <meta name="description" content="NOVARYX — Building what’s next through software, AI, design and digital solutions.">
  <title>NOVARYX | Build What's Next</title>

  <style>
    :root {
      --bg: #080d19;
      --panel: #101a2b;
      --blue: #258bff;
      --silver: #dce5f2;
      --muted: #9ba9bd;
      --border: rgba(255,255,255,.10);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: var(--bg);
      color: #fff;
      line-height: 1.7;
    }

    a { color: inherit; text-decoration: none; }

    .container {
      width: min(1100px, 90%);
      margin: auto;
    }

    header {
      border-bottom: 1px solid var(--border);
      background: rgba(8,13,25,.92);
      position: sticky;
      top: 0;
      z-index: 10;
      backdrop-filter: blur(12px);
    }

    nav {
      min-height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .logo {
      font-size: 27px;
      font-weight: 900;
      letter-spacing: 3px;
    }

    .logo span { color: var(--blue); }

    .nav-links {
      display: flex;
      gap: 28px;
      color: var(--muted);
      font-size: 14px;
    }

    .nav-links a:hover { color: var(--blue); }

    .hero {
      min-height: 590px;
      display: flex;
      align-items: center;
      text-align: center;
      background:
        radial-gradient(ellipse at 50% 35%, rgba(37,139,255,.16), transparent 55%);
    }

    .hero-content { width: 100%; }

    .eyebrow {
      color: var(--blue);
      letter-spacing: 4px;
      font-size: 12px;
      font-weight: bold;
      margin-bottom: 22px;
    }

    h1 {
      font-size: clamp(42px, 8vw, 82px);
      line-height: 1.1;
      letter-spacing: -3px;
      margin-bottom: 22px;
    }

    h1 span { color: var(--blue); }

    .hero p {
      color: var(--muted);
      max-width: 620px;
      margin: 0 auto 32px;
      font-size: 17px;
    }

    .button {
      display: inline-block;
      padding: 13px 27px;
      border: 1px solid var(--blue);
      border-radius: 5px;
      background: var(--blue);
      color: white;
      font-weight: bold;
      transition: .2s;
    }

    .button:hover {
      background: transparent;
      transform: translateY(-3px);
    }

    section { padding: 85px 0; }

    .section-title {
      text-align: center;
      font-size: 34px;
      margin-bottom: 12px;
    }

    .section-subtitle {
      color: var(--muted);
      text-align: center;
      margin-bottom: 42px;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 20px;
    }

    .service-card {
      padding: 30px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 10px;
      transition: .25s;
    }

    .service-card:hover {
      border-color: var(--blue);
      transform: translateY(-5px);
    }

    .service-number {
      color: var(--blue);
      font-size: 13px;
      letter-spacing: 2px;
    }

    .service-card h3 {
      font-size: 21px;
      margin: 13px 0 8px;
    }

    .service-card p { color: var(--muted); }

    .about {
      background: #0b1220;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }

    .about-content {
      max-width: 760px;
      margin: auto;
      text-align: center;
    }

    .about-content p {
      color: var(--muted);
      font-size: 16px;
    }

    .contact { text-align: center; }

    .contact p {
      color: var(--muted);
      margin: 12px auto 25px;
      max-width: 600px;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 28px 0;
      text-align: center;
      color: var(--muted);
      font-size: 13px;
    }

    footer strong { color: var(--silver); }

    @media (max-width: 600px) {
      nav { min-height: 68px; }
      .logo { font-size: 22px; }
      .nav-links { gap: 13px; font-size: 12px; }
      .hero { min-height: 500px; }
      h1 { letter-spacing: -2px; }
      .hero p { font-size: 15px; }
      section { padding: 65px 0; }
      .services { grid-template-columns: 1fr; }
      .service-card { padding: 24px; }
    }
  </style>
</head>

<body>

  <header>
    <div class="container">
      <nav>
        <a class="logo" href="#home">NA<span>X</span></a>

        <div class="nav-links">
          <a href="#home">Home</a>
          <a href="#services">Services</a>
          <a href="#about">About</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-content">
        <div class="eyebrow">WELCOME TO NOVARYX</div>
        <h1>BUILD WHAT'S <span>NEXT.</span></h1>
        <p>
          Exploring the future of technology through software,
          artificial intelligence, creative design and digital solutions.
        </p>
        <a href="#services" class="button">Explore Our Vision</a>
      </div>
    </section>

    <section id="services">
      <div class="container">
        <h2 class="section-title">What We Focus On</h2>
        <p class="section-subtitle">
          Four fields. One vision. A future built through innovation.
        </p>

        <div class="services">
          <article class="service-card">
            <div class="service-number">01 / SOFTWARE</div>
            <h3>Software Development</h3>
            <p>
              Learning and building digital products, applications
              and practical software solutions.
            </p>
          </article>

          <article class="service-card">
            <div class="service-number">02 / INTELLIGENCE</div>
            <h3>Artificial Intelligence</h3>
            <p>
              Exploring AI technologies and their potential
              to solve real-world challenges.
            </p>
          </article>

          <article class="service-card">
            <div class="service-number">03 / CREATIVE</div>
            <h3>Digital Design</h3>
            <p>
              Creating visual identities and digital experiences
              with clarity and purpose.
            </p>
          </article>

          <article class="service-card">
            <div class="service-number">04 / GROWTH</div>
            <h3>Digital Marketing</h3>
            <p>
              Understanding digital platforms, content
              and strategies for online growth.
            </p>
          </article>
        </div>
      </div>
    </section>

    <section class="about" id="about">
      <div class="container about-content">
        <div class="eyebrow">OUR VISION</div>
        <h2 class="section-title">Beyond Today.</h2>
        <p>
          NOVARYX is a growing digital brand built around curiosity,
          creativity and technology. Our vision is to turn ideas
          into meaningful digital experiences and keep building
          toward what comes next.
        </p>
      </div>
    </section>

    <section class="contact" id="contact">
      <div class="container">
        <div class="eyebrow">LET'S CONNECT</div>
        <h2 class="section-title">The Future Starts Here.</h2>
        <p>
          Have an idea or want to follow the NOVARYX journey?
          Stay connected as we continue to build.
        </p>
        <a href="mailto:hello@novaryx.com" class="button">
          Contact NOVARYX
        </a>
        <p style="font-size:12px;margin-top:15px;">
          Contact email will be updated when an official address is ready.
        </p>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <strong>NOVARYX</strong> — BUILD WHAT'S NEXT.
      <br>
      © 2026 NOVARYX. All rights reserved.
    </div>
  </footer>

</body>
</html>
