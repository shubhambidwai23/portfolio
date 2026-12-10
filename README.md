<!DOCTYPE html>
<html lang="en" class="scroll-smooth dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shubham Bidwai | Senior QA Automation Engineer &amp; SDET (5+ Yrs)</title>
  <!-- Google Fonts: Plus Jakarta Sans, Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            slate: {
              950: '#050811',
            },
          },
        },
      },
    };
  </script>
  <style>
    @media print {
      .no-print { display: none !important; }
      body { background: #ffffff !important; color: #0f172a !important; }
      section, footer { break-inside: avoid; }
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-200 font-sans antialiased selection:bg-emerald-500/30 selection:text-emerald-900 dark:selection:text-emerald-200 overflow-x-hidden transition-colors duration-300">

  <!-- Toast Notification Banner (Replaces alert()) -->
  <div id="toast" class="no-print fixed bottom-6 right-6 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="flex items-center gap-3 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md border border-emerald-500/40 text-slate-900 dark:text-slate-100 px-4 py-3 rounded-xl shadow-2xl">
      <span class="flex h-6 w-6 items-center justify-center rounded-full bg-emerald-500/20 text-emerald-600 dark:text-emerald-400">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
        </svg>
      </span>
      <span id="toast-message" class="text-sm font-medium">Copied to clipboard!</span>
    </div>
  </div>

  <!-- Sticky Glassmorphic Navigation -->
  <header class="no-print sticky top-0 z-40 w-full bg-white/80 dark:bg-slate-950/80 backdrop-blur-xl border-b border-slate-200/80 dark:border-slate-800/80 transition-colors">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <!-- Brand Logo + Avatar Thumbnail -->
      <a href="#top" class="flex items-center gap-2.5 group shrink-0">
        <div class="relative w-10 h-10 rounded-xl p-[2px] bg-gradient-to-br from-emerald-400 via-cyan-400 to-indigo-500 shadow-lg shadow-emerald-500/20 group-hover:scale-105 transition-transform">
          <img
            src="./Passport.jpg"
            alt="Shubham Bidwai Avatar"
            onerror="this.style.display='none'; document.getElementById('nav-monogram').classList.remove('hidden');"
            class="w-full h-full rounded-[10px] object-cover object-top bg-white"
          />
          <div id="nav-monogram" class="hidden w-full h-full rounded-[10px] bg-slate-900 flex items-center justify-center text-white font-display font-extrabold text-sm">
            SB
          </div>
          <span class="absolute -bottom-0.5 -right-0.5 w-2.5 h-2.5 rounded-full bg-emerald-400 ring-2 ring-white dark:ring-slate-950"></span>
        </div>
        <div>
          <span class="font-display font-bold text-slate-900 dark:text-slate-100 tracking-tight text-base sm:text-lg block leading-none">Shubham Bidwai</span>
          <span class="text-[11px] font-mono text-emerald-600 dark:text-emerald-400 tracking-wider uppercase font-semibold">Senior SDET • QA &amp; AI</span>
        </div>
      </a>

      <!-- Desktop Nav Links -->
      <nav class="hidden lg:flex items-center gap-7 text-sm font-medium text-slate-600 dark:text-slate-400">
        <a href="#metrics" class="hover:text-emerald-600 dark:hover:text-emerald-400 transition-colors">Impact</a>
        <a href="#skills" class="hover:text-emerald-600 dark:hover:text-emerald-400 transition-colors">Tech Arsenal</a>
        <a href="#projects" class="hover:text-emerald-600 dark:hover:text-emerald-400 transition-colors">Case Studies</a>
        <a href="#experience" class="hover:text-emerald-600 dark:hover:text-emerald-400 transition-colors">Experience</a>
        <a href="#education" class="hover:text-emerald-600 dark:hover:text-emerald-400 transition-colors">Education</a>
      </nav>

      <!-- Theme Toggle + Recruiter Actions -->
      <div class="flex items-center gap-2 sm:gap-2.5">
        <button id="theme-toggle" onclick="toggleTheme()" aria-label="Toggle Light/Dark Mode" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-900 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-800 transition-all active:scale-95" title="Switch Light / Dark Theme">
          <svg id="icon-sun" class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <svg id="icon-moon" class="w-4 h-4 text-cyan-600 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
        </button>

        <button onclick="window.print()" class="hidden sm:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-900 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 text-xs font-semibold border border-slate-200 dark:border-slate-700/80 transition-all active:scale-95">
          <svg class="w-3.5 h-3.5 text-cyan-500 dark:text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
          </svg>
          <span>Print / Save PDF</span>
        </button>

        <a href="#contact-footer" class="inline-flex items-center gap-1.5 px-3.5 sm:px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 text-slate-950 font-bold text-xs sm:text-sm shadow-lg shadow-emerald-500/20 transition-all active:scale-95">
          <span>Hire / Contact</span>
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
          </svg>
        </a>
      </div>
    </div>

    <!-- Mobile Horizontal Scroll Nav -->
    <div class="lg:hidden flex items-center gap-5 overflow-x-auto px-4 py-2.5 border-t border-slate-200/70 dark:border-slate-800/60 text-xs font-medium text-slate-600 dark:text-slate-400 no-scrollbar">
      <a href="#metrics" class="whitespace-nowrap hover:text-emerald-500">Impact</a>
      <a href="#skills" class="whitespace-nowrap hover:text-emerald-500">Tech Arsenal</a>
      <a href="#projects" class="whitespace-nowrap hover:text-emerald-500">Case Studies</a>
      <a href="#experience" class="whitespace-nowrap hover:text-emerald-500">Experience</a>
      <a href="#education" class="whitespace-nowrap hover:text-emerald-500">Education</a>
    </div>
  </header>

  <!-- Main Content -->
  <main id="top" class="relative">
    <!-- Subtle Ambient Background Glows -->
    <div class="no-print pointer-events-none absolute inset-x-0 top-0 -z-10 overflow-hidden">
      <div class="mx-auto max-w-6xl relative">
        <div class="absolute -top-24 -left-20 w-80 h-80 bg-emerald-500/15 rounded-full blur-3xl"></div>
        <div class="absolute top-28 right-0 w-96 h-96 bg-cyan-500/15 rounded-full blur-3xl"></div>
      </div>
    </div>

    <!-- 1. EXECUTIVE HERO SECTION WITH PORTRAIT & LIVE TELEMETRY TERMINAL -->
    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-10 pb-14 sm:pt-14 sm:pb-18">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-8 items-center">
        <!-- Left Executive Profile Copy + Portrait -->
        <div class="lg:col-span-7 space-y-6">
          <!-- Open to Opportunities Status Pill -->
          <div class="inline-flex flex-wrap items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-xs font-semibold">
            <span class="relative flex h-2.5 w-2.5">
              <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
              <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
            </span>
            <span>Open to Senior SDET / QA Lead Opportunities • Pune / Hybrid / Remote</span>
          </div>

          <!-- Portrait + Executive Identity Row -->
          <div class="flex flex-col sm:flex-row items-start sm:items-center gap-5 sm:gap-6">
            <!-- Executive Portrait Frame -->
            <div class="relative shrink-0 group">
              <div class="absolute -inset-1.5 rounded-3xl bg-gradient-to-tr from-emerald-500 via-cyan-400 to-indigo-500 opacity-50 blur-md group-hover:opacity-75 transition-opacity"></div>
              <div class="relative w-28 h-28 sm:w-32 sm:h-32 rounded-3xl p-1 bg-gradient-to-br from-emerald-400 via-cyan-400 to-slate-700 shadow-2xl">
                <div class="w-full h-full rounded-[20px] overflow-hidden bg-slate-100 dark:bg-slate-900 flex items-center justify-center">
                  <img
                    src="./Passport.jpg"
                    alt="Shubham Bidwai — Senior Software Engineer & QA Automation Architect"
                    onerror="this.style.display='none'; document.getElementById('hero-monogram').classList.remove('hidden');"
                    class="w-full h-full object-cover object-top"
                  />
                  <div id="hero-monogram" class="hidden w-full h-full bg-gradient-to-br from-slate-900 to-slate-800 flex flex-col items-center justify-center text-white">
                    <span class="font-display font-extrabold text-3xl tracking-tight bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">SB</span>
                    <span class="text-[10px] font-mono text-slate-400 uppercase mt-0.5">SDET</span>
                  </div>
                </div>
              </div>
              <!-- Verified QA Badge -->
              <span class="absolute -bottom-2 -right-2 inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-slate-950 border border-emerald-500/50 text-emerald-400 font-mono text-[10px] font-bold shadow-lg">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                <span>5+ YRS</span>
              </span>
            </div>

            <!-- Headline & Role -->
            <div class="space-y-2">
              <h1 class="font-display text-3xl sm:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white leading-[1.1]">
                Shubham <span class="bg-gradient-to-r from-emerald-400 via-cyan-400 to-indigo-400 bg-clip-text text-transparent">Bidwai</span>
              </h1>
              <h2 class="font-display text-base sm:text-xl font-bold text-slate-700 dark:text-slate-200 tracking-tight leading-snug">
                Senior Software Engineer &amp; Senior QA Analyst
                <span class="block text-xs sm:text-sm font-mono font-medium text-cyan-600 dark:text-cyan-400 mt-1">
                  Playwright • Selenium Java • Cypress • Rest Assured • AI/LLM &amp; RAG Validation
                </span>
              </h2>
              <p class="text-xs font-mono text-slate-500 dark:text-slate-400 flex items-center gap-1.5">
                <svg class="w-3.5 h-3.5 text-emerald-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
                <span>Hinjewadi, Pune, Maharashtra, India</span>
              </p>
            </div>
          </div>

          <p class="text-slate-600 dark:text-slate-300 text-sm sm:text-base leading-relaxed max-w-2xl">
            Results-driven Quality Engineering specialist with <strong class="text-slate-900 dark:text-white">5+ years of experience</strong> architecting scalable E2E automation frameworks, CI/CD regression pipelines, REST API validation, and <strong class="text-emerald-600 dark:text-emerald-400">Generative AI / RAG response verification</strong>—consistently delivering <strong class="text-slate-900 dark:text-white">99% defect-free releases</strong> across Investment Banking and Healthcare platforms.
          </p>

          <!-- Recruiter Primary & Secondary CTA Buttons -->
          <div class="pt-1 flex flex-wrap items-center gap-2.5 sm:gap-3">
            <button onclick="copyText('Shubhambidwai23@gmail.com', 'Email copied: Shubhambidwai23@gmail.com')" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 text-slate-950 font-bold text-xs sm:text-sm shadow-lg shadow-emerald-500/20 transition-all active:scale-95">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
              <span>Copy Email (Shubhambidwai23@gmail.com)</span>
            </button>

            <button onclick="copyText('+91 9185292818', 'Phone copied: +91 9185292818')" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-white hover:bg-slate-100 dark:bg-slate-900 dark:hover:bg-slate-800 text-slate-800 dark:text-slate-100 font-semibold text-xs sm:text-sm border border-slate-300 dark:border-slate-700 transition-all active:scale-95">
              <svg class="w-4 h-4 text-emerald-600 dark:text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
              <span>Copy Phone (+91 9185292818)</span>
            </button>

            <a href="#projects" class="no-print inline-flex items-center gap-1.5 px-4 py-3 rounded-xl bg-cyan-500/10 hover:bg-cyan-500/20 text-cyan-700 dark:text-cyan-300 font-semibold text-xs sm:text-sm border border-cyan-500/30 transition-all active:scale-95">
              <span>Explore Case Studies</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
          </div>
        </div>

        <!-- Right Interactive QA Automation & RAG Telemetry Terminal -->
        <div class="lg:col-span-5">
          <div class="rounded-2xl bg-slate-900 text-slate-200 border border-slate-800 shadow-2xl overflow-hidden">
            <!-- Terminal Header -->
            <div class="flex items-center justify-between px-4 py-3 bg-slate-950 border-b border-slate-800">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-rose-500/90"></span>
                <span class="w-3 h-3 rounded-full bg-amber-400/90"></span>
                <span class="w-3 h-3 rounded-full bg-emerald-500/90"></span>
                <span class="ml-2 text-xs font-mono text-slate-400">npx playwright test --project=ci</span>
              </div>
              <button onclick="rerunTerminalSuite()" class="no-print text-[11px] font-mono px-2.5 py-1 rounded-md bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border border-emerald-500/30 transition-colors">
                ↻ Run Suite
              </button>
            </div>

            <!-- Interactive Suite Runner Output -->
            <div id="terminal-body" class="p-5 font-mono text-xs space-y-3 transition-opacity duration-200">
              <div class="flex items-center justify-between text-slate-400 border-b border-slate-800/80 pb-2">
                <span>JENKINS CI + PLAYWRIGHT + RAG</span>
                <span id="terminal-status" class="text-emerald-400 font-semibold">● PASS (99.2%)</span>
              </div>

              <!-- Suite Row 1 -->
              <div class="p-2.5 rounded-xl bg-slate-950/80 border border-slate-800/90 flex items-center justify-between gap-2">
                <div>
                  <div class="text-slate-100 font-semibold flex items-center gap-1.5">
                    <span class="text-emerald-400">✓</span> Darwin CX (Investment Banking)
                  </div>
                  <div class="text-[11px] text-slate-400 mt-0.5">Cross-browser E2E • Chrome, Firefox, WebKit</div>
                </div>
                <span class="text-[11px] px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300">248 passed</span>
              </div>

              <!-- Suite Row 2 -->
              <div class="p-2.5 rounded-xl bg-slate-950/80 border border-slate-800/90 flex items-center justify-between gap-2">
                <div>
                  <div class="text-slate-100 font-semibold flex items-center gap-1.5">
                    <span class="text-emerald-400">✓</span> RAG AI Validation Suite
                  </div>
                  <div class="text-[11px] text-slate-400 mt-0.5">LLM Prompt Hallucination &amp; Grounding Checks</div>
                </div>
                <span class="text-[11px] px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300">99% accuracy</span>
              </div>

              <!-- Suite Row 3 -->
              <div class="p-2.5 rounded-xl bg-slate-950/80 border border-slate-800/90 flex items-center justify-between gap-2">
                <div>
                  <div class="text-slate-100 font-semibold flex items-center gap-1.5">
                    <span class="text-emerald-400">✓</span> Conformation Manager (BMO)
                  </div>
                  <div class="text-[11px] text-slate-400 mt-0.5">Rest Assured API + Selenium POM Regression</div>
                </div>
                <span class="text-[11px] px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300">312 passed</span>
              </div>

              <!-- Suite Row 4 -->
              <div class="p-2.5 rounded-xl bg-slate-950/80 border border-slate-800/90 flex items-center justify-between gap-2">
                <div>
                  <div class="text-slate-100 font-semibold flex items-center gap-1.5">
                    <span class="text-emerald-400">✓</span> Virtual Care Hub (Telehealth)
                  </div>
                  <div class="text-[11px] text-slate-400 mt-0.5">BDD Cucumber + SQL DB + Swagger API</div>
                </div>
                <span class="text-[11px] px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300">500+ cases</span>
              </div>

              <div class="pt-1 flex items-center justify-between text-[11px] text-slate-400">
                <span>Automation: <strong class="text-emerald-400">60% (+35% Cov)</strong></span>
                <span>Release Cycle: <strong class="text-cyan-400">-15% Faster</strong></span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. KEY IMPACT METRICS BAR (4 EXECUTIVE KPI CARDS) -->
    <section id="metrics" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
        <!-- Card 1 -->
        <div class="rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200 dark:border-slate-800 hover:border-emerald-500/50 p-6 shadow-sm transition-all hover:-translate-y-1">
          <div class="flex items-center justify-between mb-2">
            <span class="text-3xl sm:text-4xl font-display font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">5+ Years</span>
            <span class="p-2 rounded-xl bg-emerald-500/10 text-emerald-600 dark:text-emerald-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </span>
          </div>
          <div class="text-sm font-bold text-slate-900 dark:text-slate-100">QA &amp; SDET Experience</div>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Investment Banking &amp; Healthcare domains</p>
        </div>

        <!-- Card 2 -->
        <div class="rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200 dark:border-slate-800 hover:border-emerald-500/50 p-6 shadow-sm transition-all hover:-translate-y-1">
          <div class="flex items-center justify-between mb-2">
            <span class="text-3xl sm:text-4xl font-display font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">99%</span>
            <span class="p-2 rounded-xl bg-cyan-500/10 text-cyan-600 dark:text-cyan-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </span>
          </div>
          <div class="text-sm font-bold text-slate-900 dark:text-slate-100">Defect-Free Release Quality</div>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Zero critical production escapes</p>
        </div>

        <!-- Card 3 -->
        <div class="rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200 dark:border-slate-800 hover:border-emerald-500/50 p-6 shadow-sm transition-all hover:-translate-y-1">
          <div class="flex items-center justify-between mb-2">
            <span class="text-3xl sm:text-4xl font-display font-extrabold bg-gradient-to-r from-cyan-400 to-emerald-400 bg-clip-text text-transparent">60%</span>
            <span class="p-2 rounded-xl bg-emerald-500/10 text-emerald-600 dark:text-emerald-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
            </span>
          </div>
          <div class="text-sm font-bold text-slate-900 dark:text-slate-100">Test Automation Coverage (+35% Boost)</div>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Substantial manual QA effort reduction</p>
        </div>

        <!-- Card 4 -->
        <div class="rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200 dark:border-slate-800 hover:border-emerald-500/50 p-6 shadow-sm transition-all hover:-translate-y-1">
          <div class="flex items-center justify-between mb-2">
            <span class="text-3xl sm:text-4xl font-display font-extrabold bg-gradient-to-r from-emerald-400 to-indigo-400 bg-clip-text text-transparent">15%</span>
            <span class="p-2 rounded-xl bg-indigo-500/10 text-indigo-600 dark:text-indigo-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
              </svg>
            </span>
          </div>
          <div class="text-sm font-bold text-slate-900 dark:text-slate-100">Faster Release Cycles</div>
          <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">600+ test cases &amp; 300+ defects resolved</p>
        </div>
      </div>
    </section>

    <!-- 3. INTERACTIVE SKILLS MATRIX WITH CATEGORY FILTER TABS -->
    <section id="skills" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-8">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-emerald-600 dark:text-emerald-400 font-semibold">Technical Arsenal</span>
          <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Core Engineering &amp; QA Stack</h2>
          <p class="text-slate-600 dark:text-slate-400 text-sm mt-1">Filter by specialization across UI automation frameworks, Generative AI/LLM testing, API &amp; DB validation, and CI/CD management.</p>
        </div>

        <!-- Category Filter Tabs -->
        <div id="skill-filters" class="no-print flex flex-wrap gap-2">
          <button data-filter="all" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-bold bg-emerald-500 text-slate-950 shadow-md shadow-emerald-500/20 transition-all">
            All
          </button>
          <button data-filter="automation" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 transition-all">
            Automation &amp; Frameworks
          </button>
          <button data-filter="ai" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 transition-all">
            AI &amp; LLM Testing
          </button>
          <button data-filter="api" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 transition-all">
            API &amp; Database
          </button>
          <button data-filter="devops" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 transition-all">
            CI/CD &amp; Management
          </button>
        </div>
      </div>

      <!-- 4 Skill Cards Grid -->
      <div id="skills-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- 1. Automation & Frameworks -->
        <div data-category="automation" class="skill-card rounded-2xl bg-white dark:bg-slate-900/75 border border-slate-200 dark:border-slate-800 p-6 shadow-sm transition-all hover:border-emerald-500/40">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-600 dark:text-emerald-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
              </svg>
            </div>
            <div>
              <h3 class="font-display text-base sm:text-lg font-bold text-slate-900 dark:text-white">Automation &amp; Frameworks</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400">Cross-Browser E2E, BDD &amp; Modular POM Architecture</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-xs font-semibold">Playwright (TypeScript/JavaScript)</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Selenium WebDriver (Java)</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Cypress</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">TestNG</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Maven</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Page Object Model (POM)</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">BDD Cucumber</span>
          </div>
        </div>

        <!-- 2. AI & LLM Testing -->
        <div data-category="ai" class="skill-card rounded-2xl bg-gradient-to-br from-cyan-50/80 via-white to-emerald-50/60 dark:from-cyan-950/35 dark:via-slate-900/80 dark:to-emerald-950/30 border border-cyan-300/70 dark:border-cyan-500/40 p-6 shadow-sm transition-all hover:border-cyan-400">
          <div class="flex items-center justify-between gap-2 mb-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-600 dark:text-cyan-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
                </svg>
              </div>
              <div>
                <h3 class="font-display text-base sm:text-lg font-bold text-slate-900 dark:text-white">AI &amp; LLM Testing</h3>
                <p class="text-xs text-cyan-600 dark:text-cyan-300 font-medium">Modern Differentiator • GenAI &amp; RAG QA</p>
              </div>
            </div>
            <span class="px-2.5 py-1 rounded-full bg-cyan-500/15 border border-cyan-500/30 text-cyan-700 dark:text-cyan-300 font-mono text-[10px] font-bold uppercase">
              Next-Gen QA
            </span>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-cyan-500/10 border border-cyan-500/30 text-cyan-800 dark:text-cyan-200 text-xs font-semibold">Generative AI &amp; LLM Testing</span>
            <span class="px-3 py-1.5 rounded-xl bg-cyan-500/10 border border-cyan-500/30 text-cyan-800 dark:text-cyan-200 text-xs font-semibold">RAG Response Validation</span>
            <span class="px-3 py-1.5 rounded-xl bg-white dark:bg-slate-950 border border-cyan-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Prompt Testing</span>
            <span class="px-3 py-1.5 rounded-xl bg-white dark:bg-slate-950 border border-cyan-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">AI Response Grounding</span>
          </div>
        </div>

        <!-- 3. API & Database -->
        <div data-category="api" class="skill-card rounded-2xl bg-white dark:bg-slate-900/75 border border-slate-200 dark:border-slate-800 p-6 shadow-sm transition-all hover:border-emerald-500/40">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-teal-500/15 border border-teal-500/30 flex items-center justify-center text-teal-600 dark:text-teal-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4" />
              </svg>
            </div>
            <div>
              <h3 class="font-display text-base sm:text-lg font-bold text-slate-900 dark:text-white">API &amp; Database</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400">Service Contracts, Payloads &amp; SQL Verification</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-xs font-semibold">Rest Assured</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Postman</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">SOAPUI</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Swagger</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">MySQL</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">SQL Server</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Oracle</span>
          </div>
        </div>

        <!-- 4. CI/CD & Management -->
        <div data-category="devops" class="skill-card rounded-2xl bg-white dark:bg-slate-900/75 border border-slate-200 dark:border-slate-800 p-6 shadow-sm transition-all hover:border-emerald-500/40">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-sky-500/15 border border-sky-500/30 flex items-center justify-center text-sky-600 dark:text-sky-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
            </div>
            <div>
              <h3 class="font-display text-base sm:text-lg font-bold text-slate-900 dark:text-white">CI/CD &amp; Management</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400">Continuous Regression Pipelines, OS &amp; Agile Governance</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-xs font-semibold">Jenkins CI/CD</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">GitHub</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">JIRA</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Mantis</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">RTM</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Linux</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Windows</span>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. ENTERPRISE PROJECT CASE STUDIES WITH DOMAIN FILTER TABS -->
    <section id="projects" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 border-t border-slate-200 dark:border-slate-900">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-emerald-600 dark:text-emerald-400 font-semibold">Enterprise Case Studies</span>
          <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Key Projects &amp; QA Architecture</h2>
          <p class="text-slate-600 dark:text-slate-400 text-sm mt-1">Filter by industry domain and inspect full test automation strategies and quality engineering impact.</p>
        </div>

        <!-- Domain Filter Tabs -->
        <div id="project-filters" class="no-print flex flex-wrap gap-2">
          <button data-domain="all" class="proj-tab px-3.5 py-2 rounded-xl text-xs font-bold bg-emerald-500 text-slate-950 shadow-md shadow-emerald-500/20 transition-all">
            All (3)
          </button>
          <button data-domain="banking" class="proj-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 transition-all">
            Investment Banking
          </button>
          <button data-domain="healthcare" class="proj-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 border border-slate-200 dark:border-slate-800 transition-all">
            Healthcare
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Project 1: Darwin CX -->
        <article data-domain="banking" class="project-card rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200 dark:border-slate-800 hover:border-emerald-500/50 p-6 flex flex-col justify-between shadow-sm hover:shadow-xl transition-all">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <span class="px-3 py-1 rounded-lg bg-emerald-500/15 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-xs font-bold">
                Investment Banking
              </span>
              <span class="text-xs font-mono text-slate-500 dark:text-slate-400">Client: Darwin Canada</span>
            </div>

            <h3 class="font-display text-xl font-bold text-slate-900 dark:text-white mb-2">Darwin CX</h3>
            <p class="text-slate-600 dark:text-slate-300 text-sm leading-relaxed mb-4">
              End-to-end cross-browser automation (Chrome, Firefox, WebKit) using modular POM; validated AI/LLM &amp; RAG-driven financial workflows and prompt responses; integrated regression suites into CI/CD for M&amp;A and Capital Markets platforms.
            </p>

            <!-- Tech Stack Badges -->
            <div class="flex flex-wrap gap-1.5 mb-5">
              <span class="px-2.5 py-1 rounded-md bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-[11px] font-mono font-semibold">Playwright (JS/TS)</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Selenium Java</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Rest Assured</span>
              <span class="px-2.5 py-1 rounded-md bg-cyan-500/15 border border-cyan-500/30 text-cyan-700 dark:text-cyan-300 text-[11px] font-mono font-semibold">AI/LLM &amp; RAG Validation</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">CI/CD</span>
            </div>
          </div>

          <div class="pt-4 border-t border-slate-200 dark:border-slate-800/80">
            <button onclick="openProjectModal(0)" class="no-print w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-emerald-600 dark:bg-slate-800 dark:hover:bg-emerald-500 text-white dark:hover:text-slate-950 font-semibold text-xs transition-all">
              <span>View Architecture &amp; QA Strategy</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
              </svg>
            </button>
          </div>
        </article>

        <!-- Project 2: Conformation Manager -->
        <article data-domain="banking" class="project-card rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200 dark:border-slate-800 hover:border-cyan-500/50 p-6 flex flex-col justify-between shadow-sm hover:shadow-xl transition-all">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <span class="px-3 py-1 rounded-lg bg-cyan-500/15 border border-cyan-500/30 text-cyan-700 dark:text-cyan-300 text-xs font-bold">
                Investment Banking
              </span>
              <span class="text-xs font-mono text-slate-500 dark:text-slate-400">Client: Bank of Montrio</span>
            </div>

            <h3 class="font-display text-xl font-bold text-slate-900 dark:text-white mb-2">Conformation Manager</h3>
            <p class="text-slate-600 dark:text-slate-300 text-sm leading-relaxed mb-4">
              Built scalable POM Playwright &amp; Selenium frameworks for capital markets &amp; M&amp;A transaction testing; executed API &amp; performance validation, root-cause defect triage in JIRA, and continuous CI pipeline execution.
            </p>

            <!-- Tech Stack Badges -->
            <div class="flex flex-wrap gap-1.5 mb-5">
              <span class="px-2.5 py-1 rounded-md bg-cyan-500/10 border border-cyan-500/30 text-cyan-700 dark:text-cyan-300 text-[11px] font-mono font-semibold">Playwright POM</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Selenium Java</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Cypress</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Rest Assured</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Performance &amp; CI</span>
            </div>
          </div>

          <div class="pt-4 border-t border-slate-200 dark:border-slate-800/80">
            <button onclick="openProjectModal(1)" class="no-print w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-cyan-600 dark:bg-slate-800 dark:hover:bg-cyan-500 text-white dark:hover:text-slate-950 font-semibold text-xs transition-all">
              <span>View Architecture &amp; QA Strategy</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
              </svg>
            </button>
          </div>
        </article>

        <!-- Project 3: Virtual Care Hub -->
        <article data-domain="healthcare" class="project-card rounded-2xl bg-white dark:bg-slate-900/80 border border-slate-200 dark:border-slate-800 hover:border-teal-500/50 p-6 flex flex-col justify-between shadow-sm hover:shadow-xl transition-all">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <span class="px-3 py-1 rounded-lg bg-teal-500/15 border border-teal-500/30 text-teal-700 dark:text-teal-300 text-xs font-bold">
                Healthcare • Award Winner
              </span>
              <span class="text-xs font-mono text-slate-500 dark:text-slate-400">Client: U.S.</span>
            </div>

            <h3 class="font-display text-xl font-bold text-slate-900 dark:text-white mb-2">Virtual Care Hub</h3>
            <p class="text-slate-600 dark:text-slate-300 text-sm leading-relaxed mb-4">
              Cigna Presidential Innovation Award project serving 100+ providers (35% surge in virtual consultations); authored 500+ test cases achieving 98% test accuracy, 100% usability compliance, and Postman/Swagger API &amp; SQL DB validation.
            </p>

            <!-- Tech Stack Badges -->
            <div class="flex flex-wrap gap-1.5 mb-5">
              <span class="px-2.5 py-1 rounded-md bg-teal-500/10 border border-teal-500/30 text-teal-700 dark:text-teal-300 text-[11px] font-mono font-semibold">BDD Cucumber</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Postman &amp; Swagger</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">SQL DB Validation</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">TestNG POM</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300 text-[11px] font-mono">Agile Scrum QA</span>
            </div>
          </div>

          <div class="pt-4 border-t border-slate-200 dark:border-slate-800/80">
            <button onclick="openProjectModal(2)" class="no-print w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-teal-600 dark:bg-slate-800 dark:hover:bg-teal-500 text-white dark:hover:text-slate-950 font-semibold text-xs transition-all">
              <span>View Architecture &amp; QA Strategy</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
              </svg>
            </button>
          </div>
        </article>
      </div>
    </section>

    <!-- 5. CAREER EXPERIENCE TIMELINE (5+ YEARS) -->
    <section id="experience" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 border-t border-slate-200 dark:border-slate-900">
      <div class="mb-10">
        <span class="text-xs font-mono uppercase tracking-widest text-emerald-600 dark:text-emerald-400 font-semibold">Career Trajectory</span>
        <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white mt-1">Professional Experience (5+ Years)</h2>
        <p class="text-slate-600 dark:text-slate-400 text-sm mt-1">Progressive Quality Engineering &amp; SDET leadership across Pune's enterprise technology organizations.</p>
      </div>

      <div class="relative border-l-2 border-slate-300 dark:border-slate-800 ml-3 sm:ml-6 space-y-8">
        <!-- Role 1: R Systems -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-2 w-4 h-4 rounded-full bg-emerald-500 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="rounded-2xl bg-white dark:bg-slate-900/85 border border-emerald-500/40 p-6 shadow-md">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <div class="flex flex-wrap items-center gap-2">
                  <h3 class="font-display text-lg sm:text-xl font-bold text-slate-900 dark:text-white">Senior Software Engineer</h3>
                  <span class="px-2 py-0.5 rounded-md bg-emerald-500/15 text-emerald-700 dark:text-emerald-300 text-[11px] font-mono font-bold">Current</span>
                </div>
                <p class="text-emerald-600 dark:text-emerald-400 font-semibold text-sm mt-0.5">R Systems International Pvt Ltd • Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 font-mono text-xs font-semibold">
                Nov 2025 – Present
              </span>
            </div>
            <ul class="space-y-1.5 text-slate-600 dark:text-slate-300 text-sm list-disc pl-5">
              <li>Worked closely with cross-functional teams to perform functional, regression, integration, and user acceptance testing (UAT) across multiple project releases.</li>
              <li>Leveraged <strong class="text-slate-900 dark:text-white">Playwright and TypeScript</strong> to automate end-to-end test scenarios, accelerating execution, expanding coverage, and contributing to <strong class="text-emerald-600 dark:text-emerald-400">99% defect-free release quality</strong>.</li>
            </ul>
          </div>
        </div>

        <!-- Role 2: eClerx -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-2 w-4 h-4 rounded-full bg-cyan-500 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 p-6 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="font-display text-lg sm:text-xl font-bold text-slate-900 dark:text-white">Senior Analyst</h3>
                <p class="text-cyan-600 dark:text-cyan-400 font-semibold text-sm mt-0.5">eClerx • Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 font-mono text-xs font-medium">
                Mar 2025 – Nov 2025
              </span>
            </div>
            <ul class="space-y-1.5 text-slate-600 dark:text-slate-300 text-sm list-disc pl-5">
              <li>Collaborated with Developers and Business Analysts to execute comprehensive testing across the Software Testing Life Cycle (STLC) and Bug Life Cycle (BLC).</li>
              <li>Identified critical defects early and drove timely resolution, raising product accuracy to <strong class="text-cyan-600 dark:text-cyan-400">99%</strong> while reducing overall testing time.</li>
            </ul>
          </div>
        </div>

        <!-- Role 3: Montcrest -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-2 w-4 h-4 rounded-full bg-slate-400 dark:bg-slate-600 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 p-6 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="font-display text-lg sm:text-xl font-bold text-slate-900 dark:text-white">Software Engineer</h3>
                <p class="text-slate-700 dark:text-slate-300 font-semibold text-sm mt-0.5">Montcrest Software Pvt Ltd • Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 font-mono text-xs font-medium">
                Mar 2024 – Mar 2025
              </span>
            </div>
            <ul class="space-y-1.5 text-slate-600 dark:text-slate-300 text-sm list-disc pl-5">
              <li>Managed defect tracking and test case updates systematically in <strong class="text-slate-900 dark:text-white">JIRA</strong> across sprint cycles.</li>
              <li>Configured and monitored <strong class="text-slate-900 dark:text-white">Jenkins nightly freestyle regression jobs</strong> for automated test suites on a daily basis.</li>
            </ul>
          </div>
        </div>

        <!-- Role 4: Synergy Technology Services -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-2 w-4 h-4 rounded-full bg-slate-400 dark:bg-slate-600 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 p-6 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="font-display text-lg sm:text-xl font-bold text-slate-900 dark:text-white">Software Engineer</h3>
                <p class="text-slate-700 dark:text-slate-300 font-semibold text-sm mt-0.5">Synergy Technology Services • Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 font-mono text-xs font-medium">
                Mar 2022 – Feb 2024
              </span>
            </div>
            <ul class="space-y-1.5 text-slate-600 dark:text-slate-300 text-sm list-disc pl-5">
              <li>Authored and executed functional and regression test cases aligned with functional specifications and implementation updates.</li>
              <li>Reported, tracked, and retested defects systematically using JIRA across product releases.</li>
            </ul>
          </div>
        </div>

        <!-- Role 5: Rising Phoenix Infotech -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-2 w-4 h-4 rounded-full bg-slate-400 dark:bg-slate-600 ring-4 ring-slate-50 dark:ring-slate-950"></span>
          <div class="rounded-2xl bg-white dark:bg-slate-900/70 border border-slate-200 dark:border-slate-800 p-6 shadow-sm">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="font-display text-lg sm:text-xl font-bold text-slate-900 dark:text-white">Jr Software Engineer</h3>
                <p class="text-slate-700 dark:text-slate-300 font-semibold text-sm mt-0.5">Rising Phoenix Infotech • Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 font-mono text-xs font-medium">
                Feb 2021 – Mar 2022
              </span>
            </div>
            <ul class="space-y-1.5 text-slate-600 dark:text-slate-300 text-sm list-disc pl-5">
              <li>Reviewed and analyzed software requirements and functional specifications to design effective test cases.</li>
              <li>Executed manual smoke, sanity, functional, and regression test cases to ensure high software quality.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. EDUCATION, RECOGNITION & RECRUITER CONTACT FOOTER -->
    <footer id="education" class="border-t border-slate-200 dark:border-slate-800/80 bg-slate-100/70 dark:bg-slate-950/90">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
          <!-- Education Card -->
          <div class="rounded-2xl bg-white dark:bg-slate-900/75 border border-slate-200 dark:border-slate-800 p-6 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-600 dark:text-emerald-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
                </svg>
              </div>
              <div>
                <span class="text-xs font-mono uppercase tracking-wider text-emerald-600 dark:text-emerald-400 font-semibold">Education</span>
                <h3 class="font-display text-base font-bold text-slate-900 dark:text-white">Academic Qualification</h3>
              </div>
            </div>
            <p class="text-slate-900 dark:text-slate-100 font-bold text-sm">Bachelor of Engineering (B.E.) — First Class (2017)</p>
            <p class="text-slate-600 dark:text-slate-400 text-xs mt-1 leading-relaxed">Dr. Babasaheb Ambedkar Marathwada University (BAMU), Ch. SambhajiNagar (Aurangabad), Maharashtra.</p>
          </div>

          <!-- Award & Recognition Highlight -->
          <div class="rounded-2xl bg-white dark:bg-slate-900/75 border border-amber-400/40 p-6 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-600 dark:text-amber-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
                </svg>
              </div>
              <div>
                <span class="text-xs font-mono uppercase tracking-wider text-amber-600 dark:text-amber-400 font-semibold">Recognition</span>
                <h3 class="font-display text-base font-bold text-slate-900 dark:text-white">Project Excellence</h3>
              </div>
            </div>
            <p class="text-slate-900 dark:text-slate-100 font-bold text-sm">Cigna Presidential Innovation Award Project</p>
            <p class="text-slate-600 dark:text-slate-400 text-xs mt-1 leading-relaxed">Delivered QA for Virtual Care Hub ahead of schedule &amp; under budget, supporting 100+ providers and +35% virtual consultations.</p>
          </div>

          <!-- Personal Profile & Languages -->
          <div class="rounded-2xl bg-white dark:bg-slate-900/75 border border-slate-200 dark:border-slate-800 p-6 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-600 dark:text-cyan-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
              </div>
              <div>
                <span class="text-xs font-mono uppercase tracking-wider text-cyan-600 dark:text-cyan-400 font-semibold">Profile Details</span>
                <h3 class="font-display text-base font-bold text-slate-900 dark:text-white">Location &amp; Languages</h3>
              </div>
            </div>
            <p class="text-slate-700 dark:text-slate-300 text-xs">
              <strong class="text-slate-900 dark:text-white">Address:</strong> Hinjewadi, Pune, Maharashtra
            </p>
            <div class="flex flex-wrap items-center gap-1.5 mt-3">
              <span class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">English</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Hindi</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-800 dark:text-slate-200 text-xs font-medium">Marathi</span>
            </div>
          </div>
        </div>

        <!-- RECRUITER QUICK-CONTACT FOOTER -->
        <div id="contact-footer" class="rounded-2xl bg-slate-900 text-white border border-emerald-500/30 p-6 sm:p-8 shadow-2xl">
          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
            <div>
              <span class="text-xs font-mono uppercase tracking-widest text-emerald-400 font-semibold">Direct Recruiter Contact</span>
              <h3 class="font-display text-xl sm:text-2xl font-extrabold text-white mt-1">Let's Elevate Your Product Quality &amp; Test Automation</h3>
              <p class="text-slate-400 text-sm mt-1">Available for Senior SDET, Senior QA Automation Engineer &amp; QA Lead roles (Pune / Hybrid / Remote).</p>
            </div>

            <div class="flex flex-wrap items-center gap-3">
              <a href="mailto:Shubhambidwai23@gmail.com" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-xs sm:text-sm transition-all active:scale-95">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
                <span>Shubhambidwai23@gmail.com</span>
              </a>

              <button onclick="copyText('Shubhambidwai23@gmail.com', 'Email copied: Shubhambidwai23@gmail.com')" class="no-print inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-slate-950 hover:bg-slate-800 text-slate-200 border border-slate-700 text-xs sm:text-sm font-semibold transition-all active:scale-95">
                <span>Copy Email</span>
              </button>

              <a href="tel:+919185292818" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-slate-950 hover:bg-slate-800 text-emerald-300 border border-slate-700 text-xs sm:text-sm font-semibold transition-all active:scale-95">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                </svg>
                <span>+91 9185292818</span>
              </a>
            </div>
          </div>
        </div>

        <div class="mt-8 pt-6 border-t border-slate-200 dark:border-slate-900 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© 2026 Shubham Bidwai. Senior Software Engineer &amp; Senior QA Analyst.</p>
          <p>Hinjewadi, Pune • Naukri, LinkedIn &amp; GitHub Pages Portfolio</p>
        </div>
      </div>
    </footer>
  </main>

  <!-- Sticky Mobile Quick-Call / Copy Bar -->
  <div class="no-print sm:hidden fixed bottom-0 inset-x-0 z-30 bg-white/90 dark:bg-slate-950/90 backdrop-blur-lg border-t border-slate-200 dark:border-slate-800 px-4 py-2.5 flex items-center justify-between gap-2">
    <button onclick="copyText('Shubhambidwai23@gmail.com', 'Email copied!')" class="flex-1 py-2 rounded-xl bg-emerald-500 text-slate-950 font-bold text-xs text-center">
      Copy Email
    </button>
    <a href="tel:+919185292818" class="flex-1 py-2 rounded-xl bg-slate-900 dark:bg-slate-800 text-white font-semibold text-xs text-center border border-slate-700">
      Call +91 9185292818
    </a>
  </div>

  <!-- Architecture & QA Strategy Modal -->
  <div id="project-modal" class="no-print fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
    <div class="relative w-full max-w-2xl rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 shadow-2xl overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 bg-slate-100 dark:bg-slate-950 border-b border-slate-200 dark:border-slate-800">
        <div>
          <span id="modal-domain" class="text-xs font-mono uppercase tracking-wider text-emerald-600 dark:text-emerald-400 font-bold">Domain</span>
          <h3 id="modal-title" class="font-display text-xl font-extrabold text-slate-900 dark:text-white">Project Title</h3>
        </div>
        <button onclick="closeProjectModal()" class="p-2 rounded-xl bg-white dark:bg-slate-900 hover:bg-slate-200 dark:hover:bg-slate-800 text-slate-500 dark:text-slate-400 transition-colors" aria-label="Close modal">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="p-6 space-y-5 max-h-[75vh] overflow-y-auto">
        <div class="flex flex-wrap items-center gap-3 text-xs">
          <span class="px-3 py-1 rounded-lg bg-slate-100 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-slate-700 dark:text-slate-300">
            Client: <strong id="modal-client" class="text-slate-900 dark:text-white">Client</strong>
          </span>
        </div>
        <div>
          <h4 class="text-xs font-mono uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-1.5 font-semibold">Business Context &amp; QA Scope</h4>
          <p id="modal-summary" class="text-slate-700 dark:text-slate-200 text-sm leading-relaxed"></p>
        </div>
        <div>
          <h4 class="text-xs font-mono uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2 font-semibold">Automation &amp; Validation Stack</h4>
          <div id="modal-tech" class="flex flex-wrap gap-2"></div>
        </div>
        <div>
          <h4 class="text-xs font-mono uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2 font-semibold">Architecture &amp; Engineering Highlights</h4>
          <ul id="modal-bullets" class="space-y-2 text-sm text-slate-700 dark:text-slate-300 list-disc pl-5"></ul>
        </div>
      </div>
      <div class="px-6 py-4 bg-slate-100 dark:bg-slate-950 border-t border-slate-200 dark:border-slate-800 flex justify-end">
        <button onclick="closeProjectModal()" class="px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-xs sm:text-sm transition-colors">
          Close Case Study
        </button>
      </div>
    </div>
  </div>

  <!-- Interactive Scripts -->
  <script>
    const projectsData = [
      {
        title: 'Darwin CX',
        client: 'Darwin Canada',
        domain: 'Investment Banking • Capital Markets & M&A',
        summary: 'Corporate Managerial Solutions platform supporting M&A advisory, refinancing, IPOs, equity/debt capital markets, and leveraged finance transactions. Engineered cross-browser Playwright POM automation and AI/LLM RAG validation pipelines.',
        tech: ['Playwright (JS/TS)', 'Selenium Java', 'Cypress', 'Rest Assured', 'AI/LLM & RAG Validation', 'CI/CD'],
        bullets: [
          'Leveraged AI/LLM and RAG (Retrieval-Augmented Generation) validation workflows to verify AI-generated responses and prompt-driven journeys.',
          'Designed, maintained, and executed automated functional, E2E, and regression test scripts using Playwright across Chrome, Firefox, and WebKit.',
          'Structured scalable, reusable Page Object Model (POM) test frameworks adhering to enterprise coding standards.',
          'Integrated automated suites into CI/CD pipelines and conducted root-cause analysis with reproducible defect tracking in JIRA.'
        ]
      },
      {
        title: 'Conformation Manager',
        client: 'Bank of Montrio',
        domain: 'Investment Banking • Institutional Transactions',
        summary: 'Institutional corporate and capital markets confirmation platform covering structured financing, derivatives, and corporate lending workflows. Built scalable automation suites and continuous CI validation.',
        tech: ['Playwright POM', 'Selenium Java', 'Cypress', 'Rest Assured', 'Performance Testing', 'CI/CD'],
        bullets: [
          'Built scalable POM automation frameworks in Playwright and Selenium Java covering end-to-end capital markets & M&A transaction lifecycles.',
          'Validated REST APIs with Rest Assured and conducted cross-browser regression testing across Chrome, Firefox, and WebKit.',
          'Executed root-cause analysis on test failures, managed test environments, and tracked defect resolution in JIRA.',
          'Embedded automated regression suites into CI pipelines for continuous release validation and quality metrics reporting.'
        ]
      },
      {
        title: 'Virtual Care Hub',
        client: 'U.S.',
        domain: 'Healthcare • Cigna Presidential Innovation Award Project',
        summary: 'Enterprise telehealth deployment supporting 100+ healthcare providers during COVID-19—delivered ahead of schedule and under budget, driving a 35% surge in virtual consultations and earning a Cigna Presidential Innovation Award.',
        tech: ['BDD Cucumber', 'TestNG Hybrid POM', 'Postman', 'Swagger', 'SQL Database Testing', 'JIRA'],
        bullets: [
          'Designed and executed 500+ test cases achieving 98% test accuracy and 100% compliance with usability standards.',
          'Developed automated scripts using TestNG annotations, BDD Cucumber, and a Hybrid Page Object Model framework.',
          'Validated RESTful APIs using Postman & Swagger alongside backend SQL database integrity checks.',
          'Led Agile Scrum user story grooming, defect triage, and root-cause analysis across major and minor releases.'
        ]
      }
    ];

    function toggleTheme() {
      const htmlEl = document.documentElement;
      const sunIcon = document.getElementById('icon-sun');
      const moonIcon = document.getElementById('icon-moon');

      if (htmlEl.classList.contains('dark')) {
        htmlEl.classList.remove('dark');
        sunIcon.classList.add('hidden');
        moonIcon.classList.remove('hidden');
        showToast('Switched to Light Theme');
      } else {
        htmlEl.classList.add('dark');
        moonIcon.classList.add('hidden');
        sunIcon.classList.remove('hidden');
        showToast('Switched to Dark Theme');
      }
    }

    function rerunTerminalSuite() {
      const terminal = document.getElementById('terminal-body');
      const status = document.getElementById('terminal-status');
      terminal.style.opacity = '0.45';
      status.textContent = '● RUNNING...';
      setTimeout(() => {
        terminal.style.opacity = '1';
        status.textContent = '● PASS (99.2%)';
        showToast('All Playwright & RAG CI suites passed (99.2%)');
      }, 320);
    }

    function copyText(text, message) {
      try {
        const tempInput = document.createElement('textarea');
        tempInput.value = text;
        tempInput.style.position = 'fixed';
        tempInput.style.opacity = '0';
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        showToast(message);
      } catch (err) {
        showToast('Please copy manually: ' + text);
      }
    }

    let toastTimeout;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      const toastMsg = document.getElementById('toast-message');
      toastMsg.textContent = msg;
      toast.classList.remove('translate-y-24', 'opacity-0');
      toast.classList.add('translate-y-0', 'opacity-100');

      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.remove('translate-y-0', 'opacity-100');
        toast.classList.add('translate-y-24', 'opacity-0');
      }, 2800);
    }

    const skillTabs = document.querySelectorAll('.skill-tab');
    const skillCards = document.querySelectorAll('.skill-card');

    skillTabs.forEach((btn) => {
      btn.addEventListener('click', () => {
        const selected = btn.getAttribute('data-filter');
        skillTabs.forEach((b) => {
          b.classList.remove('bg-emerald-500', 'text-slate-950', 'shadow-md', 'shadow-emerald-500/20', 'font-bold');
          b.classList.add('bg-white', 'dark:bg-slate-900', 'text-slate-700', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        });
        btn.classList.remove('bg-white', 'dark:bg-slate-900', 'text-slate-700', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        btn.classList.add('bg-emerald-500', 'text-slate-950', 'shadow-md', 'shadow-emerald-500/20', 'font-bold');

        skillCards.forEach((card) => {
          if (selected === 'all' || card.getAttribute('data-category') === selected) {
            card.classList.remove('hidden');
          } else {
            card.classList.add('hidden');
          }
        });
      });
    });

    const projTabs = document.querySelectorAll('.proj-tab');
    const projCards = document.querySelectorAll('.project-card');

    projTabs.forEach((btn) => {
      btn.addEventListener('click', () => {
        const domain = btn.getAttribute('data-domain');
        projTabs.forEach((b) => {
          b.classList.remove('bg-emerald-500', 'text-slate-950', 'shadow-md', 'shadow-emerald-500/20', 'font-bold');
          b.classList.add('bg-white', 'dark:bg-slate-900', 'text-slate-700', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        });
        btn.classList.remove('bg-white', 'dark:bg-slate-900', 'text-slate-700', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        btn.classList.add('bg-emerald-500', 'text-slate-950', 'shadow-md', 'shadow-emerald-500/20', 'font-bold');

        projCards.forEach((card) => {
          if (domain === 'all' || card.getAttribute('data-domain') === domain) {
            card.classList.remove('hidden');
          } else {
            card.classList.add('hidden');
          }
        });
      });
    });

    function openProjectModal(index) {
      const project = projectsData[index];
      if (!project) return;

      document.getElementById('modal-domain').textContent = project.domain;
      document.getElementById('modal-title').textContent = project.title;
      document.getElementById('modal-client').textContent = project.client;
      document.getElementById('modal-summary').textContent = project.summary;

      const techContainer = document.getElementById('modal-tech');
      techContainer.innerHTML = '';
      project.tech.forEach((t) => {
        const badge = document.createElement('span');
        badge.className = 'px-2.5 py-1 rounded-lg bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-xs font-mono font-medium';
        badge.textContent = t;
        techContainer.appendChild(badge);
      });

      const bulletsContainer = document.getElementById('modal-bullets');
      bulletsContainer.innerHTML = '';
      project.bullets.forEach((b) => {
        const li = document.createElement('li');
        li.textContent = b;
        bulletsContainer.appendChild(li);
      });

      const modal = document.getElementById('project-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProjectModal() {
      const modal = document.getElementById('project-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.getElementById('project-modal').addEventListener('click', (e) => {
      if (e.target.id === 'project-modal') closeProjectModal();
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeProjectModal();
    });
  </script>
</body>
</html>
