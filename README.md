<!DOCTYPE html>
<html lang="id">
<head>
  <!-- Konfigurasi viewport agar tata letak responsif di ponsel, tablet, maupun desktop -->
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jelajah 16 Destinasi Surabaya — Panduan Wisata Kota Pahlawan</title>

  <!-- Memuat Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Memuat tipografi Inter dan Plus Jakarta Sans untuk keterbacaan modern -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap"
    rel="stylesheet"
  />

  <!-- Konfigurasi tema kustom untuk nuansa Kota Pahlawan -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
          },
          colors: {
            krem: {
              50: '#FDFBF7',
              100: '#F8F3EA',
              200: '#EFE6D5',
              300: '#E2D4BC',
            },
            bata: {
              400: '#D46A4E',
              500: '#C2593F',
              600: '#A6452E',
              700: '#853421',
            },
            laut: {
              400: '#2E8B9E',
              500: '#1D6F82',
              600: '#145564',
              700: '#0E3E4A',
            },
            emas: {
              300: '#F2CA7E',
              400: '#E5B454',
              500: '#C9932B',
            },
            arang: '#1E242B',
            abu: '#55606D',
          },
          boxShadow: {
            lembut: '0 10px 30px -10px rgba(30, 36, 43, 0.08)',
            kartu: '0 14px 32px -12px rgba(166, 69, 46, 0.14)',
          },
        },
      },
    };
  </script>

  <style>
    /* Gaya dasar dan transisi halus */
    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', system-ui, sans-serif;
      background-color: #FDFBF7;
      color: #1E242B;
      overflow-x: hidden;
    }

    h1, h2, h3, .font-display {
      font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
    }

    /* Motif geometris halus berinspirasikan ornamen bata & ombak pesisir */
    .pola-hero {
      background-color: #F8F3EA;
      background-image:
        radial-gradient(circle at 12% 18%, rgba(194, 89, 63, 0.11) 0%, transparent 42%),
        radial-gradient(circle at 88% 22%, rgba(29, 111, 130, 0.12) 0%, transparent 45%),
        radial-gradient(circle at 65% 85%, rgba(229, 180, 84, 0.14) 0%, transparent 40%);
    }

    /* Animasi muncul halus untuk modal */
    @keyframes modalMasuk {
      from {
        opacity: 0;
        transform: translateY(14px) scale(0.98);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .animasi-modal {
      animation: modalMasuk 0.24s ease-out forwards;
    }

    /* Kustomisasi scrollbar halus pada panel itinerary */
    .scroll-halus::-webkit-scrollbar {
      width: 6px;
    }
    .scroll-halus::-webkit-scrollbar-track {
      background: #F8F3EA;
      border-radius: 9999px;
    }
    .scroll-halus::-webkit-scrollbar-thumb {
      background: #D8C9B0;
      border-radius: 9999px;
    }
    .scroll-halus::-webkit-scrollbar-thumb:hover {
      background: #C2593F;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-krem-50 text-arang selection:bg-bata-500 selection:text-white">

  <!-- ==================== HEADER / NAVIGASI ATAS ==================== -->
  <header class="sticky top-0 z-30 bg-krem-50/90 backdrop-blur-md border-b border-krem-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-18 flex items-center justify-between gap-3">
      <!-- Logo & Identitas Situs -->
      <a href="#" class="flex items-center gap-3 min-w-0 group">
        <div class="w-10 h-10 rounded-2xl bg-bata-600 text-krem-50 flex items-center justify-center shadow-sm group-hover:bg-bata-700 transition-colors shrink-0">
          <!-- Ikon Kompas Minimalis -->
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="9" />
            <polygon points="16.24 7.76 14.12 14.12 7.76 16.24 9.88 9.88 16.24 7.76" />
          </svg>
        </div>
        <div class="truncate">
          <span class="font-display font-bold text-sm sm:text-base text-arang tracking-tight block truncate">
            Jelajah 16 Destinasi Surabaya
          </span>
          <span class="text-[11px] sm:text-xs text-abu block truncate">
            Panduan Interaktif Kota Pahlawan
          </span>
        </div>
      </a>

      <!-- Aksi Cepat: Buka Daftar Rencana Perjalanan -->
      <div class="flex items-center gap-2 sm:gap-3 shrink-0">
        <a href="#daftar-destinasi" class="hidden md:inline-flex items-center px-3.5 py-2 rounded-xl text-sm font-medium text-abu hover:text-bata-600 hover:bg-krem-100 transition-colors">
          16 Destinasi
        </a>
        <button
          id="tombolBukaItinerary"
          type="button"
          class="inline-flex items-center gap-2 px-3.5 sm:px-4 py-2 rounded-xl bg-laut-600 hover:bg-laut-700 active:scale-[0.99] text-white text-xs sm:text-sm font-semibold shadow-sm transition-all cursor-pointer"
          aria-label="Buka Rencana Perjalanan Saya"
        >
          <svg class="w-4 h-4 text-emas-300 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M9 11l3 3L22 4" />
            <path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11" />
          </svg>
          <span>Rencana Saya</span>
          <span
            id="badgeJumlahItinerary"
            class="inline-flex items-center justify-center min-w-5 h-5 px-1.5 rounded-full bg-emas-400 text-arang text-xs font-bold"
          >
            0
          </span>
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== HERO SECTION ==================== -->
  <section class="pola-hero border-b border-krem-200 relative overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16 lg:py-20">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center">
        <!-- Kolom Kiri: Narasi & Tombol Eksplorasi -->
        <div class="lg:col-span-7 space-y-5 sm:space-y-6">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-krem-50 border border-krem-300 text-bata-700 text-xs sm:text-sm font-semibold shadow-2xs">
            <span class="w-2 h-2 rounded-full bg-bata-500"></span>
            <span>Pesona Sejarah, Ruang Hijau &amp; Pesisir Timur Jawa</span>
          </div>

          <h1 class="font-display font-extrabold text-3xl sm:text-4xl lg:text-5xl text-arang leading-[1.14] tracking-tight">
            Jelajah <span class="text-bata-600">16 Destinasi</span> Surabaya yang Penuh Cerita
          </h1>

          <p class="text-abu text-base sm:text-lg leading-relaxed max-w-2xl">
            Dari jejak perjuangan di Tugu Pahlawan, keteduhan taman kota, kemegahan masjid bersejarah, hingga semilir angin pesisir Kenjeran—susun rencana perjalanan Surabaya Anda secara praktis dalam satu halaman.
          </p>

          <!-- Tombol Aksi Utama -->
          <div class="flex flex-wrap items-center gap-3 sm:gap-4 pt-1">
            <a
              href="#daftar-destinasi"
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-2xl bg-bata-600 hover:bg-bata-700 active:scale-[0.99] text-white font-semibold text-sm sm:text-base shadow-kartu transition-all"
            >
              <span>Mulai Eksplorasi</span>
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <line x1="5" y1="12" x2="19" y2="12" />
                <polyline points="12 5 19 12 12 19" />
              </svg>
            </a>

            <button
              id="tombolHeroItinerary"
              type="button"
              class="inline-flex items-center justify-center gap-2 px-5 py-3.5 rounded-2xl bg-krem-50 hover:bg-krem-200 text-arang border border-krem-300 font-semibold text-sm sm:text-base transition-colors cursor-pointer"
            >
              <svg class="w-4 h-4 text-laut-600" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z" />
              </svg>
              <span>Lihat Rencana Perjalanan</span>
            </button>
          </div>

          <!-- Statistik Ringkas -->
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4 pt-3">
            <div class="bg-krem-50/90 border border-krem-200 rounded-2xl p-3.5 sm:p-4 shadow-2xs">
              <p class="font-display font-extrabold text-xl sm:text-2xl text-bata-600">16</p>
              <p class="text-xs sm:text-sm text-abu font-medium mt-0.5">Destinasi Pilihan</p>
            </div>
            <div class="bg-krem-50/90 border border-krem-200 rounded-2xl p-3.5 sm:p-4 shadow-2xs">
              <p class="font-display font-extrabold text-xl sm:text-2xl text-laut-600">4</p>
              <p class="text-xs sm:text-sm text-abu font-medium mt-0.5">Rumpun Kategori</p>
            </div>
            <div class="bg-krem-50/90 border border-krem-200 rounded-2xl p-3.5 sm:p-4 shadow-2xs">
              <p class="font-display font-extrabold text-xl sm:text-2xl text-emas-500">14+</p>
              <p class="text-xs sm:text-sm text-abu font-medium mt-0.5">Kecamatan Kota</p>
            </div>
            <div class="bg-krem-50/90 border border-krem-200 rounded-2xl p-3.5 sm:p-4 shadow-2xs">
              <p id="statRencanaHero" class="font-display font-extrabold text-xl sm:text-2xl text-arang">0</p>
              <p class="text-xs sm:text-sm text-abu font-medium mt-0.5">Tersimpan di Rencana</p>
            </div>
          </div>
        </div>

        <!-- Kolom Kanan: Kartu Ilustrasi Panorama SVG Kota Pahlawan -->
        <div class="lg:col-span-5">
          <div class="bg-krem-50 border border-krem-200 rounded-3xl p-4 sm:p-5 shadow-lembut">
            <div class="relative rounded-2xl overflow-hidden border border-krem-200 bg-krem-100 h-60 sm:h-72">
              <!-- Foto Asli Patung Sura dan Baya dengan fallback otomatis ke foto cadangan & panorama SVG -->
              <img
                id="fotoHeroSurabaya"
                src="https://commons.wikimedia.org/wiki/Special:FilePath/Sura_and_Baya,_Surabaya.jpg?width=1000"
                alt="Foto Patung Sura dan Baya ikon hiu dan buaya Kota Surabaya"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover object-center block transition-transform duration-500 hover:scale-[1.02]"
              />
              <div id="fallbackHeroSurabaya" class="hidden w-full h-full">
                <svg viewBox="0 0 600 380" class="w-full h-full object-cover block" role="img" aria-label="Ilustrasi panorama hangat Kota Surabaya dengan siluet monumen, kubah masjid, dan ombak pesisir">
                  <defs>
                    <linearGradient id="langitSenja" x1="0%" y1="0%" x2="0%" y2="100%">
                      <stop offset="0%" stop-color="#FDFBF7" />
                      <stop offset="65%" stop-color="#F7E8D0" />
                      <stop offset="100%" stop-color="#EFC69B" />
                    </linearGradient>
                    <linearGradient id="lautSurabaya" x1="0%" y1="0%" x2="100%" y2="0%">
                      <stop offset="0%" stop-color="#1D6F82" />
                      <stop offset="55%" stop-color="#2E8B9E" />
                      <stop offset="100%" stop-color="#145564" />
                    </linearGradient>
                  </defs>

                  <!-- Langit Hangat -->
                  <rect width="600" height="270" fill="url(#langitSenja)" />

                  <!-- Aksen Matahari Emas Lembut -->
                  <circle cx="465" cy="105" r="52" fill="#E5B454" opacity="0.35" />
                  <circle cx="465" cy="105" r="34" fill="#E5B454" opacity="0.7" />

                  <!-- Awan Dekoratif Halus -->
                  <path d="M85 95 Q105 72 135 84 Q158 70 182 92 Q198 102 182 112 L92 112 Q72 108 85 95 Z" fill="#FFFFFF" opacity="0.75" />
                  <path d="M310 68 Q326 52 348 60 Q366 52 380 68 L315 68 Z" fill="#FFFFFF" opacity="0.65" />

                  <!-- Siluet Kota Latar Belakang -->
                  <path d="M0 245 L55 245 L55 198 L95 198 L95 225 L145 225 L145 182 L185 182 L185 245 L390 245 L390 205 L435 205 L435 228 L495 228 L495 190 L545 190 L545 220 L600 220 L600 270 L0 270 Z" fill="#E3D4BE" opacity="0.7" />

                  <!-- Kubah Bergaya Religi / Ikonik di Sebelah Kanan -->
                  <path d="M415 245 C415 192, 495 192, 495 245 Z" fill="#1D6F82" opacity="0.88" />
                  <line x1="455" y1="184" x2="455" y2="202" stroke="#C9932B" stroke-width="3" stroke-linecap="round" />
                  <circle cx="455" cy="182" r="3.5" fill="#C9932B" />

                  <!-- Siluet Tugu / Monumen Bergaya Terracotta di Tengah -->
                  <rect x="278" y="222" width="44" height="24" rx="3" fill="#C2593F" />
                  <polygon points="287,222 313,222 305,112 295,112" fill="#A6452E" />
                  <polygon points="295,112 305,112 300,88" fill="#E5B454" />
                  <line x1="291" y1="186" x2="309" y2="186" stroke="#F2CA7E" stroke-width="2" />
                  <line x1="293" y1="152" x2="307" y2="152" stroke="#F2CA7E" stroke-width="2" />

                  <!-- Rimbun Pepohonan Ruang Hijau di Kiri -->
                  <circle cx="95" cy="242" r="24" fill="#3C7A63" opacity="0.85" />
                  <circle cx="122" cy="245" r="19" fill="#4D8F76" opacity="0.85" />
                  <circle cx="68" cy="246" r="17" fill="#2E634F" opacity="0.85" />

                  <!-- Perairan Pesisir Surabaya -->
                  <rect y="268" width="600" height="112" fill="url(#lautSurabaya)" />

                  <!-- Garis Ombak Halus -->
                  <path d="M0 292 Q75 282 150 292 T300 292 T450 292 T600 292" fill="none" stroke="#A7DCE8" stroke-width="2.5" opacity="0.55" />
                  <path d="M0 322 Q90 312 180 322 T360 322 T540 322 T600 322" fill="none" stroke="#F2CA7E" stroke-width="2" opacity="0.45" />
                  <path d="M0 350 Q80 342 160 350 T320 350 T480 350 T600 350" fill="none" stroke="#FFFFFF" stroke-width="2" opacity="0.3" />

                  <!-- Perahu Nelayan / Layar Kecil di Pesisir -->
                  <polygon points="155,274 178,274 174,282 159,282" fill="#C2593F" />
                  <line x1="167" y1="254" x2="167" y2="274" stroke="#FDFBF7" stroke-width="2" />
                  <polygon points="168,256 184,270 168,270" fill="#FDFBF7" opacity="0.9" />
                </svg>
              </div>
              <!-- Lencana Kecil di Pojok Foto Hero -->
              <span class="absolute bottom-3 left-3 px-3 py-1 rounded-full bg-arang/75 text-krem-50 text-[11px] font-medium backdrop-blur-xs">
                Patung Sura &amp; Baya • Kota Surabaya
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== KONTEN UTAMA: FILTER, PENCARIAN & GRID 16 DESTINASI ==================== -->
  <main id="daftar-destinasi" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14">
    <!-- Judul Bagian & Ringkasan Hasil -->
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-7">
      <div>
        <span class="text-xs sm:text-sm font-bold uppercase tracking-wider text-bata-600">
          Direktori Wisata Terkurasi
        </span>
        <h2 class="font-display font-bold text-2xl sm:text-3xl text-arang mt-1">
          16 Destinasi Unggulan di Surabaya
        </h2>
      </div>
      <p id="infoJumlahTampil" class="text-sm text-abu font-medium">
        Menampilkan <span class="font-bold text-arang">16</span> dari <span class="font-bold text-arang">16</span> destinasi
      </p>
    </div>

    <!-- Bilah Pencarian & Filter Kategori -->
    <div class="bg-krem-100 border border-krem-200 rounded-3xl p-4 sm:p-5 mb-8 shadow-2xs space-y-4">
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
        <!-- Input Pencarian Nama / Kecamatan / Kata Kunci -->
        <div class="relative w-full lg:max-w-md">
          <label for="inputPencarian" class="sr-only">Cari nama destinasi atau kecamatan</label>
          <span class="absolute inset-y-0 left-3.5 flex items-center text-abu pointer-events-none">
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <circle cx="11" cy="11" r="8" />
              <line x1="21" y1="21" x2="16.65" y2="16.65" />
            </svg>
          </span>
          <input
            id="inputPencarian"
            type="search"
            placeholder="Cari nama destinasi atau kecamatan (mis. Kenjeran, Gubeng)..."
            class="w-full pl-10 pr-10 py-2.5 rounded-2xl bg-krem-50 border border-krem-300 focus:border-bata-500 focus:ring-2 focus:ring-bata-500/20 outline-none text-sm text-arang placeholder:text-abu/75 transition-all"
          />
          <button
            id="tombolHapusCari"
            type="button"
            title="Bersihkan pencarian"
            class="hidden absolute inset-y-0 right-2.5 items-center justify-center w-7 h-7 my-auto rounded-full text-abu hover:text-arang hover:bg-krem-200 transition-colors cursor-pointer"
            aria-label="Bersihkan pencarian"
          >
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
          </button>
        </div>

        <!-- Tombol Filter Kategori -->
        <div id="wadahFilterKategori" class="flex items-center gap-2 overflow-x-auto pb-1 lg:pb-0" role="group" aria-label="Filter kategori destinasi">
          <button
            type="button"
            data-kategori="Semua"
            class="tombol-kategori px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-bata-600 text-white shadow-xs transition-all cursor-pointer"
          >
            Semua
          </button>
          <button
            type="button"
            data-kategori="Sejarah & Budaya"
            class="tombol-kategori px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-krem-50 text-abu hover:text-arang border border-krem-300 transition-all cursor-pointer"
          >
            Sejarah &amp; Budaya
          </button>
          <button
            type="button"
            data-kategori="Alam & Ruang Hijau"
            class="tombol-kategori px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-krem-50 text-abu hover:text-arang border border-krem-300 transition-all cursor-pointer"
          >
            Alam &amp; Ruang Hijau
          </button>
          <button
            type="button"
            data-kategori="Religi & Ikonik"
            class="tombol-kategori px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-krem-50 text-abu hover:text-arang border border-krem-300 transition-all cursor-pointer"
          >
            Religi &amp; Ikonik
          </button>
          <button
            type="button"
            data-kategori="Hiburan & Pesisir"
            class="tombol-kategori px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-krem-50 text-abu hover:text-arang border border-krem-300 transition-all cursor-pointer"
          >
            Hiburan &amp; Pesisir
          </button>
          <button
            id="tombolFilterBundling"
            type="button"
            aria-pressed="false"
            class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-emas-300/35 text-bata-700 hover:bg-emas-300/55 border border-emas-400/70 transition-all cursor-pointer"
          >
            <svg class="w-3.5 h-3.5 text-bata-600 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z" />
              <line x1="7" y1="7" x2="7.01" y2="7" />
            </svg>
            <span>Ada Bundling Diskon</span>
          </button>
          <button
            id="tombolModeKulineran"
            type="button"
            aria-pressed="false"
            class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-laut-600/10 text-laut-700 hover:bg-laut-600/20 border border-laut-600/30 transition-all cursor-pointer"
          >
            <svg class="w-3.5 h-3.5 text-laut-700 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M3 2v7c0 1.1.9 2 2 2h4a2 2 0 0 0 2-2V2" />
              <path d="M7 2v20" />
              <path d="M21 15V2v0a5 5 0 0 0-5 5v6c0 1.1.9 2 2 2h3Zm0 0v7" />
            </svg>
            <span>Kulineran</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Direktori Kulineran Khas Surabaya (Aktif saat Mode Kulineran dipilih) -->
    <section id="bagianDirektoriKulineran" class="hidden mb-8 space-y-5">
      <div class="bg-gradient-to-r from-laut-600/10 via-krem-100 to-emas-300/25 border border-krem-200 rounded-3xl p-4 sm:p-6 flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div class="space-y-1">
          <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-laut-600 text-white text-[11px] font-bold tracking-wide">
            DIREKTORI KULINERAN 16 DESTINASI
          </span>
          <h3 class="font-display font-bold text-lg sm:text-xl text-arang">
            Cita Rasa Khas Surabaya di Sekitar Setiap Destinasi
          </h3>
          <p class="text-xs sm:text-sm text-abu max-w-2xl">
            Telusuri sajian legendaris seperti Rujak Cingur, Rawon, Lontong Balap, Tahu Tek, Sate Klopo, Semanggi Suroboyo, hingga Lontong Kikil yang terhubung langsung dengan rute 16 destinasi.
          </p>
        </div>
        <button
          id="tombolKembaliGridWisata"
          type="button"
          class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-krem-50 hover:bg-krem-200 text-arang border border-krem-300 text-xs sm:text-sm font-semibold shrink-0 transition-colors cursor-pointer"
        >
          <span>&larr; Kembali ke Tampilan Kartu Wisata</span>
        </button>
      </div>

      <div id="gridKulineran" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
        <!-- Daftar kuliner dirender secara dinamis oleh JavaScript -->
      </div>
    </section>

    <!-- Grid 16 Kartu Destinasi -->
    <div id="gridDestinasi" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5 sm:gap-6">
      <!-- Kartu destinasi dirender secara dinamis oleh JavaScript -->
    </div>

    <!-- Tampilan Kosong Jika Pencarian / Filter Tidak Menemukan Hasil -->
    <div id="statusKosong" class="hidden bg-krem-100 border border-krem-200 rounded-3xl p-10 text-center my-8">
      <div class="w-14 h-14 rounded-2xl bg-bata-500/15 text-bata-600 flex items-center justify-center mx-auto mb-4">
        <svg class="w-7 h-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <circle cx="11" cy="11" r="8" />
          <line x1="21" y1="21" x2="16.65" y2="16.65" />
        </svg>
      </div>
      <h3 class="font-display font-bold text-lg text-arang">Destinasi Tidak Ditemukan</h3>
      <p class="text-sm text-abu mt-1 max-w-md mx-auto">
        Coba gunakan kata kunci nama tempat atau kecamatan yang berbeda, atau reset filter kategori.
      </p>
      <button
        id="tombolResetFilter"
        type="button"
        class="mt-5 inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-bata-600 hover:bg-bata-700 text-white text-sm font-semibold transition-colors cursor-pointer"
      >
        Tampilkan Semua 16 Destinasi
      </button>
    </div>
  </main>

  <!-- ==================== FOOTER ==================== -->
  <footer class="bg-krem-100 border-t border-krem-200 mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
      <div>
        <p class="font-display font-bold text-sm text-arang">Jelajah 16 Destinasi Surabaya</p>
        <p class="text-xs text-abu mt-0.5">
          Informasi jam operasional dan tarif bersifat panduan umum—periksa jadwal resmi saat hari kunjungan.
        </p>
      </div>
      <p class="text-xs font-medium text-abu">
        Kota Pahlawan • Dibuat dengan nuansa hangat pesisir &amp; budaya
      </p>
    </div>
  </footer>

  <!-- ==================== MODAL DETAIL DESTINASI ==================== -->
  <div
    id="modalDetail"
    class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-arang/60 backdrop-blur-xs overflow-y-auto"
    role="dialog"
    aria-modal="true"
    aria-labelledby="judulModalDetail"
  >
    <div class="animasi-modal bg-krem-50 border border-krem-200 rounded-3xl max-w-2xl w-full overflow-hidden shadow-2xl my-auto">
      <!-- Bagian Atas: Ilustrasi SVG + Tombol Tutup -->
      <div class="relative bg-krem-100 border-b border-krem-200">
        <div id="ilustrasiModalDetail" class="w-full h-48 sm:h-56 overflow-hidden"></div>

        <!-- Nomor Urut & Kategori -->
        <div class="absolute top-3.5 left-3.5 flex items-center gap-2">
          <span id="nomorModalDetail" class="px-3 py-1 rounded-full bg-arang/85 text-krem-50 text-xs font-bold tracking-wide">
            #01
          </span>
          <span id="kategoriModalDetail" class="px-3 py-1 rounded-full bg-krem-50/95 text-bata-700 border border-krem-300 text-xs font-semibold shadow-2xs">
            Sejarah &amp; Budaya
          </span>
        </div>

        <!-- Tombol Tutup Modal -->
        <button
          id="tombolTutupModal"
          type="button"
          class="absolute top-3.5 right-3.5 w-9 h-9 rounded-full bg-krem-50/95 hover:bg-white text-arang border border-krem-300 flex items-center justify-center shadow-sm transition-colors cursor-pointer"
          aria-label="Tutup detail destinasi"
        >
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <line x1="18" y1="6" x2="6" y2="18" />
            <line x1="6" y1="6" x2="18" y2="18" />
          </svg>
        </button>
      </div>

      <!-- Konten Detail Destinasi -->
      <div class="p-5 sm:p-7 space-y-5 max-h-[68vh] overflow-y-auto scroll-halus">
        <div class="flex flex-col sm:flex-row sm:items-start justify-between gap-2">
          <div>
            <h3 id="judulModalDetail" class="font-display font-extrabold text-xl sm:text-2xl text-arang">
              Nama Destinasi
            </h3>
            <p id="lokasiModalDetail" class="text-sm text-abu font-medium flex items-center gap-1.5 mt-1">
              <svg class="w-4 h-4 text-bata-600 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" />
                <circle cx="12" cy="10" r="3" />
              </svg>
              <span>Kecamatan Surabaya</span>
            </p>
          </div>

          <span id="statusTiketModalDetail" class="inline-flex items-center px-3 py-1 rounded-full text-xs font-bold shrink-0 self-start">
            Gratis
          </span>
        </div>

        <!-- Ringkasan Info: Jam / Waktu Terbaik & Perkiraan Biaya -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div class="bg-krem-100 border border-krem-200 rounded-2xl p-3.5">
            <p class="text-[11px] font-bold uppercase tracking-wider text-abu">Jam &amp; Waktu Terbaik</p>
            <p id="waktuModalDetail" class="text-sm font-semibold text-arang mt-1"></p>
          </div>
          <div class="bg-krem-100 border border-krem-200 rounded-2xl p-3.5">
            <p class="text-[11px] font-bold uppercase tracking-wider text-abu">Perkiraan Biaya / Tiket</p>
            <p id="biayaModalDetail" class="text-sm font-semibold text-laut-700 mt-1"></p>
          </div>
        </div>

        <!-- Cerita Sejarah & Daya Tarik -->
        <div class="space-y-1.5">
          <h4 class="font-display font-bold text-sm uppercase tracking-wider text-bata-700">
            Cerita Sejarah &amp; Daya Tarik
          </h4>
          <p id="ceritaModalDetail" class="text-sm sm:text-base text-arang/90 leading-relaxed"></p>
        </div>

        <!-- Penjelasan Kompleks & Terstruktur (Konteks Kota, Arsitektur/Daya Tarik, Panduan & Akses) -->
        <div id="seksiPenjelasanKompleksModal" class="space-y-3.5">
          <!-- Blok 1: Ringkasan Identitas & Latar Belakang Sejarah / Konteks Kota -->
          <div class="bg-krem-100/90 border border-krem-200 rounded-2xl p-4 space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <h4 class="font-display font-bold text-xs sm:text-sm uppercase tracking-wider text-bata-700">
                Latar Belakang Sejarah &amp; Konteks Kota
              </h4>
              <span class="text-[11px] font-semibold text-abu">Profil &amp; Makna</span>
            </div>
            <p id="overviewModalDetail" class="text-xs sm:text-sm font-semibold text-arang leading-relaxed"></p>
            <p id="sejarahKonteksModalDetail" class="text-xs sm:text-sm text-arang/85 leading-relaxed pt-1 border-t border-krem-200/80"></p>
          </div>

          <!-- Blok 2: Daya Tarik Utama, Arsitektur & Lanskap -->
          <div class="bg-krem-100/90 border border-krem-200 rounded-2xl p-4 space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <h4 class="font-display font-bold text-xs sm:text-sm uppercase tracking-wider text-laut-700">
                Daya Tarik Utama, Arsitektur &amp; Lanskap
              </h4>
              <span class="text-[11px] font-semibold text-laut-700">Karakter Ruang</span>
            </div>
            <p id="arsitekturDayaTarikModalDetail" class="text-xs sm:text-sm text-arang/90 leading-relaxed"></p>
            <div id="sorotanPoinModalDetail" class="flex flex-wrap gap-1.5 pt-1"></div>
          </div>

          <!-- Blok 3: Panduan Kunjungan, Akses & Tips Praktis -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div class="bg-krem-100/90 border border-krem-200 rounded-2xl p-4 space-y-1.5">
              <h4 class="font-display font-bold text-xs uppercase tracking-wider text-arang">
                Panduan Kunjungan &amp; Etika
              </h4>
              <p id="panduanKunjunganModalDetail" class="text-xs sm:text-sm text-arang/85 leading-relaxed"></p>
            </div>
            <div class="bg-krem-100/90 border border-krem-200 rounded-2xl p-4 space-y-1.5">
              <h4 class="font-display font-bold text-xs uppercase tracking-wider text-laut-700">
                Akses Rute &amp; Tips Praktis
              </h4>
              <p id="aksesTipsModalDetail" class="text-xs sm:text-sm text-arang/85 leading-relaxed"></p>
            </div>
          </div>
        </div>

        <!-- Tips Kunjungan -->
        <div class="bg-emas-300/20 border border-emas-400/50 rounded-2xl p-4 space-y-1">
          <h4 class="font-display font-bold text-sm text-arang flex items-center gap-1.5">
            <svg class="w-4 h-4 text-emas-500 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <circle cx="12" cy="12" r="10" />
              <line x1="12" y1="16" x2="12" y2="12" />
              <line x1="12" y1="8" x2="12.01" y2="8" />
            </svg>
            <span>Tips Kunjungan</span>
          </h4>
          <p id="tipsModalDetail" class="text-sm text-arang/85 leading-relaxed"></p>
        </div>

        <!-- Blok Rekomendasi Kulineran Sekitar Destinasi di Modal Detail -->
        <div id="seksiKulinerModal" class="bg-laut-600/8 border border-laut-600/25 rounded-2xl p-4 sm:p-5 space-y-3.5">
          <div class="flex flex-wrap items-start justify-between gap-2">
            <div>
              <span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-laut-600 text-white text-[11px] font-bold tracking-wide">
                KULINERAN SEKITAR DESTINASI
              </span>
              <h4 id="namaKulinerModal" class="font-display font-bold text-base sm:text-lg text-arang mt-1.5">
                Nama Sajian Kuliner
              </h4>
            </div>
            <span id="hargaKulinerModal" class="px-3 py-1 rounded-full bg-krem-50 border border-laut-600/30 text-laut-700 text-xs font-extrabold shadow-2xs">
              Rp0
            </span>
          </div>

          <p id="rasaKulinerModal" class="text-xs sm:text-sm text-arang/90 leading-relaxed"></p>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
            <div class="bg-krem-50/90 border border-krem-200 rounded-xl p-3">
              <p class="text-[10px] font-bold uppercase tracking-wider text-abu">Spot / Sentra Terdekat</p>
              <p id="spotKulinerModal" class="font-semibold text-arang mt-0.5"></p>
            </div>
            <div class="bg-krem-50/90 border border-krem-200 rounded-xl p-3">
              <p class="text-[10px] font-bold uppercase tracking-wider text-abu">Waktu Terbaik Berburu Kuliner</p>
              <p id="waktuKulinerModal" class="font-semibold text-laut-700 mt-0.5"></p>
            </div>
          </div>

          <button
            id="tombolTambahKulinerKeRencana"
            type="button"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-laut-600 hover:bg-laut-700 text-white text-xs sm:text-sm font-bold shadow-xs transition-all cursor-pointer"
          >
            <svg id="ikonTombolKuliner" class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="12" y1="5" x2="12" y2="19" />
              <line x1="5" y1="12" x2="19" y2="12" />
            </svg>
            <span id="teksTombolKuliner">Catat Kuliner Ini ke Rencana</span>
          </button>
        </div>

        <!-- Bagian Paket Bundling Diskon di Modal Detail -->
        <div id="seksiBundlingModal" class="bg-gradient-to-br from-emas-300/20 via-krem-100 to-bata-500/10 border border-emas-400/70 rounded-2xl p-4 sm:p-5 space-y-3.5">
          <div class="flex flex-wrap items-start justify-between gap-2">
            <div>
              <span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-bata-600 text-white text-[11px] font-bold tracking-wide">
                PAKET BUNDLING DISKON
              </span>
              <h4 id="namaBundlingModal" class="font-display font-bold text-base sm:text-lg text-arang mt-1.5">
                Nama Paket Bundling
              </h4>
            </div>
            <span id="badgeDiskonModal" class="px-3 py-1 rounded-full bg-emas-400 text-arang text-xs font-extrabold shadow-2xs">
              Hemat 0%
            </span>
          </div>

          <p id="deskripsiBundlingModal" class="text-xs sm:text-sm text-arang/85 leading-relaxed"></p>

          <!-- Daftar Item / Fasilitas Pelengkap dalam Bundling -->
          <div>
            <p class="text-[11px] font-bold uppercase tracking-wider text-abu mb-2">Isi Paket &amp; Fasilitas Bundling</p>
            <ul id="daftarItemBundlingModal" class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs text-arang"></ul>
          </div>

          <!-- Perbandingan Harga Normal vs Harga Bundling Diskon & Nominal Hemat -->
          <div class="bg-krem-50/95 border border-krem-200 rounded-xl p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="space-y-0.5">
              <div class="flex items-center gap-2 text-xs text-abu">
                <span>Harga normal:</span>
                <span id="hargaNormalBundlingModal" class="line-through font-medium">Rp0</span>
              </div>
              <div class="flex items-baseline gap-2">
                <span class="text-xs font-semibold text-arang">Harga bundling:</span>
                <span id="hargaDiskonBundlingModal" class="font-display font-extrabold text-lg sm:text-xl text-bata-700">Rp0</span>
              </div>
            </div>

            <div class="sm:text-right bg-emerald-700/10 border border-emerald-700/20 rounded-xl px-3 py-2">
              <p class="text-[10px] font-bold uppercase tracking-wider text-emerald-900">Langsung Hemat</p>
              <p id="nominalHematBundlingModal" class="font-display font-extrabold text-sm sm:text-base text-emerald-800">Rp0</p>
            </div>
          </div>

          <p id="catatanBundlingModal" class="text-[11px] text-abu leading-relaxed"></p>

          <button
            id="tombolTambahBundlingKeRencana"
            type="button"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emas-400 hover:bg-emas-500 text-arang text-xs sm:text-sm font-extrabold shadow-xs transition-all cursor-pointer"
          >
            <svg id="ikonTombolBundling" class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="12" y1="5" x2="12" y2="19" />
              <line x1="5" y1="12" x2="19" y2="12" />
            </svg>
            <span id="teksTombolBundling">Tambah Bundling ke Rencana</span>
          </button>
        </div>
      </div>

      <!-- Footer Modal: Simpan ke Rencana Perjalanan Saya -->
      <div class="px-5 sm:px-7 py-4 bg-krem-100 border-t border-krem-200 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3">
        <button
          id="tombolBukaItineraryDariModal"
          type="button"
          class="px-4 py-2.5 rounded-xl text-sm font-semibold text-laut-700 hover:bg-krem-200 transition-colors cursor-pointer text-center"
        >
          Lihat Daftar Rencana
        </button>

        <button
          id="tombolSimpanItinerary"
          type="button"
          class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl bg-bata-600 hover:bg-bata-700 text-white text-sm font-semibold shadow-sm transition-all cursor-pointer"
        >
          <svg id="ikonTombolSimpan" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <line x1="12" y1="5" x2="12" y2="19" />
            <line x1="5" y1="12" x2="19" y2="12" />
          </svg>
          <span id="teksTombolSimpan">Simpan ke Rencana Perjalanan Saya</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== DRAWER / PANEL RENCANA PERJALANAN SAYA (ITINERARY) ==================== -->
  <div
    id="backdropItinerary"
    class="fixed inset-0 z-40 hidden bg-arang/50 backdrop-blur-xs transition-opacity"
    aria-hidden="true"
  ></div>

  <aside
    id="panelItinerary"
    class="fixed top-0 right-0 z-50 h-full w-full max-w-md bg-krem-50 border-l border-krem-200 shadow-2xl translate-x-full transition-transform duration-300 ease-out flex flex-col"
    role="dialog"
    aria-modal="true"
    aria-labelledby="judulPanelItinerary"
  >
    <!-- Header Panel Itinerary -->
    <div class="px-5 py-4 bg-krem-100 border-b border-krem-200 flex items-center justify-between gap-3">
      <div>
        <span class="text-[11px] font-bold uppercase tracking-wider text-laut-600">Itinerary Interaktif</span>
        <h2 id="judulPanelItinerary" class="font-display font-bold text-lg text-arang">
          Rencana Perjalanan Saya
        </h2>
      </div>
      <button
        id="tombolTutupItinerary"
        type="button"
        class="w-9 h-9 rounded-full bg-krem-50 hover:bg-krem-200 text-arang border border-krem-300 flex items-center justify-center transition-colors cursor-pointer"
        aria-label="Tutup panel rencana perjalanan"
      >
        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <line x1="18" y1="6" x2="6" y2="18" />
          <line x1="6" y1="6" x2="18" y2="18" />
        </svg>
      </button>
    </div>

    <!-- Ringkasan Singkat Rencana -->
    <div class="px-5 py-3 bg-laut-600/10 border-b border-krem-200 flex items-center justify-between text-xs sm:text-sm">
      <span class="text-arang font-medium">
        Total destinasi dipilih: <strong id="jumlahItemItinerary" class="text-laut-700 font-bold">0</strong>
      </span>
      <button
        id="tombolKosongkanItinerary"
        type="button"
        class="hidden text-bata-600 hover:text-bata-700 font-semibold underline underline-offset-2 cursor-pointer"
      >
        Kosongkan semua
      </button>
    </div>

    <!-- Kalkulasi Biaya Normal, Harga Bundling Diskon & Total Hemat -->
    <div id="ringkasanBiayaItinerary" class="px-5 py-3.5 bg-krem-100/90 border-b border-krem-200 space-y-1.5 text-xs">
      <div class="flex items-center justify-between text-abu">
        <span>Total estimasi harga normal</span>
        <span id="totalNormalItinerary" class="line-through font-semibold">Rp0</span>
      </div>
      <div class="flex items-center justify-between text-arang">
        <span class="font-semibold">Total harga (termasuk bundling aktif)</span>
        <span id="totalBundlingItinerary" class="font-display font-extrabold text-sm text-bata-700">Rp0</span>
      </div>
      <div class="flex items-center justify-between pt-1 border-t border-krem-200/80 text-emerald-900">
        <span class="font-semibold">Total hemat bundling</span>
        <span id="totalHematItinerary" class="font-display font-extrabold text-sm text-emerald-800">Rp0</span>
      </div>
    </div>

    <!-- Daftar Destinasi Tersimpan -->
    <div id="daftarItemItinerary" class="flex-1 overflow-y-auto scroll-halus p-5 space-y-3">
      <!-- Diperbarui secara dinamis oleh JavaScript -->
    </div>

    <!-- Footer Panel Itinerary -->
    <div class="p-5 bg-krem-100 border-t border-krem-200 space-y-2.5">
      <button
        id="tombolSalinItinerary"
        type="button"
        class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-laut-600 hover:bg-laut-700 disabled:opacity-45 disabled:pointer-events-none text-white text-sm font-semibold transition-colors cursor-pointer"
      >
        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <rect x="9" y="9" width="13" height="13" rx="2" ry="2" />
          <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
        </svg>
        <span>Salin Ringkasan Rencana</span>
      </button>
      <p id="statusSalinItinerary" class="text-center text-xs text-laut-700 font-medium min-h-4"></p>
    </div>
  </aside>

  <!-- Notifikasi Toast Melayang -->
  <div
    id="toastNotifikasi"
    class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[60] pointer-events-none opacity-0 translate-y-3 transition-all duration-200 px-4 py-2.5 rounded-2xl bg-arang text-krem-50 text-xs sm:text-sm font-semibold shadow-xl flex items-center gap-2 max-w-[90vw]"
    role="status"
    aria-live="polite"
  >
    <span class="w-2 h-2 rounded-full bg-emas-400 shrink-0"></span>
    <span id="teksToast">Pesan notifikasi</span>
  </div>

  <!-- ==================== JAVASCRIPT APLIKASI ==================== -->
  <script>
    /**
     * Data 16 Destinasi Unggulan di Kota Surabaya.
     * Setiap item memuat foto publik Wikimedia Commons beserta cadangan & ilustrasi SVG fallback,
     * serta field penjelasan mendalam (overview, historyAndContext, architectureAndHighlights,
     * visitorGuide, accessibilityAndTips).
     */
    const DESTINASI_SURABAYA = [
      {
        id: 'dest-01',
        nomor: '01',
        nama: 'Tugu Pahlawan & Museum 10 Nopember',
        kategori: 'Sejarah & Budaya',
        kecamatan: 'Bubutan',
        ringkasan: 'Monumen ikonik setinggi 41,15 meter dan museum bawah tanah yang mengenang Pertempuran Surabaya.',
        overview: 'Kompleks memorial nasional di jantung Bubutan yang menyatukan monumen paku terbalik setinggi 41,15 meter dengan museum bawah tanah berisi artefak dan narasi visual Pertempuran 10 Nopember 1945.',
        historyAndContext: 'Dibangun di atas bekas lahan Gedung Kempetai masa pendudukan Jepang, monumen ini diresmikan pada 10 Nopember 1952 untuk mengabadikan perlawanan rakyat Surabaya, laskar, pemuda, dan ulama dalam mempertahankan kemerdekaan.',
        architectureAndHighlights: 'Bentuk tugu beruas menyerupai paku terbalik dengan proporsi geometris tegas, diapit halaman luas yang teduh, serta ruang museum bawah tanah yang menghadirkan diorama, koleksi senjata/dokumen perjuangan, dan simulasi suasana pertempuran.',
        visitorGuide: 'Mulai kunjungan dari area pelataran luar untuk membaca konteks monumen, lalu lanjutkan ke museum bawah tanah secara berurutan. Jaga ketenangan di ruang pamer, hindari menyentuh koleksi display, dan ikuti jalur keluar-masuk pengunjung.',
        accessibilityAndTips: 'Mudah dijangkau dari arah pusat kota (Jl. Pahlawan / Bubutan) menggunakan kendaraan pribadi, angkutan kota, maupun transportasi daring. Datang pukul 08.00–10.30 WIB untuk cahaya pagi yang ideal memotret siluet tugu dan suasana taman yang lebih sejuk.',
        waktuTerbaik: '08.00 – 11.00 WIB atau 15.30 – 17.30 WIB',
        statusTiket: 'Bertiket',
        biaya: 'Rp5.000 – Rp10.000 per orang (tarif umum terjangkau)',
        cerita: 'Berdiri megah di bekas lokasi Gedung Kempetai masa kolonial, Tugu Pahlawan melambangkan semangat arek-arek Suroboyo mempertahankan kemerdekaan pada 10 Nopember 1945. Di bawah pelataran terdapat museum yang menyimpan koleksi artefak, diorama, serta rekaman suara perjuangan.',
        tips: 'Datang pada pagi hari untuk suasana taman yang teduh dan foto arsitektur yang lebih leluasa sebelum siang terik.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Tugu_Pahlawan_Surabaya.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Tugu_Pahlawan.jpg?width=800',
        temaIlustrasi: 'monumen',
        kuliner: {
          menu: 'Lontong Balap & Es Kelapa Muda Bubutan',
          kisaranHarga: 'Rp15.000 – Rp25.000',
          spot: 'Sekitar Jl. Kranggan & koridor Bubutan',
          waktuBerburu: '09.00 – 14.00 WIB (siang hari setelah keliling museum)',
          catatanRasa: 'Paduan lontong, kecambah segar, lentho gurih, dan kuah petis yang ringan serta menyegarkan.'
        },
        bundling: {
          nama: 'Bundling Napak Tilas Pahlawan & Sejarah',
          diskonPersen: 25,
          hargaNormal: 40000,
          hargaDiskon: 30000,
          deskripsi: 'Tiket masuk terusan Museum 10 Nopember & Tugu Pahlawan ditambah panduan audio/ringkasan rute bersejarah sekitar Bubutan.',
          items: ['Tiket masuk Tugu Pahlawan & Museum 10 Nopember', 'Panduan rute sejarah Bubutan', 'Peta saku & stiker edisi terbatas', 'Voucher minuman dingin area taman'],
          catatan: 'Berlaku untuk kunjungan individu pada jam operasional museum; tidak termasuk parkir kendaraan.'
        }
      },
      {
        id: 'dest-02',
        nomor: '02',
        nama: 'Kawasan Kota Lama Surabaya',
        kategori: 'Sejarah & Budaya',
        kecamatan: 'Pabean Cantikan & Krembangan',
        ringkasan: 'Koridor bangunan bersejarah bergaya kolonial, Tionghoa, dan Arab dengan tata jalan yang direvitalisasi.',
        overview: 'Kawasan cagar budaya di Surabaya Utara yang menampilkan wajah kota dagang bersejarah melalui deretan bangunan lama, lorong tematik, dan penataan ruang pejalan kaki yang ramah wisatawan.',
        historyAndContext: 'Sejak masa pelabuhan lama dan jalur niaga Kalimas, wilayah sekitar Pabean Cantikan dan Krembangan tumbuh sebagai pusat perdagangan lintas etnis dan budaya yang membentuk karakter kosmopolitan Surabaya.',
        architectureAndHighlights: 'Perpaduan arsitektur Indis/kolonial berventilasi tinggi, fasad ruko bergaya Tionghoa, serta nuansa kawasan Arab dan kampung tua dengan kabel utilitas yang ditata serta titik penanda sejarah di sepanjang koridor.',
        visitorGuide: 'Susuri koridor secara bertahap agar tidak kelelahan, perhatikan rambu pejalan kaki dan jalur kendaraan yang melintas, serta hormati aktivitas warga dan pelaku usaha lokal di sepanjang jalan.',
        accessibilityAndTips: 'Dapat diakses dari koridor Jembatan Merah, Rajawali, maupun Kembang Jepun menggunakan mobil, sepeda motor, atau ojek daring. Waktu terbaik adalah pukul 16.00–20.30 WIB saat terik mereda dan pencahayaan lampu menonjolkan fasad bangunan.',
        waktuTerbaik: '16.00 – 20.30 WIB (sore hingga malam lampu menyala)',
        statusTiket: 'Gratis',
        biaya: 'Gratis masuk kawasan; biaya tambahan untuk museum atau kuliner',
        cerita: 'Kawasan ini menjadi saksi perjalanan Surabaya sebagai bandar niaga penting sejak berabad lalu. Deretan fasad klasik, bangunan kantor dagang lama, serta gang bersejarah di sekitarnya menghadirkan nuansa masa lalu yang hidup di tengah kota modern.',
        tips: 'Gunakan alas kaki yang nyaman untuk berjalan kaki menyusuri titik-titik bangunan bersejarah dan siapkan payung lipat saat musim hujan.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Tunjungan_Siola_Surabaya_Pusat_(Central_Surabaya).jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Museum_House_Of_Sampoerna.jpg?width=800',
        temaIlustrasi: 'kota-lama',
        kuliner: {
          menu: 'Sate Klopo & Es Sinom Kota Lama',
          kisaranHarga: 'Rp18.000 – Rp30.000',
          spot: 'Sekitar Jl. Kembang Jepun & Pabean Cantikan',
          waktuBerburu: '16.30 – 20.30 WIB (sore hingga malam hari)',
          catatanRasa: 'Sate daging panggang berbalut parutan kelapa berbumbu rempah yang harum, cocok dipadu es sinom asam-manis.'
        },
        bundling: {
          nama: 'Bundling Jelajah Senja Kota Lama & Kuliner',
          diskonPersen: 20,
          hargaNormal: 50000,
          hargaDiskon: 40000,
          deskripsi: 'Paket hemat cicip kudapan khas kawasan Kota Lama serta akses spot foto heritage dan panduan jalur jalan kaki.',
          items: ['Paket kudapan tradisional & kopi/teh hangat', 'Panduan rute bangunan cagar budaya', 'Kartu pos ilustrasi Kota Lama', 'Diskon mitra kuliner terpilih'],
          catatan: 'Berlaku setiap hari pukul 16.00–20.30 WIB selama stok paket tersedia.'
        }
      },
      {
        id: 'dest-03',
        nomor: '03',
        nama: 'House of Sampoerna',
        kategori: 'Sejarah & Budaya',
        kecamatan: 'Pabean Cantikan',
        ringkasan: 'Kompleks bangunan bergaya Belanda tahun 1864 yang memadukan museum sejarah tembakau dan galeri seni.',
        overview: 'Destinasi budaya dan sejarah di kawasan utara kota yang menempati bangunan bergaya kolonial Belanda abad ke-19, menyajikan kisah sejarah kretek dan pameran seni rupa.',
        historyAndContext: 'Bangunan utama yang berdiri sejak 1864 ini sempat difungsikan sebagai panti asuhan sebelum akhirnya dijadikan museum dan pusat kegiatan seni yang turut merawat memori industri dan kehidupan kota lama Surabaya.',
        architectureAndHighlights: 'Ciri khas fasad klasik bergaya Belanda dengan kolom tinggi, atap pelana luas, tata ruang dalam yang lapang, serta galeri seni rupa yang menghadirkan pameran berkala dan area edukasi.',
        visitorGuide: 'Masuk dengan tertib melalui pintu utama, jaga suara agar tetap pelan di dalam ruang galeri dan museum, serta patuhi ketentuan pemotretan bila ada karya atau pameran tertentu yang membatasinya.',
        accessibilityAndTips: 'Berlokasi di kawasan Taman Sampoerna / Pabean Cantikan yang mudah dicapai dengan kendaraan pribadi maupun transportasi daring; dapat digabungkan dengan rute ke Kota Lama. Kunjungi antara pukul 09.00–15.30 WIB saat cahaya alami masuk optimal ke ruang pamer.',
        waktuTerbaik: '09.00 – 16.00 WIB',
        statusTiket: 'Gratis',
        biaya: 'Gratis kunjungan museum dan galeri',
        cerita: 'Dengan pilar-pilar putih tinggi dan arsitektur kolonial yang terawat, House of Sampoerna menyimpan kisah perjalanan industri kretek lokal serta ruang pamer seni rupa kontemporer yang kerap berganti temanya.',
        tips: 'Perhatikan aturan berpakaian rapi dan ketenangan di area pameran dalam ruangan serta galeri seni.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Museum_House_Of_Sampoerna.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Koleksi_House_Of_Sampoerna.jpg?width=800',
        temaIlustrasi: 'kolonial',
        kuliner: {
          menu: 'Kopi Susu Klasik & Kue Lapis Pabean',
          kisaranHarga: 'Rp15.000 – Rp28.000',
          spot: 'Kedai sekitar Pabean Cantikan & Jl. Rajawali',
          waktuBerburu: '10.00 – 15.30 WIB (jeda kunjungan galeri)',
          catatanRasa: 'Aroma kopi sangrai yang hangat bertemu manis lembut kue tradisional sebagai teman santai di tengah kota tua.'
        },
        bundling: {
          nama: 'Bundling Galeri Kolonial & Kopi Pabean',
          diskonPersen: 20,
          hargaNormal: 45000,
          hargaDiskon: 36000,
          deskripsi: 'Paket pelengkap kunjungan museum dan galeri dengan sajian minuman pendamping serta buku saku arsitektur kolonial.',
          items: ['Pendampingan tur singkat galeri seni', 'Voucher minuman segar di area pendamping', 'Buklet ringkasan sejarah bangunan 1864', 'Catatan rute ke Kota Lama'],
          catatan: 'Masuk area museum utama tetap gratis; bundling mencakup layanan pelengkap & sajian pendamping.'
        }
      },
      {
        id: 'dest-04',
        nomor: '04',
        nama: 'Gedung Siola (Museum Surabaya)',
        kategori: 'Sejarah & Budaya',
        kecamatan: 'Genteng',
        ringkasan: 'Bangunan ikonik di Jalan Tunjungan yang menyimpan perjalanan sejarah pemerintahan dan tokoh Surabaya.',
        overview: 'Pusat dokumentasi sejarah kota di Jalan Tunjungan yang memadukan jejak bangunan komersial bersejarah dengan koleksi Museum Surabaya mengenai perjalanan pemerintahan dan dinamika warga.',
        historyAndContext: 'Gedung ini lekat dengan memori belanja dan aktivitas perkotaan di koridor Tunjungan sejak era kolonial hingga pascakemerdekaan, sebelum bertransformasi menjadi ruang publik dan museum sejarah kota.',
        architectureAndHighlights: 'Menempati sudut strategis koridor Jalan Tunjungan dengan massa bangunan bersejarah dan ruang pamer koleksi benda bersejarah, arsip foto, serta kisah tokoh-tokoh yang berperan dalam perkembangan Surabaya.',
        visitorGuide: 'Lakukan registrasi pengunjung sesuai prosedur di lokasi, ikuti alur pamer secara runtut, dan jaga kebersihan serta ketertiban selama berada di dalam gedung maupun area selasar.',
        accessibilityAndTips: 'Terletak tepat di poros Jalan Tunjungan yang dilalui berbagai rute angkutan umum, bus kota, dan transportasi daring. Datang pada pagi menjelang siang atau padukan dengan jalan sore di koridor Tunjungan saat lalu lintas santai.',
        waktuTerbaik: '09.00 – 15.00 WIB (hari kerja / sesuai jadwal buka)',
        statusTiket: 'Gratis',
        biaya: 'Gratis (pendaftaran pengunjung di lokasi)',
        cerita: 'Gedung Siola memiliki sejarah panjang sejak era pusat perbelanjaan klasik sebelum menjadi ruang publik dan Museum Surabaya. Di dalamnya tersimpan koleksi benda bersejarah, foto perkembangan kota, serta kisah perjalanan Kota Pahlawan.',
        tips: 'Padukan kunjungan ke Siola dengan berjalan santai di sepanjang Jalan Tunjungan pada sore hari.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Tunjungan_Siola_di_2022.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Tunjungan_Siola_Surabaya_Pusat_(Central_Surabaya).jpg?width=800',
        temaIlustrasi: 'museum',
        kuliner: {
          menu: 'Rawon Setan & Es Teh Tunjungan',
          kisaranHarga: 'Rp25.000 – Rp42.000',
          spot: 'Koridor Jl. Tunjungan & Genteng',
          waktuBerburu: '13.00 – 16.00 WIB atau malam hari',
          catatanRasa: 'Kuah kluwek hitam pekat yang kaya rempah dengan potongan daging empuk dan sambal pedas khas Surabaya.'
        },
        bundling: {
          nama: 'Bundling Tunjungan Heritage Walk',
          diskonPersen: 22,
          hargaNormal: 45000,
          hargaDiskon: 35000,
          deskripsi: 'Kombinasi panduan jelajah Jalan Tunjungan & Museum Surabaya lengkap dengan camilan sore dan stiker kota.',
          items: ['Panduan jalur sejarah Jalan Tunjungan', 'Paket camilan lokal & air mineral', 'Daftar spot foto fasad klasik', 'Kartu ringkasan tokoh Surabaya'],
          catatan: 'Dapat digunakan pada jam operasional Museum Surabaya dan koridor Tunjungan.'
        }
      },
      {
        id: 'dest-05',
        nomor: '05',
        nama: 'Taman Bungkul',
        kategori: 'Alam & Ruang Hijau',
        kecamatan: 'Wonokromo',
        ringkasan: 'Ruang terbuka hijau populer di pusat kota dengan pepohonan rindang, jalur pejalan kaki, dan sentra kuliner.',
        overview: 'Taman kota ikonik di Jalan Raya Darmo yang menjadi ruang rekreasi warga, jalur olahraga ringan, serta titik berkumpul kuliner lokal di tengah aktivitas perkotaan Surabaya.',
        historyAndContext: 'Kawasan taman ini tumbuh seiring pengembangan koridor hijau Jalan Raya Darmo dan menjadi simbol transformasi ruang terbuka publik Surabaya yang memadukan fungsi ekologis, sosial, dan ekonomi rakyat.',
        architectureAndHighlights: 'Kanopi pepohonan peneduh yang matang, plaza terbuka, jalur pejalan kaki dan akses ramah difabel, area duduk santai, serta zona kuliner yang tertata di sekitar kawasan.',
        visitorGuide: 'Gunakan jalur pejalan kaki dan area duduk yang tersedia, buang sampah pada tempatnya, serta perhatikan arus lalu lintas di sekeliling jalan raya saat menyeberang.',
        accessibilityAndTips: 'Sangat mudah diakses melalui Jalan Raya Darmo dari arah utara maupun selatan kota dengan angkutan umum dan transportasi daring. Pilih pukul 06.00–08.30 WIB untuk udara segar atau 16.30–20.30 WIB untuk suasana santai malam.',
        waktuTerbaik: '06.00 – 09.00 WIB atau 16.00 – 21.00 WIB',
        statusTiket: 'Gratis',
        biaya: 'Gratis masuk taman; biaya sesuai kuliner yang dibeli',
        cerita: 'Terletak di jantung Jalan Raya Darmo, Taman Bungkul menjadi ruang interaksi warga lintas usia. Rindangnya tajuk pepohonan tua memberikan keteduhan alami yang menjadi ciri khas ruang publik ramah keluarga di Surabaya.',
        tips: 'Sangat pas untuk olahraga pagi di akhir pekan atau bersantai sore sambil mencicipi jajanan khas sekitar.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Taman_Bungkul.JPG?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Surabaya_Zoo.JPG?width=800',
        temaIlustrasi: 'taman',
        kuliner: {
          menu: 'Tahu Tek, Nasi Goreng Jancuk & Es Dawet',
          kisaranHarga: 'Rp15.000 – Rp28.000',
          spot: 'Sentra Kuliner Jl. Raya Darmo / Taman Bungkul',
          waktuBerburu: '07.00 – 09.00 WIB atau 17.30 – 21.30 WIB',
          catatanRasa: 'Tahu goreng, kentang, lontong, dan tauge disiram bumbu kacang petis gurih dengan sensasi pedas yang nendang.'
        },
        bundling: {
          nama: 'Bundling Santai Taman & Kuliner Darmo',
          diskonPersen: 25,
          hargaNormal: 40000,
          hargaDiskon: 30000,
          deskripsi: 'Paket hemat jajanan khas sekitar Taman Bungkul beserta minuman segar untuk teman bersantai di bawah pohon rindang.',
          items: ['Voucher kuliner jajanan sekitar taman', 'Minuman dingin penyegar', 'Alas duduk lipat ringan (pinjam/hemat)', 'Rekomendasi rute kuliner malam'],
          catatan: 'Akses masuk taman gratis; paket berlaku untuk menu pilihan di tenant mitra.'
        }
      },
      {
        id: 'dest-06',
        nomor: '06',
        nama: 'Hutan Bambu & Taman Harmoni Keputih',
        kategori: 'Alam & Ruang Hijau',
        kecamatan: 'Sukolilo',
        ringkasan: 'Hamparan rumpun bambu tinggi dan taman bunga warna-warni yang asri di kawasan Surabaya Timur.',
        overview: 'Ruang hijau tematik di Surabaya Timur yang menggabungkan keteduhan lorong bambu menjulang dengan hamparan taman bunga dan lanskap terbuka yang menenangkan.',
        historyAndContext: 'Dikembangkan sebagai bagian dari penguatan sabuk hijau dan ruang rekreasi edukatif di sisi timur kota, kawasan ini memanfaatkan lahan bekas pemanfaatan ruang kota menjadi taman yang asri dan fotogenik.',
        architectureAndHighlights: 'Deretan rumpun bambu yang membentuk kanopi alami, jalur setapak taman, hamparan tanaman hias berwarna cerah, serta sudut-sudut lanskap terbuka yang menjadi favorit pencinta fotografi alam.',
        visitorGuide: 'Tetap berada di jalur setapak taman agar tidak menginjak tanaman hias atau akar bambu, jaga kebersihan, dan hindari mematahkan ranting maupun daun.',
        accessibilityAndTips: 'Berada di kawasan Keputih, Sukolilo, mudah dicapai lewat jalur Surabaya Timur dengan kendaraan pribadi atau transportasi daring. Datang pukul 07.00–09.30 WIB agar terhindar dari panas terik siang dan mendapat cahaya alami terbaik.',
        waktuTerbaik: '07.00 – 10.00 WIB atau 15.30 – 17.30 WIB',
        statusTiket: 'Gratis',
        biaya: 'Gratis masuk area taman',
        cerita: 'Berada di sisi timur kota, kawasan ini menyatukan keteduhan lorong bambu dengan hamparan taman tematik yang tertata rapi. Suasana hijau yang lapang menjadikannya lokasi favorit untuk jalan santai dan fotografi alam.',
        tips: 'Datang sebelum pukul 09.30 pagi agar cahaya matahari menembus sela-sela bambu dengan lembut dan udara masih sejuk.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Ekowisata_Mangrove_Wonorejo.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Taman_Bungkul.JPG?width=800',
        temaIlustrasi: 'bambu',
        kuliner: {
          menu: 'Semanggi Suroboyo & Kerupuk Puli',
          kisaranHarga: 'Rp12.000 – Rp22.000',
          spot: 'Sekitar Sukolilo & Keputih',
          waktuBerburu: '08.30 – 11.00 WIB atau sore hari',
          catatanRasa: 'Daun semanggi kukus lembut berpadu saus ketela/kacang gurih manis dan kerupuk puli yang renyah.'
        },
        bundling: {
          nama: 'Bundling Pagi Asri Bambu & Taman Harmoni',
          diskonPersen: 20,
          hargaNormal: 35000,
          hargaDiskon: 28000,
          deskripsi: 'Paket jalan pagi di kawasan Surabaya Timur dilengkapi air mineral, buah potong/roti, dan panduan spot foto taman.',
          items: ['Air mineral & snack pagi sehat', 'Panduan titik foto lorong bambu & taman', 'Tisu basah & kantong sampah saku', 'Rute lanjutan ke Kebun Bibit Wonorejo'],
          catatan: 'Terbaik digunakan pada sesi pagi pukul 07.00–10.00 WIB.'
        }
      },
      {
        id: 'dest-07',
        nomor: '07',
        nama: 'Kebun Bibit Wonorejo',
        kategori: 'Alam & Ruang Hijau',
        kecamatan: 'Rungkut',
        ringkasan: 'Taman kota luas dengan danau tenang, jalur joging, dan koleksi tanaman peneduh di Surabaya Timur.',
        overview: 'Ruang terbuka hijau berhawa sejuk di kawasan Wonorejo, Rungkut, yang memadukan danau tenang, jalur pejalan kaki dan joging, serta koleksi pepohonan peneduh yang ramah keluarga.',
        historyAndContext: 'Bermula sebagai area pembibitan tanaman untuk kebutuhan penghijauan kota, taman ini berkembang menjadi ruang publik terbuka yang membantu penyerapan air dan menyediakan tempat beraktivitas santai bagi warga Surabaya Timur.',
        architectureAndHighlights: 'Area danau buatan yang dikelilingi pepohonan rindang, jalur joging dan jalan santai yang lebar, spot duduk keluarga, serta beragam jenis tanaman pelindung dan hias.',
        visitorGuide: 'Gunakan jalur yang sesuai antara pejalan kaki dan pelari, awasi anak-anak saat berada di dekat tepi danau, serta bawa kembali sampah ke tempat pembuangan yang tersedia.',
        accessibilityAndTips: 'Dapat ditempuh melalui jalur Wonorejo / Rungkut dengan kendaraan pribadi maupun transportasi daring. Kunjungi pada pagi hari (06.30–09.30 WIB) atau sore (16.00–17.30 WIB) dengan membawa air minum pribadi.',
        waktuTerbaik: '06.30 – 10.00 WIB atau 16.00 – 17.30 WIB',
        statusTiket: 'Gratis',
        biaya: 'Gratis masuk kawasan',
        cerita: 'Awalnya berfungsi sebagai pusat pembibitan tanaman kota, Kebun Bibit Wonorejo berkembang menjadi ruang hijau yang teduh dengan danau buatan dan lintasan santai yang nyaman bagi keluarga.',
        tips: 'Bawa botol minum sendiri dan kenakan topi ringan bila beraktivitas menjelang siang.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Taman_Bungkul.JPG?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Ekowisata_Mangrove_Wonorejo.jpg?width=800',
        temaIlustrasi: 'danau',
        kuliner: {
          menu: 'Penyetan Tempe/Ayam & Es Blewah Rungkut',
          kisaranHarga: 'Rp16.000 – Rp30.000',
          spot: 'Warung sekitar Jl. Wonorejo & Rungkut',
          waktuBerburu: '09.30 – 12.00 WIB atau 16.30 – 19.00 WIB',
          catatanRasa: 'Sambal terasi ulek segar yang pedas-gurih berpadu lauk hangat dan segarnya es blewah.'
        },
        bundling: {
          nama: 'Bundling Piknik Keluarga Kebun Bibit',
          diskonPersen: 24,
          hargaNormal: 50000,
          hargaDiskon: 38000,
          deskripsi: 'Paket piknik santai di tepi danau berisi kudapan keluarga, minuman segar, dan panduan aktivitas ruang terbuka.',
          items: ['Paket kudapan ringan untuk 2 orang', '2 botol minuman dingin', 'Panduan jalur joging & area bermain', 'Akses prioritas mitra sekitar lokasi'],
          catatan: 'Cocok untuk kunjungan pagi atau sore hari bersama keluarga.'
        }
      },
      {
        id: 'dest-08',
        nomor: '08',
        nama: 'Ekowisata Mangrove Wonorejo',
        kategori: 'Alam & Ruang Hijau',
        kecamatan: 'Rungkut',
        ringkasan: 'Kawasan konservasi hutan bakau di pesisir timur dengan jalur papan kayu dan wisata perahu menyusuri muara.',
        overview: 'Kawasan konservasi pesisir di timur Surabaya yang menawarkan pengalaman berjalan di atas jalur papan kayu di tengah hutan mangrove serta wisata perahu menuju muara.',
        historyAndContext: 'Dikembangkan untuk melindungi garis pantai timur Surabaya dari abrasi sekaligus mengedukasi masyarakat mengenai pentingnya ekosistem mangrove bagi keanekaragaman hayati pesisir.',
        architectureAndHighlights: 'Jalur papan kayu (*boardwalk*) yang membelah rimbunan bakau, dermaga wisata perahu, menara/sudut pandang lanskap pesisir, serta vegetasi bakau yang menjadi habitat burung dan satwa rawa.',
        visitorGuide: 'Ikuti instruksi petugas dan kenakan pelampung saat menaiki perahu, berjalanlah hati-hati di papan kayu terutama saat lembap, dan hindari membuang apa pun ke perairan.',
        accessibilityAndTips: 'Terletak di ujung timur jalur Wonorejo, Rungkut, dengan area parkir di pintu masuk kawasan. Berangkatlah pagi hari (07.30–10.00 WIB) atau sore (15.00–17.00 WIB) dengan topi, tabir surya, dan alas kaki tertutup yang nyaman.',
        waktuTerbaik: '07.30 – 10.30 WIB atau 15.00 – 17.00 WIB',
        statusTiket: 'Bertiket',
        biaya: 'Tiket masuk & paket perahu mulai Rp10.000 – Rp35.000-an',
        cerita: 'Ekowisata Mangrove Wonorejo berperan penting menjaga ekosistem pesisir timur Surabaya sekaligus menjadi sarana edukasi lingkungan. Pengunjung dapat menyusuri jalur kayu di tengah rimbun bakau atau naik perahu menuju muara.',
        tips: 'Gunakan tabir surya dan sepatu yang nyaman untuk berjalan di atas jalur papan kayu.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Ekowisata_Mangrove_Wonorejo.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Pantai_Kenjeran,_Surabaya,_Indonesia.jpg?width=800',
        temaIlustrasi: 'mangrove',
        kuliner: {
          menu: 'Kupang Lontong & Sate Kerang Pesisir Timur',
          kisaranHarga: 'Rp15.000 – Rp25.000',
          spot: 'Jalur pesisir Wonorejo – Rungkut',
          waktuBerburu: '10.30 – 14.00 WIB (setelah susur bakau)',
          catatanRasa: 'Kupang kecil lembut dengan kuah petis bawang dan perasan jeruk nipis serta sate kerang yang manis-gurih.'
        },
        bundling: {
          nama: 'Bundling Susur Bakau & Perahu Muara',
          diskonPersen: 20,
          hargaNormal: 60000,
          hargaDiskon: 48000,
          deskripsi: 'Bundling tiket masuk kawasan mangrove, tiket perahu menyusuri jalur bakau, dan air mineral segar.',
          items: ['Tiket masuk Ekowisata Mangrove', 'Tiket perahu susur mangrove', 'Air mineral dingin', 'Lembar info jenis pohon bakau'],
          catatan: 'Operasional perahu menyesuaikan kondisi pasang surut air dan cuaca.'
        }
      },
      {
        id: 'dest-09',
        nomor: '09',
        nama: 'Masjid Nasional Al-Akbar Surabaya',
        kategori: 'Religi & Ikonik',
        kecamatan: 'Jambangan',
        ringkasan: 'Masjid megah berkubah biru-hijau dengan menara tinggi dan menara pandang untuk melihat panorama kota.',
        overview: 'Masjid raya berskala besar di Surabaya Selatan yang memadukan arsitektur kubah berlapis unik, pelataran luas, fasilitas edukasi/ibadah, serta menara pandang panorama kota.',
        historyAndContext: 'Gagasan pembangunannya mulai dirintis pada era 1970-an dan diresmikan pada tahun 2000 sebagai pusat ibadah, syiar keislaman, dan kegiatan sosial masyarakat di Jawa Timur.',
        architectureAndHighlights: 'Kubah utama berbentuk setengah bola yang dikelilingi empat kubah kecil dan satu kubah piramidal dengan aksen warna biru-hijau, pilar-pilar geometris berornamen kaligrafi, pelataran luas, serta menara setinggi sekitar 99 meter.',
        visitorGuide: 'Kenakan pakaian sopan dan menutup aurat, lepas alas kaki sebelum memasuki area berkarpet/suci, jaga ketenangan di ruang ibadah, dan utamakan kekhusyukan saat waktu salat berjamaah.',
        accessibilityAndTips: 'Berlokasi di kawasan Pagesangan / Jambangan dekat jalur utama selatan kota dan mudah dijangkau kendaraan pribadi maupun transportasi daring. Datang pagi setelah Subuh/Duha atau sore menjelang malam agar suasana lebih teduh dan antrean menara pandang lebih lengang.',
        waktuTerbaik: 'Pagi hari setelah Subuh/Duha atau menjelang Ashar hingga malam',
        statusTiket: 'Gratis',
        biaya: 'Gratis masuk masjid; biaya terpisah bila naik menara pandang',
        cerita: 'Sebagai salah satu masjid terbesar di Indonesia, Masjid Nasional Al-Akbar menampilkan arsitektur modern yang berpadu dengan ornamen islami dan pelataran luas yang menenangkan. Menara pandangnya menawarkan sudut pandang luas ke arah selatan dan barat Surabaya.',
        tips: 'Kenakan busana sopan dan tertutup serta sesuaikan waktu kunjungan dengan jadwal ibadah salat berjamaah.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Menara_Masjid_Al-Akbar_Surabaya.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Masjid_al_akbar_20130808_-_panoramio_(3).jpg?width=800',
        temaIlustrasi: 'masjid',
        kuliner: {
          menu: 'Nasi Krawu & Es Cao Jambangan',
          kisaranHarga: 'Rp18.000 – Rp32.000',
          spot: 'Kawasan Jambangan & Gayungan',
          waktuBerburu: '08.00 – 11.30 WIB atau menjelang malam',
          catatanRasa: 'Nasi pulen dengan suwiran daging, serundeng kelapa kuning-merah yang gurih, dan sambal petis khas.'
        },
        bundling: {
          nama: 'Bundling Menara Pandang Al-Akbar',
          diskonPersen: 20,
          hargaNormal: 35000,
          hargaDiskon: 28000,
          deskripsi: 'Paket akses menara pandang (menara 99 meter) ditambah air mineral dan panduan sudut pandang kota.',
          items: ['Tiket naik menara pandang', 'Air mineral kemasan', 'Panduan arah panorama kota', 'Catatan waktu salat & kunjungan'],
          catatan: 'Akses ruang ibadah utama gratis; ikuti aturan antrean dan jadwal operasional menara.'
        }
      },
      {
        id: 'dest-10',
        nomor: '10',
        nama: 'Masjid Agung Sunan Ampel',
        kategori: 'Religi & Ikonik',
        kecamatan: 'Semampir',
        ringkasan: 'Kompleks wisata religi bersejarah yang lekat dengan syiar Sunan Ampel dan nuansa kampung budaya.',
        overview: 'Kompleks ziarah dan wisata religi bersejarah di Surabaya Utara yang menyatukan masjid tua, makam Sunan Ampel, serta deretan gang dan kios bernuansa budaya.',
        historyAndContext: 'Berkaitan erat dengan peran Sunan Ampel (Raden Rahmat) sebagai salah satu Wali Songo dalam menyebarkan Islam dan membangun pusat pendidikan serta masyarakat pesisir di Surabaya sejak abad ke-15.',
        architectureAndHighlights: 'Perpaduan unsur arsitektur tradisional Jawa, pengaruh Islam, dan akulturasi budaya sekitar, gapura masuk kompleks, serambi dan ruang utama masjid, serta koridor gang peziarah yang hidup dengan aktivitas perdagangan.',
        visitorGuide: 'Berbusana sopan dan rapi, jaga adab berziarah serta ketertiban di lorong yang sering padat, dan awasi barang bawaan pribadi di area keramaian.',
        accessibilityAndTips: 'Terletak di Kecamatan Semampir, Surabaya Utara; karena jalan di sekitar kawasan relatif padat dan sempit, lebih praktis menggunakan transportasi daring atau berjalan kaki dari titik drop-off yang aman. Kunjungi pagi hari atau sore hingga malam di luar puncak kepadatan.',
        waktuTerbaik: 'Pagi hari atau sore hingga malam hari',
        statusTiket: 'Gratis',
        biaya: 'Gratis masuk kawasan; infak/biaya tambahan opsional',
        cerita: 'Berdiri sejak abad ke-15, kawasan Sunan Ampel merupakan salah satu pusat wisata religi tertua di Pulau Jawa. Gapura berarsitektur akulturasi, lorong peziarah, serta aroma rempah dan kuliner khas menghadirkan pengalaman budaya yang kental.',
        tips: 'Perhatikan kepadatan pengunjung saat akhir pekan atau bulan-bulan tertentu dan jaga ketertiban di area ziarah.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Makam_Sunan_Ampel_di_Bulan_Ramadhan_2025-17.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Menara_Masjid_Al-Akbar_Surabaya.jpg?width=800',
        temaIlustrasi: 'religi-klasik',
        kuliner: {
          menu: 'Nasi Kebuli, Roti Maryam & Teh Tarik Ampel',
          kisaranHarga: 'Rp20.000 – Rp38.000',
          spot: 'Gang & pelataran wisata religi Ampel, Semampir',
          waktuBerburu: '16.00 – 21.30 WIB (sore hingga malam hari)',
          catatanRasa: 'Cita rasa rempah kapulaga, kayu manis, dan minyak samin yang hangat serta roti maryam berlapis renyah.'
        },
        bundling: {
          nama: 'Bundling Ziarah & Cita Rasa Ampel',
          diskonPersen: 22,
          hargaNormal: 45000,
          hargaDiskon: 35000,
          deskripsi: 'Paket hemat cicip kudapan/minuman khas kawasan Ampel beserta panduan jalur kampung budaya & sejarah.',
          items: ['Voucher kuliner/minuman khas Ampel', 'Panduan jalur gapura & kampung budaya', 'Air mineral', 'Tips etika berkunjung'],
          catatan: 'Masuk kawasan religi gratis; paket berlaku untuk item kuliner pilihan di sekitar kawasan.'
        }
      },
      {
        id: 'dest-11',
        nomor: '11',
        nama: 'Klenteng Sanggar Agung',
        kategori: 'Religi & Ikonik',
        kecamatan: 'Bulak',
        ringkasan: 'Klenteng tepi laut di kawasan Kenjeran dengan patung Dewi Kwan Im setinggi sekitar 20 meter menghadap laut.',
        overview: 'Kompleks klenteng di tepi pantai Kenjeran yang menonjolkan detail arsitektur Tionghoa, relief naga besar, dan patung Dewi Kwan Im tinggi menghadap Selat Madura.',
        historyAndContext: 'Hadir di kawasan pesisir utara-timur Surabaya sebagai tempat ibadah sekaligus ruang akulturasi budaya pesisir yang memperkaya ragam destinasi religi dan arsitektur di kota ini.',
        architectureAndHighlights: 'Patung Dewi Kwan Im yang menjulang di sisi perairan, patung dan relief naga panjang berornamen cerah, gapura serta atap berlekuk khas arsitektur tradisional Tionghoa, dan pemandangan laut lepas di latar belakang.',
        visitorGuide: 'Hormati umat yang sedang bersembahyang atau membakar hio, jaga jarak aman dari bibir air/pagar pembatas, dan jaga kebersihan di seluruh pelataran.',
        accessibilityAndTips: 'Berada di kawasan Kenjeran / Bulak dan dapat dijangkau melalui jalur pesisir Surabaya dengan kendaraan pribadi atau transportasi daring. Waktu terbaik adalah pukul 08.00–10.30 WIB atau 15.30–17.30 WIB saat pencahayaan lembut dan angin laut terasa.',
        waktuTerbaik: '08.00 – 11.00 WIB atau 15.30 – 17.30 WIB',
        statusTiket: 'Bertiket',
        biaya: 'Tiket masuk kawasan sekitar Rp10.000 – Rp20.000 per orang',
        cerita: 'Menghadap langsung ke Selat Madura, Klenteng Sanggar Agung menonjolkan detail arsitektur Tionghoa yang berpadu dengan pemandangan pesisir. Patung Dewi Kwan Im dan relief naga di pelatarannya menjadi ciri visual yang mudah dikenali.',
        tips: 'Hormati umat yang sedang sembahyang dan jaga kebersihan di sekitar area anjungan tepi laut.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Sanggar_Agung_Temple.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Pantai_Kenjeran,_Surabaya,_Indonesia.jpg?width=800',
        temaIlustrasi: 'klenteng',
        kuliner: {
          menu: 'Cakue, Bakpao & Es Lidah Buaya Bulak',
          kisaranHarga: 'Rp12.000 – Rp24.000',
          spot: 'Sekitar Kenjeran & Bulak',
          waktuBerburu: '09.00 – 11.30 WIB atau 16.00 – 18.00 WIB',
          catatanRasa: 'Cakue hangat renyah dengan cocolan saus manis-pedas serta es lidah buaya yang dingin menyegarkan.'
        },
        bundling: {
          nama: 'Bundling Anjungan Pesisir Sanggar Agung',
          diskonPersen: 20,
          hargaNormal: 40000,
          hargaDiskon: 32000,
          deskripsi: 'Tiket masuk kawasan klenteng tepi laut dipadukan dengan minuman segar dan panduan spot arsitektur pesisir.',
          items: ['Tiket masuk kawasan Sanggar Agung', 'Minuman segar pesisir', 'Panduan spot relief & patung utama', 'Rute lanjutan ke Pantai Kenjeran'],
          catatan: 'Harap menjaga ketenangan dan kesopanan di seluruh area kompleks klenteng.'
        }
      },
      {
        id: 'dest-12',
        nomor: '12',
        nama: 'Monumen Kapal Selam (Monkasel)',
        kategori: 'Religi & Ikonik',
        kecamatan: 'Genteng',
        ringkasan: 'Kapal selam asli KRI Pasopati 410 yang dijadikan museum di tepi Sungai Kalimas.',
        overview: 'Museum sejarah maritim dan militer di pusat kota yang memamerkan kapal selam asli KRI Pasopati 410 di darat di tepi Sungai Kalimas, lengkap dengan ruang pamer dan pemutaran dokumenter.',
        historyAndContext: 'KRI Pasopati 410 buatan Uni Soviet (Tipe Whiskey) berdinas bersama TNI Angkatan Laut dan terlibat dalam sejumlah operasi penting, termasuk pembebasan Irian Barat, sebelum dipindahkan dan diresmikan sebagai monumen di Surabaya pada 1998.',
        architectureAndHighlights: 'Badan kapal selam asli dengan menara anjungan, tabung torpedo, ruang periskop, ruang mesin, dan kompartemen awak yang dapat dimasuki pengunjung, ditambah area taman dan ruang audiovisual di sekitarnya.',
        visitorGuide: 'Ikuti arah jalur di dalam kapal selam, melangkahlah hati-hati melewati ambang pintu kedap air (sekat) dan tangga sempit, serta hindari membawa tas besar agar pergerakan lebih nyaman.',
        accessibilityAndTips: 'Terletak di Jalan Pemuda, Genteng, sangat dekat dengan pusat kota dan Stasiun Gubeng serta mudah diakses transportasi umum maupun daring. Kunjungi pada pagi hingga awal siang (08.30–13.00 WIB) untuk pengalaman berkeliling yang lebih leluasa.',
        waktuTerbaik: '08.30 – 15.30 WIB',
        statusTiket: 'Bertiket',
        biaya: 'Tiket masuk sekitar Rp15.000 per orang',
        cerita: 'KRI Pasopati 410 pernah memperkuat armada TNI Angkatan Laut dan terlibat dalam operasi pembebasan Irian Barat. Kini pengunjung dapat masuk ke dalam lambung kapal selam untuk melihat ruang kendali, torpedo, dan tata ruang awak kapal.',
        tips: 'Karena lorong dan pintu sekat di dalam kapal selam cukup sempit, disarankan membawa tas kecil saja.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Monkasel.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Kalimas_surabaya.jpg?width=800',
        temaIlustrasi: 'kapal-selam',
        kuliner: {
          menu: 'Lontong Kikil & Es Jeruk Kalimas',
          kisaranHarga: 'Rp22.000 – Rp36.000',
          spot: 'Sekitar Gubeng / Pemuda & Genteng',
          waktuBerburu: '11.30 – 15.00 WIB (santap siang setelah Monkasel)',
          catatanRasa: 'Kikil sapi empuk berkuah kaldu rempah gurih hangat yang berpadu pas dengan segarnya es jeruk.'
        },
        bundling: {
          nama: 'Bundling Eksplorasi KRI Pasopati 410',
          diskonPersen: 20,
          hargaNormal: 40000,
          hargaDiskon: 32000,
          deskripsi: 'Tiket masuk Monkasel, lembar fakta sejarah KRI Pasopati 410, dan minuman penyegar setelah berkeliling.',
          items: ['Tiket masuk Monumen Kapal Selam', 'Lembar fakta ruang kendali & sejarah', 'Minuman dingin', 'Tips kunjungan tepi Sungai Kalimas'],
          catatan: 'Sesuaikan dengan jam buka loket dan kapasitas rombongan di dalam kapal selam.'
        }
      },
      {
        id: 'dest-13',
        nomor: '13',
        nama: 'Pantai Kenjeran Lama',
        kategori: 'Hiburan & Pesisir',
        kecamatan: 'Bulak',
        ringkasan: 'Destinasi pesisir klasik di utara Surabaya untuk menikmati semilir angin laut, perahu nelayan, dan senja.',
        overview: 'Kawasan wisata pesisir di Kecamatan Bulak yang menawarkan panorama laut utara Surabaya, aktivitas perahu, suasana angin pantai, serta pilihan kuliner olahan laut.',
        historyAndContext: 'Sebagai salah satu destinasi pantai tertua dan paling dikenal di Surabaya, Kenjeran Lama menjadi bagian dari kehidupan rekreasi keluarga dan masyarakat pesisir utara kota selama puluhan tahun.',
        architectureAndHighlights: 'Garis pantai dan tanggul pesisir dengan pemandangan Selat Madura, perahu-perahu nelayan di sekitar perairan, area duduk santai, serta deretan warung/kios kuliner di sekitar kawasan.',
        visitorGuide: 'Utamakan keselamatan dengan tidak berenang di area berarus atau tidak diawasi, perhatikan permukaan yang licin di dekat air, dan buang sampah pada tempatnya agar kebersihan pesisir tetap terjaga.',
        accessibilityAndTips: 'Dapat dicapai melalui jalur pesisir utara/timur Surabaya menggunakan kendaraan pribadi atau transportasi daring. Datang sekitar pukul 15.30–18.00 WIB untuk menikmati udara sore yang lebih bersahabat dan suasana matahari terbenam.',
        waktuTerbaik: '15.30 – 18.00 WIB (menjelang matahari terbenam)',
        statusTiket: 'Bertiket',
        biaya: 'Tiket masuk kawasan sekitar Rp15.000 per orang',
        cerita: 'Pantai Kenjeran Lama menjadi salah satu ruang rekreasi pesisir legendaris bagi warga Surabaya. Pengunjung bisa bersantai di tepi pantai, melihat aktivitas perahu, atau menikmati hidangan laut segar di sekitar kawasan.',
        tips: 'Datang pada sore hari agar angin laut terasa lebih sejuk dan cahaya senja tampak indah di cakrawala.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Pantai_Kenjeran,_Surabaya,_Indonesia.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Perkampungan_nelayan_kenjeran_surabaya.jpg?width=800',
        temaIlustrasi: 'pantai',
        kuliner: {
          menu: 'Ikan Bakar & Kerang Asap Kenjeran',
          kisaranHarga: 'Rp25.000 – Rp45.000',
          spot: 'Sentra ikan asap & tepi pantai Kenjeran Lama',
          waktuBerburu: '16.00 – 19.00 WIB (menjelang senja)',
          catatanRasa: 'Aroma asap batok kelapa dan bumbu oles pedas-manis dengan hasil tangkapan laut yang masih segar.'
        },
        bundling: {
          nama: 'Bundling Senja Pesisir Kenjeran Lama',
          diskonPersen: 25,
          hargaNormal: 48000,
          hargaDiskon: 36000,
          deskripsi: 'Tiket masuk pantai sore hari lengkap dengan kudapan pesisir dan minuman dingin untuk menikmati matahari terbenam.',
          items: ['Tiket masuk Pantai Kenjeran Lama', 'Kudapan hangat tepi laut', 'Minuman segar', 'Panduan spot senja & perahu'],
          catatan: 'Paling pas digunakan mulai pukul 15.30 WIB menjelang matahari terbenam.'
        }
      },
      {
        id: 'dest-14',
        nomor: '14',
        nama: 'Kenjeran Park (Kenpark) & Jembatan Suroboyo',
        kategori: 'Hiburan & Pesisir',
        kecamatan: 'Bulak',
        ringkasan: 'Kawasan rekreasi keluarga di pesisir timur berdekatan dengan Jembatan Suroboyo yang ikonik.',
        overview: 'Kawasan rekreasi dan wisata pesisir di Surabaya Timur yang berdampingan dengan Jembatan Suroboyo, menghadirkan ruang santai keluarga, spot foto jembatan, dan nuansa malam pesisir.',
        historyAndContext: 'Pengembangan infrastruktur pesisir timur dan Jembatan Suroboyo memperkuat konektivitas kawasan pantai serta menghadirkan landmark modern berwajah lokal di sisi timur laut Surabaya.',
        architectureAndHighlights: 'Jembatan Suroboyo dengan bentang lengkung dan elemen dekoratif khas kota, area taman dan promenade pesisir, serta beragam zona rekreasi dan kuliner di sekitar kawasan.',
        visitorGuide: 'Patuhi batas area aman di sekitar jalan raya dan tepi air, perhatikan aturan masing-masing wahana/area bila beraktivitas, serta awasi anak-anak di area ramai saat sore dan malam.',
        accessibilityAndTips: 'Terhubung melalui jalur pesisir Surabaya Timur (sekitar Kenjeran / Sukolilo Lor) dengan kendaraan pribadi maupun transportasi daring. Waktu terbaik adalah pukul 16.00–20.30 WIB untuk menikmati transisi senja hingga pencahayaan lampu jembatan.',
        waktuTerbaik: '16.00 – 21.00 WIB',
        statusTiket: 'Bertiket',
        biaya: 'Bervariasi tergantung wahana/area (mulai Rp15.000-an)',
        cerita: 'Kawasan pesisir ini memadukan area rekreasi keluarga dengan panorama Jembatan Suroboyo yang melengkung di atas perairan pesisir. Pada sore hingga malam hari, suasananya hidup dengan lampu kota dan angin laut.',
        tips: 'Periksa jadwal operasional wahana tertentu terlebih dahulu jika datang di luar akhir pekan.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Jembatan_Kenjeran_Surabaya.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Pantai_Kenjeran,_Surabaya,_Indonesia.jpg?width=800',
        temaIlustrasi: 'jembatan-pesisir',
        kuliner: {
          menu: 'Jagung Bakar Manis-Pedas & Wedang Pokak',
          kisaranHarga: 'Rp12.000 – Rp22.000',
          spot: 'Kawasan pesisir Kenpark & Jl. Sukolilo Lor',
          waktuBerburu: '17.00 – 21.00 WIB (saat angin laut & lampu malam)',
          catatanRasa: 'Jagung bakar gurih manis-pedas ditemani wedang pokak hangat berempah saat malam berangin di tepi laut.'
        },
        bundling: {
          nama: 'Bundling Lampu Senja Kenpark & Suroboyo',
          diskonPersen: 20,
          hargaNormal: 65000,
          hargaDiskon: 52000,
          deskripsi: 'Bundling tiket masuk kawasan rekreasi pesisir, minuman sore, dan panduan spot foto Jembatan Suroboyo.',
          items: ['Tiket masuk kawasan Kenpark', 'Minuman segar & camilan ringan', 'Panduan titik foto Jembatan Suroboyo', 'Info jadwal lampu malam'],
          catatan: 'Tarif wahana tambahan di dalam kawasan mengikuti ketentuan masing-masing wahana.'
        }
      },
      {
        id: 'dest-15',
        nomor: '15',
        nama: 'Wisata Perahu Kalimas',
        kategori: 'Hiburan & Pesisir',
        kecamatan: 'Genteng & Gubeng',
        ringkasan: 'Menyusuri aliran Sungai Kalimas di pusat kota dengan perahu hias dan lampion warna-warni saat senja.',
        overview: 'Pengalaman susur sungai di jantung kota menggunakan perahu wisata di sepanjang aliran Sungai Kalimas, menawarkan sudut pandang berbeda terhadap ruang kota dan taman tepi sungai.',
        historyAndContext: 'Sungai Kalimas merupakan salah satu jalur air bersejarah di Surabaya yang sejak masa lampau menjadi rute penghubung perdagangan dan kehidupan kota, kini ditata kembali sebagai ruang rekreasi air dan taman kota.',
        architectureAndHighlights: 'Aliran sungai yang diapit jalur taman tepi air, perahu wisata dengan hiasan dan pencahayaan lampion pada sesi tertentu, serta pemandangan jembatan dan bangunan kota dari permukaan sungai.',
        visitorGuide: 'Duduklah dengan tenang dan seimbang di dalam perahu, ikuti arahan awak/petugas saat naik dan turun di dermaga, serta kenakan pelampung bila diwajibkan.',
        accessibilityAndTips: 'Berada di pusat kota sekitar koridor Genteng / Gubeng / Kayoon, mudah dijangkau dengan transportasi umum maupun daring. Datang sekitar 15–30 menit sebelum jadwal keberangkatan sore/malam karena antrean di akhir pekan cenderung ramai.',
        waktuTerbaik: '15.30 – 20.30 WIB',
        statusTiket: 'Bertiket',
        biaya: 'Tiket perahu sekitar Rp10.000 per orang',
        cerita: 'Sungai Kalimas memiliki peran historis sebagai urat nadi perdagangan Surabaya sejak masa lampau. Kini alirannya ditata dengan taman tepi sungai dan perahu wisata yang memberi cara berbeda menikmati wajah kota dari atas air.',
        tips: 'Pesan tiket lebih awal pada akhir pekan atau malam hari karena peminat susur sungai cukup ramai.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Kalimas_surabaya.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Monkasel.jpg?width=800',
        temaIlustrasi: 'sungai-kalimas',
        kuliner: {
          menu: 'Rujak Cingur & Es Temulawak Pusat Kota',
          kisaranHarga: 'Rp18.000 – Rp30.000',
          spot: 'Sekitar Gubeng, Kayoon & Genteng',
          waktuBerburu: '16.00 – 20.00 WIB (sore menjelang naik perahu)',
          catatanRasa: 'Perpaduan cingur kenyal, sayuran segar, buah, lontong, dan bumbu petis udang yang autentik Surabaya.'
        },
        bundling: {
          nama: 'Bundling Susur Kalimas Lampion',
          diskonPersen: 25,
          hargaNormal: 40000,
          hargaDiskon: 30000,
          deskripsi: 'Tiket perahu wisata Kalimas ditambah kudapan ringan dan panduan rute taman tepi sungai di pusat kota.',
          items: ['Tiket perahu wisata Kalimas', 'Kudapan ringan', 'Panduan rute taman sungai & dermaga', 'Saran jam keberangkatan terbaik'],
          catatan: 'Jadwal berlayar menyesuaikan kondisi cuaca dan antrean di dermaga.'
        }
      },
      {
        id: 'dest-16',
        nomor: '16',
        nama: 'Kebun Binatang Surabaya (KBS)',
        kategori: 'Hiburan & Pesisir',
        kecamatan: 'Wonokromo',
        ringkasan: 'Salah satu kebun binatang tertua di Indonesia dengan beragam satwa dan pepohonan teduh di tengah kota.',
        overview: 'Destinasi wisata edukasi dan keluarga di kawasan Wonokromo yang menaungi beragam koleksi satwa mamalia, burung, dan reptil di bawah pepohonan tua yang rindang.',
        historyAndContext: 'Didirikan pada tahun 1916 (masa *Soerabaiasche Planten- en Dierentuin*), kebun binatang ini menjadi bagian dari sejarah ruang rekreasi edukatif kota dan tempat belajar mengenal satwa lintas generasi.',
        architectureAndHighlights: 'Jalur pejalan kaki yang dinaungi pepohonan besar, beragam kandang dan zona satwa tematik, area edukasi keluarga, serta ruang rekreasi terbuka di tengah kota.',
        visitorGuide: 'Jaga jarak aman dari kandang satwa, dilarang memberi makan sembarangan atau melempar benda ke dalam kandang, serta jaga kebersihan dan ketenangan agar satwa tidak stres.',
        accessibilityAndTips: 'Berlokasi di Jalan Setail / Wonokromo dekat simpul transportasi kota dan mudah dicapai kendaraan pribadi, angkutan umum, maupun daring. Datang pada pagi hari (08.00–10.30 WIB) agar cuaca lebih sejuk dan satwa lebih aktif.',
        waktuTerbaik: '08.00 – 11.00 WIB (pagi hari saat satwa aktif)',
        statusTiket: 'Bertiket',
        biaya: 'Tiket masuk sekitar Rp15.000 per orang (belum termasuk wahana)',
        cerita: 'Berdiri sejak tahun 1916, Kebun Binatang Surabaya menjadi destinasi edukasi keluarga yang lekat dengan kenangan lintas generasi. Jalur pejalan kaki di bawah naungan pohon besar memudahkan keluarga berkeliling melihat berbagai koleksi satwa.',
        tips: 'Datang lebih pagi agar cuaca masih bersahabat dan banyak satwa lebih aktif beraktivitas.',
        fotoUrl: 'https://commons.wikimedia.org/wiki/Special:FilePath/Kebun_Binatang_Surabaya.jpg?width=800',
        fotoCadangan: 'https://commons.wikimedia.org/wiki/Special:FilePath/Surabaya_Zoo.JPG?width=800',
        temaIlustrasi: 'satwa-taman',
        kuliner: {
          menu: 'Bebek Goreng & Sambal Pencit Wonokromo',
          kisaranHarga: 'Rp22.000 – Rp38.000',
          spot: 'Kawasan Wonokromo & Jl. Joyoboyo',
          waktuBerburu: '11.00 – 14.00 WIB (makan siang keluarga)',
          catatanRasa: 'Bebek gurih renyah di luar dan lembut di dalam dengan sambal pencit (mangga muda) yang segar pedas.'
        },
        bundling: {
          nama: 'Bundling Edukasi Pagi Satwa KBS',
          diskonPersen: 20,
          hargaNormal: 50000,
          hargaDiskon: 40000,
          deskripsi: 'Tiket masuk Kebun Binatang Surabaya, peta rute jalur teduh keluarga, serta air mineral & camilan pagi.',
          items: ['Tiket masuk Kebun Binatang Surabaya', 'Air mineral & camilan pagi', 'Panduan jalur teduh keluarga', 'Catatan jadwal edukasi satwa'],
          catatan: 'Belum termasuk tiket wahana tambahan atau pakan satwa di dalam area.'
        }
      }
    ];

    /**
     * Format angka menjadi mata uang Rupiah singkat & rapi (contoh: Rp30.000).
     */
    function formatRupiah(angka) {
      const nilai = Number(angka) || 0;
      return 'Rp' + nilai.toLocaleString('id-ID');
    }

    /**
     * Membuat blok media foto destinasi dengan mekanisme fallback berjenjang:
     * 1) fotoUrl utama -> 2) fotoCadangan -> 3) ilustrasi SVG tema destinasi.
     */
    function buatMediaDestinasiHTML(item, kelasGambar = 'w-full h-full object-cover block') {
      const svgFallback = buatIlustrasiSVG(item.temaIlustrasi, item.nomor);
      const svgTerencode = encodeURIComponent(svgFallback);
      const cadanganAman = (item.fotoCadangan || '').replace(/'/g, '%27');
      const urlUtama = item.fotoUrl || item.fotoCadangan || `data:image/svg+xml;charset=utf-8,${svgTerencode}`;

      return `
        <img
          src="${urlUtama}"
          alt="${item.nama}"
          loading="lazy"
          referrerpolicy="no-referrer"
          data-cadangan="${cadanganAman}"
          data-svg-fallback="data:image/svg+xml;charset=utf-8,${svgTerencode}"
          onerror="if (!this.dataset.dicobaCadangan && this.dataset.cadangan) { this.dataset.dicobaCadangan = '1'; this.src = this.dataset.cadangan; } else if (!this.dataset.dicobaSvg) { this.dataset.dicobaSvg = '1'; this.src = this.dataset.svgFallback; }"
          class="${kelasGambar}"
        />
      `;
    }

    /**
     * Menghasilkan ilustrasi SVG unik per destinasi berdasarkan temaIlustrasi & warna aksen.
     */
    function buatIlustrasiSVG(tema, nomor) {
      const palet = {
        'monumen': {
          bg1: '#F8EFE0', bg2: '#E7C79C', utama: '#C2593F', aksen: '#1D6F82', emas: '#E5B454'
        },
        'kota-lama': {
          bg1: '#F6ECE0', bg2: '#DFC5A5', utama: '#A6452E', aksen: '#C9932B', emas: '#F2CA7E'
        },
        'kolonial': {
          bg1: '#F9F4EA', bg2: '#E2D6C1', utama: '#1D6F82', aksen: '#C2593F', emas: '#E5B454'
        },
        'museum': {
          bg1: '#F7EFE2', bg2: '#E6CEAA', utama: '#853421', aksen: '#145564', emas: '#E5B454'
        },
        'taman': {
          bg1: '#EFF6EE', bg2: '#C8E0C6', utama: '#2F6F58', aksen: '#C2593F', emas: '#E5B454'
        },
        'bambu': {
          bg1: '#EDF5EE', bg2: '#BDDAC2', utama: '#245E49', aksen: '#1D6F82', emas: '#F2CA7E'
        },
        'danau': {
          bg1: '#EAF4F5', bg2: '#BFE0E4', utama: '#1D6F82', aksen: '#3B7A5E', emas: '#E5B454'
        },
        'mangrove': {
          bg1: '#EBF5F1', bg2: '#B9DDD1', utama: '#145564', aksen: '#2E7D5B', emas: '#E5B454'
        },
        'masjid': {
          bg1: '#EBF4F6', bg2: '#C3DFE6', utama: '#145564', aksen: '#C9932B', emas: '#F2CA7E'
        },
        'religi-klasik': {
          bg1: '#F8EFE2', bg2: '#E5C69B', utama: '#3B6E5C', aksen: '#C2593F', emas: '#E5B454'
        },
        'klenteng': {
          bg1: '#F9ECE6', bg2: '#EBC2B2', utama: '#C2593F', aksen: '#1D6F82', emas: '#E5B454'
        },
        'kapal-selam': {
          bg1: '#E8F2F5', bg2: '#BDD7E0', utama: '#145564', aksen: '#C2593F', emas: '#E5B454'
        },
        'pantai': {
          bg1: '#FDF3E3', bg2: '#E9C396', utama: '#1D6F82', aksen: '#C2593F', emas: '#E5B454'
        },
        'jembatan-pesisir': {
          bg1: '#E9F3F6', bg2: '#BBDCE6', utama: '#C2593F', aksen: '#145564', emas: '#E5B454'
        },
        'sungai-kalimas': {
          bg1: '#ECF4F6', bg2: '#C2DFE7', utama: '#1D6F82', aksen: '#C9932B', emas: '#C2593F'
        },
        'satwa-taman': {
          bg1: '#F4F3E4', bg2: '#D7D6B2', utama: '#3B6E5C', aksen: '#C2593F', emas: '#E5B454'
        }
      };

      const p = palet[tema] || palet['monumen'];
      const gradId = `grad-${tema}-${nomor}`;

      let ilustrasiTengah = '';
      switch (tema) {
        case 'monumen':
          ilustrasiTengah = `
            <rect x="172" y="128" width="56" height="18" rx="4" fill="${p.utama}" />
            <polygon points="182,128 218,128 208,34 192,34" fill="${p.aksen}" />
            <polygon points="192,34 208,34 200,14" fill="${p.emas}" />
            <line x1="187" y1="92" x2="213" y2="92" stroke="${p.emas}" stroke-width="2.5" />
          `;
          break;
        case 'kota-lama':
        case 'kolonial':
        case 'museum':
          ilustrasiTengah = `
            <rect x="115" y="72" width="170" height="74" rx="6" fill="#FFFFFF" opacity="0.85" />
            <polygon points="108,72 292,72 200,34" fill="${p.utama}" />
            <rect x="132" y="90" width="22" height="40" rx="3" fill="${p.aksen}" opacity="0.8" />
            <rect x="189" y="90" width="22" height="40" rx="3" fill="${p.emas}" opacity="0.85" />
            <rect x="246" y="90" width="22" height="40" rx="3" fill="${p.aksen}" opacity="0.8" />
          `;
          break;
        case 'taman':
        case 'satwa-taman':
          ilustrasiTengah = `
            <circle cx="155" cy="96" r="30" fill="${p.utama}" opacity="0.88" />
            <circle cx="205" cy="84" r="38" fill="${p.utama}" />
            <circle cx="250" cy="102" r="26" fill="${p.aksen}" opacity="0.82" />
            <rect x="200" y="114" width="10" height="32" rx="3" fill="#6E4730" />
          `;
          break;
        case 'bambu':
        case 'mangrove':
          ilustrasiTengah = `
            <rect x="145" y="34" width="10" height="112" rx="4" fill="${p.utama}" />
            <rect x="182" y="24" width="12" height="122" rx="4" fill="${p.aksen}" />
            <rect x="220" y="38" width="10" height="108" rx="4" fill="${p.utama}" />
            <line x1="142" y1="68" x2="158" y2="68" stroke="${p.emas}" stroke-width="2.5" />
            <line x1="179" y1="62" x2="197" y2="62" stroke="${p.emas}" stroke-width="2.5" />
            <line x1="217" y1="78" x2="233" y2="78" stroke="${p.emas}" stroke-width="2.5" />
          `;
          break;
        case 'danau':
        case 'sungai-kalimas':
          ilustrasiTengah = `
            <ellipse cx="200" cy="108" rx="95" ry="26" fill="${p.utama}" opacity="0.85" />
            <path d="M135 106 Q200 92 265 106" fill="none" stroke="${p.emas}" stroke-width="3" />
            <polygon points="184,96 214,96 208,104 190,104" fill="${p.aksen}" />
            <polygon points="199,74 214,93 199,93" fill="#FFFFFF" />
          `;
          break;
        case 'masjid':
        case 'religi-klasik':
          ilustrasiTengah = `
            <path d="M142 144 C142 74, 258 74, 258 144 Z" fill="${p.utama}" />
            <line x1="200" y1="54" x2="200" y2="82" stroke="${p.emas}" stroke-width="3.5" stroke-linecap="round" />
            <circle cx="200" cy="51" r="4.5" fill="${p.emas}" />
            <rect x="112" y="66" width="12" height="78" rx="4" fill="${p.aksen}" opacity="0.85" />
            <rect x="276" y="66" width="12" height="78" rx="4" fill="${p.aksen}" opacity="0.85" />
          `;
          break;
        case 'klenteng':
          ilustrasiTengah = `
            <path d="M120 76 Q200 62 280 76 L264 90 L136 90 Z" fill="${p.utama}" />
            <path d="M142 102 Q200 92 258 102 L246 114 L154 114 Z" fill="${p.aksen}" />
            <rect x="156" y="114" width="88" height="32" fill="#FFFFFF" opacity="0.82" />
            <circle cx="200" cy="46" r="10" fill="${p.emas}" />
          `;
          break;
        case 'kapal-selam':
          ilustrasiTengah = `
            <rect x="108" y="94" width="184" height="34" rx="17" fill="${p.utama}" />
            <rect x="176" y="72" width="44" height="24" rx="5" fill="${p.aksen}" />
            <circle cx="145" cy="111" r="5" fill="${p.emas}" />
            <circle cx="165" cy="111" r="5" fill="${p.emas}" />
            <circle cx="235" cy="111" r="5" fill="${p.emas}" />
          `;
          break;
        case 'pantai':
        case 'jembatan-pesisir':
          ilustrasiTengah = `
            <circle cx="275" cy="54" r="24" fill="${p.emas}" opacity="0.85" />
            <path d="M90 128 Q200 44 310 128" fill="none" stroke="${p.utama}" stroke-width="6" stroke-linecap="round" />
            <line x1="130" y1="98" x2="130" y2="144" stroke="${p.aksen}" stroke-width="3" />
            <line x1="270" y1="98" x2="270" y2="144" stroke="${p.aksen}" stroke-width="3" />
          `;
          break;
        default:
          ilustrasiTengah = `<circle cx="200" cy="95" r="36" fill="${p.utama}" />`;
      }

      return `
        <svg viewBox="0 0 400 190" class="w-full h-full object-cover block" role="img" aria-label="Ilustrasi destinasi nomor ${nomor}">
          <defs>
            <linearGradient id="${gradId}" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="${p.bg1}" />
              <stop offset="100%" stop-color="${p.bg2}" />
            </linearGradient>
          </defs>
          <rect width="400" height="190" fill="url(#${gradId})" />
          <circle cx="64" cy="42" r="28" fill="${p.emas}" opacity="0.25" />
          <circle cx="342" cy="148" r="36" fill="${p.aksen}" opacity="0.14" />
          ${ilustrasiTengah}
          <rect y="144" width="400" height="46" fill="${p.aksen}" opacity="0.18" />
          <path d="M0 154 Q50 147 100 154 T200 154 T300 154 T400 154" fill="none" stroke="#FFFFFF" stroke-width="2" opacity="0.55" />
        </svg>
      `;
    }

    // ==================== STATE APLIKASI ====================
    const KUNCI_STORAGE = 'jelajah_16_surabaya_itinerary_v1';
    let kategoriAktif = 'Semua';
    let hanyaBundlingAktif = false;
    let modeKulineranAktif = false;
    let kataKunciPencarian = '';
    let idDestinasiAktifModal = null;
    let daftarItinerary = muatItineraryDariStorage();

    function normalisasiItemItinerary(entry) {
      if (typeof entry === 'string') {
        return { id: entry, pakaiBundling: false, catatKuliner: false };
      }
      if (entry && typeof entry === 'object' && typeof entry.id === 'string') {
        return {
          id: entry.id,
          pakaiBundling: Boolean(entry.pakaiBundling),
          catatKuliner: Boolean(entry.catatKuliner)
        };
      }
      return null;
    }

    function muatItineraryDariStorage() {
      try {
        const tersimpan = localStorage.getItem(KUNCI_STORAGE);
        if (!tersimpan) return [];
        const parsed = JSON.parse(tersimpan);
        if (!Array.isArray(parsed)) return [];
        const validIds = new Set(DESTINASI_SURABAYA.map((d) => d.id));
        const hasil = [];
        const terlihat = new Set();

        parsed.forEach((raw) => {
          const item = normalisasiItemItinerary(raw);
          if (item && validIds.has(item.id) && !terlihat.has(item.id)) {
            terlihat.add(item.id);
            hasil.push(item);
          }
        });
        return hasil;
      } catch (error) {
        console.warn('Gagal membaca rencana perjalanan dari penyimpanan lokal:', error);
        return [];
      }
    }

    function simpanItineraryKeStorage() {
      try {
        localStorage.setItem(KUNCI_STORAGE, JSON.stringify(daftarItinerary));
      } catch (error) {
        console.warn('Gagal menyimpan rencana perjalanan ke penyimpanan lokal:', error);
      }
    }

    function cariItemItinerary(idDestinasi) {
      return daftarItinerary.find((entry) => entry.id === idDestinasi) || null;
    }

    // ==================== REFERENSI ELEMEN DOM ====================
    const gridDestinasi = document.getElementById('gridDestinasi');
    const statusKosong = document.getElementById('statusKosong');
    const infoJumlahTampil = document.getElementById('infoJumlahTampil');
    const inputPencarian = document.getElementById('inputPencarian');
    const tombolHapusCari = document.getElementById('tombolHapusCari');
    const tombolResetFilter = document.getElementById('tombolResetFilter');
    const wadahFilterKategori = document.getElementById('wadahFilterKategori');
    const tombolFilterBundling = document.getElementById('tombolFilterBundling');
    const tombolModeKulineran = document.getElementById('tombolModeKulineran');
    const bagianDirektoriKulineran = document.getElementById('bagianDirektoriKulineran');
    const gridKulineran = document.getElementById('gridKulineran');
    const tombolKembaliGridWisata = document.getElementById('tombolKembaliGridWisata');

    const badgeJumlahItinerary = document.getElementById('badgeJumlahItinerary');
    const statRencanaHero = document.getElementById('statRencanaHero');
    const jumlahItemItinerary = document.getElementById('jumlahItemItinerary');
    const daftarItemItinerary = document.getElementById('daftarItemItinerary');
    const backdropItinerary = document.getElementById('backdropItinerary');
    const panelItinerary = document.getElementById('panelItinerary');
    const tombolKosongkanItinerary = document.getElementById('tombolKosongkanItinerary');
    const tombolSalinItinerary = document.getElementById('tombolSalinItinerary');
    const statusSalinItinerary = document.getElementById('statusSalinItinerary');
    const totalNormalItinerary = document.getElementById('totalNormalItinerary');
    const totalBundlingItinerary = document.getElementById('totalBundlingItinerary');
    const totalHematItinerary = document.getElementById('totalHematItinerary');

    const modalDetail = document.getElementById('modalDetail');
    const ilustrasiModalDetail = document.getElementById('ilustrasiModalDetail');
    const nomorModalDetail = document.getElementById('nomorModalDetail');
    const kategoriModalDetail = document.getElementById('kategoriModalDetail');
    const judulModalDetail = document.getElementById('judulModalDetail');
    const lokasiModalDetail = document.getElementById('lokasiModalDetail').querySelector('span');
    const statusTiketModalDetail = document.getElementById('statusTiketModalDetail');
    const waktuModalDetail = document.getElementById('waktuModalDetail');
    const biayaModalDetail = document.getElementById('biayaModalDetail');
    const ceritaModalDetail = document.getElementById('ceritaModalDetail');
    const aksesTipsModalDetail = document.getElementById('aksesTipsModalDetail');

    const namaKulinerModal = document.getElementById('namaKulinerModal');
    const hargaKulinerModal = document.getElementById('hargaKulinerModal');
    const rasaKulinerModal = document.getElementById('rasaKulinerModal');
    const spotKulinerModal = document.getElementById('spotKulinerModal');
    const waktuKulinerModal = document.getElementById('waktuKulinerModal');
    const tombolTambahKulinerKeRencana = document.getElementById('tombolTambahKulinerKeRencana');
    const teksTombolKuliner = document.getElementById('teksTombolKuliner');
    const ikonTombolKuliner = document.getElementById('ikonTombolKuliner');

    const namaBundlingModal = document.getElementById('namaBundlingModal');
    const badgeDiskonModal = document.getElementById('badgeDiskonModal');
    const deskripsiBundlingModal = document.getElementById('deskripsiBundlingModal');
    const daftarItemBundlingModal = document.getElementById('daftarItemBundlingModal');
    const hargaNormalBundlingModal = document.getElementById('hargaNormalBundlingModal');
    const hargaDiskonBundlingModal = document.getElementById('hargaDiskonBundlingModal');
    const nominalHematBundlingModal = document.getElementById('nominalHematBundlingModal');
    const catatanBundlingModal = document.getElementById('catatanBundlingModal');
    const tombolTambahBundlingKeRencana = document.getElementById('tombolTambahBundlingKeRencana');
    const teksTombolBundling = document.getElementById('teksTombolBundling');
    const ikonTombolBundling = document.getElementById('ikonTombolBundling');

    const tombolSimpanItinerary = document.getElementById('tombolSimpanItinerary');
    const teksTombolSimpan = document.getElementById('teksTombolSimpan');
    const ikonTombolSimpan = document.getElementById('ikonTombolSimpan');

    const toastNotifikasi = document.getElementById('toastNotifikasi');
    const teksToast = document.getElementById('teksToast');
    let timerToast = null;

    function tampilkanToast(pesan) {
      teksToast.textContent = pesan;
      toastNotifikasi.classList.remove('opacity-0', 'translate-y-3', 'pointer-events-none');
      toastNotifikasi.classList.add('opacity-100', 'translate-y-0');

      if (timerToast) clearTimeout(timerToast);
      timerToast = setTimeout(() => {
        toastNotifikasi.classList.add('opacity-0', 'translate-y-3', 'pointer-events-none');
        toastNotifikasi.classList.remove('opacity-100', 'translate-y-0');
      }, 2600);
    }

    function kelasBadgeTiket(statusTiket) {
      if (statusTiket.toLowerCase().includes('gratis')) {
        return 'bg-emerald-700/12 text-emerald-900 border border-emerald-700/25';
      }
      return 'bg-emas-400/25 text-bata-700 border border-emas-500/40';
    }

    function dapatkanDestinasiTersaring() {
      const q = kataKunciPencarian.trim().toLowerCase();
      return DESTINASI_SURABAYA.filter((item) => {
        const cocokKategori = kategoriAktif === 'Semua' || item.kategori === kategoriAktif;
        const cocokBundling = !hanyaBundlingAktif || Boolean(item.bundling);
        const namaBundling = item.bundling ? item.bundling.nama.toLowerCase() : '';
        const k = item.kuliner;
        const teksKuliner = k
          ? `${k.menu} ${k.spot} ${k.catatanRasa} ${k.kisaranHarga}`.toLowerCase()
          : '';
        const cocokPencarian =
          !q ||
          item.nama.toLowerCase().includes(q) ||
          item.kecamatan.toLowerCase().includes(q) ||
          item.kategori.toLowerCase().includes(q) ||
          item.ringkasan.toLowerCase().includes(q) ||
          (item.overview || '').toLowerCase().includes(q) ||
          (item.historyAndContext || '').toLowerCase().includes(q) ||
          (item.architectureAndHighlights || '').toLowerCase().includes(q) ||
          (item.accessibilityAndTips || '').toLowerCase().includes(q) ||
          namaBundling.includes(q) ||
          teksKuliner.includes(q);
        return cocokKategori && cocokBundling && cocokPencarian;
      });
    }

    function ekstrakSorotanSingkat(item) {
      const daftar = [];
      if (item.architectureAndHighlights) {
        const kalimatPertama = item.architectureAndHighlights.split('.')[0].trim();
        if (kalimatPertama) {
          daftar.push(kalimatPertama.length > 68 ? kalimatPertama.slice(0, 65) + '...' : kalimatPertama);
        }
      }
      if (item.accessibilityAndTips) {
        const bagianAkses = item.accessibilityAndTips.split('.')[0].trim();
        if (bagianAkses) {
          daftar.push(bagianAkses.length > 62 ? bagianAkses.slice(0, 59) + '...' : bagianAkses);
        }
      }
      return daftar.slice(0, 2);
    }

    function renderGridKulineran(hasil) {
      if (!gridKulineran) return;
      gridKulineran.innerHTML = hasil
        .map((item) => {
          const k = item.kuliner;
          if (!k) return '';
          const entriRencana = cariItemItinerary(item.id);
          const kulinerTercatat = Boolean(entriRencana && entriRencana.catatKuliner);

          return `
            <article class="bg-krem-50 border border-krem-200 hover:border-laut-600/50 rounded-3xl p-4 sm:p-5 shadow-2xs flex flex-col justify-between gap-4 transition-all">
              <div class="space-y-2.5">
                <div class="flex items-center justify-between gap-2 text-xs">
                  <span class="px-2.5 py-0.5 rounded-lg bg-laut-600/12 text-laut-700 font-bold">
                    Pasangan #${item.nomor}
                  </span>
                  <span class="font-bold text-bata-700">${k.kisaranHarga}</span>
                </div>

                <div>
                  <h4 class="font-display font-bold text-base text-arang leading-snug">
                    ${k.menu}
                  </h4>
                  <p class="text-xs font-medium text-abu mt-0.5">
                    Dekat: <span class="text-arang font-semibold">${item.nama}</span> (Kec. ${item.kecamatan})
                  </p>
                </div>

                <p class="text-xs sm:text-sm text-arang/85 leading-relaxed">
                  ${k.catatanRasa}
                </p>

                <div class="bg-krem-100 border border-krem-200 rounded-2xl p-3 space-y-1 text-xs">
                  <p class="text-abu"><strong class="text-arang">Spot:</strong> ${k.spot}</p>
                  <p class="text-abu"><strong class="text-laut-700">Waktu terbaik:</strong> ${k.waktuBerburu}</p>
                </div>
              </div>

              <div class="pt-3 border-t border-krem-200 flex items-center justify-between gap-2">
                <button
                  type="button"
                  data-catat-kuliner-id="${item.id}"
                  class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold transition-colors cursor-pointer ${
                    kulinerTercatat
                      ? 'bg-emerald-700 text-white hover:bg-emerald-800'
                      : 'bg-laut-600 text-white hover:bg-laut-700'
                  }"
                >
                  <span>${kulinerTercatat ? 'Kuliner Tercatat' : '+ Catat Kuliner'}</span>
                </button>

                <button
                  type="button"
                  data-lihat-destinasi-kuliner="${item.id}"
                  class="text-xs font-semibold text-bata-700 hover:text-bata-600 underline underline-offset-2 cursor-pointer"
                >
                  Detail wisata
                </button>
              </div>
            </article>
          `;
        })
        .join('');

      gridKulineran.querySelectorAll('[data-catat-kuliner-id]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const id = btn.getAttribute('data-catat-kuliner-id');
          toggleKulinerKeItinerary(id);
        });
      });

      gridKulineran.querySelectorAll('[data-lihat-destinasi-kuliner]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const id = btn.getAttribute('data-lihat-destinasi-kuliner');
          bukaModalDetail(id);
        });
      });
    }

    function renderGridDestinasi() {
      const hasil = dapatkanDestinasiTersaring();

      infoJumlahTampil.innerHTML = `Menampilkan <span class="font-bold text-arang">${hasil.length}</span> dari <span class="font-bold text-arang">${DESTINASI_SURABAYA.length}</span> destinasi`;

      if (hasil.length === 0) {
        gridDestinasi.innerHTML = '';
        if (bagianDirektoriKulineran) bagianDirektoriKulineran.classList.add('hidden');
        statusKosong.classList.remove('hidden');
        return;
      }

      statusKosong.classList.add('hidden');

      if (modeKulineranAktif) {
        gridDestinasi.innerHTML = '';
        if (bagianDirektoriKulineran) {
          bagianDirektoriKulineran.classList.remove('hidden');
          renderGridKulineran(hasil);
        }
        return;
      }

      if (bagianDirektoriKulineran) {
        bagianDirektoriKulineran.classList.add('hidden');
      }

      gridDestinasi.innerHTML = hasil
        .map((item) => {
          const entriRencana = cariItemItinerary(item.id);
          const sudahDiRencana = Boolean(entriRencana);
          const pakaiBundling = Boolean(entriRencana && entriRencana.pakaiBundling);
          const kulinerTercatat = Boolean(entriRencana && entriRencana.catatKuliner);
          const b = item.bundling;
          const k = item.kuliner;
          const sorotan = ekstrakSorotanSingkat(item);

          return `
            <article
              data-id="${item.id}"
              tabindex="0"
              role="button"
              aria-label="Lihat detail ${item.nama}"
              class="kartu-destinasi group bg-krem-50 hover:bg-white border border-krem-200 hover:border-bata-400/60 rounded-3xl overflow-hidden shadow-2xs hover:shadow-kartu transition-all duration-200 flex flex-col cursor-pointer focus:outline-none focus:ring-2 focus:ring-bata-500"
            >
              <div class="relative h-44 sm:h-48 w-full bg-krem-100 overflow-hidden shrink-0">
                <div class="w-full h-full group-hover:scale-[1.03] transition-transform duration-300">
                  ${buatMediaDestinasiHTML(item, 'w-full h-full object-cover object-center block')}
                </div>

                <span class="absolute top-3 left-3 px-2.5 py-1 rounded-xl bg-arang/85 text-krem-50 font-display font-bold text-xs tracking-wider shadow-xs">
                  ${item.nomor}
                </span>

                <span class="absolute top-3 right-3 px-2.5 py-1 rounded-full text-[11px] font-bold backdrop-blur-xs ${kelasBadgeTiket(item.statusTiket)}">
                  ${item.statusTiket}
                </span>

                ${
                  sudahDiRencana
                    ? `<span class="absolute bottom-2.5 left-3 inline-flex items-center gap-1 px-2.5 py-1 rounded-full ${pakaiBundling ? 'bg-bata-600' : 'bg-laut-600'} text-white text-[11px] font-semibold shadow-xs">
                        <svg class="w-3 h-3 text-emas-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                          <polyline points="20 6 9 17 4 12" />
                        </svg>
                        ${pakaiBundling ? 'Bundling di Rencana' : 'Di Rencana'}
                      </span>`
                    : ''
                }
              </div>

              <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between gap-3.5">
                <div class="space-y-2">
                  <div class="flex items-center justify-between gap-2 text-xs">
                    <span class="font-semibold text-bata-700 bg-bata-500/10 px-2.5 py-0.5 rounded-lg">
                      ${item.kategori}
                    </span>
                    <span class="text-abu font-medium truncate">
                      Kec. ${item.kecamatan}
                    </span>
                  </div>

                  <h3 class="font-display font-bold text-base sm:text-[17px] text-arang group-hover:text-bata-700 transition-colors leading-snug">
                    ${item.nama}
                  </h3>

                  <p class="text-xs sm:text-sm text-abu line-clamp-2 leading-relaxed">
                    ${item.overview || item.ringkasan}
                  </p>

                  ${
                    sorotan.length > 0
                      ? `<div class="flex flex-wrap gap-1 pt-0.5">
                          ${sorotan
                            .map(
                              (tag) =>
                                `<span class="inline-block max-w-full truncate px-2 py-0.5 rounded-lg bg-krem-100 border border-krem-200 text-[10px] font-medium text-arang/85" title="${tag}">${tag}</span>`
                            )
                            .join('')}
                        </div>`
                      : ''
                  }

                  ${
                    k
                      ? `<div class="bg-laut-600/8 border border-laut-600/20 rounded-2xl p-2.5 space-y-0.5">
                          <div class="flex items-center justify-between gap-1.5 text-[11px]">
                            <span class="font-extrabold text-laut-700">Kuliner Khas</span>
                            <span class="font-bold text-arang">${kulinerTercatat ? 'Tercatat ✓' : k.kisaranHarga}</span>
                          </div>
                          <p class="text-xs font-bold text-arang truncate" title="${k.menu}">
                            ${k.menu}
                          </p>
                        </div>`
                      : ''
                  }

                  ${
                    b
                      ? `<div class="bg-emas-300/20 border border-emas-400/60 rounded-2xl p-2.5 space-y-1">
                          <div class="flex items-center justify-between gap-1.5">
                            <span class="inline-flex items-center gap-1 text-[11px] font-extrabold text-bata-700">
                              <span>Diskon ${b.diskonPersen}%</span>
                            </span>
                            <span class="text-[11px] font-bold text-emerald-800 bg-emerald-700/10 px-2 py-0.5 rounded-full">
                              Bundling
                            </span>
                          </div>
                          <p class="text-xs font-bold text-arang truncate" title="${b.nama}">
                            ${b.nama}
                          </p>
                          <div class="flex items-center gap-1.5 text-xs">
                            <span class="font-display font-extrabold text-bata-700">${formatRupiah(b.hargaDiskon)}</span>
                            <span class="text-[11px] text-abu line-through">${formatRupiah(b.hargaNormal)}</span>
                          </div>
                        </div>`
                      : ''
                  }
                </div>

                <div class="pt-3 border-t border-krem-200/80 flex items-center justify-between gap-2 text-xs text-abu">
                  <span class="flex items-center gap-1.5 truncate" title="${item.waktuTerbaik}">
                    <svg class="w-3.5 h-3.5 text-laut-600 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                      <circle cx="12" cy="12" r="10" />
                      <polyline points="12 6 12 12 16 14" />
                    </svg>
                    <span class="truncate">${item.waktuTerbaik}</span>
                  </span>
                  <span class="font-semibold text-bata-600 group-hover:translate-x-0.5 transition-transform shrink-0">
                    Lihat Detail Lengkap &rarr;
                  </span>
                </div>
              </div>
            </article>
          `;
        })
        .join('');

      gridDestinasi.querySelectorAll('.kartu-destinasi').forEach((kartu) => {
        const id = kartu.getAttribute('data-id');
        kartu.addEventListener('click', () => bukaModalDetail(id));
        kartu.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            bukaModalDetail(id);
          }
        });
      });
    }

    function perbaruiTampilanFilterKategori() {
      wadahFilterKategori.querySelectorAll('.tombol-kategori').forEach((btn) => {
        const kat = btn.getAttribute('data-kategori');
        if (kat === kategoriAktif) {
          btn.className = 'tombol-kategori px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-bata-600 text-white shadow-xs transition-all cursor-pointer';
        } else {
          btn.className = 'tombol-kategori px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-krem-50 text-abu hover:text-arang border border-krem-300 transition-all cursor-pointer';
        }
      });

      if (tombolFilterBundling) {
        tombolFilterBundling.setAttribute('aria-pressed', String(hanyaBundlingAktif));
        if (hanyaBundlingAktif) {
          tombolFilterBundling.className = 'inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-bata-700 text-emas-300 border border-bata-700 shadow-xs transition-all cursor-pointer';
        } else {
          tombolFilterBundling.className = 'inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-emas-300/35 text-bata-700 hover:bg-emas-300/55 border border-emas-400/70 transition-all cursor-pointer';
        }
      }

      if (tombolModeKulineran) {
        tombolModeKulineran.setAttribute('aria-pressed', String(modeKulineranAktif));
        if (modeKulineranAktif) {
          tombolModeKulineran.className = 'inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-laut-700 text-emas-300 border border-laut-700 shadow-xs transition-all cursor-pointer';
        } else {
          tombolModeKulineran.className = 'inline-flex items-center gap-1.5 px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap bg-laut-600/10 text-laut-700 hover:bg-laut-600/20 border border-laut-600/30 transition-all cursor-pointer';
        }
      }
    }

    function bukaModalDetail(idDestinasi) {
      const item = DESTINASI_SURABAYA.find((d) => d.id === idDestinasi);
      if (!item) return;

      idDestinasiAktifModal = item.id;
      ilustrasiModalDetail.innerHTML = buatMediaDestinasiHTML(item, 'w-full h-full object-cover object-center block');
      nomorModalDetail.textContent = `#${item.nomor}`;
      kategoriModalDetail.textContent = item.kategori;
      judulModalDetail.textContent = item.nama;
      lokasiModalDetail.textContent = `Kecamatan ${item.kecamatan}, Surabaya`;

      statusTiketModalDetail.textContent = item.statusTiket;
      statusTiketModalDetail.className = `inline-flex items-center px-3 py-1 rounded-full text-xs font-bold shrink-0 self-start ${kelasBadgeTiket(item.statusTiket)}`;

      waktuModalDetail.textContent = item.waktuTerbaik;
      biayaModalDetail.textContent = item.biaya;
      ceritaModalDetail.textContent = item.cerita;
      tipsModalDetail.textContent = item.tips;

      if (overviewModalDetail) {
        overviewModalDetail.textContent = item.overview || item.ringkasan;
      }
      if (sejarahKonteksModalDetail) {
        sejarahKonteksModalDetail.textContent = item.historyAndContext || item.cerita;
      }
      if (arsitekturDayaTarikModalDetail) {
        arsitekturDayaTarikModalDetail.textContent = item.architectureAndHighlights || item.ringkasan;
      }
      if (sorotanPoinModalDetail) {
        const poinSorotan = [
          `Kategori: ${item.kategori}`,
          `Wilayah: Kec. ${item.kecamatan}`,
          `Tiket: ${item.statusTiket}`
        ];
        sorotanPoinModalDetail.innerHTML = poinSorotan
          .map(
            (teks) =>
              `<span class="px-2.5 py-1 rounded-lg bg-krem-50 border border-krem-200 text-[11px] font-semibold text-arang">${teks}</span>`
          )
          .join('');
      }
      if (panduanKunjunganModalDetail) {
        panduanKunjunganModalDetail.textContent = item.visitorGuide || item.tips;
      }
      if (aksesTipsModalDetail) {
        aksesTipsModalDetail.textContent = item.accessibilityAndTips || item.tips;
      }

      if (item.kuliner) {
        const k = item.kuliner;
        namaKulinerModal.textContent = k.menu;
        hargaKulinerModal.textContent = k.kisaranHarga;
        rasaKulinerModal.textContent = k.catatanRasa;
        spotKulinerModal.textContent = k.spot;
        waktuKulinerModal.textContent = k.waktuBerburu;
      }

      if (item.bundling) {
        const b = item.bundling;
        const hematRupiah = Math.max(0, (b.hargaNormal || 0) - (b.hargaDiskon || 0));
        namaBundlingModal.textContent = b.nama;
        badgeDiskonModal.textContent = `Hemat ${b.diskonPersen}%`;
        deskripsiBundlingModal.textContent = b.deskripsi;
        hargaNormalBundlingModal.textContent = formatRupiah(b.hargaNormal);
        hargaDiskonBundlingModal.textContent = formatRupiah(b.hargaDiskon);
        nominalHematBundlingModal.textContent = formatRupiah(hematRupiah);
        catatanBundlingModal.textContent = b.catatan || '';
        daftarItemBundlingModal.innerHTML = (b.items || [])
          .map(
            (inc) => `
              <li class="flex items-start gap-2 bg-krem-50/90 border border-krem-200 rounded-xl px-2.5 py-2">
                <svg class="w-3.5 h-3.5 text-emerald-700 shrink-0 mt-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <polyline points="20 6 9 17 4 12" />
                </svg>
                <span class="leading-snug">${inc}</span>
              </li>
            `
          )
          .join('');
      }

      sinkronkanTombolSimpanModal();

      modalDetail.classList.remove('hidden');
      modalDetail.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function tutupModalDetail() {
      modalDetail.classList.add('hidden');
      modalDetail.classList.remove('flex');
      idDestinasiAktifModal = null;
      if (panelItinerary.classList.contains('translate-x-full')) {
        document.body.style.overflow = '';
      }
    }

    function sinkronkanTombolSimpanModal() {
      if (!idDestinasiAktifModal) return;
      const entri = cariItemItinerary(idDestinasiAktifModal);
      const tersimpan = Boolean(entri);
      const pakaiBundling = Boolean(entri && entri.pakaiBundling);

      if (tersimpan) {
        teksTombolSimpan.textContent = pakaiBundling
          ? 'Tersimpan (Paket Bundling Aktif)'
          : 'Tersimpan di Rencana Perjalanan';
        tombolSimpanItinerary.className = 'inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl bg-laut-600 hover:bg-laut-700 text-white text-sm font-semibold shadow-sm transition-all cursor-pointer';
        ikonTombolSimpan.innerHTML = `<polyline points="20 6 9 17 4 12" />`;
      } else {
        teksTombolSimpan.textContent = 'Simpan ke Rencana Perjalanan Saya';
        tombolSimpanItinerary.className = 'inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl bg-bata-600 hover:bg-bata-700 text-white text-sm font-semibold shadow-sm transition-all cursor-pointer';
        ikonTombolSimpan.innerHTML = `<line x1="12" y1="5" x2="12" y2="19" /><line x1="5" y1="12" x2="19" y2="12" />`;
      }

      if (pakaiBundling) {
        teksTombolBundling.textContent = 'Bundling Sudah Masuk Rencana';
        tombolTambahBundlingKeRencana.className = 'w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white text-xs sm:text-sm font-extrabold shadow-xs transition-all cursor-pointer';
        ikonTombolBundling.innerHTML = `<polyline points="20 6 9 17 4 12" />`;
      } else {
        teksTombolBundling.textContent = 'Tambah Bundling ke Rencana';
        tombolTambahBundlingKeRencana.className = 'w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emas-400 hover:bg-emas-500 text-arang text-xs sm:text-sm font-extrabold shadow-xs transition-all cursor-pointer';
        ikonTombolBundling.innerHTML = `<line x1="12" y1="5" x2="12" y2="19" /><line x1="5" y1="12" x2="19" y2="12" />`;
      }

      const kulinerTercatat = Boolean(entri && entri.catatKuliner);
      if (kulinerTercatat) {
        teksTombolKuliner.textContent = 'Kuliner Tercatat di Rencana';
        tombolTambahKulinerKeRencana.className = 'w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white text-xs sm:text-sm font-bold shadow-xs transition-all cursor-pointer';
        ikonTombolKuliner.innerHTML = `<polyline points="20 6 9 17 4 12" />`;
      } else {
        teksTombolKuliner.textContent = 'Catat Kuliner Ini ke Rencana';
        tombolTambahKulinerKeRencana.className = 'w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-laut-600 hover:bg-laut-700 text-white text-xs sm:text-sm font-bold shadow-xs transition-all cursor-pointer';
        ikonTombolKuliner.innerHTML = `<line x1="12" y1="5" x2="12" y2="19" /><line x1="5" y1="12" x2="19" y2="12" />`;
      }
    }

    function toggleKulinerKeItinerary(idDestinasi) {
      const item = DESTINASI_SURABAYA.find((d) => d.id === idDestinasi);
      if (!item || !item.kuliner) return;

      const indeks = daftarItinerary.findIndex((entry) => entry.id === idDestinasi);
      if (indeks > -1) {
        const statusBaru = !daftarItinerary[indeks].catatKuliner;
        daftarItinerary[indeks].catatKuliner = statusBaru;
        tampilkanToast(
          statusBaru
            ? `Kuliner "${item.kuliner.menu}" dicatat ke Rencana Perjalanan.`
            : `Catatan kuliner "${item.kuliner.menu}" dilepas dari Rencana Perjalanan.`
        );
      } else {
        daftarItinerary.push({ id: idDestinasi, pakaiBundling: false, catatKuliner: true });
        tampilkanToast(`"${item.nama}" & kuliner "${item.kuliner.menu}" ditambahkan ke Rencana Perjalanan.`);
      }

      simpanItineraryKeStorage();
      renderPanelItinerary();
      renderGridDestinasi();
      sinkronkanTombolSimpanModal();
    }

    function toggleItinerary(idDestinasi, opsiBundling = null) {
      const item = DESTINASI_SURABAYA.find((d) => d.id === idDestinasi);
      if (!item) return;

      const indeks = daftarItinerary.findIndex((entry) => entry.id === idDestinasi);

      if (opsiBundling === true) {
        if (indeks > -1) {
          if (daftarItinerary[indeks].pakaiBundling) {
            tampilkanToast(`Paket bundling "${item.nama}" sudah ada di Rencana Perjalanan.`);
          } else {
            daftarItinerary[indeks].pakaiBundling = true;
            tampilkanToast(`Paket bundling (${item.bundling.diskonPersen}% diskon) diaktifkan untuk "${item.nama}".`);
          }
        } else {
          daftarItinerary.push({ id: idDestinasi, pakaiBundling: true, catatKuliner: false });
          tampilkanToast(`Bundling "${item.bundling.nama}" ditambahkan ke Rencana Perjalanan.`);
        }
      } else if (indeks > -1) {
        daftarItinerary.splice(indeks, 1);
        tampilkanToast(`"${item.nama}" dihapus dari Rencana Perjalanan.`);
      } else {
        daftarItinerary.push({ id: idDestinasi, pakaiBundling: false, catatKuliner: false });
        tampilkanToast(`"${item.nama}" ditambahkan ke Rencana Perjalanan.`);
      }

      simpanItineraryKeStorage();
      renderPanelItinerary();
      renderGridDestinasi();
      sinkronkanTombolSimpanModal();
    }

    function renderPanelItinerary() {
      const total = daftarItinerary.length;
      badgeJumlahItinerary.textContent = String(total);
      statRencanaHero.textContent = String(total);
      jumlahItemItinerary.textContent = String(total);
      statusSalinItinerary.textContent = '';

      let akumulasiNormal = 0;
      let akumulasiAktif = 0;
      let akumulasiHemat = 0;

      daftarItinerary.forEach((entry) => {
        const item = DESTINASI_SURABAYA.find((d) => d.id === entry.id);
        if (!item || !item.bundling) return;
        const normal = Number(item.bundling.hargaNormal) || 0;
        const diskon = Number(item.bundling.hargaDiskon) || 0;
        akumulasiNormal += normal;
        if (entry.pakaiBundling) {
          akumulasiAktif += diskon;
          akumulasiHemat += Math.max(0, normal - diskon);
        } else {
          akumulasiAktif += normal;
        }
      });

      totalNormalItinerary.textContent = formatRupiah(akumulasiNormal);
      totalBundlingItinerary.textContent = formatRupiah(akumulasiAktif);
      totalHematItinerary.textContent = formatRupiah(akumulasiHemat);

      if (total === 0) {
        tombolKosongkanItinerary.classList.add('hidden');
        tombolSalinItinerary.disabled = true;
        daftarItemItinerary.innerHTML = `
          <div class="bg-krem-100 border border-dashed border-krem-300 rounded-2xl p-7 text-center space-y-2 mt-2">
            <div class="w-11 h-11 rounded-2xl bg-laut-600/12 text-laut-600 flex items-center justify-center mx-auto">
              <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z" />
              </svg>
            </div>
            <p class="font-display font-bold text-sm text-arang">Belum Ada Destinasi Tersimpan</p>
            <p class="text-xs text-abu leading-relaxed">
              Klik salah satu kartu destinasi lalu pilih <strong>Simpan ke Rencana Perjalanan Saya</strong> atau <strong>Tambah Bundling ke Rencana</strong> untuk menyusun rute liburan Anda.
            </p>
          </div>
        `;
        return;
      }

      tombolKosongkanItinerary.classList.remove('hidden');
      tombolSalinItinerary.disabled = false;

      daftarItemItinerary.innerHTML = daftarItinerary
        .map((entry, urutan) => {
          const item = DESTINASI_SURABAYA.find((d) => d.id === entry.id);
          if (!item) return '';
          const b = item.bundling;
          const hargaTampil = entry.pakaiBundling && b ? formatRupiah(b.hargaDiskon) : b ? formatRupiah(b.hargaNormal) : item.statusTiket;
          const hematItem = entry.pakaiBundling && b ? Math.max(0, b.hargaNormal - b.hargaDiskon) : 0;

          return `
            <div class="bg-krem-100 border border-krem-200 rounded-2xl p-3.5 space-y-2.5">
              <div class="flex items-start justify-between gap-3">
                <div class="flex items-start gap-3 min-w-0">
                  <span class="w-6 h-6 rounded-lg ${entry.pakaiBundling ? 'bg-bata-600' : 'bg-laut-600'} text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">
                    ${urutan + 1}
                  </span>
                  <div class="min-w-0">
                    <button
                      type="button"
                      data-buka-detail="${item.id}"
                      class="font-display font-bold text-sm text-arang hover:text-bata-600 text-left leading-snug transition-colors cursor-pointer"
                    >
                      ${item.nama}
                    </button>
                    <p class="text-xs text-abu mt-0.5">
                      Kec. ${item.kecamatan} &bull; <span class="text-laut-700 font-medium">${item.statusTiket}</span>
                    </p>
                    <p class="text-[11px] text-abu mt-1">
                      Waktu terbaik: ${item.waktuTerbaik}
                    </p>
                    ${
                      entry.catatKuliner && item.kuliner
                        ? `<p class="text-[11px] text-laut-700 font-semibold mt-1">
                            Kuliner: ${item.kuliner.menu} (${item.kuliner.kisaranHarga})
                          </p>`
                        : ''
                    }
                  </div>
                </div>

                <button
                  type="button"
                  data-hapus-id="${item.id}"
                  title="Hapus dari rencana"
                  aria-label="Hapus ${item.nama} dari rencana perjalanan"
                  class="p-2 rounded-xl text-abu hover:text-bata-700 hover:bg-bata-500/10 transition-colors shrink-0 cursor-pointer"
                >
                  <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <polyline points="3 6 5 6 21 6" />
                    <path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6" />
                    <path d="M10 11v6" />
                    <path d="M14 11v6" />
                  </svg>
                </button>
              </div>

              ${
                b
                  ? `<div class="pt-2 border-t border-krem-200/80 flex items-center justify-between gap-2 text-xs">
                      <div class="min-w-0">
                        ${
                          entry.pakaiBundling
                            ? `<span class="font-bold text-bata-700">${b.nama}</span>
                               <span class="block text-[11px] text-emerald-800 font-semibold">${hargaTampil} (Hemat ${b.diskonPersen}% / ${formatRupiah(hematItem)})</span>`
                            : `<span class="text-abu">Opsi bundling tersedia: <strong class="text-bata-700">Diskon ${b.diskonPersen}%</strong> (${formatRupiah(b.hargaDiskon)})</span>`
                        }
                      </div>
                      <button
                        type="button"
                        data-toggle-bundling="${item.id}"
                        class="px-2.5 py-1 rounded-lg text-[11px] font-bold shrink-0 transition-colors cursor-pointer ${
                          entry.pakaiBundling
                            ? 'bg-krem-200 text-arang hover:bg-krem-300'
                            : 'bg-emas-400 text-arang hover:bg-emas-500'
                        }"
                      >
                        ${entry.pakaiBundling ? 'Lepas Bundling' : 'Pakai Bundling'}
                      </button>
                    </div>`
                  : ''
              }
            </div>
          `;
        })
        .join('');

      daftarItemItinerary.querySelectorAll('[data-hapus-id]').forEach((tombol) => {
        tombol.addEventListener('click', () => {
          const id = tombol.getAttribute('data-hapus-id');
          toggleItinerary(id);
        });
      });

      daftarItemItinerary.querySelectorAll('[data-buka-detail]').forEach((tombol) => {
        tombol.addEventListener('click', () => {
          const id = tombol.getAttribute('data-buka-detail');
          tutupPanelItinerary();
          bukaModalDetail(id);
        });
      });

      daftarItemItinerary.querySelectorAll('[data-toggle-bundling]').forEach((tombol) => {
        tombol.addEventListener('click', () => {
          const id = tombol.getAttribute('data-toggle-bundling');
          const idx = daftarItinerary.findIndex((d) => d.id === id);
          if (idx > -1) {
            daftarItinerary[idx].pakaiBundling = !daftarItinerary[idx].pakaiBundling;
            simpanItineraryKeStorage();
            renderPanelItinerary();
            renderGridDestinasi();
            sinkronkanTombolSimpanModal();
          }
        });
      });
    }

    function bukaPanelItinerary() {
      backdropItinerary.classList.remove('hidden');
      panelItinerary.classList.remove('translate-x-full');
      document.body.style.overflow = 'hidden';
    }

    function tutupPanelItinerary() {
      panelItinerary.classList.add('translate-x-full');
      backdropItinerary.classList.add('hidden');
      if (modalDetail.classList.contains('hidden')) {
        document.body.style.overflow = '';
      }
    }

    function salinRingkasanItinerary() {
      if (daftarItinerary.length === 0) return;

      let totalNormal = 0;
      let totalAktif = 0;
      let totalHemat = 0;

      const baris = [
        'RENCANA PERJALANAN SURABAYA',
        '----------------------------',
        ...daftarItinerary.map((entry, idx) => {
          const item = DESTINASI_SURABAYA.find((d) => d.id === entry.id);
          if (!item) return '';
          const b = item.bundling;
          const k = item.kuliner;
          if (b) {
            totalNormal += b.hargaNormal;
            const labelKuliner = entry.catatKuliner && k ? ` | Kuliner: ${k.menu} (${k.kisaranHarga})` : '';
            if (entry.pakaiBundling) {
              totalAktif += b.hargaDiskon;
              totalHemat += Math.max(0, b.hargaNormal - b.hargaDiskon);
              return `${idx + 1}. ${item.nama} (Kec. ${item.kecamatan}) — ${item.waktuTerbaik} | Bundling: ${b.nama} (${formatRupiah(b.hargaDiskon)}, Diskon ${b.diskonPersen}%)${labelKuliner}`;
            }
            totalAktif += b.hargaNormal;
            return `${idx + 1}. ${item.nama} (Kec. ${item.kecamatan}) — ${item.waktuTerbaik} | Estimasi Normal: ${formatRupiah(b.hargaNormal)}${labelKuliner}`;
          }
          const labelKulinerTanpaBundling = entry.catatKuliner && k ? ` | Kuliner: ${k.menu} (${k.kisaranHarga})` : '';
          return `${idx + 1}. ${item.nama} (Kec. ${item.kecamatan}) — ${item.waktuTerbaik} [${item.statusTiket}]${labelKulinerTanpaBundling}`;
        }),
        '----------------------------',
        `Total Estimasi Normal: ${formatRupiah(totalNormal)}`,
        `Total Harga Bundling Aktif: ${formatRupiah(totalAktif)}`,
        `Total Hemat: ${formatRupiah(totalHemat)}`
      ].join('\n');

      try {
        const areaSementara = document.createElement('textarea');
        areaSementara.value = baris;
        areaSementara.setAttribute('readonly', '');
        areaSementara.style.position = 'absolute';
        areaSementara.style.left = '-9999px';
        document.body.appendChild(areaSementara);
        areaSementara.select();
        const berhasil = document.execCommand('copy');
        document.body.removeChild(areaSementara);

        if (berhasil) {
          statusSalinItinerary.textContent = 'Ringkasan rencana & total biaya bundling berhasil disalin.';
          tampilkanToast('Ringkasan rencana perjalanan disalin.');
        } else {
          statusSalinItinerary.textContent = 'Tidak dapat menyalin otomatis pada peramban ini.';
        }
      } catch (err) {
        statusSalinItinerary.textContent = 'Salin manual dari daftar di atas.';
      }
    }

    // ==================== EVENT LISTENERS ====================
    wadahFilterKategori.querySelectorAll('.tombol-kategori').forEach((btn) => {
      btn.addEventListener('click', () => {
        kategoriAktif = btn.getAttribute('data-kategori');
        perbaruiTampilanFilterKategori();
        renderGridDestinasi();
      });
    });

    if (tombolFilterBundling) {
      tombolFilterBundling.addEventListener('click', () => {
        hanyaBundlingAktif = !hanyaBundlingAktif;
        perbaruiTampilanFilterKategori();
        renderGridDestinasi();
      });
    }

    if (tombolModeKulineran) {
      tombolModeKulineran.addEventListener('click', () => {
        modeKulineranAktif = !modeKulineranAktif;
        perbaruiTampilanFilterKategori();
        renderGridDestinasi();
      });
    }

    if (tombolKembaliGridWisata) {
      tombolKembaliGridWisata.addEventListener('click', () => {
        modeKulineranAktif = false;
        perbaruiTampilanFilterKategori();
        renderGridDestinasi();
      });
    }

    inputPencarian.addEventListener('input', (e) => {
      kataKunciPencarian = e.target.value;
      if (kataKunciPencarian.length > 0) {
        tombolHapusCari.classList.remove('hidden');
        tombolHapusCari.classList.add('flex');
      } else {
        tombolHapusCari.classList.add('hidden');
        tombolHapusCari.classList.remove('flex');
      }
      renderGridDestinasi();
    });

    tombolHapusCari.addEventListener('click', () => {
      inputPencarian.value = '';
      kataKunciPencarian = '';
      tombolHapusCari.classList.add('hidden');
      tombolHapusCari.classList.remove('flex');
      renderGridDestinasi();
      inputPencarian.focus();
    });

    tombolResetFilter.addEventListener('click', () => {
      kategoriAktif = 'Semua';
      hanyaBundlingAktif = false;
      modeKulineranAktif = false;
      kataKunciPencarian = '';
      inputPencarian.value = '';
      tombolHapusCari.classList.add('hidden');
      tombolHapusCari.classList.remove('flex');
      perbaruiTampilanFilterKategori();
      renderGridDestinasi();
    });

    document.getElementById('tombolTutupModal').addEventListener('click', tutupModalDetail);
    modalDetail.addEventListener('click', (e) => {
      if (e.target === modalDetail) tutupModalDetail();
    });

    tombolSimpanItinerary.addEventListener('click', () => {
      if (idDestinasiAktifModal) {
        toggleItinerary(idDestinasiAktifModal, null);
      }
    });

    tombolTambahBundlingKeRencana.addEventListener('click', () => {
      if (idDestinasiAktifModal) {
        toggleItinerary(idDestinasiAktifModal, true);
      }
    });

    if (tombolTambahKulinerKeRencana) {
      tombolTambahKulinerKeRencana.addEventListener('click', () => {
        if (idDestinasiAktifModal) {
          toggleKulinerKeItinerary(idDestinasiAktifModal);
        }
      });
    }

    document.getElementById('tombolBukaItineraryDariModal').addEventListener('click', () => {
      tutupModalDetail();
      bukaPanelItinerary();
    });

    document.getElementById('tombolBukaItinerary').addEventListener('click', bukaPanelItinerary);
    document.getElementById('tombolHeroItinerary').addEventListener('click', bukaPanelItinerary);
    document.getElementById('tombolTutupItinerary').addEventListener('click', tutupPanelItinerary);
    backdropItinerary.addEventListener('click', tutupPanelItinerary);

    tombolKosongkanItinerary.addEventListener('click', () => {
      daftarItinerary = [];
      simpanItineraryKeStorage();
      renderPanelItinerary();
      renderGridDestinasi();
      sinkronkanTombolSimpanModal();
      tampilkanToast('Semua item rencana perjalanan telah dikosongkan.');
    });

    tombolSalinItinerary.addEventListener('click', salinRingkasanItinerary);

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        if (!modalDetail.classList.contains('hidden')) {
          tutupModalDetail();
        } else if (!panelItinerary.classList.contains('translate-x-full')) {
          tutupPanelItinerary();
        }
      }
    });

    // ==================== INISIALISASI AWAL ====================
    (function pasangFallbackHero() {
      const imgHero = document.getElementById('fotoHeroSurabaya');
      const fallbackHero = document.getElementById('fallbackHeroSurabaya');
      if (!imgHero || !fallbackHero) return;

      imgHero.addEventListener('error', () => {
        if (!imgHero.dataset.cadanganDicoba) {
          imgHero.dataset.cadanganDicoba = '1';
          imgHero.src = 'https://commons.wikimedia.org/wiki/Special:FilePath/Patung_suroboyo.jpg?width=1000';
          return;
        }
        imgHero.classList.add('hidden');
        fallbackHero.classList.remove('hidden');
      });
    })();

    renderGridDestinasi();
    renderPanelItinerary();
  </script>
</body>
</html>
