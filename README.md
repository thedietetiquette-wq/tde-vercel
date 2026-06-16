<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Diet Etiquette | Nutrition & Metabolic Health Practice, Shahdara, Delhi NCR</title>
<meta name="description" content="Practitioner-led nutrition and metabolic health support for weight, PCOS, thyroid, prediabetes, fatty liver and gut health. Based in Shahdara, East Delhi, serving Delhi NCR and online across India.">
<meta name="robots" content="index, follow">

<!-- Open Graph -->
<meta property="og:type" content="website">
<meta property="og:locale" content="en_IN">
<meta property="og:site_name" content="The Diet Etiquette">
<meta property="og:title" content="The Diet Etiquette | Nutrition & Metabolic Health Practice">
<meta property="og:description" content="Practitioner-led, personalised nutrition support for weight, PCOS, thyroid, prediabetes, fatty liver and gut health. Based in Shahdara, East Delhi. Online consultations across Delhi NCR and India.">
<!-- TODO: replace with the live site URL and a real share image before going live -->
<meta property="og:url" content="https://www.thedietetiquette.com/">
<meta property="og:image" content="https://www.thedietetiquette.com/og-image.jpg">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #F4E7D6;
    --bg-soft: #FBF6EE;
    --card: #FFFFFF;
    --terracotta: #C1623D;
    --terracotta-deep: #8E4A2E;
    --ink: #3A2C22;
    --muted: #9A8676;
    --line: #E7D2BA;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.7;
    font-size: 16px;
  }

  h1, h2, h3 {
    font-family: 'Fraunces', serif;
    color: var(--terracotta-deep);
    line-height: 1.15;
    font-weight: 600;
  }

  /* ── TOP BAR ───────────────────────────────────── */
  .topbar {
    position: sticky;
    top: 0;
    z-index: 50;
    background: rgba(244, 231, 214, 0.92);
    backdrop-filter: blur(6px);
    border-bottom: 1px solid var(--line);
  }

  .topbar-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 24px;
    max-width: 880px;
    margin: 0 auto;
    gap: 12px;
  }

  .wordmark {
    font-family: 'Fraunces', serif;
    font-weight: 600;
    font-size: 17px;
    color: var(--terracotta-deep);
    letter-spacing: 0.01em;
    white-space: nowrap;
  }

  /* ── BUTTONS ───────────────────────────────────── */
  .btn {
    display: inline-block;
    background: var(--terracotta);
    color: #FFF8F0;
    font-weight: 600;
    padding: 14px 28px;
    border-radius: 999px;
    text-decoration: none;
    font-size: 15px;
    transition: transform 0.15s ease, background 0.2s ease;
    white-space: nowrap;
  }

  .btn:hover { background: var(--terracotta-deep); transform: translateY(-1px); }

  .btn.small { padding: 9px 18px; font-size: 13px; }

  .btn.inverse { background: #FFF8F0; color: var(--terracotta-deep); }
  .btn.inverse:hover { background: #ffffff; }

  /* ── HERO ──────────────────────────────────────── */
  .hero {
    padding: 90px 24px 70px;
    max-width: 880px;
    margin: 0 auto;
  }

  .hero-eyebrow {
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: var(--terracotta);
    margin-bottom: 18px;
  }

  .hero h1 {
    font-size: clamp(34px, 5.5vw, 54px);
    max-width: 680px;
    margin-bottom: 22px;
  }

  .hero p {
    font-size: 17px;
    color: var(--ink);
    max-width: 560px;
    margin-bottom: 32px;
    opacity: 0.85;
  }

  /* ── FIELD NOTE (signature element) ──────────────── */
  .field-note {
    border-left: 3px solid var(--terracotta);
    padding: 16px 24px;
    margin: 32px 0;
    background: var(--bg-soft);
    border-radius: 0 12px 12px 0;
    max-width: 600px;
  }

  .field-note .label {
    display: block;
    font-family: 'Inter', sans-serif;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 8px;
  }

  .field-note p {
    font-family: 'Fraunces', serif;
    font-style: italic;
    font-size: 17px;
    color: var(--terracotta-deep);
    line-height: 1.55;
  }

  /* ── SECTIONS ──────────────────────────────────── */
  section { padding: 60px 24px; scroll-margin-top: 70px; }

  .section-inner { max-width: 880px; margin: 0 auto; }

  .section-label {
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--terracotta);
    margin-bottom: 14px;
  }

  section h2 {
    font-size: clamp(26px, 4vw, 36px);
    margin-bottom: 18px;
    max-width: 620px;
  }

  section > .section-inner > p {
    max-width: 620px;
    opacity: 0.85;
    font-size: 15.5px;
  }

  /* ── WHO WE HELP GRID ─────────────────────────────── */
  .help-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 14px;
    margin-top: 32px;
  }

  .help-card {
    background: var(--card);
    border-radius: 14px;
    padding: 22px 20px;
    border: 1px solid var(--line);
  }

  .help-card h3 {
    font-family: 'Inter', sans-serif;
    font-size: 15.5px;
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 6px;
  }

  .help-card p {
    font-size: 13.5px;
    color: var(--muted);
    line-height: 1.5;
  }

  @media (max-width: 880px) { .help-grid { grid-template-columns: repeat(2, 1fr); } }
  @media (max-width: 520px) {
    .help-grid { grid-template-columns: 1fr; }
    .hero { padding: 60px 20px 50px; }
  }

  /* ── APPROACH ─────────────────────────────────────── */
  #approach p { max-width: 620px; font-size: 15.5px; margin-bottom: 16px; opacity: 0.9; }

  /* ── DISCOVERY CALL ─────────────────────────────────── */
  .discovery-wrap { padding: 0 24px 60px; }

  .discovery {
    background: var(--terracotta);
    color: #FFF6EE;
    border-radius: 24px;
    padding: 50px 36px;
    max-width: 880px;
    margin: 0 auto;
  }

  .discovery .section-inner { max-width: 660px; padding: 0; }
  .discovery h2 { color: #FFF6EE; }
  .discovery p { opacity: 0.95; margin-bottom: 16px; font-size: 15.5px; }

  .discovery .price-tag {
    display: inline-block;
    font-family: 'Fraunces', serif;
    font-weight: 600;
    font-size: 15px;
    background: rgba(255,255,255,0.16);
    padding: 6px 18px;
    border-radius: 999px;
    margin-bottom: 20px;
  }

  /* ── PROGRAMME CARD ─────────────────────────────────── */
  .programme-card {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 18px;
    padding: 32px;
    margin-top: 24px;
    max-width: 620px;
  }

  .programme-card .tag {
    display: inline-block;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--terracotta);
    background: var(--bg);
    padding: 5px 14px;
    border-radius: 999px;
    margin-bottom: 14px;
  }

  .programme-card h3 {
    font-size: 21px;
    margin-bottom: 10px;
  }

  .programme-card p { font-size: 15px; opacity: 0.85; }

  /* ── FAQ ──────────────────────────────────────────── */
  .faq-list { max-width: 700px; margin-top: 28px; }

  .faq-item { border-bottom: 1px solid var(--line); padding: 20px 0; }

  .faq-item summary {
    font-family: 'Fraunces', serif;
    font-weight: 600;
    font-size: 17px;
    cursor: pointer;
    list-style: none;
    position: relative;
    padding-right: 36px;
  }

  .faq-item summary::-webkit-details-marker { display: none; }

  .faq-item summary::after {
    content: '+';
    position: absolute;
    right: 0;
    top: -2px;
    font-size: 22px;
    color: var(--terracotta);
  }

  .faq-item[open] summary::after { content: '\2212'; }

  .faq-item p {
    margin-top: 12px;
    color: var(--ink);
    opacity: 0.85;
    font-size: 15px;
    max-width: 620px;
  }

  /* ── FOOTER ───────────────────────────────────────── */
  footer {
    background: var(--terracotta-deep);
    color: #FBE9DC;
    padding: 56px 24px 40px;
    text-align: center;
  }

  footer .wordmark2 {
    font-family: 'Fraunces', serif;
    font-size: 21px;
    font-weight: 600;
    color: #FFFFFF;
    margin-bottom: 10px;
  }

  footer p {
    opacity: 0.8;
    font-size: 14px;
    margin-bottom: 24px;
    max-width: 460px;
    margin-left: auto;
    margin-right: auto;
  }

  footer .foot-meta {
    margin-top: 32px;
    font-size: 12.5px;
    opacity: 0.55;
  }

  /* ── FOCUS STATES ───────────────────────────────────── */
  a:focus-visible, summary:focus-visible {
    outline: 2px solid var(--terracotta-deep);
    outline-offset: 3px;
    border-radius: 6px;
  }

  @media (prefers-reduced-motion: reduce) {
    html { scroll-behavior: auto; }
    .btn { transition: none; }
  }

  /* ── HERO LOCATION LINE ─────────────────────────────── */
  .hero-meta {
    margin-top: 18px;
    font-size: 12.5px;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
  }

  /* ── COMMON REASONS ─────────────────────────────────── */
  .reason-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px 28px;
    margin-top: 28px;
    max-width: 700px;
  }

  .reason-item {
    position: relative;
    padding-left: 22px;
    font-size: 15px;
    color: var(--ink);
    opacity: 0.9;
    line-height: 1.5;
  }

  .reason-item::before {
    content: '';
    position: absolute;
    left: 0;
    top: 8px;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--terracotta);
    opacity: 0.7;
  }

  @media (max-width: 600px) { .reason-grid { grid-template-columns: 1fr; } }

  /* ── SOFT INLINE CTA ────────────────────────────────── */
  .section-cta { margin-top: 28px; }

  .section-cta a {
    color: var(--terracotta-deep);
    font-weight: 600;
    text-decoration: underline;
    text-decoration-color: var(--terracotta);
    text-underline-offset: 4px;
  }

  /* ── PRACTITIONER ───────────────────────────────────── */
  .practitioner-grid {
    display: grid;
    grid-template-columns: 160px 1fr;
    gap: 32px;
    margin-top: 28px;
    align-items: start;
  }

  .practitioner-photo {
    width: 160px;
    height: 160px;
    border-radius: 18px;
    overflow: hidden;
    flex-shrink: 0;
    border: 1px solid var(--line);
  }

  .practitioner-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .practitioner-text p {
    font-size: 15.5px;
    opacity: 0.9;
    margin-bottom: 14px;
    max-width: 580px;
  }

  @media (max-width: 600px) {
    .practitioner-grid { grid-template-columns: 1fr; }
    .practitioner-photo { width: 120px; height: 120px; }
  }

  /* ── REVIEWS ─────────────────────────────────────────── */
  .review-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
    margin-top: 28px;
  }

  .review-card {
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 22px;
  }

  .review-stars {
    color: var(--terracotta);
    font-size: 15px;
    margin-bottom: 10px;
    letter-spacing: 2px;
  }

  .review-text {
    font-size: 14px;
    font-style: italic;
    color: var(--muted);
    margin-bottom: 12px;
    line-height: 1.55;
  }

  .review-name {
    font-size: 12.5px;
    font-weight: 600;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--terracotta-deep);
  }

  @media (max-width: 700px) { .review-grid { grid-template-columns: 1fr; } }
</style>
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-Q6Q7B1HH0J"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-Q6Q7B1HH0J');
</script>
</head>
<body>

<!-- ── TOP BAR ─────────────────────────────────────── -->
<div class="topbar">
  <div class="topbar-inner">
    <span class="wordmark">The Diet Etiquette</span>
    <a class="btn small" href="#discovery">Book a Discovery Call</a>
  </div>
</div>

<!-- ── HERO ─────────────────────────────────────────── -->
<header class="hero">
  <div class="hero-eyebrow">The Diet Etiquette</div>
  <h1>Personalised Nutrition Support for Weight, PCOS, Thyroid, Gut Health &amp; Metabolic Health</h1>
  <p>Personalised, science-based nutrition support for weight concerns, PCOS, thyroid, prediabetes, gut health, persistent hunger, cravings, and low energy. Based in Shahdara, East Delhi, with consultations online across Delhi NCR and India.</p>
  <a class="btn" href="#discovery">Book a Discovery Call · ₹499</a>
  <div class="hero-meta">Shahdara · East Delhi · Delhi NCR · Online Consultations Across India</div>
</header>

<!-- ── WHO WE HELP ───────────────────────────────────── -->
<section id="who-we-help">
  <div class="section-inner">
    <div class="section-label">Who TDE Works With</div>
    <h2>Support across these areas</h2>
    <p>Each comes with its own physiological picture, and its own nutrition priorities.</p>
    <div class="help-grid">
      <div class="help-card">
        <h3>Weight Loss</h3>
        <p>For stuck weight, slow progress, and persistent hunger despite diet attempts.</p>
      </div>
      <div class="help-card">
        <h3>Weight Gain</h3>
        <p>For poor appetite and difficulty building mass.</p>
      </div>
      <div class="help-card">
        <h3>Muscle Gain</h3>
        <p>Protein strategy and training nutrition support.</p>
      </div>
      <div class="help-card">
        <h3>PCOS</h3>
        <p>Insulin resistance, hormonal imbalance, and cravings.</p>
      </div>
      <div class="help-card">
        <h3>Prediabetes</h3>
        <p>Blood sugar regulation and metabolic risk reduction.</p>
      </div>
      <div class="help-card">
        <h3>Fatty Liver</h3>
        <p>Dietary fat management and liver health support.</p>
      </div>
      <div class="help-card">
        <h3>Gut Health</h3>
        <p>Bloating, irregular digestion, and food intolerances.</p>
      </div>
      <div class="help-card">
        <h3>Thyroid Support</h3>
        <p>Energy, weight, and metabolic rate optimisation.</p>
      </div>
    </div>
  </div>
</section>

<!-- ── COMMON REASONS PEOPLE REACH OUT ────────────────── -->
<section id="common-reasons">
  <div class="section-inner">
    <div class="section-label">Common Reasons People Reach Out</div>
    <h2>If any of this sounds familiar</h2>
    <div class="reason-grid">
      <div class="reason-item">Hungry again soon after eating a full meal</div>
      <div class="reason-item">Constant cravings, especially in the evening</div>
      <div class="reason-item">Evening snacking that feels hard to control</div>
      <div class="reason-item">Tired despite sleeping enough</div>
      <div class="reason-item">Weight that hasn't moved in weeks or months</div>
      <div class="reason-item">PCOS-related weight and hormone challenges</div>
      <div class="reason-item">Bloating after meals, no matter what's eaten</div>
      <div class="reason-item">Difficulty gaining weight or building muscle</div>
      <div class="reason-item">Always thinking about food</div>
      <div class="reason-item">Never feeling properly full after meals</div>
    </div>
  </div>
</section>

<!-- ── HOW TDE HELPS ─────────────────────────────────── -->
<section id="approach">
  <div class="section-inner">
    <div class="section-label">How TDE Helps</div>
    <h2>It starts with why, not with what to eat</h2>
    <p>Most diet plans start with "eat this, avoid that." TDE starts with a different question: why are you hungry again so soon, why do cravings keep coming back, why does your energy crash by afternoon?</p>

    <div class="field-note">
      <span class="label">Field Note</span>
      <p>Some people eat a full meal and feel satisfied for hours. Others eat the same meal and are reaching for food again within 90 minutes. That's often a satiety signal problem, not a willpower problem.</p>
    </div>

    <p>Once that's understood, your plan is built around foods that actually keep you full and energised: enough protein at each meal, the right vegetables, and fats that work with your body instead of against it. Carbs aren't cut out completely, they're adjusted to what suits you.</p>
    <p>If something extra is ever needed, like a supplement, it's added only where food alone can't cover the gap. It's never the starting point, and never a shortcut.</p>
    <p>And most importantly, the plan has to fit your actual life. Your routine, your food preferences, your work schedule. Not something that only looks good on paper.</p>
  </div>
</section>

<!-- ── DISCOVERY CALL ───────────────────────────────────── -->
<div class="discovery-wrap">
  <div class="discovery" id="discovery">
    <div class="section-inner">
      <div class="section-label" style="color:#FFD9C2;">Get Started</div>
      <h2>Book a Discovery Call</h2>
      <span class="price-tag">₹499</span>
      <p>Before any plan is made, we sit down and properly understand your situation. Your history, your daily routine, your goals, and what hasn't worked so far.</p>
      <p>You'll gain clarity on the factors that may be contributing to your hunger, cravings, energy dips, weight concerns, or overall nutrition challenges, and what the right next step looks like for you.</p>
      <p>A summary along with the next steps will be shared on WhatsApp within 24 hours.</p>
      <a class="btn inverse" href="https://wa.me/919891190938?text=Hi%20Priyanka%2C%20I%20came%20across%20The%20Diet%20Etiquette%20and%20would%20like%20to%20book%20a%20Discovery%20Call.%20%E2%82%B9499." target="_blank" rel="noopener">Book Your Discovery Call · ₹499</a>
    </div>
  </div>
</div>

<!-- ── NUTRITION SUPPORT OPTIONS ─────────────────────────── -->
<section id="programmes">
  <div class="section-inner">
    <div class="section-label">Nutrition Support Options</div>
    <h2>Support designed around your situation</h2>
    <p>Following your Discovery Call, recommendations may include TDE Foundation, TDE Transformation, or Extended Nutrition Support.</p>
    <p>Many clients ultimately progress into the TDE Transformation pathway. However, recommendations are based on individual goals, health history, lifestyle, nutrition challenges, and support requirements.</p>
    <p>The most appropriate option is discussed during the Discovery Call, rather than selected in advance.</p>
  </div>
</section>

<!-- ── MEET THE PRACTITIONER ───────────────────────────── -->
<section id="practitioner">
  <div class="section-inner">
    <div class="section-label">Meet The Practitioner</div>
    <h2>Meet Priyanka</h2>
    <div class="practitioner-grid">
      <div class="practitioner-photo"><img src="priyanka.png" alt="Priyanka, Nutrition Practitioner at The Diet Etiquette" loading="lazy"></div>
      <div class="practitioner-text">
        <p>The Diet Etiquette was started after seeing the same pattern again and again: people doing everything "right" on paper, following diet charts to the letter, and still dealing with hunger that returned within hours, cravings that felt impossible to manage, or energy that never picked up.</p>
        <p>The practice is built around a different starting point. Before any plan is written, the focus is on understanding what's actually going on: appetite, cravings, energy, digestion, and how all of this fits into a real daily routine. The goal is to build nutrition habits that hold up over time, not short-term plans that only work under perfect conditions.</p>
        <p>Based in Shahdara, East Delhi, Priyanka works with clients across Delhi NCR and online across India, with every plan personally reviewed rather than handed off to a template or group programme.</p>
      </div>
    </div>
  </div>
</section>

<!-- ── CLIENT REVIEWS ───────────────────────────────────── -->
<section id="reviews">
  <div class="section-inner">
    <div class="section-label">Client Reviews</div>
    <h2>What clients say</h2>
    <p>Reviews shared by clients on Google.</p>
    <div class="review-grid">
      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">This is the first time I feel satisfied with a diet, my cravings have diminished, and I have a whole new relationship with food. I am eating guilt-free, my energy levels have increased and I feel great.</p>
        <div class="review-name">Priyanka Bedi · Google Review</div>
      </div>
      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">The Diet Etiquette is an amazing platform for losing those extra kilos without giving up on healthy food. Priyanka really listens to your concerns and comes up with a plan which is suitable for your body as well as your schedule.</p>
        <div class="review-name">Anukriti Kaushik · Google Review</div>
      </div>
      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">I have lost over 11 kgs so far, over a 3 month period. I have also lost over 5 inches from my waist. I feel wonderful.</p>
        <div class="review-name">Abhilash Singh · Google Review</div>
      </div>
      <div class="review-card">
        <div class="review-stars">★★★★★</div>
        <p class="review-text">Priyanka is a gem of a person, so polite and humble, and helped me a lot with my diet plan all along. I started consultation with her for weight gain and gained weight in just 15 to 20 days.</p>
        <div class="review-name">Kashvi Bhargava · Google Review</div>
      </div>
    </div>
    <!-- TODO: replace # with the practice's Google Business Profile review link -->
    <p class="section-cta"><a href="#" target="_blank" rel="noopener">Read more reviews on Google</a></p>
  </div>
</section>

<!-- ── FAQ ───────────────────────────────────────────── -->
<section id="faq">
  <div class="section-inner">
    <div class="section-label">FAQs</div>
    <h2>Good questions to ask before you start</h2>
    <div class="faq-list">
      <details class="faq-item">
        <summary>Is this a diet plan, or will I get a fixed chart?</summary>
        <p>You'll get a plan, a proper one. But it's built around your hunger, energy, routine, and goals, not a generic chart that's the same for everyone. As you progress, it's adjusted based on how your body is actually responding.</p>
      </details>
      <details class="faq-item">
        <summary>What happens during the Discovery Call?</summary>
        <p>It's a proper conversation about your history, lifestyle, and what hasn't worked before. By the end, you'll know what's likely driving your symptoms and what the right next step looks like for you.</p>
      </details>
      <details class="faq-item">
        <summary>How much does the Discovery Call cost, and what does it include?</summary>
        <p>The Discovery Call is priced at ₹499. It covers your history, current concerns, lifestyle, and goals, and ends with either a clear programme recommendation or an honest conversation about whether TDE is the right fit for you right now.</p>
      </details>
      <details class="faq-item">
        <summary>I've tried dieting before and my weight isn't moving. Can this help?</summary>
        <p>Weight that won't move despite genuine effort is usually a sign that something in the underlying picture, hunger, cravings, sleep, stress, or meal structure, needs attention before the numbers shift. This is looked at in detail before any plan is suggested.</p>
      </details>
      <details class="faq-item">
        <summary>I'm trying to gain weight or build muscle but struggle to eat enough. Can you help with that?</summary>
        <p>Yes. For a low-appetite or hard-gainer pattern, the focus is on practical ways to increase protein and overall intake without it feeling forced, alongside guidance suited to training and recovery.</p>
      </details>
      <details class="faq-item">
        <summary>Can nutrition support PCOS?</summary>
        <p>Nutrition can support how PCOS shows up day to day, including cravings, energy, and weight resistance. It's not a cure for PCOS and doesn't replace medical care, but a well-structured plan can work alongside it.</p>
      </details>
      <details class="faq-item">
        <summary>Does nutrition help with thyroid-related weight or energy issues?</summary>
        <p>It can support energy levels and weight management alongside thyroid treatment. Nutrition doesn't replace thyroid medication, but the right approach to meals and nutrients can make a noticeable difference to how you feel day to day.</p>
      </details>
      <details class="faq-item">
        <summary>Is this suitable if I have prediabetes?</summary>
        <p>Yes. Prediabetes often comes with blood sugar swings, hunger spikes, and afternoon energy dips. Support focuses on steadying these patterns over time, alongside any guidance from your doctor.</p>
      </details>
      <details class="faq-item">
        <summary>Do you work with clients managing fatty liver?</summary>
        <p>Yes. Fatty liver often comes with confusion about which foods help and which don't. The approach looks at dietary fat, food choices, and overall eating patterns, working alongside any medical guidance you're already following.</p>
      </details>
      <details class="faq-item">
        <summary>I get bloated often. Can nutrition help with gut health?</summary>
        <p>Bloating can come from a number of everyday factors, meal pace, certain foods, fibre intake, or how meals are spaced through the day. These are reviewed individually rather than assuming one cause fits everyone.</p>
      </details>
      <details class="faq-item">
        <summary>How often is my plan reviewed or adjusted?</summary>
        <p>For clients on an active programme, check-ins happen weekly. Your plan is adjusted based on how you're responding, not on a fixed schedule that ignores your feedback.</p>
      </details>
      <details class="faq-item">
        <summary>Do I need to get any tests done before starting?</summary>
        <p>Not necessarily. The starting point is your food, routine, and how you're feeling day to day. Tests are sometimes useful later to guide specific decisions, but they're not a requirement to begin.</p>
      </details>
      <details class="faq-item">
        <summary>Do you only work with people trying to lose weight?</summary>
        <p>No. TDE also works with people trying to gain weight, build muscle, manage gut issues, or simply get their energy and appetite back on track.</p>
      </details>
      <details class="faq-item">
        <summary>Is everything done online, or do you also see clients in person?</summary>
        <p>Everything is done online. This works well for clients in Shahdara, East Delhi, and across Delhi NCR, and just as well for clients anywhere else in India, with no travel needed for sessions or check-ins.</p>
      </details>
      <details class="faq-item">
        <summary>Are you based near Shahdara or East Delhi?</summary>
        <p>Yes. The Diet Etiquette is based in Shahdara, East Delhi, and works with clients across Delhi NCR as well as online across India. Since everything is conducted online, your location doesn't affect the support you receive.</p>
      </details>
    </div>
  </div>
</section>

<!-- ── FINAL CTA ────────────────────────────────────────── -->
<section id="next-step">
  <div class="section-inner">
    <div class="section-label">Next Step</div>
    <h2>Still unsure where to start?</h2>
    <p>A Discovery Call can help you understand what may be influencing your current challenges and whether TDE is the right fit for your goals.</p>
    <a class="btn" href="#discovery">Book a Discovery Call · ₹499</a>
  </div>
</section>

<!-- ── FOOTER ────────────────────────────────────────── -->
<footer>
  <div class="wordmark2">The Diet Etiquette</div>
  <p>Practitioner-led nutrition &amp; metabolic health support. Online, across India.</p>
  <a class="btn" href="https://wa.me/919891190938?text=Hi%20Priyanka%2C%20I%20came%20across%20The%20Diet%20Etiquette%20and%20would%20like%20to%20book%20a%20Discovery%20Call.%20%E2%82%B9499." target="_blank" rel="noopener">Message on WhatsApp</a>
  <div class="foot-meta">Shahdara, East Delhi · Delhi NCR · Online Practice Across India</div>
</footer>

<!-- ══════════════════════════════════════════════════════
     STRUCTURED DATA (SEO / AEO / GEO)
     TODO before going live:
     - Replace "url" with the live website address
     - Confirm "telephone" format and add a postal code if you want one in "address"
     - Update sameAs with real Google Business Profile / Instagram / Facebook links
========================================================== -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "The Diet Etiquette",
  "alternateName": "TDE",
  "description": "Practitioner-led nutrition and metabolic health practice offering personalised, science-based nutrition support for weight loss, weight gain, muscle gain, PCOS, prediabetes, fatty liver, gut health, and thyroid support.",
  "url": "https://www.thedietetiquette.com/",
  "telephone": "+91-9891190938",
  "priceRange": "₹499",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Shahdara",
    "addressRegion": "Delhi",
    "addressCountry": "IN"
  },
  "areaServed": [
    { "@type": "Place", "name": "Shahdara, East Delhi" },
    { "@type": "Place", "name": "Delhi NCR" },
    { "@type": "Country", "name": "India" }
  ],
  "founder": {
    "@type": "Person",
    "name": "Priyanka",
    "jobTitle": "Nutrition Practitioner"
  },
  "makesOffer": {
    "@type": "Offer",
    "name": "Discovery Call",
    "price": "499",
    "priceCurrency": "INR"
  }
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Priyanka",
  "jobTitle": "Nutrition Practitioner",
  "worksFor": {
    "@type": "LocalBusiness",
    "name": "The Diet Etiquette"
  },
  "description": "Practitioner-led nutrition support focused on hunger, cravings, energy, and metabolic health. Based in Shahdara, East Delhi, working with clients across Delhi NCR and online across India."
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is this a diet plan, or will I get a fixed chart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "You'll get a plan, a proper one. But it's built around your hunger, energy, routine, and goals, not a generic chart that's the same for everyone. As you progress, it's adjusted based on how your body is actually responding."
      }
    },
    {
      "@type": "Question",
      "name": "What happens during the Discovery Call?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It's a proper conversation about your history, lifestyle, and what hasn't worked before. By the end, you'll know what's likely driving your symptoms and what the right next step looks like for you."
      }
    },
    {
      "@type": "Question",
      "name": "How much does the Discovery Call cost, and what does it include?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The Discovery Call is priced at ₹499. It covers your history, current concerns, lifestyle, and goals, and ends with either a clear programme recommendation or an honest conversation about whether TDE is the right fit for you right now."
      }
    },
    {
      "@type": "Question",
      "name": "I've tried dieting before and my weight isn't moving. Can this help?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Weight that won't move despite genuine effort is usually a sign that something in the underlying picture, hunger, cravings, sleep, stress, or meal structure, needs attention before the numbers shift. This is looked at in detail before any plan is suggested."
      }
    },
    {
      "@type": "Question",
      "name": "I'm trying to gain weight or build muscle but struggle to eat enough. Can you help with that?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. For a low-appetite or hard-gainer pattern, the focus is on practical ways to increase protein and overall intake without it feeling forced, alongside guidance suited to training and recovery."
      }
    },
    {
      "@type": "Question",
      "name": "Can nutrition support PCOS?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Nutrition can support how PCOS shows up day to day, including cravings, energy, and weight resistance. It's not a cure for PCOS and doesn't replace medical care, but a well-structured plan can work alongside it."
      }
    },
    {
      "@type": "Question",
      "name": "Does nutrition help with thyroid-related weight or energy issues?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It can support energy levels and weight management alongside thyroid treatment. Nutrition doesn't replace thyroid medication, but the right approach to meals and nutrients can make a noticeable difference to how you feel day to day."
      }
    },
    {
      "@type": "Question",
      "name": "Is this suitable if I have prediabetes?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Prediabetes often comes with blood sugar swings, hunger spikes, and afternoon energy dips. Support focuses on steadying these patterns over time, alongside any guidance from your doctor."
      }
    },
    {
      "@type": "Question",
      "name": "Do you work with clients managing fatty liver?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Fatty liver often comes with confusion about which foods help and which don't. The approach looks at dietary fat, food choices, and overall eating patterns, working alongside any medical guidance you're already following."
      }
    },
    {
      "@type": "Question",
      "name": "I get bloated often. Can nutrition help with gut health?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Bloating can come from a number of everyday factors, meal pace, certain foods, fibre intake, or how meals are spaced through the day. These are reviewed individually rather than assuming one cause fits everyone."
      }
    },
    {
      "@type": "Question",
      "name": "How often is my plan reviewed or adjusted?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "For clients on an active programme, check-ins happen weekly. Your plan is adjusted based on how you're responding, not on a fixed schedule that ignores your feedback."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to get any tests done before starting?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Not necessarily. The starting point is your food, routine, and how you're feeling day to day. Tests are sometimes useful later to guide specific decisions, but they're not a requirement to begin."
      }
    },
    {
      "@type": "Question",
      "name": "Do you only work with people trying to lose weight?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. TDE also works with people trying to gain weight, build muscle, manage gut issues, or simply get their energy and appetite back on track."
      }
    },
    {
      "@type": "Question",
      "name": "Is everything done online, or do you also see clients in person?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Everything is done online. This works well for clients in Shahdara, East Delhi, and across Delhi NCR, and just as well for clients anywhere else in India, with no travel needed for sessions or check-ins."
      }
    },
    {
      "@type": "Question",
      "name": "Are you based near Shahdara or East Delhi?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. The Diet Etiquette is based in Shahdara, East Delhi, and works with clients across Delhi NCR as well as online across India. Since everything is conducted online, your location doesn't affect the support you receive."
      }
    }
  ]
}
</script>

</body>
</html>
