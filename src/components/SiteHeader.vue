<template>
  <header class="site-header">
    <a class="wordmark" href="#hem" aria-label="Till startsidan" @click="closeMenu">
      <span class="wordmark-name">O.W Skylt &amp; Design</span>
      <span class="wordmark-tag">Idéer som tar form</span>
    </a>
    <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="Öppna meny" @click="menuOpen = !menuOpen">
      <span></span><span></span>
    </button>
    <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Huvudmeny">
      <a href="#hem" @click="closeMenu">Hem</a>
      <a href="#projekt" @click="closeMenu">Produkter</a>
      <a href="#om-mig" @click="closeMenu">Om mig</a>
      <a href="#kontakt" @click="closeMenu">Kontakt</a>
    </nav>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue'
const menuOpen = ref(false)
const closeMenu = () => { menuOpen.value = false }
</script>
