<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>ВЕНСУС · 500 КМ/Ч</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;user-select:none;-webkit-user-select:none;-webkit-tap-highlight-color:transparent}
html,body{width:100%;height:100%;overflow:hidden;background:#000;font-family:'Courier New',monospace;color:#e8eef5;touch-action:none}
canvas{display:block}
#ui{position:fixed;inset:0;pointer-events:none;z-index:10}
#top-left{position:absolute;top:10px;left:10px}
#char-card{background:linear-gradient(135deg,rgba(10,18,30,.92),rgba(8,12,22,.85));border-left:3px solid #38bdf8;padding:8px 12px;border-radius:6px;box-shadow:0 4px 24px rgba(0,0,0,.6);backdrop-filter:blur(6px);min-width:180px}
#char-name{font-size:16px;font-weight:800;letter-spacing:2px;color:#38bdf8;text-shadow:0 0 18px rgba(56,189,248,.5)}
#char-role{font-size:9px;color:#7a8ba0;letter-spacing:1px;margin-top:2px}
.meter{margin-top:6px}
.meter-label{display:flex;justify-content:space-between;font-size:9px;letter-spacing:1px;color:#9fb2c6;margin-bottom:2px}
.meter-track{height:5px;background:rgba(255,255,255,.07);border-radius:3px;overflow:hidden}
.meter-fill{height:100%;border-radius:3px;transition:width .12s linear,background .3s}
#slip-fill{background:linear-gradient(90deg,#22d3ee,#38bdf8);width:0%}
#fat-fill{background:linear-gradient(90deg,#f59e0b,#ef4444);width:0%}
#sus-fill{background:linear-gradient(90deg,#fbbf24,#ef4444);width:0%}
#top-right{position:absolute;top:10px;right:10px;text-align:right}
#speed-wrap{background:linear-gradient(135deg,rgba(10,18,30,.92),rgba(8,12,22,.85));border-right:3px solid #ef4444;padding:6px 12px;border-radius:6px;box-shadow:0 4px 24px rgba(0,0,0,.6);backdrop-filter:blur(6px)}
#speed{font-size:36px;font-weight:900;line-height:.9;color:#ef4444;text-shadow:0 0 24px rgba(239,68,68,.6);font-variant-numeric:tabular-nums}
#speed-unit{font-size:9px;color:#7a8ba0;letter-spacing:3px;margin-top:2px}
#timer{margin-top:6px;font-size:14px;color:#38bdf8;letter-spacing:2px;background:rgba(56,189,248,.1);border:1px solid rgba(56,189,248,.3);padding:3px 10px;border-radius:15px;display:inline-block;font-variant-numeric:tabular-nums}
#money{margin-top:4px;font-size:12px;color:#4caf50;letter-spacing:1px;background:rgba(76,175,80,.1);border:1px solid rgba(76,175,80,.3);padding:3px 10px;border-radius:15px;display:inline-block;font-variant-numeric:tabular-nums}
#social-stats{margin-top:4px;font-size:11px;color:#f472b6;letter-spacing:1px;background:rgba(244,114,182,.1);border:1px solid rgba(244,114,182,.3);padding:3px 10px;border-radius:15px;display:inline-block;font-variant-numeric:tabular-nums}
#cam-badge{position:absolute;top:10px;left:50%;transform:translateX(-50%);background:rgba(10,18,30,.9);border:1px solid #38bdf8;padding:5px 12px;border-radius:15px;font-size:9px;letter-spacing:2px;color:#38bdf8;text-shadow:0 0 10px rgba(56,189,248,.5);white-space:nowrap}
#bottom-center{position:absolute;bottom:100px;left:50%;transform:translateX(-50%);width:min(600px,90vw)}
#subtitle{background:linear-gradient(135deg,rgba(10,18,30,.95),rgba(8,12,22,.9));border:1px solid rgba(56,189,248,.25);border-radius:8px;padding:10px 16px;font-size:13px;line-height:1.4;text-align:center;opacity:0;transition:opacity .45s;box-shadow:0 6px 30px rgba(0,0,0,.7);backdrop-filter:blur(8px)}
#subtitle.show{opacity:1}
#subtitle .who{color:#38bdf8;font-weight:800;margin-right:8px;letter-spacing:1px}
#subtitle .who.danger{color:#ef4444}
#prompt{position:absolute;bottom:180px;left:50%;transform:translateX(-50%);font-size:11px;letter-spacing:2px;color:#22d3ee;opacity:0;transition:opacity .25s;text-shadow:0 0 14px rgba(34,211,238,.7);animation:pulse 1.4s infinite;white-space:nowrap}
#prompt.show{opacity:1}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.45}}
#balaclava{position:fixed;inset:0;pointer-events:none;z-index:7;background:radial-gradient(ellipse 55% 60% at 50% 50%,transparent 40%,rgba(0,0,0,.85) 100%)}
#flash{position:fixed;inset:0;pointer-events:none;z-index:15;background:#fff;opacity:0}

#mobile-controls{position:fixed;inset:0;pointer-events:none;z-index:20;display:none}
#mobile-controls.show{display:block}
.touch-btn{position:absolute;pointer-events:auto;background:rgba(56,189,248,.15);border:2px solid rgba(56,189,248,.5);border-radius:50%;color:#38bdf8;font-family:inherit;font-size:11px;font-weight:bold;display:flex;align-items:center;justify-content:center;backdrop-filter:blur(4px);transition:all .1s;touch-action:none}
.touch-btn:active{background:rgba(56,189,248,.4);transform:scale(.95)}
.touch-btn.small{width:50px;height:50px;font-size:10px}
.touch-btn.medium{width:60px;height:60px;font-size:12px}
.touch-btn.large{width:80px;height:80px;font-size:14px}
#btn-grip{bottom:80px;right:20px;background:rgba(239,68,68,.2);border-color:rgba(239,68,68,.6);color:#ef4444}
#btn-lie{bottom:80px;right:90px;background:rgba(245,158,11,.2);border-color:rgba(245,158,11,.6);color:#f59e0b}
#btn-cam{bottom:160px;right:20px;background:rgba(34,211,238,.2);border-color:rgba(34,211,238,.6);color:#22d3ee}
#btn-flash{bottom:160px;right:90px;background:rgba(255,255,100,.2);border-color:rgba(255,255,100,.6);color:#ffff64}
#joystick{position:absolute;bottom:40px;left:40px;width:120px;height:120px;pointer-events:auto}
#joystick-base{position:absolute;width:100%;height:100%;background:rgba(56,189,248,.1);border:2px solid rgba(56,189,248,.3);border-radius:50%;backdrop-filter:blur(4px)}
#joystick-thumb{position:absolute;width:50px;height:50px;background:rgba(56,189,248,.4);border:2px solid rgba(56,189,248,.6);border-radius:50%;top:50%;left:50%;transform:translate(-50%,-50%);pointer-events:none;transition:transform .1s}

.menu-screen{position:fixed;inset:0;z-index:30;display:none;flex-direction:column;justify-content:center;align-items:center;text-align:center;padding:20px;background:transparent}
.menu-screen.show{display:flex}
.menu-screen h1{font-size:32px;font-weight:900;letter-spacing:8px;color:#fff;text-shadow:0 0 50px rgba(56,189,248,.45);margin-bottom:6px}
.menu-screen .sub{font-size:11px;letter-spacing:4px;color:#38bdf8;margin-bottom:24px}
.menu-screen p{color:#e8eef5;font-size:12px;line-height:1.7;max-width:500px;margin:6px 0;text-shadow:0 2px 8px rgba(0,0,0,.9)}
.menu-screen .warn{margin-top:20px;font-size:10px;color:#ef4444;letter-spacing:1px;border:1px solid rgba(239,68,68,.35);background:rgba(239,68,68,.08);padding:10px 16px;border-radius:6px;max-width:450px;line-height:1.6}
.menu-btn{margin-top:15px;padding:12px 36px;background:rgba(10,18,30,.85);border:2px solid #38bdf8;color:#38bdf8;font-family:inherit;font-size:13px;font-weight:800;letter-spacing:3px;cursor:pointer;border-radius:4px;transition:all .25s;pointer-events:auto;min-width:220px;backdrop-filter:blur(6px)}
.menu-btn:active{background:#38bdf8;color:#000;box-shadow:0 0 30px rgba(56,189,248,.6)}
.menu-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;max-width:500px;margin:15px 0}
.menu-grid .menu-btn{min-width:auto;margin:0;padding:10px 20px;font-size:12px}
.back-btn{position:absolute;top:20px;left:50px;padding:10px 20px;background:rgba(10,18,30,.85);border:1px solid #666;color:#888;font-family:inherit;font-size:11px;cursor:pointer;border-radius:4px;pointer-events:auto;backdrop-filter:blur(6px)}
.back-btn:active{border-color:#38bdf8;color:#38bdf8}
.level-card{background:rgba(10,18,30,.85);border:1px solid rgba(255,255,255,.1);border-radius:8px;padding:15px;margin-bottom:10px;cursor:pointer;transition:all .2s;max-width:500px;width:100%;pointer-events:auto;backdrop-filter:blur(6px)}
.level-card:active{border-color:#38bdf8;background:rgba(56,189,248,.1)}
.level-card.locked{opacity:0.4;cursor:not-allowed}
.level-name{font-size:16px;font-weight:bold;color:#fff;letter-spacing:2px}
.level-desc{font-size:10px;color:#888;margin-top:4px}
.level-stats{display:flex;gap:15px;margin-top:8px;font-size:10px;color:#22d3ee;flex-wrap:wrap}
.level-reward{font-size:11px;color:#4caf50;margin-top:4px}

#shop-menu{position:fixed;inset:0;z-index:30;display:none;background:rgba(2,4,10,.92);justify-content:center;align-items:center;padding:20px;backdrop-filter:blur(8px)}
#shop-menu.show{display:flex}
.shop-wrapper{width:95%;max-width:600px;max-height:85vh;background:linear-gradient(135deg,rgba(10,18,30,.98),rgba(8,12,22,.98));border:2px solid #38bdf8;border-radius:12px;padding:20px 25px;display:flex;flex-direction:column;box-shadow:0 0 60px rgba(56,189,248,.3)}
.shop-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:15px;flex-shrink:0;flex-wrap:wrap;gap:10px}
.shop-header h2{color:#38bdf8;font-size:22px;letter-spacing:4px;text-shadow:0 0 20px rgba(56,189,248,.5)}
.shop-balance{color:#4caf50;font-size:14px;letter-spacing:2px;background:rgba(76,175,80,.1);padding:6px 12px;border-radius:15px;border:1px solid rgba(76,175,80,.3)}
.shop-content{flex:1;min-height:0;position:relative;margin-bottom:15px}
.shop-list{height:100%;overflow-y:auto;padding:8px;scrollbar-width:thin;scrollbar-color:#38bdf8 #0a0a15}
.shop-list::-webkit-scrollbar{width:8px}
.shop-list::-webkit-scrollbar-track{background:#0a0a15;border-radius:4px}
.shop-list::-webkit-scrollbar-thumb{background:linear-gradient(180deg,#38bdf8,#1a4a6a);border-radius:4px}
.item-card{display:flex;align-items:center;gap:12px;background:linear-gradient(135deg,rgba(255,255,255,.06),rgba(255,255,255,.02));border:2px solid rgba(255,255,255,.1);border-radius:8px;padding:12px 15px;margin-bottom:8px;transition:all .25s;pointer-events:auto}
.item-card:active{border-color:#38bdf8;background:linear-gradient(135deg,rgba(56,189,248,.1),rgba(56,189,248,.05))}
.item-icon{width:45px;height:45px;border-radius:8px;flex-shrink:0;box-shadow:0 0 15px rgba(0,0,0,.5);border:2px solid rgba(255,255,255,.15);display:flex;align-items:center;justify-content:center;font-size:22px;background:#38bdf8}
.item-details{flex:1;min-width:0}
.item-title{font-size:14px;font-weight:bold;letter-spacing:1px;color:#fff}
.item-desc{font-size:9px;color:#888;margin-top:3px;letter-spacing:1px}
.item-stats{margin-top:4px;font-size:10px;color:#22d3ee}
.buy-btn{padding:8px 16px;background:transparent;border:2px solid #38bdf8;color:#38bdf8;font-family:inherit;font-size:10px;font-weight:bold;letter-spacing:1px;cursor:pointer;border-radius:5px;min-width:100px;transition:all .2s;pointer-events:auto}
.buy-btn:active:not(:disabled){background:#38bdf8;color:#000;box-shadow:0 0 15px rgba(56,189,248,.5)}
.buy-btn:disabled{border-color:#444;color:#555;cursor:not-allowed;opacity:.5}
.buy-btn.owned{border-color:#4caf50;color:#4caf50;background:rgba(76,175,80,.1)}
.buy-btn.owned:active{background:#4caf50;color:#000}
.buy-btn.equipped{border-color:#f59e0b;color:#f59e0b;background:rgba(245,158,11,.15)}
.shop-close{padding:12px;background:transparent;border:2px solid #ef4444;color:#ef4444;font-family:inherit;font-size:12px;font-weight:bold;letter-spacing:2px;cursor:pointer;border-radius:6px;width:100%;flex-shrink:0;transition:all .2s;pointer-events:auto}
.shop-close:active{background:#ef4444;color:#000;box-shadow:0 0 15px rgba(239,68,68,.5)}

#prologue{position:fixed;inset:0;z-index:25;display:none;background:#000;pointer-events:auto}
#prologue.show{display:block}
#prologue-canvas{width:100%;height:100%;display:block}
#prologue-ui{position:absolute;bottom:0;left:0;right:0;background:linear-gradient(180deg,transparent 0%,rgba(0,0,0,.95) 30%);padding:30px 20px 20px;pointer-events:auto}
#prologue-speaker{color:#38bdf8;font-weight:bold;font-size:14px;margin-bottom:6px;letter-spacing:1px;text-shadow:0 0 10px rgba(56,189,248,.5)}
#prologue-text{color:#e8eef5;font-size:13px;line-height:1.5;min-height:35px}
#prologue-next{margin-top:12px;padding:10px 24px;background:transparent;border:2px solid #38bdf8;color:#38bdf8;font-family:inherit;font-size:11px;font-weight:bold;letter-spacing:2px;cursor:pointer;border-radius:4px;transition:all .2s;pointer-events:auto;width:100%}
#prologue-next:active{background:#38bdf8;color:#000}
#prologue-chapter{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);text-align:center;opacity:0;transition:opacity 1s;pointer-events:none}
#prologue-chapter.show{opacity:1}
#prologue-chapter .num{font-size:12px;letter-spacing:6px;color:#38bdf8;margin-bottom:10px}
#prologue-chapter .name{font-size:36px;font-weight:900;letter-spacing:3px;color:#fff;text-shadow:0 0 30px rgba(56,189,248,.5)}

#cinematic{position:fixed;inset:0;z-index:25;display:none;background:#000;pointer-events:none}
#cinematic.show{display:block}
#cinematic-text{position:absolute;bottom:80px;left:50%;transform:translateX(-50%);color:#fff;font-size:18px;letter-spacing:3px;text-align:center;text-shadow:0 0 20px rgba(0,0,0,.8);opacity:0;transition:opacity 1s}
#cinematic-text.show{opacity:1}

#like-popup{position:fixed;top:80px;left:50%;transform:translateX(-50%);background:rgba(244,114,182,.9);color:#fff;padding:8px 20px;border-radius:20px;font-size:12px;font-weight:bold;letter-spacing:2px;opacity:0;transition:opacity .3s;pointer-events:none;z-index:25;box-shadow:0 4px 20px rgba(244,114,182,.5)}
#like-popup.show{opacity:1}

/* === ЭКРАН ИНСТРУКЦИИ === */
#instruction-menu{position:fixed;inset:0;z-index:30;display:none;background:rgba(2,4,10,.95);justify-content:center;align-items:center;padding:20px;backdrop-filter:blur(8px)}
#instruction-menu.show{display:flex}
.instruction-wrapper{width:95%;max-width:700px;max-height:90vh;background:linear-gradient(135deg,rgba(10,18,30,.98),rgba(8,12,22,.98));border:2px solid #38bdf8;border-radius:12px;padding:25px 30px;box-shadow:0 0 60px rgba(56,189,248,.3);overflow-y:auto}
.instruction-wrapper h2{color:#38bdf8;font-size:28px;letter-spacing:6px;text-shadow:0 0 20px rgba(56,189,248,.5);margin-bottom:20px;text-align:center}
.instruction-section{margin-bottom:20px;padding-bottom:15px;border-bottom:1px solid rgba(56,189,248,.2)}
.instruction-section:last-child{border-bottom:none}
.instruction-section h3{color:#f59e0b;font-size:16px;letter-spacing:3px;margin-bottom:10px}
.instruction-section p,.instruction-section li{color:#c8d4e0;font-size:12px;line-height:1.7;letter-spacing:1px}
.instruction-section ul{list-style:none;padding-left:0}
.instruction-section li{padding:4px 0 4px 20px;position:relative}
.instruction-section li::before{content:'▸';position:absolute;left:0;color:#38bdf8;font-weight:bold}
.instruction-section b{color:#38bdf8}
.instruction-section .key{display:inline-block;background:rgba(56,189,248,.15);border:1px solid #38bdf8;border-radius:4px;padding:2px 8px;margin:0 3px;font-size:11px;color:#38bdf8;font-weight:bold}
.instruction-close{margin-top:15px;padding:12px;background:transparent;border:2px solid #ef4444;color:#ef4444;font-family:inherit;font-size:13px;font-weight:bold;letter-spacing:3px;cursor:pointer;border-radius:6px;width:100%;transition:all .2s;pointer-events:auto}
.instruction-close:active{background:#ef4444;color:#000;box-shadow:0 0 15px rgba(239,68,68,.5)}

@media (min-width:768px){
  .menu-screen h1{font-size:46px}
  .menu-screen .sub{font-size:13px}
  .menu-screen p{font-size:14px}
  .menu-btn{padding:14px 48px;font-size:14px;min-width:280px}
  .menu-grid .menu-btn{padding:14px 36px}
  .back-btn{font-size:12px;padding:10px 24px}
  .level-name{font-size:18px}
  .level-desc{font-size:12px}
  .level-stats{font-size:11px}
  .shop-wrapper{width:700px}
  .shop-header h2{font-size:28px}
  .shop-balance{font-size:18px}
  .item-title{font-size:16px}
  .item-desc{font-size:11px}
  .item-stats{font-size:12px}
  .buy-btn{font-size:12px;padding:10px 22px;min-width:130px}
  .shop-close{font-size:13px;padding:14px}
  #prologue-chapter .name{font-size:48px}
  #prologue-speaker{font-size:16px}
  #prologue-text{font-size:15px}
  #prologue-next{width:auto;padding:10px 28px}
  .instruction-wrapper h2{font-size:32px}
  .instruction-section h3{font-size:18px}
  .instruction-section p,.instruction-section li{font-size:13px}
}
</style>
</head>
<body>
<canvas id="c"></canvas>

<div id="balaclava"></div>
<div id="flash"></div>
<div id="like-popup">👍 +100 ЛАЙКОВ!</div>

<div id="ui">
  <div id="top-left">
    <div id="char-card">
      <div id="char-name">ВЕНСУС</div>
      <div id="char-role">НА КРЫШЕ · БАЛАКЛАВА · НОЧЬ</div>
      <div class="meter"><div class="meter-label"><span>СОСКАЛЬЗЫВАНИЕ</span><span id="slip-v">0%</span></div><div class="meter-track"><div class="meter-fill" id="slip-fill"></div></div></div>
      <div class="meter"><div class="meter-label"><span>УСТАЛОСТЬ</span><span id="fat-v">0%</span></div><div class="meter-track"><div class="meter-fill" id="fat-fill"></div></div></div>
      <div class="meter" id="sus-meter" style="display:none"><div class="meter-label"><span>ПАЛЕВНОСТЬ</span><span id="sus-v">0%</span></div><div class="meter-track"><div class="meter-fill" id="sus-fill"></div></div></div>
    </div>
  </div>
  <div id="top-right">
    <div id="speed-wrap"><div id="speed">0</div><div id="speed-unit">КМ / Ч</div></div>
    <div id="timer">02:00</div>
    <div id="money">$0</div>
    <div id="social-stats">❤️ 0 · 👥 0</div>
  </div>
  <div id="cam-badge">ВЕНСУС · 1-Е ЛИЦО · [V]</div>
  <div id="prompt">ДЕРЖИСЬ</div>
</div>

<div id="mobile-controls">
  <div id="joystick"><div id="joystick-base"></div><div id="joystick-thumb"></div></div>
  <button class="touch-btn large" id="btn-grip">ДЕРЖ</button>
  <button class="touch-btn medium" id="btn-lie">ЛЕЧЬ</button>
  <button class="touch-btn small" id="btn-cam">CAM</button>
  <button class="touch-btn small" id="btn-flash">🔦</button>
</div>

<div id="prologue">
  <canvas id="prologue-canvas"></canvas>
  <div id="prologue-chapter"><div class="num" id="pl-ch-num">ПРОЛОГ</div><div class="name" id="pl-ch-name">ПЕРЕД САПСАНОМ</div></div>
  <div id="prologue-ui"><div id="prologue-speaker"></div><div id="prologue-text"></div><button id="prologue-next">ДАЛЕЕ →</button></div>
</div>

<div id="cinematic">
  <div id="cinematic-text"></div>
</div>

<div id="shop-menu">
  <div class="shop-wrapper">
    <div class="shop-header"><h2>СНАРЯЖЕНИЕ</h2><div class="shop-balance" id="menu-shop-money">БАЛАНС: $0</div></div>
    <div class="shop-content"><div class="shop-list" id="menu-shop-list"></div></div>
    <button class="shop-close" id="shop-close-btn">ЗАКРЫТЬ</button>
  </div>
</div>

<!-- ЭКРАН ИНСТРУКЦИИ -->
<div id="instruction-menu">
  <div class="instruction-wrapper">
    <h2>📖 ИНСТРУКЦИЯ</h2>
    
    <div class="instruction-section">
      <h3>🎯 ЦЕЛЬ ИГРЫ</h3>
      <p>Ты — <b>ВЕНСУС</b>. Ты на крыше ночного Сапсана. Твоя задача — продержаться до конца уровня, не сорвавшись. Друг снимает тебя на камеру — чем дольше снимаешь, тем больше лайков и денег.</p>
    </div>

    <div class="instruction-section">
      <h3>🎮 УПРАВЛЕНИЕ (ПК)</h3>
      <ul>
        <li><span class="key">МЫШЬ</span> — вращать камеру (осмотреться)</li>
        <li><span class="key">← →</span> — поворот камеры влево/вправо</li>
        <li><span class="key">SPACE</span> — держаться за крышу (удерживай)</li>
        <li><span class="key">SHIFT</span> — лечь плотнее (меньше парусит)</li>
        <li><span class="key">V</span> — переключить камеру (1-е лицо ↔ друг)</li>
        <li><span class="key">F</span> — включить/выключить фонарик</li>
      </ul>
    </div>

    <div class="instruction-section">
      <h3>📱 УПРАВЛЕНИЕ (ТЕЛЕФОН)</h3>
      <ul>
        <li><b>ДЖОЙСТИК</b> (слева) — движение вперёд (W)</li>
        <li><b>СВАЙП</b> по экрану — вращать камеру</li>
        <li><b>ДЕРЖ</b> — держаться за крышу</li>
        <li><b>ЛЕЧЬ</b> — лечь плотнее</li>
        <li><b>CAM</b> — переключить камеру</li>
        <li><b>🔦</b> — фонарик вкл/выкл</li>
      </ul>
    </div>

    <div class="instruction-section">
      <h3>📊 ШКАЛЫ</h3>
      <ul>
        <li><b style="color:#22d3ee">СОСКАЛЬЗЫВАНИЕ</b> — растёт со скоростью. Если 100% — ты сорвался</li>
        <li><b style="color:#f59e0b">УСТАЛОСТЬ</b> — растёт от удержания SPACE. Замедляет восстановление хвата</li>
        <li><b style="color:#fbbf24">ПАЛЕВНОСТЬ</b> — появляется в режиме "Друг". Растёт если не двигаешься (не нажата W/джойстик). При 100% — полиция</li>
      </ul>
    </div>

    <div class="instruction-section">
      <h3>💰 КАК ЗАРАБАТЫВАТЬ</h3>
      <ul>
        <li><b>+$2/сек</b> — базовый доход пока жив</li>
        <li><b>+$30</b> — при 100 км/ч</li>
        <li><b>+$80</b> — при 200 км/ч</li>
        <li><b>+$150</b> — при 280 км/ч</li>
        <li><b>+$250</b> — при максимуме уровня</li>
        <li><b>ЛАЙКИ</b> — в режиме "Друг" каждые 2 сек начисляются лайки → конвертируются в деньги</li>
      </ul>
    </div>

    <div class="instruction-section">
      <h3>🎥 РЕЖИМЫ КАМЕРЫ (кнопка V)</h3>
      <ul>
        <li><b style="color:#38bdf8">1-Е ЛИЦО</b> — видишь свои руки, палевность не растёт, лайки не идут</li>
        <li><b style="color:#f59e0b">ДРУГ СНИМАЕТ</b> — видишь Венсуса со стороны, идут лайки и деньги, но растёт палевность</li>
      </ul>
    </div>

    <div class="instruction-section">
      <h3>🏆 УРОВНИ</h3>
      <ul>
        <li><b>Уровень 1</b> — 330 км/ч, 5 минут, разгон x1, награда $500</li>
        <li><b>Уровень 2</b> — 330 км/ч, 2 минуты, разгон x10, награда $2000</li>
        <li><b>Уровень 3: ЗОЛОТОЙ</b> — 500 км/ч, 90 сек, разгон x20, награда $5000</li>
      </ul>
    </div>

    <div class="instruction-section">
      <h3>🛒 СНАРЯЖЕНИЕ</h3>
      <p>Покупай в магазине, чтобы снизить соскальзывание:</p>
      <ul>
        <li><b>РЕМЕНЬ</b> ($200) — -10% скольжения</li>
        <li><b>МАГНЕЗИЯ</b> ($400) — -15% скольжения</li>
        <li><b>КАРБОН</b> ($800) — -20% скольжения</li>
        <li><b>МАГНИТЫ</b> ($2500) — -30% скольжения</li>
      </ul>
      <p style="margin-top:10px;color:#888;font-size:11px">💾 Прогресс сохраняется автоматически</p>
    </div>

    <div class="instruction-section">
      <h3>⚠️ КАК ПРОИГРАТЬ</h3>
      <ul>
        <li><b>Соскальзывание = 100%</b> — ты сорвался с крыши</li>
        <li><b>Палевность = 100%</b> — полиция остановила поезд (в режиме друга)</li>
        <li>При проигрыше заработанные за забег деньги <b style="color:#ef4444">НЕ сохраняются</b></li>
      </ul>
    </div>

    <div class="instruction-section">
      <h3>💡 СОВЕТЫ</h3>
      <ul>
        <li>Чередуй <b>SPACE</b> (держать) и отпускание — так усталость растёт медленнее</li>
        <li>Нажимай <b>SHIFT</b> когда соскальзывание высокое — помогает удержаться</li>
        <li>Для фарма денег: режим "Друг" + держи скорость выше 200</li>
        <li>Купи <b>МАГНИТЫ</b> — они сильно помогают на 3 уровне</li>
        <li>На 3 уровне разгон бешеный — сразу ложись и держись</li>
      </ul>
    </div>

    <button class="instruction-close" id="instruction-close-btn">ЗАКРЫТЬ</button>
  </div>
</div>

<div class="menu-screen show" id="main-menu">
  <h1>ВЕНСУС</h1>
  <div class="sub">5 0 0 &nbsp; К М / Ч &nbsp; · &nbsp; Н О Ч Ь &nbsp; · &nbsp; С А П С А Н</div>
  <p>Ты на крыше Сапсана. Ночь. Ветер разрывает всё на части.</p>
  <div class="menu-grid">
    <button class="menu-btn" id="btn-prologue">ПРОЛОГ</button>
    <button class="menu-btn" id="btn-play">ИГРАТЬ</button>
    <button class="menu-btn" id="btn-levels">УРОВНИ</button>
    <button class="menu-btn" id="btn-instruction">ИНСТРУКЦИЯ</button>
    <button class="menu-btn" id="btn-shop">СНАРЯЖЕНИЕ</button>
  </div>
  <div class="warn">⚠ Художественная игра. Зацепинг на «Сапсане» в реальности не оставляет шансов.</div>
</div>

<div class="menu-screen" id="levels-menu">
  <button class="back-btn" id="levels-back-btn">← НАЗАД</button>
  <h1>УРОВНИ</h1>
  <div class="sub">ВЫБЕРИ СЛОЖНОСТЬ</div>
  <div id="levels-list" style="max-width:500px;width:100%"></div>
</div>

<script type="importmap">{"imports":{"three":"https://unpkg.com/three@0.160.0/build/three.module.js"}}</script>
<script type="module">
import * as THREE from 'three';

const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
const rnd=(a,b)=>a+Math.random()*(b-a);

/* ================= ВЕТЕР ================= */
let audioCtx=null,windGain=null,windLfo=null,windLfoGain=null,whistleGain=null;

function initAudio(){
  if(audioCtx)return;
  try{
    audioCtx=new (window.AudioContext||window.webkitAudioContext)();
    const bufSize=2*audioCtx.sampleRate;
    const noiseBuf=audioCtx.createBuffer(1,bufSize,audioCtx.sampleRate);
    const out=noiseBuf.getChannelData(0);
    let b0=0,b1=0,b2=0,b3=0,b4=0,b5=0,b6=0;
    for(let i=0;i<bufSize;i++){
      const w=Math.random()*2-1;
      b0=0.99886*b0+w*0.0555179;b1=0.99332*b1+w*0.0750759;
      b2=0.96900*b2+w*0.1538520;b3=0.86650*b3+w*0.3104856;
      b4=0.55000*b4+w*0.5329522;b5=-0.7616*b5-w*0.0168980;
      out[i]=(b0+b1+b2+b3+b4+b5+b6+w*0.5362)*0.11;b6=w*0.115926;
    }
    const noise=audioCtx.createBufferSource();noise.buffer=noiseBuf;noise.loop=true;
    const lp=audioCtx.createBiquadFilter();lp.type='lowpass';lp.frequency.value=500;lp.Q.value=0.7;
    windGain=audioCtx.createGain();windGain.gain.value=0.15;
    windLfo=audioCtx.createOscillator();windLfo.frequency.value=0.15;
    windLfoGain=audioCtx.createGain();windLfoGain.gain.value=0.08;
    windLfo.connect(windLfoGain);windLfoGain.connect(windGain.gain);windLfo.start();
    noise.connect(lp);lp.connect(windGain);windGain.connect(audioCtx.destination);noise.start();
    const whistleBuf=audioCtx.createBuffer(1,bufSize,audioCtx.sampleRate);
    const wOut=whistleBuf.getChannelData(0);
    for(let i=0;i<bufSize;i++)wOut[i]=Math.random()*2-1;
    const whistle=audioCtx.createBufferSource();whistle.buffer=whistleBuf;whistle.loop=true;
    const bp=audioCtx.createBiquadFilter();bp.type='bandpass';bp.frequency.value=2000;bp.Q.value=8;
    whistleGain=audioCtx.createGain();whistleGain.gain.value=0.02;
    whistle.connect(bp);bp.connect(whistleGain);whistleGain.connect(audioCtx.destination);whistle.start();
  }catch(e){console.warn('Audio init failed:',e);}
}

function updateWind(speed){
  if(!audioCtx||!windGain)return;
  const v=speed/500;
  windGain.gain.setTargetAtTime(0.12+v*0.3,audioCtx.currentTime,0.3);
  if(whistleGain)whistleGain.gain.setTargetAtTime(0.01+v*0.05,audioCtx.currentTime,0.3);
}

document.addEventListener('click',()=>{if(!audioCtx)initAudio();else if(audioCtx.state==='suspended')audioCtx.resume();},{once:false});

/* ================= ДАННЫЕ ================= */
const GEAR=[
  {name:'РЕМЕНЬ',icon:'🔗',bonus:0.10,price:200,desc:'-10% соскальзывания'},
  {name:'МАГНЕЗИЯ',icon:'🧴',bonus:0.15,price:400,desc:'-15% соскальзывания'},
  {name:'КАРБОН',icon:'⚫',bonus:0.20,price:800,desc:'-20% соскальзывания'},
  {name:'МАГНИТЫ',icon:'🧲',bonus:0.30,price:2500,desc:'-30% соскальзывания'}
];

const LEVELS=[
  {name:'УРОВЕНЬ 1',desc:'Стандартный разгон 330 км/ч',time:300,maxSpeed:330,accel:1.4,reward:500},
  {name:'УРОВЕНЬ 2',desc:'Экстремальный разгон x10',time:120,maxSpeed:330,accel:14,reward:2000},
  {name:'УРОВЕНЬ 3: ЗОЛОТОЙ',desc:'ЗОЛОТОЙ САПСАН · 500 КМ/Ч',time:90,maxSpeed:500,accel:20,reward:5000}
];

function load(key,def){try{const v=localStorage.getItem('v_'+key);return v?JSON.parse(v):def;}catch(e){return def;}}
function save(key,val){try{localStorage.setItem('v_'+key,JSON.stringify(val));}catch(e){}}

const S={
  phase:'menu',t:0,speed:0,slip:0,fatigue:0,gripping:false,lying:false,
  worldZ:0,ended:false,camMode:'friend',paused:false,flashlightOn:true,
  money:load('money',0),
  ownedGear:load('gear',[]),equippedGear:load('gearEq',[]),
  currentLevel:2,
  unlockedLevels:load('levels',[true,true,true]),
  earnedThisRun:0,speedBonuses:{},
  likes:0,subscribers:0,views:0,socialTimer:0,
  suspicion:0,cinematicMode:null
};

/* ================= РЕНДЕР ================= */
const canvas=document.getElementById('c');
const renderer=new THREE.WebGLRenderer({canvas,antialias:true,powerPreference:'high-performance'});
renderer.setSize(window.innerWidth,window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio,2));
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;
renderer.toneMapping=THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure=0.85;

const scene=new THREE.Scene();
const NIGHT=new THREE.Color(0x03050a);
scene.background=NIGHT.clone();
scene.fog=new THREE.FogExp2(0x03050a,0.018);
const camera=new THREE.PerspectiveCamera(70,window.innerWidth/window.innerHeight,0.05,600);

scene.add(new THREE.AmbientLight(0x1a2a4a,0.35));
const moon=new THREE.DirectionalLight(0x9db8ff,0.4);
moon.position.set(-30,60,-20);scene.add(moon);

const ground=new THREE.Mesh(new THREE.PlaneGeometry(2000,2000),new THREE.MeshStandardMaterial({color:0x05080a,roughness:1}));
ground.rotation.x=-Math.PI/2;ground.position.y=-0.6;ground.receiveShadow=true;scene.add(ground);

const railMat=new THREE.MeshStandardMaterial({color:0x6a7080,metalness:0.9,roughness:0.3});
const sleepMat=new THREE.MeshStandardMaterial({color:0x1a1410,roughness:1});
const sleepers=new THREE.Group();
const SLEEP_SPAN=1.0,SLEEP_COUNT=220;
for(let i=0;i<SLEEP_COUNT;i++){const s=new THREE.Mesh(new THREE.BoxGeometry(2.6,0.14,0.26),sleepMat);s.position.set(0,0.1,-SLEEP_COUNT*SLEEP_SPAN/2+i*SLEEP_SPAN);sleepers.add(s);}
for(const x of [-0.72,0.72]){const r=new THREE.Mesh(new THREE.BoxGeometry(0.08,0.14,2000),railMat);r.position.set(x,0.22,0);sleepers.add(r);}
scene.add(sleepers);

const trunkMat=new THREE.MeshStandardMaterial({color:0x0a0c10,roughness:1});
const crownMat=new THREE.MeshStandardMaterial({color:0x051008,roughness:1});
const trees=[];const TREE_SPAN=600;
for(let i=0;i<120;i++){
  const g=new THREE.Group();
  const side=Math.random()<0.5?-1:1;
  const x=side*(6+Math.random()*40);
  const z=-Math.random()*TREE_SPAN;
  const h=4+Math.random()*8;
  const trunk=new THREE.Mesh(new THREE.CylinderGeometry(0.15,0.25,h,6),trunkMat);trunk.position.y=h/2;g.add(trunk);
  const crown=new THREE.Mesh(new THREE.ConeGeometry(1.2+Math.random()*0.8,h*0.6,6),crownMat);crown.position.y=h*0.7;g.add(crown);
  g.position.set(x,0,z);scene.add(g);trees.push({mesh:g,span:TREE_SPAN});
}

const lampMat=new THREE.MeshStandardMaterial({color:0x000000,emissive:0xffb050,emissiveIntensity:2.5});
const lamps=[];const lampLights=[];const LAMP_SPAN=18;
for(let i=0;i<40;i++){
  const g=new THREE.Group();
  const post=new THREE.Mesh(new THREE.CylinderGeometry(0.06,0.08,5,6),new THREE.MeshStandardMaterial({color:0x2a2e38}));post.position.y=2.5;g.add(post);
  const head=new THREE.Mesh(new THREE.SphereGeometry(0.22,8,8),lampMat);head.position.y=5;g.add(head);
  const halo=new THREE.Mesh(new THREE.SphereGeometry(0.8,8,8),new THREE.MeshBasicMaterial({color:0xffb050,transparent:true,opacity:0.2,blending:THREE.AdditiveBlending}));halo.position.y=5;g.add(halo);
  const side=i%2?1:-1;
  g.position.set(side*4.5,0,-i*LAMP_SPAN);scene.add(g);lamps.push(g);
  const pl=new THREE.PointLight(0xffaa55,0.8,14,2);pl.position.set(side*4.5,5,-i*LAMP_SPAN);scene.add(pl);lampLights.push(pl);
}

const trainGroup=new THREE.Group();scene.add(trainGroup);
const ROOF_Y=3.5;

const bodyMat=new THREE.MeshStandardMaterial({color:0xFFD700,roughness:0.25,metalness:0.6});
const stripeMat=new THREE.MeshStandardMaterial({color:0x8B0000,roughness:0.3,metalness:0.6});
const glassMat=new THREE.MeshStandardMaterial({color:0x05080f,roughness:0.05,metalness:0.95,emissive:0x1a2a4a,emissiveIntensity:0.35});
const darkMat=new THREE.MeshStandardMaterial({color:0x0a0c10,roughness:0.6,metalness:0.4});
const body=new THREE.Mesh(new THREE.BoxGeometry(3.1,2.9,26),bodyMat);body.position.set(0,1.85,0);trainGroup.add(body);
const stripe=new THREE.Mesh(new THREE.BoxGeometry(3.14,0.5,26.1),stripeMat);stripe.position.set(0,1.5,0);trainGroup.add(stripe);
const roof=new THREE.Mesh(new THREE.BoxGeometry(2.9,0.22,26),bodyMat);roof.position.set(0,ROOF_Y,0);trainGroup.add(roof);
const skirt=new THREE.Mesh(new THREE.BoxGeometry(3.2,0.5,26),darkMat);skirt.position.set(0,0.55,0);trainGroup.add(skirt);
for(const s of [-1,1]){const w=new THREE.Mesh(new THREE.BoxGeometry(0.06,0.85,23),glassMat);w.position.set(s*1.56,2.35,0);trainGroup.add(w);}
const nose=new THREE.Mesh(new THREE.CylinderGeometry(0.3,1.6,8,16,1),bodyMat);nose.rotation.x=-Math.PI/2;nose.scale.set(1,0.62,1);nose.position.set(0,1.7,-17);trainGroup.add(nose);
const cab=new THREE.Mesh(new THREE.BoxGeometry(2.3,1,0.12),new THREE.MeshStandardMaterial({color:0x000000,emissive:0xffe6a0,emissiveIntensity:0.8}));cab.position.set(0,2.4,-13.2);cab.rotation.x=-0.32;trainGroup.add(cab);
const headlight=new THREE.SpotLight(0xfff2d0,400,180,Math.PI/7,0.4,1.2);headlight.position.set(0,1.4,-20);headlight.target.position.set(0,-2,-120);trainGroup.add(headlight);trainGroup.add(headlight.target);
for(const x of [-1,1]){const lamp=new THREE.Mesh(new THREE.SphereGeometry(0.18,8,8),new THREE.MeshBasicMaterial({color:0xfff4d8}));lamp.position.set(x*0.8,1.3,-19.6);trainGroup.add(lamp);
  const halo=new THREE.Mesh(new THREE.SphereGeometry(0.5,8,8),new THREE.MeshBasicMaterial({color:0xfff0c0,transparent:true,opacity:0.3,blending:THREE.AdditiveBlending}));halo.position.copy(lamp.position);trainGroup.add(halo);}
for(const x of [-1,1]){const tl=new THREE.Mesh(new THREE.SphereGeometry(0.14,8,8),new THREE.MeshBasicMaterial({color:0xff2222}));tl.position.set(x*1.1,1.6,13);trainGroup.add(tl);}
for(const z of [-10,10]){const bogie=new THREE.Mesh(new THREE.BoxGeometry(2.7,0.5,3),darkMat);bogie.position.set(0,0.4,z);trainGroup.add(bogie);
  for(const dz of [-1,1])for(const dx of [-1.15,1.15]){const wh=new THREE.Mesh(new THREE.CylinderGeometry(0.45,0.45,0.18,14),new THREE.MeshStandardMaterial({color:0x15181e,metalness:0.8,roughness:0.3}));wh.rotation.z=Math.PI/2;wh.position.set(dx,0.45,z+dz);trainGroup.add(wh);}}
for(const z of [-9,-3,3,9]){const box=new THREE.Mesh(new THREE.BoxGeometry(1.4,0.28,2.2),darkMat);box.position.set(0,ROOF_Y+0.14,z);trainGroup.add(box);}

const vensusMesh=new THREE.Group();
const clothMat=new THREE.MeshStandardMaterial({color:0x14141c,roughness:0.85});
const balaMat=new THREE.MeshStandardMaterial({color:0x0a0a0e,roughness:0.9});
const vBody=new THREE.Mesh(new THREE.BoxGeometry(0.5,0.32,0.95),clothMat);vBody.position.y=0.16;vBody.castShadow=true;vensusMesh.add(vBody);
const vHead=new THREE.Mesh(new THREE.SphereGeometry(0.2,12,10),balaMat);vHead.position.set(0,0.2,-0.55);vensusMesh.add(vHead);
const eyeMat=new THREE.MeshBasicMaterial({color:0xd4a574});
for(const s of[-1,1]){const eye=new THREE.Mesh(new THREE.BoxGeometry(0.06,0.04,0.02),eyeMat);eye.position.set(s*0.07,0.22,-0.73);vensusMesh.add(eye);}
const vGloveMat=new THREE.MeshStandardMaterial({color:0x0a0a0a,roughness:0.9});
for(const s of[-1,1]){const arm=new THREE.Mesh(new THREE.BoxGeometry(0.13,0.13,0.8),clothMat);arm.position.set(s*0.3,0.18,-0.5);vensusMesh.add(arm);
  const hand=new THREE.Mesh(new THREE.SphereGeometry(0.09,8,8),vGloveMat);hand.position.set(s*0.3,0.16,-0.92);vensusMesh.add(hand);}
for(const s of[-1,1]){const leg=new THREE.Mesh(new THREE.BoxGeometry(0.17,0.17,0.85),new THREE.MeshStandardMaterial({color:0x111827,roughness:0.9}));leg.position.set(s*0.13,0.1,0.6);vensusMesh.add(leg);}
const vFlashlight=new THREE.SpotLight(0xfff4d0,3,20,Math.PI/5,0.5,1);
vFlashlight.position.set(0.3,0.18,-0.9);vensusMesh.add(vFlashlight);
const vFlashTarget=new THREE.Object3D();vFlashTarget.position.set(0.3,-2,-10);vensusMesh.add(vFlashTarget);
vFlashlight.target=vFlashTarget;
vensusMesh.position.set(0.4,ROOF_Y+0.12,0.5);
trainGroup.add(vensusMesh);

const handsGroup=new THREE.Group();
const gloveMat=new THREE.MeshStandardMaterial({color:0x0a0a0a,roughness:0.9});
const sleeveMat=new THREE.MeshStandardMaterial({color:0x0a0a0a,roughness:0.9});
for(const s of [-1,1]){const arm=new THREE.Mesh(new THREE.BoxGeometry(0.18,0.18,0.9),sleeveMat);arm.position.set(s*0.35,-0.35,-0.7);arm.rotation.x=-0.3;handsGroup.add(arm);
  const hand=new THREE.Mesh(new THREE.SphereGeometry(0.12,8,8),gloveMat);hand.position.set(s*0.35,-0.3,-1.15);handsGroup.add(hand);}
const flashlight=new THREE.SpotLight(0xfff4d0,3,25,Math.PI/6,0.5,1.2);
flashlight.position.set(0.35,-0.3,-1.15);flashlight.target.position.set(0.35,-0.3,-10);
handsGroup.add(flashlight);handsGroup.add(flashlight.target);
camera.add(handsGroup);
scene.add(camera);

const copLights=[];
for(let i=0;i<4;i++){
  const l=new THREE.PointLight(i%2?0xff0000:0x0066ff,0,30,2);
  l.position.set(i<2?-8:8,3,i%2?-5:5);
  scene.add(l);
  copLights.push(l);
}

const RAIN_N=2200;
const rainGeo=new THREE.BufferGeometry();
const rainPos=new Float32Array(RAIN_N*3);
const rainVel=new Float32Array(RAIN_N);
for(let i=0;i<RAIN_N;i++){rainPos[i*3]=rnd(-40,40);rainPos[i*3+1]=rnd(0,50);rainPos[i*3+2]=rnd(-40,40);rainVel[i]=rnd(38,60);}
rainGeo.setAttribute('position',new THREE.BufferAttribute(rainPos,3));
const rain=new THREE.Points(rainGeo,new THREE.PointsMaterial({color:0xaec6e8,size:0.12,transparent:true,opacity:0.55,sizeAttenuation:true}));
scene.add(rain);

/* ================= ВВОД ================= */
const keys={};let locked=false;
addEventListener('keydown',e=>{
  if(S.phase!=='play')return;
  keys[e.code]=true;
  if(e.code==='Space'){S.gripping=true;e.preventDefault();}
  if(e.code==='ShiftLeft'||e.code==='ShiftRight')S.lying=true;
  if(e.code==='KeyV')cycleCam();
  if(e.code==='KeyF')toggleFlashlight();
  if(e.code==='ArrowLeft')yaw-=0.1;
  if(e.code==='ArrowRight')yaw+=0.1;
});
addEventListener('keyup',e=>{keys[e.code]=false;if(e.code==='Space')S.gripping=false;if(e.code==='ShiftLeft'||e.code==='ShiftRight')S.lying=false;});

const isMobile='ontouchstart' in window||navigator.maxTouchPoints>0;
if(isMobile)document.getElementById('mobile-controls').classList.add('show');

const joystick=document.getElementById('joystick');
const joystickThumb=document.getElementById('joystick-thumb');
let joystickActive=false,joystickX=0,joystickY=0;
joystick.addEventListener('touchstart',e=>{e.preventDefault();joystickActive=true;updateJoystick(e.touches[0]);});
joystick.addEventListener('touchmove',e=>{e.preventDefault();if(joystickActive)updateJoystick(e.touches[0]);});
joystick.addEventListener('touchend',e=>{e.preventDefault();joystickActive=false;joystickX=0;joystickY=0;joystickThumb.style.transform='translate(-50%,-50%)';});
function updateJoystick(touch){
  const rect=joystick.getBoundingClientRect();
  const cx=rect.left+rect.width/2;
  const cy=rect.top+rect.height/2;
  const dx=touch.clientX-cx;
  const dy=touch.clientY-cy;
  const dist=Math.min(Math.hypot(dx,dy),40);
  const angle=Math.atan2(dy,dx);
  joystickX=Math.cos(angle)*dist/40;
  joystickY=Math.sin(angle)*dist/40;
  joystickThumb.style.transform=`translate(calc(-50% + ${joystickX*40}px),calc(-50% + ${joystickY*40}px))`;
}

document.getElementById('btn-grip').addEventListener('touchstart',e=>{e.preventDefault();S.gripping=true;});
document.getElementById('btn-grip').addEventListener('touchend',e=>{e.preventDefault();S.gripping=false;});
document.getElementById('btn-lie').addEventListener('touchstart',e=>{e.preventDefault();S.lying=true;});
document.getElementById('btn-lie').addEventListener('touchend',e=>{e.preventDefault();S.lying=false;});
document.getElementById('btn-cam').addEventListener('touchstart',e=>{e.preventDefault();cycleCam();});
document.getElementById('btn-flash').addEventListener('touchstart',e=>{e.preventDefault();toggleFlashlight();});

let touchStartX=0,touchStartY=0;
canvas.addEventListener('touchstart',e=>{
  if(S.phase!=='play'||S.paused)return;
  touchStartX=e.touches[0].clientX;
  touchStartY=e.touches[0].clientY;
});
canvas.addEventListener('touchmove',e=>{
  if(S.phase!=='play'||S.paused)return;
  const dx=e.touches[0].clientX-touchStartX;
  const dy=e.touches[0].clientY-touchStartY;
  yaw-=dx*0.005;
  pitch=clamp(pitch-dy*0.005,-0.8,0.6);
  touchStartX=e.touches[0].clientX;
  touchStartY=e.touches[0].clientY;
});

canvas.addEventListener('click',()=>{if(S.phase==='play'&&!S.paused)canvas.requestPointerLock();});
document.addEventListener('pointerlockchange',()=>locked=document.pointerLockElement===canvas);
let yaw=0,pitch=-0.1;
addEventListener('mousemove',e=>{if(!locked||S.phase!=='play'||S.paused)return;yaw-=e.movementX*0.0022;pitch=clamp(pitch-e.movementY*0.0022,-0.8,0.6);});

function toggleFlashlight(){S.flashlightOn=!S.flashlightOn;flashlight.visible=S.flashlightOn;vFlashlight.visible=S.flashlightOn;}
function cycleCam(){
  if(S.camMode==='first')S.camMode='friend';
  else S.camMode='first';
  updateCamBadge();
}
function updateCamBadge(){
  const b=document.getElementById('cam-badge');
  if(S.camMode==='first'){
    b.textContent='ВЕНСУС · 1-Е ЛИЦО · [V]';
    b.style.borderColor='#38bdf8';b.style.color='#38bdf8';
    vensusMesh.visible=false;
    handsGroup.visible=true;
    document.getElementById('sus-meter').style.display='none';
  }else{
    b.textContent='ДРУГ · СНИМАЕТ ВЕНСУСА · [V]';
    b.style.borderColor='#f59e0b';b.style.color='#f59e0b';
    vensusMesh.visible=true;
    handsGroup.visible=false;
    document.getElementById('sus-meter').style.display='block';
  }
}

/* ================= СОЦИАЛЬНАЯ СИСТЕМА ================= */
function updateSocial(dt){
  if(S.camMode==='friend'){
    S.socialTimer+=dt;
    if(S.socialTimer>=2){
      S.socialTimer=0;
      const newLikes=Math.floor(50+Math.random()*100+S.speed/10);
      S.likes+=newLikes;
      S.views+=Math.floor(newLikes*0.3);
      if(Math.random()<0.3){
        const newSubs=Math.floor(5+Math.random()*15);
        S.subscribers+=newSubs;
      }
      const socialMoney=Math.floor(newLikes*0.5);
      S.money+=socialMoney;
      S.earnedThisRun+=socialMoney;
      showLikePopup('👍 +'+newLikes+' ЛАЙКОВ!');
    }
  }else{
    S.socialTimer=0;
  }
  document.getElementById('social-stats').textContent='❤️ '+formatNumber(S.likes)+' · 👥 '+formatNumber(S.subscribers);
  document.getElementById('money').textContent='$'+Math.floor(S.money);
}

function formatNumber(n){
  if(n>=1000000)return (n/1000000).toFixed(1)+'M';
  if(n>=1000)return (n/1000).toFixed(1)+'K';
  return n.toString();
}

function showLikePopup(text){
  const popup=document.getElementById('like-popup');
  popup.textContent=text;
  popup.classList.add('show');
  setTimeout(()=>popup.classList.remove('show'),1500);
}

/* ================= ПАЛЕВНОСТЬ ================= */
function updateSuspicion(dt){
  if(S.camMode!=='friend')return;
  if(!keys['KeyW']&&!joystickActive){
    S.suspicion+=dt*8;
  }else{
    S.suspicion-=dt*3;
  }
  S.suspicion=clamp(S.suspicion,0,100);
  document.getElementById('sus-fill').style.width=S.suspicion+'%';
  document.getElementById('sus-v').textContent=Math.floor(S.suspicion)+'%';
  if(S.suspicion>70){
    document.getElementById('sus-fill').style.background='#ef4444';
  }else if(S.suspicion>40){
    document.getElementById('sus-fill').style.background='linear-gradient(90deg,#f59e0b,#ef4444)';
  }else{
    document.getElementById('sus-fill').style.background='linear-gradient(90deg,#fbbf24,#f59e0b)';
  }
  if(S.suspicion>=100){
    startCinematicLose();
  }
}

/* ================= МАГАЗИН ================= */
function renderMenuShop(){
  document.getElementById('menu-shop-money').textContent='БАЛАНС: $'+Math.floor(S.money);
  const list=document.getElementById('menu-shop-list');list.innerHTML='';
  GEAR.forEach((g,i)=>{
    const isOwned=S.ownedGear.includes(i);
    const isEquipped=S.equippedGear.includes(i);
    const card=document.createElement('div');card.className='item-card';
    card.innerHTML=`<div class="item-icon">${g.icon}</div>
      <div class="item-details"><div class="item-title">${g.name}</div><div class="item-desc">${g.desc}</div>
      <div class="item-stats">+${Math.round(g.bonus*100)}% бонус${!isOwned?` · $${g.price}`:''}</div></div><div class="item-action"></div>`;
    const actionDiv=card.querySelector('.item-action');
    const btn=document.createElement('button');btn.className='buy-btn';
    if(isEquipped){btn.textContent='✓ АКТИВНО';btn.classList.add('equipped');btn.disabled=true;}
    else if(isOwned){btn.textContent='ВКЛЮЧИТЬ';btn.classList.add('owned');
      btn.onclick=()=>{if(S.equippedGear.includes(i))S.equippedGear=S.equippedGear.filter(x=>x!==i);else S.equippedGear.push(i);save('gearEq',S.equippedGear);renderMenuShop();};}
    else if(S.money>=g.price){btn.textContent='КУПИТЬ';btn.onclick=()=>{if(S.money<g.price)return;S.money-=g.price;
      if(!S.ownedGear.includes(i))S.ownedGear.push(i);if(!S.equippedGear.includes(i))S.equippedGear.push(i);
      save('gear',S.ownedGear);save('gearEq',S.equippedGear);save('money',S.money);renderMenuShop();};}
    else{btn.textContent='НЕТ ДЕНЕГ';btn.disabled=true;}
    actionDiv.appendChild(btn);list.appendChild(card);
  });
}

/* ================= МЕНЮ ================= */
function hideAllMenus(){document.querySelectorAll('.menu-screen').forEach(m=>m.classList.remove('show'));document.getElementById('shop-menu').classList.remove('show');document.getElementById('prologue').classList.remove('show');document.getElementById('cinematic').classList.remove('show');document.getElementById('instruction-menu').classList.remove('show');}
function showMenu(name){hideAllMenus();
  if(name==='main')document.getElementById('main-menu').classList.add('show');
  else if(name==='levels'){document.getElementById('levels-menu').classList.add('show');renderLevels();}
  else if(name==='shop'){document.getElementById('shop-menu').classList.add('show');renderMenuShop();document.getElementById('menu-shop-list').scrollTop=0;}
  else if(name==='prologue')startPrologue();
  else if(name==='instruction')document.getElementById('instruction-menu').classList.add('show');
}
window.showMenu=showMenu;

function renderLevels(){const list=document.getElementById('levels-list');list.innerHTML='';
  LEVELS.forEach((lv,i)=>{const unlocked=S.unlockedLevels[i];const card=document.createElement('div');card.className='level-card'+(unlocked?'':' locked');
    card.innerHTML=`<div class="level-name">${lv.name}</div><div class="level-desc">${lv.desc}</div><div class="level-stats"><span>ВРЕМЯ: ${lv.time}с</span><span>МАКС: ${lv.maxSpeed} км/ч</span></div><div class="level-reward">НАГРАДА: $${lv.reward}</div>`;
    if(unlocked)card.onclick=()=>{S.currentLevel=i;startGame();};list.appendChild(card);});}

document.getElementById('btn-prologue').onclick=()=>showMenu('prologue');
document.getElementById('btn-play').onclick=()=>startGame();
document.getElementById('btn-levels').onclick=()=>showMenu('levels');
document.getElementById('btn-instruction').onclick=()=>showMenu('instruction');
document.getElementById('btn-shop').onclick=()=>showMenu('shop');
document.getElementById('levels-back-btn').onclick=()=>showMenu('main');
document.getElementById('shop-close-btn').onclick=()=>showMenu('main');
document.getElementById('instruction-close-btn').onclick=()=>showMenu('main');

/* ================= ПРОЛОГ ================= */
const plCanvas=document.getElementById('prologue-canvas');
const plCtx=plCanvas.getContext('2d');
let plT=0,plRunning=false,currentPlScene=0,currentPlDiag=0;

const PROLOGUE_SCENES=[
  {chapter:{num:'ПРОЛОГ',name:'ПЕРЕД САПСАНОМ'},bg:'street',
    dialogues:[{speaker:'ВЕНСУС',text:'23:30. Топки спят. Мы идём.'},{speaker:'ДРУГ',text:'Ты уверен, что это Сапсан?'},{speaker:'ВЕНСУС',text:'Расписание не врёт. 23:47. Последний вагон.'}],next:1},
  {chapter:null,bg:'tracks_wait',
    dialogues:[{speaker:'narr',text:'23:42. Они стоят у путей. В темноте. Ждут.'},{speaker:'ДРУГ',text:'Холодно. Руки уже мёрзнут.'},{speaker:'ВЕНСУС',text:'Потерпи. Когда он поедет — будет жарко.'}],next:2},
  {chapter:null,bg:'approach',
    dialogues:[{speaker:'narr',text:'23:46. Вдали — свет. Шум нарастает.'},{speaker:'ДРУГ',text:'Венсус... он идёт.'},{speaker:'ВЕНСУС',text:'Вижу. Готовься.'}],next:3},
  {chapter:null,bg:'climb',
    dialogues:[{speaker:'narr',text:'23:47. Сапсан замедляет. Последний вагон.'},{speaker:'ВЕНСУС',text:'СЕЙЧАС! ЗА МНОЙ!'},{speaker:'narr',text:'Они бегут вдоль состава. Руки хватают скобы.'},{speaker:'ДРУГ',text:'Я залез! Венсус, ты где?!'},{speaker:'ВЕНСУС',text:'Я тут. Держись. Поехали.'}],next:4}
];

function resizePrologue(){plCanvas.width=window.innerWidth;plCanvas.height=window.innerHeight;}
resizePrologue();addEventListener('resize',resizePrologue);

function drawPrologueBg(scene){
  const w=plCanvas.width,h=plCanvas.height;
  const grad=plCtx.createLinearGradient(0,0,0,h);grad.addColorStop(0,'#050810');grad.addColorStop(1,'#151a2a');
  plCtx.fillStyle=grad;plCtx.fillRect(0,0,w,h);
  plCtx.fillStyle='#fff';for(let i=0;i<60;i++)plCtx.fillRect((i*137)%w,(i*97)%(h*0.5),1,1);
  plCtx.fillStyle='#dfe8ff';plCtx.beginPath();plCtx.arc(w*0.8,h*0.15,40,0,Math.PI*2);plCtx.fill();
  if(scene==='street'){
    plCtx.fillStyle='#0a0a12';plCtx.fillRect(0,h*0.6,w,h*0.4);
    for(let i=0;i<5;i++){plCtx.fillStyle='#1a1a2a';plCtx.fillRect(i*(w/5),h*0.25,w/5,h*0.35);plCtx.fillStyle='#ffcc66';
      for(let j=0;j<3;j++)for(let k=0;k<2;k++){if(((i+j+k)%3)===0)plCtx.fillRect(i*(w/5)+20+k*40,h*0.3+j*30,15,20);}}
    drawPerson2D(w*0.55,h*0.6,0x14141c,true);drawPerson2D(w*0.65,h*0.6,0x1a2a1a,false);
  }else if(scene==='tracks_wait'){
    plCtx.fillStyle='#0a0a12';plCtx.fillRect(0,h*0.65,w,h*0.35);
    plCtx.strokeStyle='#6a7080';plCtx.lineWidth=3;
    plCtx.beginPath();plCtx.moveTo(0,h*0.7);plCtx.lineTo(w,h*0.7);plCtx.stroke();
    plCtx.beginPath();plCtx.moveTo(0,h*0.75);plCtx.lineTo(w,h*0.75);plCtx.stroke();
    drawPerson2D(w*0.4,h*0.6,0x14141c,true);drawPerson2D(w*0.5,h*0.6,0x1a2a1a,false);
    plCtx.fillStyle='#ff6600';plCtx.font='bold 24px Courier New';plCtx.textAlign='right';plCtx.fillText('23:42',w-30,50);
  }else if(scene==='approach'){
    plCtx.fillStyle='#0a0a12';plCtx.fillRect(0,h*0.65,w,h*0.35);
    plCtx.strokeStyle='#6a7080';plCtx.lineWidth=3;
    plCtx.beginPath();plCtx.moveTo(0,h*0.7);plCtx.lineTo(w,h*0.7);plCtx.stroke();
    const trainX=w*0.82,trainY=h*0.65;
    const lg=plCtx.createRadialGradient(trainX,trainY,10,trainX,trainY,120);
    lg.addColorStop(0,'rgba(255,244,208,0.6)');lg.addColorStop(1,'rgba(255,244,208,0)');
    plCtx.fillStyle=lg;plCtx.fillRect(trainX-120,trainY-80,240,160);
    plCtx.fillStyle='#fff4d0';plCtx.beginPath();plCtx.arc(trainX-15,trainY-5,6,0,Math.PI*2);plCtx.fill();
    plCtx.beginPath();plCtx.arc(trainX+15,trainY-5,6,0,Math.PI*2);plCtx.fill();
    const runOffset=Math.sin(plT*0.05)*5;
    drawPerson2D(w*0.3+runOffset,h*0.6,0x14141c,true,true);drawPerson2D(w*0.4+runOffset,h*0.6,0x1a2a1a,false,true);
  }else if(scene==='climb'){
    plCtx.fillStyle='#0a0a12';plCtx.fillRect(0,h*0.5,w,h*0.5);
    plCtx.fillStyle='#dfe6ee';plCtx.fillRect(0,h*0.3,w,h*0.25);
    plCtx.fillStyle='#0a4fa0';plCtx.fillRect(0,h*0.48,w,h*0.05);
    const climbY=h*0.4+Math.sin(plT*0.02)*5;
    drawPerson2D(w*0.3,climbY,0x14141c,true,false,true);drawPerson2D(w*0.35,climbY+20,0x1a2a1a,false,false,true);
  }
}

function drawPerson2D(x,y,hoodieColor,isVensus,isRunning=false,isClimbing=false){
  plCtx.fillStyle='#'+hoodieColor.toString(16).padStart(6,'0');
  if(isClimbing)plCtx.fillRect(x-15,y-25,30,40);
  else if(isRunning)plCtx.fillRect(x-15,y-30,30,45);
  else plCtx.fillRect(x-15,y-35,30,50);
  plCtx.fillStyle='#0a0a0e';plCtx.beginPath();plCtx.arc(x,y-45,14,0,Math.PI*2);plCtx.fill();
  plCtx.fillStyle='#d4a574';plCtx.fillRect(x-6,y-48,4,3);plCtx.fillRect(x+2,y-48,4,3);
  plCtx.fillStyle='#111827';
  if(isRunning){const legOffset=Math.sin(plT*0.1)*8;plCtx.fillRect(x-10,y+15+legOffset,8,20);plCtx.fillRect(x+2,y+15-legOffset,8,20);}
  else if(isClimbing){plCtx.fillRect(x-10,y+15,8,15);plCtx.fillRect(x+2,y+15,8,15);}
  else{plCtx.fillRect(x-10,y+15,8,20);plCtx.fillRect(x+2,y+15,8,20);}
  plCtx.fillStyle='#38bdf8';plCtx.font='11px Courier New';plCtx.textAlign='center';
  plCtx.fillText(isVensus?'ВЕНСУС':'ДРУГ',x,y+50);
}

function showPrologueChapter(num,name){document.getElementById('pl-ch-num').textContent=num;document.getElementById('pl-ch-name').textContent=name;document.getElementById('prologue-chapter').classList.add('show');setTimeout(()=>document.getElementById('prologue-chapter').classList.remove('show'),2500);}
function showPrologueScene(idx){
  if(idx>=PROLOGUE_SCENES.length){document.getElementById('prologue').classList.remove('show');plRunning=false;S.currentLevel=2;startGame();return;}
  currentPlScene=idx;currentPlDiag=0;
  const sc=PROLOGUE_SCENES[idx];
  if(sc.chapter){showPrologueChapter(sc.chapter.num,sc.chapter.name);setTimeout(()=>renderPrologueDialogue(0),2600);}
  else renderPrologueDialogue(0);
}
function renderPrologueDialogue(diagIdx){
  const sc=PROLOGUE_SCENES[currentPlScene];
  if(diagIdx>=sc.dialogues.length){setTimeout(()=>showPrologueScene(sc.next),600);return;}
  currentPlDiag=diagIdx;const d=sc.dialogues[diagIdx];
  const spEl=document.getElementById('prologue-speaker');const txEl=document.getElementById('prologue-text');
  if(d.speaker==='narr'){spEl.textContent='';spEl.style.color='#8fa3b8';spEl.style.fontStyle='italic';}
  else{spEl.textContent=d.speaker+':';spEl.style.color='#38bdf8';spEl.style.fontStyle='normal';}
  txEl.textContent=d.text;
}
document.getElementById('prologue-next').onclick=()=>renderPrologueDialogue(currentPlDiag+1);

function startPrologue(){hideAllMenus();document.getElementById('prologue').classList.add('show');plT=0;plRunning=true;showPrologueScene(0);runPrologue();}
function runPrologue(){if(!plRunning)return;plT++;const sc=PROLOGUE_SCENES[currentPlScene];if(sc)drawPrologueBg(sc.bg);requestAnimationFrame(runPrologue);}

/* ================= КАТЦЕНЫ ================= */
let cinematicTimer=0;

function startCinematicWin(){
  S.cinematicMode='win';
  S.phase='cinematic';
  cinematicTimer=0;
  document.getElementById('cinematic').classList.add('show');
  const text=document.getElementById('cinematic-text');
  text.textContent='ТОПКИ · РАССВЕТ';
  text.classList.add('show');
  setTimeout(()=>{text.textContent='ВЕНСУС И ДРУГ ДОЕХАЛИ';},3000);
  setTimeout(()=>{text.textContent='ДЕНЬГИ СОХРАНЕНЫ: $'+Math.floor(S.earnedThisRun);},6000);
  setTimeout(()=>{text.classList.remove('show');document.getElementById('cinematic').classList.remove('show');save('money',S.money);showMenu('main');},9000);
}

function startCinematicLose(){
  S.cinematicMode='lose';
  S.phase='cinematic';
  cinematicTimer=0;
  document.getElementById('cinematic').classList.add('show');
  const text=document.getElementById('cinematic-text');
  text.textContent='ПАЛЕВНОСТЬ МАКСИМУМ';
  text.classList.add('show');
  setTimeout(()=>{text.textContent='ПОЕЗД ОСТАНАВЛИВАЕТСЯ';},2000);
  setTimeout(()=>{text.textContent='МИГАЛКИ ПОЛИЦИИ';},4000);
  setTimeout(()=>{text.textContent='ДЕНЬГИ НЕ СОХРАНЕНЫ';},6000);
  setTimeout(()=>{text.classList.remove('show');document.getElementById('cinematic').classList.remove('show');showMenu('main');},8000);
}

/* ================= ЗАПУСК ================= */
function startGame(){hideAllMenus();S.phase='play';S.t=0;S.speed=0;S.slip=0;S.fatigue=0;S.earnedThisRun=0;S.speedBonuses={};S.camMode='friend';S.flashlightOn=true;S.likes=0;S.subscribers=0;S.views=0;S.socialTimer=0;S.suspicion=0;S.cinematicMode=null;flashlight.visible=true;vFlashlight.visible=true;updateCamBadge();if(!audioCtx)initAudio();}

/* ================= ДИАЛОГИ ================= */
const subEl=document.getElementById('subtitle');let subT=null;
function say(o,ms=3600){const cls=o.who==='danger'?'who danger':'who';subEl.innerHTML=`<span class="${cls}">${o.who}:</span>${o.text}`;subEl.classList.add('show');clearTimeout(subT);subT=setTimeout(()=>subEl.classList.remove('show'),ms);}

const BEATS=[
  {t:2,done:false,fn:()=>say({who:'ВЕНСУС',text:'Ночь. Лес. Фонари мелькают. Держись, брат.'},4200)},
  {t:30,done:false,fn:()=>say({who:'ДРУГ',text:'Я снимаю тебя. Держись, Венсус.'},4000)},
  {t:60,done:false,fn:()=>say({who:'ВЕНСУС',text:'Руки мёрзнут. Ветер рвёт балаклаву.'},3800)},
  {t:90,done:false,fn:()=>say({who:'ДРУГ',text:'Скорость растёт. Ты ещё там?'},3600)},
  {t:110,done:false,fn:()=>say({who:'ВЕНСУС',text:'Держусь. Пока держусь.'},3400)},
  {t:120,done:false,fn:()=>say({who:'ДРУГ',text:'200 км/ч... Камера пишет. Не сорвись.'},3400)},
  {t:150,done:false,fn:()=>say({who:'ДРУГ',text:'Ты в кадре. Лайки летят.'},3600)},
  {t:180,done:false,fn:()=>say({who:'ВЕНСУС',text:'Пальцы не чувствую. Но держусь.'},3400)},
  {t:220,done:false,fn:()=>say({who:'ДРУГ',text:'Ещё немного. Ещё немного, брат.'},3400)},
  {t:260,done:false,fn:()=>say({who:'ВЕНСУС',text:'Соскальзываю... нет. Держусь.'},3200)},
  {t:290,done:false,fn:()=>say({who:'ДРУГ',text:'Почти всё. Держись, Венсус.'},3000)}
];

function earn(n){S.money+=n;S.earnedThisRun+=n;document.getElementById('money').textContent='$'+Math.floor(S.money);}

/* ================= ФИЗИКА ================= */
function updatePhysics(dt){
  if(S.phase!=='play'||S.paused)return;
  S.t+=dt;const lv=LEVELS[S.currentLevel]||LEVELS[2];
  if(S.t<lv.time*0.8)S.speed=Math.min(lv.maxSpeed,S.speed+lv.accel*dt);
  else S.speed=lv.maxSpeed+Math.sin(S.t*0.3)*3;
  if(S.speed>=100&&!S.speedBonuses[100]){S.speedBonuses[100]=true;earn(30);}
  if(S.speed>=200&&!S.speedBonuses[200]){S.speedBonuses[200]=true;earn(80);}
  if(S.speed>=280&&!S.speedBonuses[280]){S.speedBonuses[280]=true;earn(150);}
  if(S.speed>=400&&!S.speedBonuses[400]){S.speedBonuses[400]=true;earn(200);}
  if(S.speed>=lv.maxSpeed-1&&!S.speedBonuses[500]){S.speedBonuses[500]=true;earn(500);}
  S.money+=dt*2;S.earnedThisRun+=dt*2;document.getElementById('money').textContent='$'+Math.floor(S.money);
  const v=S.speed/lv.maxSpeed;
  const gearBonus=S.equippedGear.reduce((sum,i)=>sum+GEAR[i].bonus,0);
  let slipRate=v*v*8*(1-gearBonus);
  if(S.speed>=200)slipRate*=1.8;
  if(S.lying)slipRate*=0.5;
  if(S.gripping)slipRate-=12*(1+gearBonus*0.5);
  slipRate+=S.fatigue*0.05*(1-gearBonus*0.5);
  S.slip=clamp(S.slip+slipRate*dt,0,100);
  S.fatigue=clamp(S.fatigue+dt*(1.5+v*3+(S.gripping?2:0)),0,100);
  for(const b of BEATS){if(!b.done&&S.t>=b.t){b.done=true;b.fn();}}
  updateSuspicion(dt);
  if(S.slip>=100){
    S.slip=100;
    say({who:'danger',text:'ТЫ СОРВАЛСЯ. ПОЕЗД ТОРМОЗИЛ КИЛОМЕТР. ЭТОГО НЕ ХВАТИЛО.'},3000);
    setTimeout(()=>{S.ended=true;showMenu('main');},3000);
  }
  if(S.t>=lv.time){
    S.ended=true;
    startCinematicWin();
  }
}

/* ================= ЦИКЛ ================= */
const clock=new THREE.Clock();
let menuCamAngle=0;

function loop(){
  requestAnimationFrame(loop);
  const dt=Math.min(clock.getDelta(),0.05);
  
  if(S.phase==='cinematic'){
    cinematicTimer+=dt;
    S.speed=Math.max(0,S.speed-10*dt);
    const ms=S.speed/3.6;
    S.worldZ+=ms*dt;
    sleepers.position.z=S.worldZ%SLEEP_SPAN;
    for(const t of trees){t.mesh.position.z+=ms*dt;if(t.mesh.position.z>50)t.mesh.position.z-=t.span;}
    for(let i=0;i<lamps.length;i++){lamps[i].position.z+=ms*dt;lampLights[i].position.z=lamps[i].position.z;if(lamps[i].position.z>30){lamps[i].position.z-=lamps.length*LAMP_SPAN;lampLights[i].position.z=lamps[i].position.z;}}
    if(S.cinematicMode==='lose'){
      const flash=Math.sin(cinematicTimer*10)>0?1:0;
      copLights.forEach((l,i)=>{l.intensity=flash*(i%2?3:0);});
    }
    camera.position.set(Math.sin(cinematicTimer*0.2)*15,ROOF_Y+5,cinematicTimer*2);
    camera.lookAt(0,ROOF_Y,0);
    renderer.render(scene,camera);
    return;
  }
  
  updatePhysics(dt);

  const lv=LEVELS[S.currentLevel]||LEVELS[2];
  const ms=S.speed/3.6;
  S.worldZ+=ms*dt;
  sleepers.position.z=S.worldZ%SLEEP_SPAN;
  for(const t of trees){t.mesh.position.z+=ms*dt;if(t.mesh.position.z>50)t.mesh.position.z-=t.span;}
  for(let i=0;i<lamps.length;i++){lamps[i].position.z+=ms*dt;lampLights[i].position.z=lamps[i].position.z;if(lamps[i].position.z>30){lamps[i].position.z-=lamps.length*LAMP_SPAN;lampLights[i].position.z=lamps[i].position.z;}}

  const rp=rain.geometry.attributes.position.array;
  for(let i=0;i<RAIN_N;i++){rp[i*3+1]-=rainVel[i]*dt;rp[i*3+2]+=ms*dt*0.6;if(rp[i*3+1]<0){rp[i*3+1]=50;rp[i*3]=camera.position.x+rnd(-40,40);rp[i*3+2]=camera.position.z+rnd(-40,40);}}
  rain.geometry.attributes.position.needsUpdate=true;

  if(S.phase==='play'){
    updateSocial(dt);
    const sh=Math.pow(S.speed/lv.maxSpeed,1.6);
    const jx=Math.sin(S.t*24)*sh*0.04;const jy=Math.sin(S.t*31)*sh*0.03;
    const slipZ=0.5+(S.slip/100)*11;
    vensusMesh.position.z=slipZ;
    if(S.camMode==='first'){camera.position.set(jx,ROOF_Y+0.6+jy,slipZ-0.3);camera.rotation.set(pitch,yaw,Math.sin(S.t*12)*sh*0.04,'YXZ');handsGroup.position.x=Math.sin(S.t*15)*0.02*sh;handsGroup.position.y=Math.cos(S.t*12)*0.015*sh;}
    else{
      const focus=new THREE.Vector3(0.4,ROOF_Y+0.3,slipZ);
      const dist=3.5;
      const cx=focus.x+Math.sin(yaw)*dist;
      const cz=focus.z+Math.cos(yaw)*dist+1.5;
      const cy=ROOF_Y+1.5+jy*0.5;
      camera.position.set(cx,cy,cz);
      camera.lookAt(focus);
    }
    document.getElementById('speed').textContent=Math.floor(S.speed);
    const sp=document.getElementById('speed');sp.style.color=S.speed>lv.maxSpeed*0.85?'#ff1f1f':S.speed>lv.maxSpeed*0.6?'#ff7a1a':S.speed>lv.maxSpeed*0.3?'#ffc400':'#38bdf8';
    document.getElementById('slip-fill').style.width=S.slip+'%';document.getElementById('slip-v').textContent=Math.floor(S.slip)+'%';
    document.getElementById('slip-fill').style.background=S.slip>70?'#ef4444':S.slip>40?'linear-gradient(90deg,#f59e0b,#ef4444)':'linear-gradient(90deg,#22d3ee,#38bdf8)';
    document.getElementById('fat-fill').style.width=S.fatigue+'%';document.getElementById('fat-v').textContent=Math.floor(S.fatigue)+'%';
    const remaining=Math.max(0,lv.time-S.t);const rm=Math.floor(remaining/60),rs=Math.floor(remaining%60);
    document.getElementById('timer').textContent=`${rm.toString().padStart(2,'0')}:${rs.toString().padStart(2,'0')}`;
    document.getElementById('prompt').classList.toggle('show',S.phase==='play'&&S.slip>30);
    updateWind(S.speed);
  }else if(S.phase==='menu'){
    menuCamAngle+=dt*0.15;
    const radius=12;
    camera.position.set(Math.sin(menuCamAngle)*radius,ROOF_Y+3,Math.cos(menuCamAngle)*radius);
    camera.lookAt(0,ROOF_Y,0);
    vFlashlight.intensity=2+Math.sin(Date.now()*0.005)*0.5;
    updateWind(0);
  }

  renderer.render(scene,camera);
}
loop();

addEventListener('resize',()=>{camera.aspect=window.innerWidth/window.innerHeight;camera.updateProjectionMatrix();renderer.setSize(window.innerWidth,window.innerHeight);});
</script>
</body>
</html>
