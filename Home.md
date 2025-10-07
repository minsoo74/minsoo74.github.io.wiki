Welcome to the minsoo74.github.io wiki!echo<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Charter & Catering Business Intelligence Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Ocean Deep (Slate, Deep Teal, White, Amber) -->
    <!-- Application Structure Plan: A multi-section business intelligence dashboard. The layout is designed for executive overview and strategic analysis, divided into three thematic, navigable sections: 1) A Quote Simulator for sales and scenario planning, 2) Catering Insights for menu performance analysis, and 3) a Market Snapshot for competitive context. This structure was chosen to provide a holistic view of the business, from granular sales simulation to high-level market trends, enabling data-driven decisions on pricing, menu optimization, and market positioning. -->
    <!-- Visualization & Content Choices: Quote Simulator: Goal=Inform/Simulate, Method=Interactive form fields, Interaction=Real-time updates to a dynamic quote summary. Catering Insights: Goal=Compare/Analyze, Method=Horizontal Bar Chart (Chart.js), Interaction=Tooltips on hover show simulated sales data, Justification=Clearly visualizes the popularity of different menu items. Market Snapshot: Goal=Contextualize, Method=Dynamic stat cards and a Line Chart (Chart.js), Interaction=Cards provide at-a-glance metrics, chart visualizes market growth trends. All elements are on a single page, confirming NO SVG/Mermaid. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .chart-container {
            position: relative;
            width: 100%;
            height: 300px;
            max-height: 400px;
        }
        .nav-link {
            transition: all 0.3s ease;
        }
        .nav-link.active {
            border-bottom-color: #f59e0b; /* amber-500 */
            color: #f59e0b;
        }
        .stat-card {
            border-left: 4px solid #0d9488; /* teal-600 */
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800">

    <div class="max-w-7xl mx-auto p-4 sm:p-6 lg:p-8">
        <header class="text-center mb-6">
            <h1 class="text-3xl sm:text-4xl font-bold text-slate-900">Business Intelligence Dashboard</h1>
            <p class="mt-2 text-lg text-slate-600">Luxury Charter & Catering Analytics</p>
        </header>

        <nav class="flex justify-center border-b-2 border-slate-300 mb-8">
            <a href="#simulator" class="nav-link active text-lg font-medium py-3 px-6 border-b-4 border-transparent hover:border-amber-500 hover:text-amber-600">Quote Simulator</a>
            <a href="#catering" class="nav-link text-lg font-medium py-3 px-6 border-b-4 border-transparent hover:border-amber-500 hover:text-amber-600">Catering Insights</a>
            <a href="#market" class="nav-link text-lg font-medium py-3 px-6 border-b-4 border-transparent hover:border-amber-500 hover:text-amber-600">Market Snapshot</a>
        </nav>

        <main>
            <!-- Quote Simulator Section -->
            <section id="simulator" class="space-y-8">
                <div class="bg-white p-6 rounded-lg shadow-md border border-slate-200">
                    <h2 class="text-2xl font-bold mb-4 text-teal-800">Quote Simulator & Scenario Planner</h2>
                    <p class="text-slate-600 mb-6">Use this tool to build custom quotes for clients. All calculations, including the 2-hour minimum and local tax rate, are applied automatically for accurate, on-the-fly pricing scenarios.</p>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-3 lg:gap-8">
                    <div class="lg:col-span-2 space-y-8">
                        <div class="bg-white p-6 rounded-lg shadow-md border border-slate-200">
                            <h3 class="text-xl font-bold mb-4 text-teal-700">1. Charter Configuration</h3>
                            <div class="flex items-center space-x-4">
                                <label for="charterHours" class="text-lg font-medium">Charter Duration (Hours):</label>
                                <input type="number" id="charterHours" min="2" value="2" class="w-24 text-center text-lg font-semibold p-2 border border-slate-300 rounded-md focus:ring-2 focus:ring-teal-500 focus:border-teal-500">
                            </div>
                        </div>
                        <div class="bg-white p-6 rounded-lg shadow-md border border-slate-200">
                            <h3 class="text-xl font-bold mb-4 text-teal-700">2. Catering Selection</h3>
                            <div id="catering-menu" class="space-y-4"></div>
                        </div>
                    </div>
                    <aside class="lg:col-span-1 mt-8 lg:mt-0">
                        <div class="sticky top-8 bg-white p-6 rounded-lg shadow-lg border border-slate-200">
                            <h3 class="text-xl font-bold mb-4 text-teal-800 border-b pb-2">Live Quote Summary</h3>
                            <div id="quote-details" class="space-y-2 text-slate-700 text-sm"></div>
                            <div class="border-t-2 border-dashed my-4"></div>
                            <div class="text-right">
                                <p class="text-md font-medium text-slate-600">Subtotal: <span id="subtotal" class="font-semibold text-slate-900">$0.00</span></p>
                                <p class="text-md font-medium text-slate-600">Tax (4.5%): <span id="tax" class="font-semibold text-slate-900">$0.00</span></p>
                                <p class="text-xl font-bold text-slate-800 mt-2">Grand Total: <span id="grandTotal" class="text-teal-700">$0.00</span></p>
                            </div>
                        </div>
                    </aside>
                </div>
            </section>

            <!-- Catering Insights Section -->
            <section id="catering" class="hidden mt-8 bg-white p-6 rounded-lg shadow-md border border-slate-200">
                 <h2 class="text-2xl font-bold mb-4 text-teal-800">Catering Performance Insights</h2>
                 <p class="text-slate-600 mb-6">This chart visualizes the simulated popularity of catering items based on recent quote scenarios. Use this data to identify top-performing items, optimize inventory, and guide menu development. Higher values indicate greater selection frequency and quantity in simulated quotes.</p>
                <div class="chart-container">
                    <canvas id="cateringChart"></canvas>
                </div>
            </section>

            <!-- Market Snapshot Section -->
            <section id="market" class="hidden mt-8 bg-white p-6 rounded-lg shadow-md border border-slate-200">
                <h2 class="text-2xl font-bold mb-4 text-teal-800">Hawaii Luxury Market Snapshot</h2>
                <p class="text-slate-600 mb-6">This section provides high-level market data for the Hawaiian luxury charter and catering sectors, offering valuable context for strategic planning. Data is based on recent industry analysis and trends.</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                    <div class="stat-card bg-slate-50 p-4 rounded-lg">
                        <h3 class="text-lg font-semibold text-slate-500">Avg. Charter Rate (Oahu)</h3>
                        <p class="text-3xl font-bold text-slate-900">$299/hr</p>
                        <p class="text-sm text-slate-500">Source: Getmyboat Data Report</p>
                    </div>
                     <div class="stat-card bg-slate-50 p-4 rounded-lg">
                        <h3 class="text-lg font-semibold text-slate-500">Hawaiian Cuisine Searches</h3>
                        <p class="text-3xl font-bold text-slate-900">+88%</p>
                        <p class="text-sm text-slate-500">YoY Increase (Yelp Data)</p>
                    </div>
                     <div class="stat-card bg-slate-50 p-4 rounded-lg">
                        <h3 class="text-lg font-semibold text-slate-500">Global Yacht Market CAGR</h3>
                        <p class="text-3xl font-bold text-slate-900">~8.1%</p>
                        <p class="text-sm text-slate-500">Projected Growth by 2032</p>
                    </div>
                </div>
                <div class="chart-container">
                    <canvas id="marketChart"></canvas>
                </div>
            </section>
        </main>
    </div>

    <script>
        const menuData = [
            { id: 'tnt-chicken-med', name: 'TNT Chicken (Med)', price: 60.00 },
            { id: 'tnt-chicken-lrg', name: 'TNT Chicken (Lrg)', price: 100.00 },
            { id: 'garlic-chicken-med', name: 'Garlic Chicken (Med)', price: 60.00 },
            { id: 'chicken-wingz-lrg', name: 'Chicken Wingz (Lrg)', price: 115.00 },
            { id: 'steamed-rice-lrg', name: 'Steamed Rice (Lrg)', price: 50.00 },
            { id: 'caesar-salad-med', name: 'Caesar Salad (Med)', price: 40.00 },
            { id: 'caesar-salad-lrg', name: 'Caesar Salad (Lrg)', price: 70.00 },
        ];

        let order = { charterHours: 2, items: {} };
        const TAX_RATE = 0.045;
        const CHARTER_RATE = 1500.00;
        let cateringChart, marketChart;

        function formatCurrency(amount) {
            return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(amount);
        }

        function createMenuItem(item) {
            return `
                <div class="flex justify-between items-center bg-slate-50 p-3 rounded-md border border-slate-200">
                    <div>
                        <p class="font-semibold text-slate-800">${item.name}</p>
                        <p class="text-sm text-slate-500">${formatCurrency(item.price)}</p>
                    </div>
                    <div class="flex items-center space-x-3">
                        <button data-item-id="${item.id}" class="quantity-btn decrease-btn bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold w-8 h-8 rounded-full transition-colors">-</button>
                        <span id="qty-${item.id}" class="font-bold text-lg w-6 text-center">0</span>
                        <button data-item-id="${item.id}" class="quantity-btn increase-btn bg-teal-600 hover:bg-teal-700 text-white font-bold w-8 h-8 rounded-full transition-colors">+</button>
                    </div>
                </div>
            `;
        }
        
        function renderMenu() {
            document.getElementById('catering-menu').innerHTML = menuData.map(createMenuItem).join('');
        }
        
        function updateQuote() {
            const quoteDetails = document.getElementById('quote-details');
            let charterCost = order.charterHours * CHARTER_RATE;
            let cateringCost = 0;
            let quoteHtml = `<div class="flex justify-between font-semibold"><span>Charter (${order.charterHours} hrs)</span><span>${formatCurrency(charterCost)}</span></div>`;
            
            for (const itemId in order.items) {
                if (order.items[itemId] > 0) {
                    const item = menuData.find(i => i.id === itemId);
                    const itemTotal = item.price * order.items[itemId];
                    cateringCost += itemTotal;
                    quoteHtml += `<div class="flex justify-between"><span>${item.name} x${order.items[itemId]}</span><span>${formatCurrency(itemTotal)}</span></div>`;
                }
            }

            quoteDetails.innerHTML = quoteHtml;

            const subtotal = charterCost + cateringCost;
            const tax = subtotal * TAX_RATE;
            const grandTotal = subtotal + tax;

            document.getElementById('subtotal').textContent = formatCurrency(subtotal);
            document.getElementById('tax').textContent = formatCurrency(tax);
            document.getElementById('grandTotal').textContent = formatCurrency(grandTotal);
        }
        
        function handleQuantityChange(itemId, change) {
            order.items[itemId] = (order.items[itemId] || 0) + change;
            if (order.items[itemId] < 0) order.items[itemId] = 0;
            if (order.items[itemId] === 0) delete order.items[itemId];
            document.getElementById(`qty-${itemId}`).textContent = order.items[itemId] || 0;
            updateQuote();
        }

        function setupNavigation() {
            const links = document.querySelectorAll('.nav-link');
            const sections = document.querySelectorAll('main > section');
            
            links.forEach(link => {
                link.addEventListener('click', e => {
                    e.preventDefault();
                    const targetId = link.getAttribute('href').substring(1);
                    
                    links.forEach(l => l.classList.remove('active'));
                    link.classList.add('active');
                    
                    sections.forEach(s => {
                        s.id === targetId ? s.classList.remove('hidden') : s.classList.add('hidden');
                    });
                });
            });
        }

        function initializeCateringChart() {
            const ctx = document.getElementById('cateringChart').getContext('2d');
            const simulatedData = {
                'TNT Chicken (Lrg)': 75,
                'Chicken Wingz (Lrg)': 68,
                'Garlic Chicken (Med)': 55,
                'Caesar Salad (Lrg)': 45,
                'TNT Chicken (Med)': 42,
                'Steamed Rice (Lrg)': 30,
                'Caesar Salad (Med)': 25,
            };
            cateringChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: Object.keys(simulatedData),
                    datasets: [{
                        label: 'Simulated Quote Popularity',
                        data: Object.values(simulatedData),
                        backgroundColor: '#0d9488',
                        borderColor: '#0f766e',
                        borderWidth: 1
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        x: { beginAtZero: true, title: { display: true, text: 'Popularity Score' } }
                    }
                }
            });
        }

        function initializeMarketChart() {
            const ctx = document.getElementById('marketChart').getContext('2d');
            marketChart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: ['2022', '2023', '2024', '2025 (Proj.)', '2026 (Proj.)'],
                    datasets: [{
                        label: 'Luxury Charter Market Growth Index (Hawaii)',
                        data: [100, 108, 115, 124, 133],
                        fill: true,
                        borderColor: '#0d9488',
                        backgroundColor: 'rgba(13, 148, 136, 0.2)',
                        tension: 0.1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: { beginAtZero: false, title: { display: true, text: 'Market Index (Base 100)' } }
                    }
                }
            });
        }

        document.addEventListener('DOMContentLoaded', () => {
            renderMenu();
            updateQuote();
            setupNavigation();
            initializeCateringChart();
            initializeMarketChart();

            document.getElementById('charterHours').addEventListener('input', e => {
                let hours = parseInt(e.target.value, 10);
                if (isNaN(hours) || hours < 2) {
                    hours = 2;
                    e.target.value = 2;
                }
                order.charterHours = hours;
                updateQuote();
            });

            document.getElementById('catering-menu').addEventListener('click', e => {
                if (e.target.classList.contains('quantity-btn')) {
                    const itemId = e.target.dataset.itemId;
                    const change = e.target.classList.contains('increase-btn') ? 1 : -1;
                    handleQuantityChange(itemId, change);
                }
            });
        });
    </script>
</body>
</html>

