<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>원소 기호 스냅 (1~111번)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Pretendard', 'Inter', '-apple-system', 'BlinkMacSystemFont', 'system-ui', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    .perspective-1000 {
      perspective: 1200px;
    }
    .preserve-3d {
      transform-style: preserve-3d;
    }
    .backface-hidden {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .rotate-y-180 {
      transform: rotateY(180deg);
    }
    .flashcard-inner {
      transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .flashcard-inner.is-flipped {
      transform: rotateY(180deg);
    }
    .no-transition {
      transition: none !important;
    }
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .toast-enter {
      animation: fadeSlideUp 0.25s ease-out forwards;
    }
    /* 스크롤바 스타일 */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    /* 원소 결합 캔버스 토큰 */
    .combine-token {
      position: absolute;
      transform: translate(-50%, -50%);
      touch-action: none;
      user-select: none;
      cursor: grab;
      transition: box-shadow 0.15s ease, border-color 0.15s ease;
    }
    .combine-token:active,
    .combine-token.is-dragging {
      cursor: grabbing;
      z-index: 20;
    }
    .combine-token.is-merge-target {
      border-color: rgb(16 185 129) !important;
      box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.25);
    }
  </style>
</head>
<body class="min-h-screen bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-200 selection:bg-indigo-500 selection:text-white">

  <!-- ===================== 상단 헤더 ===================== -->
  <header class="sticky top-0 z-30 backdrop-blur-md bg-white/85 dark:bg-slate-900/85 border-b border-slate-200/80 dark:border-slate-800/80">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <!-- 로고 & 제목 -->
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 to-violet-600 text-white flex items-center justify-center font-black text-base shadow-sm shadow-indigo-500/30 shrink-0">
          El
        </div>
        <div class="truncate">
          <h1 class="text-sm sm:text-base font-extrabold tracking-tight truncate">원소 기호 스냅</h1>
          <p class="text-[11px] text-slate-500 dark:text-slate-400 hidden sm:block">1번 수소(H) ~ 111번 뢴트게늄(Rg) 암기장</p>
        </div>
      </div>

      <!-- 우측 액션 버튼 -->
      <div class="flex items-center gap-2 shrink-0">
        <!-- 뷰 전환 탭 -->
        <div class="flex items-center p-1 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200/60 dark:border-slate-700/60">
          <button id="tabStudyBtn" type="button"
            class="px-3 py-1.5 rounded-lg text-xs font-bold transition bg-white dark:bg-slate-900 text-indigo-600 dark:text-indigo-400 shadow-sm">
            학습 모드
          </button>
          <button id="tabListBtn" type="button"
            class="px-3 py-1.5 rounded-lg text-xs font-bold transition text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200">
            카드 목록
          </button>
          <button id="tabCombineBtn" type="button"
            class="px-3 py-1.5 rounded-lg text-xs font-bold transition text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200">
            원소 결합
          </button>
        </div>

        <!-- 카드 추가 버튼 -->
        <button id="openAddModalBtn" type="button"
          class="px-3 py-1.5 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm shadow-indigo-500/20 transition flex items-center gap-1">
          <span>＋</span>
          <span class="hidden sm:inline">카드 추가</span>
        </button>

        <!-- 테마 토글 -->
        <button id="themeToggleBtn" type="button" aria-label="테마 전환"
          class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700/70 hover:bg-slate-200/70 dark:hover:bg-slate-700 flex items-center justify-center text-base transition">
          <span id="themeIcon">🌙</span>
        </button>

        <!-- 초기화 버튼 -->
        <button id="resetAllBtn" type="button" aria-label="초기화"
          class="w-9 h-9 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700/70 hover:bg-rose-50 dark:hover:bg-rose-950/40 hover:text-rose-600 flex items-center justify-center text-sm transition">
          ↺
        </button>
      </div>
    </div>
  </header>

  <!-- ===================== 메인 컨테이너 ===================== -->
  <main class="max-w-5xl mx-auto px-4 sm:px-6 py-6 space-y-6">
    <!-- 학습 진행도 & 통계 -->
    <section class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-3xl p-4 sm:p-5 shadow-sm space-y-3">
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-center">
        <div class="rounded-2xl bg-slate-50 dark:bg-slate-800/60 p-3">
          <p class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">전체 원소</p>
          <p id="statTotal" class="text-xl font-black text-slate-900 dark:text-white mt-0.5">0</p>
        </div>
        <div class="rounded-2xl bg-emerald-50/80 dark:bg-emerald-950/30 p-3">
          <p class="text-[11px] font-semibold text-emerald-600 dark:text-emerald-400">외웠음</p>
          <p id="statKnown" class="text-xl font-black text-emerald-600 dark:text-emerald-400 mt-0.5">0</p>
        </div>
        <div class="rounded-2xl bg-amber-50/80 dark:bg-amber-950/30 p-3">
          <p class="text-[11px] font-semibold text-amber-600 dark:text-amber-400">다시 보기</p>
          <p id="statReview" class="text-xl font-black text-amber-600 dark:text-amber-400 mt-0.5">0</p>
        </div>
        <div class="rounded-2xl bg-indigo-50/80 dark:bg-indigo-950/30 p-3">
          <p class="text-[11px] font-semibold text-indigo-600 dark:text-indigo-400">달성률</p>
          <p id="statPercent" class="text-xl font-black text-indigo-600 dark:text-indigo-400 mt-0.5">0%</p>
        </div>
      </div>
      <div class="w-full h-2.5 bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
        <div id="progressBar" class="h-full bg-gradient-to-r from-indigo-500 to-emerald-500 rounded-full transition-all duration-300" style="width: 0%;"></div>
      </div>
    </section>

    <!-- 공통 필터 바 -->
    <section class="space-y-3">
      <div class="flex flex-wrap items-center justify-between gap-2.5">
        <div class="flex flex-wrap items-center gap-2">
          <!-- 즐겨찾기만 보기 칩 -->
          <button id="favFilterBtn" type="button"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold border transition flex items-center gap-1.5 border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-amber-50 dark:hover:bg-amber-950/30">
            <span id="favFilterStar" class="text-sm leading-none">☆</span>
            <span>즐겨찾기만</span>
            <span id="favCountBadge" class="px-1.5 py-0.5 rounded-full bg-slate-200 dark:bg-slate-700 text-[11px]">0</span>
          </button>

          <!-- 범위 선택 버튼 -->
          <button id="rangeFilterBtn" type="button"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold border transition flex items-center gap-1.5 border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-indigo-50 dark:hover:bg-indigo-950/30">
            <span>📏</span>
            <span id="rangeFilterLabel">범위</span>
          </button>

          <!-- 모르는 카드만 보기 토글 -->
          <label class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl text-xs font-semibold border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 cursor-pointer select-none">
            <input id="onlyUnknownToggle" type="checkbox" class="rounded text-indigo-600 focus:ring-indigo-500" />
            <span class="text-slate-600 dark:text-slate-300">모르는 카드만</span>
          </label>
        </div>

        <button id="shuffleBtn" type="button"
          class="px-3 py-1.5 rounded-xl text-xs font-semibold border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-300 transition flex items-center gap-1.5">
          <span>🔀</span>
          <span>카드 섞기</span>
        </button>
      </div>

      <!-- 분류 필터 칩 목록 -->
      <div id="categoryFilterBar" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1"></div>
    </section>

    <!-- ===================== 학습 모드 뷰 ===================== -->
    <section id="studyView" class="space-y-5">

      <!-- 학습 시작 대기 화면 -->
      <div id="studyStartScreen" class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-3xl p-8 sm:p-12 text-center shadow-sm space-y-6">
        <div class="w-16 h-16 mx-auto rounded-2xl bg-indigo-100 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 flex items-center justify-center text-3xl">
          🧪
        </div>
        <div class="space-y-2">
          <h2 class="text-xl sm:text-2xl font-extrabold tracking-tight">학습을 시작할 준비가 되었나요?</h2>
          <p class="text-sm text-slate-500 dark:text-slate-400">
            현재 조건: <strong id="startFilterSummary" class="text-indigo-600 dark:text-indigo-400">전체</strong>
          </p>
        </div>
        <div class="flex items-center justify-center gap-6 py-4 px-6 rounded-2xl bg-slate-50 dark:bg-slate-800/60 max-w-sm mx-auto">
          <div>
            <p class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">대상 카드</p>
            <p id="startTotalCount" class="text-2xl font-black text-slate-900 dark:text-white">0</p>
          </div>
          <div class="w-px h-8 bg-slate-200 dark:bg-slate-700"></div>
          <div>
            <p class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">외운 카드</p>
            <p id="startKnownCount" class="text-2xl font-black text-emerald-600 dark:text-emerald-400">0</p>
          </div>
        </div>
        <div>
          <button id="startStudyBtn" type="button"
            class="px-8 py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 active:scale-[0.98] text-white font-extrabold text-base shadow-lg shadow-indigo-500/25 transition">
            시작하기 →
          </button>
        </div>
      </div>

      <!-- 실제 학습 화면 -->
      <div id="studyActiveContent" class="hidden space-y-5">
        <!-- 카드 상단 보조 바 -->
        <div class="flex items-center justify-between">
          <button id="backToStartBtn" type="button"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold text-slate-500 hover:text-slate-800 dark:text-slate-400 dark:hover:text-slate-200 hover:bg-slate-200/60 dark:hover:bg-slate-800 transition">
            ← 대기 화면으로
          </button>
          <span id="studyCounter" class="text-xs font-bold text-slate-500 dark:text-slate-400">0 / 0</span>
        </div>

        <!-- 3D 플래시카드 영역 -->
        <div id="flashcardScene" class="perspective-1000 w-full max-w-xl mx-auto h-80 sm:h-96 cursor-pointer select-none">
          <div id="flashcardInner" class="flashcard-inner relative w-full h-full preserve-3d">
            <!-- 앞면 -->
            <div class="absolute inset-0 backface-hidden rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-xl shadow-slate-200/50 dark:shadow-black/40 p-6 flex flex-col justify-between">
              <div class="flex items-start justify-between">
                <div class="flex items-center gap-2">
                  <span id="frontNumber" class="text-sm font-black px-2.5 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">1</span>
                  <span id="frontCategory" class="text-[11px] font-bold px-2.5 py-1 rounded-full">비금속</span>
                </div>
                <div class="flex items-center gap-2">
                  <span id="frontStatusBadge" class="hidden text-[11px] font-bold px-2 py-0.5 rounded-full"></span>
                  <button id="frontFavBtn" type="button" aria-label="즐겨찾기"
                    class="w-9 h-9 rounded-xl hover:bg-amber-50 dark:hover:bg-amber-950/40 flex items-center justify-center text-xl transition">
                    ☆
                  </button>
                </div>
              </div>

              <div class="text-center my-auto space-y-2">
                <div id="frontSymbol" class="text-7xl sm:text-8xl font-black tracking-tight text-slate-900 dark:text-white">H</div>
                <p class="text-xs text-slate-400 dark:text-slate-500">카드를 클릭하거나 Space 키를 눌러 뒷면 보기</p>
              </div>

              <div class="h-6"></div>
            </div>

            <!-- 뒷면 -->
            <div class="absolute inset-0 backface-hidden rotate-y-180 rounded-3xl bg-gradient-to-br from-indigo-600 via-indigo-700 to-violet-700 text-white shadow-xl shadow-indigo-500/25 p-6 flex flex-col justify-between overflow-y-auto">
              <div class="flex items-start justify-between gap-2">
                <div>
                  <div class="flex items-baseline gap-2">
                    <span id="backNameKo" class="text-2xl sm:text-3xl font-black">수소</span>
                    <span id="backNameEn" class="text-sm font-semibold text-indigo-200">Hydrogen</span>
                  </div>
                  <p id="backMeta" class="text-xs text-indigo-200 mt-0.5">원자번호 1 · 원자량 1.008</p>
                </div>
                <button id="backFavBtn" type="button" aria-label="즐겨찾기"
                  class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-xl transition shrink-0">
                  ☆
                </button>
              </div>

              <div class="space-y-3 my-4 text-xs sm:text-sm">
                <div class="bg-white/10 rounded-2xl p-3">
                  <p class="text-[11px] font-bold text-indigo-200 mb-0.5">이름 유래 / 뜻</p>
                  <p id="backOrigin" class="font-medium leading-relaxed"></p>
                </div>
                <div class="bg-white/10 rounded-2xl p-3">
                  <p class="text-[11px] font-bold text-indigo-200 mb-0.5">주요 성질</p>
                  <p id="backProperties" class="font-medium leading-relaxed"></p>
                </div>
                <div class="bg-white/10 rounded-2xl p-3">
                  <p class="text-[11px] font-bold text-indigo-200 mb-0.5">주요 활용</p>
                  <p id="backUses" class="font-medium leading-relaxed"></p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 카드 수정/삭제 보조 버튼 -->
        <div id="cardActionRow" class="max-w-xl mx-auto flex items-center justify-end gap-2">
          <button id="editCurrentBtn" type="button"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold text-slate-600 dark:text-slate-300 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            ✏️ 수정
          </button>
          <button id="deleteCurrentBtn" type="button"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold text-rose-600 dark:text-rose-400 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:bg-rose-50 dark:hover:bg-rose-950/30 transition">
            🗑️ 삭제
          </button>
        </div>

        <!-- 외웠음 / 다시 보기 버튼 -->
        <div id="statusButtons" class="max-w-xl mx-auto grid grid-cols-2 gap-3">
          <button id="markReviewBtn" type="button"
            class="py-3.5 rounded-2xl font-bold text-sm bg-rose-100 hover:bg-rose-200 text-rose-800 dark:bg-rose-900/40 dark:hover:bg-rose-900/60 dark:text-rose-300 opacity-65 transition active:scale-[0.98]">
            🤔 나중에 다시 보기
          </button>
          <button id="markKnownBtn" type="button"
            class="py-3.5 rounded-2xl font-bold text-sm bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm shadow-emerald-500/20 opacity-65 transition active:scale-[0.98]">
            ✅ 외웠음
          </button>
        </div>

        <!-- 이전 / 뒤집기 / 다음 버튼 -->
        <div id="navControls" class="max-w-xl mx-auto flex items-center justify-between gap-3">
          <button id="prevBtn" type="button"
            class="flex-1 py-2.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 opacity-65 transition">
            ← 이전
          </button>
          <button id="flipBtn" type="button"
            class="flex-1 py-2.5 rounded-xl text-xs font-bold bg-indigo-50 dark:bg-indigo-950/50 text-indigo-700 dark:text-indigo-300 border border-indigo-200/70 dark:border-indigo-800/70 hover:bg-indigo-100 dark:hover:bg-indigo-900/60 opacity-65 transition">
            🔄 뒤집기
          </button>
          <button id="nextBtn" type="button"
            class="flex-1 py-2.5 rounded-xl text-xs font-bold bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 opacity-65 transition">
            다음 →
          </button>
        </div>

        <!-- 단축키 안내 -->
        <p class="text-center text-[11px] text-slate-400 dark:text-slate-500">
          단축키: <kbd class="px-1.5 py-0.5 rounded bg-slate-200 dark:bg-slate-800 font-mono">Space</kbd> 뒤집기 ·
          <kbd class="px-1.5 py-0.5 rounded bg-slate-200 dark:bg-slate-800 font-mono">←</kbd>/<kbd class="px-1.5 py-0.5 rounded bg-slate-200 dark:bg-slate-800 font-mono">→</kbd> 이동 ·
          <kbd class="px-1.5 py-0.5 rounded bg-slate-200 dark:bg-slate-800 font-mono">S</kbd> 즐겨찾기
        </p>
      </div>

      <!-- 빈 상태 화면 (학습 모드) -->
      <div id="studyEmptyState" class="hidden bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-10 text-center space-y-4">
        <div class="text-4xl">🔍</div>
        <div class="space-y-1">
          <h3 class="text-base font-bold">조건에 맞는 카드가 없습니다</h3>
          <p class="text-xs text-slate-500 dark:text-slate-400">분류, 범위 또는 즐겨찾기 필터를 조정해 보세요.</p>
        </div>
        <button id="showAllFromStudyBtn" type="button"
          class="px-5 py-2.5 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-700 text-white transition">
          전체 카드 보기
        </button>
      </div>
    </section>

    <!-- ===================== 카드 목록 뷰 ===================== -->
    <section id="listView" class="hidden space-y-4">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="relative flex-1 max-w-md">
          <span class="absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm">🔍</span>
          <input id="searchInput" type="text" placeholder="번호, 기호, 이름, 성질, 활용 검색..."
            class="w-full pl-10 pr-9 py-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          <button id="clearSearchBtn" type="button"
            class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 w-6 h-6 rounded-lg text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 text-xs">
            ✕
          </button>
        </div>
        <p id="listResultCount" class="text-xs font-semibold text-slate-500 dark:text-slate-400">총 0개</p>
      </div>

      <div id="cardGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5"></div>

      <div id="listEmptyState" class="hidden bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl p-10 text-center space-y-2">
        <div class="text-3xl">📭</div>
        <p class="text-sm font-bold">검색 결과가 없습니다</p>
        <p class="text-xs text-slate-500 dark:text-slate-400">다른 검색어나 필터 조건을 사용해 보세요.</p>
      </div>
    </section>

    <!-- ===================== 원소 결합 뷰 ===================== -->
    <section id="combineView" class="hidden space-y-6">
      <div class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-3xl p-5 sm:p-8 shadow-sm space-y-6">
        <div class="text-center space-y-1">
          <h2 class="text-lg sm:text-xl font-extrabold tracking-tight">⚛️ 원소 결합 연구소</h2>
          <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400">원소를 클릭하거나 끌어 캔버스에 만든 뒤, 마우스로 드래그해 서로 겹치면 결합됩니다.</p>
        </div>

        <!-- 자유 배치 & 드래그 결합 캔버스 -->
        <div class="max-w-3xl mx-auto space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
            <span id="combineCanvasHint" class="text-slate-500 dark:text-slate-400 font-medium">
              캔버스 위 원자: <strong id="canvasTokenCount" class="text-indigo-600 dark:text-indigo-400">0</strong>개 · 두 원자를 가까이 드래그해 보세요
            </span>
            <div class="flex items-center gap-2">
              <button id="clearCanvasTokensBtn" type="button"
                class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 transition">
                캔버스 비우기
              </button>
            </div>
          </div>

          <div id="combineCanvas"
            class="relative h-72 sm:h-80 rounded-3xl border-2 border-dashed border-indigo-300/90 dark:border-indigo-700/80 bg-[radial-gradient(circle_at_1px_1px,rgba(99,102,241,0.18)_1px,transparent_0)] [background-size:20px_20px] bg-indigo-50/40 dark:bg-slate-950/60 overflow-hidden transition">
            <div id="combineCanvasEmpty" class="absolute inset-0 flex flex-col items-center justify-center text-center p-6 pointer-events-none select-none">
              <span class="text-3xl mb-1.5 opacity-80">🧲</span>
              <p class="text-sm font-bold text-slate-600 dark:text-slate-300">여기에 원자를 생성해 보세요</p>
              <p class="text-xs text-slate-400 dark:text-slate-500 mt-0.5">아래 팔레트에서 클릭하거나 드래그해서 놓은 뒤, 원자끼리 끌어다 붙이면 결합합니다.</p>
            </div>
          </div>
        </div>

        <!-- 호환용 숨김 슬롯 참조 유지 (기존 결합 이력 재실행 지원) -->
        <div class="hidden" aria-hidden="true">
          <button id="combineSlotA" type="button"><span id="slotASymbol">?</span><span id="slotAName"></span></button>
          <button id="combineSlotB" type="button"><span id="slotBSymbol">?</span><span id="slotBName"></span></button>
          <button id="runCombineBtn" type="button"></button>
          <button id="clearCombineBtn" type="button"></button>
          <span id="activeSlotLabel"></span>
        </div>

        <!-- 결합 결과 카드 -->
        <div id="combineResultBox" class="hidden max-w-xl mx-auto rounded-3xl bg-gradient-to-br from-indigo-600 via-violet-600 to-fuchsia-600 text-white p-6 shadow-xl space-y-4">
          <div class="flex items-start justify-between gap-3">
            <div>
              <p class="text-[11px] font-bold text-indigo-100">새로운 결합 원자 생성!</p>
              <div class="flex items-baseline gap-2.5 mt-1">
                <span id="resultSymbol" class="text-4xl font-black tracking-tight">?</span>
                <span id="resultName" class="text-xl font-extrabold">새 원소</span>
              </div>
              <p id="resultMeta" class="text-xs text-indigo-100 mt-1"></p>
            </div>
            <span id="resultNumberBadge" class="px-3 py-1 rounded-xl bg-white/20 text-sm font-black">0</span>
          </div>
          <div class="bg-white/15 rounded-2xl p-3.5 text-xs leading-relaxed space-y-1">
            <p class="font-bold text-indigo-100">예상 성질 및 구성</p>
            <p id="resultProperties"></p>
          </div>
          <div class="flex justify-end">
            <button id="saveCombinedCardBtn" type="button"
              class="px-4 py-2 rounded-xl text-xs font-extrabold bg-white text-indigo-700 hover:bg-indigo-50 transition shadow-sm">
              ＋ 내 메모리 카드에 추가
            </button>
          </div>
        </div>

        <!-- 최근 결합 기록 -->
        <div id="combineHistoryWrap" class="hidden max-w-xl mx-auto pt-2 space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-bold text-slate-500 dark:text-slate-400">최근 결합 기록</span>
            <button id="clearCombineHistoryBtn" type="button" class="text-[11px] font-semibold text-slate-400 hover:text-rose-500 transition">기록 지우기</button>
          </div>
          <div id="combineHistoryList" class="flex flex-wrap gap-1.5"></div>
        </div>
      </div>

      <!-- 원소 선택 팔레트 (1~111번) -->
      <div class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-3xl p-4 sm:p-6 shadow-sm space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
          <p class="text-xs font-bold text-slate-600 dark:text-slate-300">
            원소 팔레트 <span class="text-slate-400 font-normal ml-1">(클릭해 생성하거나 캔버스로 드래그)</span>
          </p>
          <input id="combineSearchInput" type="text" placeholder="번호, 기호, 이름 검색..."
            class="w-full sm:w-56 px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
        </div>
        <div id="combinePaletteGrid" class="grid grid-cols-4 sm:grid-cols-6 md:grid-cols-8 lg:grid-cols-10 gap-2 max-h-80 overflow-y-auto pr-1"></div>
      </div>
    </section>
  </main>

  <!-- ===================== 카드 추가/수정 모달 ===================== -->
  <div id="cardModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
    <div class="w-full max-w-lg max-h-[90vh] overflow-y-auto bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl shadow-2xl">
      <div class="sticky top-0 px-6 py-4 bg-white dark:bg-slate-900 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
        <h2 id="cardModalTitle" class="text-base font-bold">새 카드 추가</h2>
        <button id="closeCardModalBtn" type="button" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 transition">✕</button>
      </div>
      <form id="cardForm" class="p-6 space-y-4">
        <input id="editingCardId" type="hidden" />
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="inputNumber" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">원자 번호 *</label>
            <input id="inputNumber" type="number" min="1" required placeholder="예: 1"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          </div>
          <div>
            <label for="inputSymbol" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">원소 기호 *</label>
            <input id="inputSymbol" type="text" required maxlength="5" placeholder="예: H"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="inputNameKo" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">한글 이름 *</label>
            <input id="inputNameKo" type="text" required placeholder="예: 수소"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          </div>
          <div>
            <label for="inputNameEn" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">영문 이름</label>
            <input id="inputNameEn" type="text" placeholder="예: Hydrogen"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="inputCategory" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">분류 *</label>
            <select id="inputCategory" required
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40">
              <option value="비금속">비금속</option>
              <option value="알칼리금속">알칼리금속</option>
              <option value="알칼리토금속">알칼리토금속</option>
              <option value="전이금속">전이금속</option>
              <option value="란타넘족">란타넘족</option>
              <option value="악티늄족">악티늄족</option>
              <option value="준금속">준금속</option>
              <option value="할로젠">할로젠</option>
              <option value="비활성기체">비활성기체</option>
              <option value="기타금속">기타금속</option>
            </select>
          </div>
          <div>
            <label for="inputMass" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">원자량</label>
            <input id="inputMass" type="text" placeholder="예: 1.008"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          </div>
        </div>

        <div>
          <label for="inputOrigin" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">이름 유래 / 뜻</label>
          <input id="inputOrigin" type="text" placeholder="예: 그리스어 hydro(물) + genes(생성)"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
        </div>

        <div>
          <label for="inputProperties" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">주요 성질 *</label>
          <textarea id="inputProperties" rows="2" required placeholder="예: 가장 가벼운 기체, 무색·무취, 가연성이 매우 높음."
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40"></textarea>
        </div>

        <div>
          <label for="inputUses" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">주요 활용</label>
          <input id="inputUses" type="text" placeholder="예: 연료전지, 로켓 연료, 암모니아 합성"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
        </div>

        <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-100 dark:border-slate-800">
          <button id="cancelCardModalBtn" type="button"
            class="px-4 py-2.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
            취소
          </button>
          <button type="submit"
            class="px-5 py-2.5 rounded-xl text-xs font-semibold bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm shadow-indigo-500/20 transition">
            저장하기
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ===================== 확인 모달 ===================== -->
  <div id="confirmModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
    <div class="w-full max-w-sm bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl shadow-2xl p-6 space-y-4">
      <div class="space-y-1.5">
        <h3 id="confirmTitle" class="text-base font-bold">확인</h3>
        <p id="confirmMessage" class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed"></p>
      </div>
      <div class="flex items-center justify-end gap-2">
        <button id="confirmCancelBtn" type="button"
          class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
          취소
        </button>
        <button id="confirmOkBtn" type="button"
          class="px-4 py-2 rounded-xl text-xs font-semibold bg-rose-600 hover:bg-rose-700 text-white transition">
          확인
        </button>
      </div>
    </div>
  </div>

  <!-- ===================== 범위 설정 모달 ===================== -->
  <div id="rangeModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
    <div class="w-full max-w-sm bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-3xl shadow-2xl overflow-hidden">
      <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
        <h2 class="text-base font-bold">학습 범위 설정 (원자 번호)</h2>
        <button id="closeRangeModalBtn" type="button" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 hover:text-slate-700 dark:hover:text-slate-200 transition">✕</button>
      </div>
      <div class="p-6 space-y-4">
        <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2">
          <div>
            <label for="rangeMinInput" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">시작 번호</label>
            <input id="rangeMinInput" type="number" min="1" placeholder="1"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm text-center font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          </div>
          <span class="pt-5 text-slate-400 font-bold">~</span>
          <div>
            <label for="rangeMaxInput" class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">끝 번호</label>
            <input id="rangeMaxInput" type="number" min="1" placeholder="111"
              class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm text-center font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500/40" />
          </div>
        </div>

        <div class="space-y-1.5">
          <span class="block text-[11px] font-semibold text-slate-500 dark:text-slate-400">빠른 선택</span>
          <div class="flex flex-wrap gap-1.5">
            <button type="button" data-preset="1-20" class="range-preset-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-indigo-100 dark:hover:bg-indigo-900/40 text-slate-700 dark:text-slate-300 transition">1~20</button>
            <button type="button" data-preset="21-50" class="range-preset-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-indigo-100 dark:hover:bg-indigo-900/40 text-slate-700 dark:text-slate-300 transition">21~50</button>
            <button type="button" data-preset="51-86" class="range-preset-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-indigo-100 dark:hover:bg-indigo-900/40 text-slate-700 dark:text-slate-300 transition">51~86</button>
            <button type="button" data-preset="87-111" class="range-preset-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 dark:bg-slate-800 hover:bg-indigo-100 dark:hover:bg-indigo-900/40 text-slate-700 dark:text-slate-300 transition">87~111</button>
          </div>
        </div>

        <div class="flex items-center justify-between gap-2 pt-2 border-t border-slate-100 dark:border-slate-800">
          <button id="clearRangeBtn" type="button"
            class="px-3.5 py-2.5 rounded-xl text-xs font-semibold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            범위 해제
          </button>
          <div class="flex items-center gap-2">
            <button id="cancelRangeBtn" type="button"
              class="px-4 py-2.5 rounded-xl text-xs font-semibold bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
              취소
            </button>
            <button id="applyRangeBtn" type="button"
              class="px-5 py-2.5 rounded-xl text-xs font-semibold bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm shadow-indigo-500/20 transition">
              적용하기
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- 토스트 알림 컨테이너 -->
  <div id="toastContainer" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[60] flex flex-col gap-2 pointer-events-none"></div>

  <script>
    // 분류 목록 및 스타일
    const CATEGORIES = ['전체', '비금속', '알칼리금속', '알칼리토금속', '전이금속', '란타넘족', '악티늄족', '준금속', '할로젠', '비활성기체', '기타금속'];

    const CATEGORY_STYLES = {
      '비금속': 'bg-sky-100 text-sky-700 dark:bg-sky-900/40 dark:text-sky-300',
      '알칼리금속': 'bg-rose-100 text-rose-700 dark:bg-rose-900/40 dark:text-rose-300',
      '알칼리토금속': 'bg-orange-100 text-orange-700 dark:bg-orange-900/40 dark:text-orange-300',
      '전이금속': 'bg-indigo-100 text-indigo-700 dark:bg-indigo-900/40 dark:text-indigo-300',
      '란타넘족': 'bg-fuchsia-100 text-fuchsia-700 dark:bg-fuchsia-900/40 dark:text-fuchsia-300',
      '악티늄족': 'bg-purple-100 text-purple-700 dark:bg-purple-900/40 dark:text-purple-300',
      '준금속': 'bg-violet-100 text-violet-700 dark:bg-violet-900/40 dark:text-violet-300',
      '할로젠': 'bg-lime-100 text-lime-700 dark:bg-lime-900/40 dark:text-lime-300',
      '비활성기체': 'bg-teal-100 text-teal-700 dark:bg-teal-900/40 dark:text-teal-300',
      '기타금속': 'bg-amber-100 text-amber-700 dark:bg-amber-900/40 dark:text-amber-300',
    };

    // 기본 원소 데이터 (1~111번, H~Rg)
    const DEFAULT_ELEMENTS = [
      { id: 'el-1', number: 1, symbol: 'H', nameKo: '수소', nameEn: 'Hydrogen', category: '비금속', mass: '1.008', origin: '그리스어 hydro(물) + genes(생성)', properties: '가장 가벼운 기체. 무색·무취이며 가연성이 높음.', uses: '연료전지, 로켓 연료, 암모니아 합성' },
      { id: 'el-2', number: 2, symbol: 'He', nameKo: '헬륨', nameEn: 'Helium', category: '비활성기체', mass: '4.0026', origin: '그리스어 helios(태양)에서 유래', properties: '반응하지 않는 가벼운 기체. 불에 타지 않아 안전.', uses: '풍선·비행선, MRI 초전도 자석 냉각' },
      { id: 'el-3', number: 3, symbol: 'Li', nameKo: '리튬', nameEn: 'Lithium', category: '알칼리금속', mass: '6.94', origin: '그리스어 lithos(돌)에서 유래', properties: '가장 가벼운 금속. 물과 반응해 수소 기체 발생.', uses: '스마트폰·전기차 배터리, 정신과 약물' },
      { id: 'el-4', number: 4, symbol: 'Be', nameKo: '베릴륨', nameEn: 'Beryllium', category: '알칼리토금속', mass: '9.0122', origin: '광물 베릴(beryl)에서 유래', properties: '가볍고 단단하며 열전도성이 뛰어남.', uses: '항공우주 합금, X선 창' },
      { id: 'el-5', number: 5, symbol: 'B', nameKo: '붕소', nameEn: 'Boron', category: '준금속', mass: '10.81', origin: '아랍어 buraq(붕사)에서 유래', properties: '매우 단단하며 금속과 비금속의 중간 성질.', uses: '내열 유리(파이렉스), 반도체 도핑' },
      { id: 'el-6', number: 6, symbol: 'C', nameKo: '탄소', nameEn: 'Carbon', category: '비금속', mass: '12.011', origin: '라틴어 carbo(숯)에서 유래', properties: '흑연·다이아몬드 등 다양한 동소체 형성.', uses: '모든 유기물의 뼈대, 연필심, 탄소섬유' },
      { id: 'el-7', number: 7, symbol: 'N', nameKo: '질소', nameEn: 'Nitrogen', category: '비금속', mass: '14.007', origin: '초석(nitron)을 만드는 것', properties: '공기의 약 78%를 차지. 상온에서 매우 안정.', uses: '비료, 식품 포장 충전재, 액체질소' },
      { id: 'el-8', number: 8, symbol: 'O', nameKo: '산소', nameEn: 'Oxygen', category: '비금속', mass: '15.999', origin: '그리스어 oxys(신맛) + genes(생성)', properties: '공기의 약 21%를 차지. 연소와 호흡에 필수.', uses: '호흡, 의료용 산소, 제철 공정' },
      { id: 'el-9', number: 9, symbol: 'F', nameKo: '플루오린', nameEn: 'Fluorine', category: '할로젠', mass: '18.998', origin: '라틴어 fluere(흐르다)에서 유래', properties: '전기음성도가 가장 크고 반응성이 매우 강함.', uses: '치약 충치 예방, 테플론 코팅' },
      { id: 'el-10', number: 10, symbol: 'Ne', nameKo: '네온', nameEn: 'Neon', category: '비활성기체', mass: '20.180', origin: '그리스어 neos(새로운)에서 유래', properties: '무색·무취의 비활성 기체. 방전 시 주황빛.', uses: '네온사인, 고압 지시등' },
      { id: 'el-11', number: 11, symbol: 'Na', nameKo: '나트륨', nameEn: 'Sodium', category: '알칼리금속', mass: '22.990', origin: '라틴어 natrium에서 유래', properties: '칼로 잘릴 만큼 무르고 물과 격렬히 반응.', uses: '소금(NaCl), 가로등, 신경 신호 전달' },
      { id: 'el-12', number: 12, symbol: 'Mg', nameKo: '마그네슘', nameEn: 'Magnesium', category: '알칼리토금속', mass: '24.305', origin: '그리스 지역명 Magnesia에서 유래', properties: '가볍고 연소 시 눈부신 백색광을 냄.', uses: '경량 합금, 엽록소 중심 원자, 영양제' },
      { id: 'el-13', number: 13, symbol: 'Al', nameKo: '알루미늄', nameEn: 'Aluminum', category: '기타금속', mass: '26.982', origin: '라틴어 alumen(백반)에서 유래', properties: '가볍고 공기 중에서 산화피막을 형성해 잘 안 녹음.', uses: '음료 캔, 항공기 기체, 쿠킹 호일' },
      { id: 'el-14', number: 14, symbol: 'Si', nameKo: '규소', nameEn: 'Silicon', category: '준금속', mass: '28.085', origin: '라틴어 silex(부싯돌)에서 유래', properties: '지각에서 산소 다음으로 풍부. 대표적 반도체.', uses: '컴퓨터 칩, 태양전지, 유리, 실리콘' },
      { id: 'el-15', number: 15, symbol: 'P', nameKo: '인', nameEn: 'Phosphorus', category: '비금속', mass: '30.974', origin: '그리스어 phosphoros(빛을 운반)', properties: '백린·적린 등 동소체가 있으며 반응성이 큼.', uses: 'DNA·ATP 구성, 성냥, 비료' },
      { id: 'el-16', number: 16, symbol: 'S', nameKo: '황', nameEn: 'Sulfur', category: '비금속', mass: '32.06', origin: '산스크리트어 sulvere에서 유래', properties: '노란색 고체 결정. 특유의 냄새를 가짐.', uses: '황산 제조, 고무 가황, 화약' },
      { id: 'el-17', number: 17, symbol: 'Cl', nameKo: '염소', nameEn: 'Chlorine', category: '할로젠', mass: '35.45', origin: '그리스어 chloros(황록색)에서 유래', properties: '황록색의 자극적 기체로 살균력이 강함.', uses: '수돗물·수영장 소독, 소금, PVC' },
      { id: 'el-18', number: 18, symbol: 'Ar', nameKo: '아르곤', nameEn: 'Argon', category: '비활성기체', mass: '39.948', origin: '그리스어 argos(게으른·비활성)', properties: '공기 중 약 0.93% 존재. 거의 반응하지 않음.', uses: '용접 보호 기체, 이중창 충전재, 백열등' },
      { id: 'el-19', number: 19, symbol: 'K', nameKo: '칼륨', nameEn: 'Potassium', category: '알칼리금속', mass: '39.098', origin: '라틴어 kalium(재의 알칼리)에서 유래', properties: '물과 격렬히 반응하며 불꽃색은 보라색.', uses: '비료, 바나나 등 전해질, 신경 기능' },
      { id: 'el-20', number: 20, symbol: 'Ca', nameKo: '칼슘', nameEn: 'Calcium', category: '알칼리토금속', mass: '40.078', origin: '라틴어 calx(석회)에서 유래', properties: '은백색 금속으로 불꽃색은 주황빨강.', uses: '뼈와 치아, 시멘트, 석회석' },
      { id: 'el-21', number: 21, symbol: 'Sc', nameKo: '스칸듐', nameEn: 'Scandium', category: '전이금속', mass: '44.956', origin: '스칸디나비아(Scandinavia)에서 유래', properties: '상온 고체. 가볍고 녹는점이 높은 은백색 금속.', uses: '항공기 알루미늄 합금, 고급 자전거 프레임' },
      { id: 'el-22', number: 22, symbol: 'Ti', nameKo: '타이타늄', nameEn: 'Titanium', category: '전이금속', mass: '47.867', origin: '그리스 신화의 티탄(Titan)에서 유래', properties: '상온 고체. 가볍고 매우 강하며 녹이 잘 슬지 않음.', uses: '인공관절·임플란트, 항공기 엔진, 안경테' },
      { id: 'el-23', number: 23, symbol: 'V', nameKo: '바나듐', nameEn: 'Vanadium', category: '전이금속', mass: '50.942', origin: '북유럽 미의 여신 바나디스(Vanadis)', properties: '상온 고체. 산화 상태에 따라 다양한 색의 화합물 형성.', uses: '고강도 공구강 합금, 바나듐 레독스 전지' },
      { id: 'el-24', number: 24, symbol: 'Cr', nameKo: '크로뮴', nameEn: 'Chromium', category: '전이금속', mass: '51.996', origin: '그리스어 chroma(색)에서 유래', properties: '상온 고체. 매우 단단하고 부식에 강하며 광택이 뛰어남.', uses: '스테인리스강, 자동차 크롬 도금' },
      { id: 'el-25', number: 25, symbol: 'Mn', nameKo: '망가니즈', nameEn: 'Manganese', category: '전이금속', mass: '54.938', origin: '그리스 지명 Magnesia에서 유래', properties: '상온 고체. 단단하지만 잘 부서지는 회백색 금속.', uses: '제강 탈산제, 건전지, 철도 레일 합금' },
      { id: 'el-26', number: 26, symbol: 'Fe', nameKo: '철', nameEn: 'Iron', category: '전이금속', mass: '55.845', origin: '라틴어 ferrum에서 유래', properties: '상온 고체. 자성을 띠며 인류가 가장 많이 쓰는 금속.', uses: '건축·교량 강철, 자동차 차체, 헤모글로빈' },
      { id: 'el-27', number: 27, symbol: 'Co', nameKo: '코발트', nameEn: 'Cobalt', category: '전이금속', mass: '58.933', origin: '독일어 kobold(도깨비)에서 유래', properties: '상온 고체. 강한 자성을 띠며 파란색 안료에 쓰임.', uses: '리튬이온 배터리 양극재, 초합금, 코발트 블루' },
      { id: 'el-28', number: 28, symbol: 'Ni', nameKo: '니켈', nameEn: 'Nickel', category: '전이금속', mass: '58.693', origin: '독일어 kupfernickel에서 유래', properties: '상온 고체. 은백색 광택, 부식에 강하고 자성 보유.', uses: '동전, 스테인리스강, 전기차 배터리' },
      { id: 'el-29', number: 29, symbol: 'Cu', nameKo: '구리', nameEn: 'Copper', category: '전이금속', mass: '63.546', origin: '키프로스섬(Cyprus)에서 유래', properties: '상온 고체. 붉은빛 금속으로 전기·열전도성이 우수.', uses: '전선, 전자회로, 청동·황동 합금' },
      { id: 'el-30', number: 30, symbol: 'Zn', nameKo: '아연', nameEn: 'Zinc', category: '전이금속', mass: '65.38', origin: '독일어 Zink에서 유래', properties: '상온 고체. 청백색 금속으로 철의 녹 방지에 효과적.', uses: '함석(철 도금), 건전지, 영양제' },
      { id: 'el-31', number: 31, symbol: 'Ga', nameKo: '갈륨', nameEn: 'Gallium', category: '기타금속', mass: '69.723', origin: '프랑스의 옛 이름 Gallia에서 유래', properties: '상온 고체. 녹는점이 29.8°C로 손바닥 위에서 녹음.', uses: 'LED, 스마트폰 RF 반도체(GaN)' },
      { id: 'el-32', number: 32, symbol: 'Ge', nameKo: '저마늄', nameEn: 'Germanium', category: '준금속', mass: '72.630', origin: '독일(Germania)에서 유래', properties: '상온 고체. 회백색 광택의 준금속으로 반도체 성질.', uses: '광섬유, 적외선 광학 렌즈, 트랜지스터' },
      { id: 'el-33', number: 33, symbol: 'As', nameKo: '비소', nameEn: 'Arsenic', category: '준금속', mass: '74.922', origin: '그리스어 arsenikon에서 유래', properties: '상온 고체. 독성이 강한 회색 준금속.', uses: '화합물 반도체(GaAs), 과거 목재 방부제' },
      { id: 'el-34', number: 34, symbol: 'Se', nameKo: '셀레늄', nameEn: 'Selenium', category: '비금속', mass: '78.971', origin: '그리스어 selene(달)에서 유래', properties: '상온 고체. 빛을 받으면 전기전도도가 커지는 광전도성.', uses: '복사기 감광 드럼, 유리 탈색제, 항산화 영양소' },
      { id: 'el-35', number: 35, symbol: 'Br', nameKo: '브로민', nameEn: 'Bromine', category: '할로젠', mass: '79.904', origin: '그리스어 bromos(악취)에서 유래', properties: '상온 액체. 비금속 중 유일한 적갈색 휘발성 액체.', uses: '난연제, 수영장 살균제, 사진 필름' },
      { id: 'el-36', number: 36, symbol: 'Kr', nameKo: '크립톤', nameEn: 'Krypton', category: '비활성기체', mass: '83.798', origin: '그리스어 kryptos(숨겨진)에서 유래', properties: '상온 기체. 무색·무취의 비활성 기체.', uses: '고속 카메라 플래시, 절연 이중창' },
      { id: 'el-37', number: 37, symbol: 'Rb', nameKo: '루비듐', nameEn: 'Rubidium', category: '알칼리금속', mass: '85.468', origin: '라틴어 rubidus(진한 빨강)에서 유래', properties: '상온 고체. 매우 무르고 물과 폭발적으로 반응.', uses: '원자시계, GPS 위성 동기화 장치' },
      { id: 'el-38', number: 38, symbol: 'Sr', nameKo: '스트론튬', nameEn: 'Strontium', category: '알칼리토금속', mass: '87.62', origin: '스코틀랜드 마을 Strontian에서 유래', properties: '상온 고체. 불꽃 반응 시 선명한 붉은색을 냄.', uses: '불꽃놀이 적색, 신호탄, 페라이트 자석' },
      { id: 'el-39', number: 39, symbol: 'Y', nameKo: '이트륨', nameEn: 'Yttrium', category: '전이금속', mass: '88.906', origin: '스웨덴 마을 위테르뷔(Ytterby)에서 유래', properties: '상온 고체. 은백색 희토류 유사 금속.', uses: 'LED 적색 형광체, 고온 초전도체, 레이저' },
      { id: 'el-40', number: 40, symbol: 'Zr', nameKo: '지르코늄', nameEn: 'Zirconium', category: '전이금속', mass: '91.224', origin: '광물 지르콘(zircon)에서 유래', properties: '상온 고체. 내식성이 매우 높고 중성자를 잘 흡수하지 않음.', uses: '치과용 지르코니아 보철, 원자로 연료 피복관' },
      { id: 'el-41', number: 41, symbol: 'Nb', nameKo: '나이오븀', nameEn: 'Niobium', category: '전이금속', mass: '92.906', origin: '그리스 신화의 니오베(Niobe)에서 유래', properties: '상온 고체. 극저온에서 초전도성을 띰.', uses: 'MRI 초전도 자석, 로켓 엔진 노즐' },
      { id: 'el-42', number: 42, symbol: 'Mo', nameKo: '몰리브데넘', nameEn: 'Molybdenum', category: '전이금속', mass: '95.95', origin: '그리스어 molybdos(납)에서 유래', properties: '상온 고체. 녹는점이 매우 높고 고온 강도가 우수.', uses: '고강도 합금강, 윤활제, 인체 효소 보조인자' },
      { id: 'el-43', number: 43, symbol: 'Tc', nameKo: '테크네튬', nameEn: 'Technetium', category: '전이금속', mass: '(98)', origin: '그리스어 technetos(인공적인)에서 유래', properties: '상온 고체. 최초의 인공 합성 방사성 원소.', uses: '핵의학 영상 진단(방사성 추적자)' },
      { id: 'el-44', number: 44, symbol: 'Ru', nameKo: '루테늄', nameEn: 'Ruthenium', category: '전이금속', mass: '101.07', origin: '루테니아(러시아의 옛 이름)에서 유래', properties: '상온 고체. 백금족 금속으로 단단하고 잘 변색되지 않음.', uses: '내마모 전기 접점, 화학 촉매' },
      { id: 'el-45', number: 45, symbol: 'Rh', nameKo: '로듐', nameEn: 'Rhodium', category: '전이금속', mass: '102.91', origin: '그리스어 rhodon(장미)에서 유래', properties: '상온 고체. 반사율이 높고 부식에 극히 강한 귀금속.', uses: '자동차 배기가스 촉매, 백금·화이트골드 도금' },
      { id: 'el-46', number: 46, symbol: 'Pd', nameKo: '팔라듐', nameEn: 'Palladium', category: '전이금속', mass: '106.42', origin: '소행성 팔라스(Pallas)에서 유래', properties: '상온 고체. 부피의 수백 배 수소 기체를 흡수하는 성질.', uses: '자동차 촉매 변환기, 수소 정제 막, 치과 합금' },
      { id: 'el-47', number: 47, symbol: 'Ag', nameKo: '은', nameEn: 'Silver', category: '전이금속', mass: '107.87', origin: '라틴어 argentum에서 유래', properties: '상온 고체. 모든 금속 중 전기·열전도율이 가장 높음.', uses: '장신구, 태양전지 전극, 항균 소재' },
      { id: 'el-48', number: 48, symbol: 'Cd', nameKo: '카드뮴', nameEn: 'Cadmium', category: '전이금속', mass: '112.41', origin: '광물 칼라민의 옛 이름 cadmia에서 유래', properties: '상온 고체. 무른 청백색 금속이나 독성이 있음.', uses: '니켈-카드뮴 충전지, 원자로 제어봉' },
      { id: 'el-49', number: 49, symbol: 'In', nameKo: '인듐', nameEn: 'Indium', category: '기타금속', mass: '114.82', origin: '스펙트럼의 남색(indigo) 선에서 유래', properties: '상온 고체. 매우 무르고 유리에 잘 달라붙는 은백색 금속.', uses: '스마트폰 터치스크린(ITO 투명 전극), LCD 디스플레이' },
      { id: 'el-50', number: 50, symbol: 'Sn', nameKo: '주석', nameEn: 'Tin', category: '기타금속', mass: '118.71', origin: '라틴어 stannum에서 유래', properties: '상온 고체. 공기 중에서 잘 산화되지 않고 녹는점이 낮음.', uses: '통조림 캔 도금(양철), 땜납, 청동(구리+주석) 합금' },
      { id: 'el-51', number: 51, symbol: 'Sb', nameKo: '안티모니', nameEn: 'Antimony', category: '준금속', mass: '121.76', origin: '라틴어 stibium에서 유래', properties: '상온 고체. 은백색 광택을 띠며 열과 전기 전도도가 낮음.', uses: '난연제, 배터리 합금, 반도체' },
      { id: 'el-52', number: 52, symbol: 'Te', nameKo: '텔루륨', nameEn: 'Tellurium', category: '준금속', mass: '127.60', origin: '라틴어 tellus(지구)에서 유래', properties: '상온 고체. 은백색 금속 광택을 띠는 희귀 준금속.', uses: '태양전지, 열전소자, 합금 첨가제' },
      { id: 'el-53', number: 53, symbol: 'I', nameKo: '아이오딘', nameEn: 'Iodine', category: '할로젠', mass: '126.90', origin: '그리스어 iodes(보라색)에서 유래', properties: '상온 고체. 가열하면 보라색 기체로 승화함.', uses: '소독약(포비돈 요오드), 갑상선 호르몬' },
      { id: 'el-54', number: 54, symbol: 'Xe', nameKo: '제논', nameEn: 'Xenon', category: '비활성기체', mass: '131.29', origin: '그리스어 xenos(낯선)에서 유래', properties: '상온 기체. 무거운 비활성 기체로 강한 청백색 빛을 냄.', uses: '자동차 헤드램프, 이온 엔진 추진제' },
      { id: 'el-55', number: 55, symbol: 'Cs', nameKo: '세슘', nameEn: 'Cesium', category: '알칼리금속', mass: '132.91', origin: '라틴어 caesius(하늘색)에서 유래', properties: '상온 고체. 녹는점이 약 28.5°C이며 물과 폭발적으로 반응.', uses: '원자시계(초의 기준), 광전자 증배관' },
      { id: 'el-56', number: 56, symbol: 'Ba', nameKo: '바륨', nameEn: 'Barium', category: '알칼리토금속', mass: '137.33', origin: '그리스어 barys(무거운)에서 유래', properties: '상온 고체. 반응성이 크고 불꽃 반응 시 황록색.', uses: '위장 X선 조영제, 불꽃놀이 녹색' },
      { id: 'el-57', number: 57, symbol: 'La', nameKo: '란타넘', nameEn: 'Lanthanum', category: '란타넘족', mass: '138.91', origin: '그리스어 lanthanein(숨어 있다)에서 유래', properties: '상온 고체. 무르고 연성이 있는 은백색 희토류 금속.', uses: '카메라 광학 렌즈, 하이브리드 배터리' },
      { id: 'el-58', number: 58, symbol: 'Ce', nameKo: '세륨', nameEn: 'Cerium', category: '란타넘족', mass: '140.12', origin: '왜소행성 세레스(Ceres)에서 유래', properties: '상온 고체. 희토류 중 가장 풍부하며 공기 중 쉽게 산화.', uses: '유리 연마제, 라이터 부싯돌, 촉매' },
      { id: 'el-59', number: 59, symbol: 'Pr', nameKo: '프라세오디뮴', nameEn: 'Praseodymium', category: '란타넘족', mass: '140.91', origin: '그리스어 prasios didymos(초록 쌍둥이)', properties: '상온 고체. 노란빛 은색 금속으로 고강도 자석에 쓰임.', uses: '항공기 엔진 합금, 용접용 보안경' },
      { id: 'el-60', number: 60, symbol: 'Nd', nameKo: '네오디뮴', nameEn: 'Neodymium', category: '란타넘족', mass: '144.24', origin: '그리스어 neos didymos(새로운 쌍둥이)', properties: '상온 고체. 매우 강한 영구자석을 만드는 데 핵심.', uses: '네오디뮴 자석, 이어폰·스피커, 전기차 모터' },
      { id: 'el-61', number: 61, symbol: 'Pm', nameKo: '프로메튬', nameEn: 'Promethium', category: '란타넘족', mass: '(145)', origin: '그리스 신화의 프로메테우스(Prometheus)', properties: '상온 고체. 란타넘족 중 유일한 방사성 원소.', uses: '원자력 전지, 특수 발광 도료' },
      { id: 'el-62', number: 62, symbol: 'Sm', nameKo: '사마륨', nameEn: 'Samarium', category: '란타넘족', mass: '150.36', origin: '광물 사마스카이트(samarskite)에서 유래', properties: '상온 고체. 고온에서도 자성을 잃지 않는 성질 보유.', uses: '사마륨-코발트 자석, 원자로 제어봉' },
      { id: 'el-63', number: 63, symbol: 'Eu', nameKo: '유로퓸', nameEn: 'Europium', category: '란타넘족', mass: '151.96', origin: '유럽(Europe) 대륙에서 유래', properties: '상온 고체. 희토류 중 가장 반응성이 크며 붉은 형광.', uses: '지폐 위조방지 잉크, LED 적색 형광체' },
      { id: 'el-64', number: 64, symbol: 'Gd', nameKo: '가돌리늄', nameEn: 'Gadolinium', category: '란타넘족', mass: '157.25', origin: '핀란드 화학자 가돌린(Gadolin)에서 유래', properties: '상온 고체. 강한 상자성을 띠며 중성자 흡수율이 높음.', uses: 'MRI 조영제, 원자로 차폐재' },
      { id: 'el-65', number: 65, symbol: 'Tb', nameKo: '터븀', nameEn: 'Terbium', category: '란타넘족', mass: '158.93', origin: '스웨덴 마을 위테르뷔(Ytterby)에서 유래', properties: '상온 고체. 칼로 자를 수 있을 만큼 무른 은백색 금속.', uses: '녹색 형광체, 고체 소자 및 센서' },
      { id: 'el-66', number: 66, symbol: 'Dy', nameKo: '디스프로슘', nameEn: 'Dysprosium', category: '란타넘족', mass: '162.50', origin: '그리스어 dysprositos(얻기 어려운)', properties: '상온 고체. 자화율이 매우 크고 열적 안정성이 우수.', uses: '전기차 모터 자석, 데이터 저장장치' },
      { id: 'el-67', number: 67, symbol: 'Ho', nameKo: '홀뮴', nameEn: 'Holmium', category: '란타넘족', mass: '164.93', origin: '스톡홀름의 라틴어 이름 Holmia에서 유래', properties: '상온 고체. 원소 중 자기 모멘트가 가장 큼.', uses: '의료용 레이저, 고강도 자석 극편' },
      { id: 'el-68', number: 68, symbol: 'Er', nameKo: '어븀', nameEn: 'Erbium', category: '란타넘족', mass: '167.26', origin: '스웨덴 마을 위테르뷔(Ytterby)에서 유래', properties: '상온 고체. 분홍색 화합물을 만들며 광통신에 중요.', uses: '광섬유 신호 증폭기, 피부과 레이저' },
      { id: 'el-69', number: 69, symbol: 'Tm', nameKo: '툴륨', nameEn: 'Thulium', category: '란타넘족', mass: '168.93', origin: '고대 북유럽 지역명 Thule에서 유래', properties: '상온 고체. 희토류 중 가장 희귀한 편인 은회색 금속.', uses: '휴대용 X선 기기, 수술용 레이저' },
      { id: 'el-70', number: 70, symbol: 'Yb', nameKo: '이터븀', nameEn: 'Ytterbium', category: '란타넘족', mass: '173.05', origin: '스웨덴 마을 위테르뷔(Ytterby)에서 유래', properties: '상온 고체. 무르고 연성이 있으며 공기 중에서 안정.', uses: '원자시계, 고출력 파이버 레이저' },
      { id: 'el-71', number: 71, symbol: 'Lu', nameKo: '루테튬', nameEn: 'Lutetium', category: '란타넘족', mass: '174.97', origin: '파리의 옛 이름 루테티아(Lutetia)에서 유래', properties: '상온 고체. 란타넘족 중 가장 단단하고 밀도가 높음.', uses: 'PET 스캔 검출기, 석유 분해 촉매' },
      { id: 'el-72', number: 72, symbol: 'Hf', nameKo: '하프늄', nameEn: 'Hafnium', category: '전이금속', mass: '178.49', origin: '코펜하겐의 라틴어 이름 Hafnia에서 유래', properties: '상온 고체. 녹는점이 높고 부식 저항성이 뛰어남.', uses: '원자로 제어봉, 최신 반도체 절연체' },
      { id: 'el-73', number: 73, symbol: 'Ta', nameKo: '탄탈럼', nameEn: 'Tantalum', category: '전이금속', mass: '180.95', origin: '그리스 신화의 탄탈로스(Tantalus)에서 유래', properties: '상온 고체. 부식에 극히 강하고 인체 적합성이 높음.', uses: '스마트폰 콘덴서, 의료용 임플란트' },
      { id: 'el-74', number: 74, symbol: 'W', nameKo: '텅스텐', nameEn: 'Tungsten', category: '전이금속', mass: '183.84', origin: '스웨덴어 tung sten(무거운 돌)에서 유래', properties: '상온 고체. 모든 금속 중 녹는점이 가장 높음(3422°C).', uses: '백열전구 필라멘트, 절삭 공구(초경합금)' },
      { id: 'el-75', number: 75, symbol: 'Re', nameKo: '레늄', nameEn: 'Rhenium', category: '전이금속', mass: '186.21', origin: '라인강(Rhenus)에서 유래', properties: '상온 고체. 매우 희귀하고 녹는점이 매우 높음.', uses: '제트 엔진 터빈 블레이드, 촉매' },
      { id: 'el-76', number: 76, symbol: 'Os', nameKo: '오스뮴', nameEn: 'Osmium', category: '전이금속', mass: '190.23', origin: '그리스어 osme(냄새)에서 유래', properties: '상온 고체. 모든 자연 원소 중 밀도가 가장 높음.', uses: '만년필 펜촉 합금, 정밀 전기 접점' },
      { id: 'el-77', number: 77, symbol: 'Ir', nameKo: '이리듐', nameEn: 'Iridium', category: '전이금속', mass: '192.22', origin: '그리스 신화의 무지개 여신 이리스(Iris)', properties: '상온 고체. 가장 부식에 강한 금속이며 운석에 많음.', uses: '점화 플러그, 표준 원기 합금' },
      { id: 'el-78', number: 78, symbol: 'Pt', nameKo: '백금', nameEn: 'Platinum', category: '전이금속', mass: '195.08', origin: '스페인어 platina(작은 은)에서 유래', properties: '상온 고체. 귀금속이며 촉매 활성과 내식성이 뛰어남.', uses: '보석, 자동차 촉매, 항암제' },
      { id: 'el-79', number: 79, symbol: 'Au', nameKo: '금', nameEn: 'Gold', category: '전이금속', mass: '196.97', origin: '라틴어 aurum(빛나는 새벽)에서 유래', properties: '상온 고체. 노란색 귀금속으로 연성과 전성이 최고 수준.', uses: '장신구, 금괴, 스마트폰 정밀 회로' },
      { id: 'el-80', number: 80, symbol: 'Hg', nameKo: '수은', nameEn: 'Mercury', category: '전이금속', mass: '200.59', origin: '행성 수성(Mercury)에서 유래', properties: '상온 액체. 금속 중 유일한 상온 액체로 독성이 있음.', uses: '형광등, 과거 온도계·혈압계' },
      { id: 'el-81', number: 81, symbol: 'Tl', nameKo: '탈륨', nameEn: 'Thallium', category: '기타금속', mass: '204.38', origin: '그리스어 thallos(어린 녹색 가지)', properties: '상온 고체. 무르고 회백색이며 독성이 매우 강함.', uses: '특수 적외선 광학 유리, 심장 진단제' },
      { id: 'el-82', number: 82, symbol: 'Pb', nameKo: '납', nameEn: 'Lead', category: '기타금속', mass: '207.2', origin: '라틴어 plumbum에서 유래', properties: '상온 고체. 밀도가 높고 무르며 방사선 차단력이 뛰어남.', uses: '자동차 납축전지, X선 차폐 앞치마' },
      { id: 'el-83', number: 83, symbol: 'Bi', nameKo: '비스무트', nameEn: 'Bismuth', category: '기타금속', mass: '208.98', origin: '독일어 Wismut(흰 덩어리)에서 유래', properties: '상온 고체. 무지갯빛 계단식 결정을 형성하며 독성이 낮음.', uses: '소화제(위장약), 저융점 합금, 화장품' },
      { id: 'el-84', number: 84, symbol: 'Po', nameKo: '폴로늄', nameEn: 'Polonium', category: '기타금속', mass: '(209)', origin: '마리 퀴리의 조국 폴란드(Poland)', properties: '상온 고체. 강한 알파선을 방출하는 희귀 방사성 원소.', uses: '정전기 제거 장치, 우주선 열원' },
      { id: 'el-85', number: 85, symbol: 'At', nameKo: '아스타틴', nameEn: 'Astatine', category: '할로젠', mass: '(210)', origin: '그리스어 astatos(불안정한)에서 유래', properties: '상온 고체. 지각에 극소량만 존재하는 방사성 할로젠.', uses: '표적 방사선 암 치료 연구' },
      { id: 'el-86', number: 86, symbol: 'Rn', nameKo: '라돈', nameEn: 'Radon', category: '비활성기체', mass: '(222)', origin: '라듐(radium)에서 붕괴되어 생성됨', properties: '상온 기체. 무색·무취의 방사성 비활성 기체.', uses: '지진 예측 연구, 실내 라돈 안전 측정' },
      { id: 'el-87', number: 87, symbol: 'Fr', nameKo: '프랑슘', nameEn: 'Francium', category: '알칼리금속', mass: '(223)', origin: '프랑스(France)에서 유래', properties: '상온 고체/액체 추정. 매우 희귀하고 불안정한 방사성 알칼리금속.', uses: '기초 물리학 및 원자 구조 연구' },
      { id: 'el-88', number: 88, symbol: 'Ra', nameKo: '라듐', nameEn: 'Radium', category: '알칼리토금속', mass: '(226)', origin: '라틴어 radius(광선)에서 유래', properties: '상온 고체. 강한 방사능을 띠며 어둠 속에서 푸른빛을 냄.', uses: '초기 암 치료 연구, 과학사 주요 원소' },
      { id: 'el-89', number: 89, symbol: 'Ac', nameKo: '악티늄', nameEn: 'Actinium', category: '악티늄족', mass: '(227)', origin: '그리스어 aktinos(광선)에서 유래', properties: '상온 고체. 강한 방사성으로 어둠 속에서 희미하게 빛남.', uses: '중성자 발생원, 표적 암 치료제' },
      { id: 'el-90', number: 90, symbol: 'Th', nameKo: '토륨', nameEn: 'Thorium', category: '악티늄족', mass: '232.04', origin: '북유럽 천둥의 신 토르(Thor)에서 유래', properties: '상온 고체. 비교적 반감기가 긴 방사성 은백색 금속.', uses: '가스등 맨틀, 차세대 토륨 원자로 연구' },
      { id: 'el-91', number: 91, symbol: 'Pa', nameKo: '프로트악티늄', nameEn: 'Protactinium', category: '악티늄족', mass: '231.04', origin: '악티늄(actinium)의 전구체라는 뜻', properties: '상온 고체. 밀도가 높고 독성이 있는 방사성 금속.', uses: '해양 퇴적물 연대 측정 연구' },
      { id: 'el-92', number: 92, symbol: 'U', nameKo: '우라늄', nameEn: 'Uranium', category: '악티늄족', mass: '238.03', origin: '행성 천왕성(Uranus)에서 유래', properties: '상온 고체. 무겁고 핵분열이 가능한 방사성 금속.', uses: '원자력 발전소 연료, 방사성 연대 측정' },
      { id: 'el-93', number: 93, symbol: 'Np', nameKo: '넵투늄', nameEn: 'Neptunium', category: '악티늄족', mass: '(237)', origin: '행성 해왕성(Neptune)에서 유래', properties: '상온 고체. 최초의 초우라늄 원소로 방사성을 띰.', uses: '플루토늄-238 생산, 중성자 검출기' },
      { id: 'el-94', number: 94, symbol: 'Pu', nameKo: '플루토늄', nameEn: 'Plutonium', category: '악티늄족', mass: '(244)', origin: '왜소행성 명왕성(Pluto)에서 유래', properties: '상온 고체. 핵분열성이 강하고 독성이 큰 방사성 금속.', uses: '심우주 탐사선 원자력 전지(RTG)' },
      { id: 'el-95', number: 95, symbol: 'Am', nameKo: '아메리슘', nameEn: 'Americium', category: '악티늄족', mass: '(243)', origin: '아메리카(America) 대륙에서 유래', properties: '상온 고체. 인공 합성되는 방사성 금속 원소.', uses: '가정용 이온화식 화재 경보기' },
      { id: 'el-96', number: 96, symbol: 'Cm', nameKo: '퀴륨', nameEn: 'Curium', category: '악티늄족', mass: '(247)', origin: '피에르·마리 퀴리 부부에서 유래', properties: '상온 고체. 단단하고 밀도가 높은 방사성 금속.', uses: '화성 탐사 로버 X선 분광기' },
      { id: 'el-97', number: 97, symbol: 'Bk', nameKo: '버클륨', nameEn: 'Berkelium', category: '악티늄족', mass: '(247)', origin: '미국 캘리포니아 버클리(Berkeley)에서 유래', properties: '상온 고체. 극소량만 합성되는 방사성 악티늄족 원소.', uses: '초중원소 합성 표적 물질' },
      { id: 'el-98', number: 98, symbol: 'Cf', nameKo: '칼리포르늄', nameEn: 'Californium', category: '악티늄족', mass: '(251)', origin: '미국 캘리포니아(California)에서 유래', properties: '상온 고체. 강력한 중성자 방출원.', uses: '원자로 가동, 암 치료 및 자원 탐사' },
      { id: 'el-99', number: 99, symbol: 'Es', nameKo: '아인슈타이늄', nameEn: 'Einsteinium', category: '악티늄족', mass: '(252)', origin: '물리학자 알베르트 아인슈타인에서 유래', properties: '상온 고체. 무르고 강한 방사성을 띠는 인공 원소.', uses: '기초 핵화학 및 초중원소 연구' },
      { id: 'el-100', number: 100, symbol: 'Fm', nameKo: '페르뮴', nameEn: 'Fermium', category: '악티늄족', mass: '(257)', origin: '물리학자 엔리코 페르미(Fermi)에서 유래', properties: '상온 고체 추정. 중성자 포획으로 생성되는 인공 원소.', uses: '기초 과학 연구' },
      { id: 'el-101', number: 101, symbol: 'Md', nameKo: '멘델레븀', nameEn: 'Mendelevium', category: '악티늄족', mass: '(258)', origin: '주기율표의 아버지 멘델레예프에서 유래', properties: '상온 고체 추정. 극소량만 생산되는 방사성 원소.', uses: '화학적 성질 규명 연구' },
      { id: 'el-102', number: 102, symbol: 'No', nameKo: '노벨륨', nameEn: 'Nobelium', category: '악티늄족', mass: '(259)', origin: '알프레드 노벨(Alfred Nobel)에서 유래', properties: '상온 고체 추정. 반감기가 매우 짧은 인공 방사성 원소.', uses: '기초 핵물리학 연구' },
      { id: 'el-103', number: 103, symbol: 'Lr', nameKo: '로렌슘', nameEn: 'Lawrencium', category: '악티늄족', mass: '(266)', origin: '사이클로트론 발명가 어니스트 로런스에서 유래', properties: '상온 고체 추정. 악티늄족의 마지막 원소.', uses: '기초 화학·물리 연구' },
      { id: 'el-104', number: 104, symbol: 'Rf', nameKo: '러더포듐', nameEn: 'Rutherfordium', category: '전이금속', mass: '(267)', origin: '핵물리학자 어니스트 러더퍼드에서 유래', properties: '초중량 인공 방사성 원소로 반감기가 짧음.', uses: '초중원소 주기율 성질 연구' },
      { id: 'el-105', number: 105, symbol: 'Db', nameKo: '더브늄', nameEn: 'Dubnium', category: '전이금속', mass: '(268)', origin: '러시아 연구 도시 두브나(Dubna)에서 유래', properties: '초중량 인공 방사성 전이금속.', uses: '기초 핵물리학 연구' },
      { id: 'el-106', number: 106, symbol: 'Sg', nameKo: '시보귬', nameEn: 'Seaborgium', category: '전이금속', mass: '(269)', origin: '화학자 글렌 시보그(Seaborg)에서 유래', properties: '초중량 인공 방사성 원소로 텅스텐과 유사할 것으로 추정.', uses: '기초 화학 연구' },
      { id: 'el-107', number: 107, symbol: 'Bh', nameKo: '보륨', nameEn: 'Bohrium', category: '전이금속', mass: '(270)', origin: '물리학자 닐스 보어(Niels Bohr)에서 유래', properties: '초중량 인공 방사성 원소로 레늄과 유사할 것으로 추정.', uses: '기초 핵화학 연구' },
      { id: 'el-108', number: 108, symbol: 'Hs', nameKo: '하슘', nameEn: 'Hassium', category: '전이금속', mass: '(277)', origin: '독일 헤센주(Hesse)의 라틴어 이름에서 유래', properties: '매우 높은 밀도를 가질 것으로 추정되는 초중원소.', uses: '기초 핵물리학 연구' },
      { id: 'el-109', number: 109, symbol: 'Mt', nameKo: '마이트너륨', nameEn: 'Meitnerium', category: '전이금속', mass: '(278)', origin: '물리학자 리제 마이트너(Meitner)에서 유래', properties: '매우 불안정하고 반감기가 짧은 인공 원소.', uses: '기초 과학 연구' },
      { id: 'el-110', number: 110, symbol: 'Ds', nameKo: '다름슈타튬', nameEn: 'Darmstadtium', category: '전이금속', mass: '(281)', origin: '독일 도시 다름슈타트(Darmstadt)에서 유래', properties: '반감기가 극히 짧은 초중량 인공 원소.', uses: '기초 과학 연구' },
      { id: 'el-111', number: 111, symbol: 'Rg', nameKo: '뢴트게늄', nameEn: 'Roentgenium', category: '전이금속', mass: '(282)', origin: 'X선 발견자 빌헬름 뢴트겐(Röntgen)에서 유래', properties: '금·은·구리와 같은 11족 초중량 인공 방사성 원소.', uses: '기초 핵물리학 연구' },
    ];

    // localStorage 키
    const KEYS = {
      cards: 'element_cards_data_v4',
      status: 'element_cards_status_v4',
      favorites: 'element_cards_favs_v4',
      theme: 'element_flashcards_theme_v1',
    };

    // 유틸: 안전한 JSON 로드/저장
    function loadJSON(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : fallback;
      } catch {
        return fallback;
      }
    }

    function saveAll() {
      try {
        localStorage.setItem(KEYS.cards, JSON.stringify(cards));
        localStorage.setItem(KEYS.status, JSON.stringify(cardStatus));
        localStorage.setItem(KEYS.favorites, JSON.stringify(Array.from(favorites)));
      } catch {
        showToast('저장 공간이 부족해 변경사항을 저장하지 못했습니다.', 'error');
      }
    }

    // 앱 상태
    let cards = loadJSON(KEYS.cards, null) || structuredClone(DEFAULT_ELEMENTS);
    let cardStatus = loadJSON(KEYS.status, {});
    let favorites = new Set(loadJSON(KEYS.favorites, []));
    let currentView = 'study';
    let selectedCategory = '전체';
    let onlyFavorites = false;
    let onlyUnknown = false;
    let rangeMin = null;
    let rangeMax = null;
    let searchQuery = '';
    let isStudyStarted = false;
    let studyDeck = [];
    let currentIndex = 0;
    let isFlipped = false;
    let confirmCallback = null;
    // 원소 결합 상태
    let combineElA = null;
    let combineElB = null;
    let lastCombinedCard = null;
    let combineSearchQuery = '';
    let combineHistory = [];
    let canvasTokens = [];
    let activeDragState = null;
    // 테마 초기화
    function initTheme() {
      const saved = localStorage.getItem(KEYS.theme);
      const isDark = saved === 'dark' || (!saved && window.matchMedia('(prefers-color-scheme: dark)').matches);
      document.documentElement.classList.toggle('dark', isDark);
      document.getElementById('themeIcon').textContent = isDark ? '☀️' : '🌙';
    }

    document.getElementById('themeToggleBtn').addEventListener('click', () => {
      const isDark = document.documentElement.classList.toggle('dark');
      localStorage.setItem(KEYS.theme, isDark ? 'dark' : 'light');
      document.getElementById('themeIcon').textContent = isDark ? '☀️' : '🌙';
    });

    // 토스트 알림
    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const el = document.createElement('div');
      const colors = {
        success: 'bg-emerald-600 text-white',
        error: 'bg-rose-600 text-white',
        info: 'bg-slate-900 dark:bg-slate-100 text-white dark:text-slate-900',
      };
      el.className = `toast-enter px-4 py-2.5 rounded-xl text-xs font-bold shadow-lg ${colors[type] || colors.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s';
        setTimeout(() => el.remove(), 250);
      }, 2200);
    }

    // 확인 모달
    const confirmModal = document.getElementById('confirmModal');
    function openConfirm(title, message, onOk) {
      document.getElementById('confirmTitle').textContent = title;
      document.getElementById('confirmMessage').textContent = message;
      confirmCallback = onOk;
      confirmModal.classList.remove('hidden');
    }
    function closeConfirm() {
      confirmModal.classList.add('hidden');
      confirmCallback = null;
    }
    document.getElementById('confirmCancelBtn').addEventListener('click', closeConfirm);
    document.getElementById('confirmOkBtn').addEventListener('click', () => {
      if (typeof confirmCallback === 'function') confirmCallback();
      closeConfirm();
    });

    // 상단 통계 & 필터 버튼 상태 업데이트
    function updateGlobalStats() {
      const total = cards.length;
      const known = cards.filter(c => cardStatus[c.id] === 'known').length;
      const review = cards.filter(c => cardStatus[c.id] === 'review').length;
      const pct = total > 0 ? Math.round((known / total) * 100) : 0;

      document.getElementById('statTotal').textContent = total;
      document.getElementById('statKnown').textContent = known;
      document.getElementById('statReview').textContent = review;
      document.getElementById('statPercent').textContent = `${pct}%`;
      document.getElementById('progressBar').style.width = `${pct}%`;

      document.getElementById('favCountBadge').textContent = cards.filter(c => favorites.has(c.id)).length;

      const favBtn = document.getElementById('favFilterBtn');
      const favStar = document.getElementById('favFilterStar');
      if (onlyFavorites) {
        favBtn.className = 'px-3 py-1.5 rounded-xl text-xs font-semibold border transition flex items-center gap-1.5 border-amber-400 bg-amber-100 dark:bg-amber-900/40 text-amber-800 dark:text-amber-300';
        favStar.textContent = '★';
      } else {
        favBtn.className = 'px-3 py-1.5 rounded-xl text-xs font-semibold border transition flex items-center gap-1.5 border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-amber-50 dark:hover:bg-amber-950/30';
        favStar.textContent = '☆';
      }

      const rangeBtn = document.getElementById('rangeFilterBtn');
      const rangeLabel = document.getElementById('rangeFilterLabel');
      if (rangeMin !== null || rangeMax !== null) {
        const minText = rangeMin !== null ? rangeMin : '1';
        const maxText = rangeMax !== null ? rangeMax : '끝';
        rangeLabel.textContent = `범위 ${minText}~${maxText}`;
        rangeBtn.className = 'px-3 py-1.5 rounded-xl text-xs font-semibold border transition flex items-center gap-1.5 border-indigo-400 bg-indigo-100 dark:bg-indigo-900/40 text-indigo-800 dark:text-indigo-300';
      } else {
        rangeLabel.textContent = '범위';
        rangeBtn.className = 'px-3 py-1.5 rounded-xl text-xs font-semibold border transition flex items-center gap-1.5 border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-indigo-50 dark:hover:bg-indigo-950/30';
      }
    }

    // 분류 칩 렌더링
    function renderCategoryFilters() {
      const bar = document.getElementById('categoryFilterBar');
      bar.innerHTML = '';
      CATEGORIES.forEach(cat => {
        const btn = document.createElement('button');
        btn.type = 'button';
        const isActive = selectedCategory === cat;
        btn.className = isActive
          ? 'px-3 py-1.5 rounded-xl text-xs font-bold whitespace-nowrap bg-indigo-600 text-white shadow-sm transition'
          : 'px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition';
        btn.textContent = cat;
        btn.addEventListener('click', () => {
          selectedCategory = cat;
          currentIndex = 0;
          isStudyStarted = false;
          renderCategoryFilters();
          applyFilters(false);
        });
        bar.appendChild(btn);
      });
    }

    // 공통 필터링 로직
    function getFilteredCards({ includeSearch = false } = {}) {
      const q = searchQuery.trim().toLowerCase();
      return cards.filter(c => {
        const num = Number(c.number) || 0;
        const matchCat = selectedCategory === '전체' || c.category === selectedCategory;
        const matchFav = !onlyFavorites || favorites.has(c.id);
        const matchUnknown = !onlyUnknown || cardStatus[c.id] !== 'known';
        const matchRange = (rangeMin === null || num >= rangeMin) && (rangeMax === null || num <= rangeMax);
        const matchSearch = !includeSearch || !q || [
          String(c.number),
          c.symbol,
          c.nameKo,
          c.nameEn,
          c.category,
          c.origin,
          c.properties,
          c.uses,
        ].some(field => (field || '').toLowerCase().includes(q));
        return matchCat && matchFav && matchUnknown && matchRange && matchSearch;
      });
    }

    // 필터 적용
    function applyFilters(preserveOrder = true) {
      const filtered = getFilteredCards({ includeSearch: false });
      if (!preserveOrder) {
        studyDeck = [...filtered].sort((a, b) => (Number(a.number) || 0) - (Number(b.number) || 0));
      } else {
        const idSet = new Set(filtered.map(c => c.id));
        const existing = studyDeck.filter(c => idSet.has(c.id)).map(c => filtered.find(f => f.id === c.id));
        const existingIds = new Set(existing.map(c => c.id));
        const added = filtered.filter(c => !existingIds.has(c.id));
        studyDeck = [...existing, ...added];
      }

      if (currentIndex >= studyDeck.length) {
        currentIndex = Math.max(0, studyDeck.length - 1);
      }

      updateGlobalStats();
      renderStudyView();
      renderListView();
    }

    // 즉시 앞면으로 복귀 (다음 카드 정답 노출 방지)
    function resetFlipInstant() {
      const inner = document.getElementById('flashcardInner');
      inner.classList.add('no-transition');
      inner.classList.remove('is-flipped');
      isFlipped = false;
      void inner.offsetWidth;
      requestAnimationFrame(() => {
        inner.classList.remove('no-transition');
      });
    }

    // 학습 뷰 렌더링
    function renderStudyView() {
      const startScreen = document.getElementById('studyStartScreen');
      const activeContent = document.getElementById('studyActiveContent');
      const emptyState = document.getElementById('studyEmptyState');

      if (studyDeck.length === 0) {
        startScreen.classList.add('hidden');
        activeContent.classList.add('hidden');
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');

      if (!isStudyStarted) {
        startScreen.classList.remove('hidden');
        activeContent.classList.add('hidden');

        const parts = [selectedCategory];
        if (rangeMin !== null || rangeMax !== null) {
          parts.push(`범위 ${rangeMin !== null ? rangeMin : 1}~${rangeMax !== null ? rangeMax : '끝'}`);
        }
        if (onlyFavorites) parts.push('즐겨찾기만');
        if (onlyUnknown) parts.push('모르는 카드만');
        document.getElementById('startFilterSummary').textContent = parts.join(' · ');
        document.getElementById('startTotalCount').textContent = studyDeck.length;
        document.getElementById('startKnownCount').textContent = studyDeck.filter(c => cardStatus[c.id] === 'known').length;
        return;
      }

      startScreen.classList.add('hidden');
      activeContent.classList.remove('hidden');
      renderStudyCard();
    }

    // 현재 학습 카드 렌더링
    function renderStudyCard() {
      const card = studyDeck[currentIndex];
      if (!card) return;

      resetFlipInstant();

      document.getElementById('studyCounter').textContent = `${currentIndex + 1} / ${studyDeck.length}`;
      document.getElementById('frontNumber').textContent = card.number;
      document.getElementById('frontSymbol').textContent = card.symbol;

      const catEl = document.getElementById('frontCategory');
      catEl.textContent = card.category;
      catEl.className = `text-[11px] font-bold px-2.5 py-1 rounded-full ${CATEGORY_STYLES[card.category] || 'bg-slate-100 text-slate-700'}`;

      const status = cardStatus[card.id];
      const badge = document.getElementById('frontStatusBadge');
      if (status === 'known') {
        badge.className = 'text-[11px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-900/50 dark:text-emerald-300';
        badge.textContent = '외웠음';
      } else if (status === 'review') {
        badge.className = 'text-[11px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-700 dark:bg-amber-900/50 dark:text-amber-300';
        badge.textContent = '다시 보기';
      } else {
        badge.className = 'hidden';
      }

      const isFav = favorites.has(card.id);
      const frontFav = document.getElementById('frontFavBtn');
      const backFav = document.getElementById('backFavBtn');
      frontFav.textContent = isFav ? '★' : '☆';
      frontFav.classList.toggle('text-amber-500', isFav);
      frontFav.classList.toggle('text-slate-300', !isFav);
      backFav.textContent = isFav ? '★' : '☆';
      backFav.classList.toggle('text-amber-300', isFav);

      document.getElementById('backNameKo').textContent = card.nameKo;
      document.getElementById('backNameEn').textContent = card.nameEn || '';
      document.getElementById('backMeta').textContent = `원자번호 ${card.number}${card.mass ? ` · 원자량 ${card.mass}` : ''}`;
      document.getElementById('backOrigin').textContent = card.origin || '등록된 유래 정보 없음';
      document.getElementById('backProperties').textContent = card.properties || '등록된 성질 정보 없음';
      document.getElementById('backUses').textContent = card.uses || '등록된 활용 정보 없음';

      document.getElementById('prevBtn').disabled = currentIndex === 0;
      document.getElementById('prevBtn').classList.toggle('opacity-40', currentIndex === 0);
      document.getElementById('nextBtn').disabled = currentIndex === studyDeck.length - 1;
      document.getElementById('nextBtn').classList.toggle('opacity-40', currentIndex === studyDeck.length - 1);
    }

    // 카드 목록 뷰 렌더링
    function renderListView() {
      const list = getFilteredCards({ includeSearch: true }).sort((a, b) => (Number(a.number) || 0) - (Number(b.number) || 0));
      const grid = document.getElementById('cardGrid');
      const empty = document.getElementById('listEmptyState');
      document.getElementById('listResultCount').textContent = `총 ${list.length}개`;

      if (list.length === 0) {
        grid.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      grid.innerHTML = list.map(c => {
        const isFav = favorites.has(c.id);
        const status = cardStatus[c.id];
        const statusBadge = status === 'known'
          ? '<span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">외웠음</span>'
          : status === 'review'
            ? '<span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-700 dark:bg-amber-900/40 dark:text-amber-300">다시 보기</span>'
            : '';
        return `
          <article class="bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 rounded-2xl p-4 flex flex-col gap-3 hover:border-indigo-300 dark:hover:border-indigo-700 transition shadow-sm">
            <div class="flex items-start justify-between gap-2">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-xl bg-slate-100 dark:bg-slate-800 flex flex-col items-center justify-center shrink-0">
                  <span class="text-[10px] font-bold text-slate-400 leading-none">${c.number}</span>
                  <span class="text-lg font-black leading-tight">${c.symbol}</span>
                </div>
                <div>
                  <div class="flex items-center gap-1.5 flex-wrap">
                    <h3 class="text-sm font-extrabold">${c.nameKo}</h3>
                    ${statusBadge}
                  </div>
                  <p class="text-[11px] text-slate-400">${c.nameEn || ''}</p>
                </div>
              </div>
              <button type="button" data-action="fav" data-id="${c.id}"
                class="w-8 h-8 rounded-lg hover:bg-amber-50 dark:hover:bg-amber-950/30 text-lg ${isFav ? 'text-amber-500' : 'text-slate-300'} transition">
                ${isFav ? '★' : '☆'}
              </button>
            </div>
            <p class="text-xs text-slate-600 dark:text-slate-300 line-clamp-2 leading-relaxed">${c.properties || ''}</p>
            <div class="flex items-center justify-between pt-2 border-t border-slate-100 dark:border-slate-800 mt-auto">
              <span class="text-[10px] font-bold px-2 py-0.5 rounded-full ${CATEGORY_STYLES[c.category] || 'bg-slate-100 text-slate-700'}">${c.category}</span>
              <div class="flex items-center gap-1">
                <button type="button" data-action="edit" data-id="${c.id}" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 transition">수정</button>
                <button type="button" data-action="delete" data-id="${c.id}" class="px-2 py-1 rounded-lg text-[11px] font-semibold text-rose-500 hover:bg-rose-50 dark:hover:bg-rose-950/30 transition">삭제</button>
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    // 즐겨찾기 토글
    function toggleFavorite(id) {
      if (favorites.has(id)) {
        favorites.delete(id);
        showToast('즐겨찾기에서 해제했습니다.', 'info');
      } else {
        favorites.add(id);
        showToast('즐겨찾기에 추가했습니다.', 'success');
      }
      saveAll();
      updateGlobalStats();
      if (currentView === 'study' && isStudyStarted && !onlyFavorites) {
        const card = studyDeck[currentIndex];
        if (card && card.id === id) {
          const isFav = favorites.has(id);
          document.getElementById('frontFavBtn').textContent = isFav ? '★' : '☆';
          document.getElementById('frontFavBtn').classList.toggle('text-amber-500', isFav);
          document.getElementById('frontFavBtn').classList.toggle('text-slate-300', !isFav);
          document.getElementById('backFavBtn').textContent = isFav ? '★' : '☆';
          document.getElementById('backFavBtn').classList.toggle('text-amber-300', isFav);
        }
      } else {
        applyFilters(true);
      }
    }

    // 카드 뒤집기
    function flipCard() {
      if (!isStudyStarted || studyDeck.length === 0) return;
      isFlipped = !isFlipped;
      document.getElementById('flashcardInner').classList.toggle('is-flipped', isFlipped);
    }

    // 뷰 전환
    function switchView(view) {
      currentView = view;
      const isStudy = view === 'study';
      const isList = view === 'list';
      const isCombine = view === 'combine';
      document.getElementById('studyView').classList.toggle('hidden', !isStudy);
      document.getElementById('listView').classList.toggle('hidden', !isList);
      document.getElementById('combineView').classList.toggle('hidden', !isCombine);

      const activeTab = 'px-3 py-1.5 rounded-lg text-xs font-bold transition bg-white dark:bg-slate-900 text-indigo-600 dark:text-indigo-400 shadow-sm';
      const inactiveTab = 'px-3 py-1.5 rounded-lg text-xs font-bold transition text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-200';
      document.getElementById('tabStudyBtn').className = isStudy ? activeTab : inactiveTab;
      document.getElementById('tabListBtn').className = isList ? activeTab : inactiveTab;
      document.getElementById('tabCombineBtn').className = isCombine ? activeTab : inactiveTab;

      if (isCombine) {
        renderCombineCanvas();
        renderCombinePalette();
      }
    }

    document.getElementById('tabStudyBtn').addEventListener('click', () => switchView('study'));
    document.getElementById('tabListBtn').addEventListener('click', () => switchView('list'));
    document.getElementById('tabCombineBtn').addEventListener('click', () => switchView('combine'));

    // ===================== 원소 결합 캔버스 로직 =====================
    const MERGE_DISTANCE_PX = 76;

    function inferCategoryByNumber(num) {
      if (num === 2 || num === 10 || num === 18 || num === 36 || num === 54 || num === 86) return '비활성기체';
      if (num === 9 || num === 17 || num === 35 || num === 53 || num === 85) return '할로젠';
      if (num >= 57 && num <= 71) return '란타넘족';
      if (num >= 89 && num <= 103) return '악티늄족';
      if (num >= 21 && num <= 30 || num >= 39 && num <= 48 || num >= 72 && num <= 80 || num >= 104) return '전이금속';
      return '기타금속';
    }

    function getCanvasSize() {
      const canvas = document.getElementById('combineCanvas');
      return {
        width: canvas.clientWidth || 640,
        height: canvas.clientHeight || 300,
      };
    }

    function clampTokenPos(x, y) {
      const { width, height } = getCanvasSize();
      const padX = 46;
      const padY = 48;
      return {
        x: Math.max(padX, Math.min(width - padX, x)),
        y: Math.max(padY, Math.min(height - padY, y)),
      };
    }

    function spawnCanvasToken(element, customPos = null) {
      if (!element) return;
      const { width, height } = getCanvasSize();
      const offsetIdx = canvasTokens.length % 7;
      const defaultX = width * 0.25 + ((offsetIdx * 73) % Math.max(120, width * 0.5));
      const defaultY = height * 0.35 + ((offsetIdx * 47) % Math.max(90, height * 0.35));
      const pos = clampTokenPos(customPos ? customPos.x : defaultX, customPos ? customPos.y : defaultY);

      canvasTokens.push({
        uid: 'tok-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
        elementId: element.id,
        x: pos.x,
        y: pos.y,
      });
      renderCombineCanvas();
    }

    function renderCombineCanvas() {
      const canvas = document.getElementById('combineCanvas');
      const empty = document.getElementById('combineCanvasEmpty');
      const countEl = document.getElementById('canvasTokenCount');
      countEl.textContent = canvasTokens.length;

      canvas.querySelectorAll('.combine-token').forEach(el => el.remove());
      empty.classList.toggle('hidden', canvasTokens.length > 0);

      canvasTokens.forEach(token => {
        const elData = cards.find(c => c.id === token.elementId);
        if (!elData) return;

        const btn = document.createElement('button');
        btn.type = 'button';
        btn.dataset.uid = token.uid;
        btn.className = 'combine-token w-20 h-20 rounded-2xl bg-white dark:bg-slate-900 border-2 border-indigo-400/80 dark:border-indigo-500/70 shadow-lg flex flex-col items-center justify-center p-1.5';
        btn.style.left = `${token.x}px`;
        btn.style.top = `${token.y}px`;
        btn.innerHTML = `
          <span class="text-[10px] font-bold text-slate-400 leading-none">${elData.number}</span>
          <span class="text-xl font-black text-slate-900 dark:text-white leading-tight">${elData.symbol}</span>
          <span class="text-[10px] font-semibold text-indigo-600 dark:text-indigo-400 truncate w-full text-center">${elData.nameKo}</span>
        `;

        btn.addEventListener('pointerdown', (e) => {
          if (e.button !== 0 && e.pointerType === 'mouse') return;
          e.preventDefault();
          const rect = canvas.getBoundingClientRect();
          activeDragState = {
            uid: token.uid,
            pointerId: e.pointerId,
            offsetX: e.clientX - rect.left - token.x,
            offsetY: e.clientY - rect.top - token.y,
            mergeTargetUid: null,
          };
          btn.setPointerCapture(e.pointerId);
          btn.classList.add('is-dragging');
        });

        canvas.appendChild(btn);
      });
    }

    function findNearestMergeTarget(draggedUid, x, y) {
      let bestUid = null;
      let bestDist = MERGE_DISTANCE_PX;
      for (const tok of canvasTokens) {
        if (tok.uid === draggedUid) continue;
        const dist = Math.hypot(tok.x - x, tok.y - y);
        if (dist < bestDist) {
          bestDist = dist;
          bestUid = tok.uid;
        }
      }
      return bestUid;
    }

    function executeElementFusion(elA, elB, fusionPos) {
      combineElA = elA;
      combineElB = elB;

      const newNum = (Number(elA.number) || 0) + (Number(elB.number) || 0);
      const existing = cards.find(c => Number(c.number) === newNum);

      let resultElementForCanvas;
      if (existing) {
        lastCombinedCard = null;
        resultElementForCanvas = existing;
        document.getElementById('resultSymbol').textContent = existing.symbol;
        document.getElementById('resultName').textContent = existing.nameKo;
        document.getElementById('resultNumberBadge').textContent = `#${existing.number}`;
        document.getElementById('resultMeta').textContent = `${elA.symbol}(${elA.number}) + ${elB.symbol}(${elB.number}) → 기존 원소 일치!`;
        document.getElementById('resultProperties').textContent = existing.properties || '성질 정보 없음';
        document.getElementById('saveCombinedCardBtn').classList.add('hidden');
      } else {
        const symA = elA.symbol.slice(0, 1).toUpperCase();
        const symB = elB.symbol.slice(0, 1).toLowerCase();
        const newSymbol = symA + symB;
        const newNameKo = `${elA.nameKo}${elB.nameKo}늄`;
        const massA = parseFloat(String(elA.mass).replace(/[()]/g, '')) || Number(elA.number) * 2;
        const massB = parseFloat(String(elB.mass).replace(/[()]/g, '')) || Number(elB.number) * 2;
        const newMass = `(${Math.round(massA + massB)})`;
        const inferredCat = inferCategoryByNumber(newNum);

        lastCombinedCard = {
          id: 'combined-' + Date.now(),
          number: newNum,
          symbol: newSymbol,
          nameKo: newNameKo,
          nameEn: `${elA.nameEn || elA.symbol}-${elB.nameEn || elB.symbol}`,
          category: inferredCat,
          mass: newMass,
          origin: `${elA.nameKo}(${elA.number})와 ${elB.nameKo}(${elB.number})의 핵융합 결합`,
          properties: `원자번호 ${newNum}번(${inferredCat})의 가상 합성 원자. ${elA.category}과 ${elB.category}의 성질을 함께 지닐 것으로 예상됨.`,
          uses: '가상 원소 결합 실험, 메모리 카드 암기 확장',
        };
        resultElementForCanvas = lastCombinedCard;

        document.getElementById('resultSymbol').textContent = newSymbol;
        document.getElementById('resultName').textContent = newNameKo;
        document.getElementById('resultNumberBadge').textContent = `#${newNum}`;
        document.getElementById('resultMeta').textContent = `${elA.symbol}(${elA.number}) + ${elB.symbol}(${elB.number}) → ${inferredCat} · 예상 원자량 ${newMass}`;
        document.getElementById('resultProperties').textContent = lastCombinedCard.properties;
        document.getElementById('saveCombinedCardBtn').classList.remove('hidden');
      }

      combineHistory = [
        {
          aId: elA.id,
          aNum: Number(elA.number),
          aSymbol: elA.symbol,
          bId: elB.id,
          bNum: Number(elB.number),
          bSymbol: elB.symbol,
          resNum: newNum,
          resSymbol: existing ? existing.symbol : lastCombinedCard.symbol,
        },
        ...combineHistory.filter(h => !(h.aNum === Number(elA.number) && h.bNum === Number(elB.number))),
      ].slice(0, 8);
      renderCombineHistory();

      // 캔버스에 결합된 결과 원자 배치 (임시 카드도 드래그 재결합 가능하도록 세션 내 보관)
      if (!existing && lastCombinedCard) {
        const tempExists = cards.some(c => c.id === lastCombinedCard.id);
        if (!tempExists) {
          const clamped = clampTokenPos(fusionPos.x, fusionPos.y);
          const canvas = document.getElementById('combineCanvas');
          canvasTokens.push({
            uid: 'tok-' + Date.now(),
            elementId: '__temp__:' + lastCombinedCard.id,
            tempCard: lastCombinedCard,
            x: clamped.x,
            y: clamped.y,
          });
          // 임시 토큰 렌더링 지원
          const btn = document.createElement('button');
          btn.type = 'button';
          const tok = canvasTokens[canvasTokens.length - 1];
          btn.dataset.uid = tok.uid;
          btn.className = 'combine-token w-20 h-20 rounded-2xl bg-gradient-to-br from-indigo-600 to-fuchsia-600 text-white border-2 border-white/80 shadow-xl flex flex-col items-center justify-center p-1.5';
          btn.style.left = `${tok.x}px`;
          btn.style.top = `${tok.y}px`;
          btn.innerHTML = `
            <span class="text-[10px] font-bold text-indigo-100 leading-none">${lastCombinedCard.number}</span>
            <span class="text-xl font-black leading-tight">${lastCombinedCard.symbol}</span>
            <span class="text-[10px] font-semibold truncate w-full text-center">${lastCombinedCard.nameKo}</span>
          `;
          btn.addEventListener('pointerdown', (e) => {
            if (e.button !== 0 && e.pointerType === 'mouse') return;
            e.preventDefault();
            const rect = canvas.getBoundingClientRect();
            activeDragState = {
              uid: tok.uid,
              pointerId: e.pointerId,
              offsetX: e.clientX - rect.left - tok.x,
              offsetY: e.clientY - rect.top - tok.y,
              mergeTargetUid: null,
            };
            btn.setPointerCapture(e.pointerId);
            btn.classList.add('is-dragging');
          });
          canvas.appendChild(btn);
          document.getElementById('combineCanvasEmpty').classList.add('hidden');
          document.getElementById('canvasTokenCount').textContent = canvasTokens.length;
        }
      } else if (resultElementForCanvas) {
        spawnCanvasToken(resultElementForCanvas, fusionPos);
      }

      document.getElementById('combineResultBox').classList.remove('hidden');
      showToast(`${elA.symbol} + ${elB.symbol} → ${newNum}번 원자가 결합되었습니다!`, 'success');
    }

    function getTokenElementData(tok) {
      if (!tok) return null;
      if (tok.tempCard) return tok.tempCard;
      return cards.find(c => c.id === tok.elementId) || null;
    }

    const combineCanvasEl = document.getElementById('combineCanvas');

    combineCanvasEl.addEventListener('pointermove', (e) => {
      if (!activeDragState || activeDragState.pointerId !== e.pointerId) return;
      const tok = canvasTokens.find(t => t.uid === activeDragState.uid);
      if (!tok) return;

      const rect = combineCanvasEl.getBoundingClientRect();
      const pos = clampTokenPos(
        e.clientX - rect.left - activeDragState.offsetX,
        e.clientY - rect.top - activeDragState.offsetY
      );
      tok.x = pos.x;
      tok.y = pos.y;

      const btn = combineCanvasEl.querySelector(`.combine-token[data-uid="${tok.uid}"]`);
      if (btn) {
        btn.style.left = `${tok.x}px`;
        btn.style.top = `${tok.y}px`;
      }

      const mergeUid = findNearestMergeTarget(tok.uid, tok.x, tok.y);
      activeDragState.mergeTargetUid = mergeUid;
      combineCanvasEl.querySelectorAll('.combine-token').forEach(el => {
        el.classList.toggle('is-merge-target', el.dataset.uid === mergeUid || el.dataset.uid === tok.uid && Boolean(mergeUid));
      });
    });

    function finishTokenDrag(e) {
      if (!activeDragState || activeDragState.pointerId !== e.pointerId) return;
      const { uid, mergeTargetUid } = activeDragState;
      activeDragState = null;

      combineCanvasEl.querySelectorAll('.combine-token').forEach(el => {
        el.classList.remove('is-dragging', 'is-merge-target');
      });

      const tokA = canvasTokens.find(t => t.uid === uid);
      if (!tokA) return;

      if (mergeTargetUid) {
        const tokB = canvasTokens.find(t => t.uid === mergeTargetUid);
        const elA = getTokenElementData(tokA);
        const elB = getTokenElementData(tokB);
        if (tokB && elA && elB) {
          const midPos = { x: (tokA.x + tokB.x) / 2, y: (tokA.y + tokB.y) / 2 };
          canvasTokens = canvasTokens.filter(t => t.uid !== tokA.uid && t.uid !== tokB.uid);
          renderCombineCanvas();
          executeElementFusion(elA, elB, midPos);
        }
      }
    }

    combineCanvasEl.addEventListener('pointerup', finishTokenDrag);
    combineCanvasEl.addEventListener('pointercancel', finishTokenDrag);

    // 팔레트에서 캔버스로 HTML5 드래그 앤 드롭 지원
    combineCanvasEl.addEventListener('dragover', (e) => {
      e.preventDefault();
      combineCanvasEl.classList.add('ring-2', 'ring-indigo-400');
    });
    combineCanvasEl.addEventListener('dragleave', () => {
      combineCanvasEl.classList.remove('ring-2', 'ring-indigo-400');
    });
    combineCanvasEl.addEventListener('drop', (e) => {
      e.preventDefault();
      combineCanvasEl.classList.remove('ring-2', 'ring-indigo-400');
      const elementId = e.dataTransfer.getData('text/plain');
      const found = cards.find(c => c.id === elementId);
      if (!found) return;
      const rect = combineCanvasEl.getBoundingClientRect();
      spawnCanvasToken(found, { x: e.clientX - rect.left, y: e.clientY - rect.top });
    });

    function renderCombineHistory() {
      const wrap = document.getElementById('combineHistoryWrap');
      const list = document.getElementById('combineHistoryList');
      if (!combineHistory.length) {
        wrap.classList.add('hidden');
        list.innerHTML = '';
        return;
      }
      wrap.classList.remove('hidden');
      list.innerHTML = combineHistory.map((item, idx) => `
        <button type="button" data-history-idx="${idx}"
          class="px-2.5 py-1 rounded-xl text-[11px] font-bold bg-slate-100 dark:bg-slate-800 hover:bg-indigo-100 dark:hover:bg-indigo-950/60 text-slate-700 dark:text-slate-200 transition">
          ${item.aSymbol}(${item.aNum}) + ${item.bSymbol}(${item.bNum}) → <strong>${item.resSymbol}#${item.resNum}</strong>
        </button>
      `).join('');
    }

    function renderCombinePalette() {
      const grid = document.getElementById('combinePaletteGrid');
      const q = combineSearchQuery.trim().toLowerCase();
      const sorted = [...cards]
        .sort((a, b) => (Number(a.number) || 0) - (Number(b.number) || 0))
        .filter(c => !q || String(c.number).includes(q) || c.symbol.toLowerCase().includes(q) || c.nameKo.toLowerCase().includes(q));

      grid.innerHTML = sorted.map(c => `
        <button type="button" draggable="true" data-combine-id="${c.id}"
          class="p-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 hover:border-indigo-400 hover:bg-indigo-50 dark:hover:bg-indigo-950/40 transition flex flex-col items-center justify-center text-center cursor-grab active:cursor-grabbing">
          <span class="text-[10px] font-bold text-slate-400 leading-none">${c.number}</span>
          <span class="text-sm font-black leading-tight mt-0.5">${c.symbol}</span>
          <span class="text-[10px] text-slate-500 dark:text-slate-400 truncate w-full">${c.nameKo}</span>
        </button>
      `).join('');
    }

    document.getElementById('combineSearchInput').addEventListener('input', (e) => {
      combineSearchQuery = e.target.value;
      renderCombinePalette();
    });

    const combinePaletteGridEl = document.getElementById('combinePaletteGrid');
    combinePaletteGridEl.addEventListener('dragstart', (e) => {
      const btn = e.target.closest('button[data-combine-id]');
      if (!btn) return;
      e.dataTransfer.setData('text/plain', btn.dataset.combineId);
    });

    combinePaletteGridEl.addEventListener('click', (e) => {
      const btn = e.target.closest('button[data-combine-id]');
      if (!btn) return;
      const found = cards.find(c => c.id === btn.dataset.combineId);
      if (!found) return;
      spawnCanvasToken(found);
      showToast(`${found.symbol} 원자를 캔버스에 생성했습니다.`, 'info');
    });

    document.getElementById('clearCanvasTokensBtn').addEventListener('click', () => {
      canvasTokens = [];
      lastCombinedCard = null;
      document.getElementById('combineResultBox').classList.add('hidden');
      renderCombineCanvas();
      showToast('캔버스를 비웠습니다.', 'info');
    });

    document.getElementById('clearCombineHistoryBtn').addEventListener('click', () => {
      combineHistory = [];
      renderCombineHistory();
      showToast('결합 기록을 지웠습니다.', 'info');
    });

    document.getElementById('combineHistoryList').addEventListener('click', (e) => {
      const btn = e.target.closest('button[data-history-idx]');
      if (!btn) return;
      const item = combineHistory[Number(btn.dataset.historyIdx)];
      if (!item) return;
      const foundA = cards.find(c => c.id === item.aId) || cards.find(c => Number(c.number) === item.aNum);
      const foundB = cards.find(c => c.id === item.bId) || cards.find(c => Number(c.number) === item.bNum);
      if (foundA && foundB) {
        const { width, height } = getCanvasSize();
        executeElementFusion(foundA, foundB, { x: width / 2, y: height / 2 });
      }
    });

    document.getElementById('saveCombinedCardBtn').addEventListener('click', () => {
      if (!lastCombinedCard) return;
      const alreadyExists = cards.some(c => Number(c.number) === Number(lastCombinedCard.number));
      if (alreadyExists) {
        showToast(`${lastCombinedCard.number}번 원소 카드가 이미 존재합니다.`, 'info');
        document.getElementById('saveCombinedCardBtn').classList.add('hidden');
        return;
      }
      const savedCard = { ...lastCombinedCard };
      cards.push(savedCard);
      canvasTokens = canvasTokens.map(tok =>
        tok.tempCard && tok.tempCard.id === savedCard.id
          ? { uid: tok.uid, elementId: savedCard.id, x: tok.x, y: tok.y }
          : tok
      );
      saveAll();
      applyFilters(false);
      renderCombineCanvas();
      renderCombinePalette();
      document.getElementById('saveCombinedCardBtn').classList.add('hidden');
      showToast(`'${savedCard.symbol} (${savedCard.nameKo})' 카드를 추가했습니다!`, 'success');
    });

    document.getElementById('backToStartBtn').addEventListener('click', () => {
      isStudyStarted = false;
      renderStudyView();
    });

    // 학습 조작 이벤트
    document.getElementById('flashcardScene').addEventListener('click', (e) => {
      if (e.target.closest('button')) return;
      flipCard();
    });
    document.getElementById('flipBtn').addEventListener('click', flipCard);

    document.getElementById('frontFavBtn').addEventListener('click', (e) => {
      e.stopPropagation();
      const card = studyDeck[currentIndex];
      if (card) toggleFavorite(card.id);
    });
    document.getElementById('backFavBtn').addEventListener('click', (e) => {
      e.stopPropagation();
      const card = studyDeck[currentIndex];
      if (card) toggleFavorite(card.id);
    });

    document.getElementById('prevBtn').addEventListener('click', () => {
      if (currentIndex > 0) {
        currentIndex--;
        renderStudyCard();
      }
    });
    document.getElementById('nextBtn').addEventListener('click', () => {
      if (currentIndex < studyDeck.length - 1) {
        currentIndex++;
        renderStudyCard();
      }
    });

    function markCurrentCard(status) {
      const card = studyDeck[currentIndex];
      if (!card) return;
      cardStatus[card.id] = status;
      saveAll();
      showToast(status === 'known' ? `'${card.nameKo}' 외웠음으로 표시했습니다.` : `'${card.nameKo}' 다시 보기에 추가했습니다.`, status === 'known' ? 'success' : 'info');

      if (onlyUnknown && status === 'known') {
        applyFilters(true);
        return;
      }

      updateGlobalStats();
      renderListView();
      if (currentIndex < studyDeck.length - 1) {
        currentIndex++;
      }
      renderStudyCard();
    }

    document.getElementById('markKnownBtn').addEventListener('click', () => markCurrentCard('known'));
    document.getElementById('markReviewBtn').addEventListener('click', () => markCurrentCard('review'));

    // 필터 이벤트
    document.getElementById('favFilterBtn').addEventListener('click', () => {
      onlyFavorites = !onlyFavorites;
      currentIndex = 0;
      isStudyStarted = false;
      updateGlobalStats();
      applyFilters(false);
    });

    document.getElementById('onlyUnknownToggle').addEventListener('change', (e) => {
      onlyUnknown = e.target.checked;
      currentIndex = 0;
      isStudyStarted = false;
      applyFilters(false);
    });

    document.getElementById('shuffleBtn').addEventListener('click', () => {
      for (let i = studyDeck.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [studyDeck[i], studyDeck[j]] = [studyDeck[j], studyDeck[i]];
      }
      currentIndex = 0;
      renderStudyView();
      showToast('카드를 무작위로 섞었습니다.', 'info');
    });

    document.getElementById('showAllFromStudyBtn').addEventListener('click', () => {
      selectedCategory = '전체';
      onlyFavorites = false;
      onlyUnknown = false;
      rangeMin = null;
      rangeMax = null;
      document.getElementById('onlyUnknownToggle').checked = false;
      currentIndex = 0;
      updateGlobalStats();
      renderCategoryFilters();
      applyFilters(false);
    });

    // 검색 이벤트
    const searchInput = document.getElementById('searchInput');
    const clearSearchBtn = document.getElementById('clearSearchBtn');
    searchInput.addEventListener('input', (e) => {
      searchQuery = e.target.value;
      clearSearchBtn.classList.toggle('hidden', !searchQuery);
      renderListView();
    });
    clearSearchBtn.addEventListener('click', () => {
      searchQuery = '';
      searchInput.value = '';
      clearSearchBtn.classList.add('hidden');
      renderListView();
      searchInput.focus();
    });

    // 카드 목록 내 버튼 위임
    document.getElementById('cardGrid').addEventListener('click', (e) => {
      const btn = e.target.closest('button[data-action]');
      if (!btn) return;
      const { action, id } = btn.dataset;
      if (action === 'fav') toggleFavorite(id);
      if (action === 'edit') openCardModal(cards.find(c => c.id === id));
      if (action === 'delete') confirmDeleteCard(id);
    });

    // 현재 학습 카드 수정/삭제
    document.getElementById('editCurrentBtn').addEventListener('click', () => {
      const card = studyDeck[currentIndex];
      if (card) openCardModal(card);
    });
    document.getElementById('deleteCurrentBtn').addEventListener('click', () => {
      const card = studyDeck[currentIndex];
      if (card) confirmDeleteCard(card.id);
    });

    // 삭제 확인
    function confirmDeleteCard(id) {
      const target = cards.find(c => c.id === id);
      if (!target) return;
      openConfirm('카드 삭제', `'${target.symbol} (${target.nameKo})' 카드를 삭제할까요?`, () => {
        cards = cards.filter(c => c.id !== id);
        delete cardStatus[id];
        favorites.delete(id);
        saveAll();
        applyFilters(true);
        showToast('카드를 삭제했습니다.', 'info');
      });
    }

    // 카드 추가/수정 모달 제어
    const cardModal = document.getElementById('cardModal');
    const cardForm = document.getElementById('cardForm');

    function openCardModal(card = null) {
      if (card) {
        document.getElementById('cardModalTitle').textContent = '카드 수정';
        document.getElementById('editingCardId').value = card.id;
        document.getElementById('inputNumber').value = card.number;
        document.getElementById('inputSymbol').value = card.symbol;
        document.getElementById('inputNameKo').value = card.nameKo;
        document.getElementById('inputNameEn').value = card.nameEn || '';
        document.getElementById('inputCategory').value = card.category;
        document.getElementById('inputMass').value = card.mass || '';
        document.getElementById('inputOrigin').value = card.origin || '';
        document.getElementById('inputProperties').value = card.properties || '';
        document.getElementById('inputUses').value = card.uses || '';
      } else {
        document.getElementById('cardModalTitle').textContent = '새 카드 추가';
        cardForm.reset();
        document.getElementById('editingCardId').value = '';
      }
      cardModal.classList.remove('hidden');
      document.getElementById('inputNumber').focus();
    }

    function closeCardModal() {
      cardModal.classList.add('hidden');
    }

    document.getElementById('openAddModalBtn').addEventListener('click', () => openCardModal(null));
    document.getElementById('closeCardModalBtn').addEventListener('click', closeCardModal);
    document.getElementById('cancelCardModalBtn').addEventListener('click', closeCardModal);

    cardForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const editId = document.getElementById('editingCardId').value;
      const data = {
        number: Number(document.getElementById('inputNumber').value),
        symbol: document.getElementById('inputSymbol').value.trim(),
        nameKo: document.getElementById('inputNameKo').value.trim(),
        nameEn: document.getElementById('inputNameEn').value.trim(),
        category: document.getElementById('inputCategory').value,
        mass: document.getElementById('inputMass').value.trim(),
        origin: document.getElementById('inputOrigin').value.trim(),
        properties: document.getElementById('inputProperties').value.trim(),
        uses: document.getElementById('inputUses').value.trim(),
      };

      if (editId) {
        cards = cards.map(c => c.id === editId ? { ...c, ...data } : c);
        showToast('카드를 수정했습니다.', 'success');
      } else {
        const newId = 'custom-' + Date.now();
        cards.push({ id: newId, ...data });
        showToast('새 카드를 추가했습니다.', 'success');
      }
      saveAll();
      closeCardModal();
      applyFilters(Boolean(editId));
    });

    // 범위 설정 모달 제어
    const rangeModal = document.getElementById('rangeModal');
    const rangeMinInput = document.getElementById('rangeMinInput');
    const rangeMaxInput = document.getElementById('rangeMaxInput');

    function openRangeModal() {
      rangeMinInput.value = rangeMin !== null ? rangeMin : '';
      rangeMaxInput.value = rangeMax !== null ? rangeMax : '';
      rangeModal.classList.remove('hidden');
      rangeMinInput.focus();
    }

    function closeRangeModal() {
      rangeModal.classList.add('hidden');
    }

    document.getElementById('rangeFilterBtn').addEventListener('click', openRangeModal);
    document.getElementById('closeRangeModalBtn').addEventListener('click', closeRangeModal);
    document.getElementById('cancelRangeBtn').addEventListener('click', closeRangeModal);

    document.querySelectorAll('.range-preset-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const [minStr, maxStr] = btn.dataset.preset.split('-');
        rangeMinInput.value = minStr;
        rangeMaxInput.value = maxStr;
      });
    });

    document.getElementById('clearRangeBtn').addEventListener('click', () => {
      rangeMin = null;
      rangeMax = null;
      currentIndex = 0;
      isStudyStarted = false;
      updateGlobalStats();
      applyFilters(false);
      closeRangeModal();
      showToast('범위 필터를 해제했습니다.', 'info');
    });

    document.getElementById('applyRangeBtn').addEventListener('click', () => {
      const rawMin = rangeMinInput.value.trim();
      const rawMax = rangeMaxInput.value.trim();
      let minVal = rawMin === '' ? null : Math.max(1, Number(rawMin));
      let maxVal = rawMax === '' ? null : Math.max(1, Number(rawMax));
      if (minVal !== null && maxVal !== null && minVal > maxVal) {
        [minVal, maxVal] = [maxVal, minVal];
      }
      rangeMin = minVal;
      rangeMax = maxVal;
      currentIndex = 0;
      isStudyStarted = false;
      updateGlobalStats();
      applyFilters(false);
      closeRangeModal();
      if (rangeMin !== null || rangeMax !== null) {
        showToast(`범위 ${rangeMin ?? 1}~${rangeMax ?? '끝'}번으로 설정했습니다.`, 'success');
      } else {
        showToast('전체 범위로 설정했습니다.', 'info');
      }
    });

    // 기본 데이터 초기화
    document.getElementById('resetAllBtn').addEventListener('click', () => {
      openConfirm(
        '기본 데이터로 초기화',
        '추가/수정한 카드와 학습 기록, 즐겨찾기를 모두 지우고 기본 1~111번 원소로 되돌립니다.',
        () => {
          cards = structuredClone(DEFAULT_ELEMENTS);
          cardStatus = {};
          favorites = new Set();
          selectedCategory = '전체';
          onlyFavorites = false;
          onlyUnknown = false;
          rangeMin = null;
          rangeMax = null;
          searchQuery = '';
          isStudyStarted = false;
          document.getElementById('onlyUnknownToggle').checked = false;
          searchInput.value = '';
          clearSearchBtn.classList.add('hidden');
          currentIndex = 0;
          saveAll();
          renderCategoryFilters();
          applyFilters(false);
          showToast('기본 1~111번 원소로 초기화했습니다.', 'info');
        }
      );
    });

    // 키보드 단축키 (학습 모드)
    window.addEventListener('keydown', (e) => {
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes(e.target.tagName)) return;
      if (!cardModal.classList.contains('hidden') || !confirmModal.classList.contains('hidden') || !rangeModal.classList.contains('hidden')) {
        if (e.key === 'Escape') {
          closeCardModal();
          closeConfirm();
          closeRangeModal();
        }
        return;
      }
      if (currentView !== 'study' || !isStudyStarted || studyDeck.length === 0) return;

      if (e.code === 'Space') {
        e.preventDefault();
        flipCard();
      } else if (e.key === 'ArrowRight') {
        if (currentIndex < studyDeck.length - 1) {
          currentIndex++;
          renderStudyCard();
        }
      } else if (e.key === 'ArrowLeft') {
        if (currentIndex > 0) {
          currentIndex--;
          renderStudyCard();
        }
      } else if (e.key.toLowerCase() === 's') {
        const card = studyDeck[currentIndex];
        if (card) toggleFavorite(card.id);
      }
    });

    // 초기 실행
    initTheme();
    renderCategoryFilters();
    applyFilters(false);
  </script>
</body>
</html>
