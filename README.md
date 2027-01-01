# 7AQR-max.githun.io
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>جدول قسم طب الأطفال</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            arabic: ['Cairo', 'sans-serif'],
          },
          colors: {
            medical: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              200: '#99f6e4',
              500: '#14b8a6',
              600: '#0d9488',
              700: '#0f766e',
              800: '#115e59',
              900: '#134e4a',
            }
          }
        }
      }
    }
  </script>
  <style>
    :root {
      color-scheme: light;
    }
    html.dark {
      color-scheme: dark;
    }
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #f4f7f9;
      background-image:
        radial-gradient(at 85% 0%, rgba(20, 184, 166, 0.11) 0px, transparent 50%),
        radial-gradient(at 10% 10%, rgba(99, 102, 241, 0.08) 0px, transparent 45%);
      color: #0f172a;
      transition: background-color 0.25s ease, color 0.25s ease;
    }
    html.dark body {
      background-color: #070b14;
      background-image:
        radial-gradient(at 85% 0%, rgba(13, 148, 136, 0.16) 0px, transparent 50%),
        radial-gradient(at 10% 10%, rgba(79, 70, 229, 0.12) 0px, transparent 45%);
      color: #f1f5f9;
    }
    .surface-card {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(226, 232, 240, 0.9);
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04), 0 10px 30px -12px rgba(15, 23, 42, 0.06);
      transition: background-color 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
    }
    html.dark .surface-card {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(51, 65, 85, 0.65);
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25), 0 14px 32px -12px rgba(0, 0, 0, 0.45);
    }
    .tab-active {
      background: linear-gradient(135deg, #0d9488 0%, #0f766e 100%);
      color: #ffffff;
      box-shadow: 0 6px 16px -4px rgba(13, 148, 136, 0.45);
    }
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }
    select.custom-select {
      appearance: none;
      -webkit-appearance: none;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 24 24' stroke='%2364748b'%3E%3Cpath stroke-linecap='round' stroke-linejoin='round' stroke-width='2.2' d='M19 9l-7 7-7-7'/%3E%3C/svg%3E");
      background-repeat: no-repeat;
      background-position: left 0.9rem center;
      background-size: 1.05rem;
      padding-left: 2.5rem;
    }
    html.dark select.custom-select {
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 24 24' stroke='%2394a3b8'%3E%3Cpath stroke-linecap='round' stroke-linejoin='round' stroke-width='2.2' d='M19 9l-7 7-7-7'/%3E%3C/svg%3E");
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    html.dark ::-webkit-scrollbar-thumb {
      background: #334155;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up {
      animation: fadeSlideUp 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* =========================================================================
       تنسيقات الطباعة الاحترافية المخصصة (PDF / Print)
       ========================================================================= */
    .print-only-container {
      display: none;
    }
    @media print {
      @page {
        size: A4 portrait;
        margin: 10mm 11mm;
      }
      .no-print,
      .screen-only {
        display: none !important;
      }
      .print-only-container {
        display: block !important;
      }
      body {
        background: #ffffff !important;
        background-image: none !important;
        color: #0f172a !important;
        font-size: 10.5pt !important;
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
      }

      /* جدول النوبات المطبوع */
      .print-shifts-table {
        width: 100%;
        border-collapse: collapse;
        font-size: 9.2pt;
        border: 1.5px solid #cbd5e1;
      }
      .print-shifts-table th {
        background: #0f766e !important;
        color: #ffffff !important;
        font-weight: 800;
        padding: 7px 9px;
        text-align: right;
        border: 1px solid #0d9488;
      }
      .print-shifts-table td {
        padding: 6.5px 9px;
        border: 1px solid #cbd5e1;
        text-align: right;
        vertical-align: middle;
      }
      .print-shifts-table tr:nth-child(even) td {
        background-color: #f8fafc !important;
      }

      /* جدول الروتيشن اليومي المطبوع مع فواصل الأسابيع ودمج الخلية */
      .print-rot-table {
        width: 100%;
        border-collapse: collapse;
        font-size: 9pt;
      }
      .print-rot-table thead th {
        background: #1e293b !important;
        color: #ffffff !important;
        font-weight: 800;
        padding: 7px 8px;
        text-align: right;
        border: 1px solid #334155;
      }
      .print-rot-table tbody.week-group {
        break-inside: avoid;
        page-break-inside: avoid;
      }
      .print-rot-table td {
        border: 1px solid #cbd5e1;
        padding: 5.5px 8px;
        text-align: right;
        vertical-align: middle;
      }
      /* خلية الأسبوع المدمجة */
      .print-week-cell {
        background: linear-gradient(180deg, #f0fdfa 0%, #e6fffa 100%) !important;
        border-right: 3px solid #0d9488 !important;
        text-align: center !important;
        vertical-align: middle !important;
        padding: 8px 6px !important;
      }
      /* صف الفاصل البسيط بين الأسابيع */
      .print-week-spacer td {
        height: 9px !important;
        padding: 0 !important;
        border: none !important;
        background: transparent !important;
      }
      /* تمييز صف يوم النوبة بلون دافئ بارز */
      .print-shift-row td {
        background-color: #fef3c7 !important;
        border-top: 1.5px solid #f59e0b !important;
        border-bottom: 1.5px solid #f59e0b !important;
      }
      .print-shift-row td:last-child {
        border-left: 3px solid #d97706 !important;
      }
      .print-section-break {
        break-inside: avoid;
        page-break-inside: avoid;
      }
    }
  </style>
  <script>
    (function () {
      try {
        const savedTheme = localStorage.getItem('peds_theme_mode');
        if (savedTheme === 'dark') {
          document.documentElement.classList.add('dark');
        }
      } catch (e) {}
    })();
  </script>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-teal-100 selection:text-teal-900 dark:selection:bg-teal-900 dark:selection:text-teal-100">

  <!-- إشعار النسخ -->
  <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden transition-all duration-300 transform translate-y-4 opacity-0 pointer-events-none no-print">
    <div class="bg-slate-900/95 dark:bg-slate-800/95 backdrop-blur-md text-white px-5 py-3 rounded-2xl shadow-2xl flex items-center gap-3 text-sm font-bold border border-slate-700/80">
      <span class="w-6 h-6 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center shrink-0">
        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7" />
        </svg>
      </span>
      <span id="toast-msg">تم النسخ بنجاح</span>
    </div>
  </div>

  <!-- الرأس العلوي -->
  <header class="sticky top-0 z-40 no-print bg-white/80 dark:bg-slate-950/80 backdrop-blur-xl border-b border-slate-200/80 dark:border-slate-800/80 transition-colors">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3.5 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-teal-500 to-teal-700 text-white shadow-md shadow-teal-600/20 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
          </svg>
        </div>
        <div class="min-w-0">
          <h1 class="text-base sm:text-lg font-black tracking-tight text-slate-900 dark:text-white truncate">
            جدول قسم طب الأطفال
          </h1>
          <p class="text-[11px] sm:text-xs font-semibold text-slate-500 dark:text-slate-400 truncate">
            الروتيشن السريري وجدول النوبات
          </p>
        </div>
      </div>

      <button
        id="theme-toggle-btn"
        onclick="toggleTheme()"
        type="button"
        aria-label="تبديل المظهر الداكن أو الفاتح"
        class="shrink-0 inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200/80 dark:bg-slate-800/90 dark:hover:bg-slate-700 active:scale-95 text-slate-700 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700 text-xs sm:text-sm font-bold transition cursor-pointer"
      >
        <svg id="icon-moon" class="w-4 h-4 text-indigo-600 dark:text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
        </svg>
        <svg id="icon-sun" class="w-4 h-4 text-amber-400 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
        </svg>
      </button>
    </div>
  </header>

  <!-- المحتوى التفاعلي للشاشة -->
  <main class="screen-only flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-5 sm:py-7 space-y-5 sm:space-y-6">

    <!-- بطاقة اختيار الطالب -->
    <section class="surface-card rounded-3xl p-4 sm:p-5 no-print">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
        <label for="student-select" class="text-xs sm:text-sm font-extrabold text-slate-700 dark:text-slate-200 flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-teal-500"></span>
          <span>اختر الطالب لعرض الجدول</span>
        </label>
        <span class="text-[11px] font-bold text-slate-400 dark:text-slate-500">39 طالباً • 12 فريقاً سريرياً</span>
      </div>

      <div>
        <select
          id="student-select"
          onchange="selectStudent(this.value)"
          class="custom-select w-full rounded-2xl border border-slate-200 dark:border-slate-700/90 bg-white dark:bg-slate-900 px-4 py-3 text-xs sm:text-sm font-extrabold text-slate-800 dark:text-slate-100 focus:border-teal-500 dark:focus:border-teal-400 focus:outline-none focus:ring-4 focus:ring-teal-500/15 transition cursor-pointer"
        ></select>
      </div>
    </section>

    <!-- لوحة بيانات الطالب والإحصائيات والنوبة القادمة -->
    <section class="surface-card rounded-3xl p-5 sm:p-6 space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-start justify-between gap-4 pb-5 border-b border-slate-100 dark:border-slate-800/80">
        <div class="flex items-start gap-3.5 min-w-0">
          <div id="student-avatar" class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-gradient-to-br from-teal-500/15 to-indigo-500/15 dark:from-teal-500/25 dark:to-indigo-500/25 border border-teal-200/80 dark:border-teal-700/60 text-teal-800 dark:text-teal-200 flex items-center justify-center font-black text-base sm:text-lg shrink-0 tabular-nums">
            01
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-2.5 flex-wrap">
              <h2 id="student-name-display" class="text-xl sm:text-2xl font-black text-slate-900 dark:text-white tracking-tight">—</h2>
              <span id="student-squad-badge" class="text-xs font-extrabold px-3 py-1 rounded-full bg-teal-50 dark:bg-teal-950/80 text-teal-800 dark:text-teal-300 border border-teal-200/80 dark:border-teal-800">الفريق السريري (S1)</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-1 font-semibold">
              قسم طب الأطفال
            </p>
            <div id="squad-mates-row" class="mt-2.5 flex items-center flex-wrap gap-1.5 no-print"></div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2 shrink-0 no-print">
          <button onclick="copyScheduleText()" type="button" class="flex-1 sm:flex-initial px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 dark:bg-slate-800 dark:hover:bg-slate-700 active:scale-[0.98] text-white text-xs sm:text-sm font-extrabold shadow-sm border border-transparent dark:border-slate-700 transition flex items-center justify-center gap-2 cursor-pointer">
            <svg class="w-4 h-4 text-teal-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3" />
            </svg>
            <span>نسخ الجدول</span>
          </button>
          <button onclick="printStudentReport()" type="button" class="flex-1 sm:flex-initial px-4 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 active:scale-[0.98] text-white text-xs sm:text-sm font-extrabold shadow-sm shadow-teal-600/20 transition flex items-center justify-center gap-2 cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
            </svg>
            <span>طباعة / PDF</span>
          </button>
        </div>
      </div>

      <!-- إحصائيات النوبات -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div class="rounded-2xl bg-gradient-to-br from-amber-50/90 to-orange-50/40 dark:from-amber-950/35 dark:to-slate-900/60 border border-amber-200/80 dark:border-amber-800/50 p-4 flex items-center justify-between gap-3">
          <div>
            <div class="text-xs font-extrabold text-amber-800 dark:text-amber-300">إجمالي النوبات</div>
            <div class="flex items-baseline gap-2 mt-1">
              <div id="kpi-total-shifts" class="text-2xl sm:text-3xl font-black text-amber-950 dark:text-amber-100 tabular-nums">0</div>
              <span id="kpi-progress-text" class="text-[11px] font-bold text-amber-700/90 dark:text-amber-400">خلال 9 أسابيع</span>
            </div>
          </div>
          <div class="w-10 h-10 rounded-xl bg-amber-500/15 dark:bg-amber-500/20 text-amber-700 dark:text-amber-300 flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
        </div>

        <div class="rounded-2xl bg-gradient-to-br from-indigo-50/90 to-blue-50/40 dark:from-indigo-950/35 dark:to-slate-900/60 border border-indigo-200/80 dark:border-indigo-800/50 p-4 flex items-center justify-between gap-3">
          <div>
            <div class="text-xs font-extrabold text-indigo-800 dark:text-indigo-300">نوبات الجامعي</div>
            <div class="flex items-baseline gap-2 mt-1">
              <div id="kpi-uni-shifts" class="text-2xl sm:text-3xl font-black text-indigo-950 dark:text-indigo-100 tabular-nums">0</div>
              <span class="text-[11px] font-bold text-indigo-700/90 dark:text-indigo-400">المستشفى الجامعي</span>
            </div>
          </div>
          <div class="w-10 h-10 rounded-xl bg-indigo-500/15 dark:bg-indigo-500/20 text-indigo-700 dark:text-indigo-300 flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
            </svg>
          </div>
        </div>

        <div class="rounded-2xl bg-gradient-to-br from-emerald-50/90 to-teal-50/40 dark:from-emerald-950/35 dark:to-slate-900/60 border border-emerald-200/80 dark:border-emerald-800/50 p-4 flex items-center justify-between gap-3">
          <div>
            <div class="text-xs font-extrabold text-emerald-800 dark:text-emerald-300">نوبات المكلا</div>
            <div class="flex items-baseline gap-2 mt-1">
              <div id="kpi-muk-shifts" class="text-2xl sm:text-3xl font-black text-emerald-950 dark:text-emerald-100 tabular-nums">0</div>
              <span class="text-[11px] font-bold text-emerald-700/90 dark:text-emerald-400">مستشفى المكلا</span>
            </div>
          </div>
          <div class="w-10 h-10 rounded-xl bg-emerald-500/15 dark:bg-emerald-500/20 text-emerald-700 dark:text-emerald-300 flex items-center justify-center shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
            </svg>
          </div>
        </div>
      </div>

      <!-- بطاقة النوبة القادمة الديناميكية -->
      <div id="next-shift-card" class="rounded-2xl border border-amber-300/90 dark:border-amber-700/60 bg-gradient-to-br from-amber-50/90 via-orange-50/50 to-white dark:from-amber-950/40 dark:via-slate-900/90 dark:to-slate-900 p-4 sm:p-5 transition-all">
        <div class="flex items-center justify-between flex-wrap gap-2 mb-3">
          <div class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
            <span class="text-xs sm:text-sm font-black text-amber-950 dark:text-amber-200">النوبة القادمة</span>
            <span id="next-shift-status-pill" class="hidden text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-rose-600 text-white shadow-sm">نوبة اليوم!</span>
          </div>
          <span id="next-shift-badge" class="text-xs font-extrabold bg-amber-100 dark:bg-amber-900/70 text-amber-900 dark:text-amber-200 border border-amber-200/90 dark:border-amber-700/70 px-3 py-1 rounded-xl">الأسبوع الأول</span>
        </div>
        <div id="next-shift-body" class="text-sm text-slate-800 dark:text-slate-200"></div>
      </div>
    </section>

    <!-- تبويبات العرض وفلتر الأسبوع -->
    <section class="space-y-4">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 no-print">
        <div class="bg-white/90 dark:bg-slate-900/90 p-1.5 rounded-2xl border border-slate-200/90 dark:border-slate-800 shadow-sm inline-flex gap-1.5 w-full md:w-auto">
          <button id="tab-rotations" onclick="switchTab('rotations')" type="button" class="tab-active flex-1 md:flex-initial px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold transition cursor-pointer flex items-center justify-center gap-2">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
            </svg>
            <span>الجدول اليومي والروتيشن</span>
          </button>
          <button id="tab-shifts" onclick="switchTab('shifts')" type="button" class="flex-1 md:flex-initial px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition cursor-pointer flex items-center justify-center gap-2">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
            </svg>
            <span>جدول النوبات</span>
          </button>
        </div>

        <div id="week-filter-wrapper" class="flex items-center gap-2 w-full md:w-auto">
          <button
            type="button"
            onclick="stepWeek(-1)"
            id="prev-week-btn"
            aria-label="الأسبوع السابق"
            title="الأسبوع السابق"
            class="w-10 h-10 rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 disabled:opacity-40 disabled:pointer-events-none text-slate-700 dark:text-slate-200 flex items-center justify-center transition cursor-pointer shrink-0 shadow-sm"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7" />
            </svg>
          </button>

          <select id="filter-week" onchange="renderActiveTab()" class="custom-select flex-1 md:w-64 rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 px-3.5 py-2.5 text-xs sm:text-sm font-extrabold text-slate-700 dark:text-slate-100 focus:border-teal-500 dark:focus:border-teal-400 focus:outline-none focus:ring-4 focus:ring-teal-500/15 cursor-pointer shadow-sm">
            <option value="1" selected>الأسبوع الأول (4 – 7 يناير)</option>
            <option value="2">الأسبوع الثاني (9 – 14 يناير)</option>
            <option value="3">الأسبوع الثالث (16 – 21 يناير)</option>
            <option value="4">الأسبوع الرابع (23 – 28 يناير)</option>
            <option value="5">الأسبوع الخامس (30 يناير – 4 فبراير)</option>
            <option value="6">الأسبوع السادس (20 – 25 مارس)</option>
            <option value="7">الأسبوع السابع (27 مارس – 1 أبريل)</option>
            <option value="8">الأسبوع الثامن (3 – 8 أبريل)</option>
            <option value="9">الأسبوع التاسع (10 – 14 أبريل)</option>
          </select>

          <button
            type="button"
            onclick="stepWeek(1)"
            id="next-week-btn"
            aria-label="الأسبوع التالي"
            title="الأسبوع التالي"
            class="w-10 h-10 rounded-xl border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 disabled:opacity-40 disabled:pointer-events-none text-slate-700 dark:text-slate-200 flex items-center justify-center transition cursor-pointer shrink-0 shadow-sm"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
        </div>
      </div>

      <!-- منطقة عرض محتوى التبويب النشط -->
      <div id="tab-content-area" class="surface-card rounded-3xl p-4 sm:p-6"></div>
    </section>

  </main>

  <!-- قالب الطباعة الاحترافي المخصص (يظهر فقط عند الطباعة / PDF) -->
  <div id="print-report-container" class="print-only-container" dir="rtl"></div>

  <!-- التذييل -->
  <footer class="bg-white/70 dark:bg-slate-950/70 backdrop-blur-md border-t border-slate-200/80 dark:border-slate-800/80 py-4 mt-auto no-print">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 text-center text-xs font-semibold text-slate-500 dark:text-slate-400">
      جدول قسم طب الأطفال • 2027م
    </div>
  </footer>

  <script>
    // =========================================================================
    // 1. قاعدة البيانات الكاملة لجميع الطلاب (39 طالباً) والفرق السريرية (S1-S12)
    // =========================================================================
    const STUDENTS = [
      // S1
      { id: "st_01", num: 1,  name: "عائشة بقرف",               squad: "S1" },
      { id: "st_02", num: 2,  name: "عائشة باحسين",             squad: "S1" },
      { id: "st_03", num: 3,  name: "علياء العطاس",             squad: "S1" },
      // S2
      { id: "st_04", num: 4,  name: "مريم مفلح",                squad: "S2" },
      { id: "st_05", num: 5,  name: "ريم بن مزروع",             squad: "S2" },
      { id: "st_06", num: 6,  name: "أحلام العكبري",            squad: "S2" },
      // S3
      { id: "st_07", num: 7,  name: "حسام الخلاقي",             squad: "S3" },
      { id: "st_08", num: 8,  name: "فهد بافرج",                squad: "S3" },
      { id: "st_09", num: 9,  name: "مبارك باكرموم",            squad: "S3" },
      // S4
      { id: "st_10", num: 10, name: "أسامة العمودي",            squad: "S4" },
      { id: "st_11", num: 11, name: "عبدالله جعيل",             squad: "S4" },
      { id: "st_12", num: 12, name: "يونس بامهدي",              squad: "S4" },
      { id: "st_13", num: 13, name: "أبوبكر بن محفوظ",          squad: "S4" },
      // S5
      { id: "st_14", num: 14, name: "أسماء باوزير",             squad: "S5" },
      { id: "st_15", num: 15, name: "ميمونة باخميس",            squad: "S5" },
      { id: "st_16", num: 16, name: "سناء العباد",              squad: "S5" },
      // S6
      { id: "st_17", num: 17, name: "صقر باراس",                squad: "S6" },
      { id: "st_18", num: 18, name: "سالم بن بريك",             squad: "S6" },
      { id: "st_19", num: 19, name: "أحمد الجابري",             squad: "S6" },
      { id: "st_20", num: 20, name: "إبراهيم نشوان",            squad: "S6" },
      // S7
      { id: "st_21", num: 21, name: "عمر باحسين",               squad: "S7" },
      { id: "st_22", num: 22, name: "عمر الحامد",               squad: "S7" },
      { id: "st_23", num: 23, name: "صلاح الدين بن علي جابر",   squad: "S7" },
      // S8
      { id: "st_24", num: 24, name: "عمر بلكديش",               squad: "S8" },
      { id: "st_25", num: 25, name: "إبراهيم برهيش",            squad: "S8" },
      { id: "st_26", num: 26, name: "حارث مقبل",                squad: "S8" },
      { id: "st_27", num: 27, name: "أحمد باطرفي",              squad: "S8" },
      // S9
      { id: "st_28", num: 28, name: "دانية بادغيش",             squad: "S9" },
      { id: "st_29", num: 29, name: "خولة باجقام",              squad: "S9" },
      { id: "st_30", num: 30, name: "سارة باغريب",              squad: "S9" },
      // S10
      { id: "st_31", num: 31, name: "دعاء روسما",               squad: "S10" },
      { id: "st_32", num: 32, name: "سعيدة باطويهر",            squad: "S10" },
      { id: "st_33", num: 33, name: "آلاء السعدي",              squad: "S10" },
      // S11
      { id: "st_34", num: 34, name: "فاطمة باعقيل",             squad: "S11" },
      { id: "st_35", num: 35, name: "روزا عبد الحافظ",          squad: "S11" },
      { id: "st_36", num: 36, name: "صفاء بامحيسون",            squad: "S11" },
      // S12
      { id: "st_37", num: 37, name: "أحمد الكاف",               squad: "S12" },
      { id: "st_38", num: 38, name: "أسامة بن دهري",            squad: "S12" },
      { id: "st_39", num: 39, name: "عبدالله باعامر",           squad: "S12" }
    ];

    const WEEKS_INFO = {
      1: { title: "الأسبوع الأول",   shortRange: "4 – 7 يناير",       range: "4 – 7 يناير 2027",    start: "2027-01-04", end: "2027-01-08" },
      2: { title: "الأسبوع الثاني",  shortRange: "9 – 14 يناير",      range: "9 – 14 يناير 2027",   start: "2027-01-09", end: "2027-01-15" },
      3: { title: "الأسبوع الثالث",  shortRange: "16 – 21 يناير",     range: "16 – 21 يناير 2027",  start: "2027-01-16", end: "2027-01-22" },
      4: { title: "الأسبوع الرابع",  shortRange: "23 – 28 يناير",     range: "23 – 28 يناير 2027",  start: "2027-01-23", end: "2027-01-29" },
      5: { title: "الأسبوع الخامس",  shortRange: "30 يناير – 4 فبراير", range: "30 يناير – 4 فبراير", start: "2027-01-30", end: "2027-02-05" },
      6: { title: "الأسبوع السادس",  shortRange: "20 – 25 مارس",      range: "20 – 25 مارس 2027",   start: "2027-03-20", end: "2027-03-26" },
      7: { title: "الأسبوع السابع",  shortRange: "27 مارس – 1 أبريل",  range: "27 مارس – 1 أبريل",   start: "2027-03-27", end: "2027-04-02" },
      8: { title: "الأسبوع الثامن",  shortRange: "3 – 8 أبريل",       range: "3 – 8 أبريل 2027",    start: "2027-04-03", end: "2027-04-09" },
      9: { title: "الأسبوع التاسع",  shortRange: "10 – 14 أبريل",    range: "10 – 14 أبريل 2027",  start: "2027-04-10", end: "2027-04-14" }
    };

    // =========================================================================
    // 2. بيانات الروتيشن اليومي
    // =========================================================================
    const ROTATION_BLOCKS = [
      // الأسبوع الأول
      { week: 1, dates: ["2027-01-05"], A: ["S1","S2","S3","S4"], B: ["S5","S6","S7","S8"], C: ["S9","S10","S11","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 1, dates: ["2027-01-06"], A: ["S1","S2","S3","S4"], B: ["S5","S6","S7","S8"], C: ["S9","S10","S11","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 1, dates: ["2027-01-07"], A: ["S1","S2","S3","S4"], B: ["S5","S6","S7","S8"], C: ["S9","S10","S11","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع الثاني
      { week: 2, dates: ["2027-01-10"], A: ["S9","S2","S12","S4"], B: ["S10","S11","S6","S8"], C: ["S5","S1","S3","S7"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 2, dates: ["2027-01-11"], A: ["S9","S2","S12","S4"], B: ["S10","S11","S6","S8"], C: ["S5","S1","S3","S7"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } },
      { week: 2, dates: ["2027-01-12"], A: ["S9","S2","S12","S4"], B: ["S10","S11","S6","S8"], C: ["S5","S1","S3","S7"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 2, dates: ["2027-01-13"], A: ["S1","S2","S10","S3"], B: ["S5","S9","S8","S7"],  C: ["S11","S6","S12","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 2, dates: ["2027-01-14"], A: ["S1","S2","S10","S3"], B: ["S5","S9","S8","S7"],  C: ["S11","S6","S12","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع الثالث
      { week: 3, dates: ["2027-01-17"], A: ["S10","S11","S6","S8"], B: ["S9","S1","S12","S3"], C: ["S5","S2","S7","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 3, dates: ["2027-01-18"], A: ["S10","S11","S6","S8"], B: ["S9","S1","S12","S3"], C: ["S5","S2","S7","S4"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } },
      { week: 3, dates: ["2027-01-19"], A: ["S10","S11","S6","S8"], B: ["S9","S1","S12","S3"], C: ["S5","S2","S7","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 3, dates: ["2027-01-20"], A: ["S11","S5","S7","S6"],  B: ["S2","S1","S3","S4"],  C: ["S10","S9","S8","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 3, dates: ["2027-01-21"], A: ["S11","S5","S7","S6"],  B: ["S2","S1","S3","S4"],  C: ["S10","S9","S8","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع الرابع
      { week: 4, dates: ["2027-01-24"], A: ["S11","S10","S8","S7"], B: ["S1","S9","S3","S4"], C: ["S5","S2","S6","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 4, dates: ["2027-01-25"], A: ["S11","S10","S8","S7"], B: ["S1","S9","S3","S4"], C: ["S5","S2","S6","S12"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } },
      { week: 4, dates: ["2027-01-26"], A: ["S11","S10","S8","S7"], B: ["S1","S9","S3","S4"], C: ["S5","S2","S6","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 4, dates: ["2027-01-27"], A: ["S5","S11","S7","S6"],  B: ["S2","S1","S4","S12"], C: ["S9","S10","S3","S8"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 4, dates: ["2027-01-28"], A: ["S5","S11","S7","S6"],  B: ["S2","S1","S4","S12"], C: ["S9","S10","S3","S8"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع الخامس
      { week: 5, dates: ["2027-01-31"], A: ["S9","S1","S2","S12"], B: ["S10","S11","S5","S6"], C: ["S4","S3","S8","S7"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 5, dates: ["2027-02-01"], A: ["S9","S1","S2","S12"], B: ["S10","S11","S5","S6"], C: ["S4","S3","S8","S7"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } },
      { week: 5, dates: ["2027-02-02"], A: ["S9","S1","S2","S12"], B: ["S10","S11","S5","S6"], C: ["S4","S3","S8","S7"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 5, dates: ["2027-02-03"], A: ["S1","S12","S3","S4"], B: ["S11","S6","S7","S8"],  C: ["S5","S10","S9","S2"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 5, dates: ["2027-02-04"], A: ["S1","S12","S3","S4"], B: ["S11","S6","S7","S8"],  C: ["S5","S10","S9","S2"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع السادس
      { week: 6, dates: ["2027-03-21"], A: ["S1","S2","S4","S3"],  B: ["S11","S5","S10","S7"], C: ["S9","S12","S8","S6"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 6, dates: ["2027-03-22"], A: ["S1","S2","S4","S3"],  B: ["S11","S5","S10","S7"], C: ["S9","S12","S8","S6"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } },
      { week: 6, dates: ["2027-03-23"], A: ["S1","S2","S4","S3"],  B: ["S11","S5","S10","S7"], C: ["S9","S12","S8","S6"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 6, dates: ["2027-03-24"], A: ["S2","S9","S12","S4"], B: ["S10","S11","S8","S6"], C: ["S1","S5","S3","S7"],  hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 6, dates: ["2027-03-25"], A: ["S2","S9","S12","S4"], B: ["S10","S11","S8","S6"], C: ["S1","S5","S3","S7"],  hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع السابع
      { week: 7, dates: ["2027-03-28"], A: ["S5","S10","S11","S8"], B: ["S2","S1","S9","S12"], C: ["S6","S7","S3","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 7, dates: ["2027-03-29"], A: ["S5","S10","S11","S8"], B: ["S2","S1","S9","S12"], C: ["S6","S7","S3","S4"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } },
      { week: 7, dates: ["2027-03-30"], A: ["S5","S10","S11","S8"], B: ["S2","S1","S9","S12"], C: ["S6","S7","S3","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 7, dates: ["2027-03-31"], A: ["S11","S5","S6","S7"],  B: ["S2","S9","S3","S4"],  C: ["S1","S10","S8","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 7, dates: ["2027-04-01"], A: ["S11","S5","S6","S7"],  B: ["S2","S9","S3","S4"],  C: ["S1","S10","S8","S12"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع الثامن
      { week: 8, dates: ["2027-04-04"], A: ["S10","S5","S11","S8"], B: ["S1","S2","S4","S12"], C: ["S9","S7","S6","S3"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 8, dates: ["2027-04-05"], A: ["S10","S5","S11","S8"], B: ["S1","S2","S4","S12"], C: ["S9","S7","S6","S3"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } },
      { week: 8, dates: ["2027-04-06"], A: ["S10","S5","S11","S8"], B: ["S1","S2","S4","S12"], C: ["S9","S7","S6","S3"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },
      { week: 8, dates: ["2027-04-07"], A: ["S11","S10","S7","S6"], B: ["S9","S1","S12","S3"], C: ["S2","S5","S8","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 8, dates: ["2027-04-08"], A: ["S11","S10","S7","S6"], B: ["S9","S1","S12","S3"], C: ["S2","S5","S8","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "المكلا" } },

      // الأسبوع التاسع
      { week: 9, dates: ["2027-04-11"], A: ["S9","S5","S2","S12"], B: ["S10","S11","S6","S7"], C: ["S1","S3","S8","S4"], hosp: { A: "الجامعي", B: "المكلا", C: "الجامعي" } },
      { week: 9, dates: ["2027-04-12"], A: ["S9","S5","S2","S12"], B: ["S10","S11","S6","S7"], C: ["S1","S3","S8","S4"], hosp: { A: "الجامعي", B: "الجامعي", C: "الجامعي" } }
    ];

    // =========================================================================
    // 3. جدول توزيع النوبات الكامل
    // =========================================================================
    const SHIFTS_TABLE = [
      // الأسبوع الأول
      { week: 1, date: "2027-01-04", mukalla: ["صقر باراس", "سالم بن بريك", "أحمد الجابري", "إبراهيم نشوان"], jamia: ["علياء العطاس", "عائشة بقرف"] },
      { week: 1, date: "2027-01-05", mukalla: ["عمر باحسين", "صلاح الدين بن علي جابر", "عمر الحامد"], jamia: ["حسام الخلاقي", "فهد بافرج"] },
      { week: 1, date: "2027-01-06", mukalla: ["أسماء باوزير", "ميمونة باخميس", "سناء العباد"], jamia: ["ريم بن مزروع", "مريم مفلح"] },
      { week: 1, date: "2027-01-07", mukalla: ["عمر بلكديش", "إبراهيم برهيش", "حارث مقبل", "أحمد باطرفي"], jamia: ["يونس بامهدي", "أبوبكر بن محفوظ"] },

      // الأسبوع الثاني
      { week: 2, date: "2027-01-09", mukalla: ["صقر باراس", "سالم بن بريك", "أحمد الجابري", "إبراهيم نشوان"], jamia: ["أحمد الكاف", "أسامة بن دهري"] },
      { week: 2, date: "2027-01-10", mukalla: ["دعاء روسما", "سعيدة باطويهر", "آلاء السعدي"], jamia: ["سارة باغريب", "دانية بادغيش"] },
      { week: 2, date: "2027-01-11", mukalla: ["فاطمة باعقيل", "روزا عبد الحافظ", "صفاء بامحيسون"], jamia: ["أسامة العمودي", "عبدالله جعيل"] },
      { week: 2, date: "2027-01-12", mukalla: ["عمر بلكديش", "إبراهيم برهيش", "حارث مقبل", "أحمد باطرفي"], jamia: ["ريم بن مزروع", "أحلام العكبري"] },
      { week: 2, date: "2027-01-13", mukalla: ["أسماء باوزير", "ميمونة باخميس", "سناء العباد"], jamia: ["عائشة بقرف", "عائشة باحسين"] },
      { week: 2, date: "2027-01-14", mukalla: ["عمر باحسين", "صلاح الدين بن علي جابر", "عمر الحامد"], jamia: ["فهد بافرج", "مبارك باكرموم"] },

      // الأسبوع الثالث
      { week: 3, date: "2027-01-16", mukalla: ["دانية بادغيش", "خولة باجقام", "سارة باغريب"], jamia: ["آلاء السعدي", "سعيدة باطويهر"] },
      { week: 3, date: "2027-01-17", mukalla: ["أحمد الكاف", "أسامة بن دهري", "عبدالله باعامر"], jamia: ["صقر باراس", "سالم بن بريك"] },
      { week: 3, date: "2027-01-18", mukalla: ["عائشة بقرف", "عائشة باحسين", "علياء العطاس"], jamia: ["أحمد الجابري", "إبراهيم نشوان"] },
      { week: 3, date: "2027-01-19", mukalla: ["حسام الخلاقي", "فهد بافرج", "مبارك باكرموم"], jamia: ["فاطمة باعقيل", "روزا عبد الحافظ"] },
      { week: 3, date: "2027-01-20", mukalla: ["مريم مفلح", "ريم بن مزروع", "أحلام العكبري"], jamia: ["عمر بلكديش", "إبراهيم برهيش"] },
      { week: 3, date: "2027-01-21", mukalla: ["أسامة العمودي", "عبدالله جعيل", "يونس بامهدي", "أبوبكر بن محفوظ"], jamia: ["حارث مقبل", "أحمد باطرفي"] },

      // الأسبوع الرابع
      { week: 4, date: "2027-01-23", mukalla: ["عائشة بقرف", "عائشة باحسين", "علياء العطاس"], jamia: ["عمر باحسين", "عمر الحامد"] },
      { week: 4, date: "2027-01-24", mukalla: ["حسام الخلاقي", "فهد بافرج", "مبارك باكرموم"], jamia: ["دعاء روسما", "آلاء السعدي"] },
      { week: 4, date: "2027-01-25", mukalla: ["دانية بادغيش", "خولة باجقام", "سارة باغريب"], jamia: ["صفاء بامحيسون", "روزا عبد الحافظ"] },
      { week: 4, date: "2027-01-26", mukalla: ["أسامة العمودي", "عبدالله جعيل", "يونس بامهدي", "أبوبكر بن محفوظ"], jamia: ["عمر بلكديش", "إبراهيم برهيش"] },
      { week: 4, date: "2027-01-27", mukalla: ["مريم مفلح", "ريم بن مزروع", "أحلام العكبري"], jamia: ["سناء العباد", "أسماء باوزير"] },
      { week: 4, date: "2027-01-28", mukalla: ["أحمد الكاف", "أسامة بن دهري", "عبدالله باعامر"], jamia: ["صقر باراس", "سالم بن بريك"] },

      // الأسبوع الخامس
      { week: 5, date: "2027-01-30", mukalla: ["دعاء روسما", "سعيدة باطويهر", "آلاء السعدي"], jamia: ["خولة باجقام", "دانية بادغيش"] },
      { week: 5, date: "2027-01-31", mukalla: ["فاطمة باعقيل", "روزا عبد الحافظ", "صفاء بامحيسون"], jamia: ["عائشة باحسين", "علياء العطاس"] },
      { week: 5, date: "2027-02-01", mukalla: ["أسماء باوزير", "ميمونة باخميس", "سناء العباد"], jamia: ["أحلام العكبري", "مريم مفلح"] },
      { week: 5, date: "2027-02-02", mukalla: ["صقر باراس", "سالم بن بريك", "أحمد الجابري", "إبراهيم نشوان"], jamia: ["أسامة بن دهري", "عبدالله باعامر"] },
      { week: 5, date: "2027-02-03", mukalla: ["عمر باحسين", "عمر الحامد", "صلاح الدين بن علي جابر"], jamia: ["يونس بامهدي", "أبوبكر بن محفوظ"] },
      { week: 5, date: "2027-02-04", mukalla: ["عمر بلكديش", "إبراهيم برهيش", "حارث مقبل", "أحمد باطرفي"], jamia: ["حسام الخلاقي", "مبارك باكرموم"] },

      // الأسبوع السادس
      { week: 6, date: "2027-03-20", mukalla: ["فاطمة باعقيل", "روزا عبد الحافظ", "صفاء بامحيسون"], jamia: ["عائشة بقرف", "عائشة باحسين"] },
      { week: 6, date: "2027-03-21", mukalla: ["أسماء باوزير", "ميمونة باخميس", "سناء العباد"], jamia: ["أسامة العمودي", "عبدالله جعيل"] },
      { week: 6, date: "2027-03-22", mukalla: ["عمر باحسين", "عمر الحامد", "صلاح الدين بن علي جابر"], jamia: ["حسام الخلاقي", "فهد بافرج"] },
      { week: 6, date: "2027-03-23", mukalla: ["دعاء روسما", "سعيدة باطويهر", "آلاء السعدي"], jamia: ["ريم بن مزروع", "مريم مفلح"] },
      { week: 6, date: "2027-03-24", mukalla: ["عمر بلكديش", "إبراهيم برهيش", "حارث مقبل", "أحمد باطرفي"], jamia: ["سارة باغريب", "دانية بادغيش"] },
      { week: 6, date: "2027-03-25", mukalla: ["صقر باراس", "سالم بن بريك", "أحمد الجابري", "إبراهيم نشوان"], jamia: ["أحمد الكاف", "عبدالله باعامر"] },

      // الأسبوع السابع
      { week: 7, date: "2027-03-27", mukalla: ["مريم مفلح", "ريم بن مزروع", "أحلام العكبري"], jamia: ["ميمونة باخميس", "أسماء باوزير"] },
      { week: 7, date: "2027-03-28", mukalla: ["عائشة بقرف", "عائشة باحسين", "علياء العطاس"], jamia: ["حارث مقبل", "أحمد باطرفي"] },
      { week: 7, date: "2027-03-29", mukalla: ["أحمد الكاف", "أسامة بن دهري", "عبدالله باعامر"], jamia: ["دعاء روسما", "سعيدة باطويهر"] },
      { week: 7, date: "2027-03-30", mukalla: ["دانية بادغيش", "خولة باجقام", "سارة باغريب"], jamia: ["فاطمة باعقيل", "صفاء بامحيسون"] },
      { week: 7, date: "2027-03-31", mukalla: ["حسام الخلاقي", "فهد بافرج", "مبارك باكرموم"], jamia: ["أحمد الجابري", "إبراهيم نشوان"] },
      { week: 7, date: "2027-04-01", mukalla: ["أسامة العمودي", "عبدالله جعيل", "يونس بامهدي", "أبوبكر بن محفوظ"], jamia: ["عمر الحامد", "صلاح الدين بن علي جابر"] },

      // الأسبوع الثامن
      { week: 8, date: "2027-04-03", mukalla: ["عائشة بقرف", "عائشة باحسين", "علياء العطاس"], jamia: ["آلاء السعدي", "سعيدة باطويهر"] },
      { week: 8, date: "2027-04-04", mukalla: ["مريم مفلح", "ريم بن مزروع", "أحلام العكبري"], jamia: ["سناء العباد", "ميمونة باخميس"] },
      { week: 8, date: "2027-04-05", mukalla: ["أسامة العمودي", "عبدالله جعيل", "يونس بامهدي", "أبوبكر بن محفوظ"], jamia: ["عمر بلكديش", "إبراهيم برهيش"] },
      { week: 8, date: "2027-04-06", mukalla: ["أحمد الكاف", "أسامة بن دهري", "عبدالله باعامر"], jamia: ["روزا عبد الحافظ", "فاطمة باعقيل"] },
      { week: 8, date: "2027-04-07", mukalla: ["دانية بادغيش", "خولة باجقام", "سارة باغريب"], jamia: ["عمر باحسين", "صلاح الدين بن علي جابر"] },
      { week: 8, date: "2027-04-08", mukalla: ["حسام الخلاقي", "فهد بافرج", "مبارك باكرموم"], jamia: ["صقر باراس", "سالم بن بريك"] },

      // الأسبوع التاسع
      { week: 9, date: "2027-04-10", mukalla: ["دعاء روسما", "سعيدة باطويهر", "آلاء السعدي"], jamia: ["أحمد الكاف", "أسامة بن دهري"] },
      { week: 9, date: "2027-04-11", mukalla: ["فاطمة باعقيل", "روزا عبد الحافظ", "صفاء بامحيسون"], jamia: ["سارة باغريب", "خولة باجقام"] }
    ];

    // =========================================================================
    // 4. دوال معالجة الأسماء والتواريخ وبناء الجداول الفردية
    // =========================================================================
    function normalizeAr(str) {
      if (!str) return "";
      return str
        .replace(/[أإآٱ]/g, "ا")
        .replace(/ى/g, "ي")
        .replace(/ة/g, "ه")
        .replace(/ؤ/g, "و")
        .replace(/ئ/g, "ي")
        .replace(/[\u064B-\u065F]/g, "")
        .replace(/\s+/g, " ")
        .trim();
    }

    const STUDENT_BY_NORM_NAME = {};
    STUDENTS.forEach(s => {
      STUDENT_BY_NORM_NAME[normalizeAr(s.name)] = s;
    });

    function resolveStudent(rawName) {
      const norm = normalizeAr(rawName);
      if (STUDENT_BY_NORM_NAME[norm]) return STUDENT_BY_NORM_NAME[norm];
      const noSpace = norm.replace(/\s+/g, "");
      for (const s of STUDENTS) {
        if (normalizeAr(s.name).replace(/\s+/g, "") === noSpace) return s;
      }
      return null;
    }

    const DAYS_AR = ["الأحد", "الاثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];

    function dateStrToTimestamp(dateStr) {
      if (!dateStr) return NaN;
      const parts = dateStr.split("-");
      if (parts.length !== 3) return NaN;
      const y = Number(parts[0]);
      const m = Number(parts[1]) - 1;
      const d = Number(parts[2]);
      return new Date(y, m, d, 0, 0, 0, 0).getTime();
    }

    function getPhoneLocalIsoDate() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, "0");
      const d = String(now.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    }

    function getDayNameAr(dateStr) {
      const [y, m, d] = dateStr.split("-").map(Number);
      const dt = new Date(y, m - 1, d);
      return DAYS_AR[dt.getDay()];
    }

    function formatHospital(hosp) {
      return hosp === "الجامعي" ? "المستشفى الجامعي" : "مستشفى المكلا";
    }

    const STUDENT_SCHEDULES = {};
    STUDENTS.forEach(student => {
      const shifts = [];
      SHIFTS_TABLE.forEach(row => {
        const mukMatched = row.mukalla.map(resolveStudent).filter(Boolean);
        const jamMatched = row.jamia.map(resolveStudent).filter(Boolean);

        if (mukMatched.some(s => s.id === student.id)) {
          shifts.push({
            week: row.week,
            date: row.date,
            hospital: "المكلا",
            coWorkers: mukMatched.filter(s => s.id !== student.id).map(s => s.name)
          });
        }
        if (jamMatched.some(s => s.id === student.id)) {
          shifts.push({
            week: row.week,
            date: row.date,
            hospital: "الجامعي",
            coWorkers: jamMatched.filter(s => s.id !== student.id).map(s => s.name)
          });
        }
      });

      const rotations = [];
      ROTATION_BLOCKS.forEach(block => {
        let assignedGroup = null;
        if (block.A.includes(student.squad)) assignedGroup = "A";
        else if (block.B.includes(student.squad)) assignedGroup = "B";
        else if (block.C.includes(student.squad)) assignedGroup = "C";

        if (assignedGroup) {
          const hospital = block.hosp[assignedGroup];
          block.dates.forEach(dStr => {
            rotations.push({
              week: block.week,
              date: dStr,
              group: assignedGroup,
              hospital: hospital
            });
          });
        }
      });

      shifts.sort((a, b) => a.date.localeCompare(b.date));
      rotations.sort((a, b) => a.date.localeCompare(b.date));

      STUDENT_SCHEDULES[student.id] = {
        student,
        shifts,
        rotations,
        stats: {
          totalShifts: shifts.length,
          jamiaShifts: shifts.filter(s => s.hospital === "الجامعي").length,
          mukallaShifts: shifts.filter(s => s.hospital === "المكلا").length
        }
      };
    });

    // =========================================================================
    // 5. إدارة الحالة والتفاعل
    // =========================================================================
    let selectedStudentId = STUDENTS[0].id;
    let activeTab = "rotations";
    let shiftFilter = "all";

    function updateThemeButtonUI() {
      const isDark = document.documentElement.classList.contains("dark");
      const moonIcon = document.getElementById("icon-moon");
      const sunIcon = document.getElementById("icon-sun");
      const labelEl = document.getElementById("theme-toggle-label");
      if (!moonIcon || !sunIcon || !labelEl) return;

      if (isDark) {
        moonIcon.classList.add("hidden");
        sunIcon.classList.remove("hidden");
      } else {
        sunIcon.classList.add("hidden");
        moonIcon.classList.remove("hidden");
      }
    }

    function toggleTheme() {
      const htmlEl = document.documentElement;
      const willBeDark = !htmlEl.classList.contains("dark");
      htmlEl.classList.toggle("dark", willBeDark);
      try {
        localStorage.setItem("peds_theme_mode", willBeDark ? "dark" : "light");
      } catch (e) {}
      updateThemeButtonUI();
    }

    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById("toast");
      const toastMsg = document.getElementById("toast-msg");
      toastMsg.textContent = msg;
      toast.classList.remove("hidden");
      if (toastTimer) clearTimeout(toastTimer);
      requestAnimationFrame(() => {
        toast.classList.remove("translate-y-4", "opacity-0");
      });
      toastTimer = setTimeout(() => {
        toast.classList.add("translate-y-4", "opacity-0");
        setTimeout(() => toast.classList.add("hidden"), 300);
      }, 2500);
    }

    function populateStudentSelect(list) {
      const selectEl = document.getElementById("student-select");
      if (!selectEl) return;
      selectEl.innerHTML = list.map(s =>
        `<option value="${s.id}">${s.num}. ${s.name} (${s.squad})</option>`
      ).join("");
      if (list.some(s => s.id === selectedStudentId)) {
        selectEl.value = selectedStudentId;
      }
    }

    function syncActiveWeekWithPhoneDate() {
      const refTs = dateStrToTimestamp(getPhoneLocalIsoDate());
      const filterEl = document.getElementById("filter-week");
      if (!filterEl || isNaN(refTs)) return;

      for (let wk = 1; wk <= 9; wk++) {
        const wStart = dateStrToTimestamp(WEEKS_INFO[wk].start);
        const wEnd = dateStrToTimestamp(WEEKS_INFO[wk].end);
        if (refTs >= wStart && refTs <= wEnd) {
          filterEl.value = String(wk);
          updateWeekStepButtons();
          return;
        }
      }
      filterEl.value = "1";
      updateWeekStepButtons();
    }

    function updateWeekStepButtons() {
      const filterEl = document.getElementById("filter-week");
      const prevBtn = document.getElementById("prev-week-btn");
      const nextBtn = document.getElementById("next-week-btn");
      if (!filterEl || !prevBtn || !nextBtn) return;
      const wk = Number(filterEl.value) || 1;
      prevBtn.disabled = wk <= 1;
      nextBtn.disabled = wk >= 9;
    }

    function stepWeek(delta) {
      const filterEl = document.getElementById("filter-week");
      if (!filterEl) return;
      const nextWk = Math.min(9, Math.max(1, (Number(filterEl.value) || 1) + delta));
      filterEl.value = String(nextWk);
      updateWeekStepButtons();
      renderActiveTab();
    }

    function initApp() {
      updateThemeButtonUI();
      populateStudentSelect(STUDENTS);
      syncActiveWeekWithPhoneDate();

      let initialId = STUDENTS[0].id;
      try {
        const savedId = localStorage.getItem("peds_selected_student");
        if (savedId && STUDENT_SCHEDULES[savedId]) {
          initialId = savedId;
        }
      } catch (e) {}

      selectStudent(initialId);

      document.addEventListener("visibilitychange", () => {
        if (!document.hidden) {
          syncActiveWeekWithPhoneDate();
          renderStudentDashboard();
        }
      });
      window.addEventListener("focus", () => {
        syncActiveWeekWithPhoneDate();
        renderStudentDashboard();
      });
    }

    function selectStudent(id) {
      if (!id || !STUDENT_SCHEDULES[id]) return;
      selectedStudentId = id;
      const selectEl = document.getElementById("student-select");
      if (selectEl) {
        selectEl.value = id;
      }
      try {
        localStorage.setItem("peds_selected_student", id);
      } catch (e) {}
      renderStudentDashboard();
    }

    function switchTab(tab) {
      activeTab = tab;
      ["rotations", "shifts"].forEach(tName => {
        const btn = document.getElementById(`tab-${tName}`);
        if (!btn) return;
        if (tName === tab) {
          btn.className = "tab-active flex-1 md:flex-initial px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold transition cursor-pointer flex items-center justify-center gap-2";
        } else {
          btn.className = "flex-1 md:flex-initial px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition cursor-pointer flex items-center justify-center gap-2";
        }
      });

      const weekFilterWrapper = document.getElementById("week-filter-wrapper");
      if (weekFilterWrapper) {
        if (tab === "rotations") {
          weekFilterWrapper.classList.remove("hidden");
        } else {
          weekFilterWrapper.classList.add("hidden");
        }
      }

      renderActiveTab();
    }

    function setShiftFilter(nextFilter) {
      shiftFilter = nextFilter;
      renderActiveTab();
    }

    function renderStudentDashboard() {
      const data = STUDENT_SCHEDULES[selectedStudentId];
      if (!data) return;

      const { student, shifts, stats } = data;

      document.getElementById("student-name-display").textContent = student.name;
      document.getElementById("student-squad-badge").textContent = `الفريق السريري (${student.squad})`;

      const avatarEl = document.getElementById("student-avatar");
      if (avatarEl) {
        avatarEl.textContent = String(student.num).padStart(2, "0");
      }

      // زملاء الفريق السريري
      const squadRow = document.getElementById("squad-mates-row");
      if (squadRow) {
        const mates = STUDENTS.filter(s => s.squad === student.squad && s.id !== student.id);
        if (mates.length > 0) {
          squadRow.innerHTML = `
            <span class="text-[11px] font-extrabold text-slate-400 dark:text-slate-500">زملاء ${student.squad}:</span>
            ${mates.map(m => `
              <button
                type="button"
                onclick="selectStudent('${m.id}')"
                class="px-2.5 py-0.5 rounded-lg bg-slate-100/90 dark:bg-slate-800/80 hover:bg-teal-50 dark:hover:bg-teal-950/60 text-slate-700 dark:text-slate-300 hover:text-teal-700 dark:hover:text-teal-300 border border-slate-200/80 dark:border-slate-700/80 text-[11px] font-bold transition cursor-pointer"
              >${m.name}</button>
            `).join("")}
          `;
        } else {
          squadRow.innerHTML = "";
        }
      }

      // الإحصائيات
      const refDateStr = getPhoneLocalIsoDate();
      const refTimestamp = dateStrToTimestamp(refDateStr);
      const completedCount = shifts.filter(s => dateStrToTimestamp(s.date) < refTimestamp).length;
      const remainingCount = Math.max(0, stats.totalShifts - completedCount);

      document.getElementById("kpi-total-shifts").textContent = stats.totalShifts;
      document.getElementById("kpi-uni-shifts").textContent = stats.jamiaShifts;
      document.getElementById("kpi-muk-shifts").textContent = stats.mukallaShifts;

      const progText = document.getElementById("kpi-progress-text");
      if (progText) {
        progText.textContent = completedCount > 0
          ? `${completedCount} منتهية • ${remainingCount} متبقية`
          : "خلال 9 أسابيع";
      }

      // النوبة القادمة
      const statusPill = document.getElementById("next-shift-status-pill");
      const badgeEl = document.getElementById("next-shift-badge");
      const bodyEl = document.getElementById("next-shift-body");

      const upcomingShift = shifts.find(s => dateStrToTimestamp(s.date) >= refTimestamp);

      if (upcomingShift) {
        const uDay = getDayNameAr(upcomingShift.date);
        const shiftTs = dateStrToTimestamp(upcomingShift.date);
        const isTodayShift = shiftTs === refTimestamp;
        const diffDays = Math.round((shiftTs - refTimestamp) / (1000 * 60 * 60 * 24));

        if (isTodayShift) {
          statusPill.textContent = "نوبة اليوم!";
          statusPill.className = "text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-rose-600 text-white shadow-sm animate-pulse";
        } else {
          statusPill.textContent = diffDays === 1 ? "غداً" : `بعد ${diffDays} يوم`;
          statusPill.className = "text-[11px] font-extrabold px-2.5 py-0.5 rounded-full bg-amber-600 text-white shadow-sm";
        }

        badgeEl.textContent = WEEKS_INFO[upcomingShift.week].title;
        const isJamia = upcomingShift.hospital === "الجامعي";
        bodyEl.innerHTML = `
          <div class="flex items-center justify-between flex-wrap gap-2">
            <div class="font-black text-base sm:text-lg text-slate-900 dark:text-white tabular-nums">
              ${uDay} <span class="text-slate-400 dark:text-slate-500 font-bold mx-1">•</span> ${upcomingShift.date}
            </div>
            <span class="px-3.5 py-1.5 rounded-xl text-xs font-extrabold shadow-sm ${isJamia ? "bg-indigo-600 text-white" : "bg-emerald-600 text-white"}">
              ${formatHospital(upcomingShift.hospital)}
            </span>
          </div>
          <div class="mt-3 pt-3 border-t border-amber-200/60 dark:border-amber-800/40 flex flex-wrap items-center gap-1.5">
            <span class="text-xs font-extrabold text-slate-700 dark:text-slate-300 ml-1">الزملاء المناوبون معك:</span>
            ${upcomingShift.coWorkers.length > 0
              ? upcomingShift.coWorkers.map(peer => {
                  const peerObj = resolveStudent(peer);
                  return `<button type="button" onclick="${peerObj ? `selectStudent('${peerObj.id}')` : ""}" class="px-2.5 py-1 rounded-lg bg-white/90 dark:bg-slate-800/90 border border-amber-200/80 dark:border-slate-700 hover:border-teal-500 dark:hover:border-teal-400 text-xs font-bold text-slate-700 dark:text-slate-200 transition cursor-pointer">${peer}</button>`;
                }).join("")
              : `<span class="text-xs font-bold text-slate-500">—</span>`
            }
          </div>
        `;
      } else {
        statusPill.classList.add("hidden");
        badgeEl.textContent = "مكتمل";
        bodyEl.innerHTML = `
          <div class="flex items-center gap-2 text-xs sm:text-sm font-extrabold text-emerald-800 dark:text-emerald-300">
            <svg class="w-5 h-5 text-emerald-600 dark:text-emerald-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <span>اكتملت جميع النوبات بنجاح</span>
          </div>
        `;
      }

      renderActiveTab();
      renderPrintReport();
    }

    function renderActiveTab() {
      const data = STUDENT_SCHEDULES[selectedStudentId];
      const weekFilter = document.getElementById("filter-week").value;
      const container = document.getElementById("tab-content-area");
      const refDateStr = getPhoneLocalIsoDate();
      const refTimestamp = dateStrToTimestamp(refDateStr);

      updateWeekStepButtons();

      if (activeTab === "rotations") {
        const wk = Number(weekFilter) || 1;
        const rotDays = data.rotations.filter(r => r.week === wk);
        const weekShifts = data.shifts.filter(s => s.week === wk);

        const combinedRows = [];

        const saturdayShift = weekShifts.find(s => getDayNameAr(s.date) === "السبت");
        if (saturdayShift) {
          combinedRows.push({
            isSaturdayShiftOnly: true,
            date: saturdayShift.date,
            dayName: "السبت",
            group: "نوبة",
            hospital: saturdayShift.hospital,
            shiftInfo: saturdayShift
          });
        }

        rotDays.forEach(r => {
          const sameDayShift = weekShifts.find(s => s.date === r.date);
          combinedRows.push({
            isSaturdayShiftOnly: false,
            date: r.date,
            dayName: getDayNameAr(r.date),
            group: r.group,
            hospital: r.hospital,
            shiftInfo: sameDayShift || null
          });
        });

        combinedRows.sort((a, b) => a.date.localeCompare(b.date));

        if (combinedRows.length === 0) {
          container.innerHTML = `<div class="py-14 text-center text-sm font-bold text-slate-500 dark:text-slate-400">لا توجد بيانات مسجلة لهذا الأسبوع.</div>`;
          return;
        }

        const weekShiftsCount = combinedRows.filter(r => r.shiftInfo).length;

        container.innerHTML = `
          <div class="animate-fade-up space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-1">
              <div>
                <h3 class="font-black text-base sm:text-lg text-slate-900 dark:text-white flex items-center gap-2 flex-wrap">
                  <span>${WEEKS_INFO[wk].title}</span>
                  <span class="text-xs font-bold text-slate-500 dark:text-slate-400 bg-slate-100 dark:bg-slate-800 px-2.5 py-0.5 rounded-lg tabular-nums">
                    ${WEEKS_INFO[wk].range}
                  </span>
                </h3>
              </div>
              <div class="flex items-center gap-2">
                ${weekShiftsCount > 0 ? `
                  <span class="text-xs font-extrabold text-amber-800 dark:text-amber-300 bg-amber-50 dark:bg-amber-950/60 border border-amber-200 dark:border-amber-800/70 px-2.5 py-1 rounded-xl">
                    ${weekShiftsCount} نوبة
                  </span>
                ` : ""}
                <span class="text-xs font-extrabold text-teal-800 dark:text-teal-300 bg-teal-50 dark:bg-teal-950/70 border border-teal-200 dark:border-teal-800 px-2.5 py-1 rounded-xl">
                  ${combinedRows.length} أيام
                </span>
              </div>
            </div>

            <div class="rounded-2xl border border-slate-200/90 dark:border-slate-800 overflow-hidden bg-white dark:bg-slate-900/80">
              <div class="overflow-x-auto">
                <table class="w-full text-right border-collapse">
                  <thead>
                    <tr class="bg-slate-50/90 dark:bg-slate-800/70 text-[11px] sm:text-xs font-extrabold text-slate-600 dark:text-slate-300 border-b border-slate-200 dark:border-slate-700/80">
                      <th class="py-3 px-3 sm:py-3.5 sm:px-4 text-right whitespace-nowrap">اليوم والتاريخ</th>
                      <th class="py-3 px-3 sm:py-3.5 sm:px-4 text-right whitespace-nowrap">القروب</th>
                      <th class="py-3 px-3 sm:py-3.5 sm:px-4 text-right whitespace-nowrap">المستشفى</th>
                      <th class="py-3 px-3 sm:py-3.5 sm:px-4 text-right whitespace-nowrap">الأنشطة</th>
                      <th class="py-3 px-3 sm:py-3.5 sm:px-4 text-right whitespace-nowrap">النوبة</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100 dark:divide-slate-800/80 text-xs sm:text-sm">
                    ${combinedRows.map(row => {
                      const isJamia = row.hospital === "الجامعي";
                      const isToday = row.date === refDateStr;
                      const hospBadgeClass = isJamia
                        ? "bg-indigo-100 dark:bg-indigo-950/90 text-indigo-800 dark:text-indigo-300 border border-indigo-200/60 dark:border-indigo-800/60"
                        : "bg-emerald-100 dark:bg-emerald-950/90 text-emerald-800 dark:text-emerald-300 border border-emerald-200/60 dark:border-emerald-800/60";

                      return `
                        <tr class="${isToday
                          ? "bg-teal-50/60 dark:bg-teal-950/25"
                          : (row.isSaturdayShiftOnly
                              ? "bg-amber-50/40 dark:bg-amber-950/20"
                              : "hover:bg-slate-50/80 dark:hover:bg-slate-800/50")} transition">
                          <td class="py-3 px-3 sm:py-3.5 sm:px-4 font-extrabold text-slate-900 dark:text-slate-100 whitespace-nowrap">
                            <div class="flex items-center gap-1.5 sm:gap-2">
                              <span>${row.dayName}</span>
                              <span class="text-slate-500 dark:text-slate-400 font-semibold text-[11px] sm:text-xs tabular-nums">(${row.date})</span>
                              ${isToday ? `<span class="text-[10px] font-black px-2 py-0.5 rounded-full bg-teal-600 text-white">اليوم</span>` : ""}
                            </div>
                          </td>
                          <td class="py-3 px-3 sm:py-3.5 sm:px-4 whitespace-nowrap">
                            ${row.isSaturdayShiftOnly
                              ? `<span class="px-2 sm:px-2.5 py-1 rounded-lg text-[11px] sm:text-xs font-extrabold bg-amber-100 dark:bg-amber-950/80 text-amber-900 dark:text-amber-300 border border-transparent dark:border-amber-800/60">نوبة</span>`
                              : `<span class="px-2 sm:px-2.5 py-1 rounded-lg text-[11px] sm:text-xs font-extrabold bg-teal-100 dark:bg-teal-950/80 text-teal-900 dark:text-teal-300 border border-transparent dark:border-teal-800/60">قروب (${row.group})</span>`
                            }
                          </td>
                          <td class="py-3 px-3 sm:py-3.5 sm:px-4 whitespace-nowrap">
                            <span class="px-2 sm:px-2.5 py-1 rounded-lg text-[11px] sm:text-xs font-extrabold ${hospBadgeClass}">
                              ${formatHospital(row.hospital)}
                            </span>
                          </td>
                          <td class="py-3 px-3 sm:py-3.5 sm:px-4 whitespace-nowrap">
                            ${row.isSaturdayShiftOnly
                              ? `<span class="text-xs font-bold text-slate-400 dark:text-slate-500">—</span>`
                              : `<div class="inline-flex items-center gap-1 sm:gap-1.5">
                                  <span class="px-2 sm:px-2.5 py-0.5 rounded-md bg-blue-600 text-white text-[10px] sm:text-[11px] font-bold shadow-sm">M</span>
                                  <span class="px-2 sm:px-2.5 py-0.5 rounded-md bg-purple-600 text-white text-[10px] sm:text-[11px] font-bold shadow-sm">T/D</span>
                                  <span class="px-2 sm:px-2.5 py-0.5 rounded-md bg-teal-600 text-white text-[10px] sm:text-[11px] font-bold shadow-sm">R</span>
                                </div>`
                            }
                          </td>
                          <td class="py-3 px-3 sm:py-3.5 sm:px-4 whitespace-nowrap">
                            ${row.shiftInfo
                              ? `<span class="inline-flex items-center justify-center px-2.5 sm:px-3 py-1 rounded-lg text-[11px] sm:text-xs font-extrabold bg-amber-500 text-white shadow-sm">
                                  نوبة
                                </span>`
                              : `<span class="text-xs text-slate-400 dark:text-slate-500 font-bold">—</span>`
                            }
                          </td>
                        </tr>
                      `;
                    }).join("")}
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        `;

      } else if (activeTab === "shifts") {
        const allShifts = data.shifts;

        if (allShifts.length === 0) {
          container.innerHTML = `<div class="py-14 text-center text-sm font-bold text-slate-500 dark:text-slate-400">لا توجد نوبات مسجلة.</div>`;
          return;
        }

        const nextShiftObj = allShifts.find(s => dateStrToTimestamp(s.date) >= refTimestamp);

        const filteredShifts = allShifts.filter(s => {
          if (shiftFilter === "upcoming") return dateStrToTimestamp(s.date) >= refTimestamp;
          if (shiftFilter === "جامعي") return s.hospital === "الجامعي";
          if (shiftFilter === "مكلا") return s.hospital === "المكلا";
          return true;
        });

        const filterButtons = [
          { key: "all", label: `الكل (${allShifts.length})` },
          { key: "upcoming", label: `القادمة (${allShifts.filter(s => dateStrToTimestamp(s.date) >= refTimestamp).length})` },
          { key: "جامعي", label: `الجامعي (${data.stats.jamiaShifts})` },
          { key: "مكلا", label: `المكلا (${data.stats.mukallaShifts})` }
        ];

        container.innerHTML = `
          <div class="animate-fade-up space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <h3 class="text-base sm:text-lg font-black text-slate-900 dark:text-white">
                جدول النوبات <span class="text-sm font-bold text-slate-500 dark:text-slate-400">(${filteredShifts.length})</span>
              </h3>
              <div class="flex flex-wrap items-center gap-1.5 no-print">
                ${filterButtons.map(f => `
                  <button
                    type="button"
                    onclick="setShiftFilter('${f.key}')"
                    class="px-3 py-1.5 rounded-xl text-xs font-extrabold transition cursor-pointer ${shiftFilter === f.key
                      ? "bg-slate-900 dark:bg-teal-600 text-white shadow-sm"
                      : "bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200/80 dark:hover:bg-slate-700"}"
                  >${f.label}</button>
                `).join("")}
              </div>
            </div>

            ${filteredShifts.length === 0 ? `
              <div class="py-12 text-center text-sm font-bold text-slate-500 dark:text-slate-400 rounded-2xl border border-dashed border-slate-200 dark:border-slate-800">
                لا توجد نوبات ضمن هذا التصنيف.
              </div>
            ` : `
              <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                ${filteredShifts.map(s => {
                  const globalIdx = allShifts.indexOf(s) + 1;
                  const dName = getDayNameAr(s.date);
                  const isJamia = s.hospital === "الجامعي";
                  const shiftTs = dateStrToTimestamp(s.date);
                  const isPast = shiftTs < refTimestamp;
                  const isNext = nextShiftObj && nextShiftObj.date === s.date && nextShiftObj.hospital === s.hospital;

                  let cardClasses = "";
                  if (isNext) {
                    cardClasses = "border-amber-400 dark:border-amber-600 bg-gradient-to-br from-amber-50/70 to-white dark:from-amber-950/30 dark:to-slate-900/90 ring-2 ring-amber-400/20";
                  } else if (isPast) {
                    cardClasses = "opacity-70 border-slate-200 dark:border-slate-800 bg-slate-50/60 dark:bg-slate-900/50";
                  } else if (isJamia) {
                    cardClasses = "border-indigo-200/90 dark:border-indigo-800/70 bg-indigo-50/35 dark:bg-indigo-950/25";
                  } else {
                    cardClasses = "border-emerald-200/90 dark:border-emerald-800/70 bg-emerald-50/35 dark:bg-emerald-950/25";
                  }

                  return `
                    <div class="rounded-2xl border ${cardClasses} p-4 hover:shadow-md transition">
                      <div class="flex items-start justify-between gap-2">
                        <div>
                          <div class="flex items-center gap-2 flex-wrap">
                            <span class="w-7 h-7 rounded-xl ${isPast ? "bg-slate-400 dark:bg-slate-700" : (isNext ? "bg-amber-500" : "bg-slate-800 dark:bg-teal-600")} text-white text-xs font-black flex items-center justify-center tabular-nums">${globalIdx}</span>
                            <span class="text-base font-black text-slate-900 dark:text-white tabular-nums">${dName} — ${s.date}</span>
                            ${isNext ? `<span class="text-[10px] font-black px-2 py-0.5 rounded-full bg-amber-500 text-white">القادمة</span>` : ""}
                          </div>
                          <div class="text-xs font-bold text-slate-500 dark:text-slate-400 mt-1.5">
                            ${WEEKS_INFO[s.week].title} ${isPast ? "• (منتهية)" : ""}
                          </div>
                        </div>
                        <span class="px-3 py-1.5 rounded-xl text-xs font-extrabold shrink-0 ${isJamia ? "bg-indigo-600 text-white" : "bg-emerald-600 text-white"}">
                          ${formatHospital(s.hospital)}
                        </span>
                      </div>
                      <div class="mt-3.5 pt-3 border-t border-slate-200/70 dark:border-slate-800">
                        <div class="text-[11px] font-extrabold text-slate-500 dark:text-slate-400 mb-2">الزملاء المناوبون معك:</div>
                        <div class="flex flex-wrap gap-1.5">
                          ${s.coWorkers.map(peer => {
                            const peerObj = resolveStudent(peer);
                            return `<button type="button" onclick="${peerObj ? `selectStudent('${peerObj.id}')` : ""}" class="px-2.5 py-1 rounded-lg bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-teal-500 dark:hover:border-teal-400 text-xs font-bold text-slate-700 dark:text-slate-200 transition cursor-pointer">${peer}</button>`;
                          }).join("")}
                        </div>
                      </div>
                    </div>
                  `;
                }).join("")}
              </div>
            `}
          </div>
        `;
      }
    }

    // =========================================================================
    // 6. بناء قالب الطباعة الاحترافي المنسق بجميع بيانات الطالب
    // =========================================================================
    function renderPrintReport() {
      const data = STUDENT_SCHEDULES[selectedStudentId];
      const printEl = document.getElementById("print-report-container");
      if (!data || !printEl) return;

      const { student, shifts, rotations, stats } = data;
      const mates = STUDENTS.filter(s => s.squad === student.squad && s.id !== student.id).map(m => m.name);

      // تجميع أيام الروتيشن في مجموعات أسبوعية (كل أسبوع في كتلة tbody واحدة)
      const weeklyGroups = [];
      for (let wk = 1; wk <= 9; wk++) {
        const rotDays = rotations.filter(r => r.week === wk);
        const weekShifts = shifts.filter(s => s.week === wk);
        const daysList = [];

        const satShift = weekShifts.find(s => getDayNameAr(s.date) === "السبت");
        if (satShift) {
          daysList.push({
            date: satShift.date,
            dayName: "السبت",
            group: "نوبة",
            isJamia: satShift.hospital === "الجامعي",
            hospital: formatHospital(satShift.hospital),
            isSaturdayShiftOnly: true,
            hasShift: true
          });
        }

        rotDays.forEach(r => {
          const sameDayShift = weekShifts.find(s => s.date === r.date);
          daysList.push({
            date: r.date,
            dayName: getDayNameAr(r.date),
            group: `قروب (${r.group})`,
            isJamia: r.hospital === "الجامعي",
            hospital: formatHospital(r.hospital),
            isSaturdayShiftOnly: false,
            hasShift: Boolean(sameDayShift)
          });
        });

        daysList.sort((a, b) => a.date.localeCompare(b.date));
        if (daysList.length > 0) {
          weeklyGroups.push({
            weekNum: wk,
            title: WEEKS_INFO[wk].title,
            shortRange: WEEKS_INFO[wk].shortRange,
            days: daysList
          });
        }
      }

      printEl.innerHTML = `
        <!-- بطاقة الترويسة وبيانات الطالب -->
        <div class="print-section-break" style="border: 1.5px solid #0d9488; border-radius: 14px; overflow: hidden; margin-bottom: 18px; background: #ffffff;">
          <!-- الشريط العلوي -->
          <div style="background: linear-gradient(135deg, #0f766e 0%, #115e59 100%); color: #ffffff; padding: 14px 18px; display: flex; justify-content: space-between; align-items: center;">
            <div>
              <h1 style="font-size: 16pt; font-weight: 900; margin: 0; letter-spacing: -0.3px;">الجدول السريري وجدول النوبات</h1>
              <p style="font-size: 10pt; font-weight: 700; color: #ccfbf1; margin: 2px 0 0 0;">قسم طب الأطفال • العام الجامعي 2027م</p>
            </div>
            <div style="text-align: left; background: rgba(255,255,255,0.14); border: 1px solid rgba(255,255,255,0.28); border-radius: 10px; padding: 6px 12px; font-size: 8.8pt;">
              <div style="font-weight: 800;">الرقم التسلسلي: #${String(student.num).padStart(2, "0")}</div>
              <div style="color: #e2e8f0; margin-top: 2px;">تاريخ الطباعة: ${getPhoneLocalIsoDate()}</div>
            </div>
          </div>

          <!-- تفاصيل الطالب والإحصائيات -->
          <div style="padding: 14px 18px; background: #f8fafc;">
            <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; padding-bottom: 10px; border-bottom: 1px dashed #cbd5e1;">
              <div style="font-size: 11.5pt; color: #0f172a;">
                <span style="color: #475569; font-weight: 700;">اسم الطالب:</span>
                <strong style="font-weight: 900; font-size: 12.5pt;">${student.name}</strong>
              </div>
              <div style="background: #ccfbf1; color: #115e59; border: 1px solid #99f6e4; padding: 3px 12px; border-radius: 999px; font-size: 9.5pt; font-weight: 800;">
                الفريق السريري (${student.squad})
              </div>
            </div>

            <div style="margin-top: 8px; font-size: 9.5pt; color: #334155;">
              <strong style="color: #0f172a;">زملاء الفريق (${student.squad}):</strong>
              <span>${mates.length ? mates.join("  •  ") : "—"}</span>
            </div>

            <!-- بطاقات الإحصائيات الثلاث -->
            <div style="display: flex; gap: 10px; margin-top: 12px; text-align: center;">
              <div style="flex: 1; background: #fffbeb; border: 1px solid #fde68a; border-radius: 10px; padding: 8px;">
                <div style="font-size: 8.5pt; color: #92400e; font-weight: 800;">إجمالي النوبات</div>
                <div style="font-size: 14pt; font-weight: 900; color: #b45309; line-height: 1.2; margin-top: 2px;">${stats.totalShifts}</div>
              </div>
              <div style="flex: 1; background: #eef2ff; border: 1px solid #c7d2fe; border-radius: 10px; padding: 8px;">
                <div style="font-size: 8.5pt; color: #3730a3; font-weight: 800;">نوبات المستشفى الجامعي</div>
                <div style="font-size: 14pt; font-weight: 900; color: #4338ca; line-height: 1.2; margin-top: 2px;">${stats.jamiaShifts}</div>
              </div>
              <div style="flex: 1; background: #ecfdf5; border: 1px solid #a7f3d0; border-radius: 10px; padding: 8px;">
                <div style="font-size: 8.5pt; color: #065f46; font-weight: 800;">نوبات مستشفى المكلا</div>
                <div style="font-size: 14pt; font-weight: 900; color: #047857; line-height: 1.2; margin-top: 2px;">${stats.mukallaShifts}</div>
              </div>
            </div>
          </div>
        </div>

        <!-- أولاً: جدول النوبات المفصل -->
        <div class="print-section-break" style="margin-bottom: 22px;">
          <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px;">
            <h2 style="font-size: 11.5pt; font-weight: 900; color: #0f172a; margin: 0; border-right: 4px solid #d97706; padding-right: 8px;">
              أولاً: سجل النوبات السريرية الكامل
            </h2>
            <span style="font-size: 8.8pt; font-weight: 800; background: #fef3c7; color: #92400e; padding: 2px 10px; border-radius: 999px; border: 1px solid #fde68a;">
              ${shifts.length} نوبات
            </span>
          </div>

          <table class="print-shifts-table">
            <thead>
              <tr>
                <th style="width: 6%; text-align: center;">م</th>
                <th style="width: 13%;">اليوم</th>
                <th style="width: 15%;">التاريخ</th>
                <th style="width: 17%;">الأسبوع</th>
                <th style="width: 21%;">المستشفى</th>
                <th style="width: 28%;">الزملاء المناوبون</th>
              </tr>
            </thead>
            <tbody>
              ${shifts.map((s, idx) => {
                const isJamia = s.hospital === "الجامعي";
                return `
                  <tr>
                    <td style="text-align: center; font-weight: 900; color: #475569;">${idx + 1}</td>
                    <td style="font-weight: 800; color: #0f172a;">${getDayNameAr(s.date)}</td>
                    <td class="tabular-nums" style="font-weight: 700;">${s.date}</td>
                    <td style="font-weight: 700; color: #334155;">${WEEKS_INFO[s.week].title}</td>
                    <td>
                      <span style="display: inline-block; padding: 2px 8px; border-radius: 6px; font-weight: 800; font-size: 8.5pt; background: ${isJamia ? "#e0e7ff" : "#d1fae5"}; color: ${isJamia ? "#3730a3" : "#065f46"};">
                        ${formatHospital(s.hospital)}
                      </span>
                    </td>
                    <td style="color: #1e293b; font-weight: 600;">${s.coWorkers.length ? s.coWorkers.join(" ، ") : "—"}</td>
                  </tr>
                `;
              }).join("")}
            </tbody>
          </table>
        </div>

        <!-- ثانياً: جدول الدوام اليومي والروتيشن (خلية مدمجة لكل أسبوع + مسافات بين الأسابيع + تمييز النوبة) -->
        <div>
          <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px;">
            <h2 style="font-size: 11.5pt; font-weight: 900; color: #0f172a; margin: 0; border-right: 4px solid #0d9488; padding-right: 8px;">
              ثانياً: جدول الدوام اليومي والروتيشن (جميع الأسابيع)
            </h2>
            <div style="display: flex; align-items: center; gap: 6px; font-size: 8.5pt; font-weight: 800;">
              <span style="display: inline-flex; align-items: center; gap: 4px; background: #fef3c7; color: #92400e; border: 1px solid #f59e0b; padding: 2px 8px; border-radius: 6px;">
                <span style="width: 8px; height: 8px; border-radius: 50%; background: #d97706; display: inline-block;"></span>
                يوم النوبة
              </span>
            </div>
          </div>

          <table class="print-rot-table">
            <thead>
              <tr>
                <th style="width: 19%; text-align: center;">الأسبوع</th>
                <th style="width: 13%;">اليوم</th>
                <th style="width: 15%;">التاريخ</th>
                <th style="width: 13%;">القروب</th>
                <th style="width: 20%;">المستشفى</th>
                <th style="width: 11%;">الأنشطة</th>
                <th style="width: 9%; text-align: center;">النوبة</th>
              </tr>
            </thead>
            ${weeklyGroups.map((wg, wIdx) => `
              <tbody class="week-group">
                ${wg.days.map((d, dIdx) => `
                  <tr class="${d.hasShift ? "print-shift-row" : ""}">
                    ${dIdx === 0 ? `
                      <td rowspan="${wg.days.length}" class="print-week-cell">
                        <div style="font-weight: 900; font-size: 9.8pt; color: #0f766e;">${wg.title}</div>
                        <div style="font-size: 8pt; font-weight: 700; color: #475569; margin-top: 3px;">${wg.shortRange}</div>
                      </td>
                    ` : ""}
                    <td style="font-weight: 800; color: #0f172a;">${d.dayName}</td>
                    <td class="tabular-nums" style="font-weight: 700; color: #334155;">${d.date}</td>
                    <td>
                      <span style="display: inline-block; padding: 1.5px 7px; border-radius: 5px; font-weight: 800; font-size: 8.2pt; background: ${d.isSaturdayShiftOnly ? "#fde68a" : "#ccfbf1"}; color: ${d.isSaturdayShiftOnly ? "#92400e" : "#115e59"};">
                        ${d.group}
                      </span>
                    </td>
                    <td>
                      <span style="font-weight: 800; color: ${d.isJamia ? "#3730a3" : "#065f46"};">
                        ${d.hospital}
                      </span>
                    </td>
                    <td style="font-size: 8pt; font-weight: 800; color: #475569;">
                      ${d.isSaturdayShiftOnly ? "—" : "M • T/D • R"}
                    </td>
                    <td style="text-align: center;">
                      ${d.hasShift
                        ? `<span style="display: inline-block; background: #d97706; color: #ffffff; font-weight: 900; font-size: 8.2pt; padding: 2px 8px; border-radius: 6px;">نوبة</span>`
                        : `<span style="color: #94a3b8; font-weight: 700;">—</span>`
                      }
                    </td>
                  </tr>
                `).join("")}
                ${wIdx < weeklyGroups.length - 1 ? `
                  <tr class="print-week-spacer">
                    <td colspan="7"></td>
                  </tr>
                ` : ""}
              </tbody>
            `).join("")}
          </table>
        </div>
      `;
    }

    function printStudentReport() {
      renderPrintReport();
      window.print();
    }

    // =========================================================================
    // 7. نسخ الجدول إلى الحافظة
    // =========================================================================
    function copyScheduleText() {
      const data = STUDENT_SCHEDULES[selectedStudentId];
      if (!data) return;

      let lines = [];
      lines.push(`📋 جدول قسم طب الأطفال`);
      lines.push(`الطالب: ${data.student.name} (${data.student.squad})`);
      lines.push(`----------------------------------------`);
      lines.push(`🔔 النوبات (${data.shifts.length} نوبات):`);
      data.shifts.forEach((s, i) => {
        const dName = getDayNameAr(s.date);
        lines.push(`${i + 1}. ${dName} (${s.date}) - ${formatHospital(s.hospital)} [${WEEKS_INFO[s.week].title}]`);
      });

      const text = lines.join("\n");

      const fallbackCopy = () => {
        const textArea = document.createElement("textarea");
        textArea.value = text;
        textArea.style.position = "fixed";
        textArea.style.opacity = "0";
        document.body.appendChild(textArea);
        textArea.select();
        try {
          document.execCommand("copy");
          showToast("تم نسخ جدول الطالب إلى الحافظة!");
        } catch (err) {
          showToast("تعذر النسخ التلقائي");
        }
        document.body.removeChild(textArea);
      };

      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text)
          .then(() => showToast("تم نسخ جدول الطالب إلى الحافظة!"))
          .catch(fallbackCopy);
      } else {
        fallbackCopy();
      }
    }

    window.onload = initApp;
  </script>
</body>
</html>
