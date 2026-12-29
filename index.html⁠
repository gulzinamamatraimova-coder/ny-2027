<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1">
<title>2027</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{width:100%;height:100%;background:#09060c;overflow:hidden;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;touch-action:manipulation}
canvas{display:block;width:100%;height:100%}
.center{position:fixed;inset:0;display:grid;place-items:center;pointer-events:none;padding:24px}
.box{text-align:center;max-width:250px;padding:18px 16px;border-radius:24px;background:radial-gradient(circle,rgba(255,140,200,.14) 0%,rgba(9,6,12,0) 72%)}
.names{font-size:12px;letter-spacing:.26em;text-transform:uppercase;color:#ffc6e6;text-shadow:0 0 18px rgba(255,105,180,.75);margin-bottom:8px}
.title{font-size:24px;font-weight:600;color:#fff;text-shadow:0 0 24px rgba(255,120,195,.7);margin-bottom:8px}
.wish{font-size:14px;line-height:1.45;color:#ffdff1;text-shadow:0 0 14px rgba(255,105,180,.55);min-height:40px;transition:opacity .4s}
.hint{position:fixed;bottom:18px;left:0;right:0;text-align:center;font-size:12px;letter-spacing:.12em;color:rgba(255,198,230,.55);pointer-events:none}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div class="center">
  <div class="box">
    <div class="names" id="names">Кумира · Гулина</div>
    <div class="title">С Новым годом</div>
    <div class="wish" id="wish">Пусть 2027 будет спокойным, тёплым и без багов.</div>
  </div>
</div>
<div class="hint" id="hint">нажми на экран</div>
<script>
const canvas = document.getElementById("c");
const ctx = canvas.getContext("2d");
const phrases = ["2027","тепла","света","любви","улыбок","чуда","мечты","счастья","рядом","вместе"];
const wishes = [
  "Пусть 2027 будет спокойным, тёплым и без багов.",
  "Пусть каждый день приносит мягкий свет и поводы улыбаться.",
  "Своим — самых тёплых встреч и исполнения мечты."
];

const to = new URLSearchParams(location.search).get("to");
if (to) document.getElementById("names").textContent = `Кумира · Гулина · ${to}`;

let w, h, dpr, items = [], sparks = [], revealed = 0, timer = 0, wishIdx = 0;

function heartPt(t) {
  const x = 16 * Math.pow(Math.sin(t), 3);
  const y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
  return { x, y };
}

function buildHeart() {
  items = [];
  const scale = Math.min(w, h) * 0.024;
  const cx = w * 0.5;
  const cy = h * 0.5;
  const count = 88;
  for (let i = 0; i < count; i++) {
    const t = (i / count) * Math.PI * 2;
    const p = heartPt(t);
    const tx = cx + p.x * scale;
    const ty = cy + p.y * scale;
    const angle = Math.atan2(ty - cy, tx - cx);
    const dist = Math.max(w, h) * 0.72;
    items.push({
      text: phrases[i % phrases.length],
      tx, ty,
      x: cx + Math.cos(angle) * dist,
      y: cy + Math.sin(angle) * dist,
      size: 11 + (i % 3) * 2,
      alpha: 0,
      active: false,
      hue: 325 + (i % 5) * 8
    });
  }
  revealed = 0;
  timer = 0;
}

function resize() {
  dpr = Math.min(window.devicePixelRatio || 1, 2);
  w = window.innerWidth;
  h = window.innerHeight;
  canvas.width = w * dpr;
  canvas.height = h * dpr;
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  buildHeart();
}

function burst(x, y) {
  for (let i = 0; i < 14; i++) {
    const a = (Math.PI * 2 * i) / 14 + Math.random() * 0.3;
    const sp = 1.2 + Math.random() * 2.6;
    sparks.push({ x, y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, life: 1 });
  }
}

window.addEventListener("resize", resize);
canvas.addEventListener("pointerdown", e => {
  burst(e.clientX, e.clientY);
  wishIdx = (wishIdx + 1) % wishes.length;
  const el = document.getElementById("wish");
  el.style.opacity = 0;
  setTimeout(() => { el.textContent = wishes[wishIdx]; el.style.opacity = 1; }, 220);
  if (revealed >= items.length) buildHeart();
});

resize();

function loop() {
  ctx.fillStyle = "rgba(9, 6, 12, 0.24)";
  ctx.fillRect(0, 0, w, h);

  timer++;
  if (revealed < items.length && timer % 3 === 0) {
    items[revealed].active = true;
    revealed++;
  }

  const pulse = revealed >= items.length ? 1 + Math.sin(performance.now() * 0.003) * 0.025 : 1;
  const cx = w * 0.5;
  const cy = h * 0.5;

  for (const it of items) {
    if (!it.active) continue;
    const destX = cx + (it.tx - cx) * pulse;
    const destY = cy + (it.ty - cy) * pulse;
    it.x += (destX - it.x) * 0.075;
    it.y += (destY - it.y) * 0.075;
    it.alpha = Math.min(1, it.alpha + 0.05);

    ctx.save();
    ctx.font = `600 ${it.size}px -apple-system,sans-serif`;
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillStyle = `hsla(${it.hue}, 100%, 78%, ${it.alpha})`;
    ctx.shadowColor = `hsla(${it.hue}, 100%, 65%, ${it.alpha * 0.9})`;
    ctx.shadowBlur = 12;
    ctx.fillText(it.text, it.x, it.y);
    ctx.restore();
  }

  for (let i = sparks.length - 1; i >= 0; i--) {
    const s = sparks[i];
    s.x += s.vx;
    s.y += s.vy;
    s.life -= 0.03;
    if (s.life <= 0) { sparks.splice(i, 1); continue; }
    ctx.beginPath();
    ctx.arc(s.x, s.y, 2.2, 0, Math.PI * 2);
    ctx.fillStyle = `rgba(255, 165, 220, ${s.life})`;
    ctx.fill();
  }

  if (revealed >= items.length) {
    document.getElementById("hint").textContent = "нажми ещё — сменится пожелание";
  }

  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
