---
title: "Ping-Pong Parachute Simulator"
date: 2026-04-11T13:00:00Z
draft: false
language: en
summary: "An interactive physics simulator for a water rocket with a parachute recovery system, built for the Science Olympiad."
description: An interactive physics simulator for a water rocket with a parachute recovery system.
featured_image: ../assets/images/featured/featured-img-placeholder.png
---

I've been working on the science Olympiad recently, and this interactive simulator models the physics of a water rocket deploying a ping-pong parachute payload! Try adjusting the parameters to see if you can maximize your hang time.

{{< rawhtml >}}
<style>
.parachute-sim-wrapper {
    font-family: 'Ubuntu', sans-serif;
    background-color: #1a202c;
    color: #e2e8f0;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    padding: 20px;
    box-sizing: border-box;
    border-radius: 12px;
    margin-top: 2rem;
    margin-bottom: 2rem;
    /* Break out of prose container */
    width: 90vw;
    max-width: 1200px;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
}
.parachute-sim-wrapper .sim-container {
    display: flex;
    flex-wrap: nowrap;
    gap: 20px;
    width: 100%;
}
@media (max-width: 768px) {
    .parachute-sim-wrapper .sim-container {
        flex-wrap: wrap;
    }
}
.parachute-sim-wrapper .simulator-panel {
    background-color: #2d3748;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    flex: 1;
    min-width: 300px;
}
.parachute-sim-wrapper .canvas-container {
    flex: 2;
    min-width: 300px;
    background-color: #000;
    border-radius: 8px;
    overflow: hidden;
    position: relative;
}
.parachute-sim-wrapper canvas {
    display: block;
    width: 100%;
    height: 600px;
}
.parachute-sim-wrapper h2 {
    color: #a0aec0;
    margin-top: 0;
    border-bottom: 1px solid #4a5568;
    padding-bottom: 10px;
    margin-bottom: 20px;
    font-size: 1.5rem;
}
.parachute-sim-wrapper .param-group { margin-bottom: 15px; }
.parachute-sim-wrapper label { display: block; margin-bottom: 5px; font-weight: bold; color: #cbd5e1; }
.parachute-sim-wrapper input[type="range"] { width: calc(100% - 60px); margin-right: 10px; vertical-align: middle; }
.parachute-sim-wrapper .param-value { display: inline-block; width: 50px; text-align: right; font-weight: bold; color: #63b3ed; }
.parachute-sim-wrapper .hint { font-size: 0.85em; color: #a0aec0; margin-top: 5px; }
.parachute-sim-wrapper .button-group { display: flex; gap: 10px; margin-top: 20px; margin-bottom: 20px; }
.parachute-sim-wrapper button { background-color: #4299e1; color: white; border: none; padding: 10px 15px; border-radius: 5px; cursor: pointer; font-size: 1em; transition: background-color 0.2s; }
.parachute-sim-wrapper button:hover:not(:disabled) { background-color: #3182ce; }
.parachute-sim-wrapper button:disabled { background-color: #4a5568; cursor: not-allowed; }
.parachute-sim-wrapper button.active { background-color: #38b2ac; }
.parachute-sim-wrapper .telemetry { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 20px; padding-top: 15px; border-top: 1px solid #4a5568; }
.parachute-sim-wrapper .telemetry-item { display: flex; justify-content: space-between; align-items: center; font-size: 0.9em; }
.parachute-sim-wrapper .telemetry-label { color: #a0aec0; }
.parachute-sim-wrapper .telemetry-value { font-weight: bold; color: #63b3ed; }
.parachute-sim-wrapper .status-bar { display: flex; align-items: center; margin-top: 20px; padding: 10px; background-color: #2d3748; border-radius: 5px; }
.parachute-sim-wrapper .status-dot { width: 12px; height: 12px; border-radius: 50%; margin-right: 10px; background-color: #a0aec0; flex-shrink: 0; }
.parachute-sim-wrapper .status-dot.ready { background-color: #48bb78; }
.parachute-sim-wrapper .status-dot.thrust { background-color: #f6ad55; }
.parachute-sim-wrapper .status-dot.coast { background-color: #63b3ed; }
.parachute-sim-wrapper .status-dot.deploy { background-color: #805ad5; }
.parachute-sim-wrapper .status-dot.land { background-color: #e53e3e; }
.parachute-sim-wrapper .result-overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background-color: rgba(0, 0, 0, 0.8); display: flex; justify-content: center; align-items: center; flex-direction: column; color: white; font-size: 1.2em; opacity: 0; visibility: hidden; transition: opacity 0.3s ease-in-out, visibility 0.3s ease-in-out; border-radius: 8px; z-index: 10; }
.parachute-sim-wrapper .result-overlay.visible { opacity: 1; visibility: visible; }
.parachute-sim-wrapper .result-overlay h3 { color: #f6ad55; margin-bottom: 20px; }
.parachute-sim-wrapper .result-item { margin-bottom: 10px; }
.parachute-sim-wrapper .result-label { color: #a0aec0; margin-right: 10px; }
.parachute-sim-wrapper .result-value { font-weight: bold; color: #63b3ed; }
.parachute-sim-wrapper .history-table { width: 100%; border-collapse: collapse; margin-top: 20px; font-size: 0.85em; }
.parachute-sim-wrapper .history-table th, .parachute-sim-wrapper .history-table td { border: 1px solid #4a5568; padding: 8px; text-align: left; }
.parachute-sim-wrapper .history-table th { background-color: #4a5568; color: #cbd5e1; }
.parachute-sim-wrapper .history-table td { background-color: #2d3748; color: #e2e8f0; }
.parachute-sim-wrapper .history-table .best-row td { background-color: #f6ad55; color: #1a202c; font-weight: bold; }
</style>

<div class="parachute-sim-wrapper">
    <div class="sim-container">
        <div class="simulator-panel">
            <h2>Launch Environment</h2>
            <div class="button-group">
                <button id="btn-indoor" class="active" onclick="setScenario('indoor')">🏟 Indoor Stadium</button>
                <button id="btn-outdoor" onclick="setScenario('outdoor')">🌤 Outdoor Field</button>
            </div>

            <h2>Rocket Parameters</h2>
            <div class="param-group">
                <label for="input-psi">Air Pressure</label>
                <input type="range" id="input-psi" min="5" max="80" value="20" step="1">
                <span id="val-psi" class="param-value">20</span> PSI
                <div id="hint-psi" class="hint">More pressure = rocket goes higher! 🚀 (keep low for indoors)</div>
            </div>
            <div class="param-group">
                <label for="input-water">Water Volume</label>
                <input type="range" id="input-water" min="0" max="1.0" value="0.15" step="0.05">
                <span id="val-water" class="param-value">0.15</span> L
                <div id="hint-water" class="hint">Water pushes the rocket up — but too much makes it heavy 💧</div>
            </div>
            <div class="param-group">
                <label for="input-chute">Parachute Diameter</label>
                <input type="range" id="input-chute" min="10" max="30" value="20" step="1">
                <span id="val-chute" class="param-value">20</span> in
                <div class="hint">Bigger parachute = slower fall = more hang time! 🪂</div>
            </div>

            <div class="button-group">
                <button id="btn-launch">Launch</button>
                <button id="btn-reset">Reset</button>
            </div>

            <div class="status-bar">
                <span id="status-dot" class="status-dot ready"></span>
                <span id="out-status">READY ON PAD</span>
            </div>

            <h2>Live Telemetry</h2>
            <div class="telemetry">
                <div class="telemetry-item"><span class="telemetry-label">Altitude</span> <span id="out-alt" class="telemetry-value">0.0 ft</span></div>
                <div class="telemetry-item"><span class="telemetry-label">Peak Alt</span> <span id="out-peak" class="telemetry-value">0.0 ft</span></div>
                <div class="telemetry-item"><span class="telemetry-label">Flight Time</span> <span id="out-time" class="telemetry-value">0.00 s</span></div>
                <div class="telemetry-item"><span class="telemetry-label">Hang Time</span> <span id="out-hang" class="telemetry-value">—</span></div>
                <div class="telemetry-item"><span class="telemetry-label">Descent Rate</span> <span id="out-vrate" class="telemetry-value">—</span></div>
            </div>

            <h2>Run History <small>(best in gold)</small></h2>
            <div id="history-container">
                No runs yet — launch to begin
            </div>
        </div>

        <div class="canvas-container">
            <canvas id="simCanvas" width="800" height="600"></canvas>
            <div id="result-overlay" class="result-overlay">
                <h3>Flight Complete</h3>
                <div class="result-item"><span class="result-label">Peak Alt</span> <span id="res-peak" class="result-value">—</span></div>
                <div class="result-item"><span class="result-label">Hang Time</span> <span id="res-hang" class="result-value">—</span></div>
                <div class="result-item"><span class="result-label">Flight Time</span> <span id="res-time" class="result-value">—</span></div>
                <div class="result-item"><span class="result-label">Descent Rate</span> <span id="res-vrate" class="result-value">—</span></div>
            </div>
        </div>
    </div>
</div>

<script>
    const canvas = document.getElementById('simCanvas');
    const ctx = canvas.getContext('2d');
    const ui = {
        psi: document.getElementById('input-psi'),
        water: document.getElementById('input-water'),
        chute: document.getElementById('input-chute'),
        valPsi: document.getElementById('val-psi'),
        valWater: document.getElementById('val-water'),
        valChute: document.getElementById('val-chute'),
        alt: document.getElementById('out-alt'),
        peak: document.getElementById('out-peak'),
        time: document.getElementById('out-time'),
        hang: document.getElementById('out-hang'),
        vrate: document.getElementById('out-vrate'),
        status: document.getElementById('out-status'),
        dot: document.getElementById('status-dot'),
        btnLaunch: document.getElementById('btn-launch'),
        btnReset: document.getElementById('btn-reset'),
        overlay: document.getElementById('result-overlay'),
        resPeak: document.getElementById('res-peak'),
        resHang: document.getElementById('res-hang'),
        resTime: document.getElementById('res-time'),
        resVrate: document.getElementById('res-vrate'),
    };
    ui.psi.addEventListener('input', () => { ui.valPsi.textContent = ui.psi.value; });
    ui.water.addEventListener('input', () => { ui.valWater.textContent = parseFloat(ui.water.value).toFixed(2); });
    ui.chute.addEventListener('input', () => { ui.valChute.textContent = ui.chute.value; });

    const SCENARIOS = {
        indoor: {
            label: 'Indoor Stadium',
            psi: { min: 5, max: 40, default: 20, step: 1 },
            water: { min: 0, max: 0.5, default: 0.15, step: 0.05 },
            chute: { min: 10, max: 30, default: 20, step: 1 },
            thrustScale: 1.25,
            ceilingM: 6.1,
            ppm: 15,
        },
        outdoor: {
            label: 'Outdoor Field',
            psi: { min: 20, max: 80, default: 60, step: 1 },
            water: { min: 0, max: 1.0, default: 0.30, step: 0.05 },
            chute: { min: 10, max: 30, default: 15, step: 1 },
            thrustScale: 0.80,
            ceilingM: null,
            ppm: 6,
        },
    };
    let activeScenario = SCENARIOS.indoor;

    function setScenario(key) {
        activeScenario = SCENARIOS[key];
        const s = activeScenario;
        ['psi', 'water', 'chute'].forEach(id => {
            const cfg = s[id];
            const el = ui[id] || document.getElementById('input-' + id);
            el.min = cfg.min;
            el.max = cfg.max;
            el.step = cfg.step;
            el.value = cfg.default;
        });
        ui.valPsi.textContent = s.psi.default;
        ui.valWater.textContent = parseFloat(s.water.default).toFixed(2);
        ui.valChute.textContent = s.chute.default;
        document.getElementById('hint-psi').textContent = key === 'indoor' ? 'Keep it gentle — the ceiling is only ~20 ft! 🏟' : 'More pressure = more power! Try 60 PSI to reach ~100 ft 🚀';
        document.getElementById('hint-water').textContent = key === 'indoor' ? 'A little water goes a long way indoors 💧' : 'More water = longer burn, but heavier rocket 💧';
        document.getElementById('btn-indoor').classList.toggle('active', key === 'indoor');
        document.getElementById('btn-outdoor').classList.toggle('active', key === 'outdoor');
        reset();
    }

    const dt = 0.016;
    const GRAVITY = 9.81;
    const GROUND_OFFSET = 40;
    let PPM = activeScenario.ppm;
    let simRunning = false;
    let raf;
    let time = 0;
    let peakAlt = 0;
    let hangTime = 0;
    let hangActive = false;
    let finalDescentRate = 0;
    let rocket = { y: 0, v: 0, phase: 'ready', mEmpty: 0.05, mTotal: 0, thrustForce: 0, thrustDur: 0 };
    let payload = { y: 0, v: 0, deployed: false, swing: 0, swingV: 0 };
    const clouds = [
        { x: 120, y: 90, r: 28 }, { x: 200, y: 60, r: 20 },
        { x: 540, y: 110, r: 32 }, { x: 620, y: 75, r: 22 },
    ];
    const runHistory = [];

    function ftStr(meters) { return (meters * 3.28084).toFixed(1) + ' ft'; }

    function setStatus(text, phase) {
        ui.status.textContent = text;
        ui.dot.className = 'status-dot ' + phase;
    }

    function skyGradient(cameraY) {
        const normalised = Math.min(cameraY / (150 * PPM), 1);
        const g = ctx.createLinearGradient(0, 0, 0, canvas.height);
        const top = lerpColor([8, 8, 30], [14, 40, 90], normalised);
        const bottom = lerpColor([30, 80, 160], [90, 155, 220], 1 - normalised);
        g.addColorStop(0, `rgb(${top})`);
        g.addColorStop(1, `rgb(${bottom})`);
        return g;
    }

    function lerpColor(a, b, t) { return a.map((v, i) => Math.round(v + (b[i] - v) * t)); }

    function drawCloud(x, y, r) {
        ctx.fillStyle = 'rgba(255,255,255,0.12)';
        for (const [ox, oy, or_] of [[0,0,r],[r*0.6,-r*0.3,r*0.7],[-r*0.6,-r*0.25,r*0.65],[r*1.1,r*0.1,r*0.55],[-r*1.05,r*0.1,r*0.5]]) {
            ctx.beginPath();
            ctx.arc(x + ox, y + oy, or_, 0, Math.PI * 2);
            ctx.fill();
        }
    }

    function drawStars(cameraY) {
        const alpha = Math.min(Math.max((cameraY / PPM - 40) / 60, 0), 0.7);
        if (alpha <= 0) return;
        ctx.fillStyle = `rgba(255,255,255,${alpha})`;
        for (let i = 0; i < 60; i++) {
            const sx = ((i * 137 + 31) % canvas.width);
            const sy = ((i * 59 + 17) % (canvas.height * 0.6));
            ctx.fillRect(sx, sy, 1.5, 1.5);
        }
    }

    function drawBottle(x, y) {
        ctx.fillStyle = '#cbd5e1';
        ctx.fillRect(x - 14, y - 38, 28, 38);
        ctx.fillStyle = '#e2e8f0';
        ctx.beginPath(); ctx.moveTo(x - 14, y - 38); ctx.lineTo(x, y - 58); ctx.lineTo(x + 14, y - 38); ctx.closePath(); ctx.fill();
        if (rocket.phase === 'thrust') {
            ctx.fillStyle = 'rgba(56,189,248,0.45)';
            ctx.fillRect(x - 13, y - 16, 26, 16);
        }
        ctx.fillStyle = '#ef4444';
        ctx.beginPath(); ctx.moveTo(x - 14, y - 14); ctx.lineTo(x - 26, y + 2); ctx.lineTo(x - 14, y + 2); ctx.closePath(); ctx.fill();
        ctx.beginPath(); ctx.moveTo(x + 14, y - 14); ctx.lineTo(x + 26, y + 2); ctx.lineTo(x + 14, y + 2); ctx.closePath(); ctx.fill();
        ctx.fillStyle = '#64748b';
        ctx.fillRect(x - 5, y, 10, 6);
    }

    function drawFlames(x, y) {
        const flicker = Math.random();
        ctx.fillStyle = '#f97316';
        ctx.beginPath(); ctx.moveTo(x - 9, y + 6); ctx.lineTo(x + 9, y + 6); ctx.lineTo(x, y + 24 + flicker * 18); ctx.closePath(); ctx.fill();
        ctx.fillStyle = '#fde68a';
        ctx.beginPath(); ctx.moveTo(x - 4, y + 6); ctx.lineTo(x + 4, y + 6); ctx.lineTo(x, y + 14 + flicker * 10); ctx.closePath(); ctx.fill();
    }

    function drawPayload(x, y, chuteInches) {
        const chuteM = chuteInches * 0.0254;
        const cWidth = chuteM * PPM * 30;
        const swingOff = Math.sin(payload.swing) * 12;
        const bx = x + swingOff;
        const by = y;
        const chuteX = bx;
        const chuteY = by - 38;
        const numLines = 6;
        ctx.strokeStyle = 'rgba(148,163,184,0.7)';
        ctx.lineWidth = 0.8;
        for (let i = 0; i < numLines; i++) {
            const angle = (i / (numLines - 1)) * Math.PI;
            const rimX = chuteX + Math.cos(Math.PI - angle) * cWidth / 2;
            const rimY = chuteY + Math.sin(Math.PI - angle) * 8;
            ctx.beginPath(); ctx.moveTo(bx, by - 6); ctx.lineTo(rimX, rimY); ctx.stroke();
        }
        ctx.fillStyle = 'rgba(56,189,248,0.75)';
        ctx.strokeStyle = 'rgba(56,189,248,1)';
        ctx.lineWidth = 1.5;
        ctx.beginPath(); ctx.arc(chuteX, chuteY, cWidth / 2, Math.PI, 0); ctx.closePath(); ctx.fill(); ctx.stroke();
        ctx.strokeStyle = 'rgba(14,165,233,0.6)';
        ctx.lineWidth = 0.8;
        for (let i = 1; i < 4; i++) {
            const t = i / 4;
            const lx = chuteX + (t - 0.5) * cWidth;
            ctx.beginPath(); ctx.moveTo(lx, chuteY); ctx.lineTo(lx, chuteY + Math.sqrt(Math.pow(cWidth/2,2) - Math.pow((t-0.5)*cWidth,2)) * 0.15); ctx.stroke();
        }
        ctx.fillStyle = '#f8fafc';
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 1;
        ctx.beginPath(); ctx.arc(bx, by, 6, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    }

    function drawPeakMarker(cameraY) {
        if (peakAlt <= 0) return;
        const markerY = canvas.height - GROUND_OFFSET - (peakAlt * PPM) + cameraY;
        if (markerY < 0 || markerY > canvas.height) return;
        ctx.strokeStyle = 'rgba(251,191,36,0.6)'; ctx.lineWidth = 1; ctx.setLineDash([4, 4]);
        ctx.beginPath(); ctx.moveTo(0, markerY); ctx.lineTo(canvas.width, markerY); ctx.stroke();
        ctx.setLineDash([]);
        ctx.fillStyle = 'rgba(251,191,36,0.9)'; ctx.font = 'bold 11px monospace';
        ctx.fillText('PEAK ' + ftStr(peakAlt), canvas.width - 120, markerY - 4);
    }

    function drawCeilingLine(cameraY) {
        const cM = activeScenario.ceilingM;
        if (!cM) return;
        const cy = canvas.height - GROUND_OFFSET - (cM * PPM) + cameraY;
        if (cy < 0 || cy > canvas.height) return;
        ctx.strokeStyle = 'rgba(239,68,68,0.7)'; ctx.lineWidth = 2; ctx.setLineDash([8, 5]);
        ctx.beginPath(); ctx.moveTo(0, cy); ctx.lineTo(canvas.width, cy); ctx.stroke();
        ctx.setLineDash([]);
        ctx.fillStyle = 'rgba(239,68,68,0.9)'; ctx.font = 'bold 11px monospace';
        ctx.fillText('CEILING ~' + ftStr(cM), canvas.width - 150, cy - 4);
    }

    function render() {
        PPM = activeScenario.ppm;
        const maxY = Math.max(rocket.y, payload.deployed ? payload.y : 0);
        const cameraY = Math.max(0, maxY * PPM - canvas.height * 0.45);
        ctx.fillStyle = skyGradient(cameraY);
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        drawStars(cameraY);
        clouds.forEach(c => drawCloud(c.x, c.y + cameraY * 0.3, c.r));
        const gridStep = PPM >= 12 ? 5 : 10;
        ctx.lineWidth = 1; ctx.font = '11px monospace';
        for (let alt = 0; alt <= 300; alt += gridStep) {
            const drawY = canvas.height - GROUND_OFFSET - (alt * PPM) + cameraY;
            if (drawY < 0 || drawY > canvas.height) continue;
            ctx.strokeStyle = 'rgba(51,65,85,0.6)';
            ctx.beginPath(); ctx.moveTo(0, drawY); ctx.lineTo(canvas.width, drawY); ctx.stroke();
            ctx.fillStyle = 'rgba(100,116,139,0.8)';
            ctx.fillText((alt * 3.28084).toFixed(0) + ' ft', 8, drawY - 3);
        }
        drawPeakMarker(cameraY);
        drawCeilingLine(cameraY);
        const groundY = canvas.height - GROUND_OFFSET + cameraY;
        ctx.fillStyle = '#1e293b'; ctx.fillRect(0, groundY, canvas.width, canvas.height);
        ctx.fillStyle = '#334155'; ctx.fillRect(0, groundY, canvas.width, 3);
        const padX = canvas.width / 2;
        ctx.fillStyle = '#475569'; ctx.fillRect(padX - 40, groundY, 80, 8);
        ctx.fillStyle = '#64748b'; ctx.fillRect(padX - 3, groundY - 20, 6, 20);
        const rDrawY = canvas.height - GROUND_OFFSET - (rocket.y * PPM) + cameraY;
        drawBottle(padX, rDrawY);
        if (rocket.phase === 'thrust') drawFlames(padX, rDrawY);
        if (payload.deployed) {
            const pDrawY = canvas.height - GROUND_OFFSET - (payload.y * PPM) + cameraY;
            drawPayload(padX, pDrawY, parseFloat(ui.chute.value));
        }
    }

    function updateTelemetry() {
        const disp = Math.max(rocket.y, payload.deployed ? payload.y : 0);
        ui.alt.textContent = ftStr(disp);
        ui.peak.textContent = ftStr(peakAlt);
        ui.time.textContent = time.toFixed(2) + ' s';
        if (hangActive || (payload.deployed && payload.y <= 0 && hangTime > 0)) {
            ui.hang.textContent = hangTime.toFixed(2) + ' s';
        }
        if (payload.deployed && payload.v < 0) {
            ui.vrate.textContent = (Math.abs(payload.v) * 3.28084).toFixed(1) + ' ft/s';
        }
    }

    function showOverlay() {
        const descentFtS = (Math.abs(finalDescentRate) * 3.28084).toFixed(1);
        ui.resPeak.textContent = ftStr(peakAlt);
        ui.resHang.textContent = hangTime.toFixed(2) + ' s';
        ui.resTime.textContent = time.toFixed(2) + ' s';
        ui.resVrate.textContent = descentFtS + ' ft/s';
        ui.overlay.classList.add('visible');
    }

    function updateHistory() {
        runHistory.push({
            psi: parseFloat(ui.psi.value),
            water: parseFloat(ui.water.value).toFixed(2),
            chute: parseFloat(ui.chute.value),
            peak: peakAlt, hang: hangTime,
        });
        if (runHistory.length > 8) runHistory.shift();
        const bestIdx = runHistory.reduce((bi, r, i) => r.hang > runHistory[bi].hang ? i : bi, 0);
        const container = document.getElementById('history-container');
        container.innerHTML = '';
        const table = document.createElement('table');
        table.className = 'history-table';
        table.innerHTML = `<thead><tr> <th>#</th><th>PSI</th><th>H₂O</th><th>Chute</th><th>Peak</th><th>Hang</th> </tr></thead>`;
        const tbody = document.createElement('tbody');
        runHistory.slice().reverse().forEach((r, i) => {
            const realIdx = runHistory.length - 1 - i;
            const tr = document.createElement('tr');
            if (realIdx === bestIdx) tr.className = 'best-row';
            tr.innerHTML = `<td>${runHistory.length - i}</td> <td>${r.psi}</td> <td>${r.water}L</td> <td>${r.chute}"</td> <td>${ftStr(r.peak)}</td> <td>${r.hang.toFixed(2)}s</td>`;
            tbody.appendChild(tr);
        });
        table.appendChild(tbody);
        container.appendChild(table);
    }

    function reset() {
        cancelAnimationFrame(raf);
        simRunning = false; time = 0; peakAlt = 0; hangTime = 0; hangActive = false; finalDescentRate = 0;
        rocket = { y: 0, v: 0, phase: 'ready', mEmpty: 0.05, mTotal: 0, thrustForce: 0, thrustDur: 0 };
        payload = { y: 0, v: 0, deployed: false, swing: 0, swingV: 0 };
        ui.alt.textContent = '0.0 ft'; ui.peak.textContent = '0.0 ft'; ui.time.textContent = '0.00 s';
        ui.hang.textContent = '—'; ui.vrate.textContent = '—';
        ui.overlay.classList.remove('visible');
        ui.btnLaunch.disabled = false;
        setStatus('READY ON PAD', 'ready');
        render();
    }

    function launch() {
        if (simRunning) return;
        reset(); simRunning = true; ui.btnLaunch.disabled = true;
        const psi = parseFloat(ui.psi.value);
        const waterL = parseFloat(ui.water.value);
        rocket.mTotal = rocket.mEmpty + (waterL * 1.0);
        rocket.thrustForce = psi * activeScenario.thrustScale;
        rocket.thrustDur = waterL > 0 ? waterL * 0.6 : 0.05;
        rocket.phase = 'thrust';
        setStatus('BOOST PHASE', 'thrust');
        simLoop();
    }

    function simLoop() {
        if (!simRunning) return;
        if (rocket.phase !== 'landed') {
            let F_net = 0;
            if (rocket.phase === 'thrust') {
                F_net = rocket.thrustForce - (rocket.mTotal * GRAVITY);
                rocket.thrustDur -= dt;
                if (rocket.thrustDur <= 0) { rocket.phase = 'coast'; setStatus('COASTING TO APOGEE', 'coast'); }
            } else if (rocket.phase === 'coast') {
                const drag = 0.5 * 1.225 * rocket.v * Math.abs(rocket.v) * 0.008;
                F_net = -(rocket.mEmpty * GRAVITY) - drag;
                if (rocket.v < 0) {
                    rocket.phase = 'falling'; payload.deployed = true; payload.y = rocket.y; payload.v = 0; payload.swing = 0; payload.swingV = 0; hangActive = true;
                    setStatus('PARACHUTE DEPLOYED!', 'deploy');
                }
            } else if (rocket.phase === 'falling') {
                const drag = 0.5 * 1.225 * rocket.v * Math.abs(rocket.v) * 0.008;
                F_net = -(rocket.mEmpty * GRAVITY) + drag;
            }
            const mass = rocket.phase === 'thrust' ? rocket.mTotal : rocket.mEmpty;
            rocket.v += (F_net / mass) * dt;
            rocket.y += rocket.v * dt;
            rocket.y = Math.max(0, rocket.y);
            if (rocket.y <= 0 && rocket.phase === 'falling') { rocket.phase = 'landed'; }
        }
        if (payload.deployed && payload.y > 0) {
            const chuteInches = parseFloat(ui.chute.value);
            const chuteM = chuteInches * 0.0254;
            const area = Math.PI * Math.pow(chuteM / 2, 2);
            const mPayload = 0.005;
            const drag = 0.5 * 1.225 * (payload.v * payload.v) * 1.5 * area;
            payload.v += (-(mPayload * GRAVITY) + drag) / mPayload * dt;
            payload.y += payload.v * dt;
            payload.swingV += (-0.3 * payload.swing - 0.05 * payload.swingV) * dt;
            payload.swing += payload.swingV * dt;
            payload.swing += (Math.random() - 0.5) * 0.002;
            finalDescentRate = payload.v;
            if (payload.y <= 0) {
                payload.y = 0; payload.v = 0; hangActive = false; simRunning = false;
                setStatus('TOUCHDOWN', 'land'); updateHistory(); showOverlay(); ui.btnLaunch.disabled = false; render(); updateTelemetry(); return;
            }
        }
        if (hangActive) hangTime += dt;
        time += dt;
        const curHigh = Math.max(rocket.y, payload.deployed ? payload.y : 0);
        if (curHigh > peakAlt) peakAlt = curHigh;
        updateTelemetry(); render();
        if (rocket.phase !== 'landed' || (payload.deployed && payload.y > 0)) { raf = requestAnimationFrame(simLoop); }
    }
    ui.btnLaunch.addEventListener('click', launch);
    ui.btnReset.addEventListener('click', reset);
    setScenario('indoor');
</script>
{{< /rawhtml >}}
