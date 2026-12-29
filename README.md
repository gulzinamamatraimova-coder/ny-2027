<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>2027</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{min-height:100%;background:#0b0a0f;color:#f6f3ee;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;overflow-x:hidden}
.bg{position:fixed;inset:0;pointer-events:none;overflow:hidden}
.word{position:absolute;white-space:nowrap;font-weight:600;letter-spacing:.08em;color:rgba(255,220,210,.12);animation:drift linear infinite}
@keyframes drift{from{transform:translateY(15vh)}to{transform:translateY(-130vh)}}
.wrap{position:relative;z-index:2;min-height:100svh;display:grid;place-items:center;padding:24px}
.card{width:100%;max-width:420px;padding:34px 26px;border-radius:24px;background:rgba(16,14,22,.86);backdrop-filter:blur(12px);border:1px solid rgba(255,255,255,.12);text-align:center;box-shadow:0 24px 70px rgba(0,0,0,.55)}
.names{font-size:12px;letter-spacing:.22em;text-transform:uppercase;color:rgba(246,243,238,.72);margin-bottom:14px}
h1{font-size:32px;font-weight:600;line-height:1.15;margin-bottom:16px}
.line{width:56px;height:1px;background:rgba(255,255,255,.25);margin:0 auto 18px}
p{font-size:17px;line-height:1.6;color:rgba(246,243,238,.92);min-height:3.2em}
.timer{margin-top:18px;font-size:13px;letter-spacing:.08em;color:rgba(255,220,210,.78)}
.chips{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;margin-top:20px}
button{border:1px solid rgba(255,255,255,.18);background:rgba(255,255,255,.06);color:#f6f3ee;padding:8px 13px;border-radius:999px;font-size:13px;cursor:pointer}
button.active{background:rgba(255,220,210,.2);border-color:rgba(255,220,210,.45)}
.copy{margin-top:14px;width:100%;border-radius:14px;padding:11px 14px;font-weight:500}
.status{margin-top:10px;font-size:12px;color:rgba(246,243,238,.6);min-height:16px}
</style>
</head>
<body>
<div class="bg" id="bg"></div>
<main class="wrap">
  <section class="card">
    <div class="names" id="names">Кумира · Гулина</div>
    <h1>С Новым годом</h1>
    <div class="line"></div>
    <p id="wish">Пусть 2027 будет спокойным, тёплым и без багов.</p>
    <div class="timer" id="timer"></div>
    <div class="chips">
      <button type="button" class="active" data-text="Пусть 2027 будет спокойным, тёплым и без багов.">Тёплое</button>
      <button type="button" data-text="Пусть проекты собираются с первого раза, а отдых будет долгим.">Код</button>
      <button type="button" data-text="Больше встреч, смеха и поводов сказать «как же хорошо».">Своим</button>
    </div>
    <button type="button" class="copy" id="copyBtn">Скопировать ссылку</button>
    <div class="status" id="status"></div>
  </section>
</main>
<script>
const words = ["тепла","света","удачи","улыбок","обнимаю","2027"];
const bg = document.getElementById("bg");
for (let i = 0; i < 10; i++) {
  const el = document.createElement("div");
  el.className = "word";
  el.textContent = words[i % words.length];
  el.style.left = ((i % 3) * 32 + 4) + "%";
  el.style.top = (i * 12) + "%";
  el.style.fontSize = (15 + (i % 3) * 5) + "px";
  el.style.animationDuration = (20 + (i % 4) * 5) + "s";
  el.style.animationDelay = -(i * 3) + "s";
  bg.appendChild(el);
}
const to = new URLSearchParams(location.search).get("to");
if (to) document.getElementById("names").textContent = `Кумира · Гулина · для ${to}`;

const wishEl = document.getElementById("wish");
document.querySelectorAll(".chips button").forEach(btn => {
  btn.addEventListener("click", () => {
    document.querySelectorAll(".chips button").forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    wishEl.textContent = btn.dataset.text;
  });
});

const target = new Date(2027, 0, 1, 0, 0, 0).getTime();
const timerEl = document.getElementById("timer");
function tick() {
  const diff = target - Date.now();
  if (diff <= 0) {
    timerEl.textContent = "2027 уже здесь";
    return;
  }
  const d = Math.floor(diff / 86400000);
  const h = Math.floor((diff % 86400000) / 3600000);
  const m = Math.floor((diff % 3600000) / 60000);
  const s = Math.floor((diff % 60000) / 1000);
  timerEl.textContent = `До 2027: ${d}д ${h}ч ${m}м ${s}с`;
}
tick();
setInterval(tick, 1000);

const statusEl = document.getElementById("status");
document.getElementById("copyBtn").addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText(location.href);
    statusEl.textContent = "Ссылка скопирована";
  } catch {
    statusEl.textContent = location.href;
  }
});
</script>
</body>
</html>

