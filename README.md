<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Gordis G</title>

    <meta name="application-name" content="Gordis G">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Gordis G">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#1a1a2e">

    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='28' fill='%2316213e'/%3E%3Ccircle cx='64' cy='64' r='38' fill='%2300d2ff' fill-opacity='0.2'/%3E%3Ctext x='64' y='82' font-size='56' text-anchor='middle' fill='%2300ff88'%3E%E2%9A%A1%3C/text%3E%3C/svg%3E">
    <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='28' fill='%2316213e'/%3E%3Ccircle cx='64' cy='64' r='38' fill='%2300d2ff' fill-opacity='0.2'/%3E%3Ctext x='64' y='82' font-size='56' text-anchor='middle' fill='%2300ff88'%3E%E2%9A%A1%3C/text%3E%3C/svg%3E">

    <style>
        body {
            background-color: #1a1a2e;
            color: white;
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 15px;
            padding-top: env(safe-area-inset-top);
            padding-bottom: env(safe-area-inset-bottom);
            touch-action: none;
            -webkit-user-select: none;
            user-select: none;
        }
        h2 {
            margin: 4px 0 8px 0;
        }
        .hud {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 8px 10px;
            font-size: 0.9rem;
            font-weight: bold;
            margin-bottom: 6px;
            max-width: 360px;
        }
        #record {
            color: #ffd166;
        }
        #nivelWrap {
            color: #00d2ff;
        }
        .btn-hud {
            background-color: #0f3460;
            color: white;
            border: 1px solid #00d2ff;
            border-radius: 8px;
            padding: 4px 10px;
            font-size: 0.9rem;
            font-weight: bold;
            cursor: pointer;
        }
        .estado-powerups {
            min-height: 22px;
            font-size: 0.9rem;
            font-weight: bold;
            margin-bottom: 8px;
            color: #ffd166;
            text-align: center;
        }
        .contenedor-juego {
            position: relative;
            width: 360px;
            max-width: 100%;
        }
        canvas {
            display: block;
            width: 100%;
            height: auto;
            background-color: #16213e;
            border: 3px solid #00d2ff;
            border-radius: 12px;
            box-sizing: border-box;
        }
        #pantallaInicio {
            position: absolute;
            inset: 0;
            background-color: rgba(15, 23, 42, 0.94);
            border-radius: 12px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 18px;
            text-align: center;
            box-sizing: border-box;
        }
        #pantallaInicio h3 {
            margin: 0 0 4px 0;
            font-size: 1.4rem;
            color: #00d2ff;
        }
        #pantallaInicio p {
            margin: 0 0 12px 0;
            font-size: 0.88rem;
            color: #cbd5e1;
        }
        .etiqueta-grupo {
            width: 100%;
            text-align: left;
            font-size: 0.78rem;
            font-weight: bold;
            color: #94a3b8;
            text-transform: uppercase;
            margin-bottom: 5px;
        }
        .selector-grupo {
            display: flex;
            gap: 8px;
            width: 100%;
            margin-bottom: 12px;
        }
        .btn-opcion {
            flex: 1;
            padding: 9px 6px;
            border-radius: 10px;
            border: 2px solid #334155;
            background-color: #1e293b;
            color: #e2e8f0;
            font-weight: bold;
            cursor: pointer;
            font-size: 0.85rem;
        }
        .btn-opcion.activo {
            border-color: #00d2ff;
            background-color: #0f3460;
            color: #ffffff;
        }
        #btnJugar {
            margin-top: 4px;
            padding: 11px 24px;
            border-radius: 10px;
            border: none;
            background-color: #00ff88;
            color: #0f172a;
            font-weight: bold;
            font-size: 0.95rem;
            cursor: pointer;
        }
        .controles-tactiles {
            display: flex;
            gap: 10px;
            width: 360px;
            max-width: 100%;
            margin-top: 10px;
        }
        .btn-control {
            flex: 1;
            padding: 12px 8px;
            border-radius: 10px;
            border: 1px solid #00d2ff;
            background-color: #0f3460;
            color: white;
            font-weight: bold;
            font-size: 0.95rem;
            cursor: pointer;
        }
        .btn-control:active {
            background-color: #00d2ff;
            color: #0f172a;
        }
    </style>
</head>
<body>
    <h2>Gordis G</h2>

    <div class="hud">
        <span>Puntos: <span id="puntos">0</span></span>
        <span id="nivelWrap">Nivel: <span id="nivel">1</span></span>
        <span id="record">Récord: <span id="mejorPuntaje">0</span></span>
        <button type="button" class="btn-hud" id="btnPausa" aria-label="Pausa">⏸</button>
        <button type="button" class="btn-hud" id="btnSonido" aria-label="Sonido">🔊</button>
    </div>

    <div class="estado-powerups" id="estadoPowerups"></div>

    <div class="contenedor-juego">
        <canvas id="lienzo" width="360" height="320"></canvas>

        <div id="pantallaInicio">
            <h3 id="tituloOverlay">Gordis G</h3>
            <p id="subtituloOverlay">Gemas (+10), doradas (+25), escudos y esquiva bloques rojos.</p>

            <div class="etiqueta-grupo">Velocidad</div>
            <div class="selector-grupo" id="grupoVelocidad">
                <button type="button" class="btn-opcion activo" data-vel="2.5">Suave</button>
                <button type="button" class="btn-opcion" data-vel="3.7">Media</button>
                <button type="button" class="btn-opcion" data-vel="5.0">Rápida</button>
            </div>

            <button type="button" id="btnJugar">Comenzar</button>
        </div>
    </div>

    <div class="controles-tactiles">
        <button type="button" class="btn-control" id="btnIzq">◀ Izquierda</button>
        <button type="button" class="btn-control" id="btnDer">Derecha ▶</button>
    </div>

    <script>
        (function () {
            const lienzo = document.getElementById("lienzo");
            const ctx = lienzo.getContext("2d");
            const puntosEl = document.getElementById("puntos");
            const nivelEl = document.getElementById("nivel");
            const mejorEl = document.getElementById("mejorPuntaje");
            const estadoPowerupsEl = document.getElementById("estadoPowerups");
            const pantallaInicio = document.getElementById("pantallaInicio");
            const tituloOverlay = document.getElementById("tituloOverlay");
            const subtituloOverlay = document.getElementById("subtituloOverlay");
            const btnJugar = document.getElementById("btnJugar");
            const btnPausa = document.getElementById("btnPausa");
            const btnSonido = document.getElementById("btnSonido");
            const btnIzq = document.getElementById("btnIzq");
            const btnDer = document.getElementById("btnDer");
            const botonesVel = document.querySelectorAll("#grupoVelocidad .btn-opcion");

            let sonidoActivo = true;
            let velocidadBase = 2.5;
            let jugando = false;
            let pausado = false;
            let puntos = 0;
            let nivel = 1;
            let mejorPuntaje = parseInt(localStorage.getItem("gordis_g_record") || "0", 10) || 0;
            let escudoFrames = 0;
            let temblorFrames = 0;
            let cuadroActual = 0;
            let idAnimacion = null;
            let audioCtx = null;

            mejorEl.textContent = mejorPuntaje;

            const jugador = {
                x: lienzo.width / 2 - 22,
                y: lienzo.height - 34,
                w: 44,
                h: 20,
                vx: 0,
                vel: 5.5
            };

            let elementos = [];
            let particulas = [];

            function asegurarAudio() {
                if (!sonidoActivo) return null;
                try {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (!AudioCtx) return null;
                    if (!audioCtx) {
                        audioCtx = new AudioCtx();
                    }
                    if (audioCtx.state === "suspended") {
                        audioCtx.resume();
                    }
                    return audioCtx;
                } catch (e) {
                    return null;
                }
            }

            function beep(frecuencia, duracion, tipo = "sine") {
                if (!sonidoActivo) return;
                const ac = asegurarAudio();
                if (!ac) return;
                try {
                    const osc = ac.createOscillator();
                    const gain = ac.createGain();
                    osc.type = tipo;
                    osc.frequency.value = frecuencia;
                    gain.gain.setValueAtTime(0.08, ac.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.001, ac.currentTime + duracion);
                    osc.connect(gain);
                    gain.connect(ac.destination);
                    osc.start();
                    osc.stop(ac.currentTime + duracion);
                } catch (e) {}
            }

            function crearParticulas(x, y, color, cantidad = 10) {
                for (let i = 0; i < cantidad; i++) {
                    const ang = (Math.PI * 2 * i) / cantidad + Math.random() * 0.5;
                    const vel = 1.2 + Math.random() * 2.6;
                    particulas.push({
                        x,
                        y,
                        vx: Math.cos(ang) * vel,
                        vy: Math.sin(ang) * vel,
                        vida: 22,
                        color
                    });
                }
            }

            btnSonido.addEventListener("click", () => {
                sonidoActivo = !sonidoActivo;
                btnSonido.textContent = sonidoActivo ? "🔊" : "🔇";
                if (sonidoActivo) {
                    asegurarAudio();
                    beep(580, 0.08, "triangle");
                }
            });

            btnPausa.addEventListener("click", () => {
                if (!jugando) return;
                pausado = !pausado;
                btnPausa.textContent = pausado ? "▶" : "⏸";
                if (pausado) {
                    if (idAnimacion) cancelAnimationFrame(idAnimacion);
                    tituloOverlay.textContent = "Pausa";
                    subtituloOverlay.textContent = "Nivel " + nivel + " · Puntos: " + puntos;
                    btnJugar.textContent = "Continuar";
                    pantallaInicio.style.display = "flex";
                } else {
                    pantallaInicio.style.display = "none";
                    bucle();
                }
            });

            botonesVel.forEach((btn) => {
                btn.addEventListener("click", () => {
                    botonesVel.forEach((b) => b.classList.remove("activo"));
                    btn.classList.add("activo");
                    velocidadBase = parseFloat(btn.dataset.vel);
                });
            });

            function mover(dir) {
                jugador.vx = dir * jugador.vel;
            }

            [btnIzq, btnDer].forEach((btn, idx) => {
                const dir = idx === 0 ? -1 : 1;
                btn.addEventListener("pointerdown", () => mover(dir));
                btn.addEventListener("pointerup", () => mover(0));
                btn.addEventListener("pointerleave", () => mover(0));
                btn.addEventListener("pointercancel", () => mover(0));
            });

            lienzo.addEventListener("pointerdown", (e) => {
                if (!jugando || pausado) return;
                const rect = lienzo.getBoundingClientRect();
                const posX = (e.clientX - rect.left) / rect.width;
                mover(posX < 0.5 ? -1 : 1);
            });
            lienzo.addEventListener("pointerup", () => mover(0));
            lienzo.addEventListener("pointercancel", () => mover(0));

            window.addEventListener("keydown", (e) => {
                if (e.key === "ArrowLeft" || e.key === "a" || e.key === "A") mover(-1);
                if (e.key === "ArrowRight" || e.key === "d" || e.key === "D") mover(1);
            });
            window.addEventListener("keyup", (e) => {
                if (
                    e.key === "ArrowLeft" ||
                    e.key === "a" ||
                    e.key === "A" ||
                    e.key === "ArrowRight" ||
                    e.key === "d" ||
                    e.key === "D"
                ) {
                    mover(0);
                }
            });

            function crearElemento() {
                const r = Math.random();
                let tipo = "peligro";
                if (r < 0.28) tipo = "gema";
                else if (r < 0.36) tipo = "dorada";
                else if (r < 0.45) tipo = "escudo";

                const tam = tipo === "peligro" ? 26 : 18;
                const bonoNivel = Math.min((nivel - 1) * 0.35, 3.0);
                elementos.push({
                    x: Math.random() * (lienzo.width - tam - 12) + 6,
                    y: -tam,
                    w: tam,
                    h: tam,
                    tipo,
                    vel: velocidadBase + bonoNivel + Math.random() * 1.1
                });
            }

            function hayChoque(a, b) {
                return (
                    a.x < b.x + b.w &&
                    a.x + a.w > b.x &&
                    a.y < b.y + b.h &&
                    a.y + a.h > b.y
                );
            }

            function actualizarHud() {
                const nuevoNivel = Math.floor(puntos / 100) + 1;
                if (nuevoNivel > nivel) {
                    nivel = nuevoNivel;
                    beep(880, 0.14, "triangle");
                }
                puntosEl.textContent = puntos;
                nivelEl.textContent = nivel;
                if (puntos > mejorPuntaje) {
                    mejorPuntaje = puntos;
                    mejorEl.textContent = mejorPuntaje;
                    localStorage.setItem("gordis_g_record", String(mejorPuntaje));
                }
                estadoPowerupsEl.textContent =
                    escudoFrames > 0 ? "🛡️ Escudo activo (" + Math.ceil(escudoFrames / 60) + "s)" : "";
            }

            function iniciarPartida() {
                asegurarAudio();
                if (pausado) {
                    pausado = false;
                    btnPausa.textContent = "⏸";
                    pantallaInicio.style.display = "none";
                    bucle();
                    return;
                }
                puntos = 0;
                nivel = 1;
                escudoFrames = 0;
                temblorFrames = 0;
                cuadroActual = 0;
                elementos = [];
                particulas = [];
                jugador.x = lienzo.width / 2 - jugador.w / 2;
                jugador.vx = 0;
                jugando = true;
                pausado = false;
                btnPausa.textContent = "⏸";
                actualizarHud();
                pantallaInicio.style.display = "none";
                if (idAnimacion) cancelAnimationFrame(idAnimacion);
                beep(520, 0.08, "triangle");
                bucle();
            }

            function finPartida() {
                jugando = false;
                pausado = false;
                btnPausa.textContent = "⏸";
                if (idAnimacion) cancelAnimationFrame(idAnimacion);
                beep(170, 0.25, "sawtooth");
                tituloOverlay.textContent = "Fin de partida";
                subtituloOverlay.textContent = "Nivel " + nivel + " · Puntaje: " + puntos + " · Récord: " + mejorPuntaje;
                btnJugar.textContent = "Jugar de nuevo";
                pantallaInicio.style.display = "flex";
            }

            function dibujar() {
                ctx.save();
                if (temblorFrames > 0) {
                    const dx = (Math.random() - 0.5) * 7;
                    const dy = (Math.random() - 0.5) * 7;
                    ctx.translate(dx, dy);
                }

                ctx.clearRect(-10, -10, lienzo.width + 20, lienzo.height + 20);

                ctx.fillStyle = "#00ff88";
                ctx.beginPath();
                ctx.roundRect(jugador.x, jugador.y, jugador.w, jugador.h, 6);
                ctx.fill();

                if (escudoFrames > 0) {
                    ctx.strokeStyle = "#00d2ff";
                    ctx.lineWidth = 2.5;
                    ctx.beginPath();
                    ctx.roundRect(jugador.x - 4, jugador.y - 4, jugador.w + 8, jugador.h + 8, 9);
                    ctx.stroke();
                }

                for (const el of elementos) {
                    if (el.tipo === "gema") {
                        ctx.fillStyle = "#38ef7d";
                        ctx.beginPath();
                        ctx.arc(el.x + el.w / 2, el.y + el.h / 2, el.w / 2, 0, Math.PI * 2);
                        ctx.fill();
                    } else if (el.tipo === "dorada") {
                        ctx.fillStyle = "#ffd166";
                        ctx.beginPath();
                        ctx.arc(el.x + el.w / 2, el.y + el.h / 2, el.w / 2, 0, Math.PI * 2);
                        ctx.fill();
                    } else if (el.tipo === "escudo") {
                        ctx.fillStyle = "#00d2ff";
                        ctx.beginPath();
                        ctx.arc(el.x + el.w / 2, el.y + el.h / 2, el.w / 2, 0, Math.PI * 2);
                        ctx.fill();
                    } else {
                        ctx.fillStyle = "#ff4d6d";
                        ctx.beginPath();
                        ctx.roundRect(el.x, el.y, el.w, el.h, 5);
                        ctx.fill();
                    }
                }

                for (let i = particulas.length - 1; i >= 0; i--) {
                    const p = particulas[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vida--;
                    ctx.globalAlpha = Math.max(p.vida / 22, 0);
                    ctx.fillStyle = p.color;
                    ctx.fillRect(p.x, p.y, 4, 4);
                    if (p.vida <= 0) particulas.splice(i, 1);
                }
                ctx.globalAlpha = 1;
                ctx.restore();
            }

            function bucle() {
                if (!jugando || pausado) return;

                jugador.x += jugador.vx;
                if (jugador.x < 4) jugador.x = 4;
                if (jugador.x + jugador.w > lienzo.width - 4) {
                    jugador.x = lienzo.width - 4 - jugador.w;
                }

                if (escudoFrames > 0) {
                    escudoFrames--;
                    actualizarHud();
                }
                if (temblorFrames > 0) {
                    temblorFrames--;
                }

                cuadroActual++;
                const intervalo = Math.max(16, 30 - (nivel - 1) * 2);
                if (cuadroActual % intervalo === 0) {
                    crearElemento();
                }

                for (let i = elementos.length - 1; i >= 0; i--) {
                    const el = elementos[i];
                    el.y += el.vel;

                    if (hayChoque(jugador, el)) {
                        if (el.tipo === "gema") {
                            puntos += 10;
                            crearParticulas(el.x + el.w / 2, el.y + el.h / 2, "#38ef7d", 8);
                            beep(660, 0.08, "sine");
                            actualizarHud();
                            elementos.splice(i, 1);
                            continue;
                        } else if (el.tipo === "dorada") {
                            puntos += 25;
                            crearParticulas(el.x + el.w / 2, el.y + el.h / 2, "#ffd166", 14);
                            beep(980, 0.12, "triangle");
                            actualizarHud();
                            elementos.splice(i, 1);
                            continue;
                        } else if (el.tipo === "escudo") {
                            escudoFrames = 300;
                            crearParticulas(el.x + el.w / 2, el.y + el.h / 2, "#00d2ff", 12);
                            beep(520, 0.12, "sine");
                            actualizarHud();
                            elementos.splice(i, 1);
                            continue;
                        } else {
                            if (escudoFrames > 0) {
                                escudoFrames = 0;
                                temblorFrames = 10;
                                crearParticulas(el.x + el.w / 2, el.y + el.h / 2, "#ff4d6d", 12);
                                beep(260, 0.12, "square");
                                actualizarHud();
                                elementos.splice(i, 1);
                                continue;
                            } else {
                                temblorFrames = 14;
                                dibujar();
                                finPartida();
                                return;
                            }
                        }
                    }

                    if (el.y > lienzo.height + 30) {
                        elementos.splice(i, 1);
                    }
                }

                dibujar();
                idAnimacion = requestAnimationFrame(bucle);
            }

            btnJugar.addEventListener("click", iniciarPartida);
            dibujar();
        })();
    </script>
</body>
</html>
