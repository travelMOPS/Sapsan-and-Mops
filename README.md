<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Сапсан Мопс — Ночной экспресс</title>
<style>
  * {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    -webkit-touch-callout: none;
  }
  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: #070b19;
    font-family: 'Segoe UI', Roboto, Arial, sans-serif;
    touch-action: manipulation;
  }
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
  #ui-top {
    position: fixed;
    top: 14px;
    left: 16px;
    right: 16px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    pointer-events: none;
    z-index: 10;
  }
  .badge {
    background: rgba(12, 18, 38, 0.78);
    border: 1px solid rgba(255, 255, 255, 0.16);
    color: #fff;
    padding: 8px 14px;
    border-radius: 12px;
    font-size: 16px;
    font-weight: 700;
    backdrop-filter: blur(6px);
    box-shadow: 0 4px 14px rgba(0,0,0,0.4);
  }
  .badge span {
    color: #ff4d4d;
  }
  #sound-btn {
    pointer-events: auto;
    cursor: pointer;
    background: rgba(12, 18, 38, 0.85);
    border: 1px solid rgba(255, 255, 255, 0.25);
    color: #fff;
    width: 44px;
    height: 44px;
    border-radius: 12px;
    font-size: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 14px rgba(0,0,0,0.4);
  }
  #sound-btn:active {
    transform: scale(0.94);
  }
  #hide-btn {
    position: fixed;
    bottom: 26px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 20;
    display: none;
    background: linear-gradient(135deg, #e52521, #b31217);
    color: #fff;
    border: 2px solid #ffd166;
    border-radius: 16px;
    padding: 15px 26px;
    font-size: 17px;
    font-weight: 800;
    letter-spacing: 0.4px;
    box-shadow: 0 0 24px rgba(229, 37, 33, 0.75);
    cursor: pointer;
    white-space: nowrap;
    animation: pulseBtn 0.8s infinite alternate;
  }
  #hide-btn:active {
    transform: translateX(-50%) scale(0.95);
  }
  @keyframes pulseBtn {
    from { box-shadow: 0 0 14px rgba(229, 37, 33, 0.6); }
    to { box-shadow: 0 0 28px rgba(255, 209, 102, 0.95); }
  }
  #overlay {
    position: fixed;
    inset: 0;
    background: rgba(6, 10, 24, 0.82);
    backdrop-filter: blur(5px);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: #fff;
    padding: 24px;
    z-index: 30;
  }
  #overlay h1 {
    margin: 0 0 10px;
    font-size: 32px;
    letter-spacing: 0.5px;
    color: #fff;
    text-shadow: 0 2px 12px rgba(229, 37, 33, 0.6);
  }
  #overlay p {
    margin: 0 0 22px;
    max-width: 420px;
    color: #cfd8ec;
    font-size: 15px;
    line-height: 1.5;
  }
  #start-btn {
    background: linear-gradient(135deg, #e52521, #c81d11);
    color: #fff;
    border: none;
    border-radius: 14px;
    padding: 15px 34px;
    font-size: 18px;
    font-weight: 800;
    cursor: pointer;
    box-shadow: 0 6px 20px rgba(229, 37, 33, 0.55);
  }
  #start-btn:active {
    transform: scale(0.96);
  }
</style>
</head>
<body>

<div id="ui-top">
  <div class="badge">Очки: <span id="score-val">0</span> &nbsp;|&nbsp; Рекорд: <span id="best-val">0</span></div>
  <button id="sound-btn" title="Звук">🔊</button>
</div>

<button id="hide-btn">🙈 СПРЯТАТЬСЯ ОТ ПОЛИЦИИ</button>

<div id="overlay">
  <h1 id="ov-title">🚄 САПСАН МОПС</h1>
  <p id="ov-desc">Нажимай в любое место экрана, чтобы мопс перепрыгивал препятствия и птиц. На станциях с полицией жми кнопку «Спрятаться»!</p>
  <button id="start-btn">ПОЕХАЛИ!</button>
</div>

<canvas id="game"></canvas>

<script>
(() => {
  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');
  const scoreEl = document.getElementById('score-val');
  const bestEl = document.getElementById('best-val');
  const hideBtn = document.getElementById('hide-btn');
  const overlay = document.getElementById('overlay');
  const ovTitle = document.getElementById('ov-title');
  const ovDesc = document.getElementById('ov-desc');
  const startBtn = document.getElementById('start-btn');
  const soundBtn = document.getElementById('sound-btn');

  let W = 0, H = 0, dpr = 1;
  function resize() {
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = W * dpr;
    canvas.height = H * dpr;
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  window.addEventListener('resize', resize);
  resize();

  // --- АУДИО ДВИЖОК (Web Audio API) ---
  let audioCtx = null;
  let soundEnabled = true;
  let bgmTimer = null;
  let clackTimer = null;
  let sirenTimer = null;
  let bgmStep = 0;

  function initAudio() {
    if (!audioCtx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      audioCtx = new AC();
    }
    if (audioCtx.state === 'suspended') {
      audioCtx.resume();
    }
  }

  soundBtn.addEventListener('click', (e) => {
    e.stopPropagation();
    soundEnabled = !soundEnabled;
    soundBtn.textContent = soundEnabled ? '🔊' : '🔇';
    if (!soundEnabled) {
      stopAllLoops();
    } else if (state === 'PLAYING') {
      startMusic();
      if (stationPhase === 'NONE') startRailClack();
      if (hasPolice && stationPhase !== 'NONE') startSiren();
    }
  });

  function playTone(freq, type, duration, vol = 0.08, delay = 0, slideTo = null) {
    if (!soundEnabled || !audioCtx) return;
    const now = audioCtx.currentTime + delay;
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, now);
    if (slideTo) {
      osc.frequency.exponentialRampToValueAtTime(slideTo, now + duration);
    }
    gain.gain.setValueAtTime(0.0001, now);
    gain.gain.linearRampToValueAtTime(vol, now + 0.015);
    gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start(now);
    osc.stop(now + duration + 0.02);
  }

  function playNoise(duration, vol = 0.08, filterFreq = 1200) {
    if (!soundEnabled || !audioCtx) return;
    const bufferSize = Math.floor(audioCtx.sampleRate * duration);
    const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
    const data = buffer.getChannelData(0);
    for (let i = 0; i < bufferSize; i++) data[i] = Math.random() * 2 - 1;

    const noise = audioCtx.createBufferSource();
    noise.buffer = buffer;

    const filter = audioCtx.createBiquadFilter();
    filter.type = 'bandpass';
    filter.frequency.value = filterFreq;

    const gain = audioCtx.createGain();
    const now = audioCtx.currentTime;
    gain.gain.setValueAtTime(vol, now);
    gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

    noise.connect(filter);
    filter.connect(gain);
    gain.connect(audioCtx.destination);
    noise.start(now);
  }

  // Фирменный двухтональный тифон Сапсана
  function playSapsanHorn() {
    playTone(370, 'sawtooth', 0.55, 0.06, 0);
    playTone(466, 'sawtooth', 0.55, 0.06, 0);
    playTone(370, 'triangle', 0.55, 0.07, 0);
  }

  // Вокзальный перезвон (РЖД)
  function playStationChime() {
    const notes = [523.25, 659.25, 783.99, 1046.5];
    notes.forEach((n, i) => playTone(n, 'sine', 0.45, 0.07, i * 0.16));
  }

  // Пневматическое шипение дверей
  function playDoorHiss() {
    playNoise(0.45, 0.09, 2400);
    playTone(220, 'sine', 0.35, 0.04, 0, 140);
  }

  function playJumpSound() {
    playTone(260, 'sine', 0.18, 0.09, 0, 560);
  }

  function playHideSound() {
    playTone(440, 'triangle', 0.14, 0.08, 0, 220);
  }

  function playCrashSound() {
    playNoise(0.35, 0.15, 400);
    playTone(150, 'sawtooth', 0.35, 0.1, 0, 45);
  }

  // Ночная фоновая мелодия
  function startMusic() {
    stopMusic();
    const melody = [
      261.63, 329.63, 392.00, 493.88,
      440.00, 392.00, 329.63, 293.66,
      246.94, 293.66, 392.00, 440.00,
      392.00, 329.63, 293.66, 261.63
    ];
    bgmStep = 0;
    bgmTimer = setInterval(() => {
      if (!soundEnabled || state !== 'PLAYING') return;
      const note = melody[bgmStep % melody.length];
      playTone(note, 'sine', 0.36, 0.035, 0);
      if (bgmStep % 4 === 0) {
        playTone(note / 2, 'triangle', 0.5, 0.03, 0);
      }
      bgmStep++;
    }, 340);
  }

  function stopMusic() {
    if (bgmTimer) { clearInterval(bgmTimer); bgmTimer = null; }
  }

  // Перестук колёс
  function startRailClack() {
    stopRailClack();
    let pair = 0;
    clackTimer = setInterval(() => {
      if (!soundEnabled || state !== 'PLAYING' || stationPhase !== 'NONE') return;
      playNoise(0.045, 0.04, 900);
      setTimeout(() => {
        if (soundEnabled && state === 'PLAYING' && stationPhase === 'NONE') {
          playNoise(0.045, 0.035, 750);
        }
      }, 115);
      pair++;
    }, 520);
  }

  function stopRailClack() {
    if (clackTimer) { clearInterval(clackTimer); clackTimer = null; }
  }

  // Сирена полиции на станции
  function startSiren() {
    stopSiren();
    let high = true;
    sirenTimer = setInterval(() => {
      if (!soundEnabled || state !== 'PLAYING' || !hasPolice) return;
      playTone(high ? 780 : 620, 'sine', 0.28, 0.045, 0);
      high = !high;
    }, 320);
  }

  function stopSiren() {
    if (sirenTimer) { clearInterval(sirenTimer); sirenTimer = null; }
  }

  function stopAllLoops() {
    stopMusic();
    stopRailClack();
    stopSiren();
  }

  // --- ИГРОВЫЕ ПЕРЕМЕННЫЕ ---
  let state = 'MENU'; // MENU, PLAYING, GAMEOVER
  let score = 0;
  let bestScore = parseInt(localStorage.getItem('sapsan_mops_best') || '0', 10);
  bestEl.textContent = bestScore;

  let speed = 6.5;
  let scoreFloat = 0;
  let lastStationMark = 0;

  // Станция и двери
  let stationPhase = 'NONE'; // NONE, STOPPING, STOPPED, DEPARTING
