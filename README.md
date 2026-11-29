[index.html](https://github.com/user-attachments/files/35573713/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover" />
<meta name="format-detection" content="telephone=no" />
<meta name="theme-color" content="#0a0518" />
<meta name="description" content="一份小小的生日祝福，点开看看 🎂" />
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='.9em' font-size='90'%3E%F0%9F%8E%82%3C/text%3E%3C/svg%3E" />
<meta property="og:type" content="website" />
<meta property="og:title" content="生日快乐 🎂" />
<meta property="og:description" content="点开，看看这份为你准备的生日祝福。" />
<meta property="og:image" content="./share.png" />
<title>生日快乐 🎂</title>
<style>
  /* ============ 基础 ============ */
  *, *::before, *::after { box-sizing: border-box; }
  html, body { height: 100%; }
  body {
    margin: 0;
    background: #07030f;
    color: #fff;
    font-family: "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, -apple-system, sans-serif;
    -webkit-font-smoothing: antialiased;
    -webkit-tap-highlight-color: transparent;
    -webkit-user-select: none;
    user-select: none;
    -webkit-touch-callout: none;
    overflow-x: hidden;
    overflow-y: auto;
    overscroll-behavior-y: none;
    background-image:
      radial-gradient(120% 70% at 50% -8%, #2b1748 0%, #180d2c 36%, #0a0518 70%, #05020c 100%);
    background-attachment: fixed;
  }
  body::after { /* 暗角 */
    content: "";
    position: fixed; inset: 0;
    pointer-events: none;
    z-index: 2;
    background: radial-gradient(85% 70% at 50% 45%, rgba(0,0,0,0) 40%, rgba(0,0,0,.55) 100%);
  }
  #fx {
    position: fixed; inset: 0;
    width: 100%; height: 100%;
    z-index: 1;
    pointer-events: none;
  }

  /* ============ 漂浮光尘 ============ */
  .bokeh { position: fixed; inset: 0; z-index: 0; overflow: hidden; pointer-events: none; }
  .bokeh i {
    position: absolute; bottom: -12vh;
    width: 7px; height: 7px; border-radius: 50%;
    background: radial-gradient(circle, rgba(255,208,150,.85) 0%, rgba(255,160,90,.35) 45%, rgba(255,120,60,0) 72%);
    filter: blur(1px);
    opacity: 0;
    animation: drift linear infinite;
  }
  .bokeh i:nth-child(1) { left: 8%;  animation-duration: 17s; animation-delay: -2s;  transform: scale(1); }
  .bokeh i:nth-child(2) { left: 22%; animation-duration: 23s; animation-delay: -9s;  transform: scale(.7); }
  .bokeh i:nth-child(3) { left: 37%; animation-duration: 19s; animation-delay: -14s; transform: scale(1.4); }
  .bokeh i:nth-child(4) { left: 52%; animation-duration: 26s; animation-delay: -5s;  transform: scale(.9); }
  .bokeh i:nth-child(5) { left: 68%; animation-duration: 21s; animation-delay: -17s; transform: scale(1.2); }
  .bokeh i:nth-child(6) { left: 81%; animation-duration: 24s; animation-delay: -11s; transform: scale(.6); }
  .bokeh i:nth-child(7) { left: 92%; animation-duration: 18s; animation-delay: -6s;  transform: scale(1.1); }

  /* ============ 主舞台 ============ */
  .stage {
    position: relative;
    z-index: 3;
    min-height: 100vh;
    min-height: 100dvh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: calc(26px + env(safe-area-inset-top)) 20px calc(22px + env(safe-area-inset-bottom));
    text-align: center;
  }

  .eyebrow {
    display: flex; align-items: center; gap: 12px;
    font-size: 9.5px; font-weight: 500;
    letter-spacing: .46em; text-indent: .46em;
    color: rgba(255, 214, 150, .62);
    animation: rise .9s .05s both;
  }
  .eyebrow::before, .eyebrow::after {
    content: ""; width: 26px; height: 1px;
    background: linear-gradient(90deg, rgba(255,214,150,0), rgba(255,214,150,.55));
  }
  .eyebrow::after { transform: scaleX(-1); }

  .title {
    margin: 12px 0 0;
    font-size: clamp(46px, 14.5vw, 64px);
    line-height: 1.08;
    font-weight: 800;
    letter-spacing: .05em;
    text-indent: .05em;
    color: #ffe1a8;
    filter: drop-shadow(0 6px 30px rgba(255,166,72,.38));
    animation: pop 1.05s .18s cubic-bezier(.2,.9,.25,1.15) both;
  }
  @supports ((-webkit-background-clip: text) or (background-clip: text)) {
    .title {
      background: linear-gradient(178deg, #fffaf0 0%, #ffe7b4 34%, #ffc76f 64%, #e89a4c 100%);
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
    }
  }

  .to {
    margin: 14px 0 0;
    font-size: 13.5px;
    letter-spacing: .22em;
    text-indent: .22em;
    color: rgba(255, 236, 220, .68);
    text-shadow: 0 1px 10px rgba(0, 0, 0, .55);
    animation: rise .9s .55s both;
  }
  .to b {
    color: #ffd98a;
    font-weight: 600;
    letter-spacing: .12em;
  }

  /* ============ 蛋糕 ============ */
  .cake-wrap {
    width: min(262px, 66vw);
    margin: 10px 0 2px;
    animation: rise 1.2s .4s both;
  }
  .cake-in {
    animation: floaty 6.5s ease-in-out infinite;
    filter: drop-shadow(0 20px 34px rgba(0,0,0,.55));
  }
  .cake-in svg { display: block; width: 100%; height: auto; overflow: visible; }

  .flame {
    transform-box: fill-box;
    transform-origin: 50% 100%;
    animation: flicker 1.35s ease-in-out infinite;
  }
  .candle:nth-child(2) .flame { animation-delay: -.45s; animation-duration: 1.15s; }
  .candle:nth-child(3) .flame { animation-delay: -.85s; animation-duration: 1.5s; }
  .candle:nth-child(4) .flame { animation-delay: -.2s;  animation-duration: 1.25s; }
  .candle:nth-child(5) .flame { animation-delay: -.65s; animation-duration: 1.4s; }
  .candle { animation: light 1s both; }
  .candle:nth-child(1) { animation-delay: .9s; }
  .candle:nth-child(2) { animation-delay: 1.15s; }
  .candle:nth-child(3) { animation-delay: 1.4s; }
  .candle:nth-child(4) { animation-delay: 1.65s; }
  .candle:nth-child(5) { animation-delay: 1.9s; }

  /* ============ 文案 ============ */
  .msg {
    margin: 16px 0 0;
    min-height: 6.5em;
    max-width: 19em;
    font-size: 14.5px;
    line-height: 2.02;
    letter-spacing: .07em;
    color: rgba(255, 240, 232, .82);
    white-space: pre-line;
    text-shadow: 0 2px 14px rgba(0,0,0,.5);
  }
  .msg.typing::after {
    content: "";
    display: inline-block;
    width: 1px; height: 1em;
    margin-left: 3px;
    vertical-align: -2px;
    background: #ffd98a;
    animation: blink 1s steps(1) infinite;
  }

  .sign {
    margin: 8px 0 0;
    min-height: 1.2em;
    font-size: 12px;
    letter-spacing: .16em;
    color: rgba(255, 214, 150, .6);
    opacity: 0;
    transition: opacity .9s ease;
  }
  .sign.on { opacity: 1; }

  /* ============ 音乐按钮 ============ */
  .music {
    margin-top: 20px;
    display: inline-flex;
    align-items: center;
    gap: 10px;
    padding: 11px 21px;
    border: 1px solid rgba(255, 211, 140, .30);
    border-radius: 999px;
    background: rgba(255, 205, 130, .07);
    color: #ffe0ae;
    font-family: inherit;
    font-size: 13px;
    letter-spacing: .12em;
    text-indent: .12em;
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    cursor: pointer;
    transition: background .3s, border-color .3s, transform .12s;
    animation: rise 1s 1.1s both;
  }
  .music:active { transform: scale(.965); }
  .music.playing { background: rgba(255, 205, 130, .16); border-color: rgba(255, 211, 140, .55); }

  .eq { display: flex; align-items: flex-end; gap: 2.5px; height: 12px; }
  .eq i {
    display: block; width: 2.5px; height: 4px;
    border-radius: 2px;
    background: linear-gradient(180deg, #ffe6b8, #f0a75c);
    opacity: .75;
    transition: height .3s;
  }
  .music.playing .eq i { animation: eq .85s ease-in-out infinite; }
  .music.playing .eq i:nth-child(1) { animation-delay: -.1s; }
  .music.playing .eq i:nth-child(2) { animation-delay: -.45s; }
  .music.playing .eq i:nth-child(3) { animation-delay: -.25s; }
  .music.playing .eq i:nth-child(4) { animation-delay: -.6s; }

  .hint {
    margin-top: 18px;
    font-size: 10.5px;
    letter-spacing: .3em;
    text-indent: .3em;
    color: rgba(255,255,255,.26);
    animation: rise 1s 1.5s both;
  }

  /* ============ 关键帧 ============ */
  @keyframes rise { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: none; } }
  @keyframes pop {
    0%   { opacity: 0; transform: scale(.86); filter: blur(7px) drop-shadow(0 6px 30px rgba(255,166,72,.2)); }
    60%  { opacity: 1; }
    100% { opacity: 1; transform: scale(1); filter: blur(0) drop-shadow(0 6px 30px rgba(255,166,72,.38)); }
  }
  @keyframes floaty { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-7px); } }
  @keyframes drift {
    0%   { transform: translate3d(0, 0, 0) scale(var(--s,1)); opacity: 0; }
    8%   { opacity: .75; }
    55%  { opacity: .5; }
    100% { transform: translate3d(26px, -118vh, 0) scale(calc(var(--s,1) * 1.5)); opacity: 0; }
  }
  @keyframes flicker {
    0%, 100% { transform: scale(1, 1) translateX(0); opacity: 1; }
    25%      { transform: scale(1.07, .93) translateX(.4px); opacity: .92; }
    50%      { transform: scale(.94, 1.06) translateX(-.4px); opacity: 1; }
    75%      { transform: scale(1.04, .96) translateX(.2px); opacity: .95; }
  }
  /* 注意：蜡烛用 transform 属性定位，动画里不能再动 transform，否则会覆盖定位 */
  @keyframes light { from { opacity: 0; } to { opacity: 1; } }
  @keyframes blink { 0%, 49% { opacity: 1; } 50%, 100% { opacity: 0; } }
  @keyframes eq { 0%, 100% { height: 4px; } 50% { height: 11px; } }

  @media (prefers-reduced-motion: reduce) {
    .bokeh, .cake-in { animation: none; }
  }

  /* 小屏（如 iPhone SE）压缩一点，保证一屏放得下 */
  @media (max-height: 660px) {
    .stage { padding-top: calc(18px + env(safe-area-inset-top)); padding-bottom: calc(16px + env(safe-area-inset-bottom)); }
    .title { font-size: clamp(38px, 12.5vw, 52px); margin-top: 8px; }
    .to { margin-top: 9px; font-size: 12.5px; }
    .cake-wrap { width: min(198px, 57vw); margin: 4px 0 0; }
    .msg { margin-top: 9px; font-size: 13px; line-height: 1.85; min-height: 5.55em; }
    .sign { margin-top: 4px; }
    .music { margin-top: 12px; padding: 9px 18px; font-size: 12.5px; }
    .hint { margin-top: 10px; font-size: 10px; }
    .eyebrow { font-size: 9px; }
  }

  /* 电脑上打开时稍微放大 */
  @media (min-width: 700px) {
    .title { font-size: 78px; }
    .cake-wrap { width: 312px; }
    .msg { font-size: 15.5px; }
  }
</style>
</head>
<body>

<canvas id="fx"></canvas>
<div class="bokeh"><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>

<main class="stage">
  <div class="eyebrow">Happy Birthday</div>
  <h1 class="title">生日快乐</h1>
  <p class="to">致 <b id="toName">你</b></p>

  <div class="cake-wrap">
    <div class="cake-in">
      <svg viewBox="0 0 320 300" role="img" aria-label="生日蛋糕">
        <defs>
          <radialGradient id="gGlow" cx="50%" cy="50%" r="50%">
            <stop offset="0%"  stop-color="#ffb85c" stop-opacity=".55" />
            <stop offset="55%" stop-color="#ff8a3d" stop-opacity=".14" />
            <stop offset="100%" stop-color="#ff8a3d" stop-opacity="0" />
          </radialGradient>
          <linearGradient id="gPlate" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0" stop-color="#3c3258" />
            <stop offset="1" stop-color="#171024" />
          </linearGradient>
          <linearGradient id="gCream" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0"   stop-color="#fdf3e3" />
            <stop offset=".55" stop-color="#f4dfc4" />
            <stop offset="1"   stop-color="#e3c5a0" />
          </linearGradient>
          <linearGradient id="gPink" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0" stop-color="#ffc6d9" />
            <stop offset="1" stop-color="#f58cae" />
          </linearGradient>
          <linearGradient id="gPinkSoft" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0" stop-color="#ffe0ea" />
            <stop offset="1" stop-color="#ffb3cb" />
          </linearGradient>
          <radialGradient id="gFlame" cx="50%" cy="68%" r="62%">
            <stop offset="0%"   stop-color="#fffbe0" />
            <stop offset="30%"  stop-color="#ffe08a" />
            <stop offset="62%"  stop-color="#ffab45" />
            <stop offset="100%" stop-color="#ff6a2a" stop-opacity=".15" />
          </radialGradient>
          <radialGradient id="gHalo" cx="50%" cy="50%" r="50%">
            <stop offset="0%"   stop-color="#ffd9a0" stop-opacity=".5" />
            <stop offset="100%" stop-color="#ffb060" stop-opacity="0" />
          </radialGradient>
          <radialGradient id="gFlameGlow" cx="50%" cy="50%" r="50%">
            <stop offset="0%"   stop-color="#ffb45e" stop-opacity=".55" />
            <stop offset="40%"  stop-color="#ff9a3d" stop-opacity=".20" />
            <stop offset="100%" stop-color="#ff8a30" stop-opacity="0" />
          </radialGradient>
          <radialGradient id="gPool" cx="50%" cy="50%" r="50%">
            <stop offset="0%"   stop-color="#ffc46b" stop-opacity=".30" />
            <stop offset="100%" stop-color="#ffa04a" stop-opacity="0" />
          </radialGradient>
        </defs>

        <!-- 光晕 -->
        <ellipse cx="160" cy="246" rx="138" ry="42" fill="url(#gGlow)" opacity=".85" />
        <ellipse cx="160" cy="62"  rx="76"  ry="46" fill="url(#gHalo)" opacity=".55" />

        <!-- 盘子 -->
        <ellipse cx="160" cy="274" rx="106" ry="13" fill="#000" opacity=".38" />
        <ellipse cx="160" cy="266" rx="112" ry="14" fill="url(#gPlate)" />
        <ellipse cx="160" cy="266" rx="111" ry="13.2" fill="none" stroke="rgba(255,214,150,.30)" stroke-width="1.2" />
        <ellipse cx="160" cy="262.5" rx="112" ry="14" fill="none" stroke="rgba(255,220,170,.16)" stroke-width="1" />
        <ellipse cx="160" cy="270" rx="86" ry="8" fill="rgba(0,0,0,.25)" />

        <!-- 底层 -->
        <rect x="48" y="188" width="224" height="72" rx="16" fill="url(#gCream)" />
        <path d="M48 196 C55 212 69 212 76 196 C83 212 97 212 104 196 C111 212 125 212 132 196 C139 212 153 212 160 196 C167 212 181 212 188 196 C195 212 209 212 216 196 C223 212 237 212 244 196 C251 212 265 212 272 196 L272 188 L48 188 Z" fill="url(#gPink)" />
        <path d="M48 196 C55 212 69 212 76 196 C83 212 97 212 104 196 C111 212 125 212 132 196 C139 212 153 212 160 196 C167 212 181 212 188 196 C195 212 209 212 216 196 C223 212 237 212 244 196 C251 212 265 212 272 196" fill="none" stroke="rgba(255,255,255,.45)" stroke-width="1.1" stroke-linecap="round" />

        <!-- 中层 -->
        <rect x="74" y="140" width="172" height="52" rx="14" fill="url(#gCream)" />
        <path d="M74 146 C81.3 160 95.3 160 102.7 146 C110 160 124 160 131.3 146 C138.7 160 152.7 160 160 146 C167.3 160 181.3 160 188.7 146 C196 160 210 160 217.3 146 C224.7 160 238.7 160 246 146 L246 140 L74 140 Z" fill="url(#gPinkSoft)" />
        <path d="M74 146 C81.3 160 95.3 160 102.7 146 C110 160 124 160 131.3 146 C138.7 160 152.7 160 160 146 C167.3 160 181.3 160 188.7 146 C196 160 210 160 217.3 146 C224.7 160 238.7 160 246 146" fill="none" stroke="rgba(255,255,255,.5)" stroke-width="1.1" stroke-linecap="round" />

        <!-- 顶层 -->
        <rect x="100" y="100" width="120" height="44" rx="12" fill="url(#gCream)" />
        <path d="M100 106 C106 118 118 118 124 106 C130 118 142 118 148 106 C154 118 166 118 172 106 C178 118 190 118 196 106 C202 118 214 118 220 106 L220 100 L100 100 Z" fill="url(#gPink)" />
        <path d="M100 106 C106 118 118 118 124 106 C130 118 142 118 148 106 C154 118 166 118 172 106 C178 118 190 118 196 106 C202 118 214 118 220 106" fill="none" stroke="rgba(255,255,255,.5)" stroke-width="1.1" stroke-linecap="round" />

        <!-- 糖珠 -->
        <g opacity=".95">
          <circle cx="86"  cy="228" r="2.6" fill="#ffd166" />
          <circle cx="112" cy="244" r="2.2" fill="#8ad8ff" />
          <circle cx="140" cy="230" r="2.8" fill="#ff9ec7" />
          <circle cx="168" cy="246" r="2.2" fill="#ffd166" />
          <circle cx="196" cy="230" r="2.6" fill="#b79cff" />
          <circle cx="224" cy="242" r="2.3" fill="#8ad8ff" />
          <circle cx="252" cy="226" r="2.4" fill="#ffd166" />
          <rect x="120" y="168" width="7" height="2.6" rx="1.3" fill="#ffd166" transform="rotate(-18 123 169)" />
          <rect x="152" y="174" width="7" height="2.6" rx="1.3" fill="#8ad8ff" transform="rotate(14 155 175)" />
          <rect x="186" y="166" width="7" height="2.6" rx="1.3" fill="#b79cff" transform="rotate(-10 189 167)" />
          <rect x="214" y="172" width="7" height="2.6" rx="1.3" fill="#ff9ec7" transform="rotate(22 217 173)" />
          <rect x="132" y="122" width="6" height="2.4" rx="1.2" fill="#ff9ec7" transform="rotate(-16 135 123)" />
          <rect x="168" y="128" width="6" height="2.4" rx="1.2" fill="#8ad8ff" transform="rotate(12 171 129)" />
          <rect x="196" y="120" width="6" height="2.4" rx="1.2" fill="#ffd166" transform="rotate(-22 199 121)" />
        </g>

        <!-- 烛光在顶面形成的光池 -->
        <ellipse cx="160" cy="101" rx="56" ry="10" fill="url(#gPool)" />

        <!-- 蜡烛 -->
        <g>
          <g class="candle" transform="translate(112,64)">
            <rect x="-4" y="0" width="8" height="37" rx="4" fill="#ffbfd2" />
            <rect x="-4" y="0" width="3" height="37" rx="1.5" fill="rgba(255,255,255,.45)" />
            <line x1="0" y1="-3" x2="0" y2="1" stroke="#5a3d55" stroke-width="1.2" stroke-linecap="round" />
            <g class="flame">
              <circle cx="0" cy="-13" r="17" fill="url(#gFlameGlow)" />
              <path d="M0 -26 C5.8 -17.5 6.4 -8.5 0 -2.2 C-6.4 -8.5 -5.8 -17.5 0 -26 Z" fill="url(#gFlame)" />
              <path d="M0 -17.5 C2.5 -12.8 2.9 -7.2 0 -3.6 C-2.9 -7.2 -2.5 -12.8 0 -17.5 Z" fill="#fffbe4" opacity=".95" />
            </g>
          </g>
          <g class="candle" transform="translate(136,64)">
            <rect x="-4" y="0" width="8" height="37" rx="4" fill="#ffe2a6" />
            <rect x="-4" y="0" width="3" height="37" rx="1.5" fill="rgba(255,255,255,.45)" />
            <line x1="0" y1="-3" x2="0" y2="1" stroke="#5a3d55" stroke-width="1.2" stroke-linecap="round" />
            <g class="flame">
              <circle cx="0" cy="-13" r="17" fill="url(#gFlameGlow)" />
              <path d="M0 -26 C5.8 -17.5 6.4 -8.5 0 -2.2 C-6.4 -8.5 -5.8 -17.5 0 -26 Z" fill="url(#gFlame)" />
              <path d="M0 -17.5 C2.5 -12.8 2.9 -7.2 0 -3.6 C-2.9 -7.2 -2.5 -12.8 0 -17.5 Z" fill="#fffbe4" opacity=".95" />
            </g>
          </g>
          <g class="candle" transform="translate(160,64)">
            <rect x="-4" y="0" width="8" height="37" rx="4" fill="#cbe7ff" />
            <rect x="-4" y="0" width="3" height="37" rx="1.5" fill="rgba(255,255,255,.45)" />
            <line x1="0" y1="-3" x2="0" y2="1" stroke="#5a3d55" stroke-width="1.2" stroke-linecap="round" />
            <g class="flame">
              <circle cx="0" cy="-13" r="17" fill="url(#gFlameGlow)" />
              <path d="M0 -26 C5.8 -17.5 6.4 -8.5 0 -2.2 C-6.4 -8.5 -5.8 -17.5 0 -26 Z" fill="url(#gFlame)" />
              <path d="M0 -17.5 C2.5 -12.8 2.9 -7.2 0 -3.6 C-2.9 -7.2 -2.5 -12.8 0 -17.5 Z" fill="#fffbe4" opacity=".95" />
            </g>
          </g>
          <g class="candle" transform="translate(184,64)">
            <rect x="-4" y="0" width="8" height="37" rx="4" fill="#e3d4ff" />
            <rect x="-4" y="0" width="3" height="37" rx="1.5" fill="rgba(255,255,255,.45)" />
            <line x1="0" y1="-3" x2="0" y2="1" stroke="#5a3d55" stroke-width="1.2" stroke-linecap="round" />
            <g class="flame">
              <circle cx="0" cy="-13" r="17" fill="url(#gFlameGlow)" />
              <path d="M0 -26 C5.8 -17.5 6.4 -8.5 0 -2.2 C-6.4 -8.5 -5.8 -17.5 0 -26 Z" fill="url(#gFlame)" />
              <path d="M0 -17.5 C2.5 -12.8 2.9 -7.2 0 -3.6 C-2.9 -7.2 -2.5 -12.8 0 -17.5 Z" fill="#fffbe4" opacity=".95" />
            </g>
          </g>
          <g class="candle" transform="translate(208,64)">
            <rect x="-4" y="0" width="8" height="37" rx="4" fill="#ffbfd2" />
            <rect x="-4" y="0" width="3" height="37" rx="1.5" fill="rgba(255,255,255,.45)" />
            <line x1="0" y1="-3" x2="0" y2="1" stroke="#5a3d55" stroke-width="1.2" stroke-linecap="round" />
            <g class="flame">
              <circle cx="0" cy="-13" r="17" fill="url(#gFlameGlow)" />
              <path d="M0 -26 C5.8 -17.5 6.4 -8.5 0 -2.2 C-6.4 -8.5 -5.8 -17.5 0 -26 Z" fill="url(#gFlame)" />
              <path d="M0 -17.5 C2.5 -12.8 2.9 -7.2 0 -3.6 C-2.9 -7.2 -2.5 -12.8 0 -17.5 Z" fill="#fffbe4" opacity=".95" />
            </g>
          </g>
        </g>
      </svg>
    </div>
  </div>

  <p class="msg" id="msg"></p>
  <p class="sign" id="sign"></p>

  <button class="music" id="musicBtn" type="button" aria-label="播放生日歌">
    <span class="eq"><i></i><i></i><i></i><i></i></span>
    <span id="musicLabel">播放生日歌</span>
  </button>

  <p class="hint">轻触屏幕 · 点亮烟花</p>
</main>

<script>
(function () {
  "use strict";

  /* =====================================================================
     ① 想改内容，只改这里就行（也可以用链接参数，见 README）
     ===================================================================== */
  var CONFIG = {
    to: "爸爸",                     // 对方的名字
    from: "",                       // 你的署名，留空则不显示
    message: "愿你眼里有光，心中有爱，\n所求皆如愿，所行化坦途。\n生日快乐，岁岁欢喜。"
  };
  /* ===================================================================== */

  // 兼容老版本微信内核，不依赖 URLSearchParams
  function param(name, max) {
    var m = new RegExp("[?&]" + name + "=([^&]*)").exec(location.search);
    if (!m) return "";
    var v = m[1].replace(/\+/g, " ");
    try { v = decodeURIComponent(v); } catch (err) { /* 保留原样 */ }
    return v.slice(0, max || 100);
  }
  var to      = param("to") || CONFIG.to;
  var from    = param("from") || CONFIG.from;
  var rawMsg  = param("msg", 300);
  var msgText = rawMsg ? rawMsg.replace(/\|/g, "\n") : CONFIG.message;

  document.getElementById("toName").textContent = to;
  document.title = to + "，生日快乐 🎂";

  /* ============================ 画布 ============================ */
  var canvas = document.getElementById("fx");
  var ctx = canvas.getContext("2d");
  var W = 0, H = 0, DPR = 1;
  var stars = [];
  var sparks = [];
  var rockets = [];
  var confetti = [];
  var shootingStar = null;

  function resize() {
    DPR = Math.min(2, window.devicePixelRatio || 1);
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = Math.round(W * DPR);
    canvas.height = Math.round(H * DPR);
    ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
    buildStars();
  }

  function buildStars() {
    stars = [];
    var n = Math.round((W * H) / 11000);
    n = Math.max(45, Math.min(120, n));
    for (var i = 0; i < n; i++) {
      stars.push({
        x: Math.random() * W,
        y: Math.random() * H * 0.8,
        r: Math.random() * 1.3 + 0.3,
        ph: Math.random() * Math.PI * 2,
        sp: 0.5 + Math.random() * 1.2
      });
    }
  }

  /* ============================ 烟花 ============================ */
  var HUES = [42, 330, 194, 274, 12, 46];

  function pickHue() { return HUES[(Math.random() * HUES.length) | 0]; }

  function launchRocket(tx, ty) {
    rockets.push({
      x: tx != null ? tx : W * 0.18 + Math.random() * W * 0.64,
      y: H + 8,
      vx: (Math.random() - 0.5) * 26,
      vy: -(H * 0.72 + Math.random() * 140),
      ty: ty != null ? ty : H * (0.10 + Math.random() * 0.30),
      hue: pickHue(),
      trailX: 0,
      trailY: 0
    });
  }

  function explode(x, y, hue, count) {
    var n = count || 78;
    for (var i = 0; i < n; i++) {
      var a = Math.random() * Math.PI * 2;
      var speed = (34 + Math.random() * 210) * (Math.random() < 0.28 ? 1.3 : 0.9);
      var life = 1.0 + Math.random() * 1.0;
      sparks.push({
        x: x, y: y,
        vx: Math.cos(a) * speed,
        vy: Math.sin(a) * speed,
        life: life, max: life,
        hue: hue + (Math.random() * 26 - 13),
        light: 58 + Math.random() * 26,
        size: 0.9 + Math.random() * 1.5
      });
    }
    popSound();
  }

  function boom(x, y) {
    explode(x, y, pickHue(), 90);
  }

  /* ============================ 彩纸 ============================ */
  var CONFETTI_COLORS = ["#ffd166", "#ff9ec7", "#8ad8ff", "#b79cff", "#fff3d6", "#ff7f6b"];

  function confettiBurst(n) {
    n = n || 70;
    for (var i = 0; i < n; i++) {
      if (confetti.length > 180) break;
      confetti.push({
        x: Math.random() * W,
        y: -20 - Math.random() * H * 0.55,
        vx: (Math.random() - 0.5) * 40,
        vy: 55 + Math.random() * 95,
        w: 5 + Math.random() * 5,
        h: 7 + Math.random() * 7,
        rot: Math.random() * Math.PI * 2,
        vr: (Math.random() - 0.5) * 7,
        sway: Math.random() * Math.PI * 2,
        color: CONFETTI_COLORS[(Math.random() * CONFETTI_COLORS.length) | 0]
      });
    }
  }

  /* ============================ 绘制 ============================ */
  var T = 0;

  function drawStars(t) {
    ctx.globalCompositeOperation = "source-over";
    for (var i = 0; i < stars.length; i++) {
      var s = stars[i];
      var a = 0.18 + 0.72 * (0.5 + 0.5 * Math.sin(t * s.sp + s.ph));
      ctx.fillStyle = "rgba(255,244,222," + a.toFixed(3) + ")";
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r, 0, 6.2832);
      ctx.fill();
    }
    if (shootingStar) {
      var st = shootingStar;
      ctx.globalCompositeOperation = "lighter";
      var g = ctx.createLinearGradient(st.x, st.y, st.x - st.vx * 0.09, st.y - st.vy * 0.09);
      g.addColorStop(0, "rgba(255,255,255," + st.a + ")");
      g.addColorStop(1, "rgba(255,255,255,0)");
      ctx.strokeStyle = g;
      ctx.lineWidth = 1.6;
      ctx.beginPath();
      ctx.moveTo(st.x, st.y);
      ctx.lineTo(st.x - st.vx * 0.09, st.y - st.vy * 0.09);
      ctx.stroke();
    }
  }

  function drawRockets(dt) {
    ctx.globalCompositeOperation = "lighter";
    for (var i = rockets.length - 1; i >= 0; i--) {
      var r = rockets[i];
      r.y += r.vy * dt;
      r.x += r.vx * dt;
      r.vy *= Math.pow(0.985, dt * 60);
      r.vx *= Math.pow(0.99, dt * 60);

      ctx.fillStyle = "hsla(" + r.hue + ",100%,86%,.95)";
      ctx.beginPath();
      ctx.arc(r.x, r.y, 1.9, 0, 6.2832);
      ctx.fill();
      ctx.fillStyle = "hsla(" + r.hue + ",100%,70%,.30)";
      ctx.beginPath();
      ctx.arc(r.x, r.y + 5, 2.6, 0, 6.2832);
      ctx.fill();

      if (r.y <= r.ty) {
        explode(r.x, r.y, r.hue, 80);
        rockets.splice(i, 1);
      }
    }
  }

  function drawSparks(dt) {
    ctx.globalCompositeOperation = "lighter";
    for (var i = sparks.length - 1; i >= 0; i--) {
      var p = sparks[i];
      var drag = Math.pow(0.962, dt * 60);
      p.vx *= drag;
      p.vy = p.vy * drag + 92 * dt;
      p.x += p.vx * dt;
      p.y += p.vy * dt;
      p.life -= dt;

      if (p.life <= 0) { sparks.splice(i, 1); continue; }

      var a = p.life / p.max;
      a = a * a;
      ctx.strokeStyle = "hsla(" + p.hue + ",100%," + p.light + "%," + (a * 0.65).toFixed(3) + ")";
      ctx.lineWidth = p.size * 0.9;
      ctx.beginPath();
      ctx.moveTo(p.x - p.vx * 0.018, p.y - p.vy * 0.018);
      ctx.lineTo(p.x, p.y);
      ctx.stroke();

      ctx.fillStyle = "hsla(" + p.hue + ",100%," + (p.light + 8) + "%," + a.toFixed(3) + ")";
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.size * 0.85, 0, 6.2832);
      ctx.fill();
    }
  }

  function drawConfetti(dt) {
    ctx.globalCompositeOperation = "source-over";
    for (var i = confetti.length - 1; i >= 0; i--) {
      var c = confetti[i];
      c.sway += dt * 2.2;
      c.x += (c.vx + Math.sin(c.sway) * 26) * dt;
      c.y += c.vy * dt;
      c.rot += c.vr * dt;
      if (c.y > H + 24) { confetti.splice(i, 1); continue; }

      ctx.save();
      ctx.translate(c.x, c.y);
      ctx.rotate(c.rot);
      ctx.fillStyle = c.color;
      ctx.globalAlpha = 0.9;
      ctx.fillRect(-c.w / 2, -c.h / 2, c.w, c.h * (0.55 + 0.45 * Math.abs(Math.cos(c.rot))));
      ctx.restore();
    }
    ctx.globalAlpha = 1;
  }

  var last = 0;
  function frame(now) {
    if (!last) last = now;
    var dt = Math.min(0.05, (now - last) / 1000);
    last = now;
    T += dt;

    ctx.clearRect(0, 0, W, H);
    drawStars(T);
    drawRockets(dt);
    drawSparks(dt);
    drawConfetti(dt);
    tickStar(dt);

    requestAnimationFrame(frame);
  }

  /* ============================ 自动演出 ============================ */
  function autoShow() {
    setTimeout(function () {
      if (!document.hidden) launchRocket();
      autoShow();
    }, 1700 + Math.random() * 2100);
  }

  function shootStar() {
    if (!shootingStar || shootingStar.dead) {
      shootingStar = {
        x: W * (0.15 + Math.random() * 0.7),
        y: H * (0.04 + Math.random() * 0.16),
        vx: -(420 + Math.random() * 240),
        vy: 300 + Math.random() * 140,
        a: 0.9,
        dead: false
      };
    }
  }

  function tickStar(dt) {
    if (!shootingStar) return;
    var s = shootingStar;
    s.x += s.vx * dt;
    s.y += s.vy * dt;
    s.a -= dt * 0.85;
    if (s.a <= 0 || s.x < -80 || s.y > H * 0.7) shootingStar = null;
  }

  /* ============================ 声音 ============================ */
  var ac = null, master = null, delay = null, musicOn = false, loopTimer = null, noiseBuf = null, live = [];

  var NOTE = { G4: 392.0, A4: 440.0, B4: 493.88, C5: 523.25, D5: 587.33, E5: 659.25, F5: 698.46, G5: 783.99 };
  var BEAT = 0.5;

  var MELODY = [
    ["G4", 0.5], ["G4", 0.5], ["A4", 1], ["G4", 1], ["C5", 1], ["B4", 2],
    ["G4", 0.5], ["G4", 0.5], ["A4", 1], ["G4", 1], ["D5", 1], ["C5", 2],
    ["G4", 0.5], ["G4", 0.5], ["G5", 1], ["E5", 1], ["C5", 1], ["D5", 1], ["C5", 2],
    ["F5", 0.5], ["F5", 0.5], ["E5", 1], ["C5", 1], ["D5", 1], ["C5", 3]
  ];

  function ensureAudio() {
    if (ac) return;
    var Ctx = window.AudioContext || window.webkitAudioContext;
    if (!Ctx) return;
    ac = new Ctx();

    master = ac.createGain();
    master.gain.value = 0;
    master.connect(ac.destination);

    // 一点点回声，让音色更温柔
    delay = ac.createDelay(1.0);
    delay.delayTime.value = 0.29;
    var fb = ac.createGain();
    fb.gain.value = 0.24;
    var wet = ac.createGain();
    wet.gain.value = 0.3;
    delay.connect(fb);
    fb.connect(delay);
    delay.connect(wet);
    wet.connect(master);

    // 烟花“啪”的噪声
    var len = Math.floor(ac.sampleRate * 0.3);
    noiseBuf = ac.createBuffer(1, len, ac.sampleRate);
    var d = noiseBuf.getChannelData(0);
    for (var i = 0; i < len; i++) d[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / len, 3);
  }

  function playNote(freq, when, dur, vol) {
    if (!ac) return;
    var g = ac.createGain();
    g.gain.setValueAtTime(0.0001, when);
    g.gain.exponentialRampToValueAtTime(vol || 0.16, when + 0.012);
    g.gain.exponentialRampToValueAtTime(0.0001, when + dur);

    var o1 = ac.createOscillator();
    o1.type = "sine";
    o1.frequency.value = freq;

    var o2 = ac.createOscillator();
    o2.type = "triangle";
    o2.frequency.value = freq * 2.005;

    var g2 = ac.createGain();
    g2.gain.value = 0.22;

    o1.connect(g);
    o2.connect(g2);
    g2.connect(g);
    g.connect(master);
    g.connect(delay);

    o1.start(when); o1.stop(when + dur + 0.05);
    o2.start(when); o2.stop(when + dur + 0.05);
    [o1, o2].forEach(function (o) {
      live.push(o);
      o.onended = function () {
        var k = live.indexOf(o);
        if (k > -1) live.splice(k, 1);
      };
    });
  }

  function scheduleMelody() {
    var t = ac.currentTime + 0.12;
    for (var i = 0; i < MELODY.length; i++) {
      var n = MELODY[i];
      playNote(NOTE[n[0]], t, Math.max(0.18, n[1] * BEAT * 1.6));
      t += n[1] * BEAT;
    }
    var total = (t - ac.currentTime + 1.2) * 1000;
    loopTimer = setTimeout(function () {
      if (musicOn && ac) scheduleMelody();
    }, total);
  }

  function popSound() {
    if (!ac || !musicOn) return;
    var src = ac.createBufferSource();
    src.buffer = noiseBuf;
    var bp = ac.createBiquadFilter();
    bp.type = "bandpass";
    bp.frequency.value = 700 + Math.random() * 900;
    bp.Q.value = 1.1;
    var g = ac.createGain();
    var now = ac.currentTime;
    g.gain.setValueAtTime(0.055, now);
    g.gain.exponentialRampToValueAtTime(0.0005, now + 0.2);
    src.connect(bp);
    bp.connect(g);
    g.connect(master);
    src.start(now);
  }

  var musicBtn = document.getElementById("musicBtn");
  var musicLabel = document.getElementById("musicLabel");

  function toggleMusic() {
    ensureAudio();
    if (!ac) return;

    if (ac.state === "suspended") ac.resume();

    musicOn = !musicOn;
    musicBtn.classList.toggle("playing", musicOn);
    musicLabel.textContent = musicOn ? "暂停生日歌" : "播放生日歌";

    master.gain.cancelScheduledValues(ac.currentTime);
    master.gain.setValueAtTime(master.gain.value, ac.currentTime);
    master.gain.linearRampToValueAtTime(musicOn ? 0.9 : 0.0001, ac.currentTime + 0.4);

    if (musicOn) {
      if (!loopTimer) scheduleMelody();
      setTimeout(function () { boom(W * 0.3, H * 0.26); boom(W * 0.7, H * 0.2); }, 350);
    } else {
      clearTimeout(loopTimer);
      loopTimer = null;
      for (var i = 0; i < live.length; i++) { try { live[i].stop(); } catch (err) {} }
      live.length = 0;
    }
  }

  musicBtn.addEventListener("click", function (e) {
    e.stopPropagation();
    toggleMusic();
  });

  /* ============================ 文字打字机 ============================ */
  var msgEl = document.getElementById("msg");
  var signEl = document.getElementById("sign");
  var typeTimer = null;

  function typeMessage() {
    var i = 0;
    msgEl.classList.add("typing");
    function step() {
      if (i >= msgText.length) {
        msgEl.classList.remove("typing");
        if (from) {
          signEl.textContent = "—— " + from;
          signEl.classList.add("on");
        }
        setTimeout(function () {
          boom(W * 0.5, H * 0.28);
          confettiBurst(50);
        }, 500);
        return;
      }
      msgEl.textContent = msgText.slice(0, ++i);
      var ch = msgText[i - 1];
      typeTimer = setTimeout(step, ch === "\n" ? 320 : (ch === "，" || ch === "。") ? 190 : 62);
    }
    step();
  }

  /* ============================ 交互 ============================ */
  function onTap(e) {
    if (e.target && e.target.closest && e.target.closest("button")) return;
    var x = e.clientX, y = e.clientY;
    if (x == null) { x = W / 2; y = H * 0.3; }
    boom(x, y);
  }

  function attach() {
    window.addEventListener("resize", resize);
    window.addEventListener("orientationchange", function () { setTimeout(resize, 260); });
    if (window.PointerEvent) {
      document.addEventListener("pointerdown", function (e) { onTap(e); }, { passive: true });
    } else {
      document.addEventListener("touchstart", function (e) {
        var t = e.touches && e.touches[0];
        if (t) onTap({ clientX: t.clientX, clientY: t.clientY, target: e.target });
      }, { passive: true });
    }

    // 首次进入的烟花
    setTimeout(function () { boom(W * 0.5, H * 0.24); }, 900);
    setTimeout(function () { boom(W * 0.26, H * 0.32); }, 1450);
    setTimeout(function () { boom(W * 0.74, H * 0.20); }, 1900);
    setTimeout(function () { confettiBurst(80); }, 300);
    setTimeout(typeMessage, 2600);

    autoShow();
    setInterval(function () { if (!document.hidden) shootStar(); }, 6500);

    requestAnimationFrame(frame);

    document.addEventListener("visibilitychange", function () { last = 0; });
  }

  resize();
  attach();
})();
</script>
</body>
</html>
