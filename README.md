<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calo Oman 2026 Strategy Infographic</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f7f9;
        }
        .icon-box {
            color: #10b981; /* Emerald 500 */
        }
        .quarter-card {
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.06);
            transition: transform 0.2s;
        }
        .quarter-card:hover {
            transform: translateY(-4px);
        }

        /* Custom styles for the line graph simulation */
        .chart-container {
            position: relative;
            height: 250px;
        }
        .data-point {
            position: absolute;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: #1d4ed8; /* Blue 700 */
            z-index: 10;
            transform: translate(-50%, 50%);
        }
        /* Style for the connecting line */
        .chart-line {
            stroke: #1d4ed8; /* Blue 700 */
            stroke-width: 3;
            fill: none;
        }
    </style>
</head>
<body class="p-4 sm:p-8">

    <!-- Header & Core Objectives -->
    <div class="max-w-6xl mx-auto bg-white rounded-xl shadow-2xl p-6 sm:p-10 mb-8 border-t-8 border-emerald-500">
        <h1 class="text-4xl sm:text-5xl font-extrabold text-gray-800 mb-2">Calo Oman: 2026 Strategic Plan</h1>
        <p class="text-xl text-gray-500 mb-8">Scaling for Full Market Dominance and Product Diversification</p>

        <h2 class="text-2xl font-bold text-emerald-600 mb-4 flex items-center">
            <!-- Icon: Target -->
            <svg class="w-6 h-6 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
            Core 2026 Objectives
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 text-center">
            <div class="p-4 bg-emerald-50 rounded-lg border border-emerald-200">
                <p class="text-3xl font-bold text-emerald-700">1</p>
                <p class="text-sm font-semibold text-gray-700">Eliminate Waiting List</p>
                <p class="text-xs text-gray-500">(Target: Jan 2026)</p>
            </div>
            <div class="p-4 bg-emerald-50 rounded-lg border border-emerald-200">
                <p class="text-3xl font-bold text-emerald-700">2</p>
                <p class="text-sm font-semibold text-gray-700">Product Diversification</p>
                <p class="text-xs text-gray-500">(Chef Picks, Premium, Macros)</p>
            </div>
            <div class="p-4 bg-emerald-50 rounded-lg border border-emerald-200">
                <p class="text-3xl font-bold text-emerald-700">3</p>
                <p class="text-sm font-semibold text-gray-700">Expand TAM & Reach</p>
                <p class="text-xs text-gray-500">(New Cities & B2B)</p>
            </div>
            <div class="p-4 bg-emerald-50 rounded-lg border border-emerald-200">
                <p class="text-3xl font-bold text-emerald-700">4</p>
                <p class="text-sm font-semibold text-gray-700">Operational Maturity</p>
                <p class="text-xs text-gray-500">(Scale fleet and optimise logistics)</p>
            </div>
        </div>
    </div>

    <!-- Main Content Flow (Sequential Sections) -->
    <div class="max-w-6xl mx-auto space-y-8">

        <!-- 2. Product & SKU Growth Roadmap (Full Width) -->
        <div>
            <h2 class="text-3xl font-bold text-gray-800 mb-6 flex items-center">
                <!-- Icon: Road Map -->
                <svg class="w-7 h-7 mr-3 text-indigo-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0h6"></path></svg>
                2. Product & SKU Growth Roadmap
            </h2>

            <!-- Quarterly Cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

                <!-- Q1 -->
                <div class="quarter-card p-6 bg-indigo-50 rounded-xl border-l-4 border-indigo-500">
                    <h3 class="text-2xl font-extrabold text-indigo-700 mb-3">Q1 (Jan - Mar)</h3>
                    <p class="text-lg font-semibold text-gray-700 mb-2">SKU Target: <span class="text-indigo-600">40</span></p>
                    <ul class="text-sm text-gray-600 space-y-1 list-disc pl-5">
                        <li>Eliminate Waiting List (Jan)</li>
                        <li>Launch BNPL Solution</li>
                        <li>Launch Sixth Day service (No discount)</li>
                        <li>Introduce 5 Local Dishes</li>
                        <li>Formalize QA & Inventory processes (Dec '25)</li>
                    </ul>
                </div>

                <!-- Q2 -->
                <div class="quarter-card p-6 bg-indigo-50 rounded-xl border-l-4 border-indigo-500">
                    <h3 class="text-2xl font-extrabold text-indigo-700 mb-3">Q2 (Apr - Jun)</h3>
                    <p class="text-lg font-semibold text-gray-700 mb-2">SKU Target: <span class="text-indigo-600">50</span></p>
                    <ul class="text-sm text-gray-600 space-y-1 list-disc pl-5">
                        <li>Launch Premium Meals (April)</li>
                        <li>Introduce Addons (Juice, Snacks, HP Drinks)</li>
                        <li>Introduce Custom Macros (June)</li>
                        <li>Execute Delivery Reach Expansion (New Cities)</li>
                        <li>Hire 7 Key Operational Roles (NPD, P&C, Trainer, etc.)</li>
                    </ul>
                </div>

                <!-- Q3 -->
                <div class="quarter-card p-6 bg-indigo-50 rounded-xl border-l-4 border-indigo-500">
                    <h3 class="text-2xl font-extrabold text-indigo-700 mb-3">Q3 (Jul - Sep)</h3>
                    <p class="text-lg font-semibold text-gray-700 mb-2">SKU Target: <span class="text-indigo-600">60</span></p>
                    <ul class="text-sm text-gray-600 space-y-1 list-disc pl-5">
                        <li>Launch Seventh Day service (August)</li>
                        <li>Implement App Features based on Survey (e.g., Remove components, BYO)</li>
                        <li>Ongoing TAM and B2B expansion.</li>
                        <li>Focus on Marketing Activation for Chef Picks.</li>
                    </ul>
                </div>

                <!-- Q4 -->
                <div class="quarter-card p-6 bg-indigo-50 rounded-xl border-l-4 border-indigo-500">
                    <h3 class="text-2xl font-extrabold text-indigo-700 mb-3">Q4 (Oct - Dec)</h3>
                    <p class="text-lg font-semibold text-gray-700 mb-2">SKU Target: <span class="text-indigo-600">75</span></p>
                    <ul class="text-sm text-gray-600 space-y-1 list-disc pl-5">
                        <li>Introduce On-Demand Service</li>
                        <li>Finalize full SKU range for 2026.</li>
                        <li>Preparation for 2027 strategy.</li>
                        <li>Sustained B2B growth and new city penetration.</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- 3. Operational Scaling (Full Width) -->
        <div class="bg-white rounded-xl shadow-lg p-6 border-l-4 border-red-500">
            <h3 class="text-2xl font-bold text-red-600 mb-4 flex items-center">
                <!-- Icon: Truck -->
                <svg class="w-6 h-6 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.828 0l-4.243-4.243m-4.243-4.243l4.243-4.243A1.998 1.998 0 0110.9 3.414l4.243 4.243"></path></svg>
                3. Operational Scaling
            </h3>
            <div class="space-y-3">
                <div class="text-gray-700">
                    <p class="font-semibold">Fleet Expansion:</p>
                    <p class="text-3xl font-extrabold text-red-500 inline-block mr-2"></p>
                    <span class="text-xl text-gray-500"> </span>
                    <p class="text-3xl font-extrabold text-red-500 inline-block">7 Vans to 700 DPDs</p>
                </div>
                <p class="text-sm text-gray-600">Manpower Split: 70% Outsourced / 30% Internal</p>
                <p class="text-sm text-gray-600">Key Focus: Structured Driver Training (Usman)</p>
                <p class="text-sm text-gray-600">B2B: Fridges in offices with 40+ daily deliveries.</p>
            </div>
        </div>

        <!-- 4. Sales & Marketing (Q1 Focus) (Full Width) -->
        <div class="bg-white rounded-xl shadow-lg p-6 border-l-4 border-yellow-500">
            <h3 class="text-2xl font-bold text-yellow-600 mb-4 flex items-center">
                <!-- Icon: Megaphone -->
                <svg class="w-6 h-6 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414l2.828 2.828a1 1 0 001.414 0L22 9V5a1 1 0 00-1-1h-4l-.586-.586a1 1 0 00-1.414 0z"></path></svg>
                4. Sales & Marketing (Q1 Focus)
            </h3>
            <p class="font-semibold text-gray-700 mt-4 mb-2">Influencers/Affiliates:</p>
            <ul class="text-sm text-gray-600 space-y-1 list-disc pl-5">
                <li>Launch after waiting list is cleared (Jan).</li>
                <li>Focus on Quality & Reach over Quantity.</li>
                <li>Affiliates receive 100 OMR credit/month (1 year).</li>
                <li>MANDATE: No discount codes in affiliate briefs.</li>
            </ul>
            <p class="font-semibold text-gray-700 mt-4 mb-2">Offline Activation:</p>
            <ul class="text-sm text-gray-600 space-y-1 list-disc pl-5">
                <li>Target Fitness: Gyms, Running Clubs, Padel, Yoga.</li>
                <li>Major Events: Muscat Marathoon, Iron Man, Tour of Oman.</li>
                <li>Execute Popups in key corporates.</li>
            </ul>
        </div>
    </div>

    <!-- Projected DPD Line Graph Section -->
    <div class="max-w-6xl mx-auto bg-white rounded-xl shadow-2xl p-6 sm:p-10 mt-8 border-b-8 border-blue-500">
        <h2 class="text-3xl font-bold text-gray-800 mb-6 flex items-center">
            <!-- Icon: Line Chart -->
            <svg class="w-7 h-7 mr-3 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path></svg>
            5. Projected Daily Deliveries (DPD) Growth
        </h2>

        <!-- Chart Grid/Container -->
        <div class="chart-container grid grid-cols-7 gap-1 sm:gap-4 pb-8">
            
            <!-- SVG Line Connector (Always positioned absolutely behind data points) -->
            <svg class="absolute inset-0 z-0" viewBox="0 0 100 100" preserveAspectRatio="none" style="transform: translateX(4px) translateY(4px); width: calc(100% - 8px); height: calc(100% - 8px);">
                <!-- Path data calculated based on X% and inverted Y'% (0=Top, 100=Bottom) -->
                <path class="chart-line" 
                      d="M 7.14 60 L 21.43 55 L 35.71 50 L 50.00 40 L 64.29 30 L 78.57 15 L 92.86 0" />
            </svg>

            <!-- Axis and Line Simulation (Background) -->
            <div class="absolute inset-0 border-l border-b border-gray-300 ml-4 mr-4">
                <!-- Horizontal Lines (Guides) -->
                <div class="absolute w-full border-t border-gray-200" style="top: 0%;"><span class="absolute right-full mr-2 text-xs text-gray-500">1000</span></div>
                <div class="absolute w-full border-t border-gray-200" style="top: 25%;"><span class="absolute right-full mr-2 text-xs text-gray-500">750</span></div>
                <div class="absolute w-full border-t border-gray-200" style="top: 50%;"><span class="absolute right-full mr-2 text-xs text-gray-500">500</span></div>
                <div class="absolute w-full border-t border-gray-200" style="top: 75%;"><span class="absolute right-full mr-2 text-xs text-gray-500">250</span></div>
            </div>

            <!-- Jan (400 DPD) -->
            <div class="relative flex justify-center h-full">
                <div class="data-point" style="bottom: 40%;" title="Jan: 400 DPD"></div>
                <p class="text-xs font-semibold text-gray-600 absolute bottom-0 -mb-5">400</p>
                <p class="text-xs text-blue-600 font-bold absolute bottom-0 -mb-10">Jan</p>
            </div>
            
            <!-- Feb (450 DPD) -->
            <div class="relative flex justify-center h-full">
                <div class="data-point" style="bottom: 45%;" title="Feb: 450 DPD"></div>
                <p class="text-xs font-semibold text-gray-600 absolute bottom-0 -mb-5">450</p>
                <p class="text-xs text-blue-600 font-bold absolute bottom-0 -mb-10">Feb</p>
            </div>

            <!-- Mar (500 DPD) -->
            <div class="relative flex justify-center h-full">
                <div class="data-point" style="bottom: 50%;" title="Mar: 500 DPD"></div>
                <p class="text-xs font-semibold text-gray-600 absolute bottom-0 -mb-5">500</p>
                <p class="text-xs text-blue-600 font-bold absolute bottom-0 -mb-10">Mar</p>
            </div>

            <!-- Apr (600 DPD) -->
            <div class="relative flex justify-center h-full">
                <div class="data-point" style="bottom: 60%;" title="Apr: 600 DPD"></div>
                <p class="text-xs font-semibold text-gray-600 absolute bottom-0 -mb-5">600</p>
                <p class="text-xs text-blue-600 font-bold absolute bottom-0 -mb-10">Apr</p>
            </div>

            <!-- May (700 DPD) -->
            <div class="relative flex justify-center h-full">
                <div class="data-point" style="bottom: 70%;" title="May: 700 DPD"></div>
                <p class="text-xs font-semibold text-gray-600 absolute bottom-0 -mb-5">700</p>
                <p class="text-xs text-blue-600 font-bold absolute bottom-0 -mb-10">May</p>
            </div>

            <!-- Jun (850 DPD) -->
            <div class="relative flex justify-center h-full">
                <div class="data-point" style="bottom: 85%;" title="Jun: 850 DPD"></div>
                <p class="text-xs font-semibold text-gray-600 absolute bottom-0 -mb-5">850</p>
                <p class="text-xs text-blue-600 font-bold absolute bottom-0 -mb-10">Jun</p>
            </div>

            <!-- Jul (1000 DPD) -->
            <div class="relative flex justify-center h-full">
                <div class="data-point" style="bottom: 100%;" title="Jul: 1000 DPD"></div>
                <p class="text-xs font-semibold text-gray-600 absolute bottom-0 -mb-5">1000</p>
                <p class="text-xs text-blue-600 font-bold absolute bottom-0 -mb-10">Jul</p>
            </div>
        </div>
        <p class="text-xs text-gray-400 text-right mt-6">* DPD estimates based on capacity scaling goals (Waiting List elimination, 50 deliveries/week increment, new product launches).</p>
    </div>

</body>
</html># oman2026
