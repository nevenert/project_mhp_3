<script setup>
import AppNavbar from './components/AppNavbar.vue'
import HomeHero from './components/HomeHero.vue'
import HomeAbout from './components/HomeAbout.vue'
import AnimalsSection from './components/AnimalsSection.vue'
import AppFooter from './components/AppFooter.vue'
</script>

<template>
  <div class="d-flex flex-column min-vh-100">
    <AppNavbar />
    <main>
      <HomeHero />
      <HomeAbout />
      <AnimalsSection />
      <AppFooter />
    </main>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

section[id],
footer[id] {
  scroll-margin-top: 4.5rem;
}
</style>
