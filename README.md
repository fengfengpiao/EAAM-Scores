# EAAM-Scores
EAAM-Scores
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EAAM score: ECOG / Age / MYC prognostic model</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
        }
        body {
            background: linear-gradient(145deg, #e9eff7 0%, #dbe4ee 100%);
            min-height: 100vh;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 16px;
        }
        .card {
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(4px);
            max-width: 580px;
            width: 100%;
            border-radius: 28px;
            box-shadow: 0 20px 40px -10px rgba(20, 45, 80, 0.25), 0 8px 20px rgba(0,0,0,0.1);
            padding: 32px 30px;
            border: 1px solid rgba(255,255,255,0.5);
        }
        h1 {
            font-size: 2.1rem;
            font-weight: 600;
            margin: 0 0 4px 0;
            color: #0b2b40;
            letter-spacing: -0.5px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        h1 span {
            background: #1a5f7a;
            color: white;
            font-size: 0.9rem;
            font-weight: 500;
            padding: 5px 12px;
            border-radius: 30px;
            letter-spacing: 0.3px;
        }
        .subhead {
            color: #2c5775;
            font-size: 1rem;
            margin-top: 5px;
            margin-bottom: 25px;
            border-left: 4px solid #78b9d8;
            padding-left: 18px;
            background: #f0f7fc;
            border-radius: 0 20px 20px 0;
            line-height: 1.4;
            font-weight: 350;
        }
        .rule-panel {
            background: #ffffffd9;
            border-radius: 20px;
            padding: 20px 22px;
            margin-bottom: 30px;
            box-shadow: inset 0 1px 4px #d7e2ec, 0 6px 12px -8px rgba(30,60,90,0.2);
            border: 1px solid #cbdae7;
        }
        .rule-panel h3 {
            font-size: 1.2rem;
            font-weight: 600;
            margin: 0 0 15px 0;
            color: #0e3b4f;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .rule-panel h3 i {
            font-style: normal;
            background: #0e3b4f;
            color: white;
            width: 24px;
            height: 24px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            font-size: 0.9rem;
        }
        .rule-grid {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }
        .rule-item {
            display: flex;
            align-items: baseline;
            gap: 10px;
            font-size: 1rem;
        }
        .rule-marker {
            font-weight: 700;
            color: #1a5f7a;
            min-width: 28px;
            text-align: right;
        }
        .rule-desc {
            color: #1d3f55;
        }
        .rule-desc strong {
            color: #0b2b40;
            background: #e4eff8;
            padding: 2px 10px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 0.9rem;
            margin-left: 8px;
        }
        .risk-table {
            display: flex;
            justify-content: space-between;
            background: #e3f0f9;
            border-radius: 60px;
            padding: 10px 16px;
            margin-top: 18px;
            font-weight: 500;
        }
        .risk-low { color: #1b8c5e; }
        .risk-int { color: #c07c1b; }
        .risk-high { color: #bc3e31; }
        .input-group {
            margin-bottom: 24px;
        }
        label {
            font-weight: 600;
            font-size: 0.95rem;
            color: #1e4f6b;
            margin-bottom: 6px;
            display: block;
            letter-spacing: 0.2px;
        }
        select, input {
            width: 100%;
            padding: 14px 18px;
            font-size: 1rem;
            border: 2px solid #c1d6e8;
            border-radius: 40px;
            background: white;
            transition: 0.2s;
            outline: none;
            color: #042433;
            font-weight: 400;
            box-shadow: 0 2px 6px rgba(0,20,40,0.02);
        }
        select {
            appearance: none;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="%231a5f7a" stroke-width="2"><polyline points="6 9 12 15 18 9"/></svg>');
            background-repeat: no-repeat;
            background-position: right 18px center;
            background-size: 16px;
        }
        input:focus, select:focus {
            border-color: #1a7f9e;
            box-shadow: 0 0 0 4px rgba(26,95,122,0.15);
        }
        .button-row {
            display: flex;
            gap: 15px;
            margin-top: 20px;
            margin-bottom: 25px;
        }
        .btn {
            flex: 1;
            padding: 16px 10px;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            cursor: pointer;
            transition: 0.15s;
            background: white;
            box-shadow: 0 4px 12px rgba(0, 35, 70, 0.12);
            border: 1px solid transparent;
        }
        .btn-primary {
            background: #1a5f7a;
            color: white;
            box-shadow: 0 8px 18px -6px #1a5f7a80;
        }
        .btn-primary:hover {
            background: #0e4760;
            transform: scale(1.02);
        }
        .btn-secondary {
            background: #e3edf6;
            color: #1a4b63;
            border-color: #b7cfdf;
        }
        .btn-secondary:hover {
            background: #caddf0;
        }
        .result-card {
            background: #eef8fc;
            border-radius: 36px;
            padding: 22px 26px;
            border: 2px solid #b3d5e9;
            box-shadow: inset 0 1px 5px white, 0 8px 14px -12px #022b3e;
            margin-top: 15px;
            display: none;
        }
        .result-header {
            font-size: 1.2rem;
            font-weight: 600;
            color: #10455e;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .result-header::before {
            content: "📊";
            font-size: 1.6rem;
        }
        .score-line {
            display: flex;
            align-items: baseline;
            justify-content: space-between;
            border-bottom: 2px dashed #90b8cf;
            padding-bottom: 15px;
            margin-bottom: 15px;
        }
        .score-label {
            font-size: 1.2rem;
            color: #1c5775;
        }
        .score-value {
            font-size: 3.2rem;
            font-weight: 700;
            color: #0b2b40;
            line-height: 1;
        }
        .risk-line {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        .risk-label {
            font-size: 1.2rem;
            color: #1c5775;
        }
        .risk-value {
            font-size: 2rem;
            font-weight: 700;
            padding: 6px 24px;
            border-radius: 60px;
            background: white;
            box-shadow: 0 2px 10px #b3cbd9;
        }
        .risk-low-text { color: #1b8c5e; }
        .risk-int-text { color: #b86e0e; }
        .risk-high-text { color: #bc3e31; }
        .footnote {
            margin-top: 32px;
            font-size: 0.8rem;
            color: #4f6f85;
            background: #eaf1f9;
            padding: 16px 20px;
            border-radius: 40px;
            border: 1px solid #bcd3e7;
            text-align: center;
        }
        .footnote code {
            background: #1e3545;
            color: #ddf0ff;
            padding: 4px 12px;
            border-radius: 40px;
            font-size: 0.85rem;
            display: inline-block;
            margin: 6px 0 0;
        }
        .footnote a {
            color: #1a5f7a;
            font-weight: 600;
            text-decoration: none;
        }
        .footnote a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>EAAM <span>prognostic score</span></h1>
        <div class="subhead">ECOG-PS · Age · MYC immunohistochemistry</div>

        <!-- scoring rules summary -->
        <div class="rule-panel">
            <h3><i>i</i> Scoring algorithm</h3>
            <div class="rule-grid">
                <div class="rule-item">
                    <span class="rule-marker">2 pts</span>
                    <span class="rule-desc">ECOG Performance Status <strong>≥ 2</strong> (otherwise 0)</span>
                </div>
                <div class="rule-item">
                    <span class="rule-marker">1 pt</span>
                    <span class="rule-desc">Age <strong>≥ 60 years</strong> (otherwise 0)</span>
                </div>
                <div class="rule-item">
                    <span class="rule-marker">1 pt</span>
                    <span class="rule-desc">IHC MYC expression <strong>≥ 40%</strong> (otherwise 0)</span>
                </div>
            </div>
            <div class="risk-table">
                <span class="risk-low">0 = Low</span>
                <span class="risk-int">1–2 = Intermediate</span>
                <span class="risk-high">3–4 = High</span>
            </div>
        </div>

        <!-- input fields -->
        <div class="input-group">
            <label for="ecogSelect">ECOG performance status</label>
            <select id="ecogSelect">
                <option value="0">0 — fully active</option>
                <option value="1">1 — restricted in strenuous activity</option>
                <option value="2" selected>2 — ambulatory, unable to work</option>
                <option value="3">3 — capable of only limited self-care</option>
                <option value="4">4 — completely disabled</option>
            </select>
        </div>

        <div class="input-group">
            <label for="ageInput">Age (years)</label>
            <input type="number" id="ageInput" min="0" max="120" step="1" placeholder="e.g., 64" value="60">
        </div>

        <div class="input-group">
            <label for="mycInput">MYC IHC expression (%)</label>
            <input type="number" id="mycInput" min="0" max="100" step="1" placeholder="0–100" value="35">
        </div>

        <!-- action buttons -->
        <div class="button-row">
            <button class="btn btn-primary" id="calcBtn">Calculate EAAM</button>
            <button class="btn btn-secondary" id="resetBtn">Reset</button>
        </div>

        <!-- dynamic result panel -->
        <div class="result-card" id="resultPanel">
            <div class="result-header">EAAM score result</div>
            <div class="score-line">
                <span class="score-label">Total points</span>
                <span class="score-value" id="displayPoints">0</span>
            </div>
            <div class="risk-line">
                <span class="risk-label">Risk group</span>
                <span class="risk-value" id="displayRisk">—</span>
            </div>
        </div>

        <!-- permanent citation guidance -->
        <div class="footnote">
            ⚕️ <strong>Permanent citation for SCI publications</strong><br>
            Host this tool on GitHub Pages, Zenodo, or an institutional repository.<br>
            Example stable URL (after deployment):<br>
            <code>https://yourlab.github.io/EAAM-score/</code><br>
            <span style="font-size:0.75rem; opacity:0.8">The HTML code is self-contained and can be archived (e.g., Figshare DOI).</span>
        </div>
    </div>

    <script>
        (function() {
            const ecogSelect = document.getElementById('ecogSelect');
            const ageInput = document.getElementById('ageInput');
            const mycInput = document.getElementById('mycInput');
            const calcBtn = document.getElementById('calcBtn');
            const resetBtn = document.getElementById('resetBtn');
            const resultPanel = document.getElementById('resultPanel');
            const displayPoints = document.getElementById('displayPoints');
            const displayRisk = document.getElementById('displayRisk');

            function calculateRisk() {
                // get raw values
                let ecog = parseInt(ecogSelect.value, 10);
                let age = parseFloat(ageInput.value);
                let myc = parseFloat(mycInput.value);

                // validation
                if (isNaN(age) || age < 0) {
                    alert('Please enter a valid age (non‑negative number).');
                    return false;
                }
                if (isNaN(myc) || myc < 0 || myc > 100) {
                    alert('MYC expression must be a percentage between 0 and 100.');
                    return false;
                }

                // scoring
                let points = 0;
                // ECOG-PS >= 2 → 2 points
                if (ecog >= 2) points += 2;
                // Age >= 60 → 1 point
                if (age >= 60) points += 1;
                // MYC >= 40% → 1 point
                if (myc >= 40) points += 1;

                // risk stratification
                let riskText = '';
                let riskClass = '';
                if (points === 0) {
                    riskText = 'Low';
                    riskClass = 'risk-low-text';
                } else if (points <= 2) {   // 1 or 2
                    riskText = 'Intermediate';
                    riskClass = 'risk-int-text';
                } else {  // 3 or 4
                    riskText = 'High';
                    riskClass = 'risk-high-text';
                }

                // update UI
                displayPoints.innerText = points;
                displayRisk.innerText = riskText;
                // remove previous color classes
                displayRisk.classList.remove('risk-low-text', 'risk-int-text', 'risk-high-text');
                displayRisk.classList.add(riskClass);
                resultPanel.style.display = 'block';
                return true;
            }

            function resetForm() {
                ecogSelect.value = '2';      // default to 2 (as placeholder)
                ageInput.value = '60';
                mycInput.value = '35';
                resultPanel.style.display = 'none';
            }

            calcBtn.addEventListener('click', function(e) {
                e.preventDefault();
                calculateRisk();
            });

            resetBtn.addEventListener('click', function(e) {
                e.preventDefault();
                resetForm();
            });

            // optional: allow Enter key on inputs to trigger calculation
            ageInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    calculateRisk();
                }
            });
            mycInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    calculateRisk();
                }
            });

            // initial display (optional: show default values)
            // by default result is hidden; user must click calculate
        })();
    </script>

    <!-- additional note for SCI referencing -->
    <!-- This page is designed for permanent archiving. All styles and scripts are inline. -->
</body>
</html>
