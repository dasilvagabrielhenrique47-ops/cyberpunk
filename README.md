<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Corredor Cyberpunk // Galeria de Artes</title>
  <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      font-family: 'Courier New', Courier, monospace;
      background: #050816;
    }

    #hud {
      position: fixed;
      bottom: 16px;
      left: 16px;
      z-index: 990;
      color: #00f0ff;
      background: rgba(5, 10, 22, 0.85);
      border-left: 3px solid #ff0055;
      padding: 9px 14px;
      font-size: 0.8rem;
      pointer-events: none;
    }

    /* HOLOGRAMA OVERLAY */
    #holo-overlay {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: rgba(3, 8, 18, 0.94);
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    #holo-overlay.active { display: flex; }

    .holo-box {
      width: 100%;
      max-width: 940px;
      background: rgba(0, 240, 255, 0.08);
      border: 1px solid #00f0ff;
      box-shadow: 0 0 28px rgba(0, 240, 255, 0.25);
      padding: 24px;
      color: #e6ffff;
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 24px;
      background-image: repeating-linear-gradient(
        0deg,
        rgba(0, 240, 255, 0.04) 0px,
        rgba(0, 240, 255, 0.04) 1px,
        transparent 1px,
        transparent 4px
      );
    }

    .holo-box img {
      width: 100%;
      max-height: 55vh;
      object-fit: contain;
      border: 1px solid #00f0ff;
      background: #000;
    }

    .holo-tag {
      color: #ff2a7a;
      font-size: 0.75rem;
      letter-spacing: 2px;
      display: block;
      margin-bottom: 6px;
    }

    #holo-title {
      margin: 0 0 12px 0;
      color: #00f0ff;
      font-size: 1.55rem;
      text-transform: uppercase;
    }

    .holo-meta {
      font-size: 0.85rem;
      color: #88e8ff;
      margin-bottom: 14px;
      line-height: 1.5;
    }

    #holo-desc {
      font-size: 0.92rem;
      line-height: 1.55;
      margin: 0 0 20px 0;
    }

    #close-holo {
      background: rgba(255, 0, 85, 0.15);
      border: 1px solid #ff0055;
      color: #ff0055;
      padding: 9px 18px;
      font-family: inherit;
      font-weight: bold;
      cursor: pointer;
    }

    #close-holo:hover {
      background: #ff0055;
      color: #fff;
    }

    @media (max-width: 720px) {
      .holo-box { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <div id="hud">[W A S D / SETAS] ANDAR | [ARRASTAR MOUSE] OLHAR | [CLIQUE NOS OUTDOORS] HOLOGRAMA</div>

  <div id="holo-overlay">
    <div class="holo-box">
      <img id="holo-img" src="" alt="Obra">
      <div>
        <span class="holo-tag" id="holo-code">OBRA // 01</span>
        <h2 id="holo-title">Título da Obra</h2>
        <div class="holo-meta">
          <div><strong>Autor:</strong> <span id="holo-author">---</span></div>
          <div><strong>Info técnica:</strong> <span id="holo-tech">---</span></div>
        </div>
        <p id="holo-desc">Informações da obra...</p>
        <button id="close-holo">FECHAR [ESC]</button>
      </div>
    </div>
  </div>

  <!-- rayOrigin: mouse permite clicar diretamente nos outdoors com o ponteiro -->
  <a-scene
    fog="type: exponential; color: #090e22; density: 0.022"
    vr-mode-ui="enabled: false"
    loading-screen="dotsColor: #00f0ff; backgroundColor: #050816"
    cursor="rayOrigin: mouse"
    raycaster="objects: .clickable; far: 70"
    renderer="antialias: true; powerPreference: high-performance">

    <!-- Assets pré-carregados e compartilhados na GPU -->
    <a-assets id="scene-assets"></a-assets>

    <a-sky color="#050816"></a-sky>
    <a-light type="ambient" color="#334477" intensity="1.1"></a-light>
    <a-light type="directional" color="#3399ff" intensity="0.6" position="-15 25 12"></a-light>

    <!-- CÂMERA -->
    <a-entity position="0 1.65 14">
      <a-camera wasd-controls="acceleration: 24" look-controls></a-camera>
    </a-entity>

    <!-- CORREDOR CENTRAL: RUA, CALÇADAS E GUIAS NEON -->
    <a-plane position="0 0 -10" rotation="-90 0 0" width="60" height="80" color="#090c15" roughness="0.4" metalness="0.3"></a-plane>
    <a-box position="-8.5 0.15 -10" width="6" height="0.3" depth="80" color="#111622"></a-box>
    <a-box position="8.5 0.15 -10" width="6" height="0.3" depth="80" color="#111622"></a-box>

    <!-- Faixas neon (shader: flat é muito mais leve que emissive) -->
    <a-box position="-5.45 0.16 -10" width="0.1" height="0.32" depth="80" material="color: #00f0ff; shader: flat"></a-box>
    <a-box position="5.45 0.16 -10" width="0.1" height="0.32" depth="80" material="color: #ff0055; shader: flat"></a-box>
    <a-plane position="0 0.02 -10" rotation="-90 0 0" width="0.14" height="80" material="color: #ffbb00; shader: flat"></a-plane>

    <!-- ========================================================= -->
    <!-- OS 3 OUTDOORS PRINCIPAIS (INTERATIVOS COM HOLOGRAMA)      -->
    <!-- ========================================================= -->

    <!-- OUTDOOR 01 -->
    <a-entity position="-5.2 4.3 3" rotation="0 28 0">
      <a-box position="0 0 -0.15" width="4.4" height="2.9" depth="0.22" color="#0c0f18"></a-box>
      <a-box position="0 1.5 0.02" width="4.55" height="0.12" depth="0.12" material="color: #00f0ff; shader: flat"></a-box>
      <a-box position="0 -1.5 0.02" width="4.55" height="0.12" depth="0.12" material="color: #00f0ff; shader: flat"></a-box>
      <a-plane
        id="img-outdoor-1"
        class="clickable obra-item"
        width="4.15"
        height="2.6"
        position="0 0 0.05"
        material="shader: flat"
        data-code="OBRA // 01"
        data-title="Título da Obra 01"
        data-author="Seu Nome"
        data-tech="2026 // Arte Digital"
        data-desc="Informações da primeira obra para você preencher depois.">
      </a-plane>
      <a-text value="[ CLIQUE // HOLOGRAMA 01 ]" position="0 -1.85 0.05" align="center" color="#00f0ff" width="4.8"></a-text>
    </a-entity>

    <!-- OUTDOOR 02 -->
    <a-entity position="5.2 4.6 -5" rotation="0 -28 0">
      <a-box position="0 0 -0.15" width="4.4" height="2.9" depth="0.22" color="#0c0f18"></a-box>
      <a-box position="0 1.5 0.02" width="4.55" height="0.12" depth="0.12" material="color: #ff0055; shader: flat"></a-box>
      <a-box position="0 -1.5 0.02" width="4.55" height="0.12" depth="0.12" material="color: #ff0055; shader: flat"></a-box>
      <a-plane
        id="img-outdoor-2"
        class="clickable obra-item"
        width="4.15"
        height="2.6"
        position="0 0 0.05"
        material="shader: flat"
        data-code="OBRA // 02"
        data-title="Título da Obra 02"
        data-author="Seu Nome"
        data-tech="2026 // Composição Visual"
        data-desc="Informações da segunda obra para você preencher depois.">
      </a-plane>
      <a-text value="[ CLIQUE // HOLOGRAMA 02 ]" position="0 -1.85 0.05" align="center" color="#ff0055" width="4.8"></a-text>
    </a-entity>

    <!-- OUTDOOR 03 -->
    <a-entity position="0 6.8 -14">
      <a-box position="0 0 -0.45" width="18" height="3.2" depth="0.9" color="#0d111b"></a-box>
      <a-box position="0 0 0.08" width="5.4" height="3.4" depth="0.22" color="#080b12"></a-box>
      <a-box position="0 1.75 0.2" width="5.6" height="0.14" depth="0.12" material="color: #ffbb00; shader: flat"></a-box>
      <a-box position="0 -1.75 0.2" width="5.6" height="0.14" depth="0.12" material="color: #ffbb00; shader: flat"></a-box>
      <a-plane
        id="img-outdoor-3"
        class="clickable obra-item"
        width="5.05"
        height="3.1"
        position="0 0 0.22"
        material="shader: flat"
        data-code="OBRA // 03"
        data-title="Título da Obra 03"
        data-author="Seu Nome"
        data-tech="2026 // Obra Destaque"
        data-desc="Informações da terceira obra para você preencher depois.">
      </a-plane>
      <a-text value="[ CLIQUE // HOLOGRAMA 03 ]" position="0 -2.1 0.22" align="center" color="#ffbb00" width="5.5"></a-text>
    </a-entity>

    <!-- BUEIROS COM FUMAÇA LEVE -->
    <a-entity position="-2.2 0.02 6">
      <a-cylinder radius="0.75" height="0.04" color="#181d29"></a-cylinder>
      <a-box position="0 1.4 0" width="1.1" height="2.8" depth="1.1"
             material="color: #88aacc; shader: flat; transparent: true; opacity: 0.14"
             animation="property: position; from: 0 0.4 0; to: 0 3.2 0; dur: 3200; loop: true; easing: linear"></a-box>
    </a-entity>

    <a-entity position="2.4 0.02 -2">
      <a-cylinder radius="0.75" height="0.04" color="#181d29"></a-cylinder>
      <a-box position="0 1.4 0" width="1.1" height="2.8" depth="1.1"
             material="color: #cc66aa; shader: flat; transparent: true; opacity: 0.14"
             animation="property: position; from: 0 0.4 0; to: 0 3.2 0; dur: 3600; loop: true; easing: linear"></a-box>
    </a-entity>

    <!-- CARROS VOADORES -->
    <a-entity animation="property: position; from: -34 14 -22; to: 34 14 -22; dur: 7500; loop: true; easing: linear">
      <a-box width="2.6" height="0.5" depth="1.05" color="#121622"></a-box>
      <a-box position="1.32 0 0" width="0.08" height="0.13" depth="0.9" material="color: #00f0ff; shader: flat"></a-box>
      <a-box position="-1.32 0 0" width="0.08" height="0.13" depth="0.9" material="color: #ff0055; shader: flat"></a-box>
      <a-box position="-3.3 0 0" width="4.0" height="0.05" depth="0.7" material="color: #ff0055; shader: flat; transparent: true; opacity: 0.35"></a-box>
    </a-entity>

    <a-entity animation="property: position; from: 36 18 -26; to: -36 18 -26; dur: 6200; loop: true; easing: linear">
      <a-box width="2.8" height="0.55" depth="1.1" color="#0f131d"></a-box>
      <a-box position="-1.42 0 0" width="0.08" height="0.14" depth="0.95" material="color: #ffbb00; shader: flat"></a-box>
      <a-box position="1.42 0 0" width="0.08" height="0.14" depth="0.95" material="color: #00f0ff; shader: flat"></a-box>
      <a-box position="3.6 0 0" width="4.4" height="0.05" depth="0.75" material="color: #00f0ff; shader: flat; transparent: true; opacity: 0.35"></a-box>
    </a-entity>

    <a-entity id="corridor-props"></a-entity>
  </a-scene>

  <script>
    window.addEventListener('DOMContentLoaded', () => {
      const assets = document.getElementById('scene-assets');
      const props = document.getElementById('corridor-props');

      // Função auxiliar para registrar imagens geradas no <a-assets>
      function registerAsset(id, dataUrl) {
        const img = document.createElement('img');
        img.id = id;
        img.src = dataUrl;
        assets.appendChild(img);
        return dataUrl;
      }

      // Gera os cartões iniciais das 3 obras
      function makeArtCard(title, bg1, bg2, color) {
        const c = document.createElement('canvas');
        c.width = 512;
        c.height = 320;
        const ctx = c.getContext('2d');
        const g = ctx.createLinearGradient(0, 0, 512, 320);
        g.addColorStop(0, bg1);
        g.addColorStop(1, bg2);
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, 512, 320);
        ctx.strokeStyle = color;
        ctx.lineWidth = 4;
        ctx.strokeRect(14, 14, 484, 292);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 28px Courier New';
        ctx.textAlign = 'center';
        ctx.fillText(title, 256, 150);
        ctx.fillStyle = color;
        ctx.font = '15px Courier New';
        ctx.fillText('SUA OBRA AQUI', 256, 185);
        return c.toDataURL('image/jpeg', 0.8);
      }

      // Gera textura leve de janelas para os prédios
      function makeWindows(neon) {
        const c = document.createElement('canvas');
        c.width = 128;
        c.height = 256;
        const ctx = c.getContext('2d');
        ctx.fillStyle = '#080c18';
        ctx.fillRect(0, 0, 128, 256);
        const colors = ['#00f0ff', '#ffbb44', '#ffffff', '#ff2266', neon];
        for (let r = 0; r < 18; r++) {
          for (let col = 0; col < 6; col++) {
            if (Math.random() > 0.55) {
              ctx.fillStyle = colors[Math.floor(Math.random() * colors.length)];
              ctx.globalAlpha = 0.65;
              ctx.fillRect(8 + col * 19, 6 + r * 14, 12, 7);
            }
          }
        }
        return c.toDataURL('image/jpeg', 0.75);
      }

      // Registra as 3 texturas de janela e as 3 obras no <a-assets>
      registerAsset('tex-cyan', makeWindows('#00f0ff'));
      registerAsset('tex-pink', makeWindows('#ff0055'));
      registerAsset('tex-gold', makeWindows('#ffbb00'));

      const obra1Url = registerAsset('art-1', makeArtCard('OBRA 01', '#091a2e', '#1a0626', '#00f0ff'));
      const obra2Url = registerAsset('art-2', makeArtCard('OBRA 02', '#26081b', '#081329', '#ff0055'));
      const obra3Url = registerAsset('art-3', makeArtCard('OBRA 03', '#241806', '#071424', '#ffbb00'));

      // Aplica as texturas nos outdoors usando o ID do asset (#art-1...)
      document.getElementById('img-outdoor-1').setAttribute('material', { src: '#art-1', shader: 'flat' });
      document.getElementById('img-outdoor-1').dataset.imgUrl = obra1Url;

      document.getElementById('img-outdoor-2').setAttribute('material', { src: '#art-2', shader: 'flat' });
      document.getElementById('img-outdoor-2').dataset.imgUrl = obra2Url;

      document.getElementById('img-outdoor-3').setAttribute('material', { src: '#art-3', shader: 'flat' });
      document.getElementById('img-outdoor-3').dataset.imgUrl = obra3Url;

      // Prédios ao redor do corredor (reutilizando apenas os 3 IDs de textura)
      const buildings = [
        { x: -11.5, y: 18, z: 9,   w: 7, h: 36, d: 8, tex: '#tex-cyan', neon: '#00f0ff' },
        { x: -12.0, y: 22, z: -2,  w: 8, h: 44, d: 8, tex: '#tex-pink', neon: '#ff0055' },
        { x: -11.5, y: 20, z: -13, w: 7, h: 40, d: 8, tex: '#tex-gold', neon: '#ffbb00' },
        { x: -12.5, y: 25, z: -24, w: 8, h: 50, d: 9, tex: '#tex-cyan', neon: '#00f0ff' },

        { x: 11.5,  y: 19, z: 8,   w: 7, h: 38, d: 8, tex: '#tex-pink', neon: '#ff0055' },
        { x: 12.0,  y: 23, z: -3,  w: 8, h: 46, d: 8, tex: '#tex-cyan', neon: '#00f0ff' },
        { x: 11.5,  y: 21, z: -14, w: 7, h: 42, d: 8, tex: '#tex-gold', neon: '#ffbb00' },
        { x: 12.5,  y: 26, z: -25, w: 8, h: 52, d: 9, tex: '#tex-pink', neon: '#ff0055' },

        { x: -7,    y: 24, z: -30, w: 9, h: 48, d: 8, tex: '#tex-cyan', neon: '#00f0ff' },
        { x: 7,     y: 25, z: -30, w: 9, h: 50, d: 8, tex: '#tex-pink', neon: '#ff0055' },
        { x: 0,     y: 22, z: -34, w: 11, h: 44, d: 7, tex: '#tex-gold', neon: '#ffbb00' }
      ];

      buildings.forEach(b => {
        const g = document.createElement('a-entity');
        g.setAttribute('position', `${b.x} ${b.y} ${b.z}`);

        const box = document.createElement('a-box');
        box.setAttribute('width', b.w);
        box.setAttribute('height', b.h);
        box.setAttribute('depth', b.d);
        // Passando como objeto evita qualquer erro de parser
        box.setAttribute('material', { src: b.tex, repeat: '2 3' });
        g.appendChild(box);

        const edge = document.createElement('a-box');
        const sideX = b.x < 0 ? b.w / 2 + 0.05 : -(b.w / 2 + 0.05);
        edge.setAttribute('position', `${sideX} 0 ${b.d / 2}`);
        edge.setAttribute('width', '0.14');
        edge.setAttribute('height', b.h * 0.9);
        edge.setAttribute('depth', '0.14');
        edge.setAttribute('material', { color: b.neon, shader: 'flat' });
        g.appendChild(edge);

        props.appendChild(g);
      });

      // Placas neon laterais
      const sideNeons = [
        { x: -7.9, y: 8.5, z: 6,   rot: '0 90 0',  w: 3.6, h: 1.2, col: '#ff0055', label: 'CYBER_ART' },
        { x: 7.9,  y: 9.0, z: 1,   rot: '0 -90 0', w: 3.8, h: 1.2, col: '#00f0ff', label: 'NIGHT_CORRIDOR' },
        { x: -7.9, y: 10.2, z: -8, rot: '0 90 0',  w: 4.0, h: 1.3, col: '#ffbb00', label: 'NEON_ZONE' },
        { x: 7.9,  y: 10.5, z: -11,rot: '0 -90 0', w: 3.6, h: 1.2, col: '#ff0055', label: 'SYNTH_09' }
      ];

      sideNeons.forEach(n => {
        const frame = document.createElement('a-box');
        frame.setAttribute('position', `${n.x} ${n.y} ${n.z}`);
        frame.setAttribute('rotation', n.rot);
        frame.setAttribute('width', n.w);
        frame.setAttribute('height', n.h);
        frame.setAttribute('depth', '0.18');
        frame.setAttribute('color', '#0a0d16');
        props.appendChild(frame);

        const bar = document.createElement('a-box');
        const bx = n.x < 0 ? n.x + 0.1 : n.x - 0.1;
        bar.setAttribute('position', `${bx} ${n.y + n.h / 2} ${n.z}`);
        bar.setAttribute('rotation', n.rot);
        bar.setAttribute('width', n.w);
        bar.setAttribute('height', '0.09');
        bar.setAttribute('depth', '0.12');
        bar.setAttribute('material', { color: n.col, shader: 'flat' });
        props.appendChild(bar);

        const txt = document.createElement('a-text');
        txt.setAttribute('value', n.label);
        txt.setAttribute('position', `${bx} ${n.y} ${n.z}`);
        txt.setAttribute('rotation', n.rot);
        txt.setAttribute('color', n.col);
        txt.setAttribute('align', 'center');
        txt.setAttribute('width', '6.5');
        props.appendChild(txt);
      });

      // Fios cruzando o corredor
      for (let i = 0; i < 8; i++) {
        const wire = document.createElement('a-cylinder');
        wire.setAttribute('position', `0 ${8.8 + (i % 3) * 1.4} ${10 - i * 3.2}`);
        wire.setAttribute('rotation', `${i % 2 === 0 ? 4 : -4} 0 84`);
        wire.setAttribute('radius', '0.02');
        wire.setAttribute('height', '16');
        wire.setAttribute('color', '#070910');
        props.appendChild(wire);
      }

      // Interação do Holograma ao clicar nos outdoors
      const overlay = document.getElementById('holo-overlay');
      document.querySelectorAll('.obra-item').forEach(obra => {
        obra.addEventListener('click', () => {
          document.getElementById('holo-img').src = obra.dataset.imgUrl;
          document.getElementById('holo-code').textContent = obra.getAttribute('data-code');
          document.getElementById('holo-title').textContent = obra.getAttribute('data-title');
          document.getElementById('holo-author').textContent = obra.getAttribute('data-author');
          document.getElementById('holo-tech').textContent = obra.getAttribute('data-tech');
          document.getElementById('holo-desc').textContent = obra.getAttribute('data-desc');
          overlay.classList.add('active');
        });
      });

      document.getElementById('close-holo').addEventListener('click', () => overlay.classList.remove('active'));
      window.addEventListener('keydown', e => {
        if (e.key === 'Escape') overlay.classList.remove('active');
      });
    });
  </script>
</body>
</html>
