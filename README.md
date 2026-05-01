<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CEACEM – Cabinet d'Architecture & Construction Modernes | Lomé</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Nunito:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --sand: #F5EFE0;
    --cream: #FDFAF4;
    --warm-brown: #7C5C3A;
    --terracotta: #C7673A;
    --gold: #D4A847;
    --deep: #2E2216;
    --light-brown: #A87E55;
    --white: #FFFFFF;
    --text: #3B2E1E;
    --muted: #8A7060;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--cream);
    color: var(--text);
    overflow-x: hidden;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.2rem 4rem;
    background: rgba(253,250,244,0.95);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid rgba(124,92,58,0.12);
    transition: box-shadow 0.3s;
  }
  nav.scrolled { box-shadow: 0 4px 24px rgba(46,34,22,0.08); }

  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--warm-brown);
    letter-spacing: 0.04em;
  }
  .nav-logo span { color: var(--terracotta); }

  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    text-decoration: none;
    color: var(--muted);
    font-size: 0.9rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    transition: color 0.2s;
    position: relative;
  }
  .nav-links a::after {
    content: '';
    position: absolute;
    bottom: -3px; left: 0; right: 0;
    height: 2px;
    background: var(--terracotta);
    transform: scaleX(0);
    transition: transform 0.25s;
  }
  .nav-links a:hover { color: var(--terracotta); }
  .nav-links a:hover::after { transform: scaleX(1); }

  .nav-cta {
    background: var(--terracotta);
    color: white !important;
    padding: 0.55rem 1.4rem;
    border-radius: 50px;
    transition: background 0.2s, transform 0.2s !important;
  }
  .nav-cta::after { display: none !important; }
  .nav-cta:hover { background: var(--warm-brown) !important; transform: translateY(-1px); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    padding-top: 80px;
    position: relative;
    overflow: hidden;
  }

  .hero-left {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 5rem 4rem 5rem 5rem;
    position: relative;
    z-index: 2;
  }

  .hero-tag {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--terracotta);
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.7s 0.2s forwards;
  }
  .hero-tag::before {
    content: '';
    width: 28px; height: 2px;
    background: var(--terracotta);
  }

  .hero-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2.8rem, 4.5vw, 4.2rem);
    font-weight: 700;
    line-height: 1.12;
    color: var(--deep);
    margin-bottom: 1.6rem;
    opacity: 0;
    animation: fadeUp 0.7s 0.35s forwards;
  }
  .hero-title em {
    font-style: normal;
    color: var(--terracotta);
  }

  .hero-desc {
    font-size: 1.05rem;
    line-height: 1.75;
    color: var(--muted);
    max-width: 440px;
    margin-bottom: 2.8rem;
    opacity: 0;
    animation: fadeUp 0.7s 0.5s forwards;
  }

  .hero-btns {
    display: flex;
    gap: 1rem;
    opacity: 0;
    animation: fadeUp 0.7s 0.65s forwards;
  }

  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: var(--terracotta);
    color: white;
    text-decoration: none;
    padding: 0.9rem 2rem;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 0.04em;
    transition: background 0.2s, transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 6px 20px rgba(199,103,58,0.3);
  }
  .btn-primary:hover {
    background: var(--warm-brown);
    transform: translateY(-2px);
    box-shadow: 0 10px 28px rgba(199,103,58,0.35);
  }

  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: transparent;
    color: var(--warm-brown);
    text-decoration: none;
    padding: 0.9rem 2rem;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.9rem;
    letter-spacing: 0.04em;
    border: 2px solid var(--warm-brown);
    transition: all 0.2s;
  }
  .btn-secondary:hover {
    background: var(--warm-brown);
    color: white;
    transform: translateY(-2px);
  }

  .hero-stats {
    display: flex;
    gap: 2.5rem;
    margin-top: 3rem;
    padding-top: 2rem;
    border-top: 1px solid rgba(124,92,58,0.15);
    opacity: 0;
    animation: fadeUp 0.7s 0.8s forwards;
  }
  .stat-num {
    font-family: 'Playfair Display', serif;
    font-size: 2rem;
    font-weight: 700;
    color: var(--terracotta);
    line-height: 1;
  }
  .stat-label {
    font-size: 0.8rem;
    color: var(--muted);
    margin-top: 0.3rem;
    font-weight: 600;
    letter-spacing: 0.05em;
  }

  .hero-right {
    position: relative;
    overflow: hidden;
    opacity: 0;
    animation: fadeIn 1s 0.4s forwards;
  }

  .hero-img-wrap {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, #8B6B47 0%, #5C3E22 50%, #3B2410 100%);
    overflow: hidden;
  }

  /* SVG Architecture Illustration */
  .arch-svg {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    opacity: 0.18;
  }

  .hero-overlay-card {
    position: absolute;
    bottom: 2.5rem;
    left: 2rem;
    right: 2rem;
    background: rgba(253,250,244,0.95);
    backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 1.4rem 1.6rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    box-shadow: 0 8px 32px rgba(46,34,22,0.15);
  }
  .card-icon {
    width: 44px; height: 44px;
    background: var(--terracotta);
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    font-size: 1.2rem;
  }
  .card-text strong {
    display: block;
    font-size: 0.9rem;
    color: var(--deep);
    font-weight: 700;
  }
  .card-text span {
    font-size: 0.78rem;
    color: var(--muted);
  }

  /* ABOUT */
  .section {
    padding: 7rem 0;
  }
  .container {
    max-width: 1160px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .section-label {
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: var(--terracotta);
    display: flex;
    align-items: center;
    gap: 0.6rem;
    margin-bottom: 1rem;
  }
  .section-label::before {
    content: '';
    width: 24px; height: 2px;
    background: var(--terracotta);
  }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 3.5vw, 2.8rem);
    font-weight: 700;
    color: var(--deep);
    line-height: 1.2;
    margin-bottom: 1.2rem;
  }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: center;
  }

  .about-visual {
    position: relative;
  }

  .about-main-card {
    background: linear-gradient(145deg, var(--warm-brown), var(--deep));
    border-radius: 20px;
    padding: 3rem;
    color: white;
    position: relative;
    overflow: hidden;
  }
  .about-main-card::before {
    content: '';
    position: absolute;
    top: -40px; right: -40px;
    width: 160px; height: 160px;
    background: rgba(212,168,71,0.15);
    border-radius: 50%;
  }
  .about-main-card::after {
    content: '';
    position: absolute;
    bottom: -30px; left: -30px;
    width: 100px; height: 100px;
    background: rgba(199,103,58,0.2);
    border-radius: 50%;
  }

  .about-name-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.6rem;
    font-weight: 700;
    margin-bottom: 0.3rem;
  }
  .about-name-role {
    font-size: 0.85rem;
    opacity: 0.7;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    margin-bottom: 1.5rem;
  }
  .about-quote {
    font-size: 1rem;
    line-height: 1.7;
    opacity: 0.9;
    font-style: italic;
    position: relative;
    z-index: 1;
  }
  .about-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: var(--terracotta);
    color: white;
    padding: 0.5rem 1rem;
    border-radius: 50px;
    font-size: 0.78rem;
    font-weight: 700;
    margin-top: 1.5rem;
  }

  .about-features {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-top: 1.5rem;
  }
  .feature-pill {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    background: var(--sand);
    border-radius: 12px;
    padding: 0.8rem 1.2rem;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .feature-pill:hover {
    transform: translateX(6px);
    box-shadow: 0 4px 16px rgba(124,92,58,0.12);
  }
  .feature-icon {
    font-size: 1.3rem;
    width: 36px;
    text-align: center;
    flex-shrink: 0;
  }
  .feature-pill-text strong {
    display: block;
    font-size: 0.9rem;
    color: var(--deep);
    font-weight: 700;
  }
  .feature-pill-text span {
    font-size: 0.78rem;
    color: var(--muted);
  }

  .about-text p {
    font-size: 1rem;
    line-height: 1.8;
    color: var(--muted);
    margin-bottom: 1.2rem;
  }

  /* SERVICES */
  .services-section {
    background: var(--sand);
    padding: 7rem 0;
  }

  .services-header {
    text-align: center;
    max-width: 600px;
    margin: 0 auto 4rem;
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.8rem;
  }

  .service-card {
    background: var(--cream);
    border-radius: 20px;
    padding: 2.4rem 2rem;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s, box-shadow 0.3s;
    cursor: default;
  }
  .service-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 4px;
    background: linear-gradient(90deg, var(--terracotta), var(--gold));
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }
  .service-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 20px 50px rgba(46,34,22,0.1);
  }
  .service-card:hover::before { transform: scaleX(1); }

  .service-number {
    font-family: 'Playfair Display', serif;
    font-size: 3rem;
    font-weight: 700;
    color: rgba(199,103,58,0.12);
    line-height: 1;
    margin-bottom: 0.5rem;
  }
  .service-icon { font-size: 2rem; margin-bottom: 1rem; }
  .service-card h3 {
    font-family: 'Playfair Display', serif;
    font-size: 1.2rem;
    font-weight: 700;
    color: var(--deep);
    margin-bottom: 0.8rem;
  }
  .service-card p {
    font-size: 0.9rem;
    line-height: 1.7;
    color: var(--muted);
  }

  /* WHY US */
  .why-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: center;
  }

  .why-list { display: flex; flex-direction: column; gap: 1.5rem; }
  .why-item {
    display: flex;
    gap: 1.2rem;
    align-items: flex-start;
    padding: 1.4rem;
    background: var(--sand);
    border-radius: 16px;
    transition: transform 0.2s;
  }
  .why-item:hover { transform: translateX(4px); }
  .why-num {
    width: 42px; height: 42px;
    background: var(--terracotta);
    color: white;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Playfair Display', serif;
    font-weight: 700;
    font-size: 1rem;
    flex-shrink: 0;
  }
  .why-content h4 {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    color: var(--deep);
    margin-bottom: 0.3rem;
  }
  .why-content p {
    font-size: 0.88rem;
    color: var(--muted);
    line-height: 1.6;
  }

  .why-visual {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
  .why-card {
    background: linear-gradient(145deg, var(--warm-brown), var(--terracotta));
    border-radius: 16px;
    padding: 2rem 1.5rem;
    color: white;
    text-align: center;
  }
  .why-card.light {
    background: var(--sand);
    color: var(--deep);
  }
  .why-card.tall { grid-row: span 2; }
  .why-card-num {
    font-family: 'Playfair Display', serif;
    font-size: 2.8rem;
    font-weight: 700;
    line-height: 1;
    color: var(--gold);
  }
  .why-card.light .why-card-num { color: var(--terracotta); }
  .why-card-label {
    font-size: 0.8rem;
    margin-top: 0.4rem;
    opacity: 0.85;
    font-weight: 600;
  }

  /* CONTACT */
  .contact-section {
    background: linear-gradient(135deg, var(--deep) 0%, #3D2918 100%);
    padding: 7rem 0;
    position: relative;
    overflow: hidden;
  }
  .contact-section::before {
    content: '';
    position: absolute;
    top: -100px; right: -100px;
    width: 400px; height: 400px;
    background: rgba(199,103,58,0.08);
    border-radius: 50%;
  }
  .contact-section::after {
    content: '';
    position: absolute;
    bottom: -80px; left: -80px;
    width: 300px; height: 300px;
    background: rgba(212,168,71,0.06);
    border-radius: 50%;
  }

  .contact-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: center;
    position: relative;
    z-index: 1;
  }

  .contact-left .section-label { color: var(--gold); }
  .contact-left .section-label::before { background: var(--gold); }
  .contact-left .section-title { color: white; }
  .contact-left p {
    color: rgba(255,255,255,0.65);
    line-height: 1.75;
    font-size: 1rem;
    margin-bottom: 2rem;
  }

  .contact-items { display: flex; flex-direction: column; gap: 1.2rem; }
  .contact-item {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1.2rem 1.5rem;
    background: rgba(255,255,255,0.06);
    border-radius: 14px;
    border: 1px solid rgba(255,255,255,0.08);
    transition: background 0.2s, transform 0.2s;
    text-decoration: none;
  }
  .contact-item:hover {
    background: rgba(255,255,255,0.1);
    transform: translateX(4px);
  }
  .contact-item-icon {
    width: 44px; height: 44px;
    background: var(--terracotta);
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
    flex-shrink: 0;
  }
  .contact-item-text strong {
    display: block;
    color: white;
    font-size: 0.88rem;
    font-weight: 600;
  }
  .contact-item-text span {
    color: rgba(255,255,255,0.55);
    font-size: 0.82rem;
  }

  .contact-form-wrap {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 24px;
    padding: 2.5rem;
    backdrop-filter: blur(10px);
  }
  .contact-form-wrap h3 {
    font-family: 'Playfair Display', serif;
    color: white;
    font-size: 1.3rem;
    margin-bottom: 1.5rem;
  }
  .form-group { margin-bottom: 1.2rem; }
  .form-group label {
    display: block;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.5);
    margin-bottom: 0.5rem;
  }
  .form-group input,
  .form-group textarea,
  .form-group select {
    width: 100%;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 10px;
    padding: 0.85rem 1.1rem;
    color: white;
    font-family: 'Nunito', sans-serif;
    font-size: 0.92rem;
    outline: none;
    transition: border-color 0.2s, background 0.2s;
  }
  .form-group input::placeholder,
  .form-group textarea::placeholder { color: rgba(255,255,255,0.3); }
  .form-group input:focus,
  .form-group textarea:focus,
  .form-group select:focus {
    border-color: var(--terracotta);
    background: rgba(255,255,255,0.12);
  }
  .form-group select option { background: var(--deep); color: white; }
  .form-group textarea { resize: vertical; min-height: 100px; }
  .form-submit {
    width: 100%;
    background: var(--terracotta);
    color: white;
    border: none;
    border-radius: 50px;
    padding: 1rem;
    font-family: 'Nunito', sans-serif;
    font-size: 0.95rem;
    font-weight: 700;
    cursor: pointer;
    letter-spacing: 0.04em;
    transition: background 0.2s, transform 0.2s;
  }
  .form-submit:hover {
    background: var(--gold);
    transform: translateY(-2px);
  }

  /* FOOTER */
  footer {
    background: var(--deep);
    border-top: 1px solid rgba(255,255,255,0.06);
    padding: 2.5rem 0;
  }
  .footer-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 1rem;
  }
  .footer-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.2rem;
    color: white;
    font-weight: 700;
  }
  .footer-logo span { color: var(--terracotta); }
  .footer-copy {
    font-size: 0.82rem;
    color: rgba(255,255,255,0.35);
  }
  .footer-links { display: flex; gap: 1.5rem; }
  .footer-links a {
    color: rgba(255,255,255,0.45);
    text-decoration: none;
    font-size: 0.82rem;
    transition: color 0.2s;
  }
  .footer-links a:hover { color: var(--terracotta); }

  /* Animations */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.7s, transform 0.7s;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* HAMBURGER */
  .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; }
  .hamburger span { width: 24px; height: 2px; background: var(--warm-brown); border-radius: 2px; transition: 0.3s; }

  /* RESPONSIVE */
  @media (max-width: 900px) {
    nav { padding: 1.2rem 1.5rem; }
    .nav-links { display: none; }
    .hamburger { display: flex; }

    .hero { grid-template-columns: 1fr; }
    .hero-right { min-height: 280px; }
    .hero-left { padding: 3rem 1.5rem; }
    .hero-stats { flex-wrap: wrap; gap: 1.5rem; }

    .about-grid,
    .why-grid,
    .contact-inner { grid-template-columns: 1fr; gap: 2.5rem; }

    .services-grid { grid-template-columns: 1fr; }

    .why-visual { grid-template-columns: 1fr 1fr; }
    .why-card.tall { grid-row: auto; }

    .container { padding: 0 1.2rem; }
    .section { padding: 4rem 0; }
    .services-section,
    .contact-section { padding: 4rem 0; }

    .footer-inner { flex-direction: column; text-align: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav id="navbar">
  <div class="nav-logo">CEA<span>CEM</span></div>
  <ul class="nav-links">
    <li><a href="#accueil">Accueil</a></li>
    <li><a href="#about">À propos</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#pourquoi">Pourquoi nous</a></li>
    <li><a href="#contact" class="nav-cta">Contact</a></li>
  </ul>
  <div class="hamburger" id="hamburger">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="accueil">
  <div class="hero-left">
    <div class="hero-tag">Cabinet d'Architecture • Lomé, Togo</div>
    <h1 class="hero-title">
      Bâtir vos rêves,<br>
      <em>pierre par pierre</em>
    </h1>
    <p class="hero-desc">
      Le CEACEM vous accompagne dans tous vos projets de construction, rénovation et gestion immobilière à Lomé – avec expertise, rigueur et passion pour l'architecture moderne.
    </p>
    <div class="hero-btns">
      <a href="#contact" class="btn-primary">
        ☎ Nous contacter
      </a>
      <a href="#services" class="btn-secondary">
        Nos services →
      </a>
    </div>
    <div class="hero-stats">
      <div>
        <div class="stat-num">4</div>
        <div class="stat-label">Pôles d'activité</div>
      </div>
      <di
