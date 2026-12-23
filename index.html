<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#090b0e" />
  <meta name="description" content="Shreyash Hallale - CSBS engineer at KIT Kolhapur." />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 64 64%22><rect width=%2264%22 height=%2264%22 rx=%2212%22 fill=%22%230d0f12%22/><circle cx=%2232%22 cy=%2232%22 r=%2220%22 fill=%22none%22 stroke=%22%23c9d1d9%22/><circle cx=%2244%22 cy=%2224%22 r=%223%22 fill=%22%23c96442%22/></svg>" />
  <title>Shreyash Hallale - README</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      background: #090b0e;
      color: #f0f6fc;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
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
      color: #6e7681;
      font-size: 14px;
      margin-bottom: 24px;
    }

    .top-bar .user {
      color: #e6edf3;
      font-weight: 600;
    }

    .meta-bar {
      border-bottom: 1px solid #242930;
      color: #8b949e;
      font-size: 13px;
      letter-spacing: 2.5px;
      margin-bottom: 36px;
      padding-bottom: 18px;
      text-transform: uppercase;
    }

    .hero {
      align-items: center;
      border-bottom: 1px solid #242930;
      display: grid;
      gap: 24px;
      grid-template-columns: 1.1fr 0.9fr;
      padding-bottom: 28px;
    }

    .name-block h1 {
      color: #f0f6fc;
      font-family: Georgia, 'Times New Roman', serif;
      font-size: clamp(64px, 9vw, 118px);
      font-weight: 400;
      letter-spacing: -2px;
      line-height: 0.92;
    }

    .name-block h1 .surname {
      display: block;
      font-style: italic;
    }

    .tagline {
      color: #8b949e;
      font-family: Georgia, 'Times New Roman', serif;
      font-size: clamp(22px, 2.6vw, 30px);
      font-style: italic;
      margin-top: 28px;
    }

    .globe-wrapper {
      align-items: center;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    #globeCanvas {
      aspect-ratio: 1;
      cursor: grab;
      max-width: 100%;
      touch-action: none;
      width: min(320px, 72vw);
    }

    #globeCanvas:active { cursor: grabbing; }

    .coords {
      color: #6e7681;
      font-size: 12.5px;
      letter-spacing: 2px;
      margin-top: 10px;
      text-align: center;
    }

    .hint {
      color: #484f58;
      font-size: 11px;
      margin-top: 14px;
      text-align: right;
    }

    @media (max-width: 780px) {
      body { padding: 16px; }
      .card { padding: 24px 20px; }
      .hero {
        grid-template-columns: 1fr;
        text-align: center;
      }
      .tagline { margin-top: 16px; }
      #globeCanvas { width: min(260px, 72vw); }
      .hint { text-align: center; }
    }

    @media (prefers-reduced-motion: reduce) {
      #globeCanvas { cursor: default; }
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

    <main class="hero">
      <div class="name-block">
        <h1>Shreyash <span class="surname">Hallale</span></h1>
        <p class="tagline">I build systems that ship.</p>
      </div>

      <div class="globe-wrapper" aria-label="Interactive 3D globe centered on Kolhapur, India">
        <canvas id="globeCanvas"></canvas>
        <div class="coords">16.70° N &nbsp; 74.24° E &nbsp; KOLHAPUR, INDIA</div>
      </div>
    </main>

    <div class="hint">Drag the globe to spin</div>
  </div>

  <script>
    const canvas = document.getElementById('globeCanvas');
    const ctx = canvas.getContext('2d');

    if (!ctx) {
      canvas.replaceWith(Object.assign(document.createElement('p'), {
        textContent: '3D globe unavailable in this browser.',
      }));
    } else {
      let size = 320;
      let cx = 160;
      let cy = 160;
      let radius = 132;
      let dpr = 1;

      const continents = [
        [[-168,72],[-140,68],[-125,72],[-110,60],[-95,50],[-82,55],[-66,48],[-52,58],[-38,72],[-58,82],[-92,78],[-130,72]],
        [[-82,12],[-73,-4],[-78,-18],[-66,-34],[-58,-52],[-72,-56],[-81,-42],[-70,-24],[-55,-12],[-42,-5],[-48,8],[-60,12],[-72,8]],
        [[-10,36],[4,51],[20,58],[38,70],[66,68],[82,54],[108,72],[142,58],[165,48],[148,36],[126,22],[104,20],[78,8],[54,12],[36,28],[28,42]],
        [[-17,36],[12,38],[30,32],[38,20],[48,10],[42,-12],[34,-30],[20,-35],[10,-28],[14,-10],[0,5],[-15,18]],
        [[112,-12],[132,-10],[153,-28],[146,-42],[128,-38],[112,-28]],
        [[47,-12],[50,-26],[44,-25],[43,-12]],
        [[-180,-66],[-160,-70],[-120,-74],[-80,-72],[-55,-64],[-20,-75],[20,-70],[80,-66],[130,-72],[180,-68]],
      ];

      const dotGrid = [];
      for (let lat = -75; lat <= 75; lat += 5) {
        for (let lon = -180; lon < 180; lon += 7) {
          dotGrid.push([lat, lon]);
        }
      }

      const landDots = [];
      for (let lat = -55; lat <= 75; lat += 3) {
        for (let lon = -180; lon <= 180; lon += 3) {
          if (continents.some((polygon) => pointInPolygon([lon, lat], polygon))) {
            landDots.push([lat, lon]);
          }
        }
      }

      function pointInPolygon(point, polygon) {
        let inside = false;
        for (let i = 0, j = polygon.length - 1; i < polygon.length; j = i++) {
          const xi = polygon[i][0], yi = polygon[i][1];
          const xj = polygon[j][0], yj = polygon[j][1];
          const intersect = ((yi > point[1]) !== (yj > point[1])) &&
            (point[0] < (xj - xi) * (point[1] - yi) / ((yj - yi) || 1e-9) + xi);
          if (intersect) inside = !inside;
        }
        return inside;
      }

      function toCartesian(lat, lon) {
        const phi = lat * Math.PI / 180;
        const theta = lon * Math.PI / 180;
        return {
          x: Math.cos(phi) * Math.cos(theta),
          y: -Math.sin(phi),
          z: Math.cos(phi) * Math.sin(theta),
        };
      }

      let rotY = -(74.24 * Math.PI / 180) + Math.PI / 2;
      let rotX = 0.28;
      let isDragging = false;
      let lastX = 0;
      let lastY = 0;
      let pulseTime = 0;

      function project(p) {
        const cosY = Math.cos(rotY);
        const sinY = Math.sin(rotY);
        const x1 = p.x * cosY - p.z * sinY;
        const z1 = p.x * sinY + p.z * cosY;
        const cosX = Math.cos(rotX);
        const sinX = Math.sin(rotX);
        const y2 = p.y * cosX - z1 * sinX;
        const z2 = p.y * sinX + z1 * cosX;
        return { x: cx + x1 * radius, y: cy + y2 * radius, z: z2 };
      }

      function resize() {
        const rect = canvas.getBoundingClientRect();
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        size = Math.round(rect.width);
        canvas.width = Math.round(size * dpr);
        canvas.height = Math.round(size * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        cx = size / 2;
        cy = size / 2;
        radius = size * 0.412;
      }

      function drawSphereDots(points, dotRadius, color) {
        const projected = points
          .map((point) => ({ point, projected: project(toCartesian(point[0], point[1])) }))
          .filter((item) => item.projected.z > -0.08)
          .sort((a, b) => a.projected.z - b.projected.z);

        for (const item of projected) {
          const depth = (item.projected.z + 1) / 2;
          ctx.beginPath();
          ctx.arc(item.projected.x, item.projected.y, dotRadius + depth * 0.8, 0, Math.PI * 2);
          ctx.fillStyle = color(depth);
          ctx.fill();
        }
      }

      function draw() {
        ctx.clearRect(0, 0, size, size);

        ctx.beginPath();
        ctx.arc(cx, cy, radius, 0, Math.PI * 2);
        ctx.strokeStyle = 'rgba(139, 148, 158, 0.18)';
        ctx.lineWidth = 1.2;
        ctx.stroke();

        const grad = ctx.createRadialGradient(cx - 30, cy - 30, 10, cx, cy, radius);
        grad.addColorStop(0, 'rgba(201, 209, 217, 0.06)');
        grad.addColorStop(1, 'rgba(13, 15, 18, 0)');
        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.arc(cx, cy, radius, 0, Math.PI * 2);
        ctx.fill();

        drawSphereDots(dotGrid, 0.75, (depth) =>
          `rgba(201, 209, 217, ${0.12 + depth * 0.42})`
        );
        drawSphereDots(landDots, 1.05, (depth) =>
          `rgba(201, 209, 217, ${0.24 + depth * 0.7})`
        );

        const pp = project(toCartesian(16.70, 74.24));
        if (pp.z > -0.1) {
          pulseTime += 0.018;
          const pulse = (Math.sin(pulseTime) + 1) / 2;
          const pulseRadius = 7 + pulse * 15;
          const pulseAlpha = (1 - pulse) * 0.7;

          ctx.beginPath();
          ctx.arc(pp.x, pp.y, pulseRadius, 0, Math.PI * 2);
          ctx.strokeStyle = `rgba(201, 100, 66, ${pulseAlpha})`;
          ctx.lineWidth = 1.5;
          ctx.stroke();

          ctx.beginPath();
          ctx.arc(pp.x, pp.y, 3.8, 0, Math.PI * 2);
          ctx.fillStyle = '#c96442';
          ctx.fill();
        }

        if (!isDragging && !window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
          rotY += 0.0045;
        }

        requestAnimationFrame(draw);
      }

      function startDrag(x, y) {
        isDragging = true;
        lastX = x;
        lastY = y;
      }

      function moveDrag(x, y) {
        if (!isDragging) return;
        rotY += (x - lastX) * 0.008;
        rotX = Math.max(-1.2, Math.min(1.2, rotX + (y - lastY) * 0.008));
        lastX = x;
        lastY = y;
      }

      function endDrag() { isDragging = false; }

      canvas.addEventListener('mousedown', (event) => startDrag(event.clientX, event.clientY));
      window.addEventListener('mousemove', (event) => moveDrag(event.clientX, event.clientY));
      window.addEventListener('mouseup', endDrag);

      canvas.addEventListener('touchstart', (event) => {
        const touch = event.touches[0];
        startDrag(touch.clientX, touch.clientY);
      }, { passive: true });
      window.addEventListener('touchmove', (event) => {
        if (!isDragging) return;
        const touch = event.touches[0];
        moveDrag(touch.clientX, touch.clientY);
      }, { passive: true });
      window.addEventListener('touchend', endDrag);

      const resizeObserver = new ResizeObserver(resize);
      resizeObserver.observe(canvas);
      resize();
      draw();
    }
  </script>
</body>
</html>
