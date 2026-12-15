<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>智慧備忘錄｜國際時間連動與到期提醒</title>
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts Noto Sans TC 與 Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans TC"', 'Inter', 'sans-serif'],
                        mono: ['ui-monospace', 'SFMono-Regular', 'Menlo', 'Monaco', 'Consolas', 'monospace']
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-100 text-slate-800 antialiased min-h-screen pb-16 selection:bg-indigo-100 selection:text-indigo-900">

    <!-- 頂部國際時間與狀態列 -->
    <header class="bg-gradient-to-r from-slate-900 via-indigo-950 to-slate-900 text-white shadow-lg sticky top-0 z-30">
        <div class="max-w-3xl mx-auto px-4 py-3 sm:py-4">
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
                <!-- App 標題與通知控制 -->
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-2.5">
                        <div class="w-9 h-9 rounded-xl bg-indigo-500/20 border border-indigo-400/30 flex items-center justify-center text-xl shadow-inner">
                            🗓️
                        </div>
                        <div>
                            <h1 class="text-lg sm:text-xl font-bold tracking-tight text-white">智慧備忘錄</h1>
                            <p class="text-[11px] text-indigo-300">自動校時・到期前2日提醒・逾時自動打勾</p>
                        </div>
                    </div>

                    <!-- 手機版通知與音效按鈕 -->
                    <div class="flex items-center gap-1.5 sm:hidden">
                        <button id="btnSoundMobile" onclick="toggleSound()" title="切換提醒音效" class="p-2 rounded-lg bg-white/10 hover:bg-white/20 text-sm transition">
                            🔔
                        </button>
                        <button id="btnNotifyMobile" onclick="requestNotificationPermission()" class="px-2.5 py-1.5 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-xs font-medium transition">
                            開啟通知
                        </button>
                    </div>
                </div>

                <!-- 即時雙時區時鐘 (本地時間 + 國際 UTC 時間) -->
                <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-xl px-3 py-2 flex flex-col sm:items-end justify-center">
                    <div class="flex items-center gap-1.5 text-sm sm:text-base font-bold font-mono text-emerald-300">
                        <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                        <span id="localClockDisplay">載入本地時間...</span>
                    </div>
                    <div class="text-[11px] font-mono text-slate-300 mt-0.5 flex items-center gap-1">
                        <span class="text-indigo-300 font-semibold">🌐 UTC 國際標準:</span>
                        <span id="utcClockDisplay">載入國際時間...</span>
                    </div>
                </div>
            </div>

            <!-- 桌面版通知與音效設定列 -->
            <div class="hidden sm:flex items-center justify-between mt-3 pt-2.5 border-t border-white/10 text-xs text-slate-300">
                <div class="flex items-center gap-2">
                    <span class="px-2 py-0.5 rounded-md bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">
                        ✓ 已連動系統國際時鐘
                    </span>
                    <span id="timezoneLabel" class="text-slate-400"></span>
                </div>
                <div class="flex items-center gap-2">
                    <button id="btnSoundDesktop" onclick="toggleSound()" class="px-3 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-slate-200 transition flex items-center gap-1.5">
                        <span id="soundIconDesktop">🔔</span>
                        <span id="soundTextDesktop">提醒音效：開啟</span>
                    </button>
                    <button id="btnNotifyDesktop" onclick="requestNotificationPermission()" class="px-3 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white font-medium transition shadow-sm">
                        開啟瀏覽器推播通知
                    </button>
                </div>
            </div>
        </div>
    </header>

    <main class="max-w-3xl mx-auto px-4 pt-4 sm:pt-6 space-y-5">

        <!-- 系統訊息提示條 (取代 alert) -->
        <div id="toastBanner" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-slate-900 text-white px-4 py-3 rounded-xl shadow-2xl border border-slate-700 text-sm font-medium flex items-center gap-2.5 max-w-[90vw] transition-all">
            <span id="toastIcon">ℹ️</span>
            <span id="toastMessage">訊息提示</span>
        </div>

        <!-- 🔔 到期前兩天提醒警告橫幅 (當有項目在 48 小時內到期時自動顯示) -->
        <section id="urgentAlertBanner" class="hidden bg-gradient-to-r from-amber-50 to-orange-50 border-2 border-amber-400 rounded-2xl p-4 shadow-md">
            <div class="flex items-start gap-3">
                <div class="w-10 h-10 rounded-xl bg-amber-500 text-white flex items-center justify-center text-xl shrink-0 shadow-sm animate-bounce">
                    🔔
                </div>
                <div class="flex-1 min-w-0">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <h2 class="text-base font-bold text-amber-950">
                            到期前兩天提醒！（共 <span id="urgentCount" class="text-red-600 underline">0</span> 項即將到期）
                        </h2>
                        <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-amber-200/80 text-amber-900">
                            距離截止 ≤ 48 小時
                        </span>
                    </div>
                    <p class="text-xs text-amber-800 mt-1">以下待辦事項即將在兩天內到達預定時間，請留意時間安排：</p>
                    <ul id="urgentItemsList" class="mt-2.5 space-y-1.5">
                        <!-- 動態插入兩天內到期的項目摘要 -->
                    </ul>
                </div>
            </div>
        </section>

        <!-- 新增 / 編輯備忘錄卡片 -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-4 sm:p-6">
            <div class="flex items-center justify-between mb-4">
                <h2 id="formHeading" class="text-base sm:text-lg font-bold text-slate-800 flex items-center gap-2">
                    <span class="w-2 h-5 bg-indigo-600 rounded-full inline-block"></span>
                    新增備忘事項
                </h2>
                <button id="btnCancelEdit" onclick="resetForm()" class="hidden text-xs px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-600 font-medium transition">
                    取消編輯
                </button>
            </div>

            <form id="memoForm" onsubmit="handleFormSubmit(event)" class="space-y-4">
                <input type="hidden" id="editMemoId" value="">

                <!-- 事項內容 -->
                <div>
                    <label for="memoTitle" class="block text-xs font-bold text-slate-700 mb-1.5">
                        事項內容 <span class="text-red-500">*</span>
                    </label>
                    <input
                        type="text"
                        id="memoTitle"
                        required
                        placeholder="例如：與客戶確認專案進度、繳交信用卡費..."
                        class="w-full px-3.5 py-3 rounded-xl border border-slate-300 bg-slate-50 focus:bg-white text-slate-900 placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 text-base transition"
                    >
                </div>

                <!-- 時間、地點、人 網格欄位 -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
                    <!-- 時間 -->
                    <div>
                        <label for="memoTime" class="block text-xs font-bold text-slate-700 mb-1.5">
                            🕒 時間 (日期與時刻) <span class="text-red-500">*</span>
                        </label>
                        <input
                            type="datetime-local"
                            id="memoTime"
                            required
                            class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-slate-50 focus:bg-white text-slate-900 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 text-sm transition"
                        >
                    </div>

                    <!-- 地點 -->
                    <div>
                        <label for="memoLocation" class="block text-xs font-bold text-slate-700 mb-1.5">
                            📍 地點
                        </label>
                        <input
                            type="text"
                            id="memoLocation"
                            placeholder="例如：台北101會議室 / 線上"
                            class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-slate-50 focus:bg-white text-slate-900 placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 text-sm transition"
                        >
                    </div>

                    <!-- 人 -->
                    <div>
                        <label for="memoPerson" class="block text-xs font-bold text-slate-700 mb-1.5">
                            👤 相關人員
                        </label>
                        <input
                            type="text"
                            id="memoPerson"
                            placeholder="例如：王經理、陳小姐"
                            class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-slate-50 focus:bg-white text-slate-900 placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 text-sm transition"
                        >
                    </div>
                </div>

                <!-- 快速設定時間輔助按鈕與送出按鈕 -->
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                    <div class="flex flex-wrap items-center gap-1.5 text-xs">
                        <span class="text-slate-500 font-medium">快速設時：</span>
                        <button type="button" onclick="setQuickTime(30)" class="px-2.5 py-1.5 rounded-lg bg-slate-100 hover:bg-indigo-50 hover:text-indigo-700 text-slate-600 font-medium transition">
                            +30分鐘
                        </button>
                        <button type="button" onclick="setQuickTime(60 * 24)" class="px-2.5 py-1.5 rounded-lg bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 font-medium transition">
                            明天此時 (觸發2日提醒)
                        </button>
                        <button type="button" onclick="setQuickTime(60 * 72)" class="px-2.5 py-1.5 rounded-lg bg-slate-100 hover:bg-indigo-50 hover:text-indigo-700 text-slate-600 font-medium transition">
                            3天後
                        </button>
                    </div>

                    <button
                        type="submit"
                        id="btnSubmit"
                        class="w-full sm:w-auto px-6 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 active:scale-[0.99] text-white font-bold text-sm shadow-md shadow-indigo-200 transition flex items-center justify-center gap-2"
                    >
                        <span>➕ 加入備忘錄</span>
                    </button>
                </div>
            </form>
        </section>

        <!-- 篩選分頁與批次操作列 -->
        <section class="space-y-3">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <!-- 分類標籤 -->
                <div class="flex items-center gap-1.5 overflow-x-auto pb-1 sm:pb-0 no-scrollbar" role="tablist">
                    <button onclick="setFilter('all')" id="tab-all" class="filter-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition bg-indigo-600 text-white shadow-sm">
                        全部 (<span id="count-all">0</span>)
                    </button>
                    <button onclick="setFilter('urgent')" id="tab-urgent" class="filter-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition bg-white text-slate-600 hover:bg-slate-200/70 border border-slate-200">
                        🔔 兩天內到期 (<span id="count-urgent">0</span>)
                    </button>
                    <button onclick="setFilter('active')" id="tab-active" class="filter-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition bg-white text-slate-600 hover:bg-slate-200/70 border border-slate-200">
                        ⏳ 進行中 (<span id="count-active">0</span>)
                    </button>
                    <button onclick="setFilter('completed')" id="tab-completed" class="filter-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition bg-white text-slate-600 hover:bg-slate-200/70 border border-slate-200">
                        ✅ 已完成 (<span id="count-completed">0</span>)
                    </button>
                </div>

                <!-- 清理按鈕區 -->
                <div class="flex items-center gap-2 self-end sm:self-auto">
                    <button id="btnClearSamples" onclick="clearSampleMemos()" class="hidden text-xs px-3 py-1.5 rounded-lg bg-slate-200/80 hover:bg-slate-300 text-slate-700 font-medium transition">
                        清除範例資料
                    </button>
                    <button id="btnClearCompleted" onclick="clearCompletedMemos()" class="text-xs px-3 py-1.5 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 font-medium transition">
                        清除已完成
                    </button>
                </div>
            </div>

            <!-- 備忘錄清單容器 -->
            <div id="memoListContainer" class="space-y-3">
                <!-- 由 JavaScript 動態渲染 -->
            </div>
        </section>

    </main>

    <script>
        // ==========================================
        // 全域狀態與常數設定
        // ==========================================
        const STORAGE_KEY = 'smart_memo_tw_items_v1';
        const SETTINGS_KEY = 'smart_memo_tw_settings_v1';
        const TWO_DAYS_MS = 48 * 60 * 60 * 1000; // 48 小時 (兩天) 的毫秒數

        let memos = [];
        let currentFilter = 'all';
        let soundEnabled = true;
        let audioCtx = null;
        let toastTimeout = null;

        // ==========================================
        // 初始化與資料載入
        // ==========================================
        document.addEventListener('DOMContentLoaded', () => {
            loadSettings();
            loadMemos();
            initDefaultFormTime();
            updateTimezoneDisplay();

            // 立即執行第一次時間更新與狀態檢查
            tickSystem();

            // 每秒連動國際時間並檢查到期/逾時狀態
            setInterval(tickSystem, 1000);
        });

        // 顯示使用者的本地時區名稱
        function updateTimezoneDisplay() {
            try {
                const tz = Intl.DateTimeFormat().resolvedOptions().timeZone;
                const offsetMinutes = -new Date().getTimezoneOffset();
                const offsetHours = offsetMinutes / 60;
                const sign = offsetHours >= 0 ? '+' : '';
                document.getElementById('timezoneLabel').textContent = `本地時區：${tz} (UTC${sign}${offsetHours})`;
            } catch (e) {
                document.getElementById('timezoneLabel').textContent = '';
            }
        }

        // 載入設定
        function loadSettings() {
            try {
                const saved = JSON.parse(localStorage.getItem(SETTINGS_KEY));
                if (saved && typeof saved.soundEnabled === 'boolean') {
                    soundEnabled = saved.soundEnabled;
                }
            } catch (e) {
                console.warn('無法讀取設定:', e);
            }
            updateSoundButtonUI();
            updateNotificationButtonUI();
        }

        // 儲存設定
        function saveSettings() {
            try {
                localStorage.setItem(SETTINGS_KEY, JSON.stringify({ soundEnabled }));
            } catch (e) {
                console.warn('無法儲存設定:', e);
            }
        }

        // 載入備忘錄 (若初次使用則建立 3 筆範例資料)
        function loadMemos() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw === null) {
                    seedSampleData();
                } else {
                    memos = JSON.parse(raw) || [];
                }
            } catch (e) {
                console.error('讀取備忘錄資料失敗:', e);
                memos = [];
            }
        }

        // 儲存備忘錄至 localStorage
        function saveMemos() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(memos));
            } catch (e) {
                showToast('儲存資料時發生錯誤，請檢查瀏覽器儲存空間', '⚠️');
            }
        }

        // 初次造訪預載 3 筆真實情境範例
        function seedSampleData() {
            const now = Date.now();
            memos = [
                {
                    id: 'sample-1',
                    title: '與設計團隊確認新版 App 介面定稿',
                    dueTime: new Date(now + 30 * 60 * 60 * 1000).toISOString(), // 30小時後 (觸發2天內提醒)
                    location: '台北市信義區・星巴克典藏門市',
                    person: '林總監、UI 設計師小美',
                    completed: false,
                    autoCompleted: false,
                    manualOverride: false,
                    notifiedTwoDays: false,
                    isSample: true,
                    createdAt: now - 3600000
                },
                {
                    id: 'sample-2',
                    title: '季度財務報表整理與稅務申報準備',
                    dueTime: new Date(now + 5 * 24 * 60 * 60 * 1000).toISOString(), // 5天後 (一般未來項目)
                    location: '公司 4F 財務部',
                    person: '會計師 張先生',
                    completed: false,
                    autoCompleted: false,
                    manualOverride: false,
                    notifiedTwoDays: false,
                    isSample: true,
                    createdAt: now - 7200000
                },
                {
                    id: 'sample-3',
                    title: '寄送國際快遞樣品至東京分公司',
                    dueTime: new Date(now - 2 * 60 * 60 * 1000).toISOString(), // 2小時前已過期 (展示超過時間自動打勾)
                    location: 'DHL 服務中心',
                    person: '佐藤健太 (Tokyo Office)',
                    completed: true,
                    autoCompleted: true,
                    manualOverride: false,
                    notifiedTwoDays: true,
                    isSample: true,
                    createdAt: now - 86400000
                }
            ];
            saveMemos();
        }

        // ==========================================
        // 核心計時器：國際時間同步、兩天內提醒、逾時自動打勾
        // ==========================================
        function tickSystem() {
            const now = new Date();
            const nowMs = now.getTime();

            // 1. 更新頂部本地時間與 UTC 國際時間時鐘
            updateClocks(now);

            let hasStateChanged = false;
            let newlyUrgentItems = [];

            // 2. 掃描所有備忘錄項目
            memos.forEach(item => {
                const dueMs = new Date(item.dueTime).getTime();
                const diffMs = dueMs - nowMs;

                // 規則 A：超過項目時間自動打勾
                // 若目前時間已超過預定時間 (diffMs <= 0)，且尚未完成，也未被使用者手動取消勾選
                if (diffMs <= 0 && !item.completed && !item.manualOverride) {
                    item.completed = true;
                    item.autoCompleted = true;
                    hasStateChanged = true;
                }

                // 規則 B：到期前兩天內 (0 < diffMs <= 48 小時) 觸發提醒
                if (!item.completed && diffMs > 0 && diffMs <= TWO_DAYS_MS) {
                    if (!item.notifiedTwoDays) {
                        item.notifiedTwoDays = true;
                        hasStateChanged = true;
                        newlyUrgentItems.push(item);
                    }
                }
            });

            // 若有新進入兩天內提醒區間的項目，發出音效與系統通知
            if (newlyUrgentItems.length > 0) {
                triggerTwoDayAlertEffects(newlyUrgentItems);
            }

            if (hasStateChanged) {
                saveMemos();
            }

            // 3. 重新渲染警示橫幅與清單倒數時間
            renderUrgentBanner(nowMs);
            renderMemoList(nowMs);
        }

        // 格式化並更新本地與 UTC 國際時間
        function updateClocks(now) {
            const weekDays = ['週日', '週一', '週二', '週三', '週四', '週五', '週六'];
            const pad = (n) => String(n).padStart(2, '0');

            // 本地時間
            const localStr = `${now.getFullYear()}/${pad(now.getMonth() + 1)}/${pad(now.getDate())} ${weekDays[now.getDay()]} ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
            document.getElementById('localClockDisplay').textContent = localStr;

            // 國際標準時間 (UTC)
            const utcStr = `${now.getUTCFullYear()}-${pad(now.getUTCMonth() + 1)}-${pad(now.getUTCDate())} ${pad(now.getUTCHours())}:${pad(now.getUTCMinutes())}:${pad(now.getUTCSeconds())} UTC`;
            document.getElementById('utcClockDisplay').textContent = utcStr;
        }

        // ==========================================
        // 提醒音效與瀏覽器通知
        // ==========================================
        function triggerTwoDayAlertEffects(items) {
            if (soundEnabled) {
                playGentleChime();
            }

            const firstTitle = items[0].title;
            const extraText = items.length > 1 ? ` 等 ${items.length} 項備忘` : '';
            showToast(`🔔 提醒：「${firstTitle}」${extraText}將在兩天內到期！`, '🔔');

            if ('Notification' in window && Notification.permission === 'granted') {
                try {
                    new Notification('🔔 智慧備忘錄：到期前兩天提醒', {
                        body: `「${firstTitle}」${extraText}距離預定時間已不足 48 小時！`,
                        tag: 'smart-memo-2day-alert'
                    });
                } catch (e) {
                    console.warn('發送推播通知失敗:', e);
                }
            }
        }

        // 使用 Web Audio API 產生柔和提示音 (不依賴外部音檔)
        function playGentleChime() {
            try {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                if (!AudioContextClass) return;
                if (!audioCtx) audioCtx = new AudioContextClass();
                if (audioCtx.state === 'suspended') audioCtx.resume();

                const now = audioCtx.currentTime;
                const notes = [587.33, 880]; // D5 -> A5 清脆和弦提示音

                notes.forEach((freq, idx) => {
                    const osc = audioCtx.createOscillator();
                    const gain = audioCtx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(freq, now + idx * 0.14);

                    gain.gain.setValueAtTime(0.001, now + idx * 0.14);
                    gain.gain.exponentialRampToValueAtTime(0.15, now + idx * 0.14 + 0.03);
                    gain.gain.exponentialRampToValueAtTime(0.0001, now + idx * 0.14 + 0.5);

                    osc.connect(gain);
                    gain.connect(audioCtx.destination);

                    osc.start(now + idx * 0.14);
                    osc.stop(now + idx * 0.14 + 0.55);
                });
            } catch (e) {
                console.warn('無法播放提示音效:', e);
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            saveSettings();
            updateSoundButtonUI();
            if (soundEnabled) {
                playGentleChime();
                showToast('已開啟兩天前提醒音效', '🔔');
            } else {
                showToast('已靜音提醒音效', '🔕');
            }
        }

        function updateSoundButtonUI() {
            const mobileBtn = document.getElementById('btnSoundMobile');
            const desktopIcon = document.getElementById('soundIconDesktop');
            const desktopText = document.getElementById('soundTextDesktop');

            if (soundEnabled) {
                mobileBtn.textContent = '🔔';
                desktopIcon.textContent = '🔔';
                desktopText.textContent = '提醒音效：開啟';
            } else {
                mobileBtn.textContent = '🔕';
                desktopIcon.textContent = '🔕';
                desktopText.textContent = '提醒音效：關閉';
            }
        }

        function requestNotificationPermission() {
            if (!('Notification' in window)) {
                showToast('您的瀏覽器不支援桌面/手機系統推播通知', '⚠️');
                return;
            }
            Notification.requestPermission().then(permission => {
                updateNotificationButtonUI();
                if (permission === 'granted') {
                    showToast('已成功開啟到期前兩天系統推播通知！', '✅');
                    playGentleChime();
                } else {
                    showToast('您未允許通知權限，仍可透過網頁頂部橫幅查看提醒', 'ℹ️');
                }
            });
        }

        function updateNotificationButtonUI() {
            const btnM = document.getElementById('btnNotifyMobile');
            const btnD = document.getElementById('btnNotifyDesktop');
            if (!('Notification' in window)) {
                btnM.style.display = 'none';
                btnD.style.display = 'none';
                return;
            }
            if (Notification.permission === 'granted') {
                btnM.textContent = '通知已開';
                btnM.className = 'px-2.5 py-1.5 rounded-lg bg-emerald-600/80 text-white text-xs font-medium';
                btnD.textContent = '✓ 系統推播通知已啟用';
                btnD.className = 'px-3 py-1 rounded-lg bg-emerald-600/80 text-white font-medium';
            }
        }

        // ==========================================
        // 表單操作 (新增、編輯、快速時間設定)
        // ==========================================
        function initDefaultFormTime() {
            setQuickTime(60); // 預設為 1 小時後
        }

        // 將 Date 物件轉為 datetime-local 所需的本地字串 (YYYY-MM-DDTHH:mm)
        function toLocalDateTimeInputValue(date) {
            const pad = (n) => String(n).padStart(2, '0');
            return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}T${pad(date.getHours())}:${pad(date.getMinutes())}`;
        }

        function setQuickTime(minutesToAdd) {
            const target = new Date(Date.now() + minutesToAdd * 60 * 1000);
            document.getElementById('memoTime').value = toLocalDateTimeInputValue(target);
        }

        function handleFormSubmit(event) {
            event.preventDefault();

            const editId = document.getElementById('editMemoId').value.trim();
            const title = document.getElementById('memoTitle').value.trim();
            const timeVal = document.getElementById('memoTime').value;
            const location = document.getElementById('memoLocation').value.trim();
            const person = document.getElementById('memoPerson').value.trim();

            if (!title || !timeVal) {
                showToast('請填寫事項內容與預定時間', '⚠️');
                return;
            }

            const dueDate = new Date(timeVal);
            if (isNaN(dueDate.getTime())) {
                showToast('時間格式不正確，請重新選擇', '⚠️');
                return;
            }

            const nowMs = Date.now();
            const isPast = dueDate.getTime() <= nowMs;

            if (editId) {
                // 更新現有項目
                const index = memos.findIndex(m => m.id === editId);
                if (index !== -1) {
                    memos[index] = {
                        ...memos[index],
                        title,
                        dueTime: dueDate.toISOString(),
                        location,
                        person,
                        // 重新設定時間時，重置自動打勾與提醒狀態
                        completed: isPast ? true : false,
                        autoCompleted: isPast ? true : false,
                        manualOverride: false,
                        notifiedTwoDays: false,
                        isSample: false
                    };
                    showToast('備忘錄已更新！', '✅');
                }
            } else {
                // 新增項目
                const newItem = {
                    id: 'memo-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6),
                    title,
                    dueTime: dueDate.toISOString(),
                    location,
                    person,
                    completed: isPast ? true : false,
                    autoCompleted: isPast ? true : false,
                    manualOverride: false,
                    notifiedTwoDays: false,
                    isSample: false,
                    createdAt: nowMs
                };
                memos.unshift(newItem);
                showToast(isPast ? '已加入備忘（因時間已過，系統已自動打勾）' : '已成功加入備忘錄！', '✅');
            }

            saveMemos();
            resetForm();
            tickSystem();
        }

        function editMemo(id) {
            const item = memos.find(m => m.id === id);
            if (!item) return;

            document.getElementById('editMemoId').value = item.id;
            document.getElementById('memoTitle').value = item.title;
            document.getElementById('memoTime').value = toLocalDateTimeInputValue(new Date(item.dueTime));
            document.getElementById('memoLocation').value = item.location || '';
            document.getElementById('memoPerson').value = item.person || '';

            document.getElementById('formHeading').innerHTML = `
                <span class="w-2 h-5 bg-amber-500 rounded-full inline-block"></span>
                編輯備忘事項
            `;
            document.getElementById('btnSubmit').innerHTML = `<span>💾 儲存變更</span>`;
            document.getElementById('btnSubmit').classList.replace('bg-indigo-600', 'bg-amber-600');
            document.getElementById('btnSubmit').classList.replace('hover:bg-indigo-700', 'hover:bg-amber-700');
            document.getElementById('btnCancelEdit').classList.remove('hidden');

            // 平滑捲動至表單頂部
            window.scrollTo({ top: 0, behavior: 'smooth' });
            document.getElementById('memoTitle').focus();
        }

        function resetForm() {
            document.getElementById('memoForm').reset();
            document.getElementById('editMemoId').value = '';
            initDefaultFormTime();

            document.getElementById('formHeading').innerHTML = `
                <span class="w-2 h-5 bg-indigo-600 rounded-full inline-block"></span>
                新增備忘事項
            `;
            document.getElementById('btnSubmit').innerHTML = `<span>➕ 加入備忘錄</span>`;
            document.getElementById('btnSubmit').classList.replace('bg-amber-600', 'bg-indigo-600');
            document.getElementById('btnSubmit').classList.replace('hover:bg-amber-700', 'hover:bg-indigo-700');
            document.getElementById('btnCancelEdit').classList.add('hidden');
        }

        // ==========================================
        // 勾選完成、刪除與批次清理
        // ==========================================
        function toggleMemoComplete(id) {
            const item = memos.find(m => m.id === id);
            if (!item) return;

            const nowMs = Date.now();
            const dueMs = new Date(item.dueTime).getTime();
            const isExpired = dueMs <= nowMs;

            item.completed = !item.completed;

            if (item.completed) {
                // 使用者手動勾選完成
                item.autoCompleted = false;
                item.manualOverride = false;
                showToast('已標記為完成！', '✅');
            } else {
                // 使用者取消勾選
                item.autoCompleted = false;
                // 若該項目已超過預定時間，設定 manualOverride 避免下一秒又被系統自動打勾
                item.manualOverride = isExpired ? true : false;
                showToast(isExpired ? '已取消勾選（已解除逾時自動鎖定）' : '已恢復為進行中', '↩️');
            }

            saveMemos();
            tickSystem();
        }

        function deleteMemo(id) {
            memos = memos.filter(m => m.id !== id);
            saveMemos();
            tickSystem();
            showToast('已刪除該筆備忘事項', '🗑️');
        }

        function clearCompletedMemos() {
            const completedCount = memos.filter(m => m.completed).length;
            if (completedCount === 0) {
                showToast('目前沒有已完成的項目可清除', 'ℹ️');
                return;
            }
            memos = memos.filter(m => !m.completed);
            saveMemos();
            tickSystem();
            showToast(`已清除 ${completedCount} 筆已完成項目`, '🧹');
        }

        function clearSampleMemos() {
            memos = memos.filter(m => !m.isSample);
            saveMemos();
            tickSystem();
            showToast('已清除所有範例資料', '✨');
        }

        // ==========================================
        // 篩選與UI渲染
        // ==========================================
        function setFilter(filterName) {
            currentFilter = filterName;

            // 更新分頁按鈕樣式
            document.querySelectorAll('.filter-tab').forEach(btn => {
                btn.className = 'filter-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition bg-white text-slate-600 hover:bg-slate-200/70 border border-slate-200';
            });
            const activeTab = document.getElementById(`tab-${filterName}`);
            if (activeTab) {
                activeTab.className = 'filter-tab px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold whitespace-nowrap transition bg-indigo-600 text-white shadow-sm';
            }

            renderMemoList(Date.now());
        }

        // 渲染頂部「到期前兩天提醒」橫幅
        function renderUrgentBanner(nowMs) {
            const banner = document.getElementById('urgentAlertBanner');
            const listEl = document.getElementById('urgentItemsList');
            const countEl = document.getElementById('urgentCount');

            const urgentItems = memos
                .filter(m => {
                    const diff = new Date(m.dueTime).getTime() - nowMs;
                    return !m.completed && diff > 0 && diff <= TWO_DAYS_MS;
                })
                .sort((a, b) => new Date(a.dueTime) - new Date(b.dueTime));

            if (urgentItems.length === 0) {
                banner.classList.add('hidden');
                return;
            }

            banner.classList.remove('hidden');
            countEl.textContent = urgentItems.length;

            listEl.innerHTML = urgentItems.map(item => {
                const diffMs = new Date(item.dueTime).getTime() - nowMs;
                const countdownText = formatCountdown(diffMs);
                const metaParts = [];
                if (item.location) metaParts.push(`📍 ${escapeHtml(item.location)}`);
                if (item.person) metaParts.push(`👤 ${escapeHtml(item.person)}`);
                const metaStr = metaParts.length > 0 ? `<span class="text-amber-700/90 text-xs ml-2">(${metaParts.join('・')})</span>` : '';

                return `
                    <li class="bg-white/90 border border-amber-300/80 rounded-xl px-3 py-2 flex flex-col sm:flex-row sm:items-center justify-between gap-1 text-sm">
                        <div class="font-bold text-slate-900 truncate">
                            • ${escapeHtml(item.title)} ${metaStr}
                        </div>
                        <div class="text-xs font-mono font-bold text-red-600 bg-red-50 border border-red-200 px-2 py-0.5 rounded-md self-start sm:self-auto shrink-0">
                            ⏳ ${countdownText}
                        </div>
                    </li>
                `;
            }).join('');
        }

        // 渲染備忘錄主清單
        function renderMemoList(nowMs) {
            const container = document.getElementById('memoListContainer');

            // 計算各分類數量
            const urgentCount = memos.filter(m => {
                const diff = new Date(m.dueTime).getTime() - nowMs;
                return !m.completed && diff > 0 && diff <= TWO_DAYS_MS;
            }).length;
            const activeCount = memos.filter(m => !m.completed).length;
            const completedCount = memos.filter(m => m.completed).length;
            const hasSamples = memos.some(m => m.isSample);

            document.getElementById('count-all').textContent = memos.length;
            document.getElementById('count-urgent').textContent = urgentCount;
            document.getElementById('count-active').textContent = activeCount;
            document.getElementById('count-completed').textContent = completedCount;

            // 控制清除範例按鈕顯示
            const btnClearSamples = document.getElementById('btnClearSamples');
            if (hasSamples) {
                btnClearSamples.classList.remove('hidden');
            } else {
                btnClearSamples.classList.add('hidden');
            }

            // 篩選項目
            let filtered = memos.filter(m => {
                const diff = new Date(m.dueTime).getTime() - nowMs;
                if (currentFilter === 'urgent') return !m.completed && diff > 0 && diff <= TWO_DAYS_MS;
                if (currentFilter === 'active') return !m.completed;
                if (currentFilter === 'completed') return m.completed;
                return true;
            });

            // 排序：未完成在上方（依到期時間由近到遠），已完成在下方（依時間由新到舊）
            filtered.sort((a, b) => {
                if (a.completed !== b.completed) {
                    return a.completed ? 1 : -1;
                }
                const timeA = new Date(a.dueTime).getTime();
                const timeB = new Date(b.dueTime).getTime();
                return a.completed ? timeB - timeA : timeA - timeB;
            });

            if (filtered.length === 0) {
                const emptyMessages = {
                    all: '目前還沒有任何備忘事項，請在上方表單新增一筆吧！',
                    urgent: '太棒了！目前沒有在兩天內即將到期的項目。',
                    active: '目前沒有進行中的待辦事項。',
                    completed: '目前尚未有已完成的備忘紀錄。'
                };
                container.innerHTML = `
                    <div class="bg-white rounded-2xl border border-dashed border-slate-300 p-10 text-center">
                        <div class="text-4xl mb-2">📝</div>
                        <p class="text-sm font-medium text-slate-500">${emptyMessages[currentFilter]}</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(item => {
                const dueDate = new Date(item.dueTime);
                const diffMs = dueDate.getTime() - nowMs;
                const isUrgent = !item.completed && diffMs > 0 && diffMs <= TWO_DAYS_MS;
                const isOverdueUnchecked = !item.completed && diffMs <= 0;

                // 卡片外框與背景樣式
                let cardClasses = 'bg-white border-slate-200/90 hover:border-indigo-300';
                if (item.completed) {
                    cardClasses = 'bg-slate-50/90 border-slate-200/80 opacity-80';
                } else if (isUrgent) {
                    cardClasses = 'bg-amber-50/40 border-amber-400 ring-1 ring-amber-300/60 shadow-sm';
                } else if (isOverdueUnchecked) {
                    cardClasses = 'bg-rose-50/40 border-rose-300';
                }

                // 狀態徽章
                let statusBadge = '';
                if (item.completed && item.autoCompleted) {
                    statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800 border border-emerald-200">⏰ 已過時間自動打勾</span>`;
                } else if (item.completed) {
                    statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-slate-200 text-slate-700">✓ 已手動完成</span>`;
                } else if (isUrgent) {
                    statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-500 text-white shadow-xs">🔔 到期前兩天提醒・${formatCountdown(diffMs)}</span>`;
                } else if (isOverdueUnchecked) {
                    statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-100 text-rose-800 border border-rose-200">⚠️ 已逾時（手動保留未勾選）</span>`;
                } else {
                    statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-medium bg-indigo-50 text-indigo-700 border border-indigo-100">⏳ ${formatCountdown(diffMs)}</span>`;
                }

                const sampleTag = item.isSample
                    ? `<span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-slate-200/80 text-slate-600">範例</span>`
                    : '';

                return `
                    <article class="rounded-2xl border p-4 transition-all ${cardClasses}">
                        <div class="flex items-start gap-3.5">
                            <!-- 大尺寸觸控打勾框 -->
                            <button
                                type="button"
                                onclick="toggleMemoComplete('${item.id}')"
                                aria-label="${item.completed ? '取消完成' : '標記完成'}"
                                class="mt-0.5 w-7 h-7 rounded-xl border-2 flex items-center justify-center shrink-0 transition cursor-pointer ${
                                    item.completed
                                        ? 'bg-emerald-500 border-emerald-500 text-white shadow-xs'
                                        : isUrgent
                                            ? 'border-amber-500 bg-white hover:bg-amber-50'
                                            : 'border-slate-300 bg-white hover:border-indigo-500'
                                }"
                            >
                                ${item.completed ? '<svg class="w-4 h-4 stroke-[3]" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>' : ''}
                            </button>

                            <!-- 備忘錄主要內容區 -->
                            <div class="flex-1 min-w-0">
                                <!-- 狀態標籤列 -->
                                <div class="flex flex-wrap items-center gap-1.5 mb-1.5">
                                    ${statusBadge}
                                    ${sampleTag}
                                </div>

                                <!-- 事項標題 -->
                                <h3 class="text-base sm:text-lg font-bold break-words leading-snug ${
                                    item.completed ? 'line-through text-slate-400' : 'text-slate-900'
                                }">
                                    ${escapeHtml(item.title)}
                                </h3>

                                <!-- 時間、地點、人 資訊標籤 -->
                                <div class="mt-2.5 flex flex-wrap items-center gap-2 text-xs sm:text-sm">
                                    <!-- 🕒 時間 -->
                                    <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg ${
                                        item.completed ? 'bg-slate-100 text-slate-500' : 'bg-slate-100 text-slate-800 font-medium'
                                    }">
                                        <span>🕒</span>
                                        <span>${formatFullDateTime(dueDate)}</span>
                                    </div>

                                    <!-- 📍 地點 -->
                                    ${item.location ? `
                                        <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg ${
                                            item.completed ? 'bg-slate-100 text-slate-500' : 'bg-sky-50 text-sky-900 border border-sky-100 font-medium'
                                        }">
                                            <span>📍</span>
                                            <span>${escapeHtml(item.location)}</span>
                                        </div>
                                    ` : ''}

                                    <!-- 👤 人 -->
                                    ${item.person ? `
                                        <div class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg ${
                                            item.completed ? 'bg-slate-100 text-slate-500' : 'bg-purple-50 text-purple-900 border border-purple-100 font-medium'
                                        }">
                                            <span>👤</span>
                                            <span>${escapeHtml(item.person)}</span>
                                        </div>
                                    ` : ''}
                                </div>
                            </div>

                            <!-- 編輯與刪除按鈕 -->
                            <div class="flex flex-col sm:flex-row items-center gap-1 shrink-0">
                                <button
                                    type="button"
                                    onclick="editMemo('${item.id}')"
                                    title="編輯項目"
                                    class="p-2 rounded-xl text-slate-400 hover:text-indigo-600 hover:bg-indigo-50 transition"
                                >
                                    ✏️
                                </button>
                                <button
                                    type="button"
                                    onclick="deleteMemo('${item.id}')"
                                    title="刪除項目"
                                    class="p-2 rounded-xl text-slate-400 hover:text-rose-600 hover:bg-rose-50 transition"
                                >
                                    🗑️
                                </button>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        // ==========================================
        // 輔助工具函式
        // ==========================================
        function formatFullDateTime(date) {
            const weekDays = ['週日', '週一', '週二', '週三', '週四', '週五', '週六'];
            const pad = (n) => String(n).padStart(2, '0');
            return `${date.getFullYear()}/${pad(date.getMonth() + 1)}/${pad(date.getDate())} (${weekDays[date.getDay()]}) ${pad(date.getHours())}:${pad(date.getMinutes())}`;
        }

        function formatCountdown(diffMs) {
            if (diffMs <= 0) return '已到期';
            const totalSeconds = Math.floor(diffMs / 1000);
            const days = Math.floor(totalSeconds / 86400);
            const hours = Math.floor((totalSeconds % 86400) / 3600);
            const minutes = Math.floor((totalSeconds % 3600) / 60);
            const seconds = totalSeconds % 60;

            if (days > 0) {
                return `剩餘 ${days} 天 ${hours} 小時 ${minutes} 分`;
            }
            if (hours > 0) {
                return `剩餘 ${hours} 小時 ${minutes} 分 ${seconds} 秒`;
            }
            return `剩餘 ${minutes} 分 ${seconds} 秒`;
        }

        function escapeHtml(str) {
            if (!str) return '';
            return str
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function showToast(message, icon = 'ℹ️') {
            const banner = document.getElementById('toastBanner');
            document.getElementById('toastMessage').textContent = message;
            document.getElementById('toastIcon').textContent = icon;

            banner.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                banner.classList.add('hidden');
            }, 3500);
        }
    </script>
</body>
</html>
