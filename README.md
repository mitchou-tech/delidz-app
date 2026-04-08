<!DOCTYPE html>
<html lang="ar" dir="rtl" id="htmlTag">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DeliDZ | ديلي ديزاد</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap');
        
        * { touch-action: manipulation; }
        
        body { 
            font-family: 'Cairo', sans-serif; 
            color: #1e293b;
            min-height: 100vh;
            overflow-x: hidden;
            margin: 0;
            background-color: #f8fafc;
            scroll-behavior: smooth;
            transition: background-color 0.3s, color 0.3s;
        }

        /* --- Dark Mode Styles --- */
        body.dark-mode { background-color: #0f172a !important; color: #f8fafc !important; }
        body.dark-mode .glass-card, body.dark-mode .bg-white { background-color: #1e293b !important; border-color: #334155 !important; color: #f8fafc !important; }
        body.dark-mode .text-slate-800, body.dark-mode .text-slate-900 { color: #f1f5f9 !important; }
        body.dark-mode .text-slate-700, body.dark-mode .text-slate-600 { color: #cbd5e1 !important; }
        body.dark-mode .text-slate-500 { color: #94a3b8 !important; }
        body.dark-mode .bg-slate-50, body.dark-mode .bg-slate-100 { background-color: #0f172a !important; border-color: #1e293b !important; }
        body.dark-mode input, body.dark-mode textarea { background-color: #0f172a !important; color: #f8fafc !important; border-color: #334155 !important; }
        body.dark-mode nav, body.dark-mode #mainNavTabs { background-color: rgba(30, 41, 59, 0.95) !important; border-color: #334155 !important; }
        body.dark-mode .food-card { background-color: #1e293b !important; border-color: #334155 !important; }
        
        /* --- Custom Autocomplete Map Styles --- */
        .map-results-container {
            position: absolute; top: 100%; left: 0; right: 0; background: white; z-index: 50;
            border-radius: 1rem; box-shadow: 0 10px 25px rgba(0,0,0,0.1); border: 1px solid #e2e8f0;
            max-height: 200px; overflow-y: auto; display: none; margin-top: 4px;
        }
        body.dark-mode .map-results-container { background: #1e293b; border-color: #334155; box-shadow: 0 10px 25px rgba(0,0,0,0.5); }
        .map-results-container.show { display: block; animation: slideDown 0.2s ease-out; }
        @keyframes slideDown { from { opacity: 0; transform: translateY(-10px); } to { opacity: 1; transform: translateY(0); } }
        
        /* --- Skeleton Loading Styles --- */
        .skeleton-box {
            background: linear-gradient(90deg, #f1f5f9 25%, #e2e8f0 50%, #f1f5f9 75%);
            background-size: 200% 100%;
            animation: skeleton-loading 1.5s infinite linear;
            border-radius: 1rem;
        }
        body.dark-mode .skeleton-box {
            background: linear-gradient(90deg, #1e293b 25%, #334155 50%, #1e293b 75%);
            background-size: 200% 100%;
        }
        body { 
    font-family: 'Cairo', sans-serif; 
    color: #1e293b;
    min-height: 100vh;
    overflow-x: hidden;
    margin: 0;
    background-color: #f8fafc;
    scroll-behavior: smooth;
    transition: background-color 0.3s, color 0.3s;
    overscroll-behavior-y: none; /* هذا السطر يمنع تحديث الصفحة عند السحب للأسفل */
}

/* وأضف هذا أيضاً لضمان عدم حدوثها في شاشة الترحيب */
#welcomeScreen {
    overscroll-behavior-y: none;
}
        @keyframes skeleton-loading {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }
        /* ------------------------ */

        .fade-transition { transition: opacity 0.4s cubic-bezier(0.4, 0, 0.2, 1), transform 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
        .fade-out { opacity: 0; transform: scale(0.96) translateY(10px); pointer-events: none; }
        .fade-in { opacity: 1; transform: scale(1) translateY(0); }

        .bg-premium {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 50%, #0f172a 100%);
            position: relative;
        }
        
        .bg-premium::before {
            content: '';
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at top right, rgba(207, 181, 59, 0.15), transparent 60%),
                        radial-gradient(circle at bottom left, rgba(16, 185, 129, 0.1), transparent 60%);
            pointer-events: none;
        }

        .text-gold-gradient {
            background: linear-gradient(to right, #D4AF37, #FFF2CD, #AA771C, #FBF5B7, #D4AF37);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-size: 200% auto;
            animation: shineText 3s linear infinite;
        }
        
        .text-silver-gradient {
            background: linear-gradient(to right, #e2e8f0, #ffffff, #94a3b8, #f1f5f9, #e2e8f0);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-size: 200% auto;
            animation: shineText 4s linear infinite reverse;
        }
        
        @keyframes shineText { to { background-position: 200% center; } }

        .glass-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.8);
            box-shadow: 0 10px 40px -10px rgba(0, 0, 0, 0.08);
            border-radius: 1.5rem;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .icon-bounce { animation: bounceIcon 2.5s infinite cubic-bezier(0.28, 0.84, 0.42, 1); }
        @keyframes bounceIcon { 
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); } 
            40% { transform: translateY(-8px); } 
            60% { transform: translateY(-4px); } 
        }

        .notification-badge {
            position: absolute;
            top: -2px;
            right: 8px;
            width: 12px;
            height: 12px;
            background-color: #ef4444;
            border-radius: 50%;
            border: 2px solid white;
            animation: pulse-red 2s infinite;
        }
        
        @keyframes pulse-red {
            0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.7); }
            70% { box-shadow: 0 0 0 8px rgba(239, 68, 68, 0); }
            100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
        }

        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }

        .chat-bubble-me { background: linear-gradient(135deg, #f8fafc, #ffffff); border: 1px solid #e2e8f0; border-radius: 1.5rem 1.5rem 0 1.5rem; box-shadow: 0 4px 15px rgba(0,0,0,0.03); color:#1e293b; }
        .chat-bubble-other { background: linear-gradient(135deg, #D4AF37, #fef08a); border: 1px solid #AA771C; border-radius: 1.5rem 1.5rem 1.5rem 0; color: #1e293b; box-shadow: 0 4px 15px rgba(212,175,55,0.15); }
        body.dark-mode .chat-bubble-me { background: linear-gradient(135deg, #1e293b, #0f172a); border-color:#334155; color:#f8fafc;}

        #firebaseLoader { position: fixed; inset: 0; background: #0f172a; z-index: 9999; display: flex; justify-content: center; align-items: center; flex-direction: column; color: white; transition: opacity 0.5s; }
        .spinner { border: 4px solid rgba(255,255,255,0.1); border-left-color: #D4AF37; border-radius: 50%; width: 60px; height: 60px; animation: spin 1s cubic-bezier(0.4, 0, 0.2, 1) infinite; margin-bottom: 1.5rem; }
        @keyframes spin { to { transform: rotate(360deg); } }
        
        .logo-container {
            position: relative;
            width: 130px;
            height: 130px;
            background: linear-gradient(135deg, #D4AF37, #fef08a);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 15px 35px rgba(212, 175, 55, 0.4), inset 0 0 20px rgba(255,255,255,0.9);
            border: 4px solid #1e293b;
            z-index: 10;
        }
        
        .dz-flag { position: absolute; bottom: -2px; right: -2px; z-index: 20; transform: rotate(-10deg); }
        
        .scroll-btns { position: fixed; bottom: 5rem; rtl:left-4 ltr:right-4; z-index: 50; display: flex; flex-direction: column; gap: 0.5rem; transition: opacity 0.3s; opacity: 0; pointer-events: none; }
        .scroll-btns.visible { opacity: 1; pointer-events: auto; }
        .scroll-btn { width: 50px; height: 50px; background: #10b981; color: white; border-radius: 50%; display: flex; justify-content: center; align-items: center; box-shadow: 0 10px 25px rgba(16,185,129,0.4); transition: all 0.2s; border: 2px solid white; z-index: 9999; }
        .scroll-btn:active { transform: scale(0.9) translateY(4px); }
        
        .qr-top-left {
            position: absolute;
            top: 1rem;
            left: 1rem;
            background: rgba(255,255,255,0.95);
            padding: 8px;
            border-radius: 1.2rem;
            box-shadow: 0 15px 30px rgba(0,0,0,0.2), inset 0 0 0 1px rgba(255,255,255,0.5);
            z-index: 50;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .qr-top-left:hover { transform: scale(1.08) rotate(2deg); }
        
        #welcomeQrCode img { border-radius: 0.2rem !important; padding: 4px; background: #ffffff; width: 100%; height: auto; }

        .plan-card { transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); cursor: pointer; border: 2px solid transparent; border-radius: 1.5rem; }
        .plan-card:hover { transform: translateY(-4px); box-shadow: 0 12px 25px rgba(0,0,0,0.05); }
        .plan-card.active { border-color: #D4AF37; background: #fffbeb; transform: scale(1.03); box-shadow: 0 15px 30px rgba(212,175,55,0.2); }

        @keyframes superPulse {
            0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.5); }
            50% { transform: scale(1.02); box-shadow: 0 0 0 30px rgba(16, 185, 129, 0); }
            100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
        }
        .new-order-popup { 
            animation: superPulse 2.5s infinite; 
            background: linear-gradient(135deg, #ffffff 0%, #f0fdf4 100%);
            border-radius: 2rem;
        }
        
        .food-card { background: #fff; border-radius: 1.5rem; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.04); transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); border: 1px solid rgba(0,0,0,0.02); }
        .food-card:hover { transform: translateY(-5px); box-shadow: 0 20px 40px rgba(249, 115, 22, 0.12); border-color: #fdba74; }
        
        .btn-modern { transition: all 0.2s ease; }
        .btn-modern:active { transform: scale(0.96); }
        
        .swal-golden-welcome {
            background: linear-gradient(135deg, #FFF2CD, #FBF5B7, #FFF2CD) !important;
            border: 4px solid #D4AF37 !important;
            border-radius: 2rem !important;
            box-shadow: 0 20px 50px rgba(212, 175, 55, 0.3) !important;
        }
    </style>
</head>
<body class="pb-10 selection:bg-yellow-400 selection:text-slate-900">

    <div id="firebaseLoader">
        <div class="spinner"></div>
        <p class="text-2xl font-black text-gold-gradient tracking-wider mb-2">DeliDZ</p>
        <p class="text-sm font-bold text-slate-400 bg-slate-800/50 px-4 py-1.5 rounded-full">جاري الاتصال بالسيرفر...</p>
    </div>

    <div class="scroll-btns" id="scrollControls">
        <button onclick="scrollToTopApp()" class="scroll-btn"><i data-lucide="chevron-up" class="w-6 h-6"></i></button>
        <button onclick="scrollToBottomApp()" class="scroll-btn"><i data-lucide="chevron-down" class="w-6 h-6"></i></button>
    </div>

    <div id="newOrderAlert" class="fixed inset-0 z-[110] hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-md transition-opacity"></div>

    <div id="welcomeScreen" class="fixed inset-0 z-[100] hidden flex-col items-center justify-start pt-16 pb-10 px-4 bg-premium fade-transition fade-in overflow-y-auto overflow-x-hidden">
        
        <div class="qr-top-left">
            <div id="welcomeQrCode"></div>
            <span class="text-[9px] font-black text-slate-800 uppercase tracking-widest mt-1.5">Scan Me</span>
        </div>

        <div class="absolute top-4 right-4 flex bg-white/10 rounded-xl p-1 shadow-sm backdrop-blur-md border border-white/20 z-10">
            <button onclick="setLanguage('ar'); window.triggerHaptic('light');" id="langArBtn" class="px-4 py-1.5 text-xs font-black rounded-lg bg-gradient-to-r from-yellow-400 to-yellow-500 text-slate-900 shadow-sm transition-all">عربي</button>
            <button onclick="setLanguage('fr'); window.triggerHaptic('light');" id="langFrBtn" class="px-4 py-1.5 text-xs font-black rounded-lg text-white hover:bg-white/20 transition-all">Fr</button>
        </div>

        <div class="mb-8 mt-4 flex flex-col items-center z-10 relative cursor-pointer select-none">
            <div class="logo-container mb-6">
                <i id="welcomeLogoIcon" data-lucide="truck" class="w-16 h-16 text-slate-900 icon-bounce"></i>
                <img src="https://flagcdn.com/w80/dz.png" alt="Algeria Flag" class="dz-flag w-12 h-8 rounded-lg shadow-lg border-2 border-white">
            </div>
            <h1 class="text-5xl md:text-6xl font-black text-gold-gradient drop-shadow-2xl tracking-wider app-name-dynamic mb-2">ديلي ديزاد</h1>
            <h2 class="text-xl font-bold text-silver-gradient tracking-widest mb-4">DeliDZ</h2>
            <p class="text-slate-900 font-black text-sm bg-gradient-to-r from-yellow-300 to-yellow-500 px-6 py-2 rounded-full shadow-[0_10px_30px_rgba(212,175,55,0.4)] border border-yellow-200" data-i18n="slogan">اطلب، يوصلك لباب الدار</p>
        </div>

        <div class="w-full max-w-sm space-y-4 z-10 mb-8">
            <button onclick="promptLogin('food_user')" class="btn-modern w-full glass-card p-4 flex items-center gap-4 cursor-pointer group hover:bg-white/95 border-2 border-orange-400/50 shadow-[0_15px_35px_rgba(249,115,22,0.15)] bg-gradient-to-br from-white/90 to-orange-50/80">
                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-orange-400 to-red-500 flex items-center justify-center shadow-inner border border-orange-300 group-hover:scale-110 group-hover:rotate-6 transition-all flex-shrink-0">
                    <i data-lucide="pizza" class="w-7 h-7 text-white"></i>
                </div>
                <div class="text-start flex-1">
                    <h2 class="text-2xl font-black text-orange-600 mb-0.5">اطلب أكل 🍔</h2>
                    <p class="text-[11px] font-bold text-orange-800/70">مطاعم ووجبات جاهزة للتوصيل!</p>
                </div>
                <div class="w-8 h-8 rounded-full bg-orange-100 flex items-center justify-center text-orange-500 group-hover:bg-orange-500 group-hover:text-white transition-colors">
                    <i data-lucide="arrow-left" class="w-4 h-4 rtl:rotate-0 ltr:rotate-180"></i>
                </div>
            </button>

            <button onclick="promptLogin('distributor')" class="btn-modern w-full glass-card p-4 flex items-center gap-4 cursor-pointer group hover:bg-white/95 border-2 border-transparent hover:border-yellow-400/50 hover:shadow-[0_15px_35px_rgba(212,175,55,0.15)]">
                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-slate-700 to-slate-900 flex items-center justify-center shadow-inner border border-slate-600 group-hover:from-yellow-400 group-hover:to-yellow-600 transition-all flex-shrink-0 group-hover:scale-110 group-hover:-rotate-6">
                    <i data-lucide="bike" class="w-7 h-7 text-white"></i>
                </div>
                <div class="text-start flex-1">
                    <h2 class="text-xl font-black text-slate-800 group-hover:text-yellow-600 transition-colors" data-i18n="dist_btn">دخول كموزع</h2>
                    <p class="text-[11px] font-bold text-slate-500" data-i18n="dist_desc">تصفح الطلبيات وابدأ العمل.</p>
                </div>
                <div class="w-8 h-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 group-hover:bg-yellow-100 group-hover:text-yellow-600 transition-colors">
                    <i data-lucide="arrow-left" class="w-4 h-4 rtl:rotate-0 ltr:rotate-180"></i>
                </div>
            </button>
            
            <button onclick="promptLogin('shop')" class="btn-modern w-full glass-card p-4 flex items-center gap-4 cursor-pointer group hover:bg-white/95 border-2 border-transparent hover:border-emerald-400/50 hover:shadow-[0_15px_35px_rgba(16,185,129,0.15)]">
                <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-slate-700 to-slate-900 flex items-center justify-center shadow-inner border border-slate-600 group-hover:from-emerald-400 group-hover:to-emerald-600 transition-all flex-shrink-0 group-hover:scale-110 group-hover:rotate-6">
                    <i data-lucide="store" class="w-7 h-7 text-white"></i>
                </div>
                <div class="text-start flex-1">
                    <h2 class="text-xl font-black text-slate-800 group-hover:text-emerald-600 transition-colors" data-i18n="shop_btn">دخول كزبون / محل</h2>
                    <p class="text-[11px] font-bold text-slate-500">نشر طرود، مبيعات، أو إنشاء مطعم.</p>
                </div>
                <div class="w-8 h-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 group-hover:bg-emerald-100 group-hover:text-emerald-600 transition-colors">
                    <i data-lucide="arrow-left" class="w-4 h-4 rtl:rotate-0 ltr:rotate-180"></i>
                </div>
            </button>
        </div>

        <div class="w-full max-w-md glass-card p-6 space-y-5 z-10 text-right border border-yellow-400/30 shadow-[0_20px_50px_rgba(212,175,55,0.15)]">
            <h3 class="font-black text-xl text-center flex items-center justify-center gap-2 text-gold-gradient drop-shadow-md">منصة توصيل عصرية <img src="https://flagcdn.com/w40/dz.png" class="w-6 h-4 rounded shadow-sm border border-slate-300"></h3>
            <p class="text-xs leading-relaxed font-black mb-4 text-center px-2 text-slate-700">
                🚀 الأقوى والأسرع في الجزائر!<br>
                <span class="text-yellow-600">تجربة مستخدم لا مثيل لها</span>، نجمع الموزعين، المتاجر والمطاعم في بيئة ذكية، سهلة، ومربحة.
            </p>
            
            <div class="flex justify-around items-center text-center px-1 border-t border-slate-200/50 pt-5">
                <div class="flex flex-col items-center gap-2 transition-transform hover:scale-110">
                    <div class="w-12 h-12 rounded-2xl bg-blue-50 text-blue-500 flex justify-center items-center shadow-sm border border-blue-100"><i data-lucide="zap" class="w-6 h-6"></i></div>
                    <span class="text-[11px] font-black text-slate-700">سرعة فائقة</span>
                </div>
                <div class="flex flex-col items-center gap-2 transition-transform hover:scale-110">
                    <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-500 flex justify-center items-center shadow-sm border border-emerald-100"><i data-lucide="shield-check" class="w-6 h-6"></i></div>
                    <span class="text-[11px] font-black text-slate-700">موثوقية</span>
                </div>
                <div class="flex flex-col items-center gap-2 transition-transform hover:scale-110">
                    <div class="w-12 h-12 rounded-2xl bg-yellow-50 text-yellow-500 flex justify-center items-center shadow-sm border border-yellow-100"><i data-lucide="coins" class="w-6 h-6"></i></div>
                    <span class="text-[11px] font-black text-slate-700">أقل تكلفة</span>
                </div>
            </div>
        </div>
    </div>

    <!-- واجهة التطبيق الرئيسية -->
    <div id="appContainer" class="hidden fade-transition fade-out">
        <nav class="bg-white/80 backdrop-blur-xl sticky top-0 z-40 shadow-[0_4px_20px_rgba(0,0,0,0.04)] border-b border-white">
            <div class="max-w-md mx-auto px-4 h-16 flex items-center justify-between">
                <div id="navLeftSection" class="flex items-center gap-2"></div>
                <div class="flex items-center gap-2" dir="ltr" id="navRightSection">
                    <button onclick="logoutApp()" class="btn-modern bg-red-50 px-3 py-2 rounded-xl border border-red-100 flex items-center gap-1.5 text-red-600 hover:bg-red-100 hover:shadow-sm text-[11px] font-black">
                        <i data-lucide="log-out" class="w-4 h-4"></i> <span data-i18n="logout">خروج</span>
                    </button>
                    <div id="balanceBadge" class="btn-modern bg-slate-900 px-4 py-2 rounded-xl flex items-center gap-2 cursor-pointer shadow-lg shadow-slate-900/20 border border-slate-700 hover:bg-slate-800" onclick="openChargeModal()" style="display:none;">
                    </div>
                </div>
            </div>
        </nav>

        <div id="mainNavTabs" class="sticky top-16 left-0 right-0 bg-white/90 backdrop-blur-md border-b border-slate-100 z-30 shadow-sm" style="display: none;">
            <div class="max-w-md mx-auto flex justify-between px-2 py-1" id="navTabsContainer"></div>
        </div>

        <main class="max-w-md mx-auto p-4 pt-6" id="mainContent"></main>
    </div>

    <!-- Modal: شحن الرصيد -->
    <div id="chargeModal" class="fixed inset-0 bg-slate-900/70 z-[60] hidden flex items-center justify-center p-4 backdrop-blur-sm transition-opacity">
        <div class="glass-card w-full max-w-sm overflow-hidden animate-fade-in-up border border-emerald-400/50 shadow-2xl p-0 rounded-3xl">
            <div class="bg-slate-900 p-5 text-white flex justify-between items-center border-b-[3px] border-emerald-500 relative overflow-hidden">
                <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,_rgba(16,185,129,0.2),_transparent_50%)] pointer-events-none"></div>
                <h3 class="font-black text-base flex items-center gap-2 relative z-10">
                    <i data-lucide="wallet" class="w-5 h-5 text-emerald-400"></i> شحن المحفظة
                </h3>
                <button onclick="closeChargeModal()" class="btn-modern bg-white/10 p-2 rounded-full hover:bg-red-500 hover:text-white transition-colors relative z-10"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            
            <div class="p-6 space-y-5 bg-slate-50/80 overflow-y-auto max-h-[75vh]">
                <div class="bg-white p-5 rounded-2xl border border-slate-100 shadow-sm relative">
                    <p class="text-xs text-slate-500 mb-1 font-bold">أرسل المبلغ لـ (بريدي موب):</p>
                    <p id="ripNumberDisplay" class="font-mono font-black text-xl text-slate-800 tracking-wider mb-4"></p>
                    <button onclick="copyRIP(this)" class="btn-modern absolute top-10 rtl:left-5 ltr:right-5 p-2.5 text-slate-600 bg-slate-100 rounded-xl shadow-sm border border-slate-200 hover:bg-slate-200">
                        <i data-lucide="copy" class="w-4 h-4"></i>
                    </button>
                    
                    <div class="relative mb-4 mt-2">
                        <input type="number" id="chargeAmount" class="w-full p-3.5 rtl:pl-12 ltr:pr-12 bg-slate-50 border border-slate-200 rounded-xl font-black text-sm outline-none focus:border-emerald-500 focus:bg-white transition-all shadow-inner" placeholder="المبلغ المُرسل...">
                        <span class="absolute top-3 rtl:left-3 ltr:right-3 text-[11px] font-black text-slate-500 bg-slate-200 px-2 py-1.5 rounded-lg">د.ج</span>
                    </div>

                    <div class="border-2 border-dashed border-slate-300 rounded-2xl p-5 text-center cursor-pointer bg-slate-50 relative hover:bg-slate-100 hover:border-emerald-400 transition-all mb-4 group">
                        <input type="file" id="receiptImage" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" accept="image/*" onchange="handleImageUpload(this)">
                        <div class="w-12 h-12 bg-white rounded-full flex items-center justify-center mx-auto mb-2 shadow-sm group-hover:scale-110 transition-transform">
                            <i data-lucide="upload-cloud" class="w-6 h-6 text-slate-400 group-hover:text-emerald-500"></i>
                        </div>
                        <p class="text-xs font-black text-slate-600" id="uploadText">ارفع صورة وصل الدفع هنا</p>
                    </div>
                    <button onclick="submitChargeRequest()" class="btn-modern w-full bg-slate-900 text-white font-black py-3.5 rounded-xl flex items-center justify-center gap-2 text-sm shadow-lg shadow-slate-900/20 hover:bg-slate-800">
                        إرسال الإثبات <i data-lucide="send" class="w-4 h-4 rtl:-scale-x-100"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal: الاشتراكات والباقات -->
    <div id="subscriptionModal" class="fixed inset-0 bg-slate-900/70 z-[60] hidden flex items-center justify-center p-4 backdrop-blur-sm transition-opacity">
        <div class="glass-card w-full max-w-sm overflow-hidden animate-fade-in-up border border-yellow-400/50 shadow-2xl p-0 rounded-3xl">
            <div class="bg-slate-900 p-5 text-white flex justify-between items-center border-b-[3px] border-yellow-500 relative overflow-hidden">
                <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,_rgba(250,204,21,0.2),_transparent_50%)] pointer-events-none"></div>
                <h3 class="font-black text-base flex items-center gap-2 relative z-10">
                    <i data-lucide="crown" class="w-5 h-5 text-yellow-400"></i> باقات VIP
                </h3>
                <button onclick="closeSubscriptionModal()" class="btn-modern bg-white/10 p-2 rounded-full hover:bg-red-500 hover:text-white transition-colors relative z-10"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            
            <div class="p-6 bg-gradient-to-br from-yellow-50 to-amber-50/50 overflow-y-auto max-h-[75vh]">
                <p id="subDescText" class="text-xs text-yellow-800 font-bold mb-4 text-center">يتم خصم السعر من رصيد محفظتك.</p>
                
                <div id="distributorPlans" class="space-y-3 hidden"></div>
                <div id="shopPlans" class="space-y-3 hidden"></div>
                <div id="foodUserPlans" class="space-y-3 hidden"></div>

                <button id="activatePlanBtn" onclick="confirmSubscription()" class="btn-modern w-full bg-slate-900 hover:bg-slate-800 text-yellow-400 font-black py-3.5 rounded-xl text-sm shadow-xl shadow-slate-900/20 border border-slate-700 mt-5 opacity-50 cursor-not-allowed" disabled>
                    اختر باقة لتفعيلها
                </button>
            </div>
        </div>
    </div>

    <!-- Modal: عارض الصور -->
    <div id="imageViewerModal" class="fixed inset-0 bg-slate-900/90 backdrop-blur-md z-[70] hidden flex flex-col items-center justify-center p-4 transition-opacity">
        <button onclick="closeImageViewer()" class="btn-modern absolute top-6 right-6 text-white bg-white/20 p-3 rounded-full hover:bg-red-500 transition-colors backdrop-blur-sm"><i data-lucide="x" class="w-6 h-6"></i></button>
        <img id="fullViewerImage" src="" class="max-w-full max-h-[85vh] object-contain rounded-2xl border border-white/20 shadow-2xl">
    </div>
    
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, onAuthStateChanged, signOut, updatePassword } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, setDoc, getDoc, addDoc, updateDoc, deleteDoc, onSnapshot, arrayUnion, increment, runTransaction } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const myNetlifyFirebaseConfig = {
            apiKey: atob("QUl6YVN5Q3l0Q1Z1c3BtNm93ZUNTblZFUkY0UFYyVTdWUFo5Z3BJ"),
            authDomain: atob("amlibGktM2FiMmMuZmlyZWJhc2VhcHAuY29t"),
            projectId: atob("amlibGktM2FiMmM="),
            storageBucket: atob("amlibGktM2FiMmMuZmlyZWJhc2VzdG9yYWdlLmFwcA=="),
            messagingSenderId: atob("MTA2MTAxNDc2MzI1OA=="),
            appId: atob("MToxMDYxMDE0NzYzMjU4OndlYjpiNDRkNWU4NzE0YzQzN2FjMWNmYjQz"),
            measurementId: atob("Ry1OMVhIMVZRTTFU")
        };

        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : myNetlifyFirebaseConfig;
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'jibli-production';

        const colPaths = {
            users: collection(db, 'artifacts', appId, 'public', 'data', 'users'),
            orders: collection(db, 'artifacts', appId, 'public', 'data', 'orders'),
            chats: collection(db, 'artifacts', appId, 'public', 'data', 'chats'),
            chargeReqs: collection(db, 'artifacts', appId, 'public', 'data', 'chargeRequests'),
            transactions: collection(db, 'artifacts', appId, 'public', 'data', 'transactions'),
            settings: collection(db, 'artifacts', appId, 'public', 'data', 'adminSettings'),
            referralRewards: collection(db, 'artifacts', appId, 'public', 'data', 'referralRewards') // مجموعة الهدايا الخاصة بالدعوات
        };

        let myDeviceId = localStorage.getItem('deli_device_id');
        if (!myDeviceId) {
            myDeviceId = crypto.randomUUID ? crypto.randomUUID() : Math.random().toString(36).substring(2);
            localStorage.setItem('deli_device_id', myDeviceId);
        }

        // --- نظام الاهتزاز الذكي (Haptic Feedback) ---
        window.triggerHaptic = function(type = 'light') {
            if (!navigator.vibrate) return;
            try {
                if (type === 'light') navigator.vibrate(50);
                else if (type === 'success') navigator.vibrate([50, 50, 50]);
                else if (type === 'heavy') navigator.vibrate([100, 50, 100, 50, 100]);
            } catch(e) { console.log('Vibration failed', e); }
        };

        // --- نظام Skeleton Loading ---
        window.getSkeletonHTML = function(type, count = 3) {
            let html = '';
            for(let i=0; i<count; i++) {
                if(type === 'card') {
                    html += `
                    <div class="glass-card p-5 mb-4 shadow-sm border border-slate-100">
                        <div class="flex justify-between items-start mb-4">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 rounded-xl skeleton-box flex-shrink-0"></div>
                                <div class="space-y-2">
                                    <div class="h-4 w-32 skeleton-box"></div>
                                    <div class="h-3 w-20 skeleton-box"></div>
                                </div>
                            </div>
                            <div class="h-6 w-16 skeleton-box rounded-lg"></div>
                        </div>
                        <div class="space-y-3 mb-4">
                            <div class="h-10 w-full skeleton-box"></div>
                            <div class="h-10 w-full skeleton-box"></div>
                        </div>
                        <div class="h-12 w-full skeleton-box rounded-xl"></div>
                    </div>`;
                } else if (type === 'list') {
                    html += `
                    <div class="glass-card p-4 flex items-center gap-4 mb-3 border border-slate-100">
                        <div class="w-16 h-16 rounded-2xl skeleton-box flex-shrink-0"></div>
                        <div class="flex-1 space-y-2">
                            <div class="h-4 w-1/2 skeleton-box"></div>
                            <div class="h-3 w-1/3 skeleton-box"></div>
                            <div class="h-3 w-3/4 skeleton-box mt-2"></div>
                        </div>
                    </div>`;
                }
            }
            return html;
        };

        // دالة التحية الذكية
        function getGreeting() {
            const hour = new Date().getHours();
            if (hour < 12) return 'صباح الخير ☀️';
            if (hour < 18) return 'مساء الخير 🌤️';
            return 'مساء الخير 🌙';
        }

        // تطبيق الوضع الليلي المحفوظ
        if(localStorage.getItem('deli_dark_mode') === 'true') {
            document.body.classList.add('dark-mode');
        }

        window.currentLang = 'ar';
        let dynamicAppName = "DeliDZ";
        window.planPrices = { dist30: 4000, dist180: 19000, dist365: 45000, shop30: 1000, foodVip: 500 };
        
        const i18n = {
            ar: { slogan: 'اطلب، يوصلك لباب الدار', dist_btn: 'موزع توصيل', dist_desc: 'تصفح الطلبيات وابدأ العمل.', shop_btn: 'زبون / محل', nav_market: 'السوق', nav_recharge: 'شحن', nav_chat: 'الرسائل', nav_post: 'نشر طلب', nav_profile: 'حسابي', logout: 'خروج', orders_title: 'سوق الطلبيات 📦', search_placeholder: 'ابحث عن منتج أو ولاية...', no_orders: 'لا توجد طلبات حالياً.', urgent: 'عاجل 🚨', post_title: 'نشر طلبية جديدة', my_orders: 'سجل طلباتي', prod_label: 'نوع الطلبية (ماذا تريد أن توصل؟)', name_label: 'اسم المحل / الزبون', loc_label: 'مكان الاستلام', dest_label: 'مكان التوصيل (الوجهة)', desc_label: 'تفاصيل إضافية', phone_label: 'رقم الهاتف للتواصل', is_urgent: 'طلب عاجل جداً', post_btn: 'نشر الطلبية (مجاناً)', modal_recharge_title: 'إدارة الرصيد', chat_title: 'رسائلي 💬', no_chats: 'لا توجد رسائل حالياً.' },
            fr: { slogan: 'Commandez, c\'est livré', dist_btn: 'Livreur', dist_desc: 'Découvrez les commandes.', shop_btn: 'Client / Magasin', nav_market: 'Marché', nav_recharge: 'Solde', nav_chat: 'Messages', nav_post: 'Publier', nav_profile: 'Profil', logout: 'Quitter', orders_title: 'Marché 📦', search_placeholder: 'Rechercher...', no_orders: 'Aucune commande.', urgent: 'Urgent 🚨', post_title: 'Publier', my_orders: 'Historique', prod_label: 'Type de commande', name_label: 'Nom', loc_label: 'Récupération', dest_label: 'Destination', desc_label: 'Détails', phone_label: 'Tél', is_urgent: 'Très urgent', post_btn: 'Publier (Gratuit)', modal_recharge_title: 'Solde', chat_title: 'Messages 💬', no_chats: 'Aucun message.' }
        };

        window.t = function(key) { return i18n[window.currentLang][key] || key; };

        let CURRENT_RIP = '00799999000001234567';
        let currentUserRole = '';
        let currentUserPhone = '';
        let currentUploadedImageBase64 = null;
        let tempAvatar = '';
        let activeView = '';
        let activeChatId = null;
        let profitChartInst = null; 
        let selectedPlanDays = 0;
        let selectedPlanPrice = 0;
        let currentAdminTab = 'stats';
        let tempMenuImageBase64 = null;
        let calculatedDistance = 0;
        
        const pastDates = Array.from({length: 7}, (_, i) => { let d = new Date(); d.setDate(d.getDate() - i); return d.toISOString().split('T')[0]; }).reverse();

        let seenOrdersCount = 0;
        let seenChatsCount = 0;
        
        let DB = { distributors: {}, shops: {}, admins: {}, foodUsers: {}, orders: [], chargeRequests: [], chats: [], banned: [], transactions: [], referralRewards: [] };
        let isFirebaseReady = false;
        let isInitialOrdersLoaded = false;
        let oldOrdersIds = [];

        function sanitizeInput(str) {
            if (!str) return '';
            return str.replace(/[&<>'"]/g, tag => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[tag]));
        }

        // --- حساب السعر الديناميكي حسب المسافة ---
        window.calculateDynamicPrice = function(distance) {
            if (!distance || isNaN(distance)) return 0;
            const dist = parseFloat(distance);
            if (dist <= 5) return 300;
            if (dist > 5 && dist <= 9) return 380;
            if (dist > 9 && dist <= 14) return 500;
            if (dist > 14 && dist <= 19) return 600;
            
            // أكثر من 19 كم (600 د.ج + 20 د.ج لكل كيلومتر إضافي)
            const extraKm = Math.ceil(dist - 19);
            return 600 + (extraKm * 20);
        };

        function compressImage(file, maxWidth, callback, quality = 0.4) {
            const reader = new FileReader();
            reader.onload = (e) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    let width = img.width; let height = img.height;
                    if (width > maxWidth) { height = Math.round((height * maxWidth) / width); width = maxWidth; }
                    canvas.width = width; canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    callback(canvas.toDataURL('image/jpeg', quality));
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        // --- أزرار الصعود والنزول المتوافقة مع التطبيقات ---
        window.scrollToTopApp = function() { 
            window.triggerHaptic('light');
            window.scrollTo({top: 0, behavior: 'smooth'}); 
            document.body.scrollTop = 0; 
            document.documentElement.scrollTop = 0; 
        };
        window.scrollToBottomApp = function() { 
            window.triggerHaptic('light');
            const h = document.body.scrollHeight || document.documentElement.scrollHeight; 
            window.scrollTo({top: h, behavior: 'smooth'}); 
            document.body.scrollTop = h; 
            document.documentElement.scrollTop = h; 
        };

        window.addEventListener('scroll', () => {
            const btns = document.getElementById('scrollControls');
            if(window.scrollY > 200 || document.documentElement.scrollTop > 200) { 
                btns.classList.add('visible'); 
            } else { 
                btns.classList.remove('visible'); 
            }
        });

        document.addEventListener("DOMContentLoaded", function() {
            const qrContainer = document.getElementById("welcomeQrCode");
            if(qrContainer) {
                qrContainer.innerHTML = "";
                try {
                    setTimeout(() => {
                        new QRCode(qrContainer, {
                            text: "https://delidz.delidz-pitchou.workers.dev/", 
                            width: 80, height: 80, 
                            colorDark : "#0f172a", colorLight : "#ffffff", 
                            correctLevel : QRCode.CorrectLevel.H
                        });
                    }, 100);
                } catch(e) { console.error("QR Error", e); }
            }
            lucide.createIcons();
        });

        async function establishSessionSecurely(phone, role) {
            if(!auth.currentUser) return;
            try {
                await setDoc(doc(collection(db, 'artifacts', appId, 'public', 'data', 'userRoles'), auth.currentUser.uid), {
                    phone: phone, role: role
                });
            } catch(e) { console.error("Session mapping error", e); }
        }

        const startApp = async () => {
            onAuthStateChanged(auth, async (user) => {
                if (user) {
                    if (!isFirebaseReady) {
                        isFirebaseReady = true;
                        await setupInitialData();
                        setupRealtimeListeners();
                        
                        document.getElementById('firebaseLoader').style.opacity = '0';
                        setTimeout(() => {
                            document.getElementById('firebaseLoader').style.display = 'none';
                            checkSession();
                        }, 500);
                    }
                } else {
                    document.getElementById('firebaseLoader').style.display = 'none';
                    showWelcomeScreen();
                }
            });
        };

        startApp();

        function checkSession() {
            const savedSession = localStorage.getItem('deli_session');
            if (savedSession && auth.currentUser) {
                try {
                    const session = JSON.parse(savedSession);
                    currentUserPhone = session.phone;
                    currentUserRole = session.role;
                    
                    document.getElementById('welcomeScreen').style.display = 'none';
                    document.getElementById('appContainer').classList.remove('hidden', 'fade-out');
                    document.getElementById('appContainer').classList.add('fade-in');

                    if (currentUserRole === 'admin') {
                        activateAdminMode();
                    } else {
                        const redirect = localStorage.getItem('deli_redirect');
                        if (redirect === 'food') {
                            localStorage.removeItem('deli_redirect');
                            switchRole(currentUserRole, 'food');
                        } else {
                            switchRole(currentUserRole);
                        }
                    }
                } catch (e) { showWelcomeScreen(); }
            } else {
                showWelcomeScreen();
            }
        }

        function showWelcomeScreen() {
            document.getElementById('welcomeScreen').classList.remove('hidden');
            document.getElementById('welcomeScreen').style.display = 'flex';
        }

        async function setupInitialData() {
            try {
                const settingsRef = doc(colPaths.settings, 'global');
                const settingsSnap = await getDoc(settingsRef);
                if(!settingsSnap.exists()) {
                    await setDoc(settingsRef, { rip: '00799999000001234567', banned: [], appName: 'DeliDZ', planPrices: window.planPrices });
                } else {
                    const data = settingsSnap.data();
                    dynamicAppName = data.appName || "DeliDZ";
                    CURRENT_RIP = data.rip || CURRENT_RIP;
                    DB.banned = data.banned || [];
                    if(data.planPrices) window.planPrices = data.planPrices;
                }
                updateAppNamesUI();
            } catch (error) {
                console.error("Error in setupInitialData:", error);
            }
        }

        window.promptLogin = function(role, redirectTo = '') {
            window.triggerHaptic('light');
            if (Swal.isVisible()) return;

            let titleText = 'دخول الموزع';
            if(role === 'shop') titleText = 'دخول الزبون/المحل';
            if(role === 'food_user') titleText = 'دخول زبون الأكل 🍔';

            Swal.fire({
                title: titleText,
                input: 'tel',
                inputAttributes: { dir: 'ltr', maxlength: '10' },
                inputPlaceholder: 'رقم الهاتف (مثال: 0555...)',
                confirmButtonText: 'متابعة',
                confirmButtonColor: role === 'food_user' ? '#f97316' : '#1e293b',
                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff',
                color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b',
                customClass: { title: 'font-black', popup: 'rounded-3xl shadow-2xl' },
                inputValidator: (value) => {
                    if (!value) return 'الرجاء إدخال رقم الهاتف';
                    if (!/^0[567]\d{8}$/.test(value)) return 'يرجى إدخال رقم جزائري صحيح';
                }
            }).then(async (result) => {
                if (result.isConfirmed && result.value) {
                    const phone = sanitizeInput(result.value);
                    const fakeEmail = `${phone}@delidz.com`;

                    Swal.fire({title: 'جاري التحقق...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    
                    try {
                        const userDoc = await getDoc(doc(colPaths.users, phone));
                        Swal.close();

                        if (userDoc.exists()) {
                            const userData = userDoc.data();
                            const actualRole = userData.role;

                            if (userData.banned || DB.banned.includes(phone)) {
                                window.triggerHaptic('heavy');
                                return Swal.fire({icon: 'error', title: 'محظور', text: 'هذا الرقم محظور من استخدام التطبيق.'});
                            }

                            if (actualRole !== 'admin' && actualRole !== role) {
                                window.triggerHaptic('heavy');
                                let roleNames = {'distributor': 'موزع', 'shop': 'زبون طرود / محل', 'food_user': 'زبون أكل'};
                                return Swal.fire({
                                    icon: 'error', 
                                    title: 'غير مسموح الدخول هنا!', 
                                    confirmButtonColor: '#ef4444',
                                    html: `<div class="text-right">هذا الرقم مسجل مسبقاً بحساب <b>(${roleNames[actualRole] || actualRole})</b>.<br><br><span class="text-red-500 text-sm font-bold">يرجى الدخول من قسمك المخصص.</span></div>`
                                });
                            }

                            Swal.fire({
                                title: actualRole === 'admin' ? 'دخول الإدارة 🛡️' : 'مرحباً بعودتك!', 
                                html: '<p class="text-sm text-slate-500 mb-3">أدخل الرقم السري للمتابعة</p>',
                                input: 'password', 
                                inputAttributes: { maxlength: 10, style: 'text-align:center; letter-spacing:10px; font-size:1.5rem;' }, 
                                confirmButtonText: 'دخول',
                                confirmButtonColor: actualRole === 'admin' ? '#ef4444' : (actualRole === 'food_user' ? '#f97316' : '#1e293b'),
                                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff',
                                color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b',
                                customClass: { popup: 'rounded-3xl' }
                            }).then(async pinRes => {
                                if(pinRes.isConfirmed) {
                                    const pin = pinRes.value;
                                    Swal.fire({title: 'جاري الدخول...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                                    
                                    try {
                                        await signInWithEmailAndPassword(auth, fakeEmail, pin);
                                        
                                        if (actualRole === 'distributor' && userData.activeDevice && userData.activeDevice !== myDeviceId) {
                                            await signOut(auth); 
                                            window.triggerHaptic('heavy');
                                            return Swal.fire({icon: 'error', title: 'تنبيه', text: 'مسجل بجهاز آخر', confirmButtonColor: '#ef4444'});
                                        }

                                        if (redirectTo) localStorage.setItem('deli_redirect', redirectTo);
                                        await establishSessionSecurely(phone, actualRole);
                                        
                                        if(!isFirebaseReady) {
                                            await setupInitialData();
                                            setupRealtimeListeners();
                                            isFirebaseReady = true;
                                        }

                                        Swal.close();
                                        window.triggerHaptic('success');
                                        loginSuccess(actualRole, phone, userData.name);

                                    } catch (error) {
                                        window.triggerHaptic('heavy');
                                        Swal.fire({icon:'error', title: 'خطأ', text:'الرقم السري خاطئ!'});
                                    }
                                }
                            });

                        } else {
                            // --- تعديل: إضافة حقل الدعوة في التسجيل الجديد ---
                            Swal.fire({
                                title: 'حساب جديد ✨',
                                html: `
                                    <input id="swal-input-name" class="swal2-input !rounded-2xl" placeholder="${role==='food_user' ? 'اسمك' : 'اسمك أو اسم محلك'}" style="direction: rtl;">
                                    <input id="swal-input-pin" type="password" class="swal2-input !rounded-2xl" placeholder="رقم سري (6 أرقام)" style="letter-spacing: 4px; text-align: center;" maxlength="20">
                                    <div class="mt-4 bg-yellow-50 p-3 rounded-xl border border-yellow-200">
                                        <p class="text-[11px] font-black text-yellow-800 mb-2">🎁 هل دعاك صديق؟ (اربحا معاً)</p>
                                        <input id="swal-input-ref" type="tel" class="w-full p-3 text-sm border border-yellow-300 rounded-lg text-center tracking-widest font-bold" placeholder="رقم هاتف الصديق (اختياري)" maxlength="10">
                                    </div>
                                `,
                                focusConfirm: false, confirmButtonText: 'إنشاء ودخول', confirmButtonColor: role === 'food_user' ? '#f97316' : '#10b981',
                                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff',
                                color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b',
                                customClass: { popup: 'rounded-3xl' },
                                preConfirm: () => {
                                    const name = document.getElementById('swal-input-name').value;
                                    const pin = document.getElementById('swal-input-pin').value;
                                    let refPhone = document.getElementById('swal-input-ref').value;
                                    if (!name || pin.length < 6) { Swal.showValidationMessage('أدخل الاسم ورقم سري 6 رموز'); return false;}
                                    if(refPhone && !/^0[567]\d{8}$/.test(refPhone)) { Swal.showValidationMessage('رقم هاتف الدعوة غير صحيح'); return false;}
                                    return { name: sanitizeInput(name), pin: sanitizeInput(pin), referredBy: sanitizeInput(refPhone) }
                                }
                            }).then(async (res) => {
                                if(res.isConfirmed) {
                                    Swal.fire({title: 'جاري الإنشاء...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                                    
                                    try {
                                        await createUserWithEmailAndPassword(auth, fakeEmail, res.value.pin);
                                        
                                        await setDoc(doc(colPaths.users, phone), {
                                            phone: phone, role: role, balance: 0, subscriptionEnd: null, ratings: [],
                                            name: res.value.name, avatar: role === 'distributor' ? "truck" : (role === 'food_user' ? "user" : "store"),
                                            activeDevice: role === 'distributor' ? myDeviceId : null,
                                            isRestaurant: false, foodMenu: [], stars: 0, completedDeliveries: 0, totalRatingScore: 0,
                                            referredBy: res.value.referredBy || null // تخزين رقم الدعوة
                                        });

                                        await establishSessionSecurely(phone, role);
                                        if (redirectTo) localStorage.setItem('deli_redirect', redirectTo);
                                        
                                        if(!isFirebaseReady) {
                                            await setupInitialData();
                                            setupRealtimeListeners();
                                            isFirebaseReady = true;
                                        }

                                        Swal.close();
                                        window.triggerHaptic('success');
                                        loginSuccess(role, phone, res.value.name, true);

                                    } catch(error) {
                                        console.error(error);
                                        window.triggerHaptic('heavy');
                                        Swal.fire({icon:'error', text: 'تعذر إنشاء الحساب.'});
                                    }
                                }
                            });
                        }
                    } catch(err) {
                        window.triggerHaptic('heavy');
                        Swal.fire({icon:'error', text: 'خطأ في الاتصال بالسيرفر.'});
                    }
                }
            });
        };

        // --- نظام تحويل الرصيد (Balance Transfer) ---
        window.transferBalance = function() {
            window.triggerHaptic('light');
            const myUser = DB.distributors[currentUserPhone] || DB.shops[currentUserPhone] || DB.foodUsers[currentUserPhone];
            if (!myUser || (myUser.balance || 0) <= 0) {
                return Swal.fire({icon:'error', title:'عذراً', text:'لا تملك رصيداً كافياً للتحويل.', confirmButtonColor: '#ef4444', customClass: {popup:'rounded-3xl'}});
            }

            Swal.fire({
                title: 'تحويل رصيد 💸',
                html: `
                    <p class="text-xs text-slate-500 font-bold mb-4">رصيدك الحالي: <span class="text-emerald-600">${myUser.balance} د.ج</span></p>
                    <input id="transferPhone" type="tel" class="swal2-input !rounded-2xl !text-center !tracking-widest mb-3" placeholder="رقم هاتف المستلم" dir="ltr" maxlength="10">
                    <input id="transferAmount" type="number" class="swal2-input !rounded-2xl !text-center mb-1" placeholder="المبلغ (د.ج)">
                `,
                showCancelButton: true,
                confirmButtonText: 'تحويل',
                cancelButtonText: 'إلغاء',
                confirmButtonColor: '#10b981',
                customClass: { popup: 'rounded-3xl' },
                preConfirm: () => {
                    const phone = document.getElementById('transferPhone').value;
                    const amount = parseInt(document.getElementById('transferAmount').value);
                    if(!/^0[567]\d{8}$/.test(phone)) { Swal.showValidationMessage('رقم المستلم غير صحيح'); return false; }
                    if(phone === currentUserPhone) { Swal.showValidationMessage('لا يمكنك التحويل لنفسك'); return false; }
                    if(!amount || amount <= 0) { Swal.showValidationMessage('أدخل مبلغاً صحيحاً'); return false; }
                    if(amount > myUser.balance) { Swal.showValidationMessage('رصيدك غير كافٍ'); return false; }
                    
                    // تأكد أن المستلم موجود في النظام
                    if(!DB.distributors[phone] && !DB.shops[phone] && !DB.foodUsers[phone]) {
                        Swal.showValidationMessage('هذا الرقم غير مسجل في التطبيق'); return false;
                    }
                    return { phone, amount };
                }
            }).then(async (res) => {
                if (res.isConfirmed) {
                    Swal.fire({title: 'جاري التحويل...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    try {
                        // عملية خصم وإضافة آمنة (Transaction)
                        await runTransaction(db, async (transaction) => {
                            const senderRef = doc(colPaths.users, currentUserPhone);
                            const receiverRef = doc(colPaths.users, res.value.phone);
                            
                            const senderDoc = await transaction.get(senderRef);
                            const receiverDoc = await transaction.get(receiverRef);
                            
                            if (!senderDoc.exists() || !receiverDoc.exists()) throw "User not found";
                            if (senderDoc.data().balance < res.value.amount) throw "Insufficient funds";
                            
                            transaction.update(senderRef, { balance: increment(-res.value.amount) });
                            transaction.update(receiverRef, { balance: increment(res.value.amount) });
                        });
                        
                        window.triggerHaptic('success');
                        Swal.fire({icon: 'success', title: 'تم التحويل!', text: `تم إرسال ${res.value.amount} د.ج بنجاح.`, timer:2500, showConfirmButton:false});
                    } catch(err) {
                        Swal.fire({icon: 'error', text: 'فشلت عملية التحويل، حاول مجدداً.'});
                    }
                }
            });
        };
      function transitionToApp() {
            const ws = document.getElementById('welcomeScreen');
            const ac = document.getElementById('appContainer');
            ws.classList.remove('fade-in'); ws.classList.add('fade-out');
            setTimeout(() => {
                ws.style.display = 'none'; ac.classList.remove('hidden');
                void ac.offsetWidth;
                ac.classList.remove('fade-out'); ac.classList.add('fade-in');
            }, 400);
        }

        function loginSuccess(role, phone, name, isNew = false) {
            currentUserPhone = phone; currentUserRole = role; 
            seenOrdersCount = DB.orders.length; seenChatsCount = getMyChats().length;
            localStorage.setItem('deli_session', JSON.stringify({role: role, phone: phone, name: name}));
            if (role === 'distributor') updateDoc(doc(colPaths.users, phone), { activeDevice: myDeviceId }).catch(e=>console.log(e));

            transitionToApp();
            setTimeout(() => {
                if (role === 'admin') {
                    activateAdminMode(); Swal.fire({ icon: 'success', title: `مرحباً سيدي المدير`, toast: true, position: 'top', timer: 3000, showConfirmButton: false});
                } else {
                    const redirect = localStorage.getItem('deli_redirect');
                    if (redirect === 'food') {
                        localStorage.removeItem('deli_redirect');
                        switchRole(role, 'food');
                    } else {
                        switchRole(role);
                    }
                    
                    Swal.fire({ 
                        html: `
                            <div class="flex flex-col items-center justify-center">
                                <div class="w-16 h-16 bg-white rounded-full flex items-center justify-center mb-3 shadow-md border-2 border-yellow-400">
                                    <i data-lucide="sparkles" class="w-8 h-8 text-yellow-500"></i>
                                </div>
                                <h2 class="text-2xl font-black text-slate-800 mb-1">${isNew ? 'أهلاً بك في عائلتنا!' : 'مرحباً بعودتك!'}</h2>
                                <p class="text-sm font-bold text-slate-600">${name || ''}</p>
                                <p class="text-xs text-yellow-700 mt-3 font-black bg-yellow-400/20 px-3 py-1 rounded-lg">نتمنى لك تجربة ممتعة 🚀</p>
                            </div>
                        `,
                        showConfirmButton: false, 
                        timer: 3500, 
                        customClass: { popup: 'swal-golden-welcome' },
                        didOpen: () => { lucide.createIcons(); }
                    });
                }
            }, 500);
        }  
        
        // --- نظام طابور التنبيهات الاحترافي ---
        window.alertQueue = [];
        window.isAlertShowing = false;

        window.processAlertQueue = function() {
            if (window.isAlertShowing || window.alertQueue.length === 0) return;
            
            window.isAlertShowing = true;
            window.triggerHaptic('success');
            const order = window.alertQueue.shift();
            
            const isFood = order.isFoodOrder;
            const titleIcon = isFood ? 'pizza' : 'bell-ring';
            const titleText = isFood ? 'طلب وجبة! 🍔' : 'طلبية جديدة! 🚨';
            const themeColor = isFood ? 'orange' : 'emerald';

            const alertBox = document.getElementById('newOrderAlert');
            alertBox.innerHTML = `
                <div class="bg-white rounded-[2rem] p-6 w-full max-w-sm shadow-[0_20px_50px_rgba(0,0,0,0.3)] border-4 border-${themeColor}-400 new-order-popup text-center">
                    <div class="w-20 h-20 bg-${themeColor}-100 text-${themeColor}-500 rounded-2xl flex items-center justify-center mx-auto mb-4 shadow-sm border border-${themeColor}-200 rotate-3">
                        <i data-lucide="${titleIcon}" class="w-10 h-10 animate-bounce"></i>
                    </div>
                    <h2 class="text-3xl font-black text-slate-900 mb-2">${titleText}</h2>
                    <p class="text-base font-bold text-slate-600 mb-4 bg-slate-50 p-2 rounded-xl border border-slate-100">${sanitizeInput(order.orderType)}</p>
                    <div class="mb-5">
                        <p class="text-[11px] font-black text-slate-400 mb-1">سعر التوصيل:</p>
                        <div class="text-4xl font-black text-${themeColor}-600 bg-gradient-to-r from-${themeColor}-50 to-white py-4 rounded-2xl border border-${themeColor}-200 shadow-sm">
                            ${order.price || 0} د.ج
                        </div>
                    </div>
                    <div class="flex items-center justify-center gap-2 text-sm text-slate-700 mb-6 bg-slate-50 p-3 rounded-xl border border-slate-200">
                        <i data-lucide="map-pin" class="w-5 h-5 text-slate-400"></i>
                        <span>إلى: <b class="text-slate-900">${sanitizeInput(order.destination)}</b></span>
                    </div>
                    <div class="flex gap-3">
                        <button onclick="closeCurrentAlert()" class="btn-modern flex-1 bg-slate-100 hover:bg-slate-200 text-slate-700 font-black py-4 rounded-2xl transition-colors">تخطي</button>
                        <button onclick="acceptOrderAndCloseAlert('${order.id}')" class="btn-modern flex-[2] bg-${themeColor}-500 hover:bg-${themeColor}-600 text-white font-black py-4 rounded-2xl shadow-lg shadow-${themeColor}-500/30 transition-all flex justify-center items-center gap-2"><i data-lucide="check-circle" class="w-5 h-5"></i> قبول التوصيل</button>
                    </div>
                    ${window.alertQueue.length > 0 ? `<p class="text-[10px] text-slate-400 mt-3 font-bold animate-pulse">يوجد ${window.alertQueue.length} طلبات أخرى في الانتظار...</p>` : ''}
                </div>
            `;
            lucide.createIcons();
            alertBox.classList.remove('hidden');
            alertBox.classList.add('flex');
        };

        window.closeCurrentAlert = function() {
            const alertBox = document.getElementById('newOrderAlert');
            alertBox.classList.add('hidden');
            alertBox.classList.remove('flex');
            window.isAlertShowing = false;
            setTimeout(() => { window.processAlertQueue(); }, 400);
        };

        window.acceptOrderAndCloseAlert = function(orderId) {
            window.acceptOrder(orderId);
            window.closeCurrentAlert();
        };

        function setupRealtimeListeners() {
            onSnapshot(colPaths.users, (snap) => {
                DB.distributors = {}; DB.shops = {}; DB.admins = {}; DB.foodUsers = {};
                snap.forEach(d => {
                    const data = d.data();
                    if(data.role === 'distributor') DB.distributors[d.id] = data;
                    if(data.role === 'shop') DB.shops[d.id] = data;
                    if(data.role === 'admin') DB.admins[d.id] = data;
                    if(data.role === 'food_user') DB.foodUsers[d.id] = data;
                });
                if(activeView === 'food' || activeView === 'foodTracking' || activeView === 'distTracking') refreshCurrentView(true);
                else if(activeView) refreshCurrentView(true);
                window.updateBalanceDisplay();
            });

            onSnapshot(colPaths.orders, (snap) => {
                let newOrdersTemp = [];
                snap.forEach(d => newOrdersTemp.push({id: d.id, ...d.data()}));

                if (isInitialOrdersLoaded && currentUserRole === 'distributor' && activeView) {
                    let newlyAdded = newOrdersTemp.filter(o => !oldOrdersIds.includes(o.id) && o.status === 'pending');
                    if (newlyAdded.length > 0) {
                        newlyAdded.forEach(order => window.alertQueue.push(order));
                        window.processAlertQueue();
                    }
                }

                DB.orders = newOrdersTemp;
                oldOrdersIds = DB.orders.map(o => o.id);
                isInitialOrdersLoaded = true;

                if (currentUserRole === 'shop' && DB.shops[currentUserPhone] && DB.shops[currentUserPhone].isRestaurant) {
                    const newlyDelivered = DB.orders.filter(o => o.restaurantPhone === currentUserPhone && o.foodDeliveredAlert === true);
                    newlyDelivered.forEach(async (order) => {
                        window.triggerHaptic('success');
                        Swal.fire({
                            icon: 'success', title: 'تم توصيل الوجبة بنجاح! 🍔✅',
                            html: `<p>الوجبة: <b>${sanitizeInput(order.orderType)}</b></p><p class="text-sm text-slate-500 mt-2">لقد وصلت وجهتها الأخيرة إلى الزبون وتم تأكيد الاستلام.</p>`,
                            confirmButtonColor: '#10b981', customClass: { popup: 'rounded-3xl' }
                        });
                        try { await updateDoc(doc(colPaths.orders, order.id), { foodDeliveredAlert: false }); } catch(e){}
                    });
                }

                if(activeView === 'market' || activeView === 'history' || activeView === 'foodTracking' || activeView === 'distTracking') {
                    seenOrdersCount = DB.orders.length; refreshCurrentView(true);
                }
                updateNotificationBadges();
            });

            onSnapshot(colPaths.chats, (snap) => {
                DB.chats = []; snap.forEach(d => DB.chats.push({id: d.id, ...d.data()}));
                if(activeView === 'chats' || activeView === 'chatRoom' || activeView === 'admin') {
                    seenChatsCount = getMyChats().length; refreshCurrentView(true);
                }
                updateNotificationBadges();
            });

            onSnapshot(colPaths.chargeReqs, (snap) => {
                DB.chargeRequests = []; snap.forEach(d => DB.chargeRequests.push({id: d.id, ...d.data()}));
                if(activeView === 'admin') refreshCurrentView(true);
            });

            onSnapshot(colPaths.transactions, (snap) => {
                DB.transactions = []; snap.forEach(d => DB.transactions.push({id: d.id, ...d.data()}));
                if(activeView === 'admin') refreshCurrentView(true);
            });

            // مراقبة طلبات هدايا الدعوات (Referrals)
            onSnapshot(colPaths.referralRewards, (snap) => {
                DB.referralRewards = []; snap.forEach(d => DB.referralRewards.push({id: d.id, ...d.data()}));
                if(activeView === 'admin') refreshCurrentView(true);
            });

            onSnapshot(doc(colPaths.settings, 'global'), (docSnap) => {
                if (docSnap.exists()) {
                    const data = docSnap.data();
                    CURRENT_RIP = data.rip ?? '00799999000001234567';
                    DB.banned = data.banned ?? [];
                    dynamicAppName = data.appName ?? "DeliDZ";
                    if(data.planPrices) window.planPrices = data.planPrices;
                    updateAppNamesUI();
                }
                if(activeView === 'admin') refreshCurrentView(true);
            });
        }

        function updateAppNamesUI() { document.querySelectorAll('.app-name-dynamic').forEach(el => el.textContent = dynamicAppName); }
        
        window.setLanguage = function(lang) {
            window.currentLang = lang;
            document.getElementById('htmlTag').dir = lang === 'ar' ? 'rtl' : 'ltr';
            document.getElementById('langArBtn').className = lang === 'ar' ? 'px-4 py-1.5 text-xs font-black rounded-lg bg-gradient-to-r from-yellow-400 to-yellow-500 text-slate-900 shadow-sm' : 'px-4 py-1.5 text-xs font-black rounded-lg text-white hover:bg-white/20';
            document.getElementById('langFrBtn').className = lang === 'fr' ? 'px-4 py-1.5 text-xs font-black rounded-lg bg-gradient-to-r from-yellow-400 to-yellow-500 text-slate-900 shadow-sm' : 'px-4 py-1.5 text-xs font-black rounded-lg text-white hover:bg-white/20';
            updateAppNamesUI();
            
            document.querySelectorAll('[data-i18n]').forEach(el => { el.textContent = t(el.getAttribute('data-i18n')); });
            if(document.getElementById('searchInput')) document.getElementById('searchInput').placeholder = t('search_placeholder');
            if(currentUserRole) refreshCurrentView();
        };

        window.logoutApp = async function() {
            window.triggerHaptic('light');
            if (currentUserRole === 'distributor' && currentUserPhone) { 
                await updateDoc(doc(colPaths.users, currentUserPhone), { activeDevice: null }).catch(e=>console.log(e)); 
            }
            localStorage.removeItem('deli_session');
            await signOut(auth);
            
            const ws = document.getElementById('welcomeScreen'); const ac = document.getElementById('appContainer');
            ac.classList.remove('fade-in'); ac.classList.add('fade-out');
            setTimeout(() => {
                ac.classList.add('hidden'); ws.style.display = 'flex';
                void ws.offsetWidth; ws.classList.remove('fade-out'); ws.classList.add('fade-in');
                currentUserRole = ''; currentUserPhone = ''; activeView = ''; activeChatId = null; currentUploadedImageBase64 = null;
            }, 400);
        };

        function updateNavbar(viewType, title = '') {
            const navLeft = document.getElementById('navLeftSection'); 
            const navRight = document.getElementById('navRightSection'); 
            const navTabs = document.getElementById('mainNavTabs');
            
            if (viewType === 'main') {
                navLeft.innerHTML = `
                <div class="flex items-center gap-3 cursor-pointer group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-yellow-400 to-yellow-500 flex items-center justify-center shadow-sm relative group-hover:scale-105 transition-transform">
                        <i id="navLogoIcon" data-lucide="truck" class="w-5 h-5 text-slate-900"></i>
                    </div>
                    <span class="font-black text-xl text-slate-900 app-name-dynamic tracking-wide">${dynamicAppName}</span>
                </div>`;
                navRight.style.display = 'flex'; navTabs.style.display = 'block';
            } else if (viewType === 'back') {
                navLeft.innerHTML = `
                <button onclick="goBack()" class="btn-modern flex items-center gap-2 text-slate-700 bg-white hover:bg-slate-50 px-4 py-2 rounded-xl font-black text-sm transition-all border border-slate-200 shadow-sm">
                    <i data-lucide="arrow-right" class="w-4 h-4"></i> ${title || 'رجوع'}
                </button>`;
                navRight.style.display = 'none'; navTabs.style.display = 'none';
            } else if (viewType === 'admin') {
                navLeft.innerHTML = `
                <span class="font-black text-xl text-slate-900 flex items-center gap-2 bg-white px-4 py-2 rounded-xl shadow-sm border border-slate-100">
                    <i data-lucide="shield-check" class="w-6 h-6 text-emerald-500"></i> الإدارة
                </span>`;
                navRight.style.display = 'flex'; document.getElementById('balanceBadge').style.display = 'none'; navTabs.style.display = 'none';
            }
            updateAppNamesUI(); lucide.createIcons();
        }

        window.goBack = function() {
            window.triggerHaptic('light');
            if(currentUserRole === 'admin') { activateAdminMode(); } else { switchRole(currentUserRole); }
        };

        function updateNotificationBadges() {
            const mTab = document.getElementById('badge-market'); const cTab = document.getElementById('badge-chats');
            if (mTab) mTab.style.display = (DB.orders.length > seenOrdersCount && currentUserRole === 'distributor') ? 'block' : 'none'; 
            if (cTab) cTab.style.display = (getMyChats().length > seenChatsCount) ? 'block' : 'none'; 
        }

        function getMyChats() {
            return DB.chats.filter(c => {
                if (c.isSupport) return c.userPhone === currentUserPhone;
                if (c.isFoodChat) return c.customerPhone === currentUserPhone || c.restaurantPhone === currentUserPhone;
                if (currentUserRole === 'distributor') return c.distPhone === currentUserPhone;
                return c.shopPhone === currentUserPhone;
            });
        }

        function buildNavTabs(role) {
            const container = document.getElementById('navTabsContainer');
            const btnClass = "relative flex-1 flex flex-col items-center font-black py-2 px-1 transition-all rounded-xl";
            if (role === 'distributor') {
                container.innerHTML = `
                <button onclick="window.triggerHaptic('light'); renderDistributorView()" class="${btnClass} ${activeView==='market'?'bg-yellow-50 text-yellow-600 shadow-sm border border-yellow-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="layout-list" class="w-5 h-5"></i><span class="text-[10px] mt-1">السوق</span><span id="badge-market" class="notification-badge" style="display:none;"></span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderDistributorTrackingView()" class="${btnClass} ${activeView==='distTracking'?'bg-yellow-50 text-yellow-600 shadow-sm border border-yellow-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="map" class="w-5 h-5"></i><span class="text-[10px] mt-1">توصيلاتي</span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderChatList()" class="${btnClass} ${activeView==='chats'?'bg-yellow-50 text-yellow-600 shadow-sm border border-yellow-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="message-square" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('nav_chat')}</span><span id="badge-chats" class="notification-badge" style="display:none;"></span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderProfileView()" class="${btnClass} ${activeView==='profile'?'bg-yellow-50 text-yellow-600 shadow-sm border border-yellow-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="user-cog" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('nav_profile')}</span>
                </button>`;
            } else if (role === 'shop') {
                container.innerHTML = `
                <button onclick="window.triggerHaptic('light'); renderShopView('post')" class="${btnClass} ${activeView==='post'?'bg-emerald-50 text-emerald-600 shadow-sm border border-emerald-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="plus-circle" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('nav_post')}</span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderShopView('history')" class="${btnClass} ${activeView==='history'?'bg-emerald-50 text-emerald-600 shadow-sm border border-emerald-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="history" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('my_orders')}</span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderChatList()" class="${btnClass} ${activeView==='chats'?'bg-emerald-50 text-emerald-600 shadow-sm border border-emerald-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="message-square" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('nav_chat')}</span><span id="badge-chats" class="notification-badge" style="display:none;"></span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderProfileView()" class="${btnClass} ${activeView==='profile'?'bg-emerald-50 text-emerald-600 shadow-sm border border-emerald-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="settings" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('nav_profile')}</span>
                </button>`;
            } else if (role === 'food_user') {
                container.innerHTML = `
                <button onclick="window.triggerHaptic('light'); renderFoodMarketView()" class="${btnClass} ${activeView==='food'?'bg-orange-50 text-orange-600 shadow-sm border border-orange-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="store" class="w-5 h-5"></i><span class="text-[10px] mt-1">المطاعم</span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderFoodTrackingView()" class="${btnClass} ${activeView==='foodTracking'?'bg-orange-50 text-orange-600 shadow-sm border border-orange-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="map" class="w-5 h-5"></i><span class="text-[10px] mt-1">طلباتي</span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderChatList()" class="${btnClass} ${activeView==='chats'?'bg-orange-50 text-orange-600 shadow-sm border border-orange-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="message-square" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('nav_chat')}</span><span id="badge-chats" class="notification-badge" style="display:none;"></span>
                </button>
                <button onclick="window.triggerHaptic('light'); renderProfileView()" class="${btnClass} ${activeView==='profile'?'bg-orange-50 text-orange-600 shadow-sm border border-orange-100':'text-slate-400 hover:text-slate-600 hover:bg-slate-50'}">
                    <i data-lucide="user" class="w-5 h-5"></i><span class="text-[10px] mt-1">${t('nav_profile')}</span>
                </button>`;
            }
            lucide.createIcons(); updateNotificationBadges();
        }

        function switchRole(role, defaultTab = '') {
            currentUserRole = role; updateNavbar('main'); buildNavTabs(role);
            document.getElementById('balanceBadge').style.display = 'flex'; 
            window.updateBalanceDisplay();
            
            if (role === 'distributor') window.renderDistributorView(); 
            else if (role === 'shop') window.renderShopView('post'); 
            else if (role === 'food_user') window.renderFoodMarketView();
        }

        function refreshCurrentView(skipSkeleton = false) {
            // إضافة ميزة تخطي الـ Skeleton إذا كان التحديث صغيراً (مثل تحديث رسالة)
            if(activeView === 'market') window.renderDistributorView('', skipSkeleton);
            else if(activeView === 'post' || activeView === 'history') window.renderShopView(activeView, skipSkeleton);
            else if(activeView === 'chats') window.renderChatList(skipSkeleton);
            else if(activeView === 'profile') window.renderProfileView(skipSkeleton);
            else if(activeView === 'chatRoom') window.openChatRoom(activeChatId);
            else if(activeView === 'admin') renderAdminView();
            else if(activeView === 'food') window.renderFoodMarketView(skipSkeleton);
            else if(activeView === 'foodTracking') window.renderFoodTrackingView(skipSkeleton);
            else if(activeView === 'distTracking') window.renderDistributorTrackingView(skipSkeleton);
            else if(activeView === 'menuManager') window.renderMenuManager();
        }

        function isUserSubscribed(phone) {
             const user = DB.distributors[phone] || DB.shops[phone] || DB.foodUsers[phone];
             return user && user.subscriptionEnd && user.subscriptionEnd > Date.now();
        }

        window.openChargeModal = function() {
            window.triggerHaptic('light');
            document.getElementById('ripNumberDisplay').textContent = CURRENT_RIP;
            document.getElementById('chargeAmount').value = '';
            document.getElementById('uploadText').textContent = 'ارفع صورة وصل الدفع هنا';
            document.getElementById('uploadText').classList.remove('text-emerald-500');
            currentUploadedImageBase64 = null;
            document.getElementById('chargeModal').classList.remove('hidden');
        };

        window.closeChargeModal = function() {
            document.getElementById('chargeModal').classList.add('hidden');
        };

        window.copyRIP = function(btn) {
            window.triggerHaptic('light');
            navigator.clipboard.writeText(CURRENT_RIP);
            const originalHTML = btn.innerHTML;
            btn.innerHTML = '<i data-lucide="check" class="w-4 h-4 text-emerald-500"></i>';
            lucide.createIcons();
            setTimeout(() => { btn.innerHTML = originalHTML; lucide.createIcons(); }, 2000);
        };

        window.handleImageUpload = function(input) {
            if (input.files && input.files[0]) {
                compressImage(input.files[0], 800, (base64) => {
                    currentUploadedImageBase64 = base64;
                    document.getElementById('uploadText').textContent = 'تم رفع الصورة بنجاح ✅';
                    document.getElementById('uploadText').classList.add('text-emerald-500');
                    window.triggerHaptic('success');
                });
            }
        };

        window.submitChargeRequest = async function() {
            const amount = parseInt(document.getElementById('chargeAmount').value);
            if (!amount || !currentUploadedImageBase64) {
                window.triggerHaptic('heavy');
                return Swal.fire({icon: 'error', text: 'الرجاء إدخال المبلغ ورفع صورة الوصل'});
            }
            Swal.fire({title: 'جاري الإرسال...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            try {
                await addDoc(colPaths.chargeReqs, {
                    user: currentUserPhone, amount: amount, image: currentUploadedImageBase64, status: 'pending', timestamp: Date.now()
                });
                closeChargeModal();
                window.triggerHaptic('success');
                Swal.fire({icon: 'success', title: 'تم الإرسال', text: 'سيتم مراجعة طلبك وإضافة الرصيد في أقرب وقت'});
            } catch(e) {
                window.triggerHaptic('heavy');
                Swal.fire({icon: 'error', text: 'حدث خطأ أثناء الإرسال'});
            }
        };

        window.updateBalanceDisplay = () => {
            const u = DB.distributors[currentUserPhone] || DB.shops[currentUserPhone] || DB.foodUsers[currentUserPhone];
            if(u) {
                const badge = document.getElementById('balanceBadge');
                if(badge) {
                    badge.innerHTML = `
                        <span class="font-black text-yellow-400 text-sm flex items-center">${u.balance || 0} <span class="text-[10px] ml-1 mr-1 text-slate-300">د.ج</span></span>
                        <div class="w-6 h-6 bg-white/10 rounded-full flex items-center justify-center"><i data-lucide="wallet" class="w-3.5 h-3.5 text-white"></i></div>
                    `;
                    lucide.createIcons();
                }
            }
        };
        
        function getVipBannerHTML() {
            if (isUserSubscribed(currentUserPhone)) return '';
            return `
            <div class="mb-4 bg-gradient-to-r from-yellow-400 to-yellow-600 rounded-2xl p-4 text-slate-900 shadow-lg flex justify-between items-center cursor-pointer hover:scale-[1.02] transition-transform animate-fade-in-up" onclick="openSubscriptionModal()">
                <div>
                    <h3 class="font-black text-sm flex items-center gap-1"><i data-lucide="crown" class="w-4 h-4"></i> إشترك في باقات VIP</h3>
                    <p class="text-[10px] font-bold mt-1 opacity-80">اكشف تفاصيل الطلبيات وضاعف أرباحك!</p>
                </div>
                <div class="bg-white/20 p-2 rounded-full"><i data-lucide="chevron-left" class="w-4 h-4"></i></div>
            </div>`;
        }
        
         window.renderFoodMarketView = function(skipSkeleton = false) {
            activeView = 'food'; const mainContent = document.getElementById('mainContent');
            
            // إضافة شاشة التحميل (Skeleton)
            if (!skipSkeleton) {
                mainContent.innerHTML = getSkeletonHTML('card', 3);
                setTimeout(() => { window.renderFoodMarketView(true); }, 400);
                return;
            }

            let html = `
            ${getVipBannerHTML()}
            <div class="mb-6 glass-card p-6 animate-fade-in-up border border-orange-100 shadow-[0_15px_30px_rgba(249,115,22,0.08)] bg-gradient-to-br from-white to-orange-50/30">
                <h1 class="text-2xl font-black text-slate-800 mb-2 flex items-center gap-2"><i data-lucide="store" class="w-8 h-8 text-orange-500"></i> المطاعم المتوفرة</h1>
                <p class="text-xs text-slate-500 font-bold mb-5">اكتشف أشهى الوجبات واطلبها لتصلك ساخنة!</p>
                <div class="relative">
                    <i data-lucide="search" class="absolute top-4 rtl:right-4 ltr:left-4 w-5 h-5 text-slate-400"></i>
                    <input type="text" onkeyup="filterFoodMarket(this.value)" id="foodSearchInput" placeholder="ابحث عن مطعم أو أكلة..." class="w-full p-4 rtl:pr-12 ltr:pl-12 text-sm rounded-2xl border border-slate-200 outline-none focus:border-orange-500 focus:ring-4 focus:ring-orange-500/10 bg-white transition-all shadow-inner">
                </div>
            </div>
            <div class="space-y-6 pb-8" id="foodMarketList">`;
            
            const restaurants = Object.values(DB.shops).filter(u => u.isRestaurant === true && u.foodMenu && u.foodMenu.length > 0);
            
            if(restaurants.length === 0) {
                html += `<div class="glass-card p-12 text-center text-sm font-bold text-slate-400 border-dashed border-2 border-slate-200">لا توجد مطاعم مضافة حالياً.</div>`;
            } else {
                restaurants.forEach(rest => {
                    const avatarHTML = getUserImageHTML(rest.phone, 'shop', 'chef-hat', 'w-8 h-8 text-orange-500');
                    html += `
                    <div class="food-card bg-white p-0 relative" data-search="${sanitizeInput(rest.restaurantName)}">
                        <div class="bg-gradient-to-r from-orange-50 to-amber-50/50 p-5 flex justify-between items-center border-b border-orange-100">
                            <div class="flex items-center gap-4">
                                <div class="w-16 h-16 bg-white rounded-2xl flex items-center justify-center shadow-md border border-orange-200 overflow-hidden flex-shrink-0 transform rotate-3">
                                    ${avatarHTML}
                                </div>
                                <div>
                                    <h3 class="font-black text-slate-800 text-xl mb-1">${sanitizeInput(rest.restaurantName || rest.name)}</h3>
                                    <p class="text-[11px] text-slate-500 flex items-center gap-1 font-bold bg-white px-2 py-1 rounded-lg border border-slate-100 shadow-sm w-max"><i data-lucide="map-pin" class="w-3 h-3 text-orange-400"></i> ${sanitizeInput(rest.restaurantAddress || 'موقع غير محدد')}</p>
                                </div>
                            </div>
                        </div>
                        
                        <div id="menu_${rest.phone}" class="p-5 bg-slate-50/50 space-y-4">
                            ${rest.foodMenu.map(item => `
                                <div class="bg-white p-3 rounded-2xl border border-slate-100 shadow-sm flex flex-col gap-3 transition-all hover:shadow-md hover:border-orange-200" data-search-item="${sanitizeInput(item.name)}">
                                    <div class="flex items-start gap-3">
                                        ${item.image ? `<img src="${item.image}" class="w-20 h-20 object-cover rounded-xl border border-slate-100 shadow-sm" onclick="openImageViewer('${item.image}')">` : `<div class="w-20 h-20 bg-orange-50 rounded-xl flex justify-center items-center text-orange-300 border border-orange-100"><i data-lucide="soup" class="w-10 h-10"></i></div>`}
                                        <div class="flex-1 pt-1">
                                            <h4 class="font-black text-base text-slate-800">${sanitizeInput(item.name)}</h4>
                                            ${item.desc ? `<p class="text-[11px] text-slate-500 mt-1 line-clamp-2 leading-relaxed">${sanitizeInput(item.desc)}</p>` : ''}
                                            <p class="text-base font-black text-emerald-600 mt-2 bg-emerald-50 px-3 py-1 rounded-lg inline-block border border-emerald-100">${item.price} د.ج</p>
                                        </div>
                                    </div>
                                    <button onclick="openFoodOrderModal('${rest.phone}', '${item.id}')" class="btn-modern w-full bg-orange-500 hover:bg-orange-600 text-white font-black px-4 py-3 rounded-xl shadow-lg shadow-orange-500/20 text-sm flex justify-center items-center gap-2">
                                        اطلب هذه الوجبة <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                                    </button>
                                </div>
                            `).join('')}
                        </div>
                    </div>`;
                });
            }
            mainContent.innerHTML = html + `</div>`; lucide.createIcons(); buildNavTabs(currentUserRole);
        };

        window.filterFoodMarket = function(query) {
            const q = query.toLowerCase();
            document.querySelectorAll('.food-card').forEach(card => {
                const restName = card.getAttribute('data-search').toLowerCase();
                let hasMatchingItem = false;
                card.querySelectorAll('[data-search-item]').forEach(item => {
                    if(item.getAttribute('data-search-item').toLowerCase().includes(q)) { hasMatchingItem = true; item.style.display = 'flex'; } 
                    else { item.style.display = 'none'; }
                });
                if(restName.includes(q) || hasMatchingItem) { 
                    card.style.display = 'block'; 
                } 
                else { card.style.display = 'none'; }
            });
        };

        window.openFoodOrderModal = function(restPhone, itemId) {
            window.triggerHaptic('light');
            if(currentUserRole !== 'shop' && currentUserRole !== 'distributor' && currentUserRole !== 'food_user') return Swal.fire({icon:'error', title:'يرجى تسجيل الدخول للطلب'});
            const rest = DB.shops[restPhone]; if(!rest) return;
            const item = rest.foodMenu.find(i => i.id === itemId); if(!item) return;
            
            window.orderCoords = { startLat: null, startLon: null, endLat: null, endLon: null };
            calculatedDistance = 0;

            Swal.fire({
                title: 'تأكيد طلب الأكل',
                html: `
                    <div class="text-start bg-slate-50 p-4 rounded-2xl border border-slate-200 mb-5 shadow-inner">
                        <p class="font-black text-xl text-slate-800 mb-1">${sanitizeInput(item.name)}</p>
                        <p class="text-base font-black text-emerald-600 mb-3 bg-emerald-100 inline-block px-3 py-1 rounded-lg">السعر: ${item.price} د.ج</p>
                        <p class="text-xs text-slate-500 mb-1 flex items-center gap-1"><i data-lucide="store" class="w-4 h-4 text-orange-500"></i> مطعم: ${sanitizeInput(rest.restaurantName || rest.name)}</p>
                    </div>
                    <div class="space-y-4 text-start">
                        <div>
                            <label class="block text-xs font-black text-slate-700 mb-2">مكان الاستلام (أين أنت؟)</label>
                            <div class="flex gap-2 items-center relative">
                                <input type="text" id="foodDestInput" oninput="searchLocationAPI(this, 'foodDestResults', 'end', true)" class="w-full p-3 pl-12 text-sm border border-slate-300 rounded-xl focus:border-orange-500 outline-none focus:ring-2 focus:ring-orange-500/20 bg-white relative z-40" placeholder="اكتب للبحث السريع (3 أحرف أو أكثر)..." autocomplete="off" required>
                                <button type="button" id="btnGpsEnd" onclick="getGPSLocation('end', true)" class="absolute left-2 top-1.5 w-9 h-9 bg-slate-100 border border-slate-300 rounded-lg flex items-center justify-center text-slate-500 hover:bg-slate-200 transition-colors shadow-sm z-40" title="موقعي الحالي"><i data-lucide="map-pin" class="w-4 h-4"></i></button>
                                <div id="foodDestResults" class="map-results-container"></div>
                            </div>
                        </div>
                        <div id="distanceDisplay" class="hidden items-center gap-2 text-sm text-blue-600 bg-blue-50 p-3 rounded-xl border border-blue-200 shadow-sm font-black w-full justify-center relative z-30"></div>
                        
                        <div class="bg-orange-50 p-3 rounded-xl border border-orange-200 relative z-30">
                            <label class="block text-xs font-black text-orange-800 mb-2 flex items-center gap-1"><i data-lucide="wallet" class="w-4 h-4"></i> سعر التوصيل للموزع (د.ج)</label>
                            <input type="number" id="foodDeliveryPrice" class="w-full p-3 text-sm border border-orange-300 rounded-xl focus:border-orange-600 outline-none font-black text-orange-900 shadow-inner bg-white" placeholder="يتم حسابه تلقائياً أو أدخله يدوياً" required>
                        </div>
                        <div class="relative z-30">
                            <label class="block text-xs font-black text-slate-700 mb-2">ملاحظات للمطعم (اختياري)</label>
                            <textarea id="foodNotes" class="w-full p-3 text-xs border border-slate-300 rounded-xl outline-none focus:border-orange-500 bg-white" rows="2" placeholder="بدون مايونيز، إضافة كاتشب..."></textarea>
                        </div>
                    </div>
                `,
                showCancelButton: true, confirmButtonText: 'تأكيد وإرسال الطلب', cancelButtonText: 'إلغاء', confirmButtonColor: '#f97316',
                customClass: { popup: 'rounded-3xl overflow-visible' },
                didOpen: () => { document.querySelector('.swal2-popup').style.overflow = 'visible'; lucide.createIcons(); },
                preConfirm: () => {
                    const dest = document.getElementById('foodDestInput').value;
                    const delPrice = parseInt(document.getElementById('foodDeliveryPrice').value);
                    if(!dest || !delPrice) { Swal.showValidationMessage('الرجاء إدخال العنوان وسعر التوصيل'); return false; }
                    return { dest, delPrice, notes: document.getElementById('foodNotes').value };
                }
            }).then(async r => {
                if(r.isConfirmed) {
                    Swal.fire({title: 'جاري الإرسال...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    
                    const myInfo = DB.foodUsers[currentUserPhone] || DB.shops[currentUserPhone] || DB.distributors[currentUserPhone];
                    
                    const orderData = {
                        shopPhone: currentUserPhone, 
                        customerPhone: currentUserPhone, 
                        shopName: myInfo?.name || "زبون",
                        orderType: "طلب أكل: " + item.name,
                        fullAddress: rest.restaurantAddress || "موقع المطعم", 
                        destination: r.value.dest,
                        distanceKM: calculatedDistance ? parseFloat(calculatedDistance) : null,
                        price: r.value.delPrice,
                        description: `[سعر الوجبة: ${item.price} د.ج] الملاحظات: ${sanitizeInput(r.value.notes) || 'لا يوجد'}`,
                        phone: currentUserPhone,
                        urgent: true,
                        isFoodOrder: true,
                        restaurantPhone: restPhone,
                        restaurantName: rest.restaurantName || rest.name,
                        status: 'pending_restaurant', 
                        time: new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'}),
                        timestamp: Date.now()
                    };

                    await addDoc(colPaths.orders, orderData);
                    window.triggerHaptic('success');
                    Swal.fire({icon: 'success', title: 'تم إرسال الطلب!', text: 'المطعم سيقوم بقبول طلبك وسيبدأ البحث عن موزع.', timer: 3000, showConfirmButton: false});
                    if(currentUserRole === 'food_user') renderFoodTrackingView();
                }
            });
            
            // محاولة جلب موقع المطعم لتسهيل الحساب (إذا كان بصيغة إحداثيات أو يبحث عنه)
            // بما أن موقع المطعم نصي، سيتطلب الحساب استخدام الخريطة لتحديده، سنتركه حالياً يعتمد على إدخال الزبون فقط للوجهة.
        };

        window.openFoodChat = async function(restPhone, orderId, restName, custPhone, custName) {
            window.triggerHaptic('light');
            const cId = `food_${orderId}`;
            let chat = DB.chats.find(c => c.id === cId);

            if (!chat) {
                Swal.fire({title: 'جاري فتح المحادثة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                const newChat = {
                    id: cId, isFoodChat: true, orderId: orderId, restaurantPhone: restPhone,
                    restaurantName: restName, customerPhone: custPhone, customerName: custName,
                    isSupport: false, messages: []
                };
                await setDoc(doc(colPaths.chats, cId), newChat);
                DB.chats.push(newChat);
                Swal.close();
            }
            window.openChatRoom(cId);
        };

        window.renderFoodTrackingView = function(skipSkeleton = false) {
            activeView = 'foodTracking'; const mainContent = document.getElementById('mainContent');
            if (!skipSkeleton) {
                mainContent.innerHTML = getSkeletonHTML('card', 2);
                setTimeout(() => { window.renderFoodTrackingView(true); }, 400);
                return;
            }

            let html = `<h2 class="font-black text-2xl mb-5 text-slate-800 flex items-center gap-2"><i data-lucide="map" class="w-6 h-6 text-orange-500"></i> تتبع طلبياتي 🛵</h2><div class="space-y-5 pb-8">`;
            const myOrders = DB.orders.filter(o => o.shopPhone === currentUserPhone && o.isFoodOrder).slice().reverse();
            
            if(myOrders.length === 0) {
                html += `<div class="glass-card p-12 text-center text-slate-400 font-bold border-dashed border-2 border-slate-300 animate-fade-in">لم تقم بطلب أي وجبة بعد.</div>`;
            } else {
                myOrders.forEach(o => {
                    let step = 1;
                    if(o.status === 'pending') step = 2;
                    if(o.status === 'accepted') step = 3;
                    if(o.status === 'delivered') step = 4;

                    const canDelete = (o.status === 'pending' || o.status === 'pending_restaurant' || o.status === 'delivered');

                    html += `
                    <div class="glass-card p-5 relative animate-fade-in-up border-2 ${step === 4 ? 'border-emerald-400 shadow-[0_10px_30px_rgba(16,185,129,0.1)]' : 'border-orange-300 shadow-[0_10px_30px_rgba(249,115,22,0.1)]'}">
                        <div class="flex justify-between items-start mb-4">
                            <div>
                                <p class="font-black text-xl text-slate-800 mb-1">${sanitizeInput(o.orderType)}</p>
                                <p class="text-xs text-slate-500 font-bold flex items-center gap-1 bg-slate-100 px-2 py-1 rounded-lg w-fit"><i data-lucide="store" class="w-3 h-3 text-orange-500"></i> ${sanitizeInput(o.restaurantName)}</p>
                            </div>
                            ${canDelete ? `<button onclick="deleteOrder('${o.id}')" class="btn-modern bg-red-50 text-red-500 border border-red-100 hover:bg-red-500 hover:text-white p-2.5 rounded-xl transition-colors"><i data-lucide="trash-2" class="w-4 h-4"></i></button>` : `<div></div>`}
                        </div>
                        
                        <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 mb-5 text-xs font-bold text-slate-600 shadow-inner">
                            <p class="flex items-center gap-2 mb-2"><i data-lucide="map-pin" class="w-4 h-4 text-slate-400"></i> مكان التوصيل: <span class="text-slate-900">${sanitizeInput(o.destination)}</span></p>
                            ${o.distanceKM ? `<p class="flex items-center gap-2 mb-2 text-blue-600"><i data-lucide="route" class="w-4 h-4"></i> المسافة التقريبية: <b>${o.distanceKM} كم</b></p>` : ''}
                            <p class="flex items-center gap-2"><i data-lucide="wallet" class="w-4 h-4 text-emerald-500"></i> سعر التوصيل: <span class="text-emerald-600 font-black text-sm bg-emerald-100 px-2 py-0.5 rounded">${o.price} د.ج</span></p>
                        </div>

                        <div class="relative flex justify-between items-center mt-6 mb-3 px-2">
                            <div class="absolute inset-0 top-1/2 h-1.5 bg-slate-200 -z-10 -translate-y-1/2 rounded-full mx-6"></div>
                            <div class="absolute inset-0 top-1/2 h-1.5 bg-gradient-to-r from-orange-400 to-orange-600 -z-10 -translate-y-1/2 rounded-full transition-all duration-1000 mx-6 shadow-[0_0_10px_rgba(249,115,22,0.5)]" style="width: ${step >= 4 ? '100%' : (step === 3 ? '66%' : (step === 2 ? '33%' : '0%'))}"></div>
                            
                            <div class="flex flex-col items-center">
                                <div class="w-10 h-10 rounded-full flex items-center justify-center ${step >= 1 ? 'bg-orange-500 text-white shadow-lg shadow-orange-500/40' : 'bg-slate-200 text-slate-400'} border-4 border-white transition-all"><i data-lucide="chef-hat" class="w-5 h-5"></i></div>
                            </div>
                            <div class="flex flex-col items-center">
                                <div class="w-10 h-10 rounded-full flex items-center justify-center ${step >= 2 ? 'bg-orange-500 text-white shadow-lg shadow-orange-500/40' : 'bg-slate-200 text-slate-400'} border-4 border-white transition-all"><i data-lucide="search" class="w-5 h-5"></i></div>
                            </div>
                            <div class="flex flex-col items-center">
                                <div class="w-10 h-10 rounded-full flex items-center justify-center ${step >= 3 ? 'bg-orange-500 text-white shadow-lg shadow-orange-500/40' : 'bg-slate-200 text-slate-400'} border-4 border-white transition-all"><i data-lucide="bike" class="w-5 h-5"></i></div>
                            </div>
                            <div class="flex flex-col items-center">
                                <div class="w-10 h-10 rounded-full flex items-center justify-center ${step >= 4 ? 'bg-emerald-500 text-white shadow-lg shadow-emerald-500/40' : 'bg-slate-200 text-slate-400'} border-4 border-white transition-all"><i data-lucide="check" class="w-5 h-5"></i></div>
                            </div>
                        </div>
                        <div class="flex justify-between text-[10px] font-black text-slate-500 mt-2 mb-4 px-1">
                            <span>يُجهزها</span><span>يبحث</span><span>في الطريق</span><span class="${step === 4 ? 'text-emerald-600' : ''}">تم</span>
                        </div>

                        <div class="mt-4 flex flex-col gap-3">
                            <button onclick="openFoodChat('${o.restaurantPhone}', '${o.id}', '${sanitizeInput(o.restaurantName)}', '${currentUserPhone}', '${DB.foodUsers[currentUserPhone]?.name || 'زبون'}')" class="btn-modern w-full bg-blue-50 text-blue-600 hover:bg-blue-600 hover:text-white font-black py-3 rounded-xl text-sm flex justify-center items-center gap-2 shadow-sm transition-all border border-blue-200"><i data-lucide="message-circle" class="w-5 h-5"></i> راسل المطعم</button>
                            
                            ${step === 3 ? `
                                <div class="flex gap-2 w-full">
                                    <button onclick="cancelDistributor('${o.id}')" class="btn-modern flex-1 bg-red-50 hover:bg-red-100 text-red-600 font-black py-3 rounded-xl text-[10px] shadow-sm transition-colors border border-red-200"><i data-lucide="x-circle" class="w-4 h-4 mb-1 mx-auto"></i> لم أستلم<br>(إلغاء الموزع)</button>
                                    <button onclick="markDelivered('${o.id}', '${o.acceptedBy}', true)" class="btn-modern flex-[2] bg-emerald-500 hover:bg-emerald-600 text-white font-black py-3 rounded-xl text-xs flex justify-center items-center gap-1.5 shadow-lg shadow-emerald-500/30 transition-all"><i data-lucide="check-square" class="w-5 h-5"></i> تم الاستلام بنجاح</button>
                                </div>
                            ` : ''}
                            
                            ${step === 4 ? `
                                <button onclick="generateReceipt('${o.id}')" class="btn-modern w-full mt-1 bg-emerald-50 text-emerald-600 hover:bg-emerald-600 hover:text-white font-black py-3 rounded-xl text-xs flex justify-center items-center gap-1.5 shadow-sm transition-all border border-emerald-200"><i data-lucide="download" class="w-4 h-4"></i> تحميل وصل الطلبية</button>
                            ` : ''}
                        </div>
                    </div>`;
                });
            }
            mainContent.innerHTML = html + `</div>`; lucide.createIcons(); buildNavTabs(currentUserRole);
        };

        window.cancelDistributor = async function(id) {
            window.triggerHaptic('heavy');
            Swal.fire({
                title: 'إلغاء الموزع',
                text: 'هل أنت متأكد أنك لم تستلم الطلب وتريد إعادته للواجهة للبحث عن موزع آخر؟',
                icon: 'warning', showCancelButton: true, confirmButtonText: 'نعم، أعد الطلب', confirmButtonColor: '#ef4444',
                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff',
                color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b',
                customClass: { popup: 'rounded-3xl' }
            }).then(async r => {
                if(r.isConfirmed) {
                    Swal.fire({title: 'جاري الإعادة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    await updateDoc(doc(colPaths.orders, id), { status: 'pending', acceptedBy: null });
                    window.triggerHaptic('success');
                    Swal.fire({icon: 'success', title: 'تمت الإعادة', text: 'الطلب الآن متاح للموزعين الآخرين.', timer: 2500, showConfirmButton: false});
                    if(activeView === 'foodTracking') renderFoodTrackingView();
                    else renderShopView('history');
                }
            });
        };

        window.renderDistributorTrackingView = function(skipSkeleton = false) {
            activeView = 'distTracking'; const mainContent = document.getElementById('mainContent');
            if (!skipSkeleton) {
                mainContent.innerHTML = getSkeletonHTML('card', 2);
                setTimeout(() => { window.renderDistributorTrackingView(true); }, 400);
                return;
            }

            let html = `<h2 class="font-black text-2xl mb-5 text-slate-800 flex items-center gap-2"><i data-lucide="map" class="w-6 h-6 text-yellow-500"></i> طلباتي (قيد التوصيل) 🚚</h2><div class="space-y-5 pb-8">`;
            const myDeliveries = DB.orders.filter(o => o.acceptedBy === currentUserPhone && (o.status === 'accepted' || (o.status === 'delivered' && !o.distCleared))).slice().reverse();
            
            if(myDeliveries.length === 0) {
                html += `<div class="glass-card p-12 text-center text-slate-400 font-bold border-dashed border-2 border-slate-200 animate-fade-in">ليس لديك أي طلبيات في المذكرة حالياً. تذكر أنه يمكنك قبول طلبيتين كحد أقصى في نفس الوقت.</div>`;
            } else {
                myDeliveries.forEach(o => {
                    const isDelivered = o.status === 'delivered';
                    
                    html += `
                    <div class="glass-card p-5 border-2 ${isDelivered ? 'border-emerald-400 shadow-[0_10px_30px_rgba(16,185,129,0.15)] bg-gradient-to-br from-white to-emerald-50' : 'border-yellow-400 shadow-[0_10px_30px_rgba(250,204,21,0.15)] bg-gradient-to-br from-white to-yellow-50'}">
                        <div class="flex justify-between items-start mb-4">
                            <div>
                                <p class="font-black text-lg text-slate-800 mb-1">${sanitizeInput(o.orderType)}</p>
                                <p class="text-[11px] text-slate-500 font-bold bg-white px-2 py-1 rounded-lg border border-slate-100 shadow-sm inline-block"><i data-lucide="clock" class="w-3 h-3 inline"></i> ${o.time}</p>
                            </div>
                            ${isDelivered ? 
                                `<span class="bg-emerald-100 text-emerald-700 text-xs font-black px-3 py-1.5 rounded-lg border border-emerald-200 shadow-sm"><i data-lucide="check-circle" class="w-4 h-4 inline mb-0.5"></i> مكتملة (تم التسليم)</span>` : 
                                `<span class="bg-blue-100 text-blue-700 text-xs font-black px-3 py-1.5 rounded-lg border border-blue-200 shadow-sm animate-pulse">في الطريق إليك</span>`
                            }
                        </div>
                        
                        <div class="bg-white p-4 rounded-2xl border border-slate-100 mb-4 text-xs font-bold text-slate-600 shadow-inner space-y-3">
                            <p class="flex items-start gap-2"><i data-lucide="map-pin" class="w-4 h-4 text-slate-400 mt-0.5"></i> <span>الاستلام من:<br><span class="text-slate-900">${sanitizeInput(o.fullAddress)}</span></span></p>
                            <div class="h-px bg-slate-100 w-full"></div>
                            <p class="flex items-start gap-2"><i data-lucide="navigation" class="w-4 h-4 text-emerald-500 mt-0.5"></i> <span>التوصيل إلى:<br><span class="text-slate-900">${sanitizeInput(o.destination)}</span></span></p>
                            ${o.distanceKM ? `<p class="text-blue-600 text-[11px] mt-1"><i data-lucide="route" class="w-3 h-3 inline"></i> المسافة التقريبية: <b>${o.distanceKM} كم</b></p>` : ''}
                            <div class="h-px bg-slate-100 w-full"></div>
                            <p class="flex items-center gap-2"><i data-lucide="wallet" class="w-4 h-4 text-emerald-500"></i> سعر التوصيل: <span class="text-emerald-600 font-black text-sm bg-emerald-50 px-2 py-0.5 rounded border border-emerald-100">${o.price} د.ج</span></p>
                        </div>
                        
                        <div class="flex gap-2 flex-col">
                            ${isDelivered ? `
                                <button onclick="removeOrderFromDistTracking('${o.id}')" class="btn-modern w-full bg-slate-900 hover:bg-slate-800 text-white py-4 rounded-xl font-black text-sm shadow-lg shadow-slate-900/30 transition-all flex justify-center items-center gap-2"><i data-lucide="check-check" class="w-5 h-5"></i> إنهاء ومسح من المذكرة</button>
                            ` : `
                            ${o.isFoodOrder ? `
                            <div class="flex gap-2 mb-2">
                                <a href="tel:${o.restaurantPhone}" class="btn-modern flex-1 bg-orange-100 text-orange-800 py-3 px-3 rounded-xl font-black text-[11px] flex justify-center items-center gap-1.5 shadow-sm border border-orange-200 hover:bg-orange-200 transition-colors" dir="ltr"><i data-lucide="phone" class="w-3.5 h-3.5"></i> المطعم: ${o.restaurantPhone}</a>
                                <a href="tel:${o.customerPhone || o.phone}" class="btn-modern flex-1 bg-blue-100 text-blue-800 py-3 px-3 rounded-xl font-black text-[11px] flex justify-center items-center gap-1.5 shadow-sm border border-blue-200 hover:bg-blue-200 transition-colors" dir="ltr"><i data-lucide="user" class="w-3.5 h-3.5"></i> الزبون: ${o.customerPhone || o.phone}</a>
                            </div>
                            ` : `
                            <div class="flex gap-2 mb-2">
                                <a href="tel:${o.shopPhone}" class="btn-modern w-full flex justify-center items-center gap-2 bg-slate-800 text-white py-3.5 px-4 rounded-xl font-black shadow-lg shadow-slate-800/20 hover:bg-slate-700 transition-all text-sm" dir="ltr"><i data-lucide="phone-call" class="w-5 h-5"></i> اتصل بالزبون: ${o.shopPhone}</a>
                            </div>
                            `}
                            <div class="flex gap-2">
                                <div class="flex-[3] bg-slate-100 text-slate-500 font-black py-4 rounded-xl text-xs flex justify-center items-center gap-2 border border-slate-200"><i data-lucide="hourglass" class="w-4 h-4 animate-spin-slow"></i> في انتظار تأكيد الزبون</div>
                                <button onclick="openChatWithOrder('${o.id}')" class="btn-modern flex-1 bg-blue-600 hover:bg-blue-700 text-white rounded-xl shadow-lg shadow-blue-600/30 transition-all flex justify-center items-center text-sm font-black gap-2"><i data-lucide="message-circle" class="w-5 h-5"></i> مراسلة</button>
                            </div>
                            `}
                        </div>
                    </div>`;
                });
            }
            mainContent.innerHTML = html + `</div>`; lucide.createIcons(); buildNavTabs(currentUserRole);
        };

        window.removeOrderFromDistTracking = async function(id) {
            window.triggerHaptic('light');
            Swal.fire({title: 'جاري المسح...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.orders, id), { distCleared: true });
            Swal.fire({toast:true, position:'top', icon:'success', title:'تم المسح من المذكرة بنجاح', timer:1500, showConfirmButton:false});
            renderDistributorTrackingView();
        };

        window.renderMenuManager = function() {
            activeView = 'menuManager'; const mainContent = document.getElementById('mainContent');
            updateNavbar('back', 'إدارة المطعم');
            const user = DB.shops[currentUserPhone];
            if(!user) return;
            const isRest = user.isRestaurant || false;
            
            let html = `
            <div class="glass-card p-6 animate-fade-in-up border-2 border-orange-300 shadow-xl">
                <div class="flex items-center gap-4 mb-6 border-b border-slate-200 pb-5">
                    <div class="w-14 h-14 bg-orange-100 rounded-2xl flex justify-center items-center text-orange-600 shadow-inner border border-orange-200 rotate-3"><i data-lucide="chef-hat" class="w-7 h-7"></i></div>
                    <div><h2 class="font-black text-2xl text-slate-800 mb-1">إعدادات المطعم</h2><p class="text-[11px] text-slate-500 font-bold bg-slate-100 px-2 py-0.5 rounded">انضم لقسم الأكل واستقبل الطلبات</p></div>
                </div>

                <div class="space-y-5 mb-8">
                    <label class="flex items-center gap-3 bg-gradient-to-r from-orange-50 to-amber-50 p-4 rounded-xl border border-orange-200 cursor-pointer hover:shadow-md transition-all" onclick="window.triggerHaptic('light')">
                        <input type="checkbox" id="isRestCheckbox" ${isRest ? 'checked' : ''} class="w-6 h-6 accent-orange-600">
                        <span class="font-black text-orange-900 text-sm">تفعيل حساب المطعم / بائع الأكل</span>
                    </label>

                    <div>
                        <label class="block text-xs font-black mb-2 text-slate-700">اسم المطعم</label>
                        <input type="text" id="restName" value="${sanitizeInput(user.restaurantName || user.name)}" class="w-full p-4 text-sm border border-slate-300 rounded-xl outline-none focus:border-orange-500 focus:ring-4 focus:ring-orange-500/10 bg-white transition-all shadow-inner" placeholder="مثال: بيتزا نابولي...">
                    </div>
                    
                    <div>
                        <label class="block text-xs font-black mb-2 text-slate-700">عنوان المطعم (مهم جداً للموزعين)</label>
                        <input type="text" id="restAddress" value="${sanitizeInput(user.restaurantAddress || '')}" class="w-full p-4 text-sm border border-slate-300 rounded-xl outline-none focus:border-orange-500 focus:ring-4 focus:ring-orange-500/10 bg-white transition-all shadow-inner" placeholder="مثال: حي الكرز، مقابل البريد...">
                    </div>

                    <button onclick="saveRestaurantSettings()" class="btn-modern w-full bg-slate-900 hover:bg-slate-800 text-white font-black py-4 rounded-xl shadow-lg shadow-slate-900/20 text-sm transition-all flex justify-center items-center gap-2"><i data-lucide="save" class="w-5 h-5"></i> حفظ الإعدادات</button>
                </div>

                <hr class="border-slate-200 mb-6">

                <h3 class="font-black text-xl text-slate-800 mb-4 flex items-center gap-2"><i data-lucide="list-plus" class="w-6 h-6 text-orange-500"></i> إضافة وجبة للقائمة</h3>
                <div class="bg-slate-50 p-5 rounded-2xl border border-slate-200 space-y-4 mb-8 shadow-inner">
                    <div class="flex gap-4">
                        <label class="w-24 h-24 bg-white border-2 border-dashed border-orange-300 rounded-2xl flex flex-col justify-center items-center text-orange-500 cursor-pointer hover:bg-orange-50 hover:border-orange-500 transition-colors flex-shrink-0 relative overflow-hidden group shadow-sm" id="menuImgBox">
                            <i data-lucide="camera" class="w-8 h-8 mb-1 group-hover:scale-110 transition-transform"></i><span class="text-[10px] font-bold">صورة الوجبة</span>
                            <input type="file" accept="image/*" class="hidden" onchange="handleMenuImage(this)">
                        </label>
                        <div class="flex-1 space-y-3">
                            <input type="text" id="menuItemName" class="w-full p-3 text-sm border border-slate-300 rounded-xl outline-none focus:border-orange-500 bg-white" placeholder="اسم الوجبة (مثال: شاورما)">
                            <input type="number" id="menuItemPrice" class="w-full p-3 text-sm border border-slate-300 rounded-xl outline-none focus:border-orange-500 bg-white" placeholder="السعر (د.ج)">
                        </div>
                    </div>
                    <input type="text" id="menuItemDesc" class="w-full p-3 text-sm border border-slate-300 rounded-xl outline-none focus:border-orange-500 bg-white" placeholder="وصف قصير للمكونات...">
                    <button onclick="addMenuItem()" class="btn-modern w-full bg-orange-500 hover:bg-orange-600 text-white font-black py-3.5 rounded-xl shadow-lg shadow-orange-500/30 text-sm flex justify-center items-center gap-2">إضافة للقائمة <i data-lucide="plus-circle" class="w-5 h-5"></i></button>
                </div>

                <h3 class="font-black text-xl text-slate-800 mb-4">قائمة وجباتي الحالية</h3>
                <div class="space-y-3 max-h-80 overflow-y-auto pr-2">
                    ${(user.foodMenu || []).length === 0 ? '<p class="text-sm text-slate-400 text-center py-6 font-bold bg-slate-50 rounded-2xl border border-dashed border-slate-200">القائمة فارغة</p>' : ''}
                    ${(user.foodMenu || []).map(item => `
                        <div class="bg-white p-3 rounded-2xl border border-slate-200 flex items-center justify-between shadow-sm hover:shadow-md transition-shadow">
                            <div class="flex items-center gap-3">
                                ${item.image ? `<img src="${item.image}" class="w-14 h-14 rounded-xl object-cover border border-slate-100">` : `<div class="w-14 h-14 bg-orange-50 rounded-xl flex justify-center items-center text-orange-400 border border-orange-100"><i data-lucide="soup" class="w-6 h-6"></i></div>`}
                                <div><p class="font-black text-sm text-slate-800 mb-1">${sanitizeInput(item.name)}</p><p class="text-[11px] bg-emerald-100 text-emerald-700 px-2 py-0.5 rounded-md font-black inline-block border border-emerald-200">${item.price} د.ج</p></div>
                            </div>
                            <button onclick="deleteMenuItem('${item.id}')" class="btn-modern text-red-500 bg-red-50 p-3 rounded-xl hover:bg-red-500 hover:text-white transition-colors border border-red-100"><i data-lucide="trash-2" class="w-5 h-5"></i></button>
                        </div>
                    `).join('')}
                </div>
            </div>`;
            mainContent.innerHTML = html; lucide.createIcons();
        };

        window.handleMenuImage = function(input) {
            window.triggerHaptic('light');
            if (input.files && input.files[0]) {
                compressImage(input.files[0], 300, (base64) => {
                    tempMenuImageBase64 = base64;
                    document.getElementById('menuImgBox').innerHTML = `<img src="${base64}" class="w-full h-full object-cover absolute inset-0 rounded-2xl">`;
                }, 0.4); 
            }
        };

        window.saveRestaurantSettings = async function() {
            window.triggerHaptic('light');
            const isRest = document.getElementById('isRestCheckbox').checked;
            const rName = document.getElementById('restName').value;
            const rAddr = document.getElementById('restAddress').value;
            Swal.fire({title: 'جاري الحفظ...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.users, currentUserPhone), { isRestaurant: isRest, restaurantName: sanitizeInput(rName), restaurantAddress: sanitizeInput(rAddr) });
            window.triggerHaptic('success');
            Swal.fire({toast:true, position:'top', icon:'success', title:'تم حفظ الإعدادات', timer:1500, showConfirmButton:false});
        };

        window.addMenuItem = async function() {
            window.triggerHaptic('light');
            const name = document.getElementById('menuItemName').value;
            const price = parseInt(document.getElementById('menuItemPrice').value);
            const desc = document.getElementById('menuItemDesc').value;
            if(!name || !price) {
                window.triggerHaptic('heavy');
                return Swal.fire({icon:'error', text:'أدخل اسم وسعر الوجبة'});
            }
            Swal.fire({title: 'جاري الإضافة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            try {
                const newItem = { id: crypto.randomUUID(), name: sanitizeInput(name), price: price, desc: sanitizeInput(desc), image: tempMenuImageBase64 || null };
                await updateDoc(doc(colPaths.users, currentUserPhone), { foodMenu: arrayUnion(newItem) });
                tempMenuImageBase64 = null; renderMenuManager(); Swal.close(); window.triggerHaptic('success');
            } catch (error) { Swal.fire({icon: 'error', text: 'حدث خطأ أثناء إضافة الوجبة.'}); }
        };

        window.deleteMenuItem = async function(id) {
            window.triggerHaptic('heavy');
            const user = DB.shops[currentUserPhone];
            const updatedMenu = user.foodMenu.filter(i => i.id !== id);
            Swal.fire({title: 'جاري الحذف...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.users, currentUserPhone), { foodMenu: updatedMenu });
            renderMenuManager(); Swal.close();
        };

        window.approveFoodOrderByRestaurant = async function(orderId) {
            window.triggerHaptic('success');
            Swal.fire({title: 'قبول وبحث عن موزع...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.orders, orderId), { status: 'pending' }); 
            Swal.fire({toast:true, position:'top', icon:'success', title:'تم قبول الطلب، هو الآن يظهر للموزعين!', timer:2500, showConfirmButton:false});
        };

        window.rejectFoodOrderByRestaurant = async function(orderId) {
            window.triggerHaptic('heavy');
            Swal.fire({ title: 'رفض الطلب', text: 'هل أنت متأكد من رفض وتلغاء هذا الطلب؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: { popup: 'rounded-3xl' } }).then(async r => {
                if(r.isConfirmed) {
                    await deleteDoc(doc(colPaths.orders, orderId));
                    Swal.fire({toast:true, position:'top', icon:'success', title:'تم إلغاء الطلب', timer:1500, showConfirmButton:false});
                }
            });
        };
        
        window.toggleDarkMode = function() {
            window.triggerHaptic('light'); document.body.classList.toggle('dark-mode');
            localStorage.setItem('deli_dark_mode', document.body.classList.contains('dark-mode')); lucide.createIcons();
        };

        window.renderProfileView = function(skipSkeleton = false) {
            activeView = 'profile'; const mainContent = document.getElementById('mainContent');
            if (!skipSkeleton) {
                mainContent.innerHTML = getSkeletonHTML('card', 2);
                setTimeout(() => { window.renderProfileView(true); }, 300);
                return;
            }

            const user = DB.distributors[currentUserPhone] || DB.shops[currentUserPhone] || DB.foodUsers[currentUserPhone];
            
            let avatars = []; let colorTheme = 'emerald';
            if(currentUserRole === 'distributor') { avatars = ['truck', 'car', 'bike', 'navigation']; colorTheme = 'yellow'; }
            else if(currentUserRole === 'shop') { avatars = ['store', 'user', 'shopping-bag', 'building']; colorTheme = 'emerald'; }
            else if(currentUserRole === 'food_user') { avatars = ['user', 'pizza', 'coffee', 'smile']; colorTheme = 'orange'; }
            
            tempAvatar = user?.avatar || avatars[0];
            const isDark = document.body.classList.contains('dark-mode');

            let avatarDisplayHTML = tempAvatar.startsWith('data:image') 
                ? `<img src="${tempAvatar}" class="w-full h-full object-cover rounded-full">` 
                : `<i data-lucide="${tempAvatar}" class="w-8 h-8 text-${colorTheme}-600"></i>`;
                
            let distStatsHTML = '';
            if (currentUserRole === 'distributor') {
                const totalRating = user?.totalRatingScore || 0;
                const totalDeliveries = user?.completedDeliveries || 0;
                let avgRating = totalDeliveries > 0 ? (totalRating / totalDeliveries).toFixed(1) : 'جديد';
                
                distStatsHTML = `
                <div class="flex gap-4 mb-5">
                    <div class="flex-1 bg-white p-3 rounded-2xl border border-slate-100 shadow-sm text-center">
                        <p class="text-[10px] text-slate-500 font-bold mb-1">التقييم</p>
                        <p class="font-black text-lg text-yellow-500 flex items-center justify-center gap-1">${avgRating} <i data-lucide="star" class="w-4 h-4 fill-current"></i></p>
                    </div>
                    <div class="flex-1 bg-white p-3 rounded-2xl border border-slate-100 shadow-sm text-center">
                        <p class="text-[10px] text-slate-500 font-bold mb-1">الطلبيات المنجزة</p>
                        <p class="font-black text-lg text-emerald-500 flex items-center justify-center gap-1">${totalDeliveries} <i data-lucide="check-circle" class="w-4 h-4"></i></p>
                    </div>
                </div>`;
            }

            let vipDaysHtml = '';
            if(isUserSubscribed(currentUserPhone)) {
                const daysLeft = Math.ceil((user.subscriptionEnd - Date.now()) / (1000 * 60 * 60 * 24));
                vipDaysHtml = `
                <div class="mt-4 bg-gradient-to-r from-yellow-400 to-yellow-500 p-4 rounded-2xl shadow-lg border border-yellow-300 flex justify-between items-center animate-fade-in-up">
                    <div>
                        <h3 class="font-black text-slate-900 flex items-center gap-2"><i data-lucide="crown" class="w-5 h-5"></i> باقة VIP مفعلة</h3>
                        <p class="text-xs text-yellow-900 font-bold mt-1">تستمتع بكافة الميزات الاحترافية</p>
                    </div>
                    <div class="bg-slate-900 text-white flex flex-col items-center justify-center w-14 h-14 rounded-xl shadow-inner border border-slate-700">
                        <span class="text-lg font-black leading-none">${daysLeft > 0 ? daysLeft : 0}</span>
                        <span class="text-[9px]">يوم</span>
                    </div>
                </div>`;
            }

            let html = `
            <div class="glass-card p-6 mt-2 animate-fade-in-up border-t-4 border-${colorTheme}-400">
                <div class="flex justify-between items-start border-b border-slate-200 pb-6 mb-6">
                    <div class="flex items-center gap-4">
                        <div id="mainAvatarPreview" class="w-20 h-20 bg-slate-50 rounded-full flex items-center justify-center border-[3px] border-${colorTheme}-400 shadow-lg overflow-hidden relative group">
                            ${avatarDisplayHTML}
                        </div>
                        <div>
                            <p class="text-[10px] font-black text-${colorTheme}-500 mb-0.5">${getGreeting()}</p>
                            <h2 class="text-2xl font-black text-slate-800 mb-1">${sanitizeInput(user?.name) || 'المستخدم'}</h2>
                            <p class="text-xs text-slate-500 font-mono bg-slate-100 px-2 py-1 rounded inline-block tracking-widest">${currentUserPhone}</p>
                        </div>
                    </div>
                    <!-- زر تحويل الرصيد الجديد -->
                    <button onclick="transferBalance()" class="btn-modern bg-emerald-50 text-emerald-600 p-3 rounded-xl border border-emerald-100 shadow-sm hover:bg-emerald-600 hover:text-white transition-all flex flex-col items-center gap-1" title="تحويل رصيد لصديق">
                        <i data-lucide="send-to-back" class="w-5 h-5"></i>
                        <span class="text-[9px] font-black">تحويل رصيد</span>
                    </button>
                </div>
                
                ${distStatsHTML}
                ${vipDaysHtml}

                <div class="space-y-5 mt-5">
                    <div class="flex justify-between items-center bg-slate-50 p-4 rounded-2xl border border-slate-200">
                        <div class="flex items-center gap-2">
                            <i data-lucide="moon" class="w-5 h-5 text-indigo-500"></i>
                            <span class="text-sm font-black text-slate-700">الوضع الليلي</span>
                        </div>
                        <label class="relative inline-flex items-center cursor-pointer" onclick="window.triggerHaptic('light')">
                            <input type="checkbox" class="sr-only peer" onchange="toggleDarkMode()" ${isDark ? 'checked' : ''}>
                            <div class="w-11 h-6 bg-slate-300 peer-focus:outline-none rounded-full peer peer-checked:after:-translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:right-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-indigo-500"></div>
                        </label>
                    </div>

                    <div>
                        <label class="block text-xs font-black mb-2 text-slate-700">${currentUserRole === 'shop' ? 'الاسم / اسم المحل' : 'الاسم الكامل'}</label>
                        <div class="relative">
                            <i data-lucide="edit-3" class="absolute top-4 rtl:right-4 ltr:left-4 w-5 h-5 text-slate-400"></i>
                            <input type="text" id="profileName" value="${user?.name || ''}" class="w-full p-4 rtl:pr-12 ltr:pl-12 text-sm border border-slate-300 rounded-2xl outline-none focus:border-${colorTheme}-500 focus:ring-4 focus:ring-${colorTheme}-500/10 bg-white transition-all shadow-inner" placeholder="تغيير الاسم...">
                        </div>
                    </div>
                    
                    <div>
                        <label class="block text-xs font-black mb-2 text-slate-700">تغيير الرقم السري (كلمة المرور)</label>
                        <div class="relative">
                            <i data-lucide="lock" class="absolute top-4 rtl:right-4 ltr:left-4 w-5 h-5 text-slate-400"></i>
                            <input type="password" id="profilePin" class="w-full p-4 rtl:pr-12 ltr:pl-12 text-sm border border-slate-300 rounded-2xl outline-none focus:border-${colorTheme}-500 focus:ring-4 focus:ring-${colorTheme}-500/10 bg-white transition-all shadow-inner text-center tracking-widest" placeholder="أدخل رقماً جديداً (6 أرقام كحد أدنى) ليتم تغييره">
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-black mb-2 text-slate-700">تغيير صورة العرض</label>
                        <div class="flex items-center gap-3 bg-slate-50 p-4 rounded-2xl border border-slate-200 overflow-x-auto scrollbar-hide shadow-inner" id="avatarSelection">
                            <label class="flex flex-col items-center justify-center gap-1 w-14 h-14 rounded-full border-2 border-dashed border-slate-400 hover:border-${colorTheme}-500 bg-white cursor-pointer transition-all hover:scale-105 flex-shrink-0 shadow-sm" onclick="window.triggerHaptic('light')">
                                <i data-lucide="camera" class="w-5 h-5 text-slate-500"></i>
                                <input type="file" accept="image/*" class="hidden" onchange="handleRealImageUpload(this, '${colorTheme}')">
                            </label>
                            ${avatars.map(icon => `
                                <button onclick="selectAvatar('${icon}', '${colorTheme}')" class="btn-modern avatar-btn w-14 h-14 rounded-full flex items-center justify-center border-2 ${tempAvatar === icon ? `border-${colorTheme}-500 bg-${colorTheme}-100 shadow-md` : 'border-transparent bg-white shadow-sm'} transition-all hover:scale-110 flex-shrink-0" data-icon="${icon}">
                                    <i data-lucide="${icon}" class="w-6 h-6 ${tempAvatar === icon ? `text-${colorTheme}-600` : 'text-slate-400'}"></i>
                                </button>
                            `).join('')}
                        </div>
                    </div>

                    <button onclick="saveProfile()" class="btn-modern w-full bg-slate-900 hover:bg-slate-800 text-white font-black py-4 rounded-2xl mt-8 shadow-xl shadow-slate-900/20 flex justify-center items-center gap-2 text-base transition-all">
                        <i data-lucide="save" class="w-5 h-5"></i> حفظ التغييرات
                    </button>
                </div>
            </div>

            ${(currentUserRole === 'distributor' || currentUserRole === 'food_user' || currentUserRole === 'shop') ? `
            <div class="mt-5 glass-card p-6 border-2 border-yellow-400 bg-gradient-to-br from-yellow-50 to-amber-50 shadow-[0_15px_30px_rgba(250,204,21,0.2)] animate-fade-in-up">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="font-black text-xl text-yellow-900 flex items-center gap-2"><i data-lucide="gift" class="w-7 h-7 text-yellow-500 animate-bounce"></i> الهدية الذهبية 🌟</h3>
                    <span class="bg-gradient-to-r from-yellow-400 to-yellow-500 text-slate-900 font-black px-4 py-1.5 rounded-full shadow-md text-sm border border-yellow-300">${user?.stars || 0} / 100</span>
                </div>
                <p class="text-[11px] text-yellow-800 font-bold mb-5 leading-relaxed bg-yellow-100/50 p-3 rounded-xl border border-yellow-200">
                    احصل على 3 نجوم لكل 500 د.ج يتم شحنها في رصيدك، ونجمة واحدة (1) عن كل طلبية ناجحة تكتمل. اجمع 100 نجمة واربح 1000 د.ج مجاناً!
                </p>
                <div class="w-full bg-yellow-200 rounded-full h-3 mb-5 shadow-inner overflow-hidden border border-yellow-300">
                    <div class="bg-gradient-to-r from-yellow-400 via-amber-400 to-yellow-500 h-3 rounded-full transition-all duration-1000 relative" style="width: ${Math.min((user?.stars || 0), 100)}%">
                        <div class="absolute inset-0 bg-white/20 w-full h-full animate-[shineText_2s_infinite]"></div>
                    </div>
                </div>
                ${(user?.stars || 0) >= 100 && !user?.rewardRequested ? `
                    <button onclick="requestReward()" class="btn-modern w-full bg-gradient-to-r from-yellow-400 to-yellow-500 hover:from-yellow-500 hover:to-yellow-600 text-slate-900 font-black py-4 rounded-2xl shadow-xl shadow-yellow-500/30 flex justify-center items-center gap-2 transition-all text-base border border-yellow-300"><i data-lucide="sparkles" class="w-6 h-6"></i> اطلب هديتك الآن (1000 د.ج)</button>
                ` : user?.rewardRequested ? `
                    <button disabled class="w-full bg-slate-200 text-slate-500 font-black py-4 rounded-2xl shadow-inner flex justify-center items-center gap-2 cursor-not-allowed border border-slate-300"><i data-lucide="clock" class="w-6 h-6"></i> جاري مراجعة طلب الهدية...</button>
                ` : `
                    <button disabled class="w-full bg-yellow-100 text-yellow-600 font-black py-4 rounded-2xl shadow-inner flex justify-center items-center gap-2 cursor-not-allowed border border-yellow-200"><i data-lucide="lock" class="w-6 h-6"></i> أكمل 100 نجمة لفتح القفل</button>
                `}
            </div>
            ` : ''}
            
            ${currentUserRole === 'shop' ? `
            <div class="mt-5 bg-gradient-to-br from-orange-50 to-orange-100 p-5 rounded-3xl border border-orange-200 shadow-lg shadow-orange-500/10 animate-fade-in-up delay-100">
                <h3 class="font-black text-base text-orange-900 mb-2 flex items-center gap-2"><i data-lucide="chef-hat" class="w-6 h-6 text-orange-500"></i> هل تملك مطعماً أو تبيع الأكل؟</h3>
                <p class="text-xs text-orange-800 font-bold mb-4 leading-relaxed">اعرض وجباتك للآلاف من المستخدمين واجعل الموزعين يوصلونها لزبائنك بكل سهولة.</p>
                <button onclick="renderMenuManager()" class="btn-modern w-full bg-orange-500 hover:bg-orange-600 text-white font-black py-4 rounded-2xl text-sm transition-all shadow-lg shadow-orange-500/30 flex items-center justify-center gap-2">
                    إدارة المطعم والوجبات 🍔 <i data-lucide="arrow-left" class="w-5 h-5"></i>
                </button>
            </div>
            ` : ''}

            <button onclick="openSupportChat()" class="btn-modern w-full mt-5 bg-white hover:bg-slate-50 text-slate-800 font-black py-4 rounded-2xl shadow-md flex justify-center items-center gap-2 text-sm transition-all border border-slate-200">
                <i data-lucide="headset" class="w-6 h-6 text-blue-600"></i> تواصل مع الإدارة (الدعم)
            </button>`;
            mainContent.innerHTML = html; lucide.createIcons(); buildNavTabs(currentUserRole);
        };
        
        // --- نظام الخريطة الذكي ---
        window.orderCoords = { startLat: null, startLon: null, endLat: null, endLon: null };
        window.mapTimeout = null;

        document.addEventListener('click', function(e) {
            document.querySelectorAll('.map-results-container').forEach(el => {
                if(!el.contains(e.target) && e.target.tagName !== 'INPUT') el.classList.remove('show');
            });
        });

        window.searchLocationAPI = function(inputEl, containerId, type, isFood = false) {
            clearTimeout(window.mapTimeout);
            const val = inputEl.value;
            const container = document.getElementById(containerId);
            
            if(val.length < 3) { container.classList.remove('show'); return; }

            container.innerHTML = `<div class="p-4 text-center text-slate-400 font-bold text-xs flex justify-center items-center gap-2"><i data-lucide="loader-2" class="w-4 h-4 animate-spin text-emerald-500"></i> جاري البحث...</div>`;
            container.classList.add('show'); lucide.createIcons();

            window.mapTimeout = setTimeout(() => {
                fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(val)}&countrycodes=dz&limit=5`)
                .then(res => res.json())
                .then(data => {
                    container.innerHTML = '';
                    if(data.length === 0) { container.innerHTML = `<div class="p-4 text-center text-slate-400 font-bold text-xs">لا توجد نتائج مطابقة</div>`; return; }
                    
                    data.forEach(item => {
                        const div = document.createElement('div');
                        div.className = "p-3 border-b border-slate-100 hover:bg-slate-50 cursor-pointer text-xs font-bold text-slate-700 transition-colors";
                        const parts = item.display_name.split(',');
                        const mainName = parts[0]; const subName = parts.slice(1).join(',').substring(0, 40) + '...';
                        
                        div.innerHTML = `<div class="flex items-center gap-2"><i data-lucide="map-pin" class="w-4 h-4 text-slate-400 flex-shrink-0"></i> <div><div class="text-slate-900">${mainName}</div><div class="text-[10px] text-slate-500 font-normal mt-0.5">${subName}</div></div></div>`;
                        
                        div.onclick = function() {
                            window.triggerHaptic('light'); inputEl.value = item.display_name; container.classList.remove('show');
                            if(type === 'start') { window.orderCoords.startLat = item.lat; window.orderCoords.startLon = item.lon; } 
                            else { window.orderCoords.endLat = item.lat; window.orderCoords.endLon = item.lon; }
                            calculateDistanceIfBothSet(isFood);
                        };
                        container.appendChild(div);
                    });
                    lucide.createIcons();
                }).catch(e => { container.innerHTML = `<div class="p-4 text-center text-red-400 font-bold text-xs">خطأ في الاتصال بالخريطة</div>`; });
            }, 600);
        };
        
        window.getGPSLocation = function(type, isFood = false) {
            window.triggerHaptic('light');
            if (!navigator.geolocation) return Swal.fire({icon: 'error', text: 'متصفحك لا يدعم تحديد الموقع (GPS).'});
            
            Swal.fire({title: 'جاري تحديد الموقع...', text: 'يتم الآن قراءة الخريطة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            
            navigator.geolocation.getCurrentPosition(
                (position) => {
                    const lat = position.coords.latitude; const lon = position.coords.longitude;
                    fetch(`https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lon}`)
                    .then(res => res.json())
                    .then(data => {
                        const addressName = data.display_name || "موقع محدد عبر GPS";
                        if(type === 'start') {
                            window.orderCoords.startLat = lat; window.orderCoords.startLon = lon;
                            const btn = document.getElementById('btnGpsStart');
                            if(btn) { btn.classList.add('bg-emerald-100', 'text-emerald-600', 'border-emerald-300'); btn.innerHTML = '<i data-lucide="check-circle" class="w-5 h-5"></i>'; }
                            if(document.getElementById('sAddr')) document.getElementById('sAddr').value = addressName;
                        } else {
                            window.orderCoords.endLat = lat; window.orderCoords.endLon = lon;
                            const btn = document.getElementById('btnGpsEnd');
                            if(btn) { btn.classList.add('bg-emerald-100', 'text-emerald-600', 'border-emerald-300'); btn.innerHTML = '<i data-lucide="check-circle" class="w-5 h-5"></i>'; }
                            if(document.getElementById('sDest')) document.getElementById('sDest').value = addressName;
                            if(document.getElementById('foodDestInput')) document.getElementById('foodDestInput').value = addressName;
                        }
                        calculateDistanceIfBothSet(isFood);
                        Swal.close(); window.triggerHaptic('success'); lucide.createIcons();
                    }).catch(e => { Swal.fire({icon: 'error', text: 'فشل في الاتصال بالخريطة، حاول مجدداً.'}); });
                },
                (error) => { Swal.fire({icon: 'error', text: 'فشل تحديد الموقع. تأكد من تفعيل الـ GPS وصلاحيات المتصفح.'}); },
                { enableHighAccuracy: true, timeout: 10000, maximumAge: 0 }
            );
        };
        
        function calculateDistanceIfBothSet(isFood = false) {
            if(window.orderCoords.startLat && window.orderCoords.endLat) {
                const R = 6371;
                const dLat = (window.orderCoords.endLat - window.orderCoords.startLat) * (Math.PI/180);
                const dLon = (window.orderCoords.endLon - window.orderCoords.startLon) * (Math.PI/180);
                const a = Math.sin(dLat/2) * Math.sin(dLat/2) + Math.cos(window.orderCoords.startLat * (Math.PI/180)) * Math.cos(window.orderCoords.endLat * (Math.PI/180)) * Math.sin(dLon/2) * Math.sin(dLon/2);
                const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
                const d = R * c; 
                
                calculatedDistance = d.toFixed(1);
                const suggestedPrice = window.calculateDynamicPrice(calculatedDistance);
                
                const display = document.getElementById('distanceDisplay');
                if(display) {
                    display.innerHTML = `
                        <div class="flex flex-col items-center">
                            <span><i data-lucide="route" class="w-4 h-4 inline mb-1"></i> المسافة: <b>${calculatedDistance} كم</b></span>
                            <span class="text-[10px] text-slate-500 font-bold mt-1">(السعر المقترح: ${suggestedPrice} د.ج)</span>
                        </div>
                    `;
                    display.classList.remove('hidden'); display.classList.add('flex'); lucide.createIcons();
                }
                
                const priceInput = isFood ? document.getElementById('foodDeliveryPrice') : document.getElementById('sPrice');
                if(priceInput) priceInput.value = suggestedPrice;
            }
        }

         window.generateReceipt = function(orderId) {
            window.triggerHaptic('success');
            const order = DB.orders.find(o => o.id === orderId);
            if (!order) return;
            
            const canvas = document.createElement('canvas'); canvas.width = 600; canvas.height = 800; const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            ctx.fillStyle = '#0f172a'; ctx.fillRect(0, 0, canvas.width, 140);
            ctx.fillStyle = '#D4AF37'; ctx.font = 'bold 50px Arial, sans-serif'; ctx.textAlign = 'center'; ctx.fillText('DeliDZ', canvas.width/2, 70);
            ctx.fillStyle = '#ffffff'; ctx.font = '22px Arial, sans-serif'; ctx.fillText('وصل طلبية إلكتروني - E-Receipt', canvas.width/2, 110);
            
            ctx.fillStyle = '#1e293b'; ctx.textAlign = 'right'; ctx.font = 'bold 24px Arial, sans-serif'; let y = 200;
            ctx.fillText(`رقم الطلبية: ${order.id.slice(0,8).toUpperCase()}`, 550, y); y += 50;
            ctx.fillText(`التاريخ والوقت: ${order.time} | ${new Date(order.timestamp).toLocaleDateString()}`, 550, y); y += 60;
            
            ctx.strokeStyle = '#cbd5e1'; ctx.lineWidth = 2; ctx.beginPath(); ctx.moveTo(50, y); ctx.lineTo(550, y); ctx.stroke(); y += 50;

            ctx.font = '24px Arial, sans-serif';
            ctx.fillText(`المنتج: ${sanitizeInput(order.orderType)}`, 550, y); y += 50;
            ctx.fillText(`من (المصدر): ${sanitizeInput(order.fullAddress)}`, 550, y); y += 50;
            ctx.fillText(`إلى (الوجهة): ${sanitizeInput(order.destination)}`, 550, y); y += 50;
            if(order.distanceKM) { ctx.fillText(`المسافة: ${order.distanceKM} كم`, 550, y); y += 50; }
            
            y += 30; ctx.fillStyle = '#f0fdf4'; ctx.fillRect(50, y, 500, 90); ctx.strokeStyle = '#6ee7b7'; ctx.strokeRect(50, y, 500, 90);
            ctx.fillStyle = '#059669'; ctx.font = 'bold 32px Arial, sans-serif'; ctx.textAlign = 'center';
            ctx.fillText(`سعر التوصيل المدفوع: ${order.price} د.ج`, canvas.width/2, y + 55);
            
            ctx.fillStyle = '#94a3b8'; ctx.font = '16px Arial, sans-serif'; ctx.textAlign = 'left'; ctx.fillText('إمضاء المدير:', 50, 690);
            ctx.save(); ctx.translate(60, 735); ctx.rotate(-0.1); ctx.fillStyle = '#0f172a'; ctx.font = 'italic 45px "Brush Script MT", "Lucida Handwriting", "Segoe Script", cursive'; ctx.fillText('hmimi', 0, 0); ctx.restore(); 

            ctx.fillStyle = '#64748b'; ctx.font = '18px Arial, sans-serif'; ctx.textAlign = 'center'; ctx.fillText('تم التوصيل بنجاح ✅ - شكراً لاستخدامكم منصة DeliDZ!', canvas.width/2, 770);
            
            const link = document.createElement('a'); link.download = `DeliDZ-Receipt-${order.id.slice(0,6)}.png`; link.href = canvas.toDataURL('image/png'); link.click();
            Swal.fire({toast: true, position:'top', icon:'success', title:'تم حفظ الوصل في جهازك!', timer:2000, showConfirmButton:false});
        };

        window.shareOrder = async function(orderId) {
            window.triggerHaptic('light');
            const order = DB.orders.find(o => o.id === orderId); if (!order) return;
            const shareText = `📦 طلبية جديدة من منصة DeliDZ\n\n📌 المنتج: ${sanitizeInput(order.orderType)}\n📍 من: ${sanitizeInput(order.fullAddress)}\n🏁 إلى: ${sanitizeInput(order.destination)}\n💰 سعر التوصيل: ${order.price} د.ج\n📞 للتواصل: ${order.phone}\n\nحمل التطبيق وابدأ العمل: https://delidz.delidz-pitchou.workers.dev/`;
            
            if (navigator.share) {
                try { await navigator.share({ title: 'طلبية DeliDZ', text: shareText }); } catch (err) { console.log('Error sharing', err); }
            } else {
                navigator.clipboard.writeText(shareText); Swal.fire({toast:true, position:'top', icon:'success', title:'تم نسخ تفاصيل الطلبية لمشاركتها', timer:2000, showConfirmButton:false});
            }
        };

        window.renderShopView = function(tab = 'post', skipSkeleton = false) {
            activeView = tab; const mainContent = document.getElementById('mainContent'); let html = '';
            const user = DB.shops[currentUserPhone];
            const defaultShopName = user && user.name !== "محل جديد" ? user.name : '';

            if (tab === 'post') {
                seenOrdersCount = DB.orders.length; updateNotificationBadges();
                window.orderCoords = { startLat: null, startLon: null, endLat: null, endLon: null };
                calculatedDistance = 0;
                
                html += getVipBannerHTML();
                html += `
                <div class="glass-card p-6 mt-2 shadow-xl animate-fade-in-up border-t-4 border-emerald-400">
                    <div class="text-center mb-6 border-b border-slate-200 pb-5">
                        <div class="w-16 h-16 bg-emerald-100 rounded-2xl flex items-center justify-center mx-auto mb-3 text-emerald-500 shadow-inner border border-emerald-200 rotate-3"><i data-lucide="package-plus" class="w-8 h-8"></i></div>
                        <h2 class="text-2xl font-black text-slate-800">${t('post_title')}</h2>
                        <p class="text-[11px] text-emerald-700 font-black bg-emerald-50 inline-block px-3 py-1 rounded-lg mt-2 border border-emerald-100 shadow-sm">خدمة مجانية 100%</p>
                    </div>
                    <form onsubmit="handlePostOrder(event)" class="space-y-5">
                        <div>
                            <label class="block text-xs font-black mb-2 text-slate-700">${t('name_label')}</label>
                            <input type="text" id="sName" value="${sanitizeInput(defaultShopName)}" required class="w-full p-4 text-sm border border-slate-300 rounded-2xl focus:border-emerald-500 outline-none focus:ring-4 focus:ring-emerald-500/10 bg-white transition-all shadow-inner" placeholder="اسمك أو اسم محلك...">
                        </div>
                        <div>
                            <label class="block text-xs font-black mb-2 text-slate-700">${t('prod_label')}</label>
                            <input type="text" id="sType" required class="w-full p-4 text-sm border border-slate-300 rounded-2xl focus:border-emerald-500 outline-none focus:ring-4 focus:ring-emerald-500/10 bg-white transition-all shadow-inner" placeholder="مثال: طرد، ملابس، وثائق...">
                        </div>
                        <div class="grid grid-cols-2 gap-4">
                            <div class="relative">
                                <label class="block text-xs font-black mb-2 text-slate-700">${t('loc_label')}</label>
                                <div class="flex gap-2 items-center relative">
                                    <input type="text" id="sAddr" oninput="searchLocationAPI(this, 'sAddrResults', 'start')" required class="w-full p-4 pl-12 text-sm border border-slate-300 rounded-2xl focus:border-emerald-500 outline-none focus:ring-4 focus:ring-emerald-500/10 bg-white transition-all shadow-inner relative z-40" placeholder="من أين؟" autocomplete="off">
                                    <button type="button" id="btnGpsStart" onclick="getGPSLocation('start')" class="absolute left-2 top-2 w-10 h-10 bg-slate-100 border border-slate-300 rounded-xl flex items-center justify-center text-slate-500 hover:bg-slate-200 transition-colors shadow-sm z-40" title="تحديد موقعي (GPS)"><i data-lucide="map-pin" class="w-5 h-5"></i></button>
                                    <div id="sAddrResults" class="map-results-container"></div>
                                </div>
                            </div>
                            <div class="relative">
                                <label class="block text-xs font-black mb-2 text-slate-700">${t('dest_label')}</label>
                                <div class="flex gap-2 items-center relative">
                                    <input type="text" id="sDest" oninput="searchLocationAPI(this, 'sDestResults', 'end')" required class="w-full p-4 pl-12 text-sm border border-slate-300 rounded-2xl focus:border-emerald-500 outline-none focus:ring-4 focus:ring-emerald-500/10 bg-yellow-50 transition-all shadow-inner relative z-40" placeholder="إلى أين؟" autocomplete="off">
                                    <button type="button" id="btnGpsEnd" onclick="getGPSLocation('end')" class="absolute left-2 top-2 w-10 h-10 bg-slate-100 border border-slate-300 rounded-xl flex items-center justify-center text-slate-500 hover:bg-slate-200 transition-colors shadow-sm z-40" title="تحديد الوجهة (GPS)"><i data-lucide="map-pin" class="w-5 h-5"></i></button>
                                    <div id="sDestResults" class="map-results-container"></div>
                                </div>
                            </div>
                        </div>
                        <div id="distanceDisplay" class="hidden items-center gap-2 text-sm text-blue-600 bg-blue-50 p-3 rounded-xl border border-blue-200 shadow-sm font-black w-full justify-center relative z-30 flex-col"></div>
                        
                        <div class="bg-emerald-50/50 p-4 rounded-2xl border border-emerald-200 shadow-inner relative z-30">
                            <label class="block text-xs font-black mb-2 text-emerald-900 flex items-center gap-1.5"><i data-lucide="wallet" class="w-4 h-4"></i> سعر التوصيل (د.ج)</label>
                            <input type="number" id="sPrice" required class="w-full p-4 text-sm border border-emerald-300 rounded-xl focus:border-emerald-600 outline-none bg-white text-emerald-900 font-black shadow-sm" placeholder="يتم حسابه تلقائياً أو أدخله يدوياً">
                        </div>
                        <div class="relative z-30">
                            <label class="block text-xs font-black mb-2 text-slate-700">${t('desc_label')}</label>
                            <textarea id="sDesc" rows="2" class="w-full p-4 text-sm border border-slate-300 rounded-2xl focus:border-emerald-500 outline-none focus:ring-4 focus:ring-emerald-500/10 bg-white transition-all shadow-inner" placeholder="تفاصيل العنوان، وقت الاستلام..."></textarea>
                        </div>
                        <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 shadow-inner relative z-30">
                            <label class="block text-xs font-black mb-2 text-slate-700">${t('phone_label')}</label>
                            <input type="tel" id="sPhone" required pattern="^0[567]\\d{8}$" oninput="this.value = this.value.replace(/[^0-9]/g, '').slice(0, 10)" class="w-full p-4 text-base border border-slate-300 rounded-xl text-center tracking-widest font-black bg-white shadow-sm" dir="ltr" value="${currentUserPhone}">
                        </div>
                        <label class="flex items-center gap-3 bg-red-50 p-4 rounded-2xl border border-red-200 cursor-pointer hover:bg-red-100 transition-colors shadow-sm relative z-30" onclick="window.triggerHaptic('light')">
                            <input type="checkbox" id="sUrgent" class="w-5 h-5 accent-red-600">
                            <span class="text-sm font-black text-red-800 flex items-center gap-1">${t('is_urgent')} <i data-lucide="siren" class="w-5 h-5 animate-pulse text-red-500"></i></span>
                        </label>
                        <button type="submit" class="btn-modern w-full bg-slate-900 hover:bg-emerald-600 text-white font-black py-4 rounded-2xl mt-6 shadow-xl shadow-slate-900/20 flex justify-center items-center gap-2 text-base transition-all relative z-30">
                            <i data-lucide="send" class="w-5 h-5 rtl:-scale-x-100"></i> ${t('post_btn')}
                        </button>
                    </form>
                </div>`;
                mainContent.innerHTML = html; lucide.createIcons(); buildNavTabs(currentUserRole);
            } else {
                if (!skipSkeleton) {
                    mainContent.innerHTML = getSkeletonHTML('card', 2);
                    setTimeout(() => { window.renderShopView('history', true); }, 400);
                    return;
                }
                
                seenOrdersCount = DB.orders.length; updateNotificationBadges();
                html += `<div class="space-y-5 pb-8">`;
                
                if (user && user.isRestaurant) {
                    const incomingFoodOrders = DB.orders.filter(o => o.isFoodOrder && o.restaurantPhone === currentUserPhone).slice().reverse();
                    if (incomingFoodOrders.length > 0) {
                        html += `<div class="bg-orange-50 border-2 border-orange-300 p-5 rounded-3xl shadow-lg mb-8"><h3 class="font-black text-xl text-orange-900 mb-4 flex items-center gap-2"><i data-lucide="chef-hat" class="w-6 h-6 text-orange-500"></i> طلبات المطعم الواردة</h3><div class="space-y-4">`;
                        
                        incomingFoodOrders.sort((a,b) => {
                            const aVIP = isUserSubscribed(a.shopPhone); const bVIP = isUserSubscribed(b.shopPhone);
                            if(aVIP && !bVIP) return -1; if(!aVIP && bVIP) return 1; return 0;
                        }).forEach(o => {
                            const isBuyerVIP = isUserSubscribed(o.shopPhone);
                            const vipBadgeHTML = isBuyerVIP ? `<span class="bg-gradient-to-r from-yellow-300 to-yellow-500 text-slate-900 text-[10px] font-black px-2 py-1 rounded-md shadow-sm border border-yellow-400 flex items-center gap-1 animate-pulse"><i data-lucide="crown" class="w-3 h-3"></i> طلب VIP</span>` : '';
                            
                            let borderClass = 'border-slate-200 shadow-sm';
                            let badgeClass = 'bg-slate-100 text-slate-600 border border-slate-200';
                            let badgeText = '';

                            if (o.status === 'pending_restaurant') {
                                borderClass = 'border-orange-400 shadow-[0_10px_20px_rgba(249,115,22,0.15)]';
                                badgeClass = 'bg-red-100 text-red-700 border border-red-200';
                                badgeText = 'يحتاج موافقتك الآن';
                            } else if (o.status === 'pending') {
                                badgeText = 'يبحث عن موزع';
                            } else if (o.status === 'accepted') {
                                badgeClass = 'bg-blue-100 text-blue-700 border border-blue-200';
                                badgeText = 'قيد التوصيل 🚚';
                            } else if (o.status === 'delivered') {
                                borderClass = 'border-emerald-400 shadow-[0_10px_20px_rgba(16,185,129,0.15)] bg-emerald-50/30';
                                badgeClass = 'bg-emerald-100 text-emerald-800 border border-emerald-300 shadow-sm';
                                badgeText = 'تم التسليم للزبون بنجاح ✅';
                            }
                            
                            html += `
                            <div class="bg-white p-4 rounded-2xl border-2 ${borderClass} relative">
                                <div class="flex justify-between items-start mb-3">
                                    <div>
                                        <p class="font-black text-base text-slate-800">${sanitizeInput(o.orderType)}</p>
                                        <p class="text-[11px] text-slate-500 mt-1 font-bold"><i data-lucide="clock" class="w-3 h-3 inline"></i> ${o.time} | زبون: ${sanitizeInput(o.shopName)}</p>
                                    </div>
                                    <div class="flex flex-col items-end gap-1.5">
                                        <span class="text-[10px] font-black px-2 py-1 rounded-lg ${badgeClass}">${badgeText}</span>
                                        ${vipBadgeHTML}
                                    </div>
                                </div>
                                <div class="text-xs font-bold text-slate-700 mb-4 p-3 bg-slate-50 rounded-xl border border-slate-100 shadow-inner leading-relaxed pr-10 relative">
                                    الملاحظات: ${sanitizeInput(o.description)}
                                    <button type="button" onclick="deleteRestOrder(event, '${o.id}')" class="absolute top-2 rtl:right-2 ltr:left-2 z-20 bg-red-50 hover:bg-red-500 hover:text-white text-red-500 p-2 rounded-lg border border-red-200 transition-all shadow-md cursor-pointer" title="مسح الطلبية"><i data-lucide="trash-2" class="w-4 h-4 pointer-events-none"></i></button>
                                </div>
                                
                                <div class="flex gap-2 mt-2">
                                    <button onclick="openFoodChat('${currentUserPhone}', '${o.id}', '${sanitizeInput(user.restaurantName || user.name)}', '${o.shopPhone}', '${sanitizeInput(o.shopName)}')" class="btn-modern flex-[1] bg-blue-50 text-blue-600 hover:bg-blue-600 hover:text-white font-black py-2.5 rounded-xl text-xs shadow-sm border border-blue-200 transition-all flex justify-center items-center gap-1.5"><i data-lucide="message-circle" class="w-4 h-4"></i> راسل الزبون</button>
                                    
                                    ${o.status === 'pending_restaurant' ? `
                                        <button onclick="approveFoodOrderByRestaurant('${o.id}')" class="btn-modern flex-[2] bg-emerald-500 hover:bg-emerald-600 text-white font-black py-2.5 rounded-xl text-xs shadow-lg shadow-emerald-500/30 transition-all flex justify-center items-center gap-1.5"><i data-lucide="check" class="w-4 h-4"></i> موافق وبحث عن موزع</button>
                                        <button onclick="rejectFoodOrderByRestaurant('${o.id}')" class="btn-modern bg-red-50 hover:bg-red-500 hover:text-white text-red-500 font-black py-2.5 px-4 rounded-xl text-xs border border-red-200 transition-all"><i data-lucide="x" class="w-4 h-4"></i></button>
                                    ` : ''}
                                </div>
                            </div>`;
                        });
                        html += `</div></div>`;
                    }
                }

                html += `<h2 class="font-black text-2xl mb-5 text-slate-800 flex items-center gap-2"><i data-lucide="history" class="w-6 h-6 text-emerald-500"></i> سجل طلباتي كزبون</h2>`;
                const myO = DB.orders.filter(o => o.shopPhone === currentUserPhone && !o.isFoodOrder).slice().reverse();
                if(myO.length === 0) html += `<div class="glass-card p-12 text-center text-slate-400 font-bold border-dashed border-2 border-slate-200 animate-fade-in">سجلك فارغ حالياً.</div>`;

                myO.forEach(o => {
                    let statusColor = 'border-l-slate-300'; 
                    let statusBadge = `<span class="text-[11px] px-2.5 py-1.5 rounded-lg font-black bg-slate-100 text-slate-600 inline-flex items-center gap-1.5 border border-slate-200"><i data-lucide="clock" class="w-3.5 h-3.5"></i> في الانتظار</span>`;
                    
                    if (o.status === 'delivered') { 
                        statusColor = 'border-l-emerald-500'; statusBadge = `<span class="text-[11px] px-2.5 py-1.5 rounded-lg font-black bg-emerald-100 text-emerald-800 border border-emerald-200 inline-flex items-center gap-1.5"><i data-lucide="check-circle" class="w-3.5 h-3.5"></i> تم التوصيل بنجاح</span>`; 
                    } else if (o.status === 'accepted') { 
                        statusColor = 'border-l-blue-500'; statusBadge = `<span class="text-[11px] px-2.5 py-1.5 rounded-lg font-black bg-blue-100 text-blue-800 border border-blue-200 inline-flex items-center gap-1.5"><i data-lucide="truck" class="w-3.5 h-3.5"></i> قيد التوصيل (موزع: ${o.acceptedBy})</span>`; 
                    }

                    html += `
                    <div class="glass-card p-5 border-l-4 rtl:border-l-0 rtl:border-r-4 ${statusColor.replace('border-l', 'border-r')} relative animate-fade-in shadow-sm hover:shadow-md transition-shadow">
                        <div class="flex justify-between items-start mb-4">
                            <div>
                                <p class="font-black text-lg text-slate-800 mb-1.5">${sanitizeInput(o.orderType)}</p>
                                <p class="text-[10px] text-slate-500 font-bold bg-slate-50 px-2.5 py-1 rounded-md border border-slate-100 inline-flex items-center gap-1"><i data-lucide="clock" class="w-3 h-3"></i> ${o.time}</p>
                            </div>
                            <button onclick="deleteOrder('${o.id}')" class="btn-modern bg-red-50 text-red-500 border border-red-100 hover:bg-red-500 hover:text-white p-2.5 rounded-xl transition-colors shadow-sm"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                        </div>
                        <div class="flex items-center gap-2 text-xs font-bold text-slate-700 mb-3 bg-slate-50 p-2 rounded-lg border border-slate-100">
                             <i data-lucide="navigation" class="w-4 h-4 text-emerald-500"></i> إلى: <span class="text-slate-900">${sanitizeInput(o.destination)}</span>
                        </div>
                        ${o.distanceKM ? `<div class="text-[12px] font-black text-blue-600 mb-2 flex items-center gap-1"><i data-lucide="route" class="w-4 h-4"></i> المسافة: ${o.distanceKM} كم</div>` : ''}
                        <div class="text-[12px] font-black text-emerald-600 mb-3 flex items-center gap-1"><i data-lucide="wallet" class="w-4 h-4"></i> سعر التوصيل: ${o.price || 0} د.ج</div>
                        ${o.description ? `<p class="text-xs text-slate-500 font-bold bg-slate-50 p-3 rounded-xl border border-slate-100 shadow-inner leading-relaxed mb-3">"${sanitizeInput(o.description)}"</p>` : ''}
                        <div class="mt-4 pt-4 border-t border-slate-100 flex justify-between items-center">
                            ${statusBadge}
                            ${o.status === 'pending' ? `<button onclick="shareOrder('${o.id}')" class="btn-modern text-[11px] font-black text-blue-600 bg-blue-50 px-3 py-1.5 rounded-lg hover:bg-blue-600 hover:text-white transition-colors border border-blue-200 flex items-center gap-1"><i data-lucide="share-2" class="w-3.5 h-3.5"></i> مشاركة</button>` : ''}
                        </div>
                        
                        ${o.status === 'accepted' ? `
                            <div class="mt-4 flex gap-2">
                                <button onclick="cancelDistributor('${o.id}')" class="btn-modern flex-1 bg-red-50 hover:bg-red-100 text-red-600 font-black py-3 rounded-xl text-[10px] shadow-sm transition-colors border border-red-200"><i data-lucide="x-circle" class="w-4 h-4 mb-1 mx-auto"></i> لم أستلم<br>(إلغاء الموزع)</button>
                                <button onclick="markDelivered('${o.id}', '${o.acceptedBy}', false)" class="btn-modern flex-[2] bg-emerald-500 hover:bg-emerald-600 text-white font-black py-3 rounded-xl text-xs flex justify-center items-center gap-1.5 shadow-lg shadow-emerald-500/30 transition-all"><i data-lucide="check-square" class="w-5 h-5"></i> تأكيد الاستلام وتقييم الموزع</button>
                            </div>
                        ` : ''}

                        ${o.status === 'delivered' ? `
                            <div class="mt-4">
                                <button onclick="generateReceipt('${o.id}')" class="btn-modern w-full bg-emerald-50 text-emerald-600 hover:bg-emerald-600 hover:text-white font-black py-3 rounded-xl text-xs flex justify-center items-center gap-1.5 shadow-sm transition-all border border-emerald-200"><i data-lucide="download" class="w-4 h-4"></i> تحميل وصل الطلبية (صورة)</button>
                            </div>
                        ` : ''}
                    </div>`;
                });
                html += `</div>`;
            }
            mainContent.innerHTML = html; lucide.createIcons(); buildNavTabs(currentUserRole);
        };

        window.renderDistributorView = function(searchQuery = '', skipSkeleton = false) {
            activeView = 'market'; seenOrdersCount = DB.orders.length; updateNotificationBadges();
            const mainContent = document.getElementById('mainContent');
            const isSub = isUserSubscribed(currentUserPhone);
            
            if (!skipSkeleton && searchQuery === '') {
                mainContent.innerHTML = getSkeletonHTML('card', 4);
                setTimeout(() => { window.renderDistributorView('', true); }, 400);
                return;
            }

            let html = getVipBannerHTML() + `
            <div class="mb-6 glass-card p-5 animate-fade-in-up border border-slate-100 shadow-[0_10px_30px_rgba(0,0,0,0.04)] bg-gradient-to-br from-white to-slate-50">
                <h1 class="text-2xl font-black text-slate-900 mb-4 flex items-center gap-2"><i data-lucide="layout-list" class="w-7 h-7 text-slate-800"></i> ${t('orders_title')}</h1>
                <div class="relative">
                    <i data-lucide="search" class="absolute top-4 rtl:right-4 ltr:left-4 w-5 h-5 text-slate-400"></i>
                    <input type="text" onkeyup="renderDistributorView(this.value, true)" value="${searchQuery}" placeholder="${t('search_placeholder')}" class="w-full p-4 rtl:pr-12 ltr:pl-12 text-sm rounded-2xl border border-slate-200 outline-none focus:border-yellow-500 focus:ring-4 focus:ring-yellow-500/10 bg-white transition-all shadow-inner">
                </div>
            </div>
            <div class="space-y-5 pb-8">`;
            
            let filtered = DB.orders.filter(o => o.status === 'pending' && (o.orderType.includes(searchQuery) || o.shopName.includes(searchQuery) || o.destination.includes(searchQuery)));
            filtered.sort((a, b) => {
                const aVIP = isUserSubscribed(a.shopPhone);
                const bVIP = isUserSubscribed(b.shopPhone);
                if (aVIP && !bVIP) return -1;
                if (!aVIP && bVIP) return 1;
                if (a.urgent && !b.urgent) return -1;
                if (!a.urgent && b.urgent) return 1;
                return (b.timestamp || 0) - (a.timestamp || 0);
            });

            if(filtered.length === 0) html += `<div class="glass-card p-12 text-center text-sm font-bold text-slate-400 border-dashed border-2 border-slate-200">${t('no_orders')}</div>`;
            
            filtered.forEach(order => {
                const isShopVIP = isUserSubscribed(order.shopPhone);
                const canSee = isSub || order.unlockedBy?.includes(currentUserPhone);
                let imgIcon = 'store'; if(order.isFoodOrder) imgIcon = 'user';
                const shopImgHTML = canSee ? getUserImageHTML(order.shopPhone, order.isFoodOrder?'food_user':'shop', imgIcon, 'w-5 h-5 text-slate-600') : `<i data-lucide="lock" class="w-5 h-5 text-slate-400"></i>`;
                const displayName = canSee ? sanitizeInput(order.shopName) : (order.isFoodOrder ? "اسم الزبون (مخفي 🔒)" : "اسم المحل (مخفي 🔒)");
                const vipBadge = isShopVIP ? `<span class="text-[10px] font-black text-yellow-900 bg-gradient-to-r from-yellow-300 to-yellow-500 px-2 py-1 rounded-md shadow-sm border border-yellow-400 mr-2 animate-pulse flex items-center gap-1"><i data-lucide="crown" class="w-3 h-3"></i> VIP</span>` : '';
                const cardClasses = isShopVIP ? "glass-card p-5 relative overflow-hidden transition-all hover:shadow-xl border-2 border-yellow-400 shadow-[0_10px_30px_rgba(250,204,21,0.15)] bg-gradient-to-br from-white to-yellow-50/50" : "glass-card p-5 relative overflow-hidden transition-all hover:shadow-xl hover:-translate-y-1 border border-slate-100 shadow-sm";
                
                html += `
                <div class="${cardClasses}">
                    <div class="absolute top-0 right-0 w-2 h-full ${canSee ? 'bg-emerald-500' : 'bg-yellow-400'}"></div>
                    ${order.isFoodOrder ? '<div class="absolute top-0 left-6 bg-orange-500 text-white text-[10px] font-black px-3 py-1.5 rounded-b-xl shadow-md flex items-center gap-1"><i data-lucide="pizza" class="w-3 h-3"></i> توصيل وجبة</div>' : ''}
                    
                    <div class="flex justify-between items-start mb-4">
                        <h3 class="font-black text-lg text-slate-800 flex items-center flex-wrap gap-2 pl-16">
                            <div class="w-10 h-10 bg-slate-50 rounded-xl flex items-center justify-center overflow-hidden border border-slate-200 shadow-sm ml-1 transform rotate-3">
                                ${shopImgHTML}
                            </div>
                            ${displayName}
                            ${vipBadge}
                        </h3>
                        ${order.urgent ? `<span class="text-[10px] font-black text-red-700 bg-red-100 px-3 py-1.5 rounded-lg animate-pulse border border-red-200 whitespace-nowrap shadow-sm">${t('urgent')}</span>` : `<span class="text-[10px] text-slate-500 font-bold bg-slate-100 border border-slate-200 px-2.5 py-1.5 rounded-lg whitespace-nowrap flex items-center gap-1"><i data-lucide="clock" class="w-3 h-3"></i> ${order.time}</span>`}
                    </div>
                    
                    <div class="bg-white/80 p-4 rounded-2xl mb-5 border border-slate-100 space-y-3 shadow-inner">
                        <p class="font-black text-base ${order.isFoodOrder ? 'text-orange-700' : 'text-slate-800'} flex items-center gap-2"><i data-lucide="${order.isFoodOrder ? 'utensils' : 'package'}" class="w-5 h-5 ${order.isFoodOrder ? 'text-orange-500' : 'text-slate-400'}"></i> ${sanitizeInput(order.orderType)}</p>
                        ${order.isFoodOrder && canSee ? `<p class="text-[11px] font-black text-orange-800 bg-orange-100 px-3 py-1.5 rounded-lg border border-orange-200 inline-block w-max"><i data-lucide="store" class="w-3.5 h-3.5 inline"></i> مطعم: ${sanitizeInput(order.restaurantName)}</p>` : ''}
                        
                        <div class="flex items-center gap-2 text-xs font-bold text-slate-600 mt-2 bg-slate-50 p-2 rounded-lg border border-slate-100">
                            <i data-lucide="map-pin" class="w-4 h-4 text-slate-400 flex-shrink-0"></i>
                            <span class="truncate leading-relaxed">من: <span class="text-slate-900">${canSee ? sanitizeInput(order.fullAddress) : 'مخفي 🔒'}</span></span>
                        </div>
                        <div class="flex items-center gap-2 text-xs font-bold text-emerald-800 bg-emerald-50 p-2 rounded-lg border border-emerald-100">
                            <i data-lucide="navigation" class="w-4 h-4 text-emerald-500 flex-shrink-0"></i>
                            <span class="truncate leading-relaxed">إلى: <span class="text-slate-900">${canSee ? sanitizeInput(order.destination) : 'مخفي 🔒'}</span></span>
                        </div>
                        ${order.distanceKM ? `
                        <div class="flex items-center gap-2 text-xs font-black text-blue-700 bg-blue-50 p-2 rounded-lg border border-blue-100">
                            <i data-lucide="route" class="w-4 h-4 text-blue-500 flex-shrink-0"></i>
                            <span>المسافة التقريبية: <span class="text-blue-900">${order.distanceKM} كم</span></span>
                        </div>
                        ` : ''}
                        <div class="flex items-center gap-2 mt-3 pt-3 border-t border-slate-100">
                            <i data-lucide="wallet" class="w-5 h-5 text-emerald-500"></i>
                            <span class="font-black text-emerald-700 text-sm bg-emerald-100 px-3 py-1 rounded-lg border border-emerald-200">سعر التوصيل: ${order.price || 0} د.ج</span>
                        </div>
                        ${order.description && canSee ? `<p class="text-[11px] font-bold text-slate-500 bg-slate-50 p-3 rounded-xl border border-slate-100 shadow-inner mt-3 leading-relaxed">"${sanitizeInput(order.description)}"</p>` : ''}
                    </div>
                    
                    ${canSee ? `
                    <div class="flex gap-2 flex-col">
                        ${order.isFoodOrder ? `
                        <div class="flex gap-2 mb-2">
                            <a href="tel:${order.restaurantPhone}" class="btn-modern flex-1 bg-orange-100 text-orange-800 py-3 px-3 rounded-xl font-black text-[11px] flex justify-center items-center gap-1.5 shadow-sm border border-orange-200 hover:bg-orange-200 transition-colors" dir="ltr"><i data-lucide="phone" class="w-3.5 h-3.5"></i> المطعم: ${order.restaurantPhone}</a>
                            <a href="tel:${order.customerPhone || order.phone}" class="btn-modern flex-1 bg-blue-100 text-blue-800 py-3 px-3 rounded-xl font-black text-[11px] flex justify-center items-center gap-1.5 shadow-sm border border-blue-200 hover:bg-blue-200 transition-colors" dir="ltr"><i data-lucide="user" class="w-3.5 h-3.5"></i> الزبون: ${order.customerPhone || order.phone}</a>
                        </div>
                        ` : `
                        <div class="flex gap-2 mb-2">
                            <a href="tel:${order.shopPhone}" class="btn-modern w-full flex justify-center items-center gap-2 bg-slate-800 text-white py-3.5 px-4 rounded-xl font-black shadow-lg shadow-slate-800/20 hover:bg-slate-700 transition-all text-sm" dir="ltr"><i data-lucide="phone-call" class="w-5 h-5"></i> اتصل بصاحب الطلبية: ${order.shopPhone}</a>
                        </div>
                        `}
                        <div class="flex gap-2">
                            <button onclick="acceptOrder('${order.id}')" class="btn-modern flex-[3] bg-emerald-500 hover:bg-emerald-600 text-white font-black py-4 rounded-xl text-sm shadow-lg shadow-emerald-500/30 transition-all flex justify-center items-center gap-2"><i data-lucide="check-circle" class="w-5 h-5"></i> تأكيد قبول التوصيل</button>
                        </div>
                    </div>` : `
                    <div class="mt-3">
                        <button onclick="openSubscriptionModal()" class="btn-modern w-full bg-gradient-to-r from-yellow-400 to-yellow-500 text-slate-900 px-4 py-4 rounded-xl text-sm font-black flex justify-center items-center gap-2 shadow-lg shadow-yellow-500/20 hover:shadow-xl transition-all">
                            <i data-lucide="lock" class="w-5 h-5"></i> اشترك في الباقة لكشف التفاصيل والقبول
                        </button>
                    </div>`}
                </div>`;
            });
            mainContent.innerHTML = html + `</div>`; lucide.createIcons(); buildNavTabs(currentUserRole);
        };

        // --- تعديل Confirm Subscription ليتضمن نظام الدعوات ---
        window.confirmSubscription = async function() {
            if(!selectedPlanDays || !selectedPlanPrice) return;
            const u = DB.distributors[currentUserPhone] || DB.shops[currentUserPhone] || DB.foodUsers[currentUserPhone];
            if((u.balance || 0) < selectedPlanPrice) {
                window.triggerHaptic('heavy');
                return Swal.fire({icon: 'error', text: 'رصيدك غير كافٍ لتفعيل الباقة. يرجى الشحن أولاً.', confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'}});
            }
            
            Swal.fire({title: 'جاري التفعيل...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            const newEnd = Date.now() + (selectedPlanDays * 24 * 60 * 60 * 1000);
            
            await updateDoc(doc(colPaths.users, currentUserPhone), { 
                balance: increment(-selectedPlanPrice), 
                subscriptionEnd: newEnd
            });

            await addDoc(colPaths.transactions, { 
                amount: selectedPlanPrice, dateStr: new Date().toISOString().split('T')[0], timestamp: Date.now() 
            });

            // --- نظام الدعوات: إرسال هدية 100 د.ج للشخص الذي دعا هذا المستخدم (أول مرة فقط) ---
            if (u.referredBy && !u.hasTriggeredReferral) {
                await addDoc(colPaths.referralRewards, {
                    referrer: u.referredBy,
                    referredUser: currentUserPhone,
                    amount: 100,
                    status: 'pending',
                    timestamp: Date.now()
                });
                await updateDoc(doc(colPaths.users, currentUserPhone), { hasTriggeredReferral: true });
            }
            // -------------------------------------------------------------
            
            closeSubscriptionModal();
            window.triggerHaptic('success');
            if (typeof confetti === 'function') confetti({ particleCount: 150, spread: 80, origin: { y: 0.6 } });
            Swal.fire({icon: 'success', title: 'تم التفعيل بنجاح!', text: 'أنت الآن مشترك VIP وتستمتع بكامل الميزات الاحترافية.', timer: 3000, showConfirmButton: false});
            window.updateBalanceDisplay();
            refreshCurrentView(true);
        };

        window.closeSubscriptionModal = function() { document.getElementById('subscriptionModal').classList.add('hidden'); };

        window.handleRealImageUpload = function(input, colorTheme) {
            window.triggerHaptic('light');
            if (input.files && input.files[0]) {
                compressImage(input.files[0], 400, (base64) => {
                    tempAvatar = base64;
                    document.getElementById('mainAvatarPreview').innerHTML = `<img src="${tempAvatar}" class="w-full h-full object-cover rounded-full">`;
                    document.querySelectorAll('.avatar-btn').forEach(btn => {
                        btn.className = `btn-modern avatar-btn w-14 h-14 rounded-full flex items-center justify-center border-2 border-transparent bg-white shadow-sm transition-all hover:scale-110 flex-shrink-0`;
                        btn.querySelector('i').className = `w-6 h-6 text-slate-400`;
                    });
                });
            }
        };

        window.selectAvatar = function(icon, colorTheme) {
            window.triggerHaptic('light');
            tempAvatar = icon;
            document.getElementById('mainAvatarPreview').innerHTML = `<i data-lucide="${icon}" class="w-8 h-8 text-${colorTheme}-600"></i>`;
            lucide.createIcons();
            document.querySelectorAll('.avatar-btn').forEach(btn => {
                const i = btn.querySelector('i');
                if(btn.dataset.icon === icon) {
                    btn.className = `btn-modern avatar-btn w-14 h-14 rounded-full flex items-center justify-center border-2 border-${colorTheme}-500 bg-${colorTheme}-100 shadow-md transition-all hover:scale-110 flex-shrink-0`;
                    i.className = `w-6 h-6 text-${colorTheme}-600`;
                } else {
                    btn.className = `btn-modern avatar-btn w-14 h-14 rounded-full flex items-center justify-center border-2 border-transparent bg-white shadow-sm transition-all hover:scale-110 flex-shrink-0`;
                    i.className = `w-6 h-6 text-slate-400`;
                }
                lucide.createIcons();
            });
        };

        window.saveProfile = async function() {
            window.triggerHaptic('light');
            const name = sanitizeInput(document.getElementById('profileName').value);
            const newPin = sanitizeInput(document.getElementById('profilePin').value);
            
            Swal.fire({title: 'جاري الحفظ...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            
            try {
                if(newPin) {
                    if(newPin.length < 6) {
                        window.triggerHaptic('heavy');
                        return Swal.fire({icon: 'error', text: 'كلمة المرور يجب أن تكون 6 رموز على الأقل'});
                    }
                    if(auth.currentUser) {
                        await updatePassword(auth.currentUser, newPin);
                    }
                }

                await updateDoc(doc(colPaths.users, currentUserPhone), { name: name, avatar: tempAvatar });
                localStorage.setItem('deli_session', JSON.stringify({role: currentUserRole, phone: currentUserPhone, name: name}));
                
                window.triggerHaptic('success');
                Swal.fire({icon: 'success', title: 'تم التحديث بنجاح', toast: true, position: 'top', timer: 2000, showConfirmButton: false});
                if(document.getElementById('profilePin')) document.getElementById('profilePin').value = '';

            } catch (error) {
                console.error(error);
                window.triggerHaptic('heavy');
                if(error.code === 'auth/requires-recent-login') {
                    Swal.fire({icon: 'error', title: 'تحذير', text: 'لتغيير كلمة المرور، يرجى تسجيل الخروج والدخول مرة أخرى لأسباب أمنية.', customClass: {popup: 'rounded-3xl'}});
                } else {
                    Swal.fire({icon: 'error', text: 'حدث خطأ أثناء حفظ البيانات'});
                }
            }
        };

        function getUserImageHTML(phone, roleType, defaultIcon, classes="w-6 h-6") {
            let dbRef = DB.distributors;
            if(roleType === 'shop') dbRef = DB.shops;
            if(roleType === 'food_user') dbRef = DB.foodUsers;
            
            const u = dbRef[phone] || DB.shops[phone] || DB.distributors[phone] || DB.foodUsers[phone];
            if(u && u.avatar && u.avatar.startsWith('data:image')) {
                return `<img src="${u.avatar}" class="w-full h-full object-cover rounded-full">`;
            } else if (u && u.avatar) {
                return `<i data-lucide="${u.avatar}" class="${classes}"></i>`;
            }
            return `<i data-lucide="${defaultIcon}" class="${classes}"></i>`;
        }

        window.openSupportChat = async function() {
            window.triggerHaptic('light');
            const cId = `support_${currentUserPhone}`;
            let chat = DB.chats.find(c => c.id === cId);
            const user = DB.distributors[currentUserPhone] || DB.shops[currentUserPhone] || DB.foodUsers[currentUserPhone];
            
            if (!chat) {
                Swal.fire({title: 'جاري فتح المحادثة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                const newChat = { 
                    id: cId, isSupport: true, userPhone: currentUserPhone, userName: user?.name || "مستخدم", 
                    messages: [{sender: 'system', text: `مرحباً بك في فريق دعم ${dynamicAppName}. كيف يمكننا مساعدتك اليوم؟`, time: new Date().toLocaleTimeString()}] 
                };
                await setDoc(doc(colPaths.chats, cId), newChat);
                DB.chats.push(newChat);
                Swal.close();
            }
            window.openChatRoom(cId);
        };

        window.openChatWithOrder = async function(oId) {
            window.triggerHaptic('light');
            const order = DB.orders.find(o => o.id === oId);
            if(!order) return;
            const cId = `${currentUserPhone}_${oId}`;
            let chat = DB.chats.find(c => c.id === cId);
            
            if (!chat) {
                Swal.fire({title: 'جاري فتح المحادثة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                const newChat = { 
                    id: cId, orderId: oId, distPhone: currentUserPhone, shopPhone: order.shopPhone, shopName: order.shopName, 
                    product: order.orderType, isSupport: false, messages: [] 
                };
                await setDoc(doc(colPaths.chats, cId), newChat);
                DB.chats.push(newChat); 
                Swal.close();
            }
            window.openChatRoom(cId);
        };

        window.renderChatList = function(skipSkeleton = false) {
            activeView = 'chats'; seenChatsCount = getMyChats().length; updateNotificationBadges();
            const mainContent = document.getElementById('mainContent');
            if (!skipSkeleton) {
                mainContent.innerHTML = getSkeletonHTML('list', 4);
                setTimeout(() => { window.renderChatList(true); }, 300);
                return;
            }

            let html = `<h2 class="font-black text-2xl mb-5 text-slate-800 flex items-center gap-2"><i data-lucide="messages-square" class="w-7 h-7 text-blue-500"></i> ${t('chat_title')}</h2><div class="space-y-4 pb-8 animate-fade-in">`;
            let myC = getMyChats();
            if(myC.length === 0) html += `<div class="glass-card p-12 text-center text-sm font-bold text-slate-400 border-dashed border-2 border-slate-200">${t('no_chats')}</div>`;

            myC.forEach(chat => {
                const lastM = chat.messages && chat.messages.length > 0 ? chat.messages[chat.messages.length - 1] : null;
                let title = '', subtitle = '', badge = '', imgHTML = '';
                
                if (chat.isSupport) {
                    title = 'الدعم الفني للإدارة'; subtitle = 'تواصل مباشر'; imgHTML = `<i data-lucide="headset" class="w-7 h-7 text-white"></i>`;
                } else if (chat.isFoodChat) {
                    if (currentUserRole === 'food_user') {
                        title = sanitizeInput(chat.restaurantName);
                        imgHTML = getUserImageHTML(chat.restaurantPhone, 'shop', 'store', 'w-7 h-7 text-white');
                    } else {
                        title = sanitizeInput(chat.customerName);
                        imgHTML = getUserImageHTML(chat.customerPhone, 'food_user', 'user', 'w-7 h-7 text-white');
                    }
                    subtitle = "طلب أكل";
                } else {
                    const order = DB.orders.find(o => o.id === chat.orderId);
                    if (currentUserRole === 'distributor') {
                        title = sanitizeInput(chat.shopName); imgHTML = getUserImageHTML(chat.shopPhone, 'shop', 'store', 'w-7 h-7 text-white');
                    } else {
                        title = `الموزع (${chat.distPhone})`; imgHTML = getUserImageHTML(chat.distPhone, 'distributor', 'user', 'w-7 h-7 text-white');
                    }
                    subtitle = sanitizeInput(chat.product);
                    if(order && order.status === 'accepted' && order.acceptedBy === chat.distPhone) badge = `<span class="bg-blue-100 text-blue-700 text-[9px] font-black px-2 py-1 rounded-md border border-blue-200 ml-2 shadow-sm">قيد التوصيل 🚚</span>`;
                    if(order && order.status === 'delivered') badge = `<span class="bg-emerald-100 text-emerald-700 text-[9px] font-black px-2 py-1 rounded-md border border-emerald-200 ml-2 shadow-sm">مكتمل ✅</span>`;
                }
                
                let lastMessageDisplay = '';
                if(lastM) {
                    if(lastM.image) lastMessageDisplay = '📸 صورة'; else lastMessageDisplay = sanitizeInput(lastM.text);
                }

                html += `
                <div class="glass-card p-4 flex items-center gap-4 relative hover:bg-slate-50 transition-all hover:shadow-md hover:-translate-y-0.5 border border-slate-100 group">
                    <div class="w-16 h-16 rounded-2xl ${chat.isSupport ? 'bg-gradient-to-br from-blue-500 to-blue-700' : 'bg-gradient-to-br from-slate-700 to-slate-900'} flex items-center justify-center text-white flex-shrink-0 shadow-md overflow-hidden border-2 border-white rotate-3">
                        ${imgHTML}
                    </div>
                    <div class="flex-1 overflow-hidden flex flex-col justify-center cursor-pointer" onclick="window.triggerHaptic('light'); openChatRoom('${chat.id}')">
                        <h4 class="font-black text-base text-slate-900 truncate flex items-center">${title} ${badge}</h4>
                        <p class="text-xs text-slate-500 font-bold truncate mt-0.5">${subtitle}</p>
                        <p class="text-[11px] text-slate-500 font-bold truncate mt-2 bg-slate-100 px-2.5 py-1.5 rounded-lg inline-block w-fit max-w-full border border-slate-200">${lastMessageDisplay || 'بدء المحادثة...'}</p>
                    </div>
                    
                    <button onclick="deleteEntireChat(event, '${chat.id}')" class="btn-modern w-10 h-10 rounded-xl bg-red-50 text-red-500 flex items-center justify-center shadow-sm border border-red-100 hover:bg-red-500 hover:text-white flex-shrink-0 transition-colors opacity-0 group-hover:opacity-100 focus:opacity-100" title="حذف المحادثة للطرفين">
                        <i data-lucide="trash-2" class="w-5 h-5"></i>
                    </button>
                </div>`;
            });
            mainContent.innerHTML = html + `</div>`; lucide.createIcons(); buildNavTabs(currentUserRole);
        };

        window.deleteEntireChat = async function(e, cId) {
            e.stopPropagation();
            window.triggerHaptic('heavy');
            Swal.fire({
                title: 'حذف المحادثة نهائياً',
                text: 'سيتم حذف هذه المحادثة من عندك ومن عند الطرف الآخر ولن يمكن استرجاعها.',
                icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', confirmButtonText: 'نعم، احذفها',
                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff', color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b',
                customClass: { popup: 'rounded-3xl' }
            }).then(async r => {
                if (r.isConfirmed) {
                    Swal.fire({title: 'جاري الحذف...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    await deleteDoc(doc(colPaths.chats, cId));
                    Swal.fire({toast:true, position:'top', icon:'success', title:'تم حذف المحادثة للطرفين', timer:1500, showConfirmButton:false});
                }
            });
        };

        window.openChatRoom = function(cId) {
            activeView = 'chatRoom'; activeChatId = cId; const chat = DB.chats.find(c => c.id === cId);
            if(!chat) return;
            
            let topTitle = '', navTitle = '';
            if (chat.isSupport) { 
                navTitle = currentUserRole === 'admin' ? `دعم: ${chat.userName}` : 'الإدارة'; topTitle = 'الدعم الفني'; 
            } else if (chat.isFoodChat) {
                navTitle = currentUserRole === 'food_user' ? sanitizeInput(chat.restaurantName) : sanitizeInput(chat.customerName);
                topTitle = `طلب أكل`;
            } else { 
                navTitle = currentUserRole === 'distributor' ? sanitizeInput(chat.shopName) : (currentUserRole === 'admin' ? 'مراقبة المحادثة' : `الموزع (${chat.distPhone})`); 
                topTitle = `الطلبية: ${sanitizeInput(chat.product)}`; 
            }

            updateNavbar('back', navTitle);
            
            let html = `
            <div class="flex flex-col h-[calc(100vh-140px)] -mt-6 -mx-4 ${document.body.classList.contains('dark-mode') ? 'bg-slate-900' : 'bg-slate-50'} relative">
                <div class="${chat.isSupport ? 'bg-blue-100 border-blue-200 text-blue-800' : 'bg-yellow-100 border-yellow-200 text-yellow-800'} text-center py-2.5 border-b text-[11px] font-black z-10 shadow-sm flex justify-center items-center gap-2">
                    <i data-lucide="${chat.isSupport ? 'shield' : 'info'}" class="w-4 h-4"></i> ${topTitle}
                </div>
                <div class="flex-1 overflow-y-auto p-4 space-y-4 pb-24 scroll-smooth" id="chatMessagesBox">
                    ${(chat.messages || []).map(m => {
                        if(m.sender === 'system') return `<div class="text-center my-4"><span class="bg-slate-200/80 text-slate-600 text-[10px] font-black px-4 py-2 rounded-full shadow-sm border border-slate-300 backdrop-blur-sm">${sanitizeInput(m.text)}</span></div>`;
                        
                        let isMe = false;
                        if (chat.isSupport) isMe = (currentUserRole === 'admin' && m.sender === 'admin') || (currentUserRole !== 'admin' && m.sender === 'user');
                        else if (chat.isFoodChat) isMe = (currentUserRole === 'food_user' && m.sender === 'customer') || (currentUserRole === 'shop' && m.sender === 'restaurant');
                        else isMe = (currentUserRole === 'distributor' && m.sender === 'dist') || (currentUserRole !== 'distributor' && m.sender === 'shop');
                        
                        let messageContent = m.image ? `<img src="${m.image}" class="max-w-[220px] w-full h-auto rounded-xl shadow-sm cursor-pointer hover:opacity-90 transition-opacity" onclick="openImageViewer('${m.image}')">` : sanitizeInput(m.text);

                        return `
                        <div class="flex flex-col ${isMe ? 'items-start' : 'items-end'} animate-fade-in-up">
                            <div class="px-4 py-3 text-sm max-w-[85%] font-bold ${isMe ? 'chat-bubble-me' : 'chat-bubble-other'}">
                                ${messageContent}
                            </div>
                            <span class="text-[9px] font-bold text-slate-400 mt-1 mx-2">${m.time}</span>
                        </div>`;
                    }).join('')}
                </div>`;
                
            if (currentUserRole !== 'admin' || chat.isSupport) {
                html += `
                <div class="absolute bottom-0 left-0 right-0 p-3 bg-white/90 backdrop-blur-md border-t border-slate-200 shadow-[0_-10px_20px_rgba(0,0,0,0.05)] ${document.body.classList.contains('dark-mode') ? 'dark-mode-nav' : ''}">
                    <form onsubmit="sendChatMessage(event, '${cId}')" class="flex gap-2 items-center">
                        <label class="btn-modern w-12 h-12 bg-slate-100 text-slate-500 rounded-full flex items-center justify-center border border-slate-300 shadow-sm cursor-pointer hover:bg-slate-200 hover:text-slate-700 transition-colors flex-shrink-0">
                            <i data-lucide="image" class="w-5 h-5"></i>
                            <input type="file" accept="image/*" class="hidden" onchange="sendChatImage(this, '${cId}')">
                        </label>
                        <input type="text" id="msgInput" class="flex-1 bg-slate-50 border border-slate-200 rounded-full px-4 py-3.5 text-sm font-bold outline-none focus:border-yellow-500 focus:ring-4 focus:ring-yellow-500/10 transition-all focus:bg-white shadow-inner" placeholder="اكتب رسالة..." required>
                        <button type="submit" class="btn-modern w-12 h-12 bg-slate-900 text-white rounded-full flex items-center justify-center shadow-lg shadow-slate-900/20 hover:bg-yellow-500 hover:text-slate-900 hover:shadow-yellow-500/30 transition-all flex-shrink-0">
                            <i data-lucide="send" class="w-5 h-5 rtl:-scale-x-100 mt-0.5 ml-0.5"></i>
                        </button>
                    </form>
                </div>`;
            }
            html += `</div>`; 
            
            document.getElementById('mainContent').innerHTML = html; lucide.createIcons(); 
            const box = document.getElementById('chatMessagesBox'); box.scrollTop = box.scrollHeight;
        };

        window.sendChatImage = function(input, cId) {
            window.triggerHaptic('light');
            if (input.files && input.files[0]) {
                const chat = DB.chats.find(c => c.id === cId);
                let sender = 'user';
                if (chat.isSupport) sender = currentUserRole === 'admin' ? 'admin' : 'user';
                else if (chat.isFoodChat) sender = currentUserRole === 'food_user' ? 'customer' : 'restaurant';
                else sender = currentUserRole === 'distributor' ? 'dist' : 'shop';

                Swal.fire({title: 'جاري رفع الصورة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                
                compressImage(input.files[0], 400, async (base64) => {
                    try {
                        const msg = { sender: sender, text: '[صورة]', image: base64, time: new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'}) };
                        await updateDoc(doc(colPaths.chats, cId), { messages: arrayUnion(msg) });
                        Swal.close();
                    } catch (error) {
                        Swal.fire({icon:'error', text:'تعذر إرسال الصورة.'});
                    }
                }, 0.3);
            }
        };

        window.sendChatMessage = async function(e, cId) {
            e.preventDefault(); const inp = document.getElementById('msgInput'); const chat = DB.chats.find(c => c.id === cId); 
            const rawText = inp.value; if(!rawText.trim()) return;
            
            window.triggerHaptic('light');
            let sender = 'user';
            if (chat.isSupport) sender = currentUserRole === 'admin' ? 'admin' : 'user';
            else if (chat.isFoodChat) sender = currentUserRole === 'food_user' ? 'customer' : 'restaurant';
            else sender = currentUserRole === 'distributor' ? 'dist' : 'shop';
            
            const msg = { sender: sender, text: rawText, time: new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'}) };
            inp.value = '';
            
            const box = document.getElementById('chatMessagesBox');
            box.innerHTML += `
            <div class="flex flex-col items-start animate-fade-in-up">
                <div class="px-4 py-3 text-sm max-w-[85%] font-bold chat-bubble-me opacity-70">
                    ${sanitizeInput(msg.text)}
                </div>
                <span class="text-[9px] font-bold text-slate-400 mt-1 mx-2">جاري...</span>
            </div>`;
            box.scrollTop = box.scrollHeight;

            await updateDoc(doc(colPaths.chats, cId), { messages: arrayUnion(msg) });
        };

        function activateAdminMode() { 
            activeView='admin'; updateNavbar('admin'); renderAdminView(); 
        }
        
        window.switchAdminTab = function(tab) { 
            window.triggerHaptic('light'); currentAdminTab = tab; renderAdminView(); 
        }

        function triggerAdminConfetti() {
            if (typeof confetti === 'function') {
                confetti({ particleCount: 150, spread: 80, origin: { y: 0.6 }, colors: ['#D4AF37', '#10b981', '#f97316', '#3b82f6'] });
            }
        }

        function renderAdminView() {
            const mainContent = document.getElementById('mainContent');
            let html = `
            <div class="flex overflow-x-auto gap-3 pb-3 mb-5 scrollbar-hide">
                <button onclick="switchAdminTab('stats')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'stats' ? 'bg-slate-800 text-white shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}"><i data-lucide="activity" class="inline w-4 h-4 mb-0.5"></i> صحة النظام</button>
                <button onclick="switchAdminTab('orders')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'orders' ? 'bg-slate-800 text-white shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}">الطلبات</button>
                <button onclick="switchAdminTab('chats')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'chats' ? 'bg-slate-800 text-white shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}">المحادثات</button>
                <button onclick="switchAdminTab('subscribers')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'subscribers' ? 'bg-yellow-400 text-slate-900 shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}"><i data-lucide="crown" class="inline w-4 h-4 mb-0.5"></i> المشتركين</button>
                <button onclick="switchAdminTab('users')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'users' ? 'bg-slate-800 text-white shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}">المستخدمين</button>
                <button onclick="switchAdminTab('requests')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'requests' ? 'bg-slate-800 text-white shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}">الشحن</button>
                <button onclick="switchAdminTab('referrals')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'referrals' ? 'bg-yellow-400 text-slate-900 shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}"><i data-lucide="gift" class="inline w-4 h-4 mb-0.5"></i> هدايا الدعوات</button>
                <button onclick="switchAdminTab('rewards')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'rewards' ? 'bg-yellow-400 text-slate-900 shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}"><i data-lucide="star" class="inline w-4 h-4 mb-0.5"></i> هدايا النجوم</button>
                <button onclick="switchAdminTab('settings')" class="btn-modern whitespace-nowrap px-5 py-2.5 text-xs font-black rounded-xl transition-all shadow-sm ${currentAdminTab === 'settings' ? 'bg-slate-800 text-white shadow-lg' : 'bg-white text-slate-600 border border-slate-200 hover:bg-slate-50'}"><i data-lucide="settings" class="inline w-4 h-4 mb-0.5"></i> الإعدادات</button>
            </div>
            `;

            if (currentAdminTab === 'stats') {
                let totalE = DB.transactions.reduce((sum, t) => sum + t.amount, 0);
                let totalUsers = Object.keys(DB.distributors).length + Object.keys(DB.shops).length + Object.keys(DB.foodUsers).length;
                let activeOrdersCount = DB.orders.filter(o => o.status === 'pending' || o.status === 'accepted').length;
                let deliveredOrdersCount = DB.orders.filter(o => o.status === 'delivered').length;

                html += `
                <h2 class="font-black text-xl mb-4 text-slate-800 flex items-center gap-2"><i data-lucide="activity" class="w-6 h-6 text-blue-500"></i> نظرة عامة على النظام</h2>
                
                <div class="grid grid-cols-2 gap-4 mb-6 animate-fade-in-up">
                    <div class="glass-card p-5 text-center border-t-4 border-emerald-500 shadow-md">
                        <p class="text-xs font-bold text-slate-500 mb-2">مجموع الأرباح</p><p class="text-2xl font-black text-emerald-600">${totalE} د.ج</p>
                    </div>
                    <div class="glass-card p-5 text-center border-t-4 border-orange-500 shadow-md">
                        <p class="text-xs font-bold text-slate-500 mb-2">طلبات شحن معلقة</p><p class="text-2xl font-black text-orange-500">${DB.chargeRequests.filter(r=>r.status==='pending').length}</p>
                    </div>
                    <div class="glass-card p-5 text-center border-t-4 border-blue-500 shadow-md">
                        <p class="text-xs font-bold text-slate-500 mb-2">إجمالي المستخدمين</p><p class="text-2xl font-black text-blue-600">${totalUsers}</p>
                    </div>
                    <div class="glass-card p-5 text-center border-t-4 border-purple-500 shadow-md">
                        <p class="text-xs font-bold text-slate-500 mb-2">طلبات مكتملة / نشطة</p>
                        <p class="text-lg font-black text-purple-600">${deliveredOrdersCount} <span class="text-slate-400 text-sm">/ ${activeOrdersCount}</span></p>
                    </div>
                </div>
                <div class="glass-card p-5 mb-8 shadow-md">
                    <h2 class="font-black text-base mb-4 text-slate-800 flex items-center gap-2"><i data-lucide="bar-chart-2" class="w-5 h-5 text-blue-500"></i> أرباح آخر 7 أيام</h2>
                    <canvas id="profitChart" width="400" height="200"></canvas>
                </div>`;
            }
            else if (currentAdminTab === 'chats') {
                const supportChats = DB.chats.filter(c => c.isSupport);
                const userChats = DB.chats.filter(c => !c.isSupport);

                html += `
                <div class="flex flex-col md:flex-row gap-6 pb-8 animate-fade-in-up">
                    <div class="flex-1">
                        <h2 class="font-black text-xl mb-4 flex items-center gap-2 text-slate-800"><i data-lucide="headset" class="w-6 h-6 text-blue-500"></i> رسائل الدعم الفني</h2>
                        <div class="space-y-3 max-h-[60vh] overflow-y-auto pr-2">
                            ${supportChats.length === 0 ? `<div class="text-center text-slate-400 font-bold bg-white p-6 rounded-2xl border border-blue-200 border-dashed">لا توجد رسائل دعم</div>` : ''}
                            ${supportChats.map(c => `
                                <div onclick="window.triggerHaptic('light'); openChatRoom('${c.id}')" class="bg-blue-50 border-blue-200 hover:bg-blue-100 p-4 rounded-2xl border flex justify-between items-center cursor-pointer shadow-sm transition-colors">
                                    <div class="flex flex-col">
                                        <p class="text-sm font-black mb-1 text-blue-800">دعم: ${sanitizeInput(c.userName)}</p>
                                        <p class="text-[10px] font-bold text-slate-500 bg-white/50 px-2 py-1 rounded inline-block w-fit tracking-widest">${c.userPhone}</p>
                                    </div>
                                    <div class="flex items-center gap-3">
                                        <i data-lucide="reply" class="w-5 h-5 text-blue-400"></i>
                                        <button onclick="deleteChatRecord(event, '${c.id}')" class="btn-modern text-red-500 hover:bg-red-500 hover:text-white bg-white p-2.5 rounded-xl shadow-sm border border-blue-100 transition-colors"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                                    </div>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                    
                    <div class="flex-1">
                        <h2 class="font-black text-xl mb-4 flex items-center gap-2 text-slate-800"><i data-lucide="eye" class="w-6 h-6 text-orange-500"></i> مراقبة المحادثات</h2>
                        <div class="space-y-3 max-h-[60vh] overflow-y-auto pr-2">
                            ${userChats.length === 0 ? `<div class="text-center text-slate-400 font-bold bg-white p-6 rounded-2xl border border-slate-200 border-dashed">لا توجد محادثات بين المستخدمين</div>` : ''}
                            ${userChats.map(c => `
                                <div onclick="window.triggerHaptic('light'); openChatRoom('${c.id}')" class="bg-white border-slate-200 hover:bg-slate-50 p-4 rounded-2xl border flex justify-between items-center cursor-pointer shadow-sm transition-colors">
                                    <div class="flex flex-col w-full overflow-hidden">
                                        <p class="text-sm font-black mb-1 text-slate-800 truncate">${c.isFoodChat ? 'مطعم وزبون' : `موزع (${c.distPhone}) ومحل (${c.shopPhone})`}</p>
                                        <p class="text-[10px] font-bold text-slate-500 bg-slate-100 px-2 py-1 rounded inline-block w-fit truncate">${c.isFoodChat ? `طلب أكل` : sanitizeInput(c.product)}</p>
                                    </div>
                                    <div class="flex items-center gap-3 ml-2">
                                        <i data-lucide="eye" class="w-5 h-5 text-slate-400"></i>
                                        <button onclick="deleteChatRecord(event, '${c.id}')" class="btn-modern text-red-500 hover:bg-red-500 hover:text-white bg-white p-2.5 rounded-xl shadow-sm border border-slate-100 transition-colors"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                                    </div>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                </div>`;
            }
            else if (currentAdminTab === 'subscribers') {
                html += `<h2 class="font-black text-xl mb-4 mt-2 flex items-center gap-2 text-slate-800"><i data-lucide="crown" class="w-6 h-6 text-yellow-500"></i> مشتركي الباقات (VIP)</h2><div class="space-y-4 pb-8 animate-fade-in-up">`;
                const allUsers = [];
                Object.keys(DB.distributors).forEach(ph => allUsers.push({...DB.distributors[ph], phone: ph, type: 'موزع'}));
                Object.keys(DB.shops).forEach(ph => allUsers.push({...DB.shops[ph], phone: ph, type: 'محل/زبون'}));
                Object.keys(DB.foodUsers).forEach(ph => allUsers.push({...DB.foodUsers[ph], phone: ph, type: 'زبون أكل'}));

                const subscribers = allUsers.filter(u => isUserSubscribed(u.phone));

                if(subscribers.length === 0) {
                    html += `<div class="glass-card p-12 text-center text-slate-400 font-bold border-dashed border-2 border-slate-200">لا يوجد مشتركون حالياً</div>`;
                } else {
                    subscribers.sort((a,b) => b.subscriptionEnd - a.subscriptionEnd).forEach(u => {
                        const daysLeft = Math.ceil((u.subscriptionEnd - Date.now()) / (1000 * 60 * 60 * 24));
                        html += `
                        <div class="glass-card p-5 border-2 border-yellow-400 shadow-[0_10px_20px_rgba(250,204,21,0.15)] relative overflow-hidden bg-gradient-to-br from-white to-yellow-50">
                            <div class="absolute top-0 right-0 w-2 h-full bg-gradient-to-b from-yellow-300 to-yellow-500"></div>
                            <div class="flex justify-between items-start mb-3">
                                <div class="flex items-center gap-3">
                                    <div>
                                        <p class="font-black text-base text-slate-800 pl-4">${sanitizeInput(u.name) || 'بدون اسم'} <i data-lucide="crown" class="w-4 h-4 text-yellow-500 inline animate-pulse"></i></p>
                                        <p class="text-xs text-slate-500 font-mono font-bold tracking-widest bg-white px-2.5 py-1 rounded-lg border border-slate-100 shadow-sm inline-block mt-1" dir="ltr">${u.phone}</p>
                                    </div>
                                </div>
                                <span class="text-[10px] px-2.5 py-1 rounded-lg font-black bg-slate-800 text-white shadow-sm">${u.type}</span>
                            </div>
                            <div class="flex justify-between items-center mt-4 pt-4 border-t border-yellow-200/50">
                                <div class="text-xs font-bold ${daysLeft > 5 ? 'text-emerald-600 bg-emerald-50 px-3 py-1.5 rounded-lg border border-emerald-100' : 'text-red-600 bg-red-50 px-3 py-1.5 rounded-lg border border-red-100'}">المدة المتبقية: <span class="font-black text-sm">${daysLeft} يوم</span></div>
                                <button onclick="cancelSubscription('${u.phone}')" class="btn-modern bg-red-50 hover:bg-red-500 hover:text-white text-red-500 px-4 py-2 rounded-xl text-xs font-black transition-colors shadow-sm border border-red-200"><i data-lucide="x-circle" class="w-4 h-4 inline mb-0.5"></i> إلغاء الباقة</button>
                            </div>
                        </div>`;
                    });
                }
                html += `</div>`;
            }
            else if (currentAdminTab === 'users') {
                html += `<h2 class="font-black text-xl mb-4 mt-2 flex items-center gap-2 text-slate-800"><i data-lucide="users" class="w-6 h-6 text-indigo-500"></i> قائمة المستخدمين</h2><div class="space-y-4 pb-8 animate-fade-in-up">`;
                const allUsers = [];
                Object.keys(DB.distributors).forEach(ph => allUsers.push({...DB.distributors[ph], phone: ph, type: 'موزع'}));
                Object.keys(DB.shops).forEach(ph => allUsers.push({...DB.shops[ph], phone: ph, type: 'محل/زبون'}));
                Object.keys(DB.foodUsers).forEach(ph => allUsers.push({...DB.foodUsers[ph], phone: ph, type: 'زبون أكل'}));

                allUsers.forEach(u => {
                    const subBadge = isUserSubscribed(u.phone) ? '<i data-lucide="crown" class="w-4 h-4 text-yellow-500 inline ml-1"></i>' : '';
                    html += `
                    <div class="glass-card p-5 border border-slate-200 shadow-sm">
                        <div class="flex justify-between items-center mb-3">
                            <div class="flex items-center gap-3">
                                <div>
                                    <p class="font-black text-base text-slate-800">${sanitizeInput(u.name) || 'بدون اسم'} ${subBadge}</p>
                                    <p class="text-xs text-slate-500 font-mono font-bold tracking-widest bg-slate-50 px-2.5 py-1 rounded-lg border border-slate-100 mt-1" dir="ltr">${u.phone}</p>
                                </div>
                            </div>
                            <span class="text-[10px] px-2.5 py-1 rounded-lg font-black bg-slate-100 text-slate-600 border border-slate-200">${u.type}</span>
                        </div>
                        <div class="flex justify-between items-center mt-4 pt-4 border-t border-slate-100">
                            <div class="text-xs font-bold text-slate-500 bg-slate-50 px-3 py-1.5 rounded-lg border border-slate-200">الرصيد: <span class="text-emerald-600 font-black text-sm ml-1">${u.balance || 0} د.ج</span></div>
                            <div class="flex gap-2">
                                <button onclick="eB('${u.phone}')" class="btn-modern bg-slate-800 hover:bg-slate-700 text-white px-4 py-2 rounded-xl text-xs font-black transition-colors shadow-sm"><i data-lucide="edit" class="w-3 h-3 inline mb-0.5"></i> الرصيد</button>
                                <button onclick="deleteUserRecord('${u.phone}')" class="btn-modern bg-red-50 hover:bg-red-500 hover:text-white text-red-500 px-3 py-2 rounded-xl transition-colors shadow-sm border border-red-200"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                            </div>
                        </div>
                    </div>`;
                });
                html += `</div>`;
            }
            else if (currentAdminTab === 'orders') {
                html += `<h2 class="font-black text-xl mb-4 text-slate-800 flex items-center gap-2"><i data-lucide="package-search" class="w-6 h-6 text-slate-600"></i> إدارة جميع الطلبيات 📦</h2><div class="space-y-5 pb-8 animate-fade-in-up">`;
                
                if (DB.orders.length === 0) {
                    html += `<div class="glass-card p-12 text-center text-slate-400 font-bold border-dashed border-2 border-slate-200">لا توجد طلبات في النظام.</div>`;
                } else {
                    DB.orders.slice().reverse().forEach(o => {
                        let statusColor = 'bg-slate-100 text-slate-600 border-slate-200';
                        let statusText = 'في الانتظار';
                        if (o.status === 'accepted') { statusColor = 'bg-blue-100 text-blue-700 border-blue-200'; statusText = `قيد التوصيل (${o.acceptedBy})`; }
                        else if (o.status === 'delivered') { statusColor = 'bg-emerald-100 text-emerald-700 border-emerald-200'; statusText = 'مكتمل ✅'; }
                        else if (o.status === 'pending_restaurant') { statusColor = 'bg-orange-100 text-orange-700 border-orange-200'; statusText = 'قيد موافقة المطعم'; }

                        html += `
                        <div class="glass-card p-5 border border-slate-200 shadow-sm hover:shadow-md transition-shadow relative overflow-hidden group">
                            <div class="absolute top-0 right-0 w-1.5 h-full ${o.isFoodOrder ? 'bg-orange-400' : 'bg-emerald-400'}"></div>
                            <div class="flex justify-between items-start mb-3">
                                <div>
                                    <span class="text-[10px] font-bold bg-slate-50 border border-slate-200 px-2 py-1 rounded-lg text-slate-500 flex items-center gap-1 w-fit mb-2"><i data-lucide="clock" class="w-3 h-3"></i> ${o.time}</span>
                                    <h4 class="font-black text-lg text-slate-800 mb-1">${sanitizeInput(o.orderType)}</h4>
                                </div>
                                <span class="text-[10px] font-black px-2.5 py-1.5 rounded-lg border ${statusColor} shadow-sm">${statusText}</span>
                            </div>
                            
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-100 space-y-2 mb-4">
                                <p class="text-[11px] font-bold text-slate-600 flex items-center gap-1.5"><i data-lucide="user" class="w-3.5 h-3.5 text-slate-400"></i> الناشر: <b class="text-slate-800" dir="ltr">${o.shopPhone}</b> (${sanitizeInput(o.shopName)})</p>
                                <p class="text-[11px] font-bold text-slate-600 flex items-center gap-1.5"><i data-lucide="map-pin" class="w-3.5 h-3.5 text-slate-400"></i> من: <span class="text-slate-800">${sanitizeInput(o.fullAddress)}</span></p>
                                <p class="text-[11px] font-bold text-slate-600 flex items-center gap-1.5"><i data-lucide="navigation" class="w-3.5 h-3.5 text-emerald-500"></i> إلى: <span class="text-slate-800">${sanitizeInput(o.destination)}</span></p>
                                ${o.distanceKM ? `<p class="text-[11px] font-bold text-blue-600 flex items-center gap-1.5"><i data-lucide="route" class="w-3.5 h-3.5"></i> المسافة: ${o.distanceKM} كم</p>` : ''}
                                <p class="text-xs font-black text-emerald-600 flex items-center gap-1.5"><i data-lucide="wallet" class="w-4 h-4"></i> السعر: ${o.price || 0} د.ج</p>
                            </div>
                            
                            <button onclick="adminDeleteOrder('${o.id}')" class="btn-modern w-full bg-red-50 text-red-500 py-3 rounded-xl hover:bg-red-500 hover:text-white transition-colors border border-red-200 shadow-sm flex items-center justify-center gap-2 font-black text-sm"><i data-lucide="trash-2" class="w-4 h-4"></i> حذف الطلبية من النظام</button>
                        </div>`;
                    });
                }
                html += `</div>`;
            }
            else if (currentAdminTab === 'requests') {
                html += `<h2 class="font-black text-xl mb-4 text-slate-800 flex items-center gap-2"><i data-lucide="banknote" class="w-6 h-6 text-emerald-500"></i> وصولات الدفع 💳</h2><div class="space-y-4 pb-8 animate-fade-in-up">`;
                DB.chargeRequests.forEach(req => {
                    const isPending = req.status === 'pending';
                    html += `
                    <div class="glass-card p-5 border-r-4 rtl:border-r-0 rtl:border-l-4 ${isPending ? 'border-l-orange-500' : (req.status === 'approved' ? 'border-l-emerald-500' : 'border-l-red-500')} relative shadow-md">
                        <button onclick="deleteChargeReqRecord('${req.id}')" class="btn-modern absolute top-4 rtl:left-4 ltr:right-4 text-slate-400 hover:text-red-500 bg-white rounded-xl p-2 shadow-sm border border-slate-100"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                        <div class="flex justify-between items-center mb-4 pl-10">
                            <span class="font-black text-base font-mono tracking-widest bg-slate-100 px-3 py-1 rounded-lg border border-slate-200" dir="ltr">${req.user}</span>
                            <span class="font-black text-emerald-700 bg-emerald-100 px-3 py-1 rounded-lg border border-emerald-200 shadow-sm">${req.amount} د.ج</span>
                        </div>
                        ${req.image ? `<img src="${req.image}" class="w-full h-40 object-cover rounded-xl mb-4 border-2 border-slate-100 cursor-pointer hover:opacity-90 shadow-sm transition-opacity" onclick="openImageViewer('${req.image}')">` : ''}
                        ${isPending ? `
                        <div class="flex gap-3">
                            <button onclick="aC('${req.id}')" class="btn-modern flex-[2] bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-black py-3 rounded-xl shadow-lg shadow-emerald-500/30 transition-all flex justify-center items-center gap-1.5"><i data-lucide="check-circle" class="w-4 h-4"></i> قبول وشحن</button>
                            <button onclick="rC('${req.id}')" class="btn-modern flex-1 bg-red-50 text-red-600 hover:bg-red-500 hover:text-white text-sm font-black py-3 rounded-xl border border-red-200 transition-colors shadow-sm"><i data-lucide="x" class="w-4 h-4 mx-auto"></i></button>
                        </div>` : `<div class="text-center text-sm font-black p-3 rounded-xl border ${req.status === 'approved' ? 'text-emerald-700 bg-emerald-50 border-emerald-200' : 'text-red-700 bg-red-50 border-red-200'}">${req.status === 'approved' ? '<i data-lucide="check-circle" class="w-5 h-5 inline mb-0.5"></i> تم القبول والشحن' : '<i data-lucide="x-circle" class="w-5 h-5 inline mb-0.5"></i> مرفوض'}</div>`}
                    </div>`;
                });
                html += `</div>`;
            }
            else if (currentAdminTab === 'referrals') {
                html += `<h2 class="font-black text-xl mb-4 mt-2 flex items-center gap-2 text-slate-800"><i data-lucide="gift" class="w-6 h-6 text-emerald-500"></i> طلبات هدايا الدعوات (100 د.ج) 🎁</h2><div class="space-y-4 pb-8 animate-fade-in-up">`;
                
                const pendingReferrals = DB.referralRewards.filter(r => r.status === 'pending');

                if(pendingReferrals.length === 0) {
                    html += `<div class="glass-card p-12 text-center text-slate-400 font-bold border-dashed border-2 border-slate-200">لا توجد هدايا دعوات معلقة</div>`;
                } else {
                    pendingReferrals.forEach(r => {
                        html += `
                        <div class="glass-card p-5 border-2 border-emerald-400 shadow-lg relative overflow-hidden bg-gradient-to-br from-white to-emerald-50">
                            <div class="flex justify-between items-center mb-4">
                                <div>
                                    <p class="text-xs text-slate-500 font-bold">صاحب الدعوة (الرابح):</p>
                                    <p class="text-base font-black text-emerald-700" dir="ltr">${r.referrer}</p>
                                </div>
                                <div class="text-right">
                                    <p class="text-[10px] text-slate-500 font-bold">المشترك الجديد:</p>
                                    <p class="text-xs font-black text-slate-800" dir="ltr">${r.referredUser}</p>
                                </div>
                            </div>
                            <div class="flex gap-3 mt-4 pt-4 border-t border-emerald-200/50">
                                <button onclick="approveReferralReward('${r.id}', '${r.referrer}')" class="btn-modern flex-[3] bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-black py-3 rounded-xl shadow-lg shadow-emerald-500/30 flex justify-center items-center gap-2 transition-all"><i data-lucide="check-circle" class="w-5 h-5"></i> قبول ومنح 100 د.ج</button>
                                <button onclick="rejectReferralReward('${r.id}')" class="btn-modern flex-1 bg-white text-red-500 hover:bg-red-50 text-sm font-black py-3 rounded-xl border border-red-200 shadow-sm transition-colors"><i data-lucide="x" class="w-5 h-5 mx-auto"></i></button>
                            </div>
                        </div>`;
                    });
                }
                html += `</div>`;
            }
            else if (currentAdminTab === 'rewards') {
                html += `<h2 class="font-black text-xl mb-4 mt-2 flex items-center gap-2 text-slate-800"><i data-lucide="star" class="w-6 h-6 text-yellow-500"></i> طلبات هدايا النجوم (1000 د.ج) 🌟</h2><div class="space-y-4 pb-8 animate-fade-in-up">`;
                const allUsers = [];
                Object.keys(DB.distributors).forEach(ph => allUsers.push({...DB.distributors[ph], phone: ph, type: 'موزع'}));
                Object.keys(DB.foodUsers).forEach(ph => allUsers.push({...DB.foodUsers[ph], phone: ph, type: 'زبون أكل'}));
                Object.keys(DB.shops).forEach(ph => allUsers.push({...DB.shops[ph], phone: ph, type: 'محل'}));

                const rewardRequests = allUsers.filter(u => u.rewardRequested);

                if(rewardRequests.length === 0) {
                    html += `<div class="glass-card p-12 text-center text-slate-400 font-bold border-dashed border-2 border-slate-200">لا توجد طلبات هدايا حالياً</div>`;
                } else {
                    rewardRequests.forEach(u => {
                        html += `
                        <div class="glass-card p-5 border-2 border-yellow-400 shadow-lg relative overflow-hidden bg-gradient-to-br from-white to-yellow-50">
                            <div class="flex justify-between items-center mb-4">
                                <div>
                                    <p class="font-black text-base text-slate-800">${sanitizeInput(u.name) || 'بدون اسم'}</p>
                                    <p class="text-xs text-slate-500 font-mono font-bold tracking-widest bg-white px-2 py-1 rounded border border-slate-100 mt-1 inline-block" dir="ltr">${u.phone}</p>
                                </div>
                                <span class="text-[10px] px-3 py-1.5 rounded-lg font-black bg-yellow-400 text-yellow-900 shadow-sm">${u.type}</span>
                            </div>
                            <div class="flex gap-3">
                                <button onclick="approveGift('${u.phone}')" class="btn-modern flex-[3] bg-gradient-to-r from-yellow-400 to-yellow-500 hover:from-yellow-500 hover:to-yellow-600 text-slate-900 text-sm font-black py-3 rounded-xl shadow-lg shadow-yellow-500/30 flex justify-center items-center gap-2 transition-all"><i data-lucide="check-circle" class="w-5 h-5"></i> منح 1000 د.ج</button>
                                <button onclick="rejectGift('${u.phone}')" class="btn-modern flex-1 bg-white text-red-500 hover:bg-red-50 text-sm font-black py-3 rounded-xl border border-red-200 shadow-sm transition-colors"><i data-lucide="x" class="w-5 h-5 mx-auto"></i></button>
                            </div>
                        </div>`;
                    });
                }
                html += `</div>`;
            }
            else if (currentAdminTab === 'settings') {
                html += `
                <div class="glass-card p-6 space-y-6 mb-8 animate-fade-in-up border border-slate-200 shadow-lg">
                    
                    <div class="flex items-center justify-between bg-gradient-to-r from-slate-800 to-slate-900 p-5 rounded-2xl shadow-lg shadow-slate-900/20 text-white">
                        <div>
                            <p class="font-black text-base flex items-center gap-2"><i data-lucide="qr-code" class="w-5 h-5 text-yellow-400"></i> كود QR للتطبيق</p>
                            <p class="text-[11px] text-slate-400 font-bold mt-1">حمله بجودة عالية للطباعة والنشر</p>
                        </div>
                        <button onclick="downloadQR()" class="btn-modern bg-yellow-400 p-3 rounded-xl shadow-lg hover:bg-yellow-500 transition-colors text-slate-900"><i data-lucide="download" class="w-6 h-6"></i></button>
                    </div>
                    
                    <div class="flex justify-between items-center bg-slate-50 p-4 rounded-2xl border border-slate-200 mt-4">
                        <div class="flex items-center gap-2">
                            <i data-lucide="moon" class="w-5 h-5 text-indigo-500"></i>
                            <span class="text-sm font-black text-slate-700">الوضع الليلي (للإدارة)</span>
                        </div>
                        <label class="relative inline-flex items-center cursor-pointer" onclick="window.triggerHaptic('light')">
                            <input type="checkbox" class="sr-only peer" onchange="toggleDarkMode()" ${document.body.classList.contains('dark-mode') ? 'checked' : ''}>
                            <div class="w-11 h-6 bg-slate-300 peer-focus:outline-none rounded-full peer peer-checked:after:-translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:right-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-indigo-500"></div>
                        </label>
                    </div>

                    <hr class="border-slate-200">
                    
                    <div>
                        <label class="block text-sm font-black mb-3 text-blue-700 flex items-center gap-2"><i data-lucide="tags" class="w-5 h-5"></i> أسعار الباقات (د.ج)</label>
                        <div class="grid grid-cols-2 gap-4 mb-4">
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 shadow-inner">
                                <label class="text-[11px] text-slate-500 font-black mb-1 block">موزع (30 يوم)</label>
                                <input type="number" id="pDist30" value="${window.planPrices.dist30}" class="w-full p-2.5 text-sm border border-slate-300 rounded-lg outline-none focus:border-blue-500 bg-white font-black text-blue-900 shadow-sm">
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 shadow-inner">
                                <label class="text-[11px] text-slate-500 font-black mb-1 block">موزع (6 أشهر)</label>
                                <input type="number" id="pDist180" value="${window.planPrices.dist180}" class="w-full p-2.5 text-sm border border-slate-300 rounded-lg outline-none focus:border-blue-500 bg-white font-black text-blue-900 shadow-sm">
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 shadow-inner">
                                <label class="text-[11px] text-slate-500 font-black mb-1 block">موزع (عام كامل)</label>
                                <input type="number" id="pDist365" value="${window.planPrices.dist365}" class="w-full p-2.5 text-sm border border-slate-300 rounded-lg outline-none focus:border-blue-500 bg-white font-black text-blue-900 shadow-sm">
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 shadow-inner">
                                <label class="text-[11px] text-slate-500 font-black mb-1 block">محل (30 يوم)</label>
                                <input type="number" id="pShop30" value="${window.planPrices.shop30}" class="w-full p-2.5 text-sm border border-slate-300 rounded-lg outline-none focus:border-blue-500 bg-white font-black text-blue-900 shadow-sm">
                            </div>
                            <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 shadow-inner col-span-2">
                                <label class="text-[11px] text-slate-500 font-black mb-1 block">زبون الأكل VIP (30 يوم)</label>
                                <input type="number" id="pFoodVip" value="${window.planPrices.foodVip}" class="w-full p-2.5 text-sm border border-slate-300 rounded-lg outline-none focus:border-blue-500 bg-white font-black text-blue-900 shadow-sm">
                            </div>
                        </div>
                        <button onclick="updatePlanPrices()" class="btn-modern w-full bg-blue-600 hover:bg-blue-700 text-white text-sm font-black px-4 py-3.5 rounded-xl shadow-lg shadow-blue-600/30 transition-all flex justify-center items-center gap-2"><i data-lucide="save" class="w-4 h-4"></i> حفظ الأسعار الجديدة</button>
                    </div>

                    <hr class="border-slate-200">
                    
                    <div>
                        <label class="block text-sm font-black mb-3 text-slate-800 flex items-center gap-2"><i data-lucide="credit-card" class="w-5 h-5 text-emerald-500"></i> رقم RIP (بريدي موب)</label>
                        <div class="flex gap-2">
                            <input type="text" id="rIn" value="${CURRENT_RIP}" class="flex-1 p-3.5 text-sm border border-slate-300 rounded-xl font-mono font-black outline-none bg-slate-50 shadow-inner focus:border-emerald-500 focus:bg-white transition-colors" dir="ltr">
                            <button onclick="uR()" class="btn-modern bg-slate-800 hover:bg-slate-700 text-white px-5 py-3.5 rounded-xl text-sm font-black shadow-md transition-colors"><i data-lucide="check" class="w-5 h-5"></i></button>
                        </div>
                    </div>
                    
                    <hr class="border-slate-200">
                    
                    <div>
                        <label class="block text-sm font-black mb-3 text-red-700 flex items-center gap-2"><i data-lucide="ban" class="w-5 h-5"></i> حظر مستخدم</label>
                        <div class="flex gap-2">
                            <input type="tel" id="banPhoneInput" placeholder="رقم الهاتف..." class="flex-1 p-3.5 text-sm border border-red-200 rounded-xl outline-none focus:border-red-500 focus:ring-4 focus:ring-red-500/10 bg-red-50 font-black text-center tracking-widest shadow-inner transition-all" dir="ltr">
                            <button onclick="banUser()" class="btn-modern bg-red-600 hover:bg-red-700 text-white text-sm font-black px-6 py-3.5 rounded-xl shadow-lg shadow-red-600/30 transition-all">حظر</button>
                        </div>
                    </div>
                </div>`;
            }

            mainContent.innerHTML = html; lucide.createIcons(); if(currentAdminTab === 'stats') renderProfitChart();
        }

        window.updatePlanPrices = async function() {
            window.triggerHaptic('light');
            const dist30 = parseInt(document.getElementById('pDist30').value) || 0;
            const dist180 = parseInt(document.getElementById('pDist180').value) || 0;
            const dist365 = parseInt(document.getElementById('pDist365')? document.getElementById('pDist365').value : 45000) || 0;
            const shop30 = parseInt(document.getElementById('pShop30').value) || 0;
            const foodVip = parseInt(document.getElementById('pFoodVip').value) || 0;

            window.planPrices = { dist30, dist180, dist365, shop30, foodVip };
            
            Swal.fire({title: 'جاري التحديث...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.settings, 'global'), { planPrices: window.planPrices });
            window.triggerHaptic('success');
            Swal.fire({toast:true, position:'top', title:'تم تحديث الأسعار للجميع', icon:'success', timer:2000, showConfirmButton:false});
        };

        window.cancelSubscription = async function(phone) {
            window.triggerHaptic('heavy');
            Swal.fire({ title: 'إلغاء الباقة', text: 'هل أنت متأكد من إلغاء باقة هذا المستخدم؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => {
                if(r.isConfirmed) {
                    Swal.fire({title: 'جاري الإلغاء...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    await updateDoc(doc(colPaths.users, phone), { subscriptionEnd: null });
                    Swal.fire({toast:true, position:'top', icon:'success', title:'تم الإلغاء', timer:1000, showConfirmButton:false});
                }
            });
        };

        // --- قبول هدايا الدعوات من قبل الأدمن ---
        window.approveReferralReward = async function(rewardId, referrerPhone) {
            Swal.fire({title: 'جاري المنح...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            try {
                const userRef = doc(colPaths.users, referrerPhone);
                const userSnap = await getDoc(userRef);
                
                if (userSnap.exists()) {
                    await updateDoc(userRef, { balance: increment(100) });
                } else {
                    // إذا لم يكن الحساب مسجلاً (حالة نادرة لكن للاحتياط)
                    await setDoc(userRef, { role: 'shop', phone: referrerPhone, balance: 100, subscriptionEnd: null, ratings: [], name: "مستخدم", avatar: "user", isRestaurant: false, foodMenu: [], stars: 0, completedDeliveries: 0, totalRatingScore: 0 });
                }
                
                await updateDoc(doc(colPaths.referralRewards, rewardId), { status: 'approved' });
                
                triggerAdminConfetti(); window.triggerHaptic('success');
                Swal.fire({icon: 'success', title: 'تمت إضافة 100 د.ج', text: `لرصيد صاحب الدعوة (${referrerPhone})`, timer: 2000, showConfirmButton: false});
            } catch(e) {
                Swal.fire({icon: 'error', text: 'حدث خطأ!'});
            }
        };

        window.rejectReferralReward = async function(rewardId) {
            window.triggerHaptic('heavy');
            Swal.fire({ title: 'رفض الهدية', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => {
                if(r.isConfirmed) {
                    await updateDoc(doc(colPaths.referralRewards, rewardId), { status: 'rejected' });
                    Swal.fire({toast:true, icon:'success', title:'تم رفض الهدية', timer:1000, showConfirmButton:false});
                }
            });
        };
        // ----------------------------------------

        function renderProfitChart() {
            if(profitChartInst) profitChartInst.destroy(); const ctx = document.getElementById('profitChart'); if(!ctx) return;
            let chartData = []; pastDates.forEach(dateStr => { chartData.push(DB.transactions.filter(t => t.dateStr === dateStr).reduce((sum, t) => sum + t.amount, 0)); });
            const labels = pastDates.map(d => { const dateObj = new Date(d); return `${dateObj.getDate()}/${dateObj.getMonth()+1}`; });
            
            profitChartInst = new Chart(ctx, { 
                type: 'line', 
                data: { labels: labels, datasets: [{ label: 'الأرباح (د.ج)', data: chartData, borderColor: '#3b82f6', backgroundColor: 'rgba(59, 130, 246, 0.1)', fill: true, tension: 0.4, borderWidth: 3, pointBackgroundColor: '#3b82f6', pointRadius: 4 }] }, 
                options: { responsive: true, scales: { y: { beginAtZero: true, grid: { color: 'rgba(0,0,0,0.05)' } }, x: { grid: { display: false } } }, plugins: { legend: { display: false } } } 
            });
        }

        window.adminDeleteOrder = async function(id) {
            window.triggerHaptic('heavy');
            Swal.fire({ title: 'تأكيد الحذف', text: 'حذف هذا المنشور؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => {
                if(r.isConfirmed) { await deleteDoc(doc(colPaths.orders, id)); Swal.fire({toast:true, position:'top', icon:'success', title:'تم الحذف', timer:1000, showConfirmButton:false}); }
            });
        }

        window.uR = async function() { window.triggerHaptic('light'); CURRENT_RIP = document.getElementById('rIn').value; await updateDoc(doc(colPaths.settings, 'global'), { rip: CURRENT_RIP }); Swal.fire({toast:true, position:'top', title:'تم التحديث', timer:1000, showConfirmButton:false}); };
        window.eB = async function(ph) { window.triggerHaptic('light'); Swal.fire({title:'تعديل رصيد المستخدم', input:'number', inputAttributes: {dir:'ltr'}, confirmButtonText: 'حفظ', customClass: {popup: 'rounded-3xl'}}).then(async r => { if(r.value) { await updateDoc(doc(colPaths.users, ph), { balance: parseInt(r.value) }); window.triggerHaptic('success'); Swal.fire({toast:true, position:'top', icon:'success', title:'تم', timer:1000, showConfirmButton:false});} }); };
        window.banUser = async function() { window.triggerHaptic('heavy'); const phone = document.getElementById('banPhoneInput').value; if(phone && !DB.banned.includes(phone)) { await updateDoc(doc(colPaths.settings, 'global'), { banned: arrayUnion(phone) }); Swal.fire({toast:true, position:'top', icon:'success', title:'تم الحظر', timer:1000, showConfirmButton:false}); } };
        window.deleteChatRecord = async function(e, id) { e.stopPropagation(); window.triggerHaptic('heavy'); Swal.fire({ title: 'تأكيد الحذف', text: 'هل تريد حذف هذه المحادثة نهائياً؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => { if(r.isConfirmed) { await deleteDoc(doc(colPaths.chats, id)); Swal.fire({toast:true, position:'top', icon:'success', title:'تم الحذف', timer:1000, showConfirmButton:false}); } }); };
        window.deleteUserRecord = async function(phone) { window.triggerHaptic('heavy'); Swal.fire({ title: 'تأكيد الحذف', text: 'سيتم حذف حساب هذا المستخدم نهائياً', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => { if(r.isConfirmed) { await deleteDoc(doc(colPaths.users, phone)); Swal.fire({toast:true, position:'top', icon:'success', title:'تم الحذف', timer:1000, showConfirmButton:false}); } }); };
        window.deleteChargeReqRecord = async function(id) { window.triggerHaptic('heavy'); Swal.fire({ title: 'حذف الوصل', text: 'هل تريد حذفه من السجل؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => { if(r.isConfirmed) { await deleteDoc(doc(colPaths.chargeReqs, id)); Swal.fire({toast:true, position:'top', icon:'success', title:'تم الحذف', timer:1000, showConfirmButton:false}); } }); };
        
        window.openImageViewer = function(src) { window.triggerHaptic('light'); document.getElementById('fullViewerImage').src = src; document.getElementById('imageViewerModal').classList.remove('hidden'); };
        window.closeImageViewer = function() { window.triggerHaptic('light'); document.getElementById('imageViewerModal').classList.add('hidden'); };

        window.aC = async function(id) { 
            const r = DB.chargeRequests.find(req=>req.id===id); if(!r) return;
            Swal.fire({title: 'جاري الشحن...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.chargeReqs, id), { status: 'approved' }); 
            const userRef = doc(colPaths.users, r.user); const userSnap = await getDoc(userRef);
            
            let addedStars = Math.floor(r.amount / 500) * 3;
            
            if(userSnap.exists()) { 
                await updateDoc(userRef, { balance: userSnap.data().balance + r.amount, stars: increment(addedStars) }); 
            } else { 
                await setDoc(userRef, { role: 'distributor', phone: r.user, balance: r.amount, subscriptionEnd: null, ratings: [], name: "موزع", avatar: "truck", isRestaurant: false, foodMenu: [], stars: addedStars, completedDeliveries: 0, totalRatingScore: 0 }); 
            }
            
            triggerAdminConfetti(); window.triggerHaptic('success');
            Swal.fire({icon: 'success', title: 'تم', text:`تم قبول الوصل وإضافة الرصيد و ${addedStars} نجمة.`, timer: 2500, showConfirmButton: false});
        };

        window.rC = async function(id) { window.triggerHaptic('heavy'); Swal.fire({ title: 'رفض الوصل', text: 'هل أنت متأكد من الرفض؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => { if(r.isConfirmed) { await updateDoc(doc(colPaths.chargeReqs, id), { status: 'rejected' }); } }); };

        window.downloadQR = () => {
            window.triggerHaptic('light');
            const qrCanvas = document.querySelector('#welcomeQrCode canvas');
            if (qrCanvas) {
                const canvas = document.createElement('canvas'); canvas.width = 1080; canvas.height = 1080; const ctx = canvas.getContext('2d');
                
                ctx.fillStyle = '#0f172a'; ctx.fillRect(0, 0, canvas.width, canvas.height);
                ctx.fillStyle = 'rgba(212, 175, 55, 0.08)'; ctx.beginPath(); ctx.arc(canvas.width, 0, 450, 0, 2 * Math.PI); ctx.fill();
                ctx.beginPath(); ctx.arc(0, canvas.height, 350, 0, 2 * Math.PI); ctx.fill();

                ctx.fillStyle = '#D4AF37'; ctx.font = 'bold 130px sans-serif'; ctx.textAlign = 'center'; ctx.fillText('DeliDZ', canvas.width / 2, 220);
                ctx.fillStyle = '#ffffff'; ctx.font = 'bold 55px sans-serif'; ctx.fillText('امسح الكود وحمل التطبيق الآن', canvas.width / 2, 330);

                ctx.fillStyle = '#ffffff'; ctx.shadowColor = 'rgba(212, 175, 55, 0.5)'; ctx.shadowBlur = 60; ctx.shadowOffsetY = 15; ctx.fillRect(240, 400, 600, 600);
                
                ctx.shadowBlur = 0; ctx.shadowOffsetY = 0; ctx.drawImage(qrCanvas, 270, 430, 540, 540);

                const link = document.createElement('a'); link.download = 'DeliDZ-Professional-QRCode.png'; link.href = canvas.toDataURL('image/png'); link.click();
            } else {
                Swal.fire('خطأ', 'لم يتم العثور على الكود حالياً، يرجى تحديث الصفحة', 'error');
            }
        };

        window.handlePostOrder = async function(e) {
            e.preventDefault();
            const sName = document.getElementById('sName').value;
            const sType = document.getElementById('sType').value;
            const sAddr = document.getElementById('sAddr').value;
            const sDest = document.getElementById('sDest').value;
            const sPrice = parseInt(document.getElementById('sPrice').value);
            const sDesc = document.getElementById('sDesc').value;
            const sPhone = document.getElementById('sPhone').value;
            const sUrgent = document.getElementById('sUrgent').checked;
            
            if(!sName || !sType || !sAddr || !sDest || !sPrice || !sPhone) {
                window.triggerHaptic('heavy');
                return Swal.fire({icon:'error', text:'الرجاء ملء كل الحقول الإجبارية'});
            }
            
            Swal.fire({title: 'جاري النشر...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            
            const newOrder = {
                shopName: sanitizeInput(sName), shopPhone: sanitizeInput(sPhone), orderType: sanitizeInput(sType),
                fullAddress: sanitizeInput(sAddr), destination: sanitizeInput(sDest), distanceKM: calculatedDistance ? parseFloat(calculatedDistance) : null,
                price: sPrice, description: sanitizeInput(sDesc), phone: sanitizeInput(sPhone), urgent: sUrgent,
                isFoodOrder: false, status: 'pending', time: new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'}), timestamp: Date.now()
            };
            
            await addDoc(colPaths.orders, newOrder);
            window.triggerHaptic('success');
            Swal.fire({icon: 'success', title: 'تم النشر!', text: 'طلبيتك الآن معروضة للموزعين', timer: 2000, showConfirmButton: false});
            renderShopView('history');
        };

        window.acceptOrder = async function(id) {
            window.triggerHaptic('light');
            if(currentUserRole !== 'distributor') return Swal.fire({icon:'error', title:'خطأ', text:'الموزعون فقط يمكنهم قبول الطلبات'});
            
            const activeDeliveries = DB.orders.filter(o => o.acceptedBy === currentUserPhone && o.status === 'accepted').length;
            if(activeDeliveries >= 2) {
                window.triggerHaptic('heavy');
                return Swal.fire({
                    icon: 'error', title: 'تجاوزت الحد المسموح', text: 'لا يمكنك قبول أكثر من طلبيتين في نفس الوقت.', confirmButtonColor: '#ef4444',
                    background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff', color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b'
                });
            }
            
            const isSub = isUserSubscribed(currentUserPhone);
            if(!isSub) {
                window.triggerHaptic('heavy');
                return Swal.fire({icon:'warning', title:'باقة VIP مطلوبة', text:'عليك الاشتراك في باقة VIP للموزعين لتتمكن من القبول.', confirmButtonColor: '#D4AF37'});
            }

            Swal.fire({
                title: 'تأكيد التوصيل', text: 'هل أنت مستعد لتوصيل هذه الطلبية الآن؟', icon: 'question', showCancelButton: true, confirmButtonText: 'نعم، أنا مستعد', confirmButtonColor: '#10b981', 
                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff', color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b', customClass: {popup: 'rounded-3xl'}
            }).then(async r => {
                if(r.isConfirmed) {
                    Swal.fire({title: 'جاري القبول...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    await updateDoc(doc(colPaths.orders, id), { status: 'accepted', acceptedBy: currentUserPhone });
                    window.triggerHaptic('success');
                    Swal.fire({icon: 'success', title: 'تمت الموافقة', text: 'الطلبية الآن في قسم (توصيلاتي).', timer: 2500, showConfirmButton: false});
                    renderDistributorTrackingView();
                }
            });
        };

        window.deleteOrder = async function(id) {
            window.triggerHaptic('heavy');
            Swal.fire({ title: 'إلغاء الطلبية', text: 'هل أنت متأكد من حذف هذه الطلبية؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', 
                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff', color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b', customClass: {popup: 'rounded-3xl'} }).then(async r => {
                if(r.isConfirmed) {
                    Swal.fire({title: 'جاري الحذف...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    await deleteDoc(doc(colPaths.orders, id));
                    Swal.fire({icon: 'success', title: 'تم الحذف', toast: true, position: 'top', timer: 1500, showConfirmButton: false});
                }
            });
        };

        window.markDelivered = async function(orderId, distPhone, isFoodOrderParam = false) {
            window.triggerHaptic('light');
            Swal.fire({
                title: 'تأكيد الاستلام وتقييم الموزع',
                html: `
                    <p class="text-sm font-bold text-slate-600 mb-4">هل استلمت الطلبية بنجاح وتم إنهاء التوصيل؟</p>
                    <p class="text-xs text-yellow-600 font-black mb-2">قيّم خدمة الموزع (من 1 إلى 5 نجوم)</p>
                    <div class="flex justify-center gap-2 flex-row-reverse" id="starRatingContainer">
                        <input type="radio" name="rating" id="star5" value="5" class="hidden peer/5">
                        <label for="star5" class="cursor-pointer peer-checked/5:text-yellow-400 text-slate-300 transition-colors hover:text-yellow-400" onclick="window.triggerHaptic('light'); document.querySelectorAll('label').forEach(l=>l.classList.remove('text-yellow-400')); this.classList.add('text-yellow-400');"><i data-lucide="star" class="w-8 h-8 fill-current"></i></label>
                        
                        <input type="radio" name="rating" id="star4" value="4" class="hidden peer/4">
                        <label for="star4" class="cursor-pointer peer-checked/4:text-yellow-400 text-slate-300 transition-colors hover:text-yellow-400" onclick="window.triggerHaptic('light'); document.querySelectorAll('label').forEach(l=>l.classList.remove('text-yellow-400')); this.classList.add('text-yellow-400'); this.nextElementSibling.nextElementSibling.classList.add('text-yellow-400');"><i data-lucide="star" class="w-8 h-8 fill-current"></i></label>
                        
                        <input type="radio" name="rating" id="star3" value="3" class="hidden peer/3" checked>
                        <label for="star3" class="cursor-pointer text-yellow-400 transition-colors hover:text-yellow-400" onclick="window.triggerHaptic('light'); document.querySelectorAll('label').forEach(l=>l.classList.remove('text-yellow-400')); this.classList.add('text-yellow-400'); this.nextElementSibling.nextElementSibling.classList.add('text-yellow-400'); this.nextElementSibling.nextElementSibling.nextElementSibling.nextElementSibling.classList.add('text-yellow-400');"><i data-lucide="star" class="w-8 h-8 fill-current"></i></label>
                        
                        <input type="radio" name="rating" id="star2" value="2" class="hidden peer/2">
                        <label for="star2" class="cursor-pointer text-yellow-400 transition-colors hover:text-yellow-400" onclick="window.triggerHaptic('light'); document.querySelectorAll('label').forEach(l=>l.classList.remove('text-yellow-400')); this.classList.add('text-yellow-400'); this.nextElementSibling.nextElementSibling.classList.add('text-yellow-400');"><i data-lucide="star" class="w-8 h-8 fill-current"></i></label>
                        
                        <input type="radio" name="rating" id="star1" value="1" class="hidden peer/1">
                        <label for="star1" class="cursor-pointer text-yellow-400 transition-colors hover:text-yellow-400" onclick="window.triggerHaptic('light'); document.querySelectorAll('label').forEach(l=>l.classList.remove('text-yellow-400')); this.classList.add('text-yellow-400');"><i data-lucide="star" class="w-8 h-8 fill-current"></i></label>
                    </div>
                `,
                icon: 'success', showCancelButton: true, confirmButtonText: 'نعم، استلمتها وقيم', confirmButtonColor: '#10b981',
                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff', color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b', customClass: {popup: 'rounded-3xl'},
                didOpen: () => {
                    lucide.createIcons(); const container = document.getElementById('starRatingContainer');
                    const stars = container.querySelectorAll('label'); const inputs = container.querySelectorAll('input');
                    stars.forEach((star, index) => {
                        star.onclick = () => { inputs[index].checked = true; stars.forEach((s, i) => { if (i >= index) s.classList.add('text-yellow-400'); else s.classList.remove('text-yellow-400'); }); };
                    });
                },
                preConfirm: () => { const selected = document.querySelector('input[name="rating"]:checked'); return selected ? parseInt(selected.value) : 5; }
            }).then(async r => {
                if(r.isConfirmed) {
                    const ratingScore = r.value;
                    Swal.fire({title: 'تحديث الحالة...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    
                    await updateDoc(doc(colPaths.orders, orderId), { status: 'delivered', foodDeliveredAlert: isFoodOrderParam ? true : false });
                    try { await updateDoc(doc(colPaths.users, currentUserPhone), { stars: increment(1) }); } catch(e) {}
                    
                    if(distPhone) {
                        const distRef = doc(colPaths.users, distPhone); const distSnap = await getDoc(distRef);
                        if(distSnap.exists() && distSnap.data().role === 'distributor') {
                            await updateDoc(distRef, { stars: increment(1), completedDeliveries: increment(1), totalRatingScore: increment(ratingScore) });
                        }
                    }
                    if (typeof confetti === 'function') confetti({ particleCount: 100, spread: 70, origin: { y: 0.6 } });
                    window.triggerHaptic('success');
                    Swal.fire({icon: 'success', title: 'عملية ناجحة', text: 'تم إغلاق الطلبية بنجاح وحصلتم على نجمة (1) هدية!', timer: 3000, showConfirmButton: false});
                }
            });
        };

        window.requestReward = async function() {
            window.triggerHaptic('light');
            Swal.fire({title: 'جاري الطلب...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.users, currentUserPhone), { rewardRequested: true });
            window.triggerHaptic('success');
            Swal.fire({icon: 'success', title: 'تم إرسال الطلب!', text: 'سيقوم المدير بمراجعة طلبك وإضافة 1000 د.ج لرصيدك قريباً.', timer: 3000, showConfirmButton: false});
            renderProfileView(true);
        };

        window.approveGift = async function(phone) {
            Swal.fire({title: 'جاري منح الهدية...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
            await updateDoc(doc(colPaths.users, phone), { balance: increment(1000), stars: increment(-100), rewardRequested: false });
            triggerAdminConfetti(); window.triggerHaptic('success');
            Swal.fire({icon: 'success', title: 'تم المنح!', text: 'تمت إضافة 1000 د.ج للمستخدم وخصم 100 نجمة.', timer: 2000, showConfirmButton: false});
        };
        
        window.rejectGift = async function(phone) {
            window.triggerHaptic('heavy');
            Swal.fire({ title: 'رفض الطلب', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', customClass: {popup: 'rounded-3xl'} }).then(async r => {
                if(r.isConfirmed) {
                    await updateDoc(doc(colPaths.users, phone), { rewardRequested: false });
                    Swal.fire({toast:true, icon:'success', title:'تم رفض الطلب', timer:1000, showConfirmButton:false});
                }
            });
        };

        window.deleteRestOrder = async function(e, id) {
            e.preventDefault(); e.stopPropagation(); window.triggerHaptic('heavy');
            
            Swal.fire({ 
                title: 'مسح الطلبية', text: 'هل أنت متأكد من مسح هذه الطلبية من سجل المطعم؟', icon: 'warning', showCancelButton: true, confirmButtonColor: '#ef4444', 
                background: document.body.classList.contains('dark-mode') ? '#1e293b' : '#ffffff', color: document.body.classList.contains('dark-mode') ? '#f8fafc' : '#1e293b', customClass: {popup: 'rounded-3xl'} 
            }).then(async r => {
                if(r.isConfirmed) {
                    Swal.fire({title: 'جاري المسح...', allowOutsideClick: false, didOpen: () => Swal.showLoading()});
                    try { await deleteDoc(doc(colPaths.orders, id)); Swal.fire({icon: 'success', title: 'تم المسح بنجاح', toast: true, position: 'top', timer: 1500, showConfirmButton: false});
                    } catch (error) { Swal.fire({icon: 'error', text: 'حدث خطأ أثناء المسح'}); }
                }
            });
        };

    </script>
</body>
</html>
