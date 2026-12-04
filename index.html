<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#000000" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <link rel="icon" type="image/png" href="logo.png" />
  <link rel="apple-touch-icon" href="logo.png" />
  <link rel="manifest" href="manifest.json" />
  <title>JEE Focus Clock</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@600&family=Roboto:wght@400;500&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      height: 100%;
      width: 100%;
      background-color: #000000;
      color: #bdbdbd;
      font-family: 'Roboto', sans-serif;
      overflow: hidden;
    }

    .app-container {
      display: flex;
      flex-direction: column;
      height: 100dvh;
      width: 100%;
      padding: 8px 12px 16px 12px;
      justify-content: space-between;
    }

    /* Giant Stacked Digits */
    .clock-display {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      line-height: 0.86;
      font-family: 'Oswald', sans-serif;
      font-weight: 600;
      color: #bdbdbd;
      letter-spacing: -2px;
      cursor: pointer;
    }

    .digit-row {
      font-size: min(44vw, 37vh);
      text-align: center;
      width: 100%;
    }

    /* Bottom Controls Bar */
    .bottom-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      height: 54px;
      padding-top: 6px;
    }

    .pill-btn {
      background: transparent;
      border: 2px solid #e0e0e0;
      color: #e0e0e0;
      border-radius: 999px;
      height: 44px;
      padding: 0 18px;
      font-size: 14px;
      font-weight: 500;
      letter-spacing: 0.8px;
      text-transform: uppercase;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      min-width: 92px;
      transition: background 0.15s, color 0.15s;
    }

    .pill-btn:active {
      background: #e0e0e0;
      color: #000000;
    }

    .pill-btn.running {
      border-color: #ff5252;
      color: #ff5252;
    }

    .tenths {
      font-size: 28px;
      font-weight: 400;
      color: #e0e0e0;
      min-width: 34px;
      text-align: center;
      font-variant-numeric: tabular-nums;
    }

    .icon-btn {
      background: transparent;
      border: none;
      color: #ffffff;
      width: 40px;
      height: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    .icon-btn svg {
      width: 30px;
      height: 30px;
      fill: #ffffff;
    }

    /* Modals (Settings & Mode Menu) */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.85);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
      padding: 20px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      background: #141414;
      border: 1px solid #333;
      border-radius: 16px;
      width: 100%;
      max-width: 340px;
      padding: 20px;
      color: #f0f0f0;
    }

    .modal-title {
      font-size: 18px;
      font-weight: 500;
      margin-bottom: 16px;
      color: #ffffff;
    }

    .mode-option {
      width: 100%;
      padding: 14px;
      margin-bottom: 10px;
      background: #1f1f1f;
      border: 1px solid #333;
      border-radius: 10px;
      color: #fff;
      font-size: 15px;
      text-align: left;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
    }

    .mode-option.active {
      border-color: #ffffff;
      background: #292929;
    }

    .input-group {
      margin-bottom: 14px;
    }

    .input-group label {
      display: block;
      font-size: 13px;
      color: #aaa;
      margin-bottom: 6px;
    }

    .input-group input {
      width: 100%;
      background: #000;
      border: 1px solid #444;
      color: #fff;
      padding: 10px;
      border-radius: 8px;
      font-size: 16px;
    }

    .preset-row {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }

    .preset-chip {
      flex: 1;
      padding: 8px 4px;
      background: #222;
      border: 1px solid #444;
      color: #ddd;
      border-radius: 8px;
      font-size: 12px;
      cursor: pointer;
      text-align: center;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
      margin-top: 10px;
    }

    .status-badge {
      position: fixed;
      top: 6px;
      right: 12px;
      font-size: 10px;
      color: #555;
      letter-spacing: 1px;
      text-transform: uppercase;
    }
  </style>
</head>
<body>

  <div class="status-badge" id="modeBadge">STOPWATCH</div>

  <div class="app-container">
    <!-- Giant Stacked Numbers -->
    <div class="clock-display" id="clockArea" title="Tap to Start/Pause">
      <div class="digit-row" id="topDigits">00</div>
      <div class="digit-row" id="bottomDigits">00</div>
    </div>

    <!-- Bottom Bar -->
    <div class="bottom-bar">
      <button class="pill-btn" id="startBtn">START</button>
      <button class="pill-btn" id="delayBtn">DELAY</button>
      <div class="tenths" id="tenthsDisplay">.0</div>

      <!-- Gear Icon (Settings / Timer Input) -->
      <button class="icon-btn" id="settingsBtn" aria-label="Settings">
        <svg viewBox="0 0 24 24">
          <path d="M19.14,12.94c0.04-0.3,0.06-0.61,0.06-0.94c0-0.32-0.02-0.64-0.07-0.94l2.03-1.58c0.18-0.14,0.23-0.41,0.12-0.61 l-1.92-3.32c-0.12-0.22-0.37-0.29-0.59-0.22l-2.39,0.96c-0.5-0.38-1.03-0.7-1.62-0.94L14.4,2.81c-0.04-0.24-0.24-0.41-0.48-0.41 h-3.84c-0.24,0-0.43,0.17-0.47,0.41L9.25,5.35C8.66,5.59,8.12,5.92,7.63,6.29L5.24,5.33c-0.22-0.08-0.47,0-0.59,0.22L2.74,8.87 C2.62,9.08,2.66,9.34,2.86,9.48l2.03,1.58C4.84,11.36,4.8,11.69,4.8,12s0.02,0.64,0.07,0.94l-2.03,1.58 c-0.18,0.14-0.23,0.41-0.12,0.61l1.92,3.32c0.12,0.22,0.37,0.29,0.59,0.22l2.39-0.96c0.5,0.38,1.03,0.7,1.62,0.94l0.36,2.54 c0.05,0.24,0.24,0.41,0.48,0.41h3.84c0.24,0,0.44-0.17,0.47-0.41l0.36-2.54c0.59-0.24,1.13-0.56,1.62-0.94l2.39,0.96 c0.22,0.08,0.47,0,0.59-0.22l1.92-3.32c0.12-0.22,0.07-0.47-0.12-0.61L19.14,12.94z M12,15.6c-1.98,0-3.6-1.62-3.6-3.6 s1.62-3.6,3.6-3.6s3.6,1.62,3.6,3.6S13.98,15.6,12,15.6z"/>
        </svg>
      </button>

      <!-- Hamburger Menu Icon (Switch Mode) -->
      <button class="icon-btn" id="menuBtn" aria-label="Menu">
        <svg viewBox="0 0 24 24">
          <path d="M3 6h18v2.5H3V6zm0 4.75h18v2.5H3v-2.5zm0 4.75h18V18H3v-2.5z"/>
        </svg>
      </button>
    </div>
  </div>

  <!-- Mode Switch Modal (Hamburger) -->
  <div class="modal-backdrop" id="menuModal">
    <div class="modal-card">
      <div class="modal-title">Select Mode</div>
      <button class="mode-option active" id="selectStopwatch">
        <span>Stopwatch (Study Count-Up)</span>
        <span>⏱</span>
      </button>
      <button class="mode-option" id="selectTimer">
        <span>Countdown Timer (JEE/Pomodoro)</span>
        <span>⏳</span>
      </button>
      <div class="modal-actions">
        <button class="pill-btn" onclick="closeModals()">CLOSE</button>
      </div>
    </div>
  </div>

  <!-- Settings Modal (Gear) -->
  <div class="modal-backdrop" id="settingsModal">
    <div class="modal-card">
      <div class="modal-title">Timer & Delay Settings</div>

      <div class="preset-row">
        <button class="preset-chip" onclick="setTimerPreset(25)">25m Focus</button>
        <button class="preset-chip" onclick="setTimerPreset(60)">1h Mock</button>
        <button class="preset-chip" onclick="setTimerPreset(180)">3h JEE</button>
      </div>

      <div class="input-group">
        <label>Countdown Minutes</label>
        <input type="number" id="timerMinutesInput" value="60" min="1" max="999" />
      </div>

      <div class="input-group">
        <label>Start Delay (Seconds - e.g. 3s or 5s to get ready)</label>
        <input type="number" id="delaySecondsInput" value="5" min="1" max="60" />
      </div>

      <div class="modal-actions">
        <button class="pill-btn" onclick="closeModals()">CANCEL</button>
        <button class="pill-btn" id="saveSettingsBtn">SAVE</button>
      </div>
    </div>
  </div>

  <script>
    let mode = 'stopwatch';
    let isRunning = false;
    let isDelaying = false;
    let elapsedMs = 0;
    let timerDurationMs = 60 * 60 * 1000;
    let remainingMs = timerDurationMs;
    let delaySeconds = 5;
    let lastTimestamp = null;
    let rafId = null;
    let delayInterval = null;
    let wakeLock = null;

    const topDigits = document.getElementById('topDigits');
    const bottomDigits = document.getElementById('bottomDigits');
    const tenthsDisplay = document.getElementById('tenthsDisplay');
    const startBtn = document.getElementById('startBtn');
    const delayBtn = document.getElementById('delayBtn');
    const modeBadge = document.getElementById('modeBadge');

    async function requestWakeLock() {
      try {
        if ('wakeLock' in navigator && !wakeLock) {
          wakeLock = await navigator.wakeLock.request('screen');
        }
      } catch (e) {}
    }

    function releaseWakeLock() {
      if (wakeLock) {
        wakeLock.release();
        wakeLock = null;
      }
    }

    function formatTime(ms) {
      if (ms < 0) ms = 0;
      const totalSeconds = Math.floor(ms / 1000);
      const tenths = Math.floor((ms % 1000) / 100);
      const hours = Math.floor(totalSeconds / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;

      let topVal, bottomVal;
      if (hours > 0) {
        topVal = String(hours).padStart(2, '0');
        bottomVal = String(minutes).padStart(2, '0');
      } else {
        topVal = String(minutes).padStart(2, '0');
        bottomVal = String(seconds).padStart(2, '0');
      }

      topDigits.textContent = topVal;
      bottomDigits.textContent = bottomVal;
      tenthsDisplay.textContent = '.' + tenths;
    }

    function tick(timestamp) {
      if (!isRunning) return;
      if (!lastTimestamp) lastTimestamp = timestamp;
      const delta = timestamp - lastTimestamp;
      lastTimestamp = timestamp;

      if (mode === 'stopwatch') {
        elapsedMs += delta;
        formatTime(elapsedMs);
      } else {
        remainingMs -= delta;
        if (remainingMs <= 0) {
          remainingMs = 0;
          formatTime(0);
          stopClock();
          playBeep();
          return;
        }
        formatTime(remainingMs);
      }
      rafId = requestAnimationFrame(tick);
    }

    function startClock() {
      if (isRunning) return;
      clearDelay();
      isRunning = true;
      lastTimestamp = null;
      startBtn.textContent = 'PAUSE';
      startBtn.classList.add('running');
      delayBtn.textContent = 'RESET';
      requestWakeLock();
      rafId = requestAnimationFrame(tick);
    }

    function stopClock() {
      isRunning = false;
      clearDelay();
      if (rafId) cancelAnimationFrame(rafId);
      startBtn.textContent = 'START';
      startBtn.classList.remove('running');
      delayBtn.textContent = (elapsedMs > 0 || remainingMs !== timerDurationMs) ? 'RESET' : 'DELAY';
      releaseWakeLock();
    }

    function resetClock() {
      stopClock();
      elapsedMs = 0;
      remainingMs = timerDurationMs;
      formatTime(mode === 'stopwatch' ? 0 : remainingMs);
      delayBtn.textContent = 'DELAY';
    }

    function clearDelay() {
      if (delayInterval) {
        clearInterval(delayInterval);
        delayInterval = null;
      }
      isDelaying = false;
    }

    function startWithDelay() {
      if (isRunning || delayBtn.textContent === 'RESET') {
        resetClock();
        return;
      }
      if (isDelaying) {
        clearDelay();
        delayBtn.textContent = 'DELAY';
        return;
      }
      isDelaying = true;
      let count = delaySeconds;
      delayBtn.textContent = count + 'S...';
      delayInterval = setInterval(() => {
        count--;
        if (count <= 0) {
          clearDelay();
          startClock();
        } else {
          delayBtn.textContent = count + 'S...';
        }
      }, 1000);
    }

    function playBeep() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(880, ctx.currentTime);
        osc.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.6);
      } catch (e) {}
    }

    startBtn.addEventListener('click', () => {
      isRunning ? stopClock() : startClock();
    });

    document.getElementById('clockArea').addEventListener('click', () => {
      isRunning ? stopClock() : startClock();
    });

    delayBtn.addEventListener('click', startWithDelay);

    document.getElementById('menuBtn').addEventListener('click', () => {
      document.getElementById('menuModal').classList.add('open');
    });

    document.getElementById('settingsBtn').addEventListener('click', () => {
      document.getElementById('settingsModal').classList.add('open');
    });

    function closeModals() {
      document.getElementById('menuModal').classList.remove('open');
      document.getElementById('settingsModal').classList.remove('open');
    }

    document.getElementById('selectStopwatch').addEventListener('click', () => {
      mode = 'stopwatch';
      modeBadge.textContent = 'STOPWATCH';
      document.getElementById('selectStopwatch').classList.add('active');
      document.getElementById('selectTimer').classList.remove('active');
      resetClock();
      closeModals();
    });

    document.getElementById('selectTimer').addEventListener('click', () => {
      mode = 'timer';
      modeBadge.textContent = 'TIMER';
      document.getElementById('selectTimer').classList.add('active');
      document.getElementById('selectStopwatch').classList.remove('active');
      resetClock();
      closeModals();
    });

    function setTimerPreset(mins) {
      document.getElementById('timerMinutesInput').value = mins;
    }

    document.getElementById('saveSettingsBtn').addEventListener('click', () => {
      const mins = parseInt(document.getElementById('timerMinutesInput').value, 10) || 60;
      const del = parseInt(document.getElementById('delaySecondsInput').value, 10) || 5;
      timerDurationMs = mins * 60 * 1000;
      delaySeconds = del;
      if (mode === 'timer') resetClock();
      closeModals();
    });

    if ('serviceWorker' in navigator) {
      const swCode = `
        self.addEventListener('fetch', e => {
          e.respondWith(fetch(e.request).catch(() => caches.match(e.request)));
        });
      `;
      const blob = new Blob([swCode], { type: 'application/javascript' });
      navigator.serviceWorker.register(URL.createObjectURL(blob)).catch(() => {});
    }

    formatTime(0);
  </script>
</body>
</html>
