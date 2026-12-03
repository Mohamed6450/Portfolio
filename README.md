<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mohamed Rokaya — Medical AI Data Annotator, Clinical Reviewer & Biostatistician</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            navy: '#0f172a',
            tealmed: '#0d9488',
            indigomed: '#2563eb',
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
    }
    .glass-nav {
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
    }
    .tab-transition {
      transition: all 0.22s cubic-bezier(0.16, 1, 0.3, 1);
    }
  </style>
</head>
<body class="bg-slate-50 text-[#0f172a] dark:bg-slate-950 dark:text-slate-100 antialiased selection:bg-teal-600 selection:text-white transition-colors duration-200">

  <!-- Toast Notification Banner (No alert() used) -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden transform transition-all duration-300 translate-y-2 opacity-0">
    <div class="flex items-center gap-3 px-4 py-3 rounded-xl shadow-xl border border-teal-200 dark:border-teal-800 bg-white dark:bg-slate-900 text-sm font-medium text-slate-800 dark:text-slate-100">
      <span class="flex h-2.5 w-2.5 rounded-full bg-teal-500"></span>
      <span id="toast-message">Copied to clipboard</span>
    </div>
  </div>

  <!-- Reference Preview Modal -->
  <div id="ref-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/60 backdrop-blur-sm">
    <div class="w-full max-w-2xl rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 border-b border-slate-200 dark:border-slate-800 bg-slate-50/80 dark:bg-slate-900/80">
        <div>
          <span id="modal-tag" class="text-[11px] font-semibold uppercase tracking-wider text-teal-600 dark:text-teal-400">VERIFIED REFERENCE ARTIFACT</span>
          <h3 id="modal-title" class="text-lg font-bold text-slate-900 dark:text-white mt-0.5">Artifact Title</h3>
        </div>
        <button onclick="closeRefModal()" class="p-2 rounded-lg text-slate-500 hover:text-slate-800 dark:hover:text-white hover:bg-slate-200/60 dark:hover:bg-slate-800 transition" aria-label="Close modal">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="modal-body" class="p-6 text-sm text-slate-700 dark:text-slate-300 space-y-4 max-h-[72vh] overflow-y-auto leading-relaxed"></div>
      <div class="px-6 py-4 border-t border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-900/60 flex flex-wrap items-center justify-between gap-3">
        <button id="modal-copy-btn" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-200/80 dark:bg-slate-800 text-slate-800 dark:text-slate-200 hover:bg-slate-300 dark:hover:bg-slate-700 transition">
          Copy Citation Summary
        </button>
        <div class="flex items-center gap-2">
          <a id="modal-ext-link" href="https://surgery-delta.vercel.app/" target="_blank" rel="noopener noreferrer" class="hidden px-4 py-2 rounded-xl text-xs font-semibold bg-teal-600 text-white hover:bg-teal-700 transition">
            Open Live Resource &rarr;
          </a>
          <button onclick="closeRefModal()" class="px-4 py-2 rounded-xl text-xs font-semibold bg-[#0f172a] dark:bg-slate-700 text-white hover:opacity-90 transition">
            Close
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Sticky Top Navigation Bar -->
  <header class="sticky top-0 z-40 glass-nav bg-white/85 dark:bg-slate-950/85 border-b border-slate-200/80 dark:border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Brand / Monogram -->
        <a href="#overview" class="flex items-center gap-3 group">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-teal-600 to-blue-600 text-white font-bold text-sm flex items-center justify-center shadow-sm group-hover:scale-105 transition">
            MR
          </div>
          <div class="leading-tight">
            <span class="block font-bold text-sm sm:text-base tracking-tight text-slate-900 dark:text-white">Mohamed Rokaya</span>
            <span class="hidden sm:block text-[11px] font-medium text-slate-500 dark:text-slate-400">Clinical AI &amp; Biostatistics</span>
          </div>
        </a>

        <!-- Desktop Anchor Navigation -->
        <nav class="hidden md:flex items-center gap-1 bg-slate-100/90 dark:bg-slate-900/90 p-1 rounded-xl border border-slate-200/70 dark:border-slate-800">
          <a href="#overview" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold text-slate-700 dark:text-slate-300 hover:text-teal-700 dark:hover:text-teal-400 hover:bg-white dark:hover:bg-slate-800 transition">Overview</a>
          <a href="#audit-lab" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold text-slate-700 dark:text-slate-300 hover:text-teal-700 dark:hover:text-teal-400 hover:bg-white dark:hover:bg-slate-800 transition">Live Q-Bank &amp; Audit Lab</a>
          <a href="#nhanes-study" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold text-slate-700 dark:text-slate-300 hover:text-teal-700 dark:hover:text-teal-400 hover:bg-white dark:hover:bg-slate-800 transition">NHANES Study</a>
          <a href="#cv-references" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold text-slate-700 dark:text-slate-300 hover:text-teal-700 dark:hover:text-teal-400 hover:bg-white dark:hover:bg-slate-800 transition">CV &amp; References</a>
        </nav>

        <!-- Actions: Theme Switcher + Direct Live Q-Bank CTA -->
        <div class="flex items-center gap-2 sm:gap-3">
          <button id="theme-toggle" type="button" onclick="toggleTheme()" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-300 hover:border-teal-500 dark:hover:border-teal-500 transition shadow-sm" aria-label="Toggle Light/Dark Theme" title="Switch Light / Dark Theme">
            <!-- Sun Icon (shown in dark mode) -->
            <svg id="icon-sun" class="w-4 h-4 hidden text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
            <!-- Moon Icon (shown in light mode) -->
            <svg id="icon-moon" class="w-4 h-4 text-slate-700" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/></svg>
          </button>

          <a href="https://surgery-delta.vercel.app/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-teal-600 hover:bg-teal-700 text-white shadow-sm shadow-teal-600/20 transition">
            <span>Live Q-Bank</span>
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
          </a>
        </div>
      </div>

      <!-- Mobile Horizontal Scroll Nav -->
      <div class="flex md:hidden items-center gap-1.5 pb-2.5 overflow-x-auto no-scrollbar">
        <a href="#overview" class="shrink-0 px-3 py-1 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-900 text-slate-700 dark:text-slate-300">Overview</a>
        <a href="#audit-lab" class="shrink-0 px-3 py-1 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-900 text-slate-700 dark:text-slate-300">Live Q-Bank &amp; Audit Lab</a>
        <a href="#nhanes-study" class="shrink-0 px-3 py-1 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-900 text-slate-700 dark:text-slate-300">NHANES Study</a>
        <a href="#cv-references" class="shrink-0 px-3 py-1 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-900 text-slate-700 dark:text-slate-300">CV &amp; References</a>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14 space-y-20">

    <!-- =================================================================== -->
    <!-- 1. HERO & EXECUTIVE CREDENTIALS SECTION                              -->
    <!-- =================================================================== -->
    <section id="overview" class="scroll-mt-24">
      <div class="relative rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-10 lg:p-12 shadow-sm overflow-hidden">
        <!-- Subtle Clinical Grid Accent -->
        <div class="absolute top-0 right-0 -mt-12 -mr-12 w-72 h-72 rounded-full bg-teal-500/5 dark:bg-teal-500/10 blur-3xl pointer-events-none"></div>
        <div class="absolute bottom-0 left-0 -mb-12 -ml-12 w-72 h-72 rounded-full bg-blue-600/5 dark:bg-blue-600/10 blur-3xl pointer-events-none"></div>

        <div class="relative z-10 flex flex-col lg:flex-row lg:items-center gap-8 lg:gap-10">
          <!-- Primary Executive Headshot on LEFT Side (IMG_3847 Cropped_2.jpg) -->
          <div class="shrink-0 flex flex-col items-center lg:items-start">
            <div class="relative p-1.5 rounded-3xl bg-gradient-to-br from-teal-500/35 via-slate-200 to-blue-600/30 dark:from-teal-500/40 dark:via-slate-800 dark:to-blue-600/40 shadow-xl">
              <div class="w-44 h-44 sm:w-52 sm:h-52 rounded-2xl overflow-hidden bg-slate-100 dark:bg-slate-800 border border-teal-500/30 dark:border-teal-400/30">
                <img
                  src="IMG_3847 Cropped_2.jpg"
                  alt="Mohamed Rokaya — Medical AI Data Annotator, Clinical Reviewer & Biostatistician"
                  width="208"
                  height="208"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  class="w-full h-full object-cover"
                  style="object-fit: cover; object-position: center 18%;"
                  onerror="this.onerror=null; this.src='https://placehold.co/416x416/0f172a/14b8a6?text=Mohamed+Rokaya';"
                />
              </div>
              <div class="mt-2 px-3 py-1 rounded-xl bg-white/95 dark:bg-slate-900/95 border border-slate-200/80 dark:border-slate-800 text-center">
                <span class="block text-[11px] font-bold text-slate-900 dark:text-white tracking-tight">MBBCh Candidate · AASTMT</span>
                <span class="block text-[10px] font-mono text-teal-700 dark:text-teal-400">Clinical AI &amp; R Biostatistics</span>
              </div>
            </div>
          </div>

          <!-- Right-Side Identity, Value Proposition & Contact Block -->
          <div class="flex-1 min-w-0">
            <!-- Header Badge -->
            <div class="inline-flex flex-wrap items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-50 dark:bg-teal-950/60 border border-teal-200/80 dark:border-teal-800/80 text-teal-800 dark:text-teal-300 text-xs font-semibold tracking-wide mb-4">
              <span class="w-2 h-2 rounded-full bg-teal-600 dark:bg-teal-400"></span>
              <span>4th-Year Medical Student · AAST Alamein · USMLE Step 1 Candidate</span>
            </div>

            <!-- Name -->
            <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight text-[#0f172a] dark:text-white leading-[1.12]">
              Mohamed Rokaya
            </h1>

            <!-- Value Proposition Headline -->
            <p class="mt-2.5 text-base sm:text-xl font-bold text-teal-700 dark:text-teal-400 tracking-tight">
              Bridging Clinical Medicine, Psychometric AI Auditing, and Survey Epidemiology
            </p>

            <!-- Subtitle -->
            <p class="mt-3 text-sm sm:text-base text-slate-600 dark:text-slate-300 leading-relaxed font-normal max-w-3xl">
              Combining bedside clinical training (<span class="font-semibold text-slate-900 dark:text-white">MBBCh Candidate, AASTMT – Alamein</span>) with human-in-the-loop LLM auditing, psychometric MCQ calibration, evidence-based guideline verification, and complex survey-weighted statistical modeling in R.
            </p>

            <!-- Contact & Reference Links Bar (All Clickable + One-Click Email Copy) -->
            <div class="mt-6 flex flex-wrap items-center gap-2.5 text-xs sm:text-sm">
              <!-- Location -->
              <a href="https://maps.google.com/?q=Alexandria,Egypt" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-100/90 dark:bg-slate-800/90 hover:bg-slate-200/80 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 font-medium border border-slate-200/70 dark:border-slate-700/70 transition">
                <svg class="w-4 h-4 text-teal-600 dark:text-teal-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                <span>Alexandria, Egypt</span>
              </a>

              <!-- Email + Quick Copy -->
              <div class="inline-flex items-center rounded-xl bg-slate-100/90 dark:bg-slate-800/90 border border-slate-200/70 dark:border-slate-700/70 overflow-hidden">
                <a href="mailto:m7mdmahmoud9@gmail.com" class="inline-flex items-center gap-2 pl-3.5 pr-2.5 py-2 hover:bg-slate-200/80 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 font-medium transition">
                  <svg class="w-4 h-4 text-blue-600 dark:text-blue-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
                  <span>m7mdmahmoud9@gmail.com</span>
                </a>
                <button type="button" onclick="copyTextFallback('m7mdmahmoud9@gmail.com')" title="Copy Email Address" aria-label="Copy Email Address" class="px-2.5 py-2 border-l border-slate-200 dark:border-slate-700 text-slate-500 hover:text-teal-600 dark:text-slate-400 dark:hover:text-teal-400 hover:bg-slate-200/80 dark:hover:bg-slate-800 transition">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
                </button>
              </div>

              <!-- Live Q-Bank -->
              <a href="https://surgery-delta.vercel.app/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-teal-50 dark:bg-teal-950/70 hover:bg-teal-100 dark:hover:bg-teal-900/70 text-teal-800 dark:text-teal-300 font-semibold border border-teal-200 dark:border-teal-800 transition">
                <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"/></svg>
                <span>Live Q-Bank</span>
              </a>

              <!-- GitHub -->
              <a href="https://github.com/Mohamed6450" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-100/90 dark:bg-slate-800/90 hover:bg-slate-200/80 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 font-medium border border-slate-200/70 dark:border-slate-700/70 transition">
                <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24"><path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/></svg>
                <span>GitHub</span>
              </a>

              <!-- LinkedIn -->
              <a href="https://www.linkedin.com/in/mohamed-rokaya-616531254" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-blue-50 dark:bg-blue-950/70 hover:bg-blue-100 dark:hover:bg-blue-900/70 text-blue-800 dark:text-blue-300 font-semibold border border-blue-200 dark:border-blue-800 transition">
                <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/></svg>
                <span>LinkedIn</span>
              </a>
            </div>
          </div>
        </div>

        <!-- 4 KPI Stat Cards -->
        <div class="relative z-10 mt-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="p-5 rounded-2xl bg-slate-50/90 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80 hover:border-teal-500/50 transition">
            <div class="flex items-center justify-between">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 dark:text-teal-400">Item Bank Scale</span>
              <span class="px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold bg-teal-100 dark:bg-teal-900/60 text-teal-800 dark:text-teal-300">MRCS Part A</span>
            </div>
            <div class="mt-2 text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white tracking-tight">4,784</div>
            <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">Generated Clinical MCQs (Surgery II NMD4202 · MRCS Part A Style)</p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50/90 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80 hover:border-blue-500/50 transition">
            <div class="flex items-center justify-between">
              <span class="text-xs font-semibold uppercase tracking-wider text-blue-700 dark:text-blue-400">Human-in-the-Loop</span>
              <span class="px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold bg-blue-100 dark:bg-blue-900/60 text-blue-800 dark:text-blue-300">RLHF / QA</span>
            </div>
            <div class="mt-2 text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white tracking-tight">1,000+</div>
            <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">Manually Audited Items (Clinical Guidelines &amp; Psychometric Verification)</p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50/90 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80 hover:border-teal-500/50 transition">
            <div class="flex items-center justify-between">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 dark:text-teal-400">Epidemiology in R</span>
              <span class="px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold bg-teal-100 dark:bg-teal-900/60 text-teal-800 dark:text-teal-300">Survey Cox</span>
            </div>
            <div class="mt-2 text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white tracking-tight">N = 33,136</div>
            <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">NHANES 2005–2018 Cohort (Survey-Weighted Cox &amp; RCS Modeling in R)</p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50/90 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80 hover:border-blue-500/50 transition">
            <div class="flex items-center justify-between">
              <span class="text-xs font-semibold uppercase tracking-wider text-blue-700 dark:text-blue-400">Clinical Training</span>
              <span class="px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold bg-blue-100 dark:bg-blue-900/60 text-blue-800 dark:text-blue-300">MBBCh</span>
            </div>
            <div class="mt-2 text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white tracking-tight">4th Year</div>
            <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">MBBCh Clinical Rotations (AAST Alamein · USMLE Step 1 Candidate)</p>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 2. LIVE Q-BANK & INTERACTIVE MCQ PSYCHOMETRIC AUDIT LAB             -->
    <!-- =================================================================== -->
    <section id="audit-lab" class="scroll-mt-24 space-y-6">
      <!-- Section Header -->
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-teal-600 dark:text-teal-400">01 · Clinical LLM Evaluation &amp; Psychometrics</span>
          <h2 class="mt-1 text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white tracking-tight">
            Live Q-Bank &amp; Interactive MCQ Psychometric Audit Lab
          </h2>
          <p class="mt-2 text-sm sm:text-base text-slate-600 dark:text-slate-400 max-w-3xl">
            Inspect how raw LLM-generated clinical questions suffer from option-length cueing bias, unsafe clinical guidance, and missing source grounding—and compare them directly against human-audited, psychometrically calibrated live Q-Bank items.
          </p>
        </div>
      </div>

      <!-- Prominent Showcase Banner for Deployed Live Q-Bank -->
      <div class="rounded-2xl bg-gradient-to-r from-[#0f172a] via-slate-900 to-slate-800 text-white p-6 sm:p-8 shadow-lg border border-slate-800">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div class="space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-500/20 border border-teal-400/30 text-teal-300 text-xs font-semibold">
              <span class="w-2 h-2 rounded-full bg-teal-400 animate-pulse"></span>
              <span>DEPLOYED PRODUCTION APPLICATION</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold tracking-tight">
              Surgery II (NMD4202) Q-Bank (MRCS Part A)
            </h3>
            <p class="text-sm text-slate-300 max-w-2xl leading-relaxed">
              Full-stack clinical examination platform engineered for 4th-year surgical trainees, featuring curriculum-mapped vignettes, strict distractor calibration, and verified lecture traceability.
            </p>
            <div class="flex flex-wrap gap-2 pt-1">
              <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-medium text-slate-200 border border-white/10">4,784 Total MCQs</span>
              <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-medium text-slate-200 border border-white/10">Lecture-Tagged</span>
              <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-medium text-slate-200 border border-white/10">Difficulty Stratified</span>
              <span class="px-3 py-1 rounded-lg bg-white/10 text-xs font-medium text-slate-200 border border-white/10">Distractor-Level Rationales</span>
            </div>
          </div>

          <div class="shrink-0">
            <a href="https://surgery-delta.vercel.app/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2.5 w-full sm:w-auto px-6 py-3.5 rounded-xl bg-teal-500 hover:bg-teal-400 text-slate-950 font-bold text-sm shadow-lg shadow-teal-500/25 transition">
              <span>Launch Live Q-Bank App</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/></svg>
            </a>
          </div>
        </div>
      </div>

      <!-- Interactive Audit Lab Workspace -->
      <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm overflow-hidden">
        <!-- Control Toolbar -->
        <div class="p-4 sm:p-6 border-b border-slate-200 dark:border-slate-800 bg-slate-50/80 dark:bg-slate-900/90 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
          <!-- Sample Question Selector -->
          <div class="flex flex-col sm:flex-row sm:items-center gap-2">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mr-1">Select Item:</span>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              <button id="btn-sample-1" onclick="selectSample(0)" class="px-3.5 py-2 rounded-xl text-left text-xs font-semibold border transition flex items-center gap-2 bg-white dark:bg-slate-800 border-teal-600 text-teal-800 dark:text-teal-300 shadow-sm">
                <span class="font-mono px-1.5 py-0.5 rounded bg-teal-100 dark:bg-teal-900/70 text-teal-800 dark:text-teal-300">37773</span>
                <span>Uncomplicated Sigmoid Volvulus</span>
              </button>
              <button id="btn-sample-2" onclick="selectSample(1)" class="px-3.5 py-2 rounded-xl text-left text-xs font-semibold border transition flex items-center gap-2 bg-slate-100/70 dark:bg-slate-800/40 border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-400 hover:bg-white dark:hover:bg-slate-800">
                <span class="font-mono px-1.5 py-0.5 rounded bg-slate-200 dark:bg-slate-700 text-slate-700 dark:text-slate-300">37817</span>
                <span>Strangulated / Peritonitic Volvulus</span>
              </button>
            </div>
          </div>

          <!-- Audit Mode Toggle -->
          <div class="flex flex-wrap items-center gap-1.5 bg-slate-200/70 dark:bg-slate-800 p-1 rounded-xl">
            <button id="mode-audited" onclick="setAuditMode('audited')" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-white dark:bg-slate-900 text-teal-700 dark:text-teal-400 shadow-sm">
              Audited Live Q-Bank Version
            </button>
            <button id="mode-unaudited" onclick="setAuditMode('unaudited')" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
              Unaudited Raw LLM Version [Flawed]
            </button>
            <button id="mode-compare" onclick="setAuditMode('compare')" class="px-3 py-1.5 rounded-lg text-xs font-semibold transition text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
              Side-by-Side Comparison
            </button>
          </div>
        </div>

        <!-- Question Vignette Header -->
        <div class="p-6 sm:p-8 border-b border-slate-200 dark:border-slate-800">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div class="flex items-center gap-2">
              <span id="q-badge-id" class="px-2.5 py-1 rounded-lg font-mono text-xs font-bold bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 border border-slate-200 dark:border-slate-700">
                L4 · 37773 · MEDIUM
              </span>
              <span id="q-topic-tag" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-blue-50 dark:bg-blue-950/60 text-blue-700 dark:text-blue-300 border border-blue-200/70 dark:border-blue-800/70">
                Colorectal &amp; Acute Abdomen
              </span>
            </div>
            <span class="text-xs text-slate-500 dark:text-slate-400 font-medium">
              Click any option below to test answer &amp; inspect rationale
            </span>
          </div>

          <p id="q-stem" class="text-base sm:text-lg font-medium text-slate-900 dark:text-slate-100 leading-relaxed">
            <!-- Populated by JS -->
          </p>
        </div>

        <!-- Dynamic MCQ Content Container (Single View or Side-by-Side) -->
        <div id="mcq-workspace" class="p-6 sm:p-8">
          <!-- Populated dynamically via JS -->
        </div>

        <!-- Live Psychometric & Rubric Telemetry Panel -->
        <div class="p-6 sm:p-8 bg-slate-50 dark:bg-slate-950/60 border-t border-slate-200 dark:border-slate-800">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-5">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-blue-600 dark:text-blue-400">LIVE PSYCHOMETRIC &amp; RUBRIC TELEMETRY PANEL</span>
              <h4 id="telemetry-title" class="text-base font-bold text-slate-900 dark:text-white">
                Item Calibration Diagnostics — Audited Live Q-Bank Version
              </h4>
            </div>
            <div id="cueing-ratio-badge" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl text-xs font-mono font-bold bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300 border border-teal-200 dark:border-teal-800">
              Length-Cueing Ratio: 1.29x (Balanced)
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <!-- Option Word-Count Distribution Bars (A-E) -->
            <div class="lg:col-span-6 p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800">
              <div class="flex items-center justify-between mb-3">
                <span class="text-xs font-bold text-slate-800 dark:text-slate-200">Option Word-Count Distribution (A–E)</span>
                <span class="text-[11px] text-slate-500 dark:text-slate-400">Detects "Test-Wiseness" Length Cueing</span>
              </div>
              <div id="word-count-bars" class="space-y-3">
                <!-- Populated dynamically -->
              </div>
            </div>

            <!-- 4-Dimension Audit Rubric Scores -->
            <div class="lg:col-span-6 p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800">
              <div class="flex items-center justify-between mb-3">
                <span class="text-xs font-bold text-slate-800 dark:text-slate-200">Clinical AI Evaluation Rubric Scores</span>
                <span class="text-[11px] text-slate-500 dark:text-slate-400">Human-in-the-Loop QA Standard</span>
              </div>
              <div id="rubric-scores" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <!-- Populated dynamically -->
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 3. SELECTED NHANES BIOSTATISTICS REFERENCE SECTION                  -->
    <!-- =================================================================== -->
    <section id="nhanes-study" class="scroll-mt-24 space-y-6">
      <div>
        <span class="text-xs font-bold uppercase tracking-widest text-blue-600 dark:text-blue-400">02 · Complex Survey Biostatistics &amp; Epidemiology in R</span>
        <h2 class="mt-1 text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white tracking-tight">
          NHANES 2005–2018 Survival &amp; Interaction Modeling
        </h2>
        <p class="mt-2 text-sm sm:text-base text-slate-600 dark:text-slate-400 max-w-3xl">
          Systemic Immune-Inflammation Index (SII), Oxidative Balance Score (OBS), and All-Cause / Cause-Specific Mortality among U.S. Adults (NHANES 2005–2018).
        </p>
      </div>

      <!-- Methodological Selection Callout -->
      <div class="p-5 sm:p-6 rounded-2xl bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200/90 dark:border-blue-800/70 flex flex-col sm:flex-row gap-4 items-start">
        <div class="p-2.5 rounded-xl bg-blue-600 text-white shrink-0 mt-0.5">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
        </div>
        <div class="text-xs sm:text-sm text-slate-700 dark:text-slate-300 leading-relaxed">
          <span class="font-bold text-slate-900 dark:text-white block mb-1">
            Primary Reference Artifact Selection: <code class="font-mono text-xs px-1.5 py-0.5 rounded bg-white dark:bg-slate-900 border border-blue-200 dark:border-blue-800">NHANES_2005_2018_Statistical_Analysis_Results.pdf</code>
          </span>
          The formal 7-page <strong>Statistical Analysis Results Report (NHANES 2005–2018)</strong> was selected as the canonical biostatistics artifact over the preliminary exploratory walkthrough draft (<code class="font-mono text-xs">report.html</code>). It documents complete, publication-ready survey-weighted Cox proportional hazards models (<code class="font-mono text-xs">WTMEC14YR</code>, <code class="font-mono text-xs">SDMVSTRA</code>, <code class="font-mono text-xs">SDMVPSU</code>; 105 strata, 214 PSUs, df = 109), formal Wald effect-modification tests, 6-group joint exposure matrices, restricted cubic splines, and E-value sensitivity bounds across <strong>N = 33,136</strong> eligible adults (<strong>27,931</strong> complete cases; <strong>2,867</strong> all-cause deaths; mean follow-up <strong>7.52 years</strong>).
        </div>
      </div>

      <!-- Interactive Study Tabs Container -->
      <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm overflow-hidden">
        <!-- Tab Bar -->
        <div class="p-3 sm:p-4 bg-slate-50 dark:bg-slate-900/90 border-b border-slate-200 dark:border-slate-800 flex flex-wrap gap-2">
          <button id="nhanes-tab-1" onclick="setNhanesTab(1)" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-blue-600 text-white shadow-sm">
            1. Executive Summary &amp; Headline Metrics
          </button>
          <button id="nhanes-tab-2" onclick="setNhanesTab(2)" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 hover:border-blue-500">
            2. Staged Cox Models &amp; Joint Exposure Matrix (Tables 2 &amp; 3B)
          </button>
          <button id="nhanes-tab-3" onclick="setNhanesTab(3)" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 hover:border-blue-500">
            3. Subgroup Forest Plot &amp; Sensitivity Robustness (Tables 4 &amp; 5)
          </button>
        </div>

        <!-- TAB 1: Executive Summary & Headline Metrics -->
        <div id="nhanes-panel-1" class="p-6 sm:p-8 space-y-6">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80">
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400">Master Survey Cohort</span>
              <div class="mt-1.5 text-2xl font-extrabold text-slate-900 dark:text-white">N = 33,136</div>
              <p class="mt-1 text-xs text-slate-600 dark:text-slate-400">3,551 all-cause deaths across 7 NHANES cycles (2005–2018)</p>
            </div>

            <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80">
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400">Complete-Case Analytic Sample</span>
              <div class="mt-1.5 text-2xl font-extrabold text-slate-900 dark:text-white">N = 27,931</div>
              <p class="mt-1 text-xs text-slate-600 dark:text-slate-400">2,867 all-cause deaths (730 CVD deaths, 684 cancer deaths)</p>
            </div>

            <div class="p-5 rounded-2xl bg-teal-50/70 dark:bg-teal-950/40 border border-teal-200/80 dark:border-teal-800/70">
              <span class="text-[11px] font-bold uppercase tracking-wider text-teal-700 dark:text-teal-400">Continuous log(SII) All-Cause</span>
              <div class="mt-1.5 text-2xl font-extrabold text-teal-900 dark:text-teal-200">HR = 1.20</div>
              <p class="mt-1 text-xs text-teal-800/80 dark:text-teal-300/80">95% CI: 1.11–1.31, p &lt; 0.001 (Model 2 fully adjusted)</p>
            </div>

            <div class="p-5 rounded-2xl bg-rose-50/70 dark:bg-rose-950/30 border border-rose-200/80 dark:border-rose-800/70">
              <span class="text-[11px] font-bold uppercase tracking-wider text-rose-700 dark:text-rose-400">Continuous log(SII) CVD Mortality</span>
              <div class="mt-1.5 text-2xl font-extrabold text-rose-900 dark:text-rose-200">HR = 1.71</div>
              <p class="mt-1 text-xs text-rose-800/80 dark:text-rose-300/80">95% CI: 1.40–2.08, p &lt; 0.001 (E-value = 2.81)</p>
            </div>

            <div class="p-5 rounded-2xl bg-blue-50/70 dark:bg-blue-950/40 border border-blue-200/80 dark:border-blue-800/70">
              <span class="text-[11px] font-bold uppercase tracking-wider text-blue-700 dark:text-blue-400">High OBS (Tertile 3 vs. Tertile 1)</span>
              <div class="mt-1.5 text-2xl font-extrabold text-blue-900 dark:text-blue-200">HR = 0.80</div>
              <p class="mt-1 text-xs text-blue-800/80 dark:text-blue-300/80">95% CI: 0.70–0.91, p = 0.001 (20% lower mortality hazard)</p>
            </div>

            <div class="p-5 rounded-2xl bg-indigo-50/70 dark:bg-indigo-950/40 border border-indigo-200/80 dark:border-indigo-800/70">
              <span class="text-[11px] font-bold uppercase tracking-wider text-indigo-700 dark:text-indigo-400">SII × OBS Multiplicative Interaction</span>
              <div class="mt-1.5 text-2xl font-extrabold text-indigo-900 dark:text-indigo-200">p = 0.019</div>
              <p class="mt-1 text-xs text-indigo-800/80 dark:text-indigo-300/80">Survey Wald p = 0.019 (tertiles) &amp; p = 0.038 (quartiles)</p>
            </div>
          </div>

          <!-- Key Clinical Takeaway Callout -->
          <div class="p-5 rounded-2xl bg-slate-900 dark:bg-slate-950 text-white border border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div class="space-y-1">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-400">KEY CLINICAL EFFECT MODIFICATION FINDING</span>
              <p class="text-sm sm:text-base text-slate-200 leading-relaxed">
                <strong>Diabetes Status Significantly Modifies SII-Associated Mortality (p-interaction = 0.047):</strong> Each 1-unit increase in <code class="font-mono text-teal-300">log(SII)</code> conferred a <strong>55% higher all-cause mortality hazard</strong> among adults with diabetes (<strong>HR = 1.55</strong>, 95% CI: 1.22–1.96) compared to a <strong>12% increase</strong> in adults without diabetes (<strong>HR = 1.12</strong>, 95% CI: 1.02–1.23).
              </p>
            </div>
          </div>
        </div>

        <!-- TAB 2: Staged Cox Models & Joint Exposure Matrix (Tables 2 & 3B) -->
        <div id="nhanes-panel-2" class="hidden p-6 sm:p-8 space-y-8">
          <!-- Table 2 -->
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 dark:text-white mb-1">
              Table 2 · Model 2 Survey-Weighted Cox Proportional Hazards (N = 27,931)
            </h3>
            <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">
              Adjusted for age, sex, race/ethnicity, education, PIR, BMI, smoking, alcohol, hypertension, diabetes, and prior CVD.
            </p>
            <div class="overflow-x-auto rounded-2xl border border-slate-200 dark:border-slate-800">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead>
                  <tr class="bg-slate-100/90 dark:bg-slate-800/90 text-slate-700 dark:text-slate-200 border-b border-slate-200 dark:border-slate-700">
                    <th class="py-3 px-4 font-bold">Exposure Metric</th>
                    <th class="py-3 px-4 font-bold">Model 2 Adjusted HR</th>
                    <th class="py-3 px-4 font-bold">95% Confidence Interval</th>
                    <th class="py-3 px-4 font-bold">E-Value (Point)</th>
                    <th class="py-3 px-4 font-bold">Clinical Direction</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200 dark:divide-slate-800">
                  <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/40">
                    <td class="py-3 px-4 font-semibold text-slate-900 dark:text-white">Continuous log(SII)</td>
                    <td class="py-3 px-4 font-mono font-bold text-rose-600 dark:text-rose-400">1.20</td>
                    <td class="py-3 px-4 font-mono">1.11 – 1.31</td>
                    <td class="py-3 px-4 font-mono">1.70</td>
                    <td class="py-3 px-4"><span class="px-2 py-0.5 rounded-md text-xs font-medium bg-rose-100 dark:bg-rose-950 text-rose-800 dark:text-rose-300">Elevated Risk</span></td>
                  </tr>
                  <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/40">
                    <td class="py-3 px-4 font-semibold text-slate-900 dark:text-white">SII Quartile 4 vs. Quartile 1</td>
                    <td class="py-3 px-4 font-mono font-bold text-rose-600 dark:text-rose-400">1.22</td>
                    <td class="py-3 px-4 font-mono">1.08 – 1.38</td>
                    <td class="py-3 px-4 font-mono">1.74</td>
                    <td class="py-3 px-4"><span class="px-2 py-0.5 rounded-md text-xs font-medium bg-rose-100 dark:bg-rose-950 text-rose-800 dark:text-rose-300">Elevated Risk</span></td>
                  </tr>
                  <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/40">
                    <td class="py-3 px-4 font-semibold text-slate-900 dark:text-white">OBS Tertile 2 vs. Tertile 1</td>
                    <td class="py-3 px-4 font-mono font-bold text-teal-600 dark:text-teal-400">0.87</td>
                    <td class="py-3 px-4 font-mono">0.79 – 0.95</td>
                    <td class="py-3 px-4 font-mono">—</td>
                    <td class="py-3 px-4"><span class="px-2 py-0.5 rounded-md text-xs font-medium bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300">Protective</span></td>
                  </tr>
                  <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/40">
                    <td class="py-3 px-4 font-semibold text-slate-900 dark:text-white">OBS Tertile 3 vs. Tertile 1</td>
                    <td class="py-3 px-4 font-mono font-bold text-teal-600 dark:text-teal-400">0.80</td>
                    <td class="py-3 px-4 font-mono">0.70 – 0.91</td>
                    <td class="py-3 px-4 font-mono">1.82</td>
                    <td class="py-3 px-4"><span class="px-2 py-0.5 rounded-md text-xs font-medium bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300">Protective</span></td>
                  </tr>
                  <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/40">
                    <td class="py-3 px-4 font-semibold text-slate-900 dark:text-white">OBS Quartile 4 vs. Quartile 1</td>
                    <td class="py-3 px-4 font-mono font-bold text-teal-600 dark:text-teal-400">0.76</td>
                    <td class="py-3 px-4 font-mono">0.66 – 0.88</td>
                    <td class="py-3 px-4 font-mono">1.95</td>
                    <td class="py-3 px-4"><span class="px-2 py-0.5 rounded-md text-xs font-medium bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300">Strongly Protective</span></td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Table 3B: 6-Group Joint Exposure Matrix -->
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 dark:text-white mb-1">
              Table 3B · 6-Group Joint Exposure Risk Matrix (SII × OBS)
            </h3>
            <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">
              Reference Group: Low–Moderate SII (Q1–Q3) + High OBS (T3), HR = 1.00.
            </p>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <!-- Column 1: High OBS (T3) -->
              <div class="p-4 rounded-2xl border border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-800/40 space-y-3">
                <div class="text-xs font-bold uppercase tracking-wider text-teal-700 dark:text-teal-400">High Antioxidant Balance (OBS T3)</div>
                <div class="p-3.5 rounded-xl bg-white dark:bg-slate-900 border border-teal-200 dark:border-teal-800">
                  <div class="text-xs text-slate-500 dark:text-slate-400">Low–Mod SII (Q1–Q3) + High OBS (T3)</div>
                  <div class="mt-1 text-lg font-extrabold text-teal-700 dark:text-teal-400">HR = 1.00 (Reference)</div>
                </div>
                <div class="p-3.5 rounded-xl bg-white dark:bg-slate-900 border border-amber-200 dark:border-amber-800/70">
                  <div class="text-xs text-slate-500 dark:text-slate-400">High SII (Q4) + High OBS (T3)</div>
                  <div class="mt-1 text-lg font-extrabold text-amber-600 dark:text-amber-400">HR = 1.55</div>
                </div>
              </div>

              <!-- Column 2: Mid OBS (T2) -->
              <div class="p-4 rounded-2xl border border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-800/40 space-y-3">
                <div class="text-xs font-bold uppercase tracking-wider text-blue-700 dark:text-blue-400">Moderate Balance (OBS T2)</div>
                <div class="p-3.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">
                  <div class="text-xs text-slate-500 dark:text-slate-400">Low–Mod SII (Q1–Q3) + Mid OBS (T2)</div>
                  <div class="mt-1 text-sm font-bold text-slate-700 dark:text-slate-300">Intermediate Baseline Stratum</div>
                </div>
                <div class="p-3.5 rounded-xl bg-white dark:bg-slate-900 border border-amber-200 dark:border-amber-800/70">
                  <div class="text-xs text-slate-500 dark:text-slate-400">High SII (Q4) + Mid OBS (T2)</div>
                  <div class="mt-1 text-lg font-extrabold text-amber-600 dark:text-amber-400">HR = 1.37</div>
                </div>
              </div>

              <!-- Column 3: Low OBS (T1) -->
              <div class="p-4 rounded-2xl border border-rose-200/80 dark:border-rose-900/60 bg-rose-50/40 dark:bg-rose-950/20 space-y-3">
                <div class="text-xs font-bold uppercase tracking-wider text-rose-700 dark:text-rose-400">Pro-Oxidant Profile (OBS T1)</div>
                <div class="p-3.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">
                  <div class="text-xs text-slate-500 dark:text-slate-400">Low–Mod SII (Q1–Q3) + Low OBS (T1)</div>
                  <div class="mt-1 text-sm font-bold text-slate-700 dark:text-slate-300">Elevated Oxidative Exposure</div>
                </div>
                <div class="p-3.5 rounded-xl bg-white dark:bg-slate-900 border-2 border-rose-500/70">
                  <div class="text-xs font-semibold text-rose-700 dark:text-rose-400">High SII (Q4) + Low OBS (T1) — Peak Risk</div>
                  <div class="mt-1 text-lg font-extrabold text-rose-600 dark:text-rose-400">HR = 1.88 <span class="text-xs font-mono font-normal">(95% CI: 1.55–2.28, p &lt; 0.001)</span></div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- TAB 3: Subgroup Forest Plot & Sensitivity Robustness (Tables 4 & 5) -->
        <div id="nhanes-panel-3" class="hidden p-6 sm:p-8 space-y-8">
          <div>
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
              <div>
                <h3 class="text-base sm:text-lg font-bold text-slate-900 dark:text-white">
                  Table 4 · Stratified Subgroup Forest Plot — Model 2 Adjusted HR (95% CI) for log(SII)
                </h3>
                <p class="text-xs text-slate-500 dark:text-slate-400">
                  Vertical dashed line marks Null Hazard Ratio (HR = 1.00).
                </p>
              </div>
              <span class="px-3 py-1 rounded-lg text-xs font-mono font-semibold bg-blue-50 dark:bg-blue-950 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-blue-800">
                Diabetes p-interaction = 0.047
              </span>
            </div>

            <!-- Visual SVG/CSS Horizontal Forest Plot -->
            <div id="forest-plot-container" class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-950/60 p-4 sm:p-6 space-y-3">
              <!-- Populated cleanly via JS -->
            </div>
          </div>

          <!-- Table 5: Sensitivity Robustness -->
          <div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 dark:text-white mb-3">
              Table 5 · Sensitivity &amp; Unmeasured Confounding Robustness Checks
            </h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700">
                <span class="text-[11px] font-bold uppercase tracking-wider text-teal-700 dark:text-teal-400">Reverse Causality Check</span>
                <div class="mt-1 text-lg font-extrabold text-slate-900 dark:text-white">2-Year Lag Exclusion</div>
                <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
                  Excluding deaths within first 24 months (<strong>N = 25,488</strong>): <strong>HR = 1.20</strong> (95% CI: 1.09–1.31), E-value = <strong>1.68</strong>.
                </p>
              </div>

              <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700">
                <span class="text-[11px] font-bold uppercase tracking-wider text-rose-700 dark:text-rose-400">Cause-Specific Endpoint</span>
                <div class="mt-1 text-lg font-extrabold text-slate-900 dark:text-white">CVD Mortality</div>
                <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
                  Cardiovascular mortality (730 events): <strong>HR = 1.71</strong> (95% CI: 1.40–2.08, p &lt; 0.001), E-value = <strong>2.81</strong>.
                </p>
              </div>

              <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700">
                <span class="text-[11px] font-bold uppercase tracking-wider text-blue-700 dark:text-blue-400">Outlier Stability</span>
                <div class="mt-1 text-lg font-extrabold text-slate-900 dark:text-white">Extreme SII Trimming</div>
                <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
                  Trimming extreme inflammatory outliers: <strong>HR = 1.18</strong> (<strong>p = 0.001</strong>), confirming non-artifactual linearity.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 4. CURRICULUM VITAE & PROVIDED REFERENCE ARTIFACTS DIRECTORY        -->
    <!-- =================================================================== -->
    <section id="cv-references" class="scroll-mt-24 space-y-10">
      <div>
        <span class="text-xs font-bold uppercase tracking-widest text-teal-600 dark:text-teal-400">03 · Credentials, Clinical Rotations &amp; Evidence Archive</span>
        <h2 class="mt-1 text-2xl sm:text-3xl font-extrabold text-slate-900 dark:text-white tracking-tight">
          Curriculum Vitae &amp; Competency Matrix
        </h2>
      </div>

      <!-- Editorial Clinical & Quantitative Narrative Card with Secondary Portrait (IMG_3950 Cropped_2.jpg) -->
      <div class="rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 p-6 sm:p-8 shadow-sm">
        <div class="flex flex-col md:flex-row items-center gap-6 sm:gap-8">
          <div class="shrink-0 w-48 sm:w-56">
            <div class="relative p-1.5 rounded-2xl bg-gradient-to-br from-slate-200 via-teal-500/20 to-amber-500/25 dark:from-slate-800 dark:via-teal-500/30 dark:to-amber-500/30 shadow-lg">
              <div class="aspect-square w-full rounded-xl overflow-hidden bg-slate-900 border border-slate-200/80 dark:border-slate-700/80">
                <img
                  src="IMG_3950 Cropped_2.jpg"
                  alt="Mohamed Rokaya — Clinical & Quantitative Narrative Portrait"
                  width="220"
                  height="220"
                  loading="lazy"
                  decoding="async"
                  class="w-full h-full object-cover"
                  style="object-fit: cover; object-position: center 22%;"
                  onerror="this.onerror=null; this.src='https://placehold.co/440x440/0f172a/f59e0b?text=Clinical+%26+Quantitative+Focus';"
                />
              </div>
            </div>
          </div>

          <div class="space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 dark:bg-blue-950/60 border border-blue-200/80 dark:border-blue-800/80 text-blue-800 dark:text-blue-300 text-xs font-semibold">
              <span>CLINICAL &amp; QUANTITATIVE NARRATIVE</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white tracking-tight">
              Bridging Bedside Medicine, Human-in-the-Loop AI Alignment &amp; Survival Biostatistics
            </h3>
            <p class="text-sm sm:text-base text-slate-600 dark:text-slate-300 leading-relaxed">
              As a 4th-year MBBCh candidate rotating across Internal Medicine and Surgery at AASTMT – Alamein, my work centers on eliminating the reliability gap in clinical reasoning systems. Whether auditing over 1,000 LLM-generated surgical vignettes for psychometric cueing and guideline fidelity or modeling 14-year mortality hazards across 33,136 NHANES adults in R, I apply rigorous clinical verification and reproducible statistical discipline to every dataset.
            </p>
            <div class="pt-1 flex flex-wrap items-center gap-2 text-xs font-medium text-slate-600 dark:text-slate-400">
              <span class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700">Evidence-Based Guideline Verification</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700">Psychometric Distractor Engineering</span>
              <span class="px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700">Survey-Weighted Cox &amp; RCS Modeling</span>
            </div>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        <!-- Left 7 Cols: Experience & Education Timeline -->
        <div class="lg:col-span-7 space-y-6">
          <!-- Experience Card -->
          <div class="p-6 sm:p-8 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm space-y-6">
            <h3 class="text-lg font-bold text-slate-900 dark:text-white flex items-center gap-2.5">
              <span class="w-2.5 h-2.5 rounded-full bg-teal-600"></span>
              <span>Relevant Experience</span>
            </h3>

            <div class="space-y-6 border-l-2 border-slate-200 dark:border-slate-800 ml-1.5 pl-5">
              <!-- Role 1 -->
              <div class="relative">
                <span class="absolute -left-[27px] top-1.5 w-3 h-3 rounded-full bg-teal-600 ring-4 ring-white dark:ring-slate-900"></span>
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <h4 class="text-base font-bold text-slate-900 dark:text-white">Medical AI Question Bank Developer &amp; Clinical Content Reviewer</h4>
                  <span class="px-2.5 py-0.5 rounded-md text-xs font-mono font-semibold bg-teal-50 dark:bg-teal-950 text-teal-700 dark:text-teal-300 border border-teal-200 dark:border-teal-800">2023 – Present</span>
                </div>
                <p class="text-xs font-semibold text-slate-500 dark:text-slate-400 mt-0.5">Independent Academic Initiative, AASTMT – Alamein, Egypt</p>
                <ul class="mt-2.5 space-y-1.5 text-xs sm:text-sm text-slate-600 dark:text-slate-300 list-disc pl-4 leading-relaxed">
                  <li>Engineered and deployed the live <strong>Surgery II (NMD4202) Q-Bank</strong> featuring <strong>4,784 MRCS Part A-style MCQs</strong> with lecture tagging and difficulty stratification.</li>
                  <li>Manually audited <strong>1,000+ LLM-generated clinical items</strong> for medical accuracy, clinical reasoning depth, distractor plausibility, and elimination of psychometric cueing bias.</li>
                  <li>Authored comprehensive distractor-level explanations anchored directly to verified surgical lecture sources.</li>
                </ul>
              </div>

              <!-- Role 2 -->
              <div class="relative">
                <span class="absolute -left-[27px] top-1.5 w-3 h-3 rounded-full bg-blue-600 ring-4 ring-white dark:ring-slate-900"></span>
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <h4 class="text-base font-bold text-slate-900 dark:text-white">Statistical Data Analyst &amp; Co-Investigator</h4>
                  <span class="px-2.5 py-0.5 rounded-md text-xs font-mono font-semibold bg-blue-50 dark:bg-blue-950 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-blue-800">Ongoing</span>
                </div>
                <p class="text-xs font-semibold text-slate-500 dark:text-slate-400 mt-0.5">Multi-Institutional Research Team (AASTMT &amp; Cairo University Kasr Al-Ainy)</p>
                <ul class="mt-2.5 space-y-1.5 text-xs sm:text-sm text-slate-600 dark:text-slate-300 list-disc pl-4 leading-relaxed">
                  <li>Conducted complex multi-cycle survey-weighted survival modeling in <strong>R</strong> across <strong>N = 33,136</strong> NHANES 2005–2018 participants (27,931 complete cases).</li>
                  <li>Implemented Cox proportional hazards models, multiplicative interaction testing, joint risk matrices, restricted cubic splines, and E-value sensitivity analyses.</li>
                </ul>
              </div>

              <!-- Role 3 -->
              <div class="relative">
                <span class="absolute -left-[27px] top-1.5 w-3 h-3 rounded-full bg-slate-400 dark:bg-slate-600 ring-4 ring-white dark:ring-slate-900"></span>
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <h4 class="text-base font-bold text-slate-900 dark:text-white">Photography Assistant &amp; Digital Media Editor</h4>
                  <span class="px-2.5 py-0.5 rounded-md text-xs font-mono font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Oct 2021 – Present</span>
                </div>
                <p class="text-xs font-semibold text-slate-500 dark:text-slate-400 mt-0.5">Deeb Mall, Alexandria, Egypt</p>
                <p class="mt-2 text-xs sm:text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
                  High-precision visual post-production, color grading, and quality control across Adobe Creative Cloud suites.
                </p>
              </div>
            </div>
          </div>

          <!-- Education & Clinical Training Card -->
          <div class="p-6 sm:p-8 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm space-y-4">
            <h3 class="text-lg font-bold text-slate-900 dark:text-white flex items-center gap-2.5">
              <span class="w-2.5 h-2.5 rounded-full bg-blue-600"></span>
              <span>Education &amp; Clinical Rotations</span>
            </h3>

            <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/80 dark:border-slate-700/80 space-y-3">
              <div class="flex flex-wrap items-start justify-between gap-2">
                <div>
                  <h4 class="text-base font-bold text-slate-900 dark:text-white">Bachelor of Medicine, Bachelor of Surgery (MBBCh) — 4th Year</h4>
                  <p class="text-xs sm:text-sm font-medium text-teal-700 dark:text-teal-400 mt-0.5">
                    Arab Academy for Science, Technology &amp; Maritime Transport (AASTMT) – Alamein
                  </p>
                </div>
                <span class="px-2.5 py-1 rounded-lg font-mono text-xs font-semibold bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">
                  2023 – 2028 (Expected)
                </span>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2 text-xs text-slate-600 dark:text-slate-300">
                <div class="p-3 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/70 dark:border-slate-800">
                  <span class="font-bold text-slate-900 dark:text-white block mb-1">Clinical Rotations</span>
                  Completed <strong>Internal Medicine</strong>; currently completing <strong>Surgery</strong> (upcoming: Gynecology &amp; Obstetrics, Pediatrics).
                </div>
                <div class="p-3 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/70 dark:border-slate-800">
                  <span class="font-bold text-slate-900 dark:text-white block mb-1">Licensing &amp; USMLE Track</span>
                  <strong>USMLE Step 1 Candidate</strong> (first-pass review; target exam late 2027). Internship: 2028–2030; Licensure: 2030. Completed Undergraduate Medical Research Course.
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Right 5 Cols: Competency Matrix & Languages -->
        <div class="lg:col-span-5 space-y-6">
          <div class="p-6 sm:p-8 rounded-3xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 shadow-sm space-y-6">
            <h3 class="text-lg font-bold text-slate-900 dark:text-white">Core Competency Matrix</h3>

            <!-- Medical AI & Evaluation -->
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700 dark:text-teal-400 block mb-2.5">
                Medical AI &amp; Clinical Evaluation
              </span>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-50 dark:bg-teal-950/70 text-teal-800 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800">LLM Output Auditing</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-50 dark:bg-teal-950/70 text-teal-800 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800">Clinical Fact-Checking</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-50 dark:bg-teal-950/70 text-teal-800 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800">Guideline Verification</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-50 dark:bg-teal-950/70 text-teal-800 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800">MCQ &amp; Rationale Authoring (MRCS Part A / USMLE)</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-50 dark:bg-teal-950/70 text-teal-800 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800">Rubric Scoring</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-teal-50 dark:bg-teal-950/70 text-teal-800 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800">Prompt Design</span>
              </div>
            </div>

            <!-- Data & Software -->
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-blue-700 dark:text-blue-400 block mb-2.5">
                Biostatistics, Code &amp; Digital Media
              </span>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-blue-50 dark:bg-blue-950/70 text-blue-800 dark:text-blue-300 border border-blue-200/80 dark:border-blue-800">R (Statistical Analysis)</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-blue-50 dark:bg-blue-950/70 text-blue-800 dark:text-blue-300 border border-blue-200/80 dark:border-blue-800">HTML</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-blue-50 dark:bg-blue-950/70 text-blue-800 dark:text-blue-300 border border-blue-200/80 dark:border-blue-800">GitHub</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700">Adobe Premiere Pro</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700">Adobe Photoshop</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700">Adobe Lightroom</span>
                <span class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700">Adobe After Effects</span>
              </div>
            </div>

            <!-- Languages -->
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 block mb-2.5">
                Languages
              </span>
              <div class="grid grid-cols-2 gap-2.5 text-xs">
                <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700 flex items-center justify-between">
                  <span class="font-bold text-slate-900 dark:text-white">Arabic</span>
                  <span class="px-2 py-0.5 rounded bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300 font-semibold">Native</span>
                </div>
                <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700 flex items-center justify-between">
                  <span class="font-bold text-slate-900 dark:text-white">English</span>
                  <span class="px-2 py-0.5 rounded bg-blue-100 dark:bg-blue-950 text-blue-800 dark:text-blue-300 font-semibold">Fluent</span>
                </div>
                <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700 flex items-center justify-between">
                  <span class="font-bold text-slate-900 dark:text-white">German</span>
                  <span class="px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-700 text-slate-700 dark:text-slate-300 font-medium">Beginner</span>
                </div>
                <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/80 dark:border-slate-700 flex items-center justify-between">
                  <span class="font-bold text-slate-900 dark:text-white">Japanese</span>
                  <span class="px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-700 text-slate-700 dark:text-slate-300 font-medium">Beginner</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Provided Portfolio & Reference Artifacts Directory -->
      <div class="space-y-4 pt-4">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
          <div>
            <span class="text-xs font-bold uppercase tracking-widest text-blue-600 dark:text-blue-400">VERIFIED SOURCE REPOSITORY</span>
            <h3 class="text-xl sm:text-2xl font-extrabold text-slate-900 dark:text-white mt-0.5">
              Provided Portfolio &amp; Reference Artifacts
            </h3>
          </div>
          <p class="text-xs text-slate-500 dark:text-slate-400">Click any artifact to inspect metadata or copy citation</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <!-- Artifact 1 -->
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 hover:border-teal-500 transition flex flex-col justify-between gap-4 shadow-sm">
            <div>
              <span class="inline-block px-2.5 py-0.5 rounded-md text-[10px] font-mono font-bold bg-teal-50 dark:bg-teal-950 text-teal-700 dark:text-teal-300 border border-teal-200 dark:border-teal-800">
                WEB APPLICATION
              </span>
              <h4 class="mt-2.5 text-sm font-bold text-slate-900 dark:text-white">
                1. Live Surgery II Q-Bank Web App
              </h4>
              <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">
                Production deployment (<code class="font-mono text-[11px]">surgery-delta.vercel.app</code>) housing 4,784 MRCS Part A-style MCQs.
              </p>
            </div>
            <div class="flex items-center gap-2 pt-2 border-t border-slate-100 dark:border-slate-800">
              <button onclick="openRefModal(0)" class="flex-1 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-800 dark:text-slate-200 transition">
                Inspect
              </button>
              <a href="https://surgery-delta.vercel.app/" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-teal-600 hover:bg-teal-700 text-white transition">
                Visit &nearr;
              </a>
            </div>
          </div>

          <!-- Artifact 2 -->
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 hover:border-teal-500 transition flex flex-col justify-between gap-4 shadow-sm">
            <div>
              <span class="inline-block px-2.5 py-0.5 rounded-md text-[10px] font-mono font-bold bg-blue-50 dark:bg-blue-950 text-blue-700 dark:text-blue-300 border border-blue-200 dark:border-blue-800">
                AUDIT ARTIFACTS
              </span>
              <h4 class="mt-2.5 text-sm font-bold text-slate-900 dark:text-white">
                2. Verified Q-Bank UI &amp; Explanation Screenshots
              </h4>
              <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">
                Authenticated item captures (<code class="font-mono text-[11px]">L4 · 37773</code> &amp; <code class="font-mono text-[11px]">L4 · 37817</code>) demonstrating distractor-level rationales and lecture grounding.
              </p>
            </div>
            <div class="flex items-center gap-2 pt-2 border-t border-slate-100 dark:border-slate-800">
              <button onclick="openRefModal(1)" class="flex-1 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-800 dark:text-slate-200 transition">
                Inspect Details
              </button>
              <button onclick="copyCitation(1)" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-blue-50 dark:bg-blue-950 text-blue-700 dark:text-blue-300 hover:bg-blue-100 transition">
                Copy
              </button>
            </div>
          </div>

          <!-- Artifact 3 -->
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 hover:border-teal-500 transition flex flex-col justify-between gap-4 shadow-sm">
            <div>
              <span class="inline-block px-2.5 py-0.5 rounded-md text-[10px] font-mono font-bold bg-indigo-50 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 border border-indigo-200 dark:border-indigo-800">
                PRIMARY BIOSTATS PDF
              </span>
              <h4 class="mt-2.5 text-sm font-bold text-slate-900 dark:text-white">
                3. NHANES 2005–2018 Statistical Analysis Report
              </h4>
              <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">
                7-page formal statistical report (<strong>N = 33,136</strong>; 27,931 complete cases) with survey-weighted Cox models and E-values.
              </p>
            </div>
            <div class="flex items-center gap-2 pt-2 border-t border-slate-100 dark:border-slate-800">
              <button onclick="openRefModal(2)" class="flex-1 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-800 dark:text-slate-200 transition">
                Inspect Details
              </button>
              <button onclick="copyCitation(2)" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-indigo-50 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300 hover:bg-indigo-100 transition">
                Copy
              </button>
            </div>
          </div>

          <!-- Artifact 4 -->
          <div class="p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/90 dark:border-slate-800 hover:border-teal-500 transition flex flex-col justify-between gap-4 shadow-sm">
            <div>
              <span class="inline-block px-2.5 py-0.5 rounded-md text-[10px] font-mono font-bold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700">
                CURRICULUM VITAE PDF
              </span>
              <h4 class="mt-2.5 text-sm font-bold text-slate-900 dark:text-white">
                4. Medical AI Data Annotator Resume
              </h4>
              <p class="mt-1.5 text-xs text-slate-600 dark:text-slate-400 leading-relaxed">
                Verified academic, clinical rotation, LLM evaluation, and biostatistics credentials for Mohamed Rokaya.
              </p>
            </div>
            <div class="flex items-center gap-2 pt-2 border-t border-slate-100 dark:border-slate-800">
              <button onclick="openRefModal(3)" class="flex-1 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-800 dark:text-slate-200 transition">
                Inspect Details
              </button>
              <button onclick="copyCitation(3)" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-200/80 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-300 transition">
                Copy
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Executive Footer -->
  <footer class="border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 py-8 mt-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500 dark:text-slate-400">
      <div>
        <strong class="text-slate-800 dark:text-slate-200">Mohamed Rokaya</strong> · Medical AI Data Annotator, Clinical Content Reviewer &amp; Biostatistician
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <a href="mailto:m7mdmahmoud9@gmail.com" class="hover:text-teal-600 dark:hover:text-teal-400 transition">m7mdmahmoud9@gmail.com</a>
        <span>·</span>
        <a href="https://surgery-delta.vercel.app/" target="_blank" rel="noopener noreferrer" class="hover:text-teal-600 dark:hover:text-teal-400 transition">Surgery II Q-Bank</a>
        <span>·</span>
        <a href="https://github.com/Mohamed6450" target="_blank" rel="noopener noreferrer" class="hover:text-teal-600 dark:hover:text-teal-400 transition">GitHub</a>
        <span>·</span>
        <a href="https://www.linkedin.com/in/mohamed-rokaya-616531254" target="_blank" rel="noopener noreferrer" class="hover:text-teal-600 dark:hover:text-teal-400 transition">LinkedIn</a>
      </div>
    </div>
  </footer>

  <!-- Interactive Application Logic -->
  <script>
    // =========================================================================
    // DATA: AUTHENTIC Q-BANK SAMPLES (AUDITED VS. UNAUDITED RAW LLM)
    // =========================================================================
    const mcqSamples = [
      {
        id: "L4 · 37773 · MEDIUM",
        topic: "Colorectal & Acute Abdomen — Uncomplicated Sigmoid Volvulus",
        stem: "A 72-year-old man presents with acute lower abdominal pain, obstipation, and massive abdominal distension. An abdominal X-ray shows a massively dilated loop of large bowel arising from the pelvis and extending toward the right upper quadrant with a classic 'coffee-bean' appearance. He is hemodynamically stable with no signs of peritonitis. Which of the following is the most appropriate initial step in management?",
        audited: {
          correctIndex: 2, // C
          options: [
            { letter: "A", text: "Urgent surgical sigmoidectomy with primary anastomosis" },
            { letter: "B", text: "Hartmann's procedure via emergency laparotomy" },
            { letter: "C", text: "Flexible sigmoidoscopy and decompression with rectal tube placement" },
            { letter: "D", text: "High-dose intravenous broad-spectrum antibiotics and observation" },
            { letter: "E", text: "Diagnostic barium enema to confirm the site of obstruction" }
          ],
          explanation: "Sigmoid volvulus occurs when a redundant sigmoid colon twists around its mesentery, leading to closed-loop obstruction. The abdominal radiograph classically demonstrates a dilated, inverted U-shaped loop ('coffee-bean' or 'bent inner tube' sign) pointing toward the right upper quadrant. In patients without clinical or radiological signs of bowel ischemia, necrosis, or perforation (i.e., hemodynamically stable, no peritonitis), the initial treatment of choice is non-operative endoscopic detorsion via flexible sigmoidoscopy (or rigid proctosigmoidoscopy) followed by placement of a flatus/rectal tube to maintain decompression and prevent early recurrence. Because recurrence rates after endoscopic decompression alone are very high (40–60%), elective sigmoid resection is typically performed during the same hospital admission.",
          distractors: [
            { label: "Option A & B", text: "Emergency surgery (sigmoidectomy with primary anastomosis or Hartmann's procedure) is reserved for patients with signs of bowel strangulation, gangrene, perforation, or failed endoscopic decompression." },
            { label: "Option D", text: "Conservative management with antibiotics alone will not relieve the mechanical closed-loop obstruction and risks progression to ischemia and perforation." },
            { label: "Option E", text: "Barium enema (which shows a 'bird's beak' deformity) is rarely used today for acute volvulus and is contraindicated if perforation is suspected; moreover, flexible sigmoidoscopy is both diagnostic and therapeutic." }
          ],
          lectureRef: "Lecture: L4 - Acute Abdomen & Intestinal Obstruction (Part 1) | Slide / Context: Sigmoid volvulus presentation (coffee-bean sign) and initial endoscopic decompression vs emergency laparotomy.",
          rubric: [
            { name: "Psychometric Balance", score: "98 / 100", status: "pass", note: "7–9 words/option; zero length cueing" },
            { name: "Clinical Guidance Accuracy", score: "100 / 100", status: "pass", note: "Includes 40–60% recurrence & elective resection rule" },
            { name: "Distractor Elimination", score: "100 / 100", status: "pass", note: "Explicit clinical rebuttal for every distractor" },
            { name: "Lecture Alignment", score: "Verified", status: "pass", note: "Anchored to L4 Slide Context" }
          ]
        },
        unaudited: {
          correctIndex: 2, // C
          options: [
            { letter: "A", text: "Urgent surgical resection" },
            { letter: "B", text: "Emergency laparotomy" },
            { letter: "C", text: "Perform non-operative flexible sigmoidoscopic detorsion and decompression with placement of a soft rectal flatus tube because the patient is hemodynamically stable and lacks signs of peritonitis or bowel ischemia" },
            { letter: "D", text: "Intravenous antibiotics" },
            { letter: "E", text: "Barium enema" }
          ],
          explanation: "Volvulus is a twisting of the colon that causes bowel obstruction and pain. Sometimes doctors operate immediately to remove the twisted part, while other times they might try a barium enema to see the bird's beak sign or give antibiotics and fluids to see if it untwists on its own. Since this patient has a coffee-bean sign on X-ray, decompression is generally considered helpful before deciding what to do next.",
          flawNotes: [
            "Severe Option-Length Cueing Bias: Option C is 29 words (~14.5x longer than 2-word distractors), allowing test-wise examinees to guess C without clinical knowledge.",
            "Ambiguous & Misleading Pedagogy: Falsely implies barium enema or antibiotics/fluids alone are reasonable initial management options in closed-loop obstruction.",
            "Omission of Definitive Follow-Up: Omits the 40–60% recurrence rate and same-admission elective sigmoidectomy.",
            "Zero Source Traceability: Missing curriculum lecture and slide grounding."
          ],
          lectureRef: null,
          rubric: [
            { name: "Psychometric Balance", score: "18 / 100", status: "fail", note: "Severe 14.5x length-cueing bias on Option C" },
            { name: "Clinical Guidance Accuracy", score: "42 / 100", status: "fail", note: "Suggests conservative fluids/barium enema ambiguously" },
            { name: "Distractor Elimination", score: "15 / 100", status: "fail", note: "No structured breakdown of why A/B/D/E fail" },
            { name: "Lecture Alignment", score: "0 / 100", status: "fail", note: "No lecture or slide reference attached" }
          ]
        }
      },
      {
        id: "L4 · 37817 · MEDIUM",
        topic: "Colorectal & Acute Abdomen — Strangulated / Peritonitic Sigmoid Volvulus",
        stem: "A 68-year-old woman with a history of chronic constipation and dementia from a nursing home is brought to the emergency department with sudden-onset colicky abdominal pain, vomiting, and severe abdominal distension. Her temperature is 38.6°C, heart rate is 124/min, and blood pressure is 88/54 mmHg. Abdominal examination reveals diffuse tenderness, guarding, and rebound tenderness. What is the most appropriate management?",
        audited: {
          correctIndex: 1, // B
          options: [
            { letter: "A", text: "Flexible sigmoidoscopic decompression and rectal tube insertion" },
            { letter: "B", text: "Emergency exploratory laparotomy with Hartmann's procedure" },
            { letter: "C", text: "Contrast-enhanced CT abdomen with oral and rectal contrast" },
            { letter: "D", text: "Intravenous fluid resuscitation and nasogastric decompression alone" },
            { letter: "E", text: "Diagnostic water-soluble contrast enema to relieve torsion" }
          ],
          explanation: "In an elderly patient presenting with acute large-bowel obstruction complicated by fever (38.6°C), tachycardia (124/min), hypotension (88/54 mmHg), and diffuse peritonitis (guarding and rebound tenderness), bowel strangulation, gangrene, or perforation must be presumed. Non-operative endoscopic decompression is strictly contraindicated once peritoneal signs or hemodynamic instability are present due to the high risk of iatrogenic perforation and worsening septic shock. Following immediate resuscitation, emergency exploratory laparotomy with resection of the necrotic sigmoid colon and end-colostomy (Hartmann's procedure) is the safest operative approach, avoiding primary anastomosis in an unstable, contaminated setting.",
          distractors: [
            { label: "Option A", text: "Flexible sigmoidoscopy is first-line only in stable, non-peritonitic patients and is contraindicated when gangrene or perforation is suspected." },
            { label: "Option C & E", text: "Imaging delays definitive surgical source control in a hemodynamically unstable patient with overt peritonitis; barium/contrast enema risks catastrophic peritoneal spillage." },
            { label: "Option D", text: "Supportive care alone fails to address necrotic bowel and leads to fatal septic shock." }
          ],
          lectureRef: "Lecture: L4 - Acute Abdomen & Intestinal Obstruction (Part 1) | Slide / Context: Complicated volvulus with strangulation/peritonitis — contraindications to endoscopy and indications for Hartmann's procedure.",
          rubric: [
            { name: "Psychometric Balance", score: "97 / 100", status: "pass", note: "7–9 words/option; uniform syntactic structure" },
            { name: "Clinical Guidance Accuracy", score: "100 / 100", status: "pass", note: "Enforces endoscopic contraindication in peritonitis" },
            { name: "Distractor Elimination", score: "100 / 100", status: "pass", note: "Explains perforation & delay risks for A/C/D/E" },
            { name: "Lecture Alignment", score: "Verified", status: "pass", note: "Anchored to L4 Strangulated Volvulus Slide" }
          ]
        },
        unaudited: {
          correctIndex: 1, // B
          options: [
            { letter: "A", text: "Flexible sigmoidoscopy" },
            { letter: "B", text: "Proceed directly to emergency exploratory laparotomy and resection via Hartmann's procedure because the presence of fever, hypotension, tachycardia, and rebound tenderness indicates bowel strangulation or gangrene" },
            { letter: "C", text: "Abdominal CT scan" },
            { letter: "D", text: "IV fluids and observation" },
            { letter: "E", text: "Contrast enema" }
          ],
          explanation: "This patient has abdominal distension and fever, which often happens in nursing home residents with chronic constipation. You could try flexible sigmoidoscopy first to decompress the colon and relieve the pressure, or order a contrast enema to confirm the diagnosis before considering surgery if the vital signs do not improve.",
          flawNotes: [
            "Severe Option-Length Cueing Bias: Option B is 26 words (~13x longer than 2-word distractors), giving away the answer key via length cueing.",
            "Clinically Dangerous Hallucination: Recommends trying flexible sigmoidoscopy or contrast enema first in a hypotensive patient with rebound tenderness—risking fatal perforation.",
            "Missing Operative Rationale: Fails to explain why end-colostomy (Hartmann's) is chosen over primary anastomosis in septic shock.",
            "Zero Source Traceability: Missing curriculum lecture and slide grounding."
          ],
          lectureRef: null,
          rubric: [
            { name: "Psychometric Balance", score: "20 / 100", status: "fail", note: "Severe 13x length-cueing bias on Option B" },
            { name: "Clinical Guidance Accuracy", score: "10 / 100", status: "fail", note: "Unsafe recommendation of endoscopy/enema in peritonitis" },
            { name: "Distractor Elimination", score: "12 / 100", status: "fail", note: "Contradicts correct key inside rationale text" },
            { name: "Lecture Alignment", score: "0 / 100", status: "fail", note: "No lecture or slide reference attached" }
          ]
        }
      }
    ];

    // =========================================================================
    // DATA: NHANES SUBGROUP FOREST PLOT (TABLE 4)
    // =========================================================================
    const forestSubgroups = [
      { group: "Low OBS (Tertile 1 — Pro-Oxidant)", hr: 1.33, low: 1.15, high: 1.54, highlight: false },
      { group: "Mid OBS (Tertile 2 — Intermediate)", hr: 1.00, low: 0.87, high: 1.15, highlight: false },
      { group: "High OBS (Tertile 3 — Antioxidant)", hr: 1.35, low: 1.14, high: 1.60, highlight: false },
      { group: "Diabetes: Yes (p-interaction = 0.047)", hr: 1.55, low: 1.22, high: 1.96, highlight: true },
      { group: "Diabetes: No", hr: 1.12, low: 1.02, high: 1.23, highlight: false },
      { group: "Age ≥ 60 Years", hr: 1.32, low: 1.19, high: 1.46, highlight: false },
      { group: "Age < 60 Years", hr: 1.17, low: 1.01, high: 1.35, highlight: false },
      { group: "Obese (BMI ≥ 30 kg/m²)", hr: 1.32, low: 1.16, high: 1.50, highlight: false },
      { group: "Hypertension: Yes", hr: 1.30, low: 1.17, high: 1.44, highlight: false },
      { group: "Prior CVD: Yes", hr: 1.28, low: 1.10, high: 1.49, highlight: false }
    ];

    // =========================================================================
    // DATA: REFERENCE ARTIFACTS MODAL DIRECTORY
    // =========================================================================
    const refArtifacts = [
      {
        tag: "ARTIFACT 01 · PRODUCTION WEB APPLICATION",
        title: "Surgery II (NMD4202) Q-Bank (MRCS Part A)",
        url: "https://surgery-delta.vercel.app/",
        citation: "Rokaya, M. (2023–2026). Surgery II (NMD4202) Q-Bank (MRCS Part A): 4,784 Curriculum-Tagged Surgical MCQs. Deployed at https://surgery-delta.vercel.app/",
        body: `
          <p><strong>Live Deployment URL:</strong> <a href="https://surgery-delta.vercel.app/" target="_blank" rel="noopener noreferrer" class="text-teal-600 dark:text-teal-400 underline font-semibold">https://surgery-delta.vercel.app/</a></p>
          <p><strong>Scope &amp; Architecture:</strong> Interactive surgical assessment platform designed for 4th-year MBBCh trainees preparing for institutional Surgery II (NMD4202) and MRCS Part A examinations.</p>
          <ul class="list-disc pl-5 space-y-1.5">
            <li><strong>Item Volume:</strong> 4,784 structured single-best-answer MCQs across gastrointestinal, hepatobiliary, vascular, trauma, breast, and endocrine surgery.</li>
            <li><strong>Quality Pipeline:</strong> Over 1,000 items manually audited by Mohamed Rokaya to eliminate option-length cueing, verify clinical guideline alignment, and append distractor-level rationales.</li>
          </ul>
        `
      },
      {
        tag: "ARTIFACT 02 · AUTHENTICATED Q-BANK AUDIT CAPTURES",
        title: "Verified Q-Bank UI & Explanation Screenshots (L4 · 37773 & L4 · 37817)",
        url: null,
        citation: "Rokaya, M. (2025). Verified Surgical Q-Bank Item Audit Captures: L4·37773 (Uncomplicated Sigmoid Volvulus) & L4·37817 (Strangulated Sigmoid Volvulus). AASTMT Surgery II (NMD4202).",
        body: `
          <p><strong>Verified Item IDs:</strong> <code class="font-mono px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">L4 · 37773 · MEDIUM</code> and <code class="font-mono px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">L4 · 37817 · MEDIUM</code></p>
          <p><strong>Clinical Contrast Demonstrated:</strong></p>
          <ul class="list-disc pl-5 space-y-1.5">
            <li><strong>Item 37773 (Stable Volvulus):</strong> Tests recognition of the classic 'coffee-bean' sign without peritoneal irritation, establishing flexible sigmoidoscopic decompression + rectal tube placement as first-line management, followed by same-admission elective sigmoidectomy due to 40–60% recurrence.</li>
            <li><strong>Item 37817 (Peritonitic / Strangulated Volvulus):</strong> Tests recognition of septic shock and rebound tenderness as absolute contraindications to endoscopy, requiring immediate resuscitation and emergency exploratory laparotomy with Hartmann's procedure.</li>
          </ul>
        `
      },
      {
        tag: "ARTIFACT 03 · SELECTED PRIMARY BIOSTATISTICS REPORT",
        title: "NHANES 2005–2018 Statistical Analysis Results Report (PDF)",
        url: null,
        citation: "Rokaya, M. et al. Statistical Analysis Results Report (NHANES 2005–2018): Systemic Immune-Inflammation Index (SII), Oxidative Balance Score (OBS), and Mortality (N = 33,136; 27,931 Complete Cases).",
        body: `
          <p><strong>Why Selected Over Exploratory HTML Draft:</strong> The formal 7-page PDF report contains complete survey-weighted Cox regression specifications (<code class="font-mono">WTMEC14YR</code>, <code class="font-mono">SDMVSTRA</code>, <code class="font-mono">SDMVPSU</code>; 105 strata, 214 PSUs, df = 109), formal Wald interaction p-values, joint exposure tables, restricted cubic splines, and E-values.</p>
          <ul class="list-disc pl-5 space-y-1.5">
            <li><strong>Cohorts:</strong> N = 33,136 eligible adults (3,551 deaths); N = 27,931 complete cases (2,867 all-cause deaths; 730 CVD; 684 cancer; mean follow-up 7.52 years).</li>
            <li><strong>Key Estimates:</strong> log(SII) all-cause HR = 1.20 (95% CI: 1.11–1.31); CVD mortality HR = 1.71 (95% CI: 1.40–2.08); High OBS T3 HR = 0.80 (95% CI: 0.70–0.91); SII × OBS interaction p = 0.019; High SII + Low OBS joint HR = 1.88 (95% CI: 1.55–2.28).</li>
          </ul>
        `
      },
      {
        tag: "ARTIFACT 04 · CURRICULUM VITAE",
        title: "Mohamed Rokaya — Medical AI Data Annotator Resume (PDF)",
        url: null,
        citation: "Rokaya, M. (2026). Curriculum Vitae: Medical AI Data Annotator, Clinical Content Reviewer & 4th-Year MBBCh Candidate (AASTMT – Alamein).",
        body: `
          <p><strong>Academic Standing:</strong> 4th-Year MBBCh Candidate at Arab Academy for Science, Technology &amp; Maritime Transport (AASTMT) – Alamein (2023–2028 Expected; Internship 2028–2030; Licensure 2030).</p>
          <p><strong>Core Domains:</strong> Human-in-the-loop LLM auditing, MRCS Part A / USMLE Step 1 clinical item engineering, evidence-based guideline verification, and survey-weighted biostatistical analysis in R.</p>
        `
      }
    ];

    // =========================================================================
    // STATE MANAGEMENT
    // =========================================================================
    let currentSampleIdx = 0;
    let currentAuditMode = 'audited'; // 'audited' | 'unaudited' | 'compare'
    let selectedAnswers = {
      '0-audited': 2,
      '0-unaudited': null,
      '1-audited': 1,
      '1-unaudited': null
    };

    // =========================================================================
    // THEME TOGGLE (Light Default -> Dark)
    // =========================================================================
    function toggleTheme() {
      const html = document.documentElement;
      const isDark = html.classList.toggle('dark');
      document.getElementById('icon-sun').classList.toggle('hidden', !isDark);
      document.getElementById('icon-moon').classList.toggle('hidden', isDark);
      localStorage.setItem('mr-portfolio-theme', isDark ? 'dark' : 'light');
    }

    // Initialize saved theme (defaults to crisp light mode)
    (function initTheme() {
      const saved = localStorage.getItem('mr-portfolio-theme');
      if (saved === 'dark') {
        document.documentElement.classList.add('dark');
        document.getElementById('icon-sun').classList.remove('hidden');
        document.getElementById('icon-moon').classList.add('hidden');
      }
    })();

    // =========================================================================
    // AUDIT LAB RENDERING
    // =========================================================================
    function selectSample(idx) {
      currentSampleIdx = idx;
      const btn1 = document.getElementById('btn-sample-1');
      const btn2 = document.getElementById('btn-sample-2');

      const activeClass = "px-3.5 py-2 rounded-xl text-left text-xs font-semibold border transition flex items-center gap-2 bg-white dark:bg-slate-800 border-teal-600 text-teal-800 dark:text-teal-300 shadow-sm";
      const inactiveClass = "px-3.5 py-2 rounded-xl text-left text-xs font-semibold border transition flex items-center gap-2 bg-slate-100/70 dark:bg-slate-800/40 border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-400 hover:bg-white dark:hover:bg-slate-800";

      btn1.className = idx === 0 ? activeClass : inactiveClass;
      btn2.className = idx === 1 ? activeClass : inactiveClass;

      renderAuditLab();
    }

    function setAuditMode(mode) {
      currentAuditMode = mode;
      const modes = ['audited', 'unaudited', 'compare'];
      modes.forEach(m => {
        const btn = document.getElementById(`mode-${m}`);
        if (m === mode) {
          btn.className = m === 'unaudited'
            ? "px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-rose-600 text-white shadow-sm"
            : "px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-white dark:bg-slate-900 text-teal-700 dark:text-teal-400 shadow-sm";
        } else {
          btn.className = "px-3 py-1.5 rounded-lg text-xs font-semibold transition text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white";
        }
      });
      renderAuditLab();
    }

    function chooseOption(versionKey, optIndex) {
      selectedAnswers[`${currentSampleIdx}-${versionKey}`] = optIndex;
      renderAuditLab();
    }

    function countWords(str) {
      return str.trim().split(/\s+/).filter(Boolean).length;
    }

    function renderVersionCard(sample, versionKey) {
      const data = sample[versionKey];
      const isAudited = versionKey === 'audited';
      const chosen = selectedAnswers[`${currentSampleIdx}-${versionKey}`];

      const headerBadge = isAudited
        ? `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-bold bg-teal-50 dark:bg-teal-950 text-teal-700 dark:text-teal-300 border border-teal-200 dark:border-teal-800">
             <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/></svg>
             AUDITED LIVE Q-BANK VERSION (CALIBRATED)
           </span>`
        : `<span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-bold bg-rose-50 dark:bg-rose-950 text-rose-700 dark:text-rose-300 border border-rose-200 dark:border-rose-800">
             <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
             UNAUDITED RAW LLM OUTPUT (FLAWED PSYCHOMETRICS)
           </span>`;

      const optionsHtml = data.options.map((opt, idx) => {
        const wc = countWords(opt.text);
        const isCorrect = idx === data.correctIndex;
        const isSelected = chosen === idx;

        let cardStyle = "border-slate-200 dark:border-slate-800 bg-slate-50/60 dark:bg-slate-800/40 hover:border-slate-400 dark:hover:border-slate-600";
        let badgeStyle = "bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 border-slate-300 dark:border-slate-700";
        let statusPill = "";

        if (chosen !== null) {
          if (isCorrect) {
            cardStyle = isAudited
              ? "border-teal-500 bg-teal-50/70 dark:bg-teal-950/40"
              : "border-amber-500 bg-amber-50/70 dark:bg-amber-950/30";
            badgeStyle = isAudited
              ? "bg-teal-600 text-white border-teal-600"
              : "bg-amber-600 text-white border-amber-600";
            statusPill = isAudited
              ? `<span class="px-2 py-0.5 rounded text-[10px] font-bold bg-teal-600 text-white">CORRECT KEY</span>`
              : `<span class="px-2 py-0.5 rounded text-[10px] font-bold bg-amber-600 text-white">KEY (LENGTH-CUED)</span>`;
          } else if (isSelected) {
            cardStyle = "border-rose-400 bg-rose-50/60 dark:bg-rose-950/30";
            badgeStyle = "bg-rose-600 text-white border-rose-600";
            statusPill = `<span class="px-2 py-0.5 rounded text-[10px] font-bold bg-rose-600 text-white">YOUR CHOICE</span>`;
          }
        }

        return `
          <button type="button" onclick="chooseOption('${versionKey}', ${idx})" class="w-full text-left p-3.5 rounded-xl border transition flex items-start justify-between gap-3 ${cardStyle}">
            <div class="flex items-start gap-3">
              <span class="w-6 h-6 rounded-lg border text-xs font-bold flex items-center justify-center shrink-0 mt-0.5 ${badgeStyle}">
                ${opt.letter}
              </span>
              <span class="text-xs sm:text-sm font-medium text-slate-800 dark:text-slate-200 leading-snug">
                ${opt.text}
              </span>
            </div>
            <div class="flex flex-col items-end gap-1 shrink-0">
              ${statusPill}
              <span class="font-mono text-[10px] px-1.5 py-0.5 rounded ${!isAudited && isCorrect ? 'bg-rose-100 dark:bg-rose-900/70 text-rose-700 dark:text-rose-300 font-bold' : 'bg-slate-200/70 dark:bg-slate-800 text-slate-500 dark:text-slate-400'}">
                ${wc} words
              </span>
            </div>
          </button>
        `;
      }).join('');

      const rationaleSection = isAudited
        ? `
          <div class="mt-5 p-5 rounded-2xl bg-slate-50 dark:bg-slate-950/70 border border-slate-200/90 dark:border-slate-800 space-y-4">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-teal-700 dark:text-teal-400">Audited Clinical Explanation</span>
              <p class="mt-1.5 text-xs sm:text-sm text-slate-700 dark:text-slate-300 leading-relaxed">
                ${data.explanation}
              </p>
            </div>

            <div class="space-y-2 pt-2 border-t border-slate-200/80 dark:border-slate-800">
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400">Distractor-Level Elimination Breakdown</span>
              ${data.distractors.map(d => `
                <div class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed flex items-start gap-2">
                  <span class="px-1.5 py-0.5 rounded font-mono font-bold text-[10px] bg-slate-200/80 dark:bg-slate-800 text-slate-800 dark:text-slate-200 shrink-0 mt-0.5">${d.label}</span>
                  <span>${d.text}</span>
                </div>
              `).join('')}
            </div>

            <div class="p-3 rounded-xl bg-teal-50/80 dark:bg-teal-950/50 border border-teal-200/80 dark:border-teal-800/70 flex items-start gap-2.5">
              <svg class="w-4 h-4 text-teal-600 dark:text-teal-400 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
              <span class="text-xs font-semibold text-teal-900 dark:text-teal-200 leading-snug">
                ${data.lectureRef}
              </span>
            </div>
          </div>
        `
        : `
          <div class="mt-5 p-5 rounded-2xl bg-rose-50/50 dark:bg-rose-950/20 border border-rose-200/80 dark:border-rose-900/60 space-y-4">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-rose-700 dark:text-rose-400">Unaudited Raw LLM Explanation (Flawed Guidance)</span>
              <p class="mt-1.5 text-xs sm:text-sm text-slate-700 dark:text-slate-300 leading-relaxed italic">
                "${data.explanation}"
              </p>
            </div>

            <div class="space-y-1.5 pt-2 border-t border-rose-200/70 dark:border-rose-900/50">
              <span class="text-[11px] font-bold uppercase tracking-wider text-rose-700 dark:text-rose-400">Human Annotator Audit Findings (Why Rejected)</span>
              <ul class="space-y-1.5 text-xs text-rose-900 dark:text-rose-200 list-disc pl-4 leading-relaxed">
                ${data.flawNotes.map(f => `<li>${f}</li>`).join('')}
              </ul>
            </div>

            <div class="p-3 rounded-xl bg-slate-200/70 dark:bg-slate-800/80 border border-slate-300 dark:border-slate-700 flex items-center gap-2 text-xs font-mono text-slate-600 dark:text-slate-400">
              <span>[MISSING SOURCE GROUNDING]: Zero lecture or clinical guideline reference provided.</span>
            </div>
          </div>
        `;

      return `
        <div class="space-y-4">
          <div>${headerBadge}</div>
          <div class="space-y-2.5">${optionsHtml}</div>
          ${rationaleSection}
        </div>
      `;
    }

    function renderTelemetry(sample) {
      const targetKey = currentAuditMode === 'unaudited' ? 'unaudited' : 'audited';
      const data = sample[targetKey];
      const isAudited = targetKey === 'audited';

      document.getElementById('telemetry-title').textContent = currentAuditMode === 'compare'
        ? "Item Calibration Diagnostics — Comparing Audited vs. Unaudited LLM Output"
        : isAudited
          ? "Item Calibration Diagnostics — Audited Live Q-Bank Version"
          : "Item Calibration Diagnostics — Unaudited Raw LLM Version (Flawed)";

      const wordCounts = data.options.map(o => countWords(o.text));
      const maxWc = Math.max(...wordCounts);
      const minWc = Math.min(...wordCounts);
      const ratio = (maxWc / Math.max(1, minWc)).toFixed(1);

      const ratioBadge = document.getElementById('cueing-ratio-badge');
      if (isAudited) {
        ratioBadge.className = "inline-flex items-center gap-2 px-3 py-1.5 rounded-xl text-xs font-mono font-bold bg-teal-100 dark:bg-teal-950 text-teal-800 dark:text-teal-300 border border-teal-200 dark:border-teal-800";
        ratioBadge.textContent = `Length-Cueing Ratio: ${ratio}x (Psychometrically Balanced)`;
      } else {
        ratioBadge.className = "inline-flex items-center gap-2 px-3 py-1.5 rounded-xl text-xs font-mono font-bold bg-rose-100 dark:bg-rose-950 text-rose-800 dark:text-rose-300 border border-rose-200 dark:border-rose-800";
        ratioBadge.textContent = `Length-Cueing Ratio: ${ratio}x (SEVERE CUEING BIAS)`;
      }

      // Render Option Word Count Bars
      const barsHtml = data.options.map((opt, idx) => {
        const wc = wordCounts[idx];
        const pct = Math.min(100, Math.round((wc / 30) * 100));
        const isCorrect = idx === data.correctIndex;
        const barColor = isAudited
          ? (isCorrect ? 'bg-teal-600' : 'bg-blue-500/80')
          : (isCorrect ? 'bg-rose-600' : 'bg-slate-400 dark:bg-slate-600');

        return `
          <div class="space-y-1">
            <div class="flex items-center justify-between text-xs">
              <span class="font-semibold text-slate-700 dark:text-slate-300">
                Option ${opt.letter} ${isCorrect ? '<span class="text-[10px] font-mono uppercase ml-1 px-1.5 py-0.2 rounded bg-slate-200 dark:bg-slate-800">[Key]</span>' : ''}
              </span>
              <span class="font-mono text-xs ${!isAudited && isCorrect ? 'font-bold text-rose-600 dark:text-rose-400' : 'text-slate-500 dark:text-slate-400'}">
                ${wc} words
              </span>
            </div>
            <div class="w-full h-2.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
              <div class="h-full rounded-full transition-all duration-300 ${barColor}" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      }).join('');
      document.getElementById('word-count-bars').innerHTML = barsHtml;

      // Render Rubric Scores
      const rubricHtml = data.rubric.map(r => {
        const pass = r.status === 'pass';
        return `
          <div class="p-3 rounded-xl border ${pass ? 'bg-teal-50/50 dark:bg-teal-950/30 border-teal-200/80 dark:border-teal-800/70' : 'bg-rose-50/50 dark:bg-rose-950/30 border-rose-200/80 dark:border-rose-800/70'}">
            <div class="flex items-center justify-between gap-1">
              <span class="text-xs font-bold text-slate-800 dark:text-slate-200">${r.name}</span>
              <span class="font-mono text-xs font-extrabold ${pass ? 'text-teal-700 dark:text-teal-400' : 'text-rose-600 dark:text-rose-400'}">${r.score}</span>
            </div>
            <p class="mt-1 text-[11px] text-slate-600 dark:text-slate-400 leading-snug">${r.note}</p>
          </div>
        `;
      }).join('');
      document.getElementById('rubric-scores').innerHTML = rubricHtml;
    }

    function renderAuditLab() {
      const sample = mcqSamples[currentSampleIdx];
      document.getElementById('q-badge-id').textContent = sample.id;
      document.getElementById('q-topic-tag').textContent = sample.topic;
      document.getElementById('q-stem').textContent = sample.stem;

      const workspace = document.getElementById('mcq-workspace');
      if (currentAuditMode === 'compare') {
        workspace.innerHTML = `
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
            <div class="lg:border-r lg:border-slate-200 dark:lg:border-slate-800 lg:pr-6">
              ${renderVersionCard(sample, 'audited')}
            </div>
            <div>
              ${renderVersionCard(sample, 'unaudited')}
            </div>
          </div>
        `;
      } else {
        workspace.innerHTML = renderVersionCard(sample, currentAuditMode);
      }

      renderTelemetry(sample);
    }

    // =========================================================================
    // NHANES TABS & FOREST PLOT RENDERING
    // =========================================================================
    function setNhanesTab(tabNum) {
      [1, 2, 3].forEach(n => {
        const btn = document.getElementById(`nhanes-tab-${n}`);
        const panel = document.getElementById(`nhanes-panel-${n}`);
        if (n === tabNum) {
          btn.className = "px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-blue-600 text-white shadow-sm";
          panel.classList.remove('hidden');
        } else {
          btn.className = "px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 border border-slate-200 dark:border-slate-700 hover:border-blue-500";
          panel.classList.add('hidden');
        }
      });
    }

    function renderForestPlot() {
      const container = document.getElementById('forest-plot-container');
      // Scale HR from 0.70 to 2.10 -> 0% to 100%
      const minScale = 0.70;
      const maxScale = 2.10;
      const toPct = val => Math.max(0, Math.min(100, ((val - minScale) / (maxScale - minScale)) * 100));
      const nullPct = toPct(1.00);

      const header = `
        <div class="hidden sm:grid sm:grid-cols-12 gap-4 pb-2 border-b border-slate-200 dark:border-slate-800 text-[11px] font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400">
          <div class="col-span-4">Subgroup Stratum</div>
          <div class="col-span-5 flex justify-between px-1">
            <span>0.70</span>
            <span>1.00 (Null)</span>
            <span>1.50</span>
            <span>2.10</span>
          </div>
          <div class="col-span-3 text-right">Adjusted HR (95% CI)</div>
        </div>
      `;

      const rows = forestSubgroups.map(item => {
        const leftPct = toPct(item.low);
        const rightPct = toPct(item.high);
        const pointPct = toPct(item.hr);
        const widthPct = Math.max(1.5, rightPct - leftPct);

        return `
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 sm:gap-4 items-center py-2 px-2 rounded-xl ${item.highlight ? 'bg-blue-50/80 dark:bg-blue-950/40 border border-blue-200 dark:border-blue-800' : 'hover:bg-white dark:hover:bg-slate-900/60'}">
            <div class="sm:col-span-4 text-xs font-semibold ${item.highlight ? 'text-blue-900 dark:text-blue-200' : 'text-slate-800 dark:text-slate-200'}">
              ${item.group}
            </div>
            <div class="sm:col-span-5 relative h-6 flex items-center">
              <!-- Track -->
              <div class="w-full h-1.5 rounded-full bg-slate-200/80 dark:bg-slate-800 relative">
                <!-- Null Reference Line (HR = 1.00) -->
                <div class="absolute top-[-8px] bottom-[-8px] w-px border-l border-dashed border-slate-500 dark:border-slate-400 z-10" style="left: ${nullPct}%"></div>
                <!-- 95% CI Whisker -->
                <div class="absolute top-0 bottom-0 rounded-full ${item.highlight ? 'bg-blue-600' : 'bg-teal-600'}" style="left: ${leftPct}%; width: ${widthPct}%"></div>
                <!-- Point Estimate Square -->
                <div class="absolute top-1/2 -translate-y-1/2 -translate-x-1/2 w-3 h-3 rounded-sm rotate-45 ${item.highlight ? 'bg-blue-700 ring-2 ring-white dark:ring-slate-900' : 'bg-teal-700 ring-2 ring-white dark:ring-slate-900'} z-20" style="left: ${pointPct}%"></div>
              </div>
            </div>
            <div class="sm:col-span-3 text-left sm:text-right font-mono text-xs font-bold ${item.highlight ? 'text-blue-700 dark:text-blue-300' : 'text-slate-700 dark:text-slate-300'}">
              ${item.hr.toFixed(2)} (${item.low.toFixed(2)}–${item.high.toFixed(2)})
            </div>
          </div>
        `;
      }).join('');

      container.innerHTML = header + rows;
    }

    // =========================================================================
    // MODAL & CLIPBOARD UTILITIES (NO alert() USED)
    // =========================================================================
    function showToast(msg) {
      const toast = document.getElementById('toast');
      document.getElementById('toast-message').textContent = msg;
      toast.classList.remove('hidden');
      requestAnimationFrame(() => {
        toast.classList.remove('translate-y-2', 'opacity-0');
      });
      setTimeout(() => {
        toast.classList.add('translate-y-2', 'opacity-0');
        setTimeout(() => toast.classList.add('hidden'), 300);
      }, 2600);
    }

    function copyTextFallback(text) {
      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast('Reference citation copied to clipboard');
      } catch (e) {
        showToast('Unable to copy automatically');
      }
      document.body.removeChild(textarea);
    }

    function copyCitation(idx) {
      copyTextFallback(refArtifacts[idx].citation);
    }

    function openRefModal(idx) {
      const art = refArtifacts[idx];
      document.getElementById('modal-tag').textContent = art.tag;
      document.getElementById('modal-title').textContent = art.title;
      document.getElementById('modal-body').innerHTML = art.body + `
        <div class="p-3.5 rounded-xl bg-slate-100 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 font-mono text-xs text-slate-700 dark:text-slate-300">
          ${art.citation}
        </div>
      `;

      const copyBtn = document.getElementById('modal-copy-btn');
      copyBtn.onclick = () => copyTextFallback(art.citation);

      const extLink = document.getElementById('modal-ext-link');
      if (art.url) {
        extLink.href = art.url;
        extLink.classList.remove('hidden');
      } else {
        extLink.classList.add('hidden');
      }

      const modal = document.getElementById('ref-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeRefModal() {
      const modal = document.getElementById('ref-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Close modal on backdrop click
    document.getElementById('ref-modal').addEventListener('click', function (e) {
      if (e.target === this) closeRefModal();
    });

    // =========================================================================
    // INITIALIZE ON LOAD
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      renderAuditLab();
      renderForestPlot();
    });
  </script>
</body>
</html>
