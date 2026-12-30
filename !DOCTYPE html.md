<!DOCTYPE html>

<html lang="es-CL" class="scroll-smooth">

<head>

&#x20; <meta charset="UTF-8" />

&#x20; <meta name="viewport" content="width=device-width, initial-scale=1.0" />

&#x20; <title>FIORITURA · Estudio Botánico — Alta Floristería Santiago</title>



&#x20; <!-- Tailwind CSS -->

&#x20; <script src="https://cdn.tailwindcss.com"></script>



&#x20; <!-- Google Fonts: High-Contrast Serif (Cormorant Garamond) + Crisp Wide-Tracked Sans (Inter) -->

&#x20; <link rel="preconnect" href="https://fonts.googleapis.com">

&#x20; <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

&#x20; <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400\\\&family=Inter:wght@300;400;500;600\\\&display=swap" rel="stylesheet">



&#x20; <!-- Tailwind D\\\&G Luxury Palette Configuration -->

&#x20; <script>

&#x20;   tailwind.config = {

&#x20;     theme: {

&#x20;       extend: {

&#x20;         colors: {

&#x20;           purewhite: '#FFFFFF',

&#x20;           offwhite: '#F7F7F7',

&#x20;           hairline: '#E5E5E5',

&#x20;           noir: '#000000',

&#x20;           charcoal: '#111111',

&#x20;           muted: '#666666'

&#x20;         },

&#x20;         fontFamily: {

&#x20;           serif: \['"Cormorant Garamond"', 'Didot', 'Georgia', 'serif'],

&#x20;           sans: \['"Inter"', 'Helvetica Neue', 'Arial', 'sans-serif']

&#x20;         },

&#x20;         borderRadius: {

&#x20;           none: '0px'

&#x20;         }

&#x20;       }

&#x20;     }

&#x20;   }

&#x20; </script>



&#x20; <style>

&#x20;   /\* Strict D\&G 0px sharp luxury geometry \*/

&#x20;   \* {

&#x20;     border-radius: 0px !important;

&#x20;     box-shadow: none !important;

&#x20;   }



&#x20;   body {

&#x20;     background-color: #FFFFFF;

&#x20;     color: #000000;

&#x20;     -webkit-font-smoothing: antialiased;

&#x20;     -moz-osx-font-smoothing: grayscale;

&#x20;     overflow-x: hidden;

&#x20;   }



&#x20;   /\* Editorial Campaign Image Zoom \*/

&#x20;   .dg-zoom {

&#x20;     transition: transform 0.9s cubic-bezier(0.19, 1, 0.22, 1);

&#x20;   }

&#x20;   .group:hover .dg-zoom {

&#x20;     transform: scale(1.035);

&#x20;   }



&#x20;   /\* Underlined Filter Tabs \*/

&#x20;   .dg-tab {

&#x20;     position: relative;

&#x20;     padding-bottom: 6px;

&#x20;   }

&#x20;   .dg-tab::after {

&#x20;     content: '';

&#x20;     position: absolute;

&#x20;     left: 0;

&#x20;     bottom: 0;

&#x20;     width: 0;

&#x20;     height: 1px;

&#x20;     background-color: #000000;

&#x20;     transition: width 0.35s cubic-bezier(0.19, 1, 0.22, 1);

&#x20;   }

&#x20;   .dg-tab.active::after,

&#x20;   .dg-tab:hover::after {

&#x20;     width: 100%;

&#x20;   }



&#x20;   /\* Subtle Quick-Add Hover Reveal \*/

&#x20;   .quick-add-btn {

&#x20;     opacity: 0;

&#x20;     transform: translateY(8px);

&#x20;     transition: opacity 0.3s ease, transform 0.3s ease;

&#x20;   }

&#x20;   .product-card:hover .quick-add-btn {

&#x20;     opacity: 1;

&#x20;     transform: translateY(0);

&#x20;   }



&#x20;   /\* Slide-over drawer transitions \*/

&#x20;   .drawer-panel {

&#x20;     transition: transform 0.45s cubic-bezier(0.19, 1, 0.22, 1);

&#x20;   }



&#x20;   /\* Clean scrollbar \*/

&#x20;   ::-webkit-scrollbar {

&#x20;     width: 4px;

&#x20;     height: 4px;

&#x20;   }

&#x20;   ::-webkit-scrollbar-track {

&#x20;     background: #FFFFFF;

&#x20;   }

&#x20;   ::-webkit-scrollbar-thumb {

&#x20;     background: #CCCCCC;

&#x20;   }

&#x20; </style>

</head>

<body class="font-sans bg-purewhite text-noir selection:bg-noir selection:text-purewhite">



&#x20; <!-- ==================== 1. TOP ANNOUNCEMENT BAR (D\\\&G BLACK) ==================== -->

&#x20; <div class="w-full bg-noir text-purewhite text-\\\[9.5px] sm:text-\\\[10px] tracking-\\\[0.22em] uppercase py-2.5 px-4 text-center font-medium">

&#x20;   Despacho programado en Santiago RM \&nbsp;·\&nbsp; Pedidos bajo reserva (merma cero) \&nbsp;·\&nbsp; Envío gratis sobre $65.000

&#x20; </div>



&#x20; <!-- ==================== 2. STICKY MINIMALIST HEADER ==================== -->

&#x20; <header class="sticky top-0 z-40 w-full bg-purewhite/95 backdrop-blur-sm border-b border-hairline">

&#x20;   <div class="w-full px-4 sm:px-8 lg:px-12 h-20 grid grid-cols-3 items-center">



&#x20;     <!-- Left Navigation (Desktop) / Mobile Menu Toggle -->

&#x20;     <div class="flex items-center gap-6">

&#x20;       <button id="mobile-menu-btn" type="button" class="lg:hidden p-2 -ml-2 text-noir cursor-pointer" aria-label="Abrir menú">

&#x20;         <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.4" viewBox="0 0 24 24">

&#x20;           <path stroke-linecap="square" d="M3 6h18M3 12h18M3 18h18"/>

&#x20;         </svg>

&#x20;       </button>



&#x20;       <nav class="hidden lg:flex items-center gap-6 xl:gap-8 text-\\\[10px] uppercase tracking-\\\[0.18em] text-noir font-medium whitespace-nowrap">

&#x20;         <a href="#colecciones" class="hover:text-muted transition-colors">Colecciones</a>

&#x20;         <a href="#ramos-cajas" class="hover:text-muted transition-colors">Ramos</a>

&#x20;         <a href="#ramos-cajas" class="hover:text-muted transition-colors">Cajas \& Bases</a>

&#x20;         <a href="#universo" class="hover:text-muted transition-colors">Eventos</a>

&#x20;         <a href="#mesa-dulce" class="hover:text-muted transition-colors">Mesa Dulce</a>

&#x20;       </nav>

&#x20;     </div>



&#x20;     <!-- Centered D\\\&G Bold Serif Wordmark -->

&#x20;     <div class="flex justify-center">

&#x20;       <a href="#inicio" class="text-center leading-none select-none group">

&#x20;         <span class="block font-serif text-\\\[26px] sm:text-\\\[32px] font-semibold tracking-\\\[0.16em] text-noir">FIORITURA</span>

&#x20;         <span class="block font-sans text-\\\[8px] sm:text-\\\[8.5px] tracking-\\\[0.38em] text-muted uppercase mt-1">Estudio Botánico</span>

&#x20;       </a>

&#x20;     </div>



&#x20;     <!-- Right Utility Icons -->

&#x20;     <div class="flex items-center justify-end gap-4 sm:gap-6 text-\\\[10px] uppercase tracking-\\\[0.18em] text-noir font-medium">

&#x20;       <button id="search-toggle-btn" type="button" class="hover:text-muted transition-colors cursor-pointer" aria-label="Buscar">

&#x20;         <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">

&#x20;           <circle cx="11" cy="11" r="7"/>

&#x20;           <path stroke-linecap="square" d="M20 20l-3.5-3.5"/>

&#x20;         </svg>

&#x20;       </button>



&#x20;       <a href="#regala-5k" class="hidden md:inline-block hover:text-muted transition-colors whitespace-nowrap">Regala $5K</a>



&#x20;       <a href="#convenios" class="hidden sm:inline-block hover:text-muted transition-colors" aria-label="Convenios B2B">

&#x20;         <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">

&#x20;           <circle cx="12" cy="8" r="4"/>

&#x20;           <path stroke-linecap="square" d="M4 20c0-4 3.6-6 8-6s8 2 8 6"/>

&#x20;         </svg>

&#x20;       </a>



&#x20;       <button id="open-cart-btn" type="button" class="inline-flex items-center gap-1.5 hover:text-muted transition-colors cursor-pointer" aria-label="Abrir bolsa de compras">

&#x20;         <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">

&#x20;           <path stroke-linecap="square" d="M5 7h14l-1.5 13h-11L5 7z"/>

&#x20;           <path stroke-linecap="square" d="M9 7V5a3 3 0 016 0v2"/>

&#x20;         </svg>

&#x20;         <span id="cart-count" class="text-\\\[10px] font-semibold">0</span>

&#x20;       </button>

&#x20;     </div>

&#x20;   </div>



&#x20;   <!-- Expandable Search Bar -->

&#x20;   <div id="search-bar" class="hidden w-full border-t border-hairline bg-purewhite px-4 sm:px-8 lg:px-12 py-4">

&#x20;     <div class="max-w-2xl mx-auto flex items-center gap-4 border-b border-noir pb-2">

&#x20;       <input

&#x20;         id="search-input"

&#x20;         type="text"

&#x20;         placeholder="BUSCAR POR FLOR, COLECCIÓN O COLOR (EJ: HORTENSIA, NOIR, ROSA)..."

&#x20;         class="flex-1 bg-transparent text-\[11px] tracking-\[0.16em] uppercase text-noir placeholder:text-muted/60 focus:outline-none"

&#x20;       />

&#x20;       <button id="search-close-btn" type="button" class="text-\\\[10px] uppercase tracking-\\\[0.18em] text-muted hover:text-noir cursor-pointer">

&#x20;         Cerrar

&#x20;       </button>

&#x20;     </div>

&#x20;   </div>

&#x20; </header>



&#x20; <!-- Mobile Navigation Drawer -->

&#x20; <div id="mobile-menu" class="fixed inset-0 z-50 hidden bg-purewhite flex flex-col justify-between p-8">

&#x20;   <div class="flex items-center justify-between border-b border-hairline pb-5">

&#x20;     <span class="font-serif text-2xl font-semibold tracking-\\\[0.16em]">FIORITURA</span>

&#x20;     <button id="mobile-menu-close" type="button" class="text-xs uppercase tracking-\\\[0.2em] cursor-pointer">Cerrar ×</button>

&#x20;   </div>

&#x20;   <nav class="flex flex-col gap-6 font-serif text-3xl font-light text-noir my-auto">

&#x20;     <a href="#colecciones" class="mobile-link">Colecciones</a>

&#x20;     <a href="#ramos-cajas" class="mobile-link">Ramos de Autor</a>

&#x20;     <a href="#noir-campaign" class="mobile-link">Noir \& Pasión</a>

&#x20;     <a href="#universo" class="mobile-link">Universo Fioritura</a>

&#x20;     <a href="#mesa-dulce" class="mobile-link">Mesa Dulce \& Salada</a>

&#x20;     <a href="#regala-5k" class="mobile-link">Regala $5.000</a>

&#x20;     <a href="#convenios" class="mobile-link">Convenios B2B</a>

&#x20;   </nav>

&#x20;   <p class="text-\\\[10px] uppercase tracking-\\\[0.2em] text-muted">Santiago, Región Metropolitana · @fioritura.cl</p>

&#x20; </div>



&#x20; <!-- ==================== 3. HERO 1: MAIN FULL-BLEED CAMPAIGN ==================== -->

&#x20; <section id="inicio" class="relative w-full h-\\\[82vh] min-h-\\\[540px] max-h-\\\[860px] bg-noir overflow-hidden group">

&#x20;   <img

&#x20;     src="https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format\&fit=crop\&w=1800\&q=85"

&#x20;     alt="Colección Cielo \& Nube — Alta Floristería Fioritura"

&#x20;     onerror="this.src='https://placehold.co/1800x900/E6EDF2/111111?text=FIORITURA+CIELO+%26+NUBE'"

&#x20;     class="w-full h-full object-cover object-center dg-zoom"

&#x20;   />

&#x20;   <!-- Luxury Subtle Bottom Gradient for Maximum Text Legibility -->

&#x20;   <div class="absolute inset-0 bg-gradient-to-t from-noir/65 via-noir/15 to-transparent"></div>



&#x20;   <div class="absolute inset-x-0 bottom-12 sm:bottom-16 px-6 text-center text-purewhite flex flex-col items-center">

&#x20;     <p class="text-\\\[10px] sm:text-\\\[11px] uppercase tracking-\\\[0.32em] font-medium mb-3">

&#x20;       Campaña Primavera · Verano

&#x20;     </p>

&#x20;     <h1 class="font-serif text-4xl sm:text-6xl lg:text-\\\[74px] font-light tracking-\\\[0.06em] uppercase leading-none">

&#x20;       Colección Cielo \&amp; Nube

&#x20;     </h1>

&#x20;     <p class="font-serif italic text-lg sm:text-xl font-light mt-3 tracking-\\\[0.04em] text-purewhite/90">

&#x20;       Alta Floristería de Autor

&#x20;     </p>

&#x20;     <div class="flex flex-col sm:flex-row items-center gap-3.5 mt-8">

&#x20;       <a href="#colecciones" class="w-56 sm:w-auto px-9 py-3.5 bg-purewhite text-noir text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold hover:bg-offwhite transition-colors border border-purewhite">

&#x20;         Explorar Colección

&#x20;       </a>

&#x20;       <a href="#universo" class="w-56 sm:w-auto px-9 py-3.5 bg-transparent text-purewhite text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold border border-purewhite hover:bg-purewhite hover:text-noir transition-colors">

&#x20;         Ver Lookbook

&#x20;       </a>

&#x20;     </div>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 4. DUAL SPLIT EDITORIAL BANNER (50/50) ==================== -->

&#x20; <section id="ramos-cajas" class="w-full grid grid-cols-1 md:grid-cols-2 border-b border-hairline">

&#x20;   <!-- Left Banner: Ramos de Autor -->

&#x20;   <div class="relative h-\\\[62vh] min-h-\\\[440px] max-h-\\\[680px] overflow-hidden group border-b md:border-b-0 md:border-r border-hairline bg-offwhite">

&#x20;     <img

&#x20;       src="https://images.unsplash.com/photo-1563241527-3004b7be0ffd?auto=format\&fit=crop\&w=1200\&q=85"

&#x20;       alt="Ramos de Autor — Tallos expuestos Estilo 1"

&#x20;       onerror="this.src='https://placehold.co/900x1000/EFECE8/111111?text=RAMOS+DE+AUTOR'"

&#x20;       class="w-full h-full object-cover object-center dg-zoom"

&#x20;     />

&#x20;     <div class="absolute inset-0 bg-gradient-to-t from-noir/60 via-transparent to-transparent"></div>

&#x20;     <div class="absolute inset-x-0 bottom-10 px-6 text-center text-purewhite">

&#x20;       <h2 class="font-serif text-3xl sm:text-4xl tracking-\\\[0.08em] uppercase font-light">Ramos de Autor</h2>

&#x20;       <p class="text-\\\[10px] uppercase tracking-\\\[0.26em] mt-2 text-purewhite/90">Tallos expuestos · Estilo 1</p>

&#x20;       <a href="#colecciones" onclick="filterFromBanner('Jardín Pastel')" class="inline-block mt-5 px-8 py-3 border border-purewhite text-purewhite text-\\\[10px] uppercase tracking-\\\[0.22em] font-medium hover:bg-purewhite hover:text-noir transition-colors">

&#x20;         Descubrir

&#x20;       </a>

&#x20;     </div>

&#x20;   </div>



&#x20;   <!-- Right Banner: Cajas Sombrerero -->

&#x20;   <div class="relative h-\\\[62vh] min-h-\\\[440px] max-h-\\\[680px] overflow-hidden group bg-offwhite">

&#x20;     <img

&#x20;       src="https://images.unsplash.com/photo-1525310072745-f49212b5ac6d?auto=format\&fit=crop\&w=1200\&q=85"

&#x20;       alt="Cajas Sombrerero — Edición Atelier"

&#x20;       onerror="this.src='https://placehold.co/900x1000/F0EAEA/111111?text=CAJAS+SOMBRERERO'"

&#x20;       class="w-full h-full object-cover object-center dg-zoom"

&#x20;     />

&#x20;     <div class="absolute inset-0 bg-gradient-to-t from-noir/60 via-transparent to-transparent"></div>

&#x20;     <div class="absolute inset-x-0 bottom-10 px-6 text-center text-purewhite">

&#x20;       <h2 class="font-serif text-3xl sm:text-4xl tracking-\\\[0.08em] uppercase font-light">Cajas Sombrerero</h2>

&#x20;       <p class="text-\\\[10px] uppercase tracking-\\\[0.26em] mt-2 text-purewhite/90">Edición Atelier</p>

&#x20;       <a href="#colecciones" onclick="filterFromBanner('Todos')" class="inline-block mt-5 px-8 py-3 border border-purewhite text-purewhite text-\\\[10px] uppercase tracking-\\\[0.22em] font-medium hover:bg-purewhite hover:text-noir transition-colors">

&#x20;         Descubrir

&#x20;       </a>

&#x20;     </div>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 5. FULL-BLEED DARK EDITORIAL (NOIR \\\& PASIÓN) ==================== -->

&#x20; <section id="noir-campaign" class="relative w-full bg-noir text-purewhite overflow-hidden">

&#x20;   <div class="w-full grid grid-cols-1 lg:grid-cols-12 min-h-\\\[560px]">

&#x20;     <!-- Dramatic Imagery -->

&#x20;     <div class="lg:col-span-7 relative min-h-\\\[380px] lg:min-h-full overflow-hidden group">

&#x20;       <img

&#x20;         src="https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format\&fit=crop\&w=1400\&q=85"

&#x20;         alt="Colección Noir \& Pasión — Rosas rojas Freedom"

&#x20;         onerror="this.src='https://placehold.co/1200x800/111111/FFFFFF?text=NOIR+%26+PASION'"

&#x20;         class="w-full h-full object-cover object-center dg-zoom opacity-90"

&#x20;       />

&#x20;       <div class="absolute inset-0 bg-gradient-to-r from-transparent to-noir/70 hidden lg:block"></div>

&#x20;     </div>



&#x20;     <!-- Stark Black Copy Block -->

&#x20;     <div class="lg:col-span-5 flex flex-col justify-center items-center lg:items-start text-center lg:text-left p-10 sm:p-16 lg:p-20 bg-noir">

&#x20;       <span class="text-\\\[10px] uppercase tracking-\\\[0.3em] text-purewhite/60 font-medium mb-4">

&#x20;         Edición Nocturna

&#x20;       </span>

&#x20;       <h2 class="font-serif text-4xl sm:text-5xl xl:text-6xl font-light tracking-\\\[0.08em] uppercase leading-tight">

&#x20;         Noir \&amp; Pasión

&#x20;       </h2>

&#x20;       <p class="text-xs sm:text-\\\[13px] text-purewhite/75 font-light leading-\\\[1.8] max-w-sm mt-5">

&#x20;         Rosas Freedom de exportación, bayas de hypericum carmesí y envoltorio negro carbón mate. Una declaración dramática y atemporal para celebraciones inolvidables.

&#x20;       </p>

&#x20;       <a href="#colecciones" onclick="filterFromBanner('Noir')" class="mt-9 px-9 py-3.5 border border-purewhite text-purewhite text-\\\[10px] uppercase tracking-\\\[0.22em] font-medium hover:bg-purewhite hover:text-noir transition-colors">

&#x20;         Comprar Noir

&#x20;       </a>

&#x20;     </div>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 6. 4-COLUMN PRODUCT GRID ('SELECCIÓN DEL ESTUDIO') ==================== -->

&#x20; <section id="colecciones" class="w-full py-20 sm:py-28 bg-purewhite border-b border-hairline">

&#x20;   <div class="max-w-\\\[1480px] mx-auto px-4 sm:px-8 lg:px-12">

&#x20;     <!-- Centered Editorial Title -->

&#x20;     <div class="text-center mb-10">

&#x20;       <p class="text-\\\[10px] uppercase tracking-\\\[0.28em] text-muted mb-2">Catálogo Online · Santiago RM</p>

&#x20;       <h2 class="font-serif text-3xl sm:text-5xl font-light tracking-\\\[0.06em] uppercase text-noir">

&#x20;         Selección del Estudio

&#x20;       </h2>

&#x20;     </div>



&#x20;     <!-- Wide-tracked Filter Tabs with Animated Black Underline -->

&#x20;     <div id="filter-tabs" class="flex items-center justify-start sm:justify-center gap-6 sm:gap-9 overflow-x-auto pb-4 mb-12 border-b border-hairline"></div>



&#x20;     <!-- 4-Column Crisp 3:4 Portrait Grid -->

&#x20;     <div id="product-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-x-4 gap-y-12 sm:gap-x-6 sm:gap-y-14"></div>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 7. 'UNIVERSO FIORITURA' / 'EN ESCENA' ==================== -->

&#x20; <section id="universo" class="w-full py-20 sm:py-28 bg-purewhite border-b border-hairline">

&#x20;   <div class="max-w-\\\[1480px] mx-auto px-4 sm:px-8 lg:px-12">

&#x20;     <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-12">

&#x20;       <div>

&#x20;         <p class="text-\\\[10px] uppercase tracking-\\\[0.28em] text-muted mb-2">Estilo de Vida \&amp; Eventos</p>

&#x20;         <h2 class="font-serif text-3xl sm:text-5xl font-light tracking-\\\[0.06em] uppercase text-noir">

&#x20;           Universo Fioritura

&#x20;         </h2>

&#x20;       </div>

&#x20;       <a href="#convenios" class="text-\\\[10px] uppercase tracking-\\\[0.2em] text-noir border-b border-noir pb-1 self-start sm:self-auto hover:text-muted hover:border-muted transition-colors">

&#x20;         Cotizar Evento

&#x20;       </a>

&#x20;     </div>



&#x20;     <!-- 3-Column Asymmetric High-Fashion Grid -->

&#x20;     <div class="grid grid-cols-1 md:grid-cols-12 gap-6">

&#x20;       <!-- Col 1: Novias \\\& Civil (Larger Focus) -->

&#x20;       <article class="md:col-span-5 group cursor-pointer" onclick="scrollToSection('convenios')">

&#x20;         <div class="aspect-\\\[3/4] w-full overflow-hidden bg-offwhite">

&#x20;           <img

&#x20;             src="https://images.unsplash.com/photo-1519225421980-715cb0215aed?auto=format\&fit=crop\&w=1000\&q=85"

&#x20;             alt="Novias \& Civil — Alta Floristería"

&#x20;             onerror="this.src='https://placehold.co/750x1000/EAEAEA/111111?text=NOVIAS+%26+CIVIL'"

&#x20;             class="w-full h-full object-cover dg-zoom"

&#x20;           />

&#x20;         </div>

&#x20;         <div class="pt-4">

&#x20;           <h3 class="text-\\\[11px] uppercase tracking-\\\[0.22em] font-semibold text-noir">Novias \&amp; Civil</h3>

&#x20;           <p class="text-xs text-muted font-light mt-1">Ramos escultóricos, botoniers y ambientación ceremonial a medida.</p>

&#x20;         </div>

&#x20;       </article>



&#x20;       <!-- Col 2: Mesas \\\& Eventos -->

&#x20;       <article class="md:col-span-4 group cursor-pointer" onclick="scrollToSection('convenios')">

&#x20;         <div class="aspect-\\\[4/5] md:aspect-\\\[3/4] w-full overflow-hidden bg-offwhite">

&#x20;           <img

&#x20;             src="https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format\&fit=crop\&w=900\&q=85"

&#x20;             alt="Mesas \& Eventos — Diseño Fioritura"

&#x20;             onerror="this.src='https://placehold.co/700x950/EAEAEA/111111?text=MESAS+%26+EVENTOS'"

&#x20;             class="w-full h-full object-cover dg-zoom"

&#x20;           />

&#x20;         </div>

&#x20;         <div class="pt-4">

&#x20;           <h3 class="text-\\\[11px] uppercase tracking-\\\[0.22em] font-semibold text-noir">Mesas \&amp; Eventos</h3>

&#x20;           <p class="text-xs text-muted font-light mt-1">Caminos botánicos y centros de mesa para cenas íntimas y nacimientos.</p>

&#x20;         </div>

&#x20;       </article>



&#x20;       <!-- Col 3: Flower Bar Móvil -->

&#x20;       <article class="md:col-span-3 group cursor-pointer" onclick="scrollToSection('convenios')">

&#x20;         <div class="aspect-\\\[4/5] md:aspect-\\\[3/4] w-full overflow-hidden bg-offwhite">

&#x20;           <img

&#x20;             src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format\&fit=crop\&w=800\&q=85"

&#x20;             alt="Flower Bar Móvil — Experiencias Corporativas"

&#x20;             onerror="this.src='https://placehold.co/600x800/EAEAEA/111111?text=FLOWER+BAR+MOVIL'"

&#x20;             class="w-full h-full object-cover dg-zoom"

&#x20;           />

&#x20;         </div>

&#x20;         <div class="pt-4">

&#x20;           <h3 class="text-\\\[11px] uppercase tracking-\\\[0.22em] font-semibold text-noir">Flower Bar Móvil</h3>

&#x20;           <p class="text-xs text-muted font-light mt-1">Estación interactiva para lanzamientos de marca y celebraciones privadas.</p>

&#x20;         </div>

&#x20;       </article>

&#x20;     </div>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 8. 'MESA DULCE \\\& SALADA' ADD-ON BAND ==================== -->

&#x20; <section id="mesa-dulce" class="w-full py-20 sm:py-28 bg-offwhite border-b border-hairline">

&#x20;   <div class="max-w-\\\[1480px] mx-auto px-4 sm:px-8 lg:px-12">

&#x20;     <div class="text-center mb-14">

&#x20;       <p class="text-\\\[10px] uppercase tracking-\\\[0.28em] text-muted mb-2">Curaduría de Alianzas</p>

&#x20;       <h2 class="font-serif text-3xl sm:text-5xl font-light tracking-\\\[0.06em] uppercase text-noir">

&#x20;         Mesa Dulce \&amp; Salada

&#x20;       </h2>

&#x20;       <p class="text-xs text-muted font-light max-w-md mx-auto mt-3 leading-relaxed">

&#x20;         Complementos elaborados bajo pedido junto a pastelerías boutique en Santiago. Todo llega en un mismo despacho.

&#x20;       </p>

&#x20;     </div>



&#x20;     <div id="addons-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 9. 'REGALA $5.000, RECIBE $5.000' BAND ==================== -->

&#x20; <section id="regala-5k" class="w-full py-20 bg-noir text-purewhite">

&#x20;   <div class="max-w-4xl mx-auto px-6 text-center space-y-6">

&#x20;     <p class="text-\\\[10px] uppercase tracking-\\\[0.3em] text-purewhite/60">Programa de Referidos</p>

&#x20;     <h2 class="font-serif text-3xl sm:text-5xl font-light tracking-\\\[0.06em] uppercase">

&#x20;       Regala $5.000, Recibe $5.000

&#x20;     </h2>

&#x20;     <p class="text-xs sm:text-\\\[13px] text-purewhite/75 font-light max-w-xl mx-auto leading-relaxed">

&#x20;       Comparte Fioritura con alguien especial. Ambos obtienen $5.000 CLP de crédito en pedidos sobre $35.000 dentro de la Región Metropolitana.

&#x20;     </p>



&#x20;     <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-center max-w-md mx-auto pt-4">

&#x20;       <input

&#x20;         id="referral-code-input"

&#x20;         type="text"

&#x20;         value="FIORITURA5K"

&#x20;         readonly

&#x20;         aria-label="Código de referido"

&#x20;         class="flex-1 px-5 py-3.5 bg-noir border border-purewhite text-purewhite text-center text-xs uppercase tracking-\[0.26em] font-medium focus:outline-none select-all"

&#x20;       />

&#x20;       <button

&#x20;         id="copy-code-btn"

&#x20;         type="button"

&#x20;         class="px-8 py-3.5 bg-purewhite text-noir border border-purewhite text-\[10px] uppercase tracking-\[0.22em] font-semibold hover:bg-offwhite transition-colors cursor-pointer"

&#x20;       >

&#x20;         Copiar Código

&#x20;       </button>

&#x20;     </div>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 10. B2B / CONVENIOS CORPORATIVOS ==================== -->

&#x20; <section id="convenios" class="w-full py-20 sm:py-28 bg-purewhite border-b border-hairline">

&#x20;   <div class="max-w-\\\[1200px] mx-auto px-4 sm:px-8 lg:px-12 grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">

&#x20;     <div class="lg:col-span-5 space-y-5">

&#x20;       <p class="text-\\\[10px] uppercase tracking-\\\[0.28em] text-muted">Empresas · Clínicas · Hoteles</p>

&#x20;       <h2 class="font-serif text-3xl sm:text-5xl font-light tracking-\\\[0.05em] uppercase text-noir leading-tight">

&#x20;         Convenios
Corporativos

&#x20;       </h2>

&#x20;       <p class="text-xs sm:text-\\\[13px] text-muted font-light leading-\\\[1.8]">

&#x20;         Ambientación floral semanal o quincenal bajo modalidad llave en mano para oficinas, clínicas estéticas, estudios de arquitectura e inmobiliarias en Santiago RM. Incluye florero en préstamo y facturación electrónica.

&#x20;       </p>

&#x20;     </div>



&#x20;     <form id="b2b-form" class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">

&#x20;       <div>

&#x20;         <label for="b2b-name" class="block text-\\\[9.5px] uppercase tracking-\\\[0.2em] text-muted font-medium mb-2">Nombre</label>

&#x20;         <input id="b2b-name" type="text" required placeholder="Camila Soto" class="w-full pb-2.5 pt-1 bg-transparent border-b border-hairline focus:border-noir text-xs text-noir focus:outline-none transition-colors" />

&#x20;       </div>

&#x20;       <div>

&#x20;         <label for="b2b-company" class="block text-\\\[9.5px] uppercase tracking-\\\[0.2em] text-muted font-medium mb-2">Empresa</label>

&#x20;         <input id="b2b-company" type="text" required placeholder="Estudio Norte" class="w-full pb-2.5 pt-1 bg-transparent border-b border-hairline focus:border-noir text-xs text-noir focus:outline-none transition-colors" />

&#x20;       </div>

&#x20;       <div>

&#x20;         <label for="b2b-email" class="block text-\\\[9.5px] uppercase tracking-\\\[0.2em] text-muted font-medium mb-2">Correo Electrónico</label>

&#x20;         <input id="b2b-email" type="email" required placeholder="hola@empresa.cl" class="w-full pb-2.5 pt-1 bg-transparent border-b border-hairline focus:border-noir text-xs text-noir focus:outline-none transition-colors" />

&#x20;       </div>

&#x20;       <div>

&#x20;         <label for="b2b-comuna" class="block text-\\\[9.5px] uppercase tracking-\\\[0.2em] text-muted font-medium mb-2">Comuna (RM)</label>

&#x20;         <input id="b2b-comuna" type="text" required placeholder="Vitacura" class="w-full pb-2.5 pt-1 bg-transparent border-b border-hairline focus:border-noir text-xs text-noir focus:outline-none transition-colors" />

&#x20;       </div>

&#x20;       <div class="sm:col-span-2 pt-4">

&#x20;         <button type="submit" class="w-full sm:w-auto px-12 py-4 bg-noir text-purewhite text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold hover:bg-charcoal transition-colors cursor-pointer">

&#x20;           Solicitar Propuesta B2B

&#x20;         </button>

&#x20;       </div>

&#x20;     </form>

&#x20;   </div>

&#x20; </section>



&#x20; <!-- ==================== 11. COMPREHENSIVE LUXURY FOOTER ==================== -->

&#x20; <footer class="w-full bg-noir text-purewhite">

&#x20;   <div class="max-w-\\\[1480px] mx-auto px-4 sm:px-8 lg:px-12 py-16 sm:py-20">

&#x20;     <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-10 pb-14 border-b border-purewhite/15">

&#x20;       <!-- Newsletter -->

&#x20;       <div class="lg:col-span-1 space-y-4">

&#x20;         <p class="text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold">Newsletter</p>

&#x20;         <p class="text-xs text-purewhite/65 font-light leading-relaxed">

&#x20;           Recibe acceso anticipado a nuestros Drops de Viernes y colecciones de temporada.

&#x20;         </p>

&#x20;         <form id="newsletter-form" class="flex items-center border-b border-purewhite/60 pb-2">

&#x20;           <input

&#x20;             id="newsletter-email"

&#x20;             type="email"

&#x20;             required

&#x20;             placeholder="TU CORREO"

&#x20;             class="flex-1 bg-transparent text-\[10px] tracking-\[0.16em] text-purewhite placeholder:text-purewhite/40 focus:outline-none"

&#x20;           />

&#x20;           <button type="submit" class="text-\\\[10px] uppercase tracking-\\\[0.2em] font-semibold hover:text-purewhite/70 cursor-pointer">

&#x20;             OK

&#x20;           </button>

&#x20;         </form>

&#x20;       </div>



&#x20;       <!-- Column 1 -->

&#x20;       <div class="space-y-3">

&#x20;         <p class="text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold">Atención al Cliente</p>

&#x20;         <ul class="space-y-2 text-\\\[11px] text-purewhite/65 font-light">

&#x20;           <li><a href="#convenios" class="hover:text-purewhite transition-colors">Contacto Directo</a></li>

&#x20;           <li><a href="#colecciones" class="hover:text-purewhite transition-colors">Cómo Pedir</a></li>

&#x20;           <li><a href="#regala-5k" class="hover:text-purewhite transition-colors">Programa Regala $5K</a></li>

&#x20;           <li><a href="mailto:hola@fioritura.cl" class="hover:text-purewhite transition-colors">hola@fioritura.cl</a></li>

&#x20;         </ul>

&#x20;       </div>



&#x20;       <!-- Column 2 -->

&#x20;       <div class="space-y-3">

&#x20;         <p class="text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold">El Estudio</p>

&#x20;         <ul class="space-y-2 text-\\\[11px] text-purewhite/65 font-light">

&#x20;           <li><a href="#inicio" class="hover:text-purewhite transition-colors">Filosofía Merma Cero</a></li>

&#x20;           <li><a href="#universo" class="hover:text-purewhite transition-colors">Novias \&amp; Civil</a></li>

&#x20;           <li><a href="#universo" class="hover:text-purewhite transition-colors">Flower Bar Móvil</a></li>

&#x20;           <li><a href="#convenios" class="hover:text-purewhite transition-colors">Convenios Empresas</a></li>

&#x20;         </ul>

&#x20;       </div>



&#x20;       <!-- Column 3 -->

&#x20;       <div class="space-y-3">

&#x20;         <p class="text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold">Colecciones</p>

&#x20;         <ul class="space-y-2 text-\\\[11px] text-purewhite/65 font-light">

&#x20;           <li><button type="button" onclick="filterFromBanner('Cielo \\\& Nube'); scrollToSection('colecciones')" class="hover:text-purewhite transition-colors cursor-pointer">Cielo \&amp; Nube</button></li>

&#x20;           <li><button type="button" onclick="filterFromBanner('Jardín Pastel'); scrollToSection('colecciones')" class="hover:text-purewhite transition-colors cursor-pointer">Jardín Pastel</button></li>

&#x20;           <li><button type="button" onclick="filterFromBanner('Atardecer'); scrollToSection('colecciones')" class="hover:text-purewhite transition-colors cursor-pointer">Atardecer</button></li>

&#x20;           <li><button type="button" onclick="filterFromBanner('Noir'); scrollToSection('colecciones')" class="hover:text-purewhite transition-colors cursor-pointer">Noir \&amp; Pasión</button></li>

&#x20;         </ul>

&#x20;       </div>



&#x20;       <!-- Column 4 -->

&#x20;       <div class="space-y-3">

&#x20;         <p class="text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold">Despacho RM</p>

&#x20;         <ul class="space-y-2 text-\\\[11px] text-purewhite/65 font-light">

&#x20;           <li>Las Condes · Vitacura</li>

&#x20;           <li>Providencia · Ñuñoa</li>

&#x20;           <li>Lo Barnechea · La Cisterna</li>

&#x20;           <li><a href="https://instagram.com/fioritura.cl" target="\\\_blank" rel="noopener noreferrer" class="hover:text-purewhite transition-colors">Instagram @fioritura.cl</a></li>

&#x20;         </ul>

&#x20;       </div>

&#x20;     </div>



&#x20;     <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-\\\[9.5px] uppercase tracking-\\\[0.22em] text-purewhite/50">

&#x20;       <span>© 2026 FIORITURA · SANTIAGO, CHILE</span>

&#x20;       <span>ESTUDIO BOTÁNICO · DARK FLORISTRY · FIORITURA.CL</span>

&#x20;     </div>

&#x20;   </div>

&#x20; </footer>



&#x20; <!-- ==================== LUXURY 3-VIEW PRODUCT DETAIL MODAL ==================== -->

&#x20; <div id="product-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-noir/65 backdrop-blur-\\\[2px]">

&#x20;   <div class="relative w-full max-w-5xl bg-purewhite border border-noir max-h-\\\[94vh] flex flex-col md:flex-row overflow-hidden">

&#x20;     <!-- Close Button -->

&#x20;     <button id="close-modal-btn" type="button" class="absolute top-3 right-3 z-10 w-10 h-10 bg-purewhite border border-hairline flex items-center justify-center text-noir hover:bg-noir hover:text-purewhite transition-colors cursor-pointer" aria-label="Cerrar">

&#x20;       <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">

&#x20;         <path stroke-linecap="square" d="M6 18L18 6M6 6l12 12"/>

&#x20;       </svg>

&#x20;     </button>



&#x20;     <!-- Left: 3-View Gallery Stage -->

&#x20;     <div class="md:w-1/2 bg-offwhite flex flex-col border-b md:border-b-0 md:border-r border-hairline">

&#x20;       <div class="relative flex-1 min-h-\\\[280px] sm:min-h-\\\[420px] overflow-hidden bg-offwhite">

&#x20;         <img id="modal-img" src="" alt="" class="w-full h-full object-cover object-center transition-all duration-500" />

&#x20;         <span id="modal-view-label" class="absolute top-4 left-4 bg-purewhite px-3 py-1.5 text-\\\[9.5px] uppercase tracking-\\\[0.18em] text-noir font-medium border border-hairline">

&#x20;           Vista 1: Frontal

&#x20;         </span>

&#x20;       </div>



&#x20;       <div class="grid grid-cols-3 border-t border-hairline divide-x divide-hairline bg-purewhite">

&#x20;         <button type="button" onclick="switchModalView(1)" data-view="1" class="view-btn py-3.5 text-\\\[9.5px] uppercase tracking-\\\[0.14em] font-medium transition-colors cursor-pointer">

&#x20;           Vista 1: Frontal

&#x20;         </button>

&#x20;         <button type="button" onclick="switchModalView(2)" data-view="2" class="view-btn py-3.5 text-\\\[9.5px] uppercase tracking-\\\[0.14em] font-medium transition-colors cursor-pointer">

&#x20;           Vista 2: Cenital

&#x20;         </button>

&#x20;         <button type="button" onclick="switchModalView(3)" data-view="3" class="view-btn py-3.5 text-\\\[9.5px] uppercase tracking-\\\[0.14em] font-medium transition-colors cursor-pointer">

&#x20;           Vista 3: Macro

&#x20;         </button>

&#x20;       </div>

&#x20;     </div>



&#x20;     <!-- Right: Specification \\\& Add to Bag -->

&#x20;     <div class="md:w-1/2 p-6 sm:p-10 overflow-y-auto flex flex-col justify-between gap-7">

&#x20;       <div class="space-y-6">

&#x20;         <div class="border-b border-hairline pb-5">

&#x20;           <p id="modal-gama" class="text-\\\[10px] uppercase tracking-\\\[0.24em] text-muted font-medium"></p>

&#x20;           <h3 id="modal-title" class="font-serif text-3xl sm:text-4xl font-light uppercase tracking-\\\[0.06em] text-noir mt-1"></h3>

&#x20;           <p id="modal-price" class="text-base font-medium text-noir mt-2 tracking-\\\[0.06em]"></p>

&#x20;         </div>



&#x20;         <p id="modal-desc" class="text-xs sm:text-\\\[13px] text-muted font-light leading-\\\[1.75]"></p>



&#x20;         <!-- Exact Flower Recipe -->

&#x20;         <div>

&#x20;           <p class="text-\\\[10px] uppercase tracking-\\\[0.22em] text-noir font-semibold mb-3">Receta Botánica</p>

&#x20;           <ul id="modal-recipe" class="space-y-1.5 text-xs text-muted font-light"></ul>

&#x20;         </div>



&#x20;         <!-- Size Selector -->

&#x20;         <div>

&#x20;           <p class="text-\\\[10px] uppercase tracking-\\\[0.22em] text-noir font-semibold mb-3">Tamaño</p>

&#x20;           <div class="grid grid-cols-3 border border-hairline divide-x divide-hairline">

&#x20;             <button type="button" onclick="selectSize('Clásico', 0)" data-size="Clásico" class="size-btn py-3 text-\\\[10px] uppercase tracking-\\\[0.16em] font-medium cursor-pointer">Clásico</button>

&#x20;             <button type="button" onclick="selectSize('Atelier', 12000)" data-size="Atelier" class="size-btn py-3 text-\\\[10px] uppercase tracking-\\\[0.16em] font-medium cursor-pointer">Atelier</button>

&#x20;             <button type="button" onclick="selectSize('Grandioso', 24000)" data-size="Grandioso" class="size-btn py-3 text-\\\[10px] uppercase tracking-\\\[0.16em] font-medium cursor-pointer">Grandioso</button>

&#x20;           </div>

&#x20;         </div>



&#x20;         <p class="text-\\\[10.5px] text-muted font-light leading-relaxed border-l border-noir pl-3">

&#x20;           Cada diseño es único. Algunas variedades de temporada pueden ajustarse levemente respetando siempre tu gama cromática y valor.

&#x20;         </p>

&#x20;       </div>



&#x20;       <button id="modal-add-btn" type="button" class="w-full py-4 bg-noir text-purewhite text-\\\[10.5px] uppercase tracking-\\\[0.24em] font-semibold hover:bg-charcoal transition-colors cursor-pointer">

&#x20;         Añadir a la bolsa

&#x20;       </button>

&#x20;     </div>

&#x20;   </div>

&#x20; </div>



&#x20; <!-- ==================== SLIDE-OVER SHOPPING BAG DRAWER ==================== -->

&#x20; <div id="cart-backdrop" class="fixed inset-0 z-50 bg-noir/50 opacity-0 pointer-events-none transition-opacity duration-300"></div>



&#x20; <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 z-50 w-full max-w-md bg-purewhite border-l border-noir translate-x-full drawer-panel flex flex-col">

&#x20;   <div class="px-7 py-6 border-b border-hairline flex items-center justify-between">

&#x20;     <div>

&#x20;       <h2 class="font-serif text-2xl font-light uppercase tracking-\\\[0.1em] text-noir">Tu Bolsa</h2>

&#x20;       <p class="text-\\\[9.5px] uppercase tracking-\\\[0.2em] text-muted mt-0.5">Reserva programada · Santiago RM</p>

&#x20;     </div>

&#x20;     <button id="close-cart-btn" type="button" class="p-2 text-noir hover:text-muted cursor-pointer" aria-label="Cerrar bolsa">

&#x20;       <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.4" viewBox="0 0 24 24">

&#x20;         <path stroke-linecap="square" d="M6 18L18 6M6 6l12 12"/>

&#x20;       </svg>

&#x20;     </button>

&#x20;   </div>



&#x20;   <div class="flex-1 overflow-y-auto px-7 py-6 space-y-7">

&#x20;     <div id="cart-empty" class="text-center py-20 space-y-2">

&#x20;       <p class="font-serif text-2xl font-light uppercase tracking-\\\[0.06em] text-noir/60">Bolsa vacía</p>

&#x20;       <p class="text-xs text-muted font-light">Explora la Selección del Estudio para comenzar.</p>

&#x20;     </div>



&#x20;     <div id="cart-items" class="divide-y divide-hairline"></div>



&#x20;     <!-- Delivery \\\& Dedication Form -->

&#x20;     <div id="checkout-form" class="hidden space-y-5 pt-5 border-t border-hairline">

&#x20;       <div>

&#x20;         <label for="comuna-select" class="block text-\\\[9.5px] uppercase tracking-\\\[0.2em] text-muted font-medium mb-2">Comuna de Despacho (RM)</label>

&#x20;         <select id="comuna-select" class="w-full px-3 py-3 bg-offwhite border border-hairline text-xs text-noir focus:outline-none focus:border-noir">

&#x20;           <option value="4990">Providencia ($4.990)</option>

&#x20;           <option value="4990">Las Condes ($4.990)</option>

&#x20;           <option value="4990">Vitacura ($4.990)</option>

&#x20;           <option value="5990">Ñuñoa ($5.990)</option>

&#x20;           <option value="5990">Lo Barnechea ($5.990)</option>

&#x20;           <option value="4990">La Cisterna ($4.990)</option>

&#x20;           <option value="6990">Puente Alto ($6.990)</option>

&#x20;         </select>

&#x20;       </div>



&#x20;       <div>

&#x20;         <label for="card-message" class="block text-\\\[9.5px] uppercase tracking-\\\[0.2em] text-muted font-medium mb-2">Dedicatoria para el tarjetón</label>

&#x20;         <textarea id="card-message" rows="2" placeholder="Escribe tu mensaje aquí..." class="w-full px-3 py-2.5 bg-offwhite border border-hairline text-xs text-noir placeholder:text-muted/50 focus:outline-none focus:border-noir resize-none"></textarea>

&#x20;       </div>



&#x20;       <!-- Formatted WhatsApp Output Preview -->

&#x20;       <div id="whatsapp-box" class="hidden bg-offwhite border border-noir p-4 space-y-2.5">

&#x20;         <div class="flex items-center justify-between">

&#x20;           <span class="text-\\\[9.5px] uppercase tracking-\\\[0.18em] font-semibold text-noir">Mensaje generado</span>

&#x20;           <button id="copy-wa-btn" type="button" class="text-\\\[9.5px] uppercase tracking-\\\[0.16em] underline cursor-pointer">Copiar</button>

&#x20;         </div>

&#x20;         <pre id="whatsapp-text" class="text-\\\[11px] text-charcoal whitespace-pre-wrap font-sans leading-relaxed"></pre>

&#x20;       </div>

&#x20;     </div>

&#x20;   </div>



&#x20;   <div id="cart-footer" class="hidden px-7 py-6 border-t border-hairline bg-offwhite space-y-3">

&#x20;     <div class="flex justify-between text-xs text-muted">

&#x20;       <span>Subtotal</span>

&#x20;       <span id="cart-subtotal">$0</span>

&#x20;     </div>

&#x20;     <div class="flex justify-between text-xs text-muted">

&#x20;       <span id="shipping-label">Despacho RM</span>

&#x20;       <span id="cart-shipping">$4.990</span>

&#x20;     </div>

&#x20;     <div class="flex justify-between text-sm font-semibold text-noir pt-3 border-t border-hairline">

&#x20;       <span class="uppercase tracking-\\\[0.16em] text-\\\[11px]">Total</span>

&#x20;       <span id="cart-total">$0</span>

&#x20;     </div>

&#x20;     <button id="finalize-wa-btn" type="button" class="w-full py-4 bg-noir text-purewhite text-\\\[10px] uppercase tracking-\\\[0.22em] font-semibold hover:bg-charcoal transition-colors cursor-pointer">

&#x20;       Finalizar pedido por WhatsApp

&#x20;     </button>

&#x20;   </div>

&#x20; </aside>



&#x20; <!-- Subtle Notification Toast -->

&#x20; <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-\\\[60] px-6 py-3 bg-noir text-purewhite text-\\\[10px] uppercase tracking-\\\[0.22em] opacity-0 pointer-events-none transition-opacity duration-300"></div>



&#x20; <!-- ==================== JAVASCRIPT ==================== -->

&#x20; <script>

&#x20;   const FILTERS = \[

&#x20;     { id: 'Todos', label: 'Todos' },

&#x20;     { id: 'Cielo \& Nube', label: 'Cielo \& Nube' },

&#x20;     { id: 'Jardín Pastel', label: 'Jardín Pastel' },

&#x20;     { id: 'Atardecer', label: 'Atardecer' },

&#x20;     { id: 'Lavanda', label: 'Lavanda' },

&#x20;     { id: 'Noir', label: 'Noir' }

&#x20;   ];



&#x20;   const PRODUCTS = \[

&#x20;     {

&#x20;       id: 1,

&#x20;       name: 'CIELO \& NUBE',

&#x20;       gama: 'Cielo \& Nube',

&#x20;       price: 49990,

&#x20;       swatch: '#AEC4D9',

&#x20;       desc: 'Ramo orgánico de tallos expuestos con hortensias celestes importadas, rosas Vendela crema y eucalipto plateado atado con cinta de seda.',

&#x20;       recipe: \['Rosas Vendela crema (8 varas)', 'Hortensia celeste importada (2 varas)', 'Limonium azul-lila (3 varas)', 'Eucalipto plateado'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1455659817273-f96807779a8a?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     },

&#x20;     {

&#x20;       id: 2,

&#x20;       name: 'ATELIER PASTEL',

&#x20;       gama: 'Jardín Pastel',

&#x20;       price: 44990,

&#x20;       swatch: '#E0C2BE',

&#x20;       desc: 'Nuestra composición insignia en tonos empolvados y crema, trabajada en espiral limpia con caída natural y textura aterciopelada.',

&#x20;       recipe: \['Rosas rosado pálido (6 varas)', 'Rosas durazno / coral (4 varas)', 'Lisianthus blanco (3 varas)', 'Hypericum y eucalipto'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1563241527-3004b7be0ffd?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1468327768560-75b778cbb551?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     },

&#x20;     {

&#x20;       id: 3,

&#x20;       name: 'COFRE NOIR',

&#x20;       gama: 'Noir',

&#x20;       price: 74990,

&#x20;       swatch: '#111111',

&#x20;       desc: 'Arreglo dramático de alta contraste en cofre negro carbón mate, con rosas rojas Freedom y bayas frescas de temporada.',

&#x20;       recipe: \['Rosas rojas Freedom (12 varas)', 'Clavel burdeo (4 varas)', 'Hypericum rojo (3 varas)', 'Follaje oscuro'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1455659817273-f96807779a8a?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     },

&#x20;     {

&#x20;       id: 4,

&#x20;       name: 'CAJA ALBA',

&#x20;       gama: 'Jardín Pastel',

&#x20;       price: 59990,

&#x20;       swatch: '#EAD9D6',

&#x20;       desc: 'Caja sombrerero en acabado mate rellena de rosas seleccionadas, lisianthus blanco y verde salvia.',

&#x20;       recipe: \['Rosas crema y blush (10 varas)', 'Lisianthus blanco (4 varas)', 'Astromelia pastel', 'Eucalipto cinerea'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1525310072745-f49212b5ac6d?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1455659817273-f96807779a8a?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     },

&#x20;     {

&#x20;       id: 5,

&#x20;       name: 'SOLSTICIO TERRACOTA',

&#x20;       gama: 'Atardecer',

&#x20;       price: 46990,

&#x20;       swatch: '#C98A63',

&#x20;       desc: 'Energía cálida en paleta terracota, durazno y amarillo dorado con girasoles seleccionados y solidago.',

&#x20;       recipe: \['Girasoles seleccionados (4 varas)', 'Rosas coral / durazno (5 varas)', 'Solidago amarillo', 'Eucalipto bebé'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1561181286-d3fee7d55364?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1508610048659-a06b669e3321?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     },

&#x20;     {

&#x20;       id: 6,

&#x20;       name: 'BRUMA LAVANDA',

&#x20;       gama: 'Lavanda',

&#x20;       price: 34990,

&#x20;       swatch: '#B9A7C9',

&#x20;       desc: 'Minimalismo sereno en tonos lila y blanco hueso envuelto en papel coreano mate con cinta de seda.',

&#x20;       recipe: \['Lisianthus lila (4 varas)', 'Rosas blancas (4 varas)', 'Crisantemo botón blanco', 'Limonium lavanda'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1508610048659-a06b669e3321?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1468327768560-75b778cbb551?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     },

&#x20;     {

&#x20;       id: 7,

&#x20;       name: 'NUBE DE HORTENSIAS',

&#x20;       gama: 'Cielo \& Nube',

&#x20;       price: 54990,

&#x20;       swatch: '#C8D8E6',

&#x20;       desc: 'Volumen escultórico protagonizado por hortensias frescas celestes, rosas blancas y gypsophila vaporosa.',

&#x20;       recipe: \['Hortensias celestes (3 varas)', 'Rosas blancas (6 varas)', 'Gypsophila nube', 'Eucalipto plateado'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1455659817273-f96807779a8a?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     },

&#x20;     {

&#x20;       id: 8,

&#x20;       name: 'RAMO OBSIDIANA',

&#x20;       gama: 'Noir',

&#x20;       price: 42990,

&#x20;       swatch: '#262423',

&#x20;       desc: 'Envuelto en papel coreano negro mate con rosas de tallo largo rojo carmesí y cinta de raso.',

&#x20;       recipe: \['Rosas rojo carmesí (10 varas)', 'Hypericum rojo (2 varas)', 'Ruscus oscuro'],

&#x20;       views: {

&#x20;         1: 'https://images.unsplash.com/photo-1455659817273-f96807779a8a?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         2: 'https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format\&fit=crop\&w=900\&q=85',

&#x20;         3: 'https://images.unsplash.com/photo-1455659817273-f96807779a8a?auto=format\&fit=crop\&w=900\&q=85'

&#x20;       }

&#x20;     }

&#x20;   ];



&#x20;   const ADDONS = \[

&#x20;     {

&#x20;       id: 101,

&#x20;       name: 'CAJA DE 4 CUPCAKES ARTESANALES',

&#x20;       price: 14990,

&#x20;       tag: 'Pastelería Aliada',

&#x20;       img: 'https://images.unsplash.com/photo-1576618148400-f54bed99fcfd?auto=format\&fit=crop\&w=900\&q=85'

&#x20;     },

&#x20;     {

&#x20;       id: 102,

&#x20;       name: 'MACARONS BOTÁNICOS (6 UN.)',

&#x20;       price: 16990,

&#x20;       tag: 'Edición Limitada',

&#x20;       img: 'https://images.unsplash.com/photo-1569864358642-9d1684040f43?auto=format\&fit=crop\&w=900\&q=85'

&#x20;     },

&#x20;     {

&#x20;       id: 103,

&#x20;       name: 'TABLA GOURMET DE TAPADITOS',

&#x20;       price: 22990,

&#x20;       tag: 'Catering Boutique',

&#x20;       img: 'https://images.unsplash.com/photo-1541529086526-db283c563270?auto=format\&fit=crop\&w=900\&q=85'

&#x20;     }

&#x20;   ];



&#x20;   let activeFilter = 'Todos';

&#x20;   let searchQuery = '';

&#x20;   let cart = \[];

&#x20;   let currentModalProduct = null;

&#x20;   let currentSize = { label: 'Clásico', delta: 0 };



&#x20;   const formatCLP = (val) => '$' + val.toLocaleString('es-CL');



&#x20;   const showToast = (msg) => {

&#x20;     const el = document.getElementById('toast');

&#x20;     el.textContent = msg;

&#x20;     el.classList.remove('opacity-0', 'pointer-events-none');

&#x20;     setTimeout(() => el.classList.add('opacity-0', 'pointer-events-none'), 2400);

&#x20;   };



&#x20;   window.scrollToSection = (id) => {

&#x20;     const el = document.getElementById(id);

&#x20;     if (el) el.scrollIntoView({ behavior: 'smooth' });

&#x20;   };



&#x20;   window.filterFromBanner = (gama) => {

&#x20;     activeFilter = gama;

&#x20;     renderFilters();

&#x20;     renderProducts();

&#x20;   };



&#x20;   const renderFilters = () => {

&#x20;     const container = document.getElementById('filter-tabs');

&#x20;     container.innerHTML = FILTERS.map(f => `

&#x20;       <button type="button" onclick="setFilter('${f.id}')"

&#x20;         class="dg-tab shrink-0 text-\[10px] uppercase tracking-\[0.22em] transition-colors cursor-pointer

&#x20;         ${activeFilter === f.id ? 'active text-noir font-semibold' : 'text-muted hover:text-noir font-normal'}">

&#x20;         ${f.label}

&#x20;       </button>

&#x20;     `).join('');

&#x20;   };



&#x20;   window.setFilter = (f) => {

&#x20;     activeFilter = f;

&#x20;     renderFilters();

&#x20;     renderProducts();

&#x20;   };



&#x20;   const renderProducts = () => {

&#x20;     const grid = document.getElementById('product-grid');

&#x20;     const filtered = PRODUCTS.filter(p => {

&#x20;       const matchGama = activeFilter === 'Todos' || p.gama === activeFilter;

&#x20;       const q = searchQuery.trim().toLowerCase();

&#x20;       const matchSearch = !q ||

&#x20;         p.name.toLowerCase().includes(q) ||

&#x20;         p.gama.toLowerCase().includes(q) ||

&#x20;         p.recipe.some(r => r.toLowerCase().includes(q));

&#x20;       return matchGama \&\& matchSearch;

&#x20;     });



&#x20;     if (filtered.length === 0) {

&#x20;       grid.innerHTML = `<div class="col-span-full text-center py-16 text-xs uppercase tracking-\\\[0.2em] text-muted">No se encontraron diseños para tu búsqueda.</div>`;

&#x20;       return;

&#x20;     }



&#x20;     grid.innerHTML = filtered.map(p => `

&#x20;       <article class="product-card group flex flex-col cursor-pointer" onclick="openProductModal(${p.id})">

&#x20;         <div class="relative aspect-\\\[3/4] w-full overflow-hidden bg-offwhite">

&#x20;           <img

&#x20;             src="${p.views\[1]}"

&#x20;             alt="${p.name}"

&#x20;             onerror="this.src='https://placehold.co/600x800/F5F5F5/111111?text=${encodeURIComponent(p.name)}'"

&#x20;             class="w-full h-full object-cover object-center dg-zoom"

&#x20;           />

&#x20;           <button

&#x20;             type="button"

&#x20;             onclick="event.stopPropagation(); quickAdd(${p.id})"

&#x20;             class="quick-add-btn absolute inset-x-0 bottom-0 py-3 bg-purewhite/95 text-noir text-\[10px] uppercase tracking-\[0.22em] font-semibold border-t border-hairline hover:bg-noir hover:text-purewhite transition-colors cursor-pointer"

&#x20;           >

&#x20;             Añadir

&#x20;           </button>

&#x20;         </div>

&#x20;         <div class="pt-4 flex items-start justify-between gap-2">

&#x20;           <div>

&#x20;             <h3 class="text-\\\[10.5px] sm:text-\\\[11px] uppercase tracking-\\\[0.18em] font-medium text-noir">${p.name}</h3>

&#x20;             <p class="text-\\\[11px] text-muted font-light mt-1">${formatCLP(p.price)}</p>

&#x20;           </div>

&#x20;           <span class="w-2.5 h-2.5 mt-0.5 border border-noir/20 shrink-0" style="background-color:${p.swatch}" title="${p.gama}"></span>

&#x20;         </div>

&#x20;       </article>

&#x20;     `).join('');

&#x20;   };



&#x20;   const renderAddons = () => {

&#x20;     const grid = document.getElementById('addons-grid');

&#x20;     grid.innerHTML = ADDONS.map(a => `

&#x20;       <article class="bg-purewhite border border-hairline flex flex-col group">

&#x20;         <div class="aspect-\\\[4/3] w-full overflow-hidden bg-offwhite border-b border-hairline">

&#x20;           <img

&#x20;             src="${a.img}"

&#x20;             alt="${a.name}"

&#x20;             onerror="this.src='https://placehold.co/700x525/F2F2F2/111111?text=FIORITURA+CURATED'"

&#x20;             class="w-full h-full object-cover dg-zoom"

&#x20;           />

&#x20;         </div>

&#x20;         <div class="p-6 flex-1 flex flex-col justify-between gap-5">

&#x20;           <div>

&#x20;             <span class="text-\\\[9.5px] uppercase tracking-\\\[0.22em] text-muted">${a.tag}</span>

&#x20;             <h3 class="text-\\\[11px] uppercase tracking-\\\[0.16em] font-semibold text-noir mt-1.5">${a.name}</h3>

&#x20;           </div>

&#x20;           <div class="flex items-center justify-between pt-4 border-t border-hairline">

&#x20;             <span class="text-xs font-medium text-noir">${formatCLP(a.price)}</span>

&#x20;             <button type="button" onclick="addAddon(${a.id})" class="px-5 py-2 border border-noir text-\\\[9.5px] uppercase tracking-\\\[0.2em] font-semibold hover:bg-noir hover:text-purewhite transition-colors cursor-pointer">

&#x20;               Añadir

&#x20;             </button>

&#x20;           </div>

&#x20;         </div>

&#x20;       </article>

&#x20;     `).join('');

&#x20;   };



&#x20;   // Modal Controls

&#x20;   window.openProductModal = (id) => {

&#x20;     const p = PRODUCTS.find(x => x.id === id);

&#x20;     if (!p) return;

&#x20;     currentModalProduct = p;

&#x20;     currentSize = { label: 'Clásico', delta: 0 };



&#x20;     document.getElementById('modal-gama').textContent = p.gama;

&#x20;     document.getElementById('modal-title').textContent = p.name;

&#x20;     document.getElementById('modal-desc').textContent = p.desc;

&#x20;     document.getElementById('modal-recipe').innerHTML = p.recipe

&#x20;       .map(r => `<li class="flex items-center gap-2.5"><span class="w-1 h-1 bg-noir"></span><span>${r}</span></li>`)

&#x20;       .join('');



&#x20;     switchModalView(1);

&#x20;     updateSizeUI();



&#x20;     const modal = document.getElementById('product-modal');

&#x20;     modal.classList.remove('hidden');

&#x20;     modal.classList.add('flex');

&#x20;   };



&#x20;   const closeModal = () => {

&#x20;     const modal = document.getElementById('product-modal');

&#x20;     modal.classList.add('hidden');

&#x20;     modal.classList.remove('flex');

&#x20;   };



&#x20;   window.switchModalView = (v) => {

&#x20;     if (!currentModalProduct) return;

&#x20;     const labels = { 1: 'Vista 1: Frontal', 2: 'Vista 2: Cenital', 3: 'Vista 3: Macro' };

&#x20;     document.getElementById('modal-view-label').textContent = labels\[v];

&#x20;     document.getElementById('modal-img').src = currentModalProduct.views\[v];



&#x20;     document.querySelectorAll('.view-btn').forEach(btn => {

&#x20;       const active = parseInt(btn.dataset.view, 10) === v;

&#x20;       btn.className = `view-btn py-3.5 text-\[9.5px] uppercase tracking-\[0.14em] font-medium transition-colors cursor-pointer ${

&#x20;         active ? 'bg-noir text-purewhite' : 'bg-purewhite text-muted hover:text-noir'

&#x20;       }`;

&#x20;     });

&#x20;   };



&#x20;   window.selectSize = (label, delta) => {

&#x20;     currentSize = { label, delta };

&#x20;     updateSizeUI();

&#x20;   };



&#x20;   const updateSizeUI = () => {

&#x20;     if (!currentModalProduct) return;

&#x20;     document.getElementById('modal-price').textContent = formatCLP(currentModalProduct.price + currentSize.delta);

&#x20;     document.querySelectorAll('.size-btn').forEach(btn => {

&#x20;       const active = btn.dataset.size === currentSize.label;

&#x20;       btn.className = `size-btn py-3 text-\[10px] uppercase tracking-\[0.16em] font-medium cursor-pointer ${

&#x20;         active ? 'bg-noir text-purewhite' : 'bg-purewhite text-muted hover:text-noir'

&#x20;       }`;

&#x20;     });

&#x20;   };



&#x20;   // Cart Operations

&#x20;   const upsertCart = (key, name, sub, unitPrice) => {

&#x20;     const existing = cart.find(i => i.key === key);

&#x20;     if (existing) existing.qty += 1;

&#x20;     else cart.push({ key, name, sub, unitPrice, qty: 1 });

&#x20;     renderCart();

&#x20;     showToast(`Añadido: ${name}`);

&#x20;   };



&#x20;   window.quickAdd = (id) => {

&#x20;     const p = PRODUCTS.find(x => x.id === id);

&#x20;     if (p) upsertCart(`p-${p.id}-Clásico`, `${p.name} (Clásico)`, p.gama, p.price);

&#x20;   };



&#x20;   window.addAddon = (id) => {

&#x20;     const a = ADDONS.find(x => x.id === id);

&#x20;     if (a) upsertCart(`a-${a.id}`, a.name, a.tag, a.price);

&#x20;   };



&#x20;   window.changeQty = (key, delta) => {

&#x20;     const item = cart.find(i => i.key === key);

&#x20;     if (!item) return;

&#x20;     item.qty += delta;

&#x20;     if (item.qty <= 0) cart = cart.filter(i => i.key !== key);

&#x20;     renderCart();

&#x20;   };



&#x20;   window.removeItem = (key) => {

&#x20;     cart = cart.filter(i => i.key !== key);

&#x20;     renderCart();

&#x20;   };



&#x20;   const renderCart = () => {

&#x20;     const count = cart.reduce((s, i) => s + i.qty, 0);

&#x20;     document.getElementById('cart-count').textContent = count;



&#x20;     const empty = document.getElementById('cart-empty');

&#x20;     const list = document.getElementById('cart-items');

&#x20;     const form = document.getElementById('checkout-form');

&#x20;     const footer = document.getElementById('cart-footer');

&#x20;     const waBox = document.getElementById('whatsapp-box');



&#x20;     if (cart.length === 0) {

&#x20;       empty.classList.remove('hidden');

&#x20;       list.innerHTML = '';

&#x20;       form.classList.add('hidden');

&#x20;       footer.classList.add('hidden');

&#x20;       waBox.classList.add('hidden');

&#x20;       return;

&#x20;     }



&#x20;     empty.classList.add('hidden');

&#x20;     form.classList.remove('hidden');

&#x20;     footer.classList.remove('hidden');



&#x20;     list.innerHTML = cart.map(item => `

&#x20;       <div class="py-4 flex items-center justify-between gap-4">

&#x20;         <div class="min-w-0">

&#x20;           <p class="text-\\\[11px] uppercase tracking-\\\[0.14em] font-medium text-noir truncate">${item.name}</p>

&#x20;           <p class="text-\\\[11px] text-muted font-light mt-0.5">${formatCLP(item.unitPrice)}</p>

&#x20;         </div>

&#x20;         <div class="flex items-center gap-2 shrink-0">

&#x20;           <button type="button" onclick="changeQty('${item.key}', -1)" class="w-6 h-6 border border-hairline text-xs hover:border-noir cursor-pointer">−</button>

&#x20;           <span class="w-4 text-center text-xs">${item.qty}</span>

&#x20;           <button type="button" onclick="changeQty('${item.key}', 1)" class="w-6 h-6 border border-hairline text-xs hover:border-noir cursor-pointer">+</button>

&#x20;           <button type="button" onclick="removeItem('${item.key}')" class="ml-1 text-muted hover:text-noir cursor-pointer" aria-label="Quitar">×</button>

&#x20;         </div>

&#x20;       </div>

&#x20;     `).join('');



&#x20;     updateTotals();

&#x20;   };



&#x20;   const updateTotals = () => {

&#x20;     const subtotal = cart.reduce((s, i) => s + i.unitPrice \* i.qty, 0);

&#x20;     const rawShipping = parseInt(document.getElementById('comuna-select').value, 10) || 0;

&#x20;     const isFree = subtotal >= 65000;

&#x20;     const shipping = isFree ? 0 : rawShipping;



&#x20;     document.getElementById('cart-subtotal').textContent = formatCLP(subtotal);

&#x20;     document.getElementById('shipping-label').textContent = isFree ? 'Despacho RM (Gratis sobre $65.000)' : 'Despacho RM';

&#x20;     document.getElementById('cart-shipping').textContent = isFree ? 'GRATIS' : formatCLP(shipping);

&#x20;     document.getElementById('cart-total').textContent = formatCLP(subtotal + shipping);

&#x20;   };



&#x20;   const openCart = () => {

&#x20;     document.getElementById('cart-drawer').classList.remove('translate-x-full');

&#x20;     document.getElementById('cart-backdrop').classList.remove('opacity-0', 'pointer-events-none');

&#x20;   };



&#x20;   const closeCart = () => {

&#x20;     document.getElementById('cart-drawer').classList.add('translate-x-full');

&#x20;     document.getElementById('cart-backdrop').classList.add('opacity-0', 'pointer-events-none');

&#x20;   };



&#x20;   const buildWhatsAppOrder = () => {

&#x20;     if (cart.length === 0) return;

&#x20;     const subtotal = cart.reduce((s, i) => s + i.unitPrice \* i.qty, 0);

&#x20;     const sel = document.getElementById('comuna-select');

&#x20;     const comuna = sel.options\[sel.selectedIndex].text.split(' (')\[0];

&#x20;     const rawShipping = parseInt(sel.value, 10) || 0;

&#x20;     const shipping = subtotal >= 65000 ? 0 : rawShipping;

&#x20;     const msg = document.getElementById('card-message').value.trim() || 'Sin dedicatoria';



&#x20;     const itemsLines = cart.map(i => `• ${i.qty}x ${i.name} — ${formatCLP(i.unitPrice \\\* i.qty)}`).join('\\n');

&#x20;     const text = \[

&#x20;       'FIORITURA · ESTUDIO BOTÁNICO',

&#x20;       'Nuevo pedido desde fioritura.cl:',

&#x20;       '',

&#x20;       itemsLines,

&#x20;       '',

&#x20;       `Subtotal: ${formatCLP(subtotal)}`,

&#x20;       `Comuna: ${comuna} (${shipping === 0 ? 'Envío gratis' : formatCLP(shipping)})`,

&#x20;       `Total estimado: ${formatCLP(subtotal + shipping)}`,

&#x20;       `Tarjetón: "${msg}"`

&#x20;     ].join('\\n');



&#x20;     document.getElementById('whatsapp-text').textContent = text;

&#x20;     document.getElementById('whatsapp-box').classList.remove('hidden');

&#x20;     showToast('Pedido listo para WhatsApp');

&#x20;   };



&#x20;   const copyText = (str, toastMsg) => {

&#x20;     const ta = document.createElement('textarea');

&#x20;     ta.value = str;

&#x20;     document.body.appendChild(ta);

&#x20;     ta.select();

&#x20;     document.execCommand('copy');

&#x20;     document.body.removeChild(ta);

&#x20;     showToast(toastMsg);

&#x20;   };



&#x20;   // Init

&#x20;   document.addEventListener('DOMContentLoaded', () => {

&#x20;     renderFilters();

&#x20;     renderProducts();

&#x20;     renderAddons();



&#x20;     // Search toggle

&#x20;     const searchBar = document.getElementById('search-bar');

&#x20;     document.getElementById('search-toggle-btn').addEventListener('click', () => {

&#x20;       searchBar.classList.toggle('hidden');

&#x20;       if (!searchBar.classList.contains('hidden')) document.getElementById('search-input').focus();

&#x20;     });

&#x20;     document.getElementById('search-close-btn').addEventListener('click', () => {

&#x20;       searchBar.classList.add('hidden');

&#x20;       searchQuery = '';

&#x20;       document.getElementById('search-input').value = '';

&#x20;       renderProducts();

&#x20;     });

&#x20;     document.getElementById('search-input').addEventListener('input', (e) => {

&#x20;       searchQuery = e.target.value;

&#x20;       renderProducts();

&#x20;     });



&#x20;     // Mobile Menu

&#x20;     const mobileMenu = document.getElementById('mobile-menu');

&#x20;     document.getElementById('mobile-menu-btn').addEventListener('click', () => mobileMenu.classList.remove('hidden'));

&#x20;     document.getElementById('mobile-menu-close').addEventListener('click', () => mobileMenu.classList.add('hidden'));

&#x20;     document.querySelectorAll('.mobile-link').forEach(link => {

&#x20;       link.addEventListener('click', () => mobileMenu.classList.add('hidden'));

&#x20;     });



&#x20;     // Cart Drawer

&#x20;     document.getElementById('open-cart-btn').addEventListener('click', openCart);

&#x20;     document.getElementById('close-cart-btn').addEventListener('click', closeCart);

&#x20;     document.getElementById('cart-backdrop').addEventListener('click', closeCart);

&#x20;     document.getElementById('comuna-select').addEventListener('change', updateTotals);

&#x20;     document.getElementById('finalize-wa-btn').addEventListener('click', buildWhatsAppOrder);

&#x20;     document.getElementById('copy-wa-btn').addEventListener('click', () => {

&#x20;       copyText(document.getElementById('whatsapp-text').textContent, 'Pedido copiado al portapapeles');

&#x20;     });



&#x20;     // Modal

&#x20;     document.getElementById('close-modal-btn').addEventListener('click', closeModal);

&#x20;     document.getElementById('product-modal').addEventListener('click', (e) => {

&#x20;       if (e.target.id === 'product-modal') closeModal();

&#x20;     });

&#x20;     document.getElementById('modal-add-btn').addEventListener('click', () => {

&#x20;       if (!currentModalProduct) return;

&#x20;       const unitPrice = currentModalProduct.price + currentSize.delta;

&#x20;       upsertCart(

&#x20;         `p-${currentModalProduct.id}-${currentSize.label}`,

&#x20;         `${currentModalProduct.name} (${currentSize.label})`,

&#x20;         currentModalProduct.gama,

&#x20;         unitPrice

&#x20;       );

&#x20;       closeModal();

&#x20;     });



&#x20;     // Referral Code Copy

&#x20;     document.getElementById('copy-code-btn').addEventListener('click', () => {

&#x20;       copyText('FIORITURA5K', 'Código FIORITURA5K copiado');

&#x20;     });



&#x20;     // B2B Form

&#x20;     document.getElementById('b2b-form').addEventListener('submit', (e) => {

&#x20;       e.preventDefault();

&#x20;       showToast('Solicitud B2B enviada con éxito');

&#x20;       e.target.reset();

&#x20;     });



&#x20;     // Newsletter Form

&#x20;     document.getElementById('newsletter-form').addEventListener('submit', (e) => {

&#x20;       e.preventDefault();

&#x20;       showToast('Gracias por suscribirte a Fioritura');

&#x20;       e.target.reset();

&#x20;     });

&#x20;   });

&#x20; </script>

</body>

</html>

