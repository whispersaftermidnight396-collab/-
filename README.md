<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>বেরাজালি জামে মসজিদ ও বেরাজালি যুবসংঘ</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Hind Siliguri', sans-serif;
            background-color: #f3f7f5;
        }
        .islamic-pattern {
            background-color: #064e3b;
            background-image: radial-gradient(#047857 1px, transparent 1px), radial-gradient(#047857 1px, #064e3b 1px);
            background-size: 24px 24px;
            background-position: 0 0, 12px 12px;
        }
        .card-hover {
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .card-hover:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(6, 78, 59, 0.12);
        }
        .section-highlight {
            outline: 3px solid #f59e0b;
            outline-offset: 4px;
            transition: outline 0.3s ease;
        }
    </style>
</head>
<body class="text-slate-800 antialiased">

    <!-- ==================== ১. শীর্ষ হেডার (বেরাজালি জামে মসজিদ) ==================== -->
    <header class="islamic-pattern text-white shadow-lg">
        <div class="max-w-6xl mx-auto px-4 py-8 text-center">
            <div class="inline-block bg-emerald-800/80 border border-amber-400/50 text-amber-300 text-sm px-4 py-1 rounded-full mb-3">
                بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيم
            </div>
            <h1 class="text-3xl md:text-5xl font-bold tracking-wide text-white drop-shadow">
                বেরাজালি জামে মসজিদ
            </h1>
            <p class="text-emerald-100 mt-2 text-base md:text-lg">
                গ্রাম: বেরাজালি | ঐক্য, শান্তি ও দ্বীনি খেদমতে নিবেদিত
            </p>

            <!-- কার্যকরী নেভিগেশন বাটনসমূহ -->
            <div class="mt-6 flex flex-wrap justify-center gap-3">
                <button type="button" onclick="goToSection('notice-section')"
                    class="px-4 py-2 rounded-xl font-semibold text-sm md:text-base bg-red-600 text-white hover:bg-red-700 active:scale-95 transition shadow cursor-pointer">
                    📢 জরুরি নোটিশ
                </button>
                <button type="button" onclick="goToSection('mahfil-section')"
                    class="px-4 py-2 rounded-xl font-semibold text-sm md:text-base bg-amber-500 text-emerald-950 hover:bg-amber-400 active:scale-95 transition shadow cursor-pointer">
                    🌙 ওয়াজ মাহফিল
                </button>
                <button type="button" onclick="goToSection('account-section')"
                    class="px-4 py-2 rounded-xl font-semibold text-sm md:text-base bg-emerald-800 text-white hover:bg-emerald-700 active:scale-95 border border-emerald-600 transition shadow cursor-pointer">
                    💰 আয়-ব্যয় হিসাব
                </button>
                <button type="button" onclick="goToSection('imam-section')"
                    class="px-4 py-2 rounded-xl font-semibold text-sm md:text-base bg-emerald-800 text-white hover:bg-emerald-700 active:scale-95 border border-emerald-600 transition shadow cursor-pointer">
                    🕌 ইমাম ও মুয়াজ্জিন
                </button>
                <button type="button" onclick="goToSection('committee-section')"
                    class="px-4 py-2 rounded-xl font-semibold text-sm md:text-base bg-emerald-800 text-white hover:bg-emerald-700 active:scale-95 border border-emerald-600 transition shadow cursor-pointer">
                    👥 পরিচালনা কমিটি
                </button>
                <button type="button" onclick="goToSection('jubosongho-section')"
                    class="px-4 py-2 rounded-xl font-semibold text-sm md:text-base bg-teal-700 text-white hover:bg-teal-600 active:scale-95 border border-teal-500 transition shadow cursor-pointer">
                    🤝 বেরাজালি যুবসংঘ
                </button>
            </div>
        </div>
    </header>

    <!-- মূল কন্টেইনার -->
    <main class="max-w-6xl mx-auto px-4 py-8 space-y-12">

        <!-- ==================== ২. জরুরি নোটিশ বোর্ড ==================== -->
        <section id="notice-section" class="bg-amber-50 border-l-8 border-red-600 rounded-2xl shadow-md p-6">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2">
                    <span class="bg-red-600 text-white text-xs font-bold px-3 py-1 rounded-full">
                        জরুরি নোটিশ
                    </span>
                    <h2 class="text-xl font-bold text-red-900">মসজিদ কর্তৃপক্ষের বিশেষ ঘোষণা</h2>
                </div>
                <span class="text-sm text-amber-800 font-medium bg-amber-100 px-3 py-1 rounded-lg">
                    তারিখ: ১১ ডিসেম্বর, ২০২৬
                </span>
            </div>
            <p class="text-slate-800 text-lg leading-relaxed font-medium">
                আগামী শুক্রবার বাদ জুমা মসজিদের জরুরি উন্নয়নমূলক কাজের বিষয়ে এক বিশেষ পরামর্শ সভা অনুষ্ঠিত হবে। এলাকার সকল মুসল্লি ও যুবসংঘের সদস্যদের যথাসময়ে উপস্থিত থাকার জন্য বিশেষভাবে অনুরোধ করা যাচ্ছে।
            </p>
        </section>

        <!-- ==================== ৩. বাৎসরিক ওয়াজ মাহফিল কার্ড ==================== -->
        <section id="mahfil-section" class="bg-gradient-to-br from-emerald-900 via-emerald-800 to-teal-900 text-white rounded-3xl shadow-xl overflow-hidden border border-amber-400/30">
            <div class="p-6 md:p-8">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-emerald-700 pb-5">
                    <div>
                        <span class="text-amber-300 text-sm font-semibold uppercase tracking-wider">বিশেষ ধর্মীয় আয়োজন</span>
                        <h2 class="text-2xl md:text-3xl font-bold text-white mt-1">
                            বাৎসরিক বিশাল ওয়াজ ও দোয়ার মাহফিল
                        </h2>
                    </div>
                    <div class="bg-amber-400 text-emerald-950 px-5 py-3 rounded-2xl font-bold text-center shadow">
                        <div class="text-xs uppercase">মাহফিলের তারিখ</div>
                        <div class="text-lg md:text-xl">২৫ জানুয়ারি, ২০২৭ (সোমবার)</div>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mt-6">
                    <div class="bg-white/10 p-4 rounded-2xl border border-white/10">
                        <div class="text-amber-300 text-sm font-semibold">⏰ সময়</div>
                        <div class="text-lg font-medium mt-1">বাদ আসর হইতে মধ্যরাত পর্যন্ত</div>
                    </div>
                    <div class="bg-white/10 p-4 rounded-2xl border border-white/10">
                        <div class="text-amber-300 text-sm font-semibold">📍 স্থান</div>
                        <div class="text-lg font-medium mt-1">বেরাজালি জামে মসজিদ সংলগ্ন মাঠ প্রাঙ্গণ</div>
                    </div>
                    <div class="bg-white/10 p-4 rounded-2xl border border-white/10">
                        <div class="text-amber-300 text-sm font-semibold">🎙️ প্রধান অতিথি</div>
                        <div class="text-lg font-medium mt-1">আলহাজ্ব হযরত মাওলানা মুফতি আব্দুল্লাহ আল মামুন (দা.বা.)</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== ৪. বাৎসরিক আয় ও ব্যয়ের হিসাব ==================== -->
        <section id="account-section" class="bg-white rounded-3xl shadow-md p-6 md:p-8 border border-emerald-100">
            <div class="text-center mb-6">
                <h2 class="text-2xl md:text-3xl font-bold text-emerald-900">বাৎসরিক আয় ও ব্যয়ের হিসাব</h2>
                <p class="text-slate-600 mt-1">সর্বসাধারণের অবগতির জন্য মসজিদের তহবিলের স্বচ্ছ হিসাব (২০২৬ ইং)</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="bg-emerald-50 border-2 border-emerald-200 rounded-2xl p-6 text-center card-hover">
                    <div class="text-emerald-700 font-bold text-lg">মোট বাৎসরিক আয়</div>
                    <div class="text-3xl md:text-4xl font-extrabold text-emerald-800 mt-2">৳ 0,00,০০০/-</div>
                    <div class="text-xs text-emerald-600 mt-2">সকল দান ও কালেকশন বাবদ</div>
                </div>

                <div class="bg-rose-50 border-2 border-rose-200 rounded-2xl p-6 text-center card-hover">
                    <div class="text-rose-700 font-bold text-lg">মোট বাৎসরিক ব্যয়</div>
                    <div class="text-3xl md:text-4xl font-extrabold text-rose-700 mt-2">৳ 0,00,0০০/-</div>
                    <div class="text-xs text-rose-600 mt-2">মসজিদ পরিচালনা ও উন্নয়ন বাবদ</div>
                </div>

                <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-6 text-center card-hover">
                    <div class="text-amber-800 font-bold text-lg">বর্তমান অবশিষ্ট তহবিল</div>
                    <div class="text-3xl md:text-4xl font-extrabold text-amber-700 mt-2">৳ 0,00,0০০/-</div>
                    <div class="text-xs text-amber-700 mt-2">মসজিদ ফান্ডে জমা আছে</div>
                </div>
            </div>
        </section>

        <!-- ==================== ৫. মসজিদের ইমাম ও মুয়াজ্জিনের আলাদা কার্ড ==================== -->
        <section id="imam-section">
            <div class="text-center mb-6">
                <h2 class="text-2xl md:text-3xl font-bold text-emerald-900">মসজিদের সম্মানিত ইমাম ও মুয়াজ্জিন</h2>
                <p class="text-slate-600 mt-1">দৈনন্দিন নামাজ ও দ্বীনি খেদমতে নিয়োজিত দায়িত্বশীলবৃন্দ</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="bg-white rounded-2xl p-6 shadow-md border-t-4 border-emerald-700 flex items-center gap-4 card-hover">
                    <div class="w-16 h-16 rounded-full bg-emerald-100 text-emerald-800 flex items-center justify-center text-3xl shrink-0">
                        🕌
                    </div>
                    <div>
                        <span class="bg-emerald-800 text-amber-300 text-xs font-bold px-3 py-1 rounded-full">
                            পেশ ইমাম
                        </span>
                        <h3 class="text-xl font-bold text-slate-900 mt-2">হাফেজ মাওলানা মোঃ আব্দুর রহমান</h3>
                        <p class="text-sm text-slate-600">দাওরায়ে হাদিস ও হাফেজে কোরআন</p>
                        <p class="text-sm font-semibold text-emerald-700 mt-1">📞 01700-000001</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-6 shadow-md border-t-4 border-amber-500 flex items-center gap-4 card-hover">
                    <div class="w-16 h-16 rounded-full bg-amber-100 text-amber-800 flex items-center justify-center text-3xl shrink-0">
                        📢
                    </div>
                    <div>
                        <span class="bg-amber-600 text-white text-xs font-bold px-3 py-1 rounded-full">
                            মুয়াজ্জিন
                        </span>
                        <h3 class="text-xl font-bold text-slate-900 mt-2">ক্বারী মোঃ বেলাল হোসেন</h3>
                        <p class="text-sm text-slate-600">বিশুদ্ধ ক্বেরাত ও আজান প্রশিক্ষণপ্রাপ্ত</p>
                        <p class="text-sm font-semibold text-emerald-700 mt-1">📞 01700-000002</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== ৬. মসজিদ পরিচালনা কমিটি ==================== -->
        <section id="committee-section">
            <div class="text-center mb-6">
                <h2 class="text-2xl md:text-3xl font-bold text-emerald-900">মসজিদ পরিচালনা কমিটি</h2>
                <p class="text-slate-600 mt-1">পদবি ও ক্রমানুসারে সম্মানিত কমিটির সদস্যবৃন্দের তালিকা</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০১</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">খতিব</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">হযরত মাওলানা মুফতি শফিকুল ইসলাম</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000001</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০২</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">সভাপতি</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">আলহাজ্ব মোঃ আব্দুল করিম</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000002</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০৩</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">সহ-সভাপতি</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">মোঃ জয়নাল আবেদীন</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000003</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০৪</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">সহ-সভাপতি</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">হাজী মোঃ সিরাজুল ইসলাম</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000004</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০৫</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">সাধারণ সম্পাদক</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">মোঃ মাহবুবুর রহমান</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000005</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০৬</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">যুগ্ম সাধারণ সম্পাদক</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">মোঃ সাইফুল ইসলাম</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000006</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০৭</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">কোষাধ্যক্ষ</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">মোঃ রফিকুল ইসলাম</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000007</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০৮</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">সাংগঠনিক সম্পাদক</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">মোঃ কামরুল হাসান</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000008</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">০৯</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">প্রচার সম্পাদক</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">মোঃ মজনু মিয়া</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000009</p>
                    </div>
                </div>

                <div class="bg-white rounded-2xl p-5 shadow-sm border border-emerald-100 card-hover flex items-start gap-4">
                    <div class="w-11 h-11 rounded-xl bg-emerald-900 text-amber-300 font-bold flex items-center justify-center text-lg shrink-0">১০</div>
                    <div>
                        <div class="text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-2.5 py-0.5 rounded-md border border-emerald-200">কার্যকরী সদস্য</div>
                        <h3 class="text-lg font-bold text-slate-900 mt-1">মোঃ নুরুল আমিন</h3>
                        <p class="text-sm text-slate-500 mt-0.5">📞 01711-000010</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== ৭. বেরাজালি যুবসংঘ ==================== -->
        <section id="jubosongho-section" class="bg-white rounded-3xl shadow-lg p-6 md:p-8 border-t-8 border-emerald-700">
            <div class="text-center max-w-2xl mx-auto mb-8">
                <span class="bg-emerald-100 text-emerald-800 text-sm font-bold px-4 py-1 rounded-full">
                    সামাজিক ও মানবিক সংগঠন
                </span>
                <h2 class="text-3xl md:text-4xl font-bold text-emerald-900 mt-3">বেরাজালি যুবসংঘ</h2>
                <p class="text-slate-600 mt-2">
                    মসজিদের উন্নয়ন, বাৎসরিক ওয়াজ মাহফিল পরিচালনা এবং গ্রামের সামাজিক কল্যাণে নিয়োজিত সদস্যবৃন্দের তালিকা
                </p>

                <div class="mt-5">
                    <input type="text" id="member-search" onkeyup="filterMembers()"
                        placeholder="🔍 সদস্যের নাম বা ক্রমিক নম্বর লিখে খুঁজুন..."
                        class="w-full px-5 py-3 rounded-2xl border-2 border-emerald-200 focus:border-emerald-600 focus:outline-none text-base shadow-sm">
                </div>
            </div>

            <div id="member-list" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3.5">
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০১</span><span class="font-semibold text-slate-800">মোঃ মজনু মিয়া</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০২</span><span class="font-semibold text-slate-800">মোঃ রাসেল আহমেদ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০৩</span><span class="font-semibold text-slate-800">মোঃ তানভীর হাসান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০৪</span><span class="font-semibold text-slate-800">মোঃ সাকিব আল হাসান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০৫</span><span class="font-semibold text-slate-800">মোঃ ফাহিম ফয়সাল</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০৬</span><span class="font-semibold text-slate-800">মোঃ নাইমুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০৭</span><span class="font-semibold text-slate-800">মোঃ আরিফুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০৮</span><span class="font-semibold text-slate-800">মোঃ মেহেদী হাসান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">০৯</span><span class="font-semibold text-slate-800">মোঃ শাকিল আহমেদ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১০</span><span class="font-semibold text-slate-800">মোঃ জাহিদুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১১</span><span class="font-semibold text-slate-800">মোঃ ইমরান হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১২</span><span class="font-semibold text-slate-800">মোঃ নাজমুল হুদা</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১৩</span><span class="font-semibold text-slate-800">মোঃ তারিকুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১৪</span><span class="font-semibold text-slate-800">মোঃ রাকিবুল হাসান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১৫</span><span class="font-semibold text-slate-800">মোঃ সোহেল রানা</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১৬</span><span class="font-semibold text-slate-800">মোঃ সুমন মিয়া</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১৭</span><span class="font-semibold text-slate-800">মোঃ মামুনুর রশিদ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১৮</span><span class="font-semibold text-slate-800">মোঃ আল-আমিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১৯</span><span class="font-semibold text-slate-800">মোঃ সাব্বির হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২০</span><span class="font-semibold text-slate-800">মোঃ রিয়াদ হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২১</span><span class="font-semibold text-slate-800">মোঃ আশরাফুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২২</span><span class="font-semibold text-slate-800">মোঃ মনিরুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২৩</span><span class="font-semibold text-slate-800">মোঃ শাহীন আলম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২৪</span><span class="font-semibold text-slate-800">মোঃ হাবিবুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২৫</span><span class="font-semibold text-slate-800">মোঃ মোস্তাফিজুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২৬</span><span class="font-semibold text-slate-800">মোঃ সাইদুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২৭</span><span class="font-semibold text-slate-800">মোঃ আতিকুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২৮</span><span class="font-semibold text-slate-800">মোঃ মাহমুদুল হাসান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">২৯</span><span class="font-semibold text-slate-800">মোঃ জহিরুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩০</span><span class="font-semibold text-slate-800">মোঃ আনোয়ার হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩১</span><span class="font-semibold text-slate-800">মোঃ দেলোয়ার হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩২</span><span class="font-semibold text-slate-800">মোঃ মোশাররফ হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩৩</span><span class="font-semibold text-slate-800">মোঃ ইকবাল হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩৪</span><span class="font-semibold text-slate-800">মোঃ আমিরুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩৫</span><span class="font-semibold text-slate-800">মোঃ শরিফুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩৬</span><span class="font-semibold text-slate-800">মোঃ বাবুল মিয়া</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩৭</span><span class="font-semibold text-slate-800">মোঃ লিটন মিয়া</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩৮</span><span class="font-semibold text-slate-800">মোঃ স্বপন মিয়া</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৩৯</span><span class="font-semibold text-slate-800">মোঃ খোকন মিয়া</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪০</span><span class="font-semibold text-slate-800">মোঃ রতন মিয়া</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪১</span><span class="font-semibold text-slate-800">মোঃ জসিম উদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪২</span><span class="font-semibold text-slate-800">মোঃ নিজাম উদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪৩</span><span class="font-semibold text-slate-800">মোঃ মহিউদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪৪</span><span class="font-semibold text-slate-800">মোঃ সালাহউদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪৫</span><span class="font-semibold text-slate-800">মোঃ আলাউদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪৬</span><span class="font-semibold text-slate-800">মোঃ বোরহান উদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪৭</span><span class="font-semibold text-slate-800">মোঃ গিয়াস উদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪৮</span><span class="font-semibold text-slate-800">মোঃ নাসির উদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৪৯</span><span class="font-semibold text-slate-800">মোঃ ফরিদ উদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫০</span><span class="font-semibold text-slate-800">মোঃ কফিল উদ্দিন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫১</span><span class="font-semibold text-slate-800">মোঃ আবুল কালাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫২</span><span class="font-semibold text-slate-800">মোঃ আবুল বাশার</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫৩</span><span class="font-semibold text-slate-800">মোঃ আবুল হাসেম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫৪</span><span class="font-semibold text-slate-800">মোঃ আব্দুল কাদের</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫৫</span><span class="font-semibold text-slate-800">মোঃ আব্দুল হালিম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫৬</span><span class="font-semibold text-slate-800">মোঃ আব্দুল লতিফ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫৭</span><span class="font-semibold text-slate-800">মোঃ আব্দুল মজিদ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫৮</span><span class="font-semibold text-slate-800">মোঃ আব্দুল হামিদ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৫৯</span><span class="font-semibold text-slate-800">মোঃ আব্দুল গফুর</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬০</span><span class="font-semibold text-slate-800">মোঃ আব্দুল খালেক</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬১</span><span class="font-semibold text-slate-800">মোঃ আব্দুস সালাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬২</span><span class="font-semibold text-slate-800">মোঃ আব্দুস সাত্তার</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬৩</span><span class="font-semibold text-slate-800">মোঃ আব্দুর রহিম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬৪</span><span class="font-semibold text-slate-800">মোঃ আব্দুর রাজ্জাক</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬৫</span><span class="font-semibold text-slate-800">মোঃ আব্দুল মালেক</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬৬</span><span class="font-semibold text-slate-800">মোঃ ওমর ফারুক</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬৭</span><span class="font-semibold text-slate-800">মোঃ আবু বকর</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬৮</span><span class="font-semibold text-slate-800">মোঃ উসমান গনি</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৬৯</span><span class="font-semibold text-slate-800">মোঃ আলী আকবর</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭০</span><span class="font-semibold text-slate-800">মোঃ হাসান আলী</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭১</span><span class="font-semibold text-slate-800">মোঃ হোসেন আলী</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭২</span><span class="font-semibold text-slate-800">মোঃ ইউনুস আলী</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭৩</span><span class="font-semibold text-slate-800">মোঃ ইয়াকুব আলী</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭৪</span><span class="font-semibold text-slate-800">মোঃ ইসমাইল হোসেন</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭৫</span><span class="font-semibold text-slate-800">মোঃ ইব্রাহিম খলিল</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭৬</span><span class="font-semibold text-slate-800">মোঃ জুবায়ের আহমেদ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭৭</span><span class="font-semibold text-slate-800">মোঃ তাওহীদুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭৮</span><span class="font-semibold text-slate-800">মোঃ মুজাহিদুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৭৯</span><span class="font-semibold text-slate-800">মোঃ শহিদুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮০</span><span class="font-semibold text-slate-800">মোঃ আমিনুল ইসলাম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮১</span><span class="font-semibold text-slate-800">মোঃ মিজানুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮২</span><span class="font-semibold text-slate-800">মোঃ লুৎফর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮৩</span><span class="font-semibold text-slate-800">মোঃ হাফিজুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮৪</span><span class="font-semibold text-slate-800">মোঃ আজিজুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮৫</span><span class="font-semibold text-slate-800">মোঃ বজলুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮৬</span><span class="font-semibold text-slate-800">মোঃ শামসুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮৭</span><span class="font-semibold text-slate-800">মোঃ খলিলুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮৮</span><span class="font-semibold text-slate-800">মোঃ অলিউর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৮৯</span><span class="font-semibold text-slate-800">মোঃ জিল্লুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯০</span><span class="font-semibold text-slate-800">মোঃ ফজলুর রহমান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯১</span><span class="font-semibold text-slate-800">মোঃ তৌহিদুল আলম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯২</span><span class="font-semibold text-slate-800">মোঃ নূরে আলম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯৩</span><span class="font-semibold text-slate-800">মোঃ খোরশেদ আলম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯৪</span><span class="font-semibold text-slate-800">মোঃ জাহাঙ্গীর আলম</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯৫</span><span class="font-semibold text-slate-800">মোঃ শাহজালাল</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯৬</span><span class="font-semibold text-slate-800">মোঃ শাহপরান</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯৭</span><span class="font-semibold text-slate-800">মোঃ কাউসার আহমেদ</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯৮</span><span class="font-semibold text-slate-800">মোঃ মাসুদ রানা</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">৯৯</span><span class="font-semibold text-slate-800">মোঃ জুয়েল রানা</span></div>
                <div class="member-card flex items-center gap-3 bg-emerald-50/70 border border-emerald-200 p-3 rounded-xl"><span class="w-9 h-9 rounded-lg bg-emerald-800 text-white font-bold text-sm flex items-center justify-center shrink-0">১০০</span><span class="font-semibold text-slate-800">মোঃ রুবেল মিয়া</span></div>
            </div>
        </section>

    </main>

    <!-- ==================== ৮. ডেভেলপার পরিচিতি (Footer) ==================== -->
    <footer class="bg-emerald-950 text-emerald-100 mt-16 border-t-4 border-amber-500">
        <div class="max-w-6xl mx-auto px-4 py-8 text-center">
            <h3 class="text-xl font-bold text-white">বেরাজালি জামে মসজিদ ও বেরাজালি যুবসংঘ</h3>
            <p class="text-sm text-emerald-300 mt-1">সর্বস্বত্ব সংরক্ষিত &copy; ২০২৬</p>

            <div class="mt-6 inline-block bg-emerald-900/90 border border-emerald-700 px-6 py-4 rounded-2xl">
                <div class="text-xs text-amber-400 uppercase tracking-wider font-semibold">ওয়েবসাইট নির্মাতা ও ডেভেলপার</div>
                <div class="text-lg font-bold text-white mt-1">মোঃ মজনু মিয়া (MD. MOJNU MIAH)</div>
                <div class="text-sm text-emerald-200">বেরাজালি যুবসংঘ ও সমাজসেবায় নিবেদিত</div>
            </div>
        </div>
    </footer>

    <script>
        function goToSection(sectionId) {
            const target = document.getElementById(sectionId);
            if (!target) return;

            target.scrollIntoView({ behavior: 'smooth', block: 'start' });

            document.querySelectorAll('section').forEach(sec => {
                sec.classList.remove('section-highlight');
            });

            target.classList.add('section-highlight');
            setTimeout(() => {
                target.classList.remove('section-highlight');
            }, 1400);
        }

        function filterMembers() {
            const input = document.getElementById('member-search').value.toLowerCase();
            const cards = document.querySelectorAll('.member-card');
            cards.forEach(card => {
                const text = card.innerText.toLowerCase();
                card.style.display = text.includes(input) ? 'flex' : 'none';
            });
        }
    </script>
</body>
</html>
