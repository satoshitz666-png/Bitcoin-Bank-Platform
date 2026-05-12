<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bitbank Neo | Orange Pilled & Cypherpunk</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/inter@5.0.16/index.min.css">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/jetbrains-mono@5.0.16/index.min.css">
  <style>
    :root {
      --btc-orange: #F7931A;
      --bg-dark: #0A0A0F;
      --card-bg: #0F0F16;
      --panel-bg: #111118;
      --text-main: #E0E0E0;
      --accent-green: #00FF9D;
      --cyber-purple: #B026FF;
    }
    * { box-sizing: border-box; }
    body {
      background: var(--bg-dark);
      color: var(--text-main);
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
    }
    .font-mono { font-family: 'JetBrains Mono', monospace; }
    .cyber-border {
      border: 1px solid rgba(247, 147, 26, 0.25);
      box-shadow: 0 0 12px rgba(247, 147, 26, 0.08), inset 0 0 0 1px rgba(255,255,255,0.03);
    }
    .cyber-border:hover {
      border-color: rgba(247, 147, 26, 0.5);
      box-shadow: 0 0 18px rgba(247, 147, 26, 0.15), inset 0 0 0 1px rgba(255,255,255,0.05);
    }
    .glow-orange { text-shadow: 0 0 12px rgba(247, 147, 26, 0.6); }
    .glow-green { text-shadow: 0 0 8px rgba(0, 255, 157, 0.5); }
    .grid-bg {
      background-image: 
        linear-gradient(rgba(247, 147, 26, 0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(247, 147, 26, 0.03) 1px, transparent 1px);
      background-size: 32px 32px;
    }
    .scanline {
      background: repeating-linear-gradient(
        0deg,
        transparent,
        transparent 2px,
        rgba(0,0,0,0.15) 2px,
        rgba(0,0,0,0.15) 4px
      );
      pointer-events: none;
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      z-index: 50;
    }
    .progress-fill { transition: width 1s cubic-bezier(0.4, 0, 0.2, 1); }
    .cursor-blink::after {
      content: '█';
      animation: blink 1s step-end infinite;
      color: var(--accent-green);
      margin-left: 2px;
    }
    @keyframes blink { 50% { opacity: 0; } }
    @keyframes pulse-glow {
      0%, 100% { box-shadow: 0 0 5px rgba(247, 147, 26, 0.2); }
      50% { box-shadow: 0 0 16px rgba(247, 147, 26, 0.45); }
    }
    .animate-pulse-glow { animation: pulse-glow 3s infinite; }
    .custom-scrollbar::-webkit-scrollbar { width: 6px; }
    .custom-scrollbar::-webkit-scrollbar-track { background: rgba(255,255,255,0.03); }
    .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(247,147,26,0.4); border-radius: 3px; }
    .btn-hover:active { transform: translateY(1px); }
  </style>
</head>
<body class="grid-bg min-h-screen flex flex-col">
  <div class="scanline"></div>
  
  <div class="flex flex-1 relative z-10">
    <!-- Sidebar -->
    <aside class="w-64 bg-[#0D0D14] border-r border-orange-900/30 flex flex-col p-5 hidden md:flex select-none">
      <div class="text-xl font-bold font-mono tracking-widest text-orange-400 glow-orange mb-8 flex items-center gap-2">
        ⚡ BITBANK NEO
      </div>
      
      <nav class="flex-1 space-y-1">
        <a href="#" class="block px-4 py-3 rounded bg-orange-500/10 text-orange-400 border-l-2 border-orange-500 font-mono text-sm">▸ Overview</a>
        <a href="#" class="block px-4 py-3 rounded hover:bg-white/5 text-gray-400 font-mono text-sm transition border-l-2 border-transparent hover:border-gray-600">▸ Buy</a>
        <a href="#" class="block px-4 py-3 rounded hover:bg-white/5 text-gray-400 font-mono text-sm transition border-l-2 border-transparent hover:border-gray-600">▸ DCA</a>
        <a href="#" class="block px-4 py-3 rounded hover:bg-white/5 text-gray-400 font-mono text-sm transition border-l-2 border-transparent hover:border-gray-600">▸ Lending</a>
        <a href="#" class="block px-4 py-3 rounded hover:bg-white/5 text-gray-400 font-mono text-sm transition border-l-2 border-transparent hover:border-gray-600">▸ Wallet</a>
        <a href="#" class="block px-4 py-3 rounded hover:bg-white/5 text-gray-400 font-mono text-sm transition border-l-2 border-transparent hover:border-gray-600">▸ Card</a>
      </nav>

      <div class="mt-6 p-3 bg-black/40 rounded border border-gray-800">
        <p class="font-mono text-[10px] text-gray-500 leading-relaxed mb-2 uppercase tracking-widest">Cypherpunk Manifesto</p>
        <p class="font-mono text-xs text-gray-400 italic leading-tight">"Privacy is necessary for an open society in the electronic age..."</p>
      </div>

      <div class="mt-auto pt-4 border-t border-gray-800">
        <div class="flex items-center gap-2">
          <div class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></div>
          <span class="text-xs text-gray-500 font-mono">NON-CUSTODIAL MODE</span>
        </div>
        <div class="text-[10px] text-green-400 font-mono mt-1 glow-green">🔐 KEYS ON DEVICE ONLY</div>
      </div>
    </aside>

    <!-- Main Dashboard -->
    <main class="flex-1 p-5 md:p-8 overflow-y-auto">
      <!-- Top Bar -->
      <header class="flex flex-col md:flex-row justify-between items-start md:items-center mb-8 gap-4">
        <div>
          <h1 class="text-2xl font-bold font-mono text-white">Dashboard<span class="cursor-blink"></span></h1>
          <p class="text-xs font-mono text-gray-500 mt-1">Bitcoin Accumulation & Treasury Lite</p>
        </div>
        <div class="flex items-center gap-4">
          <div class="px-3 py-1.5 rounded bg-gray-900 border border-gray-700 font-mono text-xs text-gray-300 flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-orange-400"></span> LIGHTNING + ON-CHAIN
          </div>
          <div class="flex items-center gap-2 px-3 py-1.5 rounded bg-gray-900 border border-gray-700 font-mono text-xs text-gray-300 hover:border-orange-500 transition cursor-pointer">
            ⚙️ Settings
          </div>
        </div>
      </header>

      <!-- Upper Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-6">
        <!-- Balance Card -->
        <div class="lg:col-span-2 cyber-border rounded-xl p-6 bg-[#0F0F16] relative overflow-hidden transition-all">
          <div class="absolute top-0 right-0 w-40 h-40 bg-orange-500/10 rounded-full blur-3xl -mr-16 -mt-16 pointer-events-none"></div>
          <div class="flex justify-between items-start mb-4 relative z-10">
            <h2 class="font-mono text-gray-400 text-sm">TOTAL ACCUMULATED</h2>
            <button class="text-xs font-mono text-gray-500 hover:text-orange-400 transition flex items-center gap-1">
              🔁 Refresh Ledger
            </button>
          </div>
          <div class="text-4xl md:text-5xl font-bold font-mono text-white mb-1 relative z-10">₿ 0.12500000</div>
          <div class="text-xl font-mono text-orange-400 glow-orange mb-4 relative z-10">≈ Rp 125.000.000,00</div>
          
          <div class="flex flex-wrap gap-3 mt-4 relative z-10">
            <div class="px-3 py-1.5 rounded bg-yellow-900/20 border border-yellow-700/50 font-mono text-xs text-yellow-400 flex items-center gap-2">
              🔒 LOCKED: ₿ 0.09500000
            </div>
            <div class="px-3 py-1.5 rounded bg-green-900/20 border border-green-700/50 font-mono text-xs text-green-400 flex items-center gap-2">
              ✓ SELF-CUSTODY
            </div>
          </div>
        </div>

        <!-- Halving Countdown -->
        <div class="cyber-border rounded-xl p-6 bg-[#0F0F16] flex flex-col justify-between transition-all">
          <div>
            <h2 class="font-mono text-gray-400 text-sm mb-1">HALVING COUNTDOWN</h2>
            <div class="text-3xl font-bold font-mono text-white mb-3" id="halving-timer">312d 14h 22m 05s</div>
            <div class="w-full bg-gray-800 rounded-full h-2 mb-2 overflow-hidden">
              <div class="bg-gradient-to-r from-orange-600 to-yellow-400 h-2 rounded-full progress-fill animate-pulse-glow" style="width: 78%"></div>
            </div>
          </div>
          <div class="flex items-center gap-2 mt-2">
            <span class="px-2 py-1 rounded bg-purple-900/30 border border-purple-600/40 font-mono text-[10px] text-purple-300">DISCIPLINE MODE</span>
            <span class="font-mono text-[10px] text-gray-500">LOCK UNTIL H-60</span>
          </div>
        </div>
      </div>

      <!-- Quick Actions -->
      <div class="flex flex-wrap gap-3 mb-6">
        <button class="btn-hover flex-1 min-w-[110px] py-3 px-4 rounded-lg bg-orange-500 hover:bg-orange-400 text-black font-mono font-bold transition shadow-[0_0_15px_rgba(247,147,26,0.4)] border border-orange-400">+ BUY</button>
        <button class="btn-hover flex-1 min-w-[110px] py-3 px-4 rounded-lg bg-gray-800 hover:bg-gray-700 border border-gray-600 text-white font-mono font-bold transition">⏱ DCA</button>
        <button class="btn-hover flex-1 min-w-[110px] py-3 px-4 rounded-lg bg-gray-800 hover:bg-gray-700 border border-gray-600 text-white font-mono font-bold transition">📤 SEND</button>
        <button class="btn-hover flex-1 min-w-[110px] py-3 px-4 rounded-lg bg-gray-800 hover:bg-gray-700 border border-gray-600 text-white font-mono font-bold transition">📥 RECEIVE</button>
        <button class="btn-hover flex-1 min-w-[110px] py-3 px-4 rounded-lg bg-gray-800 hover:bg-gray-700 border border-gray-600 text-white font-mono font-bold transition">💳 CARD</button>
      </div>

      <!-- Lower Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- DCA Status -->
        <div class="cyber-border rounded-xl p-5 bg-[#0F0F16] transition-all">
          <h3 class="font-mono text-orange-400 mb-4 flex items-center gap-2">📊 DCA AUTOMATION <span class="text-[10px] text-gray-500">ACTIVE</span></h3>
          <div class="space-y-3 mb-4">
            <div class="flex justify-between items-center border-b border-gray-800 pb-2">
              <span class="font-mono text-sm text-gray-400">Frequency</span>
              <span class="font-mono text-sm text-white">WEEKLY</span>
            </div>
            <div class="flex justify-between items-center pb-2 border-b border-gray-800">
              <span class="font-mono text-sm text-gray-400">Amount</span>
              <span class="font-mono text-sm text-white">Rp 500.000</span>
            </div>
          </div>
          <div class="bg-black/50 p-3 rounded border border-gray-700">
            <div class="font-mono text-[10px] text-gray-500 mb-1 uppercase tracking-wider">NEXT EXECUTION</div>
            <div class="font-mono text-xl text-green-400 glow-green" id="dca-timer">3d 08h 12m</div>
          </div>
        </div>

        <!-- Card Status -->
        <div class="cyber-border rounded-xl p-5 bg-[#0F0F16] transition-all">
          <h3 class="font-mono text-orange-400 mb-4">💳 BITCOIN DEBIT CARD</h3>
          <div class="relative h-16 bg-gradient-to-br from-gray-800 via-gray-900 to-black rounded-lg mb-3 border border-gray-600 flex items-center justify-between px-4 overflow-hidden group">
            <div class="absolute inset-0 opacity-15 bg-[url('image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDAiIGhlaWdodD0iNDAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGRlZnM+PHBhdHRlcm4gaWQ9ImciIHdpZHRoPSI0MCIgaGVpZ2h0PSI0MCIgcGF0dGVyblVuaXRzPSJ1c2VyU3BhY2VPblVzZSI+PHBhdGggZD0iTTAgMGg0MHY0MEgwVjB6IiBmaWxsPSJub25lIiBzdHJva2U9IiNGNzkzMUEiIHN0cm9rZS13aWR0aD0iMC41IiBvcGFjaXR5PSIwLjMiLz48L3BhdHRlcm4+PC9kZWZzPjxyZWN0IHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiIGZpbGw9InVybCgjZykiLz48L3N2Zz4=')]"></div>
            <div class="relative z-10">
              <div class="font-mono text-xs text-gray-400">LIMIT: RP 25.000.000</div>
              <div class="font-mono text-xs text-gray-500 mt-1">USED: 20%</div>
            </div>
            <div class="relative z-10 text-2xl">🌐</div>
          </div>
          <div class="flex justify-between items-center mb-3">
            <span class="font-mono text-xs text-gray-400">COLLATERAL</span>
            <span class="font-mono text-xs text-white">₿ 0.05000000</span>
          </div>
          <div class="flex gap-2">
            <button class="btn-hover flex-1 py-2 bg-gray-800 rounded border border-gray-600 font-mono text-xs hover:bg-gray-700 transition text-gray-300">FREEZE</button>
            <button class="btn-hover flex-1 py-2 bg-orange-600/15 text-orange-400 rounded border border-orange-600/50 font-mono text-xs hover:bg-orange-600/25 transition">SHOW CARD</button>
          </div>
        </div>

        <!-- Ledger / Transactions -->
        <div class="cyber-border rounded-xl p-5 bg-[#0F0F16] transition-all flex flex-col">
          <h3 class="font-mono text-orange-400 mb-3 flex justify-between items-center">
            📜 REAL-TIME LEDGER
            <span class="text-[10px] px-2 py-0.5 rounded bg-green-900/30 text-green-400 border border-green-800/50">LIVE</span>
          </h3>
          <div class="space-y-3 font-mono text-xs flex-1 overflow-y-auto pr-1 custom-scrollbar max-h-[120px]">
            <div class="flex justify-between items-center pb-2 border-b border-gray-800/50">
              <span class="text-green-400">[BUY] T1 Tier</span>
              <span class="text-gray-300">Rp 1.000.000</span>
              <span class="text-gray-600">09:42</span>
            </div>
            <div class="flex justify-between items-center pb-2 border-b border-gray-800/50">
              <span class="text-blue-400">[DCA] Weekly</span>
              <span class="text-gray-300">Rp 500.000</span>
              <span class="text-gray-600">08:00</span>
            </div>
            <div class="flex justify-between items-center pb-2 border-b border-gray-800/50">
              <span class="text-purple-400">[CARD] Coffee</span>
              <span class="text-gray-300">Rp 35.000</span>
              <span class="text-gray-600">YTD</span>
            </div>
            <div class="flex justify-between items-center">
              <span class="text-yellow-400">[LOCK] Halving</span>
              <span class="text-gray-300">₿ 0.02500</span>
              <span class="text-gray-600">MON</span>
            </div>
          </div>
          <div class="mt-4 pt-3 border-t border-gray-800 flex justify-between items-center">
            <span class="text-[10px] text-gray-500">DUAL LEDGER SYNCED</span>
            <a href="#" class="text-xs text-orange-400 hover:underline font-mono hover:text-orange-300 transition">View on Mempool ↗</a>
          </div>
        </div>
      </div>

      <footer class="mt-10 pt-6 border-t border-gray-800/50 flex flex-col md:flex-row justify-between items-center text-[10px] text-gray-600 font-mono gap-2">
        <span>© 2026 BITBANK NEO | SELF-CUSTODY ARCHITECTURE</span>
        <span>PROTOCOL: BTC | LAYER: LIGHTNING | CYPHERPUNK READY</span>
      </footer>
    </main>
  </div>

  <script>
    // Countdown Timer Engine
    function initCountdown(elementId, startSeconds) {
      const el = document.getElementById(elementId);
      let remaining = startSeconds;
      
      function updateDisplay() {
        if (remaining <= 0) {
          el.textContent = "0d 00h 00m 00s";
          return;
        }
        const d = Math.floor(remaining / 86400);
        const h = Math.floor((remaining % 86400) / 3600);
        const m = Math.floor((remaining % 3600) / 60);
        const s = remaining % 60;
        el.textContent = `${d}d ${h.toString().padStart(2, '0')}h ${m.toString().padStart(2, '0')}m ${s.toString().padStart(2, '0')}s`;
        remaining--;
      }

      updateDisplay();
      setInterval(updateDisplay, 1000);
    }

    // Mock Data Initialization
    const halvingStart = (312 * 86400) + (14 * 3600) + (22 * 60) + 5;
    const dcaStart = (3 * 86400) + (8 * 3600) + (12 * 60);

    initCountdown('halving-timer', halvingStart);
    initCountdown('dca-timer', dcaStart);

    // Interactive Button States
    document.querySelectorAll('button').forEach(btn => {
      btn.addEventListener('click', (e) => {
        if (btn.id) return; // Skip specific interactive elements if added later
        const originalText = btn.textContent;
        const originalClass = btn.className;
        
        btn.textContent = '⚡ PROCESSING...';
        btn.classList.add('opacity-80', 'cursor-wait');
        btn.disabled = true;
        
        setTimeout(() => {
          btn.textContent = originalText;
          btn.classList.remove('opacity-80', 'cursor-wait');
          btn.disabled = false;
        }, 600);
      });
    });

    // Dynamic Ledger Simulation (Optional visual enhancement)
    const ledgerContainer = document.querySelector('.custom-scrollbar');
    const newTx = [
      { type: 'RECEIVE', amount: '₿ 0.00125', color: 'text-cyan-400', time: 'NOW' },
      { type: 'LOCK', amount: '₿ 0.00500', color: 'text-yellow-400', time: 'NOW' }
    ];
    let txIndex = 0;
    setInterval(() => {
      const tx = newTx[txIndex % newTx.length];
      const div = document.createElement('div');
      div.className = 'flex justify-between items-center pb-2 border-b border-gray-800/50 opacity-0 transition-opacity duration-500';
      div.innerHTML = `<span class="${tx.color}">[${tx.type}] AUTO</span><span class="text-gray-300">${tx.amount}</span><span class="text-gray-600">${tx.time}</span>`;
      ledgerContainer.prepend(div);
      requestAnimationFrame(() => div.classList.remove('opacity-0'));
      
      if (ledgerContainer.children.length > 5) {
        ledgerContainer.lastElementChild.remove();
      }
      txIndex++;
    }, 8000);
  </script>
</body>
</html>

