<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mini Fighter — 10 Levels</title>
  <style>
    body { margin:0; font-family: Arial, sans-serif; background:#111; color:#eee; display:flex; align-items:center; justify-content:center; height:100vh; }
    #gameWrap { width:900px; max-width:95vw; background:#222; padding:12px; border-radius:8px; box-shadow:0 6px 20px rgba(0,0,0,0.6);}
    canvas { display:block; background: linear-gradient(#333,#111); border-radius:6px; }
    #hud { display:flex; justify-content:space-between; margin-top:8px; }
    button { padding:8px 12px; border:none; border-radius:6px; background:#ff4c4c; color:white; cursor:pointer; }
    .muted { opacity:0.8; }
  </style>
</head>
<body>
  <div id="gameWrap">
    <canvas id="game" width="800" height="450"></canvas>
    <div id="hud">
      <div>
        <strong>Level:</strong> <span id="level">1</span>
        &nbsp;|&nbsp; <strong>Score:</strong> <span id="score">0</span>
        &nbsp;|&nbsp; <strong>Lives:</strong> <span id="lives">3</span>
      </div>
      <div>
        <button id="startBtn">Start / Restart</button>
        <button id="muteBtn">Mute</button>
      </div>
    </div>
    <p class="muted" style="margin:8px 0 0;">Controls: ← → to move, ↑ to jump, Z to attack (punch). Mobile: on-screen buttons appear.</p>
  </div>

<script>
/* ------------------
  Mini Fighter — Simple HTML5 Canvas Game
  10 Levels, Enemy scaling, localStorage progress
  Controls: left/right, up (jump), Z (attack)
---------------------*/

const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');

const W = canvas.width, H = canvas.height;

let keys = {};
let scoreEl = document.getElementById('score');
let levelEl = document.getElementById('level');
let livesEl = document.getElementById('lives');

let startBtn = document.getElementById('startBtn');
let muteBtn = document.getElementById('muteBtn');

let soundOn = true;
muteBtn.onclick = () => { soundOn = !soundOn; muteBtn.textContent = soundOn ? 'Mute' : 'Unmute'; };

startBtn.onclick = () => startGame();

document.addEventListener('keydown', (e)=> { keys[e.key.toLowerCase()] = true; });
document.addEventListener('keyup', (e)=> { keys[e.key.toLowerCase()] = false; });

/* Mobile controls (simple) */
if ('ontouchstart' in window) {
  const controlsDiv = document.createElement('div');
  controlsDiv.style.display = 'flex';
  controlsDiv.style.justifyContent = 'center';
  controlsDiv.style.marginTop = '8px';
  controlsDiv.innerHTML = `
    <button id="leftBtn">◀</button>
    <button id="jumpBtn">▲</button>
    <button id="rightBtn">▶</button>
    <button id="attackBtn">Punch</button>
  `;
  document.getElementById('gameWrap').appendChild(controlsDiv);
  document.getElementById('leftBtn').addEventListener('touchstart',()=>keys['arrowleft']=true); document.getElementById('leftBtn').addEventListener('touchend',()=>keys['arrowleft']=false);
  document.getElementById('rightBtn').addEventListener('touchstart',()=>keys['arrowright']=true); document.getElementById('rightBtn').addEventListener('touchend',()=>keys['arrowright']=false);
  document.getElementById('jumpBtn').addEventListener('touchstart',()=>keys['arrowup']=true); document.getElementById('jumpBtn').addEventListener('touchend',()=>keys['arrowup']=false);
  document.getElementById('attackBtn').addEventListener('touchstart',()=>keys['z']=true); document.getElementById('attackBtn').addEventListener('touchend',()=>keys['z']=false);
}

/* Simple sounds using WebAudio (beeps) */
const AudioCtx = window.AudioContext || window.webkitAudioContext;
let audioCtx;
function beep(freq=440, time=0.06, vol=0.12){
  if(!soundOn) return;
  if(!audioCtx) audioCtx = new AudioCtx();
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type = 'square';
  o.frequency.value = freq;
  g.gain.value = vol;
  o.connect(g); g.connect(audioCtx.destination);
  o.start();
  g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + time);
  o.stop(audioCtx.currentTime + time + 0.02);
}

/* Game state */
let player, enemies, bullets;
let score = 0, level = 1, lives = 3;
let gameRunning = false;
const MAX_LEVEL = 10;

/* Entities */
function newPlayer(){
  return {
    x: 80, y: H - 90, w: 40, h: 60, vx:0, vy:0,
    onGround: true, facing: 1, attacking: false, attackTimer: 0
  };
}

function spawnEnemiesForLevel(lv){
  const arr = [];
  const count = Math.min(2 + lv, 8);
  for(let i=0;i<count;i++){
    const speed = 1 + lv*0.2 + Math.random()*0.6;
    const hp = 1 + Math.floor(lv/3);
    arr.push({
      x: 400 + i*70 + Math.random()*100,
      y: H - 80,
      w: 36, h: 56,
      vx: (Math.random() < 0.5 ? -1 : 1) * speed,
      hp: hp,
      maxHp: hp,
      alive: true,
      lastAttack: 0
    });
  }
  return arr;
}

function resetLevel(lv){
  player = newPlayer();
  enemies = spawnEnemiesForLevel(lv);
  bullets = [];
  level = lv;
  updateHUD();
}

function startGame(){
  score = 0;
  level = Number(localStorage.getItem('mf-level')) || 1;
  lives = 3;
  gameRunning = true;
  resetLevel(level);
  loop();
}

/* HUD */
function updateHUD(){
  scoreEl.textContent = score;
  levelEl.textContent = level;
  livesEl.textContent = lives;
}

/* Collision helpers */
function rectHit(a,b){
  return a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y;
}

/* Attack box for player */
function playerAttackBox(){
  const range = 30;
  if(player.facing > 0){
    return { x: player.x + player.w, y: player.y + 10, w: range, h: player.h - 20};
  } else {
    return { x: player.x - range, y: player.y + 10, w: range, h: player.h - 20};
  }
}

/* Game loop */
let lastTime = 0;
function loop(ts){
  if(!gameRunning) return;
  if(!ts) ts = performance.now();
  const dt = Math.min(0.03, (ts - lastTime) / 1000);
  update(dt);
  draw();
  lastTime = ts;
  requestAnimationFrame(loop);
}

function update(dt){
  // player movement
  player.vx = 0;
  if(keys['arrowleft'] || keys['a']) { player.vx = -160; player.facing = -1; }
  if(keys['arrowright'] || keys['d']) { player.vx = 160; player.facing = 1; }
  if((keys['arrowup'] || keys['w'] || keys[' ']) && player.onGround){ player.vy = -420; player.onGround = false; beep(600,0.03,0.08); }

  // attack
  if((keys['z'] || keys['x']) && player.attackTimer <= 0){
    player.attacking = true;
    player.attackTimer = 0.25;
    beep(1200,0.04,0.12);
    // check enemies hit immediately
    const aBox = playerAttackBox();
    enemies.forEach(e=>{
      if(e.alive && rectHit(aBox, e)){
        e.hp -= 1;
        if(e.hp <= 0){ e.alive = false; score += 50; beep(200,0.05,0.14); }
      }
    });
  }
  if(player.attackTimer > 0) { player.attackTimer -= dt; if(player.attackTimer <= 0){ player.attacking = false; player.attackTimer = 0; } }

  // physics
  player.x += player.vx * dt;
  player.vy += 1200 * dt; // gravity
  player.y += player.vy * dt;
  if(player.y + player.h >= H - 20){ player.y = H - 20 - player.h; player.vy = 0; player.onGround = true; }
  // world bounds
  player.x = Math.max(6, Math.min(W - player.w - 6, player.x));

  // enemies AI
  enemies.forEach(e=>{
    if(!e.alive) return;
    // move toward player
    const dir = player.x > e.x ? 1 : -1;
    e.vx = dir * (Math.abs(e.vx) || 1);
    e.x += e.vx * dt * 30;
    // simple attack if close
    if(Date.now() - e.lastAttack > 1000 && Math.abs((e.x + e.w/2) - (player.x + player.w/2)) < 40){
      e.lastAttack = Date.now();
      // damage player
      lives -= 1;
      score = Math.max(0, score - 10);
      beep(140,0.06,0.18);
      if(lives <= 0){ gameOver(); }
      updateHUD();
    }
  });

  // remove dead enemies
  const alive = enemies.filter(e=>e.alive);
  // level complete?
  if(alive.length === 0){
    levelComplete();
  }
}

function draw(){
  // clear
  ctx.clearRect(0,0,W,H);
  // background ground
  ctx.fillStyle = '#0e0e0e'; ctx.fillRect(0, H-20, W, 20);
  // draw player
  ctx.fillStyle = '#3aa';
  ctx.fillRect(player.x, player.y, player.w, player.h);
  // player face marker
  ctx.fillStyle = '#fff';
  if(player.facing > 0) ctx.fillRect(player.x + player.w - 8, player.y + 12, 6, 6);
  else ctx.fillRect(player.x + 2, player.y + 12, 6, 6);

  // attack box when attacking
  if(player.attacking){
    const ab = playerAttackBox();
    ctx.fillStyle = 'rgba(255,200,50,0.35)';
    ctx.fillRect(ab.x, ab.y, ab.w, ab.h);
  }

  // draw enemies
  enemies.forEach(e=>{
    if(!e.alive) return;
    ctx.fillStyle = '#d55';
    ctx.fillRect(e.x, e.y, e.w, e.h);
    // hp bar
    ctx.fillStyle = '#111';
    ctx.fillRect(e.x, e.y-8, e.w, 6);
    ctx.fillStyle = '#0f0';
    ctx.fillRect(e.x, e.y-8, e.w * (e.hp / e.maxHp), 6);
  });

  // HUD overlay
  ctx.fillStyle = 'rgba(0,0,0,0.4)';
  ctx.fillRect(8,8,220,60);
  ctx.fillStyle = '#fff';
  ctx.font = '16px Arial';
  ctx.fillText('Level: ' + level, 16, 30);
  ctx.fillText('Score: ' + score, 16, 52);
}

function levelComplete(){
  // advance level or win
  if(level >= MAX_LEVEL){
    // player wins
    score += 500;
    saveProgress(MAX_LEVEL);
    alert('🔥 Congratulations! You finished all levels! Score: ' + score);
    gameRunning = false; return;
  }
  level += 1;
  score += 100;
  saveProgress(level);
  resetLevel(level);
  beep(800,0.12,0.12);
  updateHUD();
}

function gameOver(){
  saveProgress(1);
  alert('Game Over. Score: ' + score);
  gameRunning = false;
}

/* Save progress */
function saveProgress(lv){
  try { localStorage.setItem('mf-level', lv); localStorage.setItem('mf-score', score); } catch(e){}
}

/* Initialize with saved progress */
(function initFromStorage(){
  const slevel = Number(localStorage.getItem('mf-level')) || 1;
  const sscore = Number(localStorage.getItem('mf-score')) || 0;
  level = Math.min(Math.max(1, slevel), MAX_LEVEL);
  score = sscore;
  resetLevel(level);
  updateHUD();
})();

/* Auto-start small demo if user wants */
</script>
</body>
</html>
