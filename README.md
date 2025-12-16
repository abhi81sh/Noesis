<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NOESIS: Education Technology for the Next Generation - Systemic Change</title>

<link rel="preload" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;700;800&display=swap" rel="stylesheet"></noscript>

<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script> 

<style>
/* * REFINED DESIGN SYSTEM & A11Y Enhancements 
 * FOCUS: Scroll-based animations, Nav usability, and minor polish
 */
:root {
  /* Colors */
  --color-primary:#1A2312; /* Deep Slate Green */
  --color-secondary:#3D2F17; /* Rich Dark Brown (Text/Details) */
  --color-accent:#A3B473; /* Muted Sage Green for highlight */
  --color-bg-main:#F5F0E6; /* Off-White/Cream */
  --color-bg-soft:#E0D5C7; /* Light Taupe */
  --color-text-main:#3D2F17;
  --color-text-heading:#1A2312;
  
  /* Spacing & Sizing */
  --spacing-lg:64px;
  --spacing-md:32px;
  --spacing-sm:16px;
  --radius-xl:24px; 
  --radius-lg:16px; 
  --radius-sm:8px;
  
  /* Effects */
  --shadow-deep:0 20px 60px rgba(0,0,0,0.12);
  --shadow-soft:0 10px 30px rgba(0,0,0,0.06);
  --transition-slow:0.6s cubic-bezier(0.23, 1, 0.32, 1);
  --transition-fast:0.3s ease-in-out;
  --max-width:1200px;
}

/* Base Reset & Typography */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}

html {
  font-size:16px;
  scroll-behavior:smooth;
}

body{
  font-family:'Inter',sans-serif;
  background:var(--color-bg-main);
  color:var(--color-text-main);
  line-height:1.65;
  min-height:100vh;
}

/* Links & Focus States (A11y) */
a{color:inherit;}
a:focus-visible, button:focus-visible{
  outline:3px solid var(--color-accent);
  outline-offset:3px;
  border-radius:var(--radius-sm);
}

.container{
  margin:0 auto;
  max-width:var(--max-width);
  padding:0 var(--spacing-lg);
}

section{
  padding:120px 0;
  position:relative; 
  overflow:hidden; /* Ensures entrance animations don't cause scroll issues */
}

h1,h2,h3{color:var(--color-text-heading); transition:color var(--transition-fast); font-weight:700;}
h1{line-height:1.05; font-size:clamp(2.8rem, 5vw + 1rem, 4.5rem);}
h2{font-size:clamp(2rem, 3.5vw, 2.8rem); margin-bottom:24px;}
h3{font-size:1.65rem; margin-bottom:12px;}
p{margin-bottom:1.25rem;}

/* HEADER & NAVIGATION */
.main-header{
  background:var(--color-primary);
  padding:16px 0;
  position:sticky;
  top:0;
  z-index:100;
  box-shadow:var(--shadow-deep);
}
.header-content{
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.logo{
  color:var(--color-bg-main);
  font-weight:800;
  letter-spacing:1px;
  font-size:1.8rem;
  transition:color var(--transition-fast);
  text-decoration:none;
}
.logo:hover{color:var(--color-accent);}

.main-nav a{
  margin-left:var(--spacing-md);
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.9;
  font-weight:500;
  position:relative;
  transition:opacity var(--transition-fast), color var(--transition-fast);
}
.main-nav a::after{
  content:'';
  position:absolute;
  width:0;
  height:3px;
  left:0;
  bottom:-6px;
  background:var(--color-accent);
  transition:width 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.main-nav a:hover{opacity:1; color:var(--color-accent);}
.main-nav a:hover::after, .main-nav a.active::after{width:100%;}
.main-nav a.active{color:var(--color-accent); opacity:1;}

/* BUTTONS */
.btn-group{margin-top:20px;}
.btn{
  padding:14px 32px;
  border-radius:var(--radius-sm);
  border:none;
  cursor:pointer;
  margin-right:var(--spacing-sm);
  font-weight:600;
  font-size:1rem;
  letter-spacing:0.5px;
  transition:all var(--transition-fast);
  text-decoration:none;
  display:inline-block;
}
.btn-primary{
  background:var(--color-primary);
  color:var(--color-bg-main);
}
.btn-primary:hover{
  background:var(--color-accent);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(26, 35, 18, 0.3);
}
.btn-outline{
  background:transparent;
  border:2px solid var(--color-secondary);
  color:var(--color-secondary);
}
.btn-outline:hover{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(61, 47, 23, 0.25);
}

/* HERO SECTION */
.hero{
  padding-top:100px; 
  padding-bottom:100px;
}

.hero-content{
  display:grid;
  grid-template-columns:minmax(0, 1.3fr) minmax(0, 0.7fr);
  gap:96px; 
  align-items:center;
}

.hero-card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-xl);
  box-shadow:
    0 0 0 10px var(--color-bg-soft), 
    0 0 0 20px var(--color-accent),
    var(--shadow-deep); 
  text-align:center; 
  transition:all var(--transition-slow);
}
.hero-card:hover{transform:scale(1.02);}
.hero-card h3{margin-bottom:0; color:var(--color-primary); font-size:1.8rem;}
.hero-card p {margin-top:10px; margin-bottom:0; font-size:1rem;}


/* CARDS & GRIDS (Feature Sections) */
.feature-panel{background:var(--color-bg-soft);}
.section-intro{
  max-width:800px; 
  margin:0 auto var(--spacing-lg) auto; 
  text-align:center;
}

.card-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); 
  gap:32px;
}
.card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-soft);
  border-left:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast), opacity 0.8s, transform 0.8s;
}
.card:hover{
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.1);
}
.card p {opacity:0.9; margin-bottom:0;}
.card svg, .card i {color:var(--color-primary); margin-bottom:16px;}

/* VISUAL: Entrance Animation Class */
.hidden {
  opacity: 0;
  transform: translateY(20px);
}
.show {
  opacity: 1;
  transform: translateY(0);
}


/* STATS SECTION */
.stats-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  text-align:center;
  padding:0 var(--spacing-lg);
}
.stat-item{
  transition:transform var(--transition-fast), opacity var(--transition-fast);
  padding:var(--spacing-sm);
}
.stat-item:hover{transform:scale(1.03);}
.stat-item h2{
  font-size:clamp(3rem, 6vw, 4.5rem); 
  margin-bottom:8px;
  color:var(--color-accent);
  font-weight:800;
  min-height:70px; /* Prevents layout shift during counter animation */
}
.stat-item p{
  font-weight:600; 
  text-transform:uppercase; 
  letter-spacing:1px; 
  font-size:0.9rem;
  opacity:0.8;
  margin-bottom:0;
}

/* PRICING SECTION */
.pricing{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  padding:120px 0;
}
.pricing h2{color:var(--color-bg-main); text-align:center;}
.pricing .section-intro{color:var(--color-bg-soft);}

.price-card{
  background:var(--color-primary);
  padding:48px 32px; 
  border-radius:var(--radius-xl);
  text-align:center;
  color:var(--color-bg-main);
  border-bottom:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast);
  position:relative;
  overflow:hidden;
}

.price-card.featured{
  border-top:5px solid var(--color-accent);
  transform:scale(1.05) translateY(-20px);
  box-shadow:0 40px 80px rgba(0,0,0,0.3);
}

.price-card:hover:not(.featured){
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.2);
}
.price-card h3{color:var(--color-accent); margin-bottom:4px;}
.price{
  font-size:4rem; 
  margin:16px 0 20px 0; 
  font-weight:800; 
  line-height:1;
}
.price span{font-size:1.5rem; font-weight:400; opacity:0.7;}
.price-card p{opacity:0.8; font-size:1rem; margin-bottom:24px;}
.price-card .btn{width:100%;}

/* ABOUT & CONTACT SECTION */
#about p, #contact p {font-size:1.15rem; opacity:0.9;}

/* FOOTER */
.main-footer{
  background:var(--color-primary);
  padding:80px 0;
  color:var(--color-bg-main);
}
.footer-content{
  display:grid;
  grid-template-columns:1.5fr repeat(3,1fr);
  gap:40px;
}

.footer-col strong{font-size:1.25rem; display:block; margin-bottom:16px; font-weight:700;}
.footer-col a{
  display:block;
  margin-bottom:8px;
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.85;
  transition:color var(--transition-fast), opacity var(--transition-fast);
}
.footer-col a:hover{opacity:1; color:var(--color-accent);}
.footer-col p{margin-bottom:8px; opacity:0.8;}

.footer-copy{margin-top:24px; opacity:0.6; font-size:0.9rem;}


/* MEDIA QUERIES */
@media(max-width:1100px){
  .hero-content{gap:60px;}
  .stats-grid{grid-template-columns:repeat(2,1fr);}
}

@media(max-width:900px){
  .container{padding:0 var(--spacing-md);}
  section{padding:80px 0;}
  .main-header{padding:12px 0;}
  .logo{font-size:1.5rem;}
  .hero-content{grid-template-columns:1fr; gap:40px;}
  .hero-card{order:-1; margin-bottom:var(--spacing-md);}
  .hero-text h1{font-size:2.5rem; margin-bottom:20px;}
  .hero-text p{font-size:1.1rem;}
  /* A11y & Mobile Nav: Keep logo and add a simple label/button for mobile nav trigger */
  .main-nav{display:none;}
  .footer-content{grid-template-columns:1fr;}
}

@media(max-width:600px){
  h1{font-size:2rem;}
  h2{font-size:1.8rem;}
  .stats-grid{grid-template-columns:1fr;}
}

</style>
</head>

<body>

<header class="main-header">
  <div class="container header-content">
    <a href="#platform" class="logo" role="button">NOESIS</a>
    
    <button class="mobile-nav-toggle" aria-controls="primary-navigation" aria-expanded="false" style="display:none;">
      <span class="sr-only">Menu</span>
    </button>

    <nav class="main-nav" id="primary-navigation">
      <a href="#platform">Platform</a>
      <a href="#solutions">Solutions</a>
      <a href="#industries">Industries</a>
      <a href="#pricing">Pricing</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main>
  
  <section class="hero" id="platform">
    <div class="container hero-content">
      <div class="hero-text">
        <h1>Replacing the Traditional Education System</h1>
        <p>
          NOESIS is an education-technology startup with a clear and ambitious goal:
          to replace the outdated education system entirely. We are building a new
          academic framework where learning is structured, outcome-driven,
          transparent, and aligned with real-world needs rather than rigid traditions.
        </p>
        <div class="btn-group">
          <button class="btn btn-primary" onclick="scrollToSection('pricing')">Get Started Today</button>
          <button class="btn btn-outline" onclick="exploreSystem()">Explore the System</button>
        </div>
      </div>
      <article class="hero-card">
        <h3>Unified Learning Ecosystem</h3>
        <p>A single, interconnected platform for all academic needs.</p>
      </article>
    </div>
  </section>

  <section class="feature-panel" aria-labelledby="alternative-heading">
    <div class="container">
      <div class="section-intro hidden"> <h2 id="alternative-heading">A Complete Alternative to the Old System</h2>
        <p>
          Replace fragmented classrooms, outdated syllabi, and exam-centric evaluation
          with a single modern academic system built for clarity, fairness, and
          long-term growth.
        </p>
      </div>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-book-open fa-2x"></i>
          <h3>Curriculum Management</h3>
          <p>Design, update, and manage structured curricula with ease.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-chart-line fa-2x"></i>
          <h3>Student Progress Tracking</h3>
          <p>Track academic growth, attendance, and engagement clearly.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-edit fa-2x"></i>
          <h3>Assessment & Evaluation</h3>
          <p>Meaningful evaluations focused on practical outcomes.</p>
        </article>
      </div>
    </div>
  </section>

  <section id="solutions" aria-labelledby="solutions-heading">
    <div class="container">
      <h2 id="solutions-heading" class="section-intro hidden">What Replaces the Old Education Model</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-chalkboard-teacher fa-2x"></i>
          <h3>Digital Classrooms</h3>
          <p>Interactive and structured virtual learning environments.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-building fa-2x"></i>
          <h3>Institution Management</h3>
          <p>Simplified administration for schools and colleges.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-users-class fa-2x"></i>
          <h3>Student Engagement</h3>
          <p>Tools that keep learners motivated and involved.</p>
        </article>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="industries" aria-labelledby="industries-heading">
    <div class="container">
      <h2 id="industries-heading" class="section-intro hidden">Who Transitions to the NOESIS System</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-child fa-2x"></i>
          <h3>School Students</h3>
          <p>Empowering education from the foundation level.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-graduation-cap fa-2x"></i>
          <h3>Colleges & Universities Students</h3>
          <p>Supporting higher education with scalable systems.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-user-tie fa-2x"></i>
          <h3>Independent Educators</h3>
          <p>Helping educators reach and teach effectively.</p>
        </article>
      </div>
    </div>
  </section>

  <section aria-label="Measured Impact Statistics" id="stats-section">
    <div class="container">
      <h2 class="section-intro hidden">Measured Impact of Systemic Change</h2>
      <div class="stats-grid">
        <div class="stat-item">
          <h2 data-target="25">--</h2>
          <p>Institutions Transitioned</p>
        </div>
        <div class="stat-item">
          <h2 data-target="10">--</h2>
          <p>Students Impacted (k+)</p>
        </div>
        <div class="stat-item">
          <h2 data-target="30" data-suffix="%">--</h2>
          <p>Outcome Improvement</p>
        </div>
        <div class="stat-item">
          <h2 data-target="98" data-suffix="%">--</h2>
          <p>System Adoption</p>
        </div>
      </div>
    </div>
  </section>

  <section class="pricing" id="pricing" aria-labelledby="pricing-heading">
    <div class="container">
      <h2 id="pricing-heading">Adoption Models</h2>
      <div class="section-intro">Choose the plan that fits your institution's transition phase.</div>
      <div class="card-grid">
        <article class="price-card hidden">
          <h3>Starter</h3>
          <div class="price">
            $499 <span>/month</span>
          </div>
          <p>Early-stage institutions beginning transition. Includes core curriculum & tracking tools.</p>
          <a href="#" class="btn btn-outline" role="button">Start 30-Day Trial</a>
        </article>
        <article class="price-card featured hidden" style="transition-delay: 0.1s;">
          <h3>Growth (Recommended)</h3>
          <div class="price">
            $999 <span>/month</span>
          </div>
          <p>Scaling institutions with complex needs. Includes all core features plus analytics.</p>
          <a href="#" class="btn btn-outline" role="button">Choose Growth</a>
        </article>
        <article class="price-card hidden" style="transition-delay: 0.2s;">
          <h3>Enterprise</h3>
          <div class="price">
            Custom
          </div>
          <p>Nationwide or large-scale deployments. Dedicated support, bespoke integration, and SLAs.</p>
          <a href="#" class="btn btn-outline" role="button">Contact Sales</a>
        </article>
      </div>
    </div>
  </section>

  <section id="about" aria-labelledby="about-heading">
    <div class="container">
      <h2 id="about-heading" class="hidden">About NOESIS</h2>
      <p class="hidden">
        NOESIS was founded on the belief that the traditional education system is no
        longer sufficient for the modern world. Our mission is not to improve it
        marginally, but to replace it with a system that prepares learners for life.
      </p>
      <div class="btn-group hidden">
        <a href="#" class="btn btn-outline">Read Our Full Manifesto</a>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="contact" aria-labelledby="contact-heading">
    <div class="container" style="text-align:center;">
      <h2 id="contact-heading" class="hidden">Get in Touch</h2>
      <p class="hidden">Talk to our team and follow our transition journey.</p>
      <div class="btn-group hidden">
        <a class="btn btn-primary" href="mailto:info@noesis.tech">Email Us</a>
        <a class="btn btn-outline"
          href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">
          Visit Instagram
        </a>
      </div>
    </div>
  </section>
</main>

<footer class="main-footer">
  <div class="container footer-content">
    
    <div class="footer-col">
      <a href="#platform" class="logo" role="button" style="display:block; margin-bottom:12px; font-size:1.8rem;">NOESIS</a>
      <p>Education Technology Startup</p>
      <p class="footer-copy">© 2025 NOESIS. All rights reserved.</p>
    </div>

    <div class="footer-col">
      <strong>Platform</strong>
      <a href="#platform">Overview</a>
      <a href="#solutions">Solutions</a>
      <a href="#pricing">Pricing</a>
    </div>

    <div class="footer-col">
      <strong>Company</strong>
      <a href="#">Careers</a>
      <a href="#about">About Us</a>
      <a href="#">Legal</a>
    </div>

    <div class="footer-col">
      <strong>Connect</strong>
      <a href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">Instagram</a>
      <a href="mailto:info@noesis.tech">Email Support</a>
      <a href="#">LinkedIn</a>
    </div>
    
  </div>
</footer>

<script>
// --- JS Enhancements: Scroll Observation, Counter Animation, A11y ---

// 1. SCROLLTOSECTION (A11y Refinement)
function scrollToSection(id){
  const element = document.getElementById(id);
  if(element){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    
    window.scrollTo({
      top: element.offsetTop - headerHeight,
      behavior: 'smooth'
    });
    const prevExploredCard = document.querySelector('.card.is-explored');
    if (prevExploredCard) {
      prevExploredCard.classList.remove('is-explored');
      prevExploredCard.style.cssText = ''; 
    }
  }
}

// 2. EXPLORE SYSTEM ANIMATION
function exploreSystem() {
  const firstCard = document.querySelector('.feature-panel .card:first-child');
  if(firstCard){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    window.scrollTo({
      top: firstCard.offsetTop - headerHeight - 40,
      behavior: 'smooth'
    });

    firstCard.classList.add('is-explored');
    
    setTimeout(() => {
      firstCard.classList.remove('is-explored');
    }, 1200);
  }
}

// CSS for the exploration effect (Inlined for simplicity, but best practice is external CSS)
const exploreCardStyle = document.createElement('style');
exploreCardStyle.innerHTML = `
.card.is-explored {
    transition: transform 0.5s, box-shadow 0.5s, border-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NOESIS: Education Technology for the Next Generation - Systemic Change</title>

<link rel="preload" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;700;800&display=swap" rel="stylesheet"></noscript>

<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script> 

<style>
/* * REFINED DESIGN SYSTEM & A11Y Enhancements 
 * FOCUS: Scroll-based animations, Nav usability, and minor polish
 */
:root {
  /* Colors */
  --color-primary:#1A2312; /* Deep Slate Green */
  --color-secondary:#3D2F17; /* Rich Dark Brown (Text/Details) */
  --color-accent:#A3B473; /* Muted Sage Green for highlight */
  --color-bg-main:#F5F0E6; /* Off-White/Cream */
  --color-bg-soft:#E0D5C7; /* Light Taupe */
  --color-text-main:#3D2F17;
  --color-text-heading:#1A2312;
  
  /* Spacing & Sizing */
  --spacing-lg:64px;
  --spacing-md:32px;
  --spacing-sm:16px;
  --radius-xl:24px; 
  --radius-lg:16px; 
  --radius-sm:8px;
  
  /* Effects */
  --shadow-deep:0 20px 60px rgba(0,0,0,0.12);
  --shadow-soft:0 10px 30px rgba(0,0,0,0.06);
  --transition-slow:0.6s cubic-bezier(0.23, 1, 0.32, 1);
  --transition-fast:0.3s ease-in-out;
  --max-width:1200px;
}

/* Base Reset & Typography */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}

html {
  font-size:16px;
  scroll-behavior:smooth;
}

body{
  font-family:'Inter',sans-serif;
  background:var(--color-bg-main);
  color:var(--color-text-main);
  line-height:1.65;
  min-height:100vh;
}

/* Links & Focus States (A11y) */
a{color:inherit;}
a:focus-visible, button:focus-visible{
  outline:3px solid var(--color-accent);
  outline-offset:3px;
  border-radius:var(--radius-sm);
}

.container{
  margin:0 auto;
  max-width:var(--max-width);
  padding:0 var(--spacing-lg);
}

section{
  padding:120px 0;
  position:relative; 
  overflow:hidden; /* Ensures entrance animations don't cause scroll issues */
}

h1,h2,h3{color:var(--color-text-heading); transition:color var(--transition-fast); font-weight:700;}
h1{line-height:1.05; font-size:clamp(2.8rem, 5vw + 1rem, 4.5rem);}
h2{font-size:clamp(2rem, 3.5vw, 2.8rem); margin-bottom:24px;}
h3{font-size:1.65rem; margin-bottom:12px;}
p{margin-bottom:1.25rem;}

/* HEADER & NAVIGATION */
.main-header{
  background:var(--color-primary);
  padding:16px 0;
  position:sticky;
  top:0;
  z-index:100;
  box-shadow:var(--shadow-deep);
}
.header-content{
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.logo{
  color:var(--color-bg-main);
  font-weight:800;
  letter-spacing:1px;
  font-size:1.8rem;
  transition:color var(--transition-fast);
  text-decoration:none;
}
.logo:hover{color:var(--color-accent);}

.main-nav a{
  margin-left:var(--spacing-md);
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.9;
  font-weight:500;
  position:relative;
  transition:opacity var(--transition-fast), color var(--transition-fast);
}
.main-nav a::after{
  content:'';
  position:absolute;
  width:0;
  height:3px;
  left:0;
  bottom:-6px;
  background:var(--color-accent);
  transition:width 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.main-nav a:hover{opacity:1; color:var(--color-accent);}
.main-nav a:hover::after, .main-nav a.active::after{width:100%;}
.main-nav a.active{color:var(--color-accent); opacity:1;}

/* BUTTONS */
.btn-group{margin-top:20px;}
.btn{
  padding:14px 32px;
  border-radius:var(--radius-sm);
  border:none;
  cursor:pointer;
  margin-right:var(--spacing-sm);
  font-weight:600;
  font-size:1rem;
  letter-spacing:0.5px;
  transition:all var(--transition-fast);
  text-decoration:none;
  display:inline-block;
}
.btn-primary{
  background:var(--color-primary);
  color:var(--color-bg-main);
}
.btn-primary:hover{
  background:var(--color-accent);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(26, 35, 18, 0.3);
}
.btn-outline{
  background:transparent;
  border:2px solid var(--color-secondary);
  color:var(--color-secondary);
}
.btn-outline:hover{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(61, 47, 23, 0.25);
}

/* HERO SECTION */
.hero{
  padding-top:100px; 
  padding-bottom:100px;
}

.hero-content{
  display:grid;
  grid-template-columns:minmax(0, 1.3fr) minmax(0, 0.7fr);
  gap:96px; 
  align-items:center;
}

.hero-card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-xl);
  box-shadow:
    0 0 0 10px var(--color-bg-soft), 
    0 0 0 20px var(--color-accent),
    var(--shadow-deep); 
  text-align:center; 
  transition:all var(--transition-slow);
}
.hero-card:hover{transform:scale(1.02);}
.hero-card h3{margin-bottom:0; color:var(--color-primary); font-size:1.8rem;}
.hero-card p {margin-top:10px; margin-bottom:0; font-size:1rem;}


/* CARDS & GRIDS (Feature Sections) */
.feature-panel{background:var(--color-bg-soft);}
.section-intro{
  max-width:800px; 
  margin:0 auto var(--spacing-lg) auto; 
  text-align:center;
}

.card-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); 
  gap:32px;
}
.card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-soft);
  border-left:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast), opacity 0.8s, transform 0.8s;
}
.card:hover{
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.1);
}
.card p {opacity:0.9; margin-bottom:0;}
.card svg, .card i {color:var(--color-primary); margin-bottom:16px;}

/* VISUAL: Entrance Animation Class */
.hidden {
  opacity: 0;
  transform: translateY(20px);
}
.show {
  opacity: 1;
  transform: translateY(0);
}


/* STATS SECTION */
.stats-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  text-align:center;
  padding:0 var(--spacing-lg);
}
.stat-item{
  transition:transform var(--transition-fast), opacity var(--transition-fast);
  padding:var(--spacing-sm);
}
.stat-item:hover{transform:scale(1.03);}
.stat-item h2{
  font-size:clamp(3rem, 6vw, 4.5rem); 
  margin-bottom:8px;
  color:var(--color-accent);
  font-weight:800;
  min-height:70px; /* Prevents layout shift during counter animation */
}
.stat-item p{
  font-weight:600; 
  text-transform:uppercase; 
  letter-spacing:1px; 
  font-size:0.9rem;
  opacity:0.8;
  margin-bottom:0;
}

/* PRICING SECTION */
.pricing{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  padding:120px 0;
}
.pricing h2{color:var(--color-bg-main); text-align:center;}
.pricing .section-intro{color:var(--color-bg-soft);}

.price-card{
  background:var(--color-primary);
  padding:48px 32px; 
  border-radius:var(--radius-xl);
  text-align:center;
  color:var(--color-bg-main);
  border-bottom:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast);
  position:relative;
  overflow:hidden;
}

.price-card.featured{
  border-top:5px solid var(--color-accent);
  transform:scale(1.05) translateY(-20px);
  box-shadow:0 40px 80px rgba(0,0,0,0.3);
}

.price-card:hover:not(.featured){
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.2);
}
.price-card h3{color:var(--color-accent); margin-bottom:4px;}
.price{
  font-size:4rem; 
  margin:16px 0 20px 0; 
  font-weight:800; 
  line-height:1;
}
.price span{font-size:1.5rem; font-weight:400; opacity:0.7;}
.price-card p{opacity:0.8; font-size:1rem; margin-bottom:24px;}
.price-card .btn{width:100%;}

/* ABOUT & CONTACT SECTION */
#about p, #contact p {font-size:1.15rem; opacity:0.9;}

/* FOOTER */
.main-footer{
  background:var(--color-primary);
  padding:80px 0;
  color:var(--color-bg-main);
}
.footer-content{
  display:grid;
  grid-template-columns:1.5fr repeat(3,1fr);
  gap:40px;
}

.footer-col strong{font-size:1.25rem; display:block; margin-bottom:16px; font-weight:700;}
.footer-col a{
  display:block;
  margin-bottom:8px;
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.85;
  transition:color var(--transition-fast), opacity var(--transition-fast);
}
.footer-col a:hover{opacity:1; color:var(--color-accent);}
.footer-col p{margin-bottom:8px; opacity:0.8;}

.footer-copy{margin-top:24px; opacity:0.6; font-size:0.9rem;}


/* MEDIA QUERIES */
@media(max-width:1100px){
  .hero-content{gap:60px;}
  .stats-grid{grid-template-columns:repeat(2,1fr);}
}

@media(max-width:900px){
  .container{padding:0 var(--spacing-md);}
  section{padding:80px 0;}
  .main-header{padding:12px 0;}
  .logo{font-size:1.5rem;}
  .hero-content{grid-template-columns:1fr; gap:40px;}
  .hero-card{order:-1; margin-bottom:var(--spacing-md);}
  .hero-text h1{font-size:2.5rem; margin-bottom:20px;}
  .hero-text p{font-size:1.1rem;}
  /* A11y & Mobile Nav: Keep logo and add a simple label/button for mobile nav trigger */
  .main-nav{display:none;}
  .footer-content{grid-template-columns:1fr;}
}

@media(max-width:600px){
  h1{font-size:2rem;}
  h2{font-size:1.8rem;}
  .stats-grid{grid-template-columns:1fr;}
}

</style>
</head>

<body>

<header class="main-header">
  <div class="container header-content">
    <a href="#platform" class="logo" role="button">NOESIS</a>
    
    <button class="mobile-nav-toggle" aria-controls="primary-navigation" aria-expanded="false" style="display:none;">
      <span class="sr-only">Menu</span>
    </button>

    <nav class="main-nav" id="primary-navigation">
      <a href="#platform">Platform</a>
      <a href="#solutions">Solutions</a>
      <a href="#industries">Industries</a>
      <a href="#pricing">Pricing</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main>
  
  <section class="hero" id="platform">
    <div class="container hero-content">
      <div class="hero-text">
        <h1>Replacing the Traditional Education System</h1>
        <p>
          NOESIS is an education-technology startup with a clear and ambitious goal:
          to replace the outdated education system entirely. We are building a new
          academic framework where learning is structured, outcome-driven,
          transparent, and aligned with real-world needs rather than rigid traditions.
        </p>
        <div class="btn-group">
          <button class="btn btn-primary" onclick="scrollToSection('pricing')">Get Started Today</button>
          <button class="btn btn-outline" onclick="exploreSystem()">Explore the System</button>
        </div>
      </div>
      <article class="hero-card">
        <h3>Unified Learning Ecosystem</h3>
        <p>A single, interconnected platform for all academic needs.</p>
      </article>
    </div>
  </section>

  <section class="feature-panel" aria-labelledby="alternative-heading">
    <div class="container">
      <div class="section-intro hidden"> <h2 id="alternative-heading">A Complete Alternative to the Old System</h2>
        <p>
          Replace fragmented classrooms, outdated syllabi, and exam-centric evaluation
          with a single modern academic system built for clarity, fairness, and
          long-term growth.
        </p>
      </div>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-book-open fa-2x"></i>
          <h3>Curriculum Management</h3>
          <p>Design, update, and manage structured curricula with ease.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-chart-line fa-2x"></i>
          <h3>Student Progress Tracking</h3>
          <p>Track academic growth, attendance, and engagement clearly.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-edit fa-2x"></i>
          <h3>Assessment & Evaluation</h3>
          <p>Meaningful evaluations focused on practical outcomes.</p>
        </article>
      </div>
    </div>
  </section>

  <section id="solutions" aria-labelledby="solutions-heading">
    <div class="container">
      <h2 id="solutions-heading" class="section-intro hidden">What Replaces the Old Education Model</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-chalkboard-teacher fa-2x"></i>
          <h3>Digital Classrooms</h3>
          <p>Interactive and structured virtual learning environments.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-building fa-2x"></i>
          <h3>Institution Management</h3>
          <p>Simplified administration for schools and colleges.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-users-class fa-2x"></i>
          <h3>Student Engagement</h3>
          <p>Tools that keep learners motivated and involved.</p>
        </article>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="industries" aria-labelledby="industries-heading">
    <div class="container">
      <h2 id="industries-heading" class="section-intro hidden">Who Transitions to the NOESIS System</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-child fa-2x"></i>
          <h3>School Students</h3>
          <p>Empowering education from the foundation level.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-graduation-cap fa-2x"></i>
          <h3>Colleges & Universities Students</h3>
          <p>Supporting higher education with scalable systems.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-user-tie fa-2x"></i>
          <h3>Independent Educators</h3>
          <p>Helping educators reach and teach effectively.</p>
        </article>
      </div>
    </div>
  </section>

  <section aria-label="Measured Impact Statistics" id="stats-section">
    <div class="container">
      <h2 class="section-intro hidden">Measured Impact of Systemic Change</h2>
      <div class="stats-grid">
        <div class="stat-item">
          <h2 data-target="25">--</h2>
          <p>Institutions Transitioned</p>
        </div>
        <div class="stat-item">
          <h2 data-target="10">--</h2>
          <p>Students Impacted (k+)</p>
        </div>
        <div class="stat-item">
          <h2 data-target="30" data-suffix="%">--</h2>
          <p>Outcome Improvement</p>
        </div>
        <div class="stat-item">
          <h2 data-target="98" data-suffix="%">--</h2>
          <p>System Adoption</p>
        </div>
      </div>
    </div>
  </section>

  <section class="pricing" id="pricing" aria-labelledby="pricing-heading">
    <div class="container">
      <h2 id="pricing-heading">Adoption Models</h2>
      <div class="section-intro">Choose the plan that fits your institution's transition phase.</div>
      <div class="card-grid">
        <article class="price-card hidden">
          <h3>Starter</h3>
          <div class="price">
            $499 <span>/month</span>
          </div>
          <p>Early-stage institutions beginning transition. Includes core curriculum & tracking tools.</p>
          <a href="#" class="btn btn-outline" role="button">Start 30-Day Trial</a>
        </article>
        <article class="price-card featured hidden" style="transition-delay: 0.1s;">
          <h3>Growth (Recommended)</h3>
          <div class="price">
            $999 <span>/month</span>
          </div>
          <p>Scaling institutions with complex needs. Includes all core features plus analytics.</p>
          <a href="#" class="btn btn-outline" role="button">Choose Growth</a>
        </article>
        <article class="price-card hidden" style="transition-delay: 0.2s;">
          <h3>Enterprise</h3>
          <div class="price">
            Custom
          </div>
          <p>Nationwide or large-scale deployments. Dedicated support, bespoke integration, and SLAs.</p>
          <a href="#" class="btn btn-outline" role="button">Contact Sales</a>
        </article>
      </div>
    </div>
  </section>

  <section id="about" aria-labelledby="about-heading">
    <div class="container">
      <h2 id="about-heading" class="hidden">About NOESIS</h2>
      <p class="hidden">
        NOESIS was founded on the belief that the traditional education system is no
        longer sufficient for the modern world. Our mission is not to improve it
        marginally, but to replace it with a system that prepares learners for life.
      </p>
      <div class="btn-group hidden">
        <a href="#" class="btn btn-outline">Read Our Full Manifesto</a>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="contact" aria-labelledby="contact-heading">
    <div class="container" style="text-align:center;">
      <h2 id="contact-heading" class="hidden">Get in Touch</h2>
      <p class="hidden">Talk to our team and follow our transition journey.</p>
      <div class="btn-group hidden">
        <a class="btn btn-primary" href="mailto:info@noesis.tech">Email Us</a>
        <a class="btn btn-outline"
          href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">
          Visit Instagram
        </a>
      </div>
    </div>
  </section>
</main>

<footer class="main-footer">
  <div class="container footer-content">
    
    <div class="footer-col">
      <a href="#platform" class="logo" role="button" style="display:block; margin-bottom:12px; font-size:1.8rem;">NOESIS</a>
      <p>Education Technology Startup</p>
      <p class="footer-copy">© 2025 NOESIS. All rights reserved.</p>
    </div>

    <div class="footer-col">
      <strong>Platform</strong>
      <a href="#platform">Overview</a>
      <a href="#solutions">Solutions</a>
      <a href="#pricing">Pricing</a>
    </div>

    <div class="footer-col">
      <strong>Company</strong>
      <a href="#">Careers</a>
      <a href="#about">About Us</a>
      <a href="#">Legal</a>
    </div>

    <div class="footer-col">
      <strong>Connect</strong>
      <a href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">Instagram</a>
      <a href="mailto:info@noesis.tech">Email Support</a>
      <a href="#">LinkedIn</a>
    </div>
    
  </div>
</footer>

<script>
// --- JS Enhancements: Scroll Observation, Counter Animation, A11y ---

// 1. SCROLLTOSECTION (A11y Refinement)
function scrollToSection(id){
  const element = document.getElementById(id);
  if(element){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    
    window.scrollTo({
      top: element.offsetTop - headerHeight,
      behavior: 'smooth'
    });
    const prevExploredCard = document.querySelector('.card.is-explored');
    if (prevExploredCard) {
      prevExploredCard.classList.remove('is-explored');
      prevExploredCard.style.cssText = ''; 
    }
  }
}

// 2. EXPLORE SYSTEM ANIMATION
function exploreSystem() {
  const firstCard = document.querySelector('.feature-panel .card:first-child');
  if(firstCard){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    window.scrollTo({
      top: firstCard.offsetTop - headerHeight - 40,
      behavior: 'smooth'
    });

    firstCard.classList.add('is-explored');
    
    setTimeout(() => {
      firstCard.classList.remove('is-explored');
    }, 1200);
  }
}

// CSS for the exploration effect (Inlined for simplicity, but best practice is external CSS)
const exploreCardStyle = document.createElement('style');
exploreCardStyle.innerHTML = `
.card.is-explored {
    transition: transform 0.5s, box-shadow 0.5s, border-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NOESIS: Education Technology for the Next Generation - Systemic Change</title>

<link rel="preload" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;700;800&display=swap" rel="stylesheet"></noscript>

<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script> 

<style>
/* * REFINED DESIGN SYSTEM & A11Y Enhancements 
 * FOCUS: Scroll-based animations, Nav usability, and minor polish
 */
:root {
  /* Colors */
  --color-primary:#1A2312; /* Deep Slate Green */
  --color-secondary:#3D2F17; /* Rich Dark Brown (Text/Details) */
  --color-accent:#A3B473; /* Muted Sage Green for highlight */
  --color-bg-main:#F5F0E6; /* Off-White/Cream */
  --color-bg-soft:#E0D5C7; /* Light Taupe */
  --color-text-main:#3D2F17;
  --color-text-heading:#1A2312;
  
  /* Spacing & Sizing */
  --spacing-lg:64px;
  --spacing-md:32px;
  --spacing-sm:16px;
  --radius-xl:24px; 
  --radius-lg:16px; 
  --radius-sm:8px;
  
  /* Effects */
  --shadow-deep:0 20px 60px rgba(0,0,0,0.12);
  --shadow-soft:0 10px 30px rgba(0,0,0,0.06);
  --transition-slow:0.6s cubic-bezier(0.23, 1, 0.32, 1);
  --transition-fast:0.3s ease-in-out;
  --max-width:1200px;
}

/* Base Reset & Typography */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}

html {
  font-size:16px;
  scroll-behavior:smooth;
}

body{
  font-family:'Inter',sans-serif;
  background:var(--color-bg-main);
  color:var(--color-text-main);
  line-height:1.65;
  min-height:100vh;
}

/* Links & Focus States (A11y) */
a{color:inherit;}
a:focus-visible, button:focus-visible{
  outline:3px solid var(--color-accent);
  outline-offset:3px;
  border-radius:var(--radius-sm);
}

.container{
  margin:0 auto;
  max-width:var(--max-width);
  padding:0 var(--spacing-lg);
}

section{
  padding:120px 0;
  position:relative; 
  overflow:hidden; /* Ensures entrance animations don't cause scroll issues */
}

h1,h2,h3{color:var(--color-text-heading); transition:color var(--transition-fast); font-weight:700;}
h1{line-height:1.05; font-size:clamp(2.8rem, 5vw + 1rem, 4.5rem);}
h2{font-size:clamp(2rem, 3.5vw, 2.8rem); margin-bottom:24px;}
h3{font-size:1.65rem; margin-bottom:12px;}
p{margin-bottom:1.25rem;}

/* HEADER & NAVIGATION */
.main-header{
  background:var(--color-primary);
  padding:16px 0;
  position:sticky;
  top:0;
  z-index:100;
  box-shadow:var(--shadow-deep);
}
.header-content{
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.logo{
  color:var(--color-bg-main);
  font-weight:800;
  letter-spacing:1px;
  font-size:1.8rem;
  transition:color var(--transition-fast);
  text-decoration:none;
}
.logo:hover{color:var(--color-accent);}

.main-nav a{
  margin-left:var(--spacing-md);
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.9;
  font-weight:500;
  position:relative;
  transition:opacity var(--transition-fast), color var(--transition-fast);
}
.main-nav a::after{
  content:'';
  position:absolute;
  width:0;
  height:3px;
  left:0;
  bottom:-6px;
  background:var(--color-accent);
  transition:width 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.main-nav a:hover{opacity:1; color:var(--color-accent);}
.main-nav a:hover::after, .main-nav a.active::after{width:100%;}
.main-nav a.active{color:var(--color-accent); opacity:1;}

/* BUTTONS */
.btn-group{margin-top:20px;}
.btn{
  padding:14px 32px;
  border-radius:var(--radius-sm);
  border:none;
  cursor:pointer;
  margin-right:var(--spacing-sm);
  font-weight:600;
  font-size:1rem;
  letter-spacing:0.5px;
  transition:all var(--transition-fast);
  text-decoration:none;
  display:inline-block;
}
.btn-primary{
  background:var(--color-primary);
  color:var(--color-bg-main);
}
.btn-primary:hover{
  background:var(--color-accent);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(26, 35, 18, 0.3);
}
.btn-outline{
  background:transparent;
  border:2px solid var(--color-secondary);
  color:var(--color-secondary);
}
.btn-outline:hover{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(61, 47, 23, 0.25);
}

/* HERO SECTION */
.hero{
  padding-top:100px; 
  padding-bottom:100px;
}

.hero-content{
  display:grid;
  grid-template-columns:minmax(0, 1.3fr) minmax(0, 0.7fr);
  gap:96px; 
  align-items:center;
}

.hero-card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-xl);
  box-shadow:
    0 0 0 10px var(--color-bg-soft), 
    0 0 0 20px var(--color-accent),
    var(--shadow-deep); 
  text-align:center; 
  transition:all var(--transition-slow);
}
.hero-card:hover{transform:scale(1.02);}
.hero-card h3{margin-bottom:0; color:var(--color-primary); font-size:1.8rem;}
.hero-card p {margin-top:10px; margin-bottom:0; font-size:1rem;}


/* CARDS & GRIDS (Feature Sections) */
.feature-panel{background:var(--color-bg-soft);}
.section-intro{
  max-width:800px; 
  margin:0 auto var(--spacing-lg) auto; 
  text-align:center;
}

.card-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); 
  gap:32px;
}
.card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-soft);
  border-left:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast), opacity 0.8s, transform 0.8s;
}
.card:hover{
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.1);
}
.card p {opacity:0.9; margin-bottom:0;}
.card svg, .card i {color:var(--color-primary); margin-bottom:16px;}

/* VISUAL: Entrance Animation Class */
.hidden {
  opacity: 0;
  transform: translateY(20px);
}
.show {
  opacity: 1;
  transform: translateY(0);
}


/* STATS SECTION */
.stats-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  text-align:center;
  padding:0 var(--spacing-lg);
}
.stat-item{
  transition:transform var(--transition-fast), opacity var(--transition-fast);
  padding:var(--spacing-sm);
}
.stat-item:hover{transform:scale(1.03);}
.stat-item h2{
  font-size:clamp(3rem, 6vw, 4.5rem); 
  margin-bottom:8px;
  color:var(--color-accent);
  font-weight:800;
  min-height:70px; /* Prevents layout shift during counter animation */
}
.stat-item p{
  font-weight:600; 
  text-transform:uppercase; 
  letter-spacing:1px; 
  font-size:0.9rem;
  opacity:0.8;
  margin-bottom:0;
}

/* PRICING SECTION */
.pricing{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  padding:120px 0;
}
.pricing h2{color:var(--color-bg-main); text-align:center;}
.pricing .section-intro{color:var(--color-bg-soft);}

.price-card{
  background:var(--color-primary);
  padding:48px 32px; 
  border-radius:var(--radius-xl);
  text-align:center;
  color:var(--color-bg-main);
  border-bottom:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast);
  position:relative;
  overflow:hidden;
}

.price-card.featured{
  border-top:5px solid var(--color-accent);
  transform:scale(1.05) translateY(-20px);
  box-shadow:0 40px 80px rgba(0,0,0,0.3);
}

.price-card:hover:not(.featured){
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.2);
}
.price-card h3{color:var(--color-accent); margin-bottom:4px;}
.price{
  font-size:4rem; 
  margin:16px 0 20px 0; 
  font-weight:800; 
  line-height:1;
}
.price span{font-size:1.5rem; font-weight:400; opacity:0.7;}
.price-card p{opacity:0.8; font-size:1rem; margin-bottom:24px;}
.price-card .btn{width:100%;}

/* ABOUT & CONTACT SECTION */
#about p, #contact p {font-size:1.15rem; opacity:0.9;}

/* FOOTER */
.main-footer{
  background:var(--color-primary);
  padding:80px 0;
  color:var(--color-bg-main);
}
.footer-content{
  display:grid;
  grid-template-columns:1.5fr repeat(3,1fr);
  gap:40px;
}

.footer-col strong{font-size:1.25rem; display:block; margin-bottom:16px; font-weight:700;}
.footer-col a{
  display:block;
  margin-bottom:8px;
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.85;
  transition:color var(--transition-fast), opacity var(--transition-fast);
}
.footer-col a:hover{opacity:1; color:var(--color-accent);}
.footer-col p{margin-bottom:8px; opacity:0.8;}

.footer-copy{margin-top:24px; opacity:0.6; font-size:0.9rem;}


/* MEDIA QUERIES */
@media(max-width:1100px){
  .hero-content{gap:60px;}
  .stats-grid{grid-template-columns:repeat(2,1fr);}
}

@media(max-width:900px){
  .container{padding:0 var(--spacing-md);}
  section{padding:80px 0;}
  .main-header{padding:12px 0;}
  .logo{font-size:1.5rem;}
  .hero-content{grid-template-columns:1fr; gap:40px;}
  .hero-card{order:-1; margin-bottom:var(--spacing-md);}
  .hero-text h1{font-size:2.5rem; margin-bottom:20px;}
  .hero-text p{font-size:1.1rem;}
  /* A11y & Mobile Nav: Keep logo and add a simple label/button for mobile nav trigger */
  .main-nav{display:none;}
  .footer-content{grid-template-columns:1fr;}
}

@media(max-width:600px){
  h1{font-size:2rem;}
  h2{font-size:1.8rem;}
  .stats-grid{grid-template-columns:1fr;}
}

</style>
</head>

<body>

<header class="main-header">
  <div class="container header-content">
    <a href="#platform" class="logo" role="button">NOESIS</a>
    
    <button class="mobile-nav-toggle" aria-controls="primary-navigation" aria-expanded="false" style="display:none;">
      <span class="sr-only">Menu</span>
    </button>

    <nav class="main-nav" id="primary-navigation">
      <a href="#platform">Platform</a>
      <a href="#solutions">Solutions</a>
      <a href="#industries">Industries</a>
      <a href="#pricing">Pricing</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main>
  
  <section class="hero" id="platform">
    <div class="container hero-content">
      <div class="hero-text">
        <h1>Replacing the Traditional Education System</h1>
        <p>
          NOESIS is an education-technology startup with a clear and ambitious goal:
          to replace the outdated education system entirely. We are building a new
          academic framework where learning is structured, outcome-driven,
          transparent, and aligned with real-world needs rather than rigid traditions.
        </p>
        <div class="btn-group">
          <button class="btn btn-primary" onclick="scrollToSection('pricing')">Get Started Today</button>
          <button class="btn btn-outline" onclick="exploreSystem()">Explore the System</button>
        </div>
      </div>
      <article class="hero-card">
        <h3>Unified Learning Ecosystem</h3>
        <p>A single, interconnected platform for all academic needs.</p>
      </article>
    </div>
  </section>

  <section class="feature-panel" aria-labelledby="alternative-heading">
    <div class="container">
      <div class="section-intro hidden"> <h2 id="alternative-heading">A Complete Alternative to the Old System</h2>
        <p>
          Replace fragmented classrooms, outdated syllabi, and exam-centric evaluation
          with a single modern academic system built for clarity, fairness, and
          long-term growth.
        </p>
      </div>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-book-open fa-2x"></i>
          <h3>Curriculum Management</h3>
          <p>Design, update, and manage structured curricula with ease.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-chart-line fa-2x"></i>
          <h3>Student Progress Tracking</h3>
          <p>Track academic growth, attendance, and engagement clearly.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-edit fa-2x"></i>
          <h3>Assessment & Evaluation</h3>
          <p>Meaningful evaluations focused on practical outcomes.</p>
        </article>
      </div>
    </div>
  </section>

  <section id="solutions" aria-labelledby="solutions-heading">
    <div class="container">
      <h2 id="solutions-heading" class="section-intro hidden">What Replaces the Old Education Model</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-chalkboard-teacher fa-2x"></i>
          <h3>Digital Classrooms</h3>
          <p>Interactive and structured virtual learning environments.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-building fa-2x"></i>
          <h3>Institution Management</h3>
          <p>Simplified administration for schools and colleges.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-users-class fa-2x"></i>
          <h3>Student Engagement</h3>
          <p>Tools that keep learners motivated and involved.</p>
        </article>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="industries" aria-labelledby="industries-heading">
    <div class="container">
      <h2 id="industries-heading" class="section-intro hidden">Who Transitions to the NOESIS System</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-child fa-2x"></i>
          <h3>School Students</h3>
          <p>Empowering education from the foundation level.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-graduation-cap fa-2x"></i>
          <h3>Colleges & Universities Students</h3>
          <p>Supporting higher education with scalable systems.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-user-tie fa-2x"></i>
          <h3>Independent Educators</h3>
          <p>Helping educators reach and teach effectively.</p>
        </article>
      </div>
    </div>
  </section>

  <section aria-label="Measured Impact Statistics" id="stats-section">
    <div class="container">
      <h2 class="section-intro hidden">Measured Impact of Systemic Change</h2>
      <div class="stats-grid">
        <div class="stat-item">
          <h2 data-target="25">--</h2>
          <p>Institutions Transitioned</p>
        </div>
        <div class="stat-item">
          <h2 data-target="10">--</h2>
          <p>Students Impacted (k+)</p>
        </div>
        <div class="stat-item">
          <h2 data-target="30" data-suffix="%">--</h2>
          <p>Outcome Improvement</p>
        </div>
        <div class="stat-item">
          <h2 data-target="98" data-suffix="%">--</h2>
          <p>System Adoption</p>
        </div>
      </div>
    </div>
  </section>

  <section class="pricing" id="pricing" aria-labelledby="pricing-heading">
    <div class="container">
      <h2 id="pricing-heading">Adoption Models</h2>
      <div class="section-intro">Choose the plan that fits your institution's transition phase.</div>
      <div class="card-grid">
        <article class="price-card hidden">
          <h3>Starter</h3>
          <div class="price">
            $499 <span>/month</span>
          </div>
          <p>Early-stage institutions beginning transition. Includes core curriculum & tracking tools.</p>
          <a href="#" class="btn btn-outline" role="button">Start 30-Day Trial</a>
        </article>
        <article class="price-card featured hidden" style="transition-delay: 0.1s;">
          <h3>Growth (Recommended)</h3>
          <div class="price">
            $999 <span>/month</span>
          </div>
          <p>Scaling institutions with complex needs. Includes all core features plus analytics.</p>
          <a href="#" class="btn btn-outline" role="button">Choose Growth</a>
        </article>
        <article class="price-card hidden" style="transition-delay: 0.2s;">
          <h3>Enterprise</h3>
          <div class="price">
            Custom
          </div>
          <p>Nationwide or large-scale deployments. Dedicated support, bespoke integration, and SLAs.</p>
          <a href="#" class="btn btn-outline" role="button">Contact Sales</a>
        </article>
      </div>
    </div>
  </section>

  <section id="about" aria-labelledby="about-heading">
    <div class="container">
      <h2 id="about-heading" class="hidden">About NOESIS</h2>
      <p class="hidden">
        NOESIS was founded on the belief that the traditional education system is no
        longer sufficient for the modern world. Our mission is not to improve it
        marginally, but to replace it with a system that prepares learners for life.
      </p>
      <div class="btn-group hidden">
        <a href="#" class="btn btn-outline">Read Our Full Manifesto</a>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="contact" aria-labelledby="contact-heading">
    <div class="container" style="text-align:center;">
      <h2 id="contact-heading" class="hidden">Get in Touch</h2>
      <p class="hidden">Talk to our team and follow our transition journey.</p>
      <div class="btn-group hidden">
        <a class="btn btn-primary" href="mailto:info@noesis.tech">Email Us</a>
        <a class="btn btn-outline"
          href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">
          Visit Instagram
        </a>
      </div>
    </div>
  </section>
</main>

<footer class="main-footer">
  <div class="container footer-content">
    
    <div class="footer-col">
      <a href="#platform" class="logo" role="button" style="display:block; margin-bottom:12px; font-size:1.8rem;">NOESIS</a>
      <p>Education Technology Startup</p>
      <p class="footer-copy">© 2025 NOESIS. All rights reserved.</p>
    </div>

    <div class="footer-col">
      <strong>Platform</strong>
      <a href="#platform">Overview</a>
      <a href="#solutions">Solutions</a>
      <a href="#pricing">Pricing</a>
    </div>

    <div class="footer-col">
      <strong>Company</strong>
      <a href="#">Careers</a>
      <a href="#about">About Us</a>
      <a href="#">Legal</a>
    </div>

    <div class="footer-col">
      <strong>Connect</strong>
      <a href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">Instagram</a>
      <a href="mailto:info@noesis.tech">Email Support</a>
      <a href="#">LinkedIn</a>
    </div>
    
  </div>
</footer>

<script>
// --- JS Enhancements: Scroll Observation, Counter Animation, A11y ---

// 1. SCROLLTOSECTION (A11y Refinement)
function scrollToSection(id){
  const element = document.getElementById(id);
  if(element){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    
    window.scrollTo({
      top: element.offsetTop - headerHeight,
      behavior: 'smooth'
    });
    const prevExploredCard = document.querySelector('.card.is-explored');
    if (prevExploredCard) {
      prevExploredCard.classList.remove('is-explored');
      prevExploredCard.style.cssText = ''; 
    }
  }
}

// 2. EXPLORE SYSTEM ANIMATION
function exploreSystem() {
  const firstCard = document.querySelector('.feature-panel .card:first-child');
  if(firstCard){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    window.scrollTo({
      top: firstCard.offsetTop - headerHeight - 40,
      behavior: 'smooth'
    });

    firstCard.classList.add('is-explored');
    
    setTimeout(() => {
      firstCard.classList.remove('is-explored');
    }, 1200);
  }
}

// CSS for the exploration effect (Inlined for simplicity, but best practice is external CSS)
const exploreCardStyle = document.createElement('style');
exploreCardStyle.innerHTML = `
.card.is-explored {
    transition: transform 0.5s, box-shadow 0.5s, border-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NOESIS: Education Technology for the Next Generation - Systemic Change</title>

<link rel="preload" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;700;800&display=swap" rel="stylesheet"></noscript>

<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script> 

<style>
/* * REFINED DESIGN SYSTEM & A11Y Enhancements 
 * FOCUS: Scroll-based animations, Nav usability, and minor polish
 */
:root {
  /* Colors */
  --color-primary:#1A2312; /* Deep Slate Green */
  --color-secondary:#3D2F17; /* Rich Dark Brown (Text/Details) */
  --color-accent:#A3B473; /* Muted Sage Green for highlight */
  --color-bg-main:#F5F0E6; /* Off-White/Cream */
  --color-bg-soft:#E0D5C7; /* Light Taupe */
  --color-text-main:#3D2F17;
  --color-text-heading:#1A2312;
  
  /* Spacing & Sizing */
  --spacing-lg:64px;
  --spacing-md:32px;
  --spacing-sm:16px;
  --radius-xl:24px; 
  --radius-lg:16px; 
  --radius-sm:8px;
  
  /* Effects */
  --shadow-deep:0 20px 60px rgba(0,0,0,0.12);
  --shadow-soft:0 10px 30px rgba(0,0,0,0.06);
  --transition-slow:0.6s cubic-bezier(0.23, 1, 0.32, 1);
  --transition-fast:0.3s ease-in-out;
  --max-width:1200px;
}

/* Base Reset & Typography */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}

html {
  font-size:16px;
  scroll-behavior:smooth;
}

body{
  font-family:'Inter',sans-serif;
  background:var(--color-bg-main);
  color:var(--color-text-main);
  line-height:1.65;
  min-height:100vh;
}

/* Links & Focus States (A11y) */
a{color:inherit;}
a:focus-visible, button:focus-visible{
  outline:3px solid var(--color-accent);
  outline-offset:3px;
  border-radius:var(--radius-sm);
}

.container{
  margin:0 auto;
  max-width:var(--max-width);
  padding:0 var(--spacing-lg);
}

section{
  padding:120px 0;
  position:relative; 
  overflow:hidden; /* Ensures entrance animations don't cause scroll issues */
}

h1,h2,h3{color:var(--color-text-heading); transition:color var(--transition-fast); font-weight:700;}
h1{line-height:1.05; font-size:clamp(2.8rem, 5vw + 1rem, 4.5rem);}
h2{font-size:clamp(2rem, 3.5vw, 2.8rem); margin-bottom:24px;}
h3{font-size:1.65rem; margin-bottom:12px;}
p{margin-bottom:1.25rem;}

/* HEADER & NAVIGATION */
.main-header{
  background:var(--color-primary);
  padding:16px 0;
  position:sticky;
  top:0;
  z-index:100;
  box-shadow:var(--shadow-deep);
}
.header-content{
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.logo{
  color:var(--color-bg-main);
  font-weight:800;
  letter-spacing:1px;
  font-size:1.8rem;
  transition:color var(--transition-fast);
  text-decoration:none;
}
.logo:hover{color:var(--color-accent);}

.main-nav a{
  margin-left:var(--spacing-md);
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.9;
  font-weight:500;
  position:relative;
  transition:opacity var(--transition-fast), color var(--transition-fast);
}
.main-nav a::after{
  content:'';
  position:absolute;
  width:0;
  height:3px;
  left:0;
  bottom:-6px;
  background:var(--color-accent);
  transition:width 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.main-nav a:hover{opacity:1; color:var(--color-accent);}
.main-nav a:hover::after, .main-nav a.active::after{width:100%;}
.main-nav a.active{color:var(--color-accent); opacity:1;}

/* BUTTONS */
.btn-group{margin-top:20px;}
.btn{
  padding:14px 32px;
  border-radius:var(--radius-sm);
  border:none;
  cursor:pointer;
  margin-right:var(--spacing-sm);
  font-weight:600;
  font-size:1rem;
  letter-spacing:0.5px;
  transition:all var(--transition-fast);
  text-decoration:none;
  display:inline-block;
}
.btn-primary{
  background:var(--color-primary);
  color:var(--color-bg-main);
}
.btn-primary:hover{
  background:var(--color-accent);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(26, 35, 18, 0.3);
}
.btn-outline{
  background:transparent;
  border:2px solid var(--color-secondary);
  color:var(--color-secondary);
}
.btn-outline:hover{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(61, 47, 23, 0.25);
}

/* HERO SECTION */
.hero{
  padding-top:100px; 
  padding-bottom:100px;
}

.hero-content{
  display:grid;
  grid-template-columns:minmax(0, 1.3fr) minmax(0, 0.7fr);
  gap:96px; 
  align-items:center;
}

.hero-card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-xl);
  box-shadow:
    0 0 0 10px var(--color-bg-soft), 
    0 0 0 20px var(--color-accent),
    var(--shadow-deep); 
  text-align:center; 
  transition:all var(--transition-slow);
}
.hero-card:hover{transform:scale(1.02);}
.hero-card h3{margin-bottom:0; color:var(--color-primary); font-size:1.8rem;}
.hero-card p {margin-top:10px; margin-bottom:0; font-size:1rem;}


/* CARDS & GRIDS (Feature Sections) */
.feature-panel{background:var(--color-bg-soft);}
.section-intro{
  max-width:800px; 
  margin:0 auto var(--spacing-lg) auto; 
  text-align:center;
}

.card-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); 
  gap:32px;
}
.card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-soft);
  border-left:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast), opacity 0.8s, transform 0.8s;
}
.card:hover{
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.1);
}
.card p {opacity:0.9; margin-bottom:0;}
.card svg, .card i {color:var(--color-primary); margin-bottom:16px;}

/* VISUAL: Entrance Animation Class */
.hidden {
  opacity: 0;
  transform: translateY(20px);
}
.show {
  opacity: 1;
  transform: translateY(0);
}


/* STATS SECTION */
.stats-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  text-align:center;
  padding:0 var(--spacing-lg);
}
.stat-item{
  transition:transform var(--transition-fast), opacity var(--transition-fast);
  padding:var(--spacing-sm);
}
.stat-item:hover{transform:scale(1.03);}
.stat-item h2{
  font-size:clamp(3rem, 6vw, 4.5rem); 
  margin-bottom:8px;
  color:var(--color-accent);
  font-weight:800;
  min-height:70px; /* Prevents layout shift during counter animation */
}
.stat-item p{
  font-weight:600; 
  text-transform:uppercase; 
  letter-spacing:1px; 
  font-size:0.9rem;
  opacity:0.8;
  margin-bottom:0;
}

/* PRICING SECTION */
.pricing{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  padding:120px 0;
}
.pricing h2{color:var(--color-bg-main); text-align:center;}
.pricing .section-intro{color:var(--color-bg-soft);}

.price-card{
  background:var(--color-primary);
  padding:48px 32px; 
  border-radius:var(--radius-xl);
  text-align:center;
  color:var(--color-bg-main);
  border-bottom:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast);
  position:relative;
  overflow:hidden;
}

.price-card.featured{
  border-top:5px solid var(--color-accent);
  transform:scale(1.05) translateY(-20px);
  box-shadow:0 40px 80px rgba(0,0,0,0.3);
}

.price-card:hover:not(.featured){
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.2);
}
.price-card h3{color:var(--color-accent); margin-bottom:4px;}
.price{
  font-size:4rem; 
  margin:16px 0 20px 0; 
  font-weight:800; 
  line-height:1;
}
.price span{font-size:1.5rem; font-weight:400; opacity:0.7;}
.price-card p{opacity:0.8; font-size:1rem; margin-bottom:24px;}
.price-card .btn{width:100%;}

/* ABOUT & CONTACT SECTION */
#about p, #contact p {font-size:1.15rem; opacity:0.9;}

/* FOOTER */
.main-footer{
  background:var(--color-primary);
  padding:80px 0;
  color:var(--color-bg-main);
}
.footer-content{
  display:grid;
  grid-template-columns:1.5fr repeat(3,1fr);
  gap:40px;
}

.footer-col strong{font-size:1.25rem; display:block; margin-bottom:16px; font-weight:700;}
.footer-col a{
  display:block;
  margin-bottom:8px;
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.85;
  transition:color var(--transition-fast), opacity var(--transition-fast);
}
.footer-col a:hover{opacity:1; color:var(--color-accent);}
.footer-col p{margin-bottom:8px; opacity:0.8;}

.footer-copy{margin-top:24px; opacity:0.6; font-size:0.9rem;}


/* MEDIA QUERIES */
@media(max-width:1100px){
  .hero-content{gap:60px;}
  .stats-grid{grid-template-columns:repeat(2,1fr);}
}

@media(max-width:900px){
  .container{padding:0 var(--spacing-md);}
  section{padding:80px 0;}
  .main-header{padding:12px 0;}
  .logo{font-size:1.5rem;}
  .hero-content{grid-template-columns:1fr; gap:40px;}
  .hero-card{order:-1; margin-bottom:var(--spacing-md);}
  .hero-text h1{font-size:2.5rem; margin-bottom:20px;}
  .hero-text p{font-size:1.1rem;}
  /* A11y & Mobile Nav: Keep logo and add a simple label/button for mobile nav trigger */
  .main-nav{display:none;}
  .footer-content{grid-template-columns:1fr;}
}

@media(max-width:600px){
  h1{font-size:2rem;}
  h2{font-size:1.8rem;}
  .stats-grid{grid-template-columns:1fr;}
}

</style>
</head>

<body>

<header class="main-header">
  <div class="container header-content">
    <a href="#platform" class="logo" role="button">NOESIS</a>
    
    <button class="mobile-nav-toggle" aria-controls="primary-navigation" aria-expanded="false" style="display:none;">
      <span class="sr-only">Menu</span>
    </button>

    <nav class="main-nav" id="primary-navigation">
      <a href="#platform">Platform</a>
      <a href="#solutions">Solutions</a>
      <a href="#industries">Industries</a>
      <a href="#pricing">Pricing</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main>
  
  <section class="hero" id="platform">
    <div class="container hero-content">
      <div class="hero-text">
        <h1>Replacing the Traditional Education System</h1>
        <p>
          NOESIS is an education-technology startup with a clear and ambitious goal:
          to replace the outdated education system entirely. We are building a new
          academic framework where learning is structured, outcome-driven,
          transparent, and aligned with real-world needs rather than rigid traditions.
        </p>
        <div class="btn-group">
          <button class="btn btn-primary" onclick="scrollToSection('pricing')">Get Started Today</button>
          <button class="btn btn-outline" onclick="exploreSystem()">Explore the System</button>
        </div>
      </div>
      <article class="hero-card">
        <h3>Unified Learning Ecosystem</h3>
        <p>A single, interconnected platform for all academic needs.</p>
      </article>
    </div>
  </section>

  <section class="feature-panel" aria-labelledby="alternative-heading">
    <div class="container">
      <div class="section-intro hidden"> <h2 id="alternative-heading">A Complete Alternative to the Old System</h2>
        <p>
          Replace fragmented classrooms, outdated syllabi, and exam-centric evaluation
          with a single modern academic system built for clarity, fairness, and
          long-term growth.
        </p>
      </div>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-book-open fa-2x"></i>
          <h3>Curriculum Management</h3>
          <p>Design, update, and manage structured curricula with ease.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-chart-line fa-2x"></i>
          <h3>Student Progress Tracking</h3>
          <p>Track academic growth, attendance, and engagement clearly.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-edit fa-2x"></i>
          <h3>Assessment & Evaluation</h3>
          <p>Meaningful evaluations focused on practical outcomes.</p>
        </article>
      </div>
    </div>
  </section>

  <section id="solutions" aria-labelledby="solutions-heading">
    <div class="container">
      <h2 id="solutions-heading" class="section-intro hidden">What Replaces the Old Education Model</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-chalkboard-teacher fa-2x"></i>
          <h3>Digital Classrooms</h3>
          <p>Interactive and structured virtual learning environments.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-building fa-2x"></i>
          <h3>Institution Management</h3>
          <p>Simplified administration for schools and colleges.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-users-class fa-2x"></i>
          <h3>Student Engagement</h3>
          <p>Tools that keep learners motivated and involved.</p>
        </article>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="industries" aria-labelledby="industries-heading">
    <div class="container">
      <h2 id="industries-heading" class="section-intro hidden">Who Transitions to the NOESIS System</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-child fa-2x"></i>
          <h3>School Students</h3>
          <p>Empowering education from the foundation level.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-graduation-cap fa-2x"></i>
          <h3>Colleges & Universities Students</h3>
          <p>Supporting higher education with scalable systems.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-user-tie fa-2x"></i>
          <h3>Independent Educators</h3>
          <p>Helping educators reach and teach effectively.</p>
        </article>
      </div>
    </div>
  </section>

  <section aria-label="Measured Impact Statistics" id="stats-section">
    <div class="container">
      <h2 class="section-intro hidden">Measured Impact of Systemic Change</h2>
      <div class="stats-grid">
        <div class="stat-item">
          <h2 data-target="25">--</h2>
          <p>Institutions Transitioned</p>
        </div>
        <div class="stat-item">
          <h2 data-target="10">--</h2>
          <p>Students Impacted (k+)</p>
        </div>
        <div class="stat-item">
          <h2 data-target="30" data-suffix="%">--</h2>
          <p>Outcome Improvement</p>
        </div>
        <div class="stat-item">
          <h2 data-target="98" data-suffix="%">--</h2>
          <p>System Adoption</p>
        </div>
      </div>
    </div>
  </section>

  <section class="pricing" id="pricing" aria-labelledby="pricing-heading">
    <div class="container">
      <h2 id="pricing-heading">Adoption Models</h2>
      <div class="section-intro">Choose the plan that fits your institution's transition phase.</div>
      <div class="card-grid">
        <article class="price-card hidden">
          <h3>Starter</h3>
          <div class="price">
            $499 <span>/month</span>
          </div>
          <p>Early-stage institutions beginning transition. Includes core curriculum & tracking tools.</p>
          <a href="#" class="btn btn-outline" role="button">Start 30-Day Trial</a>
        </article>
        <article class="price-card featured hidden" style="transition-delay: 0.1s;">
          <h3>Growth (Recommended)</h3>
          <div class="price">
            $999 <span>/month</span>
          </div>
          <p>Scaling institutions with complex needs. Includes all core features plus analytics.</p>
          <a href="#" class="btn btn-outline" role="button">Choose Growth</a>
        </article>
        <article class="price-card hidden" style="transition-delay: 0.2s;">
          <h3>Enterprise</h3>
          <div class="price">
            Custom
          </div>
          <p>Nationwide or large-scale deployments. Dedicated support, bespoke integration, and SLAs.</p>
          <a href="#" class="btn btn-outline" role="button">Contact Sales</a>
        </article>
      </div>
    </div>
  </section>

  <section id="about" aria-labelledby="about-heading">
    <div class="container">
      <h2 id="about-heading" class="hidden">About NOESIS</h2>
      <p class="hidden">
        NOESIS was founded on the belief that the traditional education system is no
        longer sufficient for the modern world. Our mission is not to improve it
        marginally, but to replace it with a system that prepares learners for life.
      </p>
      <div class="btn-group hidden">
        <a href="#" class="btn btn-outline">Read Our Full Manifesto</a>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="contact" aria-labelledby="contact-heading">
    <div class="container" style="text-align:center;">
      <h2 id="contact-heading" class="hidden">Get in Touch</h2>
      <p class="hidden">Talk to our team and follow our transition journey.</p>
      <div class="btn-group hidden">
        <a class="btn btn-primary" href="mailto:info@noesis.tech">Email Us</a>
        <a class="btn btn-outline"
          href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">
          Visit Instagram
        </a>
      </div>
    </div>
  </section>
</main>

<footer class="main-footer">
  <div class="container footer-content">
    
    <div class="footer-col">
      <a href="#platform" class="logo" role="button" style="display:block; margin-bottom:12px; font-size:1.8rem;">NOESIS</a>
      <p>Education Technology Startup</p>
      <p class="footer-copy">© 2025 NOESIS. All rights reserved.</p>
    </div>

    <div class="footer-col">
      <strong>Platform</strong>
      <a href="#platform">Overview</a>
      <a href="#solutions">Solutions</a>
      <a href="#pricing">Pricing</a>
    </div>

    <div class="footer-col">
      <strong>Company</strong>
      <a href="#">Careers</a>
      <a href="#about">About Us</a>
      <a href="#">Legal</a>
    </div>

    <div class="footer-col">
      <strong>Connect</strong>
      <a href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">Instagram</a>
      <a href="mailto:info@noesis.tech">Email Support</a>
      <a href="#">LinkedIn</a>
    </div>
    
  </div>
</footer>

<script>
// --- JS Enhancements: Scroll Observation, Counter Animation, A11y ---

// 1. SCROLLTOSECTION (A11y Refinement)
function scrollToSection(id){
  const element = document.getElementById(id);
  if(element){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    
    window.scrollTo({
      top: element.offsetTop - headerHeight,
      behavior: 'smooth'
    });
    const prevExploredCard = document.querySelector('.card.is-explored');
    if (prevExploredCard) {
      prevExploredCard.classList.remove('is-explored');
      prevExploredCard.style.cssText = ''; 
    }
  }
}

// 2. EXPLORE SYSTEM ANIMATION
function exploreSystem() {
  const firstCard = document.querySelector('.feature-panel .card:first-child');
  if(firstCard){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    window.scrollTo({
      top: firstCard.offsetTop - headerHeight - 40,
      behavior: 'smooth'
    });

    firstCard.classList.add('is-explored');
    
    setTimeout(() => {
      firstCard.classList.remove('is-explored');
    }, 1200);
  }
}

// CSS for the exploration effect (Inlined for simplicity, but best practice is external CSS)
const exploreCardStyle = document.createElement('style');
exploreCardStyle.innerHTML = `
.card.is-explored {
    transition: transform 0.5s, box-shadow 0.5s, border-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NOESIS: Education Technology for the Next Generation - Systemic Change</title>

<link rel="preload" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;700;800&display=swap" rel="stylesheet"></noscript>

<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script> 

<style>
/* * REFINED DESIGN SYSTEM & A11Y Enhancements 
 * FOCUS: Scroll-based animations, Nav usability, and minor polish
 */
:root {
  /* Colors */
  --color-primary:#1A2312; /* Deep Slate Green */
  --color-secondary:#3D2F17; /* Rich Dark Brown (Text/Details) */
  --color-accent:#A3B473; /* Muted Sage Green for highlight */
  --color-bg-main:#F5F0E6; /* Off-White/Cream */
  --color-bg-soft:#E0D5C7; /* Light Taupe */
  --color-text-main:#3D2F17;
  --color-text-heading:#1A2312;
  
  /* Spacing & Sizing */
  --spacing-lg:64px;
  --spacing-md:32px;
  --spacing-sm:16px;
  --radius-xl:24px; 
  --radius-lg:16px; 
  --radius-sm:8px;
  
  /* Effects */
  --shadow-deep:0 20px 60px rgba(0,0,0,0.12);
  --shadow-soft:0 10px 30px rgba(0,0,0,0.06);
  --transition-slow:0.6s cubic-bezier(0.23, 1, 0.32, 1);
  --transition-fast:0.3s ease-in-out;
  --max-width:1200px;
}

/* Base Reset & Typography */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}

html {
  font-size:16px;
  scroll-behavior:smooth;
}

body{
  font-family:'Inter',sans-serif;
  background:var(--color-bg-main);
  color:var(--color-text-main);
  line-height:1.65;
  min-height:100vh;
}

/* Links & Focus States (A11y) */
a{color:inherit;}
a:focus-visible, button:focus-visible{
  outline:3px solid var(--color-accent);
  outline-offset:3px;
  border-radius:var(--radius-sm);
}

.container{
  margin:0 auto;
  max-width:var(--max-width);
  padding:0 var(--spacing-lg);
}

section{
  padding:120px 0;
  position:relative; 
  overflow:hidden; /* Ensures entrance animations don't cause scroll issues */
}

h1,h2,h3{color:var(--color-text-heading); transition:color var(--transition-fast); font-weight:700;}
h1{line-height:1.05; font-size:clamp(2.8rem, 5vw + 1rem, 4.5rem);}
h2{font-size:clamp(2rem, 3.5vw, 2.8rem); margin-bottom:24px;}
h3{font-size:1.65rem; margin-bottom:12px;}
p{margin-bottom:1.25rem;}

/* HEADER & NAVIGATION */
.main-header{
  background:var(--color-primary);
  padding:16px 0;
  position:sticky;
  top:0;
  z-index:100;
  box-shadow:var(--shadow-deep);
}
.header-content{
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.logo{
  color:var(--color-bg-main);
  font-weight:800;
  letter-spacing:1px;
  font-size:1.8rem;
  transition:color var(--transition-fast);
  text-decoration:none;
}
.logo:hover{color:var(--color-accent);}

.main-nav a{
  margin-left:var(--spacing-md);
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.9;
  font-weight:500;
  position:relative;
  transition:opacity var(--transition-fast), color var(--transition-fast);
}
.main-nav a::after{
  content:'';
  position:absolute;
  width:0;
  height:3px;
  left:0;
  bottom:-6px;
  background:var(--color-accent);
  transition:width 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.main-nav a:hover{opacity:1; color:var(--color-accent);}
.main-nav a:hover::after, .main-nav a.active::after{width:100%;}
.main-nav a.active{color:var(--color-accent); opacity:1;}

/* BUTTONS */
.btn-group{margin-top:20px;}
.btn{
  padding:14px 32px;
  border-radius:var(--radius-sm);
  border:none;
  cursor:pointer;
  margin-right:var(--spacing-sm);
  font-weight:600;
  font-size:1rem;
  letter-spacing:0.5px;
  transition:all var(--transition-fast);
  text-decoration:none;
  display:inline-block;
}
.btn-primary{
  background:var(--color-primary);
  color:var(--color-bg-main);
}
.btn-primary:hover{
  background:var(--color-accent);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(26, 35, 18, 0.3);
}
.btn-outline{
  background:transparent;
  border:2px solid var(--color-secondary);
  color:var(--color-secondary);
}
.btn-outline:hover{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  transform:translateY(-2px);
  box-shadow:0 8px 15px rgba(61, 47, 23, 0.25);
}

/* HERO SECTION */
.hero{
  padding-top:100px; 
  padding-bottom:100px;
}

.hero-content{
  display:grid;
  grid-template-columns:minmax(0, 1.3fr) minmax(0, 0.7fr);
  gap:96px; 
  align-items:center;
}

.hero-card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-xl);
  box-shadow:
    0 0 0 10px var(--color-bg-soft), 
    0 0 0 20px var(--color-accent),
    var(--shadow-deep); 
  text-align:center; 
  transition:all var(--transition-slow);
}
.hero-card:hover{transform:scale(1.02);}
.hero-card h3{margin-bottom:0; color:var(--color-primary); font-size:1.8rem;}
.hero-card p {margin-top:10px; margin-bottom:0; font-size:1rem;}


/* CARDS & GRIDS (Feature Sections) */
.feature-panel{background:var(--color-bg-soft);}
.section-intro{
  max-width:800px; 
  margin:0 auto var(--spacing-lg) auto; 
  text-align:center;
}

.card-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); 
  gap:32px;
}
.card{
  background:var(--color-bg-main);
  padding:40px;
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-soft);
  border-left:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast), opacity 0.8s, transform 0.8s;
}
.card:hover{
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.1);
}
.card p {opacity:0.9; margin-bottom:0;}
.card svg, .card i {color:var(--color-primary); margin-bottom:16px;}

/* VISUAL: Entrance Animation Class */
.hidden {
  opacity: 0;
  transform: translateY(20px);
}
.show {
  opacity: 1;
  transform: translateY(0);
}


/* STATS SECTION */
.stats-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
  text-align:center;
  padding:0 var(--spacing-lg);
}
.stat-item{
  transition:transform var(--transition-fast), opacity var(--transition-fast);
  padding:var(--spacing-sm);
}
.stat-item:hover{transform:scale(1.03);}
.stat-item h2{
  font-size:clamp(3rem, 6vw, 4.5rem); 
  margin-bottom:8px;
  color:var(--color-accent);
  font-weight:800;
  min-height:70px; /* Prevents layout shift during counter animation */
}
.stat-item p{
  font-weight:600; 
  text-transform:uppercase; 
  letter-spacing:1px; 
  font-size:0.9rem;
  opacity:0.8;
  margin-bottom:0;
}

/* PRICING SECTION */
.pricing{
  background:var(--color-secondary);
  color:var(--color-bg-main);
  padding:120px 0;
}
.pricing h2{color:var(--color-bg-main); text-align:center;}
.pricing .section-intro{color:var(--color-bg-soft);}

.price-card{
  background:var(--color-primary);
  padding:48px 32px; 
  border-radius:var(--radius-xl);
  text-align:center;
  color:var(--color-bg-main);
  border-bottom:5px solid var(--color-accent);
  transition:transform var(--transition-fast), box-shadow var(--transition-fast);
  position:relative;
  overflow:hidden;
}

.price-card.featured{
  border-top:5px solid var(--color-accent);
  transform:scale(1.05) translateY(-20px);
  box-shadow:0 40px 80px rgba(0,0,0,0.3);
}

.price-card:hover:not(.featured){
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.2);
}
.price-card h3{color:var(--color-accent); margin-bottom:4px;}
.price{
  font-size:4rem; 
  margin:16px 0 20px 0; 
  font-weight:800; 
  line-height:1;
}
.price span{font-size:1.5rem; font-weight:400; opacity:0.7;}
.price-card p{opacity:0.8; font-size:1rem; margin-bottom:24px;}
.price-card .btn{width:100%;}

/* ABOUT & CONTACT SECTION */
#about p, #contact p {font-size:1.15rem; opacity:0.9;}

/* FOOTER */
.main-footer{
  background:var(--color-primary);
  padding:80px 0;
  color:var(--color-bg-main);
}
.footer-content{
  display:grid;
  grid-template-columns:1.5fr repeat(3,1fr);
  gap:40px;
}

.footer-col strong{font-size:1.25rem; display:block; margin-bottom:16px; font-weight:700;}
.footer-col a{
  display:block;
  margin-bottom:8px;
  color:var(--color-bg-main);
  text-decoration:none;
  opacity:.85;
  transition:color var(--transition-fast), opacity var(--transition-fast);
}
.footer-col a:hover{opacity:1; color:var(--color-accent);}
.footer-col p{margin-bottom:8px; opacity:0.8;}

.footer-copy{margin-top:24px; opacity:0.6; font-size:0.9rem;}


/* MEDIA QUERIES */
@media(max-width:1100px){
  .hero-content{gap:60px;}
  .stats-grid{grid-template-columns:repeat(2,1fr);}
}

@media(max-width:900px){
  .container{padding:0 var(--spacing-md);}
  section{padding:80px 0;}
  .main-header{padding:12px 0;}
  .logo{font-size:1.5rem;}
  .hero-content{grid-template-columns:1fr; gap:40px;}
  .hero-card{order:-1; margin-bottom:var(--spacing-md);}
  .hero-text h1{font-size:2.5rem; margin-bottom:20px;}
  .hero-text p{font-size:1.1rem;}
  /* A11y & Mobile Nav: Keep logo and add a simple label/button for mobile nav trigger */
  .main-nav{display:none;}
  .footer-content{grid-template-columns:1fr;}
}

@media(max-width:600px){
  h1{font-size:2rem;}
  h2{font-size:1.8rem;}
  .stats-grid{grid-template-columns:1fr;}
}

</style>
</head>

<body>

<header class="main-header">
  <div class="container header-content">
    <a href="#platform" class="logo" role="button">NOESIS</a>
    
    <button class="mobile-nav-toggle" aria-controls="primary-navigation" aria-expanded="false" style="display:none;">
      <span class="sr-only">Menu</span>
    </button>

    <nav class="main-nav" id="primary-navigation">
      <a href="#platform">Platform</a>
      <a href="#solutions">Solutions</a>
      <a href="#industries">Industries</a>
      <a href="#pricing">Pricing</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main>
  
  <section class="hero" id="platform">
    <div class="container hero-content">
      <div class="hero-text">
        <h1>Replacing the Traditional Education System</h1>
        <p>
          NOESIS is an education-technology startup with a clear and ambitious goal:
          to replace the outdated education system entirely. We are building a new
          academic framework where learning is structured, outcome-driven,
          transparent, and aligned with real-world needs rather than rigid traditions.
        </p>
        <div class="btn-group">
          <button class="btn btn-primary" onclick="scrollToSection('pricing')">Get Started Today</button>
          <button class="btn btn-outline" onclick="exploreSystem()">Explore the System</button>
        </div>
      </div>
      <article class="hero-card">
        <h3>Unified Learning Ecosystem</h3>
        <p>A single, interconnected platform for all academic needs.</p>
      </article>
    </div>
  </section>

  <section class="feature-panel" aria-labelledby="alternative-heading">
    <div class="container">
      <div class="section-intro hidden"> <h2 id="alternative-heading">A Complete Alternative to the Old System</h2>
        <p>
          Replace fragmented classrooms, outdated syllabi, and exam-centric evaluation
          with a single modern academic system built for clarity, fairness, and
          long-term growth.
        </p>
      </div>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-book-open fa-2x"></i>
          <h3>Curriculum Management</h3>
          <p>Design, update, and manage structured curricula with ease.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-chart-line fa-2x"></i>
          <h3>Student Progress Tracking</h3>
          <p>Track academic growth, attendance, and engagement clearly.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-edit fa-2x"></i>
          <h3>Assessment & Evaluation</h3>
          <p>Meaningful evaluations focused on practical outcomes.</p>
        </article>
      </div>
    </div>
  </section>

  <section id="solutions" aria-labelledby="solutions-heading">
    <div class="container">
      <h2 id="solutions-heading" class="section-intro hidden">What Replaces the Old Education Model</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-chalkboard-teacher fa-2x"></i>
          <h3>Digital Classrooms</h3>
          <p>Interactive and structured virtual learning environments.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-building fa-2x"></i>
          <h3>Institution Management</h3>
          <p>Simplified administration for schools and colleges.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-users-class fa-2x"></i>
          <h3>Student Engagement</h3>
          <p>Tools that keep learners motivated and involved.</p>
        </article>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="industries" aria-labelledby="industries-heading">
    <div class="container">
      <h2 id="industries-heading" class="section-intro hidden">Who Transitions to the NOESIS System</h2>
      <div class="card-grid">
        <article class="card hidden">
          <i class="fas fa-child fa-2x"></i>
          <h3>School Students</h3>
          <p>Empowering education from the foundation level.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.1s;">
          <i class="fas fa-graduation-cap fa-2x"></i>
          <h3>Colleges & Universities Students</h3>
          <p>Supporting higher education with scalable systems.</p>
        </article>
        <article class="card hidden" style="transition-delay: 0.2s;">
          <i class="fas fa-user-tie fa-2x"></i>
          <h3>Independent Educators</h3>
          <p>Helping educators reach and teach effectively.</p>
        </article>
      </div>
    </div>
  </section>

  <section aria-label="Measured Impact Statistics" id="stats-section">
    <div class="container">
      <h2 class="section-intro hidden">Measured Impact of Systemic Change</h2>
      <div class="stats-grid">
        <div class="stat-item">
          <h2 data-target="25">--</h2>
          <p>Institutions Transitioned</p>
        </div>
        <div class="stat-item">
          <h2 data-target="10">--</h2>
          <p>Students Impacted (k+)</p>
        </div>
        <div class="stat-item">
          <h2 data-target="30" data-suffix="%">--</h2>
          <p>Outcome Improvement</p>
        </div>
        <div class="stat-item">
          <h2 data-target="98" data-suffix="%">--</h2>
          <p>System Adoption</p>
        </div>
      </div>
    </div>
  </section>

  <section class="pricing" id="pricing" aria-labelledby="pricing-heading">
    <div class="container">
      <h2 id="pricing-heading">Adoption Models</h2>
      <div class="section-intro">Choose the plan that fits your institution's transition phase.</div>
      <div class="card-grid">
        <article class="price-card hidden">
          <h3>Starter</h3>
          <div class="price">
            $499 <span>/month</span>
          </div>
          <p>Early-stage institutions beginning transition. Includes core curriculum & tracking tools.</p>
          <a href="#" class="btn btn-outline" role="button">Start 30-Day Trial</a>
        </article>
        <article class="price-card featured hidden" style="transition-delay: 0.1s;">
          <h3>Growth (Recommended)</h3>
          <div class="price">
            $999 <span>/month</span>
          </div>
          <p>Scaling institutions with complex needs. Includes all core features plus analytics.</p>
          <a href="#" class="btn btn-outline" role="button">Choose Growth</a>
        </article>
        <article class="price-card hidden" style="transition-delay: 0.2s;">
          <h3>Enterprise</h3>
          <div class="price">
            Custom
          </div>
          <p>Nationwide or large-scale deployments. Dedicated support, bespoke integration, and SLAs.</p>
          <a href="#" class="btn btn-outline" role="button">Contact Sales</a>
        </article>
      </div>
    </div>
  </section>

  <section id="about" aria-labelledby="about-heading">
    <div class="container">
      <h2 id="about-heading" class="hidden">About NOESIS</h2>
      <p class="hidden">
        NOESIS was founded on the belief that the traditional education system is no
        longer sufficient for the modern world. Our mission is not to improve it
        marginally, but to replace it with a system that prepares learners for life.
      </p>
      <div class="btn-group hidden">
        <a href="#" class="btn btn-outline">Read Our Full Manifesto</a>
      </div>
    </div>
  </section>

  <section class="feature-panel" id="contact" aria-labelledby="contact-heading">
    <div class="container" style="text-align:center;">
      <h2 id="contact-heading" class="hidden">Get in Touch</h2>
      <p class="hidden">Talk to our team and follow our transition journey.</p>
      <div class="btn-group hidden">
        <a class="btn btn-primary" href="mailto:info@noesis.tech">Email Us</a>
        <a class="btn btn-outline"
          href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">
          Visit Instagram
        </a>
      </div>
    </div>
  </section>
</main>

<footer class="main-footer">
  <div class="container footer-content">
    
    <div class="footer-col">
      <a href="#platform" class="logo" role="button" style="display:block; margin-bottom:12px; font-size:1.8rem;">NOESIS</a>
      <p>Education Technology Startup</p>
      <p class="footer-copy">© 2025 NOESIS. All rights reserved.</p>
    </div>

    <div class="footer-col">
      <strong>Platform</strong>
      <a href="#platform">Overview</a>
      <a href="#solutions">Solutions</a>
      <a href="#pricing">Pricing</a>
    </div>

    <div class="footer-col">
      <strong>Company</strong>
      <a href="#">Careers</a>
      <a href="#about">About Us</a>
      <a href="#">Legal</a>
    </div>

    <div class="footer-col">
      <strong>Connect</strong>
      <a href="https://www.instagram.com/noesis_socials" target="_blank" rel="noopener noreferrer">Instagram</a>
      <a href="mailto:info@noesis.tech">Email Support</a>
      <a href="#">LinkedIn</a>
    </div>
    
  </div>
</footer>

<script>
// --- JS Enhancements: Scroll Observation, Counter Animation, A11y ---

// 1. SCROLLTOSECTION (A11y Refinement)
function scrollToSection(id){
  const element = document.getElementById(id);
  if(element){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    
    window.scrollTo({
      top: element.offsetTop - headerHeight,
      behavior: 'smooth'
    });
    const prevExploredCard = document.querySelector('.card.is-explored');
    if (prevExploredCard) {
      prevExploredCard.classList.remove('is-explored');
      prevExploredCard.style.cssText = ''; 
    }
  }
}

// 2. EXPLORE SYSTEM ANIMATION
function exploreSystem() {
  const firstCard = document.querySelector('.feature-panel .card:first-child');
  if(firstCard){
    const headerHeight = document.querySelector('.main-header').offsetHeight || 80;
    window.scrollTo({
      top: firstCard.offsetTop - headerHeight - 40,
      behavior: 'smooth'
    });

    firstCard.classList.add('is-explored');
    
    setTimeout(() => {
      firstCard.classList.remove('is-explored');
    }, 1200);
  }
}

// CSS for the exploration effect (Inlined for simplicity, but best practice is external CSS)
const exploreCardStyle = document.createElement('style');
exploreCardStyle.innerHTML = `
.card.is-explored {
    transition: transform 0.5s, box-shadow 0.5s, border-
