<template>
  <aside class="fixed left-0 top-0 h-screen w-64 bg-surface border-r border-white/10 flex flex-col py-8 px-6 z-40">
    <div class="mb-12">
      <h1 class="text-headline-md font-bold text-primary">Alex Rivers</h1>
      <p class="text-label-sm text-on-surface-variant">Product Designer</p>
    </div>
    
    <nav class="flex-1 space-y-6">
      <a v-for="item in menuItems" :key="item.label" :href="item.link" 
         class="flex items-center gap-4 text-on-surface-variant hover:text-primary transition-colors group">
        <span class="material-icons text-xl group-hover:scale-110 transition-transform">{{ item.icon }}</span>
        <span class="font-medium uppercase tracking-widest text-xs">{{ item.label }}</span>
      </a>
    </nav>

    <a href="#contact" class="mt-auto bg-primary text-surface py-3 px-4 rounded-apex font-bold text-center text-sm hover:opacity-90 transition-opacity">
      Contact Me
    </a>
  </aside>
</template>

<script setup>
const menuItems = [
  { label: 'Home', icon: 'home', link: '#home' },
  { label: 'Experience', icon: 'work', link: '#experience' },
  { label: 'Projects', icon: 'rocket_launch', link: '#projects' },
  { label: 'Contact', icon: 'mail', link: '#contact' }
]
</script>