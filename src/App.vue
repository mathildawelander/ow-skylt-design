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
    <HeroSection />
    <ProjectsSection />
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
html { scroll-behavior: smooth; }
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

.page { width: min(1120px, calc(100% - 48px)); margin: 0 auto; padding: 28px 0 56px; }

.hero {
  background: var(--clay);
  border-radius: 18px;
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 36px;
  align-items: center;
  padding: 52px 48px;
}

.hero h1, .products h2, .about h2, .contact-band h2 {
  font-weight: 500;
  letter-spacing: -0.03em;
  margin: 0;
}

.hero h1 { font-size: clamp(40px, 4.6vw, 58px); line-height: 1.08; max-width: 11ch; }
.hero-intro { font-size: 18px; line-height: 1.4; margin: 18px 0 28px; }

.btn {
  display: inline-flex;
  background: var(--ink);
  color: #fff;
  border-radius: 6px;
  padding: 12px 18px;
  font-size: 15px;
  transition: background 0.2s ease;
}
.btn:hover { background: var(--detail); }

.hero-image { border-radius: 12px; overflow: hidden; height: 320px; }
.hero-image img, .about-image img, .product-card img { width: 100%; height: 100%; object-fit: cover; }

.products { margin-top: 72px; }
.products h2 { font-size: clamp(32px, 4vw, 42px); margin-bottom: 22px; }
.product-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
.product-card img { aspect-ratio: 1.15 / 1; height: auto; border-radius: 10px; background: var(--clay); }
.product-card h3 { font-size: 15px; font-weight: 500; margin: 12px 0 0; }

.about { display: grid; grid-template-columns: 0.85fr 1.15fr; gap: 48px; align-items: center; margin-top: 80px; }
.about-image { border-radius: 12px; overflow: hidden; }
.about-image img { aspect-ratio: 1 / 1; height: auto; }
.about h2 { font-size: clamp(34px, 4vw, 46px); }
.about-text { font-size: 16px; line-height: 1.55; margin: 16px 0 0; max-width: 62ch; }

.contact-band { margin-top: 72px; background: var(--ink); color: #fff; border-radius: 16px; padding: 36px 40px; }
.contact-band h2 { font-size: clamp(28px, 3.5vw, 40px); line-height: 1.15; max-width: 18ch; }
.contact-steps { margin: 14px 0 0; color: rgba(255, 255, 255, 0.75); font-size: 15px; }
.contact-mail { display: inline-block; margin-top: 18px; border-bottom: 1px solid rgba(255, 255, 255, 0.45); padding-bottom: 2px; }

.site-footer {
  width: min(1120px, calc(100% - 48px));
  margin: 0 auto;
  padding: 8px 0 28px;
  display: flex;
  justify-content: space-between;
  gap: 16px;
  color: var(--muted);
  font-size: 13px;
}
.site-footer a:hover { color: var(--detail); }

@media (max-width: 800px) {
  .site-header { padding: 14px 20px; }
  .menu-toggle { display: block; z-index: 3; }
  .main-nav {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: var(--ink);
    padding: 8px 20px 22px;
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  .main-nav.is-open { display: flex; }
  .page { width: min(1120px, calc(100% - 32px)); padding-top: 16px; }
  .hero { grid-template-columns: 1fr; padding: 28px 22px; gap: 24px; }
  .hero h1 { max-width: none; }
  .hero-image { height: 220px; }
  .product-grid { grid-template-columns: 1fr 1fr; gap: 14px; }
  .about { grid-template-columns: 1fr; gap: 24px; margin-top: 56px; }
  .contact-band { padding: 28px 22px; }
  .site-footer { width: min(1120px, calc(100% - 32px)); flex-wrap: wrap; }
}
</style>
