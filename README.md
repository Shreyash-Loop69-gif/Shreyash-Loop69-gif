<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shreyash Hallale — README</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;1,400&family=JetBrains+Mono:wght@400;500;600&display=swap"
    rel="stylesheet"
  />
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      background-color: #090b0e;
      color: #f0f6fc;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      font-family: 'JetBrains Mono', monospace;
    }

    .card {
      width: 100%;
      max-width: 1120px;
      background: #0d0f12;
      border: 1.5px solid #242930;
      border-radius: 6px;
      padding: 36px 48px 32px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
    }

    .top-bar {
      font-size: 14px;
      color: #6e7681;
      margin-bottom: 24px;
    }

    .top-bar .user {
      color: #e6edf3;
      font-weight: 600;
    }

    .meta-bar {
      font-size: 13px;
      letter-spacing: 2.5px;
      color: #8b949e;
      text-transform: uppercase;
      padding-bottom: 18px;
      border-bottom: 1px solid #242930;
      margin-bottom: 36px;
    }

    .hero {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      align-items: center;
      gap: 24px;
      padding-bottom: 28px;
      border-bottom: 1px solid #242930;
    }

    .name-block h1 {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-weight: 400;
      font-size: clamp(64px, 9vw, 118px);
      line-height: 0.92;
      letter-spacing: -2px;
      color: #f0f6fc;
    }

    .name-block h1 .surname {
      display: block;
      font-style: italic;
    }

    .tagline {
      margin-top: 28px;
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-size: clamp(22px, 2.6vw, 30px);
      color: #8b949e;
    }

    .globe-wrapper {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    #globeCanvas {
      width: 320px;
      height: 320px;
      max-width: 100%;
      cursor: grab;
      touch-action: none;
    }

    #globeCanvas:active {
      cursor: grabbing;
    }

    .coords {
      margin-top: 10px;
      font-size: 12.5px;
      letter-spacing: 2px;
      color: #6e7681;
      text-align: center;
    }

    .hint {
      margin-top: 14px;
      font-size: 11px;
      color: #484f58;
      text-align: right;
    }

    @media (max-width: 780px) {
      .card {
        padding: 24px 20px;
      }

      .hero {
        grid-template-columns: 1fr;
        text-align: center;
      }

      .tagline {
        margin-top: 16px;
      }

      #globeCanvas {
        width: 260px;
        height: 260px;
      }

      .hint {
        text-align: center;
      }
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="top-bar">
      <span class="user">Shreyash-Loop69-gif</span> / README.md
    </div>

    <div class="meta-bar">
      CSBS ENGINEER &nbsp;/&nbsp; KIT KOLHAPUR
    </div>

    <div class="hero">
      <div class="name-block">
        <h1>
          Shreyash
          <span class="surname">Hallale</span>
        </h1>
        <p class="tagline">I build systems that ship.</p>
      </div>

      <div class="globe-wrapper">
        <canvas id="globeCanvas"></canvas>
        <div class="coords">16.70° N &nbsp; 74.24° E &nbsp; KOLHAPUR, INDIA</div>
      </div>
    </div>

    <div class="hint">Drag the globe to spin</div>
  </div>

  <script>
    const canvas = document.getElementById('globeCanvas');
    const ctx = canvas.getContext('2d');

    const size = 340;
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = size * dpr;
    canvas.height = size * dpr;
    ctx.scale(dpr, dpr);

    const cx = size / 2;
    const cy = size / 2;
    const radius = 132;

    // Generate latitude/longitude dot grid
    const dots = [];
    const latSteps = 14;
    for (let i = 1; i < latSteps; i++) {
      const lat = (i / latSteps) * Math.PI - Math.PI / 2;
      const ringRadius = Math.cos(lat);
      const lonSteps = Math.max(8, Math.round(ringRadius * 32));
      for (let j = 0; j < lonSteps; j++) {
        const lon = (j / lonSteps) * Math.PI * 2;
        dots.push({
          lat,
          lon,
          x: Math.cos(lat) * Math.cos(lon),
          y: Math.sin(lat),
          z: Math.cos(lat) * Math.sin(lon),
        });
      }
    }

    // Kolhapur coordinates (16.70° N, 74.24° E)
    const kolhapurLat = (16.70 * Math.PI) / 180;
    const kolhapurLon = (74.24 * Math.PI) / 180;
    const pin = {
      x: Math.cos(kolhapurLat) * Math.cos(kolhapurLon),
      y: -Math.sin(kolhapurLat),
      z: Math.cos(kolhapurLat) * Math.sin(kolhapurLon),
    };

    let rotY = -kolhapurLon + Math.PI / 2; // Start facing India
    let rotX = 0.28;
    let isDragging = false;
    let lastX = 0;
    let lastY = 0;
    let pulse = 0;

    function project(p) {
      // Rotate around Y axis
      const cosY = Math.cos(rotY);
      const sinY = Math.sin(rotY);
      const x1 = p.x * cosY - p.z * sinY;
      const z1 = p.x * sinY + p.z * cosY;

      // Rotate around X axis
      const cosX = Math.cos(rotX);
      const sinX = Math.sin(rotX);
      const y2 = p.y * cosX - z1 * sinX;
      const z2 = p.y * sinX + z1 * cosX;

      return {
        x: cx + x1 * radius,
        y: cy + y2 * radius,
        z: z2,
      };
    }

    function draw() {
      ctx.clearRect(0, 0, size, size);

      // Outer wireframe ring
      ctx.beginPath();
      ctx.arc(cx, cy, radius, 0, Math.PI * 2);
      ctx.strokeStyle = 'rgba(139, 148, 158, 0.18)';
      ctx.lineWidth = 1.2;
      ctx.stroke();

      // Subtle inner sphere shading
      const grad = ctx.createRadialGradient(cx - 30, cy - 30, 10, cx, cy, radius);
      grad.addColorStop(0, 'rgba(201, 209, 217, 0.06)');
      grad.addColorStop(1, 'rgba(13, 15, 18, 0)');
      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.arc(cx, cy, radius, 0, Math.PI * 2);
      ctx.fill();

      // Project & depth-sort dots
      const projected = dots.map((d) => project(d)).sort((a, b) => a.z - b.z);
      for (const p of projected) {
        const depth = (p.z + 1) / 2; // 0 (back) to 1 (front)
        const alpha = 0.12 + depth * 0.85;
        const r = 1.1 + depth * 1.9;
        ctx.beginPath();
        ctx.arc(p.x, p.y, r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(201, 209, 217, ${alpha.toFixed(2)})`;
        ctx.fill();
      }

      // Draw Kolhapur pin if facing front
      const pp = project(pin);
      if (pp.z > -0.1) {
        pulse = (pulse + 0.03) % 1;
        const pulseRadius = 6 + pulse * 16;
        const pulseAlpha = (1 - pulse) * 0.65;

        ctx.beginPath();
        ctx.arc(pp.x, pp.y, pulseRadius, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(201, 100, 66, ${pulseAlpha.toFixed(2)})`;
        ctx.lineWidth = 1.5;
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(pp.x, pp.y, 8, 0, Math.PI * 2);
        ctx.strokeStyle = 'rgba(201, 100, 66, 0.5)';
        ctx.lineWidth = 1.2;
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(pp.x, pp.y, 3.8, 0, Math.PI * 2);
        ctx.fillStyle = '#c96442';
        ctx.fill();
      }

      if (!isDragging) {
        rotY += 0.0045;
      }

      requestAnimationFrame(draw);
    }

    // Drag to spin (Mouse & Touch)
    function startDrag(x, y) {
      isDragging = true;
      lastX = x;
      lastY = y;
    }

    function moveDrag(x, y) {
      if (!isDragging) return;
      const dx = x - lastX;
      const dy = y - lastY;
      rotY += dx * 0.008;
      rotX = Math.max(-1.2, Math.min(1.2, rotX + dy * 0.008));
      lastX = x;
      lastY = y;
    }

    function endDrag() {
      isDragging = false;
    }

    canvas.addEventListener('mousedown', (e) => startDrag(e.clientX, e.clientY));
    window.addEventListener('mousemove', (e) => moveDrag(e.clientX, e.clientY));
    window.addEventListener('mouseup', endDrag);

    canvas.addEventListener('touchstart', (e) => {
      const t = e.touches[0];
      startDrag(t.clientX, t.clientY);
    });
    window.addEventListener('touchmove', (e) => {
      if (!isDragging) return;
      const t = e.touches[0];
      moveDrag(t.clientX, t.clientY);
    });
    window.addEventListener('touchend', endDrag);

    draw();
  </script>
</body>
</html>
