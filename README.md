Kamala fx 

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>CANDLESCAN — Pattern Intelligence</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:ital,wght@0,300;0,400;0,500;1,300&family=Bebas+Neue&family=Rajdhani:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg:    #060810;
  --bg2:   #0a0e18;
  --bg3:   #0f1520;
  --bg4:   #141d2a;
  --line:  #1a2535;
  --line2: #212f42;
  --bull:  #00e676;
  --bear:  #ff3d5a;
  --gold:  #ffd166;
  --cyan:  #06d6f0;
  --purple:#b44fff;
  --dim:   #2a3d52;
  --muted: #456080;
  --text:  #b8cede;
  --white: #e0f0ff;
  --font-d:'Bebas Neue',sans-serif;
  --font-u:'Rajdhani',sans-serif;
  --font-m:'DM Mono',monospace;
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html{font-size:13px;}
body{background:var(--bg);color:var(--text);font-family:var(--font-u);min-height:100vh;overflow-x:hidden;}

/* HEADER */
.hdr{position:sticky;top:0;z-index:200;background:rgba(6,8,16,.97);border-bottom:1px solid var(--line);backdrop-filter:blur(24px);padding:9px 14px;display:flex;align-items:center;justify-content:space-between;}
.logo{font-family:var(--font-d);font-size:22px;letter-spacing:3px;color:var(--cyan);text-shadow:0 0 24px rgba(6,214,240,.45);}
.logo span{color:var(--gold);}
.hdr-r{display:flex;align-items:center;gap:8px;}
.live-dot{width:7px;height:7px;border-radius:50%;background:var(--bull);box-shadow:0 0 10px var(--bull);animation:blink 1.4s ease-in-out infinite;}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.25}}
.live-lbl{font-size:9px;color:var(--bull);letter-spacing:2px;font-family:var(--font-m);}
.exchange-lbl{font-size:9px;color:var(--muted);letter-spacing:1px;font-family:var(--font-m);}

/* CONTROLS */
.ctrl{padding:10px 14px;background:var(--bg2);border-bottom:1px solid var(--line);display:flex;flex-direction:column;gap:8px;}
.pair-row{display:flex;gap:5px;overflow-x:auto;padding-bottom:2px;}
.pair-row::-webkit-scrollbar{display:none;}
.pbtn{flex-shrink:0;font-family:var(--font-m);font-size:10px;padding:5px 10px;border-radius:4px;cursor:pointer;border:1px solid var(--line2);background:transparent;color:var(--muted);transition:all .2s;letter-spacing:.5px;}
.pbtn.active{background:rgba(6,214,240,.12);border-color:var(--cyan);color:var(--cyan);}
.pbtn.gold{color:var(--gold);}
.pbtn.gold.active{background:rgba(255,209,102,.1);border-color:var(--gold);color:var(--gold);}
.tf-row{display:flex;gap:5px;}
.tf-btn{flex:1;font-family:var(--font-m);font-size:10px;padding:5px 0;border-radius:4px;cursor:pointer;border:1px solid var(--line2);background:transparent;color:var(--muted);transition:all .2s;text-align:center;}
.tf-btn.active{background:rgba(255,209,102,.1);border-color:var(--gold);color:var(--gold);}
.scan-btn{width:100%;padding:11px;border-radius:6px;border:none;cursor:pointer;background:linear-gradient(135deg,rgba(6,214,240,.18),rgba(180,79,255,.12));border:1px solid var(--cyan);color:var(--cyan);font-family:var(--font-d);font-size:19px;letter-spacing:4px;transition:all .2s;}
.scan-btn:active{transform:scale(.98);}
.scan-btn.busy{border-color:var(--gold);color:var(--gold);animation:pulse-b 1s infinite;}
@keyframes pulse-b{0%,100%{opacity:1}50%{opacity:.55}}

/* PRICE HERO */
.price-hero{padding:12px 14px;background:var(--bg2);border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;}
.p-main{font-family:var(--font-d);font-size:32px;letter-spacing:1px;}
.p-main.up{color:var(--bull);}
.p-main.dn{color:var(--bear);}
.p-pair{font-size:9px;color:var(--muted);letter-spacing:2px;font-family:var(--font-m);margin-bottom:3px;}
.p-hl{display:flex;gap:10px;font-size:9px;font-family:var(--font-m);margin-top:3px;}
.p-h{color:var(--bull);}.p-l{color:var(--bear);}
.p-meta{text-align:right;display:flex;flex-direction:column;gap:3px;align-items:flex-end;}
.p-chg{font-size:12px;font-family:var(--font-m);font-weight:500;}
.p-chg.up{color:var(--bull);}.p-chg.dn{color:var(--bear);}
.p-sub{font-size:9px;color:var(--muted);font-family:var(--font-m);}

/* CHART */
.chart-wrap{background:var(--bg);border-bottom:1px solid var(--line);position:relative;overflow:hidden;}
#cvs{display:block;width:100%;}
.chart-overlay{position:absolute;top:7px;right:8px;display:flex;flex-direction:column;gap:3px;align-items:flex-end;}
.leg{display:flex;align-items:center;gap:4px;font-size:8px;font-family:var(--font-m);color:var(--muted);}
.leg-dot{width:10px;height:2px;border-radius:1px;}

/* SECTION TITLE */
.sec{font-family:var(--font-d);font-size:15px;letter-spacing:3px;color:var(--muted);padding:10px 14px 6px;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;}
.sec-ct{font-family:var(--font-m);font-size:9px;color:var(--cyan);background:rgba(6,214,240,.08);border:1px solid rgba(6,214,240,.18);border-radius:3px;padding:2px 7px;}

/* REGIME */
.regime-banner{margin:10px 14px;border-radius:8px;padding:12px 14px;border:1px solid;display:flex;align-items:center;justify-content:space-between;}
.regime-banner.TRENDING{background:rgba(0,230,118,.06);border-color:rgba(0,230,118,.28);}
.regime-banner.RANGING{background:rgba(255,209,102,.06);border-color:rgba(255,209,102,.28);}
.regime-banner.VOLATILE{background:rgba(255,61,90,.06);border-color:rgba(255,61,90,.28);}
.regime-banner.WEAK{background:rgba(74,106,138,.06);border-color:rgba(74,106,138,.2);}
.reg-lbl{font-family:var(--font-d);font-size:21px;letter-spacing:2px;}
.reg-lbl.TRENDING{color:var(--bull);}
.reg-lbl.RANGING{color:var(--gold);}
.reg-lbl.VOLATILE{color:var(--bear);}
.reg-lbl.WEAK{color:var(--muted);}
.reg-desc{font-size:10px;color:var(--muted);font-family:var(--font-m);margin-top:2px;line-height:1.5;}
.reg-r{text-align:right;}
.reg-adx{font-family:var(--font-m);font-size:13px;font-weight:500;color:var(--white);}
.reg-sub{font-size:8px;color:var(--muted);font-family:var(--font-m);}

/* SR LEVELS */
.sr-wrap{padding:8px 14px;display:flex;flex-direction:column;gap:5px;}
.sr-item{display:flex;align-items:center;gap:10px;padding:8px 12px;border-radius:6px;border:1px solid;}
.sr-item.res{background:rgba(255,61,90,.05);border-color:rgba(255,61,90,.2);}
.sr-item.sup{background:rgba(0,230,118,.05);border-color:rgba(0,230,118,.2);}
.sr-item.pvt{background:rgba(6,214,240,.05);border-color:rgba(6,214,240,.2);}
.sr-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0;}
.sr-dot.res{background:var(--bear);}
.sr-dot.sup{background:var(--bull);}
.sr-dot.pvt{background:var(--cyan);}
.sr-lbl{font-size:9px;color:var(--muted);font-family:var(--font-m);width:58px;flex-shrink:0;}
.sr-price{font-family:var(--font-m);font-size:12px;font-weight:500;flex:1;}
.sr-price.res{color:var(--bear);}
.sr-price.sup{color:var(--bull);}
.sr-price.pvt{color:var(--cyan);}
.sr-str{display:flex;gap:2px;}
.sr-bar{width:5px;height:11px;border-radius:1px;background:var(--line2);}
.sr-bar.on.res{background:var(--bear);}
.sr-bar.on.sup{background:var(--bull);}
.sr-dist{font-size:9px;color:var(--muted);font-family:var(--font-m);}

/* PATTERN CARDS */
.pats-wrap{padding:8px 14px;display:flex;flex-direction:column;gap:8px;}
.pcard{border-radius:8px;border:1px solid;overflow:hidden;}
.pcard.bull{background:rgba(0,230,118,.04);border-color:rgba(0,230,118,.22);}
.pcard.bear{background:rgba(255,61,90,.04);border-color:rgba(255,61,90,.22);}
.pcard.neu{background:rgba(255,209,102,.04);border-color:rgba(255,209,102,.18);}
.pcard.forming{border-style:dashed;}
.pc-hdr{display:flex;align-items:center;justify-content:space-between;padding:10px 12px 5px;}
.pc-name{font-family:var(--font-d);font-size:17px;letter-spacing:1px;}
.pc-name.bull{color:var(--bull);}
.pc-name.bear{color:var(--bear);}
.pc-name.neu{color:var(--gold);}
.pc-badges{display:flex;gap:5px;flex-wrap:wrap;}
.badge{font-size:8px;font-family:var(--font-m);padding:2px 7px;border-radius:3px;letter-spacing:.5px;}
.b-long{background:rgba(0,230,118,.14);color:var(--bull);border:1px solid rgba(0,230,118,.28);}
.b-short{background:rgba(255,61,90,.14);color:var(--bear);border:1px solid rgba(255,61,90,.28);}
.b-neu{background:rgba(255,209,102,.14);color:var(--gold);border:1px solid rgba(255,209,102,.28);}
.b-forming{background:rgba(255,209,102,.08);color:var(--gold);border:1px solid rgba(255,209,102,.2);animation:pg .9s infinite;}
@keyframes pg{0%,100%{opacity:1}50%{opacity:.45}}
.b-conf{background:rgba(6,214,240,.1);color:var(--cyan);border:1px solid rgba(6,214,240,.2);}
.b-candles{background:rgba(180,79,255,.1);color:var(--purple);border:1px solid rgba(180,79,255,.2);}
.pc-body{padding:0 12px 10px;}
.pc-desc{font-size:11px;line-height:1.55;color:var(--text);margin:5px 0;}
.pc-viz{display:flex;align-items:flex-end;gap:3px;height:40px;padding:4px 0 4px;margin-bottom:4px;}
.cv{display:flex;flex-direction:column;align-items:center;gap:1px;}
.cv-wick{width:1px;border-radius:1px;}
.cv-body{width:11px;border-radius:1px;min-height:2px;}
.pc-metrics{display:grid;grid-template-columns:1fr 1fr;gap:5px;margin-top:6px;}
.pm{background:rgba(255,255,255,.03);border-radius:5px;padding:6px 9px;}
.pm-lbl{font-size:8px;color:var(--muted);font-family:var(--font-m);letter-spacing:1px;}
.pm-val{font-family:var(--font-m);font-size:11px;margin-top:2px;}
.conf-wrap{display:flex;align-items:center;gap:5px;margin-top:2px;}
.conf-track{flex:1;height:3px;background:var(--line2);border-radius:2px;overflow:hidden;}
.conf-fill{height:100%;border-radius:2px;}
.conf-fill.bull{background:var(--bull);}
.conf-fill.bear{background:var(--bear);}
.conf-fill.neu{background:var(--gold);}

/* INDICATORS */
.ind-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;padding:8px 14px;}
.ind-card{background:var(--bg3);border:1px solid var(--line);border-radius:8px;padding:10px 12px;}
.ind-lbl{font-size:8px;color:var(--muted);font-family:var(--font-m);letter-spacing:1px;text-transform:uppercase;margin-bottom:3px;}
.ind-val{font-family:var(--font-d);font-size:21px;letter-spacing:1px;}
.ind-sub{font-size:8px;font-family:var(--font-m);margin-top:2px;}
.ind-bar{height:3px;background:var(--line2);border-radius:2px;margin-top:5px;overflow:hidden;}
.ind-bar-fill{height:100%;border-radius:2px;transition:width .5s;}

/* CONSENSUS */
.con-wrap{padding:10px 14px;}
.con-card{background:var(--bg3);border-radius:10px;padding:16px;border:1px solid var(--line);}
.con-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;}
.con-lbl{font-family:var(--font-m);font-size:9px;color:var(--muted);letter-spacing:2px;}
.con-dir{font-family:var(--font-d);font-size:34px;letter-spacing:3px;}
.con-dir.LONG{color:var(--bull);text-shadow:0 0 22px rgba(0,230,118,.4);}
.con-dir.SHORT{color:var(--bear);text-shadow:0 0 22px rgba(255,61,90,.4);}
.con-dir.FLAT{color:var(--muted);}
.con-ring{position:relative;width:62px;height:62px;flex-shrink:0;}
.con-ring svg{transform:rotate(-90deg);}
.ring-bg{fill:none;stroke:var(--line);stroke-width:5;}
.ring-fg{fill:none;stroke-width:5;stroke-linecap:round;transition:stroke-dashoffset .8s ease;}
.ring-pct{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);font-family:var(--font-m);font-size:10px;font-weight:500;}
.con-bars{display:flex;flex-direction:column;gap:5px;}
.con-row{display:flex;align-items:center;gap:8px;}
.con-row-lbl{font-size:9px;color:var(--muted);font-family:var(--font-m);width:85px;flex-shrink:0;}
.con-track{flex:1;height:4px;background:var(--line);border-radius:3px;overflow:hidden;}
.con-fill{height:100%;border-radius:3px;transition:width .6s;}
.con-val{font-size:9px;font-family:var(--font-m);width:28px;text-align:right;flex-shrink:0;}

/* STRATEGY */
.strat-wrap{padding:8px 14px;display:flex;flex-direction:column;gap:8px;}
.strat-card{background:var(--bg3);border:1px solid var(--line);border-radius:8px;padding:12px;}
.strat-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:6px;}
.strat-name{font-family:var(--font-d);font-size:15px;letter-spacing:1px;color:var(--white);}
.sig-badge{font-family:var(--font-m);font-size:10px;font-weight:500;padding:3px 9px;border-radius:3px;}
.sig-badge.LONG{background:rgba(0,230,118,.14);color:var(--bull);border:1px solid rgba(0,230,118,.28);}
.sig-badge.SHORT{background:rgba(255,61,90,.14);color:var(--bear);border:1px solid rgba(255,61,90,.28);}
.sig-badge.FLAT{background:rgba(74,106,138,.14);color:var(--muted);border:1px solid rgba(74,106,138,.2);}
.strat-reason{font-size:10px;color:var(--muted);line-height:1.5;font-family:var(--font-m);}
.strat-levels{display:grid;grid-template-columns:1fr 1fr 1fr;gap:5px;margin-top:8px;}
.lv-box{background:var(--bg2);border-radius:5px;padding:7px 8px;border:1px solid var(--line);}
.lv-lbl{font-size:7px;color:var(--muted);font-family:var(--font-m);letter-spacing:1px;}
.lv-val{font-family:var(--font-m);font-size:10px;font-weight:500;margin-top:2px;}
.lv-e{color:var(--cyan);}.lv-s{color:var(--bear);}.lv-t{color:var(--bull);}

/* VOLUME PROFILE */
.vp-wrap{padding:8px 14px;}
.vp-bars{display:flex;flex-direction:column;gap:2px;}
.vp-row{display:flex;align-items:center;gap:6px;}
.vp-lbl{font-family:var(--font-m);font-size:8px;color:var(--muted);width:65px;flex-shrink:0;text-align:right;}
.vp-track{flex:1;height:9px;background:var(--line);border-radius:2px;overflow:hidden;}
.vp-fill{height:100%;border-radius:2px;transition:width .5s;}
.vp-fill.poc{background:var(--gold);}
.vp-fill.hi{background:rgba(6,214,240,.55);}
.vp-fill.lo{background:rgba(74,106,138,.4);}
.vp-vol{font-family:var(--font-m);font-size:7px;color:var(--muted);width:32px;}
.poc-tag{font-size:7px;color:var(--gold);font-family:var(--font-m);}

/* EMPTY / FOOTER */
.empty{text-align:center;padding:40px 20px;color:var(--muted);font-family:var(--font-m);font-size:11px;line-height:2;}
.empty-icon{font-size:40px;margin-bottom:12px;}
.footer{text-align:center;padding:20px 14px;font-size:8px;color:var(--dim);font-family:var(--font-m);letter-spacing:1px;border-top:1px solid var(--line);margin-top:10px;}
.toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%) translateY(60px);background:var(--bg3);border:1px solid var(--cyan);border-radius:8px;padding:9px 16px;font-family:var(--font-m);font-size:10px;color:var(--cyan);opacity:0;transition:all .3s;z-index:999;pointer-events:none;white-space:nowrap;}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}
.disc{margin:0 14px 10px;padding:9px 12px;border-radius:6px;background:rgba(255,209,102,.04);border:1px solid rgba(255,209,102,.13);font-size:9px;color:var(--muted);font-family:var(--font-m);line-height:1.6;}

/* Scrollbar */
::-webkit-scrollbar{width:3px;height:3px;}
::-webkit-scrollbar-track{background:var(--bg);}
::-webkit-scrollbar-thumb{background:var(--line2);border-radius:2px;}
</style>
</head>
<body>

<div class="hdr">
  <div class="logo">CANDLE<span>SCAN</span></div>
  <div class="hdr-r">
    <div class="live-dot" id="liveDot"></div>
    <div class="live-lbl">LIVE</div>
    <div class="exchange-lbl">· BINANCE</div>
  </div>
</div>

<div class="ctrl">
  <div class="pair-row" id="pairRow">
    <button class="pbtn active" data-sym="BTCUSDT" onclick="setPair(this)">BTC</button>
    <button class="pbtn" data-sym="ETHUSDT" onclick="setPair(this)">ETH</button>
    <button class="pbtn" data-sym="SOLUSDT" onclick="setPair(this)">SOL</button>
    <button class="pbtn" data-sym="BNBUSDT" onclick="setPair(this)">BNB</button>
    <button class="pbtn" data-sym="XRPUSDT" onclick="setPair(this)">XRP</button>
    <button class="pbtn" data-sym="ADAUSDT" onclick="setPair(this)">ADA</button>
    <button class="pbtn" data-sym="DOGEUSDT" onclick="setPair(this)">DOGE</button>
    <button class="pbtn" data-sym="AVAXUSDT" onclick="setPair(this)">AVAX</button>
    <button class="pbtn" data-sym="LINKUSDT" onclick="setPair(this)">LINK</button>
    <button class="pbtn" data-sym="LTCUSDT" onclick="setPair(this)">LTC</button>
    <button class="pbtn gold" data-sym="PAXGUSDT" onclick="setPair(this)">PAXG🥇</button>
    <button class="pbtn" data-sym="DOTUSDT" onclick="setPair(this)">DOT</button>
    <button class="pbtn" data-sym="MATICUSDT" onclick="setPair(this)">MATIC</button>
  </div>
  <div class="tf-row">
    <button class="tf-btn" data-tf="1m" onclick="setTF(this)">1m</button>
    <button class="tf-btn" data-tf="5m" onclick="setTF(this)">5m</button>
    <button class="tf-btn active" data-tf="15m" onclick="setTF(this)">15m</button>
    <button class="tf-btn" data-tf="30m" onclick="setTF(this)">30m</button>
    <button class="tf-btn" data-tf="1h" onclick="setTF(this)">1h</button>
    <button class="tf-btn" data-tf="4h" onclick="setTF(this)">4h</button>
    <button class="tf-btn" data-tf="1d" onclick="setTF(this)">1D</button>
  </div>
  <button class="scan-btn" id="scanBtn" onclick="runScan()">▶ SCAN MARKET</button>
</div>

<div id="priceHero" style="display:none" class="price-hero">
  <div>
    <div class="p-pair" id="hPair">—</div>
    <div class="p-main" id="hPrice">—</div>
    <div class="p-hl"><span class="p-h">H: <span id="hHigh">—</span></span><span class="p-l">L: <span id="hLow">—</span></span></div>
  </div>
  <div class="p-meta">
    <div class="p-chg" id="hChg">—</div>
    <div class="p-sub" id="hVol">—</div>
    <div class="p-sub" id="hTime">—</div>
    <div class="p-sub" id="hCandles">—</div>
  </div>
</div>

<div id="chartWrap" class="chart-wrap" style="display:none">
  <canvas id="cvs"></canvas>
  <div class="chart-overlay">
    <div class="leg"><div class="leg-dot" style="background:rgba(255,209,102,.8)"></div>VWAP</div>
    <div class="leg"><div class="leg-dot" style="background:rgba(6,214,240,.7)"></div>EMA21</div>
    <div class="leg"><div class="leg-dot" style="background:rgba(180,79,255,.7)"></div>EMA8</div>
    <div class="leg"><div class="leg-dot" style="background:rgba(255,61,90,.5)"></div>RES</div>
    <div class="leg"><div class="leg-dot" style="background:rgba(0,230,118,.5)"></div>SUP</div>
  </div>
</div>

<div id="mainContent">
  <div class="empty">
    <div class="empty-icon">🕯️</div>
    <div>SELECT A PAIR · CHOOSE TIMEFRAME</div>
    <div style="opacity:.5">THEN HIT SCAN MARKET</div>
    <div style="opacity:.3;margin-top:8px;font-size:9px;">FETCHES REAL OHLCV DATA FROM BINANCE</div>
  </div>
</div>

<div class="footer">CANDLESCAN · BINANCE PUBLIC REST · NOT FINANCIAL ADVICE · USE YOUR OWN RISK MANAGEMENT</div>
<div class="toast" id="toast"></div>

<script>
// ═══════════════════════════════════════════════════════════════════
//  CANDLESCAN — REAL DATA ENGINE
//  Fetches actual OHLCV from Binance Public REST API
//  Detects 25+ candlestick patterns on real price data
//  Computes S/R, regime, indicators, strategies from scratch
// ═══════════════════════════════════════════════════════════════════

let sym = 'BTCUSDT', tf = '15m', candles = [], scanning = false;

// ── STATE UI ────────────────────────────────────────────────────
function setPair(el) {
  document.querySelectorAll('.pbtn').forEach(b => b.classList.remove('active'));
  el.classList.add('active');
  sym = el.dataset.sym;
}
function setTF(el) {
  document.querySelectorAll('.tf-btn').forEach(b => b.classList.remove('active'));
  el.classList.add('active');
  tf = el.dataset.tf;
}

// ── TOAST ────────────────────────────────────────────────────────
function showToast(msg, col) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.style.borderColor = col || 'var(--cyan)';
  t.style.color = col || 'var(--cyan)';
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

// ── PRICE FORMAT ─────────────────────────────────────────────────
function fmtPrice(p, s) {
  if (!p || isNaN(p)) return '—';
  const n = parseFloat(p);
  if (s && (s.includes('DOGE') || s.includes('ADA') || s.includes('MATIC'))) return n.toFixed(4);
  if (s && s.includes('XRP')) return n.toFixed(4);
  if (n >= 10000) return n.toLocaleString('en-US', { minimumFractionDigits: 1, maximumFractionDigits: 1 });
  if (n >= 1000) return n.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
  if (n >= 1) return n.toFixed(3);
  return n.toFixed(5);
}
function fmtVol(v) {
  if (v >= 1e9) return (v/1e9).toFixed(2) + 'B';
  if (v >= 1e6) return (v/1e6).toFixed(2) + 'M';
  if (v >= 1e3) return (v/1e3).toFixed(1) + 'K';
  return v.toFixed(0);
}

// ═══════════════════════════════════════════════════════════════════
//  BINANCE DATA FETCH — REAL OHLCV
//  Binance klines format:
//  [0:openTime, 1:open, 2:high, 3:low, 4:close, 5:volume,
//   6:closeTime, 7:quoteVol, 8:trades, 9:takerBuyBase, 10:takerBuyQuote]
// ═══════════════════════════════════════════════════════════════════
async function fetchKlines(symbol, interval, limit = 200) {
  const url = `https://api.binance.com/api/v3/klines?symbol=${symbol}&interval=${interval}&limit=${limit}`;
  const res = await fetch(url);
  if (!res.ok) throw new Error(`Binance API error: ${res.status}`);
  const raw = await res.json();
  // Parse to clean OHLCV objects
  return raw.map(k => ({
    t: k[0],           // open time ms
    o: parseFloat(k[1]),
    h: parseFloat(k[2]),
    l: parseFloat(k[3]),
    c: parseFloat(k[4]),
    v: parseFloat(k[5]),
    qv: parseFloat(k[7]),  // quote volume (USDT)
    trades: parseInt(k[8]),
    ct: k[6]           // close time
  }));
}

async function fetch24h(symbol) {
  const url = `https://api.binance.com/api/v3/ticker/24hr?symbol=${symbol}`;
  const res = await fetch(url);
  if (!res.ok) throw new Error(`24hr API error: ${res.status}`);
  return res.json();
}

// ═══════════════════════════════════════════════════════════════════
//  TECHNICAL INDICATORS — computed from raw OHLCV
// ═══════════════════════════════════════════════════════════════════

function ema(data, period) {
  const k = 2 / (period + 1);
  const out = [];
  let e = data[0];
  out.push(e);
  for (let i = 1; i < data.length; i++) {
    e = data[i] * k + e * (1 - k);
    out.push(e);
  }
  return out;
}

function sma(data, period) {
  return data.map((_, i) => {
    if (i < period - 1) return null;
    let sum = 0;
    for (let j = i - period + 1; j <= i; j++) sum += data[j];
    return sum / period;
  });
}

function computeRSI(closes, period = 14) {
  if (closes.length < period + 1) return null;
  const changes = closes.map((c, i) => i === 0 ? 0 : c - closes[i - 1]);
  const gains = changes.map(c => c > 0 ? c : 0);
  const losses = changes.map(c => c < 0 ? -c : 0);
  
  let avgGain = gains.slice(1, period + 1).reduce((a, b) => a + b) / period;
  let avgLoss = losses.slice(1, period + 1).reduce((a, b) => a + b) / period;
  
  for (let i = period + 1; i < closes.length; i++) {
    avgGain = (avgGain * (period - 1) + gains[i]) / period;
    avgLoss = (avgLoss * (period - 1) + losses[i]) / period;
  }
  if (avgLoss === 0) return 100;
  const rs = avgGain / avgLoss;
  return 100 - 100 / (1 + rs);
}

function computeMACD(closes) {
  const ema12 = ema(closes, 12);
  const ema26 = ema(closes, 26);
  const macdLine = ema12.map((v, i) => v - ema26[i]);
  const signal = ema(macdLine, 9);
  const hist = macdLine.map((v, i) => v - signal[i]);
  return { macdLine, signal, hist, lastMACD: macdLine[macdLine.length - 1], lastSignal: signal[signal.length - 1], lastHist: hist[hist.length - 1] };
}

function computeBB(closes, period = 20, mult = 2) {
  const mid = sma(closes, period);
  const upper = [], lower = [], bw = [];
  closes.forEach((_, i) => {
    if (mid[i] === null) { upper.push(null); lower.push(null); bw.push(null); return; }
    const slice = closes.slice(i - period + 1, i + 1);
    const mean = mid[i];
    const std = Math.sqrt(slice.reduce((s, v) => s + (v - mean) ** 2, 0) / period);
    upper.push(mean + mult * std);
    lower.push(mean - mult * std);
    bw.push((upper[i] - lower[i]) / mean * 100);
  });
  return { mid, upper, lower, bw };
}

function computeATR(candles, period = 14) {
  const trs = candles.map((c, i) => {
    if (i === 0) return c.h - c.l;
    const prevC = candles[i - 1].c;
    return Math.max(c.h - c.l, Math.abs(c.h - prevC), Math.abs(c.l - prevC));
  });
  const atrArr = sma(trs, period);
  return { trs, atrArr, atr: atrArr[atrArr.length - 1] };
}

function computeADX(candles, period = 14) {
  if (candles.length < period * 2) return { adx: null, diPlus: null, diMinus: null };
  const pDM = [], mDM = [], tr = [];
  for (let i = 1; i < candles.length; i++) {
    const c = candles[i], p = candles[i - 1];
    const upMove = c.h - p.h;
    const downMove = p.l - c.l;
    pDM.push(upMove > downMove && upMove > 0 ? upMove : 0);
    mDM.push(downMove > upMove && downMove > 0 ? downMove : 0);
    tr.push(Math.max(c.h - c.l, Math.abs(c.h - p.c), Math.abs(c.l - p.c)));
  }
  const smoothTR = sma(tr, period).filter(v => v !== null);
  const smoothPDM = sma(pDM, period).filter(v => v !== null);
  const smoothMDM = sma(mDM, period).filter(v => v !== null);
  const n = Math.min(smoothTR.length, smoothPDM.length, smoothMDM.length);
  const diP = smoothPDM.slice(-n).map((v, i) => smoothTR[smoothTR.length - n + i] ? 100 * v / smoothTR[smoothTR.length - n + i] : 0);
  const diM = smoothMDM.slice(-n).map((v, i) => smoothTR[smoothTR.length - n + i] ? 100 * v / smoothTR[smoothTR.length - n + i] : 0);
  const dx = diP.map((v, i) => Math.abs(v - diM[i]) / (v + diM[i] + 0.0001) * 100);
  const adxArr = sma(dx, period).filter(v => v !== null);
  return { adx: adxArr[adxArr.length - 1], diPlus: diP[diP.length - 1], diMinus: diM[diM.length - 1] };
}

function computeVWAP(candles) {
  let cumVP = 0, cumV = 0;
  return candles.map(c => {
    const typ = (c.h + c.l + c.c) / 3;
    cumVP += typ * c.v;
    cumV += c.v;
    return cumV > 0 ? cumVP / cumV : typ;
  });
}

function computeStoch(candles, kPeriod = 14, smooth = 3) {
  const ks = candles.map((c, i) => {
    if (i < kPeriod - 1) return null;
    const slice = candles.slice(i - kPeriod + 1, i + 1);
    const lo = Math.min(...slice.map(s => s.l));
    const hi = Math.max(...slice.map(s => s.h));
    return hi === lo ? 50 : ((c.c - lo) / (hi - lo)) * 100;
  });
  const kValid = ks.filter(v => v !== null);
  const dArr = sma(kValid, smooth);
  return { k: kValid[kValid.length - 1], d: dArr[dArr.length - 1] };
}

function computeOBV(candles) {
  let obv = 0;
  return candles.map((c, i) => {
    if (i === 0) return obv;
    obv += c.c > candles[i - 1].c ? c.v : c.c < candles[i - 1].c ? -c.v : 0;
    return obv;
  });
}

// ═══════════════════════════════════════════════════════════════════
//  CANDLESTICK BODY / WICK HELPERS
// ═══════════════════════════════════════════════════════════════════
function body(c) { return Math.abs(c.c - c.o); }
function range(c) { return c.h - c.l || 0.0001; }
function upperWick(c) { return c.h - Math.max(c.o, c.c); }
function lowerWick(c) { return Math.min(c.o, c.c) - c.l; }
function isBull(c) { return c.c > c.o; }
function isBear(c) { return c.c < c.o; }
function bodyRatio(c) { return body(c) / range(c); }
function avgBody(cs) { return cs.reduce((s, c) => s + body(c), 0) / cs.length || 0.0001; }
function avgRange(cs) { return cs.reduce((s, c) => s + range(c), 0) / cs.length || 0.0001; }

// ═══════════════════════════════════════════════════════════════════
//  25+ CANDLESTICK PATTERN DETECTORS
//  Each returns: {name, type:'bull'|'bear'|'neu', confidence:0-100,
//    signal:'LONG'|'SHORT'|'NEUTRAL', status:'confirmed'|'forming',
//    candles:[...], desc, vizData}
// ═══════════════════════════════════════════════════════════════════

function detectPatterns(cs) {
  const results = [];
  const n = cs.length;
  if (n < 5) return results;

  // reference values
  const avg3 = avgBody(cs.slice(-20));
  const avgR = avgRange(cs.slice(-20));
  const last = cs[n - 1];
  const prev = cs[n - 2];
  const prev2 = cs[n - 3];
  const prev3 = cs[n - 4];
  const prev4 = cs[n - 5];
  const atr = avgRange(cs.slice(-14));

  // ─── SINGLE CANDLE PATTERNS ──────────────────────────────

  // DOJI
  const dojiThresh = body(last) < avg3 * 0.15 && range(last) > 0;
  if (dojiThresh) {
    const uw = upperWick(last), lw = lowerWick(last);
    const conf = Math.min(95, 60 + (1 - body(last) / (avg3 * 0.15)) * 35);
    // Classify doji type
    let dojiName = 'DOJI';
    if (lw > avg3 * 0.8 && uw < avg3 * 0.2) dojiName = 'DRAGONFLY DOJI';
    else if (uw > avg3 * 0.8 && lw < avg3 * 0.2) dojiName = 'GRAVESTONE DOJI';
    else if (uw > avg3 * 0.6 && lw > avg3 * 0.6) dojiName = 'LONG-LEGGED DOJI';
    const type = dojiName.includes('DRAGONFLY') ? 'bull' : dojiName.includes('GRAVESTONE') ? 'bear' : 'neu';
    const signal = dojiName.includes('DRAGONFLY') ? 'LONG' : dojiName.includes('GRAVESTONE') ? 'SHORT' : 'NEUTRAL';
    results.push({
      name: dojiName, type, confidence: conf, signal,
      status: 'confirmed', candleCount: 1,
      desc: dojiName === 'DRAGONFLY DOJI'
        ? 'Long lower shadow shows buyers dominated intraday; sellers failed. Bullish reversal signal at support.'
        : dojiName === 'GRAVESTONE DOJI'
        ? 'Long upper shadow; bulls pushed up but sellers slammed price back down. Bearish at resistance.'
        : 'Open ≈ Close shows indecision. Context determines direction — watch next candle for confirmation.',
      viz: [{ o: last.o, h: last.h, l: last.l, c: last.c, bull: last.c >= last.o }]
    });
  }

  // HAMMER / HANGING MAN
  const hammerCond = lowerWick(last) >= body(last) * 2.5 && upperWick(last) <= body(last) * 0.5 && body(last) > 0;
  if (hammerCond) {
    const downtrend = cs.slice(-6, -1).reduce((d, c, i, a) => i > 0 ? d + (c.c < a[i-1].c ? 1 : 0) : d, 0) >= 3;
    if (downtrend) {
      const conf = Math.min(93, 65 + (lowerWick(last) / body(last) - 2.5) * 8);
      results.push({
        name: 'HAMMER', type: 'bull', confidence: conf, signal: 'LONG',
        status: 'confirmed', candleCount: 1,
        desc: 'Price fell sharply intrabar but buyers stepped in to reject the low. Strong reversal signal after downtrend. Confirm with next bullish candle.',
        viz: [
          { o: cs[n-4].o, h: cs[n-4].h, l: cs[n-4].l, c: cs[n-4].c, bull: false },
          { o: cs[n-3].o, h: cs[n-3].h, l: cs[n-3].l, c: cs[n-3].c, bull: false },
          { o: last.o, h: last.h, l: last.l, c: last.c, bull: last.c >= last.o }
        ]
      });
    } else {
      results.push({
        name: 'HANGING MAN', type: 'bear', confidence: 62, signal: 'SHORT',
        status: 'confirmed', candleCount: 1,
        desc: 'Same shape as hammer but after uptrend. Bears tested lows during session — bulls barely rescued it. Warning of distribution.',
        viz: [{ o: last.o, h: last.h, l: last.l, c: last.c, bull: last.c >= last.o }]
      });
    }
  }

  // SHOOTING STAR / INVERTED HAMMER
  const shootCond = upperWick(last) >= body(last) * 2.5 && lowerWick(last) <= body(last) * 0.5 && body(last) > 0;
  if (shootCond) {
    const uptrend = cs.slice(-6, -1).reduce((u, c, i, a) => i > 0 ? u + (c.c > a[i-1].c ? 1 : 0) : u, 0) >= 3;
    results.push({
      name: uptrend ? 'SHOOTING STAR' : 'INVERTED HAMMER',
      type: uptrend ? 'bear' : 'bull',
      confidence: uptrend ? 78 : 62,
      signal: uptrend ? 'SHORT' : 'LONG',
      status: 'confirmed', candleCount: 1,
      desc: uptrend
        ? 'Bulls pushed price high but sellers crushed it back to open. Strong bearish reversal at resistance.'
        : 'After downtrend, bulls showed strength intraday despite close near open. Wait for next candle confirmation.',
      viz: [{ o: last.o, h: last.h, l: last.l, c: last.c, bull: last.c >= last.o }]
    });
  }

  // MARUBOZU (strong momentum candle — no wicks)
  const marubozuCond = bodyRatio(last) > 0.9 && body(last) > avg3 * 1.4;
  if (marubozuCond) {
    const bull = isBull(last);
    results.push({
      name: bull ? 'BULLISH MARUBOZU' : 'BEARISH MARUBOZU',
      type: bull ? 'bull' : 'bear',
      confidence: Math.min(95, 70 + bodyRatio(last) * 25),
      signal: bull ? 'LONG' : 'SHORT',
      status: 'confirmed', candleCount: 1,
      desc: `Full-body candle with almost no wicks — pure ${bull ? 'buying' : 'selling'} pressure from open to close. ${bull ? 'Strong bullish momentum. Trend likely continues.' : 'Sellers dominated the session completely. Bearish continuation expected.'}`,
      viz: [{ o: last.o, h: last.h, l: last.l, c: last.c, bull }]
    });
  }

  // SPINNING TOP (small body, long wicks)
  const spinCond = bodyRatio(last) < 0.35 && upperWick(last) > body(last) && lowerWick(last) > body(last) && range(last) > avgR * 0.6;
  if (spinCond && !dojiThresh) {
    results.push({
      name: 'SPINNING TOP', type: 'neu', confidence: 58, signal: 'NEUTRAL',
      status: 'confirmed', candleCount: 1,
      desc: 'Both buyers and sellers fought intraday but neither won. Classic indecision candle — likely pause in trend. Watch volume and next candle.',
      viz: [{ o: last.o, h: last.h, l: last.l, c: last.c, bull: last.c >= last.o }]
    });
  }

  // ─── TWO CANDLE PATTERNS ─────────────────────────────────

  // ENGULFING
  if (isBull(last) && isBear(prev) && last.o <= prev.c && last.c >= prev.o && body(last) > body(prev) * 1.1) {
    const conf = Math.min(95, 70 + (body(last) / body(prev) - 1) * 20);
    results.push({
      name: 'BULLISH ENGULFING', type: 'bull', confidence: conf, signal: 'LONG',
      status: 'confirmed', candleCount: 2,
      desc: 'Current bullish candle fully swallows prior bearish candle. Buyers overwhelmed sellers with conviction. High-probability reversal.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }
  if (isBear(last) && isBull(prev) && last.o >= prev.c && last.c <= prev.o && body(last) > body(prev) * 1.1) {
    const conf = Math.min(95, 70 + (body(last) / body(prev) - 1) * 20);
    results.push({
      name: 'BEARISH ENGULFING', type: 'bear', confidence: conf, signal: 'SHORT',
      status: 'confirmed', candleCount: 2,
      desc: 'Bearish candle fully engulfs prior bullish candle. Sellers completely dominated. Strong reversal signal at resistance.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }

  // HARAMI
  if (isBull(prev) && isBear(last) && last.o < prev.c && last.c > prev.o && body(last) < body(prev) * 0.6) {
    results.push({
      name: 'BEARISH HARAMI', type: 'bear', confidence: 66, signal: 'SHORT',
      status: 'forming', candleCount: 2,
      desc: 'Small bearish candle contained within prior bullish body. Momentum slowing. Potential reversal — needs confirmation candle.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }
  if (isBear(prev) && isBull(last) && last.o > prev.c && last.c < prev.o && body(last) < body(prev) * 0.6) {
    results.push({
      name: 'BULLISH HARAMI', type: 'bull', confidence: 66, signal: 'LONG',
      status: 'forming', candleCount: 2,
      desc: 'Small bullish candle inside prior bearish body. Selling pressure easing. Potential bottom — wait for next candle to confirm.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // TWEEZER TOP / BOTTOM
  const tweezTolerance = atr * 0.06;
  if (isBull(prev) && isBear(last) && Math.abs(prev.h - last.h) < tweezTolerance && prev.h > cs[n-3]?.h) {
    results.push({
      name: 'TWEEZER TOP', type: 'bear', confidence: 72, signal: 'SHORT',
      status: 'confirmed', candleCount: 2,
      desc: 'Two candles with matching highs. Bulls pushed up twice but sellers rejected at same level — strong double resistance.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }
  if (isBear(prev) && isBull(last) && Math.abs(prev.l - last.l) < tweezTolerance && prev.l < cs[n-3]?.l) {
    results.push({
      name: 'TWEEZER BOTTOM', type: 'bull', confidence: 72, signal: 'LONG',
      status: 'confirmed', candleCount: 2,
      desc: 'Two candles with matching lows. Bears pushed down twice but buyers defended the same level — strong double support.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // PIERCING LINE / DARK CLOUD COVER
  if (isBear(prev) && isBull(last) && last.o < prev.l && last.c > (prev.o + prev.c) / 2 && last.c < prev.o) {
    results.push({
      name: 'PIERCING LINE', type: 'bull', confidence: 78, signal: 'LONG',
      status: 'confirmed', candleCount: 2,
      desc: 'Gap down open reversed bullish past midpoint of prior bear candle. Strong buying on the dip — potential reversal.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }
  if (isBull(prev) && isBear(last) && last.o > prev.h && last.c < (prev.o + prev.c) / 2 && last.c > prev.o) {
    results.push({
      name: 'DARK CLOUD COVER', type: 'bear', confidence: 78, signal: 'SHORT',
      status: 'confirmed', candleCount: 2,
      desc: 'Gap up open rejected bearishly past midpoint of prior bull candle. Distribution pattern — sellers taking control.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }

  // ON-NECK / IN-NECK
  if (isBear(prev) && isBull(last) && last.o < prev.l && Math.abs(last.c - prev.l) < atr * 0.08) {
    results.push({
      name: 'ON-NECK LINE', type: 'bear', confidence: 60, signal: 'SHORT',
      status: 'confirmed', candleCount: 2,
      desc: 'Bullish recovery stalls exactly at prior low. Bears still in control — bearish continuation expected.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // ─── THREE CANDLE PATTERNS ───────────────────────────────

  // MORNING STAR
  if (n >= 3 && isBear(prev2) && body(prev) < avg3 * 0.5 && isBull(last) &&
      last.c > prev2.o + (prev2.c - prev2.o) * 0.5 && body(prev2) > avg3 * 0.8) {
    const conf = Math.min(92, 72 + (last.c - prev2.c) / atr * 5);
    results.push({
      name: 'MORNING STAR', type: 'bull', confidence: conf, signal: 'LONG',
      status: 'confirmed', candleCount: 3,
      desc: 'Classic 3-candle bottom: large bear, small indecision (gap), strong bull. Bulls wrested control from sellers — high-reliability reversal.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: false },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: prev.c >= prev.o },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // EVENING STAR
  if (n >= 3 && isBull(prev2) && body(prev) < avg3 * 0.5 && isBear(last) &&
      last.c < prev2.o + (prev2.c - prev2.o) * 0.5 && body(prev2) > avg3 * 0.8) {
    const conf = Math.min(92, 72 + (prev2.c - last.c) / atr * 5);
    results.push({
      name: 'EVENING STAR', type: 'bear', confidence: conf, signal: 'SHORT',
      status: 'confirmed', candleCount: 3,
      desc: 'Classic 3-candle top: large bull, small indecision, strong bear. Sellers overpowered buyers — high-reliability reversal signal.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: true },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: prev.c >= prev.o },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }

  // THREE WHITE SOLDIERS
  if (n >= 3 && isBull(last) && isBull(prev) && isBull(prev2) &&
      last.c > prev.c && prev.c > prev2.c &&
      last.o > prev.o && prev.o > prev2.o &&
      body(last) > avg3 * 0.7 && body(prev) > avg3 * 0.7 && body(prev2) > avg3 * 0.7 &&
      upperWick(last) < body(last) * 0.3) {
    results.push({
      name: 'THREE WHITE SOLDIERS', type: 'bull', confidence: 88, signal: 'LONG',
      status: 'confirmed', candleCount: 3,
      desc: 'Three consecutive strong bullish candles each closing at new highs. Sustained buying pressure — powerful trend reversal or continuation.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: true },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // THREE BLACK CROWS
  if (n >= 3 && isBear(last) && isBear(prev) && isBear(prev2) &&
      last.c < prev.c && prev.c < prev2.c &&
      last.o < prev.o && prev.o < prev2.o &&
      body(last) > avg3 * 0.7 && body(prev) > avg3 * 0.7 && body(prev2) > avg3 * 0.7 &&
      lowerWick(last) < body(last) * 0.3) {
    results.push({
      name: 'THREE BLACK CROWS', type: 'bear', confidence: 88, signal: 'SHORT',
      status: 'confirmed', candleCount: 3,
      desc: 'Three consecutive strong bearish candles closing at new lows. Relentless selling pressure — high-probability trend reversal downward.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: false },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }

  // THREE INSIDE UP / DOWN
  if (n >= 3 && isBear(prev2) && isBull(prev) &&
      prev.o > prev2.c && prev.c < prev2.o &&
      isBull(last) && last.c > prev2.o) {
    results.push({
      name: 'THREE INSIDE UP', type: 'bull', confidence: 80, signal: 'LONG',
      status: 'confirmed', candleCount: 3,
      desc: 'Harami pattern confirmed by a third bullish candle closing above the first candle\'s open. Reliable reversal setup.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: false },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }
  if (n >= 3 && isBull(prev2) && isBear(prev) &&
      prev.o < prev2.c && prev.c > prev2.o &&
      isBear(last) && last.c < prev2.o) {
    results.push({
      name: 'THREE INSIDE DOWN', type: 'bear', confidence: 80, signal: 'SHORT',
      status: 'confirmed', candleCount: 3,
      desc: 'Harami pattern confirmed by a third bearish candle closing below the first candle\'s open. Strong reversal confirmation.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: true },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }

  // THREE OUTSIDE UP / DOWN
  if (n >= 3 && isBear(prev2) && isBull(prev) &&
      prev.o <= prev2.c && prev.c >= prev2.o && body(prev) > body(prev2) * 1.1 &&
      isBull(last) && last.c > prev.c) {
    results.push({
      name: 'THREE OUTSIDE UP', type: 'bull', confidence: 84, signal: 'LONG',
      status: 'confirmed', candleCount: 3,
      desc: 'Bullish engulfing confirmed by a third advancing candle. Three-candle pattern with high conviction.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: false },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // ABANDONED BABY BULL
  if (n >= 3 && isBear(prev2) && body(prev) < avg3 * 0.15 &&
      prev.l > prev2.l && prev.h < last.l && isBull(last) && body(last) > avg3 * 0.8) {
    results.push({
      name: 'ABANDONED BABY BULL', type: 'bull', confidence: 90, signal: 'LONG',
      status: 'confirmed', candleCount: 3,
      desc: 'Rare pattern: doji completely gap-isolated between bearish and bullish candles. Extremely powerful bottom reversal.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: false },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: prev.c >= prev.o },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // ─── MULTI-BAR / FORMING PATTERNS ───────────────────────

  // RISING THREE METHODS (forming — check last 5)
  if (n >= 5) {
    const isRising3 = isBull(prev4) && body(prev4) > avg3 * 1.2 &&
      isBear(prev3) && isBear(prev2) && isBear(prev) &&
      prev3.c > prev4.c * 0.99 && prev2.c > prev4.c * 0.99 && prev.c > prev4.c * 0.99 &&
      body(prev3) < body(prev4) * 0.6 && body(prev2) < body(prev4) * 0.6;
    if (isRising3) {
      const isConfirmed = isBull(last) && last.c > prev4.c;
      results.push({
        name: 'RISING THREE METHODS', type: 'bull', confidence: isConfirmed ? 85 : 68,
        signal: 'LONG', status: isConfirmed ? 'confirmed' : 'forming', candleCount: 5,
        desc: isConfirmed
          ? 'Confirmed: strong bull, three small pullback candles, then final bull breaks to new high. Classic continuation pattern.'
          : 'Forming: strong bull followed by 3 small retracement candles staying within range. Waiting for final bullish breakout candle.',
        viz: [prev4, prev3, prev2, prev, last].map(c => ({ o: c.o, h: c.h, l: c.l, c: c.c, bull: c.c >= c.o }))
      });
    }
  }

  // FALLING THREE METHODS
  if (n >= 5) {
    const isFalling3 = isBear(prev4) && body(prev4) > avg3 * 1.2 &&
      isBull(prev3) && isBull(prev2) && isBull(prev) &&
      prev3.c < prev4.o * 1.01 && prev2.c < prev4.o * 1.01 && prev.c < prev4.o * 1.01 &&
      body(prev3) < body(prev4) * 0.6 && body(prev2) < body(prev4) * 0.6;
    if (isFalling3) {
      const isConfirmed = isBear(last) && last.c < prev4.c;
      results.push({
        name: 'FALLING THREE METHODS', type: 'bear', confidence: isConfirmed ? 85 : 68,
        signal: 'SHORT', status: isConfirmed ? 'confirmed' : 'forming', candleCount: 5,
        desc: isConfirmed
          ? 'Confirmed: strong bear, three small bounces, then final bear breaks to new low. Powerful continuation pattern.'
          : 'Forming: bearish candle followed by 3 small recovery candles within range. Awaiting final bearish breakdown.',
        viz: [prev4, prev3, prev2, prev, last].map(c => ({ o: c.o, h: c.h, l: c.l, c: c.c, bull: c.c >= c.o }))
      });
    }
  }

  // KICKER PATTERN
  if (isBear(prev) && isBull(last) && last.o >= prev.o && body(last) > avg3 * 1.2 && body(prev) > avg3 * 0.8) {
    results.push({
      name: 'BULLISH KICKER', type: 'bull', confidence: 88, signal: 'LONG',
      status: 'confirmed', candleCount: 2,
      desc: 'Gap-up open from prior bear candle with instant bullish follow-through. High-momentum surprise reversal — one of the strongest reversal signals.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }
  if (isBull(prev) && isBear(last) && last.o <= prev.o && body(last) > avg3 * 1.2 && body(prev) > avg3 * 0.8) {
    results.push({
      name: 'BEARISH KICKER', type: 'bear', confidence: 88, signal: 'SHORT',
      status: 'confirmed', candleCount: 2,
      desc: 'Gap-down open from prior bull candle with instant bearish follow-through. Aggressive surprise reversal — very high probability signal.',
      viz: [
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }

  // MAT HOLD (forming check)
  if (n >= 5 && isBull(prev4) && body(prev4) > avg3 &&
    isBear(prev3) && prev3.o > prev4.c && // gap up then pullback
    isBear(prev2) && isBull(prev) &&
    prev.c > prev3.o && // recovery
    isBull(last) && last.c > prev4.c) {
    results.push({
      name: 'MAT HOLD', type: 'bull', confidence: 82, signal: 'LONG',
      status: 'confirmed', candleCount: 5,
      desc: 'Rare continuation: bullish, gap up, 3 small retracement candles, final bull blasts higher. Very reliable continuation signal.',
      viz: [prev4, prev3, prev2, prev, last].map(c => ({ o: c.o, h: c.h, l: c.l, c: c.c, bull: c.c >= c.o }))
    });
  }

  // TASUKI GAP
  if (n >= 3 && isBull(prev2) && isBull(prev) && prev.o > prev2.c && // gap between bull candles
    isBear(last) && last.o < prev.c && last.c > prev.o) { // partial gap fill
    results.push({
      name: 'UPSIDE TASUKI GAP', type: 'bull', confidence: 76, signal: 'LONG',
      status: 'confirmed', candleCount: 3,
      desc: 'Two bullish candles with gap, followed by bearish candle that doesn\'t fill the gap. Gap acts as support — bullish continuation.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: true },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: true },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: false }
      ]
    });
  }

  // BELT HOLD
  if (isBull(last) && Math.abs(last.o - last.l) < atr * 0.03 && body(last) > avg3 * 1.1) {
    results.push({
      name: 'BULLISH BELT HOLD', type: 'bull', confidence: 70, signal: 'LONG',
      status: 'confirmed', candleCount: 1,
      desc: 'Opens at low, rallies strongly with no lower wick. Bulls in full control from the open — momentum continuation signal.',
      viz: [{ o: last.o, h: last.h, l: last.l, c: last.c, bull: true }]
    });
  }
  if (isBear(last) && Math.abs(last.o - last.h) < atr * 0.03 && body(last) > avg3 * 1.1) {
    results.push({
      name: 'BEARISH BELT HOLD', type: 'bear', confidence: 70, signal: 'SHORT',
      status: 'confirmed', candleCount: 1,
      desc: 'Opens at high, plunges with no upper wick. Bears dominated from open — high conviction selling signal.',
      viz: [{ o: last.o, h: last.h, l: last.l, c: last.c, bull: false }]
    });
  }

  // UNIQUE THREE RIVER BOTTOM (rare)
  if (n >= 3 && isBear(prev2) && body(prev2) > avg3 * 0.8 &&
    isBear(prev) && body(prev) < avg3 * 0.5 && prev.l < prev2.l &&
    isBull(last) && last.c < prev.o && last.c > prev.c) {
    results.push({
      name: 'UNIQUE THREE RIVER', type: 'bull', confidence: 74, signal: 'LONG',
      status: 'forming', candleCount: 3,
      desc: 'Rare bottom reversal: large bear, small bear testing new low, small inside bull. Watch for confirmation above middle candle open.',
      viz: [
        { o: prev2.o, h: prev2.h, l: prev2.l, c: prev2.c, bull: false },
        { o: prev.o, h: prev.h, l: prev.l, c: prev.c, bull: false },
        { o: last.o, h: last.h, l: last.l, c: last.c, bull: true }
      ]
    });
  }

  // Sort: confirmed first, then by confidence
  return results.sort((a, b) => {
    if (a.status === 'confirmed' && b.status !== 'confirmed') return -1;
    if (b.status === 'confirmed' && a.status !== 'confirmed') return 1;
    return b.confidence - a.confidence;
  });
}

// ═══════════════════════════════════════════════════════════════════
//  SUPPORT & RESISTANCE — fractal + swing + volume cluster
// ═══════════════════════════════════════════════════════════════════
function computeSR(cs, currentPrice) {
  if (cs.length < 10) return { levels: [], pivot: null };

  // Pivot (PP H1)
  const rLen = cs.length;
  const pp = (cs[rLen-2].h + cs[rLen-2].l + cs[rLen-2].c) / 3;
  const r1 = 2 * pp - cs[rLen-2].l;
  const s1 = 2 * pp - cs[rLen-2].h;
  const r2 = pp + (cs[rLen-2].h - cs[rLen-2].l);
  const s2 = pp - (cs[rLen-2].h - cs[rLen-2].l);

  // Fractal swing highs/lows (5-bar fractal)
  const swingH = [], swingL = [];
  for (let i = 2; i < cs.length - 2; i++) {
    if (cs[i].h > cs[i-1].h && cs[i].h > cs[i-2].h && cs[i].h > cs[i+1].h && cs[i].h > cs[i+2].h) swingH.push(cs[i].h);
    if (cs[i].l < cs[i-1].l && cs[i].l < cs[i-2].l && cs[i].l < cs[i+1].l && cs[i].l < cs[i+2].l) swingL.push(cs[i].l);
  }

  // Cluster nearby levels
  function cluster(arr, tolerance) {
    const sorted = [...arr].sort((a, b) => a - b);
    const clusters = [];
    let i = 0;
    while (i < sorted.length) {
      let group = [sorted[i]];
      while (i + 1 < sorted.length && sorted[i + 1] - sorted[i] < sorted[i] * tolerance) {
        i++;
        group.push(sorted[i]);
      }
      clusters.push({ price: group.reduce((s,v)=>s+v)/group.length, strength: group.length });
      i++;
    }
    return clusters;
  }

  const rClusters = cluster(swingH, 0.005);
  const sClusters = cluster(swingL, 0.005);

  const levels = [];

  // Add pivot levels
  levels.push({ price: pp, type: 'pvt', label: 'PIVOT PP', strength: 3 });
  if (r1 > currentPrice * 0.998) levels.push({ price: r1, type: 'res', label: 'R1 PIVOT', strength: 2 });
  if (r2 > currentPrice * 0.998) levels.push({ price: r2, type: 'res', label: 'R2 PIVOT', strength: 2 });
  if (s1 < currentPrice * 1.002) levels.push({ price: s1, type: 'sup', label: 'S1 PIVOT', strength: 2 });
  if (s2 < currentPrice * 1.002) levels.push({ price: s2, type: 'sup', label: 'S2 PIVOT', strength: 2 });

  // Add swing clusters (near current price ±8%)
  rClusters.filter(c => c.price > currentPrice * 1.001 && c.price < currentPrice * 1.08)
    .sort((a,b) => a.price - b.price).slice(0, 3)
    .forEach(c => levels.push({ price: c.price, type: 'res', label: `SWING RES`, strength: Math.min(5, c.strength) }));

  sClusters.filter(c => c.price < currentPrice * 0.999 && c.price > currentPrice * 0.92)
    .sort((a,b) => b.price - a.price).slice(0, 3)
    .forEach(c => levels.push({ price: c.price, type: 'sup', label: `SWING SUP`, strength: Math.min(5, c.strength) }));

  // Deduplicate and sort
  const unique = [];
  levels.forEach(l => {
    if (!unique.some(u => Math.abs(u.price - l.price) / l.price < 0.003)) unique.push(l);
  });
  return { levels: unique.sort((a,b) => b.price - a.price), pivot: pp };
}

// ═══════════════════════════════════════════════════════════════════
//  MARKET REGIME CLASSIFICATION
// ═══════════════════════════════════════════════════════════════════
function classifyRegime(cs, adxData, bbData) {
  const { adx, diPlus, diMinus } = adxData;
  const lastBW = bbData.bw[bbData.bw.length - 1];
  const avgBW = bbData.bw.filter(v=>v!==null).slice(-20).reduce((s,v)=>s+v,0)/20;

  let regime = 'WEAK', desc = '';
  if (adx !== null) {
    if (adx > 35) {
      regime = 'TRENDING';
      desc = diPlus > diMinus ? 'Strong uptrend · DI+ dominant' : 'Strong downtrend · DI- dominant';
    } else if (adx > 22) {
      regime = 'TRENDING';
      desc = diPlus > diMinus ? 'Moderate uptrend developing' : 'Moderate downtrend developing';
    } else if (lastBW > avgBW * 1.5) {
      regime = 'VOLATILE';
      desc = 'High volatility expansion · Range wide · Caution';
    } else if (adx < 18) {
      regime = 'RANGING';
      desc = 'Low directional movement · Mean-reversion favored';
    } else {
      regime = 'WEAK';
      desc = 'Transitional phase · No clear edge';
    }
  }
  return { regime, desc, adx, diPlus, diMinus };
}

// ═══════════════════════════════════════════════════════════════════
//  STRATEGY SIGNAL GENERATOR
//  5 independent edge models
// ═══════════════════════════════════════════════════════════════════
function generateStrategies(cs, indicators) {
  const { rsi, macd, bb, atr, ema8, ema21, vwap, stoch, adxData } = indicators;
  const last = cs[cs.length - 1];
  const price = last.c;
  const strategies = [];

  // 1. RSI + EMA Trend Follow
  {
    let sig = 'FLAT', reason = '';
    if (rsi > 55 && price > ema21[ema21.length-1] && ema8[ema8.length-1] > ema21[ema21.length-1] && macd.lastHist > 0) {
      sig = 'LONG'; reason = `RSI ${rsi.toFixed(1)} bullish · Price above EMA21 · EMA8 > EMA21 · MACD histogram positive`;
    } else if (rsi < 45 && price < ema21[ema21.length-1] && ema8[ema8.length-1] < ema21[ema21.length-1] && macd.lastHist < 0) {
      sig = 'SHORT'; reason = `RSI ${rsi.toFixed(1)} bearish · Price below EMA21 · EMA8 < EMA21 · MACD histogram negative`;
    } else {
      reason = `RSI ${rsi.toFixed(1)} · Mixed signals — no clear edge for trend follow`;
    }
    const e = price, sl = sig === 'LONG' ? price - atr * 1.5 : sig === 'SHORT' ? price + atr * 1.5 : price;
    const tp = sig === 'LONG' ? price + atr * 3 : sig === 'SHORT' ? price - atr * 3 : price;
    strategies.push({ name: 'RSI + EMA TREND', sig, reason, entry: e, sl, tp });
  }

  // 2. VWAP Mean Reversion
  {
    const vwapLast = vwap[vwap.length - 1];
    const distPct = ((price - vwapLast) / vwapLast) * 100;
    let sig = 'FLAT', reason = '';
    if (distPct < -1.2 && rsi < 40) {
      sig = 'LONG'; reason = `Price ${distPct.toFixed(2)}% below VWAP · RSI ${rsi.toFixed(1)} oversold · Mean reversion setup`;
    } else if (distPct > 1.2 && rsi > 60) {
      sig = 'SHORT'; reason = `Price ${distPct.toFixed(2)}% above VWAP · RSI ${rsi.toFixed(1)} overbought · Mean reversion setup`;
    } else {
      reason = `Price ${distPct.toFixed(2)}% from VWAP — within normal range`;
    }
    const sl = sig === 'LONG' ? price - atr * 1.2 : sig === 'SHORT' ? price + atr * 1.2 : price;
    const tp = sig === 'LONG' ? vwapLast : sig === 'SHORT' ? vwapLast : price;
    strategies.push({ name: 'VWAP REVERSION', sig, reason, entry: price, sl, tp });
  }

  // 3. BB Squeeze Breakout
  {
    const upperBB = bb.upper[bb.upper.length - 1];
    const lowerBB = bb.lower[bb.lower.length - 1];
    const midBB   = bb.mid[bb.mid.length - 1];
    const bwArr   = bb.bw.filter(v=>v!==null);
    const avgBW   = bwArr.slice(-20).reduce((s,v)=>s+v,0)/20;
    const curBW   = bwArr[bwArr.length - 1];
    let sig = 'FLAT', reason = '';
    if (curBW > avgBW * 1.4 && price > upperBB) {
      sig = 'LONG'; reason = `BB breakout above upper band · Bandwidth ${curBW.toFixed(2)}% expanding · Momentum breakout`;
    } else if (curBW > avgBW * 1.4 && price < lowerBB) {
      sig = 'SHORT'; reason = `BB breakdown below lower band · Bandwidth expanding · Bearish breakout`;
    } else if (curBW < avgBW * 0.6) {
      reason = `BB squeeze forming (BW ${curBW.toFixed(2)}% vs avg ${avgBW.toFixed(2)}%) — breakout imminent, direction unclear`;
    } else {
      reason = `BB width ${curBW.toFixed(2)}% — no squeeze or breakout condition`;
    }
    const sl = sig === 'LONG' ? midBB : sig === 'SHORT' ? midBB : price;
    const tp = sig === 'LONG' ? price + (price - midBB) * 2 : sig === 'SHORT' ? price - (midBB - price) * 2 : price;
    strategies.push({ name: 'BB BREAKOUT', sig, reason, entry: price, sl, tp });
  }

  // 4. Stochastic Swing
  {
    const { k, d } = stoch;
    let sig = 'FLAT', reason = '';
    if (k !== null && d !== null) {
      if (k < 20 && d < 20 && k > d && rsi < 45) {
        sig = 'LONG'; reason = `Stoch K(${k.toFixed(1)}) crossed above D(${d.toFixed(1)}) in oversold zone · RSI confirms`;
      } else if (k > 80 && d > 80 && k < d && rsi > 55) {
        sig = 'SHORT'; reason = `Stoch K(${k.toFixed(1)}) crossed below D(${d.toFixed(1)}) in overbought zone · RSI confirms`;
      } else {
        reason = `Stoch K=${k.toFixed(1)} D=${d.toFixed(1)} · Not at extremes for swing entry`;
      }
    } else { reason = 'Insufficient data for stochastic'; }
    const sl = sig === 'LONG' ? price - atr * 1.3 : sig === 'SHORT' ? price + atr * 1.3 : price;
    const tp = sig === 'LONG' ? price + atr * 2.5 : sig === 'SHORT' ? price - atr * 2.5 : price;
    strategies.push({ name: 'STOCH SWING', sig, reason, entry: price, sl, tp });
  }

  // 5. ADX Breakout Rider
  {
    const { adx, diPlus, diMinus } = adxData;
    let sig = 'FLAT', reason = '';
    if (adx !== null) {
      if (adx > 25 && diPlus > diMinus && macd.lastHist > 0 && price > ema21[ema21.length-1]) {
        sig = 'LONG'; reason = `ADX ${adx.toFixed(1)} trending · DI+ ${diPlus.toFixed(1)} > DI- ${diMinus.toFixed(1)} · Ride the trend`;
      } else if (adx > 25 && diMinus > diPlus && macd.lastHist < 0 && price < ema21[ema21.length-1]) {
        sig = 'SHORT'; reason = `ADX ${adx.toFixed(1)} strong downtrend · DI- ${diMinus.toFixed(1)} > DI+ ${diPlus.toFixed(1)} · Short the trend`;
      } else {
        reason = `ADX ${adx ? adx.toFixed(1) : '—'} — ${adx < 20 ? 'trend too weak for breakout ride' : 'conflicting signals'}`;
      }
    } else { reason = 'Insufficient data for ADX calculation'; }
    const sl = sig === 'LONG' ? price - atr * 2 : sig === 'SHORT' ? price + atr * 2 : price;
    const tp = sig === 'LONG' ? price + atr * 4 : sig === 'SHORT' ? price - atr * 4 : price;
    strategies.push({ name: 'ADX TREND RIDER', sig, reason, entry: price, sl, tp });
  }

  return strategies;
}

// ═══════════════════════════════════════════════════════════════════
//  VOLUME PROFILE BUILDER
// ═══════════════════════════════════════════════════════════════════
function buildVolumeProfile(cs, buckets = 12) {
  if (!cs.length) return [];
  const lo = Math.min(...cs.map(c => c.l));
  const hi = Math.max(...cs.map(c => c.h));
  const step = (hi - lo) / buckets;
  const profile = Array.from({ length: buckets }, (_, i) => ({
    priceFrom: lo + i * step,
    priceTo: lo + (i + 1) * step,
    vol: 0
  }));
  cs.forEach(c => {
    const midP = (c.h + c.l) / 2;
    const idx = Math.min(buckets - 1, Math.floor((midP - lo) / step));
    profile[idx].vol += c.v;
  });
  const maxVol = Math.max(...profile.map(p => p.vol));
  const pocIdx = profile.reduce((mi, p, i, a) => p.vol > a[mi].vol ? i : mi, 0);
  return profile.map((p, i) => ({ ...p, pct: maxVol > 0 ? p.vol / maxVol * 100 : 0, isPOC: i === pocIdx })).reverse();
}

// ═══════════════════════════════════════════════════════════════════
//  CHART RENDERER — Real OHLCV candlestick chart
// ═══════════════════════════════════════════════════════════════════
function renderChart(cs, srLevels, ema8Arr, ema21Arr, vwapArr) {
  const wrap = document.getElementById('chartWrap');
  const canvas = document.getElementById('cvs');
  const dpr = window.devicePixelRatio || 1;
  const W = wrap.clientWidth;
  const H = Math.round(W * 0.55);
  canvas.width = W * dpr;
  canvas.height = H * dpr;
  canvas.style.height = H + 'px';
  const ctx = canvas.getContext('2d');
  ctx.scale(dpr, dpr);

  const PAD = { t: 12, r: 8, b: 24, l: 10 };
  const chartW = W - PAD.l - PAD.r;
  const chartH = H - PAD.t - PAD.b;

  // Show last N candles that fit
  const maxC = Math.floor(chartW / 6);
  const display = cs.slice(-Math.min(maxC, cs.length));
  const dn = display.length;

  const hiAll = Math.max(...display.map(c => c.h));
  const loAll = Math.min(...display.map(c => c.l));
  const pad = (hiAll - loAll) * 0.08;
  const priceHi = hiAll + pad, priceLo = loAll - pad;
  const priceRange = priceHi - priceLo || 1;

  function px(i) { return PAD.l + (i + 0.5) * (chartW / dn); }
  function py(p) { return PAD.t + chartH - ((p - priceLo) / priceRange) * chartH; }

  // Grid
  ctx.strokeStyle = '#1a2535'; ctx.lineWidth = 1;
  for (let i = 0; i <= 4; i++) {
    const y = PAD.t + (i / 4) * chartH;
    ctx.beginPath(); ctx.moveTo(PAD.l, y); ctx.lineTo(W - PAD.r, y); ctx.stroke();
    const price = priceHi - (i / 4) * priceRange;
    ctx.fillStyle = '#2a3d52'; ctx.font = `${7 * dpr / dpr}px 'DM Mono'`; ctx.textAlign = 'left';
    ctx.fillText(fmtPrice(price, sym), PAD.l + 2, y - 2);
  }

  // S/R lines
  srLevels.forEach(l => {
    const y = py(l.price);
    if (y < PAD.t || y > H - PAD.b) return;
    ctx.strokeStyle = l.type === 'res' ? 'rgba(255,61,90,.35)' : l.type === 'sup' ? 'rgba(0,230,118,.35)' : 'rgba(6,214,240,.3)';
    ctx.lineWidth = 1; ctx.setLineDash([4, 4]);
    ctx.beginPath(); ctx.moveTo(PAD.l, y); ctx.lineTo(W - PAD.r, y); ctx.stroke();
    ctx.setLineDash([]);
  });

  // VWAP
  const startIdx = cs.length - dn;
  ctx.strokeStyle = 'rgba(255,209,102,.75)'; ctx.lineWidth = 1.5; ctx.setLineDash([]);
  ctx.beginPath();
  display.forEach((c, i) => {
    const v = vwapArr[startIdx + i];
    if (v == null) return;
    const x = px(i), y = py(v);
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  });
  ctx.stroke();

  // EMA21
  ctx.strokeStyle = 'rgba(6,214,240,.65)'; ctx.lineWidth = 1.5;
  ctx.beginPath();
  display.forEach((c, i) => {
    const v = ema21Arr[startIdx + i];
    if (!v) return;
    const x = px(i), y = py(v);
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  });
  ctx.stroke();

  // EMA8
  ctx.strokeStyle = 'rgba(180,79,255,.7)'; ctx.lineWidth = 1;
  ctx.beginPath();
  display.forEach((c, i) => {
    const v = ema8Arr[startIdx + i];
    if (!v) return;
    const x = px(i), y = py(v);
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  });
  ctx.stroke();

  // Candles
  const cw = Math.max(2, chartW / dn * 0.65);
  display.forEach((c, i) => {
    const x = px(i);
    const bull = c.c >= c.o;
    const bodyTop = py(Math.max(c.o, c.c));
    const bodyBot = py(Math.min(c.o, c.c));
    const bodyH = Math.max(1, bodyBot - bodyTop);

    // Wick
    ctx.strokeStyle = bull ? '#00e676' : '#ff3d5a';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(x, py(c.h));
    ctx.lineTo(x, bodyTop);
    ctx.moveTo(x, bodyBot);
    ctx.lineTo(x, py(c.l));
    ctx.stroke();

    // Body
    ctx.fillStyle = bull ? 'rgba(0,230,118,.85)' : 'rgba(255,61,90,.85)';
    ctx.fillRect(x - cw / 2, bodyTop, cw, bodyH);
    if (bodyH > 1) {
      ctx.strokeStyle = bull ? '#00e676' : '#ff3d5a';
      ctx.lineWidth = 0.5;
      ctx.strokeRect(x - cw / 2, bodyTop, cw, bodyH);
    }
  });

  // X axis time labels
  const labelEvery = Math.max(1, Math.floor(dn / 5));
  ctx.fillStyle = '#2a3d52'; ctx.font = `8px 'DM Mono'`; ctx.textAlign = 'center';
  display.forEach((c, i) => {
    if (i % labelEvery !== 0) return;
    const d = new Date(c.t);
    const label = `${d.getHours().toString().padStart(2,'0')}:${d.getMinutes().toString().padStart(2,'0')}`;
    ctx.fillText(label, px(i), H - 8);
  });

  wrap.style.display = 'block';
}

// ═══════════════════════════════════════════════════════════════════
//  RENDER UI
// ═══════════════════════════════════════════════════════════════════
function renderContent(cs, ticker24h, patterns, srData, regime, indicators, strategies, vpData) {
  const last = cs[cs.length - 1];
  const price = last.c;
  const chgPct = ((parseFloat(ticker24h.priceChangePercent))).toFixed(2);
  const isUp = chgPct >= 0;

  // Price hero
  document.getElementById('hPair').textContent = `${sym} · ${tf.toUpperCase()}`;
  const hPrice = document.getElementById('hPrice');
  hPrice.textContent = fmtPrice(price, sym);
  hPrice.className = `p-main ${isUp ? 'up' : 'dn'}`;
  document.getElementById('hHigh').textContent = fmtPrice(parseFloat(ticker24h.highPrice), sym);
  document.getElementById('hLow').textContent = fmtPrice(parseFloat(ticker24h.lowPrice), sym);
  const hChg = document.getElementById('hChg');
  hChg.textContent = `${isUp ? '+' : ''}${chgPct}%`;
  hChg.className = `p-chg ${isUp ? 'up' : 'dn'}`;
  document.getElementById('hVol').textContent = `24h Vol: $${fmtVol(parseFloat(ticker24h.quoteVolume))}`;
  document.getElementById('hTime').textContent = new Date(last.t).toLocaleTimeString();
  document.getElementById('hCandles').textContent = `${cs.length} candles loaded`;
  document.getElementById('priceHero').style.display = 'flex';

  // Chart
  renderChart(cs, srData.levels, indicators.ema8, indicators.ema21, indicators.vwap);

  // Build main content
  let html = '';

  // REGIME
  html += `<div class="regime-banner ${regime.regime}">
    <div>
      <div class="reg-lbl ${regime.regime}">${regime.regime}</div>
      <div class="reg-desc">${regime.desc}</div>
    </div>
    <div class="reg-r">
      <div class="reg-adx">ADX ${regime.adx ? regime.adx.toFixed(1) : '—'}</div>
      <div class="reg-sub">DI+ ${regime.diPlus ? regime.diPlus.toFixed(1) : '—'} / DI- ${regime.diMinus ? regime.diMinus.toFixed(1) : '—'}</div>
    </div>
  </div>`;

  // INDICATORS
  const rsi = indicators.rsi;
  const rsiColor = rsi < 30 ? 'var(--bull)' : rsi > 70 ? 'var(--bear)' : 'var(--gold)';
  const rsiLabel = rsi < 30 ? 'OVERSOLD' : rsi > 70 ? 'OVERBOUGHT' : 'NEUTRAL';
  const vwapLast = indicators.vwap[indicators.vwap.length - 1];
  const bbLast = { u: indicators.bb.upper[indicators.bb.upper.length-1], l: indicators.bb.lower[indicators.bb.lower.length-1], m: indicators.bb.mid[indicators.bb.mid.length-1] };
  const bbPct = bbLast.u && bbLast.l ? ((price - bbLast.l) / (bbLast.u - bbLast.l) * 100).toFixed(0) : 50;
  const stochK = indicators.stoch.k;
  const stochD = indicators.stoch.d;
  const atrPct = (indicators.atr / price * 100).toFixed(2);
  const macdH = indicators.macd.lastHist;

  html += `<div class="sec">INDICATORS <span class="sec-ct">LIVE</span></div>`;
  html += `<div class="ind-grid">
    <div class="ind-card">
      <div class="ind-lbl">RSI 14</div>
      <div class="ind-val" style="color:${rsiColor}">${rsi ? rsi.toFixed(1) : '—'}</div>
      <div class="ind-sub" style="color:${rsiColor}">${rsiLabel}</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${rsi||50}%;background:${rsiColor}"></div></div>
    </div>
    <div class="ind-card">
      <div class="ind-lbl">MACD HIST</div>
      <div class="ind-val" style="color:${macdH >= 0 ? 'var(--bull)' : 'var(--bear)'}">${macdH ? macdH.toFixed(4) : '—'}</div>
      <div class="ind-sub" style="color:${macdH >= 0 ? 'var(--bull)' : 'var(--bear)'}">MACD: ${indicators.macd.lastMACD ? indicators.macd.lastMACD.toFixed(4) : '—'}</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${macdH >= 0 ? 75 : 25}%;background:${macdH >= 0 ? 'var(--bull)' : 'var(--bear)'}"></div></div>
    </div>
    <div class="ind-card">
      <div class="ind-lbl">BB %B</div>
      <div class="ind-val" style="color:${bbPct > 80 ? 'var(--bear)' : bbPct < 20 ? 'var(--bull)' : 'var(--gold)'}">${bbPct}%</div>
      <div class="ind-sub" style="color:var(--muted)">Width: ${indicators.bb.bw[indicators.bb.bw.length-1]?.toFixed(2)}%</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${bbPct}%;background:${bbPct>80?'var(--bear)':bbPct<20?'var(--bull)':'var(--gold)'}"></div></div>
    </div>
    <div class="ind-card">
      <div class="ind-lbl">STOCH K/D</div>
      <div class="ind-val" style="color:${stochK < 20 ? 'var(--bull)' : stochK > 80 ? 'var(--bear)' : 'var(--gold)'}">${stochK ? stochK.toFixed(1) : '—'}</div>
      <div class="ind-sub" style="color:var(--muted)">D: ${stochD ? stochD.toFixed(1) : '—'}</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${stochK||50}%;background:${stochK < 20 ? 'var(--bull)' : stochK > 80 ? 'var(--bear)' : 'var(--gold)'}"></div></div>
    </div>
    <div class="ind-card">
      <div class="ind-lbl">ATR 14</div>
      <div class="ind-val" style="color:var(--purple)">${fmtPrice(indicators.atr, sym)}</div>
      <div class="ind-sub" style="color:var(--muted)">${atrPct}% of price</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${Math.min(100, parseFloat(atrPct) * 20)}%;background:var(--purple)"></div></div>
    </div>
    <div class="ind-card">
      <div class="ind-lbl">VWAP</div>
      <div class="ind-val" style="color:var(--gold)">${fmtPrice(vwapLast, sym)}</div>
      <div class="ind-sub" style="color:${price >= vwapLast ? 'var(--bull)' : 'var(--bear)'}">Price ${price >= vwapLast ? 'above' : 'below'} VWAP</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${price >= vwapLast ? 75 : 25}%;background:${price >= vwapLast ? 'var(--bull)' : 'var(--bear)'}"></div></div>
    </div>
    <div class="ind-card">
      <div class="ind-lbl">EMA 8 / 21</div>
      <div class="ind-val" style="color:var(--cyan);font-size:14px;">${fmtPrice(indicators.ema8[indicators.ema8.length-1],sym)}</div>
      <div class="ind-sub" style="color:${indicators.ema8[indicators.ema8.length-1] > indicators.ema21[indicators.ema21.length-1] ? 'var(--bull)' : 'var(--bear)'}">EMA21: ${fmtPrice(indicators.ema21[indicators.ema21.length-1],sym)}</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${indicators.ema8[indicators.ema8.length-1] > indicators.ema21[indicators.ema21.length-1] ? 75 : 25}%;background:var(--cyan)"></div></div>
    </div>
    <div class="ind-card">
      <div class="ind-lbl">OBV TREND</div>
      <div class="ind-val" style="color:${indicators.obv[indicators.obv.length-1] > indicators.obv[indicators.obv.length-5] ? 'var(--bull)' : 'var(--bear)'};font-size:14px;">${indicators.obv[indicators.obv.length-1] > indicators.obv[indicators.obv.length-5] ? 'RISING' : 'FALLING'}</div>
      <div class="ind-sub" style="color:var(--muted)">On-Balance Volume</div>
      <div class="ind-bar"><div class="ind-bar-fill" style="width:${indicators.obv[indicators.obv.length-1] > indicators.obv[indicators.obv.length-5] ? 70 : 30}%;background:${indicators.obv[indicators.obv.length-1] > indicators.obv[indicators.obv.length-5] ? 'var(--bull)' : 'var(--bear)'}"></div></div>
    </div>
  </div>`;

  // CONSENSUS
  const longs = strategies.filter(s => s.sig === 'LONG').length;
  const shorts = strategies.filter(s => s.sig === 'SHORT').length;
  const flats = strategies.filter(s => s.sig === 'FLAT').length;
  const total = strategies.length;
  let consensus = 'FLAT';
  if (longs > shorts && longs > flats) consensus = 'LONG';
  else if (shorts > longs && shorts > flats) consensus = 'SHORT';
  const consensusPct = Math.round(Math.max(longs, shorts, flats) / total * 100);
  const r = 27, circ = 2 * Math.PI * r;
  const offset = circ - (consensusPct / 100) * circ;
  const ringColor = consensus === 'LONG' ? 'var(--bull)' : consensus === 'SHORT' ? 'var(--bear)' : 'var(--muted)';

  html += `<div class="sec">SIGNAL CONSENSUS <span class="sec-ct">${total} MODELS</span></div>`;
  html += `<div class="con-wrap"><div class="con-card">
    <div class="con-top">
      <div>
        <div class="con-lbl">CONSENSUS BIAS</div>
        <div class="con-dir ${consensus}">${consensus}</div>
      </div>
      <div class="con-ring">
        <svg width="62" height="62" viewBox="0 0 62 62">
          <circle class="ring-bg" cx="31" cy="31" r="${r}"/>
          <circle class="ring-fg" cx="31" cy="31" r="${r}" stroke="${ringColor}" stroke-dasharray="${circ}" stroke-dashoffset="${offset}"/>
        </svg>
        <div class="ring-pct" style="color:${ringColor}">${consensusPct}%</div>
      </div>
    </div>
    <div class="con-bars">
      <div class="con-row"><div class="con-row-lbl">LONG signals</div><div class="con-track"><div class="con-fill" style="width:${longs/total*100}%;background:var(--bull)"></div></div><div class="con-val" style="color:var(--bull)">${longs}/${total}</div></div>
      <div class="con-row"><div class="con-row-lbl">SHORT signals</div><div class="con-track"><div class="con-fill" style="width:${shorts/total*100}%;background:var(--bear)"></div></div><div class="con-val" style="color:var(--bear)">${shorts}/${total}</div></div>
      <div class="con-row"><div class="con-row-lbl">FLAT/WAIT</div><div class="con-track"><div class="con-fill" style="width:${flats/total*100}%;background:var(--muted)"></div></div><div class="con-val" style="color:var(--muted)">${flats}/${total}</div></div>
    </div>
  </div></div>`;

  // PATTERNS
  html += `<div class="sec">CANDLESTICK PATTERNS <span class="sec-ct">${patterns.length} DETECTED</span></div>`;
  if (patterns.length === 0) {
    html += `<div class="empty"><div class="empty-icon">🔍</div>No significant patterns detected<br><span style="opacity:.5">Try a different timeframe</span></div>`;
  } else {
    html += `<div class="pats-wrap">`;
    patterns.slice(0, 12).forEach(p => {
      const vizH = 40, vizW_unit = 14;
      let vizHtml = `<div class="pc-viz">`;
      if (p.viz && p.viz.length) {
        p.viz.forEach(v => {
          const vRange = p.viz.reduce((r, c) => Math.max(r, c.h), -Infinity) - p.viz.reduce((r, c) => Math.min(r, c.l), Infinity);
          const scale = vRange > 0 ? vizH / vRange : 1;
          const baseL = p.viz.reduce((r, c) => Math.min(r, c.l), Infinity);
          const bH = Math.max(2, Math.abs(v.c - v.o) * scale);
          const bTop = vizH - (Math.max(v.o, v.c) - baseL) * scale;
          const wTop = vizH - (v.h - baseL) * scale;
          const wBot = vizH - (v.l - baseL) * scale;
          const col = v.bull ? 'var(--bull)' : 'var(--bear)';
          vizHtml += `<div class="cv">
            <div class="cv-wick" style="height:${Math.max(1,bTop-wTop)}px;background:${col}"></div>
            <div class="cv-body" style="height:${bH}px;background:${v.bull ? 'rgba(0,230,118,.8)' : 'rgba(255,61,90,.8)'};border:1px solid ${col}"></div>
            <div class="cv-wick" style="height:${Math.max(1,wBot-bTop-bH)}px;background:${col}"></div>
          </div>`;
        });
      }
      vizHtml += `</div>`;
      const sigClass = p.signal === 'LONG' ? 'b-long' : p.signal === 'SHORT' ? 'b-short' : 'b-neu';
      const sigText = p.signal === 'LONG' ? '▲ LONG' : p.signal === 'SHORT' ? '▼ SHORT' : '◆ NEUTRAL';
      html += `<div class="pcard ${p.type} ${p.status === 'forming' ? 'forming' : ''}">
        <div class="pc-hdr">
          <div class="pc-name ${p.type}">${p.name}</div>
          <div class="pc-badges">
            <span class="badge ${sigClass}">${sigText}</span>
            <span class="badge ${p.status === 'forming' ? 'b-forming' : 'b-conf'}">${p.status.toUpperCase()}</span>
            <span class="badge b-candles">${p.candleCount}C</span>
          </div>
        </div>
        <div class="pc-body">
          ${vizHtml}
          <div class="pc-desc">${p.desc}</div>
          <div class="pc-metrics">
            <div class="pm">
              <div class="pm-lbl">CONFIDENCE</div>
              <div class="conf-wrap">
                <div class="conf-track"><div class="conf-fill ${p.type}" style="width:${p.confidence}%"></div></div>
                <div class="pm-val" style="color:${p.type==='bull'?'var(--bull)':p.type==='bear'?'var(--bear)':'var(--gold)'}">${p.confidence}%</div>
              </div>
            </div>
            <div class="pm">
              <div class="pm-lbl">SIGNAL</div>
              <div class="pm-val" style="color:${p.type==='bull'?'var(--bull)':p.type==='bear'?'var(--bear)':'var(--gold)'}">${p.signal}</div>
            </div>
          </div>
        </div>
      </div>`;
    });
    html += `</div>`;
  }

  // S/R LEVELS
  html += `<div class="sec">SUPPORT & RESISTANCE <span class="sec-ct">${srData.levels.length} LEVELS</span></div>`;
  html += `<div class="sr-wrap">`;
  srData.levels.slice(0, 10).forEach(l => {
    const dist = ((l.price - price) / price * 100);
    const distStr = (dist >= 0 ? '+' : '') + dist.toFixed(2) + '%';
    html += `<div class="sr-item ${l.type}">
      <div class="sr-dot ${l.type}"></div>
      <div class="sr-lbl">${l.label}</div>
      <div class="sr-price ${l.type}">${fmtPrice(l.price, sym)}</div>
      <div class="sr-str">${[1,2,3,4,5].map(i => `<div class="sr-bar ${i <= l.strength ? 'on' : ''} ${l.type}"></div>`).join('')}</div>
      <div class="sr-dist" style="color:${l.type==='res'?'var(--bear)':l.type==='sup'?'var(--bull)':'var(--cyan)'}">${distStr}</div>
    </div>`;
  });
  html += `</div>`;

  // STRATEGIES
  html += `<div class="sec">STRATEGY SIGNALS <span class="sec-ct">5 MODELS</span></div>`;
  html += `<div class="strat-wrap">`;
  strategies.forEach(s => {
    html += `<div class="strat-card">
      <div class="strat-hdr">
        <div class="strat-name">${s.name}</div>
        <div class="sig-badge ${s.sig}">${s.sig === 'LONG' ? '▲ LONG' : s.sig === 'SHORT' ? '▼ SHORT' : '— FLAT'}</div>
      </div>
      <div class="strat-reason">${s.reason}</div>
      ${s.sig !== 'FLAT' ? `<div class="strat-levels">
        <div class="lv-box"><div class="lv-lbl">ENTRY</div><div class="lv-val lv-e">${fmtPrice(s.entry,sym)}</div></div>
        <div class="lv-box"><div class="lv-lbl">STOP</div><div class="lv-val lv-s">${fmtPrice(s.sl,sym)}</div></div>
        <div class="lv-box"><div class="lv-lbl">TARGET</div><div class="lv-val lv-t">${fmtPrice(s.tp,sym)}</div></div>
      </div>` : ''}
    </div>`;
  });
  html += `</div>`;

  // VOLUME PROFILE
  html += `<div class="sec">VOLUME PROFILE <span class="sec-ct">PRICE × VOL</span></div>`;
  html += `<div class="vp-wrap"><div class="vp-bars">`;
  vpData.forEach(vp => {
    const midP = (vp.priceFrom + vp.priceTo) / 2;
    html += `<div class="vp-row">
      <div class="vp-lbl">${fmtPrice(midP, sym)}</div>
      <div class="vp-track"><div class="vp-fill ${vp.isPOC ? 'poc' : vp.pct > 60 ? 'hi' : 'lo'}" style="width:${vp.pct}%"></div></div>
      <div class="vp-vol">${fmtVol(vp.vol)}</div>
      ${vp.isPOC ? '<div class="poc-tag">POC</div>' : ''}
    </div>`;
  });
  html += `</div></div>`;

  // Disclaimer
  html += `<div class="disc">⚠ FOR EDUCATIONAL PURPOSES ONLY. This is not financial advice. Candlestick patterns indicate probability, not certainty. Always apply your own risk management. Past patterns do not guarantee future results. Never risk more than you can afford to lose.</div>`;

  document.getElementById('mainContent').innerHTML = html;
}

// ═══════════════════════════════════════════════════════════════════
//  MAIN SCAN FUNCTION
// ═══════════════════════════════════════════════════════════════════
async function runScan() {
  if (scanning) return;
  scanning = true;

  const btn = document.getElementById('scanBtn');
  btn.textContent = '⟳ FETCHING DATA...';
  btn.classList.add('busy');
  document.getElementById('liveDot').style.background = 'var(--gold)';

  try {
    showToast(`Fetching ${sym} ${tf} from Binance...`, 'var(--cyan)');

    // 1. Fetch OHLCV candles (200 bars)
    btn.textContent = '⟳ LOADING CANDLES...';
    const [klines, ticker] = await Promise.all([
      fetchKlines(sym, tf, 200),
      fetch24h(sym)
    ]);

    if (!klines || klines.length < 10) throw new Error('Insufficient candle data');
    candles = klines;

    showToast(`✓ ${klines.length} candles loaded`, 'var(--bull)');
    btn.textContent = '⟳ COMPUTING INDICATORS...';

    // 2. Extract close, high, low arrays
    const closes = candles.map(c => c.c);
    const highs  = candles.map(c => c.h);
    const lows   = candles.map(c => c.l);

    // 3. Compute all indicators from real OHLCV
    const ema8  = ema(closes, 8);
    const ema21 = ema(closes, 21);
    const ema50 = ema(closes, 50);
    const vwap  = computeVWAP(candles);
    const rsi   = computeRSI(closes);
    const macd  = computeMACD(closes);
    const bb    = computeBB(closes);
    const { atr } = computeATR(candles);
    const adxData = computeADX(candles);
    const stoch = computeStoch(candles);
    const obv   = computeOBV(candles);

    const indicators = { ema8, ema21, ema50, vwap, rsi, macd, bb, atr, adxData, stoch, obv };

    btn.textContent = '⟳ DETECTING PATTERNS...';

    // 4. Detect patterns on REAL candle data
    const patterns = detectPatterns(candles);

    // 5. S/R levels
    const price = candles[candles.length - 1].c;
    const srData = computeSR(candles, price);

    // 6. Market regime
    const regime = classifyRegime(candles, adxData, bb);

    // 7. Strategy signals
    const strategies = generateStrategies(candles, indicators);

    // 8. Volume profile
    const vpData = buildVolumeProfile(candles.slice(-50), 14);

    btn.textContent = '⟳ RENDERING...';

    // 9. Render everything
    renderContent(candles, ticker, patterns, srData, regime, indicators, strategies, vpData);

    btn.textContent = `↺ REFRESH (${klines.length}C LOADED)`;
    btn.classList.remove('busy');
    document.getElementById('liveDot').style.background = 'var(--bull)';
    showToast(`✓ ${patterns.length} patterns detected`, 'var(--bull)');

  } catch (err) {
    console.error('Scan error:', err);
    btn.textContent = '▶ SCAN MARKET';
    btn.classList.remove('busy');
    document.getElementById('liveDot').style.background = 'var(--bear)';
    showToast(`Error: ${err.message}`, 'var(--bear)');

    document.getElementById('mainContent').innerHTML = `
      <div class="empty">
        <div class="empty-icon">⚠️</div>
        <div style="color:var(--bear)">FETCH ERROR</div>
        <div style="margin-top:8px;opacity:.7">${err.message}</div>
        <div style="margin-top:8px;opacity:.5;font-size:9px">Check your internet connection<br>Binance may be unavailable in your region</div>
      </div>`;
  }

  scanning = false;
}

// Auto-run on load
window.addEventListener('load', () => {
  setTimeout(runScan, 400);
});
</script>
</body>
</html>
