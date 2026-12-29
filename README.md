<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>С Новым годом</title>
  <style>
    html, body {
      margin: 0;
      height: 100%;
      background: #14050c;
      color: #fff;
      font-family: system-ui, -apple-system, sans-serif;
      overflow: hidden;
    }
    canvas { display: block; width: 100%; height: 100%; }
    .card {
      position: fixed;
      inset: 0;
      display: grid;
      place-items: center;
      text-align: center;
      padding: 24px;
      pointer-events: none;
    }
    .box {
      background: rgba(20, 5, 12, 0.55);
      backdrop-filter: blur(8px);
      padding: 24px 28px;
      border-radius: 20px;
      max-width: 360px;
    }
    h1 { margin: 0 0 8px; font-size: 24px; font-weight: 600; }
    p { margin: 0; opacity: 0.9; line-height: 1.45; }
  </style>
</head>
<body>
  <canvas id="c"></canvas>
  <div class="card">
    <div class="box">
      <h1 id="title">С Новым годом</h1>
      <p id="msg">Пусть 2027 будет спокойным, тёплым и без багов.</p>
    </div>
  </div>
  <script>
    const canvas = document.getElementById('c');
    const ctx = canvas.getContext('2d');
    const words = ['счастья', 'тепла', 'удачи', 'света', 'улыбок', '2027', 'обнимаю'];
    let w, h, items = [];

    function resize() {
      w = canvas.width = innerWidth;
      h = canvas.height = innerHeight;
    }
    addEventListener('resize', resize);
    resize();

    for (let i = 0; i < 45; i++) {
      items.push({
        x: Math.random() * w,
        y: Math.random() * h,
        vx: (Math.random() - 0.5) * 0.6,
        vy: -0.3 - Math.random() * 0.9,
        text: words[i % words.length],
        size: 12 + Math.random() * 14,
        alpha: 0.25 + Math.random() * 0.6
      });
    }

    const params = new URLSearchParams(location.search);
    const name = params.get('to');
    if (name) document.getElementById('title').textContent = `С Новым годом, ${name}`;

    function loop() {
      ctx.fillStyle = 'rgba(20, 5, 12, 0.22)';
      ctx.fillRect(0, 0, w, h);
      for (const it of items) {
        it.x += it.vx;
        it.y += it.vy;
        if (it.y < -30) { it.y = h + 30; it.x = Math.random() * w; }
        ctx.fillStyle = `rgba(255, 120, 160, ${it.alpha})`;
        ctx.font = `${it.size}px system-ui, sans-serif`;
        ctx.fillText(it.text, it.x, it.y);
      }
      requestAnimationFrame(loop);
    }
    loop();
  </script>
</body>
</html>
