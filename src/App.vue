<script setup lang="ts">
import AboutSection from './components/AboutSection.vue'
import ContactSection from './components/ContactSection.vue'
import HeroSection from './components/HeroSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import SiteFooter from './components/SiteFooter.vue'
import SiteHeader from './components/SiteHeader.vue'
</script>

<template>
  <SiteHeader />
  <main class="page">
    <section id="hem" class="landing-fullpage">
      <HeroSection />
      <ProjectsSection />
    </section>
    <AboutSection />
    <ContactSection />
  </main>
  <SiteFooter />
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Playfair+Display:ital,wght@0,500;1,500&display=swap');

:root {
  --ink: #1B2E24;
  --paper: #F8F6F1;
  --clay: #EADFCF;
  --detail: #4B2E1F;
  --muted: #6B5E52;
  font-family: 'DM Sans', sans-serif;
  color: var(--ink);
  background: var(--paper);
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; scroll-snap-type: y proximity; }
body { margin: 0; background: var(--paper); }
a { color: inherit; text-decoration: none; }
img { display: block; max-width: 100%; }

.site-header {
  min-height: 84px;
  padding: 16px 6vw;
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: 5;
  background: var(--ink);
  color: #fff;
}
.wordmark { display: flex; flex-direction: column; gap: 2px; }
.wordmark-name { font-family: 'Playfair Display', serif; font-size: 22px; font-weight: 500; line-height: 1.1; }
.wordmark-tag { font-family: 'Playfair Display', serif; font-style: italic; font-size: 14px; font-weight: 500; color: rgba(255, 255, 255, 0.78); }
.main-nav { display: flex; gap: 32px; align-items: center; font-size: 15px; }
.main-nav a { transition: color 0.2s ease; }
.main-nav a:hover { color: var(--clay); }
.menu-toggle { display: none; background: none; border: 0; padding: 12px 0; width: 28px; }
.menu-toggle span { display: block; border-top: 1px solid #fff; margin: 6px 0; }

.page { width: 100%; margin: 0; padding: 0; }
.landing-fullpage, .about, .contact-band {
  min-height: calc(100svh - 84px);
  scroll-margin-top: 84px;
  scroll-snap-align: start;
}
.landing-fullpage {
  padding: 30px 6vw 40px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 28px;
}
.hero {
  background: var(--clay);
  border-radius: 18px;
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 36px;
  align-items: center;
  padding: 36px 42px;
}
.hero h1, .products h2, .about h2, .contact-band h2 { font-weight: 500; letter-spacing: -0.03em; margin: 0; }
.hero h1 { font-size: clamp(40px, 4.6vw, 58px); line-height: 1.08; max-width: 11ch; }
.hero-intro { font-size: 18px; line-height: 1.4; margin: 18px 0 28px; }
.btn { display: inline-flex; background: var(--ink); color: #fff; border-radius: 6px; padding: 12px 18px; font-size: 15px; transition: background 0.2s ease; }
.btn:hover { background: var(--detail); }
.hero-image { border-radius: 12px; overflow: hidden; height: clamp(210px, 31vh, 320px); }
.hero-image img, .about-image img, .product-card img { width: 100%; height: 100%; object-fit: cover; }
.products { margin: 0; }
.products h2 { font-size: clamp(28px, 3.2vw, 38px); margin-bottom: 16px; }
.product-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
.product-card img { aspect-ratio: 1.35 / 1; height: auto; border-radius: 10px; background: var(--clay); }
.product-card h3 { font-size: 15px; font-weight: 500; margin: 10px 0 0; }

.about {
  display: grid;
  grid-template-columns: minmax(280px, 0.85fr) 1.15fr;
  gap: 7vw;
  align-items: center;
  padding: 7vh 10vw;
  margin: 0;
}
.about-image { border-radius: 12px; overflow: hidden; max-height: 72vh; }
.about-image img { aspect-ratio: 1 / 1; height: 100%; }
.about h2 { font-size: clamp(38px, 5vw, 60px); }
.about-text { font-size: 17px; line-height: 1.65; margin: 18px 0 0; max-width: 62ch; }

.contact-band {
  margin: 0;
  background: var(--ink);
  color: #fff;
  border-radius: 0;
  padding: 10vh 10vw;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
}
.contact-band h2 { font-size: clamp(38px, 6vw, 72px); line-height: 1.08; max-width: 13ch; }
.contact-steps { margin: 24px 0 0; color: rgba(255, 255, 255, 0.75); font-size: 16px; }
.contact-mail { display: inline-block; margin-top: 24px; border-bottom: 1px solid rgba(255, 255, 255, 0.45); padding-bottom: 4px; font-size: 18px; }
.site-footer { width: 100%; padding: 20px 6vw 28px; display: flex; justify-content: space-between; gap: 16px; color: var(--muted); font-size: 13px; }
.site-footer a:hover { color: var(--detail); }

@media (max-width: 800px) {
  .site-header { padding: 14px 20px; }
  .menu-toggle { display: block; z-index: 3; }
  .main-nav { display: none; position: absolute; top: 100%; left: 0; right: 0; background: var(--ink); padding: 8px 20px 22px; flex-direction: column; align-items: flex-start; gap: 16px; }
  .main-nav.is-open { display: flex; }
  .landing-fullpage, .about, .contact-band { min-height: calc(100svh - 72px); scroll-margin-top: 72px; }
  .landing-fullpage { padding: 20px 16px 28px; gap: 20px; }
  .hero { grid-template-columns: 1fr; padding: 24px 20px; gap: 18px; }
  .hero h1 { max-width: none; font-size: clamp(36px, 10vw, 48px); }
  .hero-intro { margin: 12px 0 18px; }
  .hero-image { height: clamp(150px, 22vh, 220px); }
  .products h2 { margin-bottom: 12px; }
  .product-grid { grid-template-columns: 1fr 1fr; gap: 12px; }
  .product-card img { aspect-ratio: 1.5 / 1; }
  .product-card h3 { margin-top: 7px; font-size: 14px; }
  .about { grid-template-columns: 1fr; gap: 22px; padding: 32px 20px; }
  .about-image { max-height: 36vh; }
  .about-image img { aspect-ratio: 1.5 / 1; }
  .about-text { font-size: 15px; line-height: 1.5; margin-top: 12px; }
  .contact-band { padding: 48px 24px; }
  .contact-steps { line-height: 1.6; }
  .site-footer { padding: 18px 20px 24px; flex-wrap: wrap; }
}

@media (max-height: 760px) and (min-width: 801px) {
  .landing-fullpage { padding-top: 20px; padding-bottom: 24px; gap: 18px; }
  .hero { padding-top: 24px; padding-bottom: 24px; }
  .hero-image { height: 240px; }
}
</style>
