<!DOCTYPE html>
<html lang="en" class="scroll-smooth dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shubham Bidwai | Senior QA Automation & AI/LLM Testing Engineer</title>
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            slate: {
              950: '#060913',
            },
          },
        },
      },
    };
  </script>
</head>
<body class="bg-slate-950 text-slate-200 font-sans antialiased selection:bg-emerald-500/30 selection:text-emerald-200 overflow-x-hidden">

  <!-- Toast Notification Banner (Replaces alert()) -->
  <div id="toast" class="fixed bottom-6 right-6 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="flex items-center gap-3 bg-slate-900/95 backdrop-blur-md border border-emerald-500/40 text-slate-100 px-4 py-3 rounded-xl shadow-2xl shadow-emerald-950/50">
      <span class="flex h-6 w-6 items-center justify-center rounded-full bg-emerald-500/20 text-emerald-400">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
        </svg>
      </span>
      <span id="toast-message" class="text-sm font-medium">Copied to clipboard!</span>
    </div>
  </div>

  <!-- Sticky Glassmorphic Navigation -->
  <header class="sticky top-0 z-40 w-full bg-slate-950/80 backdrop-blur-xl border-b border-slate-800/80">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <!-- Brand Logo -->
      <a href="#top" class="flex items-center gap-2.5 group">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-500 to-cyan-500 flex items-center justify-center text-slate-950 font-extrabold text-base shadow-lg shadow-emerald-500/20 group-hover:scale-105 transition-transform">
          SB
        </div>
        <div>
          <span class="font-bold text-slate-100 tracking-tight text-base sm:text-lg block leading-none">Shubham Bidwai</span>
          <span class="text-[11px] font-mono text-emerald-400 tracking-wider uppercase">QA & AI Automation</span>
        </div>
      </a>

      <!-- Desktop Nav Links -->
      <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-400">
        <a href="#metrics" class="hover:text-emerald-400 transition-colors">Impact</a>
        <a href="#skills" class="hover:text-emerald-400 transition-colors">Skills</a>
        <a href="#experience" class="hover:text-emerald-400 transition-colors">Experience</a>
        <a href="#projects" class="hover:text-emerald-400 transition-colors">Projects</a>
        <a href="#education" class="hover:text-emerald-400 transition-colors">Education</a>
      </nav>

      <!-- Quick Recruiter CTA -->
      <div class="flex items-center gap-2 sm:gap-3">
        <button onclick="copyText('Shubhambidwai23@gmail.com', 'Email address copied!')" class="hidden sm:inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-200 text-xs font-medium border border-slate-700/80 transition-all active:scale-95">
          <svg class="w-3.5 h-3.5 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
          </svg>
          Copy Email
        </button>
        <a href="#contact-footer" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 text-slate-950 font-semibold text-xs sm:text-sm shadow-lg shadow-emerald-500/20 transition-all active:scale-95">
          <span>Hire / Contact</span>
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
          </svg>
        </a>
      </div>
    </div>

    <!-- Mobile Horizontal Scroll Nav -->
    <div class="md:hidden flex items-center gap-4 overflow-x-auto px-4 py-2.5 border-t border-slate-800/60 text-xs font-medium text-slate-400 no-scrollbar">
      <a href="#metrics" class="whitespace-nowrap hover:text-emerald-400">Impact</a>
      <a href="#skills" class="whitespace-nowrap hover:text-emerald-400">Skills</a>
      <a href="#experience" class="whitespace-nowrap hover:text-emerald-400">Experience</a>
      <a href="#projects" class="whitespace-nowrap hover:text-emerald-400">Projects</a>
      <a href="#education" class="whitespace-nowrap hover:text-emerald-400">Education</a>
    </div>
  </header>

  <!-- Main Content -->
  <main id="top" class="relative">
    <!-- Subtle Ambient Background Glows -->
    <div class="pointer-events-none absolute inset-x-0 top-0 -z-10 overflow-hidden">
      <div class="mx-auto max-w-6xl relative">
        <div class="absolute -top-24 -left-20 w-80 h-80 bg-emerald-500/15 rounded-full blur-3xl"></div>
        <div class="absolute top-28 right-0 w-96 h-96 bg-cyan-500/10 rounded-full blur-3xl"></div>
      </div>
    </div>

    <!-- 1. HERO SECTION -->
    <section class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-12 pb-16 sm:pt-20 sm:pb-24">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-8 items-center">
        <!-- Left Hero Copy -->
        <div class="lg:col-span-8 space-y-6">
          <!-- Open to Opportunities / Naukri Verified Badge -->
          <div class="inline-flex flex-wrap items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-emerald-500/10 border border-emerald-500/30 text-emerald-300 text-xs font-medium">
            <span class="relative flex h-2.5 w-2.5">
              <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
              <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
            </span>
            <span>Available for Senior QA & Automation Roles • Hinjewadi, Pune, India</span>
          </div>

          <div class="space-y-3">
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white leading-tight">
              Shubham <span class="bg-gradient-to-r from-emerald-400 via-teal-300 to-cyan-400 bg-clip-text text-transparent">Bidwai</span>
            </h1>
            <h2 class="text-lg sm:text-2xl font-semibold text-slate-200 tracking-tight">
              Senior Software Engineer <span class="text-emerald-400 mx-1">|</span> QA Automation &amp; AI/LLM Testing Specialist
            </h2>
          </div>

          <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-3xl">
            5+ years of experience driving <span class="text-emerald-400 font-semibold">99% defect-free releases</span> across Investment Banking &amp; Healthcare domains using <span class="text-slate-100 font-medium">Playwright, Selenium, Cypress, API Testing, and RAG/LLM validation</span>.
          </p>

          <!-- Location & Quick Info Pills -->
          <div class="flex flex-wrap items-center gap-3 text-xs sm:text-sm text-slate-400">
            <div class="flex items-center gap-1.5 bg-slate-900/90 border border-slate-800 px-3 py-1.5 rounded-xl">
              <svg class="w-4 h-4 text-emerald-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span>Hinjewadi, Pune, India</span>
            </div>
            <div class="flex items-center gap-1.5 bg-slate-900/90 border border-slate-800 px-3 py-1.5 rounded-xl">
              <svg class="w-4 h-4 text-cyan-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
              <span>STLC • BLC • Agile Scrum • CI/CD</span>
            </div>
          </div>

          <!-- Primary & Secondary Contact CTAs -->
          <div class="pt-2 flex flex-wrap items-center gap-3">
            <a href="mailto:Shubhambidwai23@gmail.com" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-cyan-500 hover:from-emerald-400 hover:to-cyan-400 text-slate-950 font-bold text-sm shadow-lg shadow-emerald-500/25 transition-all active:scale-95">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
              <span>Shubhambidwai23@gmail.com</span>
            </a>

            <button onclick="copyText('Shubhambidwai23@gmail.com', 'Email copied: Shubhambidwai23@gmail.com')" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-100 font-medium text-sm border border-slate-700 transition-all active:scale-95">
              <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
              <span>Copy Email</span>
            </button>

            <a href="tel:+919185292818" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-100 font-medium text-sm border border-slate-700 transition-all active:scale-95">
              <svg class="w-4 h-4 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
              <span>+91 9185292818</span>
            </a>

            <a href="#projects" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-300 font-semibold text-sm border border-emerald-500/30 transition-all active:scale-95">
              <span>Jump to Projects</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
          </div>
        </div>

        <!-- Right Hero Terminal / QA Execution Card -->
        <div class="lg:col-span-4">
          <div class="rounded-2xl bg-slate-900/90 border border-slate-800 shadow-2xl overflow-hidden">
            <div class="flex items-center justify-between px-4 py-3 bg-slate-950 border-b border-slate-800">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-full bg-rose-500/80"></span>
                <span class="w-3 h-3 rounded-full bg-amber-400/80"></span>
                <span class="w-3 h-3 rounded-full bg-emerald-500/80"></span>
              </div>
              <span class="text-xs font-mono text-slate-400">playwright-rag-suite.spec.ts</span>
            </div>
            <div class="p-5 font-mono text-xs sm:text-[13px] space-y-2.5 leading-relaxed">
              <div class="text-slate-400">// Automated Quality &amp; AI Validation</div>
              <div>
                <span class="text-cyan-400">const</span> <span class="text-slate-100">engineer</span> = {
              </div>
              <div class="pl-4">
                <span class="text-emerald-400">role</span>: <span class="text-amber-300">'Senior QA Automation'</span>,
              </div>
              <div class="pl-4">
                <span class="text-emerald-400">stack</span>: [<span class="text-amber-300">'Playwright'</span>, <span class="text-amber-300">'Selenium'</span>, <span class="text-amber-300">'Cypress'</span>],
              </div>
              <div class="pl-4">
                <span class="text-emerald-400">aiValidation</span>: [<span class="text-amber-300">'LLM'</span>, <span class="text-amber-300">'RAG'</span>, <span class="text-amber-300">'Prompts'</span>],
              </div>
              <div class="pl-4">
                <span class="text-emerald-400">releaseQuality</span>: <span class="text-cyan-300">'99% Defect-Free'</span>
              </div>
              <div>};</div>
              <div class="pt-2 border-t border-slate-800/80 flex items-center justify-between text-[11px]">
                <span class="text-emerald-400 flex items-center gap-1.5">
                  <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                  All 600+ Test Cases Passing
                </span>
                <span class="text-slate-500">CI/CD Ready</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. KEY IMPACT METRICS STRIP -->
    <section id="metrics" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
        <!-- Metric 1 -->
        <div class="rounded-2xl bg-slate-900/75 border border-slate-800/90 hover:border-emerald-500/40 p-5 transition-all hover:-translate-y-1">
          <div class="text-2xl sm:text-3xl font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">5+</div>
          <div class="mt-1.5 text-xs sm:text-sm font-semibold text-slate-200">Years Experience</div>
          <div class="mt-0.5 text-[11px] text-slate-400">Manual &amp; Automation</div>
        </div>

        <!-- Metric 2 -->
        <div class="rounded-2xl bg-slate-900/75 border border-slate-800/90 hover:border-emerald-500/40 p-5 transition-all hover:-translate-y-1">
          <div class="text-2xl sm:text-3xl font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">99%</div>
          <div class="mt-1.5 text-xs sm:text-sm font-semibold text-slate-200">Defect-Free Release Quality</div>
          <div class="mt-0.5 text-[11px] text-slate-400">Enterprise Production</div>
        </div>

        <!-- Metric 3 -->
        <div class="rounded-2xl bg-slate-900/75 border border-slate-800/90 hover:border-emerald-500/40 p-5 transition-all hover:-translate-y-1">
          <div class="text-2xl sm:text-3xl font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">60%</div>
          <div class="mt-1.5 text-xs sm:text-sm font-semibold text-slate-200">Test Cases Automated</div>
          <div class="mt-0.5 text-[11px] text-slate-400">Reduced Manual Effort</div>
        </div>

        <!-- Metric 4 -->
        <div class="rounded-2xl bg-slate-900/75 border border-slate-800/90 hover:border-emerald-500/40 p-5 transition-all hover:-translate-y-1">
          <div class="text-2xl sm:text-3xl font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">35%</div>
          <div class="mt-1.5 text-xs sm:text-sm font-semibold text-slate-200">Increased Test Coverage</div>
          <div class="mt-0.5 text-[11px] text-slate-400">E2E &amp; Cross-Browser</div>
        </div>

        <!-- Metric 5 -->
        <div class="rounded-2xl bg-slate-900/75 border border-slate-800/90 hover:border-emerald-500/40 p-5 transition-all hover:-translate-y-1">
          <div class="text-2xl sm:text-3xl font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">15%</div>
          <div class="mt-1.5 text-xs sm:text-sm font-semibold text-slate-200">Faster Release Cycles</div>
          <div class="mt-0.5 text-[11px] text-slate-400">CI/CD Nightly Suites</div>
        </div>

        <!-- Metric 6 -->
        <div class="rounded-2xl bg-slate-900/75 border border-slate-800/90 hover:border-emerald-500/40 p-5 transition-all hover:-translate-y-1">
          <div class="text-xl sm:text-2xl font-extrabold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">600+ / 300+</div>
          <div class="mt-1.5 text-xs sm:text-sm font-semibold text-slate-200">Test Cases &amp; Defects Managed</div>
          <div class="mt-0.5 text-[11px] text-slate-400">JIRA &amp; Mantis</div>
        </div>
      </div>
    </section>

    <!-- 3. TECHNICAL SKILLS MATRIX -->
    <section id="skills" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-8">
        <div>
          <span class="text-xs font-mono uppercase tracking-widest text-emerald-400">Core Competencies</span>
          <h2 class="text-2xl sm:text-3xl font-bold text-white mt-1">Technical Skills Matrix</h2>
          <p class="text-slate-400 text-sm mt-1">Filter across modern UI automation, AI/LLM response validation, API testing, and CI/CD tooling.</p>
        </div>

        <!-- Interactive Category Tabs -->
        <div id="skill-filters" class="flex flex-wrap gap-2">
          <button data-filter="all" class="skill-tab active px-3.5 py-2 rounded-xl text-xs font-semibold bg-emerald-500 text-slate-950 shadow-md shadow-emerald-500/20 transition-all">
            All
          </button>
          <button data-filter="automation" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-slate-300 hover:bg-slate-800 border border-slate-800 transition-all">
            Automation &amp; Testing
          </button>
          <button data-filter="ai" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-slate-300 hover:bg-slate-800 border border-slate-800 transition-all">
            AI &amp; LLM Testing
          </button>
          <button data-filter="api" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-slate-300 hover:bg-slate-800 border border-slate-800 transition-all">
            API &amp; Database
          </button>
          <button data-filter="devops" class="skill-tab px-3.5 py-2 rounded-xl text-xs font-semibold bg-slate-900 text-slate-300 hover:bg-slate-800 border border-slate-800 transition-all">
            Languages &amp; CI/CD
          </button>
        </div>
      </div>

      <!-- Skills Grid -->
      <div id="skills-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Category 1: Automation Tools -->
        <div data-category="automation" class="skill-card rounded-2xl bg-slate-900/70 border border-slate-800 p-6 transition-all hover:border-emerald-500/40">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
              </svg>
            </div>
            <div>
              <h3 class="text-base sm:text-lg font-bold text-white">Automation &amp; Testing Frameworks</h3>
              <p class="text-xs text-slate-400">End-to-End, Cross-Browser &amp; BDD Architecture</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-emerald-500/30 text-emerald-300 text-xs font-medium">Playwright (TypeScript/JavaScript)</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Selenium WebDriver</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Cypress</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">TestNG</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Maven</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Page Object Model (POM)</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">BDD (Cucumber)</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-300 text-xs font-medium">Functional, Regression, Smoke &amp; Sanity</span>
          </div>
        </div>

        <!-- Category 2: AI & LLM Testing -->
        <div data-category="ai" class="skill-card rounded-2xl bg-slate-900/70 border border-slate-800 p-6 transition-all hover:border-cyan-500/40">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </div>
            <div>
              <h3 class="text-base sm:text-lg font-bold text-white">AI &amp; LLM Testing</h3>
              <p class="text-xs text-slate-400">Next-Gen GenAI &amp; Retrieval Quality Assurance</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-cyan-500/30 text-cyan-300 text-xs font-medium">Generative AI</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-cyan-500/30 text-cyan-300 text-xs font-medium">LLM Testing</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Prompt Testing</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">RAG (Retrieval-Augmented Generation) Testing</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">AI Response Validation</span>
          </div>
        </div>

        <!-- Category 3: API & Database -->
        <div data-category="api" class="skill-card rounded-2xl bg-slate-900/70 border border-slate-800 p-6 transition-all hover:border-emerald-500/40">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-teal-500/15 border border-teal-500/30 flex items-center justify-center text-teal-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4" />
              </svg>
            </div>
            <div>
              <h3 class="text-base sm:text-lg font-bold text-white">API &amp; Database Validation</h3>
              <p class="text-xs text-slate-400">Service Contracts, Payloads &amp; Data Integrity</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-emerald-500/30 text-emerald-300 text-xs font-medium">Rest Assured</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Postman</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">SOAPUI</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Swagger</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">MySQL</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">SQL Server</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Oracle</span>
          </div>
        </div>

        <!-- Category 4: Languages & DevOps -->
        <div data-category="devops" class="skill-card rounded-2xl bg-slate-900/70 border border-slate-800 p-6 transition-all hover:border-cyan-500/40">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-indigo-500/15 border border-indigo-500/30 flex items-center justify-center text-indigo-400">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
            </div>
            <div>
              <h3 class="text-base sm:text-lg font-bold text-white">Languages, CI/CD &amp; Management</h3>
              <p class="text-xs text-slate-400">Scripting, Continuous Integration &amp; Defect Tracking</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Java</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">JavaScript</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">TypeScript</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">HTML / XML / JSON</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-emerald-500/30 text-emerald-300 text-xs font-medium">Jenkins (Nightly CI/CD)</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">GitHub</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">JIRA &amp; Mantis</span>
            <span class="px-3 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Windows &amp; Linux</span>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. CAREER TIMELINE (EXPERIENCE) -->
    <section id="experience" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 border-t border-slate-900">
      <div class="mb-10">
        <span class="text-xs font-mono uppercase tracking-widest text-emerald-400">Career Progression</span>
        <h2 class="text-2xl sm:text-3xl font-bold text-white mt-1">Professional Experience</h2>
        <p class="text-slate-400 text-sm mt-1">5+ years of progressive quality engineering impact across Pune's leading technology enterprises.</p>
      </div>

      <div class="relative border-l-2 border-slate-800 ml-3 sm:ml-6 space-y-8">
        <!-- Role 1: R Systems -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-emerald-500 ring-4 ring-slate-950"></span>
          <div class="rounded-2xl bg-slate-900/80 border border-emerald-500/30 p-6 shadow-lg">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg sm:text-xl font-bold text-white">Senior Software Engineer</h3>
                <p class="text-emerald-400 font-medium text-sm">R Systems International Pvt Ltd, Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 font-mono text-xs font-semibold">
                Nov 2025 – Present
              </span>
            </div>
            <p class="text-slate-300 text-sm leading-relaxed">
              Functional, regression, integration, and UAT across releases; Playwright + TypeScript E2E automation achieving <span class="text-emerald-400 font-semibold">99% defect-free release quality</span>.
            </p>
          </div>
        </div>

        <!-- Role 2: eClerx -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-cyan-500 ring-4 ring-slate-950"></span>
          <div class="rounded-2xl bg-slate-900/60 border border-slate-800 hover:border-slate-700 p-6 transition-colors">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg sm:text-xl font-bold text-white">Senior Analyst</h3>
                <p class="text-cyan-400 font-medium text-sm">eClerx, Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-800 text-slate-300 font-mono text-xs">
                Mar 2025 – Nov 2025
              </span>
            </div>
            <p class="text-slate-300 text-sm leading-relaxed">
              STLC &amp; BLC ownership with Devs &amp; BAs; critical bug resolution boosting accuracy to <span class="text-cyan-400 font-semibold">99%</span> and cutting testing time.
            </p>
          </div>
        </div>

        <!-- Role 3: Montcrest -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-600 ring-4 ring-slate-950"></span>
          <div class="rounded-2xl bg-slate-900/60 border border-slate-800 hover:border-slate-700 p-6 transition-colors">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg sm:text-xl font-bold text-white">Software Engineer</h3>
                <p class="text-slate-300 font-medium text-sm">Montcrest Software Pvt Ltd, Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-800 text-slate-300 font-mono text-xs">
                Mar 2024 – Mar 2025
              </span>
            </div>
            <p class="text-slate-300 text-sm leading-relaxed">
              JIRA test management and Jenkins nightly freestyle regression suites with daily build monitoring.
            </p>
          </div>
        </div>

        <!-- Role 4: Synergy Technology Services -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-600 ring-4 ring-slate-950"></span>
          <div class="rounded-2xl bg-slate-900/60 border border-slate-800 hover:border-slate-700 p-6 transition-colors">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg sm:text-xl font-bold text-white">Software Engineer</h3>
                <p class="text-slate-300 font-medium text-sm">Synergy Technology Services, Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-800 text-slate-300 font-mono text-xs">
                Mar 2022 – Feb 2024
              </span>
            </div>
            <p class="text-slate-300 text-sm leading-relaxed">
              Functional, regression, smoke, and sanity test execution; defect tracking &amp; retesting in JIRA.
            </p>
          </div>
        </div>

        <!-- Role 5: Rising Phoenix Infotech -->
        <div class="relative pl-7 sm:pl-10">
          <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-600 ring-4 ring-slate-950"></span>
          <div class="rounded-2xl bg-slate-900/60 border border-slate-800 hover:border-slate-700 p-6 transition-colors">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
              <div>
                <h3 class="text-lg sm:text-xl font-bold text-white">Jr. Software Engineer</h3>
                <p class="text-slate-300 font-medium text-sm">Rising Phoenix Infotech, Pune</p>
              </div>
              <span class="inline-flex items-center self-start px-3 py-1 rounded-full bg-slate-800 text-slate-300 font-mono text-xs">
                Feb 2021 – Mar 2022
              </span>
            </div>
            <p class="text-slate-300 text-sm leading-relaxed">
              Requirement analysis and functional test case design.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. FEATURED PROJECTS (EXPANDABLE CASE STUDY CARDS + MODAL) -->
    <section id="projects" class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 border-t border-slate-900">
      <div class="mb-10">
        <span class="text-xs font-mono uppercase tracking-widest text-emerald-400">Enterprise Case Studies</span>
        <h2 class="text-2xl sm:text-3xl font-bold text-white mt-1">Featured Projects</h2>
        <p class="text-slate-400 text-sm mt-1">Click any project card to expand full testing architecture or inspect the detailed case study modal.</p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Project 1: Darwin CX -->
        <article class="rounded-2xl bg-slate-900/80 border border-slate-800 hover:border-emerald-500/40 p-6 flex flex-col justify-between transition-all shadow-xl">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <span class="px-3 py-1 rounded-lg bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-semibold">
                Investment Banking
              </span>
              <span class="text-xs font-mono text-slate-400">Darwin Canada</span>
            </div>

            <h3 class="text-xl font-bold text-white mb-2">Darwin CX</h3>
            <p class="text-slate-300 text-sm leading-relaxed mb-4">
              Validated AI-generated responses and prompt-driven workflows using RAG solutions; built scalable cross-browser Playwright POM frameworks integrated into CI pipelines for capital markets and M&amp;A platforms.
            </p>

            <!-- Tech Stack Pills -->
            <div class="flex flex-wrap gap-1.5 mb-5">
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-emerald-300 text-[11px] font-mono">Playwright (JS)</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Selenium (Java)</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Cypress</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Rest Assured</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-cyan-500/30 text-cyan-300 text-[11px] font-mono">AI/LLM &amp; RAG Validation</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">CI/CD</span>
            </div>

            <!-- Expandable Details -->
            <div id="proj-details-1" class="hidden pt-3 pb-4 border-t border-slate-800/80 text-xs text-slate-400 space-y-2">
              <p><strong class="text-slate-200">Domain Scope:</strong> Corporate Managerial Solutions, M&amp;A Advisory, Equity &amp; Debt Capital Markets, Leveraged Finance.</p>
              <p><strong class="text-slate-200">QA Execution:</strong> Cross-browser E2E testing across Chrome, Firefox, and WebKit; root-cause debugging in JIRA; continuous CI pipeline execution.</p>
            </div>
          </div>

          <div class="pt-3 border-t border-slate-800/80 flex items-center justify-between gap-2">
            <button onclick="toggleProjectDetails('proj-details-1', this)" class="text-xs font-semibold text-emerald-400 hover:text-emerald-300 inline-flex items-center gap-1 py-1.5">
              <span>Expand Architecture</span>
              <svg class="w-3.5 h-3.5 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <button onclick="openProjectModal(0)" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-medium transition-colors">
              Full Case Study
            </button>
          </div>
        </article>

        <!-- Project 2: Confirmation Manager -->
        <article class="rounded-2xl bg-slate-900/80 border border-slate-800 hover:border-cyan-500/40 p-6 flex flex-col justify-between transition-all shadow-xl">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <span class="px-3 py-1 rounded-lg bg-cyan-500/15 border border-cyan-500/30 text-cyan-300 text-xs font-semibold">
                Investment Banking
              </span>
              <span class="text-xs font-mono text-slate-400">Bank of Montreal / Montrio</span>
            </div>

            <h3 class="text-xl font-bold text-white mb-2">Confirmation Manager</h3>
            <p class="text-slate-300 text-sm leading-relaxed mb-4">
              Engineered modular E2E regression suites across Chrome, Firefox, and WebKit; performed root-cause analysis and continuous CI/CD validation for corporate and capital markets transactions.
            </p>

            <!-- Tech Stack Pills -->
            <div class="flex flex-wrap gap-1.5 mb-5">
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-cyan-300 text-[11px] font-mono">Playwright (JS)</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Selenium (Java)</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Cypress</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Rest Assured</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Performance Testing</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">CI/CD</span>
            </div>

            <!-- Expandable Details -->
            <div id="proj-details-2" class="hidden pt-3 pb-4 border-t border-slate-800/80 text-xs text-slate-400 space-y-2">
              <p><strong class="text-slate-200">Domain Scope:</strong> Corporate &amp; Sponsor Transactions, Structured Financing, Derivatives &amp; Institutional Confirmations.</p>
              <p><strong class="text-slate-200">QA Execution:</strong> Scalable Page Object Model design, API &amp; performance verification, test environment management &amp; quality metrics tracking.</p>
            </div>
          </div>

          <div class="pt-3 border-t border-slate-800/80 flex items-center justify-between gap-2">
            <button onclick="toggleProjectDetails('proj-details-2', this)" class="text-xs font-semibold text-cyan-400 hover:text-cyan-300 inline-flex items-center gap-1 py-1.5">
              <span>Expand Architecture</span>
              <svg class="w-3.5 h-3.5 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <button onclick="openProjectModal(1)" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-medium transition-colors">
              Full Case Study
            </button>
          </div>
        </article>

        <!-- Project 3: Virtual Care Hub -->
        <article class="rounded-2xl bg-slate-900/80 border border-slate-800 hover:border-teal-500/40 p-6 flex flex-col justify-between transition-all shadow-xl">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <span class="px-3 py-1 rounded-lg bg-teal-500/15 border border-teal-500/30 text-teal-300 text-xs font-semibold">
                Healthcare / Telehealth
              </span>
              <span class="text-xs font-mono text-slate-400">U.S. Healthcare</span>
            </div>

            <h3 class="text-xl font-bold text-white mb-2">Virtual Care Hub</h3>
            <p class="text-slate-300 text-sm leading-relaxed mb-4">
              Executed 500+ test cases with 98% accuracy and 100% usability compliance for a COVID-19 telehealth rollout serving 100+ providers, supporting a 35% rise in virtual consultations and a Cigna Presidential Innovation Award.
            </p>

            <!-- Tech Stack Pills -->
            <div class="flex flex-wrap gap-1.5 mb-5">
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-teal-300 text-[11px] font-mono">BDD Cucumber</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">TestNG</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Hybrid POM Framework</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Postman &amp; Swagger</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-950 border border-slate-800 text-slate-300 text-[11px] font-mono">Database Testing</span>
            </div>

            <!-- Expandable Details -->
            <div id="proj-details-3" class="hidden pt-3 pb-4 border-t border-slate-800/80 text-xs text-slate-400 space-y-2">
              <p><strong class="text-slate-200">Recognition:</strong> Delivered ahead of schedule and under budget, securing the Cigna Presidential Innovation Award.</p>
              <p><strong class="text-slate-200">QA Execution:</strong> Agile Scrum user story grooming, RCA &amp; defect triage meetings, API &amp; backend database validation across major/minor releases.</p>
            </div>
          </div>

          <div class="pt-3 border-t border-slate-800/80 flex items-center justify-between gap-2">
            <button onclick="toggleProjectDetails('proj-details-3', this)" class="text-xs font-semibold text-teal-400 hover:text-teal-300 inline-flex items-center gap-1 py-1.5">
              <span>Expand Architecture</span>
              <svg class="w-3.5 h-3.5 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <button onclick="openProjectModal(2)" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-medium transition-colors">
              Full Case Study
            </button>
          </div>
        </article>
      </div>
    </section>

    <!-- 6. EDUCATION & PERSONAL INFO + NAUKRI RECRUITER CONTACT FOOTER -->
    <footer id="education" class="border-t border-slate-800/80 bg-slate-950/90">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-12">
          <!-- Education Card -->
          <div class="rounded-2xl bg-slate-900/70 border border-slate-800 p-6">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
                </svg>
              </div>
              <div>
                <span class="text-xs font-mono uppercase tracking-wider text-emerald-400">Academic Background</span>
                <h3 class="text-lg font-bold text-white">Education</h3>
              </div>
            </div>
            <p class="text-slate-100 font-semibold text-base">Bachelor of Engineering (B.E.) — First Class (2017)</p>
            <p class="text-slate-400 text-sm mt-1">Dr. Babasaheb Ambedkar Marathwada University (BAMU), Chhatrapati Sambhajinagar (Aurangabad), Maharashtra.</p>
          </div>

          <!-- Personal Details & Languages Card -->
          <div class="rounded-2xl bg-slate-900/70 border border-slate-800 p-6">
            <div class="flex items-center gap-3 mb-3">
              <div class="w-10 h-10 rounded-xl bg-cyan-500/15 border border-cyan-500/30 flex items-center justify-center text-cyan-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5h12M9 3v2m1.048 9.5A18.022 18.022 0 016.412 9m6.088 9h7M11 21l5-10 5 10M12.751 5C11.783 10.77 8.07 15.61 3 18.129" />
                </svg>
              </div>
              <div>
                <span class="text-xs font-mono uppercase tracking-wider text-cyan-400">Profile Details</span>
                <h3 class="text-lg font-bold text-white">Languages &amp; Location</h3>
              </div>
            </div>
            <div class="flex flex-wrap items-center gap-2 mt-2">
              <span class="text-xs text-slate-400 mr-1">Languages Known:</span>
              <span class="px-3 py-1 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">English</span>
              <span class="px-3 py-1 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Hindi</span>
              <span class="px-3 py-1 rounded-xl bg-slate-950 border border-slate-800 text-slate-200 text-xs font-medium">Marathi</span>
            </div>
            <p class="text-slate-400 text-sm mt-3">Current Base: <span class="text-slate-200 font-medium">Hinjewadi, Pune, Maharashtra, India</span></p>
          </div>
        </div>

        <!-- Direct Recruiter Contact Bar for Naukri.com -->
        <div id="contact-footer" class="rounded-2xl bg-gradient-to-r from-slate-900 via-slate-900 to-emerald-950/40 border border-emerald-500/30 p-6 sm:p-8 shadow-2xl">
          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
            <div>
              <div class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-wider text-emerald-400 mb-1">
                <span>Naukri.com Recruiter Direct Connect</span>
              </div>
              <h3 class="text-xl sm:text-2xl font-bold text-white">Ready to accelerate your QA Automation &amp; AI Testing?</h3>
              <p class="text-slate-400 text-sm mt-1">Reach out directly via email or phone, or copy contact details with one click.</p>
            </div>

            <div class="flex flex-wrap items-center gap-3">
              <a href="mailto:Shubhambidwai23@gmail.com" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-xs sm:text-sm transition-all active:scale-95">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
                <span>Shubhambidwai23@gmail.com</span>
              </a>

              <button onclick="copyText('Shubhambidwai23@gmail.com', 'Email copied to clipboard!')" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-slate-950 hover:bg-slate-800 text-slate-200 border border-slate-700 text-xs sm:text-sm font-medium transition-all active:scale-95">
                <span>Copy Email</span>
              </button>

              <button onclick="copyText('+91 9185292818', 'Phone number copied: +91 9185292818')" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-slate-950 hover:bg-slate-800 text-cyan-300 border border-slate-700 text-xs sm:text-sm font-medium transition-all active:scale-95">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                </svg>
                <span>+91 9185292818</span>
              </button>
            </div>
          </div>
        </div>

        <div class="mt-8 pt-6 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© 2026 Shubham Bidwai. Senior QA Automation &amp; AI/LLM Testing Engineer.</p>
          <p>Hinjewadi, Pune • Built for Recruiter &amp; Naukri Profile Showcase</p>
        </div>
      </div>
    </footer>
  </main>

  <!-- Project Case Study Modal -->
  <div id="project-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
    <div class="relative w-full max-w-2xl rounded-2xl bg-slate-900 border border-slate-700 shadow-2xl overflow-hidden animate-fadeIn">
      <div class="flex items-center justify-between px-6 py-4 bg-slate-950 border-b border-slate-800">
        <div>
          <span id="modal-domain" class="text-xs font-mono uppercase tracking-wider text-emerald-400">Domain</span>
          <h3 id="modal-title" class="text-xl font-bold text-white">Project Title</h3>
        </div>
        <button onclick="closeProjectModal()" class="p-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-400 hover:text-white transition-colors" aria-label="Close modal">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="p-6 space-y-5 max-h-[75vh] overflow-y-auto">
        <div class="flex flex-wrap items-center gap-3 text-xs">
          <span class="px-3 py-1 rounded-lg bg-slate-950 border border-slate-800 text-slate-300">
            Client: <strong id="modal-client" class="text-white">Client</strong>
          </span>
        </div>
        <div>
          <h4 class="text-xs font-mono uppercase tracking-wider text-slate-400 mb-1.5">Overview &amp; Impact</h4>
          <p id="modal-summary" class="text-slate-200 text-sm leading-relaxed"></p>
        </div>
        <div>
          <h4 class="text-xs font-mono uppercase tracking-wider text-slate-400 mb-2">Technology Stack</h4>
          <div id="modal-tech" class="flex flex-wrap gap-2"></div>
        </div>
        <div>
          <h4 class="text-xs font-mono uppercase tracking-wider text-slate-400 mb-2">Key Engineering &amp; QA Contributions</h4>
          <ul id="modal-bullets" class="space-y-2 text-sm text-slate-300 list-disc pl-5"></ul>
        </div>
      </div>
      <div class="px-6 py-4 bg-slate-950 border-t border-slate-800 flex justify-end">
        <button onclick="closeProjectModal()" class="px-4 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-semibold text-xs sm:text-sm transition-colors">
          Close Case Study
        </button>
      </div>
    </div>
  </div>

  <!-- Interactive Scripts -->
  <script>
    // Project Data for Interactive Case Study Modal
    const projectsData = [
      {
        title: 'Darwin CX',
        client: 'Darwin Canada',
        domain: 'Investment Banking',
        summary: 'Validated AI-generated responses and prompt-driven workflows using RAG solutions; built scalable cross-browser Playwright POM frameworks integrated into CI pipelines for capital markets and M&A platforms.',
        tech: ['Playwright (JS)', 'Selenium (Java)', 'Cypress', 'Rest Assured', 'AI/LLM & RAG Validation', 'CI/CD'],
        bullets: [
          'Leveraged AI/LLM and RAG-based solutions to validate AI-generated responses and test prompt-driven workflows.',
          'Designed and executed automated end-to-end, functional, and regression suites using Playwright (JavaScript) across Chrome, Firefox, and WebKit.',
          'Architected scalable, reusable Page Object Model (POM) test frameworks integrated directly into CI/CD pipelines.',
          'Performed root-cause analysis on test failures and tracked reproducible defects in JIRA across M&A, Equity, and Debt Capital Markets modules.'
        ]
      },
      {
        title: 'Confirmation Manager',
        client: 'Bank of Montreal / Montrio',
        domain: 'Investment Banking',
        summary: 'Engineered modular E2E regression suites across Chrome, Firefox, and WebKit; performed root-cause analysis and continuous CI/CD validation for corporate and capital markets transactions.',
        tech: ['Playwright (JS)', 'Selenium (Java)', 'Cypress', 'Rest Assured', 'Performance Testing', 'CI/CD'],
        bullets: [
          'Built modular, cross-browser automated test suites in Playwright and Selenium covering institutional capital markets and financing workflows.',
          'Executed Rest Assured API verification alongside UI regression and performance testing.',
          'Integrated automated suites into CI/CD pipelines for continuous validation and test environment management.',
          'Partnered with cross-functional engineering teams to improve quality metrics and accelerate regression cycles.'
        ]
      },
      {
        title: 'Virtual Care Hub',
        client: 'U.S. Healthcare',
        domain: 'Healthcare / Telehealth',
        summary: 'Executed 500+ test cases with 98% accuracy and 100% usability compliance for a COVID-19 telehealth rollout serving 100+ providers, supporting a 35% rise in virtual consultations and a Cigna Presidential Innovation Award.',
        tech: ['BDD Cucumber', 'TestNG', 'Hybrid POM Framework', 'Postman', 'Swagger', 'Database Testing'],
        bullets: [
          'Designed and executed 500+ test cases achieving 98% test accuracy and 100% compliance with usability standards.',
          'Validated RESTful APIs using Postman & Swagger and verified backend healthcare records via SQL database testing.',
          'Developed automated scripts using TestNG annotations and Hybrid Page Object Model design patterns.',
          'Participated in Agile Scrum grooming, sprint planning, daily stand-ups, and root-cause defect triage meetings.'
        ]
      }
    ];

    // Copy to clipboard helper with fallback for iFrames & Toast feedback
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
        showToast('Could not copy automatically. Please copy: ' + text);
      }
    }

    // Toast notification controller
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
      }, 3000);
    }

    // Interactive Skill Matrix Filtering
    const filterButtons = document.querySelectorAll('.skill-tab');
    const skillCards = document.querySelectorAll('.skill-card');

    filterButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        const selected = btn.getAttribute('data-filter');

        // Update active button styles
        filterButtons.forEach((b) => {
          b.classList.remove('bg-emerald-500', 'text-slate-950', 'shadow-md', 'shadow-emerald-500/20');
          b.classList.add('bg-slate-900', 'text-slate-300', 'border', 'border-slate-800');
        });
        btn.classList.remove('bg-slate-900', 'text-slate-300', 'border', 'border-slate-800');
        btn.classList.add('bg-emerald-500', 'text-slate-950', 'shadow-md', 'shadow-emerald-500/20');

        // Filter cards
        skillCards.forEach((card) => {
          if (selected === 'all' || card.getAttribute('data-category') === selected) {
            card.classList.remove('hidden');
          } else {
            card.classList.add('hidden');
          }
        });
      });
    });

    // Inline Project Card Expand/Collapse
    function toggleProjectDetails(detailsId, buttonEl) {
      const details = document.getElementById(detailsId);
      const label = buttonEl.querySelector('span');
      const icon = buttonEl.querySelector('svg');
      const isHidden = details.classList.contains('hidden');

      if (isHidden) {
        details.classList.remove('hidden');
        label.textContent = 'Hide Architecture';
        icon.classList.add('rotate-180');
      } else {
        details.classList.add('hidden');
        label.textContent = 'Expand Architecture';
        icon.classList.remove('rotate-180');
      }
    }

    // Modal Controls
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
        badge.className = 'px-2.5 py-1 rounded-lg bg-slate-950 border border-emerald-500/30 text-emerald-300 text-xs font-mono';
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

    // Close modal on backdrop click or Escape key
    document.getElementById('project-modal').addEventListener('click', (e) => {
      if (e.target.id === 'project-modal') closeProjectModal();
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeProjectModal();
    });
  </script>
</body>
</html>
