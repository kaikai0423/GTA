function doGet() {
  return HtmlService.createHtmlOutputFromFile('Index')
    .setTitle('3D Open World Mini GTA')
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}

<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Open World Mini GTA - Complete Edition</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { overflow: hidden; background: #0f172a; font-family: system-ui, sans-serif; }
    #hud {
      position: fixed;
      top: 16px;
      left: 16px;
      z-index: 10;
      background: rgba(15, 23, 42, 0.85);
      color: #f8fafc;
      padding: 12px 16px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.15);
      font-size: 13px;
      line-height: 1.6;
      pointer-events: none;
    }
    #mode-title { font-size: 20px; font-weight: bold; color: #38bdf8; }
    #status-row { display: flex; gap: 14px; align-items: center; margin-top: 2px; flex-wrap: wrap; }
    #time-display { font-size: 13px; color: #fde047; font-weight: bold; }
    #wanted-display { font-size: 15px; color: #f87171; font-weight: bold; letter-spacing: 2px; }
    #score-display { font-size: 13px; color: #4ade80; font-weight: bold; }
    #weapon-display { font-size: 13px; color: #c084fc; font-weight: bold; margin-top: 2px; }
    #mission-display { font-size: 13px; color: #38bdf8; font-weight: bold; margin-top: 2px; }
    #coords { color: #94a3b8; font-size: 12px; }
    #controls { margin-top: 4px; color: #e2e8f0; }
    #err { color: #f87171; font-size: 12px; margin-top: 6px; white-space: pre-wrap; }
    #action-prompt {
      position: fixed;
      bottom: 44px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10;
      background: rgba(15, 23, 42, 0.9);
      color: #facc15;
      padding: 10px 20px;
      border-radius: 999px;
      border: 1px solid rgba(250, 204, 21, 0.5);
      font-size: 14px;
      font-weight: bold;
      display: none;
      pointer-events: none;
    }
    #banner {
      position: fixed;
      top: 20px;
      right: 190px;
      z-index: 10;
      background: rgba(15, 23, 42, 0.88);
      color: #4ade80;
      padding: 8px 14px;
      border-radius: 8px;
      border: 1px solid rgba(74, 222, 128, 0.4);
      font-size: 13px;
      font-weight: bold;
      opacity: 0;
      transition: opacity 0.25s ease;
      pointer-events: none;
    }
    #minimap {
      position: fixed;
      bottom: 16px;
      right: 16px;
      z-index: 10;
      border: 2px solid rgba(255,255,255,0.3);
      border-radius: 50%;
      background: rgba(15, 23, 42, 0.85);
      box-shadow: 0 8px 24px rgba(0,0,0,0.5);
    }
  </style>
</head>
<body>
  <div id="hud">
    <div id="mode-title">ON FOOT (徒歩)</div>
    <div id="weapon-display">BLASTER: [1] パルスブラスター</div>
    <div id="mission-display">MISSION: チェックポイント 0/3 (残り 60s)</div>
    <div id="status-row">
      <div id="time-display">12:00 [昼]</div>
      <div id="wanted-display">WANTED: ☆☆☆☆☆ (0s)</div>
      <div id="score-display">SCORE: 0</div>
    </div>
    <div id="coords">POS: X 0 / Y 0 / Z 0 (MAP: 2400m × 2400m)</div>
    <div id="controls">操作: [WASD/矢印] 移動 / [Shift] ダッシュ / [Space] ジャンプ / [E/クリック] 射撃 / [1-4/Q] 銃切替 / [F] 乗る / [M] 消音</div>
    <div id="err"></div>
  </div>

  <div id="banner">MISSION CLEAR! +500</div>
  <div id="action-prompt">[F] 乗り物に乗る</div>
  <canvas id="minimap" width="160" height="160"></canvas>

  <script src="https://unpkg.com/three@0.128.0/build/three.min.js"></script>
  <script>
    const errEl = document.getElementById('err');
    function showError(msg) { errEl.textContent += msg + '\n'; }
    window.addEventListener('error', (e) => { showError(`Error: ${e.message}`); });

    class SoundEngine {
      constructor() {
        this.ctx = null;
        this.engineOsc = null;
        this.engineSubOsc = null;
        this.engineGain = null;
        this.sirenOsc = null;
        this.sirenGain = null;
        this.muted = false;
        this.initialized = false;
      }

      init() {
        if (this.initialized) {
          if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume();
          return;
        }
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        this.ctx = new AudioCtx();

        this.engineOsc = this.ctx.createOscillator();
        this.engineOsc.type = 'sawtooth';
        this.engineOsc.frequency.value = 55;

        this.engineSubOsc = this.ctx.createOscillator();
        this.engineSubOsc.type = 'triangle';
        this.engineSubOsc.frequency.value = 28;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.value = 280;

        this.engineGain = this.ctx.createGain();
        this.engineGain.gain.value = 0.0;

        this.engineOsc.connect(filter);
        this.engineSubOsc.connect(filter);
        filter.connect(this.engineGain);
        this.engineGain.connect(this.ctx.destination);

        this.engineOsc.start();
        this.engineSubOsc.start();

        this.sirenOsc = this.ctx.createOscillator();
        this.sirenOsc.type = 'sine';
        this.sirenOsc.frequency.value = 680;
        this.sirenGain = this.ctx.createGain();
        this.sirenGain.gain.value = 0.0;
        this.sirenOsc.connect(this.sirenGain);
        this.sirenGain.connect(this.ctx.destination);
        this.sirenOsc.start();

        this.initialized = true;
      }

      toggleMute() {
        this.muted = !this.muted;
        if (this.muted && this.ctx) {
          if (this.engineGain) this.engineGain.gain.setTargetAtTime(0, this.ctx.currentTime, 0.05);
          if (this.sirenGain) this.sirenGain.gain.setTargetAtTime(0, this.ctx.currentTime, 0.05);
        }
        return this.muted;
      }

      updateEngine(active, speedRatio, isTurbo, isHeli = false) {
        if (!this.initialized || !this.ctx || this.muted) return;
        const now = this.ctx.currentTime;
        if (!active) {
          this.engineOsc.type = 'sawtooth';
          this.engineGain.gain.setTargetAtTime(0, now, 0.08);
          return;
        }
        if (isHeli) {
          const heliFreq = 38 + Math.abs(speedRatio) * 45;
          this.engineOsc.type = 'triangle';
          this.engineOsc.frequency.setTargetAtTime(heliFreq, now, 0.05);
          this.engineSubOsc.frequency.setTargetAtTime(heliFreq * 0.5, now, 0.05);
          this.engineGain.gain.setTargetAtTime(0.065, now, 0.06);
        } else {
          const baseFreq = 48 + Math.abs(speedRatio) * (isTurbo ? 140 : 95);
          this.engineOsc.type = 'sawtooth';
          this.engineOsc.frequency.setTargetAtTime(baseFreq, now, 0.05);
          this.engineSubOsc.frequency.setTargetAtTime(baseFreq * 0.5, now, 0.05);
          const targetVol = 0.035 + Math.abs(speedRatio) * 0.03;
          this.engineGain.gain.setTargetAtTime(targetVol, now, 0.06);
        }
      }

      updateSiren(active, timeSec) {
        if (!this.initialized || !this.ctx || this.muted) return;
        const now = this.ctx.currentTime;
        if (!active) {
          this.sirenGain.gain.setTargetAtTime(0, now, 0.1);
          return;
        }
        const freq = 660 + Math.sin(timeSec * 6.5) * 190;
        this.sirenOsc.frequency.setTargetAtTime(freq, now, 0.04);
        this.sirenGain.gain.setTargetAtTime(0.025, now, 0.08);
      }

      playBlaster(weaponId) {
        if (!this.initialized || !this.ctx || this.muted) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();

        if (weaponId === 'rapid') {
          osc.type = 'square';
          osc.frequency.setValueAtTime(1180, now);
          osc.frequency.exponentialRampToValueAtTime(340, now + 0.08);
          gain.gain.setValueAtTime(0.06, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.085);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.085);
        } else if (weaponId === 'scatter') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(540, now);
          osc.frequency.exponentialRampToValueAtTime(95, now + 0.22);
          gain.gain.setValueAtTime(0.11, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.23);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.23);
        } else if (weaponId === 'wave') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(320, now);
          osc.frequency.exponentialRampToValueAtTime(840, now + 0.18);
          gain.gain.setValueAtTime(0.09, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.2);
        } else {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(920, now);
          osc.frequency.exponentialRampToValueAtTime(180, now + 0.14);
          gain.gain.setValueAtTime(0.09, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(now);
          osc.stop(now + 0.15);
        }
      }

      playCrash(intensity = 1) {
        if (!this.initialized || !this.ctx || this.muted) return;
        const now = this.ctx.currentTime;
        const duration = 0.22;
        const bufferSize = Math.floor(this.ctx.sampleRate * duration);
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
          data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (bufferSize * 0.35));
        }

        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.setValueAtTime(650, now);
        filter.frequency.exponentialRampToValueAtTime(90, now + duration);

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(Math.min(0.35, 0.12 + intensity * 0.2), now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

        noise.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        noise.start(now);
      }

      playActionTone(freq = 520) {
        if (!this.initialized || !this.ctx || this.muted) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(freq, now);
        osc.frequency.exponentialRampToValueAtTime(freq * 1.35, now + 0.09);

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.08, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.1);
      }
    }

    function createWindowTexture(baseHex, litChance = 0.25) {
      const c = document.createElement('canvas');
      c.width = 128;
      c.height = 256;
      const g = c.getContext('2d');

      g.fillStyle = baseHex;
      g.fillRect(0, 0, c.width, c.height);

      const cols = 4;
      const rows = 12;
      const padX = 6;
      const padY = 5;
      const w = (c.width - padX * (cols + 1)) / cols;
      const h = (c.height - padY * (rows + 1)) / rows;

      for (let r = 0; r < rows; r++) {
        for (let col = 0; col < cols; col++) {
          const x = padX + col * (w + padX);
          const y = padY + r * (h + padY);
          const isLit = Math.random() < litChance;
          g.fillStyle = isLit ? '#fef08a' : '#1e293b';
          g.fillRect(x, y, w, h);

          g.fillStyle = 'rgba(255,255,255,0.12)';
          g.fillRect(x, y, w * 0.45, h);
        }
      }

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(1, 2);
      return tex;
    }

    function createRoadTexture() {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 256;
      const g = c.getContext('2d');

      g.fillStyle = '#272c35';
      g.fillRect(0, 0, 256, 256);

      g.fillStyle = 'rgba(255,255,255,0.04)';
      for (let i = 0; i < 600; i++) {
        g.fillRect(Math.random() * 256, Math.random() * 256, 2, 2);
      }

      g.strokeStyle = 'rgba(250, 204, 21, 0.7)';
      g.lineWidth = 4;
      g.setLineDash([22, 22]);
      g.beginPath();
      g.moveTo(128, 0);
      g.lineTo(128, 256);
      g.moveTo(0, 128);
      g.lineTo(256, 128);
      g.stroke();

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(50, 50);
      return tex;
    }

    function startGame() {
      let renderer;
      try {
        renderer = new THREE.WebGLRenderer({ antialias: true });
      } catch (e) {
        showError('WebGL を初期化できませんでした: ' + e.message);
        return;
      }

      const sound = new SoundEngine();

      const MAP_SIZE = 2400;
      const HALF_MAP = MAP_SIZE / 2;
      const BLOCK_STEP = 64;

      const scene = new THREE.Scene();
      const skyColor = new THREE.Color(0x87ceeb);
      scene.background = skyColor.clone();
      scene.fog = new THREE.Fog(0x87ceeb, 110, 340);

      const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 480);
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      document.body.appendChild(renderer.domElement);

      const ambientLight = new THREE.AmbientLight(0xffffff, 0.62);
      scene.add(ambientLight);

      const dirLight = new THREE.DirectionalLight(0xffffff, 0.85);
      dirLight.castShadow = true;
      dirLight.shadow.mapSize.width = 1024;
      dirLight.shadow.mapSize.height = 1024;
      const shadowRange = 90;
      dirLight.shadow.camera.left = -shadowRange;
      dirLight.shadow.camera.right = shadowRange;
      dirLight.shadow.camera.top = shadowRange;
      dirLight.shadow.camera.bottom = -shadowRange;
      dirLight.shadow.camera.near = 10;
      dirLight.shadow.camera.far = 260;
      scene.add(dirLight);
      scene.add(dirLight.target);

      const roadTex = createRoadTexture();
      const ground = new THREE.Mesh(
        new THREE.PlaneGeometry(MAP_SIZE, MAP_SIZE),
        new THREE.MeshStandardMaterial({ map: roadTex, roughness: 0.88 })
      );
      ground.rotation.x = -Math.PI / 2;
      ground.receiveShadow = true;
      scene.add(ground);

      const wallMat = new THREE.MeshStandardMaterial({ color: 0xdc2626 });
      const wallThick = 4;
      const wallHeight = 6;
      [
        [0, wallHeight / 2, -HALF_MAP, MAP_SIZE, wallHeight, wallThick],
        [0, wallHeight / 2, HALF_MAP, MAP_SIZE, wallHeight, wallThick],
        [-HALF_MAP, wallHeight / 2, 0, wallThick, wallHeight, MAP_SIZE],
        [HALF_MAP, wallHeight / 2, 0, wallThick, wallHeight, MAP_SIZE]
      ].forEach(([wx, wy, wz, ww, wh, wd]) => {
        const wall = new THREE.Mesh(new THREE.BoxGeometry(ww, wh, wd), wallMat);
        wall.position.set(wx, wy, wz);
        scene.add(wall);
      });

      const wallMaterials = [
        new THREE.MeshStandardMaterial({ map: createWindowTexture('#64748b', 0.35), roughness: 0.5, metalness: 0.15 }),
        new THREE.MeshStandardMaterial({ map: createWindowTexture('#475569', 0.3), roughness: 0.55, metalness: 0.1 }),
        new THREE.MeshStandardMaterial({ map: createWindowTexture('#3b82f6', 0.4), roughness: 0.35, metalness: 0.25 }),
        new THREE.MeshStandardMaterial({ map: createWindowTexture('#78716c', 0.25), roughness: 0.75 }),
        new THREE.MeshStandardMaterial({ map: createWindowTexture('#94a3b8', 0.32), roughness: 0.5 })
      ];
      const sidewalkMat = new THREE.MeshStandardMaterial({ color: 0x9ca3af, roughness: 0.9 });
      const roofMat = new THREE.MeshStandardMaterial({ color: 0x374151, roughness: 0.85 });
      const grassMat = new THREE.MeshStandardMaterial({ color: 0x15803d, roughness: 0.9 });
      const trunkMat = new THREE.MeshStandardMaterial({ color: 0x713f12, roughness: 0.9 });
      const foliageMat = new THREE.MeshStandardMaterial({ color: 0x16a34a, roughness: 0.8 });

      const chunkMap = new Map();

      function buildCityBlock(gx, gz) {
        const group = new THREE.Group();
        group.position.set(gx, 0, gz);

        const blockColliders = [];
        const distFromCenter = Math.hypot(gx, gz);
        const r = Math.random();

        const sidewalkSize = 44;
        const sidewalkHeight = 0.25;
        const sidewalk = new THREE.Mesh(
          new THREE.BoxGeometry(sidewalkSize, sidewalkHeight, sidewalkSize),
          sidewalkMat
        );
        sidewalk.position.y = sidewalkHeight / 2;
        sidewalk.receiveShadow = true;
        group.add(sidewalk);

        if (r < 0.12) {
          const park = new THREE.Mesh(
            new THREE.BoxGeometry(sidewalkSize - 2, 0.28, sidewalkSize - 2),
            grassMat
          );
          park.position.y = 0.14;
          park.receiveShadow = true;
          group.add(park);

          const treeOffsets = [[-11, -11], [11, -11], [-11, 11], [11, 11], [0, 0]];
          treeOffsets.forEach(([tx, tz]) => {
            const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.35, 0.45, 2.2, 8), trunkMat);
            trunk.position.set(tx, 1.3, tz);
            trunk.castShadow = true;
            group.add(trunk);

            const crown = new THREE.Mesh(new THREE.DodecahedronGeometry(2.1, 0), foliageMat);
            crown.position.set(tx, 3.2, tz);
            crown.castShadow = true;
            group.add(crown);
          });

          return { group, colliders: blockColliders, halfW: sidewalkSize / 2, halfD: sidewalkSize / 2 };
        }

        const mat = wallMaterials[Math.floor(Math.random() * wallMaterials.length)];
        const centerFactor = Math.max(0, 1 - distFromCenter / 950);

        if (r < 0.55) {
          const baseW = 28 + Math.random() * 6;
          const baseD = 28 + Math.random() * 6;
          const baseH = 6 + Math.random() * 4;

          const baseMesh = new THREE.Mesh(new THREE.BoxGeometry(baseW, baseH, baseD), mat);
          baseMesh.position.y = sidewalkHeight + baseH / 2;
          baseMesh.castShadow = true;
          baseMesh.receiveShadow = true;
          group.add(baseMesh);

          const towerW = baseW * (0.58 + Math.random() * 0.15);
          const towerD = baseD * (0.58 + Math.random() * 0.15);
          const towerH = 14 + Math.random() * (26 + centerFactor * 45);
          const offsetX = (Math.random() - 0.5) * 3;
          const offsetZ = (Math.random() - 0.5) * 3;

          const towerMesh = new THREE.Mesh(new THREE.BoxGeometry(towerW, towerH, towerD), mat);
          towerMesh.position.set(offsetX, sidewalkHeight + baseH + towerH / 2, offsetZ);
          towerMesh.castShadow = true;
          towerMesh.receiveShadow = true;
          group.add(towerMesh);

          const penthouse = new THREE.Mesh(new THREE.BoxGeometry(towerW * 0.4, 2.2, towerD * 0.4), roofMat);
          penthouse.position.set(offsetX, sidewalkHeight + baseH + towerH + 1.1, offsetZ);
          group.add(penthouse);

          const totalH = sidewalkHeight + baseH + towerH + 2.2;
          blockColliders.push({ x: gx, z: gz, halfW: baseW / 2, halfD: baseD / 2, height: totalH });
        } else {
          const splitX = Math.random() < 0.5;
          const b1H = 10 + Math.random() * (22 + centerFactor * 30);
          const b2H = 10 + Math.random() * (22 + centerFactor * 30);

          if (splitX) {
            const bw = 15;
            const bd = 32 + Math.random() * 4;
            const m1 = new THREE.Mesh(new THREE.BoxGeometry(bw, b1H, bd), mat);
            m1.position.set(-10.5, sidewalkHeight + b1H / 2, 0);
            m1.castShadow = true;
            m1.receiveShadow = true;
            group.add(m1);

            const m2 = new THREE.Mesh(new THREE.BoxGeometry(bw, b2H, bd), mat);
            m2.position.set(10.5, sidewalkHeight + b2H / 2, 0);
            m2.castShadow = true;
            m2.receiveShadow = true;
            group.add(m2);

            blockColliders.push({ x: gx - 10.5, z: gz, halfW: bw / 2, halfD: bd / 2, height: sidewalkHeight + b1H });
            blockColliders.push({ x: gx + 10.5, z: gz, halfW: bw / 2, halfD: bd / 2, height: sidewalkHeight + b2H });
          } else {
            const bw = 32 + Math.random() * 4;
            const bd = 15;
            const m1 = new THREE.Mesh(new THREE.BoxGeometry(bw, b1H, bd), mat);
            m1.position.set(0, sidewalkHeight + b1H / 2, -10.5);
            m1.castShadow = true;
            m1.receiveShadow = true;
            group.add(m1);

            const m2 = new THREE.Mesh(new THREE.BoxGeometry(bw, b2H, bd), mat);
            m2.position.set(0, sidewalkHeight + b2H / 2, 10.5);
            m2.castShadow = true;
            m2.receiveShadow = true;
            group.add(m2);

            blockColliders.push({ x: gx, z: gz - 10.5, halfW: bw / 2, halfD: bd / 2, height: sidewalkHeight + b1H });
            blockColliders.push({ x: gx, z: gz + 10.5, halfW: bw / 2, halfD: bd / 2, height: sidewalkHeight + b2H });
          }
        }

        return { group, colliders: blockColliders, halfW: sidewalkSize / 2, halfD: sidewalkSize / 2 };
      }

      function getGridKey(gx, gz) {
        return `${Math.round(gx / BLOCK_STEP)},${Math.round(gz / BLOCK_STEP)}`;
      }

      for (let gx = -HALF_MAP + 64; gx <= HALF_MAP - 64; gx += BLOCK_STEP) {
        for (let gz = -HALF_MAP + 64; gz <= HALF_MAP - 64; gz += BLOCK_STEP) {
          if (Math.abs(gx) < 50 && Math.abs(gz) < 50) continue;
          const chunk = buildCityBlock(gx, gz);
          chunk.group.visible = false;
          scene.add(chunk.group);
          chunkMap.set(getGridKey(gx, gz), chunk);
        }
      }

      // 高度を考慮した当たり判定
      function checkCollision(nx, nz, radius, entityY = 0, entityTopY = 2.0) {
        if (Math.abs(nx) > HALF_MAP - 6 || Math.abs(nz) > HALF_MAP - 6) return true;

        const cx = Math.round(nx / BLOCK_STEP);
        const cz = Math.round(nz / BLOCK_STEP);
        for (let dx = -1; dx <= 1; dx++) {
          for (let dz = -1; dz <= 1; dz++) {
            const chunk = chunkMap.get(`${cx + dx},${cz + dz}`);
            if (!chunk) continue;
            for (const c of chunk.colliders) {
              const overlapsY = entityY < (c.height || 100) && entityTopY > 0;
              if (overlapsY && Math.abs(nx - c.x) < c.halfW + radius && Math.abs(nz - c.z) < c.halfD + radius) {
                return true;
              }
            }
          }
        }
        return false;
      }

      const WEAPONS = [
        {
          id: 'pulse',
          label: '[1] パルスブラスター',
          cooldown: 0.24,
          bulletSpeed: 95,
          bulletColor: 0x38bdf8,
          bulletScale: 1.0,
          spreadAngles: [0],
          life: 1.4
        },
        {
          id: 'rapid',
          label: '[2] ラピッドブラスター',
          cooldown: 0.09,
          bulletSpeed: 115,
          bulletColor: 0x4ade80,
          bulletScale: 0.75,
          spreadAngles: [-0.025, 0.025],
          life: 1.15
        },
        {
          id: 'scatter',
          label: '[3] スプレッドブラスター',
          cooldown: 0.45,
          bulletSpeed: 82,
          bulletColor: 0xf472b6,
          bulletScale: 1.2,
          spreadAngles: [-0.16, -0.08, 0, 0.08, 0.16],
          life: 0.95
        },
        {
          id: 'wave',
          label: '[4] ウェーブブラスター',
          cooldown: 0.36,
          bulletSpeed: 76,
          bulletColor: 0xfacc15,
          bulletScale: 1.45,
          spreadAngles: [0],
          life: 1.25
        }
      ];

      // 弾用マテリアルを事前生成して再利用
      const bulletMaterials = {};
      WEAPONS.forEach((w) => {
        bulletMaterials[w.id] = new THREE.MeshBasicMaterial({ color: w.bulletColor });
      });

      const VEHICLE_SPECS = {
        sports: {
          name: 'スポーツカー',
          baseMaxSpeed: 54,
          turboMaxSpeed: 86,
          accel: 39,
          turnSpeed: 2.55,
          radius: 1.8,
          isHeli: false
        },
        sedan: {
          name: 'セダン',
          baseMaxSpeed: 46,
          turboMaxSpeed: 70,
          accel: 32,
          turnSpeed: 2.25,
          radius: 1.85,
          isHeli: false
        },
        buggy: {
          name: 'オフロードバギー',
          baseMaxSpeed: 50,
          turboMaxSpeed: 82,
          accel: 42,
          turnSpeed: 2.8,
          radius: 1.7,
          isHeli: false
        },
        suv: {
          name: 'SUV',
          baseMaxSpeed: 42,
          turboMaxSpeed: 64,
          accel: 30,
          turnSpeed: 2.1,
          radius: 2.0,
          isHeli: false
        },
        truck: {
          name: '大型トラック',
          baseMaxSpeed: 34,
          turboMaxSpeed: 50,
          accel: 22,
          turnSpeed: 1.65,
          radius: 2.4,
          isHeli: false
        },
        police: {
          name: 'パトカー',
          baseMaxSpeed: 51,
          turboMaxSpeed: 82,
          accel: 37,
          turnSpeed: 2.5,
          radius: 1.85,
          isHeli: false
        },
        heli: {
          name: 'ヘリコプター',
          baseMaxSpeed: 48,
          turboMaxSpeed: 78,
          accel: 34,
          turnSpeed: 2.1,
          radius: 2.3,
          isHeli: true
        }
      };

      function createVehicleVisual(type, colorHex, withSpotLight = true) {
        const group = new THREE.Group();
        const wheelGeo = new THREE.CylinderGeometry(0.42, 0.42, 0.36, 16);
        const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111827 });

        let sirenRed = null;
        let sirenBlue = null;
        let mainRotor = null;
        let tailRotor = null;

        if (type === 'heli') {
          const fuselage = new THREE.Mesh(
            new THREE.BoxGeometry(2.1, 1.45, 4.4),
            new THREE.MeshStandardMaterial({ color: colorHex, metalness: 0.4, roughness: 0.3 })
          );
          fuselage.position.set(0, 1.45, 0.3);
          fuselage.castShadow = true;
          group.add(fuselage);

          const cockpit = new THREE.Mesh(
            new THREE.BoxGeometry(1.85, 1.05, 1.6),
            new THREE.MeshStandardMaterial({ color: 0x7dd3fc, roughness: 0.15 })
          );
          cockpit.position.set(0, 1.4, 1.9);
          group.add(cockpit);

          const tailBoom = new THREE.Mesh(
            new THREE.BoxGeometry(0.55, 0.55, 3.6),
            new THREE.MeshStandardMaterial({ color: colorHex, metalness: 0.35, roughness: 0.35 })
          );
          tailBoom.position.set(0, 1.65, -3.2);
          tailBoom.castShadow = true;
          group.add(tailBoom);

          const tailFin = new THREE.Mesh(
            new THREE.BoxGeometry(0.22, 1.35, 0.8),
            new THREE.MeshStandardMaterial({ color: 0x1e293b })
          );
          tailFin.position.set(0, 2.05, -4.8);
          group.add(tailFin);

          const skidMat = new THREE.MeshStandardMaterial({ color: 0x334155 });
          [-1.15, 1.15].forEach((sx) => {
            const runner = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.16, 4.2), skidMat);
            runner.position.set(sx, 0.12, 0.3);
            group.add(runner);

            [-1.1, 1.1].forEach((sz) => {
              const strut = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.65, 0.14), skidMat);
              strut.position.set(sx, 0.45, sz);
              group.add(strut);
            });
          });

          const mast = new THREE.Mesh(
            new THREE.CylinderGeometry(0.14, 0.14, 0.55, 10),
            skidMat
          );
          mast.position.set(0, 2.4, 0.3);
          group.add(mast);

          mainRotor = new THREE.Group();
          mainRotor.position.set(0, 2.68, 0.3);
          const bladeMat = new THREE.MeshStandardMaterial({ color: 0x0f172a });
          const blade1 = new THREE.Mesh(new THREE.BoxGeometry(7.6, 0.06, 0.28), bladeMat);
          const blade2 = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.06, 7.6), bladeMat);
          mainRotor.add(blade1, blade2);
          group.add(mainRotor);

          tailRotor = new THREE.Mesh(new THREE.BoxGeometry(0.08, 1.4, 0.22), bladeMat);
          tailRotor.position.set(0.2, 2.05, -4.95);
          group.add(tailRotor);
        } else if (type === 'truck') {
          const cab = new THREE.Mesh(
            new THREE.BoxGeometry(2.4, 1.8, 1.9),
            new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.4 })
          );
          cab.position.set(0, 1.25, 1.8);
          cab.castShadow = true;
          group.add(cab);

          const cargo = new THREE.Mesh(
            new THREE.BoxGeometry(2.5, 2.2, 4.2),
            new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.6 })
          );
          cargo.position.set(0, 1.45, -1.2);
          cargo.castShadow = true;
          group.add(cargo);

          [
            [-1.25, 0.48, 2.0], [1.25, 0.48, 2.0],
            [-1.25, 0.48, -1.2], [1.25, 0.48, -1.2],
            [-1.25, 0.48, -2.5], [1.25, 0.48, -2.5]
          ].forEach(([wx, wy, wz]) => {
            const w = new THREE.Mesh(wheelGeo, wheelMat);
            w.scale.set(1.15, 1, 1.15);
            w.rotation.z = Math.PI / 2;
            w.position.set(wx, wy, wz);
            group.add(w);
          });
        } else if (type === 'buggy') {
          const chassis = new THREE.Mesh(
            new THREE.BoxGeometry(1.9, 0.55, 3.6),
            new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.45 })
          );
          chassis.position.y = 0.68;
          chassis.castShadow = true;
          group.add(chassis);

          const rollBar = new THREE.Mesh(
            new THREE.BoxGeometry(1.5, 0.65, 1.4),
            new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.5 })
          );
          rollBar.position.set(0, 1.22, -0.2);
          rollBar.castShadow = true;
          group.add(rollBar);

          [
            [-1.12, 0.52, 1.25], [1.12, 0.52, 1.25],
            [-1.15, 0.56, -1.25], [1.15, 0.56, -1.25]
          ].forEach(([wx, wy, wz]) => {
            const w = new THREE.Mesh(wheelGeo, wheelMat);
            w.scale.set(1.3, 1.25, 1.3);
            w.rotation.z = Math.PI / 2;
            w.position.set(wx, wy, wz);
            w.castShadow = true;
            group.add(w);
          });
        } else if (type === 'sedan') {
          const body = new THREE.Mesh(
            new THREE.BoxGeometry(2.15, 0.72, 4.5),
            new THREE.MeshStandardMaterial({ color: colorHex, metalness: 0.25, roughness: 0.4 })
          );
          body.position.y = 0.66;
          body.castShadow = true;
          group.add(body);

          const cabin = new THREE.Mesh(
            new THREE.BoxGeometry(1.75, 0.62, 2.4),
            new THREE.MeshStandardMaterial({ color: 0x93c5fd, roughness: 0.22 })
          );
          cabin.position.set(0, 1.28, -0.15);
          cabin.castShadow = true;
          group.add(cabin);

          [
            [-1.12, 0.42, 1.38], [1.12, 0.42, 1.38],
            [-1.12, 0.42, -1.38], [1.12, 0.42, -1.38]
          ].forEach(([wx, wy, wz]) => {
            const w = new THREE.Mesh(wheelGeo, wheelMat);
            w.rotation.z = Math.PI / 2;
            w.position.set(wx, wy, wz);
            group.add(w);
          });
        } else if (type === 'suv') {
          const body = new THREE.Mesh(
            new THREE.BoxGeometry(2.3, 0.95, 4.7),
            new THREE.MeshStandardMaterial({ color: colorHex, metalness: 0.25, roughness: 0.4 })
          );
          body.position.y = 0.82;
          body.castShadow = true;
          group.add(body);

          const cabin = new THREE.Mesh(
            new THREE.BoxGeometry(2.05, 0.8, 3.1),
            new THREE.MeshStandardMaterial({ color: 0x93c5fd, roughness: 0.2 })
          );
          cabin.position.set(0, 1.62, -0.35);
          cabin.castShadow = true;
          group.add(cabin);

          [
            [-1.2, 0.48, 1.45], [1.2, 0.48, 1.45],
            [-1.2, 0.48, -1.45], [1.2, 0.48, -1.45]
          ].forEach(([wx, wy, wz]) => {
            const w = new THREE.Mesh(wheelGeo, wheelMat);
            w.scale.set(1.15, 1, 1.15);
            w.rotation.z = Math.PI / 2;
            w.position.set(wx, wy, wz);
            group.add(w);
          });
        } else {
          const bodyColor = type === 'police' ? 0x111827 : colorHex;
          const body = new THREE.Mesh(
            new THREE.BoxGeometry(2.2, 0.78, 4.4),
            new THREE.MeshStandardMaterial({ color: bodyColor, metalness: 0.35, roughness: 0.35 })
          );
          body.position.y = 0.7;
          body.castShadow = true;
          group.add(body);

          const cabinColor = type === 'police' ? 0xf8fafc : 0x93c5fd;
          const cabin = new THREE.Mesh(
            new THREE.BoxGeometry(1.8, 0.65, 2.2),
            new THREE.MeshStandardMaterial({ color: cabinColor, roughness: 0.25 })
          );
          cabin.position.set(0, 1.35, -0.2);
          cabin.castShadow = true;
          group.add(cabin);

          if (type === 'sports') {
            const wing = new THREE.Mesh(
              new THREE.BoxGeometry(2.1, 0.12, 0.35),
              new THREE.MeshStandardMaterial({ color: 0x1e293b })
            );
            wing.position.set(0, 1.25, -2.0);
            group.add(wing);
          }

          if (type === 'police') {
            sirenRed = new THREE.Mesh(
              new THREE.BoxGeometry(0.65, 0.22, 0.32),
              new THREE.MeshBasicMaterial({ color: 0xef4444 })
            );
            sirenRed.position.set(-0.38, 1.78, -0.2);
            sirenBlue = new THREE.Mesh(
              new THREE.BoxGeometry(0.65, 0.22, 0.32),
              new THREE.MeshBasicMaterial({ color: 0x3b82f6 })
            );
            sirenBlue.position.set(0.38, 1.78, -0.2);
            group.add(sirenRed, sirenBlue);
          }

          [
            [-1.15, 0.42, 1.35], [1.15, 0.42, 1.35],
            [-1.15, 0.42, -1.35], [1.15, 0.42, -1.35]
          ].forEach(([wx, wy, wz]) => {
            const w = new THREE.Mesh(wheelGeo, wheelMat);
            w.rotation.z = Math.PI / 2;
            w.position.set(wx, wy, wz);
            group.add(w);
          });
        }

        const zFront = type === 'truck' ? 2.76 : (type === 'suv' ? 2.36 : (type === 'buggy' ? 1.82 : (type === 'heli' ? 2.65 : 2.22)));
        const zRear = type === 'truck' ? -3.32 : (type === 'suv' ? -2.36 : (type === 'buggy' ? -1.82 : (type === 'heli' ? -4.8 : -2.22)));
        const yLamp = type === 'heli' ? 1.15 : 0.75;

        const headLightMat = new THREE.MeshBasicMaterial({ color: 0xfef08a });
        const tailLightMat = new THREE.MeshBasicMaterial({ color: 0xef4444 });
        const lampGeo = new THREE.BoxGeometry(0.42, 0.22, 0.12);

        const hlL = new THREE.Mesh(lampGeo, headLightMat);
        hlL.position.set(-0.72, yLamp, zFront);
        const hlR = new THREE.Mesh(lampGeo, headLightMat);
        hlR.position.set(0.72, yLamp, zFront);
        hlL.visible = false;
        hlR.visible = false;
        group.add(hlL, hlR);

        const tlL = new THREE.Mesh(lampGeo, tailLightMat);
        tlL.position.set(-0.65, yLamp, zRear);
        const tlR = new THREE.Mesh(lampGeo, tailLightMat);
        tlR.position.set(0.65, yLamp, zRear);
        tlL.visible = false;
        tlR.visible = false;
        group.add(tlL, tlR);

        let spotLight = null;
        if (withSpotLight) {
          spotLight = new THREE.SpotLight(0xfffbeb, 0, type === 'heli' ? 85 : 55, Math.PI / 4, 0.45, 1.2);
          spotLight.position.set(0, yLamp + 0.3, zFront - 0.2);
          const targetObj = new THREE.Object3D();
          targetObj.position.set(0, type === 'heli' ? -6 : 0.2, zFront + 22);
          group.add(targetObj);
          spotLight.target = targetObj;
          group.add(spotLight);
        }

        return {
          group,
          headlights: [hlL, hlR],
          taillights: [tlL, tlR],
          spotLight,
          sirenRed,
          sirenBlue,
          mainRotor,
          tailRotor
        };
      }

      const allVehicles = [];
      let nextVehicleId = 1;

      function createVehicleEntity({ type, colorHex, x, y = 0, z, angle = 0, isNpc = false }) {
        const spec = VEHICLE_SPECS[type];
        const visual = createVehicleVisual(type, colorHex, !isNpc);
        visual.group.position.set(x, y, z);
        visual.group.rotation.y = angle;
        scene.add(visual.group);

        const v = {
          id: nextVehicleId++,
          type,
          name: spec.name,
          isHeli: spec.isHeli,
          x,
          y,
          z,
          angle,
          speed: 0,
          baseMaxSpeed: spec.baseMaxSpeed,
          turboMaxSpeed: spec.turboMaxSpeed,
          accel: spec.accel,
          reverseAccel: spec.accel * 0.65,
          friction: 15,
          turnSpeed: spec.turnSpeed,
          radius: spec.radius,
          isNpc,
          npcAxis: 'x',
          npcDir: 1,
          npcMaxSpeed: 14,
          stuckTimer: 0,
          crashCooldown: 0,
          visual
        };
        allVehicles.push(v);
        return v;
      }

      createVehicleEntity({ type: 'sports', colorHex: 0xef4444, x: 5.5, z: 2, angle: 0, isNpc: false });
      createVehicleEntity({ type: 'sedan', colorHex: 0xe2e8f0, x: -5.5, z: 3, angle: 0.3, isNpc: false });
      createVehicleEntity({ type: 'buggy', colorHex: 0x22c55e, x: 5.5, z: -7, angle: -0.4, isNpc: false });
      createVehicleEntity({ type: 'suv', colorHex: 0x0284c7, x: -6.5, z: 9, angle: Math.PI / 2, isNpc: false });
      createVehicleEntity({ type: 'truck', colorHex: 0xf59e0b, x: 9.0, z: -14, angle: -Math.PI / 2, isNpc: false });
      createVehicleEntity({ type: 'heli', colorHex: 0xf97316, x: -12.0, z: -8.0, angle: 0.5, isNpc: false });

      const npcTypes = ['sports', 'sedan', 'buggy', 'suv', 'truck'];
      const npcColors = [0xf8fafc, 0x3b82f6, 0x10b981, 0xf59e0b, 0xa855f7, 0xec4899];

      function respawnNpcVehicle(v, nearX, nearZ) {
        for (let attempt = 0; attempt < 25; attempt++) {
          const axis = Math.random() < 0.5 ? 'x' : 'z';
          const dir = Math.random() < 0.5 ? 1 : -1;
          const laneOffset = dir * 6;
          const roadIndex = Math.round(((axis === 'x' ? nearZ : nearX) + (Math.random() - 0.5) * 260) / BLOCK_STEP);
          const clampedRoadIndex = Math.max(-16, Math.min(16, roadIndex));
          const roadCoord = clampedRoadIndex * BLOCK_STEP;
          const alongCoord = (axis === 'x' ? nearX : nearZ) + (Math.random() - 0.5) * 280;

          const nx = axis === 'x' ? alongCoord : roadCoord + laneOffset;
          const nz = axis === 'x' ? roadCoord + laneOffset : alongCoord;

          if (!checkCollision(nx, nz, v.radius + 1.0, 0, 2.5)) {
            v.npcAxis = axis;
            v.npcDir = dir;
            v.x = nx;
            v.y = 0;
            v.z = nz;
            v.npcMaxSpeed = 11 + Math.random() * 10;
            v.speed = v.npcMaxSpeed * dir;
            v.angle = axis === 'x' ? (dir > 0 ? Math.PI / 2 : -Math.PI / 2) : (dir > 0 ? 0 : Math.PI);
            v.stuckTimer = 0;
            v.visual.group.position.set(v.x, v.y, v.z);
            v.visual.group.rotation.y = v.angle;
            return;
          }
        }
      }

      for (let i = 0; i < 26; i++) {
        const t = npcTypes[i % npcTypes.length];
        const c = npcColors[i % npcColors.length];
        const v = createVehicleEntity({ type: t, colorHex: c, x: 0, z: 0, isNpc: true });
        respawnNpcVehicle(v, (Math.random() - 0.5) * 220, (Math.random() - 0.5) * 220);
      }

      const policeCars = [];
      const POLICE_COUNT = 5;

      function spawnPoliceCar(p, nearX, nearZ) {
        for (let attempt = 0; attempt < 25; attempt++) {
          const angleFromPlayer = Math.random() * Math.PI * 2;
          const dist = 75 + Math.random() * 60;
          const rawX = nearX + Math.cos(angleFromPlayer) * dist;
          const rawZ = nearZ + Math.sin(angleFromPlayer) * dist;
          const roadX = Math.round(rawX / BLOCK_STEP) * BLOCK_STEP;
          const roadZ = Math.round(rawZ / BLOCK_STEP) * BLOCK_STEP;

          let tx = rawX;
          let tz = rawZ;
          if (Math.random() < 0.5) {
            tx = Math.max(-HALF_MAP + 20, Math.min(HALF_MAP - 20, rawX));
            tz = Math.max(-HALF_MAP + 20, Math.min(HALF_MAP - 20, roadZ + 6));
          } else {
            tx = Math.max(-HALF_MAP + 20, Math.min(HALF_MAP - 20, roadX + 6));
            tz = Math.max(-HALF_MAP + 20, Math.min(HALF_MAP - 20, rawZ));
          }

          if (!checkCollision(tx, tz, 2.1, 0, 2.5)) {
            p.x = tx;
            p.z = tz;
            p.speed = 16;
            p.angle = Math.atan2(nearX - p.x, nearZ - p.z);
            p.visual.group.position.set(p.x, 0, p.z);
            p.visual.group.rotation.y = p.angle;
            return;
          }
        }
      }

      for (let i = 0; i < POLICE_COUNT; i++) {
        const visual = createVehicleVisual('police', 0x111827, false);
        scene.add(visual.group);
        const p = {
          x: 0,
          z: 0,
          angle: 0,
          speed: 16,
          maxSpeed: 42,
          visual
        };
        spawnPoliceCar(p, 0, 0);
        policeCars.push(p);
      }

      const targetDrones = [];
      const droneGeo = new THREE.OctahedronGeometry(1.1, 0);
      const droneMat = new THREE.MeshStandardMaterial({
        color: 0xf97316,
        emissive: 0x9a3412,
        roughness: 0.3
      });

      function spawnDrone(drone, nearX, nearZ) {
        for (let attempt = 0; attempt < 20; attempt++) {
          const rx = nearX + (Math.random() - 0.5) * 180;
          const rz = nearZ + (Math.random() - 0.5) * 180;
          const ry = 1.6 + Math.random() * 1.4;
          if (!checkCollision(rx, rz, 2.2, ry - 1.0, ry + 1.0)) {
            drone.x = rx;
            drone.z = rz;
            drone.y = ry;
            drone.baseY = drone.y;
            drone.phase = Math.random() * Math.PI * 2;
            drone.mesh.position.set(drone.x, drone.y, drone.z);
            return;
          }
        }
      }

      for (let i = 0; i < 18; i++) {
        const mesh = new THREE.Mesh(droneGeo, droneMat);
        mesh.castShadow = true;
        scene.add(mesh);
        const drone = { x: 0, y: 2, z: 0, baseY: 2, phase: 0, mesh };
        spawnDrone(drone, (Math.random() - 0.5) * 140, (Math.random() - 0.5) * 140);
        targetDrones.push(drone);
      }

      const checkpointRingGeo = new THREE.TorusGeometry(4.6, 0.38, 12, 32);
      const checkpointRingMat = new THREE.MeshBasicMaterial({ color: 0x22d3ee });
      const checkpointMarker = new THREE.Mesh(checkpointRingGeo, checkpointRingMat);
      scene.add(checkpointMarker);

      const missionState = {
        completedInRound: 0,
        targetCount: 3,
        timeLeft: 60,
        cpX: 64,
        cpY: 2.5,
        cpZ: 64
      };

      const bannerEl = document.getElementById('banner');
      let bannerTimer = 0;
      function showBanner(text) {
        bannerEl.textContent = text;
        bannerEl.style.opacity = '1';
        bannerTimer = 2.4;
      }

      function placeNextCheckpoint(originX, originZ) {
        for (let attempt = 0; attempt < 25; attempt++) {
          const ang = Math.random() * Math.PI * 2;
          const dist = 70 + Math.random() * 130;
          const cx = Math.max(-HALF_MAP + 30, Math.min(HALF_MAP - 30, originX + Math.cos(ang) * dist));
          const cz = Math.max(-HALF_MAP + 30, Math.min(HALF_MAP - 30, originZ + Math.sin(ang) * dist));
          const cy = Math.random() < 0.35 ? 10 : 2.5;
          if (!checkCollision(cx, cz, 5.5, cy - 3.5, cy + 3.5)) {
            missionState.cpX = cx;
            missionState.cpZ = cz;
            missionState.cpY = cy;
            checkpointMarker.position.set(cx, missionState.cpY, cz);
            return;
          }
        }
      }

      placeNextCheckpoint(0, 0);

      const projectiles = [];
      const waveEffects = [];
      const bulletGeo = new THREE.SphereGeometry(0.22, 8, 8);
      const waveRingGeo = new THREE.RingGeometry(0.4, 0.75, 24);
      waveRingGeo.rotateX(-Math.PI / 2);

      const playerGroup = new THREE.Group();
      const skinMat = new THREE.MeshStandardMaterial({ color: 0xfdba74, roughness: 0.6 });
      const jacketMat = new THREE.MeshStandardMaterial({ color: 0x2563eb, roughness: 0.5 });
      const pantsMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.7 });

      const torso = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.75, 0.32), jacketMat);
      torso.position.y = 1.15;
      torso.castShadow = true;
      playerGroup.add(torso);

      const head = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.42, 0.42), skinMat);
      head.position.y = 1.78;
      head.castShadow = true;
      playerGroup.add(head);

      const leftLegPivot = new THREE.Group();
      leftLegPivot.position.set(-0.16, 0.78, 0);
      const leftLeg = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.78, 0.24), pantsMat);
      leftLeg.position.y = -0.39;
      leftLegPivot.add(leftLeg);
      playerGroup.add(leftLegPivot);

      const rightLegPivot = new THREE.Group();
      rightLegPivot.position.set(0.16, 0.78, 0);
      const rightLeg = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.78, 0.24), pantsMat);
      rightLeg.position.y = -0.39;
      rightLegPivot.add(rightLeg);
      playerGroup.add(rightLegPivot);

      const leftArmPivot = new THREE.Group();
      leftArmPivot.position.set(-0.42, 1.48, 0);
      const leftArm = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.68, 0.2), jacketMat);
      leftArm.position.y = -0.32;
      leftArmPivot.add(leftArm);
      playerGroup.add(leftArmPivot);

      const rightArmPivot = new THREE.Group();
      rightArmPivot.position.set(0.42, 1.48, 0);
      const rightArm = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.68, 0.2), jacketMat);
      rightArm.position.y = -0.32;
      rightArmPivot.add(rightArm);

      const blasterMat = new THREE.MeshStandardMaterial({
        color: 0x38bdf8,
        emissive: 0x0284c7,
        metalness: 0.7,
        roughness: 0.2
      });
      const blasterMesh = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.18, 0.58), blasterMat);
      blasterMesh.position.set(0, -0.56, 0.24);
      rightArmPivot.add(blasterMesh);
      playerGroup.add(rightArmPivot);

      scene.add(playerGroup);

      const playerState = {
        mode: 'foot',
        currentVehicle: null,
        x: 0,
        y: 0,
        z: 0,
        vy: 0,
        angle: 0,
        walkSpeed: 7.5,
        runSpeed: 13.5,
        walkCycle: 0,
        weaponIndex: 0,
        shootCooldown: 0,
        aimTimer: 0,
        wantedLevel: 0,
        wantedDecayTimer: 0,
        score: 0
      };

      let gameTimeHours = 12.0;

      const keys = {};
      const modeTitleEl = document.getElementById('mode-title');
      const weaponDisplayEl = document.getElementById('weapon-display');
      const missionDisplayEl = document.getElementById('mission-display');
      const timeDisplayEl = document.getElementById('time-display');
      const wantedDisplayEl = document.getElementById('wanted-display');
      const scoreDisplayEl = document.getElementById('score-display');
      const controlsEl = document.getElementById('controls');
      const promptEl = document.getElementById('action-prompt');

      function updateMissionUI() {
        missionDisplayEl.textContent = `MISSION: チェックポイント ${missionState.completedInRound}/${missionState.targetCount} (残り ${Math.max(0, Math.ceil(missionState.timeLeft))}s)`;
      }

      function updateWeaponUI() {
        const w = WEAPONS[playerState.weaponIndex];
        weaponDisplayEl.textContent = `BLASTER: ${w.label}`;
        blasterMat.color.setHex(w.bulletColor);
        blasterMat.emissive.setHex(w.bulletColor).multiplyScalar(0.35);
      }

      function selectWeapon(idx) {
        sound.init();
        playerState.weaponIndex = ((idx % WEAPONS.length) + WEAPONS.length) % WEAPONS.length;
        updateWeaponUI();
        sound.playActionTone(580 + playerState.weaponIndex * 110);
      }

      function updateWantedUI() {
        const stars = '★'.repeat(playerState.wantedLevel) + '☆'.repeat(5 - playerState.wantedLevel);
        const timerSec = playerState.wantedLevel > 0 ? ` (${Math.max(0, Math.ceil(playerState.wantedDecayTimer))}s)` : ' (0s)';
        wantedDisplayEl.textContent = `WANTED: ${stars}${timerSec}`;
        scoreDisplayEl.textContent = `SCORE: ${playerState.score}`;
      }

      function addWanted(amount = 1) {
        playerState.wantedLevel = Math.min(5, playerState.wantedLevel + amount);
        playerState.wantedDecayTimer = 14;
        updateWantedUI();
      }

      function updateControlsText() {
        const muteLabel = sound.muted ? '[M] 音ON' : '[M] 消音';
        if (playerState.mode === 'car') {
          const v = playerState.currentVehicle;
          if (v && v.isHeli) {
            controlsEl.textContent = `操作: [W/S] 前後 / [A/D] 旋回 / [R] 上昇 / [C] 下降 / [Shift] ブースト / [E] 射撃 / [F] 降りる / ${muteLabel}`;
          } else {
            controlsEl.textContent = `操作: [W/↑] アクセル / [S/↓] バック / [A/←][D/→] ハンドル / [Space] ブレーキ / [Shift] ターボ / [E] 射撃 / [1-4/Q] 銃切替 / [F] 降りる / ${muteLabel}`;
          }
        } else {
          controlsEl.textContent = `操作: [WASD/矢印] 移動 / [Shift] ダッシュ / [Space] ジャンプ / [E/クリック] 射撃 / [1-4/Q] 銃切替 / [F] 乗る / ${muteLabel}`;
        }
      }

      function spawnWaveEffect(wx, wy, wz, colorHex) {
        const mat = new THREE.MeshBasicMaterial({
          color: colorHex,
          side: THREE.DoubleSide,
          transparent: true,
          opacity: 0.9
        });
        const ring = new THREE.Mesh(waveRingGeo, mat);
        ring.position.set(wx, wy, wz);
        scene.add(ring);
        waveEffects.push({ mesh: ring, mat, age: 0, maxAge: 0.35 });
      }

      function fireBlaster() {
        if (playerState.shootCooldown > 0) return;
        sound.init();
        const w = WEAPONS[playerState.weaponIndex];
        playerState.shootCooldown = w.cooldown;
        playerState.aimTimer = 0.5;

        const isDriving = playerState.mode === 'car' && playerState.currentVehicle;
        const originX = isDriving ? playerState.currentVehicle.x : playerState.x;
        const originZ = isDriving ? playerState.currentVehicle.z : playerState.z;
        const originY = isDriving ? ((playerState.currentVehicle.y || 0) + 1.2) : (playerState.y + 1.35);
        const baseAngle = isDriving ? playerState.currentVehicle.angle : playerState.angle;

        const bMat = bulletMaterials[w.id];

        for (const spread of w.spreadAngles) {
          const dirAngle = baseAngle + spread;
          const muzzleDist = isDriving ? 2.8 : 0.9;
          const bx = originX + Math.sin(dirAngle) * muzzleDist;
          const bz = originZ + Math.cos(dirAngle) * muzzleDist;

          const mesh = new THREE.Mesh(bulletGeo, bMat);
          mesh.scale.setScalar(w.bulletScale);
          mesh.position.set(bx, originY, bz);
          scene.add(mesh);

          projectiles.push({
            x: bx,
            y: originY,
            z: bz,
            vx: Math.sin(dirAngle) * w.bulletSpeed,
            vz: Math.cos(dirAngle) * w.bulletSpeed,
            life: w.life,
            isWave: w.id === 'wave',
            colorHex: w.bulletColor,
            mesh
          });
        }

        sound.playBlaster(w.id);
      }

      window.addEventListener('pointerdown', (e) => {
        sound.init();
        if (e.button === 0) fireBlaster();
      });

      function findNearestVehicle(px, pz, maxDist = 5.0) {
        let best = null;
        let bestDist = maxDist;
        for (const v of allVehicles) {
          if ((v.y || 0) > 1.5) continue;
          const d = Math.hypot(px - v.x, pz - v.z);
          if (d < bestDist) {
            bestDist = d;
            best = v;
          }
        }
        return best;
      }

      function findSafeExitPosition(v) {
        const candidates = [
          [-Math.cos(v.angle) * 3.0, Math.sin(v.angle) * 3.0],
          [Math.cos(v.angle) * 3.0, -Math.sin(v.angle) * 3.0],
          [-Math.sin(v.angle) * 3.4, -Math.cos(v.angle) * 3.4],
          [Math.sin(v.angle) * 3.4, Math.cos(v.angle) * 3.4]
        ];
        for (const [ox, oz] of candidates) {
          const tx = v.x + ox;
          const tz = v.z + oz;
          if (!checkCollision(tx, tz, 0.55, 0, 1.9)) {
            return { x: tx, z: tz };
          }
        }
        return { x: v.x, z: v.z };
      }

      function toggleVehicle() {
        sound.init();
        if (playerState.mode === 'foot') {
          const target = findNearestVehicle(playerState.x, playerState.z, 5.0);
          if (target) {
            playerState.mode = 'car';
            playerState.currentVehicle = target;
            target.isNpc = false;
            playerGroup.visible = false;
            promptEl.style.display = 'none';
            sound.playActionTone(440);
            updateControlsText();
          }
        } else {
          const v = playerState.currentVehicle;
          if (v.isHeli && (v.y || 0) > 2.5) {
            showBanner('高度を下げてから [F] で降りてください');
            return;
          }
          const exitPos = findSafeExitPosition(v);
          playerState.mode = 'foot';
          playerState.x = exitPos.x;
          playerState.z = exitPos.z;
          playerState.y = 0;
          playerState.vy = 0;
          playerState.angle = v.angle;
          playerState.currentVehicle = null;
          playerGroup.visible = true;
          modeTitleEl.textContent = 'ON FOOT (徒歩)';
          sound.playActionTone(360);
          updateControlsText();
        }
      }

      window.addEventListener('keydown', (e) => {
        sound.init();
        const k = e.key.toLowerCase();
        if (k === 'f' && !keys['f']) toggleVehicle();
        if (k === '1') selectWeapon(0);
        if (k === '2') selectWeapon(1);
        if (k === '3') selectWeapon(2);
        if (k === '4') selectWeapon(3);
        if (k === 'q' && !keys['q']) selectWeapon(playerState.weaponIndex + 1);
        if (k === 'e') fireBlaster();
        if (k === 'm' && !keys['m']) {
          sound.toggleMute();
          updateControlsText();
        }
        keys[k] = true;
      });

      window.addEventListener('keyup', (e) => {
        keys[e.key.toLowerCase()] = false;
      });

      window.addEventListener('blur', () => {
        for (const key in keys) {
          keys[key] = false;
        }
      });

      window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });

      const visibleChunks = new Set();
      function updateVisibleChunks(px, pz) {
        const rangeBlocks = 4;
        const cx = Math.round(px / BLOCK_STEP);
        const cz = Math.round(pz / BLOCK_STEP);
        const nextSet = new Set();

        for (let dx = -rangeBlocks; dx <= rangeBlocks; dx++) {
          for (let dz = -rangeBlocks; dz <= rangeBlocks; dz++) {
            const chunk = chunkMap.get(`${cx + dx},${cz + dz}`);
            if (chunk) {
              chunk.group.visible = true;
              nextSet.add(chunk);
            }
          }
        }
        for (const oldC of visibleChunks) {
          if (!nextSet.has(oldC)) oldC.group.visible = false;
        }
        visibleChunks.clear();
        for (const nc of nextSet) visibleChunks.add(nc);
      }

      function updateDayNight(dt, focusX, focusZ) {
        gameTimeHours = (gameTimeHours + dt * 0.2) % 24;
        const h = Math.floor(gameTimeHours);
        const m = Math.floor((gameTimeHours - h) * 60);
        const hh = String(h).padStart(2, '0');
        const mm = String(m).padStart(2, '0');

        let daylight = 1.0;
        let phaseLabel = '昼';
        if (gameTimeHours >= 5 && gameTimeHours < 7) {
          daylight = (gameTimeHours - 5) / 2;
          phaseLabel = '朝焼け';
        } else if (gameTimeHours >= 7 && gameTimeHours < 17) {
          daylight = 1.0;
          phaseLabel = '昼';
        } else if (gameTimeHours >= 17 && gameTimeHours < 19.5) {
          daylight = 1.0 - (gameTimeHours - 17) / 2.5;
          phaseLabel = '夕方';
        } else {
          daylight = 0.0;
          phaseLabel = '夜';
        }

        const daySky = new THREE.Color(0x87ceeb);
        const sunsetSky = new THREE.Color(0xf97316);
        const nightSky = new THREE.Color(0x090d16);

        let currentSky;
        if (daylight > 0.5) {
          currentSky = sunsetSky.clone().lerp(daySky, (daylight - 0.5) * 2);
        } else {
          currentSky = nightSky.clone().lerp(sunsetSky, daylight * 2);
        }

        scene.background.copy(currentSky);
        scene.fog.color.copy(currentSky);

        ambientLight.intensity = 0.14 + daylight * 0.5;
        dirLight.intensity = 0.08 + daylight * 0.8;

        const sunAngle = ((gameTimeHours - 6) / 24) * Math.PI * 2;
        dirLight.position.set(
          focusX + Math.cos(sunAngle) * 110,
          Math.max(15, Math.sin(sunAngle) * 130),
          focusZ + 50
        );
        dirLight.target.position.set(focusX, 0, focusZ);

        const lightsOn = daylight < 0.45;
        for (const v of allVehicles) {
          const isDriven = v === playerState.currentVehicle;
          v.visual.headlights.forEach((l) => { l.visible = lightsOn; });
          v.visual.taillights.forEach((l) => {
            l.visible = lightsOn || (isDriven && (keys['s'] || keys['arrowdown'] || keys[' ']));
          });
          if (v.visual.spotLight) {
            v.visual.spotLight.intensity = (lightsOn && isDriven) ? 3.2 : 0;
          }
        }
        for (const p of policeCars) {
          p.visual.headlights.forEach((l) => { l.visible = lightsOn || playerState.wantedLevel > 0; });
          p.visual.taillights.forEach((l) => { l.visible = lightsOn || playerState.wantedLevel > 0; });
        }

        timeDisplayEl.textContent = `${hh}:${mm} [${phaseLabel}]`;
      }

      function updateAllVehicles(dt, focusX, focusZ) {
        for (const v of allVehicles) {
          if (v.crashCooldown > 0) v.crashCooldown -= dt;

          if (v.isHeli && v.visual.mainRotor && v.visual.tailRotor) {
            const isActiveHeli = v === playerState.currentVehicle || (v.y || 0) > 0.2;
            const rotorSpeed = isActiveHeli ? 28 : 1.5;
            v.visual.mainRotor.rotation.y += rotorSpeed * dt;
            v.visual.tailRotor.rotation.x += rotorSpeed * 1.4 * dt;
          }

          if (v === playerState.currentVehicle) continue;

          if (!v.isNpc) {
            if (Math.abs(v.speed) > 0.1) {
              v.speed *= Math.pow(0.2, dt);
              const nx = v.x + Math.sin(v.angle) * v.speed * dt;
              const nz = v.z + Math.cos(v.angle) * v.speed * dt;
              if (!checkCollision(nx, nz, v.radius, v.y || 0, (v.y || 0) + 2.4)) {
                v.x = nx;
                v.z = nz;
              } else {
                v.speed = 0;
              }
            }
            if ((v.y || 0) > 0) {
              v.y = Math.max(0, v.y - 12 * dt);
            }
            v.visual.group.position.set(v.x, v.y || 0, v.z);
            v.visual.group.rotation.y = v.angle;
            continue;
          }

          if (Math.hypot(v.x - focusX, v.z - focusZ) > 240) {
            respawnNpcVehicle(v, focusX, focusZ);
            continue;
          }

          let shouldBrake = false;
          const lookAhead = 11;
          const frontX = v.x + Math.sin(v.angle) * lookAhead;
          const frontZ = v.z + Math.cos(v.angle) * lookAhead;

          for (const other of allVehicles) {
            if (other === v) continue;
            if (Math.hypot(frontX - other.x, frontZ - other.z) < 5.8) {
              shouldBrake = true;
              break;
            }
          }
          if (!shouldBrake && Math.hypot(frontX - focusX, frontZ - focusZ) < 6.0) {
            shouldBrake = true;
          }

          const targetSpeed = shouldBrake ? 0 : v.npcMaxSpeed * v.npcDir;
          const currentMag = Math.abs(v.speed);
          const targetMag = Math.abs(targetSpeed);
          const nextMag = currentMag + (targetMag - currentMag) * Math.min(1, dt * 4);
          v.speed = nextMag * v.npcDir;

          const nx = v.x + Math.sin(v.angle) * v.speed * dt;
          const nz = v.z + Math.cos(v.angle) * v.speed * dt;

          if (!checkCollision(nx, nz, v.radius, 0, 2.4)) {
            v.x = nx;
            v.z = nz;
            v.stuckTimer = 0;
          } else {
            v.stuckTimer += dt;
            if (v.stuckTimer > 1.2) {
              respawnNpcVehicle(v, focusX, focusZ);
            } else {
              v.npcDir *= -1;
              v.angle += Math.PI;
              v.speed = v.npcMaxSpeed * v.npcDir * 0.5;
            }
          }

          v.visual.group.position.set(v.x, 0, v.z);
          v.visual.group.rotation.y = v.angle;
        }
      }

      function updatePoliceCars(dt, focusX, focusZ, timeSec) {
        const wanted = playerState.wantedLevel;
        sound.updateSiren(wanted > 0, timeSec);

        const flashRed = Math.sin(timeSec * 16) > 0;

        for (let i = 0; i < policeCars.length; i++) {
          const p = policeCars[i];
          const isChasing = wanted > 0 && i < wanted + 1;

          if (p.visual.sirenRed && p.visual.sirenBlue) {
            p.visual.sirenRed.visible = isChasing ? flashRed : false;
            p.visual.sirenBlue.visible = isChasing ? !flashRed : false;
          }

          const distToPlayer = Math.hypot(p.x - focusX, p.z - focusZ);
          if (distToPlayer > 230) {
            spawnPoliceCar(p, focusX, focusZ);
            continue;
          }

          if (isChasing) {
            const desiredAngle = Math.atan2(focusX - p.x, focusZ - p.z);
            let diff = desiredAngle - p.angle;
            while (diff > Math.PI) diff -= Math.PI * 2;
            while (diff < -Math.PI) diff += Math.PI * 2;

            p.angle += Math.sign(diff) * Math.min(Math.abs(diff), 2.3 * dt);
            const chaseSpeed = 24 + wanted * 4.5;
            p.speed += (chaseSpeed - p.speed) * Math.min(1, dt * 3);

            const nx = p.x + Math.sin(p.angle) * p.speed * dt;
            const nz = p.z + Math.cos(p.angle) * p.speed * dt;

            if (!checkCollision(nx, nz, 1.85, 0, 2.2)) {
              p.x = nx;
              p.z = nz;
            } else {
              p.angle += 0.8 * dt * 10;
              p.speed *= 0.4;
            }
          } else {
            const nx = p.x + Math.sin(p.angle) * 14 * dt;
            const nz = p.z + Math.cos(p.angle) * 14 * dt;
            if (!checkCollision(nx, nz, 1.85, 0, 2.2)) {
              p.x = nx;
              p.z = nz;
            } else {
              p.angle += Math.PI / 2;
            }
          }

          p.visual.group.position.set(p.x, 0, p.z);
          p.visual.group.rotation.y = p.angle;
        }
      }

      function updateProjectilesAndDrones(dt, focusX, focusZ, timeSec) {
        for (const d of targetDrones) {
          if (Math.hypot(d.x - focusX, d.z - focusZ) > 190) {
            spawnDrone(d, focusX, focusZ);
          }
          d.mesh.position.y = d.baseY + Math.sin(timeSec * 3 + d.phase) * 0.35;
          d.mesh.rotation.y += dt * 1.8;
        }

        for (let i = projectiles.length - 1; i >= 0; i--) {
          const b = projectiles[i];
          b.life -= dt;
          b.x += b.vx * dt;
          b.z += b.vz * dt;
          b.mesh.position.set(b.x, b.y, b.z);

          let removeBullet = b.life <= 0 || checkCollision(b.x, b.z, 0.2, b.y - 0.2, b.y + 0.2);

          if (!removeBullet) {
            for (const d of targetDrones) {
              if (Math.hypot(b.x - d.x, b.y - d.mesh.position.y, b.z - d.z) < 1.85) {
                removeBullet = true;
                playerState.score += 100;
                addWanted(1);
                sound.playCrash(0.6);
                if (b.isWave) spawnWaveEffect(d.x, d.mesh.position.y, d.z, b.colorHex);
                spawnDrone(d, focusX, focusZ);
                break;
              }
            }
          }

          if (!removeBullet) {
            for (const p of policeCars) {
              if (Math.hypot(b.x - p.x, b.z - p.z) < 2.2 && b.y < 2.5) {
                removeBullet = true;
                addWanted(2);
                sound.playCrash(0.7);
                if (b.isWave) spawnWaveEffect(p.x, 1.0, p.z, b.colorHex);
                break;
              }
            }
          }

          if (removeBullet) {
            if (b.isWave && b.life > 0) {
              spawnWaveEffect(b.x, b.y, b.z, b.colorHex);
            }
            scene.remove(b.mesh);
            projectiles.splice(i, 1);
          }
        }

        for (let i = waveEffects.length - 1; i >= 0; i--) {
          const w = waveEffects[i];
          w.age += dt;
          const progress = Math.min(1, w.age / w.maxAge);
          const s = 1 + progress * 9;
          w.mesh.scale.set(s, 1, s);
          w.mat.opacity = (1 - progress) * 0.85;
          if (w.age >= w.maxAge) {
            scene.remove(w.mesh);
            w.mat.dispose();
            waveEffects.splice(i, 1);
          }
        }
      }

      function updateMission(dt, focusX, focusY, focusZ, timeSec) {
        if (bannerTimer > 0) {
          bannerTimer -= dt;
          if (bannerTimer <= 0) bannerEl.style.opacity = '0';
        }

        missionState.timeLeft -= dt;
        if (missionState.timeLeft <= 0) {
          missionState.completedInRound = 0;
          missionState.timeLeft = 60;
          showBanner('TIME UP! ミッションリセット');
          placeNextCheckpoint(focusX, focusZ);
        }

        checkpointMarker.rotation.y += dt * 1.4;
        checkpointMarker.position.y = missionState.cpY + Math.sin(timeSec * 2.5) * 0.4;

        const dist3D = Math.hypot(focusX - missionState.cpX, focusY - checkpointMarker.position.y, focusZ - missionState.cpZ);
        if (dist3D < 6.2) {
          missionState.completedInRound += 1;
          playerState.score += 200;
          sound.playActionTone(660);

          if (missionState.completedInRound >= missionState.targetCount) {
            playerState.score += 500;
            missionState.completedInRound = 0;
            missionState.timeLeft = 60;
            showBanner('MISSION CLEAR! +500');
          } else {
            showBanner(`CHECKPOINT ${missionState.completedInRound}/${missionState.targetCount} (+200)`);
          }
          updateWantedUI();
          placeNextCheckpoint(focusX, focusZ);
        }

        updateMissionUI();
      }

      const minimap = document.getElementById('minimap');
      const mctx = minimap.getContext('2d');
      function drawMinimap(focusX, focusZ, focusAngle) {
        const size = minimap.width;
        const r = size / 2;
        const scale = 0.35;

        mctx.clearRect(0, 0, size, size);
        mctx.save();
        mctx.beginPath();
        mctx.arc(r, r, r - 2, 0, Math.PI * 2);
        mctx.clip();

        mctx.fillStyle = '#0f172a';
        mctx.fillRect(0, 0, size, size);

        mctx.translate(r, r);
        mctx.rotate(focusAngle);

        mctx.fillStyle = '#64748b';
        for (const chunk of visibleChunks) {
          for (const c of chunk.colliders) {
            const rx = (c.x - focusX) * scale;
            const rz = (c.z - focusZ) * scale;
            const rw = c.halfW * 2 * scale;
            const rd = c.halfD * 2 * scale;
            mctx.fillRect(-rx - rw / 2, -rz - rd / 2, rw, rd);
          }
        }

        const cpx = (missionState.cpX - focusX) * scale;
        const cpz = (missionState.cpZ - focusZ) * scale;
        const cpDist = Math.hypot(cpx, cpz);
        const maxRadarR = r - 8;
        const drawCpx = cpDist > maxRadarR ? (cpx / cpDist) * maxRadarR : cpx;
        const drawCpz = cpDist > maxRadarR ? (cpz / cpDist) * maxRadarR : cpz;
        mctx.strokeStyle = '#22d3ee';
        mctx.lineWidth = 2;
        mctx.beginPath();
        mctx.arc(-drawCpx, -drawCpz, 5, 0, Math.PI * 2);
        mctx.stroke();

        mctx.fillStyle = '#f97316';
        for (const d of targetDrones) {
          const dx = (d.x - focusX) * scale;
          const dz = (d.z - focusZ) * scale;
          if (Math.hypot(dx, dz) < r) {
            mctx.beginPath();
            mctx.arc(-dx, -dz, 2.5, 0, Math.PI * 2);
            mctx.fill();
          }
        }

        for (const v of allVehicles) {
          if (v === playerState.currentVehicle) continue;
          const vx = (v.x - focusX) * scale;
          const vz = (v.z - focusZ) * scale;
          if (Math.hypot(vx, vz) < r) {
            mctx.fillStyle = v.isHeli ? '#fb923c' : '#e2e8f0';
            mctx.fillRect(-vx - 2.5, -vz - 2.5, 5, 5);
          }
        }

        for (const p of policeCars) {
          const px = (p.x - focusX) * scale;
          const pz = (p.z - focusZ) * scale;
          if (Math.hypot(px, pz) < r) {
            mctx.fillStyle = '#ef4444';
            mctx.fillRect(-px - 3, -pz - 3, 3, 6);
            mctx.fillStyle = '#3b82f6';
            mctx.fillRect(-px, -pz - 3, 3, 6);
          }
        }

        mctx.restore();

        mctx.fillStyle = '#38bdf8';
        mctx.beginPath();
        mctx.moveTo(r, r - 7);
        mctx.lineTo(r - 5, r + 6);
        mctx.lineTo(r + 5, r + 6);
        mctx.closePath();
        mctx.fill();
      }

      const coordsEl = document.getElementById('coords');
      let lastTime = performance.now();

      function animate(now) {
        requestAnimationFrame(animate);
        const dt = Math.min(0.05, (now - lastTime) / 1000);
        const timeSec = now / 1000;
        lastTime = now;

        if (playerState.shootCooldown > 0) playerState.shootCooldown -= dt;
        if (playerState.aimTimer > 0) playerState.aimTimer -= dt;
        if (keys['e']) fireBlaster();

        if (playerState.wantedLevel > 0) {
          playerState.wantedDecayTimer -= dt;
          if (playerState.wantedDecayTimer <= 0) {
            playerState.wantedLevel -= 1;
            playerState.wantedDecayTimer = playerState.wantedLevel > 0 ? 10 : 0;
          }
          updateWantedUI();
        }

        const up = keys['w'] || keys['arrowup'];
        const down = keys['s'] || keys['arrowdown'];
        const left = keys['a'] || keys['arrowleft'];
        const right = keys['d'] || keys['arrowright'];
        const space = keys[' '];
        const shift = keys['shift'];
        const ascend = keys['r'];
        const descend = keys['c'];

        let focusX = playerState.x;
        let focusY = playerState.y;
        let focusZ = playerState.z;
        let focusAngle = playerState.angle;

        if (playerState.mode === 'foot') {
          const moveSpeed = shift ? playerState.runSpeed : playerState.walkSpeed;
          let moveForward = 0;
          if (up) moveForward += 1;
          if (down) moveForward -= 0.7;

          if (left) playerState.angle += 2.8 * dt;
          if (right) playerState.angle -= 2.8 * dt;

          const vx = Math.sin(playerState.angle) * moveForward * moveSpeed;
          const vz = Math.cos(playerState.angle) * moveForward * moveSpeed;

          const nx = playerState.x + vx * dt;
          if (!checkCollision(nx, playerState.z, 0.45, playerState.y, playerState.y + 1.9)) playerState.x = nx;
          const nz = playerState.z + vz * dt;
          if (!checkCollision(playerState.x, nz, 0.45, playerState.y, playerState.y + 1.9)) playerState.z = nz;

          const groundY = 0;
          if (space && playerState.y <= groundY + 0.01) {
            playerState.vy = 7.8;
            sound.playActionTone(300);
          }
          playerState.vy -= 20 * dt;
          playerState.y += playerState.vy * dt;
          if (playerState.y <= groundY) {
            playerState.y = groundY;
            playerState.vy = 0;
          }

          if (Math.abs(moveForward) > 0.01) {
            playerState.walkCycle += dt * (shift ? 14 : 9);
            const swing = Math.sin(playerState.walkCycle) * (shift ? 0.85 : 0.55);
            leftLegPivot.rotation.x = swing;
            rightLegPivot.rotation.x = -swing;
            leftArmPivot.rotation.x = -swing * 0.8;
            rightArmPivot.rotation.x = playerState.aimTimer > 0 ? -Math.PI / 2 : swing * 0.8;
          } else {
            leftLegPivot.rotation.x *= 0.8;
            rightLegPivot.rotation.x *= 0.8;
            leftArmPivot.rotation.x *= 0.8;
            rightArmPivot.rotation.x = playerState.aimTimer > 0 ? -Math.PI / 2 : rightArmPivot.rotation.x * 0.8;
          }

          playerGroup.position.set(playerState.x, playerState.y, playerState.z);
          playerGroup.rotation.y = playerState.angle;

          const nearCar = findNearestVehicle(playerState.x, playerState.z, 5.0);
          if (nearCar) {
            promptEl.textContent = `[F] ${nearCar.name} に乗る`;
            promptEl.style.display = 'block';
          } else {
            promptEl.style.display = 'none';
          }

          sound.updateEngine(false, 0, false, false);

          focusX = playerState.x;
          focusY = playerState.y;
          focusZ = playerState.z;
          focusAngle = playerState.angle;

          const camOffset = new THREE.Vector3(
            -Math.sin(playerState.angle) * 5.2,
            2.6,
            -Math.cos(playerState.angle) * 5.2
          );
          const targetCamPos = new THREE.Vector3(playerState.x, playerState.y, playerState.z).add(camOffset);
          camera.position.lerp(targetCamPos, 0.18);
          camera.lookAt(playerState.x, playerState.y + 1.4, playerState.z);

        } else {
          const v = playerState.currentVehicle;

          if (v.isHeli) {
            const currentMax = shift ? v.turboMaxSpeed : v.baseMaxSpeed;
            const currentAccel = shift ? v.accel * 1.4 : v.accel;

            if (up) v.speed += currentAccel * dt;
            else if (down) v.speed -= v.reverseAccel * dt;
            else {
              if (Math.abs(v.speed) < v.friction * dt) v.speed = 0;
              else v.speed -= Math.sign(v.speed) * v.friction * dt;
            }
            v.speed = Math.max(-v.baseMaxSpeed * 0.45, Math.min(currentMax, v.speed));

            if (left) v.angle += v.turnSpeed * dt;
            if (right) v.angle -= v.turnSpeed * dt;

            let liftVel = 0;
            if (ascend) liftVel += 14;
            if (descend) liftVel -= 14;
            const nextY = Math.max(0, Math.min(85, (v.y || 0) + liftVel * dt));

            const nx = v.x + Math.sin(v.angle) * v.speed * dt;
            const nz = v.z + Math.cos(v.angle) * v.speed * dt;

            const canMoveHoriz = !checkCollision(nx, nz, v.radius, nextY, nextY + 2.6);
            const canMoveVert = !checkCollision(canMoveHoriz ? nx : v.x, canMoveHoriz ? nz : v.z, v.radius, nextY, nextY + 2.6);

            if (canMoveHoriz) {
              v.x = nx;
              v.z = nz;
            } else {
              v.speed *= -0.25;
            }
            if (canMoveVert) {
              v.y = nextY;
            }

            v.visual.group.rotation.x = (v.speed / currentMax) * 0.14;
            v.visual.group.rotation.z = ((left ? 1 : 0) - (right ? 1 : 0)) * 0.12;
            v.visual.group.rotation.y = v.angle;
            v.visual.group.position.set(v.x, v.y || 0, v.z);

            sound.updateEngine(true, v.speed / v.baseMaxSpeed, shift && up, true);
            modeTitleEl.textContent = `${v.name} (ALT ${Math.round(v.y || 0)}m): ${Math.round(Math.abs(v.speed) * 3.2)} km/h`;

            focusX = v.x;
            focusY = v.y || 0;
            focusZ = v.z;
            focusAngle = v.angle;

            const camOffset = new THREE.Vector3(
              -Math.sin(v.angle) * 14,
              6.5,
              -Math.cos(v.angle) * 14
            );
            const targetCamPos = new THREE.Vector3(v.x, v.y || 0, v.z).add(camOffset);
            targetCamPos.y = Math.max(0.8, targetCamPos.y);
            camera.position.lerp(targetCamPos, 0.12);
            camera.lookAt(v.x, (v.y || 0) + 1.8, v.z);
          } else {
            const currentMax = shift ? v.turboMaxSpeed : v.baseMaxSpeed;
            const currentAccel = shift ? v.accel * 1.55 : v.accel;

            if (up) v.speed += currentAccel * dt;
            else if (down) v.speed -= v.reverseAccel * dt;
            else {
              if (Math.abs(v.speed) < v.friction * dt) v.speed = 0;
              else v.speed -= Math.sign(v.speed) * v.friction * dt;
            }

            if (space) v.speed *= Math.pow(0.06, dt);
            v.speed = Math.max(-v.baseMaxSpeed * 0.45, Math.min(currentMax, v.speed));

            const speedFactor = Math.min(1, Math.abs(v.speed) / 6);
            const reverseDir = v.speed >= -0.5 ? 1 : -1;
            if (left) v.angle += v.turnSpeed * speedFactor * reverseDir * dt;
            if (right) v.angle -= v.turnSpeed * speedFactor * reverseDir * dt;

            const nx = v.x + Math.sin(v.angle) * v.speed * dt;
            const nz = v.z + Math.cos(v.angle) * v.speed * dt;

            const impactSpeed = Math.abs(v.speed);
            if (!checkCollision(nx, nz, v.radius, 0, 2.2)) {
              v.x = nx;
              v.z = nz;
            } else {
              v.speed *= -0.25;
              if (impactSpeed > 6 && v.crashCooldown <= 0) {
                sound.playCrash(Math.min(1, impactSpeed / 40));
                v.crashCooldown = 0.25;
              }
            }

            for (const p of policeCars) {
              if (Math.hypot(v.x - p.x, v.z - p.z) < 3.4 && impactSpeed > 10 && v.crashCooldown <= 0) {
                addWanted(1);
                sound.playCrash(0.8);
                v.crashCooldown = 0.5;
              }
            }

            v.visual.group.rotation.x = 0;
            v.visual.group.rotation.z = 0;
            v.visual.group.position.set(v.x, 0, v.z);
            v.visual.group.rotation.y = v.angle;

            sound.updateEngine(true, v.speed / v.baseMaxSpeed, shift && up, false);
            modeTitleEl.textContent = `${v.name}: ${Math.round(Math.abs(v.speed) * 3.2)} km/h${shift && up ? ' [TURBO]' : ''}`;

            focusX = v.x;
            focusY = 0;
            focusZ = v.z;
            focusAngle = v.angle;

            const camDist = v.type === 'truck' ? 14.5 : (shift ? 12.5 : 11);
            const camOffset = new THREE.Vector3(
              -Math.sin(v.angle) * camDist,
              v.type === 'truck' ? 6.5 : 5.5,
              -Math.cos(v.angle) * camDist
            );
            const targetCamPos = new THREE.Vector3(v.x, 0, v.z).add(camOffset);
            camera.position.lerp(targetCamPos, 0.15);
            camera.lookAt(v.x, 1.6, v.z);
          }

          playerState.x = focusX;
          playerState.y = focusY;
          playerState.z = focusZ;
          playerState.angle = focusAngle;
        }

        updateAllVehicles(dt, focusX, focusZ);
        updatePoliceCars(dt, focusX, focusZ, timeSec);
        updateProjectilesAndDrones(dt, focusX, focusZ, timeSec);
        updateMission(dt, focusX, focusY, focusZ, timeSec);
        updateDayNight(dt, focusX, focusZ);
        updateVisibleChunks(focusX, focusZ);

        coordsEl.textContent = `POS: X ${Math.round(focusX)} / Y ${Math.round(focusY)} / Z ${Math.round(focusZ)} (MAP: ${MAP_SIZE}m × ${MAP_SIZE}m)`;

        drawMinimap(focusX, focusZ, focusAngle);
        renderer.render(scene, camera);
      }

      updateWeaponUI();
      updateMissionUI();
      updateWantedUI();
      animate(lastTime);
    }

    if (typeof THREE === 'undefined') {
      showError('Three.js の読み込みに失敗しました。');
    } else {
      startGame();
    }
  </script>
</body>
</html>
