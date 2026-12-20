<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Gordis G — Crónica de Guerreros (PWA)</title>
  <meta name="application-name" content="Gordis G" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="Gordis G" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="theme-color" content="#050811" />
  <link rel="manifest" href="./manifest.webmanifest" />
  <style>
    :root {
      --bg-core: #050811;
      --bg-elev: #0c1324;
      --panel: rgba(10, 17, 34, 0.88);
      --panel-soft: rgba(15, 23, 42, 0.72);
      --border: rgba(148, 163, 184, 0.24);
      --border-strong: rgba(56, 189, 248, 0.45);
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #2563eb;
      --gold: #facc15;
      --gold-deep: #ca8a04;
      --crimson: #ef4444;
      --crimson-dark: #7f1d1d;
      --ok: #22c55e;
      --shadow-lg: 0 22px 60px rgba(0, 0, 0, 0.65);
    }

    *,
    *::before,
    *::after {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
    }

    html,
    body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background:
        radial-gradient(ellipse 90% 55% at 50% -10%, rgba(37, 99, 235, 0.24), transparent 70%),
        radial-gradient(ellipse 65% 45% at 85% 100%, rgba(239, 68, 68, 0.12), transparent 65%),
        var(--bg-core);
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      overflow: hidden;
      touch-action: none;
    }

    .app-shell {
      display: flex;
      flex-direction: column;
      height: 100dvh;
      max-width: 1180px;
      margin: 0 auto;
      padding: max(8px, env(safe-area-inset-top)) 12px max(8px, env(safe-area-inset-bottom)) 12px;
      gap: 8px;
    }

    .hud-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 8px 14px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
    }

    .hud-brand {
      display: flex;
      align-items: baseline;
      gap: 8px;
      margin-right: 4px;
    }

    .hud-title {
      font-size: 14px;
      font-weight: 800;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--accent);
    }

    .hud-sub {
      font-size: 11px;
      color: var(--muted);
      font-weight: 600;
    }

    .hud-metrics {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      font-size: 12.5px;
      font-weight: 700;
    }

    .metric-chip {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 4px 10px;
      border-radius: 999px;
      background: var(--panel-soft);
      border: 1px solid rgba(148, 163, 184, 0.18);
    }

    .metric-level { color: #7dd3fc; border-color: rgba(56, 189, 248, 0.35); }
    .metric-gems { color: var(--gold); border-color: rgba(250, 204, 21, 0.35); }
    .metric-score { color: #e2e8f0; }
    .metric-lives { color: #fca5a5; border-color: rgba(239, 68, 68, 0.35); }
    .metric-best { color: #86efac; border-color: rgba(34, 197, 94, 0.3); }

    .hud-actions {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    button {
      appearance: none;
      -webkit-appearance: none;
      background: linear-gradient(180deg, #1e293b 0%, #0f172a 100%);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 6px 11px;
      font-size: 12.5px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.08s ease, border-color 0.15s ease, background 0.15s ease;
    }

    button:hover {
      border-color: var(--border-strong);
    }

    button:active {
      transform: scale(0.95);
    }

    button.primary {
      background: linear-gradient(135deg, #0284c7 0%, #1d4ed8 100%);
      border-color: #7dd3fc;
      box-shadow: 0 6px 20px rgba(2, 132, 199, 0.35);
    }

    button.danger-outline {
      border-color: rgba(239, 68, 68, 0.45);
      color: #fecaca;
    }

    .arena-frame {
      position: relative;
      flex: 1;
      min-height: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 18px;
      overflow: hidden;
      border: 1px solid rgba(148, 163, 184, 0.28);
      box-shadow: var(--shadow-lg);
      background: #04070f;
    }

    canvas {
      width: 100%;
      height: 100%;
      object-fit: contain;
      display: block;
    }

    .level-strip {
      position: absolute;
      top: 10px;
      left: 12px;
      display: flex;
      gap: 5px;
      pointer-events: none;
    }

    .level-pip {
      width: 24px;
      height: 6px;
      border-radius: 999px;
      background: rgba(148, 163, 184, 0.25);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .level-pip.done { background: var(--ok); }
    .level-pip.active { background: var(--accent); box-shadow: 0 0 10px rgba(56, 189, 248, 0.8); }

    .overlay {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 22px;
      gap: 12px;
      background: radial-gradient(circle at 50% 40%, rgba(15, 23, 42, 0.78), rgba(2, 6, 23, 0.92));
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      z-index: 5;
    }

    .overlay.hidden {
      display: none;
    }

    .overlay-tag {
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--gold);
      background: rgba(250, 204, 21, 0.12);
      border: 1px solid rgba(250, 204, 21, 0.35);
      padding: 4px 12px;
      border-radius: 999px;
    }

    .overlay h1 {
      margin: 0;
      font-size: clamp(26px, 4.4vw, 38px);
      letter-spacing: 0.03em;
      text-shadow: 0 4px 20px rgba(0, 0, 0, 0.65);
    }

    .overlay p {
      margin: 0;
      max-width: 480px;
      color: #cbd5e1;
      font-size: 14px;
      line-height: 1.5;
    }

    .overlay-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 8px;
      width: 100%;
      max-width: 480px;
      margin-top: 2px;
    }

    .legend-card {
      background: rgba(15, 23, 42, 0.78);
      border: 1px solid rgba(148, 163, 184, 0.22);
      border-radius: 12px;
      padding: 8px 10px;
      font-size: 11.5px;
      color: var(--muted);
    }

    .legend-card strong {
      display: block;
      color: var(--text);
      font-size: 12.5px;
      margin-bottom: 2px;
    }

    .controls-footer {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      padding-bottom: 2px;
    }

    .dpad {
      display: grid;
      grid-template-columns: repeat(3, 64px);
      grid-template-rows: repeat(2, 50px);
      gap: 6px;
    }

    .dpad button {
      font-size: 18px;
      padding: 0;
      border-radius: 12px;
    }

    .dpad button.pressed {
      background: linear-gradient(135deg, #0284c7, #1d4ed8);
      border-color: #7dd3fc;
      transform: scale(0.95);
    }

    .dpad .spacer {
      visibility: hidden;
      pointer-events: none;
    }

    .action-pad {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .btn-surge {
      height: 106px;
      width: 96px;
      border-radius: 16px;
      background: linear-gradient(155deg, #dc2626 0%, #7f1d1d 100%);
      border-color: #fca5a5;
      color: #fff;
      font-size: 12px;
      letter-spacing: 0.04em;
      box-shadow: 0 8px 22px rgba(220, 38, 38, 0.35);
    }

    .btn-surge:disabled {
      opacity: 0.45;
      filter: grayscale(0.5);
    }

    @media (max-width: 640px) {
      .hud-sub { display: none; }
      .controls-footer { gap: 10px; }
      .dpad { grid-template-columns: repeat(3, 58px); grid-template-rows: repeat(2, 48px); }
      .btn-surge { width: 82px; height: 102px; }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="hud-bar">
      <div class="hud-brand">
        <span class="hud-title">Gordis G</span>
        <span class="hud-sub">5 Niveles · Guerreros Activos</span>
      </div>
      <div class="hud-metrics">
        <span class="metric-chip metric-level" id="hudLevel">Nivel 1/5</span>
        <span class="metric-chip metric-gems" id="hudGems">Gemas 0/0</span>
        <span class="metric-chip metric-score" id="hudScore">Pts 0</span>
        <span class="metric-chip metric-lives" id="hudLives">Vidas 3</span>
        <span class="metric-chip metric-best" id="hudBest">Récord 0</span>
      </div>
      <div class="hud-actions">
        <button id="btnAudio" type="button">Audio: ON</button>
        <button id="btnPause" type="button">Pausa</button>
        <button id="btnRestart" class="danger-outline" type="button">Reiniciar</button>
      </div>
    </header>

    <main class="arena-frame">
      <div class="level-strip" id="levelStrip" aria-hidden="true">
        <span class="level-pip active"></span>
        <span class="level-pip"></span>
        <span class="level-pip"></span>
        <span class="level-pip"></span>
        <span class="level-pip"></span>
      </div>

      <canvas id="gameCanvas" width="1024" height="620"></canvas>

      <div class="overlay" id="overlay">
        <span class="overlay-tag" id="overlayTag">Edición Profesional · PWA</span>
        <h1 id="overlayTitle">Gordis G</h1>
        <p id="overlayDesc">
          Recoge las gemas de los <strong>5 niveles</strong>. Todos los guerreros rojos son <strong>atacantes activos</strong>: persiguen sin tregua, marcan su embestida y cargan contra ti.
        </p>
        <div class="overlay-grid">
          <div class="legend-card">
            <strong>Gordis G</strong>
            Esquiva y usa Impulso (Espacio / Botón).
          </div>
          <div class="legend-card">
            <strong>Guerreros Rojos</strong>
            100% atacantes con alerta y dash.
          </div>
          <div class="legend-card">
            <strong>5 Niveles</strong>
            Más velocidad, oleadas y gemas.
          </div>
        </div>
        <button class="primary" id="btnStart" type="button" style="padding: 11px 28px; font-size: 15.5px;">
          Comenzar Batalla
        </button>
      </div>
    </main>

    <footer class="controls-footer">
      <div class="dpad" aria-label="Dirección">
        <span class="spacer"></span>
        <button type="button" data-dir="up">▲</button>
        <span class="spacer"></span>
        <button type="button" data-dir="left">◀</button>
        <button type="button" data-dir="down">▼</button>
        <button type="button" data-dir="right">▶</button>
      </div>
      <div class="action-pad">
        <button type="button" class="btn-surge" id="btnSurge">IMPULSO<br/><span id="surgeLabel">LISTO</span></button>
      </div>
    </footer>
  </div>

  <script>
    (() => {
      'use strict';

      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      const W = canvas.width;
      const H = canvas.height;

      const STORAGE_BEST_KEY = 'gordis_g_best_v5';

      // Definición de los 5 niveles progresivos con paletas profesionales
      const LEVELS = [
        {
          id: 1,
          name: 'Bastión Alba',
          gems: 6,
          warriors: 3,
          playerSpeed: 340,
          chaseSpeed: 205,
          dashMult: 1.62,
          windupSec: 0.34,
          dashSec: 0.34,
          cooldownSec: 2.1,
          skyTop: '#08142e',
          skyMid: '#13274d',
          skyBot: '#0a101d',
          farRidge: '#0f203d',
          midRidge: '#162d52',
          groundTint: '#0b1629',
          torchColor: '#38bdf8'
        },
        {
          id: 2,
          name: 'Cañón Carmesí',
          gems: 8,
          warriors: 4,
          playerSpeed: 352,
          chaseSpeed: 228,
          dashMult: 1.68,
          windupSec: 0.31,
          dashSec: 0.35,
          cooldownSec: 1.9,
          skyTop: '#1d0b18',
          skyMid: '#3a1426',
          skyBot: '#12070e',
          farRidge: '#2b101d',
          midRidge: '#42182b',
          groundTint: '#1f0b14',
          torchColor: '#fb7185'
        },
        {
          id: 3,
          name: 'Forja de Bronce',
          gems: 10,
          warriors: 5,
          playerSpeed: 364,
          chaseSpeed: 250,
          dashMult: 1.74,
          windupSec: 0.28,
          dashSec: 0.36,
          cooldownSec: 1.75,
          skyTop: '#221308',
          skyMid: '#47250e',
          skyBot: '#120a05',
          farRidge: '#331b0b',
          midRidge: '#4f2b12',
          groundTint: '#241408',
          torchColor: '#fb923c'
        },
        {
          id: 4,
          name: 'Ciudadela Obsidiana',
          gems: 12,
          warriors: 6,
          playerSpeed: 376,
          chaseSpeed: 272,
          dashMult: 1.80,
          windupSec: 0.25,
          dashSec: 0.37,
          cooldownSec: 1.6,
          skyTop: '#071522',
          skyMid: '#122c42',
          skyBot: '#050b12',
          farRidge: '#0d2133',
          midRidge: '#173854',
          groundTint: '#091826',
          torchColor: '#2dd4bf'
        },
        {
          id: 5,
          name: 'Trono del Eclipse',
          gems: 15,
          warriors: 8,
          playerSpeed: 392,
          chaseSpeed: 298,
          dashMult: 1.88,
          windupSec: 0.22,
          dashSec: 0.38,
          cooldownSec: 1.42,
          skyTop: '#160726',
          skyMid: '#341152',
          skyBot: '#090312',
          farRidge: '#240c3a',
          midRidge: '#3d1561',
          groundTint: '#190829',
          torchColor: '#c084fc'
        }
      ];

      // Estrellas de paralaje en 3 capas
      const starLayers = [
        Array.from({ length: 45 }, () => ({ x: Math.random() * W, y: Math.random() * (H * 0.62), r: 0.9, spd: 8, ph: Math.random() * 6.28 })),
        Array.from({ length: 30 }, () => ({ x: Math.random() * W, y: Math.random() * (H * 0.58), r: 1.5, spd: 16, ph: Math.random() * 6.28 })),
        Array.from({ length: 14 }, () => ({ x: Math.random() * W, y: Math.random() * (H * 0.50), r: 2.2, spd: 26, ph: Math.random() * 6.28 }))
      ];

      // Antorchas ambientales en el perímetro de la arena
      const torches = [
        { x: 58, y: 120 }, { x: W - 58, y: 120 },
        { x: 58, y: H - 110 }, { x: W - 58, y: H - 110 },
        { x: W * 0.5, y: 54 }
      ];

      // Audio Web Audio API (ligero y compatible con Safari/iOS)
      let audioCtx = null;
      let audioEnabled = true;

      function playSound(freq, duration = 0.08, type = 'triangle', gainPeak = 0.075, slideTo = null) {
        if (!audioEnabled) return;
        try {
          if (!audioCtx) {
            const AudioContextClass = window.AudioContext || window.webkitAudioContext;
            audioCtx = new AudioContextClass();
          }
          if (audioCtx.state === 'suspended') {
            audioCtx.resume();
          }
          const now = audioCtx.currentTime;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          if (slideTo !== null) {
            osc.frequency.exponentialRampToValueAtTime(Math.max(40, slideTo), now + duration);
          }
          gain.gain.setValueAtTime(0.001, now);
          gain.gain.linearRampToValueAtTime(gainPeak, now + 0.012);
          gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + duration + 0.02);
        } catch (_) {}
      }

      // Referencias DOM
      const hudLevel = document.getElementById('hudLevel');
      const hudGems = document.getElementById('hudGems');
      const hudScore = document.getElementById('hudScore');
      const hudLives = document.getElementById('hudLives');
      const hudBest = document.getElementById('hudBest');
      const levelStrip = document.getElementById('levelStrip');
      const overlay = document.getElementById('overlay');
      const overlayTag = document.getElementById('overlayTag');
      const overlayTitle = document.getElementById('overlayTitle');
      const overlayDesc = document.getElementById('overlayDesc');
      const btnStart = document.getElementById('btnStart');
      const btnPause = document.getElementById('btnPause');
      const btnRestart = document.getElementById('btnRestart');
      const btnAudio = document.getElementById('btnAudio');
      const btnSurge = document.getElementById('btnSurge');
      const surgeLabel = document.getElementById('surgeLabel');

      // Estado del juego
      const keys = new Set();
      const touchDir = { x: 0, y: 0 };

      let mode = 'menu'; // menu | playing | paused | gameover | victory
      let levelIndex = 0;
      let score = 0;
      let bestScore = Number(localStorage.getItem(STORAGE_BEST_KEY) || 0);
      let lives = 3;
      let gemsCollected = 0;
      let elapsed = 0;
      let lastTime = 0;
      let bannerTimer = 0;
      let shakeTimer = 0;
      let hitFlash = 0;

      const player = {
        x: W * 0.5,
        y: H * 0.5,
        vx: 0,
        vy: 0,
        r: 17,
        facingAngle: 0,
        invuln: 0,
        surgeTimer: 0,
        surgeCooldown: 0,
        trail: []
      };

      let gems = [];
      let warriors = [];
      let particles = [];
      let shockwaves = [];

      function rand(min, max) {
        return min + Math.random() * (max - min);
      }

      function dist(ax, ay, bx, by) {
        return Math.hypot(bx - ax, by - ay);
      }

      function clamp(val, min, max) {
        return Math.max(min, Math.min(max, val));
      }

      function spawnSafeSpot(minDistanceFromPlayer, margin = 64) {
        for (let attempt = 0; attempt < 60; attempt++) {
          const x = rand(margin, W - margin);
          const y = rand(margin + 24, H - margin);
          if (dist(x, y, player.x, player.y) >= minDistanceFromPlayer) {
            return { x, y };
          }
        }
        return { x: margin, y: margin + 24 };
      }

      function spawnParticles(x, y, color, count = 12, speedMin = 60, speedMax = 240) {
        for (let i = 0; i < count; i++) {
          const angle = rand(0, Math.PI * 2);
          const speed = rand(speedMin, speedMax);
          const life = rand(0.24, 0.62);
          particles.push({
            x,
            y,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed,
            life,
            maxLife: life,
            color,
            r: rand(2.2, 5.2)
          });
        }
      }

      function spawnShockwave(x, y, color, maxRadius = 85) {
        shockwaves.push({
          x,
          y,
          r: 12,
          maxR: maxRadius,
          alpha: 0.78,
          color
        });
      }

      function updateLevelStrip() {
        const pips = levelStrip.querySelectorAll('.level-pip');
        pips.forEach((pip, idx) => {
          pip.classList.remove('done', 'active');
          if (idx < levelIndex) pip.classList.add('done');
          else if (idx === levelIndex) pip.classList.add('active');
        });
      }

      function updateHud() {
        const cfg = LEVELS[levelIndex];
        if (score > bestScore) {
          bestScore = score;
          try {
            localStorage.setItem(STORAGE_BEST_KEY, String(bestScore));
          } catch (_) {}
        }
        hudLevel.textContent = `Nivel ${cfg.id}/5 · ${cfg.name}`;
        hudGems.textContent = `Gemas ${gemsCollected}/${cfg.gems}`;
        hudScore.textContent = `Pts ${score}`;
        hudLives.textContent = `Vidas ${lives}`;
        hudBest.textContent = `Récord ${bestScore}`;
        updateLevelStrip();
      }

      function loadLevel(idx) {
        levelIndex = clamp(idx, 0, LEVELS.length - 1);
        const cfg = LEVELS[levelIndex];

        gemsCollected = 0;
        player.x = W * 0.5;
        player.y = H * 0.5;
        player.vx = 0;
        player.vy = 0;
        player.invuln = 1.25;
        player.surgeTimer = 0;
        player.trail = [];

        particles = [];
        shockwaves = [];

        gems = Array.from({ length: cfg.gems }, (_, i) => {
          const spot = spawnSafeSpot(120, 68);
          return {
            id: i,
            x: spot.x,
            y: spot.y,
            r: 11,
            phase: rand(0, Math.PI * 2)
          };
        });

        warriors = Array.from({ length: cfg.warriors }, (_, i) => {
          const spot = spawnSafeSpot(250, 74);
          const isElite = i === 0 && levelIndex >= 1;
          return {
            id: i,
            elite: isElite,
            x: spot.x,
            y: spot.y,
            vx: 0,
            vy: 0,
            r: isElite ? 24 : 19,
            angle: 0,
            aiState: 'chase', // chase | windup | dash
            stateTimer: 0,
            dashCooldown: rand(1.0, cfg.cooldownSec),
            targetX: player.x,
            targetY: player.y,
            speedFactor: isElite ? 1.08 : rand(0.92, 1.14),
            trail: []
          };
        });

        bannerTimer = 1.9;
        spawnShockwave(player.x, player.y, cfg.torchColor, 140);
        updateHud();
      }

      function startGame() {
        score = 0;
        lives = 3;
        player.surgeCooldown = 0;
        loadLevel(0);
        mode = 'playing';
        overlay.classList.add('hidden');
        btnPause.textContent = 'Pausa';
        playSound(523, 0.11, 'triangle', 0.08, 784);
      }

      function triggerSurge() {
        if (mode !== 'playing') return;
        if (player.surgeCooldown > 0) return;

        const dir = getInputVector();
        const angle = (Math.abs(dir.x) + Math.abs(dir.y)) > 0.05
          ? Math.atan2(dir.y, dir.x)
          : player.facingAngle;

        player.facingAngle = angle;
        player.surgeTimer = 0.24;
        player.surgeCooldown = 2.6;
        player.invuln = Math.max(player.invuln, 0.35);
        player.vx = Math.cos(angle) * 760;
        player.vy = Math.sin(angle) * 760;

        spawnShockwave(player.x, player.y, '#38bdf8', 92);
        spawnParticles(player.x, player.y, '#7dd3fc', 14, 90, 260);
        playSound(360, 0.14, 'sawtooth', 0.07, 880);
      }

      function getInputVector() {
        let x = touchDir.x;
        let y = touchDir.y;
        if (keys.has('ArrowLeft') || keys.has('KeyA')) x -= 1;
        if (keys.has('ArrowRight') || keys.has('KeyD')) x += 1;
        if (keys.has('ArrowUp') || keys.has('KeyW')) y -= 1;
        if (keys.has('ArrowDown') || keys.has('KeyS')) y += 1;
        const mag = Math.hypot(x, y);
        if (mag > 1) {
          x /= mag;
          y /= mag;
        }
        return { x, y };
      }

      function updateBackground(dt) {
        for (let l = 0; l < starLayers.length; l++) {
          const layer = starLayers[l];
          for (const star of layer) {
            star.x -= star.spd * dt;
            if (star.x < -4) {
              star.x = W + 4;
              star.y = rand(18, H * 0.62);
            }
          }
        }
      }

      function updatePlayer(dt, cfg) {
        if (player.invuln > 0) player.invuln = Math.max(0, player.invuln - dt);
        if (player.surgeCooldown > 0) player.surgeCooldown = Math.max(0, player.surgeCooldown - dt);

        if (player.surgeTimer > 0) {
          player.surgeTimer = Math.max(0, player.surgeTimer - dt);
          player.x += player.vx * dt;
          player.y += player.vy * dt;
        } else {
          const input = getInputVector();
          const targetVx = input.x * cfg.playerSpeed;
          const targetVy = input.y * cfg.playerSpeed;
          const accel = 18;
          player.vx += (targetVx - player.vx) * Math.min(1, accel * dt);
          player.vy += (targetVy - player.vy) * Math.min(1, accel * dt);
          player.x += player.vx * dt;
          player.y += player.vy * dt;
          if (Math.hypot(input.x, input.y) > 0.08) {
            player.facingAngle = Math.atan2(input.y, input.x);
          }
        }

        player.x = clamp(player.x, player.r + 22, W - player.r - 22);
        player.y = clamp(player.y, player.r + 36, H - player.r - 22);

        player.trail.push({
          x: player.x,
          y: player.y,
          alpha: player.surgeTimer > 0 ? 0.65 : 0.35
        });
        if (player.trail.length > 10) player.trail.shift();
        for (const t of player.trail) t.alpha *= 0.86;

        if (player.surgeCooldown > 0) {
          btnSurge.disabled = true;
          surgeLabel.textContent = `${player.surgeCooldown.toFixed(1)}s`;
        } else {
          btnSurge.disabled = false;
          surgeLabel.textContent = 'LISTO';
        }
      }

      function updateGems(dt, cfg) {
        for (let i = gems.length - 1; i >= 0; i--) {
          const g = gems[i];
          g.phase += dt * 4.8;
          if (dist(player.x, player.y, g.x, g.y) <= player.r + g.r + 4) {
            gems.splice(i, 1);
            gemsCollected += 1;
            score += 100 * cfg.id;
            spawnParticles(g.x, g.y, '#facc15', 12, 70, 220);
            spawnShockwave(g.x, g.y, '#facc15', 46);
            playSound(660 + gemsCollected * 36, 0.09, 'sine', 0.075, 980);
            updateHud();
          }
        }

        if (gems.length === 0) {
          score += 350 * cfg.id;
          updateHud();
          playSound(784, 0.22, 'triangle', 0.09, 1174);

          if (levelIndex + 1 < LEVELS.length) {
            loadLevel(levelIndex + 1);
          } else {
            mode = 'victory';
            overlayTag.textContent = 'Campaña Completada';
            overlayTitle.textContent = '¡Victoria en Gordis G!';
            overlayDesc.textContent = `Superaste los 5 niveles con ${score} puntos (Récord: ${bestScore}).`;
            btnStart.textContent = 'Jugar de nuevo';
            overlay.classList.remove('hidden');
          }
        }
      }

      function updateWarriors(dt, cfg) {
        for (const w of warriors) {
          w.dashCooldown = Math.max(0, w.dashCooldown - dt);
          const dx = player.x - w.x;
          const dy = player.y - w.y;
          const distance = Math.hypot(dx, dy) || 1;
          w.angle = Math.atan2(dy, dx);

          if (w.aiState === 'chase') {
            const speed = cfg.chaseSpeed * w.speedFactor;
            w.vx = (dx / distance) * speed;
            w.vy = (dy / distance) * speed;
            w.x += w.vx * dt;
            w.y += w.vy * dt;

            if (distance < 275 && w.dashCooldown <= 0) {
              w.aiState = 'windup';
              w.stateTimer = cfg.windupSec;
              w.targetX = player.x;
              w.targetY = player.y;
              playSound(240, 0.09, 'sawtooth', 0.05, 310);
            }
          } else if (w.aiState === 'windup') {
            w.stateTimer -= dt;
            w.targetX = player.x;
            w.targetY = player.y;
            if (w.stateTimer <= 0) {
              w.aiState = 'dash';
              w.stateTimer = cfg.dashSec;
              spawnShockwave(w.x, w.y, '#ef4444', 58);
              playSound(170, 0.14, 'sawtooth', 0.075, 95);
            }
          } else if (w.aiState === 'dash') {
            w.stateTimer -= dt;
            const tdx = w.targetX - w.x;
            const tdy = w.targetY - w.y;
            const tdist = Math.hypot(tdx, tdy) || 1;
            const dashSpeed = cfg.chaseSpeed * cfg.dashMult * (w.elite ? 1.08 : 1);
            w.x += (tdx / tdist) * dashSpeed * dt;
            w.y += (tdy / tdist) * dashSpeed * dt;

            if (w.stateTimer <= 0 || tdist < 14) {
              w.aiState = 'chase';
              w.dashCooldown = cfg.cooldownSec * (w.elite ? 0.82 : 1);
            }
          }

          // Separación entre guerreros para mantener legibilidad
          for (const other of warriors) {
            if (other.id === w.id) continue;
            const sep = dist(w.x, w.y, other.x, other.y);
            const minSep = w.r + other.r + 8;
            if (sep > 0 && sep < minSep) {
              const push = (minSep - sep) * 0.55;
              w.x += ((w.x - other.x) / sep) * push;
              w.y += ((w.y - other.y) / sep) * push;
            }
          }

          w.x = clamp(w.x, w.r + 20, W - w.r - 20);
          w.y = clamp(w.y, w.r + 34, H - w.r - 20);

          w.trail.push({ x: w.x, y: w.y });
          if (w.trail.length > 7) w.trail.shift();

          // Colisión con Gordis G
          if (player.invuln <= 0 && dist(player.x, player.y, w.x, w.y) <= player.r + w.r - 3) {
            lives -= 1;
            player.invuln = 1.55;
            shakeTimer = 0.32;
            hitFlash = 0.32;
            spawnParticles(player.x, player.y, '#ef4444', 20, 90, 290);
            spawnShockwave(player.x, player.y, '#ef4444', 96);
            playSound(140, 0.24, 'sawtooth', 0.1, 65);
            updateHud();

            if (lives <= 0) {
              mode = 'gameover';
              overlayTag.textContent = 'Derrota en Combate';
              overlayTitle.textContent = 'Fin de la Partida';
              overlayDesc.textContent = `Caíste en el Nivel ${cfg.id} (${cfg.name}) con ${score} puntos.`;
              btnStart.textContent = 'Reintentar';
              overlay.classList.remove('hidden');
              return;
            }
          }
        }
      }

      function updateEffects(dt) {
        if (bannerTimer > 0) bannerTimer = Math.max(0, bannerTimer - dt);
        if (shakeTimer > 0) shakeTimer = Math.max(0, shakeTimer - dt);
        if (hitFlash > 0) hitFlash = Math.max(0, hitFlash - dt);

        for (let i = particles.length - 1; i >= 0; i--) {
          const p = particles[i];
          p.life -= dt;
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          p.vx *= 0.94;
          p.vy *= 0.94;
          if (p.life <= 0) particles.splice(i, 1);
        }

        for (let i = shockwaves.length - 1; i >= 0; i--) {
          const s = shockwaves[i];
          s.r += (s.maxR - s.r) * Math.min(1, 9 * dt) + 55 * dt;
          s.alpha -= 1.85 * dt;
          if (s.alpha <= 0 || s.r >= s.maxR) shockwaves.splice(i, 1);
        }
      }

      function update(dt) {
        elapsed += dt;
        updateBackground(dt);

        if (mode !== 'playing') return;

        const cfg = LEVELS[levelIndex];
        updatePlayer(dt, cfg);
        updateGems(dt, cfg);
        if (mode === 'playing') {
          updateWarriors(dt, cfg);
        }
        updateEffects(dt);
      }

      function drawProfessionalBackground(cfg) {
        const sky = ctx.createLinearGradient(0, 0, 0, H);
        sky.addColorStop(0, cfg.skyTop);
        sky.addColorStop(0.56, cfg.skyMid);
        sky.addColorStop(1, cfg.skyBot);
        ctx.fillStyle = sky;
        ctx.fillRect(0, 0, W, H);

        // Estrellas en 3 capas
        for (let l = 0; l < starLayers.length; l++) {
          const baseAlpha = 0.25 + l * 0.22;
          for (const star of starLayers[l]) {
            const twinkle = baseAlpha + 0.3 * Math.sin(elapsed * 2.5 + star.ph);
            ctx.fillStyle = `rgba(248, 250, 252, ${clamp(twinkle, 0.08, 0.95).toFixed(2)})`;
            ctx.beginPath();
            ctx.arc(star.x, star.y, star.r, 0, Math.PI * 2);
            ctx.fill();
          }
        }

        // Cordilleras lejanas
        ctx.fillStyle = cfg.farRidge;
        ctx.beginPath();
        ctx.moveTo(0, H);
        for (let x = 0; x <= W + 60; x += 60) {
          const y = H * 0.62 + Math.sin(x * 0.007 + levelIndex * 1.2) * 44;
          ctx.lineTo(x, y);
        }
        ctx.lineTo(W, H);
        ctx.closePath();
        ctx.fill();

        // Cordilleras medias
        ctx.fillStyle = cfg.midRidge;
        ctx.beginPath();
        ctx.moveTo(0, H);
        for (let x = 0; x <= W + 50; x += 50) {
          const y = H * 0.74 + Math.cos(x * 0.011 - levelIndex * 0.8) * 32;
          ctx.lineTo(x, y);
        }
        ctx.lineTo(W, H);
        ctx.closePath();
        ctx.fill();

        // Suelo táctico de la arena
        const floorGrad = ctx.createLinearGradient(0, 28, 0, H);
        floorGrad.addColorStop(0, 'rgba(15, 23, 42, 0.42)');
        floorGrad.addColorStop(1, cfg.groundTint);
        ctx.fillStyle = floorGrad;
        ctx.fillRect(18, 32, W - 36, H - 48);

        // Cuadrícula sutil
        ctx.strokeStyle = 'rgba(148, 163, 184, 0.08)';
        ctx.lineWidth = 1;
        for (let x = 58; x < W - 20; x += 64) {
          ctx.beginPath();
          ctx.moveTo(x, 34);
          ctx.lineTo(x, H - 18);
          ctx.stroke();
        }
        for (let y = 74; y < H - 18; y += 64) {
          ctx.beginPath();
          ctx.moveTo(20, y);
          ctx.lineTo(W - 20, y);
          ctx.stroke();
        }

        // Antorchas ambientales
        for (const t of torches) {
          const flicker = 0.78 + 0.22 * Math.sin(elapsed * 14 + t.x);
          const glow = ctx.createRadialGradient(t.x, t.y, 2, t.x, t.y, 58 * flicker);
          glow.addColorStop(0, cfg.torchColor + '66');
          glow.addColorStop(1, 'rgba(0,0,0,0)');
          ctx.fillStyle = glow;
          ctx.beginPath();
          ctx.arc(t.x, t.y, 58 * flicker, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = '#f8fafc';
          ctx.beginPath();
          ctx.arc(t.x, t.y, 4.2 * flicker, 0, Math.PI * 2);
          ctx.fill();
        }

        // Borde iluminado
        ctx.strokeStyle = 'rgba(148, 163, 184, 0.26)';
        ctx.lineWidth = 2;
        ctx.strokeRect(18, 32, W - 36, H - 48);
      }

      function drawGems() {
        for (const g of gems) {
          const pulse = Math.sin(g.phase) * 2.2;
          const r = g.r + pulse;

          const halo = ctx.createRadialGradient(g.x, g.y, 2, g.x, g.y, r * 2.2);
          halo.addColorStop(0, 'rgba(250, 204, 21, 0.45)');
          halo.addColorStop(1, 'rgba(250, 204, 21, 0)');
          ctx.fillStyle = halo;
          ctx.beginPath();
          ctx.arc(g.x, g.y, r * 2.2, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = '#facc15';
          ctx.strokeStyle = '#fef08a';
          ctx.lineWidth = 1.6;
          ctx.beginPath();
          ctx.moveTo(g.x, g.y - r);
          ctx.lineTo(g.x + r * 0.85, g.y);
          ctx.lineTo(g.x, g.y + r);
          ctx.lineTo(g.x - r * 0.85, g.y);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
        }
      }

      function drawWarriors() {
        for (const w of warriors) {
          // Línea de mira al cargar o embestir
          if (w.aiState === 'windup' || w.aiState === 'dash') {
            ctx.save();
            ctx.strokeStyle = w.aiState === 'dash' ? 'rgba(251, 146, 60, 0.85)' : 'rgba(239, 68, 68, 0.62)';
            ctx.lineWidth = w.aiState === 'dash' ? 2.8 : 1.8;
            ctx.setLineDash([9, 7]);
            ctx.beginPath();
            ctx.moveTo(w.x, w.y);
            ctx.lineTo(w.targetX, w.targetY);
            ctx.stroke();
            ctx.restore();
          }

          // Estela de combate
          for (let i = 0; i < w.trail.length; i++) {
            const pt = w.trail[i];
            const ratio = (i + 1) / w.trail.length;
            ctx.fillStyle = w.elite
              ? `rgba(245, 158, 11, ${ratio * 0.24})`
              : `rgba(239, 68, 68, ${ratio * 0.26})`;
            ctx.beginPath();
            ctx.arc(pt.x, pt.y, w.r * 0.78, 0, Math.PI * 2);
            ctx.fill();
          }

          // Aura agresiva
          ctx.fillStyle = w.aiState === 'dash'
            ? 'rgba(251, 146, 60, 0.34)'
            : 'rgba(239, 68, 68, 0.22)';
          ctx.beginPath();
          ctx.arc(w.x, w.y, w.r + 8, 0, Math.PI * 2);
          ctx.fill();

          // Cuerpo del guerrero rojo
          ctx.fillStyle = w.aiState === 'dash' ? '#ffedd5' : (w.elite ? '#dc2626' : '#ef4444');
          ctx.strokeStyle = w.elite ? '#facc15' : '#7f1d1d';
          ctx.lineWidth = w.elite ? 3.5 : 3;
          ctx.beginPath();
          ctx.arc(w.x, w.y, w.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();

          // Cuernos de guerrero
          ctx.fillStyle = '#fca5a5';
          ctx.beginPath();
          ctx.moveTo(w.x - w.r * 0.72, w.y - w.r * 0.35);
          ctx.lineTo(w.x - w.r * 0.32, w.y - w.r * 1.25);
          ctx.lineTo(w.x - w.r * 0.08, w.y - w.r * 0.35);
          ctx.moveTo(w.x + w.r * 0.72, w.y - w.r * 0.35);
          ctx.lineTo(w.x + w.r * 0.32, w.y - w.r * 1.25);
          ctx.lineTo(w.x + w.r * 0.08, w.y - w.r * 0.35);
          ctx.closePath();
          ctx.fill();

          // Visera oscura
          ctx.fillStyle = '#0f172a';
          ctx.fillRect(w.x - w.r * 0.58, w.y - 4, w.r * 1.16, 7);

          // Indicador de ataque
          ctx.fillStyle = '#fde047';
          ctx.font = 'bold 14px system-ui';
          ctx.textAlign = 'center';
          const icon = w.aiState === 'dash' ? '⚡' : (w.elite ? '👑' : '⚔');
          ctx.fillText(icon, w.x, w.y - w.r - 12);
        }
      }

      function drawPlayer() {
        for (const t of player.trail) {
          ctx.fillStyle = `rgba(56, 189, 248, ${(t.alpha * 0.45).toFixed(2)})`;
          ctx.beginPath();
          ctx.arc(t.x, t.y, player.r * 0.85, 0, Math.PI * 2);
          ctx.fill();
        }

        if (player.invuln > 0 && Math.floor(player.invuln * 14) % 2 === 0) {
          return;
        }

        // Escudo / halo de Gordis G
        ctx.strokeStyle = player.surgeTimer > 0 ? '#fef08a' : 'rgba(125, 211, 252, 0.55)';
        ctx.lineWidth = player.surgeTimer > 0 ? 3.5 : 2;
        ctx.beginPath();
        ctx.arc(player.x, player.y, player.r + 5, 0, Math.PI * 2);
        ctx.stroke();

        ctx.fillStyle = '#38bdf8';
        ctx.strokeStyle = '#e0f2fe';
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        ctx.arc(player.x, player.y, player.r, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        // Puntero direccional
        const tipX = player.x + Math.cos(player.facingAngle) * (player.r + 9);
        const tipY = player.y + Math.sin(player.facingAngle) * (player.r + 9);
        ctx.fillStyle = '#f8fafc';
        ctx.beginPath();
        ctx.arc(tipX, tipY, 4.5, 0, Math.PI * 2);
        ctx.fill();
      }

      function drawEffectsAndBanner(cfg) {
        for (const s of shockwaves) {
          ctx.save();
          ctx.globalAlpha = clamp(s.alpha, 0, 1);
          ctx.strokeStyle = s.color;
          ctx.lineWidth = 3;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();
        }

        for (const p of particles) {
          ctx.save();
          ctx.globalAlpha = clamp(p.life / p.maxLife, 0, 1);
          ctx.fillStyle = p.color;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }

        if (hitFlash > 0) {
          ctx.fillStyle = `rgba(239, 68, 68, ${(hitFlash * 0.55).toFixed(2)})`;
          ctx.fillRect(0, 0, W, H);
        }

        if (bannerTimer > 0 && mode === 'playing') {
          const alpha = clamp(bannerTimer / 0.6, 0, 1);
          ctx.save();
          ctx.globalAlpha = alpha;
          ctx.fillStyle = 'rgba(2, 6, 23, 0.88)';
          ctx.strokeStyle = '#38bdf8';
          ctx.lineWidth = 1.8;
          ctx.fillRect(W * 0.5 - 220, 44, 440, 48);
          ctx.strokeRect(W * 0.5 - 220, 44, 440, 48);
          ctx.fillStyle = '#f8fafc';
          ctx.font = 'bold 19px system-ui';
          ctx.textAlign = 'center';
          ctx.fillText(`Nivel ${cfg.id}/5 · ${cfg.name} (${cfg.warriors} Guerreros)`, W * 0.5, 74);
          ctx.restore();
        }
      }

      function render() {
        const cfg = LEVELS[levelIndex];
        ctx.save();
        if (shakeTimer > 0) {
          ctx.translate(rand(-7, 7), rand(-7, 7));
        }

        drawProfessionalBackground(cfg);
        drawGems();
        drawWarriors();
        drawPlayer();
        drawEffectsAndBanner(cfg);

        ctx.restore();
      }

      function loop(timestamp) {
        if (!lastTime) lastTime = timestamp;
        const dt = Math.min((timestamp - lastTime) / 1000, 0.05);
        lastTime = timestamp;

        update(dt);
        render();
        requestAnimationFrame(loop);
      }

      // Controles de teclado
      window.addEventListener('keydown', (e) => {
        keys.add(e.code);
        if (e.code === 'Space') {
          e.preventDefault();
          triggerSurge();
        }
      });
      window.addEventListener('keyup', (e) => keys.delete(e.code));

      // Controles táctiles D-pad
      const dirVectors = {
        up: { x: 0, y: -1 },
        down: { x: 0, y: 1 },
        left: { x: -1, y: 0 },
        right: { x: 1, y: 0 }
      };

      document.querySelectorAll('.dpad button[data-dir]').forEach((btn) => {
        const vec = dirVectors[btn.dataset.dir];
        const setState = (active) => {
          touchDir.x = active ? vec.x : 0;
          touchDir.y = active ? vec.y : 0;
          btn.classList.toggle('pressed', active);
        };
        btn.addEventListener('pointerdown', (e) => { e.preventDefault(); setState(true); });
        btn.addEventListener('pointerup', () => setState(false));
        btn.addEventListener('pointercancel', () => setState(false));
        btn.addEventListener('pointerleave', () => setState(false));
      });

      btnSurge.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        triggerSurge();
      });

      btnStart.addEventListener('click', startGame);
      btnRestart.addEventListener('click', startGame);

      btnPause.addEventListener('click', () => {
        if (mode === 'playing') {
          mode = 'paused';
          btnPause.textContent = 'Reanudar';
          overlayTag.textContent = 'Juego Pausado';
          overlayTitle.textContent = 'Pausa';
          overlayDesc.textContent = 'Toca Reanudar para seguir enfrentando a los guerreros.';
          btnStart.textContent = 'Reanudar';
          overlay.classList.remove('hidden');
        } else if (mode === 'paused') {
          mode = 'playing';
          btnPause.textContent = 'Pausa';
          overlay.classList.add('hidden');
        }
      });

      btnAudio.addEventListener('click', () => {
        audioEnabled = !audioEnabled;
        btnAudio.textContent = `Audio: ${audioEnabled ? 'ON' : 'OFF'}`;
      });

      // Registro de Service Worker PWA
      if ('serviceWorker' in navigator) {
        window.addEventListener('load', () => {
          navigator.serviceWorker.register('./sw.js').catch(() => {});
        });
      }

      loadLevel(0);
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
