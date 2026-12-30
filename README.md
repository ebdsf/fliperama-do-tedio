<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fliperama do Tédio</title>
  <style>
    :root {
      --bg: #0f1221;
      --card: #181d34;
      --accent: #7c5cff;
      --accent-2: #00d4aa;
      --text: #f3f5ff;
      --muted: #9aa3c7;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at top, #1d2342, var(--bg) 65%);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 24px 16px 48px;
    }

    header {
      text-align: center;
      max-width: 720px;
      margin-bottom: 20px;
    }

    h1 { margin: 0 0 6px; font-size: clamp(1.8rem, 4vw, 2.6rem); }
    p { margin: 0; color: var(--muted); }

    .tabs {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      justify-content: center;
      margin-bottom: 20px;
    }

    button {
      border: 0;
      border-radius: 12px;
      padding: 10px 16px;
      font-weight: 600;
      cursor: pointer;
      background: var(--card);
      color: var(--text);
      transition: transform 0.12s ease, background 0.2s ease;
    }

    button:hover { transform: translateY(-1px); }
    button.active { background: var(--accent); }

    .panel {
      display: none;
      width: 100%;
      max-width: 720px;
      background: var(--card);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 20px;
      padding: 24px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
    }

    .panel.active { display: block; }

    /* Bolhas */
    .bubbles-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(64px, 1fr));
      gap: 12px;
      margin: 16px 0;
    }

    .bubble {
      aspect-ratio: 1;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #9be7ff, #3b82f6 65%, #1d4ed8);
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.2s ease;
      box-shadow: inset -6px -8px 14px rgba(0, 0, 0, 0.25);
    }

    .bubble.popped {
      transform: scale(0.75);
      opacity: 0.18;
      background: #334155;
    }

    /* Reflexo */
    .arena {
      position: relative;
      height: 320px;
      border-radius: 16px;
      background: #101426;
      border: 1px dashed rgba(255, 255, 255, 0.16);
      overflow: hidden;
      margin: 14px 0;
    }

    .target {
      position: absolute;
      width: 62px;
      height: 62px;
      border-radius: 50%;
      background: var(--accent-2);
      border: 4px solid #d9fff6;
      cursor: pointer;
      display: none;
    }

    .stats {
      display: flex;
      gap: 18px;
      flex-wrap: wrap;
      color: var(--muted);
      font-size: 0.95rem;
    }

    /* Oraculo */
    .oracle-box {
      text-align: center;
      padding: 28px 16px;
    }

    .oracle-quote {
      font-size: 1.35rem;
      line-height: 1.5;
      min-height: 4.5rem;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 20px;
    }

    .action { background: var(--accent-2); color: #06221c; }
  </style>
</head>
<body>
  <header>
    <h1>Fliperama do Tédio</h1>
    <p>Três brinquedos rápidos para matar alguns minutos sem sair do navegador.</p>
  </header>

  <nav class="tabs" aria-label="Jogos">
    <button class="active" data-tab="bubbles">Estourar Bolhas</button>
    <button data-tab="reflex">Reflexo</button>
    <button data-tab="oracle">Oráculo do Tédio</button>
  </nav>

  <section id="bubbles" class="panel active">
    <div class="stats">
      <span>Estouradas: <strong id="pop-count">0</strong></span>
      <button id="reset-bubbles">Encher de novo</button>
    </div>
    <div id="bubbles-grid" class="bubbles-grid"></div>
  </section>

  <section id="reflex" class="panel">
    <div class="stats">
      <span>Último tempo: <strong id="last-ms">—</strong></span>
      <span>Melhor tempo: <strong id="best-ms">—</strong></span>
      <button id="start-reflex" class="action">Iniciar rodada</button>
    </div>
    <div id="arena" class="arena">
      <button id="target" class="target" aria-label="Alvo"></button>
    </div>
  </section>

  <section id="oracle" class="panel">
    <div class="oracle-box">
      <div id="oracle-quote" class="oracle-quote">Clique para receber um desafio aleatório.</div>
      <button id="draw-oracle" class="action">Sortear agora</button>
    </div>
  </section>

  <script>
    // Troca de abas
    const tabs = document.querySelectorAll('.tabs button');
    const panels = document.querySelectorAll('.panel');
    tabs.forEach(btn => {
      btn.addEventListener('click', () => {
        tabs.forEach(b => b.classList.remove('active'));
        panels.forEach(p => p.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById(btn.dataset.tab).classList.add('active');
      });
    });

    // Som simples sem arquivos externos
    function playPop() {
      const AudioCtx = window.AudioContext || window.webkitAudioContext;
      if (!AudioCtx) return;
      const ctx = new AudioCtx();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(520, ctx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(140, ctx.currentTime + 0.08);
      gain.gain.setValueAtTime(0.12, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.08);
      osc.connect(gain).connect(ctx.destination);
      osc.start();
      osc.stop(ctx.currentTime + 0.08);
    }

    // Bolhas
    const grid = document.getElementById('bubbles-grid');
    const popCountEl = document.getElementById('pop-count');
    let popCount = 0;

    function buildBubbles() {
      grid.innerHTML = '';
      for (let i = 0; i < 36; i++) {
        const b = document.createElement('div');
        b.className = 'bubble';
        b.addEventListener('click', () => {
          if (b.classList.contains('popped')) return;
          b.classList.add('popped');
          popCount += 1;
          popCountEl.textContent = popCount;
          playPop();
        });
        grid.appendChild(b);
      }
    }
    document.getElementById('reset-bubbles').addEventListener('click', buildBubbles);
    buildBubbles();

    // Reflexo
    const arena = document.getElementById('arena');
    const target = document.getElementById('target');
    const lastMsEl = document.getElementById('last-ms');
    const bestMsEl = document.getElementById('best-ms');
    let appearedAt = 0;
    let timerId = null;
    let bestMs = Number(localStorage.getItem('reflex_best') || 0) || null;
    if (bestMs) bestMsEl.textContent = `${bestMs} ms`;

    function scheduleTarget() {
      clearTimeout(timerId);
      target.style.display = 'none';
      const delay = 600 + Math.random() * 1800;
      timerId = setTimeout(() => {
        const maxX = arena.clientWidth - target.offsetWidth;
        const maxY = arena.clientHeight - target.offsetHeight;
        target.style.left = `${Math.max(0, Math.random() * maxX)}px`;
        target.style.top = `${Math.max(0, Math.random() * maxY)}px`;
        target.style.display = 'block';
        appearedAt = performance.now();
      }, delay);
    }

    document.getElementById('start-reflex').addEventListener('click', scheduleTarget);
    target.addEventListener('click', () => {
      const elapsed = Math.round(performance.now() - appearedAt);
      lastMsEl.textContent = `${elapsed} ms`;
      if (!bestMs || elapsed < bestMs) {
        bestMs = elapsed;
        localStorage.setItem('reflex_best', String(bestMs));
        bestMsEl.textContent = `${bestMs} ms`;
      }
      scheduleTarget();
    });

    // Oraculo
    const ideas = [
      'Tente escrever seu nome completo com a mão não dominante no bloco de notas.',
      'Beba um copo d’água antes de abrir a próxima aba.',
      'Invente o nome de uma cafeteria que só vende café gelado às terças.',
      'Faça 10 agachamentos e volte para tentar bater seu recorde de reflexo.',
      'Mande um meme antigo para a primeira pessoa que aparecer no seu histórico.'
    ];
    const quoteEl = document.getElementById('oracle-quote');
    document.getElementById('draw-oracle').addEventListener('click', () => {
      const pick = ideas[Math.floor(Math.random() * ideas.length)];
      quoteEl.textContent = pick;
    });
  </script>
</body>
</html>