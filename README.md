# water-tracker
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HydroTrack – Daily Water Tracker</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0f1e;
    --surface: #111827;
    --card: #151e30;
    --border: #1e2d45;
    --water-low: #2563eb;
    --water-mid: #0ea5e9;
    --water-full: #38bdf8;
    --accent: #06b6d4;
    --danger: #f43f5e;
    --warn: #f59e0b;
    --success: #10b981;
    --text: #e2e8f0;
    --muted: #64748b;
    --font-head: 'Syne', sans-serif;
    --font-body: 'DM Sans', sans-serif;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-body);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 24px 16px 48px;
    background-image: radial-gradient(ellipse at 20% 10%, rgba(6,182,212,0.08) 0%, transparent 50%),
                      radial-gradient(ellipse at 80% 80%, rgba(37,99,235,0.06) 0%, transparent 50%);
  }

  h1 {
    font-family: var(--font-head);
    font-size: 1.8rem;
    font-weight: 800;
    letter-spacing: -0.5px;
    background: linear-gradient(135deg, #38bdf8, #818cf8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 4px;
  }

  .subtitle {
    color: var(--muted);
    font-size: 0.85rem;
    margin-bottom: 28px;
    letter-spacing: 0.5px;
  }

  /* ── LAYOUT ── */
  .main-grid {
    display: grid;
    grid-template-columns: 240px 1fr;
    gap: 20px;
    width: 100%;
    max-width: 860px;
    align-items: start;
  }

  @media (max-width: 640px) {
    .main-grid { grid-template-columns: 1fr; }
  }

  /* ── CARD ── */
  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 20px;
  }

  .card-title {
    font-family: var(--font-head);
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 14px;
  }

  /* ── BOTTLE ── */
  .bottle-wrap {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 14px;
  }

  .bottle-svg-container {
    position: relative;
    width: 140px;
    height: 290px;
  }

  .bottle-svg-container svg {
    width: 100%;
    height: 100%;
    filter: drop-shadow(0 0 18px rgba(14,165,233,0.25));
  }

  /* Water fill animation */
  @keyframes wavey {
    0%   { d: path("M0,6 Q35,0 70,6 Q105,12 140,6 L140,80 L0,80 Z"); }
    50%  { d: path("M0,10 Q35,2 70,10 Q105,18 140,10 L140,80 L0,80 Z"); }
    100% { d: path("M0,6 Q35,0 70,6 Q105,12 140,6 L140,80 L0,80 Z"); }
  }

  @keyframes ripple {
    0%,100% { transform: scaleX(1); opacity: 0.5; }
    50% { transform: scaleX(1.04); opacity: 0.9; }
  }

  @keyframes glowPulse {
    0%,100% { filter: drop-shadow(0 0 18px rgba(14,165,233,0.25)); }
    50% { filter: drop-shadow(0 0 30px rgba(56,189,248,0.5)); }
  }

  .bottle-svg-container.full-anim {
    animation: glowPulse 1.5s ease-in-out infinite;
  }

  /* Status badge */
  .status-badge {
    display: inline-block;
    font-family: var(--font-head);
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    padding: 5px 14px;
    border-radius: 99px;
    text-transform: uppercase;
    transition: all 0.4s;
  }
  .badge-low    { background: rgba(244,63,94,0.15); color: var(--danger); border: 1px solid rgba(244,63,94,0.3); }
  .badge-mid    { background: rgba(245,158,11,0.15); color: var(--warn);  border: 1px solid rgba(245,158,11,0.3); }
  .badge-high   { background: rgba(16,185,129,0.15); color: var(--success); border: 1px solid rgba(16,185,129,0.3); }

  .pct-display {
    font-family: var(--font-head);
    font-size: 2.4rem;
    font-weight: 800;
    color: var(--water-full);
    line-height: 1;
  }

  .intake-display {
    font-size: 0.82rem;
    color: var(--muted);
    text-align: center;
    line-height: 1.5;
  }

  /* ── RIGHT PANEL ── */
  .right-panel {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  /* ── PROFILE ── */
  .form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 10px;
  }

  label {
    font-size: 0.75rem;
    color: var(--muted);
    display: block;
    margin-bottom: 4px;
    font-weight: 500;
  }

  input[type=number], input[type=text], select {
    width: 100%;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    color: var(--text);
    font-family: var(--font-body);
    font-size: 0.9rem;
    padding: 9px 12px;
    outline: none;
    transition: border-color 0.2s;
  }

  input:focus, select:focus { border-color: var(--accent); }

  .toggle-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid var(--border);
    font-size: 0.85rem;
    color: var(--text);
  }
  .toggle-row:last-child { border-bottom: none; }

  .toggle {
    position: relative;
    width: 40px;
    height: 22px;
    flex-shrink: 0;
  }
  .toggle input { opacity: 0; width: 0; height: 0; }
  .toggle-slider {
    position: absolute;
    inset: 0;
    background: var(--border);
    border-radius: 99px;
    cursor: pointer;
    transition: background 0.3s;
  }
  .toggle-slider::before {
    content: '';
    position: absolute;
    width: 16px; height: 16px;
    left: 3px; top: 3px;
    background: white;
    border-radius: 50%;
    transition: transform 0.3s;
  }
  .toggle input:checked + .toggle-slider { background: var(--accent); }
  .toggle input:checked + .toggle-slider::before { transform: translateX(18px); }

  /* ── GOAL STATS ── */
  .stats-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
  }

  .stat-box {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 12px;
    text-align: center;
  }

  .stat-val {
    font-family: var(--font-head);
    font-size: 1.2rem;
    font-weight: 700;
    color: var(--accent);
  }

  .stat-label {
    font-size: 0.68rem;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-top: 3px;
  }

  /* ── LOG DRINK ── */
  .log-row {
    display: flex;
    gap: 8px;
    align-items: flex-end;
  }

  .log-row > div { flex: 1; }

  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    padding: 10px 18px;
    border-radius: 10px;
    border: none;
    cursor: pointer;
    font-family: var(--font-head);
    font-size: 0.82rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    transition: all 0.2s;
    white-space: nowrap;
  }

  .btn-primary {
    background: linear-gradient(135deg, #0ea5e9, #2563eb);
    color: white;
  }
  .btn-primary:hover { opacity: 0.85; transform: translateY(-1px); }

  .btn-danger {
    background: rgba(244,63,94,0.15);
    color: var(--danger);
    border: 1px solid rgba(244,63,94,0.3);
    font-size: 0.75rem;
    padding: 8px 14px;
  }
  .btn-danger:hover { background: rgba(244,63,94,0.25); }

  /* quick add buttons */
  .quick-btns {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    margin-top: 8px;
  }

  .qbtn {
    font-family: var(--font-head);
    font-size: 0.72rem;
    font-weight: 700;
    padding: 5px 12px;
    border-radius: 99px;
    border: 1px solid var(--border);
    background: var(--surface);
    color: var(--muted);
    cursor: pointer;
    transition: all 0.15s;
  }
  .qbtn:hover { border-color: var(--accent); color: var(--accent); }

  /* ── LOG TABLE ── */
  .log-list {
    display: flex;
    flex-direction: column;
    gap: 6px;
    max-height: 180px;
    overflow-y: auto;
    padding-right: 4px;
  }

  .log-list::-webkit-scrollbar { width: 4px; }
  .log-list::-webkit-scrollbar-track { background: transparent; }
  .log-list::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }

  .log-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 8px 12px;
    font-size: 0.82rem;
    animation: slideIn 0.3s ease;
  }

  @keyframes slideIn {
    from { opacity: 0; transform: translateY(-6px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .log-type-water { color: var(--water-mid); }
  .log-type-coffee { color: var(--warn); }

  .log-item .time { color: var(--muted); font-size: 0.72rem; }

  .del-btn {
    background: none;
    border: none;
    color: var(--muted);
    cursor: pointer;
    font-size: 0.8rem;
    padding: 2px 5px;
    border-radius: 5px;
    transition: color 0.2s;
  }
  .del-btn:hover { color: var(--danger); }

  .empty-log {
    color: var(--muted);
    font-size: 0.82rem;
    text-align: center;
    padding: 16px;
  }

  /* ── TOAST ── */
  #toast {
    position: fixed;
    bottom: 28px;
    left: 50%;
    transform: translateX(-50%) translateY(20px);
    background: var(--card);
    border: 1px solid var(--border);
    color: var(--text);
    font-family: var(--font-body);
    font-size: 0.85rem;
    padding: 10px 22px;
    border-radius: 99px;
    opacity: 0;
    pointer-events: none;
    transition: all 0.3s;
    z-index: 999;
    white-space: nowrap;
  }
  #toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

  /* ── SCROLLBAR GLOBAL ── */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
</style>
</head>
<body>

<h1>💧 HydroTrack</h1>
<p class="subtitle">PERSONALIZED DAILY HYDRATION</p>

<div class="main-grid">

  <!-- LEFT: Bottle -->
  <div style="display:flex;flex-direction:column;gap:16px;">
    <div class="card">
      <div class="bottle-wrap">
        <div class="bottle-svg-container" id="bottleContainer">
          <svg viewBox="0 0 140 290" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <clipPath id="bottleClip">
                <!-- Bottle shape for clipping water -->
                <path d="
                  M52,0 L88,0
                  L95,22 L100,35
                  L108,50
                  L115,75
                  L118,110
                  L118,240
                  Q118,270 88,275
                  L52,275
                  Q22,270 22,240
                  L22,110
                  L25,75
                  L32,50
                  L40,35
                  L45,22 Z
                "/>
              </clipPath>
              <linearGradient id="waterGrad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#38bdf8"/>
                <stop offset="100%" stop-color="#1d4ed8"/>
              </linearGradient>
              <linearGradient id="bottleGrad" x1="0" y1="0" x2="1" y2="0">
                <stop offset="0%" stop-color="#1e2d45"/>
                <stop offset="40%" stop-color="#1a3a54"/>
                <stop offset="100%" stop-color="#0f1d2e"/>
              </linearGradient>
              <linearGradient id="highlightGrad" x1="0" y1="0" x2="1" y2="0">
                <stop offset="0%" stop-color="rgba(255,255,255,0)" />
                <stop offset="30%" stop-color="rgba(255,255,255,0.08)" />
                <stop offset="50%" stop-color="rgba(255,255,255,0.13)" />
                <stop offset="100%" stop-color="rgba(255,255,255,0)" />
              </linearGradient>
              <filter id="glow">
                <feGaussianBlur stdDeviation="3" result="blur"/>
                <feComposite in="SourceGraphic" in2="blur" operator="over"/>
              </filter>
            </defs>

            <!-- Bottle body -->
            <path d="
              M52,0 L88,0
              L95,22 L100,35
              L108,50
              L115,75
              L118,110
              L118,240
              Q118,270 88,275
              L52,275
              Q22,270 22,240
              L22,110
              L25,75
              L32,50
              L40,35
              L45,22 Z
            " fill="url(#bottleGrad)" stroke="#2d4a6e" stroke-width="1.5"/>

            <!-- Water fill (clipped to bottle shape) -->
            <g clip-path="url(#bottleClip)">
              <!-- Water rectangle -->
              <rect id="waterRect" x="0" y="275" width="140" height="275"
                    fill="url(#waterGrad)" opacity="0.9"/>
              <!-- Wave top -->
              <path id="wavePath"
                d="M0,0 Q35,-6 70,0 Q105,6 140,0 L140,20 L0,20 Z"
                fill="rgba(56,189,248,0.5)"
                style="animation: ripple 2s ease-in-out infinite;"
              />
            </g>

            <!-- Bottle highlight (glass effect) -->
            <path d="
              M52,0 L88,0
              L95,22 L100,35
              L108,50
              L115,75
              L118,110
              L118,240
              Q118,270 88,275
              L52,275
              Q22,270 22,240
              L22,110
              L25,75
              L32,50
              L40,35
              L45,22 Z
            " fill="url(#highlightGrad)"/>

            <!-- Scale lines -->
            <line x1="22" y1="165" x2="118" y2="165" stroke="#2d4a6e" stroke-width="0.8" stroke-dasharray="3,3" opacity="0.5"/>
            <line x1="22" y1="120" x2="118" y2="120" stroke="#2d4a6e" stroke-width="0.8" stroke-dasharray="3,3" opacity="0.5"/>
            <line x1="22" y1="210" x2="118" y2="210" stroke="#2d4a6e" stroke-width="0.8" stroke-dasharray="3,3" opacity="0.5"/>

            <!-- Cap -->
            <rect x="50" y="-8" width="40" height="10" rx="3" fill="#1e3a5f" stroke="#2d4a6e" stroke-width="1"/>
          </svg>
        </div>

        <div class="pct-display" id="pctDisplay">0%</div>
        <span class="status-badge badge-low" id="statusBadge">Dehydrated</span>
        <div class="intake-display" id="intakeDisplay">0 ml / 0 ml</div>
        <button class="btn btn-danger" onclick="resetDay()">↺ Reset Day</button>
      </div>
    </div>
  </div>

  <!-- RIGHT PANEL -->
  <div class="right-panel">

    <!-- Profile & Goal -->
    <div class="card">
      <div class="card-title">⚙ Your Profile & Goal</div>
      <div class="form-row">
        <div>
          <label>Weight (kg)</label>
          <input type="number" id="weight" value="60" min="30" max="200" oninput="recalcGoal()"/>
        </div>
        <div>
          <label>Height (cm)</label>
          <input type="number" id="height" value="165" min="100" max="220" oninput="recalcGoal()"/>
        </div>
      </div>

      <div class="toggle-row">
        <span>🏃 Exercised today?</span>
        <label class="toggle">
          <input type="checkbox" id="exercise" onchange="recalcGoal()"/>
          <span class="toggle-slider"></span>
        </label>
      </div>
      <div class="toggle-row">
        <span>☀️ Hot weather?</span>
        <label class="toggle">
          <input type="checkbox" id="hotweather" onchange="recalcGoal()"/>
          <span class="toggle-slider"></span>
        </label>
      </div>

      <div class="stats-row" style="margin-top:14px;">
        <div class="stat-box">
          <div class="stat-val" id="statBMI">–</div>
          <div class="stat-label">BMI</div>
        </div>
        <div class="stat-box">
          <div class="stat-val" id="statGoal">–</div>
          <div class="stat-label">Goal (ml)</div>
        </div>
        <div class="stat-box">
          <div class="stat-val" id="statRemain">–</div>
          <div class="stat-label">Remaining</div>
        </div>
      </div>
    </div>

    <!-- Log a Drink -->
    <div class="card">
      <div class="card-title">💧 Log a Drink</div>
      <div class="log-row">
        <div>
          <label>Amount (ml)</label>
          <input type="number" id="drinkAmt" value="250" min="1" max="2000"/>
        </div>
        <div>
          <label>Type</label>
          <select id="drinkType">
            <option value="water">💧 Water</option>
            <option value="coffee">☕ Coffee (−200ml)</option>
            <option value="tea">🍵 Tea (−100ml)</option>
          </select>
        </div>
        <button class="btn btn-primary" onclick="logDrink()" style="margin-top:18px;">+ Add</button>
      </div>
      <div class="quick-btns">
        <button class="qbtn" onclick="quickAdd(100)">100 ml</button>
        <button class="qbtn" onclick="quickAdd(200)">200 ml</button>
        <button class="qbtn" onclick="quickAdd(250)">250 ml</button>
        <button class="qbtn" onclick="quickAdd(500)">500 ml</button>
        <button class="qbtn" onclick="quickAdd(750)">750 ml</button>
      </div>
    </div>

    <!-- Log History -->
    <div class="card">
      <div class="card-title">📋 Today's Log</div>
      <div class="log-list" id="logList">
        <div class="empty-log">No drinks logged yet. Stay hydrated! 💧</div>
      </div>
    </div>

  </div>
</div>

<div id="toast"></div>

<script>
  let goal = 2100;
  let intake = 0;
  let logs = [];

  /* ── GOAL CALCULATION ── */
  function recalcGoal() {
    const w = parseFloat(document.getElementById('weight').value) || 60;
    const h = parseFloat(document.getElementById('height').value) || 165;
    const exercise = document.getElementById('exercise').checked;
    const hot = document.getElementById('hotweather').checked;

    // BMI = weight / (height in m)²
    const bmi = w / Math.pow(h / 100, 2);

    // Base goal: weight × 35 ml
    let base = w * 35;

    // IF exercise → +500ml
    if (exercise) base += 500;

    // IF hot weather → +15%
    if (hot) base = Math.round(base * 1.15);

    goal = Math.round(base);

    document.getElementById('statBMI').textContent = bmi.toFixed(1);
    document.getElementById('statGoal').textContent = goal;
    updateUI();
  }

  /* ── LOG DRINK ── */
  function logDrink() {
    const amt = parseInt(document.getElementById('drinkAmt').value) || 0;
    if (amt <= 0) { showToast('Enter a valid amount!'); return; }

    const type = document.getElementById('drinkType').value;
    let effective = amt;
    let penalty = 0;

    if (type === 'coffee') { penalty = 200; effective = amt - 200; }
    else if (type === 'tea') { penalty = 100; effective = amt - 100; }

    const now = new Date();
    const timeStr = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });

    logs.unshift({ type, amt, effective, penalty, time: timeStr, id: Date.now() });
    intake = Math.max(0, intake + effective);

    renderLog();
    updateUI();

    const msg = penalty > 0
      ? `Logged ${amt}ml ${type} (−${penalty}ml caffeine penalty)`
      : `Logged ${amt}ml water! 💧`;
    showToast(msg);
  }

  function quickAdd(ml) {
    document.getElementById('drinkAmt').value = ml;
    document.getElementById('drinkType').value = 'water';
    logDrink();
  }

  function deleteLog(id) {
    const entry = logs.find(l => l.id === id);
    if (!entry) return;
    intake = Math.max(0, intake - entry.effective);
    logs = logs.filter(l => l.id !== id);
    renderLog();
    updateUI();
  }

  function resetDay() {
    intake = 0;
    logs = [];
    renderLog();
    updateUI();
    showToast('Day reset. Fresh start! 🌅');
  }

  /* ── RENDER LOG ── */
  function renderLog() {
    const el = document.getElementById('logList');
    if (logs.length === 0) {
      el.innerHTML = '<div class="empty-log">No drinks logged yet. Stay hydrated! 💧</div>';
      return;
    }
    el.innerHTML = logs.map(l => {
      const icon = l.type === 'water' ? '💧' : l.type === 'coffee' ? '☕' : '🍵';
      const cls = l.type === 'water' ? 'log-type-water' : 'log-type-coffee';
      const penaltyNote = l.penalty > 0 ? ` <span style="color:var(--warn);font-size:0.7rem;">(−${l.penalty}ml)</span>` : '';
      return `
        <div class="log-item">
          <span>${icon} <span class="${cls}">${l.amt}ml ${l.type}</span>${penaltyNote}</span>
          <span style="display:flex;align-items:center;gap:8px;">
            <span class="time">${l.time}</span>
            <button class="del-btn" onclick="deleteLog(${l.id})">✕</button>
          </span>
        </div>
      `;
    }).join('');
  }

  /* ── UPDATE UI ── */
  function updateUI() {
    const pct = Math.min(100, Math.round((intake / goal) * 100));
    const remain = Math.max(0, goal - intake);

    document.getElementById('pctDisplay').textContent = pct + '%';
    document.getElementById('intakeDisplay').textContent = `${intake} ml / ${goal} ml`;
    document.getElementById('statRemain').textContent = remain;

    // Water fill: map pct 0–100 to y position in SVG (275 = empty bottom, ~30 = full)
    // Bottle runs from y≈30 (top of body) to y≈275 (bottom)
    // Water rect starts at bottom (y=275) and rises up
    const bottleTop = 30;
    const bottleBottom = 275;
    const bottleHeight = bottleBottom - bottleTop;
    const fillY = bottleBottom - (pct / 100) * bottleHeight;

    const waterRect = document.getElementById('waterRect');
    waterRect.setAttribute('y', fillY);
    waterRect.setAttribute('height', bottleBottom - fillY + 50);

    // Wave position
    const wavePath = document.getElementById('wavePath');
    wavePath.setAttribute('transform', `translate(0, ${fillY})`);

    // Color by level
    const grad = document.getElementById('waterGrad');
    if (pct <= 30) {
      grad.children[0].setAttribute('stop-color', '#3b82f6');
      grad.children[1].setAttribute('stop-color', '#1e40af');
    } else if (pct <= 70) {
      grad.children[0].setAttribute('stop-color', '#0ea5e9');
      grad.children[1].setAttribute('stop-color', '#2563eb');
    } else {
      grad.children[0].setAttribute('stop-color', '#38bdf8');
      grad.children[1].setAttribute('stop-color', '#0284c7');
    }

    // Status badge
    const badge = document.getElementById('statusBadge');
    const bottle = document.getElementById('bottleContainer');
    if (pct <= 30) {
      badge.textContent = 'Dehydrated 🔴';
      badge.className = 'status-badge badge-low';
      bottle.classList.remove('full-anim');
    } else if (pct <= 70) {
      badge.textContent = 'Getting There 🟡';
      badge.className = 'status-badge badge-mid';
      bottle.classList.remove('full-anim');
    } else {
      badge.textContent = pct >= 100 ? 'Fully Hydrated ✨' : 'Almost Full 🟢';
      badge.className = 'status-badge badge-high';
      if (pct >= 100) bottle.classList.add('full-anim');
    }
  }

  /* ── TOAST ── */
  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 2600);
  }

  // Init
  recalcGoal();
</script>
</body>
</html>
