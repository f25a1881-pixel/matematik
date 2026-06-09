<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Integration Calculator</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjs/12.4.1/math.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            display: flex;
            height: 100vh;
            background-color: #f8f9fa;
            color: #333;
        }

        /* Sidebar Control Panel */
        .sidebar {
            width: 350px;
            background-color: #ffffff;
            box-shadow: 2px 0 10px rgba(0,0,0,0.05);
            padding: 30px 20px;
            display: flex;
            flex-direction: column;
            gap: 20px;
            z-index: 10;
        }

        h2 {
            font-size: 1.4rem;
            color: #1a73e8;
            margin-bottom: 10px;
            font-weight: 600;
        }

        .input-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        label {
            font-size: 0.85rem;
            font-weight: 600;
            color: #5f6368;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        input {
            padding: 12px;
            border: 1px solid #dadce0;
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
            transition: border-color 0.2s;
        }

        input:focus {
            border-color: #1a73e8;
        }

        .bounds-group {
            display: flex;
            gap: 15px;
        }

        .bounds-group .input-group {
            flex: 1;
        }

        button {
            background-color: #1a73e8;
            color: white;
            border: none;
            padding: 14px;
            font-size: 1rem;
            font-weight: 600;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.2s;
            margin-top: 10px;
        }

        button:hover {
            background-color: #1557b0;
        }

        /* Results Display */
        .result-box {
            margin-top: 20px;
            padding: 15px;
            background-color: #e8f0fe;
            border-radius: 8px;
            border-left: 5px solid #1a73e8;
        }

        .result-title {
            font-size: 0.85rem;
            color: #1967d2;
            font-weight: bold;
            margin-bottom: 5px;
        }

        .result-value {
            font-size: 1.6rem;
            font-weight: 700;
            color: #1967d2;
        }

        .error {
            color: #d93025;
            background-color: #fce8e6;
            border-left-color: #d93025;
            display: none;
        }

        /* Graph Display Area */
        .graph-container {
            flex: 1;
            padding: 40px;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        canvas {
            width: 100% !important;
            height: 100% !important;
            max-height: 85vh;
        }
    </style>
</head>
<body>

    <div class="sidebar">
        <h2>Integration Calc</h2>
        
        <div class="input-group">
            <label for="functionInput">Function f(x)</label>
            <input type="text" id="functionInput" value="x^2 - 2x + 1" placeholder="e.g., x^2, sin(x), exp(x)">
        </div>

        <div class="bounds-group">
            <div class="input-group">
                <label for="boundA">Lower Bound (a)</label>
                <input type="number" id="boundA" value="0" step="any">
            </div>
            <div class="input-group">
                <label for="boundB">Upper Bound (b)</label>
                <input type="number" id="boundB" value="3" step="any">
            </div>
        </div>

        <button onclick="calculateAndPlot()">Calculate & Graph</button>

        <div class="result-box" id="resultBox">
            <div class="result-title">Definite Integral Value</div>
            <div class="result-value" id="resultValue">0.0000</div>
        </div>

        <div class="result-box error" id="errorBox">
            <div class="result-title">Error</div>
            <div id="errorMessage">Invalid Expression</div>
        </div>
    </div>

    <div class="graph-container">
        <canvas id="graphCanvas"></canvas>
    </div>

    <script>
        let chartInstance = null;

        function calculateAndPlot() {
            const exprString = document.getElementById('functionInput').value;
            const a = parseFloat(document.getElementById('boundA').value);
            const b = parseFloat(document.getElementById('boundB').value);
            
            const errorBox = document.getElementById('errorBox');
            const resultBox = document.getElementById('resultBox');
            const resultValue = document.getElementById('resultValue');

            errorBox.style.display = 'none';
            resultBox.style.display = 'block';

            if (isNaN(a) || isNaN(b)) {
                showError("Please enter valid numbers for bounds a and b.");
                return;
            }

            try {
                // Compile the math expression using Math.js
                const expr = math.compile(exprString);
                
                // Helper function to safely evaluate f(x)
                const f = (x) => {
                    const val = expr.evaluate({ x: x });
                    return typeof val === 'number' ? val : NaN;
                };

                // 1. Perform Numerical Integration using Trapezoidal Rule (n = 1000 steps)
                const n = 1000;
                const h = (b - a) / n;
                let integralSum = 0.5 * (f(a) + f(b));
                
                for (let i = 1; i < n; i++) {
                    integralSum += f(a + i * h);
                }
                const result = integralSum * h;

                // Update result text
                if (isNaN(result)) {
                    showError("The integral resulted in an undefined value or domain error.");
                    return;
                }
                resultValue.innerText = result.toFixed(5);

                // 2. Generate Graph Data
                // Create a viewport slightly wider than the bounds [a, b]
                const padding = Math.max(Math.abs(b - a) * 0.4, 2);
                const startX = Math.min(a, b) - padding;
                const endX = Math.max(a, b) + padding;
                const steps = 200;
                const dx = (endX - startX) / steps;

                const mainLineData = [];
                const shadedAreaData = [];

                for (let i = 0; i <= steps; i++) {
                    const currentX = startX + i * dx;
                    const currentY = f(currentX);

                    if (!isNaN(currentY) && isFinite(currentY)) {
                        mainLineData.push({ x: currentX, y: currentY });

                        // Check if currentX lies within the integration limits [a, b]
                        const minBound = Math.min(a, b);
                        const maxBound = Math.max(a, b);
                        if (currentX >= minBound && currentX <= maxBound) {
                            shadedAreaData.push({ x: currentX, y: currentY });
                        }
                    }
                }

                // Ensure boundary edges are cleanly sliced right at x = a and x = b
                shadedAreaData.unshift({ x: a, y: f(a) });
                shadedAreaData.push({ x: b, y: f(b) });
                shadedAreaData.sort((m, n) => m.x - n.x);

                // 3. Render Chart
                renderChart(mainLineData, shadedAreaData, a, b);

            } catch (err) {
                showError("Could not parse function. Use standard syntax like x^2, sin(x), 2*x.");
            }
        }

        function showError(msg) {
            document.getElementById('resultBox').style.display = 'none';
            document.getElementById('errorBox').style.display = 'block';
            document.getElementById('errorMessage').innerText = msg;
        }

        function renderChart(mainData, shadedData, a, b) {
            const ctx = document.getElementById('graphCanvas').getContext('2d');

            if (chartInstance) {
                chartInstance.destroy();
            }

            chartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    datasets: [
                        {
                            label: 'f(x)',
                            data: mainData,
                            borderColor: '#1a73e8',
                            borderWidth: 3,
                            pointRadius: 0,
                            fill: false,
                            tension: 0.1
                        },
                        {
                            label: 'Integrated Area',
                            data: shadedData,
                            backgroundColor: 'rgba(26, 115, 232, 0.25)',
                            borderColor: 'transparent',
                            pointRadius: 0,
                            fill: 'origin', // Shaded cleanly to the zero x-axis line
                            tension: 0.1
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false }
                    },
                    scales: {
                        x: {
                            type: 'linear',
                            position: 'bottom',
                            grid: { color: '#e0e0e0' },
                            title: { display: true, text: 'X' }
                        },
                        y: {
                            type: 'linear',
                            grid: { color: '#e0e0e0' },
                            title: { display: true, text: 'Y' }
                        }
                    }
                }
            });
        }

        // Initial setup run on window load
        window.onload = () => {
            calculateAndPlot();
        };
    </script>
</body>
</html>
