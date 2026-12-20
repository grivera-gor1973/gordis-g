<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Gordis G — PWA</title>
  <meta name="application-name" content="Gordis G" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="Gordis G" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="theme-color" content="#070b14" />
  <link rel="manifest" href="./manifest.webmanifest" />
  <style>
    :root {
      --bg-top: #070b14;
      --panel: rgba(15, 23, 42, 0.88);
      --border: rgba(148, 163, 184, 0.25);
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --gold: #facc15;
      --danger: #ef4444;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background: radial-gradient(circle at 50% 0%, #13203b 0%, var(--bg-top) 68%);
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      overflow: hidden;
      touch-action: none;
    }
    .app {
      display: flex;
      flex-direction: column;
      height: 100dvh;
      padding: max(8px, env(safe-area-inset-top)) 10px max(8px, env(safe-area-inset-bottom)) 10px;
      gap: 8px;
    }
    .hud {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 13px;
      font-weight: 700;
      backdrop-filter: blur(8px);
    }
    .hud-group { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .lvl { color: var(--accent); }
    .gems { color: var(--gold); }
    .lives { color: #f87171; }
    .actions { display: flex; gap: 6px; }
    button {
      background: #1e293b;
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 6px 10px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }
    button.primary {
      background: linear-gradient(135deg, #0284c7, #2563eb);
      border-color: #7dd3fc;
    }
    button:active { transform: scale(0.96); }
    .stage {
      position: relative;
      flex: 1;
      min-height: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 16px;
      overflow: hidden;
      border: 1px solid var(--border);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
      background: #060913;
    }
    canvas {
      width: 100%;
      height: 100%;
      object-fit: contain;
      display: block;
    }
    .overlay {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      gap: 12px;
      padding: 20px;
      background: rgba(3, 7, 18, 0.84);
      backdrop-filter: blur(5px);
    }
    .overlay.hidden { display: none; }
    .overlay h1 { margin: 0; font-size: 30px; letter-spacing: 0.6px; }
    .overlay p { margin: 0; max-width: 440px; color: var(--muted); font-size: 14px; line-height: 1.45; }
    .dpad {
      display: grid;
      grid-template-columns: repeat(3, 62px);
      grid-template-rows: repeat(2, 52px);
      gap: 6px;
      justify-content: center;
    }
    .dpad button { font-size: 18px; padding: 0; }
    .dpad .empty { visibility: hidden; pointer-events: none; }
  </style>
</head>
<body>
  <div class="app">
    <div class="hud">
      <div class="hud-group">
        <span class="lvl" id="hudLevel">Nivel 1/5</span>
        <span class="gems" id="hudGems">Gemas: 0/0</span>
        <span id="hudScore">Pts: 0</span>
        <span class="lives" id="hudLives">Vidas: 3</span>
      </div>
      <div class="actions">
        <button id="btnAudio" type="button">Audio: ON</button>
        <button id="btnPause" type="button">Pausa</button>
        <button id="btnRestart" type="button">Reiniciar</button>
      </div>
    </div>

    <div class="stage">
      <canvas id="game" width="960" height="580"></canvas>
      <div class="overlay" id="overlay">
        <h1 id="overlayTitle">Gordis G</h1>
        <p id="overlayDesc">
          Recoge las gemas de los 5 niveles. <strong>Todos los guerreros rojos son atacantes</strong>: persiguen sin tregua, marcan objetivo y embisten.
        </p>
        <button class="primary" id="btnStart" type="button" style="padding: 10px 24px; font-size: 16px;">Comenzar</button>
      </div>
    </div>

    <div class="dpad" aria-label="Controles táctiles">
      <span class="empty"></span>
      <button type="button" data-dir="up">▲</button>
      <span class="empty"></span>
      <button type="button" data-dir="left">◀</button>
      <button type="button" data-dir="down">▼</button>
      <button type="button" data-dir="right">▶</button>
    </div>
  </div>

  <script>
    (() => {
      const canvas = document.getElementById('game');
      const ctx = canvas.getContext('2d');
      const W = canvas.width;
      const H = canvas.height;

      const LEVELS = [
        { name: 'Bastión Alba',      gems: 6,  warriors: 3, playerSpeed: 325, chaseSpeed: 192, dashMult: 1.58, skyTop: '#0b1736', skyBot: '#1e293b', hillColor: '#132238' },
        { name: 'Cañón Carmesí',     gems: 8,  warriors: 4, playerSpeed: 335, chaseSpeed: 216, dashMult: 1.65, skyTop: '#1f0d1c', skyBot: '#3b1626', hillColor: '#26101d' },
        { name: 'Forja de Bronce',     gems: 10, warriors: 5, playerSpeed: 345, chaseSpeed: 238, dashMult: 1.72, skyTop: '#241509', skyBot: '#452711', hillColor: '#2b190c' },
        { name: 'Ciudadela Obsidiana', gems: 12, warriors: 6, playerSpeed: 355, chaseSpeed: 260, dashMult: 1.78, skyTop: '#091624', skyBot: '#172b42', hillColor: '#0f1d2e' },
        { name: 'Trono del Eclipse',   gems: 15, warriors: 7, playerSpeed: 370, chaseSpeed: 282, dashMult: 1.85, skyTop: '#180929', skyBot: '#34124d', hillColor: '#210b33' }
      ];

      const stars = Array.from({ length: 75 }, () => ({
        x: Math.random() * W,
        y: Math.random() * (H * 0.65),
        r: 0.8 + Math.random() * 1.9,
        speed: 6 + Math.random() * 14,
        phase: Math.random() * Math.PI * 2
      }));

      let audioCtx = null;
      let audioEnabled = true;
      function beep(freq, dur = 0.08, type = 'triangle', vol = 0.07) {
        if (!audioEnabled) return;
        try {
          if (!audioCtx) {
            const AC = window.AudioContext || window.webkitAudioContext;
            audioCtx = new AC();
          }
          if (audioCtx.state === 'suspended') audioCtx.resume();
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.value = freq;
          gain.gain.setValueAtTime(vol, audioCtx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start();
          osc.stop(audioCtx.currentTime + dur);
        } catch (_) {}
      }

      const hudLevel = document.getElementById('hudLevel');
      const hudGems = document.getElementById('hudGems');
      const hudScore = document.getElementById('hudScore');
      const hudLives = document.getElementById('hudLives');
      const overlay = document.getElementById('overlay');
      const overlayTitle = document.getElementById('overlayTitle');
      const overlayDesc = document.getElementById('overlayDesc');
      const btnStart = document.getElementById('btnStart');
      const btnPause = document.getElementById('btnPause');
      const btnRestart = document.getElementById('btnRestart');
      const btnAudio = document.getElementById('btnAudio');

      const keys = new Set();
      const touchDir = { x: 0, y: 0 };

      let state = 'menu';
      let levelIdx = 0;
      let score = 0;
      let lives = 3;
      let gemsCollected = 0;
      let lastTime = 0;
      let elapsed = 0;
      let bannerTimer = 0;
      let shakeTimer = 0;

      const player = { x: W * 0.5, y: H * 0.5, r: 16, invuln: 0, trail: [] };
      let gems = [];
      let warriors = [];
      let particles = [];

      function rand(min, max) { return min + Math.random() * (max - min); }
      function dist(ax, ay, bx, by) { return Math.hypot(bx - ax, by - ay); }

      function spawnFarPoint(minDist, pad = 48) {
        for (let i = 0; i < 50; i++) {
          const x = rand(pad, W - pad);
          const y = rand(pad, H - pad);
          if (dist(x, y, player.x, player.y) >= minDist) return { x, y };
        }
        return { x: pad, y: pad };
      }

      function spawnBurst(x, y, color, count = 10) {
        for (let i = 0; i < count; i++) {
          const a = rand(0, Math.PI * 2);
          const spd = rand(60, 220);
          particles.push({
            x, y,
            vx: Math.cos(a) * spd,
            vy: Math.sin(a) * spd,
            life: rand(0.25, 0.55),
            maxLife: 0.55,
            color,
            r: rand(2, 4.5)
          });
        }
      }

      function loadLevel(idx) {
        levelIdx = idx;
        const cfg = LEVELS[levelIdx];
        gemsCollected = 0;
        player.x = W * 0.5;
        player.y = H * 0.5;
        player.invuln = 1.1;
        player.trail = [];
        particles = [];

        gems = Array.from({ length: cfg.gems }, () => {
          const p = spawnFarPoint(110, 52);
          return { x: p.x, y: p.y, r: 10, pulse: rand(0, Math.PI * 2) };
        });

        warriors = Array.from({ length: cfg.warriors }, (_, i) => {
          const p = spawnFarPoint(240, 56);
          return {
            id: i,
            x: p.x,
            y: p.y,
            r: 19,
            vx: 0,
            vy: 0,
            mode: 'chase',
            timer: 0,
            cooldown: rand(1.0, 2.3),
            targetX: player.x,
            targetY: player.y,
            trail: [],
            speedOffset: rand(0.93, 1.14)
          };
        });

        bannerTimer = 1.7;
        updateHud();
      }

      function updateHud() {
        const cfg = LEVELS[levelIdx];
        hudLevel.textContent = `Nivel ${levelIdx + 1}/${LEVELS.length} · ${cfg.name}`;
        hudGems.textContent = `Gemas: ${gemsCollected}/${cfg.gems}`;
        hudScore.textContent = `Pts: ${score}`;
        hudLives.textContent = `Vidas: ${lives}`;
      }

      function startGame() {
        score = 0;
        lives = 3;
        loadLevel(0);
        state = 'playing';
        overlay.classList.add('hidden');
        btnPause.textContent = 'Pausa';
        beep(587, 0.12, 'triangle', 0.08);
      }

      function inputVec() {
        let x = touchDir.x;
        let y = touchDir.y;
        if (keys.has('ArrowLeft') || keys.has('KeyA')) x -= 1;
        if (keys.has('ArrowRight') || keys.has('KeyD')) x += 1;
        if (keys.has('ArrowUp') || keys.has('KeyW')) y -= 1;
        if (keys.has('ArrowDown') || keys.has('KeyS')) y += 1;
        const m = Math.hypot(x, y);
        if (m > 1) { x /= m; y /= m; }
        return { x, y };
      }

      function update(dt) {
        elapsed += dt;
        if (shakeTimer > 0) shakeTimer = Math.max(0, shakeTimer - dt);

        for (const s of stars) {
          s.x -= s.speed * dt;
          if (s.x < 0) s.x += W;
        }

        if (state !== 'playing') return;

        const cfg = LEVELS[levelIdx];
        if (bannerTimer > 0) bannerTimer = Math.max(0, bannerTimer - dt);
        if (player.invuln > 0) player.invuln = Math.max(0, player.invuln - dt);

        const v = inputVec();
        player.x += v.x * cfg.playerSpeed * dt;
        player.y += v.y * cfg.playerSpeed * dt;
        player.x = Math.max(player.r + 12, Math.min(W - player.r - 12, player.x));
        player.y = Math.max(player.r + 12, Math.min(H - player.r - 12, player.y));

        player.trail.push({ x: player.x, y: player.y, a: 0.35 });
        if (player.trail.length > 8) player.trail.shift();
        for (const t of player.trail) t.a *= 0.85;

        for (let i = gems.length - 1; i >= 0; i--) {
          const g = gems[i];
          g.pulse += dt * 5;
          if (dist(player.x, player.y, g.x, g.y) <= player.r + g.r + 3) {
            gems.splice(i, 1);
            gemsCollected += 1;
            score += 100 * (levelIdx + 1);
            spawnBurst(g.x, g.y, '#facc15', 9);
            beep(720 + gemsCollected * 35, 0.08, 'sine', 0.07);
            updateHud();
          }
        }

        if (gems.length === 0) {
          score += 350 * (levelIdx + 1);
          beep(920, 0.2, 'triangle', 0.09);
          if (levelIdx + 1 < LEVELS.length) {
            loadLevel(levelIdx + 1);
          } else {
            state = 'victory';
            overlayTitle.textContent = '¡Victoria Total!';
            overlayDesc.textContent = `Superaste los 5 niveles de Gordis G con ${score} puntos.`;
            btnStart.textContent = 'Jugar de nuevo';
            overlay.classList.remove('hidden');
          }
          return;
        }

        for (const w of warriors) {
          w.cooldown = Math.max(0, w.cooldown - dt);
          const d = dist(w.x, w.y, player.x, player.y) || 1;

          if (w.mode === 'chase') {
            const spd = cfg.chaseSpeed * w.speedOffset;
            w.vx = ((player.x - w.x) / d) * spd;
            w.vy = ((player.y - w.y) / d) * spd;
            w.x += w.vx * dt;
            w.y += w.vy * dt;

            if (d < 230 && w.cooldown <= 0) {
              w.mode = 'windup';
              w.timer = 0.32;
              w.targetX = player.x;
              w.targetY = player.y;
              beep(240, 0.09, 'sawtooth', 0.05);
            }
          } else if (w.mode === 'windup') {
            w.timer -= dt;
            w.targetX = player.x;
            w.targetY = player.y;
            if (w.timer <= 0) {
              w.mode = 'dash';
              w.timer = 0.32;
              beep(150, 0.14, 'sawtooth', 0.08);
            }
          } else if (w.mode === 'dash') {
            w.timer -= dt;
            const dx = w.targetX - w.x;
            const dy = w.targetY - w.y;
            const dd = Math.hypot(dx, dy) || 1;
            const dashSpd = cfg.chaseSpeed * cfg.dashMult;
            w.x += (dx / dd) * dashSpd * dt;
            w.y += (dy / dd) * dashSpd * dt;
            if (w.timer <= 0 || dd < 14) {
              w.mode = 'chase';
              w.cooldown = 1.8;
            }
          }

          for (const other of warriors) {
            if (other.id === w.id) continue;
            const sep = dist(w.x, w.y, other.x, other.y);
            const minSep = w.r + other.r + 6;
            if (sep > 0 && sep < minSep) {
              const push = (minSep - sep) * 0.5;
              w.x += ((w.x - other.x) / sep) * push;
              w.y += ((w.y - other.y) / sep) * push;
            }
          }

          w.x = Math.max(w.r + 10, Math.min(W - w.r - 10, w.x));
          w.y = Math.max(w.r + 10, Math.min(H - w.r - 10, w.y));

          w.trail.push({ x: w.x, y: w.y });
          if (w.trail.length > 7) w.trail.shift();

          if (player.invuln <= 0 && dist(player.x, player.y, w.x, w.y) <= player.r + w.r - 3) {
            lives -= 1;
            player.invuln = 1.5;
            shakeTimer = 0.28;
            spawnBurst(player.x, player.y, '#ef4444', 16);
            beep(130, 0.22, 'sawtooth', 0.1);
            updateHud();
            if (lives <= 0) {
              state = 'gameover';
              overlayTitle.textContent = 'Derrota';
              overlayDesc.textContent = `Caíste en el Nivel ${levelIdx + 1} con ${score} puntos.`;
              btnStart.textContent = 'Reintentar';
              overlay.classList.remove('hidden');
              return;
            }
          }
        }

        for (let i = particles.length - 1; i >= 0; i--) {
          const p = particles[i];
          p.life -= dt;
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          if (p.life <= 0) particles.splice(i, 1);
        }
      }

      function drawBackground(cfg) {
        const grad = ctx.createLinearGradient(0, 0, 0, H);
        grad.addColorStop(0, cfg.skyTop);
        grad.addColorStop(0.62, cfg.skyBot);
        grad.addColorStop(1, '#090d16');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, W, H);

        for (const s of stars) {
          const alpha = 0.35 + 0.45 * Math.sin(elapsed * 2.4 + s.phase);
          ctx.fillStyle = `rgba(248, 250, 252, ${alpha.toFixed(2)})`;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fill();
        }

        ctx.fillStyle = cfg.hillColor;
        ctx.beginPath();
        ctx.moveTo(0, H);
        for (let x = 0; x <= W; x += 80) {
          const h = H * 0.68 + Math.sin(x * 0.008 + levelIdx) * 38;
          ctx.lineTo(x, h);
        }
        ctx.lineTo(W, H);
        ctx.closePath();
        ctx.fill();

        ctx.strokeStyle = 'rgba(148, 163, 184, 0.16)';
        ctx.lineWidth = 2;
        ctx.strokeRect(10, 10, W - 20, H - 20);
      }

      function draw() {
        const cfg = LEVELS[levelIdx];
        ctx.save();
        if (shakeTimer > 0) ctx.translate(rand(-6, 6), rand(-6, 6));

        drawBackground(cfg);

        for (const g of gems) {
          const r = g.r + Math.sin(g.pulse) * 2;
          ctx.fillStyle = '#facc15';
          ctx.beginPath();
          ctx.moveTo(g.x, g.y - r);
          ctx.lineTo(g.x + r, g.y);
          ctx.lineTo(g.x, g.y + r);
          ctx.lineTo(g.x - r, g.y);
          ctx.closePath();
          ctx.fill();
        }

        for (const w of warriors) {
          if (w.mode === 'windup' || w.mode === 'dash') {
            ctx.strokeStyle = w.mode === 'dash' ? 'rgba(251,146,60,0.72)' : 'rgba(239,68,68,0.52)';
            ctx.setLineDash([7, 6]);
            ctx.beginPath();
            ctx.moveTo(w.x, w.y);
            ctx.lineTo(w.targetX, w.targetY);
            ctx.stroke();
            ctx.setLineDash([]);
          }

          for (let i = 0; i < w.trail.length; i++) {
            const t = w.trail[i];
            ctx.fillStyle = `rgba(239, 68, 68, ${(i / w.trail.length) * 0.25})`;
            ctx.beginPath();
            ctx.arc(t.x, t.y, w.r * 0.78, 0, Math.PI * 2);
            ctx.fill();
          }

          // Aura roja para que resalten de inmediato
          ctx.fillStyle = 'rgba(239, 68, 68, 0.22)';
          ctx.beginPath();
          ctx.arc(w.x, w.y, w.r + 7, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = w.mode === 'dash' ? '#ffedd5' : '#ef4444';
          ctx.beginPath();
          ctx.arc(w.x, w.y, w.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.lineWidth = 3;
          ctx.strokeStyle = '#7f1d1d';
          ctx.stroke();

          // Cuernos y visor de guerrero
          ctx.fillStyle = '#fca5a5';
          ctx.beginPath();
          ctx.moveTo(w.x - 14, w.y - 8);
          ctx.lineTo(w.x - 6, w.y - 22);
          ctx.lineTo(w.x - 2, w.y - 8);
          ctx.moveTo(w.x + 14, w.y - 8);
          ctx.lineTo(w.x + 6, w.y - 22);
          ctx.lineTo(w.x + 2, w.y - 8);
          ctx.fill();

          ctx.fillStyle = '#111827';
          ctx.fillRect(w.x - 11, w.y - 4, 22, 6);

          ctx.fillStyle = '#fde047';
          ctx.font = 'bold 14px system-ui';
          ctx.textAlign = 'center';
          ctx.fillText(w.mode === 'dash' ? '⚡' : '⚔', w.x, w.y - w.r - 12);
        }

        for (const t of player.trail) {
          ctx.fillStyle = `rgba(56, 189, 248, ${t.a * 0.45})`;
          ctx.beginPath();
          ctx.arc(t.x, t.y, player.r * 0.85, 0, Math.PI * 2);
          ctx.fill();
        }

        if (player.invuln <= 0 || Math.floor(player.invuln * 14) % 2 === 0) {
          ctx.fillStyle = '#38bdf8';
          ctx.beginPath();
          ctx.arc(player.x, player.y, player.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.lineWidth = 2.5;
          ctx.strokeStyle = '#e0f2fe';
          ctx.stroke();
        }

        for (const p of particles) {
          ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
          ctx.fillStyle = p.color;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.globalAlpha = 1;

        if (bannerTimer > 0 && state === 'playing') {
          ctx.fillStyle = 'rgba(2, 6, 23, 0.88)';
          ctx.fillRect(W * 0.5 - 195, 22, 390, 44);
          ctx.strokeStyle = '#38bdf8';
          ctx.lineWidth = 1.5;
          ctx.strokeRect(W * 0.5 - 195, 22, 390, 44);
          ctx.fillStyle = '#f8fafc';
          ctx.font = 'bold 18px system-ui';
          ctx.textAlign = 'center';
          ctx.fillText(`Nivel ${levelIdx + 1}: ${cfg.name}`, W * 0.5, 50);
        }

        ctx.restore();
      }

      function loop(now) {
        if (!lastTime) lastTime = now;
        const dt = Math.min((now - lastTime) / 1000, 0.05);
        lastTime = now;
        update(dt);
        draw();
        requestAnimationFrame(loop);
      }

      window.addEventListener('keydown', (e) => keys.add(e.code));
      window.addEventListener('keyup', (e) => keys.delete(e.code));

      const dirs = {
        up: { x: 0, y: -1 },
        down: { x: 0, y: 1 },
        left: { x: -1, y: 0 },
        right: { x: 1, y: 0 }
      };
      document.querySelectorAll('.dpad button[data-dir]').forEach((btn) => {
        const v = dirs[btn.dataset.dir];
        const setDir = (on) => { touchDir.x = on ? v.x : 0; touchDir.y = on ? v.y : 0; };
        btn.addEventListener('pointerdown', (e) => { e.preventDefault(); setDir(true); });
        btn.addEventListener('pointerup', () => setDir(false));
        btn.addEventListener('pointercancel', () => setDir(false));
        btn.addEventListener('pointerleave', () => setDir(false));
      });

      btnStart.addEventListener('click', startGame);
      btnRestart.addEventListener('click', startGame);
      btnPause.addEventListener('click', () => {
        if (state === 'playing') {
          state = 'paused';
          btnPause.textContent = 'Reanudar';
          overlayTitle.textContent = 'Pausa';
          overlayDesc.textContent = 'Toca Reanudar para seguir.';
          btnStart.textContent = 'Reanudar';
          overlay.classList.remove('hidden');
        } else if (state === 'paused') {
          state = 'playing';
          btnPause.textContent = 'Pausa';
          overlay.classList.add('hidden');
        }
      });
      btnAudio.addEventListener('click', () => {
        audioEnabled = !audioEnabled;
        btnAudio.textContent = `Audio: ${audioEnabled ? 'ON' : 'OFF'}`;
      });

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
