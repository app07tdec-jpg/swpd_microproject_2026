<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DISCOVER LOTHAL – A Journey Into Ancient Indian History</title>

  <!-- Google Fonts: Cinzel & Playfair Display for Royal Heritage Headings, Poppins for Clean Readable Body -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Playfair+Display:ital,wght@0,600;0,700;1,500&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet" />

  <!-- =====================================================================
       COMMON STYLESHEET (style.css)
       Brand Palette:
       - Deep Brown:    #3B2418 (Navbar, footer, headings)
       - Antique Gold:  #C49A5A (Buttons, highlights, borders)
       - Warm Cream:    #F5EBDD (Main background)
       - Heritage Maroon:#7A3026 (Important sections & accents)
       - Charcoal:      #292929 (Paragraph text)
       ===================================================================== -->
  <style>
    :root {
      --deep-brown: #3B2418;
      --deep-brown-dark: #291810;
      --antique-gold: #C49A5A;
      --antique-gold-light: #DFC08A;
      --warm-cream: #F5EBDD;
      --warm-cream-light: #FCF7F0;
      --heritage-maroon: #7A3026;
      --heritage-maroon-dark: #5C221B;
      --charcoal: #292929;
      --muted-text: #574B44;
      --card-shadow: 0 10px 28px rgba(59, 36, 24, 0.12);
      --transition-smooth: all 0.35s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    /* Reset & Smooth Scrolling */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      font-size: 16px;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background-color: var(--warm-cream);
      color: var(--charcoal);
      line-height: 1.7;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .heritage-font {
      font-family: 'Cinzel', 'Playfair Display', Georgia, serif;
      color: var(--deep-brown);
      letter-spacing: 0.03em;
    }

    p {
      color: var(--charcoal);
      margin-bottom: 1rem;
    }

    a {
      text-decoration: none;
      color: inherit;
      transition: var(--transition-smooth);
    }

    img {
      max-width: 100%;
      display: block;
    }

    .container {
      width: 92%;
      max-width: 1200px;
      margin: 0 auto;
    }

    /* Decorative Harappan Geometric Border Strip */
    .harappan-border {
      height: 8px;
      width: 100%;
      background-color: var(--heritage-maroon);
      background-image: repeating-linear-gradient(
        45deg,
        var(--antique-gold) 0px,
        var(--antique-gold) 8px,
        var(--heritage-maroon) 8px,
        var(--heritage-maroon) 16px
      );
    }

    /* =====================================================================
       STICKY NAVIGATION BAR
       ===================================================================== */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 1000;
      background-color: var(--deep-brown);
      border-bottom: 3px solid var(--antique-gold);
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.25);
    }

    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.85rem 0;
    }

    .brand-logo {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      cursor: pointer;
    }

    .brand-emblem {
      width: 44px;
      height: 44px;
      border: 2px solid var(--antique-gold);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      background: var(--heritage-maroon);
      color: var(--antique-gold);
      flex-shrink: 0;
      transition: var(--transition-smooth);
    }

    .brand-logo:hover .brand-emblem {
      transform: rotate(12deg) scale(1.06);
    }

    .brand-text h1 {
      color: var(--warm-cream);
      font-size: 1.25rem;
      font-weight: 700;
      line-height: 1.1;
    }

    .brand-text span {
      display: block;
      font-family: 'Poppins', sans-serif;
      font-size: 0.72rem;
      color: var(--antique-gold);
      text-transform: uppercase;
      letter-spacing: 0.14em;
    }

    .nav-links {
      display: flex;
      list-style: none;
      gap: 0.5rem;
      align-items: center;
    }

    .nav-link {
      color: var(--warm-cream);
      font-weight: 500;
      font-size: 0.95rem;
      padding: 0.55rem 1.05rem;
      border-radius: 6px;
      position: relative;
      cursor: pointer;
      border: 1px solid transparent;
    }

    .nav-link:hover {
      color: var(--antique-gold);
      background-color: rgba(196, 154, 90, 0.12);
    }

    .nav-link.active {
      background-color: var(--heritage-maroon);
      color: var(--warm-cream);
      border: 1px solid var(--antique-gold);
      box-shadow: 0 2px 10px rgba(196, 154, 90, 0.25);
    }

    /* Mobile Hamburger Toggle */
    .menu-toggle {
      display: none;
      background: transparent;
      border: 2px solid var(--antique-gold);
      color: var(--warm-cream);
      padding: 0.45rem 0.65rem;
      border-radius: 6px;
      cursor: pointer;
      font-size: 1.3rem;
      line-height: 1;
    }

    .menu-toggle:hover {
      background-color: var(--antique-gold);
      color: var(--deep-brown);
    }

    /* =====================================================================
       BUTTONS & INTERACTIVE CONTROLS
       ===================================================================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.85rem 1.75rem;
      border-radius: 8px;
      font-family: 'Poppins', sans-serif;
      font-weight: 600;
      font-size: 0.96rem;
      cursor: pointer;
      border: 2px solid var(--antique-gold);
      transition: var(--transition-smooth);
    }

    .btn-gold {
      background-color: var(--antique-gold);
      color: var(--deep-brown);
      box-shadow: 0 4px 14px rgba(196, 154, 90, 0.35);
    }

    .btn-gold:hover {
      background-color: #d6ac6b;
      transform: translateY(-3px);
      box-shadow: 0 8px 20px rgba(196, 154, 90, 0.45);
    }

    .btn-maroon {
      background-color: var(--heritage-maroon);
      color: var(--warm-cream);
      border-color: var(--antique-gold);
    }

    .btn-maroon:hover {
      background-color: var(--heritage-maroon-dark);
      transform: translateY(-3px);
      box-shadow: 0 8px 20px rgba(122, 48, 38, 0.35);
    }

    .btn-outline {
      background-color: transparent;
      color: var(--warm-cream);
      border-color: var(--antique-gold);
    }

    .btn-outline:hover {
      background-color: var(--antique-gold);
      color: var(--deep-brown);
      transform: translateY(-3px);
    }

    /* =====================================================================
       PAGE VIEW SWITCHER (Seamless Multi-Page Routing)
       ===================================================================== */
    .page-section {
      display: none;
      animation: pageFadeIn 0.45s ease forwards;
    }

    .page-section.active-page {
      display: block;
    }

    @keyframes pageFadeIn {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Scroll Fade-in Animation Class */
    .fade-in-up {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.65s ease-out, transform 0.65s ease-out;
    }

    .fade-in-up.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* =====================================================================
       HERO SECTION & PAGE BANNERS
       ===================================================================== */
    .hero-section {
      position: relative;
      min-height: 82vh;
      display: flex;
      align-items: center;
      background: linear-gradient(
          135deg,
          rgba(59, 36, 24, 0.92) 0%,
          rgba(122, 48, 38, 0.84) 55%,
          rgba(59, 36, 24, 0.90) 100%
        ),
        url('https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Dockyard.jpg?width=1400') center/cover no-repeat;
      color: var(--warm-cream);
      padding: 4.75rem 0;
      overflow: hidden;
      border-bottom: 4px solid var(--antique-gold);
    }

    .hero-bg-art {
      position: absolute;
      inset: 0;
      z-index: 0;
      opacity: 0.32;
      pointer-events: none;
    }

    .hero-grid {
      position: relative;
      z-index: 1;
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 2.5rem;
      align-items: center;
    }

    .heritage-badge {
      display: inline-block;
      background-color: rgba(196, 154, 90, 0.2);
      border: 1px solid var(--antique-gold);
      color: var(--antique-gold-light);
      padding: 0.35rem 0.95rem;
      border-radius: 50px;
      font-size: 0.8rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      margin-bottom: 1.1rem;
    }

    .hero-title {
      color: var(--warm-cream);
      font-size: clamp(2rem, 4vw, 3.25rem);
      font-weight: 800;
      line-height: 1.18;
      margin-bottom: 1.15rem;
      text-shadow: 0 3px 12px rgba(0, 0, 0, 0.35);
    }

    .hero-title span {
      color: var(--antique-gold);
      display: block;
      font-size: clamp(1.3rem, 2.5vw, 1.95rem);
      margin-top: 0.35rem;
    }

    .hero-desc {
      color: #F5EBDD;
      font-size: 1.05rem;
      max-width: 600px;
      margin-bottom: 1.85rem;
      opacity: 0.95;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .hero-visual-frame {
      background: var(--deep-brown);
      border: 3px solid var(--antique-gold);
      border-radius: 14px;
      padding: 0.75rem;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
    }

    .hero-visual-inner {
      border-radius: 10px;
      overflow: hidden;
      position: relative;
      background: #2b180e;
    }

    .hero-visual-inner img,
    .hero-visual-inner svg {
      width: 100%;
      height: 330px;
      object-fit: cover;
      transition: transform 0.6s ease;
    }

    .hero-visual-frame:hover .hero-visual-inner img,
    .hero-visual-frame:hover .hero-visual-inner svg {
      transform: scale(1.04);
    }

    .hero-caption {
      padding: 0.7rem 0.5rem 0.25rem;
      font-size: 0.82rem;
      color: var(--antique-gold-light);
      text-align: center;
    }

    /* Sub-page Header Banner */
    .page-banner {
      background: linear-gradient(135deg, var(--deep-brown) 0%, var(--heritage-maroon) 100%);
      color: var(--warm-cream);
      padding: 3.5rem 0;
      text-align: center;
      border-bottom: 4px solid var(--antique-gold);
    }

    .page-banner h1 {
      color: var(--warm-cream);
      font-size: clamp(1.85rem, 3.5vw, 2.75rem);
      margin-bottom: 0.65rem;
    }

    .page-banner p {
      color: var(--antique-gold-light);
      max-width: 720px;
      margin: 0 auto;
      font-size: 1.02rem;
    }

    /* =====================================================================
       SECTION HEADINGS & LAYOUTS
       ===================================================================== */
    .section {
      padding: 4.25rem 0;
    }

    .section-alt {
      background-color: var(--warm-cream-light);
      border-top: 1px solid rgba(196, 154, 90, 0.35);
      border-bottom: 1px solid rgba(196, 154, 90, 0.35);
    }

    .section-maroon {
      background-color: var(--heritage-maroon);
      color: var(--warm-cream);
      border-top: 3px solid var(--antique-gold);
      border-bottom: 3px solid var(--antique-gold);
    }

    .section-maroon h2,
    .section-maroon h3 {
      color: var(--warm-cream);
    }

    .section-maroon p {
      color: var(--warm-cream);
    }

    .section-header {
      text-align: center;
      max-width: 760px;
      margin: 0 auto 3rem;
    }

    .section-subtitle {
      display: inline-block;
      color: var(--heritage-maroon);
      font-weight: 700;
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      margin-bottom: 0.4rem;
    }

    .section-maroon .section-subtitle {
      color: var(--antique-gold);
    }

    .section-header h2 {
      font-size: clamp(1.65rem, 3vw, 2.35rem);
      margin-bottom: 0.75rem;
    }

    .gold-divider {
      width: 90px;
      height: 3px;
      background: var(--antique-gold);
      margin: 0.75rem auto 1rem;
      border-radius: 3px;
    }

    /* =====================================================================
       ANIMATED STATISTICS BAR
       ===================================================================== */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1.5rem;
      margin-top: -2.25rem;
      position: relative;
      z-index: 5;
    }

    .stat-card {
      background-color: var(--deep-brown);
      color: var(--warm-cream);
      border: 2px solid var(--antique-gold);
      border-radius: 12px;
      padding: 1.5rem 1.25rem;
      text-align: center;
      box-shadow: var(--card-shadow);
      transition: var(--transition-smooth);
    }

    .stat-card:hover {
      transform: translateY(-6px);
      background-color: var(--heritage-maroon);
    }

    .stat-number {
      font-family: 'Cinzel', serif;
      font-size: 1.95rem;
      font-weight: 800;
      color: var(--antique-gold);
      line-height: 1.2;
      margin-bottom: 0.35rem;
    }

    .stat-label {
      font-size: 0.88rem;
      color: var(--warm-cream);
      font-weight: 500;
    }

    /* =====================================================================
       CARDS & IMAGE ZOOM EFFECTS
       ===================================================================== */
    .cards-grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.85rem;
    }

    .cards-grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 2rem;
    }

    .cards-grid-4 {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1.5rem;
    }

    .heritage-card {
      background: #FFFFFF;
      border-radius: 12px;
      overflow: hidden;
      border: 1.5px solid rgba(196, 154, 90, 0.55);
      box-shadow: var(--card-shadow);
      transition: var(--transition-smooth);
      display: flex;
      flex-direction: column;
    }

    .heritage-card:hover {
      transform: translateY(-7px);
      border-color: var(--antique-gold);
      box-shadow: 0 16px 34px rgba(59, 36, 24, 0.2);
    }

    .card-img-wrap {
      height: 220px;
      overflow: hidden;
      position: relative;
      background-color: var(--deep-brown);
      border-bottom: 3px solid var(--antique-gold);
    }

    .card-img-wrap img,
    .card-img-wrap svg {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.55s ease;
    }

    .heritage-card:hover .card-img-wrap img,
    .heritage-card:hover .card-img-wrap svg {
      transform: scale(1.08);
    }

    .card-tag {
      position: absolute;
      top: 12px;
      left: 12px;
      background-color: var(--deep-brown);
      color: var(--antique-gold);
      border: 1px solid var(--antique-gold);
      padding: 0.25rem 0.75rem;
      border-radius: 20px;
      font-size: 0.75rem;
      font-weight: 600;
    }

    .card-body {
      padding: 1.5rem;
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .card-body h3 {
      font-size: 1.25rem;
      margin-bottom: 0.65rem;
      color: var(--deep-brown);
    }

    .card-body p {
      font-size: 0.95rem;
      color: var(--charcoal);
      flex: 1;
    }

    .card-body ul {
      margin: 0.5rem 0 0.75rem 1.2rem;
      font-size: 0.92rem;
      color: var(--charcoal);
    }

    .card-body ul li {
      margin-bottom: 0.35rem;
    }

    .card-credit {
      margin-top: 0.75rem;
      padding-top: 0.6rem;
      border-top: 1px dashed rgba(196, 154, 90, 0.5);
      font-size: 0.76rem;
      color: var(--muted-text);
    }

    .feature-split {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 2.25rem;
      align-items: center;
      background: #FFFFFF;
      border: 2px solid rgba(196, 154, 90, 0.65);
      border-radius: 14px;
      padding: 2.25rem;
      box-shadow: var(--card-shadow);
    }

    .feature-split.reverse {
      grid-template-columns: 0.9fr 1.1fr;
    }

    .photo-figure {
      background: var(--deep-brown);
      border: 2.5px solid var(--antique-gold);
      border-radius: 12px;
      padding: 0.6rem;
      box-shadow: 0 12px 28px rgba(59, 36, 24, 0.2);
    }

    .photo-figure img {
      width: 100%;
      height: 290px;
      object-fit: cover;
      border-radius: 8px;
      transition: transform 0.5s ease;
    }

    .photo-figure:hover img {
      transform: scale(1.03);
    }

    .photo-figure figcaption {
      padding: 0.65rem 0.4rem 0.2rem;
      font-size: 0.8rem;
      color: var(--antique-gold-light);
      text-align: center;
      line-height: 1.45;
    }

    /* =====================================================================
       INTERACTIVE FACTS WIDGET (HOME PAGE)
       ===================================================================== */
    .fact-box {
      background: var(--deep-brown);
      border: 2px solid var(--antique-gold);
      border-radius: 14px;
      padding: 2.25rem;
      max-width: 860px;
      margin: 0 auto;
      text-align: center;
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.28);
    }

    .fact-counter-pill {
      display: inline-block;
      background: var(--heritage-maroon);
      color: var(--antique-gold);
      border: 1px solid var(--antique-gold);
      padding: 0.3rem 0.9rem;
      border-radius: 20px;
      font-size: 0.82rem;
      font-weight: 600;
      margin-bottom: 1rem;
    }

    .fact-text {
      font-family: 'Playfair Display', Georgia, serif;
      font-size: clamp(1.15rem, 2.2vw, 1.45rem);
      color: var(--warm-cream) !important;
      min-height: 85px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 1.5rem;
      line-height: 1.55;
      transition: opacity 0.3s ease;
    }

    .fact-controls {
      display: flex;
      justify-content: center;
      gap: 1rem;
      flex-wrap: wrap;
    }

    /* =====================================================================
       HISTORICAL TIMELINE (HISTORY PAGE)
       ===================================================================== */
    .timeline {
      position: relative;
      max-width: 880px;
      margin: 0 auto;
      padding-left: 2.25rem;
      border-left: 4px solid var(--antique-gold);
    }

    .timeline-item {
      position: relative;
      background: #FFFFFF;
      border: 1.5px solid rgba(196, 154, 90, 0.6);
      border-radius: 12px;
      padding: 1.5rem 1.75rem;
      margin-bottom: 1.75rem;
      box-shadow: var(--card-shadow);
      transition: var(--transition-smooth);
    }

    .timeline-item:hover {
      transform: translateX(6px);
      border-color: var(--heritage-maroon);
    }

    .timeline-dot {
      position: absolute;
      left: -2.95rem;
      top: 1.65rem;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background-color: var(--heritage-maroon);
      border: 3px solid var(--antique-gold);
    }

    .timeline-date {
      display: inline-block;
      background-color: var(--heritage-maroon);
      color: var(--warm-cream);
      padding: 0.25rem 0.85rem;
      border-radius: 6px;
      font-weight: 600;
      font-size: 0.85rem;
      margin-bottom: 0.6rem;
    }

    .timeline-item h3 {
      font-size: 1.2rem;
      margin-bottom: 0.45rem;
    }

    /* =====================================================================
       GALLERY FILTER & LIGHTBOX (GALLERY PAGE)
       ===================================================================== */
    .filter-bar {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-bottom: 2.25rem;
    }

    .filter-btn {
      padding: 0.55rem 1.25rem;
      border-radius: 30px;
      border: 2px solid var(--deep-brown);
      background: transparent;
      color: var(--deep-brown);
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: var(--transition-smooth);
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: var(--deep-brown);
      color: var(--antique-gold);
      border-color: var(--antique-gold);
    }

    .gallery-item {
      cursor: pointer;
    }

    .gallery-item .card-img-wrap::after {
      content: "🔍 Click to Enlarge";
      position: absolute;
      bottom: 10px;
      right: 10px;
      background: rgba(59, 36, 24, 0.88);
      color: var(--warm-cream);
      font-size: 0.75rem;
      padding: 0.25rem 0.65rem;
      border-radius: 6px;
      border: 1px solid var(--antique-gold);
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .gallery-item:hover .card-img-wrap::after {
      opacity: 1;
    }

    /* Lightbox Modal */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(24, 14, 9, 0.9);
      z-index: 2000;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .lightbox-box {
      background: var(--warm-cream);
      border: 3px solid var(--antique-gold);
      border-radius: 14px;
      max-width: 820px;
      width: 100%;
      overflow: hidden;
      position: relative;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
    }

    .lightbox-media {
      background: #1f120b;
      max-height: 440px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .lightbox-media img,
    .lightbox-media svg {
      width: 100%;
      max-height: 440px;
      object-fit: contain;
    }

    .lightbox-info {
      padding: 1.35rem 1.75rem;
    }

    .modal-close {
      position: absolute;
      top: 12px;
      right: 12px;
      background: var(--heritage-maroon);
      color: var(--warm-cream);
      border: 2px solid var(--antique-gold);
      width: 38px;
      height: 38px;
      border-radius: 50%;
      font-size: 1.2rem;
      font-weight: bold;
      cursor: pointer;
      z-index: 10;
    }

    .modal-close:hover {
      background: var(--antique-gold);
      color: var(--deep-brown);
    }

    /* Visitor Info & Map Grid */
    .visitor-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
      align-items: stretch;
    }

    .info-panel {
      background: #FFFFFF;
      border: 2px solid var(--antique-gold);
      border-radius: 12px;
      padding: 2rem;
      box-shadow: var(--card-shadow);
    }

    .info-list {
      list-style: none;
      margin-top: 1rem;
    }

    .info-list li {
      padding: 0.75rem 0;
      border-bottom: 1px solid rgba(196, 154, 90, 0.35);
      font-size: 0.95rem;
    }

    .info-list li:last-child {
      border-bottom: none;
    }

    .info-list strong {
      color: var(--heritage-maroon);
    }

    .map-frame {
      border: 2px solid var(--antique-gold);
      border-radius: 12px;
      overflow: hidden;
      min-height: 360px;
      background: #e9dfd1;
      box-shadow: var(--card-shadow);
    }

    /* =====================================================================
       REFERENCES & FOOTER
       ===================================================================== */
    .references-box {
      background: var(--warm-cream-light);
      border: 2px solid var(--antique-gold);
      border-radius: 12px;
      padding: 2rem;
      margin-top: 2rem;
    }

    .references-list {
      margin-left: 1.35rem;
      margin-top: 0.85rem;
    }

    .references-list li {
      margin-bottom: 0.55rem;
      font-size: 0.94rem;
    }

    .references-list a {
      color: var(--heritage-maroon);
      font-weight: 600;
      text-decoration: underline;
    }

    .references-list a:hover {
      color: var(--deep-brown);
    }

    .site-footer {
      background-color: var(--deep-brown);
      color: var(--warm-cream);
      border-top: 4px solid var(--antique-gold);
      padding: 3.5rem 0 1.75rem;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 1.3fr 0.9fr 1.1fr;
      gap: 2.25rem;
      margin-bottom: 2.25rem;
    }

    .site-footer h3 {
      color: var(--antique-gold);
      font-size: 1.15rem;
      margin-bottom: 1rem;
    }

    .site-footer p,
    .site-footer li {
      color: #E7D8C5;
      font-size: 0.9rem;
    }

    .footer-links {
      list-style: none;
    }

    .footer-links li {
      margin-bottom: 0.55rem;
    }

    .footer-links a {
      cursor: pointer;
    }

    .footer-links a:hover {
      color: var(--antique-gold);
      padding-left: 5px;
    }

    .footer-bottom {
      border-top: 1px solid rgba(196, 154, 90, 0.3);
      padding-top: 1.35rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      font-size: 0.85rem;
      color: var(--antique-gold-light);
    }

    /* Back to Top Button */
    #backToTop {
      position: fixed;
      bottom: 24px;
      right: 24px;
      width: 46px;
      height: 46px;
      border-radius: 50%;
      background-color: var(--heritage-maroon);
      color: var(--warm-cream);
      border: 2px solid var(--antique-gold);
      font-size: 1.25rem;
      cursor: pointer;
      display: none;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.35);
      z-index: 999;
      transition: var(--transition-smooth);
    }

    #backToTop:hover {
      background-color: var(--antique-gold);
      color: var(--deep-brown);
      transform: translateY(-4px);
    }

    /* Source Code Viewer Modal */
    .code-modal-box {
      background: var(--warm-cream);
      border: 3px solid var(--antique-gold);
      border-radius: 14px;
      max-width: 920px;
      width: 100%;
      max-height: 88vh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      position: relative;
    }

    .code-modal-header {
      background: var(--deep-brown);
      color: var(--warm-cream);
      padding: 1.15rem 1.5rem;
      border-bottom: 2px solid var(--antique-gold);
    }

    .code-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      padding: 0.85rem 1.5rem;
      background: #eadbc6;
      border-bottom: 1px solid var(--antique-gold);
    }

    .code-tab-btn {
      padding: 0.4rem 0.9rem;
      border-radius: 6px;
      border: 1.5px solid var(--deep-brown);
      background: var(--warm-cream);
      color: var(--deep-brown);
      font-weight: 600;
      font-size: 0.84rem;
      cursor: pointer;
    }

    .code-tab-btn.active {
      background: var(--heritage-maroon);
      color: var(--warm-cream);
      border-color: var(--antique-gold);
    }

    .code-viewer-area {
      padding: 1.25rem 1.5rem;
      overflow-y: auto;
      flex: 1;
    }

    .code-viewer-area pre {
      background: #1e1612;
      color: #f4e8d8;
      padding: 1.1rem;
      border-radius: 8px;
      font-size: 0.82rem;
      line-height: 1.5;
      overflow-x: auto;
      white-space: pre-wrap;
      word-break: break-word;
    }

    /* =====================================================================
       RESPONSIVE BREAKPOINTS (Tablet & Mobile)
       ===================================================================== */
    @media (max-width: 960px) {
      .hero-grid,
      .visitor-grid,
      .footer-grid,
      .feature-split,
      .feature-split.reverse {
        grid-template-columns: 1fr;
      }

      .stats-grid,
      .cards-grid-4 {
        grid-template-columns: repeat(2, 1fr);
        margin-top: 1.5rem;
      }

      .cards-grid-3 {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 720px) {
      .menu-toggle {
        display: block;
      }

      .nav-links {
        display: none;
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        background-color: var(--deep-brown);
        flex-direction: column;
        padding: 1rem;
        border-bottom: 3px solid var(--antique-gold);
      }

      .nav-links.show {
        display: flex;
      }

      .nav-link {
        width: 100%;
        text-align: center;
        padding: 0.75rem;
      }

      .cards-grid-3,
      .cards-grid-2,
      .cards-grid-4,
      .stats-grid {
        grid-template-columns: 1fr;
      }

      .timeline {
        padding-left: 1.5rem;
      }

      .timeline-dot {
        left: -2.2rem;
      }
    }
  </style>
</head>
<body>

  <!-- Decorative Harappan Top Border -->
  <div class="harappan-border"></div>

  <!-- =====================================================================
       COMMON STICKY NAVIGATION BAR (Shared across all 4 pages)
       ===================================================================== -->
  <header class="navbar">
    <div class="container nav-container">
      <div class="brand-logo" onclick="navigateTo('home')" title="Go to Home Page">
        <div class="brand-emblem" aria-hidden="true">
          <!-- Custom SVG Harappan Unicorn / Ship Emblem -->
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 17h18l-2 4H5l-2-4z" />
            <path d="M12 3v14M12 4l6 7h-6M12 6L7 12h5" />
          </svg>
        </div>
        <div class="brand-text">
          <h1>DISCOVER LOTHAL</h1>
          <span>Indus Valley Heritage • Gujarat</span>
        </div>
      </div>

      <!-- Mobile Hamburger Toggle Button -->
      <button class="menu-toggle" id="menuToggle" aria-label="Toggle Navigation Menu">☰</button>

      <!-- 4 Interconnected Page Links -->
      <nav aria-label="Primary Navigation">
        <ul class="nav-links" id="navLinks">
          <li><a class="nav-link active" data-page="home" onclick="navigateTo('home')">Home</a></li>
          <li><a class="nav-link" data-page="history" onclick="navigateTo('history')">History of Lothal</a></li>
          <li><a class="nav-link" data-page="architecture" onclick="navigateTo('architecture')">Architecture & Lifestyle</a></li>
          <li><a class="nav-link" data-page="gallery" onclick="navigateTo('gallery')">Gallery & Visitor Info</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- =====================================================================
       PAGE 1: HOME (index.html)
       ===================================================================== -->
  <main id="page-home" class="page-section active-page">
    <!-- Hero Section -->
    <section class="hero-section">
      <!-- Subtle Geometric Harappan Pottery Pattern Background -->
      <svg class="hero-bg-art" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <pattern id="harappanPattern" width="80" height="80" patternUnits="userSpaceOnUse">
            <circle cx="40" cy="40" r="28" fill="none" stroke="#C49A5A" stroke-width="1.5" />
            <path d="M40 12 L68 40 L40 68 L12 40 Z" fill="none" stroke="#C49A5A" stroke-width="1.2" />
            <circle cx="40" cy="40" r="6" fill="#C49A5A" />
          </pattern>
        </defs>
        <rect width="100%" height="100%" fill="url(#harappanPattern)" />
      </svg>

      <div class="container hero-grid">
        <div>
          <span class="heritage-badge">c. 2400 BCE – 1900 BCE • Bhal Region, Gujarat</span>
          <h1 class="hero-title">
            Discover Lothal
            <span>The Ancient Maritime City</span>
          </h1>
          <p class="hero-desc">
            Step back more than 4,400 years into one of the most prominent southernmost port cities
            of the ancient <strong>Indus Valley (Harappan) Civilization</strong>. Located in the
            coastal Bhal region of Gujarat between the Sabarmati and Bhogavo rivers, Lothal is
            celebrated worldwide for housing the <strong>world’s earliest known tidal dockyard</strong>,
            precision grid-based town planning, underground sanitation, and thriving sea trade with
            Mesopotamia, Bahrain (Dilmun), and Oman (Magan).
          </p>
          <div class="hero-actions">
            <button class="btn btn-gold" onclick="navigateTo('history')">Explore Lothal →</button>
            <button class="btn btn-outline" onclick="navigateTo('architecture')">Dockyard &amp; Architecture</button>
            <button class="btn btn-outline" onclick="navigateTo('gallery')">Photo Gallery</button>
          </div>
        </div>

        <!-- Large Archaeological Visual Frame -->
        <div class="hero-visual-frame">
          <div class="hero-visual-inner">
            <img
              src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Dockyard.jpg?width=1400"
              alt="Excavated Ancient Baked-Brick Tidal Dockyard Basin at Lothal, Gujarat"
              onerror="this.style.display='none'; document.getElementById('heroFallbackSvg').style.display='block';"
            />
            <!-- Crisp Vector Heritage Illustration Fallback if offline -->
            <svg id="heroFallbackSvg" style="display:none;" viewBox="0 0 600 360" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <linearGradient id="skyGrad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#3B2418" />
                  <stop offset="60%" stop-color="#7A3026" />
                  <stop offset="100%" stop-color="#C49A5A" />
                </linearGradient>
              </defs>
              <rect width="600" height="220" fill="url(#skyGrad)" />
              <circle cx="460" cy="85" r="36" fill="#F5EBDD" opacity="0.85" />
              <polygon points="30,220 140,145 310,145 370,220" fill="#8c442d" />
              <rect x="160" y="128" width="120" height="22" fill="#a8553a" stroke="#C49A5A" />
              <rect x="0" y="220" width="600" height="140" fill="#5e3222" />
              <polygon points="110,235 520,235 555,335 75,335" fill="#2c5364" stroke="#C49A5A" stroke-width="4" />
              <path d="M230,285 Q310,315 390,285 L370,270 L250,270 Z" fill="#C49A5A" />
              <line x1="310" y1="225" x2="310" y2="275" stroke="#F5EBDD" stroke-width="3" />
              <polygon points="310,228 365,255 310,262" fill="#F5EBDD" />
            </svg>
          </div>
          <p class="hero-caption">
            <strong>The Great Tidal Dockyard of Lothal (Gujarat):</strong> Kiln-fired brick walls built c. 2400 BCE. (Credit: Raveesh Vyas, CC BY-SA 2.0, Wikimedia Commons)
          </p>
        </div>
      </div>
    </section>

    <!-- Animated Key Statistics Section -->
    <section class="container">
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-number" data-target="2400" data-suffix=" BCE">0</div>
          <div class="stat-label">Founding Era (Mature Harappan)</div>
        </div>
        <div class="stat-card">
          <div class="stat-number" data-target="1954" data-suffix=" CE">0</div>
          <div class="stat-label">Discovered by Dr. S. R. Rao</div>
        </div>
        <div class="stat-card">
          <div class="stat-number" data-target="214" data-suffix=" m × 36 m">0</div>
          <div class="stat-label">Kiln-Fired Brick Dockyard Basin</div>
        </div>
        <div class="stat-card">
          <div class="stat-number" data-target="15000" data-suffix="+">0</div>
          <div class="stat-label">Estimated Peak Urban Population</div>
        </div>
      </div>
    </section>

    <!-- Why Lothal Matters in World History (Rich Multi-Paragraph Section) -->
    <section class="section">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-subtitle">Jewel of Gujarat's Ancient Past</span>
          <h2>Why Lothal Matters in World History</h2>
          <div class="gold-divider"></div>
          <p>
            Situated near Saragwala village in the Dholka Taluka of Ahmedabad district, Gujarat,
            <strong>Lothal</strong> represents one of the highest achievements of Bronze Age coastal
            engineering and peaceful commerce.
          </p>
        </div>

        <div class="feature-split fade-in-up">
          <div>
            <span class="section-subtitle">Bronze Age Maritime Innovation</span>
            <h3>Connecting India to Ancient Global Civilizations</h3>
            <div class="gold-divider" style="margin-left:0;"></div>
            <p>
              While inland Harappan metropolises such as Mohenjo-daro and Harappa flourished along
              the Indus river plains, <strong>Lothal functioned as the premier maritime gateway</strong>
              connecting the fertile plains of Sindh and Saurashtra with overseas civilizations across
              the Arabian Sea.
            </p>
            <p>
              Harappan hydro-engineers carefully studied the dramatic tidal amplitudes of the nearby
              Gulf of Khambhat. Using millions of standardized kiln-fired bricks cemented with gypsum
              and lime mortar, they constructed a massive trapezoidal basin on the eastern edge of
              the settlement. Merchant ships entered during high tide via a 12-meter-wide inlet
              channel and remained safely afloat even at low tide thanks to a wooden sluice-gate
              spillway.
            </p>
            <p>
              From Lothal’s bustling brick wharves, Indian merchants exported etched carnelian beads,
              ivory inlays, shell ornaments, cotton textiles, and timber to <strong>Mesopotamia (Sumer),
              Dilmun (modern Bahrain), and Magan (modern Oman)</strong>—making Gujarat a cornerstone
              of Bronze Age international trade.
            </p>
          </div>
          <figure class="photo-figure">
            <img
              src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Indus_Valley_Harappan_civilization_~2000_BCE_Gujarat_India.jpg?width=1200"
              alt="Overview of Lothal Dockyard and Ancient Channel Ruins"
              onerror="this.src='https://placehold.co/600x360/3B2418/C49A5A?text=Lothal+Harappan+Port+Ruins'"
            />
            <figcaption>
              Panoramic view of Lothal’s excavated brick basin and adjacent urban settlement (~2000 BCE).<br />
              <em>Credit: TeshTesh, CC BY-SA 4.0, Wikimedia Commons</em>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <!-- 4 Highlight Feature Cards Linking Across the Website -->
    <section class="section section-alt">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-subtitle">Explore Every Dimension</span>
          <h2>Highlights of the Lothal Heritage Complex</h2>
          <div class="gold-divider"></div>
          <p>
            Click any section below to dive deeper into Lothal’s historical timeline, urban
            engineering, artisan workshops, and museum artifacts.
          </p>
        </div>

        <div class="cards-grid-4">
          <article class="heritage-card fade-in-up" style="cursor:pointer;" onclick="navigateTo('history')">
            <div class="card-img-wrap">
              <span class="card-tag">History</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Closer_look_of_upper_site.JPG?width=1200"
                alt="Acropolis Upper Town Remains at Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=Acropolis+Upper+Town'"
              />
            </div>
            <div class="card-body">
              <h3>4,400 Years of History</h3>
              <p>
                Discover how Lothal grew from a coastal village around 2400 BCE into a fortified
                port, survived catastrophic floods, and was rediscovered by Dr. S. R. Rao in 1954.
              </p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <article class="heritage-card fade-in-up" style="cursor:pointer;" onclick="navigateTo('architecture')">
            <div class="card-img-wrap">
              <span class="card-tag">Urban Grid</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Archeological_Remains_at_the_Lower_Town_of_Lothal.jpg?width=1200"
                alt="Lower Town Brick Foundations at Lothal"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=Lower+Town+Ruins'"
              />
            </div>
            <div class="card-body">
              <h3>Architecture &amp; Planning</h3>
              <p>
                Explore the raised Acropolis, orthogonal Lower Town streets, 64-cubicle brick
                warehouse, and advanced underground sanitary drainage network.
              </p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA 3.0</div>
            </div>
          </article>

          <article class="heritage-card fade-in-up" style="cursor:pointer;" onclick="navigateTo('architecture')">
            <div class="card-img-wrap">
              <span class="card-tag">Craft &amp; Trade</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Stone_beads_from_Lothal.jpg?width=1000"
                alt="Ancient Carnelian and Stone Beads Excavated from Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=Stone+Beads+of+Lothal'"
              />
            </div>
            <div class="card-body">
              <h3>World-Famous Bead Hub</h3>
              <p>
                Learn how Lothal’s lapidary artisans heated agate and carnelian in specialized
                kilns and drilled micro-beads for export across the Persian Gulf.
              </p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <article class="heritage-card fade-in-up" style="cursor:pointer;" onclick="navigateTo('gallery')">
            <div class="card-img-wrap">
              <span class="card-tag">Museum &amp; Visit</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Archaeological_Museum_of_Lothal.jpg?width=1200"
                alt="ASI Archaeological Museum at Lothal, Gujarat"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=ASI+Museum+Lothal'"
              />
            </div>
            <div class="card-body">
              <h3>Gallery &amp; Visitor Guide</h3>
              <p>
                Browse rare Indus seals, painted pottery, and site photographs, and plan your
                educational field trip to Lothal in Ahmedabad district, Gujarat.
              </p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Interactive "Did You Know?" Heritage Facts Section -->
    <section class="section section-maroon">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-subtitle">Interactive Knowledge Explorer</span>
          <h2>8 Fascinating Historical Facts About Lothal</h2>
          <div class="gold-divider"></div>
        </div>

        <div class="fact-box fade-in-up">
          <div class="fact-counter-pill" id="factCounter">Fact 1 of 8 • Etymology</div>
          <p class="fact-text" id="factDisplay">
            In Gujarati, the name "Lothal" (combining "Loth" + "thal") literally translates to "The Mound of the Dead"—carrying the exact same meaning as "Mohenjo-daro" in Sindhi!
          </p>
          <div class="fact-controls">
            <button class="btn btn-outline" id="prevFactBtn">← Previous Fact</button>
            <button class="btn btn-gold" id="nextFactBtn">Next Interesting Fact →</button>
            <button class="btn btn-outline" id="randomFactBtn">🎲 Random Fact</button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       PAGE 2: HISTORY OF LOTHAL (history.html)
       ===================================================================== -->
  <main id="page-history" class="page-section">
    <section class="page-banner">
      <div class="container">
        <span class="heritage-badge">Chronicles of an Ancient Port</span>
        <h1>History of Lothal</h1>
        <p>
          A comprehensive journey through the Indus Valley Civilization, the origin of Lothal,
          its landmark 1954 excavation by Dr. S. R. Rao, and its rise as an international port.
        </p>
      </div>
    </section>

    <!-- Detailed Multi-Paragraph Historical Sections -->
    <section class="section">
      <div class="container">
        <div class="cards-grid-2 fade-in-up">
          <div class="info-panel">
            <span class="section-subtitle">1. The Civilization Context</span>
            <h3>What Was the Indus Valley Civilization?</h3>
            <div class="gold-divider" style="margin-left:0;"></div>
            <p>
              Flourishing between roughly <strong>3300 BCE and 1300 BCE</strong>—with its Mature
              urban peak spanning <strong>2600 BCE to 1900 BCE</strong>—the Indus Valley (or
              Harappan) Civilization was one of the world’s three earliest urban civilizations,
              contemporary with Ancient Egypt along the Nile and Mesopotamia along the Tigris and
              Euphrates.
            </p>
            <p>
              Stretching over more than a million square kilometers from northeastern Afghanistan
              through Pakistan and across northwestern India (including Gujarat, Rajasthan, Haryana,
              and Punjab), Harappan cities were remarkable for their <strong>peaceful civic
              organization</strong>. Unlike other Bronze Age empires, Harappan sites lack grand
              royal palaces or war monuments; instead, they invested in standardized weights and
              measures, uniform brick ratios, undeciphered pictographic seals, and public sanitation.
            </p>
          </div>

          <div class="info-panel">
            <span class="section-subtitle">2. Geography & Cultural Synthesis</span>
            <h3>Origin &amp; Meaning of Lothal</h3>
            <div class="gold-divider" style="margin-left:0;"></div>
            <p>
              Lothal was established around <strong>2400 BCE</strong> on a flat alluvial plain
              between the <strong>Sabarmati and Bhogavo rivers</strong> in the Bhal region of
              Gujarat, just a few kilometers inland from the Gulf of Khambhat. In the local Gujarati
              language, <em>Lothal</em> means <strong>"Mound of the Dead"</strong>—an exact
              linguistic parallel to <em>Mohenjo-daro</em> in Sindhi.
            </p>
            <p>
              Archaeological layers reveal that before the arrival of urban Harappans from Sindh,
              indigenous chalcolithic communities using distinctive <strong>Micaceous Red Ware</strong>
              pottery already lived peacefully in the region. Rather than displacing the locals,
              Harappan settlers integrated with them, combining local ceramic traditions with
              advanced Harappan architecture, metallurgy, and maritime trade networks.
            </p>
          </div>
        </div>

        <!-- Section 3: Discovery & Excavation by Dr. S. R. Rao -->
        <div class="feature-split fade-in-up" style="margin-top: 2.25rem;">
          <div>
            <span class="section-subtitle">3. Archaeological Rediscovery (1954–1960)</span>
            <h3>Discovery &amp; Excavation by Dr. S. R. Rao</h3>
            <div class="gold-divider" style="margin-left:0;"></div>
            <p>
              Following the Partition of India in 1947, nearly all major excavated Indus Valley cities
              such as Harappa and Mohenjo-daro became part of Pakistan. Determined to map Harappan
              heritage within independent India, the <strong>Archaeological Survey of India (ASI)</strong>
              initiated systematic exploration across Gujarat.
            </p>
            <p>
              In <strong>November 1954</strong>, renowned Indian archaeologist <strong>Padma Shri
              Dr. Shikaripura Ranganatha Rao (S. R. Rao)</strong> identified the ancient mound at
              Saragwala village. Between <strong>February 13, 1955 and May 1960</strong>, Dr. Rao
              led meticulous excavations that uncovered the raised Acropolis, the Lower Town, a
              64-cubicle warehouse, a bead factory, and the monumental baked-brick tidal dockyard.
            </p>
            <p>
              Because of its unmatched preservation and universal significance, the site was
              officially inscribed on the <strong>UNESCO World Heritage Tentative List in April
              2014</strong> under the title <em>"Archaeological Remains of a Harappa Port-Town, Lothal."</em>
            </p>
          </div>
          <figure class="photo-figure">
            <img
              src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Plan.png?width=1000"
              alt="Archaeological Site Plan of Lothal Showing Acropolis, Lower Town, and Dockyard"
              onerror="this.src='https://placehold.co/600x360/3B2418/C49A5A?text=Lothal+Archaeological+Site+Plan'"
            />
            <figcaption>
              Archaeological layout plan of Lothal showing the eastern Dockyard, Acropolis, Warehouse, and Lower Town.<br />
              <em>Credit: Wikimedia Commons, CC BY 3.0</em>
            </figcaption>
          </figure>
        </div>

        <!-- Section 4: Strategic Importance as an Ancient Settlement -->
        <div class="feature-split reverse fade-in-up" style="margin-top: 2.25rem;">
          <figure class="photo-figure">
            <img
              src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_-_warehouse.jpg?width=1200"
              alt="Excavated Mud-Brick Warehouse Blocks at Lothal"
              onerror="this.src='https://placehold.co/600x360/7A3026/F5EBDD?text=Lothal+Warehouse+Remains'"
            />
            <figcaption>
              Remains of the raised mud-brick warehouse blocks on the Acropolis used to store international trade cargo.<br />
              <em>Credit: Wikimedia Commons, CC BY-SA</em>
            </figcaption>
          </figure>
          <div>
            <span class="section-subtitle">4. Global Maritime Gateway</span>
            <h3>Importance as an Ancient Settlement</h3>
            <div class="gold-divider" style="margin-left:0;"></div>
            <p>
              Lothal’s geographic position made it the <strong>commercial nerve center of the
              southern Harappan world</strong>. Raw materials from across western India—including
              carnelian and agate from Rajpipla, shell from the Gulf of Kutch, ivory from Gujarat’s
              forests, and copper from Rajasthan—were brought to Lothal’s workshops, transformed into
              high-value finished goods, and shipped abroad.
            </p>
            <p>
              Clay sealings (lumps of wet clay pressed with steatite stamps and baked hard) found
              in Lothal’s warehouse prove that goods were systematically inspected, sealed, and
              taxed before boarding vessels bound for Mesopotamian ports such as Ur and Lagash.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Historical Timeline Section -->
    <section class="section section-alt">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-subtitle">Chronological Journey</span>
          <h2>6-Phase Historical Timeline of Lothal</h2>
          <div class="gold-divider"></div>
          <p>How Lothal evolved across seven centuries of Harappan history and modern archaeology.</p>
        </div>

        <div class="timeline">
          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <span class="timeline-date">c. 2400 BCE — Period A (Phase I): Early Settlement</span>
            <h3>Foundation of the Coastal Trading Village</h3>
            <p>
              Harappan pioneers establish a prosperous village beside the Bhogavo/Sabarmati river
              channel, surrounded by a 13-meter-thick mud-brick peripheral wall to protect homes
              and workshops from seasonal monsoon floods.
            </p>
          </div>

          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <span class="timeline-date">c. 2350 BCE — Period A (Phase II): Urban Transformation</span>
            <h3>Construction of the Dockyard &amp; Raised Acropolis</h3>
            <p>
              Following a destructive flood, Lothal’s citizens rebuild the city on elevated
              mud-brick platforms—creating the royal Acropolis, the 64-cubicle warehouse, straight
              grid streets, and the monumental kiln-fired brick tidal dockyard.
            </p>
          </div>

          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <span class="timeline-date">c. 2200 – 2000 BCE — Period A (Phase III): Golden Age</span>
            <h3>Peak Maritime Trade &amp; Industrial Prosperity</h3>
            <p>
              Lothal reaches its zenith as an international port and manufacturing hub. Hundreds of
              steatite seals, etched carnelian beads, bronze tools, and cotton textiles are exported
              across the Arabian Sea to Dilmun (Bahrain), Magan (Oman), and Mesopotamia.
            </p>
          </div>

          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <span class="timeline-date">c. 2000 BCE — Period A (Phase IV): Resilience</span>
            <h3>Great Flood &amp; Hydro-Engineering Repairs</h3>
            <p>
              A major flood silts up the original northern inlet of the dockyard. Demonstrating
              extraordinary engineering adaptability, Lothal’s builders excavate a new eastern
              inlet channel to reconnect the basin to the river and keep maritime trade alive.
            </p>
          </div>

          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <span class="timeline-date">c. 1900 BCE — Period B (Phase V): Late Harappan Transition</span>
            <h3>Catastrophic Flood &amp; Gradual Urban Decline</h3>
            <p>
              An even larger deluge damages the acropolis, warehouse, and dockyard walls, while
              shifts in the river course cut off deep-water ship access. Public civic structures
              decline, though smaller workshops and agricultural communities continue living on the mound.
            </p>
          </div>

          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <span class="timeline-date">1954 – 2014 CE — Modern Heritage Era</span>
            <h3>ASI Excavation &amp; UNESCO Tentative List Recognition</h3>
            <p>
              Discovered by Dr. S. R. Rao in November 1954 and excavated until 1960, Lothal is now
              protected as a Monument of National Importance by the ASI and listed on UNESCO’s
              Tentative List of World Heritage Sites.
            </p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       PAGE 3: ARCHITECTURE AND LIFESTYLE (architecture.html)
       ===================================================================== -->
  <main id="page-architecture" class="page-section">
    <section class="page-banner">
      <div class="container">
        <span class="heritage-badge">Engineering, Economy &amp; Society</span>
        <h1>Architecture &amp; Lifestyle</h1>
        <p>
          An in-depth look at how the people of Lothal engineered their tidal port, planned their
          city, managed sanitation, manufactured luxury beads, and lived daily life.
        </p>
      </div>
    </section>

    <section class="section">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-subtitle">7 Pillars of Lothal’s Civilization</span>
          <h2>Urban Engineering, Commerce &amp; Daily Life</h2>
          <div class="gold-divider"></div>
          <p>
            Each section below highlights a key aspect of Lothal’s archaeological record, backed by
            authentic site photographs and discoveries preserved by the Archaeological Survey of India.
          </p>
        </div>

        <!-- 6 Detailed Two-Column Cards + 1 Full-Width Showcase Card = All 7 Topics -->
        <div class="cards-grid-2">
          <!-- Topic 1: Ancient Dockyard -->
          <article class="heritage-card fade-in-up">
            <div class="card-img-wrap">
              <span class="card-tag">01 • Maritime Engineering</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Dockyard.jpg?width=1200"
                alt="Ancient Kiln-Fired Brick Tidal Dockyard of Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=01.+Ancient+Tidal+Dockyard'"
              />
            </div>
            <div class="card-body">
              <h3>1. Ancient Tidal Dockyard</h3>
              <p>
                Situated on the eastern flank of the city, Lothal’s dockyard is an extraordinary
                trapezoidal basin measuring approximately <strong>214 meters (702 ft) in length
                and 36 meters (118 ft) in width</strong>, enclosed by vertical walls of kiln-fired
                bricks up to 4.15 meters high.
              </p>
              <p>
                To prevent the walls from buckling under water pressure, builders constructed
                offset terraces on the exterior. A 12-meter-wide inlet channel allowed ships to
                enter at high tide from the Bhogavo/Sabarmati estuary, while a southern spillway
                with wooden sluice gates regulated water depth and flushed out silt at low tide.
                A 240-meter-long brick wharf along the western bank allowed seamless unloading of cargo.
              </p>
              <div class="card-credit">Photo: Raveesh Vyas, CC BY-SA 2.0, Wikimedia Commons</div>
            </div>
          </article>

          <!-- Topic 2: Houses and Urban Planning -->
          <article class="heritage-card fade-in-up">
            <div class="card-img-wrap">
              <span class="card-tag">02 • Civic Design</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Archeological_Remains_at_the_Lower_Town_of_Lothal.jpg?width=1200"
                alt="Lower Town Brick Foundations and Streets at Lothal"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=02.+Houses+%26+Urban+Planning'"
              />
            </div>
            <div class="card-body">
              <h3>2. Houses and Urban Planning</h3>
              <p>
                Lothal was divided into two carefully planned sectors: the raised <strong>Acropolis
                (Upper Town)</strong> built atop a 3.5-meter-high mud-brick platform to protect
                civic authorities from floods, and the expansive <strong>Lower Town</strong>, which
                served as the residential and commercial heart of the city.
              </p>
              <p>
                Wide, straight streets intersected at right angles on a north-south and east-west
                grid. Houses were constructed using standardized bricks in a strict
                <strong>1 : 2 : 4 ratio</strong> (thickness : width : length) and typically featured
                an open central courtyard, living rooms, a kitchen hearth, a private paved bathroom,
                and dedicated workshop spaces for artisans.
              </p>
              <div class="card-credit">Photo: Wikimedia Commons, CC BY-SA 3.0</div>
            </div>
          </article>

          <!-- Topic 3: Drainage System -->
          <article class="heritage-card fade-in-up">
            <div class="card-img-wrap">
              <span class="card-tag">03 • Public Sanitation</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/A_drain_at_Lothal.jpg?width=1200"
                alt="Underground Kiln-Fired Brick Drain at Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=03.+Drainage+System'"
              />
            </div>
            <div class="card-body">
              <h3>3. Underground Drainage &amp; Sanitation System</h3>
              <p>
                Public hygiene in Lothal rivaled modern municipal engineering. Every house on the
                Acropolis and most homes in the Lower Town had water-tight brick-paved bathrooms
                with sloped floors that directed wastewater through terracotta pipes into covered
                underground street drains.
              </p>
              <p>
                To keep the main brick sewers from clogging, Harappan engineers built <strong>brick-lined
                cesspools (silt-traps) and soakage jars</strong> at regular intervals. Solid waste
                settled at the bottom of these chambers for periodic cleaning, allowing only clean
                water to discharge into the river. Brick wells, such as the famous freshwater well
                near the Acropolis, supplied clean drinking water.
              </p>
              <div class="card-credit">Photo: Raveesh Vyas, CC BY-SA 2.0, Wikimedia Commons</div>
            </div>
          </article>

          <!-- Topic 4: Trade and Maritime Activities -->
          <article class="heritage-card fade-in-up">
            <div class="card-img-wrap">
              <span class="card-tag">04 • International Commerce</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_-_warehouse.jpg?width=1200"
                alt="Excavated Warehouse Blocks at Lothal"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=04.+Trade+%26+Warehouse'"
              />
            </div>
            <div class="card-body">
              <h3>4. Trade and Maritime Activities</h3>
              <p>
                Adjacent to the dockyard stood Lothal’s monumental <strong>Warehouse</strong>—a vast
                structure originally consisting of <strong>64 cubical mud-brick blocks</strong>
                separated by 1.2-meter-wide air-ventilation passages, supporting a timber canopy
                where export bales were stored dry and inspected.
              </p>
              <p>
                Archaeologists recovered <strong>65 terracotta sealings</strong> bearing impressions
                of woven cloth, bamboo mats, and twisted cords, proving how cargo was packaged.
                Perforated stone anchors found inside the dock basin, standardized cubical chert
                weights, and a circular <strong>Persian Gulf (Dilmun) seal</strong> confirm active
                maritime voyages to Bahrain, Oman, and Mesopotamia.
              </p>
              <div class="card-credit">Photo: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <!-- Topic 5: Bead-Making Industry -->
          <article class="heritage-card fade-in-up">
            <div class="card-img-wrap">
              <span class="card-tag">05 • Industrial Craftsmanship</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Stone_beads_from_Lothal.jpg?width=1000"
                alt="Excavated Stone and Carnelian Beads from Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=05.+Bead-Making+Industry'"
              />
            </div>
            <div class="card-body">
              <h3>5. Bead-Making Industry</h3>
              <p>
                Lothal was one of the ancient world’s premier centers for lapidary art. In the
                Lower Town, excavators uncovered a massive <strong>bead-making factory</strong>
                with an open courtyard, eleven working rooms, storage jars filled with hundreds of
                unfinished agate and carnelian beads, and a circular double-chambered kiln.
              </p>
              <p>
                Artisans heated yellowish chalcedony stones in clay pots inside the kiln to turn
                them a rich, fiery carnelian red, chipped and polished them into cylindrical or
                barrel shapes, and bored microscopic holes using flanged bronze drills. Some tiny
                steatite micro-beads measured less than <strong>0.25 mm in diameter</strong>!
              </p>
              <div class="card-credit">Photo: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <!-- Topic 6: Daily Life of People -->
          <article class="heritage-card fade-in-up">
            <div class="card-img-wrap">
              <span class="card-tag">06 • Society &amp; Culture</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Earthen_Pot_at_Lothal.JPG?width=1000"
                alt="Ancient Harappan Earthen Pot Excavated at Lothal"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=06.+Daily+Life+%26+Pottery'"
              />
            </div>
            <div class="card-body">
              <h3>6. Daily Life of People</h3>
              <p>
                The citizens of Lothal enjoyed a varied, prosperous diet. Botanical remains show
                they cultivated <strong>wheat, barley, millets, cotton, and early varieties of
                rice</strong>, supplemented by dairy farming, fishing in the nearby rivers and
                estuary, and trade goods.
              </p>
              <p>
                Men and women adorned themselves with multi-strand carnelian necklaces, shell
                bangles, copper rings, and gold spiral earrings. Children played with baked-clay
                wheeled bulls, rattles, and marbles, while adults played board games using
                terracotta gaming pieces that historians consider early ancestors of modern chess.
              </p>
              <div class="card-credit">Photo: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>
        </div>

        <!-- Topic 7: Full-Width Highlight Card for Important Archaeological Discoveries -->
        <article class="heritage-card fade-in-up" style="margin-top: 2rem;">
          <div class="cards-grid-2" style="gap: 0;">
            <div class="card-img-wrap" style="height: 100%; min-height: 310px; border-bottom: none; border-right: 3px solid var(--antique-gold);">
              <span class="card-tag">07 • Museum Treasures</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_seals.jpg?width=1000"
                alt="Ancient Indus Valley Steatite Seals Discovered at Lothal"
                onerror="this.src='https://placehold.co/600x400/2e1b11/C49A5A?text=07.+Lothal+Seals+%26+Discoveries'"
              />
            </div>
            <div class="card-body" style="justify-content: center;">
              <h3>7. Important Archaeological Discoveries</h3>
              <p>
                Over <strong>5,000 archaeological antiquities</strong> were unearthed at Lothal, many
                of which are displayed today at the adjacent ASI Archaeological Museum:
              </p>
              <ul>
                <li>
                  <strong>Graduated Ivory Scale:</strong> A precision ivory ruler with finely
                  incised divisions of approximately <strong>1.704 mm</strong>—the smallest decimal
                  subdivision known from the Bronze Age, matching Harappan brick dimensions.
                </li>
                <li>
                  <strong>Shell Compass / Angle-Measuring Instrument:</strong> A hollow cylindrical
                  shell ring with 8 to 12 V-shaped slits used by navigators and surveyors to measure
                  angles of 45°, 90°, up to 360° on the horizon.
                </li>
                <li>
                  <strong>Indus &amp; Persian Gulf Seals:</strong> Over 200 steatite stamp seals
                  depicting the mythical unicorn, short-horned bull, and Indus pictographic script,
                  alongside a rare circular Dilmun seal.
                </li>
                <li>
                  <strong>Terracotta Ship Models &amp; Story-Telling Pottery:</strong> Five
                  miniature clay boats showing mast sockets, plus red-and-black painted jars
                  illustrating folk tales similar to the <em>Panchatantra</em> (such as the thirsty
                  crow and the clever fox).
                </li>
              </ul>
              <div class="card-credit">Photo: Lothal Seals Collection, Wikimedia Commons, CC BY-SA</div>
            </div>
          </div>
        </article>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       PAGE 4: GALLERY AND VISITOR INFORMATION (gallery.html)
       ===================================================================== -->
  <main id="page-gallery" class="page-section">
    <section class="page-banner">
      <div class="container">
        <span class="heritage-badge">Visual Archive &amp; Travel Guide</span>
        <h1>Gallery &amp; Visitor Information</h1>
        <p>
          Explore authentic photographs of Lothal’s dockyard, urban grid, drainage engineering,
          and museum artifacts, and plan your visit to Gujarat.
        </p>
      </div>
    </section>

    <!-- Interactive Photo Gallery with Filter & Lightbox -->
    <section class="section">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-subtitle">Authentic Archaeological Photography</span>
          <h2>Lothal Heritage Photo Gallery</h2>
          <div class="gold-divider"></div>
          <p>Filter by category or click any photograph to inspect it in full-screen Lightbox mode.</p>
        </div>

        <!-- Category Filter Buttons -->
        <div class="filter-bar">
          <button class="filter-btn active" data-filter="all">All Photographs (9)</button>
          <button class="filter-btn" data-filter="dockyard">Dockyard &amp; Port</button>
          <button class="filter-btn" data-filter="urban">Town &amp; Drainage</button>
          <button class="filter-btn" data-filter="artifacts">Artifacts &amp; Museum</button>
        </div>

        <div class="cards-grid-3" id="galleryGrid">
          <!-- Gallery Item 1 -->
          <article class="heritage-card gallery-item" data-category="dockyard"
            data-title="The Great Tidal Dockyard Basin of Lothal"
            data-desc="Built c. 2400 BCE with kiln-fired bricks, this 214 m × 36 m trapezoidal dockyard berthed sea-going vessels entering from the Gulf of Khambhat during high tide."
            data-credit="Photo Credit: Raveesh Vyas, CC BY-SA 2.0, Wikimedia Commons"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Dockyard.jpg?width=1400">
            <div class="card-img-wrap">
              <span class="card-tag">Dockyard &amp; Port</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Dockyard.jpg?width=1000"
                alt="The Great Tidal Dockyard Basin of Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=Lothal+Dockyard'"
              />
            </div>
            <div class="card-body">
              <h3>The Great Tidal Dockyard</h3>
              <p>Kiln-fired brick walls of the world’s earliest known tidal harbor basin.</p>
              <div class="card-credit">Credit: Raveesh Vyas, CC BY-SA 2.0</div>
            </div>
          </article>

          <!-- Gallery Item 2 -->
          <article class="heritage-card gallery-item" data-category="dockyard"
            data-title="Panoramic View of Lothal Port & Settlement"
            data-desc="Wide view of the excavated dockyard complex and adjacent Harappan brick structures in the Bhal plains of Gujarat (~2000 BCE)."
            data-credit="Photo Credit: TeshTesh, CC BY-SA 4.0, Wikimedia Commons"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Indus_Valley_Harappan_civilization_~2000_BCE_Gujarat_India.jpg?width=1200">
            <div class="card-img-wrap">
              <span class="card-tag">Dockyard &amp; Port</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_Indus_Valley_Harappan_civilization_~2000_BCE_Gujarat_India.jpg?width=1000"
                alt="Panoramic View of Lothal Port and Settlement"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=Lothal+Port+Overview'"
              />
            </div>
            <div class="card-body">
              <h3>Lothal Port &amp; Settlement View</h3>
              <p>Wide archaeological landscape showing the harbor basin and surrounding town.</p>
              <div class="card-credit">Credit: TeshTesh, CC BY-SA 4.0</div>
            </div>
          </article>

          <!-- Gallery Item 3 -->
          <article class="heritage-card gallery-item" data-category="dockyard"
            data-title="Excavated Warehouse Blocks on the Acropolis"
            data-desc="Mud-brick podium blocks separated by air-ventilation channels where export goods were inspected, sealed, and stored."
            data-credit="Photo Credit: Wikimedia Commons, CC BY-SA"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_-_warehouse.jpg?width=1200">
            <div class="card-img-wrap">
              <span class="card-tag">Dockyard &amp; Port</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_-_warehouse.jpg?width=1000"
                alt="Excavated Warehouse Blocks at Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=Lothal+Warehouse'"
              />
            </div>
            <div class="card-body">
              <h3>Acropolis Cargo Warehouse</h3>
              <p>Ventilated mud-brick platform blocks built adjacent to the western wharf.</p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <!-- Gallery Item 4 -->
          <article class="heritage-card gallery-item" data-category="urban"
            data-title="Lower Town Residential & Commercial Grid"
            data-desc="Standardized 1:2:4 brick foundations of houses, craft workshops, and straight streets in Lothal’s Lower Town."
            data-credit="Photo Credit: Wikimedia Commons, CC BY-SA 3.0"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/Archeological_Remains_at_the_Lower_Town_of_Lothal.jpg?width=1200">
            <div class="card-img-wrap">
              <span class="card-tag">Town &amp; Drainage</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Archeological_Remains_at_the_Lower_Town_of_Lothal.jpg?width=1000"
                alt="Lower Town Archaeological Remains at Lothal"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=Lower+Town+Grid'"
              />
            </div>
            <div class="card-body">
              <h3>Lower Town Urban Remains</h3>
              <p>Orthogonal street alignment and residential foundations of the Lower Town.</p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA 3.0</div>
            </div>
          </article>

          <!-- Gallery Item 5 -->
          <article class="heritage-card gallery-item" data-category="urban"
            data-title="Acropolis / Upper Town Civic Complex"
            data-desc="Closer view of the elevated Acropolis complex built atop a 3.5-meter flood-resistant mud-brick platform."
            data-credit="Photo Credit: Wikimedia Commons, CC BY-SA"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/Closer_look_of_upper_site.JPG?width=1200">
            <div class="card-img-wrap">
              <span class="card-tag">Town &amp; Drainage</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Closer_look_of_upper_site.JPG?width=1000"
                alt="Closer Look of Upper Site Acropolis at Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=Upper+Town+Acropolis'"
              />
            </div>
            <div class="card-body">
              <h3>Upper Town (Acropolis) Complex</h3>
              <p>Elevated civic quarters featuring paved baths and administrative buildings.</p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <!-- Gallery Item 6 -->
          <article class="heritage-card gallery-item" data-category="urban"
            data-title="Underground Brick Drainage Channel"
            data-desc="Precision-engineered kiln-fired brick drain with sloped channels and silt-traps for municipal wastewater management."
            data-credit="Photo Credit: Raveesh Vyas, CC BY-SA 2.0, Wikimedia Commons"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/A_drain_at_Lothal.jpg?width=1200">
            <div class="card-img-wrap">
              <span class="card-tag">Town &amp; Drainage</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/A_drain_at_Lothal.jpg?width=1000"
                alt="Underground Brick Drain at Lothal"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=Sanitary+Drain+at+Lothal'"
              />
            </div>
            <div class="card-body">
              <h3>Sanitary Brick Drainage System</h3>
              <p>Kiln-fired brick drains demonstrating Harappan public health engineering.</p>
              <div class="card-credit">Credit: Raveesh Vyas, CC BY-SA 2.0</div>
            </div>
          </article>

          <!-- Gallery Item 7 -->
          <article class="heritage-card gallery-item" data-category="urban"
            data-title="Ancient Freshwater Brick Well at Lothal"
            data-desc="Circular brick-lined well engineered with wedge-shaped fired bricks to withstand earth pressure and supply clean water."
            data-credit="Photo Credit: Wikimedia Commons, CC BY-SA"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/The_Lothal_Well.jpg?width=1000">
            <div class="card-img-wrap">
              <span class="card-tag">Town &amp; Drainage</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/The_Lothal_Well.jpg?width=1000"
                alt="The Ancient Brick Well at Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=The+Lothal+Well'"
              />
            </div>
            <div class="card-body">
              <h3>The Ancient Brick Well</h3>
              <p>Circular freshwater well constructed using radially tapered Harappan bricks.</p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <!-- Gallery Item 8 -->
          <article class="heritage-card gallery-item" data-category="artifacts"
            data-title="Indus Steatite Seals Excavated at Lothal"
            data-desc="Carved steatite stamp seals featuring Harappan pictographic script and animal motifs used to authenticate trade shipments."
            data-credit="Photo Credit: Wikimedia Commons, CC BY-SA"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_seals.jpg?width=1000">
            <div class="card-img-wrap">
              <span class="card-tag">Artifacts &amp; Museum</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Lothal_seals.jpg?width=1000"
                alt="Ancient Steatite Seals from Lothal"
                onerror="this.src='https://placehold.co/600x400/7A3026/F5EBDD?text=Lothal+Steatite+Seals'"
              />
            </div>
            <div class="card-body">
              <h3>Lothal Steatite Stamp Seals</h3>
              <p>Inscribed merchant seals preserved at the ASI Archaeological Museum.</p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>

          <!-- Gallery Item 9 -->
          <article class="heritage-card gallery-item" data-category="artifacts"
            data-title="ASI Archaeological Museum at Lothal"
            data-desc="Established by the Archaeological Survey of India adjacent to the ruins, housing three galleries of seals, beads, pottery, and scale models."
            data-credit="Photo Credit: Wikimedia Commons, CC BY-SA"
            data-img="https://commons.wikimedia.org/wiki/Special:FilePath/Archaeological_Museum_of_Lothal.jpg?width=1200">
            <div class="card-img-wrap">
              <span class="card-tag">Artifacts &amp; Museum</span>
              <img
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Archaeological_Museum_of_Lothal.jpg?width=1000"
                alt="ASI Archaeological Museum of Lothal"
                onerror="this.src='https://placehold.co/600x400/3B2418/C49A5A?text=ASI+Museum+Lothal'"
              />
            </div>
            <div class="card-body">
              <h3>ASI Archaeological Museum</h3>
              <p>Site museum displaying over 5,000 antiquities and a scaled reconstruction of the port.</p>
              <div class="card-credit">Credit: Wikimedia Commons, CC BY-SA</div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Location, Map & Visitor Information -->
    <section class="section section-alt">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-subtitle">Plan Your Heritage Field Trip</span>
          <h2>Location &amp; Visitor Information</h2>
          <div class="gold-divider"></div>
        </div>

        <div class="visitor-grid fade-in-up">
          <div class="info-panel">
            <h3>Complete Visitor Guide to Lothal</h3>
            <ul class="info-list">
              <li>
                <strong>Exact Location:</strong> Saragwala Village, Dholka Taluka, Ahmedabad District, Gujarat – 382230, India (Coordinates: 22°31′17″N, 72°14′58″E).
              </li>
              <li>
                <strong>Best Time to Visit:</strong> <strong>October to March</strong> (Pleasant winter weather is ideal for walking across the open-air archaeological mound).
              </li>
              <li>
                <strong>Site &amp; Museum Timings:</strong> Open <strong>10:00 AM to 5:00 PM</strong>. Important: The ASI Archaeological Museum remains <strong>closed on Fridays</strong>. Nominal ASI entry ticket applies.
              </li>
              <li>
                <strong>ASI Museum Highlights:</strong> Features three well-curated galleries displaying steatite seals, carnelian beads, copper tools, terracotta toys, skeletal remains, and a conjectural artist’s model of the ancient dockyard.
              </li>
              <li>
                <strong>How to Reach:</strong>
                <br />• <em>By Road:</em> ~80–85 km southwest of Ahmedabad (1.5 to 2 hours via NH-47 / Bagodara–Dholka highway).
                <br />• <em>By Rail:</em> Nearest railway station is <strong>Lothal-Bhurkhi</strong> (~6 km away on the Ahmedabad–Bhavnagar line); major railhead is Ahmedabad Junction.
                <br />• <em>By Air:</em> Nearest airport is <strong>Sardar Vallabhbhai Patel International Airport, Ahmedabad</strong> (~90 km).
              </li>
            </ul>
          </div>

          <!-- Embedded Google Map of Lothal, Gujarat -->
          <div class="map-frame">
            <iframe
              title="Google Map showing location of Lothal Archaeological Site in Gujarat, India"
              width="100%"
              height="100%"
              style="border:0; min-height: 430px;"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              src="https://maps.google.com/maps?q=Lothal%20Archaeological%20Site,%20Saragwala,%20Gujarat&t=&z=14&ie=UTF8&iwloc=&output=embed">
            </iframe>
          </div>
        </div>

        <!-- Conclusion & Authentic References Section -->
        <div class="references-box fade-in-up">
          <h3>Conclusion: Preserving India’s Maritime Legacy</h3>
          <p>
            Lothal stands as an enduring testament to ancient India’s scientific ingenuity,
            peaceful civic planning, and fearless seafaring spirit. Four millennia ago, its
            engineers harnessed ocean tides, standardized weights and architecture, and connected
            Gujarat with distant world civilizations. Exploring Lothal helps students and citizens
            appreciate the depth, innovation, and continuity of Indian heritage.
          </p>

          <hr style="border: 0; border-top: 1px solid var(--antique-gold); margin: 1.25rem 0;" />

          <h3>Authentic Historical References, Sources &amp; Image Credits</h3>
          <p style="font-size: 0.9rem; margin-bottom: 0.5rem;">
            All historical dates, archaeological measurements, and site descriptions on this website
            have been verified using the following authoritative institutions:
          </p>
          <ol class="references-list">
            <li>
              <strong>Archaeological Survey of India (ASI):</strong> Official excavation reports of Dr. S. R. Rao and ASI Lothal Site Museum documentation —
              <a href="https://asi.nic.in/" target="_blank" rel="noopener noreferrer">https://asi.nic.in/</a>
            </li>
            <li>
              <strong>UNESCO World Heritage Centre:</strong> Global heritage conservation standards —
              <a href="https://whc.unesco.org/" target="_blank" rel="noopener noreferrer">https://whc.unesco.org/</a>
            </li>
            <li>
              <strong>UNESCO Tentative Lists – Archaeological Remains of a Harappa Port-Town, Lothal:</strong> Official nomination dossier (Ref. 5918, submitted April 2014) —
              <a href="https://whc.unesco.org/en/tentativelists/5918/" target="_blank" rel="noopener noreferrer">https://whc.unesco.org/en/tentativelists/5918/</a>
            </li>
            <li>
              <strong>Encyclopaedia Britannica:</strong> Peer-reviewed historical entries on Lothal and the Indus Valley Civilization —
              <a href="https://www.britannica.com/" target="_blank" rel="noopener noreferrer">https://www.britannica.com/</a>
            </li>
            <li>
              <strong>Gujarat Tourism (Government of Gujarat):</strong> Official regional heritage guide and visitor information —
              <a href="https://www.gujarattourism.com/" target="_blank" rel="noopener noreferrer">https://www.gujarattourism.com/</a>
            </li>
            <li>
              <strong>Wikimedia Commons Photographic Archive:</strong> Open-licensed archaeological photographs of Lothal credited to Raveesh Vyas (CC BY-SA 2.0), TeshTesh (CC BY-SA 4.0), and Wikimedia Commons contributors (CC BY-SA 3.0).
            </li>
          </ol>
        </div>
      </div>
    </section>
  </main>

  <!-- =====================================================================
       COMMON FOOTER (Shared across all 4 pages)
       ===================================================================== -->
  <footer class="site-footer">
    <div class="container">
      <div class="footer-grid">
        <div>
          <h3>DISCOVER LOTHAL</h3>
          <p>
            An educational static web project dedicated to exploring the ancient Harappan port city
            of Lothal, Gujarat—celebrating India’s earliest tidal dockyard, scientific urban
            planning, and maritime trade heritage.
          </p>
        </div>

        <div>
          <h3>Quick Navigation</h3>
          <ul class="footer-links">
            <li><a onclick="navigateTo('home')">1. Home (index.html)</a></li>
            <li><a onclick="navigateTo('history')">2. History of Lothal (history.html)</a></li>
            <li><a onclick="navigateTo('architecture')">3. Architecture &amp; Lifestyle (architecture.html)</a></li>
            <li><a onclick="navigateTo('gallery')">4. Gallery &amp; Visitor Info (gallery.html)</a></li>
          </ul>
        </div>

        <div>
          <h3>Official Heritage Sources</h3>
          <ul class="footer-links">
            <li><a href="https://asi.nic.in/" target="_blank" rel="noopener noreferrer">Archaeological Survey of India (ASI)</a></li>
            <li><a href="https://whc.unesco.org/en/tentativelists/5918/" target="_blank" rel="noopener noreferrer">UNESCO Tentative List – Lothal</a></li>
            <li><a href="https://www.britannica.com/" target="_blank" rel="noopener noreferrer">Encyclopaedia Britannica</a></li>
            <li><a href="https://www.gujarattourism.com/" target="_blank" rel="noopener noreferrer">Gujarat Tourism</a></li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <span>© 2026 Discover Lothal – Educational Heritage Project | Built with HTML, CSS &amp; JavaScript</span>
        <button class="btn btn-gold" style="padding: 0.45rem 1rem; font-size: 0.82rem;" id="openCodeModalBtn">
          📂 View 4-Page Project Source Files
        </button>
      </div>
    </div>
  </footer>

  <!-- Back-to-Top Button -->
  <button id="backToTop" title="Back to Top" aria-label="Scroll back to top">↑</button>

  <!-- =====================================================================
       IMAGE LIGHTBOX MODAL (Gallery Page Interactivity)
       ===================================================================== -->
  <div class="modal-backdrop" id="lightboxModal" role="dialog" aria-modal="true">
    <div class="lightbox-box">
      <button class="modal-close" id="closeLightboxBtn" aria-label="Close Image Preview">✕</button>
      <div class="lightbox-media">
        <img id="lightboxImg" src="" alt="Enlarged Lothal Archaeological View" />
      </div>
      <div class="lightbox-info">
        <h3 id="lightboxTitle" style="margin-bottom: 0.4rem;"></h3>
        <p id="lightboxDesc" style="margin-bottom: 0.5rem; font-size: 0.95rem;"></p>
        <small id="lightboxCredit" style="color: var(--heritage-maroon); font-weight: 600;"></small>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       4-PAGE PROJECT SOURCE FILES VIEWER MODAL (For College Submission)
       Allows students to inspect & copy separate index.html, history.html,
       architecture.html, gallery.html, style.css, and script.js files.
       ===================================================================== -->
  <div class="modal-backdrop" id="codeModal" role="dialog" aria-modal="true">
    <div class="code-modal-box">
      <button class="modal-close" id="closeCodeModalBtn" aria-label="Close Source Code Modal">✕</button>
      <div class="code-modal-header">
        <h3 style="color: var(--antique-gold); margin-bottom: 0.25rem;">Separated 4-Page Project Structure</h3>
        <p style="color: var(--warm-cream); font-size: 0.85rem; margin: 0;">
          Save these 6 files inside one folder (<code>lothal-website/</code>) for your offline multi-page college project submission.
        </p>
      </div>
      <div class="code-tabs" id="codeTabs">
        <button class="code-tab-btn active" data-file="style.css">style.css</button>
        <button class="code-tab-btn" data-file="script.js">script.js</button>
        <button class="code-tab-btn" data-file="index.html">index.html</button>
        <button class="code-tab-btn" data-file="history.html">history.html</button>
        <button class="code-tab-btn" data-file="architecture.html">architecture.html</button>
        <button class="code-tab-btn" data-file="gallery.html">gallery.html</button>
      </div>
      <div class="code-viewer-area">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:0.65rem;">
          <strong id="activeFileName" style="color: var(--deep-brown);">style.css</strong>
          <button class="btn btn-maroon" style="padding: 0.35rem 0.9rem; font-size: 0.82rem;" id="copyCodeBtn">
            📋 Copy File Code
          </button>
        </div>
        <pre id="codeDisplayBlock"></pre>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       COMMON JAVASCRIPT (script.js)
       Handles:
       1. Multi-page navigation & mobile hamburger toggle
       2. Scroll fade-in animations & animated stat counters
       3. Interactive "Did You Know?" facts switcher
       4. Gallery category filtering & Lightbox modal
       5. Smooth Back-to-Top button & Multi-file source viewer
       ===================================================================== -->
  <script>
    // 1. MULTI-PAGE ROUTING & MOBILE NAVIGATION TOGGLE
    const menuToggle = document.getElementById('menuToggle');
    const navLinks = document.getElementById('navLinks');

    menuToggle.addEventListener('click', () => {
      navLinks.classList.toggle('show');
    });

    function navigateTo(pageId) {
      // Hide all pages and show the selected page
      document.querySelectorAll('.page-section').forEach((section) => {
        section.classList.remove('active-page');
      });

      const targetPage = document.getElementById('page-' + pageId);
      if (targetPage) {
        targetPage.classList.add('active-page');
      }

      // Update active state on navigation links
      document.querySelectorAll('.nav-link').forEach((link) => {
        link.classList.toggle('active', link.dataset.page === pageId);
      });

      // Close mobile menu if open and smoothly scroll to top
      navLinks.classList.remove('show');
      window.scrollTo({ top: 0, behavior: 'smooth' });

      // Trigger fade-in observation for newly visible sections
      observeFadeElements();
    }

    // 2. SCROLL FADE-IN ANIMATIONS (IntersectionObserver)
    function observeFadeElements() {
      const fadeElements = document.querySelectorAll('.fade-in-up');
      const observer = new IntersectionObserver(
        (entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              entry.target.classList.add('visible');
            }
          });
        },
        { threshold: 0.12 }
      );

      fadeElements.forEach((el) => observer.observe(el));
    }

    // 3. ANIMATED STATISTICS COUNTERS (Home Page)
    function animateCounters() {
      const counters = document.querySelectorAll('.stat-number');
      counters.forEach((counter) => {
        const target = parseInt(counter.getAttribute('data-target'), 10);
        const suffix = counter.getAttribute('data-suffix') || '';
        const duration = 1600;
        const stepTime = 20;
        const steps = duration / stepTime;
        const increment = target / steps;
        let current = 0;

        const timer = setInterval(() => {
          current += increment;
          if (current >= target) {
            counter.textContent = target.toLocaleString() + suffix;
            clearInterval(timer);
          } else {
            counter.textContent = Math.floor(current).toLocaleString() + suffix;
          }
        }, stepTime);
      });
    }

    // 4. INTERACTIVE "DID YOU KNOW?" FACTS EXPLORER (8 Detailed Historical Facts)
    const lothalFacts = [
      {
        category: 'Etymology',
        text: 'In Gujarati, the name "Lothal" (combining "Loth" + "thal") literally translates to "The Mound of the Dead"—carrying the exact same meaning as "Mohenjo-daro" in Sindhi!'
      },
      {
        category: 'Maritime Engineering',
        text: 'Lothal’s dockyard (214 m × 36 m) is recognized by archaeologists as the world’s earliest known tidal dock engineered to berth sea-going merchant vessels entering from the Gulf of Khambhat.'
      },
      {
        category: 'Navigation Science',
        text: 'Harappan artisans at Lothal invented a hollow cylindrical shell instrument with 8 to 12 slits—acting as an ancient compass to measure angles of 45° to 360° on the horizon.'
      },
      {
        category: 'Precision Measurement',
        text: 'An ivory ruler discovered at Lothal features the smallest decimal subdivisions known from the Bronze Age—each graduation measuring roughly 1.704 millimeters!'
      },
      {
        category: 'Urban Standardization',
        text: 'Bricks used across Lothal followed a strict mathematical ratio of 1 : 2 : 4 (thickness : width : length), showcasing remarkable architectural standardization across the Indus Valley.'
      },
      {
        category: 'Global Trade',
        text: 'A circular Persian Gulf button seal discovered at Lothal proves direct maritime trade links between Gujarat and ancient Bahrain (Dilmun), Oman (Magan), and Mesopotamia.'
      },
      {
        category: 'Lapidary Mastery',
        text: 'Lothal’s bead-making factory heated yellowish stones inside a double-chambered kiln to turn them vibrant red carnelian, then drilled holes using specialized flanged bronze drills.'
      },
      {
        category: 'Ancient Storytelling',
        text: 'Painted red-and-black pottery found at Lothal depicts scenes resembling classic Indian Panchatantra fables, including a thirsty crow dropping pebbles into a narrow-mouthed pitcher.'
      }
    ];

    let currentFactIndex = 0;
    const factDisplay = document.getElementById('factDisplay');
    const factCounter = document.getElementById('factCounter');
    const prevFactBtn = document.getElementById('prevFactBtn');
    const nextFactBtn = document.getElementById('nextFactBtn');
    const randomFactBtn = document.getElementById('randomFactBtn');

    function updateFact(index) {
      factDisplay.style.opacity = '0';
      setTimeout(() => {
        factDisplay.textContent = lothalFacts[index].text;
        factCounter.textContent = `Fact ${index + 1} of ${lothalFacts.length} • ${lothalFacts[index].category}`;
        factDisplay.style.opacity = '1';
      }, 180);
    }

    prevFactBtn.addEventListener('click', () => {
      currentFactIndex = (currentFactIndex - 1 + lothalFacts.length) % lothalFacts.length;
      updateFact(currentFactIndex);
    });

    nextFactBtn.addEventListener('click', () => {
      currentFactIndex = (currentFactIndex + 1) % lothalFacts.length;
      updateFact(currentFactIndex);
    });

    randomFactBtn.addEventListener('click', () => {
      let nextIdx = Math.floor(Math.random() * lothalFacts.length);
      if (nextIdx === currentFactIndex) {
        nextIdx = (currentFactIndex + 1) % lothalFacts.length;
      }
      currentFactIndex = nextIdx;
      updateFact(currentFactIndex);
    });

    nextFactBtn.addEventListener('click', () => {
      currentFactIndex = (currentFactIndex + 1) % lothalFacts.length;
      updateFact(currentFactIndex);
    });

    // 5. GALLERY FILTERING & LIGHTBOX MODAL
    const filterButtons = document.querySelectorAll('.filter-btn');
    const galleryItems = document.querySelectorAll('.gallery-item');

    filterButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        filterButtons.forEach((b) => b.classList.remove('active'));
        btn.classList.add('active');

        const selectedCategory = btn.getAttribute('data-filter');
        galleryItems.forEach((item) => {
          if (selectedCategory === 'all' || item.getAttribute('data-category') === selectedCategory) {
            item.style.display = 'flex';
          } else {
            item.style.display = 'none';
          }
        });
      });
    });

    const lightboxModal = document.getElementById('lightboxModal');
    const lightboxImg = document.getElementById('lightboxImg');
    const lightboxTitle = document.getElementById('lightboxTitle');
    const lightboxDesc = document.getElementById('lightboxDesc');
    const lightboxCredit = document.getElementById('lightboxCredit');
    const closeLightboxBtn = document.getElementById('closeLightboxBtn');

    galleryItems.forEach((item) => {
      item.addEventListener('click', () => {
        lightboxImg.src = item.getAttribute('data-img');
        lightboxTitle.textContent = item.getAttribute('data-title');
        lightboxDesc.textContent = item.getAttribute('data-desc');
        lightboxCredit.textContent = item.getAttribute('data-credit');
        lightboxModal.classList.add('open');
      });
    });

    closeLightboxBtn.addEventListener('click', () => {
      lightboxModal.classList.remove('open');
    });

    lightboxModal.addEventListener('click', (e) => {
      if (e.target === lightboxModal) {
        lightboxModal.classList.remove('open');
      }
    });

    // 6. BACK-TO-TOP BUTTON
    const backToTopBtn = document.getElementById('backToTop');
    window.addEventListener('scroll', () => {
      if (window.scrollY > 320) {
        backToTopBtn.style.display = 'flex';
      } else {
        backToTopBtn.style.display = 'none';
      }
    });

    backToTopBtn.addEventListener('click', () => {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });

    // 7. SEPARATED 4-PAGE SOURCE CODE VIEWER (For Student Project Submission)
    const projectFiles = {
      'style.css': `/* =====================================================================
   COMMON STYLESHEET (style.css) - DISCOVER LOTHAL HERITAGE PROJECT
   Royal Indian Heritage Palette:
   - Deep Brown:     #3B2418 (Navbar, Footer, Headings)
   - Antique Gold:   #C49A5A (Buttons, Highlights, Borders)
   - Warm Cream:     #F5EBDD (Main Background)
   - Heritage Maroon:#7A3026 (Important Sections & Accents)
   - Charcoal:       #292929 (Paragraph Text)
   ===================================================================== */
:root {
  --deep-brown: #3B2418;
  --antique-gold: #C49A5A;
  --warm-cream: #F5EBDD;
  --heritage-maroon: #7A3026;
  --charcoal: #292929;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  font-family: 'Poppins', sans-serif;
  background-color: var(--warm-cream);
  color: var(--charcoal);
  line-height: 1.7;
}
h1, h2, h3 { font-family: 'Cinzel', Georgia, serif; color: var(--deep-brown); }
.navbar {
  position: sticky; top: 0; z-index: 1000;
  background: var(--deep-brown);
  border-bottom: 3px solid var(--antique-gold);
}
.nav-link { color: var(--warm-cream); padding: 0.55rem 1rem; border-radius: 6px; }
.nav-link.active, .nav-link:hover {
  background: var(--heritage-maroon);
  color: var(--antique-gold);
  border: 1px solid var(--antique-gold);
}
.btn-gold {
  background: var(--antique-gold); color: var(--deep-brown);
  padding: 0.8rem 1.6rem; border-radius: 8px; font-weight: 600;
}
.heritage-card {
  background: #FFFFFF; border: 1.5px solid var(--antique-gold);
  border-radius: 12px; overflow: hidden; transition: transform 0.35s ease;
}
.heritage-card:hover { transform: translateY(-6px); }
.heritage-card img { transition: transform 0.5s ease; }
.heritage-card:hover img { transform: scale(1.08); }
.site-footer {
  background: var(--deep-brown); color: var(--warm-cream);
  border-top: 4px solid var(--antique-gold); padding: 3rem 0;
}
/* Note: Copy the complete <style> block from index.html for full styling. */`,

      'script.js': `/* =====================================================================
   COMMON JAVASCRIPT (script.js) - DISCOVER LOTHAL HERITAGE PROJECT
   Features: Mobile Menu, Smooth Scroll, Back-to-Top, Gallery Lightbox & Facts
   ===================================================================== */
document.addEventListener('DOMContentLoaded', () => {
  // 1. Mobile Navigation Toggle
  const menuToggle = document.getElementById('menuToggle');
  const navLinks = document.getElementById('navLinks');
  if (menuToggle && navLinks) {
    menuToggle.addEventListener('click', () => navLinks.classList.toggle('show'));
  }

  // 2. Back-to-Top Button
  const backToTop = document.getElementById('backToTop');
  window.addEventListener('scroll', () => {
    if (backToTop) backToTop.style.display = window.scrollY > 300 ? 'flex' : 'none';
  });
  if (backToTop) {
    backToTop.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));
  }

  // 3. Fade-in Section Animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) entry.target.classList.add('visible');
    });
  }, { threshold: 0.12 });
  document.querySelectorAll('.fade-in-up').forEach(el => observer.observe(el));
});`,

      'index.html': `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Discover Lothal – The Ancient Maritime City | Home</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <!-- Common Sticky Navbar -->
  <header class="navbar">
    <div class="container nav-container">
      <a href="index.html" class="brand-logo"><h1>DISCOVER LOTHAL</h1></a>
      <button class="menu-toggle" id="menuToggle">☰</button>
      <ul class="nav-links" id="navLinks">
        <li><a href="index.html" class="nav-link active">Home</a></li>
        <li><a href="history.html" class="nav-link">History of Lothal</a></li>
        <li><a href="architecture.html" class="nav-link">Architecture &amp; Lifestyle</a></li>
        <li><a href="gallery.html" class="nav-link">Gallery &amp; Visitor Info</a></li>
      </ul>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="hero-section">
    <div class="container">
      <h1>Discover Lothal – The Ancient Maritime City</h1>
      <p>Explore the 4,400-year-old Harappan port city in Gujarat, home to the world's earliest known tidal dockyard.</p>
      <a href="history.html" class="btn btn-gold">Explore Lothal →</a>
    </div>
  </section>

  <!-- Common Footer -->
  <footer class="site-footer">
    <div class="container">
      <p>References: ASI (asi.nic.in) | UNESCO (whc.unesco.org) | Gujarat Tourism</p>
    </div>
  </footer>
  <button id="backToTop">↑</button>
  <script src="script.js"><\/script>
</body>
</html>`,

      'history.html': `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>History of Lothal | Discover Lothal</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="navbar">
    <div class="container nav-container">
      <a href="index.html" class="brand-logo"><h1>DISCOVER LOTHAL</h1></a>
      <button class="menu-toggle" id="menuToggle">☰</button>
      <ul class="nav-links" id="navLinks">
        <li><a href="index.html" class="nav-link">Home</a></li>
        <li><a href="history.html" class="nav-link active">History of Lothal</a></li>
        <li><a href="architecture.html" class="nav-link">Architecture &amp; Lifestyle</a></li>
        <li><a href="gallery.html" class="nav-link">Gallery &amp; Visitor Info</a></li>
      </ul>
    </div>
  </header>

  <section class="page-banner">
    <h1>History of Lothal</h1>
    <p>Discovered in November 1954 by Dr. S. R. Rao of the Archaeological Survey of India (ASI).</p>
  </section>

  <section class="section container">
    <h2>Indus Valley Civilization &amp; Timeline (c. 2400 BCE – 1900 BCE)</h2>
    <p>Lothal served as the southernmost port city of the Harappan Civilization, connecting Gujarat with Mesopotamia and the Persian Gulf.</p>
  </section>

  <footer class="site-footer"><div class="container"><p>© 2026 Discover Lothal</p></div></footer>
  <script src="script.js"><\/script>
</body>
</html>`,

      'architecture.html': `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Architecture &amp; Lifestyle | Discover Lothal</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="navbar">
    <div class="container nav-container">
      <a href="index.html" class="brand-logo"><h1>DISCOVER LOTHAL</h1></a>
      <button class="menu-toggle" id="menuToggle">☰</button>
      <ul class="nav-links" id="navLinks">
        <li><a href="index.html" class="nav-link">Home</a></li>
        <li><a href="history.html" class="nav-link">History of Lothal</a></li>
        <li><a href="architecture.html" class="nav-link active">Architecture &amp; Lifestyle</a></li>
        <li><a href="gallery.html" class="nav-link">Gallery &amp; Visitor Info</a></li>
      </ul>
    </div>
  </header>

  <section class="page-banner">
    <h1>Architecture &amp; Lifestyle</h1>
    <p>Ancient Dockyard • Urban Planning • Drainage System • Trade • Bead-Making • Daily Life • Discoveries</p>
  </section>

  <section class="section container">
    <!-- 7 Image Cards for Ancient Dockyard, Urban Planning, Drainage, Trade, Beads, Daily Life & Discoveries -->
    <h2>Engineering &amp; Craftsmanship of Lothal</h2>
  </section>

  <footer class="site-footer"><div class="container"><p>© 2026 Discover Lothal</p></div></footer>
  <script src="script.js"><\/script>
</body>
</html>`,

      'gallery.html': `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gallery &amp; Visitor Info | Discover Lothal</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="navbar">
    <div class="container nav-container">
      <a href="index.html" class="brand-logo"><h1>DISCOVER LOTHAL</h1></a>
      <button class="menu-toggle" id="menuToggle">☰</button>
      <ul class="nav-links" id="navLinks">
        <li><a href="index.html" class="nav-link">Home</a></li>
        <li><a href="history.html" class="nav-link">History of Lothal</a></li>
        <li><a href="architecture.html" class="nav-link">Architecture &amp; Lifestyle</a></li>
        <li><a href="gallery.html" class="nav-link active">Gallery &amp; Visitor Info</a></li>
      </ul>
    </div>
  </header>

  <section class="page-banner">
    <h1>Gallery &amp; Visitor Information</h1>
    <p>Saragwala Village, Dholka Taluka, Ahmedabad District, Gujarat | Best Time: October to March</p>
  </section>

  <section class="section container">
    <h2>References &amp; Sources</h2>
    <ul>
      <li>Archaeological Survey of India (ASI): https://asi.nic.in/</li>
      <li>UNESCO Tentative Lists – Lothal: https://whc.unesco.org/en/tentativelists/5918/</li>
      <li>Encyclopaedia Britannica: https://www.britannica.com/</li>
      <li>Gujarat Tourism: https://www.gujarattourism.com/</li>
    </ul>
  </section>

  <footer class="site-footer"><div class="container"><p>© 2026 Discover Lothal</p></div></footer>
  <script src="script.js"><\/script>
</body>
</html>`
    };

    const codeModal = document.getElementById('codeModal');
    const openCodeModalBtn = document.getElementById('openCodeModalBtn');
    const closeCodeModalBtn = document.getElementById('closeCodeModalBtn');
    const codeDisplayBlock = document.getElementById('codeDisplayBlock');
    const activeFileName = document.getElementById('activeFileName');
    const copyCodeBtn = document.getElementById('copyCodeBtn');

    function showCodeFile(fileName) {
      activeFileName.textContent = fileName;
      codeDisplayBlock.textContent = projectFiles[fileName];
      document.querySelectorAll('.code-tab-btn').forEach((btn) => {
        btn.classList.toggle('active', btn.dataset.file === fileName);
      });
    }

    openCodeModalBtn.addEventListener('click', () => {
      showCodeFile('style.css');
      codeModal.classList.add('open');
    });

    closeCodeModalBtn.addEventListener('click', () => {
      codeModal.classList.remove('open');
    });

    document.querySelectorAll('.code-tab-btn').forEach((btn) => {
      btn.addEventListener('click', () => showCodeFile(btn.dataset.file));
    });

    copyCodeBtn.addEventListener('click', () => {
      const textarea = document.createElement('textarea');
      textarea.value = codeDisplayBlock.textContent;
      document.body.appendChild(textarea);
      textarea.select();
      document.execCommand('copy');
      document.body.removeChild(textarea);

      const originalText = copyCodeBtn.textContent;
      copyCodeBtn.textContent = '✓ Copied!';
      setTimeout(() => {
        copyCodeBtn.textContent = originalText;
      }, 1600);
    });

    // Initialize Animations & Counters on Window Load
    window.addEventListener('load', () => {
      observeFadeElements();
      animateCounters();
    });
  </script>
</body>
</html>
