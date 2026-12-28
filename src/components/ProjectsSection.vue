<script setup lang="ts">
const products = [
  { title: 'Personliga skyltar', image: '/skylt.jpg', alt: 'Rund träskylt med bi och texten Honung' },
  { title: 'Tavlor', image: '/tavla.jpg', alt: 'Trätavla med ett landskap i olika träslag' },
  { title: 'Tangram', image: '/tangram.jpg', alt: 'Tangrampussel i ek' },
  { title: 'Nyckelringar', image: '/nyckelring.jpg', alt: 'Graverade nyckelringar i trä' },
]
</script>

<template>
  <section id="projekt" class="products">
    <h2>Inspiration &amp; produkter</h2>
    <div class="product-grid">
      <article v-for="product in products" :key="product.title" class="product-card">
        <img :src="product.image" :alt="product.alt" loading="lazy" />
        <h3>{{ product.title }}</h3>
      </article>
    </div>
  </section>
</template>
