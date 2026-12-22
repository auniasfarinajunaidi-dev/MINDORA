# MINDORA
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Mindora — Feelings And Hope</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Inter (primary UI) & Lora (gentle wabi-sabi accents) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Lora:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet" />

  <script>
    // Configure Tailwind to use class-based dark mode and custom Mindora palette
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
            serif: ['Lora', 'Georgia', 'serif'],
          },
          colors: {
            sage: {
              50: '#f4f7f4',
              100: '#e5ece6',
              200: '#cad9cc',
              300: '#a3bea8',
              400: '#789c7f',
              500: '#5c7f63',
              600: '#48654e',
              700: '#3b5240',
              800: '#314335',
              900: '#29372c',
            },
            dusty: {
              50: '#f3f6f8',
              100: '#e3ebf0',
              200: '#c8d7e1',
              300: '#a2bbcb',
              400: '#7999af',
              500: '#5d7e95',
              600: '#4a667a',
              700: '#3e5464',
              800: '#354653',
              900: '#2f3d47',
            },
            sand: {
              50: '#fbf9f5',
              100: '#f5efe6',
              200: '#e9decb',
              300: '#dac6a9',
              400: '#c9ab84',
              500: '#b89266',
              600: '#a27c53',
              700: '#876445',
              800: '#6e523c',
              900: '#5b4534',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ==========================================================================
       MINDORA WABI-SABI DESIGN SYSTEM & AMBIENT ANIMATIONS
       ========================================================================== */
    :root {
      --bg-base: #f6f4ef;
      --glass-bg: rgba(255, 253, 249, 0.66);
      --glass-border: rgba(255, 255, 255, 0.72);
      --glass-shadow: 0 10px 32px -10px rgba(72, 101, 78, 0.12);
      --nav-bg: rgba(255, 253, 249, 0.80);
    }

    html.dark {
      --bg-base: #181e1b;
      --glass-bg: rgba(31, 39, 36, 0.66);
      --glass-border: rgba(255, 255, 255, 0.08);
      --glass-shadow: 0 12px 36px -10px rgba(0, 0, 0, 0.45);
      --nav-bg: rgba(26, 33, 30, 0.84);
    }

    * {
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background-color: var(--bg-base);
      transition: background-color 0.5s ease, color 0.4s ease;
      overflow-x: hidden;
    }

    /* Frosted Glass Card Surface */
    .glass-card {
      background: var(--glass-bg);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--glass-border);
      box-shadow: var(--glass-shadow);
      transition: background 0.4s ease, border-color 0.4s ease, transform 0.25s ease, box-shadow 0.25s ease;
    }

    .glass-nav {
      background: var(--nav-bg);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border-top: 1px solid var(--glass-border);
      box-shadow: 0 -8px 30px -12px rgba(40, 55, 45, 0.12);
    }

    /* Slow Drifting Blurred Organic Shapes (Background Sanctuary) */
    .blob {
      position: fixed;
      border-radius: 50%;
      filter: blur(75px);
      opacity: 0.52;
      pointer-events: none;
      z-index: 0;
      will-change: transform;
    }

    html.dark .blob {
      opacity: 0.22;
      filter: blur(90px);
    }

    .blob-sage {
      width: 340px;
      height: 340px;
      background: radial-gradient(circle, #a8c5ad 0%, rgba(168, 197, 173, 0) 72%);
      top: -90px;
      left: -80px;
      animation: driftOne 26s ease-in-out infinite alternate;
    }

    .blob-dusty {
      width: 360px;
      height: 360px;
      background: radial-gradient(circle, #a9c2d1 0%, rgba(169, 194, 209, 0) 72%);
      bottom: 8%;
      right: -110px;
      animation: driftTwo 32s ease-in-out infinite alternate;
    }

    .blob-sand {
      width: 310px;
      height: 310px;
      background: radial-gradient(circle, #e2ccb0 0%, rgba(226, 204, 176, 0) 72%);
      top: 42%;
      left: 18%;
      animation: driftThree 29s ease-in-out infinite alternate;
    }

    @keyframes driftOne {
      0%   { transform: translate(0px, 0px) scale(1); }
      50%  { transform: translate(45px, 35px) scale(1.08); }
      100% { transform: translate(-20px, 60px) scale(0.96); }
    }

    @keyframes driftTwo {
      0%   { transform: translate(0px, 0px) scale(1); }
      50%  { transform: translate(-50px, -30px) scale(1.1); }
      100% { transform: translate(20px, -55px) scale(0.95); }
    }

    @keyframes driftThree {
      0%   { transform: translate(0px, 0px) scale(1); }
      50%  { transform: translate(-35px, 40px) scale(1.05); }
      100% { transform: translate(40px, -25px) scale(0.98); }
    }

    /* Gentle View Fade-in */
    .fade-in-up {
      animation: fadeInUp 0.42s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Vent Release Animation: Dissolve upward like mist */
    .vent-releasing {
      animation: ventDissolve 1.35s cubic-bezier(0.25, 0.8, 0.25, 1) forwards;
    }

    @keyframes ventDissolve {
      0% {
        opacity: 1;
        transform: translateY(0) scale(1);
        filter: blur(0px);
      }
      60% {
        opacity: 0.4;
        transform: translateY(-18px) scale(0.98);
        filter: blur(4px);
      }
      100% {
        opacity: 0;
        transform: translateY(-42px) scale(0.95);
        filter: blur(12px);
      }
    }

    /* Jar Firefly / Glowing Note Float */
    @keyframes floatGlow {
      0%, 100% { transform: translateY(0px) scale(1); opacity: 0.78; }
      50%      { transform: translateY(-6px) scale(1.12); opacity: 1; }
    }

    .jar-mote {
      animation: floatGlow 4.2s ease-in-out infinite;
    }

    /* Gentle Breathing Circle for Vent Post-Release */
    @keyframes breatheRing {
      0%, 100% { transform: scale(0.92); opacity: 0.45; }
      50%      { transform: scale(1.14); opacity: 0.85; }
    }

    .breathe-ring {
      animation: breatheRing 6s ease-in-out infinite;
    }

    /* Hide scrollbar cleanly while preserving scrolling */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>

<body class="font-sans text-sage-900 dark:text-sand-100 antialiased min-h-screen selection:bg-sage-200 dark:selection:bg-sage-700">

  <!-- Ambient Slow-Drifting Organic Background Shapes -->
  <div class="blob blob-sage" aria-hidden="true"></div>
  <div class="blob blob-dusty" aria-hidden="true"></div>
  <div class="blob blob-sand" aria-hidden="true"></div>

  <!-- ========================================================================
       AUTHENTICATION VIEW (Sign In / Welcome)
       ======================================================================== -->
  <div id="authView" class="relative z-10 min-h-screen flex items-center justify-center p-4 sm:p-6 hidden">
    <div class="w-full max-w-md glass-card rounded-3xl p-7 sm:p-9 fade-in-up">
      <!-- Mindora Lotus Logo -->
      <div class="flex flex-col items-center text-center mb-7">
        <div class="w-20 h-20 rounded-2xl bg-gradient-to-br from-[#76967f] to-[#5a7964] flex items-center justify-center shadow-lg shadow-sage-700/15 mb-4">
          <svg class="w-14 h-14" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Mindora Lotus Logo">
            <defs>
              <radialGradient id="lotusGlowAuth" cx="50%" cy="68%" r="45%">
                <stop offset="0%" stop-color="#FFFDF5" stop-opacity="1" />
                <stop offset="60%" stop-color="#F7EAD3" stop-opacity="0.92" />
                <stop offset="100%" stop-color="#F2DFC2" stop-opacity="0.86" />
              </radialGradient>
              <filter id="softHaloAuth" x="-25%" y="-25%" width="150%" height="150%">
                <feGaussianBlur stdDeviation="5" result="blur" />
                <feMerge>
                  <feMergeNode in="blur" />
                  <feMergeNode in="SourceGraphic" />
                </feMerge>
              </filter>
            </defs>
            <g filter="url(#softHaloAuth)">
              <!-- Center Petal -->
              <path d="M60 18 C74 36 76 62 60 84 C44 62 46 36 60 18 Z" fill="url(#lotusGlowAuth)" />
              <!-- Left Upper Petal -->
              <path d="M22 40 C42 40 54 56 57 82 C36 77 24 62 22 40 Z" fill="url(#lotusGlowAuth)" opacity="0.95" />
              <!-- Right Upper Petal -->
              <path d="M98 40 C78 40 66 56 63 82 C84 77 96 62 98 40 Z" fill="url(#lotusGlowAuth)" opacity="0.95" />
              <!-- Left Lower Petal -->
              <path d="M18 76 C33 68 48 72 57 86 C42 96 27 91 18 76 Z" fill="url(#lotusGlowAuth)" opacity="0.9" />
              <!-- Right Lower Petal -->
              <path d="M102 76 C87 68 72 72 63 86 C78 96 93 91 102 76 Z" fill="url(#lotusGlowAuth)" opacity="0.9" />
              <!-- Warm Glowing Core -->
              <circle cx="60" cy="76" r="9" fill="#FFFDF4" opacity="0.85" />
            </g>
          </svg>
        </div>
        <h1 class="font-serif text-2xl sm:text-3xl font-medium tracking-tight text-sage-900 dark:text-sand-50">Mindora</h1>
        <p class="text-xs uppercase tracking-[0.22em] text-sage-600 dark:text-sage-300 mt-1">Feelings And Hope</p>
        <p class="text-sm text-sage-700/80 dark:text-sand-200/75 mt-3 max-w-xs leading-relaxed">
          A quiet, private space to check in with your day—at your own gentle pace.
        </p>
      </div>

      <!-- Sign In Form -->
      <form id="authForm" class="space-y-4">
        <div>
          <label for="authName" class="block text-xs font-medium text-sage-700 dark:text-sand-200 mb-1.5 ml-1">What should we call you?</label>
          <input id="authName" type="text" required placeholder="e.g. Aina, Daniel, Sarah"
            class="w-full px-4 py-3 rounded-2xl bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sage-900 dark:text-sand-50 placeholder-sage-400 focus:outline-none focus:ring-2 focus:ring-sage-400/60 transition" />
        </div>
        <div>
          <label for="authEmail" class="block text-xs font-medium text-sage-700 dark:text-sand-200 mb-1.5 ml-1">Email</label>
          <input id="authEmail" type="email" required placeholder="you@example.com"
            class="w-full px-4 py-3 rounded-2xl bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sage-900 dark:text-sand-50 placeholder-sage-400 focus:outline-none focus:ring-2 focus:ring-sage-400/60 transition" />
        </div>
        <div>
          <label for="authPassword" class="block text-xs font-medium text-sage-700 dark:text-sand-200 mb-1.5 ml-1">Password</label>
          <input id="authPassword" type="password" required minlength="4" placeholder="••••••••"
            class="w-full px-4 py-3 rounded-2xl bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sage-900 dark:text-sand-50 placeholder-sage-400 focus:outline-none focus:ring-2 focus:ring-sage-400/60 transition" />
        </div>

        <button type="submit"
          class="w-full py-3.5 px-5 rounded-2xl bg-sage-600 hover:bg-sage-700 active:scale-[0.99] text-white font-medium text-sm shadow-md shadow-sage-700/15 transition">
          Enter Mindora
        </button>

        <button type="button" id="quickDemoBtn"
          class="w-full py-3 px-5 rounded-2xl bg-sand-200/60 hover:bg-sand-200 dark:bg-white/5 dark:hover:bg-white/10 text-sage-800 dark:text-sand-200 font-medium text-sm transition">
          Try Quick Demo (No Typing Needed)
        </button>
      </form>

      <!-- Hybrid Privacy Assurance -->
      <div class="mt-6 pt-5 border-t border-sage-200/70 dark:border-white/10 text-center space-y-2">
        <p class="text-xs text-sage-600 dark:text-sand-200/70 leading-relaxed">
          <span class="font-medium text-sage-800 dark:text-sand-100">Privacy-first by design:</span> Your account only keeps your name and theme. Journals, check-ins, steps, and jar notes stay strictly on this device.
        </p>
        <button type="button" onclick="openCrisisModal()"
          class="inline-flex items-center gap-1.5 text-xs font-medium text-dusty-600 dark:text-dusty-300 hover:underline pt-1">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/></svg>
          Need immediate support? Malaysian Helplines
        </button>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       MAIN APPLICATION SHELL (Mobile-First Sanctuary)
       ======================================================================== -->
  <div id="appShell" class="relative z-10 min-h-screen flex flex-col max-w-lg mx-auto hidden">

    <!-- Top Header Bar -->
    <header class="sticky top-0 z-20 px-5 pt-5 pb-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-[#76967f] to-[#5a7964] flex items-center justify-center shadow-sm">
          <svg class="w-6 h-6" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <path d="M60 18 C74 36 76 62 60 84 C44 62 46 36 60 18 Z" fill="#F9EFE0" />
            <path d="M22 40 C42 40 54 56 57 82 C36 77 24 62 22 40 Z" fill="#F9EFE0" opacity="0.93" />
            <path d="M98 40 C78 40 66 56 63 82 C84 77 96 62 98 40 Z" fill="#F9EFE0" opacity="0.93" />
            <path d="M18 76 C33 68 48 72 57 86 C42 96 27 91 18 76 Z" fill="#F9EFE0" opacity="0.88" />
            <path d="M102 76 C87 68 72 72 63 86 C78 96 93 91 102 76 Z" fill="#F9EFE0" opacity="0.88" />
          </svg>
        </div>
        <div>
          <span class="font-serif text-lg font-medium tracking-tight text-sage-900 dark:text-sand-50 leading-none block">Mindora</span>
          <span class="text-[10px] uppercase tracking-[0.18em] text-sage-600/80 dark:text-sage-300/80">Feelings &amp; Hope</span>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <!-- Direct Crisis Support Button (Always 1 Tap Away) -->
        <button onclick="openCrisisModal()" aria-label="Crisis Support Helplines"
          class="glass-card flex items-center gap-1.5 px-3 py-2 rounded-2xl text-xs font-medium text-dusty-700 dark:text-dusty-200 hover:scale-[1.02] active:scale-[0.98]">
          <svg class="w-4 h-4 text-dusty-500 dark:text-dusty-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
          </svg>
          <span>Support</span>
        </button>

        <!-- Theme Quick Toggle -->
        <button onclick="toggleTheme()" id="headerThemeBtn" aria-label="Toggle Light or Dark Mode"
          class="glass-card p-2.5 rounded-2xl text-sage-700 dark:text-sand-200 hover:scale-[1.03] active:scale-[0.97]">
          <svg id="themeIconSun" class="w-4 h-4 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m8.66-10h-1M4.34 12h-1m15.07 6.07l-.71-.71M6.34 6.34l-.71-.71m12.73 0l-.71.71M6.34 17.66l-.71.71M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <svg id="themeIconMoon" class="w-4 h-4 block dark:hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
        </button>

        <!-- Settings & Profile Button -->
        <button onclick="openSettingsModal()" aria-label="Profile and Settings"
          class="glass-card p-2.5 rounded-2xl text-sage-700 dark:text-sand-200 hover:scale-[1.03] active:scale-[0.97]">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
        </button>
      </div>
    </header>

    <!-- Main Scrollable Content Area -->
    <main class="flex-1 px-5 pb-28 pt-2">

      <!-- ====================================================================
           TAB 1: HOME (Warm Greeting & Daily Mood Check-in)
           ==================================================================== -->
      <section id="tab-home" class="tab-section space-y-5 fade-in-up">
        <!-- Time-based Greeting -->
        <div class="pt-1 pb-1">
          <p id="todayDateLabel" class="text-xs uppercase tracking-[0.16em] text-sage-600/80 dark:text-sage-300/80 mb-1"></p>
          <h2 id="homeGreeting" class="font-serif text-2xl sm:text-3xl font-medium text-sage-900 dark:text-sand-50 leading-snug">
            Good evening, Friend
          </h2>
          <p class="text-sm text-sage-700/80 dark:text-sand-200/75 mt-1">
            Take a quiet breath. There is no rush here.
          </p>
        </div>

        <!-- Primary Daily Mood Check-in Card -->
        <div class="glass-card rounded-3xl p-6">
          <div class="flex items-start justify-between gap-3 mb-4">
            <div>
              <h3 class="text-base font-semibold text-sage-900 dark:text-sand-50">Daily Mood Check-in</h3>
              <p class="text-xs text-sage-600 dark:text-sand-200/70 mt-0.5">How is your heart feeling today?</p>
            </div>
            <span id="checkinStatusPill" class="px-2.5 py-1 rounded-full text-[11px] font-medium bg-sage-100 text-sage-700 dark:bg-sage-800/80 dark:text-sage-200">
              1 tap
            </span>
          </div>

          <!-- 5 Gentle Mood Options -->
          <div id="moodOptionsGrid" class="grid grid-cols-5 gap-2 sm:gap-3">
            <!-- Rendered via JS for clean state sync -->
          </div>

          <!-- Optional 1-line check-in note (shown softly after mood tap or while editing) -->
          <div id="moodNoteBox" class="mt-4 hidden">
            <div class="flex gap-2">
              <input id="moodNoteInput" type="text" maxlength="120" placeholder="Add a short word about today (optional)..."
                class="flex-1 px-3.5 py-2.5 rounded-2xl text-xs bg-white/70 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sage-900 dark:text-sand-50 placeholder-sage-400 focus:outline-none focus:ring-2 focus:ring-sage-400/50" />
              <button onclick="saveMoodNote()"
                class="px-4 py-2.5 rounded-2xl text-xs font-medium bg-sage-600 hover:bg-sage-700 text-white transition">
                Save
              </button>
            </div>
          </div>

          <!-- Warm Confirmation & Gentle Cross-Link Suggestion -->
          <div id="checkinFeedback" class="mt-5 pt-4 border-t border-sage-200/60 dark:border-white/10 hidden">
            <p id="checkinFeedbackText" class="text-sm text-sage-800 dark:text-sand-100 leading-relaxed"></p>
            <button id="checkinCrossLink" onclick=""
              class="mt-3 inline-flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs font-medium bg-sage-100/90 hover:bg-sage-200/80 dark:bg-white/10 dark:hover:bg-white/15 text-sage-800 dark:text-sand-100 transition">
              <span id="checkinCrossLinkLabel">Explore a gentle step</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
            </button>
          </div>
        </div>

        <!-- Gentle Recent Rhythm (No streaks, no pressure) -->
        <div class="glass-card rounded-3xl p-5">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-sm font-medium text-sage-900 dark:text-sand-100">Recent Check-ins</h3>
            <span class="text-[11px] text-sage-500 dark:text-sand-300/60">No streaks · On this device</span>
          </div>
          <div id="recentCheckinsList" class="space-y-2">
            <!-- Populated via JS -->
          </div>
        </div>

        <!-- Soft Quick-Access Sanctuary Cards -->
        <div class="grid grid-cols-2 gap-3">
          <button onclick="switchTab('vent')" class="glass-card rounded-3xl p-4 text-left hover:scale-[1.01] active:scale-[0.98]">
            <div class="w-9 h-9 rounded-2xl bg-dusty-100 dark:bg-dusty-800/70 text-dusty-600 dark:text-dusty-200 flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z"/></svg>
            </div>
            <p class="text-sm font-medium text-sage-900 dark:text-sand-50">Let something out</p>
            <p class="text-xs text-sage-600/80 dark:text-sand-200/70 mt-0.5">Vent freely, never saved</p>
          </button>

          <button onclick="switchTab('jar')" class="glass-card rounded-3xl p-4 text-left hover:scale-[1.01] active:scale-[0.98]">
            <div class="w-9 h-9 rounded-2xl bg-sand-100 dark:bg-sand-800/60 text-sand-700 dark:text-sand-200 flex items-center justify-center mb-3">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/></svg>
            </div>
            <p class="text-sm font-medium text-sage-900 dark:text-sand-50">Open a kind note</p>
            <p class="text-xs text-sage-600/80 dark:text-sand-200/70 mt-0.5">Visit your Hope Jar</p>
          </button>
        </div>
      </section>

      <!-- ====================================================================
           TAB 2: JOURNAL (Private On-Device Postcards)
           ==================================================================== -->
      <section id="tab-journal" class="tab-section space-y-5 hidden fade-in-up">
        <div class="flex items-end justify-between gap-3 pt-1">
          <div>
            <h2 class="font-serif text-2xl font-medium text-sage-900 dark:text-sand-50">Journal</h2>
            <p class="text-xs text-sage-600 dark:text-sand-200/70 mt-1 flex items-center gap-1.5">
              <svg class="w-3.5 h-3.5 text-sage-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
              Stored privately on this device only
            </p>
          </div>
          <button onclick="openJournalSheet()"
            class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-2xl bg-sage-600 hover:bg-sage-700 active:scale-[0.98] text-white text-xs font-medium shadow-md shadow-sage-700/15 transition">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/></svg>
            Write
          </button>
        </div>

        <!-- Gentle Optional Prompt Banner -->
        <div class="glass-card rounded-2xl px-4 py-3.5 flex items-center justify-between gap-3">
          <div class="min-w-0">
            <p class="text-[10px] uppercase tracking-[0.16em] text-sage-500 dark:text-sage-300">Gentle prompt</p>
            <p id="journalPromptText" class="text-xs text-sage-800 dark:text-sand-100 mt-0.5 italic font-serif"></p>
          </div>
          <button onclick="cycleJournalPrompt()" aria-label="Next prompt"
            class="shrink-0 p-2 rounded-xl text-sage-600 dark:text-sand-200 hover:bg-sage-100 dark:hover:bg-white/10 transition">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
          </button>
        </div>

        <!-- Chronological Soft Postcard List -->
        <div id="journalList" class="space-y-3.5">
          <!-- Rendered via JS -->
        </div>
      </section>

      <!-- ====================================================================
           TAB 3: VENT (Ephemeral Release — Never Saved)
           ==================================================================== -->
      <section id="tab-vent" class="tab-section space-y-5 hidden fade-in-up">
        <div class="pt-1">
          <h2 class="font-serif text-2xl font-medium text-sage-900 dark:text-sand-50">Vent</h2>
          <p class="text-sm text-sage-700/80 dark:text-sand-200/75 mt-1">
            Set down whatever feels heavy right now.
          </p>
        </div>

        <!-- Explicit Privacy Reassurance Pill -->
        <div class="rounded-2xl px-4 py-3 bg-dusty-100/70 dark:bg-dusty-900/50 border border-dusty-200/80 dark:border-dusty-700/40 flex items-start gap-2.5">
          <svg class="w-4 h-4 text-dusty-600 dark:text-dusty-300 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
          </svg>
          <p class="text-xs text-dusty-800 dark:text-dusty-200 leading-relaxed">
            <strong>Nothing you type here is ever saved, logged, or sent anywhere.</strong> When you let it go, it disappears completely.
          </p>
        </div>

        <!-- Open Vent Canvas -->
        <div id="ventCanvasCard" class="glass-card rounded-3xl p-5 transition-all">
          <textarea id="ventTextarea" rows="8"
            placeholder="Let it all out... no filter, no judgment, no record."
            class="w-full bg-transparent resize-none text-sm sm:text-base leading-relaxed text-sage-900 dark:text-sand-50 placeholder-sage-400/80 dark:placeholder-sand-300/40 focus:outline-none"></textarea>

          <div class="mt-4 pt-3.5 border-t border-sage-200/60 dark:border-white/10 flex items-center justify-between gap-3">
            <span class="text-[11px] text-sage-500 dark:text-sand-300/60">Disappears on release</span>
            <button id="letItGoBtn" onclick="releaseVent()"
              class="inline-flex items-center gap-2 px-5 py-3 rounded-2xl bg-dusty-600 hover:bg-dusty-700 active:scale-[0.98] text-white text-xs font-medium shadow-md shadow-dusty-700/15 transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"/></svg>
              Let It Go
            </button>
          </div>
        </div>

        <!-- Post-Release Quiet Breathing State -->
        <div id="ventReleasedState" class="glass-card rounded-3xl p-8 text-center hidden fade-in-up">
          <div class="w-16 h-16 mx-auto rounded-full bg-dusty-200/70 dark:bg-dusty-700/40 flex items-center justify-center mb-4 breathe-ring">
            <div class="w-8 h-8 rounded-full bg-dusty-400/50 dark:bg-dusty-400/40"></div>
          </div>
          <h3 class="font-serif text-lg font-medium text-sage-900 dark:text-sand-50">Released into the quiet.</h3>
          <p class="text-xs text-sage-600 dark:text-sand-200/75 mt-2 max-w-xs mx-auto leading-relaxed">
            Nothing was kept. Take one slow breath in… and gently let it out.
          </p>
          <button onclick="resetVentCanvas()"
            class="mt-5 px-5 py-2.5 rounded-2xl text-xs font-medium bg-sage-100 hover:bg-sage-200 dark:bg-white/10 dark:hover:bg-white/15 text-sage-800 dark:text-sand-100 transition">
            Write again if you need to
          </button>
        </div>
      </section>

      <!-- ====================================================================
           TAB 4: STEPS (At Most 3 Gentle, Energy-Matched Micro Steps)
           ==================================================================== -->
      <section id="tab-steps" class="tab-section space-y-5 hidden fade-in-up">
        <div class="pt-1">
          <h2 class="font-serif text-2xl font-medium text-sage-900 dark:text-sand-50">Steps</h2>
          <p class="text-sm text-sage-700/80 dark:text-sand-200/75 mt-1">
            At most 3 tiny next steps matched to your energy. No streaks, no pressure.
          </p>
        </div>

        <!-- Energy Level Selector -->
        <div class="glass-card rounded-3xl p-2 grid grid-cols-3 gap-1.5">
          <button onclick="selectEnergy('low')" id="energyBtn-low"
            class="energy-pill py-3 px-2 rounded-2xl text-center transition">
            <span class="block text-xs font-semibold">Low</span>
            <span class="block text-[10px] opacity-75 mt-0.5">Very gentle</span>
          </button>
          <button onclick="selectEnergy('medium')" id="energyBtn-medium"
            class="energy-pill py-3 px-2 rounded-2xl text-center transition">
            <span class="block text-xs font-semibold">Medium</span>
            <span class="block text-[10px] opacity-75 mt-0.5">Steady pace</span>
          </button>
          <button onclick="selectEnergy('high')" id="energyBtn-high"
            class="energy-pill py-3 px-2 rounded-2xl text-center transition">
            <span class="block text-xs font-semibold">High</span>
            <span class="block text-[10px] opacity-75 mt-0.5">A little room</span>
          </button>
        </div>

        <!-- Max 3 Gentle Task Cards -->
        <div id="stepsList" class="space-y-3">
          <!-- Rendered via JS -->
        </div>

        <!-- Soft Encouragement Footer -->
        <div class="glass-card rounded-2xl px-4 py-3.5 flex items-center justify-between gap-3">
          <p id="stepsEncouragement" class="text-xs text-sage-700 dark:text-sand-200/80 leading-relaxed">
            Doing one is plenty. Resting counts too.
          </p>
          <button onclick="refreshStepsForLevel()"
            class="shrink-0 px-3 py-1.5 rounded-xl text-[11px] font-medium bg-sage-100/80 hover:bg-sage-200/80 dark:bg-white/10 dark:hover:bg-white/15 text-sage-800 dark:text-sand-100 transition">
            Fresh ideas
          </button>
        </div>
      </section>

      <!-- ====================================================================
           TAB 5: JAR (Uplifting Moments & Affirmations)
           ==================================================================== -->
      <section id="tab-jar" class="tab-section space-y-5 hidden fade-in-up">
        <div class="pt-1 flex items-end justify-between">
          <div>
            <h2 class="font-serif text-2xl font-medium text-sage-900 dark:text-sand-50">Hope Jar</h2>
            <p class="text-sm text-sage-700/80 dark:text-sand-200/75 mt-1">
              Collect small bright moments and open one whenever you need warmth.
            </p>
          </div>
        </div>

        <!-- Translucent Glowing Jar Visual -->
        <div class="glass-card rounded-3xl p-6 text-center relative overflow-hidden">
          <div class="relative w-44 h-48 mx-auto my-2 flex items-center justify-center">
            <svg viewBox="0 0 180 200" class="w-full h-full drop-shadow-md" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Glowing Hope Jar">
              <defs>
                <linearGradient id="jarGlass" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#ffffff" stop-opacity="0.58" />
                  <stop offset="50%" stop-color="#e9decb" stop-opacity="0.22" />
                  <stop offset="100%" stop-color="#a8c5ad" stop-opacity="0.34" />
                </linearGradient>
                <radialGradient id="jarInnerGlow" cx="50%" cy="62%" r="48%">
                  <stop offset="0%" stop-color="#fce9c5" stop-opacity="0.85" />
                  <stop offset="65%" stop-color="#f3d6a7" stop-opacity="0.25" />
                  <stop offset="100%" stop-color="#f3d6a7" stop-opacity="0" />
                </radialGradient>
              </defs>
              <!-- Soft Inner Glow -->
              <circle cx="90" cy="126" r="56" fill="url(#jarInnerGlow)" />
              <!-- Wooden / Cork Lid -->
              <rect x="54" y="16" width="72" height="16" rx="6" fill="#c9ab84" />
              <rect x="60" y="32" width="60" height="10" rx="3" fill="#b89266" opacity="0.85" />
              <!-- Jar Body -->
              <path d="M56 42 H124 C132 42 142 54 144 68 L148 156 C149 174 136 186 118 186 H62 C44 186 31 174 32 156 L36 68 C38 54 48 42 56 42 Z"
                fill="url(#jarGlass)" stroke="rgba(255,255,255,0.75)" stroke-width="2.2" />
              <!-- Glass Highlight -->
              <path d="M48 72 C46 105 46 135 50 162" stroke="rgba(255,255,255,0.65)" stroke-width="3" stroke-linecap="round" />
              <!-- Floating Glowing Notes / Motes inside Jar (Dynamic group) -->
              <g id="jarMotesGroup"></g>
            </svg>
          </div>

          <p id="jarCountLabel" class="text-xs text-sage-600 dark:text-sand-200/75 mb-5">0 uplifting moments tucked inside</p>

          <!-- Jar Primary Actions -->
          <div class="grid grid-cols-2 gap-3">
            <button onclick="openRandomJarNote()"
              class="py-3.5 px-4 rounded-2xl bg-sage-600 hover:bg-sage-700 active:scale-[0.98] text-white text-xs font-medium shadow-md shadow-sage-700/15 transition">
              Open One
            </button>
            <button onclick="openAddJarModal()"
              class="py-3.5 px-4 rounded-2xl bg-sand-200/80 hover:bg-sand-200 dark:bg-white/10 dark:hover:bg-white/15 text-sage-900 dark:text-sand-100 text-xs font-medium transition">
              + Add Moment
            </button>
          </div>
        </div>

        <!-- Drawn Uplifting Note Display Card -->
        <div id="drawnJarCard" class="glass-card rounded-3xl p-6 text-center hidden fade-in-up border-sand-300/80 dark:border-sand-400/20">
          <span class="inline-block text-[10px] uppercase tracking-[0.2em] text-sand-700 dark:text-sand-300 mb-2">A gentle reminder</span>
          <p id="drawnJarText" class="font-serif text-lg text-sage-900 dark:text-sand-50 leading-relaxed"></p>
          <p id="drawnJarDate" class="text-[11px] text-sage-500 dark:text-sand-300/60 mt-3"></p>
        </div>

        <!-- Quiet Toggle to View Saved Moments -->
        <div class="glass-card rounded-3xl p-5">
          <button onclick="toggleJarList()" class="w-full flex items-center justify-between text-left">
            <span class="text-sm font-medium text-sage-900 dark:text-sand-100">Saved moments in your jar</span>
            <svg id="jarListChevron" class="w-4 h-4 text-sage-600 dark:text-sand-200 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
          </button>
          <div id="jarItemsList" class="mt-3 space-y-2 hidden">
            <!-- Rendered via JS -->
          </div>
        </div>
      </section>

    </main>

    <!-- ======================================================================
         BOTTOM NAVIGATION BAR (Exact Report Order: Home, Journal, Vent, Steps, Jar)
         ====================================================================== -->
    <nav aria-label="Primary Navigation" class="fixed bottom-0 left-0 right-0 z-30">
      <div class="max-w-lg mx-auto glass-nav rounded-t-3xl px-2 py-2 pb-3 sm:pb-2.5 grid grid-cols-5 gap-1">
        <!-- 1. Home -->
        <button onclick="switchTab('home')" id="nav-home" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
          <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/></svg>
          <span class="text-[11px] font-medium">Home</span>
        </button>

        <!-- 2. Journal -->
        <button onclick="switchTab('journal')" id="nav-journal" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
          <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
          <span class="text-[11px] font-medium">Journal</span>
        </button>

        <!-- 3. Vent -->
        <button onclick="switchTab('vent')" id="nav-vent" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
          <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z"/></svg>
          <span class="text-[11px] font-medium">Vent</span>
        </button>

        <!-- 4. Steps -->
        <button onclick="switchTab('steps')" id="nav-steps" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
          <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          <span class="text-[11px] font-medium">Steps</span>
        </button>

        <!-- 5. Jar -->
        <button onclick="switchTab('jar')" id="nav-jar" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
          <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/></svg>
          <span class="text-[11px] font-medium">Jar</span>
        </button>
      </div>
    </nav>
  </div>

  <!-- ========================================================================
       MODAL: JOURNAL WRITING / EDITING SHEET
       ======================================================================== -->
  <div id="journalModal" class="fixed inset-0 z-50 bg-sage-950/40 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4 hidden">
    <div class="w-full max-w-lg glass-card rounded-t-3xl sm:rounded-3xl p-6 max-h-[90vh] overflow-y-auto fade-in-up">
      <div class="flex items-center justify-between mb-4">
        <h3 id="journalModalTitle" class="font-serif text-xl font-medium text-sage-900 dark:text-sand-50">New Journal Entry</h3>
        <button onclick="closeJournalSheet()" aria-label="Close" class="p-2 rounded-xl hover:bg-sage-100 dark:hover:bg-white/10 text-sage-600 dark:text-sand-200">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <form id="journalForm" class="space-y-4">
        <input type="hidden" id="journalEntryId" />
        <div>
          <input id="journalTitleInput" type="text" placeholder="Optional title..."
            class="w-full px-4 py-3 rounded-2xl bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sm text-sage-900 dark:text-sand-50 placeholder-sage-400 focus:outline-none focus:ring-2 focus:ring-sage-400/60" />
        </div>
        <div>
          <textarea id="journalBodyInput" rows="7" required placeholder="Write whatever is on your mind..."
            class="w-full px-4 py-3.5 rounded-2xl bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sm leading-relaxed text-sage-900 dark:text-sand-50 placeholder-sage-400 focus:outline-none focus:ring-2 focus:ring-sage-400/60 resize-none"></textarea>
        </div>
        <div class="flex items-center justify-between gap-3 pt-1">
          <span class="text-[11px] text-sage-500 dark:text-sand-300/60">Stays privately on this device</span>
          <div class="flex gap-2">
            <button type="button" onclick="closeJournalSheet()" class="px-4 py-2.5 rounded-2xl text-xs font-medium bg-sand-100 dark:bg-white/10 text-sage-700 dark:text-sand-200">Cancel</button>
            <button type="submit" class="px-5 py-2.5 rounded-2xl text-xs font-medium bg-sage-600 hover:bg-sage-700 text-white shadow-sm">Save Entry</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- ========================================================================
       MODAL: ADD MOMENT TO HOPE JAR
       ======================================================================== -->
  <div id="jarModal" class="fixed inset-0 z-50 bg-sage-950/40 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4 hidden">
    <div class="w-full max-w-lg glass-card rounded-t-3xl sm:rounded-3xl p-6 fade-in-up">
      <div class="flex items-center justify-between mb-4">
        <h3 class="font-serif text-xl font-medium text-sage-900 dark:text-sand-50">Add a Bright Moment</h3>
        <button onclick="closeAddJarModal()" aria-label="Close" class="p-2 rounded-xl hover:bg-sage-100 dark:hover:bg-white/10 text-sage-600 dark:text-sand-200">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <form id="jarForm" class="space-y-4">
        <textarea id="jarNoteInput" rows="4" required maxlength="280"
          placeholder="A kind word, a small win, or something that made today a little lighter..."
          class="w-full px-4 py-3.5 rounded-2xl bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sm leading-relaxed text-sage-900 dark:text-sand-50 placeholder-sage-400 focus:outline-none focus:ring-2 focus:ring-sage-400/60 resize-none"></textarea>
        <div class="flex items-center justify-end gap-2">
          <button type="button" onclick="closeAddJarModal()" class="px-4 py-2.5 rounded-2xl text-xs font-medium bg-sand-100 dark:bg-white/10 text-sage-700 dark:text-sand-200">Cancel</button>
          <button type="submit" class="px-5 py-2.5 rounded-2xl text-xs font-medium bg-sage-600 hover:bg-sage-700 text-white shadow-sm">Place in Jar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ========================================================================
       MODAL: MALAYSIAN CRISIS SUPPORT HELPLINES (Offline Built-in Directory)
       ======================================================================== -->
  <div id="crisisModal" class="fixed inset-0 z-50 bg-sage-950/45 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4 hidden">
    <div class="w-full max-w-lg glass-card rounded-t-3xl sm:rounded-3xl p-6 space-y-4 fade-in-up">
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="inline-block px-2.5 py-1 rounded-full text-[10px] font-semibold uppercase tracking-wider bg-dusty-100 text-dusty-700 dark:bg-dusty-800/80 dark:text-dusty-200 mb-2">
            Malaysian Crisis Support
          </span>
          <h3 class="font-serif text-xl font-medium text-sage-900 dark:text-sand-50">You don't have to carry this alone.</h3>
          <p class="text-xs text-sage-600 dark:text-sand-200/75 mt-1 leading-relaxed">
            If things feel overwhelming right now, compassionate people are ready to listen.
          </p>
        </div>
        <button onclick="closeCrisisModal()" aria-label="Close" class="p-2 rounded-xl hover:bg-sage-100 dark:hover:bg-white/10 text-sage-600 dark:text-sand-200">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <!-- Talian HEAL 15555 -->
      <div class="rounded-2xl p-4 bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h4 class="text-sm font-semibold text-sage-900 dark:text-sand-50">Talian HEAL (MOH Malaysia)</h4>
            <p class="text-xs text-sage-600 dark:text-sand-200/70 mt-0.5">Help with Empathy and Love · 8:00 AM – 12:00 AM daily</p>
          </div>
          <span class="text-base font-semibold text-sage-700 dark:text-sage-300 tracking-wide">15555</span>
        </div>
        <div class="mt-3 flex gap-2">
          <a href="tel:15555" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-sage-600 hover:bg-sage-700 text-white text-xs font-medium transition">
            Call 15555
          </a>
          <button onclick="copyHelpline('15555', 'Talian HEAL')" class="px-3.5 py-2.5 rounded-xl bg-sage-100 hover:bg-sage-200 dark:bg-white/10 dark:hover:bg-white/15 text-sage-800 dark:text-sand-100 text-xs font-medium transition">
            Copy
          </button>
        </div>
      </div>

      <!-- Befrienders KL -->
      <div class="rounded-2xl p-4 bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h4 class="text-sm font-semibold text-sage-900 dark:text-sand-50">Befrienders Kuala Lumpur</h4>
            <p class="text-xs text-sage-600 dark:text-sand-200/70 mt-0.5">Free, confidential emotional support · 24 hours</p>
          </div>
          <span class="text-sm font-semibold text-dusty-700 dark:text-dusty-300 whitespace-nowrap">03-7627 2929</span>
        </div>
        <div class="mt-3 flex gap-2">
          <a href="tel:0376272929" class="flex-1 text-center py-2.5 px-3 rounded-xl bg-dusty-600 hover:bg-dusty-700 text-white text-xs font-medium transition">
            Call 03-7627 2929
          </a>
          <button onclick="copyHelpline('03-7627 2929', 'Befrienders KL')" class="px-3.5 py-2.5 rounded-xl bg-dusty-100 hover:bg-dusty-200 dark:bg-white/10 dark:hover:bg-white/15 text-dusty-800 dark:text-sand-100 text-xs font-medium transition">
            Copy
          </button>
        </div>
      </div>

      <p class="text-[11px] text-center text-sage-500 dark:text-sand-300/60 pt-1">
        Available offline anytime inside Mindora. In a life-threatening emergency, please call 999.
      </p>
    </div>
  </div>

  <!-- ========================================================================
       MODAL: PROFILE, APPEARANCE & PRIVACY SETTINGS
       ======================================================================== -->
  <div id="settingsModal" class="fixed inset-0 z-50 bg-sage-950/45 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4 hidden">
    <div class="w-full max-w-lg glass-card rounded-t-3xl sm:rounded-3xl p-6 space-y-5 max-h-[90vh] overflow-y-auto fade-in-up">
      <div class="flex items-center justify-between">
        <h3 class="font-serif text-xl font-medium text-sage-900 dark:text-sand-50">Profile &amp; Preferences</h3>
        <button onclick="closeSettingsModal()" aria-label="Close" class="p-2 rounded-xl hover:bg-sage-100 dark:hover:bg-white/10 text-sage-600 dark:text-sand-200">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <!-- Profile Card -->
      <div class="rounded-2xl p-4 bg-white/70 dark:bg-sage-900/50 border border-sage-200/70 dark:border-white/10 flex items-center gap-3.5">
        <div id="profileInitials" class="w-12 h-12 rounded-2xl bg-sage-600 text-white font-serif text-lg flex items-center justify-center shrink-0">
          M
        </div>
        <div class="min-w-0 flex-1">
          <p id="settingsUserName" class="text-sm font-semibold text-sage-900 dark:text-sand-50 truncate">Friend</p>
          <p id="settingsUserEmail" class="text-xs text-sage-600 dark:text-sand-200/70 truncate">friend@mindora.app</p>
          <p class="text-[10px] text-sage-500 dark:text-sand-300/60 mt-0.5">Profile photos are planned for a future release.</p>
        </div>
      </div>

      <!-- Update Display Name -->
      <div class="space-y-1.5">
        <label for="settingsNameInput" class="block text-xs font-medium text-sage-700 dark:text-sand-200">Display Name</label>
        <div class="flex gap-2">
          <input id="settingsNameInput" type="text"
            class="flex-1 px-3.5 py-2.5 rounded-2xl text-xs bg-white/75 dark:bg-sage-900/50 border border-sage-200/80 dark:border-white/10 text-sage-900 dark:text-sand-50 focus:outline-none focus:ring-2 focus:ring-sage-400/50" />
          <button onclick="updateDisplayName()" class="px-4 py-2.5 rounded-2xl text-xs font-medium bg-sage-600 hover:bg-sage-700 text-white">Update</button>
        </div>
      </div>

      <!-- Appearance Mode -->
      <div class="flex items-center justify-between rounded-2xl p-4 bg-white/70 dark:bg-sage-900/50 border border-sage-200/70 dark:border-white/10">
        <div>
          <p class="text-sm font-medium text-sage-900 dark:text-sand-50">Appearance</p>
          <p id="themeModeLabel" class="text-xs text-sage-600 dark:text-sand-200/70">Light Mode</p>
        </div>
        <button onclick="toggleTheme()" class="px-4 py-2 rounded-xl text-xs font-medium bg-sage-100 hover:bg-sage-200 dark:bg-white/10 dark:hover:bg-white/15 text-sage-800 dark:text-sand-100 transition">
          Switch Mode
        </button>
      </div>

      <!-- Hybrid Privacy Explanation -->
      <div class="rounded-2xl p-4 bg-sage-50/80 dark:bg-white/5 border border-sage-200/60 dark:border-white/10 space-y-1.5">
        <p class="text-xs font-semibold text-sage-800 dark:text-sand-100">How Mindora protects your privacy</p>
        <p class="text-[11px] text-sage-600 dark:text-sand-200/75 leading-relaxed">
          • <strong>Account:</strong> Only your display name and theme preference.<br />
          • <strong>On-Device Only:</strong> Mood check-ins, journal entries, steps, and jar notes never leave this device.<br />
          • <strong>Vent:</strong> Never saved, logged, or sent anywhere.
        </p>
      </div>

      <!-- Account Actions -->
      <div class="flex items-center justify-between gap-2 pt-2 border-t border-sage-200/60 dark:border-white/10">
        <button onclick="requestClearLocalData()" class="px-3.5 py-2.5 rounded-2xl text-xs font-medium text-red-700/80 dark:text-red-300/80 hover:bg-red-50 dark:hover:bg-red-950/40 transition">
          Clear Device Data
        </button>
        <button onclick="signOut()" class="px-4 py-2.5 rounded-2xl text-xs font-medium bg-sand-200/80 hover:bg-sand-200 dark:bg-white/10 dark:hover:bg-white/15 text-sage-900 dark:text-sand-100 transition">
          Sign Out
        </button>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       MODAL: CUSTOM CONFIRMATION DIALOG (Replaces browser confirm())
       ======================================================================== -->
  <div id="confirmModal" class="fixed inset-0 z-[60] bg-sage-950/50 backdrop-blur-sm flex items-center justify-center p-4 hidden">
    <div class="w-full max-w-sm glass-card rounded-3xl p-6 text-center space-y-4 fade-in-up">
      <h3 id="confirmTitle" class="font-serif text-lg font-medium text-sage-900 dark:text-sand-50">Are you sure?</h3>
      <p id="confirmMessage" class="text-xs text-sage-600 dark:text-sand-200/80 leading-relaxed"></p>
      <div class="flex gap-2 pt-1">
        <button onclick="closeConfirmModal()" class="flex-1 py-2.5 rounded-2xl text-xs font-medium bg-sand-100 dark:bg-white/10 text-sage-800 dark:text-sand-100">Cancel</button>
        <button id="confirmActionBtn" class="flex-1 py-2.5 rounded-2xl text-xs font-medium bg-sage-700 hover:bg-sage-800 text-white">Confirm</button>
      </div>
    </div>
  </div>

  <!-- Soft Floating Toast Message -->
  <div id="toast" class="fixed top-5 left-1/2 -translate-x-1/2 z-[70] px-4 py-2.5 rounded-2xl bg-sage-800 dark:bg-sand-100 text-white dark:text-sage-900 text-xs font-medium shadow-lg opacity-0 pointer-events-none transition-all duration-300"></div>

  <!-- ========================================================================
       APPLICATION LOGIC (Privacy-First On-Device State & Interactions)
       ======================================================================== -->
  <script>
    /**
     * Storage Keys
     * - Account keys simulate online profile (name, email, theme preference only).
     * - Device keys store sensitive wellness data strictly locally on-device.
     * - Note: Vent content is NEVER stored in any key or variable after release.
     */
    const KEYS = {
      ACCOUNT: 'mindora_account_profile',
      CHECKINS: 'mindora_device_checkins',
      JOURNAL: 'mindora_device_journal',
      STEPS: 'mindora_device_steps',
      JAR: 'mindora_device_jar',
    };

    // Mood options for effortless 1-tap daily check-in
    const MOODS = [
      {
        id: 'calm',
        label: 'Calm',
        color: 'bg-sage-100 text-sage-700 dark:bg-sage-800/70 dark:text-sage-200',
        ring: 'ring-sage-500',
        icon: '<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path stroke-linecap="round" d="M8.5 14.5c1 1.2 2.2 1.8 3.5 1.8s2.5-.6 3.5-1.8M9 10h.01M15 10h.01"/></svg>',
        feedback: 'Thank you for checking in. Hold onto this steady moment gently.',
        crossTab: 'jar',
        crossLabel: 'Save a bright moment in your Jar'
      },
      {
        id: 'hopeful',
        label: 'Hopeful',
        color: 'bg-sand-100 text-sand-700 dark:bg-sand-800/60 dark:text-sand-200',
        ring: 'ring-sand-500',
        icon: '<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 3v2m0 14v2m9-9h-2M5 12H3m15.364 6.364l-1.414-1.414M7.05 7.05L5.636 5.636m12.728 0l-1.414 1.414M7.05 16.95l-1.414 1.414M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>',
        feedback: 'It is lovely to notice a little light today. Let it stay with you.',
        crossTab: 'journal',
        crossLabel: 'Capture this feeling in Journal'
      },
      {
        id: 'tired',
        label: 'Tired',
        color: 'bg-dusty-100 text-dusty-700 dark:bg-dusty-800/70 dark:text-dusty-200',
        ring: 'ring-dusty-400',
        icon: '<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"/></svg>',
        feedback: 'Thank you for being honest with yourself. Low energy days deserve extra kindness.',
        crossTab: 'steps',
        crossLabel: 'See 3 very gentle Low-Energy Steps'
      },
      {
        id: 'anxious',
        label: 'Anxious',
        color: 'bg-dusty-100/90 text-dusty-800 dark:bg-dusty-900/80 dark:text-dusty-200',
        ring: 'ring-dusty-500',
        icon: '<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 12c2-2 4-2 6 0s4 2 6 0 4-2 6 0M3 17c2-2 4-2 6 0s4 2 6 0 4-2 6 0"/></svg>',
        feedback: 'You are safe right here. You do not have to solve everything today.',
        crossTab: 'vent',
        crossLabel: 'Let heavy thoughts out in Vent'
      },
      {
        id: 'heavy',
        label: 'Heavy',
        color: 'bg-sand-200/70 text-sand-800 dark:bg-sage-800/80 dark:text-sand-200',
        ring: 'ring-sand-600',
        icon: '<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z"/></svg>',
        feedback: 'Checking in on a heavy day takes quiet courage. Take things one tiny breath at a time.',
        crossTab: 'vent',
        crossLabel: 'Release some weight in Vent'
      }
    ];

    // Gentle optional journal prompts
    const JOURNAL_PROMPTS = [
      'What is one small thing that felt okay today?',
      'If a close friend felt the way you do right now, what would you tell them?',
      'What is taking up the most space in your mind this evening?',
      'Name one gentle boundary that would protect your peace tomorrow.',
      'What is something your body or mind is quietly asking for right now?'
    ];

    // Energy-matched micro steps pools (always capped at 3 per level)
    const STEP_POOLS = {
      low: [
        'Drink a slow glass of water',
        'Unclench your jaw and drop your shoulders',
        'Take three quiet, unhurried breaths',
        'Step near a window and notice the sky for 20 seconds',
        'Rest your eyes away from screens for two minutes',
        'Wrap up in something comfortable and sit still'
      ],
      medium: [
        'Take a gentle 5-minute walk or stretch your arms',
        'Tidy just one small surface near you',
        'Send a warm message to someone you trust',
        'Make yourself a simple warm drink or snack',
        'Write down one thing you can let go of today',
        'Listen to one calming song without multitasking'
      ],
      high: [
        'Spend 10 minutes on a small task you have been putting off',
        'Go outside for fresh air and notice three quiet details',
        'Prepare one helpful thing for tomorrow morning',
        'Do a light full-body stretch or gentle movement',
        'Add a hopeful moment to your Jar for a future rainy day',
        'Check in kindly with a friend or family member'
      ]
    };

    // Starter affirmations so the Hope Jar feels warm on first visit
    const STARTER_JAR_NOTES = [
      { id: 'starter-1', text: 'You do not have to be productive to deserve rest and kindness.', createdAt: 'Starter note' },
      { id: 'starter-2', text: 'Even the smallest step forward—or simply pausing to breathe—still counts.', createdAt: 'Starter note' },
      { id: 'starter-3', text: 'Heavy days pass, just as clouds drift across a quiet sky.', createdAt: 'Starter note' }
    ];

    // In-memory application state
    let state = {
      account: null,
      activeTab: 'home',
      promptIndex: 0,
      checkins: [],
      journal: [],
      steps: null,
      jar: [],
      jarListOpen: false,
      confirmCallback: null
    };

    /* ========================================================================
       SAFE LOCAL STORAGE HELPERS
       ======================================================================== */
    function readStorage(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : fallback;
      } catch (err) {
        console.warn('Mindora storage read issue:', err);
        return fallback;
      }
    }

    function writeStorage(key, value) {
      try {
        localStorage.setItem(key, JSON.stringify(value));
      } catch (err) {
        console.warn('Mindora storage write issue:', err);
        showToast('Could not save locally on this browser.');
      }
    }

    function getTodayKey() {
      const now = new Date();
      return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;
    }

    function formatDisplayDate(dateObj = new Date()) {
      return dateObj.toLocaleDateString('en-MY', { weekday: 'long', day: 'numeric', month: 'long' });
    }

    /* ========================================================================
       INITIALIZATION & AUTHENTICATION
       ======================================================================== */
    function initApp() {
      state.account = readStorage(KEYS.ACCOUNT, null);
      state.checkins = readStorage(KEYS.CHECKINS, []);
      state.journal = readStorage(KEYS.JOURNAL, []);
      state.jar = readStorage(KEYS.JAR, null);

      if (!Array.isArray(state.jar)) {
        state.jar = [...STARTER_JAR_NOTES];
        writeStorage(KEYS.JAR, state.jar);
      }

      // Initialize Steps state (strictly max 3 per energy level)
      const savedSteps = readStorage(KEYS.STEPS, null);
      if (savedSteps && savedSteps.levels) {
        state.steps = savedSteps;
      } else {
        state.steps = {
          currentLevel: 'low',
          levels: {
            low: buildThreeSteps('low'),
            medium: buildThreeSteps('medium'),
            high: buildThreeSteps('high')
          }
        };
        writeStorage(KEYS.STEPS, state.steps);
      }

      // Apply saved theme or respect system dark preference
      const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
      const theme = state.account?.theme || (prefersDark ? 'dark' : 'light');
      applyTheme(theme);

      // Show Auth or Main Shell
      if (state.account) {
        showMainApp();
      } else {
        document.getElementById('authView').classList.remove('hidden');
        document.getElementById('appShell').classList.add('hidden');
      }

      // Bind Form Listeners
      document.getElementById('authForm').addEventListener('submit', handleSignIn);
      document.getElementById('quickDemoBtn').addEventListener('click', handleQuickDemo);
      document.getElementById('journalForm').addEventListener('submit', handleSaveJournal);
      document.getElementById('jarForm').addEventListener('submit', handleSaveJarNote);
    }

    function buildThreeSteps(level) {
      const pool = [...STEP_POOLS[level]];
      // Pick 3 distinct gentle tasks
      const picked = [];
      for (let i = 0; i < 3 && pool.length > 0; i++) {
        const idx = Math.floor(Math.random() * pool.length);
        picked.push({ id: `${level}-${Date.now()}-${i}`, text: pool.splice(idx, 1)[0], done: false });
      }
      return picked;
    }

    function handleSignIn(e) {
      e.preventDefault();
      const name = document.getElementById('authName').value.trim() || 'Friend';
      const email = document.getElementById('authEmail').value.trim();
      const theme = document.documentElement.classList.contains('dark') ? 'dark' : 'light';

      state.account = { name, email, theme };
      writeStorage(KEYS.ACCOUNT, state.account);
      showMainApp();
      showToast(`Welcome home, ${name}`);
    }

    function handleQuickDemo() {
      const theme = document.documentElement.classList.contains('dark') ? 'dark' : 'light';
      state.account = { name: 'Aina', email: 'aina@mindora.my', theme };
      writeStorage(KEYS.ACCOUNT, state.account);
      showMainApp();
      showToast('Welcome to Mindora');
    }

    function showMainApp() {
      document.getElementById('authView').classList.add('hidden');
      document.getElementById('appShell').classList.remove('hidden');
      renderAll();
      switchTab('home');
    }

    function signOut() {
      closeSettingsModal();
      state.account = null;
      try { localStorage.removeItem(KEYS.ACCOUNT); } catch (e) {}
      document.getElementById('appShell').classList.add('hidden');
      document.getElementById('authView').classList.remove('hidden');
      showToast('Signed out gently.');
    }

    /* ========================================================================
       APPEARANCE (LIGHT / DARK MODE)
       ======================================================================== */
    function applyTheme(theme) {
      if (theme === 'dark') {
        document.documentElement.classList.add('dark');
      } else {
        document.documentElement.classList.remove('dark');
      }
      const label = document.getElementById('themeModeLabel');
      if (label) label.textContent = theme === 'dark' ? 'Dark Mode' : 'Light Mode';
    }

    function toggleTheme() {
      const isDark = document.documentElement.classList.contains('dark');
      const next = isDark ? 'light' : 'dark';
      applyTheme(next);
      if (state.account) {
        state.account.theme = next;
        writeStorage(KEYS.ACCOUNT, state.account);
      }
      showToast(next === 'dark' ? 'Switched to Dark Mode' : 'Switched to Light Mode');
    }

    /* ========================================================================
       NAVIGATION (5 TABS IN STRICT REPORT ORDER)
       ======================================================================== */
    function switchTab(tabName) {
      state.activeTab = tabName;
      const tabs = ['home', 'journal', 'vent', 'steps', 'jar'];

      tabs.forEach((t) => {
        const section = document.getElementById(`tab-${t}`);
        const navBtn = document.getElementById(`nav-${t}`);
        if (!section || !navBtn) return;

        if (t === tabName) {
          section.classList.remove('hidden');
          navBtn.classList.add('text-sage-700', 'dark:text-sage-300', 'bg-sage-100/80', 'dark:bg-white/10');
          navBtn.classList.remove('text-sage-500/80', 'dark:text-sand-300/60');
        } else {
          section.classList.add('hidden');
          navBtn.classList.remove('text-sage-700', 'dark:text-sage-300', 'bg-sage-100/80', 'dark:bg-white/10');
          navBtn.classList.add('text-sage-500/80', 'dark:text-sand-300/60');
        }
      });

      // Scroll smoothly to top on tab switch
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function renderAll() {
      renderHome();
      renderJournal();
      renderSteps();
      renderJar();
    }

    /* ========================================================================
       TAB 1: HOME — TIME-BASED GREETING & DAILY MOOD CHECK-IN
       ======================================================================== */
    function renderHome() {
      const now = new Date();
      const hour = now.getHours();
      let greetWord = 'Good evening';
      if (hour < 12) greetWord = 'Good morning';
      else if (hour < 18) greetWord = 'Good afternoon';

      const displayName = state.account?.name || 'Friend';
      document.getElementById('todayDateLabel').textContent = formatDisplayDate(now);
      document.getElementById('homeGreeting').textContent = `${greetWord}, ${displayName}`;

      const todayKey = getTodayKey();
      const todayEntry = state.checkins.find((c) => c.dateKey === todayKey);

      // Update status pill
      const pill = document.getElementById('checkinStatusPill');
      pill.textContent = todayEntry ? 'Checked in today' : '1 tap';

      // Render 5 mood buttons
      const grid = document.getElementById('moodOptionsGrid');
      grid.innerHTML = MOODS.map((m) => {
        const isSelected = todayEntry && todayEntry.moodId === m.id;
        return `
          <button onclick="selectMood('${m.id}')"
            class="flex flex-col items-center justify-center py-3 px-1 rounded-2xl transition active:scale-95 ${m.color} ${isSelected ? 'ring-2 ' + m.ring + ' scale-[1.03] shadow-sm' : 'opacity-85 hover:opacity-100'}">
            ${m.icon}
            <span class="text-[11px] font-medium mt-1.5">${m.label}</span>
          </button>
        `;
      }).join('');

      // Show note input and gentle cross-link if checked in today
      const noteBox = document.getElementById('moodNoteBox');
      const feedbackBox = document.getElementById('checkinFeedback');
      if (todayEntry) {
        const moodObj = MOODS.find((m) => m.id === todayEntry.moodId) || MOODS[0];
        noteBox.classList.remove('hidden');
        document.getElementById('moodNoteInput').value = todayEntry.note || '';

        feedbackBox.classList.remove('hidden');
        document.getElementById('checkinFeedbackText').textContent = moodObj.feedback;
        document.getElementById('checkinCrossLinkLabel').textContent = moodObj.crossLabel;
        document.getElementById('checkinCrossLink').onclick = () => {
          if (moodObj.crossTab === 'steps' && moodObj.id === 'tired') {
            selectEnergy('low');
          }
          switchTab(moodObj.crossTab);
        };
      } else {
        noteBox.classList.add('hidden');
        feedbackBox.classList.add('hidden');
      }

      // Render recent check-ins (max 5, no streaks)
      const list = document.getElementById('recentCheckinsList');
      if (state.checkins.length === 0) {
        list.innerHTML = `<p class="text-xs text-sage-500 dark:text-sand-300/60 py-2">Your gentle check-ins will appear here once you tap a mood above.</p>`;
      } else {
        const recent = [...state.checkins].slice(0, 5);
        list.innerHTML = recent.map((c) => {
          const moodObj = MOODS.find((m) => m.id === c.moodId) || MOODS[0];
          return `
            <div class="flex items-center justify-between gap-3 py-2 px-3 rounded-2xl bg-white/55 dark:bg-white/5">
              <div class="flex items-center gap-2.5 min-w-0">
                <span class="w-2.5 h-2.5 rounded-full shrink-0 ${moodObj.id === 'calm' ? 'bg-sage-500' : moodObj.id === 'hopeful' ? 'bg-sand-500' : 'bg-dusty-500'}"></span>
                <div class="min-w-0">
                  <p class="text-xs font-medium text-sage-900 dark:text-sand-100">${moodObj.label}</p>
                  ${c.note ? `<p class="text-[11px] text-sage-600 dark:text-sand-200/70 truncate">${escapeHtml(c.note)}</p>` : ''}
                </div>
              </div>
              <span class="text-[11px] text-sage-500 dark:text-sand-300/60 shrink-0">${c.displayDate}</span>
            </div>
          `;
        }).join('');
      }
    }

    function selectMood(moodId) {
      const todayKey = getTodayKey();
      const existingIndex = state.checkins.findIndex((c) => c.dateKey === todayKey);
      const displayDate = new Date().toLocaleDateString('en-MY', { day: 'numeric', month: 'short' });

      if (existingIndex >= 0) {
        state.checkins[existingIndex].moodId = moodId;
      } else {
        state.checkins.unshift({
          dateKey: todayKey,
          displayDate,
          moodId,
          note: ''
        });
      }

      writeStorage(KEYS.CHECKINS, state.checkins);
      renderHome();
      showToast('Daily check-in saved on this device');
    }

    function saveMoodNote() {
      const todayKey = getTodayKey();
      const entry = state.checkins.find((c) => c.dateKey === todayKey);
      if (!entry) return;
      entry.note = document.getElementById('moodNoteInput').value.trim();
      writeStorage(KEYS.CHECKINS, state.checkins);
      renderHome();
      showToast('Note added to today’s check-in');
    }

    /* ========================================================================
       TAB 2: JOURNAL — PRIVATE ON-DEVICE WRITING
       ======================================================================== */
    function renderJournal() {
      document.getElementById('journalPromptText').textContent = JOURNAL_PROMPTS[state.promptIndex];
      const list = document.getElementById('journalList');

      if (state.journal.length === 0) {
        list.innerHTML = `
          <div class="glass-card rounded-3xl p-8 text-center">
            <p class="font-serif text-base text-sage-800 dark:text-sand-100">Your quiet pages are waiting.</p>
            <p class="text-xs text-sage-600 dark:text-sand-200/70 mt-1.5 max-w-xs mx-auto leading-relaxed">
              Write a sentence or a whole page. Everything stays privately on this device.
            </p>
            <button onclick="openJournalSheet()" class="mt-4 px-5 py-2.5 rounded-2xl bg-sage-600 hover:bg-sage-700 text-white text-xs font-medium">
              Start First Entry
            </button>
          </div>
        `;
        return;
      }

      list.innerHTML = state.journal.map((entry) => `
        <article class="glass-card rounded-3xl p-5 space-y-2.5">
          <div class="flex items-start justify-between gap-3">
            <div>
              <p class="text-[11px] text-sage-500 dark:text-sand-300/60">${entry.dateLabel}</p>
              ${entry.title ? `<h3 class="font-serif text-base font-medium text-sage-900 dark:text-sand-50 mt-0.5">${escapeHtml(entry.title)}</h3>` : ''}
            </div>
            <div class="flex items-center gap-1 shrink-0">
              <button onclick="openJournalSheet('${entry.id}')" aria-label="Edit entry"
                class="p-2 rounded-xl text-sage-600 dark:text-sand-200/80 hover:bg-sage-100 dark:hover:bg-white/10 transition">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
              </button>
              <button onclick="requestDeleteJournal('${entry.id}')" aria-label="Delete entry"
                class="p-2 rounded-xl text-sage-500 hover:text-red-600 dark:text-sand-300/60 dark:hover:text-red-300 hover:bg-red-50/70 dark:hover:bg-red-950/30 transition">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
              </button>
            </div>
          </div>
          <p class="text-sm text-sage-800/90 dark:text-sand-100/85 leading-relaxed whitespace-pre-line">${escapeHtml(entry.body)}</p>
        </article>
      `).join('');
    }

    function cycleJournalPrompt() {
      state.promptIndex = (state.promptIndex + 1) % JOURNAL_PROMPTS.length;
      document.getElementById('journalPromptText').textContent = JOURNAL_PROMPTS[state.promptIndex];
    }

    function openJournalSheet(editId = null) {
      const modal = document.getElementById('journalModal');
      const idInput = document.getElementById('journalEntryId');
      const titleInput = document.getElementById('journalTitleInput');
      const bodyInput = document.getElementById('journalBodyInput');
      const modalTitle = document.getElementById('journalModalTitle');

      if (editId) {
        const entry = state.journal.find((e) => e.id === editId);
        if (!entry) return;
        idInput.value = entry.id;
        titleInput.value = entry.title || '';
        bodyInput.value = entry.body;
        modalTitle.textContent = 'Edit Journal Entry';
      } else {
        idInput.value = '';
        titleInput.value = '';
        bodyInput.value = '';
        modalTitle.textContent = 'New Journal Entry';
      }

      modal.classList.remove('hidden');
      setTimeout(() => bodyInput.focus(), 100);
    }

    function closeJournalSheet() {
      document.getElementById('journalModal').classList.add('hidden');
    }

    function handleSaveJournal(e) {
      e.preventDefault();
      const id = document.getElementById('journalEntryId').value;
      const title = document.getElementById('journalTitleInput').value.trim();
      const body = document.getElementById('journalBodyInput').value.trim();
      if (!body) return;

      if (id) {
        const idx = state.journal.findIndex((entry) => entry.id === id);
        if (idx >= 0) {
          state.journal[idx].title = title;
          state.journal[idx].body = body;
        }
      } else {
        const dateLabel = new Date().toLocaleDateString('en-MY', {
          weekday: 'short', day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit'
        });
        state.journal.unshift({
          id: 'j-' + Date.now(),
          title,
          body,
          dateLabel
        });
      }

      writeStorage(KEYS.JOURNAL, state.journal);
      closeJournalSheet();
      renderJournal();
      showToast('Saved privately on this device');
    }

    function requestDeleteJournal(id) {
      openConfirmModal(
        'Remove this journal entry?',
        'This entry is only stored on your device and cannot be recovered once removed.',
        () => {
          state.journal = state.journal.filter((e) => e.id !== id);
          writeStorage(KEYS.JOURNAL, state.journal);
          renderJournal();
          showToast('Entry removed');
        }
      );
    }

    /* ========================================================================
       TAB 3: VENT — EPHEMERAL RELEASE (NEVER SAVED)
       ======================================================================== */
    function releaseVent() {
      const textarea = document.getElementById('ventTextarea');
      const card = document.getElementById('ventCanvasCard');
      const released = document.getElementById('ventReleasedState');

      if (!textarea.value.trim()) {
        showToast('Type whatever is weighing on you first.');
        textarea.focus();
        return;
      }

      // Trigger gentle dissolving release animation
      card.classList.add('vent-releasing');

      setTimeout(() => {
        // Immediately wipe from DOM without storing anywhere
        textarea.value = '';
        card.classList.add('hidden');
        card.classList.remove('vent-releasing');
        released.classList.remove('hidden');
      }, 1250);
    }

    function resetVentCanvas() {
      document.getElementById('ventReleasedState').classList.add('hidden');
      const card = document.getElementById('ventCanvasCard');
      card.classList.remove('hidden');
      setTimeout(() => document.getElementById('ventTextarea').focus(), 80);
    }

    /* ========================================================================
       TAB 4: STEPS — MAX 3 GENTLE, ENERGY-MATCHED MICRO STEPS
       ======================================================================== */
    function selectEnergy(level) {
      state.steps.currentLevel = level;
      writeStorage(KEYS.STEPS, state.steps);
      renderSteps();
    }

    function renderSteps() {
      const level = state.steps.currentLevel || 'low';

      // Style energy selector pills
      ['low', 'medium', 'high'].forEach((lvl) => {
        const btn = document.getElementById(`energyBtn-${lvl}`);
        if (!btn) return;
        if (lvl === level) {
          btn.classList.add('bg-sage-600', 'text-white', 'shadow-sm');
          btn.classList.remove('text-sage-700', 'dark:text-sand-200', 'hover:bg-sage-100/70', 'dark:hover:bg-white/5');
        } else {
          btn.classList.remove('bg-sage-600', 'text-white', 'shadow-sm');
          btn.classList.add('text-sage-700', 'dark:text-sand-200', 'hover:bg-sage-100/70', 'dark:hover:bg-white/5');
        }
      });

      const tasks = (state.steps.levels[level] || []).slice(0, 3); // Enforce strict cap of 3
      const list = document.getElementById('stepsList');

      list.innerHTML = tasks.map((task) => `
        <button onclick="toggleStepDone('${task.id}')"
          class="w-full glass-card rounded-3xl p-4 sm:p-5 flex items-center gap-4 text-left transition active:scale-[0.99] ${task.done ? 'opacity-75' : ''}">
          <div class="w-7 h-7 rounded-full border-2 flex items-center justify-center shrink-0 transition ${task.done ? 'bg-sage-600 border-sage-600 text-white' : 'border-sage-400/70 dark:border-sage-400/50'}">
            ${task.done ? '<svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>' : ''}
          </div>
          <span class="text-sm leading-relaxed flex-1 ${task.done ? 'line-through text-sage-500 dark:text-sand-300/60' : 'text-sage-900 dark:text-sand-50'}">
            ${escapeHtml(task.text)}
          </span>
        </button>
      `).join('');

      // Gentle encouragement text based on completion count
      const doneCount = tasks.filter((t) => t.done).length;
      const msg = document.getElementById('stepsEncouragement');
      if (doneCount === 0) msg.textContent = 'Doing one is plenty. Resting counts too.';
      else if (doneCount === 1) msg.textContent = 'One gentle step taken. That is already meaningful.';
      else if (doneCount === 2) msg.textContent = 'You are moving with quiet care today.';
      else msg.textContent = 'All three gentle steps done. Feel free to simply rest now.';
    }

    function toggleStepDone(taskId) {
      const level = state.steps.currentLevel;
      const task = state.steps.levels[level].find((t) => t.id === taskId);
      if (!task) return;
      task.done = !task.done;
      writeStorage(KEYS.STEPS, state.steps);
      renderSteps();
    }

    function refreshStepsForLevel() {
      const level = state.steps.currentLevel;
      state.steps.levels[level] = buildThreeSteps(level);
      writeStorage(KEYS.STEPS, state.steps);
      renderSteps();
      showToast('Refreshed with 3 gentle ideas');
    }

    /* ========================================================================
       TAB 5: HOPE JAR — COLLECT & DRAW UPLIFTING THOUGHTS
       ======================================================================== */
    function renderJar() {
      const count = state.jar.length;
      document.getElementById('jarCountLabel').textContent =
        count === 1 ? '1 uplifting moment tucked inside' : `${count} uplifting moments tucked inside`;

      // Render glowing floating motes inside the SVG jar (up to 14 visual motes)
      const motesGroup = document.getElementById('jarMotesGroup');
      const visibleMotes = Math.min(count, 14);
      const coords = [
        [66, 152], [92, 160], [116, 150], [78, 134], [104, 136],
        [60, 120], [88, 114], [118, 120], [74, 96], [102, 98],
        [88, 82], [66, 166], [110, 166], [90, 142]
      ];
      const colors = ['#fff8e7', '#f7dfb9', '#d8ebd9', '#dce8f0'];

      motesGroup.innerHTML = Array.from({ length: visibleMotes }).map((_, idx) => {
        const [cx, cy] = coords[idx];
        const color = colors[idx % colors.length];
        const delay = (idx * 0.45).toFixed(2);
        return `<circle cx="${cx}" cy="${cy}" r="${4.5 + (idx % 3)}" fill="${color}" class="jar-mote" style="animation-delay:${delay}s" />`;
      }).join('');

      // Render expandable list of saved moments
      const list = document.getElementById('jarItemsList');
      if (count === 0) {
        list.innerHTML = `<p class="text-xs text-sage-500 dark:text-sand-300/60 py-2">Your jar is empty. Add a comforting thought whenever you are ready.</p>`;
      } else {
        list.innerHTML = state.jar.map((item) => `
          <div class="flex items-start justify-between gap-3 p-3 rounded-2xl bg-white/55 dark:bg-white/5">
            <div class="min-w-0">
              <p class="text-xs text-sage-800 dark:text-sand-100 leading-relaxed">${escapeHtml(item.text)}</p>
              <p class="text-[10px] text-sage-500 dark:text-sand-300/50 mt-1">${item.createdAt}</p>
            </div>
            <button onclick="deleteJarItem('${item.id}')" aria-label="Remove moment"
              class="p-1.5 rounded-lg text-sage-400 hover:text-red-500 transition shrink-0">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
        `).join('');
      }
    }

    function openRandomJarNote() {
      if (state.jar.length === 0) {
        showToast('Add a bright moment to your jar first.');
        return;
      }
      const picked = state.jar[Math.floor(Math.random() * state.jar.length)];
      const card = document.getElementById('drawnJarCard');
      document.getElementById('drawnJarText').textContent = `“${picked.text}”`;
      document.getElementById('drawnJarDate').textContent = picked.createdAt;
      card.classList.remove('hidden');
      // Retrigger subtle entrance
      card.classList.remove('fade-in-up');
      void card.offsetWidth;
      card.classList.add('fade-in-up');
    }

    function openAddJarModal() {
      document.getElementById('jarNoteInput').value = '';
      document.getElementById('jarModal').classList.remove('hidden');
      setTimeout(() => document.getElementById('jarNoteInput').focus(), 100);
    }

    function closeAddJarModal() {
      document.getElementById('jarModal').classList.add('hidden');
    }

    function handleSaveJarNote(e) {
      e.preventDefault();
      const text = document.getElementById('jarNoteInput').value.trim();
      if (!text) return;

      const createdAt = new Date().toLocaleDateString('en-MY', { day: 'numeric', month: 'short', year: 'numeric' });
      state.jar.unshift({ id: 'jar-' + Date.now(), text, createdAt });
      writeStorage(KEYS.JAR, state.jar);
      closeAddJarModal();
      renderJar();
      showToast('Moment tucked safely into your Jar');
    }

    function deleteJarItem(id) {
      state.jar = state.jar.filter((i) => i.id !== id);
      writeStorage(KEYS.JAR, state.jar);
      renderJar();
      showToast('Moment removed from Jar');
    }

    function toggleJarList() {
      state.jarListOpen = !state.jarListOpen;
      document.getElementById('jarItemsList').classList.toggle('hidden', !state.jarListOpen);
      document.getElementById('jarListChevron').classList.toggle('rotate-180', state.jarListOpen);
    }

    /* ========================================================================
       CRISIS SUPPORT & SETTINGS MODALS
       ======================================================================== */
    function openCrisisModal() {
      document.getElementById('crisisModal').classList.remove('hidden');
    }

    function closeCrisisModal() {
      document.getElementById('crisisModal').classList.add('hidden');
    }

    // Clipboard copy using execCommand for iframe compatibility
    function copyHelpline(number, name) {
      try {
        const temp = document.createElement('textarea');
        temp.value = number;
        temp.style.position = 'fixed';
        temp.style.opacity = '0';
        document.body.appendChild(temp);
        temp.select();
        document.execCommand('copy');
        document.body.removeChild(temp);
        showToast(`Copied ${name} (${number})`);
      } catch (err) {
        showToast(`${name}: ${number}`);
      }
    }

    function openSettingsModal() {
      const name = state.account?.name || 'Friend';
      const email = state.account?.email || '';
      document.getElementById('profileInitials').textContent = name.charAt(0).toUpperCase();
      document.getElementById('settingsUserName').textContent = name;
      document.getElementById('settingsUserEmail').textContent = email;
      document.getElementById('settingsNameInput').value = name;
      document.getElementById('themeModeLabel').textContent =
        document.documentElement.classList.contains('dark') ? 'Dark Mode' : 'Light Mode';
      document.getElementById('settingsModal').classList.remove('hidden');
    }

    function closeSettingsModal() {
      document.getElementById('settingsModal').classList.add('hidden');
    }

    function updateDisplayName() {
      const newName = document.getElementById('settingsNameInput').value.trim();
      if (!newName || !state.account) return;
      state.account.name = newName;
      writeStorage(KEYS.ACCOUNT, state.account);
      document.getElementById('settingsUserName').textContent = newName;
      document.getElementById('profileInitials').textContent = newName.charAt(0).toUpperCase();
      renderHome();
      showToast('Display name updated');
    }

    function requestClearLocalData() {
      closeSettingsModal();
      openConfirmModal(
        'Clear all on-device wellness data?',
        'This will remove your mood check-ins, journal entries, steps, and jar notes from this device. Your account profile will stay signed in.',
        () => {
          state.checkins = [];
          state.journal = [];
          state.jar = [...STARTER_JAR_NOTES];
          state.steps = {
            currentLevel: 'low',
            levels: {
              low: buildThreeSteps('low'),
              medium: buildThreeSteps('medium'),
              high: buildThreeSteps('high')
            }
          };
          writeStorage(KEYS.CHECKINS, state.checkins);
          writeStorage(KEYS.JOURNAL, state.journal);
          writeStorage(KEYS.JAR, state.jar);
          writeStorage(KEYS.STEPS, state.steps);
          document.getElementById('drawnJarCard').classList.add('hidden');
          renderAll();
          showToast('On-device data cleared');
        }
      );
    }

    /* ========================================================================
       CUSTOM CONFIRMATION MODAL & TOAST UTILITIES
       ======================================================================== */
    function openConfirmModal(title, message, onConfirm) {
      document.getElementById('confirmTitle').textContent = title;
      document.getElementById('confirmMessage').textContent = message;
      state.confirmCallback = onConfirm;
      document.getElementById('confirmActionBtn').onclick = () => {
        const cb = state.confirmCallback;
        closeConfirmModal();
        if (cb) cb();
      };
      document.getElementById('confirmModal').classList.remove('hidden');
    }

    function closeConfirmModal() {
      document.getElementById('confirmModal').classList.add('hidden');
      state.confirmCallback = null;
    }

    let toastTimer = null;
    function showToast(message) {
      const el = document.getElementById('toast');
      el.textContent = message;
      el.classList.remove('opacity-0', 'pointer-events-none');
      el.classList.add('opacity-100');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        el.classList.remove('opacity-100');
        el.classList.add('opacity-0', 'pointer-events-none');
      }, 2600);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // Boot application when DOM is ready
    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
