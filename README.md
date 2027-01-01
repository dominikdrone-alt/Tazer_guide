 [index.html.html](https://github.com/user-attachments/files/37083440/index.html.html)
<!DOCTYPE html>
<html lang="pl" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0b0d11" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>Jeep JL Trail Guide – Tazer v2</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            bgBase: '#0b0d11',
            bgCard: '#161920',
            bgCardHover: '#1d212b',
            jeepYellow: '#eab308',
            liveGreen: '#10b981',
            vehicleRed: '#f59e0b',
          },
        },
      },
    };
  </script>
  <style>
    /* Stylizacja ogólna */
    html, body {
      background-color: #0b0d11;
      color: #f3f4f6;
      font-family: 'Inter', sans-serif;
      -webkit-tap-highlight-color: transparent;
      overscroll-behavior-y: none;
    }

    /* Ukrycie paska przewijania dla filtrów poziomych */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Pigułki przycisków na kierownicy */
    .btn-pill {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.22rem 0.55rem;
      border-radius: 0.5rem;
      font-weight: 700;
      font-size: 0.72rem;
      letter-spacing: 0.02em;
      background: linear-gradient(180deg, #2a303c 0%, #181c23 100%);
      border: 1px solid #3f4756;
      color: #f9fafb;
      box-shadow: 0 2px 0 #07080b;
      white-space: nowrap;
    }

    .btn-pill-yellow {
      border-color: rgba(234, 179, 8, 0.65);
      color: #facc15;
    }

    .btn-pill-green {
      border-color: rgba(16, 185, 129, 0.55);
      color: #34d399;
    }

    /* Bezpieczny margines dla dolnej nawigacji */
    .safe-bottom {
      padding-bottom: env(safe-area-inset-bottom, 0px);
    }

    /* Animacja przełączania zakładek */
    .tab-panel {
      animation: fadeSlide 0.2s ease-out;
    }
    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(5px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Styl hero bannera */
    .hero-gradient {
      background: linear-gradient(
        180deg,
        rgba(11, 13, 17, 0.25) 0%,
        rgba(11, 13, 17, 0.72) 60%,
        rgba(11, 13, 17, 0.98) 100%
      );
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-bgBase text-gray-100 antialiased">

  <!-- ==================== HERO BANNER Z TWOIM JEEPEM ==================== -->
  <header class="relative w-full h-44 sm:h-52 overflow-hidden bg-bgCard border-b border-yellow-500/30">
    <!-- Zdjęcie Twojego żółtego Wranglera JL w błocie z fallbackiem -->
    <img
      src="img_2_1685478633990.jpg"
      alt="Żółty Jeep Wrangler JL w błocie"
      class="absolute inset-0 w-full h-full object-cover object-center"
      onerror="this.style.display='none'; document.getElementById('heroFallback').classList.remove('hidden');"
    />

    <!-- Stylowy fallback w klimacie żółtego Wranglera JL z gwiazdą off-road -->
    <div id="heroFallback" class="hidden absolute inset-0 bg-gradient-to-br from-[#eab308]/35 via-[#1c1a0e] to-[#0b0d11] flex items-center justify-end pr-6">
      <svg class="w-40 h-40 text-yellow-500/20 -rotate-12" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 2l2.9 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l7.1-1.01L12 2z"/>
      </svg>
    </div>

    <!-- Ciemny gradient dla idealnej czytelności -->
    <div class="absolute inset-0 hero-gradient"></div>

    <!-- Treść na bannerze -->
    <div class="relative z-10 h-full max-w-lg mx-auto px-4 pb-3.5 pt-3 flex flex-col justify-between">
      <div class="flex items-center justify-between">
        <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[10px] font-extrabold uppercase tracking-wider bg-yellow-500 text-gray-950 shadow-md">
          <svg class="w-3 h-3" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 2l2.9 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l7.1-1.01L12 2z"/>
          </svg>
          Tazer JL Mini • v2
        </span>

        <span id="headerCounter" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-bold bg-[#0b0d11]/80 backdrop-blur-md text-emerald-400 border border-emerald-500/40">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
          55 funkcji
        </span>
      </div>

      <div>
        <h1 class="text-2xl font-black tracking-tight text-white drop-shadow-md">
          Jeep JL <span class="text-jeepYellow">Trail Guide</span>
        </h1>
        <p class="text-xs font-medium text-gray-300 mt-0.5">
          Kompletny przewodnik terenowy • Live &amp; Vehicle Settings
        </p>
      </div>
    </div>
  </header>

  <!-- ==================== GŁÓWNA TREŚĆ APLIKACJI ==================== -->
  <main class="flex-1 w-full max-w-lg mx-auto px-4 pt-4 pb-28">

    <!-- ==================== ZAKŁADKA 1: FUNKCJE ==================== -->
    <section id="tab-funkcje" class="tab-panel">

      <!-- Przełącznik trybu (Wszystkie / Live Settings / Vehicle Settings) -->
      <div class="mb-3 p-1 rounded-2xl bg-bgCard border border-gray-800 grid grid-cols-3 gap-1" role="tablist" aria-label="Filtr trybu Tazer">
        <button
          type="button"
          data-mode="ALL"
          class="mode-btn py-2.5 px-1.5 rounded-xl text-[11px] font-bold leading-tight text-center transition bg-gray-800 text-white shadow-sm"
        >
          Wszystkie
          <span id="count-mode-ALL" class="block text-[10px] font-extrabold text-yellow-400 mt-0.5">0</span>
        </button>

        <button
          type="button"
          data-mode="LIVE"
          class="mode-btn py-2.5 px-1.5 rounded-xl text-[11px] font-bold leading-tight text-center transition text-gray-400 hover:text-emerald-300"
        >
          Live Settings
          <span class="block text-[9px] font-medium opacity-80">bez Marry</span>
          <span id="count-mode-LIVE" class="inline-block mt-0.5 px-1.5 py-0.2 rounded-full text-[10px] font-extrabold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">0</span>
        </button>

        <button
          type="button"
          data-mode="VEHICLE"
          class="mode-btn py-2.5 px-1.5 rounded-xl text-[11px] font-bold leading-tight text-center transition text-gray-400 hover:text-amber-300"
        >
          Vehicle Settings
          <span class="block text-[9px] font-medium opacity-80">Marry + Reboot</span>
          <span id="count-mode-VEHICLE" class="inline-block mt-0.5 px-1.5 py-0.2 rounded-full text-[10px] font-extrabold bg-amber-500/15 text-amber-400 border border-amber-500/30">0</span>
        </button>
      </div>

      <!-- Baner ostrzegawczy dla Vehicle Settings -->
      <div id="vehicleBanner" class="hidden mb-3 p-3.5 rounded-2xl bg-gradient-to-r from-red-500/15 to-amber-500/10 border border-amber-500/45 flex items-start gap-2.5">
        <svg class="w-5 h-5 text-amber-400 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m0 3.75h.01M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/>
        </svg>
        <div class="text-xs text-amber-100/90 leading-relaxed">
          <strong class="text-amber-300 font-bold">Wymagane Marry + Full Reboot!</strong>
          Ustawienia z tej sekcji zapisują się w komputerze auta (BCM). Po zakończeniu zmian uruchom w menu <strong class="text-white">Full Reboot</strong> i odczekaj 2 pełne cykle uśpienia pojazdu.
        </div>
      </div>

      <!-- Pasek wyszukiwania -->
      <div class="relative mb-3">
        <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
          <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
          </svg>
        </div>
        <input
          id="searchInput"
          type="text"
          autocomplete="off"
          placeholder="Szukaj: kamera, SwayKill, opony, TPMS, LED..."
          class="w-full pl-11 pr-10 py-3.5 rounded-2xl bg-bgCard border border-gray-700/80 text-white placeholder-gray-400 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-jeepYellow focus:border-jeepYellow transition"
        />
        <button
          id="clearSearchBtn"
          type="button"
          aria-label="Wyczyść wyszukiwanie"
          class="hidden absolute inset-y-0 right-0 pr-3 flex items-center text-gray-400 hover:text-white"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <!-- Filtry kategorii -->
      <div id="categoryChips" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-3 mb-2">
        <!-- Generowane przez JS -->
      </div>

      <!-- Lista kart funkcji -->
      <div id="featuresList" class="space-y-3">
        <!-- Generowane przez JS -->
      </div>

      <!-- Brak wyników -->
      <div id="emptyState" class="hidden text-center py-12 px-4 bg-bgCard rounded-2xl border border-gray-800">
        <svg class="w-12 h-12 mx-auto text-gray-600 mb-3" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
        </svg>
        <p class="text-base font-bold text-gray-200 mb-1">Nie znaleziono funkcji</p>
        <p class="text-sm text-gray-400">Spróbuj wpisać inną frazę (np. „RVC”, „Winch”, „opony”).</p>
      </div>
    </section>

    <!-- ==================== ZAKŁADKA 2: MOJE SKRÓTY ==================== -->
    <section id="tab-skroty" class="tab-panel hidden">
      <!-- Przypomnienie o wyłączonym tempomacie -->
      <div class="mb-4 p-4 rounded-2xl bg-yellow-500/10 border border-yellow-500/40 flex items-start gap-3">
        <div class="w-8 h-8 rounded-lg bg-yellow-500/20 flex items-center justify-center shrink-0 mt-0.5">
          <svg class="w-5 h-5 text-yellow-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m0 3.75h.01M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/>
          </svg>
        </div>
        <div>
          <p class="text-sm font-bold text-yellow-300 leading-snug">
            Skróty działają TYLKO przy wyłączonym tempomacie!
          </p>
          <p class="text-xs text-yellow-100/80 mt-1 leading-relaxed">
            Zapisz tutaj funkcje przypisane do przycisków tempomatu w Twoim Wranglerze JL (zapisywane lokalnie jako <strong>v2</strong>).
          </p>
        </div>
      </div>

      <!-- Karta konfiguracji przycisków -->
      <div class="space-y-3" id="mappingContainer">
        <!-- Generowane przez JS -->
      </div>

      <!-- Przyciski akcji -->
      <div class="mt-5 flex items-center gap-3">
        <button
          id="resetMappingBtn"
          type="button"
          class="flex-1 py-3.5 px-4 rounded-2xl bg-bgCard border border-gray-700 text-gray-300 font-semibold text-sm active:scale-[0.98] transition hover:bg-gray-800"
        >
          Wyczyść
        </button>
        <button
          id="presetOffroadBtn"
          type="button"
          class="flex-1 py-3.5 px-4 rounded-2xl bg-jeepYellow text-gray-950 font-extrabold text-sm active:scale-[0.98] transition hover:bg-yellow-400"
        >
          Teren (Rubicon/Sport)
        </button>
      </div>

      <!-- Podgląd schematu na kierownicy -->
      <div class="mt-6 p-4 rounded-2xl bg-bgCard border border-gray-800">
        <h3 class="text-xs font-bold uppercase tracking-wider text-gray-400 mb-3">
          Twoje przypisane skróty
        </h3>
        <div id="mappingSummaryGrid" class="grid grid-cols-2 gap-2.5">
          <!-- Generowane przez JS -->
        </div>
      </div>
    </section>

    <!-- ==================== ZAKŁADKA 3: INSTRUKCJA ==================== -->
    <section id="tab-instrukcja" class="tab-panel hidden">
      <div class="mb-4">
        <h2 class="text-lg font-extrabold text-white">Instrukcja obsługi Tazer JL Mini</h2>
        <p class="text-sm text-gray-400 mt-0.5">
          Nawigacja odbywa się wyłącznie przyciskami kierownicy na wyświetlaczu EVIC między zegarami.
        </p>
      </div>

      <!-- Krok po kroku: Wejście do menu -->
      <div class="space-y-3">
        <div class="p-4 rounded-2xl bg-bgCard border border-gray-800 flex gap-3.5">
          <div class="w-9 h-9 rounded-xl bg-jeepYellow text-gray-950 font-extrabold text-base flex items-center justify-center shrink-0">
            1
          </div>
          <div class="flex-1">
            <h3 class="text-sm font-bold text-white">Zapłon RUN + ekran AUDIO</h3>
            <p class="text-xs text-gray-300 mt-1 leading-relaxed">
              Włącz zapłon w pozycję <strong class="text-white">RUN</strong> (silnik wyłączony, 2x START bez hamulca). Na wyświetlaczu między zegarami przejdź do zakładki <strong class="text-jeepYellow">AUDIO</strong>.
            </p>
          </div>
        </div>

        <div class="p-4 rounded-2xl bg-bgCard border border-gray-800 flex gap-3.5">
          <div class="w-9 h-9 rounded-xl bg-jeepYellow text-gray-950 font-extrabold text-base flex items-center justify-center shrink-0">
            2
          </div>
          <div class="flex-1">
            <h3 class="text-sm font-bold text-white">Wejście do menu Tazera</h3>
            <p class="text-xs text-gray-300 mt-1 leading-relaxed">
              Przytrzymaj przycisk po lewej stronie kierownicy i naciśnij przycisk po prawej:
            </p>
            <div class="mt-2.5 flex flex-wrap items-center gap-1.5">
              <span class="btn-pill btn-pill-yellow">&lt; LEWO (trzymaj)</span>
              <span class="text-gray-400 font-bold text-sm">+</span>
              <span class="btn-pill">CANCEL (wciśnij)</span>
            </div>
          </div>
        </div>

        <div class="p-4 rounded-2xl bg-bgCard border border-gray-800 flex gap-3.5">
          <div class="w-9 h-9 rounded-xl bg-jeepYellow text-gray-950 font-extrabold text-base flex items-center justify-center shrink-0">
            3
          </div>
          <div class="flex-1">
            <h3 class="text-sm font-bold text-white">Przewijanie i zmiana wartości</h3>
            <p class="text-xs text-gray-300 mt-1 leading-relaxed">
              Trzymaj <span class="btn-pill btn-pill-yellow">&lt; LEWO</span> i klikaj:
            </p>
            <ul class="mt-2 space-y-1.5 text-xs text-gray-300">
              <li>• <span class="btn-pill">CANCEL</span> – przechodzenie do następnej opcji</li>
              <li>• <span class="btn-pill">CRUISE ON/OFF</span> lub <span class="btn-pill">SET</span> – zmiana wartości / zatwierdzenie</li>
            </ul>
          </div>
        </div>

        <div class="p-4 rounded-2xl bg-bgCard border border-gray-800 flex gap-3.5">
          <div class="w-9 h-9 rounded-xl bg-emerald-500 text-gray-950 font-extrabold text-base flex items-center justify-center shrink-0">
            4
          </div>
          <div class="flex-1">
            <h3 class="text-sm font-bold text-white">Wyjście z menu</h3>
            <p class="text-xs text-gray-300 mt-1 leading-relaxed">
              Przestań klikać na kilka sekund lub wciśnij strzałkę <span class="btn-pill">▲</span> / <span class="btn-pill">▼</span> po lewej stronie kierownicy.
            </p>
          </div>
        </div>
      </div>

      <!-- Karta: Procedura Marry -->
      <div class="mt-5 p-4 rounded-2xl bg-yellow-500/10 border border-yellow-500/35">
        <h4 class="text-sm font-extrabold text-yellow-300 uppercase tracking-wide flex items-center gap-2">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1"/>
          </svg>
          Jak wykonać Marry (parowanie)?
        </h4>
        <ol class="list-decimal list-inside text-xs text-yellow-100/85 mt-2 space-y-1.5 leading-relaxed">
          <li>Wejdź do menu Tazera na zapłonie <strong class="text-white">RUN</strong> (silnik OFF).</li>
          <li>Przewiń do opcji <strong class="text-white">MARRY</strong> i zatwierdź.</li>
          <li>Tazer pobierze i zapisze fabryczny backup ustawień auta (ok. 15–30 sekund).</li>
          <li>Dopiero po sparowaniu odblokuje się menu <strong class="text-white">Vehicle Settings</strong>.</li>
        </ol>
      </div>

      <!-- Karta: Procedura Full Reboot -->
      <div class="mt-3 p-4 rounded-2xl bg-red-500/10 border border-red-500/40">
        <h4 class="text-sm font-extrabold text-red-300 uppercase tracking-wide flex items-center gap-2">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
          </svg>
          Procedura Full Reboot (po Vehicle Settings)
        </h4>
        <ol class="list-decimal list-inside text-xs text-red-100/85 mt-2 space-y-1.5 leading-relaxed">
          <li>W menu Tazera wybierz <strong class="text-white">Full Reboot</strong> (ekran odliczy ok. 2 minuty – nic nie dotykaj).</li>
          <li>Wyłącz zapłon (<strong class="text-white">OFF</strong>), otwórz i zamknij drzwi kierowcy.</li>
          <li>Poczekaj 2–3 minuty na pełne uśpienie modułów auta.</li>
          <li>Wykonaj <strong class="text-white">2 pełne cykle zapłonu</strong> (RUN → OFF) i gotowe.</li>
        </ol>
      </div>
    </section>
  </main>

  <!-- Toast powiadomień -->
  <div
    id="toast"
    class="fixed bottom-24 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold shadow-lg opacity-0 pointer-events-none transition-all duration-200 whitespace-nowrap"
  >
    Zapisano!
  </div>

  <!-- Dolna nawigacja -->
  <nav class="fixed bottom-0 inset-x-0 z-40 bg-[#0e1015]/95 backdrop-blur-lg border-t border-gray-800 safe-bottom">
    <div class="max-w-lg mx-auto grid grid-cols-3">
      <button
        type="button"
        data-tab="tab-funkcje"
        class="nav-tab flex flex-col items-center justify-center py-2.5 gap-1 text-jeepYellow transition"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h10"/>
        </svg>
        <span class="text-[11px] font-bold">Funkcje</span>
      </button>

      <button
        type="button"
        data-tab="tab-skroty"
        class="nav-tab flex flex-col items-center justify-center py-2.5 gap-1 text-gray-400 transition"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"/>
        </svg>
        <span class="text-[11px] font-bold">Moje Skróty</span>
      </button>

      <button
        type="button"
        data-tab="tab-instrukcja"
        class="nav-tab flex flex-col items-center justify-center py-2.5 gap-1 text-gray-400 transition"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9.879 7.519c1.171-1.025 3.071-1.025 4.242 0 1.172 1.025 1.172 2.687 0 3.712-.203.179-.43.326-.67.442-.745.361-1.45.999-1.45 1.827v.75M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-9 5.25h.008v.008H12v-.008z"/>
        </svg>
        <span class="text-[11px] font-bold">Instrukcja</span>
      </button>
    </div>
  </nav>

  <script>
    // ==================== BAZA 55 FUNKCJI TAZER JL MINI ====================
    const FEATURES = [
      // ---------- LIVE SETTINGS (20 funkcji) ----------
      {
        id: 'rvc',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Kamera cofania na żądanie',
        titleEvic: 'RVC (Backup Cam)',
        category: 'Kamery',
        description: 'Włącza podgląd z tylnej kamery na ekranie radia w dowolnym momencie, bez wrzucania biegu wstecznego.',
        steeringCombo: '< + CANCEL (lub skrót RES/SET)',
        options: 'ON / OFF',
      },
      {
        id: 'frontcam',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Kamera przednia (TrailCam)',
        titleEvic: 'Front Cam / TrailCam',
        category: 'Kamery',
        description: 'Szybki podgląd obrazu z przedniej kamery TrailCam lub akcesoryjnej. Bardzo przydatne na stromych podjazdach.',
        steeringCombo: '< + CANCEL (lub skrót RES/SET)',
        options: 'ON / OFF',
      },
      {
        id: 'turncam',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Kamera przy kierunkowskazie',
        titleEvic: 'TurnCAM',
        category: 'Kamery',
        description: 'Automatycznie włącza podgląd kamery po włączeniu kierunkowskazu podczas jazdy lub parkowania.',
        steeringCombo: 'Automatyczna (Menu Live)',
        options: 'ON / OFF',
      },
      {
        id: 'winch',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Tryb wyciągarki (2000 RPM)',
        titleEvic: 'Winch Mode',
        category: 'Teren/4x4',
        description: 'Podnosi obroty biegu jałowego do ok. 2000 RPM, aby alternator nadążał z ładowaniem podczas pracy wyciągarki.',
        steeringCombo: '< + CANCEL → Live → Winch',
        options: 'Regulacja RPM: SET+/SET-',
      },
      {
        id: 'linelock',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Blokada przednich hamulców',
        titleEvic: 'Line Lock',
        category: 'Teren/4x4',
        description: 'Blokuje przednią oś hamulcami przy odblokowanym tyle. Wymaga mocnego wciśnięcia pedału hamulca.',
        steeringCombo: '< + CANCEL → Live → Line Lock',
        options: 'Tylko na postoju',
      },
      {
        id: 'forcerwd',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Wymuszenie napędu na tył',
        titleEvic: 'Force RWD',
        category: 'Teren/4x4',
        description: 'Wymusza napęd wyłącznie na tylną oś w wersjach z reduktorem Selec-Trac/Full-Time 4WD.',
        steeringCombo: '< + CANCEL → Live → Force RWD',
        options: 'ON / OFF',
      },
      {
        id: 'swaykill',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Odpięcie stabilizatora (SwayKill)',
        titleEvic: 'SwayKill',
        category: 'Teren/4x4',
        description: 'Pozwala rozłączyć przedni stabilizator w trybie 2WD oraz 4HI, również przy wyższych prędkościach (Rubicon).',
        steeringCombo: '< + CANCEL → Live → SwayKill',
        options: 'ON / OFF',
      },
      {
        id: 'rockcrawl',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Blokada wszystkich 4 kół',
        titleEvic: 'Rock Crawl',
        category: 'Teren/4x4',
        description: 'Przytrzymuje wszystkie 4 hamulce na postoju bez trzymania stopy na pedale na trudnych podjazdach.',
        steeringCombo: '< + CANCEL → Live → Rock Crawl',
        options: 'Hamulec + aktywacja',
      },
      {
        id: 'brakehold',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Automatyczne trzymanie hamulca',
        titleEvic: 'Brake Hold',
        category: 'Komfort',
        description: 'Utrzymuje ciśnienie w układzie hamulcowym na światłach lub w korku po mocnym wciśnięciu pedału.',
        steeringCombo: 'Automatyczna (Menu Live)',
        options: 'ON / OFF',
      },
      {
        id: 'darkmode',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Tryb ciemny (Dark Mode)',
        titleEvic: 'Dark Mode',
        category: 'Oświetlenie',
        description: 'Wyłącza oświetlenie wnętrza, ekranów i zewnętrznych świateł dziennych na postoju.',
        steeringCombo: '< + CANCEL → Live → Dark Mode',
        options: 'ON / OFF',
      },
      {
        id: 'autopark',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Wyłączenie AutoPark',
        titleEvic: 'AutoPark Disable',
        category: 'Teren/4x4',
        description: 'Blokuje automatyczne wrzucanie biegu „P” przy otwartych drzwiach podczas manewrów w terenie.',
        steeringCombo: 'Automatyczna (Menu Live)',
        options: 'ON / OFF',
      },
      {
        id: 'essmemory',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Pamięć Start/Stop',
        titleEvic: 'Start/Stop Memory',
        category: 'Komfort',
        description: 'Zapamiętuje ostatni stan przycisku Auto Start/Stop po wyłączeniu zapłonu.',
        steeringCombo: 'Automatyczna (Menu Live)',
        options: 'Remember Last State',
      },
      {
        id: 'tractionkill',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Pełne wyłączenie kontroli trakcji',
        titleEvic: 'Traction Kill',
        category: 'Teren/4x4',
        description: 'Całkowicie dezaktywuje ESP/TCS bez ograniczeń prędkości.',
        steeringCombo: '< + CANCEL → Live → Traction Kill',
        options: 'ON / OFF',
      },
      {
        id: 'lightshow',
        type: 'LIVE',
        evicMenu: 'Light Show',
        titlePl: 'Pokaz świetlny (6 trybów)',
        titleEvic: 'Light Show',
        category: 'Oświetlenie',
        description: 'Uruchamia 6 sekwencji migania świateł zewnętrznych (mocne ostrzeżenie w terenie).',
        steeringCombo: '< + CANCEL → Light Show',
        options: 'Mode 1–6',
      },
      {
        id: 'cooldown',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Chłodzenie silnika na postoju',
        titleEvic: 'Cooldown Mode',
        category: 'Teren/4x4',
        description: 'Uruchamia wentylator chłodnicy na maksymalne obroty na postoju (nawet przy wyłączonym silniku na RUN).',
        steeringCombo: '< + CANCEL → Live → Cooldown',
        options: 'ON / OFF',
      },
      {
        id: 'tpmslive',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Szybka regulacja TPMS (Live)',
        titleEvic: 'TPMS Live Adjust',
        category: 'Koła/Napęd',
        description: 'Tymczasowe obniżenie progu ostrzegania ciśnienia podczas jazdy na spuszczonych oponach w terenie.',
        steeringCombo: '< + CANCEL → Live → TPMS',
        options: '15–80 PSI / OFF',
      },
      {
        id: 'hoodalarm',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Alarm otwarcia maski',
        titleEvic: 'Hood Alarm',
        category: 'Komfort',
        description: 'Wyzwalanie klaksonu i świateł awaryjnych po nieautoryzowanym otwarciu maski.',
        steeringCombo: 'Automatyczna (Menu Live)',
        options: 'ON / OFF',
      },
      {
        id: 'pinlock',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Blokada PIN na kierownicy',
        titleEvic: 'Pin Lock',
        category: 'Komfort',
        description: 'Zabezpieczenie antykradzieżowe – blokuje wrzucenie biegu (P) do wpisania kodu PIN przyciskami kierownicy.',
        steeringCombo: 'Sekwencja przycisków kierownicy',
        options: 'Kod 4-znakowy / ON / OFF',
      },
      {
        id: 'tcuabs',
        type: 'LIVE',
        evicMenu: 'Live Functions',
        titlePl: 'Funkcje TCU / ABS Live',
        titleEvic: 'TCU / ABS Live',
        category: 'Teren/4x4',
        description: 'Dostęp do tymczasowych nadpisań sterownika skrzyni i systemu ABS.',
        steeringCombo: '< + CANCEL → Live → ABS/TCU',
        options: 'ON / OFF',
      },
      {
        id: 'cleardtcs',
        type: 'LIVE',
        evicMenu: 'Perf / Diag',
        titlePl: 'Kasowanie błędów DTC',
        titleEvic: 'Clear DTCs',
        category: 'Diagnostyka',
        description: 'Odczytuje i usuwa zapisane kody błędów ze sterowników silnika, skrzyni biegów i modułu BCM.',
        steeringCombo: '< + CANCEL → Clear DTCs',
        options: 'Wykonaj na RUN',
      },

      // ---------- VEHICLE SETTINGS (35 funkcji) ----------
      {
        id: 'tiresize',
        type: 'VEHICLE',
        evicMenu: 'Tire',
        titlePl: 'Rozmiar opon (22–41")',
        titleEvic: 'Tire Size',
        category: 'Koła/Napęd',
        description: 'Kalibruje prędkościomierz, przebieg oraz punkty zmiany biegów po montażu większych kół.',
        steeringCombo: '< + CANCEL → Tire → Size',
        options: '22" – 41" (co 0.25")',
      },
      {
        id: 'gearratio',
        type: 'VEHICLE',
        evicMenu: 'Gear',
        titlePl: 'Przełożenia mostów',
        titleEvic: 'Gear Ratio',
        category: 'Koła/Napęd',
        description: 'Aktualizuje komputer po wymianie przełożeń w mostach napędowych.',
        steeringCombo: '< + CANCEL → Gear → Ratio',
        options: '2.72 – 5.38',
      },
      {
        id: 'tcaselow',
        type: 'VEHICLE',
        evicMenu: 'Gear',
        titlePl: 'Przełożenie reduktora (4LO)',
        titleEvic: 'Transfer Case Low Ratio',
        category: 'Koła/Napęd',
        description: 'Ustawia przełożenie biegu terenowego reduktora (2.72 Sport/Sahara lub 4.00 Rubicon).',
        steeringCombo: '< + CANCEL → Gear → T-Case',
        options: '2.72 / 4.00 / inne',
      },
      {
        id: 'tpmsthreshold',
        type: 'VEHICLE',
        evicMenu: 'Tire',
        titlePl: 'Próg ciśnienia TPMS / Wyłączenie',
        titleEvic: 'TPMS Threshold / Disable',
        category: 'Koła/Napęd',
        description: 'Na stałe zmienia próg ostrzegania o niskim ciśnieniu lub całkowicie dezaktywuje kontrolkę TPMS.',
        steeringCombo: '< + CANCEL → Tire → TPMS',
        options: '15–80 PSI / OFF',
      },
      {
        id: 'speedocal',
        type: 'VEHICLE',
        evicMenu: 'Perf',
        titlePl: 'Kalibracja prędkościomierza',
        titleEvic: 'Speedometer Calibration',
        category: 'Koła/Napęd',
        description: 'Precyzyjne dostrojenie wskazań prędkościomierza względem GPS.',
        steeringCombo: '< + CANCEL → Perf → Speedo',
        options: 'Współczynnik / Tire Size',
      },
      {
        id: 'shiftpoints',
        type: 'VEHICLE',
        evicMenu: 'Perf',
        titlePl: 'Punkty zmiany biegów',
        titleEvic: 'Shift Points / Transmission',
        category: 'Koła/Napęd',
        description: 'Dostosowanie charakterystyki zmiany biegów automatycznej skrzyni 8HP do większych opon.',
        steeringCombo: '< + CANCEL → Perf → Shift',
        options: 'Auto / Recalibrate',
      },
      {
        id: 'ledhead',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Reflektory główne LED',
        titleEvic: 'LED Headlights',
        category: 'Oświetlenie',
        description: 'Koduje reflektory LED po konwersji z halogenów – usuwa błędy i migotanie.',
        steeringCombo: '< + CANCEL → Lighting → Head',
        options: 'ON / OFF',
      },
      {
        id: 'ledfog',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Światła przeciwmgielne LED',
        titleEvic: 'LED Fogs',
        category: 'Oświetlenie',
        description: 'Koduje przednie światła przeciwmgielne jako LED.',
        steeringCombo: '< + CANCEL → Lighting → Fog',
        options: 'ON / OFF',
      },
      {
        id: 'ledtail',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Lampy tylne LED',
        titleEvic: 'LED Tail Lights',
        category: 'Oświetlenie',
        description: 'Koduje tylne lampy pozycyjne i stopu jako LED.',
        steeringCombo: '< + CANCEL → Lighting → Tail',
        options: 'ON / OFF',
      },
      {
        id: 'ledturn',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Kierunkowskazy LED',
        titleEvic: 'LED Turn Signals',
        category: 'Oświetlenie',
        description: 'Eliminuje szybkie miganie (hyperflash) i komunikaty o spalonej żarówce.',
        steeringCombo: '< + CANCEL → Lighting → Turn',
        options: 'ON / OFF',
      },
      {
        id: 'drlconfig',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Światła dzienne DRL (lokalizacja)',
        titleEvic: 'DRL Location / Dropout',
        category: 'Oświetlenie',
        description: 'Wybór, które lampy pełnią rolę DRL (mijania, przeciwmgielne, kierunkowskazy) i czy gasną przy kierunkowskazie.',
        steeringCombo: '< + CANCEL → Lighting → DRL',
        options: 'Ded / Low / Fog / Turn',
      },
      {
        id: 'fogdrop',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Przeciwmgielne z drogowymi',
        titleEvic: 'Fog Dropout Disable',
        category: 'Oświetlenie',
        description: 'Pozwala światłom przeciwmgielnym świecić jednocześnie z długimi (drogowymi).',
        steeringCombo: '< + CANCEL → Lighting → FogDrop',
        options: 'ON / OFF',
      },
      {
        id: 'mirrorturn',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Kierunkowskazy w lusterkach',
        titleEvic: 'Mirror Turn Signals',
        category: 'Oświetlenie',
        description: 'Aktywuje obsługę kierunkowskazów wbudowanych w lusterka boczne.',
        steeringCombo: '< + CANCEL → Lighting → Mirrors',
        options: 'ON / OFF',
      },
      {
        id: 'liclights',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Oświetlenie tablicy rejestracyjnej',
        titleEvic: 'License Plate Lights',
        category: 'Oświetlenie',
        description: 'Wyłącza kontrolę spalonej żarówki lub dostosowuje parametry LED dla tablicy rejestracyjnej.',
        steeringCombo: '< + CANCEL → Lighting → License',
        options: 'ON / OFF / LED',
      },
      {
        id: 'autohead',
        type: 'VEHICLE',
        evicMenu: 'Lighting',
        titlePl: 'Automatyczne reflektory',
        titleEvic: 'Auto Headlights',
        category: 'Oświetlenie',
        description: 'Aktywuje funkcję automatycznego włączania świateł mijania z czujnika zmierzchu.',
        steeringCombo: '< + CANCEL → Lighting → AutoHead',
        options: 'ON / OFF',
      },
      {
        id: 'lockerscfg',
        type: 'VEHICLE',
        evicMenu: 'Off-Road',
        titlePl: 'Blokady mostów (przód/tył)',
        titleEvic: 'Front/Rear Locker Enable',
        category: 'Teren/4x4',
        description: 'Włącza i konfiguruje obsługę fabrycznych lub dołożonych blokad mechanizmu różnicowego.',
        steeringCombo: '< + CANCEL → Off-Road → Lockers',
        options: 'None / Rear / Front+Rear',
      },
      {
        id: 'swaybarcfg',
        type: 'VEHICLE',
        evicMenu: 'Off-Road',
        titlePl: 'Konfiguracja stabilizatora',
        titleEvic: 'Sway Bar Config',
        category: 'Teren/4x4',
        description: 'Aktywuje lub wyłącza fabryczny moduł rozłączania przedniego stabilizatora.',
        steeringCombo: '< + CANCEL → Off-Road → SwayBar',
        options: 'ON / OFF',
      },
      {
        id: 'towmode',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Tryb holowania (Tow Mode)',
        titleEvic: 'Tow Mode / Trailer Tow',
        category: 'Koła/Napęd',
        description: 'Aktywuje obsługę gniazda przyczepy i trybu holowania w komputerze pojazdu.',
        steeringCombo: '< + CANCEL → Misc → Tow',
        options: 'ON / OFF',
      },
      {
        id: 'auxswitch',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Przełączniki AUX (Aux Switches)',
        titleEvic: 'Aux Switches Enable/Config',
        category: 'Komfort',
        description: 'Aktywuje fabryczny panel 4 przycisków AUX i pozwala ustawić ich tryb pracy.',
        steeringCombo: '< + CANCEL → Misc → Aux',
        options: 'Latch / Momentary',
      },
      {
        id: 'cargocam',
        type: 'VEHICLE',
        evicMenu: 'Radio',
        titlePl: 'Aktywacja kamery Cargo Cam',
        titleEvic: 'Cargo Cam Enable',
        category: 'Kamery',
        description: 'Odblokowuje dodatkowe wejście kamery wideo w systemie Uconnect.',
        steeringCombo: '< + CANCEL → Radio → CargoCam',
        options: 'ON / OFF',
      },
      {
        id: 'frontcamen',
        type: 'VEHICLE',
        evicMenu: 'Radio',
        titlePl: 'Aktywacja kamery przedniej',
        titleEvic: 'Front Cam Enable',
        category: 'Kamery',
        description: 'Włącza obsługę przedniej kamery TrailCam w menu radia Uconnect.',
        steeringCombo: '< + CANCEL → Radio → FrontCam',
        options: 'ON / OFF',
      },
      {
        id: 'travellink',
        type: 'VEHICLE',
        evicMenu: 'Radio',
        titlePl: 'SiriusXM TravelLink',
        titleEvic: 'TravelLink',
        category: 'Audio/Ekran',
        description: 'Włącza lub wyłącza usługi TravelLink w systemie multimedialnym.',
        steeringCombo: '< + CANCEL → Radio → TravelLink',
        options: 'ON / OFF',
      },
      {
        id: 'splashscreen',
        type: 'VEHICLE',
        evicMenu: 'Radio',
        titlePl: 'Ekran powitalny radia',
        titleEvic: 'Splash Screen',
        category: 'Audio/Ekran',
        description: 'Zmienia logo startowe na ekranie Uconnect (Wrangler, Rubicon, Sahara, 392).',
        steeringCombo: '< + CANCEL → Radio → Splash',
        options: 'Wrangler / Rubicon / Sahara',
      },
      {
        id: 'offroadpages',
        type: 'VEHICLE',
        evicMenu: 'Radio',
        titlePl: 'Strony terenowe (Off-Road Pages)',
        titleEvic: 'Off-Road Pages Enable',
        category: 'Audio/Ekran',
        description: 'Odblokowuje ekrany przechyłów, temperatur, ciśnienia i pracy blokad.',
        steeringCombo: '< + CANCEL → Radio → ORP',
        options: 'ON / OFF',
      },
      {
        id: 'audioeq',
        type: 'VEHICLE',
        evicMenu: 'Radio',
        titlePl: 'Korektor audio / Alpine',
        titleEvic: 'Audio EQ / Alpine',
        category: 'Audio/Ekran',
        description: 'Konfiguruje profil dźwiękowy wzmacniacza pod nagłośnienie standardowe lub Alpine.',
        steeringCombo: '< + CANCEL → Radio → Audio',
        options: 'Standard / Alpine / Flat',
      },
      {
        id: 'ampsub',
        type: 'VEHICLE',
        evicMenu: 'Radio',
        titlePl: 'Wzmacniacz i subwoofer',
        titleEvic: 'Amp / Subwoofer',
        category: 'Audio/Ekran',
        description: 'Włącza lub wyłącza wyjście sterujące dla wzmacniacza z subwooferem.',
        steeringCombo: '< + CANCEL → Radio → Amp',
        options: 'ON / OFF',
      },
      {
        id: 'evicmenu',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Opcje menu EVIC',
        titleEvic: 'EVIC Menu Options',
        category: 'Audio/Ekran',
        description: 'Pozwala włączyć dodatkowe wskaźniki na wyświetlaczu między zegarami.',
        steeringCombo: '< + CANCEL → Misc → EVIC',
        options: 'Zależne od licznika',
      },
      {
        id: 'seatbeltchime',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Wyłączenie dźwięku pasów',
        titleEvic: 'Seatbelt Chime Disable',
        category: 'Komfort',
        description: 'Dezaktywuje przypomnienie dźwiękowe o niezapiętych pasach (przydatne w terenie).',
        steeringCombo: '< + CANCEL → Misc → BeltChime',
        options: 'ON / OFF',
      },
      {
        id: 'hornhonk',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Klakson przy zamykaniu',
        titleEvic: 'Horn Honk on Lock Disable',
        category: 'Komfort',
        description: 'Wyłącza krótkie trąbnięcie klaksonem podczas ryglowania auta z pilota.',
        steeringCombo: '< + CANCEL → Misc → HornLock',
        options: 'ON / OFF',
      },
      {
        id: 'panicbtn',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Wyłączenie przycisku Panic',
        titleEvic: 'Panic Button Disable',
        category: 'Komfort',
        description: 'Dezaktywuje czerwony przycisk alarmu Panic na pilocie.',
        steeringCombo: '< + CANCEL → Misc → Panic',
        options: 'ON / OFF',
      },
      {
        id: 'backupchime',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Sygnał cofania',
        titleEvic: 'Backup Chime',
        category: 'Komfort',
        description: 'Włącza lub wyłącza sygnał ostrzegawczy przy wrzuceniu biegu wstecznego.',
        steeringCombo: '< + CANCEL → Misc → BkupChime',
        options: 'ON / OFF',
      },
      {
        id: 'onetouch',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Kierunkowskaz 3-błyskowy',
        titleEvic: 'One-Touch Lane Change',
        category: 'Komfort',
        description: 'Włącza lub wyłącza potrójne mignięcie kierunkowskazu po lekkim dotknięciu manetki.',
        steeringCombo: '< + CANCEL → Misc → 1-Touch',
        options: 'ON / OFF',
      },
      {
        id: 'rainsensor',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Czujnik deszczu',
        titleEvic: 'Rain Sensor',
        category: 'Komfort',
        description: 'Aktywuje lub dezaktywuje automatyczne wycieraczki z czujnika deszczu.',
        steeringCombo: '< + CANCEL → Misc → Rain',
        options: 'ON / OFF',
      },
      {
        id: 'passiveentry',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Dostęp bezkluczykowy (Proximity)',
        titleEvic: 'Passive Entry',
        category: 'Komfort',
        description: 'Koduje klamki z bezkluczykowym dostępem Passive Entry po ich doposażeniu.',
        steeringCombo: '< + CANCEL → Misc → Passive',
        options: 'ON / OFF',
      },
      {
        id: 'remotestart',
        type: 'VEHICLE',
        evicMenu: 'Misc',
        titlePl: 'Zdalne odpalanie z pilota',
        titleEvic: 'Remote Start',
        category: 'Komfort',
        description: 'Aktywuje funkcję zdalnego uruchamiania silnika z kluczyka.',
        steeringCombo: '< + CANCEL → Misc → RemStart',
        options: 'ON / OFF',
      },
    ];

    const CATEGORIES = [
      'Wszystkie',
      'Teren/4x4',
      'Kamery',
      'Oświetlenie',
      'Koła/Napęd',
      'Komfort',
      'Diagnostyka',
      'Audio/Ekran',
    ];

    const MAPPING_OPTIONS = [
      'Brak',
      'RVC (Kamera cofania)',
      'Front Cam (Kamera przednia)',
      'SwayKill (Stabilizator)',
      'Winch Mode (Wyciągarka)',
      'Line Lock (Blokada przodu)',
      'Force RWD (Napęd na tył)',
      'Rock Crawl (Blokada 4 kół)',
      'Dark Mode (Tryb ciemny)',
      'Light Show (Światła)',
    ];

    const MAPPING_KEYS = [
      { id: 'RES', label: 'RES', hint: 'Górny przycisk tempomatu' },
      { id: 'SET+', label: 'SET+', hint: 'Przycisk zwiększania prędkości' },
      { id: 'SET-', label: 'SET-', hint: 'Przycisk zmniejszania prędkości' },
      { id: 'CANCEL', label: 'CANCEL', hint: 'Środkowy przycisk anulowania' },
    ];

    // NOWY KLUCZ DLA V2 (brak konfliktu ze starą wersją)
    const STORAGE_KEY = 'tazer_v2_shortcuts';

    // ==================== STAN APLIKACJI ====================
    let activeMode = 'ALL'; // 'ALL' | 'LIVE' | 'VEHICLE'
    let activeCategory = 'Wszystkie';
    let searchQuery = '';

    // ==================== ELEMENTY DOM ====================
    const modeButtons = document.querySelectorAll('.mode-btn');
    const vehicleBanner = document.getElementById('vehicleBanner');
    const countModeAll = document.getElementById('count-mode-ALL');
    const countModeLive = document.getElementById('count-mode-LIVE');
    const countModeVehicle = document.getElementById('count-mode-VEHICLE');
    const searchInput = document.getElementById('searchInput');
    const clearSearchBtn = document.getElementById('clearSearchBtn');
    const categoryChips = document.getElementById('categoryChips');
    const featuresList = document.getElementById('featuresList');
    const emptyState = document.getElementById('emptyState');
    const headerCounter = document.getElementById('headerCounter');
    const mappingContainer = document.getElementById('mappingContainer');
    const mappingSummaryGrid = document.getElementById('mappingSummaryGrid');
    const resetMappingBtn = document.getElementById('resetMappingBtn');
    const presetOffroadBtn = document.getElementById('presetOffroadBtn');
    const toast = document.getElementById('toast');

    // ==================== POMOCNICZE ====================
    function showToast(message) {
      toast.textContent = message;
      toast.classList.remove('opacity-0', 'pointer-events-none');
      toast.classList.add('opacity-100');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.remove('opacity-100');
        toast.classList.add('opacity-0', 'pointer-events-none');
      }, 2000);
    }

    function loadShortcuts() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) return JSON.parse(raw);
      } catch (e) {
        // Ignoruj błędy dostępu do localStorage
      }
      return {
        RES: 'RVC (Kamera cofania)',
        'SET+': 'SwayKill (Stabilizator)',
        'SET-': 'Winch Mode (Wyciągarka)',
        CANCEL: 'Front Cam (Kamera przednia)',
      };
    }

    function saveShortcuts(data) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      } catch (e) {
        // Ignoruj błędy zapisu
      }
    }

    // ==================== RENDER: TRYBY (MODE FILTER) ====================
    function updateModeButtonsUI() {
      modeButtons.forEach((btn) => {
        const mode = btn.dataset.mode;
        const isActive = mode === activeMode;
        btn.classList.remove(
          'bg-gray-800', 'text-white', 'shadow-sm',
          'bg-emerald-500/20', 'text-emerald-300', 'border', 'border-emerald-500/50',
          'bg-amber-500/20', 'text-amber-300', 'border', 'border-amber-500/50',
          'text-gray-400'
        );

        if (isActive) {
          if (mode === 'LIVE') {
            btn.classList.add('bg-emerald-500/20', 'text-emerald-300', 'border', 'border-emerald-500/50', 'shadow-sm');
          } else if (mode === 'VEHICLE') {
            btn.classList.add('bg-amber-500/20', 'text-amber-300', 'border', 'border-amber-500/50', 'shadow-sm');
          } else {
            btn.classList.add('bg-gray-800', 'text-white', 'shadow-sm');
          }
        } else {
          btn.classList.add('text-gray-400');
        }
      });

      vehicleBanner.classList.toggle('hidden', activeMode !== 'VEHICLE');
    }

    // ==================== RENDER: KATEGORIE ====================
    function renderCategoryChips() {
      categoryChips.innerHTML = '';
      CATEGORIES.forEach((cat) => {
        const isActive = cat === activeCategory;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.textContent = cat;
        btn.className = `shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold border transition active:scale-95 ${
          isActive
            ? 'bg-jeepYellow text-gray-950 border-jeepYellow shadow-sm'
            : 'bg-bgCard text-gray-300 border-gray-800 hover:border-gray-600'
        }`;
        btn.addEventListener('click', () => {
          activeCategory = cat;
          renderCategoryChips();
          renderFeatures();
        });
        categoryChips.appendChild(btn);
      });
    }

    // ==================== RENDER: LISTA FUNKCJI ====================
    function matchesSearchAndCategory(f) {
      const q = searchQuery.trim().toLowerCase();
      const matchCat = activeCategory === 'Wszystkie' || f.category === activeCategory;
      const matchQuery =
        !q ||
        f.titlePl.toLowerCase().includes(q) ||
        f.titleEvic.toLowerCase().includes(q) ||
        f.evicMenu.toLowerCase().includes(q) ||
        f.description.toLowerCase().includes(q) ||
        f.category.toLowerCase().includes(q) ||
        f.type.toLowerCase().includes(q);
      return matchCat && matchQuery;
    }

    function renderFeatures() {
      const baseFiltered = FEATURES.filter(matchesSearchAndCategory);
      const liveCount = baseFiltered.filter((f) => f.type === 'LIVE').length;
      const vehicleCount = baseFiltered.filter((f) => f.type === 'VEHICLE').length;

      countModeAll.textContent = baseFiltered.length;
      countModeLive.textContent = liveCount;
      countModeVehicle.textContent = vehicleCount;

      const filtered = baseFiltered.filter((f) => activeMode === 'ALL' || f.type === activeMode);

      headerCounter.innerHTML = `<span class="w-1.5 h-1.5 rounded-full ${
        activeMode === 'VEHICLE' ? 'bg-amber-400' : 'bg-emerald-400'
      }"></span>${filtered.length} ${
        filtered.length === 1 ? 'funkcja' : filtered.length < 5 ? 'funkcje' : 'funkcji'
      }`;

      featuresList.innerHTML = '';

      if (filtered.length === 0) {
        emptyState.classList.remove('hidden');
        return;
      }
      emptyState.classList.add('hidden');

      filtered.forEach((f) => {
        const isLive = f.type === 'LIVE';
        const badgeHtml = isLive
          ? `<span class="inline-flex items-center px-2 py-0.5 rounded-md text-[10px] font-extrabold tracking-wide bg-emerald-500/15 text-emerald-400 border border-emerald-500/40 shrink-0">LIVE</span>`
          : `<span class="inline-flex items-center px-2 py-0.5 rounded-md text-[10px] font-extrabold tracking-wide bg-amber-500/15 text-amber-400 border border-amber-500/40 shrink-0">VEHICLE</span>`;

        const card = document.createElement('article');
        card.className = 'p-4 rounded-2xl bg-bgCard border border-gray-800/90 hover:border-gray-700 transition';
        card.innerHTML = `
          <div class="flex items-start justify-between gap-2 mb-1.5">
            <div>
              <h3 class="text-[15px] font-bold text-white leading-snug">${f.titlePl}</h3>
              <p class="text-[11px] font-mono text-yellow-400/90 mt-0.5">
                <span class="text-gray-400">${f.evicMenu} →</span> ${f.titleEvic}
              </p>
            </div>
            ${badgeHtml}
          </div>
          <p class="text-xs text-gray-300 leading-relaxed mb-2.5">
            ${f.description}
          </p>
          <div class="pt-2.5 border-t border-gray-800/80 flex flex-wrap items-center justify-between gap-2">
            <span class="btn-pill ${isLive ? 'btn-pill-green' : 'btn-pill-yellow'} text-[10px] px-2 py-0.5">${f.steeringCombo}</span>
            ${f.options ? `<span class="text-[10px] font-semibold text-gray-400">${f.options}</span>` : ''}
          </div>
        `;
        featuresList.appendChild(card);
      });
    }

    // ==================== RENDER: MOJE SKRÓTY ====================
    function renderMappings() {
      const shortcuts = loadShortcuts();
      mappingContainer.innerHTML = '';
      mappingSummaryGrid.innerHTML = '';

      MAPPING_KEYS.forEach((key) => {
        const currentVal = shortcuts[key.id] || 'Brak';

        const card = document.createElement('div');
        card.className = 'p-4 rounded-2xl bg-bgCard border border-gray-800 flex flex-col gap-2.5';

        const optionsHtml = MAPPING_OPTIONS.map(
          (opt) => `<option value="${opt}" ${opt === currentVal ? 'selected' : ''}>${opt}</option>`
        ).join('');

        card.innerHTML = `
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2.5">
              <span class="btn-pill btn-pill-yellow text-sm px-3 py-1">${key.label}</span>
              <span class="text-xs text-gray-400 font-medium">${key.hint}</span>
            </div>
          </div>
          <select
            data-key="${key.id}"
            class="mapping-select w-full py-3 px-3.5 rounded-xl bg-bgBase border border-gray-700 text-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-jeepYellow focus:border-jeepYellow"
          >
            ${optionsHtml}
          </select>
        `;
        mappingContainer.appendChild(card);

        const summaryItem = document.createElement('div');
        summaryItem.className = `p-3 rounded-xl border ${
          currentVal !== 'Brak'
            ? 'bg-emerald-500/10 border-emerald-500/30'
            : 'bg-bgBase border-gray-800'
        }`;
        summaryItem.innerHTML = `
          <div class="text-[11px] font-extrabold text-jeepYellow mb-0.5">${key.label}</div>
          <div class="text-xs font-bold ${
            currentVal !== 'Brak' ? 'text-white' : 'text-gray-500'
          } truncate">${currentVal}</div>
        `;
        mappingSummaryGrid.appendChild(summaryItem);
      });

      document.querySelectorAll('.mapping-select').forEach((select) => {
        select.addEventListener('change', (e) => {
          const updated = loadShortcuts();
          updated[e.target.dataset.key] = e.target.value;
          saveShortcuts(updated);
          renderMappings();
          showToast('Zapisano skrót (v2)');
        });
      });
    }

    // ==================== EVENTY ====================
    modeButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        activeMode = btn.dataset.mode;
        updateModeButtonsUI();
        renderFeatures();
      });
    });

    searchInput.addEventListener('input', (e) => {
      searchQuery = e.target.value;
      clearSearchBtn.classList.toggle('hidden', !searchQuery);
      renderFeatures();
    });

    clearSearchBtn.addEventListener('click', () => {
      searchQuery = '';
      searchInput.value = '';
      clearSearchBtn.classList.add('hidden');
      searchInput.focus();
      renderFeatures();
    });

    resetMappingBtn.addEventListener('click', () => {
      saveShortcuts({
        RES: 'Brak',
        'SET+': 'Brak',
        'SET-': 'Brak',
        CANCEL: 'Brak',
      });
      renderMappings();
      showToast('Wyczyszczono wszystkie skróty');
    });

    presetOffroadBtn.addEventListener('click', () => {
      saveShortcuts({
        RES: 'RVC (Kamera cofania)',
        'SET+': 'SwayKill (Stabilizator)',
        'SET-': 'Winch Mode (Wyciągarka)',
        CANCEL: 'Front Cam (Kamera przednia)',
      });
      renderMappings();
      showToast('Załadowano preset Teren (Rubicon/Sport)');
    });

    // Nawigacja dolna
    const navTabs = document.querySelectorAll('.nav-tab');
    const tabPanels = document.querySelectorAll('.tab-panel');

    navTabs.forEach((tab) => {
      tab.addEventListener('click', () => {
        const targetId = tab.dataset.tab;
        tabPanels.forEach((panel) => {
          panel.classList.toggle('hidden', panel.id !== targetId);
        });
        navTabs.forEach((t) => {
          const isCurrent = t.dataset.tab === targetId;
          t.classList.toggle('text-jeepYellow', isCurrent);
          t.classList.toggle('text-gray-400', !isCurrent);
        });
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    });

    // ==================== INICJALIZACJA ====================
    updateModeButtonsUI();
    renderCategoryChips();
    renderFeatures();
    renderMappings();
  </script>
</body>
</html>
{
  "name": "Jeep JL Trail Guide – Tazer v2",
  "short_name": "Tazer JL",
  "description": "Terenowy niezbędnik skrótów i funkcji Z Automotive Tazer JL Mini z działaniem offline.",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#0f1115",
  "theme_color": "#eab308",
  "lang": "pl",
  "icons": [
    {
      "src": "./icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "./icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}   
// Zmień numer wersji (np. na v3), gdy zaktualizujesz aplikację,
// aby telefon automatycznie pobrał nowe pliki i usunął stare.
const CACHE_NAME = 'tazer-jl-guide-v2';

const ASSETS_TO_CACHE = [
  './',
  './index.html',
  './manifest.json',
  './jeep.jpg',
  './icon-192.png',
  './icon-512.png'
];

// 1. Instalacja — zapisanie plików do pamięci offline
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(ASSETS_TO_CACHE);
    }).then(() => self.skipWaiting())
  );
});

// 2. Aktywacja — usunięcie starych wersji cache
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) => {
      return Promise.all(
        keys
          .filter((key) => key !== CACHE_NAME)
          .map((key) => caches.delete(key))
      );
    }).then(() => self.clients.claim())
  );
});

// 3. Obsługa zapytań — najpierw z pamięci telefonu, potem z sieci
self.addEventListener('fetch', (event) => {
  // Obsługujemy tylko zapytania GET
  if (event.request.method !== 'GET') return;

  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      if (cachedResponse) {
        return cachedResponse;
      }
      return fetch(event.request).catch(() => {
        // Jeśli brak sieci i brak konkretnego zasobu, zwróć główną stronę
        if (event.request.mode === 'navigate') {
          return caches.match('./index.html');
        }
      });
    })
  );
});
<img width="997" height="1495" alt="jeep jpg" src="https://github.com/user-attachments/assets/f31b8c18-4052-45b1-b4fd-1326c3b8832f" />
