<!DOCTYPE html>
<html lang="id" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Racing Track Showdown — Undian PT. Nusantara Sakti Group (Honda)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            honda: {
              red: '#e40521',
              darkRed: '#b00419',
              gold: '#f5b82e',
            },
            carbon: {
              950: '#09090b',
              900: '#121215',
              800: '#1b1b20',
              700: '#27272e',
            }
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Rajdhani', 'Inter', 'sans-serif'],
          },
          boxShadow: {
            'glow-red': '0 0 28px rgba(228, 5, 33, 0.45)',
            'glow-gold': '0 0 24px rgba(245, 184, 46, 0.35)',
          }
        }
      }
    };
  </script>

  <style>
    body {
      background-color: #09090b;
      background-image:
        radial-gradient(circle at 15% 20%, rgba(228, 5, 33, 0.14) 0%, transparent 40%),
        radial-gradient(circle at 85% 80%, rgba(245, 184, 46, 0.08) 0%, transparent 45%),
        linear-gradient(rgba(255,255,255,0.025) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.025) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 42px 42px, 42px 42px;
      color: #f4f4f5;
      overflow-x: hidden;
    }

    .font-sport {
      font-family: 'Rajdhani', 'Inter', sans-serif;
      letter-spacing: 0.03em;
    }

    .view-panel {
      animation: fadeSlideIn 0.35s cubic-bezier(0.16, 1, 0.3, 1);
    }

    @keyframes fadeSlideIn {
      from { opacity: 0; transform: translateY(14px) scale(0.99); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 20px rgba(228, 5, 33, 0.45), 0 0 0 0 rgba(228, 5, 33, 0.35); }
      50% { box-shadow: 0 0 38px rgba(228, 5, 33, 0.75), 0 0 0 12px rgba(228, 5, 33, 0); }
    }
    .btn-mulai {
      animation: pulseGlow 2.4s infinite;
    }

    @keyframes floatBike {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .float-bike {
      animation: floatBike 5s ease-in-out infinite;
    }

    .track-asphalt {
      background:
        repeating-linear-gradient(
          90deg,
          rgba(255,255,255,0.04) 0px,
          rgba(255,255,255,0.04) 24px,
          transparent 24px,
          transparent 64px
        ),
        linear-gradient(180deg, #16161c 0%, #101015 100%);
    }

    .finish-line {
      background-image:
        linear-gradient(45deg, #f5b82e 25%, transparent 25%),
        linear-gradient(-45deg, #f5b82e 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #18181b 75%),
        linear-gradient(-45deg, transparent 75%, #18181b 75%);
      background-size: 12px 12px;
      background-position: 0 0, 0 6px, 6px -6px, -6px 0;
    }

    .toggle-checkbox:checked + .toggle-track {
      background-color: #e40521;
      border-color: #ff3b52;
      box-shadow: 0 0 16px rgba(228, 5, 33, 0.5);
    }
    .toggle-checkbox:checked + .toggle-track .toggle-thumb {
      transform: translateX(1.75rem);
    }

    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #121215; }
    ::-webkit-scrollbar-thumb { background: #33333b; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #e40521; }

    .racing-stripe {
      background: linear-gradient(115deg, transparent 0%, transparent 45%, rgba(228,5,33,0.16) 45%, rgba(228,5,33,0.16) 55%, transparent 55%, transparent 60%, rgba(245,184,46,0.1) 60%, rgba(245,184,46,0.1) 63%, transparent 63%);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col font-sans selection:bg-honda-red selection:text-white">

  <canvas id="confettiCanvas" class="fixed inset-0 pointer-events-none z-50 w-full h-full"></canvas>
  <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Modal Pengumuman Pemenang -->
  <div id="winnerModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-md p-4">
    <div class="w-full max-w-md rounded-3xl border border-honda-gold/40 bg-carbon-900 p-6 sm:p-8 text-center shadow-2xl relative overflow-hidden">
      <div class="absolute -top-20 left-1/2 -translate-x-1/2 w-60 h-60 bg-honda-red/25 rounded-full blur-3xl pointer-events-none"></div>
      <div class="relative z-10">
        <span class="inline-block px-3.5 py-1 rounded-full bg-honda-gold/15 border border-honda-gold/40 text-honda-gold text-xs font-bold uppercase tracking-widest mb-3">
          Juara Lintasan Grand Prize
        </span>
        <h3 class="font-sport font-bold text-3xl sm:text-4xl text-white uppercase">Pemenang Undian</h3>
        <div id="winnerNameDisplay" class="mt-4 py-4 px-5 rounded-2xl bg-gradient-to-r from-honda-red/20 via-carbon-800 to-honda-gold/20 border border-white/15 font-sport font-bold text-3xl sm:text-4xl text-honda-gold break-words">
          -
        </div>
        <p class="mt-3 text-sm text-zinc-300">
          Berhak atas Grand Prize <strong class="text-white">All New Honda CBR250RR</strong> dari <strong class="text-white">PT. Nusantara Sakti Group</strong>.
        </p>
        <div class="mt-6">
          <button onclick="closeWinnerModal()" class="w-full py-3 px-5 rounded-xl bg-honda-red hover:bg-red-500 text-white font-sport font-bold text-lg uppercase tracking-wider transition">
            Tutup & Lanjutkan
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- HEADER -->
  <header class="sticky top-0 z-40 border-b border-white/10 bg-carbon-950/85 backdrop-blur-xl">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-3">
      <button onclick="showUserView('hero')" class="flex items-center gap-3 sm:gap-4 text-left group focus:outline-none">
        <div class="flex items-center gap-2.5 bg-white/5 border border-white/10 rounded-xl px-2.5 py-1.5 sm:px-3 sm:py-2 group-hover:border-honda-red/50 transition">
          <svg class="h-7 sm:h-8 w-auto" viewBox="0 0 110 38" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo NSS">
            <path d="M4 34L12 4H24L27 20L32 4H42L34 34H22L19 18L14 34H4Z" fill="#E40521"/>
            <path d="M46 13C47.5 6.8 53.5 4 62 4H74L71.5 12H60.5C57.5 12 56 13.2 55.6 15C55.2 16.7 56.5 17.5 59.5 17.5H65.5C71.5 17.5 74.5 20.5 73 26.2C71.5 32 66.2 34 57.8 34H42.5L45 26H57.5C60.5 26 62 24.8 62.4 23C62.8 21.4 61.5 20.5 58.6 20.5H52.5C47 20.5 44.5 17.8 46 13Z" fill="#E40521"/>
            <path d="M77 13C78.5 6.8 84.5 4 93 4H106L103.5 12H91.5C88.5 12 87 13.2 86.6 15C86.2 16.7 87.5 17.5 90.5 17.5H96.5C102.5 17.5 105.5 20.5 104 26.2C102.5 32 97.2 34 88.8 34H73.5L76 26H88.5C91.5 26 93 24.8 93.4 23C93.8 21.4 92.5 20.5 89.6 20.5H83.5C78 20.5 75.5 17.8 77 13Z" fill="#E40521"/>
          </svg>
          <div class="h-6 w-px bg-white/20 hidden sm:block"></div>
          <svg class="h-6 sm:h-7 w-auto hidden sm:block" viewBox="0 0 64 42" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="Logo Honda Wing">
            <path d="M8 31L54 7C55.5 6.2 57 7.8 55.9 9.2L44 21L52 21.5L36 27L46 29.5L26 32L10 34C7.8 34.2 6.4 31.9 8 31Z" fill="#E40521"/>
            <path d="M13 26.5L47 6.5C48.2 5.8 46.8 4.2 45.2 4.8L11 19.5C9.5 20.1 10.5 27.9 13 26.5Z" fill="#FF2B43"/>
            <rect x="6" y="36" width="52" height="2.8" rx="1.4" fill="#E40521"/>
          </svg>
        </div>

        <div class="leading-tight">
          <p class="font-sport font-bold text-base sm:text-xl text-white tracking-wide">PT. NUSANTARA SAKTI GROUP</p>
          <p class="text-[10px] sm:text-xs font-medium text-zinc-400 uppercase tracking-widest">Dealer Resmi Sepeda Motor Honda</p>
        </div>
      </button>

      <div class="flex items-center gap-2 shrink-0">
        <div class="hidden sm:inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/5 border border-white/10 text-xs font-semibold text-zinc-300 uppercase tracking-wider">
          <span class="w-2 h-2 rounded-full bg-honda-red"></span>
          <span>Racing Showdown 2026</span>
        </div>
      </div>
    </div>
  </header>

  <main class="flex-1 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-10">

    <!-- 1. HERO VIEW (DIPERBAIKI DENGAN GAMBAR CBR250RR LOKAL) -->
    <section id="viewHero" class="view-panel">
      <div class="relative overflow-hidden rounded-3xl border border-white/10 bg-gradient-to-br from-carbon-900 via-carbon-950 to-black shadow-2xl racing-stripe p-6 sm:p-10 lg:p-12">
        <div class="absolute -top-24 -right-20 w-96 h-96 bg-honda-red/20 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute -bottom-24 -left-20 w-80 h-80 bg-honda-gold/10 rounded-full blur-3xl pointer-events-none"></div>

        <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-center">
          <!-- Kolom Kiri: Headline & CTA -->
          <div class="lg:col-span-6 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-honda-red/15 border border-honda-red/40 text-red-300 text-xs sm:text-sm font-semibold uppercase tracking-wider mb-5">
              <span class="w-2 h-2 rounded-full bg-honda-red animate-ping"></span>
              <span>Circuit Showdown — Program Undian 2026</span>
            </div>

            <h1 class="font-sport font-bold text-4xl sm:text-5xl lg:text-[58px] leading-[1.03] text-white uppercase">
              BELI MOTOR <span class="text-zinc-300">HARIAN,</span><br/>
              MENANGKAN <span class="text-transparent bg-clip-text bg-gradient-to-r from-honda-red via-red-400 to-honda-gold">CBR250RR IMPIAN</span>
            </h1>

            <p class="mt-4 text-sm sm:text-base text-zinc-300 max-w-xl mx-auto lg:mx-0 leading-relaxed">
              Undian balap lintasan <strong class="text-white">Racing Track Showdown</strong> dari <strong class="text-white">PT. Nusantara Sakti Group</strong> untuk <strong class="text-white">1.000+ peserta</strong>. Siapa yang akan melesat pertama ke garis finis?
            </p>

            <div class="mt-6 flex flex-wrap justify-center lg:justify-start gap-2.5 sm:gap-3 text-xs sm:text-sm">
              <div class="flex items-center gap-2 bg-white/5 border border-white/10 rounded-xl px-3.5 py-2">
                <span class="text-honda-gold">🏁</span>
                <span class="text-zinc-300">Lintasan: <strong class="text-white">8 Finalis</strong></span>
              </div>
              <div class="flex items-center gap-2 bg-white/5 border border-white/10 rounded-xl px-3.5 py-2">
                <span class="text-honda-red">🎟️</span>
                <span class="text-zinc-300">Peserta: <strong id="heroParticipantCount" class="text-white">0</strong></span>
              </div>
              <div class="flex items-center gap-2 bg-white/5 border border-white/10 rounded-xl px-3.5 py-2">
                <span class="text-emerald-400">🏆</span>
                <span class="text-zinc-300">Hadiah: <strong class="text-honda-gold">CBR250RR</strong></span>
              </div>
            </div>

            <div class="mt-8 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <button onclick="showUserView('track')" class="btn-mulai w-full sm:w-auto px-10 py-4 rounded-2xl bg-gradient-to-r from-honda-red to-red-600 hover:from-red-500 hover:to-honda-darkRed text-white font-sport font-bold text-2xl tracking-widest uppercase transition transform hover:scale-[1.03] active:scale-[0.98] flex items-center justify-center gap-3">
                <span>MULAI UNDIAN</span>
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                </svg>
              </button>
            </div>
          </div>

          <!-- Kolom Kanan: Showcase Foto Lokal CBR250RR -->
          <div class="lg:col-span-6">
            <div class="relative rounded-3xl border border-white/15 bg-black/90 p-4 sm:p-6 shadow-2xl overflow-hidden">
              <div class="absolute inset-0 bg-[radial-gradient(circle_at_60%_45%,rgba(228,5,33,0.22),transparent_62%)] pointer-events-none"></div>

              <div class="relative z-10 flex items-center justify-between gap-2 mb-2">
                <div>
                  <span class="text-[11px] font-bold uppercase tracking-widest text-honda-red">Grand Prize Utama</span>
                  <h2 class="font-sport font-bold text-2xl sm:text-3xl text-white uppercase leading-none mt-0.5">HONDA CBR250RR</h2>
                </div>
                <span class="px-3 py-1 rounded-full bg-honda-gold/15 border border-honda-gold/40 text-honda-gold text-[11px] font-bold uppercase tracking-wider">
                  Matte Navy • Red Frame
                </span>
              </div>

              <!-- Container Gambar Lokal + Fallback SVG Otomatis -->
              <div class="relative z-10 my-2 min-h-[230px] sm:min-h-[300px] flex items-center justify-center">
                <img
                  id="cbrHeroImage"
                  src="cbr250rr.jpg"
                  alt="All New Honda CBR250RR"
                  onload="onHeroImageLoaded()"
                  onerror="onHeroImageError()"
                  class="float-bike w-full max-h-[330px] object-contain drop-shadow-[0_18px_28px_rgba(0,0,0,0.9)] select-none"
                />

                <!-- SVG Cadangan jika file lokal belum ada / gagal dimuat -->
                <svg id="cbrFallbackSvg" viewBox="0 0 560 320" class="hidden float-bike w-full h-auto drop-shadow-[0_20px_30px_rgba(228,5,33,0.28)]" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <ellipse cx="285" cy="276" rx="220" ry="18" fill="#000000" fill-opacity="0.7"/>
                  <ellipse cx="285" cy="276" rx="140" ry="8" fill="#E40521" fill-opacity="0.22"/>
                  <g>
                    <circle cx="135" cy="212" r="62" fill="#0d0d10" stroke="#222228" stroke-width="14"/>
                    <circle cx="135" cy="212" r="46" stroke="#E40521" stroke-width="2.5" stroke-dasharray="60 12"/>
                    <circle cx="135" cy="212" r="36" fill="#17171c" stroke="#3f3f46" stroke-width="4"/>
                    <circle cx="135" cy="212" r="14" fill="#52525b"/>
                  </g>
                  <g>
                    <circle cx="428" cy="214" r="60" fill="#0d0d10" stroke="#222228" stroke-width="13"/>
                    <circle cx="428" cy="214" r="45" stroke="#E40521" stroke-width="2.5" stroke-dasharray="58 12"/>
                    <circle cx="428" cy="214" r="28" fill="#1f1f26" stroke="#a1a1aa" stroke-width="5" stroke-dasharray="14 4"/>
                    <circle cx="428" cy="214" r="11" fill="#71717a"/>
                  </g>
                  <path d="M380 94L426 212" stroke="#D4AF37" stroke-width="11" stroke-linecap="round"/>
                  <path d="M225 148L298 118L285 186L238 196Z" stroke="#E40521" stroke-width="9" stroke-linejoin="round"/>
                  <path d="M228 114C254 80 318 72 356 104L394 114L448 134L416 154L380 156L348 228L286 226L278 166Z" fill="#1d222e" stroke="#475569" stroke-width="2"/>
                  <path d="M312 108L418 136L398 148L302 122Z" fill="#E40521"/>
                  <text x="328" y="138" fill="#ffffff" font-family="Rajdhani, sans-serif" font-weight="700" font-size="13" font-style="italic">CBR250RR</text>
                </svg>
              </div>

              <div class="relative z-10 flex flex-wrap items-center justify-between gap-2 pt-3 border-t border-white/10 text-xs text-zinc-400">
                <span>Sumber gambar lokal: <code id="heroImgPathLabel" class="text-zinc-200">cbr250rr.jpg</code></span>
                <span class="text-emerald-400 font-semibold">● Siap Tampil di Layar Event</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. RACING TRACK SHOWDOWN VIEW -->
    <section id="viewTrack" class="view-panel hidden">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
        <div>
          <button onclick="showUserView('hero')" class="inline-flex items-center gap-2 text-sm text-zinc-400 hover:text-white mb-2 transition">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10 19l-7-7m0 0l7-7m-7 7h18"/>
            </svg>
            <span>Kembali ke Beranda</span>
          </button>
          <h2 class="font-sport font-bold text-3xl sm:text-4xl text-white uppercase tracking-wide">
            Racing Track Showdown — <span class="text-honda-red">PT. Nusantara Sakti Group</span>
          </h2>
          <p class="text-sm text-zinc-400">8 kontestan terbaik melesat menuju garis finis memperebutkan <span class="text-honda-gold font-semibold">Honda CBR250RR</span>.</p>
        </div>

        <div class="flex flex-wrap items-center gap-2.5 self-start sm:self-center">
          <button onclick="shuffleContenders()" id="btnShuffleContenders" class="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/15 border border-white/15 text-xs sm:text-sm font-semibold text-zinc-200 transition">
            Acak 8 Finalis
          </button>
          <div class="flex items-center gap-2 bg-carbon-900 border border-white/10 rounded-xl px-4 py-2.5">
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
            <span class="text-xs sm:text-sm font-medium text-zinc-300">Peserta: <strong id="trackParticipantCount" class="text-white">0</strong></span>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        <div class="lg:col-span-8 space-y-4">
          <div class="rounded-3xl border border-white/10 bg-carbon-900/95 p-4 sm:p-6 shadow-2xl">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
              <div class="flex items-center gap-2">
                <span class="px-2.5 py-1 rounded-md bg-honda-red/20 border border-honda-red/40 text-red-300 text-xs font-bold uppercase">Live Track</span>
                <span id="raceStatusLabel" class="font-sport font-bold text-lg text-honda-gold uppercase">Siap Start</span>
              </div>
              <span id="raceLeaderLabel" class="text-xs sm:text-sm text-zinc-300 font-medium">Pemimpin: -</span>
            </div>

            <div id="raceLanesContainer" class="space-y-2.5"></div>

            <div class="mt-6 flex flex-col sm:flex-row items-center gap-3">
              <button id="btnStartRace" onclick="startRace()" class="w-full py-4 px-8 rounded-2xl bg-gradient-to-r from-honda-red to-red-600 hover:from-red-500 hover:to-honda-darkRed text-white font-sport font-bold text-2xl tracking-widest uppercase shadow-glow-red transition transform hover:scale-[1.01] active:scale-[0.99] disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-3">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                </svg>
                <span>MULAI UNDIAN BALAP</span>
              </button>
            </div>
          </div>
        </div>

        <div class="lg:col-span-4 space-y-6">
          <div class="rounded-2xl border border-white/10 bg-carbon-900/90 p-5 shadow-xl">
            <div class="flex items-center justify-between gap-2 mb-3">
              <h3 class="font-sport font-bold text-xl text-white uppercase tracking-wide flex items-center gap-2">
                <span class="w-2 h-5 bg-honda-red rounded-full"></span>
                Daftar Peserta (A–Z)
              </h3>
              <span id="userPageInfo" class="text-[11px] text-zinc-400 font-medium"></span>
            </div>

            <input
              type="search"
              id="userSearchInput"
              oninput="userPage = 1; renderUserParticipantList()"
              placeholder="Cari nama peserta..."
              class="w-full mb-3 rounded-xl bg-carbon-950 border border-white/10 px-3.5 py-2 text-xs sm:text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-honda-red transition"
            />

            <div id="userParticipantList" class="space-y-1.5 max-h-60 overflow-y-auto pr-1"></div>

            <div id="userPaginationBar" class="mt-3 pt-2.5 border-t border-white/10 flex items-center justify-between text-xs text-zinc-400"></div>
          </div>

          <div class="rounded-2xl border border-white/10 bg-carbon-900/90 p-5 shadow-xl">
            <h3 class="font-sport font-bold text-xl text-white uppercase tracking-wide flex items-center gap-2 mb-3">
              <span class="w-2 h-5 bg-honda-gold rounded-full"></span>
              Riwayat Juara
            </h3>
            <div id="userWinnerHistory" class="space-y-2 max-h-48 overflow-y-auto pr-1"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. ADMIN VIEW (#admin) -->
    <section id="viewAdmin" class="view-panel hidden">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
        <div>
          <div class="flex flex-wrap items-center gap-2 mb-2">
            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md bg-honda-gold/15 border border-honda-gold/30 text-honda-gold text-xs font-bold uppercase tracking-wider">
              Panel Kontrol Khusus
            </span>
            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md bg-emerald-500/15 border border-emerald-500/30 text-emerald-400 text-xs font-semibold">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              <span>Sinkron Aktif (Lokal & Tab)</span>
            </span>
          </div>
          <h2 class="font-sport font-bold text-3xl sm:text-4xl text-white uppercase">
            Dashboard <span class="text-honda-red">Admin Undian</span>
          </h2>
          <p class="text-sm text-zinc-400">Daftar terurut abjad (A–Z) otomatis & dioptimalkan untuk 1.000+ peserta.</p>
        </div>

        <button onclick="openUserTab()" class="px-5 py-3 rounded-xl bg-white/10 hover:bg-white/15 border border-white/15 text-white text-sm font-semibold transition flex items-center gap-2 self-start sm:self-center">
          <span>Buka Layar User (Tab Baru)</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
          </svg>
        </button>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-6 space-y-6">
          <div class="rounded-2xl border border-white/10 bg-carbon-900 p-6 shadow-xl relative overflow-hidden">
            <div class="absolute top-0 right-0 w-36 h-36 bg-honda-red/10 rounded-full blur-2xl pointer-events-none"></div>

            <div class="relative z-10">
              <div class="flex items-start justify-between gap-4 mb-5">
                <div>
                  <h3 class="font-sport font-bold text-2xl text-white uppercase">Pengaturan Pemenang</h3>
                  <p class="text-sm text-zinc-400 mt-1">Atur apakah balapan berjalan acak atau pemenang pilihan melesat ke garis finis.</p>
                </div>
                <span id="adminForceBadge" class="px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-zinc-800 text-zinc-400 border border-white/10 shrink-0">
                  OFF (ACAK)
                </span>
              </div>

              <label class="flex items-center justify-between gap-4 p-4 rounded-xl bg-carbon-800/90 border border-white/10 cursor-pointer hover:border-honda-red/40 transition">
                <div>
                  <p class="font-semibold text-white text-base">Aktifkan Pemenang Pilihan</p>
                  <p class="text-xs text-zinc-400 mt-0.5">ON = Pemenang pilihan masuk lintasan & menang | OFF = Acak murni</p>
                </div>
                <div class="relative inline-flex items-center shrink-0">
                  <input type="checkbox" id="toggleForceWinner" class="sr-only toggle-checkbox" onchange="onToggleForceChange()" />
                  <div class="toggle-track w-14 h-7 bg-zinc-700 border border-zinc-600 rounded-full transition-all duration-200 flex items-center px-1">
                    <div class="toggle-thumb w-5 h-5 bg-white rounded-full shadow-md transition-transform duration-200"></div>
                  </div>
                </div>
              </label>

              <div id="forceWinnerSelectBox" class="mt-5 transition-opacity duration-200 opacity-50 pointer-events-none space-y-4">
                <div>
                  <div class="flex items-center justify-between gap-2 mb-2">
                    <label for="selectForcedWinner" class="block text-sm font-semibold text-zinc-200">
                      Pilih Pemenang Berikutnya:
                    </label>
                    <span id="forcedSearchCount" class="text-[11px] text-zinc-400"></span>
                  </div>

                  <div class="relative mb-2">
                    <input
                      type="search"
                      id="searchForcedWinner"
                      oninput="renderForcedWinnerOptions()"
                      placeholder="Ketik nama untuk mencari & memilih pemenang..."
                      class="w-full rounded-xl bg-carbon-950 border border-white/15 pl-3.5 pr-9 py-2.5 text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-honda-red transition"
                    />
                    <button
                      type="button"
                      onclick="clearForcedWinnerSearch()"
                      title="Bersihkan pencarian"
                      class="absolute right-2.5 top-1/2 -translate-y-1/2 text-xs text-zinc-400 hover:text-white px-1.5 py-0.5"
                    >
                      ✕
                    </button>
                  </div>

                  <select id="selectForcedWinner" onchange="saveAdminSettings()" class="w-full rounded-xl bg-carbon-950 border border-white/15 px-4 py-3 text-white focus:outline-none focus:border-honda-red transition"></select>
                </div>

                <label class="flex items-start gap-3 p-3.5 rounded-xl bg-carbon-950/70 border border-white/10 cursor-pointer hover:border-honda-gold/40 transition">
                  <input type="checkbox" id="checkboxAutoOff" onchange="onAutoOffChange()" class="mt-0.5 w-4 h-4 accent-honda-red rounded cursor-pointer" />
                  <div>
                    <p class="text-sm font-semibold text-zinc-100">Otomatis matikan setelah 1x balapan</p>
                    <p class="text-xs text-zinc-400 mt-0.5">Setelah pemenang pilihan keluar, toggle otomatis kembali ke <strong>OFF (Acak)</strong>.</p>
                  </div>
                </label>
              </div>
            </div>
          </div>

          <div class="rounded-2xl border border-white/10 bg-carbon-900 p-6 shadow-xl">
            <h3 class="font-sport font-bold text-xl text-white uppercase mb-1">Import Massal Peserta</h3>
            <p class="text-xs text-zinc-400 mb-3">Tempel banyak nama sekaligus (1 nama per baris atau dipisah koma). Otomatis diurutkan A–Z.</p>
            <textarea
              id="bulkParticipantsInput"
              rows="4"
              placeholder="Contoh:&#10;Andi Wijaya&#10;Budi Santoso&#10;Citra Lestari"
              class="w-full rounded-xl bg-carbon-950 border border-white/15 p-3 text-xs text-white placeholder-zinc-500 focus:outline-none focus:border-honda-red transition mb-3"
            ></textarea>
            <div class="flex flex-wrap gap-2">
              <button onclick="importBulkParticipants(false)" class="px-4 py-2 rounded-xl bg-honda-red hover:bg-red-500 text-white text-xs font-semibold transition">
                Tambah ke Daftar
              </button>
              <button onclick="importBulkParticipants(true)" class="px-4 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-zinc-200 text-xs font-semibold transition">
                Ganti Seluruh Daftar
              </button>
            </div>
          </div>

          <div class="rounded-2xl border border-white/10 bg-carbon-900 p-6 shadow-xl">
            <div class="flex items-center justify-between mb-4">
              <h3 class="font-sport font-bold text-xl text-white uppercase">Riwayat Juara</h3>
              <button onclick="resetWinnerHistory()" class="px-3 py-1.5 rounded-lg bg-red-500/15 hover:bg-red-500/25 border border-red-500/30 text-red-400 text-xs font-semibold transition">
                Hapus Riwayat
              </button>
            </div>
            <div id="adminWinnerHistory" class="space-y-2 max-h-56 overflow-y-auto pr-1"></div>
          </div>
        </div>

        <div class="lg:col-span-6">
          <div class="rounded-2xl border border-white/10 bg-carbon-900 p-6 shadow-xl h-full flex flex-col">
            <div class="flex items-center justify-between mb-4">
              <div>
                <h3 class="font-sport font-bold text-2xl text-white uppercase">Manajemen Peserta</h3>
                <p class="text-xs text-zinc-400">Menampilkan 50 data per halaman agar tetap ringan.</p>
              </div>
              <span id="adminParticipantCount" class="px-3 py-1 rounded-full bg-honda-red/15 border border-honda-red/30 text-red-400 text-xs font-bold">
                0 Peserta
              </span>
            </div>

            <form onsubmit="addParticipant(event)" class="flex flex-col sm:flex-row gap-2.5 mb-4">
              <input
                type="text"
                id="inputParticipantName"
                placeholder="Masukkan nama peserta baru..."
                maxlength="60"
                class="flex-1 rounded-xl bg-carbon-950 border border-white/15 px-4 py-3 text-white placeholder-zinc-500 focus:outline-none focus:border-honda-red transition text-sm"
                required
              />
              <button type="submit" class="px-5 py-3 rounded-xl bg-honda-red hover:bg-red-500 text-white font-semibold text-sm transition shrink-0 flex items-center justify-center gap-1.5">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/>
                </svg>
                <span>Tambah</span>
              </button>
            </form>

            <input
              type="search"
              id="adminSearchInput"
              oninput="adminPage = 1; renderAdminParticipantList()"
              placeholder="Cari nama peserta di admin..."
              class="w-full mb-3 rounded-xl bg-carbon-950 border border-white/10 px-3.5 py-2 text-xs sm:text-sm text-white placeholder-zinc-500 focus:outline-none focus:border-honda-red transition"
            />

            <div id="adminParticipantList" class="space-y-1.5 overflow-y-auto max-h-96 pr-1 flex-1"></div>

            <div id="adminPaginationBar" class="mt-3 pt-2.5 border-t border-white/10 flex items-center justify-between text-xs text-zinc-400"></div>

            <div class="mt-3 pt-3 border-t border-white/10 flex items-center justify-between text-xs text-zinc-500">
              <span>Sinkron otomatis antar-tab.</span>
              <button onclick="restoreDefaultParticipants()" class="text-zinc-400 hover:text-white underline transition">Reset Default</button>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <script>
    // Ubah path ini jika gambar lokal disimpan di subfolder, misalnya: 'assets/cbr250rr.jpg'
    const CBR250RR_IMAGE_SRC = 'cbr250rr.jpg';

    const STORAGE_KEY = 'nss_honda_undian_race_v1_az';
    const CHANNEL_NAME = 'nss_honda_undian_race_channel_az';
    const PAGE_SIZE = 50;
    const LANE_COUNT = 8;

    function initHeroImage() {
      const img = document.getElementById('cbrHeroImage');
      const label = document.getElementById('heroImgPathLabel');
      if (label) label.textContent = CBR250RR_IMAGE_SRC;
      if (img) img.src = CBR250RR_IMAGE_SRC;
    }

    function onHeroImageLoaded() {
      const img = document.getElementById('cbrHeroImage');
      const fallback = document.getElementById('cbrFallbackSvg');
      if (img) img.classList.remove('hidden');
      if (fallback) fallback.classList.add('hidden');
    }

    function onHeroImageError() {
      const img = document.getElementById('cbrHeroImage');
      const fallback = document.getElementById('cbrFallbackSvg');
      if (img) img.classList.add('hidden');
      if (fallback) fallback.classList.remove('hidden');
    }

    function sortAlphabetically(list) {
      return [...list].sort((a, b) =>
        String(a).trim().localeCompare(String(b).trim(), 'id', { sensitivity: 'base' })
      );
    }

    const RAW_PARTICIPANTS = [
      'FRENDY NUR FITRIYATNO','PARTINI','EDY PRASETYA','NATASYA LAILATURROHMAH','SUTIYAH','SUWADI',
      'ZAENAL MUSTOFA','HELMI FAWWAZ AYYASY','NURUL FATIMAH','SARJIMIN','MURSIDAH','JIDDAN LUKITO ADI',
      'SRI SUMARNI','DAMUKTI BAGAS EKA FERDIANSYAH','DIKI INDRA KURNIAWAN','HANDOKO','MARSONO',
      'RIJAL ASNGADI','DENA SAPUTRA','AHMAD TAUFIQURRAHMAN','SUHANA','HANANTO','SUSTIYAH',
      'KAYLA KURNIA TIOFANI','DIMAS MUHAMMAD ISWANTO','AIS NUR HALIMAH','AGUS HARIYANTO','HARTINI',
      'WINARSIH','PUTRI MEGAWATI ARDITA','DWI SRI WULAN','GUNTORO','DAMAR WIRALAKSONO',
      'ANANDA EKA AGUSTA','DIAN PRIHASTUTI RATNANINGRUM','IMAM SURYONO','PONIJO','DALEM DOLADI',
      'ABIHIMA FALAH ASTANA','RUSLANTO','DESTY ARTANTI','TRIANA UTAMI','IDO FERDIAN SAPUTRA',
      'ARTIKA ADINDA PUTRI','SUSY WIJAYANTI','GUSTI BUDIATI, SE','SALSABILA PUTRI RENATA',
      'URIP SUMARYANTO','DEWI KRISMANTARI','AGUS HERIYANTO','SUHERMANTO','ARIF EKA NUGROHO',
      'MUHAMMAD ULIN NUHA','BAHAQ ANSHORI','SUPRAYOGI DARMAWAN','WILI','ARDRIANUS DESSILOMBA',
      'ADELIA PUTRI NAPASHA','DANDI NOFRIYANTO','KAYLA CITRA KUSUMA DEWI','VURI AGUSTINA',
      'HERY HARTANTO','ARIYANTO WIBOWO','SALWA FARAIN','JONI SISWANTO','IVAN NUGROHO',
      'Y GEORGE HARRY SANTOSO','CAHYO PUTUT PURNAWAN','YAYAN NUGRAHA','EDI PRAYITNO','NURUL ALFIYATI',
      'AHMAD SOCHIF','LILIS KURNIA','FRANCISKUS UNTUNG KURNIAWAN','DAVID VIERRYAN SURSYACH',
      'CALANDRA AQIL SAMBEGA','NORMA SUSANTO','RIKA YULIANA','SISKA GITA MESIANTI','DWI WAHYUNI',
      'ANJAR TEGUH WIDODO','NAFIATUL ROHMAH','KRISTIN ENDRA DEWI','NANDA RAFEL APRILIUS YUNARISA',
      'ANISSA IBNA TSANI','FIFIYANA FITRIYANTIKA','FARAH RAMADHANI SYAH PUTRI','ROHMAT SALIM',
      'JUWOTO','SIWI SUDARSONO','BAMBANG NUGROHO','E.NANIK PUDYASTUTI','TRISTIAWAN ARI NUGROHO',
      'AJI NUGROHO','FREDDY ROOSANDY','PRANTIYA','SRI RAHAYU','SUKINI','JOKO MARTONO',
      'GATOT WIBISONO','TRI WIBOWOYONO','SURIPTO','FISTI LAILI SAFIA','GALIH ARYO WICAKSONO',
      'BAGAS ADI SAPUTRO','DESTIANA DWIRAHMADANI','PARWATI','INDAH PRASTIWI','EDY NURHIDAYAT',
      'CHRISTIANA SULASTRI','IMELDA TASYA PRABANDANI','WINDA ARISTA','NIKEN PARAMITHA MEIRANI',
      'MUSTIKA MULIA','SUGIHARNO','SITI MUSLICHATUL MASRIFAH','INDAH PRISMADIAN','ZIDANE RIDWAN SOLIKHIN',
      'RIDHO BAGUS BAGASKARA','SHOLIKHAH NUR HIDAYAH','ANGGER APRILIANTO','SUHARNO L.S.','MARIYAMURTI',
      'RISMA ANISA RAMADHANI','SATRIO WIBOWO','PUJI ASTUTI','ANITA MURTI HAYUNINGTYAS',
      'EMILIANA BUDI SETYAWATI','PUTRA AJI MAULANA','YANTI RUMAYANTI','IKHWANA FADIL AKBAR',
      'LENI MARLINA','REVA VIVIAN PUTRI ALYA','SUSIYATI WAHYUNINGSIH','FAJAR NUR  SEPTI UTAMI',
      'HARNO','SUKEMI','DENI SAPUTRA','AMRON HIDAYATULLOH','EKA APRIYANI','RISKA YUANITA',
      'JUANDA','FRENZA SHEVA NUGRAHA','TRIMAN','RISKI NUR ANISA','M.MUFID','DADANG BUDI PRAMUDIANTO',
      'WALNO','RIBBY SASKIA MECCA','UNTORO','SIFA AULIA AGUSTIN','ANANDHITHA IBNU SIENA',
      'WIJI ASTUTI PRASETYANINGSIH','SRI FATONAH','ZUMROTUS SA ADAH','MULYONO','SATRIA BINTANG SABILILLAH',
      'NONDA ANUGRAH FAJAR','ROMIYANTO','RINJUWATI','HERNI SUKRISTANTI','AZZAHWA ADYA PRATIWI',
      'TRI WIDYANINGSIH','FERDI KURNIAWAN HARTANTO','RIYANTO','HERI KUSWANTO','YOSY MULYASARI JUNI LIAWATI',
      'SITI KOMARIYAH','TRI RAHAYU SETIYASIH','RAHMAD NURHADI','MUH. AKMAL ISNIN ISHOM',
      'ANTON LUKMANA DWIYANTO','DANANG PRASETYO','TUKINI','YENNI CAHYA TRI SAPTIKA','HENDIYANTO',
      'RIZMA NUR KHASANAH','BASUKI','ANDRI LESMANA','AURORA PRADAVI','SHALEHUDDIN IBNU HAMID',
      'NGATIYEM','RASIMIN','MUHYIDIN','SULASTRI','MUHAMMAD LUTHFI MUHYIDDIN YUSUF',
      'REDHITA AGUS PURNOMO','MUKAHAR','BELA AYU KARTIKA','NUKI YAUMIL BARID','YULIANTI',
      'SONY ARDIYANTO','AHMAT DWI HERMANSYAH','SUPRIYANTI','DWI RAMADANI','NINA YULI ASTUTI',
      'ZAINUL ABIDIN','VERRY JOHAN','ROHMAN SODIK, SE','DEDDY DWI MAHENDRA','LASDI','NURUL HIDAYANTI',
      'ARIF HARDIYANTO','AMAR FUAH','ABRIYANTO','SUNCOKO','MELIN PUJI ASTUTI','BINTANG NUR IKHSAN MUJTAHIDIN',
      'AJI GUNAWAN','FRISCA NOVIE ELIZABETH ELEEUW','AHMAD SUSANTO','IKA NURMA SARI PUJIASTUTI',
      'EKO WAHYONO','ARBIHAN','MEUTYA EKA ANUGRAHENI','DWI KUSNAINI','NILA VISI SULISTYANI, S.HUT',
      'HERY SETYAWAN','ANI ZULAIKAH','TUKINO','NOOR ZANNAH, SE','SUKARJO','ANGGITYA EKA SARI',
      'MULYONO','HANIIFAH HANA FAUZIYAH','NANANG AMAT SAKUR','WINDA SULIS SETIORINI','IMAM BUDI SANTOSO',
      'MARYOTO','MAYA LATIFAH','LUMIYATI','ARDI WIYATNO','DANI ARMANTO','MAYA ANGGRAINI',
      'SUGIYANA','PENI SUSANTYO WIDODO','DISSA MAHARANI','RIZKY ARIPRISTYANI','TRI YUNI SETYOWATI',
      'SUGENG PRIHATINA','YULI HARYANTO','PARNI LESTARI','ENDANG TONARI','IMAM MUTTAQIN',
      'ADITYA RIZKY','ROMARIO','JANUAR PANDU ALIF ARDIANSYAH','ANI PRAWATI','TRI MARYATI',
      'SUYATI','MARGANA','GUNAWAN ROSSENO','DHIMAS ARDHI SATRIATAMA','KRISNA BAYU KUNCARA',
      'GURUH BAGAS PRIHANTORO','ROBERTUS KRISTIANTO WICAKSONO','SUMARSIH','MUHAMAD ZAENAL',
      'BRAMASTA VAREL SAPUTRA','SAIB','DESI UTAMI PUTRI','YUNI YULI ASTUTI','EDHI MARYANTO',
      'KUKUH PRIYANTONO','BESTIANA PUJI LESTARI','ANANDHITHA IBNU SIENA','ACHMAD MUSLIH',
      'ADELIA TAMIMI NUGRAINI','DAFFA RAFIF MUZAKKI','AMANDA LESTARI APRILIA','SRI MULYONO',
      'DEVIRA APRILIANA ANDRIAN','BAMBANG SARWONO','SARTONO','HALA AIS RONAZOLE','ATMA PUNGKUR SETYAWAN',
      'NABILAH DZAKIYYAH','ADELIA AMANDA PUTRI','IFNU MAULANA JAMALI','TUTI ARNINGSIH','JOHAN ROBIYANTO',
      'ARIF INDARTO','RENDRA ADI  PUTRA','WINARKO','AMAROH RUDIYANTO','MAD SALIM','ASHYFA INTAN NUGRAHENY',
      'TUYANTO','SYAH ISKANDAR MUHAMMAD','WIJI SUPARDAL','SUSILO','RA DIAH AYU PAWESTRI, A.MD',
      'MUHAMMAD ASRONI','FATIMAH ROHMIATUN','REZA DWI PANGESTU','ANTOK SUSANTO','PRASETIAWAN',
      'ADI PRATAMA','WINARTI','SITI MUNAWAROH','IMAM MUNANDAR','WARJUTI','MILA YUNIAR',
      'HERU AJI SANTOSO','SUGIYONO','IMAM ARIFIN','YUYUN ARIANA','SUGIYONO','WASIDI','SUGIMAN',
      'NOVIATRI PURNANINGSIH','PUPUT ADE LIA','HOKO ERY NURHANAFI','NINDYARUM HERNANTO','ROCHMAT DIANTO',
      'TITIS ARIYANINGSIH','KHOERUNUDIN','SAJILAH','SUNARTO','SLAMET','AHMAD ZACKY FITRISA',
      'MAHARDIKA YULI TRISTIYANTO','HARNI','HARTONO','DIMAS PRATAMA','AMIRUL CHIKMAH','SITI WASILAH',
      'EVELYN IVIRA NATALI','NUR AZIZAH','KURNIAWAN','NURHAYATI','SUNARYO','SUSANTI','LAILATUZZAHRA',
      'ANISA PUTRI','ILHAM CHUSNUL ANWAR','LINA BELA ULHAQ','MOCH SAMSUL ARIFIN','MOHAMMAD ARYO BIMO',
      'PUTRI AYU WULANDARI','MUJIYONO','IQBAL YUSUF YUDHAWAN SASTRA NEGARA','RAIHAN DIAZ AHMAD',
      'NUR CHASANAH','SOEGENG SUBAGIO','SRI RENI','ZENI ERNA WATI','PUPUT WULANDARI','SRI MARYATI',
      'SALMA ARIF RIYANTI','TRI SULISTIAWAN','SLAMET RAJIMAN','ANNA MARIASTUTI','RATNA TANJUNG SARI',
      'WAKITO','MIA SAFITRI','AGUSTINUS HENDRIK PESULIMA','SAMIJAN','AZKA IQBAL ULUWI','REFAEL SETIAWAN',
      'TRI HESTININGSIH','RENDY IRAWAN','PRIANI','SEPTIAN RENDI SAPUTRA','IVAN YUDHA PRASETHYO',
      'ETIK NURWANDARI','BAYU DWI SUSETYO','MUHAMAD FRENDI KURNIA','SARYONO','MUHAMMAD CHAIRIYANTO',
      'GUNADI','RIFAN NUR FIRMANSYAH','ANDI SETYAWAN','YUNI DWI ASTUTI','SUMARNI','RINI DWI ASTUTI, S.PD',
      'MUHAMMAD DAHLAN','WAHADI NURCAHYO','FAJAR','RIMBAYANA','SITI AMINAH','BAGUS REZA PAHLAWAN',
      'ARUMTYAS FEBRU DHINIHARI','M. TARKIM','WUHYUNI','YOHANES BAPTISTA TRI YUNIANTARA','ARINI RISKA PUTRI',
      'DANUR UMBARA','RUBINGAN','AZKA MU\'THI ROKHMAN','SUPRAMONO','GIGIH KURNIAWAN','JIYANTO',
      'ADINDA NAILA AZIZAH','RIZKI AMBAR SASANTI, S.PSI','SEMIYATUN','SULASTRI','BUDI SUPRIYATI',
      'ACHMAD ABDUL HONI','TIEFANI NADYA PUTRI','EGASANI SAPUTRA','SUMARTONO','ENDANG WAHYUNI',
      'THERVINA YENNI TRI KUSUMA','HERONIMUS WISNU ANGGITA SDYO SULAKSONO','MUSTAKIM','IZZUDIN',
      'SUPARNO','FERA INDRIANI','GATOT SUGIARTO','JUNIARTI HAGNISARI','LAKSONO BUDI WIBOWO',
      'WAHYU AJI','JARWANTO','TUMIJAH','IMROATUT TOYIBAH','ROHANA KUNTARI','IRMA KURNIA FITRIANA',
      'WARIS','AKBAR RIZKI SAPUTRO','MERI TRI ASTUTI','RAHMAD WAHYUDI','BUDI SANTOSO','CLARETTA DEWI PUSPITA',
      'ROKHIM ANDRI WINARTO','TUKINI','SUKARDI','LELA SEPTYANA','RAFIF ADI APRIANSA','ENDRA SATYA NUGRAHA',
      'JOKO PRIYANTO','SALMA AZHARINE RAMADHANI SUGESTI','PRIYAGUNG LAKSONO','MUSYAROH BUNDAN LESTARI',
      'SAFIIN','INTAN JANUAR CAHYA SAPUTRI','LAZIM','ISMUNARDI','SITI ARDIYAH','ELIYA FAHRISA',
      'DEVITA NUGRAWATI','SUPARYANTO','KHANIF ROMADHON','UNTUNG TRI SULISTYANTO','SUTOYO',
      'SUGENG KRISMANTO','CHRISTI TJAHJA RAHUTAMI','INDRI ADRENIA RAHCMADHANI','SANTA LESTARI',
      'MULIA RAHMAD IBRAHIM','ANNISA DHAMAYANTI','AL FATAH RIZKI MINALLOH','INDRI ASTUTI','LAKSONO BUDI WIBOWO',
      'MUBARIZATUN NAZHIFAH','ADITYA PUTRA TAMA','ANDI HERMANTO','TUGIYONO','SEPTIANINGSIH',
      'NOER SARI INDAH','GANDHI CAHYA SAPUTRA','HERI SETIYAWAN','IMANUEL KORNELIS BILI LALO',
      'SAODAH','FERA WAHYUNINGTYAS','RINI','LINDA WULANDARI','DANI SETIAWAN','SUDIYONO',
      'MOCHAMAD EKO PRASETYO','HELLYANTO WAHYU WIDYO PUTRO','CHOIRUN','SATIJO','EHWAN ADI HANDOKO',
      'KURNIAWAN','MEILLA SEVTIN CAHYANING AYU','MUHAMMAD ARIFIANDITO RAHMADANI','VRENDI RAHAJI',
      'DEA DWIHANDAYANI','MUHAMMAD ANWARI','IKA APRILINDA SUSANTI','KUSWATUN BARIROH','SRI AYU WIDYANINGRUM',
      'MUHAMAD DICKY DARMAWAN','DIDIN PRAMANA PUTRA','EKO DWI YOGO','JOKO PRASETIYO','PONIRAN',
      'YUDHA SULEKSADE PRATAMA','DALONO','ALOYSIUS GONZAGA KAKA ARDIAN PRADANA','AGATA LIVI FUJIARTI',
      'JUMIYARTI','BUSRO','TOYIP SULISTYO','HERU SEPTIARTA','HARIYANTO','SUPRIYANTO','ASRIFATUN NAJAH',
      'HAMID ROSID NURHIDAYAT','FIKA NUR HIDAYAH','TRI WAHYUDI','ELVINA RAHMADANI','ADITYA MAULANA PUTRA',
      'MARTINUS RENGIL','IVONE','SUKO SETYAWAN','ENOH HARTONO','PUJIONO','ELISA CITYA RUSMAYA',
      'INDRA GURU YUWONO','FIRMANSYAH AMBAR GAUTAMA, S.E','MUHAMMAD RAMADHAN','HARTANTO','SUPARTINAH',
      'BINA SETIAWAN, ST','PUNANG RIZKI ANTORO','SUGITO','RISMA MEILINA','JEMARI','SUROSO','SUHENDRO',
      'SUGIYONO','FENI DWI HASTUTI','BEKTI AGUNG NUGROHO','FAHRUDIN','FURY DIAN ANGGRAENY','LUQMAN CHAKIM',
      'PUJIATI','AKHMAD NURUL YASIN','WAHYU SETYORINI','FAISAL ZEIN','ASRODI','ARIEF WICAKSONO',
      'SUGIYANTO','RAHMAD HIDAYAT TULLOH','VENIATI','SUYANTI','AWAN DANI','ASRY KURNIAWATI, S.FARM. APT.',
      'EKSAN WAHYUDI','WINARNI','ULFATUL LAILA','RANI SALSABILA','RIKSA TRI UTAMININGSIH','BUDI SANTOSO',
      'JUHARI','NURUL ELI LIDIYANI','FAJRIANA AMALIA HASIBUAN','ASDI SHOLEH','RETNO HARTANTO',
      'EKO HENDRI SAPUTRA','MUSHARRIFAL ANSHORI','BENEDICTUS WIBOWO JOKO PRAKOSO','GUNAWAN PUSPITA AJI',
      'SUGIYATNO','ARIF HARYONO','KADARISMAN','SIGIT NURCAHYO','JOKO PRIHATIN','SRINI','ADITYA MAHENDRA',
      'PUNGKI IRAWAN','TEGUH ASDHORI','EXWIN TIARA','SUPRIH WAHYUNINGSIH','IBROHIM','ETIK WULANDARI',
      'AGUS WIJANA','ANIK ROHMIYATI','SLAMET HIDAYAT','HENDRA KURNIAWAN','IFAN MEI NURCAHYO','TUKINAH',
      'DEFYAN CAHYA AJI SETIANTO','HENI MARTUTI','MUHAMAD RIFKI','FULAN TRI MARYATI','DIAN AYU SETYAWATI',
      'FITRIA NINGSIH','SUNARYO ANDOKO','NADA AYUNINGSIH','ANNISA BUNGA HATI','DIANA SAPUTRI',
      'VINA TRI SEPTIANA','RISTANTO','OKTAVIANI','SRI YULI MARGIYATI','MUJI PENI','SARWITRI','SANTIMAH',
      'WALUYO SEJATI','SUGIYATNO','PUTRI AYU SIAM MURNI','SARIYANTO','DEANDREA NARAVI PRADANA',
      'TIARA INTAN PRATIWI','WAGIYO','ADITIYA ASHAR','AWANG SIGIT PURNOMO','SINTA PRIMA DITA, S.KEP. NERS',
      'ZIDNA NUR ASYIFA','VINO ANDRIAN SAPUTRA','ARIF EKOSUSANTO','SUKAMTO','RICHARDUS ARINTO DANISSASONGKO',
      'WAHYU ADI ROMADHON','RIECKE SULARSIH','LOUIS KRISTOPAN ARINTO MUKTI','YUKA PUTRA ISLAM WOLFVIANT',
      'RIBUT CATUR WIDYATMOKO','DHINA PATRIANNA','VIAN PRADANA','IMAM TAHYUDIN','ADDY LUCITO',
      'TALITHA AURELLIA FELICIA SANJAYA','GIMAN','AHMAD SENEN','AFITRI YULIA SATRIANI','KUSYANTO',
      'SUJONO','SAMSUL HUDA','EVA NURJANAH','MUHAMMAD RIZAL NUR EFFENDI','SUMARNO','TRI WIDIASTUTI',
      'ASTUTININGRUM','ALEK EKHA RUSANTO','WAHYUNI SRI GUNARTI','SANDY WIJAYA','SUTIYAR','IMAM BASORI ALWI',
      'SUMANTORO','SRI NURAINI SEJATI','MALIK','ANDHIKA BAGUS SANJAYA','SUDIYANTO','AFINDA TYAS DIAN',
      'LIEM AY YEN','DAVIN DWI ANDRIAWAN','VALEN REY SANTANA','TITIS SURYO WANITO','SUTOPO','DIYHA RAGIL SAPUTRI',
      'SUKINTO','USWATUN','SUHANTO','RETNO SUMILIR PUJI RAHAYU, S.T','ADI SETIAWAN','SUSANTI','WOKO WARSENO',
      'SRI ISTI RAHAYU','MAULIDAH TUN NOVI','TRIYONO','SLAMET TOBIIN','SAEFUL ARIF','RIZQI TIARA DEWI',
      'AGUS TRIYANTO','AFIKOH','SUGIYARTO','MUHAMMAD ROMY FIRMANSYAH','RUMITA WARDANI','AAN BUDI PRASETYO',
      'HARYADI','USODO','OLIVIA PUTI AYUNINGSIH','BRINJAN KENES','WISNU AJI KURNIAWAN','ADKHA ROZIQIN',
      'KRIS BIANTORO','YERI ROSIANA WIDI','SUNARDI','NURUL TASVIATUDZ DZOHIROH','ADIB DAROZI',
      'MUHAMMAD ARIF BUDI YANTO','ANDI ISDIJANTO','NANIK SUGIANTI','JATMIKA ANDRIYAN','FAJAR ARYANTO',
      'ERNI SUSILOWATI','HENDRO UNTORO','SONIYAH','G HENING TYAS LUDIRANTO','RIZALDI SAPUTRA WIJAYA',
      'NOVI WAHYU ASTUTI','SUJARWANTO','MISYKA NURINA VIADILA','DAMAS NIZAR SAPUTRA','SUPARMI','TAMIYEM',
      'SILVIA PRAMITA PASMAH','ARI PUJI ASTUTI','SABAR SURAHMAN','MARISA SARA LAURAITA','TIKA UTAMI',
      'NAUFAL ALIF PUTRA','SEPTIA HANDAYANI','AWALIYA SRI RAHAYU','IKA RAHMAWATI','VIVI WULANDARI',
      'ELYA SEFIANA','NAYLA RACHMA','AGUNG SUTEJO','MUHTAMAR','SURAHMAD','ERLIANA FEBRYANTI',
      'MUH HERFIN MUSTANDAR','KUSYANTO','AGUS MUNANDAR','DEWI IRAWATI','ENDRA ARIFIN','MUCH. MUSYAFA\'',
      'MEDIANA FATMAWATI','SARIF RIYANTO','INDAH PUSPITASARI, S.Pd','HANIF MARMERNINDO NUGROHO',
      'ELVIS RESULI','SITI KHOLISOTUL MUNAWAROH','FIDYA SETYANINGRUM','GIYARTINI','ROMADHON','SUTIMAH',
      'ADITYA RAHMADHAN','ADI SULISTYO PRIHANTO','AMIDAH','NANDA NUR RACHMA NAUFAL PASHA','SUPARJIONO',
      'HENI SUWARNI','NAILA KHAIRUNNISA','LATIFA CAHYATI','SLAMET SUTIKNO','SANDU DEWANGGA DEWANDARU',
      'ZULAEKHAH TAVIP SULISTYANI','LULUK LATIFATUL KHASANAH','RAHMAT HARTANTO','PRAMBUDIYONO','WINARTI',
      'TOTOK KUSDIANTO','ADAM KHOIRUL FAUL','ARIYANTO','RUDI GUNAWAN','ELLY SUNARYA','FELLA AGENG MAULANA',
      'AHMAD ZIDNI SYUKRON NI\'AM','RIRIN KUSHENDARTI','AMANDA NUR FITRIA','WAHYU FITRIYANTO',
      'ARIF KUSPRAYOGI','ZULIYANTO','BURHANTO','NURWATI','MARGIYANTI','LANJAR, NY','SUNARTI',
      'DARUL AL AKBAR','FERIKA KIKI ANDRIANA','ASIYAH','IBNU GUNAWAN','ELLY SURANTI','SURAHMAN',
      'TUGIYONO','SAMIYAH','MUJAB','AMBARDI NUSWANTORO','ANTONI SAPUTRA','SUWARNO','NOERMA TRI HAPSARI',
      'BAYU SETIAWAN','IVENA SAHDA ANINDYA','SITI MAEMUNAH','GUTIK TASMIYATI','DEDI KRISTANTO',
      'SUPRIYATI','SAMINGAN','KALENO SUNARSO LIMA','APRILITA SAVIRANI','LORENA BUDI FRADANA',
      'MUHAMMAD ILHAM RAMDANI','KRISTANTO','SIWI IKANINGSIH','PAYO','SEPTI NUR ANISA','SOID RIYANTO',
      'MARYAMAH','FITRIANI NUR AZIZAH','KARIMURAKHMAN','SUWARNO','SITI MAYSAROH','SRI YUSETIANI',
      'FUAD CANDRA MARDANI','SUKARSIH','SAROFAH','ANTI NAWANGSIH','ANDYKA SRIHADIKARTIKA','ERI APRIANDI',
      'LATIFAH FITROHTUNISA','MEIKHA ESTHI DINATA','AGUS PRIYANTO','SRI LESTARI','WIRATAMA PUTRA HARIYANTO',
      'DODY CAHYADI','NURFITRIANA','WALUYA','RINI KUSTANTI','TUGIYANA','MARSUM','YUSUF DWI HARWANSYAH',
      'NIKEN SAKTI PURNAMA','TUKIJO','PUTRI AMBARWATI SUSANTO','RULIYAH','MUHAMMAD HARYANTO','LISTIANA DEWI',
      'WARNIATI GEA','VREDIKA KUSUMA NINGRUM','ALANDO HARTONO PUTRA','TUTIK KURNIAWATI, A.MD',
      'LINA SEPTIAN KRISTI','SURYANI ASIH','SURYA TIAR SAPUTRA','CHARFOLONIA FEBRUANTI ANIA, A.MD',
      'JOKO WALUYO','WASKITA AJI','OKTAVIA VIRA USNAENI','TEGAR TRI KURNIAWAN','MARTANA','SABAR',
      'MUJADI','FATKHUL IMAM AFFANDI','HANI ASTUTI','ANGGUN WIDIANINGRUM','SUYATMI','SARIYANTI',
      'DWI ANUGRAHENI','APRILIYANA WULANDARI','MISINAH','DANI RUSMAN PRIYANTO','SUPRAPTO','YUNI NURUL JANAH',
      'SUKIJO','NURUL ISLAMIYAH','AHMAD IRFAN','DARMINAH','ADHE VICTOR MICHAEL ARDANI','ALFIAN FITRIA FEBRIANTO',
      'YARDI WIDODO','KUSMIYATI','MARIA DEWI FEBRIANA','ANITA PURWANINGTYAS','HERI SETYA CAHYANA',
      'BOMANTARA','IKA APRILIANINGSIH','MUSTAQIM','DWI ERWANTO','EKO SUSANTO','RAFLI PASHA SEPTIAN',
      'RESTI FAUZIA','VINDY PRASINTA','KRISYANTO','VITA YULIATUN','KHAMDANI AHMAD','NOR MURODIN',
      'SUNARTI','ACHMAT SHOLEH NUROCHIB','TIO RAHMANA','ACHMAD MAULANA','SUDINEM','ERWIN PURNAWAN',
      'DANANG WIRANTO','ADI KURNIAWAN','BAGAS ADY PAMUNGKAS','AGUS PRASETYO','BRAMANTI DEVA MAHENDRA',
      'NGATIYEM','RIYA MARIYAM','NOVI KURNIA SAPUTRA','SANG SANG SUPRIYADI','SANTI GANJAR PRIHATIN',
      'ALIF DYAH ANGGERIA','WIRADHAT HUTOMO','TITAN NUR FANDITA','SAH RIDLO','IBHUT KRISMANTORO',
      'ANDI SUTOPO','RAHARDIAN SAKA FALLAHHUDZIN','SUGIRIYANTI','NOVITA AYU PURNAMASARI','ARDA BUDI RAHAYU',
      'TRI MUKHAROM SAPUTRO','ENNIK SUNARSIH','MUHAMMAD FAHRI','MASROKHATUL UMMAH','BADRUN',
      'CAHYONO MUCHAMAD','ILHAM NUROHMAT','SUPRIYATI','ADITYA ARI SUSANTO','BUDIYANTO','TRIYANAH',
      'FANNISA ROSALINDA','HIRASNA SUKMA RESTU FAUZI','MAHBUB GHOZALI','SUPINAH','FITA NUR LUVIYANI',
      'HARI NOFIANA','AMELIA HIDAYAH','DEVY DIASARI','EKO PURNOMO NUGROHO','SURYANDARI',
      'MUHAMMAD KHOLIQ FAJRI SANTOSA','CHOIRUN NISA','WAHYU NUGROHO','TRI SULISTYOWATI','MUKINAH',
      'DIDIN DWI HERMAWANTO','MEUTHIA NUR AZIZAH','IFA RISKI FATMALA','DWINANTO SETIAWAN','MURTI ATI',
      'EKO ANDRIYATI','IRWAN MAULANA AJI','ERFINA FADILLA NURRIZKY','RUNIASIH','RUMIYATI',
      'DHANU PANJI GUMILANG','ERIKA ARYATI PUSPITA','SEPTIANA DWI PRASTANTY','ISTIQOMAH','FERI TRI MURTONO',
      'AN NUR YUNITA WULANINGRUM','AKMAL NIZAR FAHMI','RIANG RIVANA','RETNO WULAN SARI','NANANG FAUZI',
      'UJU HERDIAN','AWANTI DEWI','ROCHMANUDDIN, S.T','WANTI','SUDALMANTO','ANO SUTARNO','MITRA YUNITA SARI',
      'INDRA SANTOSA','AHMAD HIBBATULLAH','RASYA KHADAFI KURNIAWAN','MIFTAHUL MUJIB','PAWIT',
      'DESILDA NUR FITRIA','DEWINTA NOR PUSPITASARI','MEI PUTRI KIRANI','MUJAHIDIN','DWI YOGA PUTRA',
      'SARWONO','MARGARETA SRI UTAMI','HENRICUS WIJATMIKO','MUHAMAD ANDI SAPUTRA','ENDAH PRASETYORINI',
      'AERIA ESKA FARHANUZZAMAN','WIDODO','SUGIYANTI','ANTON WIJAYANTO','MUHAMAT MUNIF','SITA APRILIA PUSPITA',
      'RYENALDHI','PUTRI NILAM SARI','RACHMAN','SURYANTI','FENI ROHMAH','GUNARTO','PUJI ASTUTI',
      'SUDARMAJI WIDIYANTO','MUHYIDI','ANISA SUKMAWATI','DINA NUR AULIA','DODIK IRMAWAN','ENDAH WIDYANINGRUM',
      'SITI KHOLIFAH','PURWANTO','NABILA AULIA QISTI','DEVITA AINUR INSANIS','ANI WIDIASTUTI','SUHARTATI',
      'NIKO RUSDIRANDHA PRADESTAMA','DESI ARIYANTI','ANITA PUTRI PURWANTO','WINARTO','AKHDAN TSANY MUQSITH SAIFUDDIN',
      'ALDIAN HANAFI','NURDIN WIDIYANTORO','SUMARNO','ALINE FITDIA ANANTO','NOVVAN BINTANG VANDIYA PRATAMA',
      'DEWI MURYANI','ZUHRI','EKO PRASETIYAWAN','UMAYAH','SUHARTONO','HERI FITRIANA','F.WAHYO SURANTO',
      'YUANA','DWI PUJI ASTUTI','HARIYANI','ATHAYA NARDA PARAMITA','MURNIYATI','SUJONO','AGUNG BAGASKARA',
      'ANTON','RAVA ANNAS FIRDIANO','BUDI UTOMO','ANASTASIA DESYA NATALINA','NUR ASFURIAH','SEPTI KUSNANDARI',
      'TARTO','MOH KUSNIN','WAJIYANTO','SUPRIYADI','ROSINTA FITRI AMALI','KINANTHI WARDAHNIA',
      'VIONA KHAFIDHOHDHUSSHOLIH','NANTIYEM','SRI SUMARYANA','SUTRISNO','GIYAN WISMA HALIM','KHOIRUL ARIF RAHMAN',
      'WULAN DWI ISTIKOMAH','FITRIA WIDIASIH','RIBUT','PONIMAN','GITHA AMALYA','PARTINAH',
      'DADANG NUGRAHA JAYA RAHARJA','DWI HARTINI','ADINDA ISMAWATI','MINARTI ISDIATUN','AZIS AGUS SAPUTRA',
      'MARDIYONO','AGUNG SEPTIANSYAH','MUGIYEM','CINDY FELYSA SRIKANDI','LINASARI','ALIF ARDIANO EKA PUTRA',
      'PUTERI KUSUMA NING SUSANTI, SE','JOKO PRIYANTO','INTAN NUR SAFITRI','DIDIK HARYADI','NURYANTI',
      'KRISTIAN FALDI','SITI KHAIRIYAH','SARINDI','NATASYA FEBRIANA KHAIRUNISA','MU\'ADZIM ABROR',
      'ENI ZULIYATI','DEVTA JULIAN FIRMANSYAH','NAWANG WULANDARI','M. NUR KHAFIDIN','SETIYO KUNTORO TRI PUDJO ASMORO',
      'SRI RAHAYU','RIYANTO','DEVIANO IVAN MALIK','WELAS','MUKHAMAD TAUFIK SUNSANG HIDAYAH','JUMADI',
      'ACHMAD SUBCHAN','DIAN SAPUTRA','EUNIKE EKA GUSELIA','LISTIJANINGSIH','SO IMAN','ANGGA JUNI SURATRI',
      'YULI RIALDI','FAJAR FIRMANTO','MUHAMMAD AMAR ADZIKRO','RIZKI AGUNG SUTOPO','SURAHMI',
      'ACHMAD SURYA KUNTORESI DEWANDANU','RISTA DWI YUSWANDARI','HAMAM BADARUDIN','SUNARTO','EMI FADHILAH ISMAWATI',
      'NURUL WINDAYATI','MUHAMAD KHOLIK','MARYANA PUSPITASARI','MAYA KHOLIDA','TINA BUDI LESTARI',
      'ERIKHA NURHIDAYAH MANURUNG','REZA ANINDITYA EKA RAHMAWATI','DWIFA NANDIYAS ANURRAHMA SARI PUTRI',
      'HARTINI','SUPRIYONO','TRI HARTANTO','ROSALIA ARFIANTI','NADILA MELIZA SAPUTRI','M. AMIN FAUZAN',
      'WASTONO','YASIN ARDIANSYAH','WAHYU HIDAYAD','OKTAVIA NUR AFIFAH','KARMIN','NEVIAN RAMADHANNIX',
      'GUSWANTO','SRI IRIYANI','NANANG YUNATAN','DJUMAL PRASETYO, S.PD','RATIH KUSTIYANINGSIH',
      'RUSNI','HUDA AL MAUDUDI','ROKHAYATI','DR. H. SUGIYANTO','HARIYADI','SUTARNI','SARWONO',
      'GANGGA GANDHI GURITNO','KARSIDI','MUHAMAD VIRGI S','ARDIYANSYUAH ANGGI S','ROH SLAMET JUMANTO',
      'SUNARIMAH','NASYWA AULIA WARDANI','AGIL FEBRI RIYANTO','AGNY YUDHISTIRA','KARYANTO','ABI WIBOWO',
      'BAYU TRISNO WIDODO','HASTI MARIFAH','SUTARTO','TANTI TASQIA','CATUR MEI SULISTYOWATI','RINI SETYOWATI',
      'LUDY PRIYONO','HERIANA SAPUTRA','GIYANTO','JASMINE ZAHROTUSSITA OKTAVIA RAMADHANI','DWI WAHYU LESTARI',
      'NOFI YANTI','OKTYAWANTI','IVANDA ARDHA SURYANTARA','NUR PANDI','TARI HARIYATI','ANDRO DWI CAHYO PUTRO',
      'NUNUNG DIDIK NUGROHO','NUR HASANAH','MUNTIKANAH','DIVA NAVISA PUTRI','SASMIYATI','AULIA ATMA WIGUNA',
      'SULASMI','PARIYAH','TARNI','ANDO HAKI RAMADHAN','MUHAMMAD DWI NANDA','NAURA AZZAHRA','SEPTI RIYANI',
      'ADI SETYAWANTORO','AGUS SETIAWAN','RUBIYO','TRIWIYANTA','SRI NURYANTI','PAINO','CHARISMA PUTRI HANDAYANI',
      'AKHMAD KHAFIDZ','MILA NURLANA SARI','HENY SUMARWANTI','SUHERMANTO','SANYA RAHMADANI','AHMAD SAIFUDIN',
      'SUMIYATI','MUHAMMAD ZUHDI','OKTAVIAN RAMADHAN','SAGINEM','RIO KRISNA MAULANA','FADIA LARASATI',
      'ARIFIN N SUPRIYANTO','PONIJAN','DEDI JAFAR','SULASMI','LINDA SEPTARINA','KASNO','R. YULI AGUNG PAMBUDI',
      'FITRI RAHAYU','MUHAMAD AGUS RIFA\'I','YUSUF SAFI\'I','EVA ARDIANTO','BANDI UNI ASIH','TITIN DARLIAH',
      'IMELDA ARTIKA SETIANI','MUHAMMAD FARKHAN','ARIF DWI SETYAWAN','SOMELAH','MUHAMMAD YOVI RIYADI',
      'VITALIS SETIANANG','PAINO','IRFAN ARIF SUKAMTO','PARIYO','EKO PRIANTO','CHARLESYA ANGGITA',
      'AHMAD SAFRIYANTO','FARAULLA CHELSEI TRIARDIANSYAH','SARIJAN','PURNOMO WISNU KUNCORO','KUWAT DULMARI',
      'TRI HANDOYO','PURWIYATININGSIH','FANI RAHMAWATI','ANISA WULANDARI','ACHMAD TAUFAN WIJAYA',
      'NOOR INTAN MAY SANTY','SUGENG ANTORO','ISNA DARWATI','ENDAH PUJI ASTUTIK','HADI SRI WIDODO',
      'GUNADI','HANI ASNGARI','ANANDA ANISYA FITRI HIDAYATUN NIKMAH','MUHAMMAD RAHMAT','SOFIA ZAHROTUL KHASANAH',
      'BAYU AJI PANGESTU','FASLON GUNAWAN','PARNO AGUS YULIYANTO','BIMA ADE SAPUTRA','SUKIRIN',
      'RONI SETIAWAN','SULASTRI','PONIJAN','SIELVIA ODIEANA MIRACIKA','RETNO LAVIANA NURHIDAYAH',
      'SARJONO','TRI KRISTIANA','DWIYANTI','HARUN','AHMAD NUR FAISAL','RIDWAN','VANI HANIFAH','RIYATI',
      'SULISDIONO','ELIS NURHAYATI','A.A NOELS ANTON PRANADEWA P','NISRINA SALSABILA','YUNI STIYANTO',
      'DEDE MARPUAH','YOGA CATUR PRASETIYO','ANI WAHYUNI','TRIYONO','ANGGITA KAROMAH','NGABDAN',
      'NUR ARI PRASETYA','DIAN PRAMUDITA PUSPITASARI','SUSMIYANTI','NUKE WIDYANING','MANGSUR','AMAT WAHYUDI',
      'SURYANI','ANANG ZUNANTO','OKI ALDIANTO','NURYANTI','TEGAR IMAM PRAKOSO','VIKY BAYU SAPUTRO',
      'THARISA AMALIA AZZAHRA','JOVITA LYSTIORINI DYAH DAMAJANTI','SYUKUR PRIYO NUGROHO','MUHAMMAD JEFFRY LUBIS',
      'RUKUN','SONO DRIYO','CHAMIM','ISDARSITI','TUGIYARTI','FITO AGASTIAN','MELYSA AZAHARA RHOMADHONA',
      'ARIS KARMO','MUCHAJAR','KAMIJAN','HENDY NUGROHO','SAGINO','NURCAHYO HENDRATNO','SLAMET WIDODO',
      'RINI','BARTHOLOMEUS SETIAWAN','AMBAR KUSUMAYANTI','INDARTI','WAHYU SUANDARIYANTI','PANIJEM SETIYONO',
      'ENI MARYANI','RUTH WIDIANINGTYAS','IKO SAPUTRI HANDAYANI','YULI ANDINI','FURKHONIA PUTRI',
      'OLIVIA CINDY SAFITRI','MOHAMMAD IKRAR PRASETYO','UNTAVI JULPRI RATIH','BAGAS SATRIA PAMUNGKAS',
      'ARI SUPRIYONO','FAJAR ARIF PRATAMA','SARJULI','SUMARTA','SARJULI','ERWIN DWI LESTARI','HENDRA PRASETYO',
      'RAMZI PRIBADI','MEI HARDIK SETIAWAN','KUSNANTO','PASHYA INDRA LESMANA','PRASTYO ADI NUGROHO',
      'JOKO EDY WIBOWO','SUSMONO','INDIASTUTI','MARISKA TIRANDA DEA','NURAJIB','DAFFA AROHMAN SAPUTRA',
      'DEVIANA SURYANDARI','ENGGAR WAHYU SEJATI','DONI RAMADAN WIJAYA','AGUS TRI WIBOWO','RAGILIA NIRMALA YASMIN',
      'BAYU SAMUDRA','WASTINI','RIDWAN ALIF SAPUTRA','SITI MULYANI','ALVI ZULFARIANI','WAKHID ABDURRAHMAN MUFID',
      'DENI PUTRA SARJONO','WABI HAMDI','FEBRI HIMATUL ALIYAH','UNTUNG SUBAGYO','DWI BAYU INDRA KUSUMA',
      'MUHARI','RIO TRIFALY MATRA','ARYA ZECKLY PRATAMA','CATURADIRIYONO','PURWANTI','ELYA SARASWATI',
      'NANDA SEPTIANI','SALIS HIDAYATI','TUSIANINGSIH','YULIAN ORIZA FIRDAUS','LEOBARDUS ARDI PUR ARTANTO',
      'TRISA PAMULATSIH','SEPTIAWAN DWI PRASETYO','EKA PERMANA','AKNES ELA SAFITRI','ISWANTO','REDI SETIYAWAN',
      'ARIZAL FIRMANSYAH','ACHMAD SETYO ADI NUGROHO','DAVI PRATAMA','HERU KRISNADI','VERA SUKMAWATI MILIARTA',
      'IRA SULISTIA','LINA LUSIANA','RUSLIANA','NURUL TIA ANANDA','ARIF FAUZAN','ARFIAN AZIS NURKHOLIQ',
      'SUSANA TRI HAPSARI','DESIDERIA SETYA MENTARI','WINARNO','TRI ASMANTO','RISMITA EKARINA AYU DAMAYANTIE',
      'RUTH CHRISTYARINI IRAWATI','INDRALIYA SEPTIYANI','AMIR MAHMUD','HARTATIK','OKTAMIYANTO','SUMINAH',
      'MUCHLISIN FIRMANSYAH','NANIK MUJIATI','PUJI WAHYUNI','DHIAN FEBRI ASTUTI','ANTONI','NURUL HUSNAENY MUSTOFA',
      'LUBARNO','ALFIKRI DWI SUSANTO','FAHROZIN','GUNDALA PUTRA PERTAMA','HERA MARYANA','RIYADI',
      'TAUFIQURROHIM','MUSLIMIN','TOMI RIKTANTO','ANJANI PUJININGSIH','EDI AGUS','MUHAMAD AZIZ',
      'MALIKHATUT TANWIROH','ARDI KURNIAWAN','NGATIJAN','ALEX MARDOS MUNTHE','AGUS FITRIANINGSIH',
      'INDAH PERWITASARI','AYU ARININGTYAS','SUBARDINI','EDI SUNARDI','VITA ANGGRAINI','MARGONO',
      'ABDAN SUKRI FIKKRIANSYAH','LILA AYU PRATIWI','NGAFIATUN HANDAWIYAH','TYAS SULISTYAWATI','AGNES MUJI HARYANTI',
      'IMAN FIRMANTO','AMIRUDIN','PUJI SUHARSONO','YUSWO DYAHAYU WARDININGSIH','ANDREAS ADRIJANTO',
      'TATA YUDISTIRA PALUPI','SARIYONO','SRI WIJANARKO','FARAH APRILITA CHOIRUN NISA','AGNES RATNAWATI SUSANTI',
      'SRI WAHYUNI','FERI HARDIANSYAH','YOGA SAPUTRA','SITI ROKHANIYAH','MUHAMMAD FIKRI ARDHIANSYAH',
      'SADAM INDRA SETIAWAN','LIZAURA NILAM KHARISMA','SUGENG GANANG SANTOSO, S.PD','DEDI ATMOKO',
      'FAJAR ALFIANSYAH','TEJO YUWANTONO','NUGROHO SEJATI MULYO','RIZKI LISTIANI','MASITA KURNIAWATI',
      'GALAN WIJAYA','BANGKIT GALUNG PRASETYO','EKO YULI KRISTIYANTO','ENIEK YURIANTI','WIYANTA',
      'KHOIRIL PUSPITA SARI','PRINANDITA INDAH MUSTIKA RINI','MARWADI','YOSO HARTANTO','ASHADI',
      'RAHAYU SETYANINGTYAS','ROKHIM','RIYONO','LINTANG PRAMUDYA WARDHANI','RISMA MEYRAWATI','ISNAENI NUR ROHMAH',
      'SASKIA MAEKA YUNIAR','FENDY WAHYU NUR FAIDZIN','SUDARMI','MARKUS HERI PURWANTA','SEPTIYANI',
      'KASINI','MISTIANI','ANA MUFLIKHTUL NGAZIZAH','WAHYUDIN','DESVITA AZKA PUTRI AMALIA','RAHMA SURYA GEMILANG',
      'SUPARYADI','ILHAM OCTA DWI PRADEPTA','PARJAN','KRISTIYANTO','JONI SETYAWAN','ARIF YULIANTO',
      'ZAIMATUL KHOIRIYAH','AMAT RAMLI','MUHAMMAD FATKHURAHMAN','YUNIARTO EKO WITJAKSONO','SYAIFULLAH',
      'FASIS YUDANA','MAKHMUDAH','PUJI WINARSIH','FRANSISKA SUSANA ADELIA','YULIHASTUTI','DITA ALVINSA',
      'ACHBAR NURFAIZI','IKA SRI WAHYUNI','CAHYANI ARIFATUL IZZAH','HERI SUSANTO','PRIAMSARI MARTYASTUTI,SE',
      'RIJADI','GILANG PRADANA','SUPARNO','MUHAMAD YULIAN PRASETYO','SITI MARDIYAH','ENDAH SULISTYOWATI',
      'MIA SASTA FIANA','KURNIANTO SETIAWAN','SUKANI','ACHMAD SYAFII','HERI NUGROHO','ADHI KURNIAWAN',
      'ERWAN SETIYONO','RAISSA SAPRIATNA','SUDARNO','MUHAMAD MAHFUD SOFI','DANDI KURNIAWAN','ROCHYATI FITRIANI',
      'MAHARDIKA PRASETYO AJIE','ANTONIUS ADI KRISTANTO','SUPRIATININGSIH','NANI WIDAYANTI','MEITA ZAHROTUSSITA',
      'DUWIK PURWANINGSIH','INTAN PUSPITASARI','FITRI SILVIANA','KAHFI HANIFAH','NADLIROH','DARIYATI',
      'SALSA SEPTIA ASAHI','SUKARTINAH','SUKRI','RIFQI AHMAD PUTRO NUGROHO','MAULIA MEGA APRIANA',
      'MARTANTO','QUROTULAINI MUKAROMAH'
    ];

    const DEFAULT_PARTICIPANTS = sortAlphabetically(RAW_PARTICIPANTS);

    let state = {
      participants: [...DEFAULT_PARTICIPANTS],
      winners: [],
      forceWinnerEnabled: false,
      forcedWinnerName: DEFAULT_PARTICIPANTS[0] || '',
      autoOffAfterSpin: false
    };

    let contenders = [];
    let laneProgress = Array(LANE_COUNT).fill(0);
    let isRacing = false;
    let activeUserView = 'hero';
    let userPage = 1;
    let adminPage = 1;

    const channel = ('BroadcastChannel' in window) ? new BroadcastChannel(CHANNEL_NAME) : null;
    if (channel) {
      channel.onmessage = (event) => {
        if (event.data && event.data.type === 'STATE_UPDATE' && event.data.payload) {
          state = sanitizeState(event.data.payload);
          pickContenders(false);
          syncUI();
        }
      };
    }

    window.addEventListener('storage', (e) => {
      if (e.key === STORAGE_KEY && e.newValue) {
        try {
          state = sanitizeState(JSON.parse(e.newValue));
          pickContenders(false);
          syncUI();
        } catch (_) {}
      }
    });

    window.addEventListener('hashchange', handleRoute);

    function sanitizeState(raw) {
      const cleaned = Array.isArray(raw?.participants)
        ? raw.participants.map((p) => String(p).trim()).filter(Boolean)
        : [...DEFAULT_PARTICIPANTS];
      const participants = sortAlphabetically(cleaned);
      const winners = Array.isArray(raw?.winners) ? raw.winners : [];
      const forcedWinnerName = participants.includes(raw?.forcedWinnerName)
        ? raw.forcedWinnerName
        : (participants[0] || '');
      return {
        participants,
        winners,
        forceWinnerEnabled: Boolean(raw?.forceWinnerEnabled),
        forcedWinnerName,
        autoOffAfterSpin: Boolean(raw?.autoOffAfterSpin)
      };
    }

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) state = sanitizeState(JSON.parse(saved));
      } catch (_) {}
    }

    function saveState(broadcast = true) {
      state.participants = sortAlphabetically(state.participants);
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (_) {}
      if (broadcast && channel) {
        channel.postMessage({ type: 'STATE_UPDATE', payload: state });
      }
      syncUI();
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      if (!container) return;
      const colorClass = type === 'error'
        ? 'border-red-500/40 bg-red-950/90 text-red-200'
        : 'border-white/15 bg-carbon-900/95 text-zinc-100';
      const el = document.createElement('div');
      el.className = `pointer-events-auto rounded-xl border px-4 py-3 text-xs sm:text-sm font-medium shadow-xl transition ${colorClass}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(8px)';
        setTimeout(() => el.remove(), 250);
      }, 2800);
    }

    function isAdminRoute() {
      return window.location.hash.toLowerCase() === '#admin';
    }

    function handleRoute() {
      const viewHero = document.getElementById('viewHero');
      const viewTrack = document.getElementById('viewTrack');
      const viewAdmin = document.getElementById('viewAdmin');

      if (isAdminRoute()) {
        viewHero.classList.add('hidden');
        viewTrack.classList.add('hidden');
        viewAdmin.classList.remove('hidden');
      } else {
        viewAdmin.classList.add('hidden');
        if (activeUserView === 'track') {
          viewHero.classList.add('hidden');
          viewTrack.classList.remove('hidden');
          renderRaceLanes();
        } else {
          viewTrack.classList.add('hidden');
          viewHero.classList.remove('hidden');
        }
      }
      syncUI();
    }

    function showUserView(view) {
      activeUserView = view;
      if (isAdminRoute()) {
        history.pushState('', document.title, window.location.pathname + window.location.search);
      }
      handleRoute();
    }

    function openUserTab() {
      const baseUrl = window.location.href.split('#')[0];
      window.open(baseUrl, '_blank');
    }

    function pickContenders(showMsg = false) {
      if (isRacing) return;
      const pool = [...state.participants];
      if (pool.length === 0) {
        contenders = [];
        laneProgress = Array(LANE_COUNT).fill(0);
        renderRaceLanes();
        return;
      }

      const selected = [];
      const forcedName = state.forceWinnerEnabled && state.forcedWinnerName && pool.includes(state.forcedWinnerName)
        ? state.forcedWinnerName
        : null;

      if (forcedName) {
        selected.push(forcedName);
      }

      const remaining = pool.filter((p) => p !== forcedName);
      for (let i = remaining.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [remaining[i], remaining[j]] = [remaining[j], remaining[i]];
      }

      while (selected.length < LANE_COUNT && remaining.length > 0) {
        selected.push(remaining.pop());
      }

      for (let i = selected.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [selected[i], selected[j]] = [selected[j], selected[i]];
      }

      contenders = selected;
      laneProgress = Array(contenders.length).fill(0);
      renderRaceLanes();
      if (showMsg) showToast('8 kontestan baru siap di garis start.');
    }

    function shuffleContenders() {
      pickContenders(true);
    }

    function renderRaceLanes() {
      const container = document.getElementById('raceLanesContainer');
      if (!container) return;

      if (contenders.length === 0) {
        container.innerHTML = `<div class="p-8 text-center text-sm text-zinc-400 rounded-2xl bg-carbon-950 border border-white/10">Belum ada peserta untuk balapan.</div>`;
        return;
      }

      container.innerHTML = contenders.map((name, idx) => {
        const pct = Math.max(0, Math.min(100, laneProgress[idx] || 0));
        const maxLeftCalc = `calc(${pct}% * 0.82)`;
        return `
          <div class="relative h-12 sm:h-14 rounded-2xl border border-white/10 track-asphalt overflow-hidden flex items-center">
            <div class="w-9 sm:w-11 h-full bg-carbon-950/90 border-r border-white/10 flex items-center justify-center font-sport font-bold text-xs sm:text-sm text-honda-gold shrink-0 z-10">
              #${idx + 1}
            </div>

            <div class="flex-1 relative h-full pr-7 sm:pr-9 flex items-center">
              <div class="w-full h-full relative">
                <div
                  id="racer_${idx}"
                  style="left: ${maxLeftCalc};"
                  class="absolute top-1/2 -translate-y-1/2 flex items-center gap-1.5 sm:gap-2 px-2.5 py-1 rounded-xl bg-carbon-950/95 border border-honda-red/60 shadow-lg transition-none whitespace-nowrap max-w-[160px] sm:max-w-[210px]"
                >
                  <span class="w-2.5 h-2.5 rounded-full bg-honda-red shrink-0"></span>
                  <span class="text-[11px] sm:text-xs font-bold text-white truncate">${escapeHtml(name)}</span>
                </div>
              </div>
            </div>

            <div class="w-5 sm:w-6 h-full finish-line border-l border-honda-gold/60 shrink-0"></div>
          </div>
        `;
      }).join('');
    }

    function updateRaceVisuals(leaderIdx) {
      contenders.forEach((_, idx) => {
        const el = document.getElementById(`racer_${idx}`);
        if (!el) return;
        const pct = Math.max(0, Math.min(100, laneProgress[idx] || 0));
        el.style.left = `calc(${pct}% * 0.82)`;
        if (idx === leaderIdx) {
          el.classList.add('border-honda-gold', 'ring-1', 'ring-honda-gold/60');
          el.classList.remove('border-honda-red/60');
        } else {
          el.classList.remove('border-honda-gold', 'ring-1', 'ring-honda-gold/60');
          el.classList.add('border-honda-red/60');
        }
      });

      const leaderLabel = document.getElementById('raceLeaderLabel');
      if (leaderLabel && contenders[leaderIdx] !== undefined) {
        leaderLabel.textContent = `Pemimpin: #${leaderIdx + 1} ${contenders[leaderIdx]} (${Math.round(laneProgress[leaderIdx])}%)`;
      }
    }

    function startRace() {
      if (isRacing) return;
      if (!state.participants || state.participants.length === 0) {
        showToast('Tambahkan minimal 1 peserta terlebih dahulu.', 'error');
        return;
      }

      if (contenders.length === 0) pickContenders(false);

      const wasForced = Boolean(state.forceWinnerEnabled && state.forcedWinnerName && state.participants.includes(state.forcedWinnerName));
      let winnerName = '';
      let winnerLaneIdx = 0;

      if (wasForced) {
        winnerName = state.forcedWinnerName;
        winnerLaneIdx = contenders.findIndex((c) => c === winnerName);
        if (winnerLaneIdx === -1) {
          winnerLaneIdx = 0;
          contenders[0] = winnerName;
          renderRaceLanes();
        }
      } else {
        winnerLaneIdx = Math.floor(Math.random() * contenders.length);
        winnerName = contenders[winnerLaneIdx];
      }

      isRacing = true;
      laneProgress = Array(contenders.length).fill(0);
      const btnStart = document.getElementById('btnStartRace');
      const btnShuffle = document.getElementById('btnShuffleContenders');
      const statusLabel = document.getElementById('raceStatusLabel');
      if (btnStart) btnStart.disabled = true;
      if (btnShuffle) btnShuffle.disabled = true;
      if (statusLabel) statusLabel.textContent = 'BALAPAN DIMULAI!';

      const duration = 4500;
      const startTime = performance.now();
      const baseSpeeds = contenders.map(() => 0.72 + Math.random() * 0.22);

      function step(now) {
        const elapsed = now - startTime;
        const t = Math.min(1, elapsed / duration);
        const eased = 1 - Math.pow(1 - t, 3);

        for (let i = 0; i < contenders.length; i++) {
          if (i === winnerLaneIdx) {
            const surge = t > 0.72 ? ((t - 0.72) / 0.28) * 18 : 0;
            laneProgress[i] = Math.min(100, eased * 82 + surge + Math.sin(elapsed * 0.015 + i) * 1.4);
          } else {
            const ceiling = 86 + (baseSpeeds[i] * 10);
            laneProgress[i] = Math.min(ceiling, eased * ceiling + Math.cos(elapsed * 0.018 + i * 2) * 2.2);
          }
        }

        if (t >= 0.94) {
          laneProgress[winnerLaneIdx] = 100;
        }

        let currentLeader = 0;
        for (let i = 1; i < laneProgress.length; i++) {
          if (laneProgress[i] > laneProgress[currentLeader]) currentLeader = i;
        }

        updateRaceVisuals(currentLeader);

        if (t < 1) {
          requestAnimationFrame(step);
        } else {
          laneProgress[winnerLaneIdx] = 100;
          updateRaceVisuals(winnerLaneIdx);
          isRacing = false;
          if (btnStart) btnStart.disabled = false;
          if (btnShuffle) btnShuffle.disabled = false;
          if (statusLabel) statusLabel.textContent = `FINISH — ${winnerName}`;
          onRaceFinish(winnerName, wasForced);
        }
      }

      requestAnimationFrame(step);
    }

    function onRaceFinish(winnerName, wasForced) {
      const nowStr = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      state.winners.unshift({ name: winnerName, time: nowStr });
      state.winners = state.winners.slice(0, 50);

      if (wasForced && state.autoOffAfterSpin) {
        state.forceWinnerEnabled = false;
      }

      saveState(true);
      launchConfetti();

      const modal = document.getElementById('winnerModal');
      const nameEl = document.getElementById('winnerNameDisplay');
      if (nameEl) nameEl.textContent = winnerName;
      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }
    }

    function closeWinnerModal() {
      const modal = document.getElementById('winnerModal');
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    function renderForcedWinnerOptions() {
      const select = document.getElementById('selectForcedWinner');
      const searchInput = document.getElementById('searchForcedWinner');
      const countEl = document.getElementById('forcedSearchCount');
      if (!select) return;

      const query = (searchInput?.value || '').trim().toLowerCase();
      const matched = state.participants
        .map((name, idx) => ({ name, idx }))
        .filter((item) => !query || item.name.toLowerCase().includes(query));

      const capped = matched.slice(0, 500);

      if (countEl) {
        countEl.textContent = query ? `${matched.length} hasil cocok` : `${state.participants.length} peserta`;
      }

      if (capped.length === 0) {
        select.innerHTML = `<option value="" disabled selected>Tidak ada nama yang cocok dengan "${escapeHtml(searchInput?.value || '')}"</option>`;
        return;
      }

      const activeValue = state.forcedWinnerName && capped.some((item) => item.name === state.forcedWinnerName)
        ? state.forcedWinnerName
        : capped[0].name;

      select.innerHTML = capped.map((item) =>
        `<option value="${escapeAttr(item.name)}" ${item.name === activeValue ? 'selected' : ''}>#${item.idx + 1} — ${escapeHtml(item.name)}</option>`
      ).join('');

      if (query && select.value && select.value !== state.forcedWinnerName) {
        state.forcedWinnerName = select.value;
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (_) {}
        if (channel) channel.postMessage({ type: 'STATE_UPDATE', payload: state });
      }
    }

    function clearForcedWinnerSearch() {
      const searchInput = document.getElementById('searchForcedWinner');
      if (searchInput) {
        searchInput.value = '';
        searchInput.focus();
      }
      renderForcedWinnerOptions();
    }

    function onToggleForceChange() {
      const toggle = document.getElementById('toggleForceWinner');
      state.forceWinnerEnabled = Boolean(toggle?.checked);
      if (state.forceWinnerEnabled && !state.forcedWinnerName && state.participants.length > 0) {
        state.forcedWinnerName = state.participants[0];
      }
      pickContenders(false);
      saveState(true);
    }

    function onAutoOffChange() {
      const cb = document.getElementById('checkboxAutoOff');
      state.autoOffAfterSpin = Boolean(cb?.checked);
      saveState(true);
    }

    function saveAdminSettings() {
      const select = document.getElementById('selectForcedWinner');
      if (select && select.value) {
        state.forcedWinnerName = select.value;
      }
      pickContenders(false);
      saveState(true);
      showToast(`Pemenang pilihan: ${state.forcedWinnerName}`);
    }

    function addParticipant(event) {
      event.preventDefault();
      const input = document.getElementById('inputParticipantName');
      if (!input) return;
      const name = input.value.trim();
      if (!name) return;

      state.participants.push(name);
      state.participants = sortAlphabetically(state.participants);
      if (!state.forcedWinnerName) state.forcedWinnerName = name;
      input.value = '';
      pickContenders(false);
      saveState(true);
      showToast(`"${name}" ditambahkan & diurutkan A–Z.`);
    }

    function importBulkParticipants(replaceAll) {
      const textarea = document.getElementById('bulkParticipantsInput');
      if (!textarea) return;
      const parsed = (textarea.value || '')
        .split(/[\r\n,]+/)
        .map((n) => n.trim())
        .filter(Boolean);

      if (parsed.length === 0) {
        showToast('Masukkan minimal 1 nama pada kolom import.', 'error');
        return;
      }

      state.participants = replaceAll
        ? sortAlphabetically(parsed)
        : sortAlphabetically(state.participants.concat(parsed));

      if (!state.participants.includes(state.forcedWinnerName)) {
        state.forcedWinnerName = state.participants[0] || '';
      }

      textarea.value = '';
      userPage = 1;
      adminPage = 1;
      pickContenders(false);
      saveState(true);
      showToast(`${parsed.length} peserta diproses & diurutkan A–Z.`);
    }

    function removeParticipant(index) {
      const removed = state.participants[index];
      if (!removed) return;
      state.participants.splice(index, 1);
      if (state.forcedWinnerName === removed) {
        state.forcedWinnerName = state.participants[0] || '';
      }
      pickContenders(false);
      saveState(true);
      showToast(`"${removed}" dihapus.`);
    }

    function restoreDefaultParticipants() {
      state.participants = [...DEFAULT_PARTICIPANTS];
      state.forcedWinnerName = DEFAULT_PARTICIPANTS[0] || '';
      userPage = 1;
      adminPage = 1;
      pickContenders(false);
      saveState(true);
      showToast('Daftar peserta dikembalikan ke default (A–Z).');
    }

    function resetWinnerHistory() {
      state.winners = [];
      saveState(true);
      showToast('Riwayat juara dihapus.');
    }

    function getFilteredParticipants(query) {
      const q = (query || '').trim().toLowerCase();
      if (!q) return state.participants.map((name, idx) => ({ name, idx }));
      return state.participants
        .map((name, idx) => ({ name, idx }))
        .filter((item) => item.name.toLowerCase().includes(q));
    }

    function renderPaginationBar(containerId, totalItems, currentPage, onPageChange) {
      const bar = document.getElementById(containerId);
      if (!bar) return;
      const totalPages = Math.max(1, Math.ceil(totalItems / PAGE_SIZE));
      const safePage = Math.min(Math.max(1, currentPage), totalPages);

      bar.innerHTML = `
        <span>Hal ${safePage} / ${totalPages} (${totalItems} data)</span>
        <div class="flex items-center gap-1.5">
          <button ${safePage <= 1 ? 'disabled' : ''} id="${containerId}_prev" class="px-2.5 py-1 rounded-lg bg-white/5 hover:bg-white/15 disabled:opacity-40 text-white transition">Prev</button>
          <button ${safePage >= totalPages ? 'disabled' : ''} id="${containerId}_next" class="px-2.5 py-1 rounded-lg bg-white/5 hover:bg-white/15 disabled:opacity-40 text-white transition">Next</button>
        </div>
      `;

      const prevBtn = document.getElementById(`${containerId}_prev`);
      const nextBtn = document.getElementById(`${containerId}_next`);
      if (prevBtn) prevBtn.onclick = () => onPageChange(safePage - 1);
      if (nextBtn) nextBtn.onclick = () => onPageChange(safePage + 1);
    }

    function renderUserParticipantList() {
      const listEl = document.getElementById('userParticipantList');
      const searchEl = document.getElementById('userSearchInput');
      const infoEl = document.getElementById('userPageInfo');
      if (!listEl) return;

      const filtered = getFilteredParticipants(searchEl?.value || '');
      const totalPages = Math.max(1, Math.ceil(filtered.length / PAGE_SIZE));
      userPage = Math.min(Math.max(1, userPage), totalPages);

      const start = (userPage - 1) * PAGE_SIZE;
      const slice = filtered.slice(start, start + PAGE_SIZE);

      if (infoEl) {
        infoEl.textContent = filtered.length > PAGE_SIZE ? `${slice.length}/${filtered.length}` : '';
      }

      if (slice.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-zinc-500 py-3 text-center">Tidak ada peserta yang cocok.</p>`;
      } else {
        listEl.innerHTML = slice.map((item) => `
          <div class="flex items-center justify-between px-3 py-1.5 rounded-xl bg-carbon-800/70 border border-white/5 text-xs sm:text-sm">
            <span class="font-medium text-zinc-200 truncate">${escapeHtml(item.name)}</span>
            <span class="text-[11px] text-zinc-500 ml-2 shrink-0">#${item.idx + 1}</span>
          </div>
        `).join('');
      }

      renderPaginationBar('userPaginationBar', filtered.length, userPage, (nextPage) => {
        userPage = nextPage;
        renderUserParticipantList();
      });
    }

    function renderAdminParticipantList() {
      const listEl = document.getElementById('adminParticipantList');
      const searchEl = document.getElementById('adminSearchInput');
      if (!listEl) return;

      const filtered = getFilteredParticipants(searchEl?.value || '');
      const totalPages = Math.max(1, Math.ceil(filtered.length / PAGE_SIZE));
      adminPage = Math.min(Math.max(1, adminPage), totalPages);

      const start = (adminPage - 1) * PAGE_SIZE;
      const slice = filtered.slice(start, start + PAGE_SIZE);

      if (slice.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-zinc-500 py-4 text-center">Belum ada peserta atau tidak cocok dengan pencarian.</p>`;
      } else {
        listEl.innerHTML = slice.map((item) => `
          <div class="flex items-center justify-between px-3.5 py-2 rounded-xl bg-carbon-800/80 border border-white/10 text-xs sm:text-sm">
            <div class="flex items-center gap-2.5 min-w-0">
              <span class="text-[11px] font-bold text-zinc-500 w-9 shrink-0">#${item.idx + 1}</span>
              <span class="font-medium text-white truncate">${escapeHtml(item.name)}</span>
            </div>
            <button onclick="removeParticipant(${item.idx})" class="text-xs px-2.5 py-1 rounded-lg bg-red-500/15 hover:bg-red-500/25 text-red-400 font-semibold transition shrink-0 ml-2">
              Hapus
            </button>
          </div>
        `).join('');
      }

      renderPaginationBar('adminPaginationBar', filtered.length, adminPage, (nextPage) => {
        adminPage = nextPage;
        renderAdminParticipantList();
      });
    }

    function renderWinnerLists() {
      const userHist = document.getElementById('userWinnerHistory');
      const adminHist = document.getElementById('adminWinnerHistory');

      const html = state.winners.length === 0
        ? `<p class="text-xs text-zinc-500 py-2">Belum ada juara tercatat.</p>`
        : state.winners.map((w, idx) => `
            <div class="flex items-center justify-between px-3.5 py-2 rounded-xl bg-carbon-800/70 border border-white/10 text-xs sm:text-sm">
              <span class="font-bold text-honda-gold truncate">${idx === 0 ? '🏆 ' : ''}${escapeHtml(w.name)}</span>
              <span class="text-[11px] text-zinc-400 ml-2 shrink-0">${escapeHtml(w.time || '')}</span>
            </div>
          `).join('');

      if (userHist) userHist.innerHTML = html;
      if (adminHist) adminHist.innerHTML = html;
    }

    function syncUI() {
      const total = state.participants.length;
      const heroCount = document.getElementById('heroParticipantCount');
      const trackCount = document.getElementById('trackParticipantCount');
      const adminCount = document.getElementById('adminParticipantCount');

      if (heroCount) heroCount.textContent = total.toLocaleString('id-ID');
      if (trackCount) trackCount.textContent = total.toLocaleString('id-ID');
      if (adminCount) adminCount.textContent = `${total.toLocaleString('id-ID')} Peserta`;

      const toggle = document.getElementById('toggleForceWinner');
      const badge = document.getElementById('adminForceBadge');
      const box = document.getElementById('forceWinnerSelectBox');
      const autoOffCb = document.getElementById('checkboxAutoOff');

      if (toggle) toggle.checked = state.forceWinnerEnabled;
      if (autoOffCb) autoOffCb.checked = state.autoOffAfterSpin;

      if (badge) {
        if (state.forceWinnerEnabled) {
          badge.textContent = 'ON (TERKUNCI)';
          badge.className = 'px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-honda-red/20 text-red-300 border border-honda-red/40 shrink-0';
        } else {
          badge.textContent = 'OFF (ACAK)';
          badge.className = 'px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-zinc-800 text-zinc-400 border border-white/10 shrink-0';
        }
      }

      if (box) {
        if (state.forceWinnerEnabled) {
          box.classList.remove('opacity-50', 'pointer-events-none');
        } else {
          box.classList.add('opacity-50', 'pointer-events-none');
        }
      }

      renderForcedWinnerOptions();
      renderUserParticipantList();
      renderAdminParticipantList();
      renderWinnerLists();
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function escapeAttr(str) {
      return escapeHtml(str).replace(/'/g, '&#39;');
    }

    function launchConfetti() {
      const canvas = document.getElementById('confettiCanvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      const colors = ['#e40521', '#f5b82e', '#ffffff', '#ff4d62'];
      const particles = Array.from({ length: 90 }, () => ({
        x: Math.random() * canvas.width,
        y: -20 - Math.random() * 120,
        r: 4 + Math.random() * 5,
        dx: (Math.random() - 0.5) * 4,
        dy: 2.5 + Math.random() * 4.5,
        color: colors[Math.floor(Math.random() * colors.length)],
        rot: Math.random() * Math.PI * 2,
        dRot: (Math.random() - 0.5) * 0.2
      }));

      let frames = 0;
      function tick() {
        frames++;
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        particles.forEach((p) => {
          p.x += p.dx;
          p.y += p.dy;
          p.rot += p.dRot;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.r / 2, -p.r / 2, p.r, p.r * 0.6);
          ctx.restore();
        });
        if (frames < 150) {
          requestAnimationFrame(tick);
        } else {
          ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
      }
      requestAnimationFrame(tick);
    }

    initHeroImage();
    loadState();
    pickContenders(false);
    handleRoute();
  </script>
</body>
</html>
