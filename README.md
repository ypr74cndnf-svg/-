<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>إتقان برنامج الكورت CoRT | PSYCH 101</title>
  <!-- Google Fonts: Tajawal & Cairo -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Tajawal', 'Cairo', 'sans-serif'],
            display: ['Cairo', 'Tajawal', 'sans-serif'],
          }
        }
      }
    }
  </script>
  <style>
    /* أنماط مخصصة لتحسين تجربة اللمس والسحب والخطوط الحية */
    * { -webkit-tap-highlight-color: transparent; }
    body {
      font-family: 'Tajawal', 'Cairo', sans-serif;
      transition: background-color 0.25s ease, color 0.25s ease;
    }
    .skill-chip {
      touch-action: manipulation;
      user-select: none;
      transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease, background-color 0.15s ease;
    }
    .skill-chip:active { transform: scale(0.97); }
    .skill-chip.selected {
      transform: translateY(-2px) scale(1.02);
      box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.55), 0 8px 18px rgba(37, 99, 235, 0.2);
      border-color: #2563eb !important;
    }
    .drop-zone.drag-over {
      border-color: #2563eb !important;
      background-color: rgba(59, 130, 246, 0.08) !important;
      transform: scale(1.01);
    }
    .state-correct {
      background-color: #ecfdf5 !important;
      border-color: #10b981 !important;
      color: #065f46 !important;
    }
    .dark .state-correct {
      background-color: rgba(16, 185, 129, 0.18) !important;
      border-color: #34d399 !important;
      color: #a7f3d0 !important;
    }
    .state-wrong {
      background-color: #fef2f2 !important;
      border-color: #ef4444 !important;
      color: #991b1b !important;
    }
    .dark .state-wrong {
      background-color: rgba(239, 68, 68, 0.2) !important;
      border-color: #f87171 !important;
      color: #fecaca !important;
    }
    .match-card {
      user-select: none;
      transition: all 0.16s ease;
    }
    .match-card.selected-match {
      border-color: #2563eb !important;
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.35);
      transform: scale(1.01);
    }
    #confetti-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 100;
    }
    /* Custom subtle scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-thumb { background: rgba(100,116,139,0.35); border-radius: 999px; }
    ::-webkit-scrollbar-track { background: transparent; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen flex flex-col">

  <!-- كانفاس الاحتفال (Confetti) -->
  <canvas id="confetti-canvas"></canvas>

  <!-- الشريط العلوي -->
  <header class="sticky top-0 z-40 backdrop-blur-md bg-white/85 dark:bg-slate-900/85 border-b border-slate-200 dark:border-slate-800">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-blue-600 to-indigo-600 text-white flex items-center justify-center font-display font-extrabold text-lg shadow-md">
          C
        </div>
        <div>
          <h1 class="font-display font-extrabold text-base sm:text-lg leading-tight">
            إتقان برنامج الكورت <span class="text-blue-600 dark:text-blue-400">CoRT</span>
          </h1>
          <p class="text-xs text-slate-500 dark:text-slate-400">
            PSYCH 101 • مهارات التفكير وأساليب التعلم • نظام تصفية الأخطاء الذكي
          </p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <!-- زر الملخص السريع -->
        <button id="btn-open-summary" type="button"
          class="px-3 py-2 rounded-xl bg-amber-50 hover:bg-amber-100 dark:bg-amber-500/15 dark:hover:bg-amber-500/25 text-amber-800 dark:text-amber-300 border border-amber-200 dark:border-amber-500/30 text-xs sm:text-sm font-bold flex items-center gap-1.5 transition">
          <span>📘</span>
          <span>ملخص سريع</span>
        </button>

        <!-- زر الصوت -->
        <button id="btn-toggle-sound" type="button" aria-label="كتم أو تشغيل الصوت"
          class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 text-base transition">
          🔊
        </button>

        <!-- زر الوضع الداكن / الفاتح -->
        <button id="btn-toggle-theme" type="button" aria-label="تبديل المظهر"
          class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 border border-slate-200 dark:border-slate-700 text-base transition">
          🌙
        </button>
      </div>
    </div>

    <!-- أزرار التنقل بين الأوضاع الـ 4 -->
    <nav class="max-w-7xl mx-auto px-3 sm:px-6 pb-2.5 flex gap-2 overflow-x-auto">
      <button data-mode="sort" class="mode-tab shrink-0 px-4 py-2 rounded-xl text-sm font-bold transition border">
        🧩 1. فرز المهارات (4 قوائم)
      </button>
      <button data-mode="match" class="mode-tab shrink-0 px-4 py-2 rounded-xl text-sm font-bold transition border">
        🔗 2. توصيل الأهداف
      </button>
      <button data-mode="mcq" class="mode-tab shrink-0 px-4 py-2 rounded-xl text-sm font-bold transition border">
        📝 3. اختيار من متعدد
      </button>
      <button data-mode="tf" class="mode-tab shrink-0 px-4 py-2 rounded-xl text-sm font-bold transition border">
        ⚖️ 4. صح وخطأ
      </button>
    </nav>
  </header>

  <!-- المحتوى الرئيسي -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-4 sm:py-6 space-y-4">

    <!-- شريط الإحصائيات الموحد ودورة التصفية -->
    <section id="stats-bar" class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-3 sm:p-4 shadow-sm">
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-center">
        <div class="rounded-xl bg-slate-50 dark:bg-slate-800/70 p-2.5">
          <div class="text-xs text-slate-500 dark:text-slate-400 font-medium">الجولة الحالية</div>
          <div id="stat-round" class="font-display font-extrabold text-xl text-blue-600 dark:text-blue-400">1</div>
        </div>
        <div class="rounded-xl bg-emerald-50 dark:bg-emerald-500/10 p-2.5">
          <div class="text-xs text-emerald-700 dark:text-emerald-300 font-medium">الصحيح والمُتقن ✓</div>
          <div id="stat-mastered" class="font-display font-extrabold text-xl text-emerald-600 dark:text-emerald-400">0 / 0</div>
        </div>
        <div class="rounded-xl bg-rose-50 dark:bg-rose-500/10 p-2.5">
          <div class="text-xs text-rose-700 dark:text-rose-300 font-medium">المتبقي من الأخطاء ✗</div>
          <div id="stat-wrong" class="font-display font-extrabold text-xl text-rose-600 dark:text-rose-400">0</div>
        </div>
        <div class="rounded-xl bg-indigo-50 dark:bg-indigo-500/10 p-2.5">
          <div class="text-xs text-indigo-700 dark:text-indigo-300 font-medium">أفضل نتيجة محفوظة</div>
          <div id="stat-best" class="font-display font-extrabold text-sm sm:text-base text-indigo-600 dark:text-indigo-400 leading-7">—</div>
        </div>
      </div>

      <!-- شريط التقدم -->
      <div class="mt-3 w-full h-2.5 bg-slate-200 dark:bg-slate-800 rounded-full overflow-hidden">
        <div id="progress-fill" class="h-full bg-gradient-to-l from-emerald-500 to-teal-400 transition-all duration-300" style="width: 0%"></div>
      </div>
    </section>

    <!-- حاوية الوضع النشط -->
    <section id="game-container" class="space-y-4"></section>

    <!-- شريط أزرار التحكم السفلي الموحد -->
    <section id="action-bar" class="sticky bottom-3 z-30 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md rounded-2xl border border-slate-200 dark:border-slate-700 p-3 shadow-lg flex flex-wrap items-center justify-between gap-2">
      <div id="action-feedback" class="text-xs sm:text-sm font-bold text-slate-600 dark:text-slate-300 px-1">
        رتّب العناصر أو أجب عن الأسئلة ثم اضغط "تحقق من الإجابات".
      </div>
      <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto justify-end">
        <button id="btn-hint" type="button"
          class="hidden px-3.5 py-2.5 rounded-xl bg-amber-100 hover:bg-amber-200 dark:bg-amber-500/20 dark:hover:bg-amber-500/30 text-amber-900 dark:text-amber-200 text-xs sm:text-sm font-bold transition">
          💡 تلميح / كشف الحل
        </button>
        <button id="btn-retry-wrong" type="button"
          class="hidden px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-extrabold shadow-md transition">
          🔄 أعد الأخطاء فقط (0)
        </button>
        <button id="btn-check" type="button"
          class="px-5 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-extrabold shadow-md transition">
          ✅ تحقق من الإجابات
        </button>
        <button id="btn-restart-all" type="button"
          class="px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-xs sm:text-sm font-bold border border-slate-200 dark:border-slate-700 transition">
          🔁 إعادة
        </button>
      </div>
    </section>
  </main>

  <!-- نافذة الاحتفال عند الإتقان 100% -->
  <div id="celebration-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-700 max-w-md w-full p-6 text-center shadow-2xl space-y-5">
      <div class="text-5xl">🎉</div>
      <div>
        <h2 class="font-display font-extrabold text-2xl text-emerald-600 dark:text-emerald-400">إتقان 100% ! كفو عليك</h2>
        <p id="celeb-subtitle" class="text-sm text-slate-600 dark:text-slate-300 mt-1">تمت تصفية جميع الأخطاء بنجاح.</p>
      </div>
      <div class="grid grid-cols-3 gap-2.5">
        <div class="bg-slate-50 dark:bg-slate-800 rounded-2xl p-3">
          <div class="text-[11px] text-slate-500 dark:text-slate-400">دقة المحاولة الأولى</div>
          <div id="celeb-accuracy" class="font-display font-extrabold text-lg text-blue-600 dark:text-blue-400">—</div>
        </div>
        <div class="bg-slate-50 dark:bg-slate-800 rounded-2xl p-3">
          <div class="text-[11px] text-slate-500 dark:text-slate-400">عدد الجولات</div>
          <div id="celeb-rounds" class="font-display font-extrabold text-lg text-emerald-600 dark:text-emerald-400">—</div>
        </div>
        <div class="bg-slate-50 dark:bg-slate-800 rounded-2xl p-3">
          <div class="text-[11px] text-slate-500 dark:text-slate-400">الوقت المستغرق</div>
          <div id="celeb-time" class="font-display font-extrabold text-lg text-indigo-600 dark:text-indigo-400">—</div>
        </div>
      </div>
      <div class="flex flex-col gap-2">
        <button id="celeb-btn-replay" type="button"
          class="w-full py-3 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-extrabold text-sm transition">
          🔁 إعادة المرحلة كاملة بترتيب عشوائي جديد
        </button>
        <button id="celeb-btn-other" type="button"
          class="w-full py-3 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-800 dark:text-slate-100 font-bold text-sm transition">
          🎲 تجربة مجموعة أخرى
        </button>
        <button id="celeb-btn-next" type="button"
          class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm transition">
          ➡️ الوضع التالي
        </button>
      </div>
    </div>
  </div>

  <!-- نافذة الملخص السريع -->
  <div id="summary-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6">
    <div class="bg-white dark:bg-slate-900 rounded-3xl border border-slate-200 dark:border-slate-700 max-w-4xl w-full max-h-[88vh] flex flex-col shadow-2xl overflow-hidden">
      <div class="p-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
        <div>
          <h2 class="font-display font-extrabold text-lg">📘 الملخص السريع — برنامج الكورت (CoRT)</h2>
          <p class="text-xs text-slate-500 dark:text-slate-400">PSYCH 101 • الوحدة الرابعة (الجزء الثاني)</p>
        </div>
        <button id="btn-close-summary" type="button"
          class="w-9 h-9 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 font-bold text-lg">
          ×
        </button>
      </div>
      <div id="summary-content" class="p-4 sm:p-5 overflow-y-auto space-y-5 text-sm"></div>
    </div>
  </div>

  <!-- نافذة إشعار مخصصة (بديل alert) -->
  <div id="toast" class="hidden fixed top-20 left-1/2 -translate-x-1/2 z-50 px-5 py-2.5 rounded-2xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 text-sm font-bold shadow-xl transition"></div>

  <script>
    /* =====================================================================
       1. البيانات العلمية الدقيقة (مصدرها: ملخص الوحدة الرابعة - الجزء الثاني)
       ===================================================================== */
    const UNITS = [
      {
        id: 'CoRT1', code: 'CoRT 1',
        name: 'توسيع مجال الإدراك', en: 'Breadth',
        goal: 'توسيع نطاق التفكير وتناول الجوانب المختلفة لأي موقف أو قضية وتجنب التفكير الضيق أو الأحادي (أساس بنية البرنامج).',
        thinkingType: 'التفكير الشامل',
        color: 'blue',
        skills: [
          { id: 'c1_1', name: 'معالجة الأفكار (PMI)' },
          { id: 'c1_2', name: 'اعتبار جميع العوامل (CAF)' },
          { id: 'c1_3', name: 'القوانين (Rules)' },
          { id: 'c1_4', name: 'النتائج المنطقية (Logical Consequences)' },
          { id: 'c1_5', name: 'الأهداف (Targets)' },
          { id: 'c1_6', name: 'التخطيط (Planning)' },
          { id: 'c1_7', name: 'الأولويات المهمة الأولى (FIP)' },
          { id: 'c1_8', name: 'البدائل والاحتمالات والخيارات (APC)' },
          { id: 'c1_9', name: 'وجهات نظر الآخرين (OPV)' },
          { id: 'c1_10', name: 'القرارات (Decisions)' },
        ]
      },
      {
        id: 'CoRT2', code: 'CoRT 2',
        name: 'تنظيم التفكير', en: 'Organization',
        goal: 'تنظيم الأفكار بطريقة مرتبة ومنطقية وتحديد الأولويات والخيارات المتاحة.',
        thinkingType: 'التفكير العلمي',
        color: 'emerald',
        skills: [
          { id: 'c2_1', name: 'التمييز (Recognize)' },
          { id: 'c2_2', name: 'حلل (Analyze)' },
          { id: 'c2_3', name: 'قارن (Compare)' },
          { id: 'c2_4', name: 'اختر (Select)' },
          { id: 'c2_5', name: 'أوجد طرقاً أخرى (Find other ways)' },
          { id: 'c2_6', name: 'ابدأ (Start)' },
          { id: 'c2_7', name: 'نظّم (Organize)' },
          { id: 'c2_8', name: 'ركّز (Focus)' },
          { id: 'c2_9', name: 'ادمج (Consolidate)' },
          { id: 'c2_10', name: 'الاستنتاج (Conclude)' },
        ]
      },
      {
        id: 'CoRT3', code: 'CoRT 3',
        name: 'التفاعل', en: 'Interaction',
        goal: 'تحسين مهارات التفاعل الاجتماعي وفهم وجهات نظر الآخرين وإيجاد الأدلة والحجج للمناقشة والتفاوض.',
        thinkingType: 'التفكير الناقد والتفكير الموجه بالأسئلة',
        color: 'purple',
        skills: [
          { id: 'c3_1', name: 'التحقق من كلا الطرفين (Examine both sides)' },
          { id: 'c3_2', name: 'أنواع البرهان (Evidence Type)' },
          { id: 'c3_3', name: 'قيمة البرهان (Evidence Value)' },
          { id: 'c3_4', name: 'بنية البرهان (Evidence Structure)' },
          { id: 'c3_5', name: 'الاتفاق والاختلاف وعدم وجود علاقة' },
          { id: 'c3_6', name: 'أن تكون على حق 1 (Being Right 1)' },
          { id: 'c3_7', name: 'أن تكون على حق 2 (Being Right 2)' },
          { id: 'c3_8', name: 'أن تكون على خطأ 1 (Being Wrong 1)' },
          { id: 'c3_9', name: 'أن تكون على خطأ 2 (Being Wrong 2)' },
          { id: 'c3_10', name: 'النتيجة النهائية (Outcome)' },
        ]
      },
      {
        id: 'CoRT4', code: 'CoRT 4',
        name: 'الإبداع والابتكار', en: 'Creativity',
        goal: 'تعزيز التفكير الإبداعي وتوليد أفكار وحلول جديدة والتفكير خارج الصندوق.',
        thinkingType: 'التفكير الإبداعي',
        color: 'amber',
        skills: [
          { id: 'c4_1', name: 'نعم ولا إبداعي (PO / Yes, No, Do)' },
          { id: 'c4_2', name: 'الحجر المتدحرج (Stepping Stone)' },
          { id: 'c4_3', name: 'المدخلات العشوائية (Random Input)' },
          { id: 'c4_4', name: 'معارضة المفهوم (Concept Challenge)' },
          { id: 'c4_5', name: 'الفكرة السائدة (Dominant Idea)' },
          { id: 'c4_6', name: 'تحديد المشكلة (Define the problem)' },
          { id: 'c4_7', name: 'إزالة الأخطاء (Remove fault)' },
          { id: 'c4_8', name: 'الربط (Combination)' },
          { id: 'c4_9', name: 'المتطلبات (Requirements)' },
          { id: 'c4_10', name: 'التقويم (Evaluation)' },
        ]
      },
      {
        id: 'CoRT5', code: 'CoRT 5',
        name: 'المعلومات والعواطف', en: 'Information & Feeling',
        goal: 'البحث عن المعلومات وتقييمها وتنظيمها ومعرفة أثر المشاعر والقيم والعواطف في بناء المعلومات.',
        thinkingType: 'التفكير الناقد والتفكير الشامل',
        color: 'rose',
        skills: [
          { id: 'c5_1', name: 'المعلومات (Information)' },
          { id: 'c5_2', name: 'الأسئلة (Question)' },
          { id: 'c5_3', name: 'مفاتيح الحل (Clues)' },
          { id: 'c5_4', name: 'التناقضات (Contradictions)' },
          { id: 'c5_5', name: 'التوقع / التخمين (Guessing)' },
          { id: 'c5_6', name: 'الاعتقاد (Belief)' },
          { id: 'c5_7', name: 'الآراء الجاهزة والمساعدة (Ready-mades)' },
          { id: 'c5_8', name: 'العواطف والانفعالات (Emotions)' },
          { id: 'c5_9', name: 'القيم (Values)' },
          { id: 'c5_10', name: 'التبسيط والتوضيح' },
        ]
      },
      {
        id: 'CoRT6', code: 'CoRT 6',
        name: 'الفعل أو العمل', en: 'Action',
        goal: 'اتخاذ قرارات فعالة وتقديم الحلول والرؤية العامة للمشكلات (إطار عام من تحديد الهدف حتى خطة الحل).',
        thinkingType: 'جميع أنواع التفكير',
        color: 'cyan',
        skills: [
          { id: 'c6_1', name: 'سدد / هدف (Target)' },
          { id: 'c6_2', name: 'توسع (Expand)' },
          { id: 'c6_3', name: 'اختصر (Contract)' },
          { id: 'c6_4', name: 'سدد - توسع - اختصر (TEC)' },
          { id: 'c6_5', name: 'الغرض (Purpose)' },
          { id: 'c6_6', name: 'المدخل (Input)' },
          { id: 'c6_7', name: 'الحلول (Solution)' },
          { id: 'c6_8', name: 'الاختيار (Choice)' },
          { id: 'c6_9', name: 'العملية (Operation)' },
          { id: 'c6_10', name: 'جميع العمليات السابقة' },
        ]
      }
    ];

    const CORT1_GOALS = [
      { id: 'g1', skill: '1. معالجة الأفكار (PMI)', target: 'جسر للوصول لاتخاذ القرار الصحيح بالنظر للفكرة من ثلاثة جوانب: موجب، سالب، ومثير.' },
      { id: 'g2', skill: '2. اعتبار جميع العوامل (CAF)', target: 'فحص جميع العوامل الممكنة المرتبطة بالموقف (ما يؤثر عليك/الآخرين/المجتمع) استعداداً لما قد يحدث.' },
      { id: 'g3', skill: '3. القوانين (Rules)', target: 'توفير فرصة للممارسة والتدريب على المهارتين السابقتين (PMI و CAF) وتساعد على التفكير المحدد والدقيق.' },
      { id: 'g4', skill: '4. النتائج المنطقية (Logical Consequences)', target: 'النظر إلى المستقبل لرؤية النتائج المحتملة (إيجابية أو سلبية): فورية قريبة ومستقبلية لاحقة.' },
      { id: 'g5', skill: '5. الأهداف (Targets)', target: 'معرفة الأهداف بدقة لتركيز الأعمال نحو السلوك الصحيح والهدف السليم.' },
      { id: 'g6', skill: '6. التخطيط (Planning)', target: 'يأتي بعد المهارات السابقة لوضع خطة مرنة تستجيب للتغيرات وتراعي الأهداف والنتائج وجميع العوامل.' },
      { id: 'g7', skill: '7. الأولويات المهمة الأولى (FIP)', target: 'اختيار الأفكار والعوامل الأكثر أهمية وترتيبها ضمن قائمة أولويات حسب الأهمية والتأثير وسهولة التطبيق.' },
      { id: 'g8', skill: '8. البدائل والاحتمالات والخيارات (APC)', target: 'اكتشاف جميع البدائل والإمكانات المرتبطة بموقف وتفسيرها وأخذها بالاعتبار في اتخاذ القرار.' },
      { id: 'g9', skill: '9. وجهات نظر الآخرين (OPV)', target: 'أخذ وجهات نظر ذوي العلاقة المتأثرين إيجاباً أو سلباً بعين الاعتبار لتجاوز النظرة الأحادية للأمور.' },
      { id: 'g10', skill: '10. القرارات (Decisions)', target: 'مساعدة المتعلمين على اتخاذ قرارات مدروسة وفعالة بتقييم الخيارات المختلفة بعناية للوصول إلى الأفضل.' },
    ];

    // تفصيل مهارات CoRT 1 (4 قوائم فرعية)
    const CORT1_DETAILS = [
      {
        id: 'd_pmi', title: 'جوانب PMI الثلاثة',
        items: [
          { id: 'dt1', text: 'موجب (P): فوائد، عوامل نجاح، مميزات (مثال: اكتساب اللغة)' },
          { id: 'dt2', text: 'سالب (M): خسائر، مخاطر، عوائق (مثال: البعد عن الأسرة)' },
          { id: 'dt3', text: 'مثير (I): فكرة إبداعية، تساؤل، حادثة مشابهة (مثال: التزلج على الجليد)' },
        ]
      },
      {
        id: 'd_lc', title: 'مدد النتائج المنطقية الأربع',
        items: [
          { id: 'dt4', text: 'نتائج مباشرة فورية: الآن' },
          { id: 'dt5', text: 'المدى القصير: 1–5 سنوات' },
          { id: 'dt6', text: 'المدى المتوسط: 5–25 سنة' },
          { id: 'dt7', text: 'المدى البعيد: أكثر من 25 سنة' },
        ]
      },
      {
        id: 'd_caf', title: 'دوائر CAF الثلاث',
        items: [
          { id: 'dt8', text: 'العوامل التي قد تؤثر عليك' },
          { id: 'dt9', text: 'العوامل التي قد تؤثر على الآخرين' },
          { id: 'dt10', text: 'العوامل التي قد تؤثر على المؤسسة أو المجتمع عموماً' },
        ]
      },
      {
        id: 'd_apc', title: 'خطوات APC الثلاث',
        items: [
          { id: 'dt11', text: 'البدائل: أفكار وطرق مقترحة (مثل حملة توعوية أو يوم بلا بلاستيك)' },
          { id: 'dt12', text: 'الاحتمالات: توقع التفاعل والصعوبات التنظيمية' },
          { id: 'dt13', text: 'الخيارات: خطط التنفيذ والقرار الفعلي المتدرج' },
        ]
      },
    ];

    // بنك أسئلة اختيار من متعدد (26 سؤالاً شاملاً)
    const MCQ_BANK = [
      { id: 'q1', q: 'اختصار CoRT يشير إلى مؤسسة البحث المعرفي:', opts: ['Cognitive Research Trust', 'Creative Reasoning Test', 'Critical Research Training', 'Central Research Trust'], ans: 0, exp: 'CoRT اختصار لـ Cognitive Research Trust.' },
      { id: 'q2', q: 'مبتكر برنامج الكورت للتفكير هو:', opts: ['بلوم', 'إدوارد دي بونو', 'جان بياجيه', 'تورانس'], ans: 1, exp: 'ابتكره إدوارد دي بونو لتحسين التفكير الإبداعي والنقدي.' },
      { id: 'q3', q: 'يهدف برنامج الكورت بشكل رئيسي إلى تعزيز:', opts: ['الحفظ الأكاديمي فقط', 'مهارات التفكير العملية', 'الرياضيات والمنطق الصوري', 'القراءة السريعة'], ans: 1, exp: 'يعزز التفكير العملي بدلاً من التركيز فقط على الأكاديمي.' },
      { id: 'q4', q: 'يتكون برنامج الكورت من:', opts: ['4 وحدات و40 مهارة', '5 وحدات و50 مهارة', '6 وحدات و60 مهارة', '10 وحدات و60 مهارة'], ans: 2, exp: '6 وحدات × 10 مهارات في كل وحدة = 60 مهارة.' },
      { id: 'q5', q: 'المسلّمة الأساسية التي انطلق منها الكورت أن التفكير:', opts: ['يأتي بالفطرة فقط', 'يُكتسب بالتعلم والممارسة', 'مقتصر على الموهوبين', 'لا علاقة له بالإدراك'], ans: 1, exp: 'التفكير لا يأتي بالفطرة وإنما بالتعلم والممارسة كأسلوب حياة.' },
      { id: 'q6', q: 'المقصود بالتفكير التشعبي في أسس الكورت:', opts: ['الالتزام بنظرة واحدة للحل', 'النظر للمشكلة من منظور آخر للإحاطة بجميع الجوانب', 'الاعتماد على التخمين العشوائي', 'تجاهل آراء الآخرين'], ans: 1, exp: 'النظر من منظور آخر بدلاً من التزام نظرة واحدة.' },
      { id: 'q7', q: 'أي وحدة يفضّل دي بونو تدريسها في بداية البرنامج بوصفها أساساً لباقي الأجزاء؟', opts: ['CoRT 1', 'CoRT 2', 'CoRT 4', 'CoRT 6'], ans: 0, exp: 'CoRT 1 (توسيع مجال الإدراك) أساس بنية البرنامج ويمكن تغيير ترتيب الباقي.' },
      { id: 'q8', q: 'ما نوع التفكير المستخدم في وحدة تنظيم التفكير (CoRT 2)؟', opts: ['التفكير الإبداعي', 'التفكير العلمي', 'التفكير الناقد والموجه بالأسئلة', 'جميع أنواع التفكير'], ans: 1, exp: 'CoRT 2 تستخدم التفكير العلمي وتحديد الأولويات والخيارات.' },
      { id: 'q9', q: 'أي وحدة تستخدم "التفكير الناقد والتفكير الموجه بالأسئلة"؟', opts: ['CoRT 1', 'CoRT 3 (التفاعل)', 'CoRT 4', 'CoRT 5'], ans: 1, exp: 'CoRT 3 (التفاعل) تستخدم التفكير الناقد والموجه بالأسئلة.' },
      { id: 'q10', q: 'تتشابه CoRT 3 و CoRT 5 في استخدام التفكير الناقد، ولكن CoRT 5 تجمعه مع:', opts: ['التفكير الإبداعي', 'التفكير الشامل', 'التفكير العلمي', 'الموجه بالأسئلة'], ans: 1, exp: 'CoRT 5: التفكير الناقد والتفكير الشامل.' },
      { id: 'q11', q: 'أي وحدة تستخدم "جميع أنواع التفكير"؟', opts: ['CoRT 1', 'CoRT 4', 'CoRT 5', 'CoRT 6 (الفعل أو العمل)'], ans: 3, exp: 'CoRT 6 تقدم إطاراً عاماً لمعالجة المشكلات بكل أنواع التفكير.' },
      { id: 'q12', q: 'أي مهارة توصف بأنها "جسر للوصول لاتخاذ القرار الصحيح"؟', opts: ['اعتبار جميع العوامل CAF', 'معالجة الأفكار PMI', 'الأولويات المهمة الأولى FIP', 'التخطيط Planning'], ans: 1, exp: 'PMI هي جسر معالجة الأفكار (موجب، سالب، مثير).' },
      { id: 'q13', q: 'ما الهدف الرئيس لمهارة القوانين (Rules)؟', opts: ['وضع خطة نهائية للمشروع', 'الممارسة والتدريب على مهارتي PMI و CAF', 'استكشاف البدائل والاحتمالات', 'معرفة وجهات نظر الآخرين'], ans: 1, exp: 'توفر القوانين فرصة للممارسة والتدريب على PMI و CAF.' },
      { id: 'q14', q: 'في مهارة النتائج المنطقية، المدى القصير يمتد من:', opts: ['الآن مباشرة', '1–5 سنوات', '5–25 سنة', 'أكثر من 25 سنة'], ans: 1, exp: 'القصير: 1–5 سنوات، المتوسط: 5–25، البعيد: أكثر من 25 سنة.' },
      { id: 'q15', q: 'في مهارة النتائج المنطقية، المدى المتوسط يمتد من:', opts: ['1–5 سنوات', '5–25 سنة', '10–20 سنة', 'أكثر من 25 سنة'], ans: 1, exp: 'المدى المتوسط هو 5–25 سنة.' },
      { id: 'q16', q: 'مثال "شراء سيارة مستعملة من الحراج" في الملخص كان تطبيقاً على مهارة:', opts: ['القوانين', 'اعتبار جميع العوامل CAF', 'الأهداف', 'الأولويات FIP'], ans: 1, exp: 'السعر، الموديل، الحوادث، المخالفات كلها عوامل ضمن CAF.' },
      { id: 'q17', q: 'مثال "الدراسة في الخارج" في الملخص كان تطبيقاً على مهارة:', opts: ['معالجة الأفكار PMI', 'النتائج المنطقية', 'التخطيط', 'البدائل APC'], ans: 0, exp: 'صُنفت فيها الإيجابيات (P) والسلبيات (M) والنقاط المثيرة (I).' },
      { id: 'q18', q: 'في مثال ترشيد المياه لمهارة الأولويات (FIP)، تم ترتيب المقترحات بناءً على:', opts: ['التكلفة فقط', 'التأثير المتوقع وسهولة التطبيق', 'عدد المشاركين', 'الترتيب الزمني'], ans: 1, exp: 'رتبت حسب التأثير المتوقع وسهولة التطبيق.' },
      { id: 'q19', q: 'أي مهارة تأتي "بعد استخدام المهارات السابقة" لوضع خطة مرنة؟', opts: ['الأهداف', 'القوانين', 'التخطيط Planning', 'معالجة الأفكار PMI'], ans: 2, exp: 'التخطيط يأتي بعد المهارات السابقة ويراعي الأهداف والنتائج والعوامل.' },
      { id: 'q20', q: 'مهارة "تجاوز النظرة الأحادية بمراعاة ذوي العلاقة المتأثرين إيجاباً أو سلباً" هي:', opts: ['الأهداف Targets', 'وجهات نظر الآخرين OPV', 'القرارات Decisions', 'اعتبار جميع العوامل CAF'], ans: 1, exp: 'وجهات نظر الآخرين (OPV) تعني مراعاة ذوي العلاقة.' },
      { id: 'q21', q: 'مهارتا "الحجر المتدحرج" و"المدخلات العشوائية" تتبعان وحدة:', opts: ['CoRT 2', 'CoRT 3', 'CoRT 4 (الإبداع والابتكار)', 'CoRT 5'], ans: 2, exp: 'من مهارات وحدة الإبداع والابتكار CoRT 4.' },
      { id: 'q22', q: 'مهارتا "مفاتيح الحل (Clues)" و"التناقضات" تتبعان وحدة:', opts: ['CoRT 3', 'CoRT 4', 'CoRT 5 (المعلومات والعواطف)', 'CoRT 6'], ans: 2, exp: 'من مهارات CoRT 5 المعلومات والعواطف.' },
      { id: 'q23', q: 'مهارة "سدد - توسع - اختصر (TEC)" تتبع وحدة:', opts: ['CoRT 2', 'CoRT 4', 'CoRT 5', 'CoRT 6 (الفعل أو العمل)'], ans: 3, exp: 'من مهارات CoRT 6.' },
      { id: 'q24', q: 'مهارة "التمييز، حلل، قارن، اختر، ركّز" تتبع وحدة:', opts: ['CoRT 1', 'CoRT 2 (تنظيم التفكير)', 'CoRT 3', 'CoRT 5'], ans: 1, exp: 'من مهارات وحدة تنظيم التفكير CoRT 2.' },
      { id: 'q25', q: 'مهارة "أنواع البرهان وقيمة البرهان وبنية البرهان" تتبع وحدة:', opts: ['CoRT 2', 'CoRT 3 (التفاعل)', 'CoRT 4', 'CoRT 5'], ans: 1, exp: 'من مهارات CoRT 3 التفاعل.' },
      { id: 'q26', q: 'وفق الأسس العلمية، متى يزول الارتباك والصعوبة في بداية تعلم التفكير؟', opts: ['بعد أول محاضرة نظرية', 'بالمشاهدة فقط', 'عند إتقان المهارة بالتدريب والممارسة', 'لا يزول أبداً'], ans: 2, exp: 'يزول الارتباك عند إتقان المهارة، والخبرة تحتاج تدريباً وممارسة.' },
    ];

    // بنك عبارات صح وخطأ (22 عبارة ذكية تركز على أفخاخ الاختبار)
    const TF_BANK = [
      { id: 't1', s: 'كلمة CoRT اختصار لمؤسسة البحث المعرفي (Cognitive Research Trust).', ans: true, exp: 'صحيح.' },
      { id: 't2', s: 'يهدف برنامج الكورت إلى التركيز فقط على التفكير الأكاديمي.', ans: false, exp: 'خطأ، يعزز مهارات التفكير العملية بدلاً من الاقتصار على الأكاديمي.' },
      { id: 't3', s: 'يتكون الكورت من 6 وحدات، كل وحدة تحتوي على 10 مهارات (الإجمالي 60 مهارة).', ans: true, exp: 'صحيح.' },
      { id: 't4', s: 'يجب تدريس جميع وحدات الكورت بالترتيب الصارم من الأولى حتى السادسة ولا يجوز تغييره.', ans: false, exp: 'خطأ، فقط CoRT 1 يُفضّل البداية بها، والباقي يمكن تغيير ترتيبه.' },
      { id: 't5', s: 'المسلّمة التي انطلق منها الكورت أن التفكير يأتي بالفطرة لدى الإنسان.', ans: false, exp: 'خطأ، التفكير لا يأتي بالفطرة بل بالتعلم والممارسة.' },
      { id: 't6', s: 'التفكير التشعبي يعني الالتزام بنظرة واحدة عند البحث عن الحلول.', ans: false, exp: 'خطأ، يعني النظر للمشكلة من منظور آخر للإحاطة بجميع الجوانب.' },
      { id: 't7', s: 'عندما نحسّن الإدراك الواعي فإننا نحسّن التفكير الصحيح.', ans: true, exp: 'صحيح، هذا أحد الأسس العلمية للبرنامج.' },
      { id: 't8', s: 'الخبرة في التفكير تأتي من التعلم والمشاهدة فقط دون الحاجة لتدريب وممارسة.', ans: false, exp: 'خطأ، تحتاج إلى دافعية وتدريب وممارسة.' },
      { id: 't9', s: 'وضع إدوارد دي بونو كل وحدة من وحدات الكورت في كتاب مستقل بالإضافة لدليل المعلم.', ans: true, exp: 'صحيح.' },
      { id: 't10', s: 'تستخدم وحدة التفاعل (CoRT 3) التفكير الناقد والتفكير الموجه بالأسئلة.', ans: true, exp: 'صحيح.' },
      { id: 't11', s: 'تستخدم وحدة المعلومات والعواطف (CoRT 5) التفكير الإبداعي.', ans: false, exp: 'خطأ، تستخدم التفكير الناقد والتفكير الشامل.' },
      { id: 't12', s: 'في مهارة معالجة الأفكار (PMI)، يرمز الحرف I إلى الأفكار المثيرة (Interest).', ans: true, exp: 'صحيح.' },
      { id: 't13', s: 'مهارة القوانين (Rules) هدفها الرئيس التدريب على مهارتي PMI و CAF.', ans: true, exp: 'صحيح.' },
      { id: 't14', s: 'المدى المتوسط في النتائج المنطقية يمتد من 1 إلى 5 سنوات.', ans: false, exp: 'خطأ، من 1–5 سنوات هو المدى القصير، والمتوسط من 5–25 سنة.' },
      { id: 't15', s: 'تأتي مهارة التخطيط (Planning) في البداية قبل تحديد الأهداف والنتائج وجميع العوامل.', ans: false, exp: 'خطأ، تأتي بعد استخدام المهارات السابقة.' },
      { id: 't16', s: 'تشمل أسئلة اعتبار جميع العوامل (CAF) ما يؤثر عليك وعلى الآخرين وعلى المؤسسة أو المجتمع.', ans: true, exp: 'صحيح.' },
      { id: 't17', s: 'مهارة وجهات نظر الآخرين (OPV) تهدف إلى تجاوز النظرة الأحادية للأمور.', ans: true, exp: 'صحيح.' },
      { id: 't18', s: 'مهارة البدائل والاحتمالات والخيارات (APC) ترتبط بمثال الحد من التلوث في الحرم الجامعي.', ans: true, exp: 'صحيح.' },
      { id: 't19', s: 'مهارة "الاعتقاد" و"القيم" و"العواطف" تتبع وحدة الإبداع والابتكار (CoRT 4).', ans: false, exp: 'خطأ، تتبع وحدة المعلومات والعواطف (CoRT 5).' },
      { id: 't20', s: 'مهارة "الاتفاق والاختلاف وعدم وجود علاقة" تتبع وحدة التفاعل (CoRT 3).', ans: true, exp: 'صحيح.' },
      { id: 't21', s: 'مهارة "الربط (Combination)" و"إزالة الأخطاء" تتبع وحدة الفعل أو العمل (CoRT 6).', ans: false, exp: 'خطأ، تتبع وحدة الإبداع والابتكار (CoRT 4).' },
      { id: 't22', s: 'مهارة "القرارات (Decisions)" تهدف لتقييم الخيارات المتاحة بعناية للوصول إلى القرار الأفضل.', ans: true, exp: 'صحيح.' },
    ];

    /* =====================================================================
       2. الصوت (Web Audio API) + الإعدادات العامة + Confetti
       ===================================================================== */
    let soundEnabled = JSON.parse(localStorage.getItem('cort_sound') ?? 'true');
    let audioCtx = null;

    function playTone(type) {
      if (!soundEnabled) return;
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const now = audioCtx.currentTime;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        if (type === 'click') {
          osc.frequency.setValueAtTime(520, now);
          gain.gain.setValueAtTime(0.06, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
          osc.start(now); osc.stop(now + 0.06);
        } else if (type === 'good') {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(523.25, now);
          osc.frequency.setValueAtTime(659.25, now + 0.08);
          gain.gain.setValueAtTime(0.09, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
          osc.start(now); osc.stop(now + 0.25);
        } else if (type === 'bad') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(220, now);
          osc.frequency.setValueAtTime(170, now + 0.1);
          gain.gain.setValueAtTime(0.05, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
          osc.start(now); osc.stop(now + 0.24);
        } else if (type === 'win') {
          [523, 659, 784, 1046].forEach((freq, i) => {
            const o = audioCtx.createOscillator();
            const g = audioCtx.createGain();
            o.type = 'triangle';
            o.connect(g); g.connect(audioCtx.destination);
            o.frequency.setValueAtTime(freq, now + i * 0.09);
            g.gain.setValueAtTime(0.09, now + i * 0.09);
            g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.09 + 0.35);
            o.start(now + i * 0.09); o.stop(now + i * 0.09 + 0.35);
          });
        }
      } catch (e) {}
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => t.classList.add('hidden'), 2200);
    }

    function shuffle(arr) {
      const a = [...arr];
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
      }
      return a;
    }

    function formatTime(sec) {
      const m = Math.floor(sec / 60);
      const s = sec % 60;
      return `${m}:${String(s).padStart(2, '0')}`;
    }

    function launchConfetti() {
      const canvas = document.getElementById('confetti-canvas');
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      const colors = ['#2563eb', '#10b981', '#f59e0b', '#ec4899', '#8b5cf6', '#06b6d4'];
      const pieces = Array.from({ length: 120 }, () => ({
        x: Math.random() * canvas.width,
        y: -20 - Math.random() * canvas.height * 0.4,
        w: 6 + Math.random() * 8,
        h: 6 + Math.random() * 10,
        vy: 3 + Math.random() * 5,
        vx: -2 + Math.random() * 4,
        rot: Math.random() * Math.PI,
        vr: -0.15 + Math.random() * 0.3,
        color: colors[Math.floor(Math.random() * colors.length)]
      }));
      let frames = 0;
      function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        pieces.forEach(p => {
          p.x += p.vx; p.y += p.vy; p.rot += p.vr;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          ctx.restore();
        });
        frames++;
        if (frames < 150) requestAnimationFrame(draw);
        else ctx.clearRect(0, 0, canvas.width, canvas.height);
      }
      draw();
    }

    /* حفظ أفضل النتائج في localStorage */
    function getBestStats(key) {
      try { return JSON.parse(localStorage.getItem('cort_best_' + key) || 'null'); }
      catch { return null; }
    }
    function saveBestStats(key, accuracy, rounds, timeSec) {
      const prev = getBestStats(key);
      if (!prev || accuracy > prev.accuracy || (accuracy === prev.accuracy && rounds < prev.rounds)) {
        localStorage.setItem('cort_best_' + key, JSON.stringify({ accuracy, rounds, timeSec }));
      }
    }

    /* =====================================================================
       3. الحالة العامة للعبة
       ===================================================================== */
    const state = {
      mode: 'sort', // 'sort' | 'match' | 'mcq' | 'tf'
      round: 1,
      startTime: Date.now(),
      firstAttemptAccuracy: null,
      checked: false,
      revealHints: false,
      hideMastered: false,

      // وضع فرز المهارات
      sortGroup: '1-4', // '1-4' | '2-5' | '3-6' | 'random' | 'all'
      sortSize: 'quick', // 'quick' (3) | 'medium' (5) | 'full' (10)
      sortUnits: [],
      sortItems: [], // {id, name, unitId, placedIn, status: 'idle'|'correct'|'wrong'|'mastered'}
      selectedSkillId: null,

      // وضع توصيل الأهداف
      matchSub: 'unit-goals', // 'unit-goals' | 'unit-thinking' | 'cort1-goals' | 'cort1-details'
      matchCort1Batch: 'all', // '1' | '2' | 'all'
      matchPairs: [], // {id, left, right, status: 'idle'|'correct'|'wrong'|'mastered'}
      matchRightOrder: [],
      matchConnections: {}, // leftId -> rightId
      selectedLeftId: null,
      // لتفصيل مهارات CoRT 1 (4 قوائم فرعية)
      detailItems: [], // {id, text, catId, placedIn, status}
      selectedDetailId: null,

      // وضع الاختيار من متعدد
      mcqCount: '10', // '10' | 'all'
      mcqStrict: true,
      mcqItems: [], // {...q, chosen, status}

      // وضع صح وخطأ
      tfCount: '10', // '10' | 'all'
      tfItems: [], // {...t, chosen, status}
    };

    const UNIT_COLOR_CLASSES = {
      blue: 'border-blue-300 dark:border-blue-700/70 bg-blue-50/60 dark:bg-blue-950/30',
      emerald: 'border-emerald-300 dark:border-emerald-700/70 bg-emerald-50/60 dark:bg-emerald-950/30',
      purple: 'border-purple-300 dark:border-purple-700/70 bg-purple-50/60 dark:bg-purple-950/30',
      amber: 'border-amber-300 dark:border-amber-700/70 bg-amber-50/60 dark:bg-amber-950/30',
      rose: 'border-rose-300 dark:border-rose-700/70 bg-rose-50/60 dark:bg-rose-950/30',
      cyan: 'border-cyan-300 dark:border-cyan-700/70 bg-cyan-50/60 dark:bg-cyan-950/30',
    };
    const UNIT_BADGE_CLASSES = {
      blue: 'bg-blue-600 text-white',
      emerald: 'bg-emerald-600 text-white',
      purple: 'bg-purple-600 text-white',
      amber: 'bg-amber-500 text-white',
      rose: 'bg-rose-600 text-white',
      cyan: 'bg-cyan-600 text-white',
    };
    const LINE_COLORS = ['#2563eb', '#10b981', '#8b5cf6', '#f59e0b', '#ec4899', '#06b6d4', '#14b8a6', '#f97316', '#6366f1', '#84cc16'];

    /* =====================================================================
       4. تهيئة كل وضع
       ===================================================================== */
    function initSortMode() {
      state.round = 1;
      state.startTime = Date.now();
      state.firstAttemptAccuracy = null;
      state.checked = false;
      state.revealHints = false;
      state.selectedSkillId = null;

      let chosen;
      if (state.sortGroup === '1-4') chosen = UNITS.slice(0, 4);
      else if (state.sortGroup === '2-5') chosen = UNITS.slice(1, 5);
      else if (state.sortGroup === '3-6') chosen = UNITS.slice(2, 6);
      else if (state.sortGroup === 'all') chosen = [...UNITS];
      else chosen = shuffle(UNITS).slice(0, 4);

      state.sortUnits = chosen;
      const perUnit = state.sortSize === 'quick' ? 3 : state.sortSize === 'medium' ? 5 : 10;
      const items = [];
      chosen.forEach(u => {
        shuffle(u.skills).slice(0, perUnit).forEach(sk => {
          items.push({ id: sk.id, name: sk.name, unitId: u.id, placedIn: null, status: 'idle' });
        });
      });
      state.sortItems = shuffle(items);
      render();
    }

    function initMatchMode() {
      state.round = 1;
      state.startTime = Date.now();
      state.firstAttemptAccuracy = null;
      state.checked = false;
      state.revealHints = false;
      state.selectedLeftId = null;
      state.selectedDetailId = null;
      state.matchConnections = {};

      if (state.matchSub === 'cort1-details') {
        const items = [];
        CORT1_DETAILS.forEach(cat => {
          cat.items.forEach(it => {
            items.push({ id: it.id, text: it.text, catId: cat.id, placedIn: null, status: 'idle' });
          });
        });
        state.detailItems = shuffle(items);
      } else {
        let pairs = [];
        if (state.matchSub === 'unit-goals') {
          pairs = UNITS.map(u => ({ id: u.id, left: `${u.code} — ${u.name}`, right: u.goal, status: 'idle' }));
        } else if (state.matchSub === 'unit-thinking') {
          pairs = UNITS.map(u => ({ id: u.id, left: `${u.code} — ${u.name}`, right: u.thinkingType, status: 'idle' }));
        } else if (state.matchSub === 'cort1-goals') {
          let src = CORT1_GOALS;
          if (state.matchCort1Batch === '1') src = CORT1_GOALS.slice(0, 5);
          if (state.matchCort1Batch === '2') src = CORT1_GOALS.slice(5, 10);
          pairs = src.map(g => ({ id: g.id, left: g.skill, right: g.target, status: 'idle' }));
        }
        state.matchPairs = shuffle(pairs);
        state.matchRightOrder = shuffle(pairs.map(p => ({ id: p.id, text: p.right })));
      }
      render();
    }

    function initMcqMode() {
      state.round = 1;
      state.startTime = Date.now();
      state.firstAttemptAccuracy = null;
      state.checked = false;
      state.revealHints = false;
      const count = state.mcqCount === 'all' ? MCQ_BANK.length : 10;
      state.mcqItems = shuffle(MCQ_BANK).slice(0, count).map(q => ({ ...q, chosen: null, status: 'idle' }));
      render();
    }

    function initTfMode() {
      state.round = 1;
      state.startTime = Date.now();
      state.firstAttemptAccuracy = null;
      state.checked = false;
      state.revealHints = false;
      const count = state.tfCount === 'all' ? TF_BANK.length : 10;
      state.tfItems = shuffle(TF_BANK).slice(0, count).map(t => ({ ...t, chosen: null, status: 'idle' }));
      render();
    }

    function switchMode(mode) {
      playTone('click');
      state.mode = mode;
      if (mode === 'sort') initSortMode();
      if (mode === 'match') initMatchMode();
      if (mode === 'mcq') initMcqMode();
      if (mode === 'tf') initTfMode();
    }

    /* =====================================================================
       5. حساب الإحصائيات + التحقق + إعادة الأخطاء فقط + الاحتفال
       ===================================================================== */
    function getBestKey() {
      if (state.mode === 'sort') return `sort_${state.sortGroup}_${state.sortSize}`;
      if (state.mode === 'match') return `match_${state.matchSub}`;
      if (state.mode === 'mcq') return `mcq_${state.mcqCount}`;
      return `tf_${state.tfCount}`;
    }

    function updateStatsBar() {
      let total = 0, mastered = 0, wrong = 0;
      if (state.mode === 'sort') {
        total = state.sortItems.length;
        mastered = state.sortItems.filter(i => i.status === 'correct' || i.status === 'mastered').length;
        wrong = state.sortItems.filter(i => i.status === 'wrong').length;
      } else if (state.mode === 'match') {
        if (state.matchSub === 'cort1-details') {
          total = state.detailItems.length;
          mastered = state.detailItems.filter(i => i.status === 'correct' || i.status === 'mastered').length;
          wrong = state.detailItems.filter(i => i.status === 'wrong').length;
        } else {
          total = state.matchPairs.length;
          mastered = state.matchPairs.filter(i => i.status === 'correct' || i.status === 'mastered').length;
          wrong = state.matchPairs.filter(i => i.status === 'wrong').length;
        }
      } else if (state.mode === 'mcq') {
        total = state.mcqItems.length;
        mastered = state.mcqItems.filter(i => i.status === 'correct' || i.status === 'mastered').length;
        wrong = state.mcqItems.filter(i => i.status === 'wrong').length;
      } else if (state.mode === 'tf') {
        total = state.tfItems.length;
        mastered = state.tfItems.filter(i => i.status === 'correct' || i.status === 'mastered').length;
        wrong = state.tfItems.filter(i => i.status === 'wrong').length;
      }

      document.getElementById('stat-round').textContent = state.round;
      document.getElementById('stat-mastered').textContent = `${mastered} / ${total}`;
      document.getElementById('stat-wrong').textContent = wrong;
      const pct = total ? Math.round((mastered / total) * 100) : 0;
      document.getElementById('progress-fill').style.width = `${pct}%`;

      const best = getBestStats(getBestKey());
      document.getElementById('stat-best').textContent = best
        ? `${best.accuracy}% • ${best.rounds} ج`
        : '—';

      const btnCheck = document.getElementById('btn-check');
      const btnRetry = document.getElementById('btn-retry-wrong');
      const btnHint = document.getElementById('btn-hint');
      const feedback = document.getElementById('action-feedback');

      if (state.checked && wrong > 0) {
        btnCheck.classList.add('hidden');
        btnRetry.classList.remove('hidden');
        btnRetry.textContent = `🔄 أعد الأخطاء فقط (${wrong})`;
        btnHint.classList.remove('hidden');
        btnHint.textContent = state.revealHints ? '🙈 إخفاء التلميح' : '💡 تلميح / كشف الحل';
        feedback.textContent = `أحسنت! أتقنت ${mastered} وبقي ${wrong} خطأ. اضغط "أعد الأخطاء فقط" لتصفيتها.`;
      } else if (state.checked && wrong === 0 && total > 0) {
        btnCheck.classList.add('hidden');
        btnRetry.classList.add('hidden');
        btnHint.classList.add('hidden');
        feedback.textContent = '🎉 إتقان 100%! لا توجد أي أخطاء متبقية.';
      } else {
        btnCheck.classList.remove('hidden');
        btnRetry.classList.add('hidden');
        btnHint.classList.add('hidden');
        feedback.textContent = 'رتّب العناصر أو أجب عن الأسئلة ثم اضغط "تحقق من الإجابات".';
      }
    }

    function checkCurrentAnswers() {
      let activeCount = 0, correctThisRound = 0, wrongCount = 0;

      if (state.mode === 'sort') {
        state.sortItems.forEach(item => {
          if (item.status === 'mastered' || item.status === 'correct') return;
          activeCount++;
          if (item.placedIn === item.unitId) { item.status = 'correct'; correctThisRound++; }
          else { item.status = 'wrong'; wrongCount++; }
        });
      } else if (state.mode === 'match') {
        if (state.matchSub === 'cort1-details') {
          state.detailItems.forEach(item => {
            if (item.status === 'mastered' || item.status === 'correct') return;
            activeCount++;
            if (item.placedIn === item.catId) { item.status = 'correct'; correctThisRound++; }
            else { item.status = 'wrong'; wrongCount++; }
          });
        } else {
          state.matchPairs.forEach(p => {
            if (p.status === 'mastered' || p.status === 'correct') return;
            activeCount++;
            if (state.matchConnections[p.id] === p.id) { p.status = 'correct'; correctThisRound++; }
            else { p.status = 'wrong'; wrongCount++; }
          });
        }
      } else if (state.mode === 'mcq') {
        state.mcqItems.forEach(q => {
          if (q.status === 'mastered' || q.status === 'correct') return;
          activeCount++;
          if (q.chosen === q.ans) { q.status = 'correct'; correctThisRound++; }
          else { q.status = 'wrong'; wrongCount++; }
        });
      } else if (state.mode === 'tf') {
        state.tfItems.forEach(t => {
          if (t.status === 'mastered' || t.status === 'correct') return;
          activeCount++;
          if (t.chosen === t.ans) { t.status = 'correct'; correctThisRound++; }
          else { t.status = 'wrong'; wrongCount++; }
        });
      }

      if (state.round === 1 && activeCount > 0) {
        state.firstAttemptAccuracy = Math.round((correctThisRound / activeCount) * 100);
      }
      state.checked = true;
      state.selectedSkillId = null;
      state.selectedLeftId = null;
      state.selectedDetailId = null;

      if (wrongCount === 0) {
        playTone('win');
        const elapsedSec = Math.max(1, Math.round((Date.now() - state.startTime) / 1000));
        const acc = state.firstAttemptAccuracy ?? 100;
        saveBestStats(getBestKey(), acc, state.round, elapsedSec);
        render();
        setTimeout(() => showCelebration(acc, state.round, elapsedSec), 300);
      } else {
        playTone(correctThisRound > 0 ? 'good' : 'bad');
        render();
      }
    }

    function retryWrongOnly() {
      playTone('click');
      state.round++;
      state.checked = false;
      state.revealHints = false;

      if (state.mode === 'sort') {
        state.sortItems.forEach(item => {
          if (item.status === 'correct') item.status = 'mastered';
          else if (item.status === 'wrong') { item.status = 'idle'; item.placedIn = null; }
        });
        state.sortItems = shuffle(state.sortItems);
      } else if (state.mode === 'match') {
        if (state.matchSub === 'cort1-details') {
          state.detailItems.forEach(item => {
            if (item.status === 'correct') item.status = 'mastered';
            else if (item.status === 'wrong') { item.status = 'idle'; item.placedIn = null; }
          });
          state.detailItems = shuffle(state.detailItems);
        } else {
          state.matchPairs.forEach(p => {
            if (p.status === 'correct') p.status = 'mastered';
            else if (p.status === 'wrong') {
              p.status = 'idle';
              delete state.matchConnections[p.id];
            }
          });
          const activePairs = state.matchPairs.filter(p => p.status !== 'mastered');
          state.matchRightOrder = shuffle(activePairs.map(p => ({ id: p.id, text: p.right })));
        }
      } else if (state.mode === 'mcq') {
        state.mcqItems.forEach(q => {
          if (q.status === 'correct') q.status = 'mastered';
          else if (q.status === 'wrong') { q.status = 'idle'; q.chosen = null; }
        });
      } else if (state.mode === 'tf') {
        state.tfItems.forEach(t => {
          if (t.status === 'correct') t.status = 'mastered';
          else if (t.status === 'wrong') { t.status = 'idle'; t.chosen = null; }
        });
      }
      render();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function showCelebration(acc, rounds, sec) {
      document.getElementById('celeb-accuracy').textContent = `${acc}%`;
      document.getElementById('celeb-rounds').textContent = rounds;
      document.getElementById('celeb-time').textContent = formatTime(sec);
      document.getElementById('celebration-modal').classList.remove('hidden');
      launchConfetti();
    }

    /* =====================================================================
       6. دوال الرسم (Render) للأوضاع الأربعة
       ===================================================================== */
    function updateModeTabs() {
      document.querySelectorAll('.mode-tab').forEach(btn => {
        const active = btn.dataset.mode === state.mode;
        btn.className = `mode-tab shrink-0 px-4 py-2 rounded-xl text-sm font-bold transition border ${
          active
            ? 'bg-blue-600 text-white border-blue-600 shadow-sm'
            : 'bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-700'
        }`;
      });
    }

    function render() {
      updateModeTabs();
      const container = document.getElementById('game-container');
      if (state.mode === 'sort') renderSort(container);
      else if (state.mode === 'match') renderMatch(container);
      else if (state.mode === 'mcq') renderMcq(container);
      else if (state.mode === 'tf') renderTf(container);
      updateStatsBar();
    }

    /* ---------------- 1) وضع فرز المهارات (4 قوائم / التحدي الكامل) ---------------- */
    function renderSort(container) {
      const bankItems = state.sortItems.filter(i => i.placedIn === null && i.status !== 'mastered');
      const groupBtns = [
        { id: '1-4', label: 'الوحدات 1–4' },
        { id: '2-5', label: 'الوحدات 2–5' },
        { id: '3-6', label: 'الوحدات 3–6' },
        { id: 'random', label: 'عشوائي (4 وحدات)' },
        { id: 'all', label: 'التحدي الكامل (6)' },
      ];
      const sizeBtns = [
        { id: 'quick', label: 'سريعة (3/وحدة)' },
        { id: 'medium', label: 'متوسطة (5/وحدة)' },
        { id: 'full', label: 'كاملة (10/وحدة)' },
      ];

      container.innerHTML = `
        <!-- إعدادات فرز المهارات -->
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-3.5 sm:p-4 space-y-3 shadow-sm">
          <div class="flex flex-wrap items-center gap-2">
            <span class="text-xs font-extrabold text-slate-500 dark:text-slate-400 ml-1">مجموعة القوائم:</span>
            ${groupBtns.map(b => `
              <button data-sort-group="${b.id}" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold border transition ${
                state.sortGroup === b.id
                  ? 'bg-blue-600 text-white border-blue-600'
                  : 'bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-700'
              }">${b.label}</button>
            `).join('')}
          </div>
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-2">
              <span class="text-xs font-extrabold text-slate-500 dark:text-slate-400 ml-1">عدد المهارات:</span>
              ${sizeBtns.map(b => `
                <button data-sort-size="${b.id}" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold border transition ${
                  state.sortSize === b.id
                    ? 'bg-indigo-600 text-white border-indigo-600'
                    : 'bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-700'
                }">${b.label}</button>
              `).join('')}
            </div>
            ${state.round > 1 ? `
              <label class="flex items-center gap-2 text-xs font-bold cursor-pointer select-none text-emerald-700 dark:text-emerald-300">
                <input id="chk-hide-mastered" type="checkbox" ${state.hideMastered ? 'checked' : ''} class="w-4 h-4 accent-emerald-600 rounded">
                <span>إخفاء المهارات المُتقنة</span>
              </label>
            ` : ''}
          </div>
          <p class="text-xs text-slate-500 dark:text-slate-400">
            💡 للتحكم باللمس أو الماوس: <strong>اسحب المهارة وأفلتها</strong> في القائمة، أو <strong>انقر على المهارة</strong> لتحديدها ثم <strong>انقر على القائمة</strong> المخصصة لها.
          </p>
        </div>

        <!-- بنك المهارات -->
        <div id="skill-bank" data-drop-unit="bank"
          class="drop-zone bg-white dark:bg-slate-900 rounded-2xl border-2 border-dashed border-slate-300 dark:border-slate-700 p-4 min-h-[96px] shadow-sm transition">
          <div class="flex items-center justify-between mb-2.5">
            <h3 class="font-display font-extrabold text-sm sm:text-base">
              🗂️ بنك المهارات <span class="text-xs font-normal text-slate-500">(${bankItems.length} غير موزعة)</span>
            </h3>
            ${state.selectedSkillId ? `<span class="text-xs font-bold text-blue-600 dark:text-blue-400 animate-pulse">تم تحديد مهارة — انقر على القائمة المطلوبة 👇</span>` : ''}
          </div>
          <div class="flex flex-wrap gap-2">
            ${bankItems.length ? bankItems.map(item => `
              <div draggable="true" data-skill-id="${item.id}"
                class="skill-chip cursor-pointer px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border-2 border-slate-200 dark:border-slate-700 text-xs sm:text-sm font-bold shadow-sm ${
                  state.selectedSkillId === item.id ? 'selected' : ''
                } ${item.status === 'wrong' ? 'state-wrong' : ''}">
                ${item.name}
                ${item.status === 'wrong' && state.revealHints ? `<span class="block text-[11px] font-bold text-amber-700 dark:text-amber-300 mt-1">← ${UNITS.find(u => u.id === item.unitId)?.code}</span>` : ''}
              </div>
            `).join('') : `<span class="text-xs text-slate-400 font-medium">كل المهارات موزّعة في القوائم! اضغط "تحقق من الإجابات".</span>`}
          </div>
        </div>

        <!-- القوائم (شبكة 2×2 للـ 4 وحدات، أو 3 للـ 6 وحدات) -->
        <div class="grid grid-cols-1 md:grid-cols-2 ${state.sortUnits.length === 6 ? 'xl:grid-cols-3' : ''} gap-4">
          ${state.sortUnits.map(unit => {
            const placed = state.sortItems.filter(i => {
              if (i.placedIn !== unit.id) return false;
              if (state.hideMastered && i.status === 'mastered') return false;
              return true;
            });
            return `
              <div data-drop-unit="${unit.id}"
                class="drop-zone cursor-pointer rounded-2xl border-2 p-4 min-h-[170px] flex flex-col gap-3 transition ${UNIT_COLOR_CLASSES[unit.color]}">
                <div class="flex items-center justify-between gap-2">
                  <div class="flex items-center gap-2">
                    <span class="px-2.5 py-1 rounded-lg text-xs font-extrabold ${UNIT_BADGE_CLASSES[unit.color]}">${unit.code}</span>
                    <span class="font-display font-extrabold text-sm sm:text-base">${unit.name}</span>
                  </div>
                  <span class="text-xs font-bold text-slate-500 dark:text-slate-400">${placed.length}</span>
                </div>
                <div class="flex flex-wrap gap-2 content-start flex-1">
                  ${placed.map(item => {
                    const locked = item.status === 'correct' || item.status === 'mastered';
                    const isWrong = item.status === 'wrong';
                    const hintUnit = UNITS.find(u => u.id === item.unitId);
                    return `
                      <div ${locked ? '' : 'draggable="true"'} data-skill-id="${item.id}"
                        class="skill-chip px-3 py-2 rounded-xl border-2 text-xs sm:text-sm font-bold shadow-sm ${
                          locked ? 'state-correct opacity-75 cursor-default'
                          : isWrong ? 'state-wrong cursor-pointer'
                          : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-700 cursor-pointer'
                        } ${state.selectedSkillId === item.id ? 'selected' : ''}">
                        <span>${locked ? '✓ ' : isWrong ? '✗ ' : ''}${item.name}</span>
                        ${isWrong && state.revealHints ? `<span class="block text-[11px] text-amber-700 dark:text-amber-300 mt-0.5">الصحيح: ${hintUnit.code} (${hintUnit.name})</span>` : ''}
                      </div>
                    `;
                  }).join('')}
                </div>
              </div>
            `;
          }).join('')}
        </div>
      `;

      // ربط أزرار الإعدادات
      container.querySelectorAll('[data-sort-group]').forEach(btn => {
        btn.addEventListener('click', () => { state.sortGroup = btn.dataset.sortGroup; initSortMode(); });
      });
      container.querySelectorAll('[data-sort-size]').forEach(btn => {
        btn.addEventListener('click', () => { state.sortSize = btn.dataset.sortSize; initSortMode(); });
      });
      const chkHide = document.getElementById('chk-hide-mastered');
      if (chkHide) chkHide.addEventListener('change', (e) => { state.hideMastered = e.target.checked; render(); });

      // ربط النقر واللمس والسحب والإفلات على المهارات
      container.querySelectorAll('[data-skill-id]').forEach(el => {
        const id = el.dataset.skillId;
        const item = state.sortItems.find(i => i.id === id);
        if (!item || item.status === 'correct' || item.status === 'mastered') return;

        el.addEventListener('click', (e) => {
          e.stopPropagation();
          playTone('click');
          if (state.selectedSkillId === id) {
            if (item.placedIn !== null) item.placedIn = null;
            state.selectedSkillId = null;
          } else {
            state.selectedSkillId = id;
          }
          render();
        });

        el.addEventListener('dragstart', (e) => {
          e.dataTransfer.setData('text/plain', id);
          el.classList.add('opacity-50');
        });
        el.addEventListener('dragend', () => el.classList.remove('opacity-50'));
      });

      // ربط مناطق الإفلات والنقر على القوائم
      container.querySelectorAll('[data-drop-unit]').forEach(zone => {
        const unitId = zone.dataset.dropUnit;
        zone.addEventListener('dragover', (e) => { e.preventDefault(); zone.classList.add('drag-over'); });
        zone.addEventListener('dragleave', () => zone.classList.remove('drag-over'));
        zone.addEventListener('drop', (e) => {
          e.preventDefault();
          zone.classList.remove('drag-over');
          const id = e.dataTransfer.getData('text/plain');
          const item = state.sortItems.find(i => i.id === id);
          if (!item || item.status === 'correct' || item.status === 'mastered') return;
          item.placedIn = unitId === 'bank' ? null : unitId;
          if (!state.checked) item.status = 'idle';
          playTone('click');
          render();
        });

        zone.addEventListener('click', () => {
          if (!state.selectedSkillId) return;
          const item = state.sortItems.find(i => i.id === state.selectedSkillId);
          if (!item || item.status === 'correct' || item.status === 'mastered') return;
          item.placedIn = unitId === 'bank' ? null : unitId;
          if (!state.checked) item.status = 'idle';
          state.selectedSkillId = null;
          playTone('click');
          render();
        });
      });
    }

    /* ---------------- 2) وضع توصيل الأهداف (خطوط SVG حية + تفصيل CoRT 1) ---------------- */
    function renderMatch(container) {
      const subBtns = [
        { id: 'unit-goals', label: 'أ) أهداف الوحدات الست' },
        { id: 'unit-thinking', label: 'ب) نوع التفكير بكل وحدة' },
        { id: 'cort1-goals', label: 'ج) أهداف مهارات CoRT 1' },
        { id: 'cort1-details', label: 'د) تفصيل مهارات CoRT 1 (4 قوائم)' },
      ];

      let inner = '';
      if (state.matchSub === 'cort1-details') {
        const bank = state.detailItems.filter(i => i.placedIn === null && i.status !== 'mastered');
        inner = `
          <div id="detail-bank" data-detail-drop="bank" class="drop-zone bg-white dark:bg-slate-900 rounded-2xl border-2 border-dashed border-slate-300 dark:border-slate-700 p-4 min-h-[90px] shadow-sm">
            <h3 class="font-display font-extrabold text-sm mb-2">🗂️ العناصر (${bank.length} متبقية) — اسحبها أو انقر لتحديدها ثم انقر القائمة:</h3>
            <div class="flex flex-wrap gap-2">
              ${bank.map(it => `
                <div draggable="true" data-detail-id="${it.id}" class="skill-chip cursor-pointer px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border-2 border-slate-200 dark:border-slate-700 text-xs sm:text-sm font-bold ${
                  state.selectedDetailId === it.id ? 'selected' : ''
                } ${it.status === 'wrong' ? 'state-wrong' : ''}">${it.text}</div>
              `).join('')}
            </div>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            ${CORT1_DETAILS.map((cat, idx) => {
              const colors = ['blue', 'emerald', 'purple', 'amber'];
              const c = colors[idx % 4];
              const placed = state.detailItems.filter(i => i.placedIn === cat.id);
              return `
                <div data-detail-drop="${cat.id}" class="drop-zone cursor-pointer rounded-2xl border-2 p-4 min-h-[150px] flex flex-col gap-2.5 ${UNIT_COLOR_CLASSES[c]}">
                  <div class="flex items-center justify-between">
                    <span class="font-display font-extrabold text-sm sm:text-base">${cat.title}</span>
                    <span class="px-2 py-0.5 rounded-lg text-xs font-bold ${UNIT_BADGE_CLASSES[c]}">${placed.length}</span>
                  </div>
                  <div class="flex flex-col gap-2">
                    ${placed.map(it => {
                      const locked = it.status === 'correct' || it.status === 'mastered';
                      const isWrong = it.status === 'wrong';
                      const correctCat = CORT1_DETAILS.find(x => x.id === it.catId);
                      return `
                        <div data-detail-id="${it.id}" class="skill-chip px-3 py-2 rounded-xl border-2 text-xs sm:text-sm font-bold ${
                          locked ? 'state-correct opacity-75 cursor-default'
                          : isWrong ? 'state-wrong cursor-pointer'
                          : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-700 cursor-pointer'
                        }">
                          ${locked ? '✓ ' : isWrong ? '✗ ' : ''}${it.text}
                          ${isWrong && state.revealHints ? `<span class="block text-[11px] text-amber-700 dark:text-amber-300 mt-0.5">الصحيح: ${correctCat.title}</span>` : ''}
                        </div>
                      `;
                    }).join('')}
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        `;
      } else {
        const activePairs = state.matchPairs.filter(p => p.status !== 'mastered');
        const rightItems = state.matchRightOrder.filter(r => activePairs.some(p => p.id === r.id));
        inner = `
          <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-3 sm:p-4 shadow-sm">
            ${state.matchSub === 'unit-thinking' ? `<p class="text-xs font-bold text-purple-700 dark:text-purple-300 mb-3 bg-purple-50 dark:bg-purple-950/40 p-2.5 rounded-xl border border-purple-200 dark:border-purple-800">⚠️ تنويه: CoRT 3 و CoRT 5 تتشاركان "التفكير الناقد"، لكن CoRT 3 تجمعه مع (الموجه بالأسئلة) و CoRT 5 مع (الشامل).</p>` : ''}
            <p class="text-xs text-slate-500 dark:text-slate-400 mb-3">
              انقر على بطاقة من <strong>اليمين</strong> ثم انقر على مطابقتها في <strong>اليسار</strong> لرسم خط توصيل حي. النقر على بطاقة متصلة يلغي ربطها.
            </p>
            <div id="match-stage" class="relative grid grid-cols-2 gap-6 sm:gap-14 items-start">
              <svg id="match-svg" class="absolute inset-0 w-full h-full pointer-events-none z-0"></svg>
              <div class="space-y-2.5 z-10">
                ${activePairs.map((p, idx) => {
                  const connectedRightId = state.matchConnections[p.id];
                  const color = connectedRightId ? LINE_COLORS[idx % LINE_COLORS.length] : null;
                  const badgeNum = connectedRightId ? (activePairs.findIndex(x => x.id === p.id) + 1) : '';
                  const isCorrect = p.status === 'correct';
                  const isWrong = p.status === 'wrong';
                  return `
                    <button type="button" data-left-id="${p.id}"
                      class="match-card w-full text-right p-3 rounded-xl border-2 text-xs sm:text-sm font-bold shadow-sm flex items-center justify-between gap-2 ${
                        isCorrect ? 'state-correct opacity-80'
                        : isWrong ? 'state-wrong'
                        : state.selectedLeftId === p.id ? 'selected-match bg-blue-50 dark:bg-blue-950/40 border-blue-500'
                        : 'bg-white dark:bg-slate-800 border-slate-200 dark:border-slate-700 hover:border-blue-400'
                      }">
                      <span>${isCorrect ? '✓ ' : isWrong ? '✗ ' : ''}${p.left}</span>
                      ${badgeNum ? `<span class="shrink-0 w-6 h-6 rounded-full text-white text-xs font-extrabold flex items-center justify-center" style="background:${color}">${badgeNum}</span>` : ''}
                    </button>
                    ${isWrong && state.revealHints ? `<div class="text-[11px] font-bold text-amber-700 dark:text-amber-300 px-1">← ${p.right}</div>` : ''}
                  `;
                }).join('')}
              </div>
              <div class="space-y-2.5 z-10">
                ${rightItems.map(r => {
                  const connectedLeftId = Object.keys(state.matchConnections).find(k => state.matchConnections[k] === r.id);
                  const pairIdx = connectedLeftId ? activePairs.findIndex(x => x.id === connectedLeftId) : -1;
                  const color = pairIdx >= 0 ? LINE_COLORS[pairIdx % LINE_COLORS.length] : null;
                  const badgeNum = pairIdx >= 0 ? (pairIdx + 1) : '';
                  const leftObj = connectedLeftId ? activePairs.find(x => x.id === connectedLeftId) : null;
                  const isCorrect = leftObj && leftObj.status === 'correct';
                  const isWrong = leftObj && leftObj.status === 'wrong';
                  return `
                    <button type="button" data-right-id="${r.id}"
                      class="match-card w-full text-right p-3 rounded-xl border-2 text-xs sm:text-sm font-medium leading-snug shadow-sm flex items-center justify-between gap-2 ${
                        isCorrect ? 'state-correct opacity-80'
                        : isWrong ? 'state-wrong'
                        : 'bg-white dark:bg-slate-800 border-slate-200 dark:border-slate-700 hover:border-blue-400'
                      }">
                      ${badgeNum ? `<span class="shrink-0 w-6 h-6 rounded-full text-white text-xs font-extrabold flex items-center justify-center" style="background:${color}">${badgeNum}</span>` : ''}
                      <span class="flex-1">${r.text}</span>
                    </button>
                  `;
                }).join('')}
              </div>
            </div>
          </div>
        `;
      }

      container.innerHTML = `
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-3.5 sm:p-4 space-y-3 shadow-sm">
          <div class="flex flex-wrap gap-2">
            ${subBtns.map(b => `
              <button data-match-sub="${b.id}" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-bold border transition ${
                state.matchSub === b.id
                  ? 'bg-blue-600 text-white border-blue-600'
                  : 'bg-slate-50 dark:bg-slate-800 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-700'
              }">${b.label}</button>
            `).join('')}
          </div>
          ${state.matchSub === 'cort1-goals' ? `
            <div class="flex flex-wrap items-center gap-2">
              <span class="text-xs font-extrabold text-slate-500">اختر الدفعة:</span>
              ${[
                { id: '1', label: 'دفعة 1 (أول 5 مهارات)' },
                { id: '2', label: 'دفعة 2 (آخر 5 مهارات)' },
                { id: 'all', label: 'الكل (10 مهارات)' },
              ].map(b => `
                <button data-cort1-batch="${b.id}" class="px-3 py-1 rounded-lg text-xs font-bold border ${
                  state.matchCort1Batch === b.id ? 'bg-indigo-600 text-white border-indigo-600' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'
                }">${b.label}</button>
              `).join('')}
            </div>
          ` : ''}
        </div>
        ${inner}
      `;

      container.querySelectorAll('[data-match-sub]').forEach(btn => {
        btn.addEventListener('click', () => { state.matchSub = btn.dataset.matchSub; initMatchMode(); });
      });
      container.querySelectorAll('[data-cort1-batch]').forEach(btn => {
        btn.addEventListener('click', () => { state.matchCort1Batch = btn.dataset.cort1Batch; initMatchMode(); });
      });

      if (state.matchSub === 'cort1-details') {
        container.querySelectorAll('[data-detail-id]').forEach(el => {
          const id = el.dataset.detailId;
          const item = state.detailItems.find(i => i.id === id);
          if (!item || item.status === 'correct' || item.status === 'mastered') return;
          el.addEventListener('click', (e) => {
            e.stopPropagation();
            playTone('click');
            state.selectedDetailId = state.selectedDetailId === id ? null : id;
            render();
          });
          el.addEventListener('dragstart', (e) => e.dataTransfer.setData('text/plain', id));
        });
        container.querySelectorAll('[data-detail-drop]').forEach(zone => {
          const catId = zone.dataset.detailDrop;
          zone.addEventListener('dragover', (e) => { e.preventDefault(); zone.classList.add('drag-over'); });
          zone.addEventListener('dragleave', () => zone.classList.remove('drag-over'));
          zone.addEventListener('drop', (e) => {
            e.preventDefault(); zone.classList.remove('drag-over');
            const id = e.dataTransfer.getData('text/plain');
            const item = state.detailItems.find(i => i.id === id);
            if (!item || item.status === 'correct' || item.status === 'mastered') return;
            item.placedIn = catId === 'bank' ? null : catId;
            if (!state.checked) item.status = 'idle';
            playTone('click'); render();
          });
          zone.addEventListener('click', () => {
            if (!state.selectedDetailId) return;
            const item = state.detailItems.find(i => i.id === state.selectedDetailId);
            if (!item || item.status === 'correct' || item.status === 'mastered') return;
            item.placedIn = catId === 'bank' ? null : catId;
            if (!state.checked) item.status = 'idle';
            state.selectedDetailId = null;
            playTone('click'); render();
          });
        });
      } else {
        container.querySelectorAll('[data-left-id]').forEach(btn => {
          const id = btn.dataset.leftId;
          const pair = state.matchPairs.find(p => p.id === id);
          if (!pair || pair.status === 'correct') return;
          btn.addEventListener('click', () => {
            playTone('click');
            if (state.selectedLeftId === id) state.selectedLeftId = null;
            else if (state.matchConnections[id]) { delete state.matchConnections[id]; state.selectedLeftId = id; }
            else state.selectedLeftId = id;
            render();
          });
        });
        container.querySelectorAll('[data-right-id]').forEach(btn => {
          const rid = btn.dataset.rightId;
          btn.addEventListener('click', () => {
            if (!state.selectedLeftId) return;
            const leftPair = state.matchPairs.find(p => p.id === state.selectedLeftId);
            if (!leftPair || leftPair.status === 'correct') return;
            // إزالة أي ربط سابق لنفس اليسار
            Object.keys(state.matchConnections).forEach(k => {
              if (state.matchConnections[k] === rid) delete state.matchConnections[k];
            });
            state.matchConnections[state.selectedLeftId] = rid;
            state.selectedLeftId = null;
            playTone('click');
            render();
          });
        });
        requestAnimationFrame(drawMatchLines);
      }
    }

    function drawMatchLines() {
      const stage = document.getElementById('match-stage');
      const svg = document.getElementById('match-svg');
      if (!stage || !svg) return;
      const stageRect = stage.getBoundingClientRect();
      const activePairs = state.matchPairs.filter(p => p.status !== 'mastered');
      let paths = '';
      activePairs.forEach((p, idx) => {
        const rid = state.matchConnections[p.id];
        if (!rid) return;
        const leftEl = stage.querySelector(`[data-left-id="${p.id}"]`);
        const rightEl = stage.querySelector(`[data-right-id="${rid}"]`);
        if (!leftEl || !rightEl) return;
        const lr = leftEl.getBoundingClientRect();
        const rr = rightEl.getBoundingClientRect();
        const x1 = lr.left - stageRect.left;
        const y1 = lr.top + lr.height / 2 - stageRect.top;
        const x2 = rr.right - stageRect.left;
        const y2 = rr.top + rr.height / 2 - stageRect.top;
        const color = p.status === 'correct' ? '#10b981' : p.status === 'wrong' ? '#ef4444' : LINE_COLORS[idx % LINE_COLORS.length];
        const cx = (x1 + x2) / 2;
        paths += `<path d="M ${x1} ${y1} C ${cx} ${y1}, ${cx} ${y2}, ${x2} ${y2}" stroke="${color}" stroke-width="3" fill="none" stroke-linecap="round" opacity="0.85" />`;
      });
      svg.innerHTML = paths;
    }
    window.addEventListener('resize', () => { if (state.mode === 'match' && state.matchSub !== 'cort1-details') drawMatchLines(); });

    /* ---------------- 3) وضع اختيار من متعدد (MCQ) ---------------- */
    function renderMcq(container) {
      const active = state.mcqItems.filter(q => q.status !== 'mastered');
      container.innerHTML = `
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-3.5 sm:p-4 flex flex-wrap items-center justify-between gap-2 shadow-sm">
          <div class="flex items-center gap-2">
            <span class="text-xs font-extrabold text-slate-500">عدد الأسئلة:</span>
            <button data-mcq-count="10" class="px-3 py-1.5 rounded-xl text-xs font-bold border ${state.mcqCount === '10' ? 'bg-blue-600 text-white border-blue-600' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'}">10 أسئلة عشوائية</button>
            <button data-mcq-count="all" class="px-3 py-1.5 rounded-xl text-xs font-bold border ${state.mcqCount === 'all' ? 'bg-blue-600 text-white border-blue-600' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'}">كل الأسئلة (${MCQ_BANK.length})</button>
          </div>
          <label class="flex items-center gap-2 text-xs font-bold cursor-pointer">
            <input id="chk-mcq-strict" type="checkbox" ${state.mcqStrict ? 'checked' : ''} class="w-4 h-4 accent-blue-600">
            <span>إخفاء الشرح قبل تصحيح الخطأ (حفظ صارم)</span>
          </label>
        </div>
        <div class="space-y-3">
          ${active.map((q, idx) => `
            <div class="bg-white dark:bg-slate-900 rounded-2xl border-2 p-4 shadow-sm ${
              q.status === 'correct' ? 'border-emerald-400 dark:border-emerald-600' : q.status === 'wrong' ? 'border-rose-400 dark:border-rose-600' : 'border-slate-200 dark:border-slate-800'
            }">
              <p class="font-bold text-sm sm:text-base mb-3">${idx + 1}. ${q.q}</p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                ${q.opts.map((opt, oi) => {
                  const isChosen = q.chosen === oi;
                  let cls = 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700 hover:border-blue-400';
                  if (isChosen && q.status === 'idle') cls = 'bg-blue-50 dark:bg-blue-950/50 border-blue-500 text-blue-800 dark:text-blue-200';
                  if (isChosen && q.status === 'correct') cls = 'state-correct';
                  if (isChosen && q.status === 'wrong') cls = 'state-wrong';
                  return `<button type="button" data-mcq-id="${q.id}" data-opt="${oi}" ${q.status === 'correct' ? 'disabled' : ''} class="text-right px-3.5 py-2.5 rounded-xl border-2 text-xs sm:text-sm font-bold transition ${cls}">${opt}</button>`;
                }).join('')}
              </div>
              ${(q.status === 'correct' || (q.status === 'wrong' && (!state.mcqStrict || state.revealHints))) ? `
                <div class="mt-2.5 text-xs font-bold text-slate-600 dark:text-slate-300 bg-slate-100 dark:bg-slate-800 p-2.5 rounded-xl">
                  💡 ${q.exp}
                </div>
              ` : ''}
            </div>
          `).join('')}
        </div>
      `;

      container.querySelectorAll('[data-mcq-count]').forEach(btn => {
        btn.addEventListener('click', () => { state.mcqCount = btn.dataset.mcqCount; initMcqMode(); });
      });
      document.getElementById('chk-mcq-strict').addEventListener('change', (e) => { state.mcqStrict = e.target.checked; render(); });
      container.querySelectorAll('[data-mcq-id]').forEach(btn => {
        btn.addEventListener('click', () => {
          const q = state.mcqItems.find(x => x.id === btn.dataset.mcqId);
          if (!q || q.status === 'correct') return;
          q.chosen = Number(btn.dataset.opt);
          playTone('click');
          render();
        });
      });
    }

    /* ---------------- 4) وضع صح وخطأ (True / False) ---------------- */
    function renderTf(container) {
      const active = state.tfItems.filter(t => t.status !== 'mastered');
      container.innerHTML = `
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-3.5 sm:p-4 flex flex-wrap items-center gap-2 shadow-sm">
          <span class="text-xs font-extrabold text-slate-500">عدد العبارات:</span>
          <button data-tf-count="10" class="px-3 py-1.5 rounded-xl text-xs font-bold border ${state.tfCount === '10' ? 'bg-blue-600 text-white border-blue-600' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'}">10 عبارات عشوائية</button>
          <button data-tf-count="all" class="px-3 py-1.5 rounded-xl text-xs font-bold border ${state.tfCount === 'all' ? 'bg-blue-600 text-white border-blue-600' : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'}">كل العبارات (${TF_BANK.length})</button>
        </div>
        <div class="space-y-3">
          ${active.map((t, idx) => `
            <div class="bg-white dark:bg-slate-900 rounded-2xl border-2 p-4 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-3 ${
              t.status === 'correct' ? 'border-emerald-400 dark:border-emerald-600' : t.status === 'wrong' ? 'border-rose-400 dark:border-rose-600' : 'border-slate-200 dark:border-slate-800'
            }">
              <div class="flex-1">
                <p class="font-bold text-sm sm:text-base">${idx + 1}. ${t.s}</p>
                ${(t.status === 'correct' || (t.status === 'wrong' && state.revealHints)) ? `
                  <p class="mt-2 text-xs font-bold text-slate-600 dark:text-slate-300 bg-slate-100 dark:bg-slate-800 p-2 rounded-lg">💡 ${t.exp}</p>
                ` : ''}
              </div>
              <div class="flex gap-2 shrink-0">
                <button type="button" data-tf-id="${t.id}" data-val="true" ${t.status === 'correct' ? 'disabled' : ''}
                  class="px-5 py-2.5 rounded-xl border-2 text-sm font-extrabold transition ${
                    t.chosen === true
                      ? (t.status === 'correct' ? 'state-correct' : t.status === 'wrong' ? 'state-wrong' : 'bg-blue-600 text-white border-blue-600')
                      : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'
                  }">صح ✓</button>
                <button type="button" data-tf-id="${t.id}" data-val="false" ${t.status === 'correct' ? 'disabled' : ''}
                  class="px-5 py-2.5 rounded-xl border-2 text-sm font-extrabold transition ${
                    t.chosen === false
                      ? (t.status === 'correct' ? 'state-correct' : t.status === 'wrong' ? 'state-wrong' : 'bg-blue-600 text-white border-blue-600')
                      : 'bg-slate-50 dark:bg-slate-800 border-slate-200 dark:border-slate-700'
                  }">خطأ ✗</button>
              </div>
            </div>
          `).join('')}
        </div>
      `;

      container.querySelectorAll('[data-tf-count]').forEach(btn => {
        btn.addEventListener('click', () => { state.tfCount = btn.dataset.tfCount; initTfMode(); });
      });
      container.querySelectorAll('[data-tf-id]').forEach(btn => {
        btn.addEventListener('click', () => {
          const t = state.tfItems.find(x => x.id === btn.dataset.tfId);
          if (!t || t.status === 'correct') return;
          t.chosen = btn.dataset.val === 'true';
          playTone('click');
          render();
        });
      });
    }

    /* =====================================================================
       7. محتوى الملخص السريع + ربط الأحداث الرئيسية
       ===================================================================== */
    function buildSummaryModal() {
      const el = document.getElementById('summary-content');
      el.innerHTML = `
        <div class="bg-blue-50 dark:bg-blue-950/40 border border-blue-200 dark:border-blue-800 rounded-2xl p-4 space-y-1.5">
          <h3 class="font-display font-extrabold text-blue-800 dark:text-blue-300">بطاقة تعريف برنامج الكورت (CoRT)</h3>
          <p><strong>الاختصار:</strong> Cognitive Research Trust (مؤسسة البحث المعرفي).</p>
          <p><strong>المبتكر:</strong> إدوارد دي بونو — لتحسين التفكير الإبداعي والنقدي.</p>
          <p><strong>التقسيم:</strong> 6 وحدات × 10 مهارات = 60 مهارة (كل وحدة في كتاب مستقل + دليل المعلم).</p>
          <p><strong>قاعدة الترتيب:</strong> يُفضّل تدريس <strong>CoRT 1</strong> في البداية، ويمكن تغيير ترتيب الوحدات الأخرى.</p>
        </div>
        <div>
          <h3 class="font-display font-extrabold text-base mb-2">الوحدات الست وأهدافها ونوع التفكير</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            ${UNITS.map(u => `
              <div class="rounded-xl border border-slate-200 dark:border-slate-700 p-3 bg-slate-50 dark:bg-slate-800/50">
                <div class="font-extrabold text-blue-600 dark:text-blue-400">${u.code} — ${u.name}</div>
                <div class="text-xs mt-1">${u.goal}</div>
                <div class="text-xs font-bold text-emerald-700 dark:text-emerald-400 mt-1">التفكير: ${u.thinkingType}</div>
              </div>
            `).join('')}
          </div>
        </div>
        <div>
          <h3 class="font-display font-extrabold text-base mb-2">مهارات CoRT 1 العشر</h3>
          <div class="space-y-1.5">
            ${CORT1_GOALS.map(g => `
              <div class="rounded-xl border border-slate-200 dark:border-slate-700 p-2.5">
                <strong class="text-indigo-600 dark:text-indigo-400">${g.skill}:</strong> ${g.target}
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    document.addEventListener('DOMContentLoaded', () => {
      // تهيئة الوضع الداكن / الفاتح
      const savedTheme = localStorage.getItem('cort_theme');
      if (savedTheme === 'dark') document.documentElement.classList.add('dark');
      const btnTheme = document.getElementById('btn-toggle-theme');
      btnTheme.textContent = document.documentElement.classList.contains('dark') ? '☀️' : '🌙';
      btnTheme.addEventListener('click', () => {
        document.documentElement.classList.toggle('dark');
        const isDark = document.documentElement.classList.contains('dark');
        localStorage.setItem('cort_theme', isDark ? 'dark' : 'light');
        btnTheme.textContent = isDark ? '☀️' : '🌙';
      });

      // زر الصوت
      const btnSound = document.getElementById('btn-toggle-sound');
      btnSound.textContent = soundEnabled ? '🔊' : '🔇';
      btnSound.addEventListener('click', () => {
        soundEnabled = !soundEnabled;
        localStorage.setItem('cort_sound', JSON.stringify(soundEnabled));
        btnSound.textContent = soundEnabled ? '🔊' : '🔇';
        showToast(soundEnabled ? 'تم تشغيل الصوت' : 'تم كتم الصوت');
      });

      // التبديل بين الأوضاع
      document.querySelectorAll('.mode-tab').forEach(btn => {
        btn.addEventListener('click', () => switchMode(btn.dataset.mode));
      });

      // أزرار الشريط السفلي
      document.getElementById('btn-check').addEventListener('click', checkCurrentAnswers);
      document.getElementById('btn-retry-wrong').addEventListener('click', retryWrongOnly);
      document.getElementById('btn-hint').addEventListener('click', () => {
        state.revealHints = !state.revealHints;
        render();
      });
      document.getElementById('btn-restart-all').addEventListener('click', () => {
        playTone('click');
        switchMode(state.mode);
      });

      // أزرار نافذة الاحتفال
      document.getElementById('celeb-btn-replay').addEventListener('click', () => {
        document.getElementById('celebration-modal').classList.add('hidden');
        switchMode(state.mode);
      });
      document.getElementById('celeb-btn-other').addEventListener('click', () => {
        document.getElementById('celebration-modal').classList.add('hidden');
        if (state.mode === 'sort') {
          state.sortGroup = state.sortGroup === '1-4' ? '2-5' : state.sortGroup === '2-5' ? '3-6' : 'random';
          initSortMode();
        } else if (state.mode === 'match') {
          const order = ['unit-goals', 'unit-thinking', 'cort1-goals', 'cort1-details'];
          state.matchSub = order[(order.indexOf(state.matchSub) + 1) % order.length];
          initMatchMode();
        } else switchMode(state.mode);
      });
      document.getElementById('celeb-btn-next').addEventListener('click', () => {
        document.getElementById('celebration-modal').classList.add('hidden');
        const modes = ['sort', 'match', 'mcq', 'tf'];
        switchMode(modes[(modes.indexOf(state.mode) + 1) % modes.length]);
      });

      // الملخص السريع
      buildSummaryModal();
      document.getElementById('btn-open-summary').addEventListener('click', () => {
        document.getElementById('summary-modal').classList.remove('hidden');
      });
      document.getElementById('btn-close-summary').addEventListener('click', () => {
        document.getElementById('summary-modal').classList.add('hidden');
      });

      // التشغيل الافتراضي على وضع فرز المهارات (4 قوائم)
      initSortMode();
    });
  </script>
</body>
</html>

