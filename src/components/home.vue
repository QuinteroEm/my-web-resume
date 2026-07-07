<template>
  <!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Projects | Glacier.vue Portfolio</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
      tailwind.config = {
        darkMode: "class",
        theme: {
          extend: {
            "colors": {
                    "on-tertiary-container": "#e8d0ff",
                    "surface-bright": "#1a2438",
                    "secondary": "#88b4cc",
                    "surface-container-high": "#1a2438",
                    "tertiary-container": "#3d2060",
                    "primary": "#7dd3fc",
                    "on-background": "#e0e8f0",
                    "on-primary": "#001f2e",
                    "surface-container-lowest": "#0a0e1a",
                    "surface": "#0f1524",
                    "tertiary": "#c8a0f0",
                    "on-secondary": "#001f2e",
                    "on-error-container": "#ffb3b3",
                    "on-secondary-container": "#c0d8e8",
                    "on-tertiary": "#1a002e",
                    "inverse-primary": "#0a4c6e",
                    "on-tertiary-fixed-variant": "#4d2a73",
                    "outline-variant": "#2a3a48",
                    "surface-variant": "#1a2438",
                    "surface-container": "#141c2e",
                    "on-primary-fixed-variant": "#004d73",
                    "secondary-container": "#1a3a4e",
                    "surface-tint": "#7dd3fc",
                    "surface-dim": "#0f1524",
                    "on-error": "#1a0000",
                    "on-tertiary-fixed": "#1a002e",
                    "on-primary-fixed": "#001f2e",
                    "outline": "#4a6070",
                    "on-surface-variant": "#a0b4c4",
                    "on-secondary-fixed": "#0d1f2b",
                    "on-surface": "#e0e8f0",
                    "error-container": "#3d1414",
                    "primary-fixed": "#c8eaff",
                    "on-primary-container": "#c8eaff",
                    "inverse-on-surface": "#0a0e1a",
                    "inverse-surface": "#e0e8f0",
                    "tertiary-fixed": "#e8d0ff",
                    "error": "#ff6b6b",
                    "secondary-fixed": "#c0d8e8",
                    "on-secondary-fixed-variant": "#2a4a5e",
                    "primary-fixed-dim": "#7dd3fc",
                    "surface-container-highest": "#202c42",
                    "secondary-fixed-dim": "#88b4cc",
                    "tertiary-fixed-dim": "#c8a0f0",
                    "surface-container-low": "#111828",
                    "primary-container": "#0e4d6e",
                    "background": "#0a0e1a"
            },
            "borderRadius": {
                    "DEFAULT": "0.5rem",
                    "lg": "1rem",
                    "xl": "1.5rem",
                    "full": "9999px"
            },
            "fontFamily": {
                    "headline": ["Inter"],
                    "display": ["Inter"],
                    "body": ["Inter"],
                    "label": ["Inter"]
            }
          },
        },
      }
    </script>
<style>
        body {
            background-color: #0a0e1a;
            color: #e0e8f0;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }
        .glass-card {
            background: rgba(15, 21, 36, 0.6);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(125, 211, 252, 0.1);
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .glass-card:hover {
            background: rgba(15, 21, 36, 0.75);
            backdrop-filter: blur(24px);
            border: 1px solid rgba(125, 211, 252, 0.3);
            transform: translateY(-8px);
            box-shadow: 0 0 40px rgba(125, 211, 252, 0.1);
        }
        .text-glow {
            text-shadow: 0 0 15px rgba(125, 211, 252, 0.4);
        }
        .mask-radial {
            mask-image: radial-gradient(circle at center, black, transparent 80%);
        }
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">
<!-- Top Navigation Bar -->
<header class="fixed top-0 w-full z-50 bg-surface/60 dark:bg-surface/60 backdrop-blur-xl border-b border-primary/10 shadow-[0_0_30px_rgba(125,211,252,0.05)]">
<nav class="flex justify-between items-center px-8 h-16 max-w-7xl mx-auto">
<div class="text-xl font-headline font-semibold tracking-tight text-primary">Glacier.vue</div>
<div class="hidden md:flex items-center gap-8 font-body text-on-surface">
<a class="text-on-surface-variant hover:text-on-surface transition-colors hover:bg-primary/5 px-3 py-1 rounded" href="#">Home</a>
<a class="text-primary border-b-2 border-primary pb-1 font-medium" href="#">Projects</a>
<a class="text-on-surface-variant hover:text-on-surface transition-colors hover:bg-primary/5 px-3 py-1 rounded" href="#">Experience</a>
<a class="text-on-surface-variant hover:text-on-surface transition-colors hover:bg-primary/5 px-3 py-1 rounded" href="#">Contact</a>
</div>
<div class="flex items-center gap-4">
<button class="p-2 rounded-full hover:bg-primary/5 transition-all duration-300 active:scale-95 text-primary">
<span class="material-symbols-outlined">dark_mode</span>
</button>
</div>
</nav>
</header>
<!-- Main Content -->
<main class="flex-grow pt-32 pb-20 px-6 max-w-7xl mx-auto w-full relative">
<!-- Background Atmospheric Element -->
<div class="absolute top-0 left-1/2 -translate-x-1/2 w-full h-[500px] -z-10 pointer-events-none overflow-hidden">

</div>
<!-- Section Header -->
<div class="mb-16 text-center md:text-left">
<h1 class="text-4xl md:text-6xl font-headline font-extrabold tracking-tight mb-4 bg-gradient-to-r from-primary to-tertiary bg-clip-text text-transparent">
                Featured Projects
            </h1>
<p class="text-on-surface-variant max-w-2xl text-lg">
                A curated selection of my work exploring the intersection of modern Vue architectures, high-performance animations, and glassmorphic UI design.
            </p>
</div>
<!-- Projects Grid (Asymmetric Bento-like Layout) -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
<!-- Project Card 1: Large Featured -->
<div class="lg:col-span-2 group">
<div class="glass-card h-full rounded-xl overflow-hidden flex flex-col md:flex-row">
<div class="md:w-3/5 h-64 md:h-full overflow-hidden border-b md:border-b-0 md:border-r border-primary/10">
<img class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" data-alt="A futuristic dashboard interface for a space exploration platform. The UI features semi-transparent windows with glowing ice-blue data visualizations, ethereal typography, and a dark navy background with subtle nebula effects. The composition uses high-end glassmorphism with soft blurs and sharp luminous borders, reflecting a premium technical aesthetic." src="https://lh3.googleusercontent.com/aida-public/AB6AXuBiH2HH532tyi2XD9Mh5rPwJChxW1wbXc-zEmogINOqPuGSS9a25zc7Gd0dZ-hOx-WWNl5Rj71QI26V2n8DM1fqiD8b2wqUDxUYx9cc1ZOHKrP7jWPVG8588B-qKbqdu4KdjGGLcov1hzHDYypZP7wkWLgW4s5a5qNUT6bbaoUOu_uPO7Mq5oTlvqHmeKiNICEtA-kN8ALW55jSdEd81aJ62kkHS4YJD0SFckyAVwVZv5wiWM6wZ64M06NwbF7Ze4n51Qe9bSj986M"/>
</div>
<div class="md:w-2/5 p-8 flex flex-col justify-between">
<div>
<div class="flex flex-wrap gap-2 mb-4">
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-primary/10 text-primary border border-primary/20">Vue 3</span>
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-tertiary/10 text-tertiary border border-tertiary/20">Pinia</span>
</div>
<h3 class="text-2xl font-headline font-bold text-on-surface mb-3 group-hover:text-primary transition-colors">Astraeus Dashboard</h3>
<p class="text-on-surface-variant text-sm leading-relaxed mb-6">
                                A real-time data visualization platform for deep-space telemetry, featuring custom WebGL shaders and complex state management optimized for 60fps performance.
                            </p>
</div>
<div class="flex items-center gap-4 pt-4 border-t border-primary/5">
<a class="flex items-center gap-2 text-primary hover:text-primary-fixed transition-colors font-medium" href="#">
<span class="material-symbols-outlined text-sm">link</span>
                                Live Demo
                            </a>
<a class="flex items-center gap-2 text-on-surface-variant hover:text-on-surface transition-colors font-medium" href="#">
<span class="material-symbols-outlined text-sm">code</span>
                                GitHub
                            </a>
</div>
</div>
</div>
</div>
<!-- Project Card 2 -->
<div class="group">
<div class="glass-card h-full rounded-xl overflow-hidden flex flex-col">
<div class="h-48 overflow-hidden border-b border-primary/10">
<img class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" data-alt="A minimalist e-commerce checkout experience featuring high-end fashion photography. The interface is clean, utilizing a deep navy-black color scheme with frosted glass overlays for product cards. Soft lavender accents highlight the interactive buttons, and the overall mood is sophisticated and ethereal, consistent with a luxury brand identity." src="https://lh3.googleusercontent.com/aida-public/AB6AXuCJ0_Nui0vI78rn5JrCHcJ_2eiCqRWoQTdUXIKkP1c91jrS9B_kONhfwe2IGCleaK20TaZVhCP1yFT7YdQZQGjsPz6erdbIAbLkeTwaGwRwGH0VadVLlyCbySUaZDgPeTLUGIQtFBdpVH1k4bRUNOw9xGcick5gL1PzwoY0JAMp4x5jUfDRjbkJa7L2BiOoi4oggM8llAvyTNlhqJYyouJd1rEFOuscGT6ZBRw8SDD4ZAhNZD7sFEbYRE1viPzKPcA2eNHpGIKctvA"/>
</div>
<div class="p-6 flex flex-col h-full justify-between">
<div>
<div class="flex flex-wrap gap-2 mb-4">
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-secondary/10 text-secondary border border-secondary/20">Nuxt 3</span>
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-on-tertiary-container/10 text-on-tertiary-container border border-on-tertiary-container/20">Tailwind</span>
</div>
<h3 class="text-xl font-headline font-bold text-on-surface mb-2 group-hover:text-primary transition-colors">Velvet Commerce</h3>
<p class="text-on-surface-variant text-sm leading-relaxed mb-4">
                                High-conversion retail experience built with server-side rendering and atomic CSS architectures.
                            </p>
</div>
<div class="flex items-center gap-4 pt-4 border-t border-primary/5 mt-auto">
<a class="flex items-center gap-2 text-primary hover:text-primary-fixed transition-colors font-medium text-sm" href="#">
<span class="material-symbols-outlined text-sm">link</span>
                                Demo
                            </a>
<a class="flex items-center gap-2 text-on-surface-variant hover:text-on-surface transition-colors font-medium text-sm" href="#">
<span class="material-symbols-outlined text-sm">code</span>
                                Code
                            </a>
</div>
</div>
</div>
</div>
<!-- Project Card 3 -->
<div class="group">
<div class="glass-card h-full rounded-xl overflow-hidden flex flex-col">
<div class="h-48 overflow-hidden border-b border-primary/10">
<img class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" data-alt="An abstract visualization of a neural network being rendered in a digital 3D space. Thin luminous blue lines connect glowing nodes against a dark, atmospheric background. The scene is rendered with heavy depth-of-field effects and soft glows, suggesting complex artificial intelligence and modern computational power, using ice-blue and lavender accents." src="https://lh3.googleusercontent.com/aida-public/AB6AXuCnWV7-BvDqWarczo7okbX02cbrxd43r0iveWQG0tKDq9zBAKtjYBzLppSSW1I2YTBxjFQMZb7v9Q6yjeIC7Na4wz713H127lnvYvxVWzvk1_ZLONTUUpimvZ3KmG5P0-3u216uWEUd-ng9U_CdK2w8umiAGP3-plZQVT3TyDotKuTa95RbuRfAEM_ia2RJcyNH0Vq71BWg-0yePkHelX0GonKwmmfKMKgZHJrq31VCd0ffTb7-UikzHiiJICnT5bKfjc6MvsnYWYo"/>
</div>
<div class="p-6 flex flex-col h-full justify-between">
<div>
<div class="flex flex-wrap gap-2 mb-4">
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-primary/10 text-primary border border-primary/20">Three.js</span>
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-tertiary/10 text-tertiary border border-tertiary/20">Vite</span>
</div>
<h3 class="text-xl font-headline font-bold text-on-surface mb-2 group-hover:text-primary transition-colors">Neural Mesh</h3>
<p class="text-on-surface-variant text-sm leading-relaxed mb-4">
                                Interactive 3D visualization of graph-based neural networks using Three.js and custom GLSL shaders.
                            </p>
</div>
<div class="flex items-center gap-4 pt-4 border-t border-primary/5 mt-auto">
<a class="flex items-center gap-2 text-primary hover:text-primary-fixed transition-colors font-medium text-sm" href="#">
<span class="material-symbols-outlined text-sm">link</span>
                                Demo
                            </a>
<a class="flex items-center gap-2 text-on-surface-variant hover:text-on-surface transition-colors font-medium text-sm" href="#">
<span class="material-symbols-outlined text-sm">code</span>
                                Code
                            </a>
</div>
</div>
</div>
</div>
<!-- Project Card 4: Detailed Small -->
<div class="lg:col-span-2 group">
<div class="glass-card h-full rounded-xl overflow-hidden flex flex-col md:flex-row-reverse">
<div class="md:w-3/5 h-64 md:h-full overflow-hidden border-b md:border-b-0 md:border-l border-primary/10">
<img class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" data-alt="A sleek dark-mode mobile app interface for a music production suite. The screen shows stylized waveforms in vibrant ice-blue, various slider controls with glass textures, and a minimalist transport bar. The lighting is low-key, focused on the glowing elements, creating a professional and immersive creative environment for digital musicians." src="https://lh3.googleusercontent.com/aida-public/AB6AXuBl0uOMpgfYZCJVzD6D--appmezU5IDGdD8yZZwjOZkmquOYQHyyov2yJeMbFfvX3E9zqaYPqLf8g50lt1XgEXVwffpM-u5G1x766OTXaoEWvzPsNeTtD7bPeWN6FoY1Qk90MqgIx6M9LFY7XOAXqnLCasCsWaW5XSrUZvoiSQCNxxueAbzNuHeqxMPcPvrzfDSSfJcp1rIgSs15s_GaG2z_o2p_qzjIZKApSPtxnwY6YVXURq4OY_3a1uX9Ii9q7r73TjAjRgVKQI"/>
</div>
<div class="md:w-2/5 p-8 flex flex-col justify-between">
<div>
<div class="flex flex-wrap gap-2 mb-4">
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-primary/10 text-primary border border-primary/20">Vue 3</span>
<span class="text-[10px] uppercase tracking-widest font-bold px-2 py-1 rounded bg-on-secondary-container/10 text-on-secondary-container border border-on-secondary-container/20">Web Audio</span>
</div>
<h3 class="text-2xl font-headline font-bold text-on-surface mb-3 group-hover:text-primary transition-colors">Frost DAW</h3>
<p class="text-on-surface-variant text-sm leading-relaxed mb-6">
                                A browser-based Digital Audio Workstation utilizing the Web Audio API for low-latency signal processing and synthesis.
                            </p>
</div>
<div class="flex items-center gap-4 pt-4 border-t border-primary/5">
<a class="flex items-center gap-2 text-primary hover:text-primary-fixed transition-colors font-medium" href="#">
<span class="material-symbols-outlined text-sm">link</span>
                                Live Demo
                            </a>
<a class="flex items-center gap-2 text-on-surface-variant hover:text-on-surface transition-colors font-medium" href="#">
<span class="material-symbols-outlined text-sm">code</span>
                                GitHub
                            </a>
</div>
</div>
</div>
</div>
</div>
<!-- Action Button -->
<div class="mt-20 flex justify-center">
<button class="px-8 py-4 glass-card rounded-full flex items-center gap-3 font-headline font-bold text-primary hover:scale-105 active:scale-95 transition-all">
                View All Repositories
                <span class="material-symbols-outlined">arrow_forward</span>
</button>
</div>
</main>
<!-- Footer -->
<footer class="w-full py-8 mt-auto bg-surface-container/60 dark:bg-surface-container/60 backdrop-blur-lg border-t border-primary/10">
<div class="flex flex-col md:flex-row justify-between items-center px-8 max-w-7xl mx-auto">
<div class="mb-4 md:mb-0">
<span class="text-lg font-headline font-bold text-on-surface">Glacier.vue</span>
<p class="font-body text-sm text-on-surface-variant mt-1">© 2024 Glacier Developer. Built with Vue.js.</p>
</div>
<div class="flex items-center gap-8">
<a class="font-body text-sm text-on-surface-variant hover:text-primary transition-colors opacity-80 hover:opacity-100" href="#">GitHub</a>
<a class="font-body text-sm text-on-surface-variant hover:text-primary transition-colors opacity-80 hover:opacity-100" href="#">LinkedIn</a>
<a class="font-body text-sm text-on-surface-variant hover:text-primary transition-colors opacity-80 hover:opacity-100" href="#">Twitter</a>
</div>
</div>
</footer>
<script>
        // Micro-interactions for glass cards
        document.querySelectorAll('.glass-card').forEach(card => {
            card.addEventListener('mousemove', e => {
                const rect = card.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;
                
                card.style.setProperty('--mouse-x', `${x}px`);
                card.style.setProperty('--mouse-y', `${y}px`);
                
                // Optional: subtle tilt effect
                const centerX = rect.width / 2;
                const centerY = rect.height / 2;
                const rotateX = (y - centerY) / 20;
                const rotateY = (centerX - x) / 20;
                
                // card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) translateY(-8px)`;
            });
            
            card.addEventListener('mouseleave', () => {
                // card.style.transform = 'perspective(1000px) rotateX(0deg) rotateY(0deg) translateY(0px)';
            });
        });
    </script>
</body></html>
</template>