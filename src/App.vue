<script setup>
import SideNav from './components/sidenav.vue'
import Projects from './components/projects.vue'
</script>

<template>
  <div class="bg-surface text-on-surface min-h-screen font-jakarta">
    <!-- Barra Lateral -->
    <SideNav />

    <!-- Contenedor Principal (con margen izquierdo para la SideNav) -->
    <main class="ml-64">
      <HeroSection />
      <Experience />
      <Projects />
      <Contact />
      
      <!-- Footer -->
      <footer class="py-12 px-12 border-t border-white/10 text-center md:text-left flex justify-between items-center">
        <p class="text-on-surface-variant">© 2024 Alex Rivers</p>
        <div class="flex gap-6">
          <a href="#" class="hover:text-primary transition-colors">LinkedIn</a>
          <a href="#" class="hover:text-primary transition-colors">GitHub</a>
        </div>
      </footer>
    </main>
  </div>
</template>

