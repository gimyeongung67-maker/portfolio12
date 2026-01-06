<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>김영웅 | Social Commerce MD Portfolio</title>
    <meta name="description" content="소셜커머스 MD 포트폴리오 — 광고 성과 및 퍼널 데이터 기반 성장 사례" />

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Pretendard:wght@300;400;600;700&display=swap');
        
        html { 
            scroll-behavior: smooth; 
            font-family: 'Pretendard', sans-serif;
        }

        body {
            background-color: #ffffff;
            color: #1c1917; /* stone-900 */
        }

        /* Chart Container Styling */
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 500px;
        }

        .card {
            background: #ffffff;
            border: 1px solid #e7e5e4; /* stone-200 */
            border-radius: 1.25rem;
            box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.02);
            transition: all 0.2s ease-in-out;
        }

        .card:hover {
            border-color: #d6d3d1;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05);
        }

        .metric-value {
            background: #f8f8f7;
            border-radius: 1rem;
            padding: 1.5rem;
        }

        /* Custom Funnel (Inverted Pyramid) Styling - Fixed Clipping */
        .funnel-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
            width: 100%;
            max-width: 550px;
            margin: 0 auto;
        }

        .funnel-step {
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: white;
            font-weight: 700;
            transition: transform 0.2s;
            cursor: default;
            font-size: 0.95rem;
        }

        .funnel-step:hover {
            transform: scale(1.02);
        }

        /* 각 단계별 패딩을 조절하여 텍스트 잘림 방지 */
        .step-1 { width: 100%; height: 60px; background-color: #1c1917; clip-path: polygon(0 0, 100% 0, 95% 100%, 5% 100%); padding: 0 3rem; }
        .step-2 { width: 92%; height: 60px; background-color: #44403c; clip-path: polygon(4% 0, 96% 0, 91% 100%, 9% 100%); padding: 0 3.5rem; }
        .step-3 { width: 84%; height: 60px; background-color: #78716c; clip-path: polygon(8% 0, 92% 0, 87% 100%, 13% 100%); padding: 0 4rem; font-size: 0.9rem; }
        .step-4 { width: 76%; height: 60px; background-color: #10b981; clip-path: polygon(12% 0, 88% 0, 83% 100%, 17% 100%); padding: 0 4.5rem; font-size: 0.85rem; }

        .active-btn {
            background-color: #1c1917 !important;
            color: #ffffff !important;
        }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>

<body class="no-scrollbar">

    <!-- NAVIGATION -->
    <header class="sticky top-0 z-50 border-b border-stone-100 bg-white/90 backdrop-blur-md">
        <div class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
            <a href="#top" class="flex items-center gap-3">
                <span class="inline-flex h-10 w-10 items-center justify-center rounded-xl bg-stone-900 text-sm font-bold text-white shadow-sm">HW</span>
                <div class="leading-tight">
                    <div class="text-sm font-bold">김영웅 | MD</div>
                    <div class="text-[10px] text-stone-400 uppercase tracking-widest font-semibold">Social Commerce Specialist</div>
                </div>
            </a>

            <nav class="hidden gap-10 text-xs font-bold text-stone-400 md:flex uppercase tracking-widest">
                <a class="hover:text-stone-900 transition-colors" href="#metrics">Metrics</a>
                <a class="hover:text-stone-900 transition-colors" href="#performance">Analysis</a>
                <a class="hover:text-stone-900 transition-colors" href="#cases">Cases</a>
                <a class="hover:text-stone-900 transition-colors" href="#skills">Skills</a>
            </nav>

            <div class="hidden sm:block text-right">
                <p class="text-[11px] font-bold text-stone-900">rladuddnd143@naver.com</p>
                <p class="text-[10px] text-stone-400">Gimpo, Gyeonggi-do</p>
            </div>
        </div>
    </header>

    <!-- HERO SECTION -->
    <section id="top" class="mx-auto max-w-6xl px-6 pt-16 pb-12">
        <div class="flex flex-col md:flex-row justify-between items-start md:items-end mb-16 gap-6 border-b border-stone-100 pb-10">
            <div>
                <span class="text-xs font-bold text-emerald-600 mb-2 block tracking-widest uppercase">Available for New Challenges</span>
                <h1 class="text-6xl font-black tracking-tighter text-stone-900 mb-4">김영웅</h1>
                <div class="flex flex-wrap gap-6 text-sm font-semibold text-stone-500">
                    <span class="flex items-center gap-2">🎂 1997.07.03</span>
                    <span class="flex items-center gap-2">📍 경기도 김포시 통진읍</span>
                    <span class="flex items-center gap-2">✉️ rladuddnd143@naver.com</span>
                </div>
            </div>
            <div class="flex gap-3">
                <span class="px-4 py-2 rounded-xl border border-stone-200 bg-stone-50 text-[12px] font-bold text-stone-800">소셜커머스 MD</span>
                <span class="px-4 py-2 rounded-xl border border-stone-200 bg-stone-50 text-[12px] font-bold text-stone-800">퍼포먼스 마케팅</span>
            </div>
        </div>

        <div class="grid gap-16 md:grid-cols-12 md:items-center">
            <div class="md:col-span-7">
                <h2 class="text-5xl font-bold tracking-tight md:text-6xl leading-[1.1] text-stone-900">
                    데이터 분석으로 <span class="text-stone-300">맥락</span>을 읽고,<br />
                    실행력으로 <span class="text-stone-300">매출</span>을 만듭니다.
                </h2>

                <p class="mt-8 text-stone-500 text-lg leading-relaxed max-w-2xl font-medium">
                    소셜커머스 채널을 중심으로 상품 기획부터 성과 최적화까지 통합 운영을 담당해왔습니다. 
                    지표의 이면을 파악하여 고객 니즈를 정의하고, 설득력 있는 콘텐츠와 정교한 광고 운영으로 비즈니스 성장을 주도합니다.
                </p>

                <div class="mt-12 flex flex-wrap gap-4">
                    <a href="#performance" class="rounded-2xl bg-stone-900 px-8 py-4 text-sm font-bold text-white hover:bg-stone-800 transition-all shadow-lg shadow-stone-200">
                        성과 데이터 확인
                    </a>
                    <a href="#cases" class="rounded-2xl border border-stone-200 bg-white px-8 py-4 text-sm font-bold text-stone-700 hover:bg-stone-50 transition-all">
                        운영 사례 분석
                    </a>
                </div>
            </div>

            <!-- Dashboard Card -->
            <div class="md:col-span-5">
                <div class="card p-10 border-stone-200">
                    <div class="text-[11px] font-bold text-stone-400 uppercase tracking-widest mb-8 border-b border-stone-100 pb-4">Key Performance Index 2025</div>
                    <div class="space-y-6">
                        <div class="metric-value">
                            <div class="text-[11px] text-stone-500 font-bold uppercase mb-1">Annual Gross Revenue</div>
                            <div class="text-4xl font-black text-stone-900">10.25억 <span class="text-lg font-normal text-stone-400">원</span></div>
                        </div>

                        <div class="grid grid-cols-2 gap-4">
                            <div class="metric-value">
                                <div class="text-[11px] text-stone-500 font-bold uppercase mb-1">Total Orders</div>
                                <div class="text-2xl font-bold text-stone-800">1.34만 <span class="text-xs font-normal">건</span></div>
                            </div>
                            <div class="metric-value">
                                <div class="text-[11px] text-stone-500 font-bold uppercase mb-1">Conversion Rate</div>
                                <div class="text-2xl font-bold text-emerald-600">2.01%</div>
                            </div>
                        </div>

                        <div class="metric-value border border-emerald-100 bg-emerald-50/40">
                            <div class="flex items-center justify-between">
                                <div>
                                    <div class="text-[11px] text-emerald-700 font-bold uppercase mb-1">Avg. ROAS</div>
                                    <div class="text-3xl font-black text-emerald-800">587.6%</div>
                                </div>
                                <div class="text-right">
                                    <div class="text-[11px] text-emerald-700 font-bold uppercase mb-1">ACOS</div>
                                    <div class="text-2xl font-bold text-emerald-700">17.0%</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- METRICS SECTION (Funnel) -->
    <section id="metrics" class="mx-auto max-w-6xl px-6 py-24">
        <div class="mb-16 text-center">
            <h2 class="text-4xl font-extrabold text-stone-900 mb-4">연간 퍼널 분석</h2>
            <p class="text-stone-500 font-medium italic">"단순 노출이 아닌, 구매 의사가 높은 트래픽을 선별하여 효율을 극대화했습니다."</p>
        </div>

        <div class="grid gap-12 lg:grid-cols-2 items-center">
            <!-- Inverted Pyramid Funnel -->
            <div class="flex flex-col items-center">
                <div class="funnel-container">
                    <div class="funnel-step step-1">
                        <span>방문자 (UV)</span>
                        <span>41.33만</span>
                    </div>
                    <div class="funnel-step step-2">
                        <span>상품 조회 (PV)</span>
                        <span>66.78만</span>
                    </div>
                    <div class="funnel-step step-3">
                        <span>장바구니 담기</span>
                        <span>4.71만</span>
                    </div>
                    <div class="funnel-step step-4">
                        <span>결제 완료</span>
                        <span>1.34만</span>
                    </div>
                </div>
                <div class="mt-12 grid grid-cols-3 gap-8 text-center w-full">
                    <div>
                        <div class="text-xs font-bold text-stone-400 mb-1 uppercase">조회 전환율</div>
                        <div class="text-xl font-bold text-stone-800">161.5%</div>
                    </div>
                    <div>
                        <div class="text-xs font-bold text-stone-400 mb-1 uppercase">장바구니 전환</div>
                        <div class="text-xl font-bold text-stone-800">7.05%</div>
                    </div>
                    <div>
                        <div class="text-xs font-bold text-emerald-600 mb-1 uppercase">최종 구매전환</div>
                        <div class="text-xl font-bold text-emerald-600 underline underline-offset-4">2.01%</div>
                    </div>
                </div>
            </div>

            <div class="card p-10">
                <div class="text-sm font-bold mb-10 text-stone-800 border-b border-stone-100 pb-4 flex justify-between items-center">
                    <span>유입 경로 및 비중 (판매량 기준)</span>
                    <span class="text-[10px] text-stone-400">Total Units: 1.39M</span>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mb-10">
                    <div class="text-center">
                        <div class="text-[10px] text-stone-400 font-bold mb-2 uppercase">광고 유입</div>
                        <div class="text-2xl font-black text-stone-900">45.0%</div>
                        <div class="text-[10px] text-stone-500 mt-1">7.31K Units</div>
                    </div>
                    <div class="text-center border-x border-stone-100">
                        <div class="text-[10px] text-stone-400 font-bold mb-2 uppercase">자연 검색</div>
                        <div class="text-2xl font-black text-stone-800">25.8%</div>
                        <div class="text-[10px] text-stone-500 mt-1">4.18K Units</div>
                    </div>
                    <div class="text-center">
                        <div class="text-[10px] text-stone-400 font-bold mb-2 uppercase">기타 채널</div>
                        <div class="text-2xl font-black text-stone-700">14.6%</div>
                        <div class="text-[10px] text-stone-500 mt-1">2.37K Units</div>
                    </div>
                </div>
                <div class="chart-container" style="height: 180px;">
                    <canvas id="trafficDonut"></canvas>
                </div>
            </div>
        </div>
    </section>

    <!-- PERFORMANCE SECTION -->
    <section id="performance" class="mx-auto max-w-6xl px-6 py-24 bg-stone-50 rounded-[3rem]">
        <div class="flex flex-col gap-8 md:flex-row md:items-end md:justify-between mb-16">
            <div class="max-w-xl">
                <h2 class="text-4xl font-extrabold text-stone-900 mb-4 tracking-tight">월별 광고 성과 분석</h2>
                <p class="text-stone-500 font-medium leading-relaxed">
                    단순 ROAS 수치가 아닌, 시장 트래픽 변화에 따른 유연한 광고비 집행과 효율 관리에 집중했습니다. 
                    특히 하반기 효율 반등 전략은 데이터 가설 검증의 핵심 성과입니다.
                </p>
            </div>

            <div class="flex gap-2 p-1.5 bg-stone-200 rounded-2xl shadow-inner">
                <button id="btnSales" class="active-btn rounded-xl px-6 py-3 text-xs font-bold transition-all shadow-sm">
                    Sales & Efficiency
                </button>
                <button id="btnTraffic" class="rounded-xl px-6 py-3 text-xs font-bold text-stone-600 hover:bg-stone-100 transition-all">
                    Funnel Volume
                </button>
            </div>
        </div>

        <div class="grid gap-10 md:grid-cols-12 mb-12">
            <div class="md:col-span-8 card p-10 bg-white">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-6 mb-10">
                    <div>
                        <h4 class="text-xl font-bold text-stone-900" id="chartTitle">월별 매출 및 광고 효율 시각화</h4>
                        <p class="mt-1 text-xs text-stone-400 font-medium">Monthly Trend Analysis (Feb - Oct 2025)</p>
                    </div>
                    <div class="bg-stone-50 px-4 py-2 rounded-lg border border-stone-100">
                        <span class="text-[10px] text-stone-400 font-bold uppercase block">Total Spend</span>
                        <span class="text-lg font-bold text-stone-900">87,066,575원</span>
                    </div>
                </div>

                <div class="chart-container">
                    <canvas id="mainChart"></canvas>
                </div>
            </div>

            <div class="md:col-span-4 flex flex-col gap-6">
                <div class="card p-10 bg-white flex-grow border-stone-200">
                    <div class="text-xs font-black text-stone-300 uppercase tracking-widest mb-10 border-b border-stone-100 pb-4">Monthly Insights</div>
                    <div class="space-y-10">
                        <div class="group">
                            <div class="flex items-center gap-3 mb-3">
                                <span class="h-2.5 w-2.5 rounded-full bg-stone-300 group-hover:bg-stone-900 transition-colors"></span>
                                <span class="text-sm font-black text-stone-800">5~7월: 효율 정비 구간</span>
                            </div>
                            <p class="text-[13px] text-stone-500 leading-relaxed font-medium">
                                ROAS 410%대 하락 지점. 트래픽 품질 재정비를 위해 비효율 키워드를 과감히 정리하고 상세 페이지의 소구점을 데이터 기반으로 수정 보강했습니다.
                            </p>
                        </div>
                        <div class="group">
                            <div class="flex items-center gap-3 mb-3">
                                <span class="h-2.5 w-2.5 rounded-full bg-emerald-500"></span>
                                <span class="text-sm font-black text-emerald-700">8~10월: 전략적 반등 성공</span>
                            </div>
                            <p class="text-[13px] text-stone-500 leading-relaxed font-medium">
                                구조 정비 후 ROAS 700% 이상으로 반등. 예산 투입 효율이 극대화된 시점으로, 동일 광고비 대비 전환 매출 규모를 약 1.8배 확장했습니다.
                            </p>
                        </div>
                    </div>
                </div>
                
                <div class="card p-10 bg-stone-900 border-none shadow-xl">
                    <div class="text-[10px] font-bold text-stone-500 uppercase mb-6">Performance Average</div>
                    <div class="grid grid-cols-2 gap-6">
                        <div class="text-center">
                            <div class="text-[11px] text-stone-400 font-bold mb-2 uppercase">AVG CTR</div>
                            <div class="text-3xl font-black text-white">0.21%</div>
                        </div>
                        <div class="text-center border-l border-stone-800">
                            <div class="text-[11px] text-stone-400 font-bold mb-2 uppercase">AD CVR</div>
                            <div class="text-3xl font-black text-emerald-400">2.11%</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Detailed Table -->
        <div class="card p-10 overflow-hidden bg-white">
            <div class="text-sm font-bold mb-8 text-stone-800">광고 운영 마스터 리포트 (2025.02 - 10)</div>
            <div class="overflow-x-auto no-scrollbar">
                <table class="w-full text-left text-[12px]">
                    <thead class="bg-stone-50">
                        <tr class="text-stone-500 font-bold border-y border-stone-100">
                            <th class="py-5 px-6 uppercase tracking-tight">Month</th>
                            <th class="py-5 px-6 text-right">Impressions</th>
                            <th class="py-5 px-6 text-right">Clicks</th>
                            <th class="py-5 px-6 text-right font-semibold text-stone-900">Conv.</th>
                            <th class="py-5 px-6 text-right font-bold text-emerald-600">ROAS (%)</th>
                            <th class="py-5 px-6 text-right">Ad Revenue</th>
                            <th class="py-5 px-6 text-right text-stone-300">Spend</th>
                        </tr>
                    </thead>
                    <tbody id="monthlyTable" class="text-stone-700 font-medium">
                        <!-- JS Injection -->
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- CASE STUDIES -->
    <section id="cases" class="mx-auto max-w-6xl px-6 py-28">
        <div class="mb-16 border-l-8 border-stone-900 pl-8">
            <h2 class="text-5xl font-black text-stone-900 tracking-tighter">SUCCESS CASES</h2>
            <p class="mt-4 text-stone-500 text-lg font-medium">지표 분석과 창의적 실행으로 도출한 문제 해결 사례입니다.</p>
        </div>

        <div class="grid gap-10 md:grid-cols-2">
            <article class="card p-12 flex flex-col bg-stone-50 border-none">
                <div class="flex items-center justify-between mb-10">
                    <span class="px-4 py-1.5 rounded-full bg-stone-900 text-[11px] font-bold text-white uppercase tracking-widest">Efficiency</span>
                    <span class="text-[11px] text-stone-300 font-bold">INSIGHT 01</span>
                </div>
                <h3 class="text-2xl font-black mb-8 text-stone-900 leading-snug">실질 마진 기준의<br>수익 구조 재정비</h3>
                <div class="space-y-6 mb-12 flex-grow">
                    <div>
                        <span class="text-[11px] font-black text-stone-300 uppercase block mb-2">The Problem</span>
                        <p class="text-sm text-stone-600 leading-relaxed font-medium">매출 규모는 확대되고 있으나 채널 수수료 및 간접 비용 상승으로 인해 실질 영업 이익 개선이 정체된 상황</p>
                    </div>
                    <div>
                        <span class="text-[11px] font-black text-stone-300 uppercase block mb-2">The Solution</span>
                        <p class="text-sm text-stone-600 leading-relaxed font-medium">물류비, 수수료, 광고비를 전수 반영한 통합 손익 대시보드를 구축하여 상품별 실제 기여 이익 중심의 운영 판단 체계 확립</p>
                    </div>
                </div>
                <div class="pt-8 border-t border-stone-200 flex items-center justify-between">
                    <div>
                        <div class="text-[11px] font-bold text-emerald-600 uppercase mb-1">Impact</div>
                        <div class="text-3xl font-black text-emerald-700">순이익 15% 개선</div>
                    </div>
                    <div class="text-right text-[11px] text-stone-400 font-medium">
                        이익 공헌도 기반<br>SKU 선택과 집중
                    </div>
                </div>
            </article>

            <article class="card p-12 flex flex-col bg-white border-stone-100">
                <div class="flex items-center justify-between mb-10">
                    <span class="px-4 py-1.5 rounded-full bg-emerald-600 text-[11px] font-bold text-white uppercase tracking-widest">Growth</span>
                    <span class="text-[11px] text-stone-300 font-bold">INSIGHT 02</span>
                </div>
                <h3 class="text-2xl font-black mb-8 text-stone-900 leading-snug">콘텐츠 최적화를 통한<br>외부 유입 채널 확장</h3>
                <div class="space-y-6 mb-12 flex-grow">
                    <div>
                        <span class="text-[11px] font-black text-stone-300 uppercase block mb-2">The Strategy</span>
                        <p class="text-sm text-stone-600 leading-relaxed font-medium">Photoshop을 활용한 정교한 비주얼 보정과 CapCut 기반의 USP(Unique Sales Point) 소구 숏폼 영상 기획 제작</p>
                    </div>
                    <div>
                        <span class="text-[11px] font-black text-stone-300 uppercase block mb-2">The Execution</span>
                        <p class="text-sm text-stone-600 leading-relaxed font-medium">단순 광고 상품을 넘어 고객 반응 데이터를 실시간으로 반영한 콘텐츠를 배포하여 브랜드에 대한 직접 검색량 유도</p>
                    </div>
                </div>
                <div class="pt-8 border-t border-stone-200 flex items-center justify-between">
                    <div>
                        <div class="text-[10px] font-bold text-stone-900 uppercase mb-1">Performance</div>
                        <div class="text-3xl font-black text-stone-900">자연 유입 35% 증대</div>
                    </div>
                    <div class="text-right text-[11px] text-stone-400 font-medium">
                        플랫폼 광고 의존도<br>리스크 분산 성공
                    </div>
                </div>
            </article>
        </div>
    </section>

    <!-- SKILLS SECTION -->
    <section id="skills" class="mx-auto max-w-6xl px-6 py-24 bg-stone-900 rounded-[4rem] mb-28 shadow-2xl">
        <div class="text-center mb-20">
            <h2 class="text-4xl font-black text-white mb-6 tracking-tight uppercase">Core Competencies</h2>
            <p class="text-stone-400 font-medium">데이터 분석을 바탕으로 기획부터 제작까지 직접 실행 가능한 실무 역량입니다.</p>
        </div>
        
        <div class="grid gap-12 md:grid-cols-3 px-6">
            <div class="group">
                <div class="text-emerald-500 font-black text-[11px] uppercase mb-6 tracking-[0.2em]">01. Performance</div>
                <h4 class="text-2xl font-bold text-white mb-6 group-hover:translate-x-2 transition-transform">광고 성과 관리</h4>
                <ul class="space-y-4 text-sm text-stone-400 font-medium">
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> 캠페인 구조 설계 및 키워드 최적화</li>
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> ROAS 500% 이상 안정적 운영 지수 관리</li>
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> 광고 매체비 비중 컨트롤을 통한 수익 관리</li>
                </ul>
            </div>
            <div class="group border-x border-stone-800 px-8">
                <div class="text-stone-400 font-black text-[11px] uppercase mb-6 tracking-[0.2em]">02. Analytics</div>
                <h4 class="text-2xl font-bold text-white mb-6 group-hover:translate-x-2 transition-transform">데이터 모델링</h4>
                <ul class="space-y-4 text-sm text-stone-400 font-medium">
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> Excel 기반 마진 분석/자동화 툴 구축</li>
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> 퍼널별 이탈 구간 분석 및 개선 가설 도출</li>
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> 실적 트래킹용 통합 대시보드 관리</li>
                </ul>
            </div>
            <div class="group">
                <div class="text-stone-400 font-black text-[11px] uppercase mb-6 tracking-[0.2em]">03. Creative</div>
                <h4 class="text-2xl font-bold text-white mb-6 group-hover:translate-x-2 transition-transform">콘텐츠 기획 제작</h4>
                <ul class="space-y-4 text-sm text-stone-400 font-medium">
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> Photoshop 활용 고감도 비주얼 제작</li>
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> CapCut 기반 숏폼 영상 기획 및 편집</li>
                    <li class="flex gap-3 items-start"><span class="text-stone-600">/</span> 타겟 반응 데이터를 반영한 소구점 반영</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="mx-auto max-w-6xl px-6 py-28 text-center border-t border-stone-100">
        <h2 class="text-5xl font-black text-stone-900 mb-10 tracking-tighter">실질적인 성과를 내는 파트너가 되겠습니다.</h2>
        <div class="flex flex-col items-center gap-8">
            <a href="mailto:rladuddnd143@naver.com" class="text-3xl font-black text-stone-900 border-b-4 border-stone-900 pb-2 hover:text-emerald-600 hover:border-emerald-600 transition-all">
                rladuddnd143@naver.com
            </a>
            <p class="text-stone-400 font-bold tracking-widest text-sm">김영웅 | 1997.07.03 | 경기도 김포시 통진읍</p>
        </div>
    </section>

    <footer class="border-t border-stone-50 py-16 bg-stone-50/50">
        <div class="mx-auto max-w-6xl px-6 flex flex-col md:flex-row justify-between items-center text-stone-300 text-[11px] font-bold uppercase tracking-[0.3em]">
            <div>© <span id="year"></span> Social Commerce MD | Kim Young Woong</div>
            <div class="mt-6 md:mt-0">Objective Data Based Portfolio</div>
        </div>
    </footer>

    <script>
        const monthly = [
            { m:"2025-02", imp:23901748, clk:35560, conv:694, roas:658.36, total: 93789740, ad:60650640, spend: 9212335 },
            { m:"2025-03", imp:14145216, clk:29308, conv:630, roas:665.33, total:102020960, ad:54672130, spend: 8217292 },
            { m:"2025-04", imp:12259082, clk:26523, conv:738, roas:526.20, total:113827110, ad:57294580, spend:10888281 },
            { m:"2025-05", imp:11362407, clk:23101, conv:563, roas:432.98, total:146819670, ad:41467180, spend: 9577192 },
            { m:"2025-06", imp:14359805, clk:27821, conv:653, roas:438.23, total: 84086310, ad:46819900, spend:10683819 },
            { m:"2025-07", imp:13585304, clk:24662, conv:532, roas:416.97, total: 80796830, ad:34400540, spend: 8250172 },
            { m:"2025-08", imp:22813761, clk:35815, conv:838, roas:690.35, total: 94741530, ad:69040470, spend:10000759 },
            { m:"2025-09", imp:21466321, clk:52843, conv:948, roas:737.00, total:107751860, ad:72182190, spend: 9794082 },
            { m:"2025-10", imp:13098304, clk:50624, conv:851, roas:718.65, total:118088890, ad:75046490, spend:10442643 },
        ];

        const trafficTop3 = [
            { label: "광고 유입", pct: 45.0 },
            { label: "자연 검색", pct: 25.8 },
            { label: "기타 유입", pct: 14.6 }
        ];

        const tbody = document.getElementById("monthlyTable");
        monthly.forEach(r => {
            const tr = document.createElement("tr");
            tr.className = "border-b border-stone-50 hover:bg-stone-50 transition-colors group";
            tr.innerHTML = `
                <td class="py-5 px-6 font-bold text-stone-900">${r.m}</td>
                <td class="py-5 px-6 text-right text-stone-400">${r.imp.toLocaleString()}</td>
                <td class="py-5 px-6 text-right text-stone-400">${r.clk.toLocaleString()}</td>
                <td class="py-5 px-6 text-right font-bold text-stone-800">${r.conv.toLocaleString()}</td>
                <td class="py-5 px-6 text-right font-black text-emerald-600 bg-emerald-50/20">${r.roas.toFixed(2)}%</td>
                <td class="py-5 px-6 text-right font-bold text-stone-900">${r.ad.toLocaleString()}</td>
                <td class="py-5 px-6 text-right text-stone-200 group-hover:text-stone-400 transition-colors">${r.spend.toLocaleString()}</td>
            `;
            tbody.appendChild(tr);
        });

        Chart.defaults.color = '#a8a29e';
        Chart.defaults.font.family = 'Pretendard';
        Chart.defaults.font.weight = '600';

        new Chart(document.getElementById("trafficDonut"), {
            type: "doughnut",
            data: {
                labels: trafficTop3.map(x => x.label),
                datasets: [{
                    data: trafficTop3.map(x => x.pct),
                    backgroundColor: ["#1c1917", "#78716c", "#d6d3d1"],
                    borderWidth: 0,
                    hoverOffset: 15
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                cutout: '82%',
                plugins: { legend: { display: false } }
            }
        });

        const mainCtx = document.getElementById("mainChart");
        const labels = monthly.map(x => x.m);
        let mainChart;

        const configSales = () => ({
            type: "line",
            data: {
                labels,
                datasets: [
                    { label: "전체 매출", data: monthly.map(x => x.total), borderColor: "#d6d3d1", borderWidth: 2, tension: 0.4, pointRadius: 0, fill: false },
                    { label: "광고 전환 매출", data: monthly.map(x => x.ad), borderColor: "#1c1917", borderWidth: 3, tension: 0.4, pointRadius: 0, fill: false },
                    { label: "ROAS (%)", data: monthly.map(x => x.roas), borderColor: "#10b981", borderWidth: 4, tension: 0.4, yAxisID: "y1", pointRadius: 6, pointBackgroundColor: "#fff", pointBorderColor: "#10b981", pointBorderWidth: 3 },
                    { label: "광고비 지출", data: monthly.map(x => x.spend), type: "bar", backgroundColor: "#f5f5f4", borderRadius: 6, barThickness: 24 }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { position: 'top', align: 'end', labels: { boxWidth: 8, padding: 25, usePointStyle: true, font: { size: 11 } } },
                    tooltip: { backgroundColor: '#1c1917', padding: 15, titleFont: { size: 14, weight: '700' }, bodyFont: { size: 12 }, cornerRadius: 8, displayColors: false }
                },
                scales: {
                    x: { grid: { display: false }, ticks: { padding: 10 } },
                    y: { beginAtZero: true, grid: { color: "rgba(0,0,0,0.03)", drawTicks: false }, ticks: { padding: 10, callback: v => (v >= 1000000 ? (v/1000000).toFixed(0) + "M" : v) } },
                    y1: { position: "right", grid: { display: false }, ticks: { padding: 10, callback: v => v + "%" } }
                }
            }
        });

        const configTraffic = () => ({
            type: "bar",
            data: {
                labels,
                datasets: [
                    { label: "노출 수", data: monthly.map(x => x.imp), backgroundColor: "#f5f5f4", borderRadius: 6 },
                    { label: "클릭 수", data: monthly.map(x => x.clk), backgroundColor: "#d6d3d1", borderRadius: 6 },
                    { label: "판매 전환", data: monthly.map(x => x.conv), backgroundColor: "#1c1917", borderRadius: 6 }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: { legend: { position: 'top', align: 'end', labels: { boxWidth: 8, usePointStyle: true } } },
                scales: {
                    x: { grid: { display: false } },
                    y: { beginAtZero: true, grid: { color: "rgba(0,0,0,0.03)" }, ticks: { callback: v => (v >= 1000000 ? (v/1000000).toFixed(1) + "M" : v.toLocaleString()) } }
                }
            }
        });

        mainChart = new Chart(mainCtx, configSales());

        document.getElementById("btnSales").addEventListener("click", function() {
            this.classList.add('active-btn');
            document.getElementById("btnTraffic").classList.remove('active-btn');
            document.getElementById("chartTitle").textContent = "월별 매출 및 광고 효율 시각화";
            mainChart.destroy();
            mainChart = new Chart(mainCtx, configSales());
        });

        document.getElementById("btnTraffic").addEventListener("click", function() {
            this.classList.add('active-btn');
            document.getElementById("btnSales").classList.remove('active-btn');
            document.getElementById("chartTitle").textContent = "월별 퍼널 볼륨 추이";
            mainChart.destroy();
            mainChart = new Chart(mainCtx, configTraffic());
        });

        document.getElementById("year").textContent = new Date().getFullYear();
    </script>
</body>
</html>
