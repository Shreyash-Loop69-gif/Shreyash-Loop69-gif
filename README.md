<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shreyash-Loop69-gif / README.md</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Editorial Serif & Monospace Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;1,400;1,500&family=JetBrains+Mono:wght@400;500;600&display=swap"
    rel="stylesheet"
  />
  <style>
    :root {
      --bg-primary: #0d0f12;
      --border-subtle: #242930;
      --text-primary: #f0f6fc;
      --text-secondary: #8b949e;
      --text-muted: #6e7681;
      --accent-terracotta: #c96442;
    }

    * {
      box-sizing: border-box;
    }

    html,
    body {
      margin: 0;
      padding: 0;
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    .font-serif-editorial {
      font-family: 'Cormorant Garamond', Georgia, 'Times New Roman', serif;
    }

    .font-mono-editorial {
      font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    /* Subtle tactile cursor for the interactive 3D globe */
    #globe-canvas {
      cursor: grab;
      touch-action: none;
      display: block;
    }

    #globe-canvas:active {
      cursor: grabbing;
    }
  </style>
</head>
<body class="min-h-screen flex items-center justify-center p-4 sm:p-6 md:p-10 bg-[#0d0f12]">

  <!-- Main README Card Container -->
  <main class="w-full max-w-6xl rounded-md border border-[#242930] bg-[#0d0f12] shadow-2xl overflow-hidden">
    <div class="px-6 sm:px-10 md:px-12 pt-7 sm:pt-9 pb-7 sm:pb-9">

      <!-- Top Bar: Repository Path -->
      <header class="flex items-center justify-between mb-6 sm:mb-7">
        <div class="font-mono-editorial text-sm sm:text-[15px] tracking-tight">
          <span class="text-[#e6edf3] font-semibold">Shreyash-Loop69-gif</span>
          <span class="text-[#6e7681] ml-1.5">/ README.md</span>
        </div>
      </header>

      <!-- Subheader (No 'currently shipping' status) -->
      <div class="pb-4 sm:pb-5 border-b border-[#242930]">
        <p class="font-mono-editorial text-xs sm:text-[13px] md:text-sm uppercase tracking-[0.22em] text-[#8b949e]">
          CSBS ENGINEER <span class="mx-2 text-[#484f58]">/</span> KIT KOLHAPUR
        </p>
      </div>

      <!-- Hero Grid: Display Name (Left) + 3D Rotating Globe (Right) -->
      <section class="grid grid-cols-1 lg:grid-cols-12 items-center gap-8 lg:gap-4 py-8 sm:py-12 md:py-14">

        <!-- Left Column: Serif Display Name & Tagline -->
        <div class="lg:col-span-7 flex flex-col justify-center">
          <h1 class="font-serif-editorial text-[#f0f6fc] font-normal leading-[0.88] tracking-[-0.02em] select-none">
            <span class="block text-[4.75rem] sm:text-[6.5rem] md:text-[7.5rem] lg:text-[8.25rem]">
              Shreyash
            </span>
            <span class="block italic text-[4.75rem] sm:text-[6.5rem] md:text-[7.5rem] lg:text-[8.25rem]">
              Hallale
            </span>
          </h1>

          <p class="font-serif-editorial italic text-[#8b949e] text-2xl sm:text-3xl md:text-[2.1rem] mt-6 sm:mt-8 tracking-[-0.01em]">
            I build systems that ship.
          </p>
        </div>

        <!-- Right Column: Interactive 3D Dotted Wireframe Globe -->
        <div class="lg:col-span-5 flex flex-col items-center justify-center">
          <div id="globe-container" class="relative w-full max-w-[340px] sm:max-w-[380px] aspect-square flex items-center justify-center">
            <canvas id="globe-canvas" class="w-full h-full" aria-label="Interactive rotating 3D dotted globe pinned to Kolhapur, India"></canvas>
          </div>

          <!-- Coordinates Caption -->
          <div class="mt-3 sm:mt-4 text-center">
            <p class="font-mono-editorial text-[11px] sm:text-xs md:text-[13px] tracking-[0.18em] text-[#6e7681]">
              16.70° N &nbsp; 74.24° E &nbsp; KOLHAPUR, INDIA
            </p>
          </div>
        </div>

      </section>

      <!-- Bottom Hairline Divider -->
      <div class="border-t border-[#242930] pt-5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 text-[11px] sm:text-xs font-mono-editorial text-[#6e7681]">
        <span>Drag globe to rotate · Auto-rotation resumes smoothly</span>
        <span class="flex items-center gap-2">
          <span class="inline-block w-2 h-2 rounded-full bg-[#c96442]"></span>
          <span>Kolhapur Pin Active</span>
        </span>
      </div>

    </div>
  </main>

  <script>
    (function () {
      'use strict';

      const canvas = document.getElementById('globe-canvas');
      const container = document.getElementById('globe-container');
      if (!canvas || !container) return;

      const ctx = canvas.getContext('2d');

      // ------------------------------------------------------------------
      // 1. Globe Geometry & State Configuration
      // ------------------------------------------------------------------
      const DEG2RAD = Math.PI / 180;

      // Real geographic coordinates for Kolhapur, India
      const KOLHAPUR = {
        lat: 16.70,
        lon: 74.24
      };

      // Initial rotation oriented so India / Kolhapur faces the viewer
      let rotY = -KOLHAPUR.lon * DEG2RAD + Math.PI * 0.12;
      let rotX = 0.28; // Slight northern tilt for pleasing 3D perspective

      // Smooth velocity & auto-rotation state
      let velX = 0;
      let velY = 0;
      let isDragging = false;
      let lastPointerX = 0;
      let lastPointerY = 0;
      let lastInteractionTime = 0;
      const AUTO_ROTATE_SPEED = 0.0032;
      const IDLE_RESUME_DELAY = 900; // ms before smooth auto-rotation resumes

      // Precomputed 3D dot cloud for latitude/longitude sphere
      const dots = [];
      const latRings = [];
      const lonRings = [];

      /**
       * Converts latitude & longitude (degrees) to unit 3D Cartesian coordinates.
       * Y-axis points North, Z-axis points toward viewer at lon = 0.
       */
      function latLonToVec3(latDeg, lonDeg) {
        const lat = latDeg * DEG2RAD;
        const lon = lonDeg * DEG2RAD;
        const cosLat = Math.cos(lat);
        return {
          x: cosLat * Math.sin(lon),
          y: -Math.sin(lat), // negative because canvas Y points downward
          z: cosLat * Math.cos(lon)
        };
      }

      /**
       * Builds evenly distributed latitude/longitude rings and grid dots.
       */
      function buildGlobeGeometry() {
        dots.length = 0;
        latRings.length = 0;
        lonRings.length = 0;

        // Latitude rings (from -75° to +75° every 15°)
        for (let lat = -75; lat <= 75; lat += 15) {
          const ring = [];
          const count = Math.max(12, Math.round(36 * Math.cos(lat * DEG2RAD)));
          for (let i = 0; i < count; i++) {
            const lon = (i / count) * 360 - 180;
            const p = latLonToVec3(lat, lon);
            dots.push({ x: p.x, y: p.y, z: p.z, size: lat === 0 ? 1.55 : 1.25 });
            ring.push(p);
          }
          latRings.push(ring);
        }

        // Poles
        dots.push({ x: 0, y: -1, z: 0, size: 1.4 });
        dots.push({ x: 0, y: 1, z: 0, size: 1.4 });

        // Longitude meridian rings (every 30° around the globe)
        for (let lon = -180; lon < 180; lon += 30) {
          const ring = [];
          for (let lat = -90; lat <= 90; lat += 6) {
            ring.push(latLonToVec3(lat, lon));
          }
          lonRings.push(ring);
        }
      }

      buildGlobeGeometry();

      // ------------------------------------------------------------------
      // 2. 3D Rotation & Perspective Projection Helpers
      // ------------------------------------------------------------------
      function rotatePoint(p, rx, ry) {
        // Rotate around Y-axis (horizontal spin)
        const cosY = Math.cos(ry);
        const sinY = Math.sin(ry);
        const x1 = p.x * cosY + p.z * sinY;
        const z1 = -p.x * sinY + p.z * cosY;

        // Rotate around X-axis (vertical tilt)
        const cosX = Math.cos(rx);
        const sinX = Math.sin(rx);
        const y2 = p.y * cosX - z1 * sinX;
        const z2 = p.y * sinX + z1 * cosX;

        return { x: x1, y: y2, z: z2 };
      }

      function projectPoint(p3, radius, cx, cy) {
        // Mild perspective camera distance for natural spherical depth
        const perspective = 3.2 / (3.2 - p3.z);
        return {
          x: cx + p3.x * radius * perspective,
          y: cy + p3.y * radius * perspective,
          z: p3.z,
          scale: perspective
        };
      }

      // ------------------------------------------------------------------
      // 3. Responsive Canvas Sizing (HiDPI / Retina sharp)
      // ------------------------------------------------------------------
      let width = 360;
      let height = 360;
      let dpr = 1;

      function resizeCanvas() {
        const rect = container.getBoundingClientRect();
        width = Math.max(220, rect.width);
        height = Math.max(220, rect.height);
        dpr = Math.min(window.devicePixelRatio || 1, 2);

        canvas.width = Math.floor(width * dpr);
        canvas.height = Math.floor(height * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }

      window.addEventListener('resize', resizeCanvas);
      resizeCanvas();

      // ------------------------------------------------------------------
      // 4. Mouse & Touch Drag Interaction
      // ------------------------------------------------------------------
      function getPointerPos(e) {
        if (e.touches && e.touches.length > 0) {
          return { x: e.touches[0].clientX, y: e.touches[0].clientY };
        }
        return { x: e.clientX, y: e.clientY };
      }

      function onPointerDown(e) {
        isDragging = true;
        const pos = getPointerPos(e);
        lastPointerX = pos.x;
        lastPointerY = pos.y;
        velX = 0;
        velY = 0;
        lastInteractionTime = performance.now();
      }

      function onPointerMove(e) {
        if (!isDragging) return;
        const pos = getPointerPos(e);
        const dx = pos.x - lastPointerX;
        const dy = pos.y - lastPointerY;

        const sensitivity = 0.0065;
        velY = dx * sensitivity;
        velX = dy * sensitivity;

        rotY += velY;
        rotX = Math.max(-1.25, Math.min(1.25, rotX + velX));

        lastPointerX = pos.x;
        lastPointerY = pos.y;
        lastInteractionTime = performance.now();
      }

      function onPointerUp() {
        if (!isDragging) return;
        isDragging = false;
        lastInteractionTime = performance.now();
      }

      canvas.addEventListener('mousedown', onPointerDown);
      window.addEventListener('mousemove', onPointerMove);
      window.addEventListener('mouseup', onPointerUp);

      canvas.addEventListener('touchstart', onPointerDown, { passive: true });
      window.addEventListener('touchmove', onPointerMove, { passive: true });
      window.addEventListener('touchend', onPointerUp);
      window.addEventListener('touchcancel', onPointerUp);

      // ------------------------------------------------------------------
      // 5. Render Loop
      // ------------------------------------------------------------------
      const kolhapurVec = latLonToVec3(KOLHAPUR.lat, KOLHAPUR.lon);

      function drawWireframeRing(ring, radius, cx, cy, isClosed) {
        ctx.beginPath();
        let started = false;
        for (let i = 0; i < ring.length; i++) {
          const r = rotatePoint(ring[i], rotX, rotY);
          const proj = projectPoint(r, radius, cx, cy);
          if (!started) {
            ctx.moveTo(proj.x, proj.y);
            started = true;
          } else {
            ctx.lineTo(proj.x, proj.y);
          }
        }
        if (isClosed) ctx.closePath();
        ctx.strokeStyle = 'rgba(139, 148, 158, 0.11)';
        ctx.lineWidth = 0.8;
        ctx.stroke();
      }

      function render(now) {
        ctx.clearRect(0, 0, width, height);

        const cx = width / 2;
        const cy = height / 2;
        const radius = Math.min(width, height) * 0.36;

        // Smooth inertia & auto-rotation transition
        if (!isDragging) {
          rotY += velY;
          rotX = Math.max(-1.25, Math.min(1.25, rotX + velX));

          // Friction damping for drag momentum
          velX *= 0.94;
          velY *= 0.94;

          // Blend back into continuous auto-rotation after brief idle period
          const elapsed = now - lastInteractionTime;
          if (elapsed > IDLE_RESUME_DELAY) {
            const ramp = Math.min(1, (elapsed - IDLE_RESUME_DELAY) / 800);
            rotY += AUTO_ROTATE_SPEED * ramp;
          }
        }

        // Subtle outer ambient halo circle
        ctx.beginPath();
        ctx.arc(cx, cy, radius * 1.12, 0, Math.PI * 2);
        ctx.strokeStyle = 'rgba(36, 41, 48, 0.75)';
        ctx.lineWidth = 1;
        ctx.stroke();

        // Draw subtle latitude & longitude wireframe rings
        for (let i = 0; i < latRings.length; i++) {
          drawWireframeRing(latRings[i], radius, cx, cy, true);
        }
        for (let i = 0; i < lonRings.length; i++) {
          drawWireframeRing(lonRings[i], radius, cx, cy, false);
        }

        // Rotate, project, and depth-sort all dots (back-to-front painter's algorithm)
        const projectedDots = new Array(dots.length);
        for (let i = 0; i < dots.length; i++) {
          const d = dots[i];
          const r = rotatePoint(d, rotX, rotY);
          const p = projectPoint(r, radius, cx, cy);
          projectedDots[i] = {
            x: p.x,
            y: p.y,
            z: p.z,
            size: d.size,
            scale: p.scale
          };
        }
        projectedDots.sort((a, b) => a.z - b.z);

        // Draw spherical dots with depth-based size and opacity fading
        for (let i = 0; i < projectedDots.length; i++) {
          const p = projectedDots[i];
          // Map depth z [-1, 1] -> normalized [0, 1]
          const depth = (p.z + 1) * 0.5;
          const alpha = 0.08 + Math.pow(depth, 1.8) * 0.84;
          const dotRadius = p.size * (0.65 + depth * 0.95) * (p.scale * 0.88);

          ctx.beginPath();
          ctx.arc(p.x, p.y, dotRadius, 0, Math.PI * 2);
          ctx.fillStyle = depth > 0.55
            ? `rgba(240, 246, 252, ${alpha.toFixed(3)})`
            : `rgba(139, 148, 158, ${alpha.toFixed(3)})`;
          ctx.fill();
        }

        // Draw glowing terracotta-orange (#c96442) pulsing marker pin for Kolhapur, India
        const pinR = rotatePoint(kolhapurVec, rotX, rotY);
        const pinP = projectPoint(pinR, radius, cx, cy);
        const pinDepth = (pinR.z + 1) * 0.5; // 0 = far back, 1 = facing viewer
        const pinAlpha = pinR.z > -0.15 ? (0.35 + pinDepth * 0.65) : 0.14;

        const pulse = (now % 2200) / 2200; // 0..1 repeating cycle
        const pulseRadius = 6 + pulse * 18;
        const pulseAlpha = (1 - pulse) * 0.65 * pinAlpha;

        // Expanding pulse ring
        ctx.beginPath();
        ctx.arc(pinP.x, pinP.y, pulseRadius, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(201, 100, 66, ${pulseAlpha.toFixed(3)})`;
        ctx.lineWidth = 1.5;
        ctx.stroke();

        // Secondary crisp halo ring
        ctx.beginPath();
        ctx.arc(pinP.x, pinP.y, 10, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(201, 100, 66, ${(0.45 * pinAlpha).toFixed(3)})`;
        ctx.lineWidth = 1.1;
        ctx.stroke();

        // Core glowing pin dot
        ctx.save();
        ctx.shadowColor = '#c96442';
        ctx.shadowBlur = pinR.z > 0 ? 12 : 4;
        ctx.beginPath();
        ctx.arc(pinP.x, pinP.y, 3.8, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(201, 100, 66, ${Math.min(1, pinAlpha + 0.1).toFixed(3)})`;
        ctx.fill();
        ctx.restore();

        requestAnimationFrame(render);
      }

      // Start animation on window load
      window.onload = function () {
        lastInteractionTime = performance.now() - IDLE_RESUME_DELAY;
        requestAnimationFrame(render);
      };
    })();
  </script>
</body>
</html>

### About

- **Program:** B.Tech in Computer Science and Business Systems (CSBS) at **KIT Kolhapur**
- **Focus:** Python apps, Streamlit interfaces, and Gemini API integrations
- **Featured Build:** [MHT-CET College Predictor](https://mhtcet.streamlit.app) — interactive college & branch guidance for Maharashtra students

### Stack

`Python` · `Streamlit` · `google-genai` · `HTML/CSS` · `Git`
