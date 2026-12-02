<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IRONCLAD: Valkyrie Heavy-Lift Corps — Issue #1 (Uncensored Doujin Edition)</title>
  <style>
    :root {
      --mack-yellow: #F6AD55;
      --marcus-blue: #2B6CB0;
      --hazard-yellow: #ECC94B;
      --arc-orange: #FF5500;
      --arc-cyan: #38BDF8;
      --hot-pink: #FF2A85;
      --blush-red: #FB7185;
      --obsidian: #07090E;
      --glass: rgba(17, 24, 39, 0.78);
      --glass-border: rgba(255, 42, 133, 0.35);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      background:
        radial-gradient(circle at 20% 18%, rgba(255, 42, 133, 0.22), transparent 44%),
        radial-gradient(circle at 82% 82%, rgba(255, 85, 0, 0.16), transparent 45%),
        var(--obsidian);
      color: #F8FAFC;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px 16px 40px;
      gap: 18px;
      overflow-x: hidden;
    }

    #spark-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }

    /* Glassmorphic Navigation Dock */
    .hud-dock {
      position: relative;
      z-index: 10;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      padding: 10px 14px;
      background: var(--glass);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid var(--glass-border);
      border-radius: 14px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.75);
    }

    .hud-dock button {
      background: rgba(30, 41, 59, 0.8);
      color: #E2E8F0;
      border: 1px solid rgba(255, 42, 133, 0.3);
      border-radius: 8px;
      padding: 9px 13px;
      font-size: 0.76rem;
      font-weight: 800;
      letter-spacing: 1.1px;
      text-transform: uppercase;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .hud-dock button:hover {
      color: #FFF;
      border-color: var(--hot-pink);
      transform: translateY(-1px);
      box-shadow: 0 4px 16px rgba(255, 42, 133, 0.35);
    }

    .hud-dock button.active {
      background: linear-gradient(135deg, var(--hot-pink), #BE185D);
      color: #FFF;
      border-color: #FBCFE8;
      box-shadow: 0 0 22px rgba(255, 42, 133, 0.6);
    }

    /* 3D Stage & Comic Page */
    .stage {
      position: relative;
      z-index: 5;
      width: 100%;
      display: flex;
      justify-content: center;
      perspective: 1400px;
    }

    .comic-page {
      width: 100%;
      max-width: 680px;
      min-height: 961px;
      border: 3px solid #000;
      border-radius: 6px;
      box-shadow:
        0 30px 70px rgba(0, 0, 0, 0.92),
        0 0 35px rgba(255, 42, 133, 0.2);
      position: relative;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 22px;
      transform-style: preserve-3d;
      transition: transform 0.12s ease-out, max-width 0.35s ease;
    }

    .comic-page.spread-mode {
      max-width: 1080px;
      min-height: 780px;
    }

    .sheen {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%), rgba(255, 182, 213, 0.14), transparent 55%);
      pointer-events: none;
      z-index: 19;
      mix-blend-mode: screen;
    }

    /* Themes */
    .theme-doujin {
      background:
        radial-gradient(circle at 50% 35%, rgba(255, 42, 133, 0.28), transparent 60%),
        linear-gradient(180deg, #1F1024 0%, #0F0A14 65%, #07050A 100%);
    }

    .theme-steel {
      background:
        radial-gradient(circle at 50% 45%, rgba(246, 173, 85, 0.18), transparent 55%),
        linear-gradient(180deg, #1E293B 0%, #0F172A 65%, #060911 100%);
    }

    .hazard-bar {
      height: 15px;
      background: repeating-linear-gradient(
        -45deg,
        var(--hazard-yellow),
        var(--hazard-yellow) 14px,
        #111 14px,
        #111 28px
      );
      border-top: 2px solid #000;
      border-bottom: 2px solid #000;
    }

    .masthead {
      background: linear-gradient(180deg, #FFF1F2 0%, #F472B6 48%, #DB2777 52%, #FBCFE8 100%);
      border: 3px solid #090D16;
      padding: 12px;
      text-align: center;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.75);
    }

    .masthead h1 {
      font-family: Impact, 'Arial Black', sans-serif;
      font-size: clamp(3.3rem, 8vw, 4.8rem);
      letter-spacing: 7px;
      color: #190714;
      text-shadow: 0 2px 0 #FFF;
      line-height: 0.92;
    }

    .subtitle-plate {
      background: #090D16;
      color: #FBCFE8;
      font-weight: 900;
      letter-spacing: 3px;
      padding: 5px 10px;
      border: 1.5px solid var(--hot-pink);
      margin-top: 8px;
      font-size: 0.82rem;
    }

    /* Manga Panels & Lettering */
    .panel-grid {
      display: grid;
      gap: 14px;
      flex: 1;
      z-index: 4;
    }

    .panel {
      background: linear-gradient(145deg, rgba(34, 18, 42, 0.92), rgba(14, 10, 22, 0.96));
      border: 2.5px solid #000;
      box-shadow: inset 0 0 32px rgba(255, 42, 133, 0.16);
      padding: 15px;
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      overflow: hidden;
    }

    .panel-meta {
      font-family: 'Courier New', monospace;
      font-size: 0.72rem;
      text-transform: uppercase;
      color: #F9A8D4;
      letter-spacing: 1.4px;
      border-bottom: 1px solid rgba(244, 114, 182, 0.25);
      padding-bottom: 5px;
      margin-bottom: 8px;
    }

    .roster-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin: 8px 0;
    }

    .pilot-card {
      background: rgba(15, 10, 24, 0.88);
      border: 1.5px solid var(--hot-pink);
      border-radius: 8px;
      padding: 10px;
    }

    .pilot-card h3 {
      color: #F472B6;
      font-size: 0.9rem;
      letter-spacing: 0.5px;
    }

    .pilot-card .callsign {
      display: inline-block;
      background: var(--hot-pink);
      color: #FFF;
      font-size: 0.68rem;
      font-weight: 900;
      padding: 2px 6px;
      border-radius: 4px;
      margin: 4px 0;
    }

    .pilot-card p {
      font-size: 0.78rem;
      color: #E2E8F0;
      line-height: 1.38;
    }

    .caption-mack {
      background: var(--mack-yellow);
      color: #090D16;
      border: 1.5px solid #000;
      padding: 9px 12px;
      font-weight: 800;
      font-size: 0.88rem;
      line-height: 1.38;
      max-width: 88%;
      box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.8);
    }

    .caption-marcus {
      background: var(--marcus-blue);
      color: #FFF;
      border: 1.5px solid #000;
      padding: 9px 12px;
      font-family: 'Courier New', monospace;
      font-weight: 700;
      font-size: 0.82rem;
      line-height: 1.38;
      max-width: 92%;
      box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.8);
    }

    .dialogue {
      background: #FFFFFF;
      color: #090D16;
      border: 2px solid #000;
      border-radius: 20px;
      padding: 9px 15px;
      font-weight: 800;
      font-size: 0.88rem;
      line-height: 1.36;
      max-width: 85%;
      box-shadow: 3px 4px 0 rgba(0, 0, 0, 0.75);
      margin-top: 6px;
    }
    .dialogue.left { align-self: flex-start; border-bottom-left-radius: 4px; }
    .dialogue.right { align-self: flex-end; border-bottom-right-radius: 4px; background: #FFF0F6; border-color: #9D174D; }

    .sfx {
      font-family: Impact, 'Arial Black', sans-serif;
      font-size: clamp(1.8rem, 4.5vw, 2.7rem);
      font-weight: 900;
      color: #FF77B7;
      text-shadow: 3px 3px 0 #000, -1px -1px 0 #FFF, 0 0 20px rgba(255, 42, 133, 0.85);
      letter-spacing: 2px;
      transform: rotate(-3deg);
      margin: 4px 0;
    }

    .ahegao-stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      margin: 6px 0;
    }

    .ahegao-svg {
      width: 240px;
      height: 220px;
      filter: drop-shadow(0 8px 20px rgba(255, 42, 133, 0.55));
    }

    .hud-readout {
      background: rgba(24, 6, 18, 0.9);
      border: 1px solid var(--hot-pink);
      color: #F9A8D4;
      font-family: 'Courier New', monospace;
      font-size: 0.78rem;
      line-height: 1.45;
      padding: 9px 12px;
    }

    .footer-hint {
      position: relative;
      z-index: 10;
      font-size: 0.74rem;
      color: #94A3B8;
      letter-spacing: 1px;
      text-transform: uppercase;
    }
  </style>
</head>
<body>

  <canvas id="spark-canvas"></canvas>

  <nav class="hud-dock" aria-label="Comic Page Selector">
    <button data-view="cover" class="active">Cover: Valkyrie Doujin #1</button>
    <button data-view="roster">Page 2: Valkyrie Crew Roster</button>
    <button data-view="cockpit">Page 8: Neural-Sync Overload</button>
    <button data-view="spread">Pages 10–11: Twin-Harness Spread</button>
    <button data-view="drydock">Page 16: After-Hours Drydock</button>
  </nav>

  <div class="stage">
    <main id="comic-canvas" class="comic-page theme-doujin"></main>
  </div>

  <div class="footer-hint">18+ Adult Doujin Edition • Use ← / → arrow keys to flip pages</div>

  <script>
    /* Stylized Manga Ahegao Face & Heart-Eye Visor SVG */
    function getAhegaoSVG(blushIntensity = 0.85, label = "NEURAL FEEDBACK // 148%") {
      return `
        <div class="ahegao-stage">
          <svg class="ahegao-svg" viewBox="0 0 260 230" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="cheekBlush" cx="50%" cy="50%" r="50%">
                <stop offset="0%" stop-color="#FF1E7A" stop-opacity="${blushIntensity}"/>
                <stop offset="100%" stop-color="#FF1E7A" stop-opacity="0"/>
              </radialGradient>
              <linearGradient id="hairGrad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#2D1B36"/>
                <stop offset="100%" stop-color="#0F0714"/>
              </linearGradient>
            </defs>

            <!-- Manga Speedlines & Floating Hearts -->
            <circle cx="130" cy="115" r="102" fill="none" stroke="#FF2A85" stroke-width="1.5" stroke-dasharray="4 6" opacity="0.6"/>
            <text x="26" y="46" fill="#FF2A85" font-size="22" font-weight="bold">♥</text>
            <text x="214" y="54" fill="#FF77B7" font-size="26" font-weight="bold">♥</text>
            <text x="34" y="196" fill="#FF77B7" font-size="18" font-weight="bold">♥</text>
            <text x="210" y="192" fill="#FF2A85" font-size="20" font-weight="bold">♥</text>

            <!-- Back Hair Silhouette -->
            <path d="M52 95 C42 40, 218 40, 208 95 L222 195 L38 195 Z" fill="url(#hairGrad)" stroke="#000" stroke-width="3"/>

            <!-- Face Contour -->
            <path d="M72 82 C72 145, 98 188, 130 192 C162 188, 188 145, 188 82 Z" fill="#FFE4E6" stroke="#000" stroke-width="3"/>

            <!-- Heavy Cheek Blush & Hatch Marks -->
            <ellipse cx="94" cy="134" rx="24" ry="13" fill="url(#cheekBlush)"/>
            <ellipse cx="166" cy="134" rx="24" ry="13" fill="url(#cheekBlush)"/>
            <line x1="82" y1="130" x2="88" y2="138" stroke="#E11D48" stroke-width="2"/>
            <line x1="90" y1="130" x2="96" y2="138" stroke="#E11D48" stroke-width="2"/>
            <line x1="162" y1="130" x2="168" y2="138" stroke="#E11D48" stroke-width="2"/>
            <line x1="170" y1="130" x2="176" y2="138" stroke="#E11D48" stroke-width="2"/>

            <!-- Expressive Angled Eyebrows -->
            <path d="M78 96 Q98 86 114 98" fill="none" stroke="#1F1226" stroke-width="3.5" stroke-linecap="round"/>
            <path d="M182 96 Q162 86 146 98" fill="none" stroke="#1F1226" stroke-width="3.5" stroke-linecap="round"/>

            <!-- Rolled-Up Ahegao Eyes with Heart Pupils -->
            <ellipse cx="98" cy="112" rx="17" ry="13" fill="#FFF" stroke="#000" stroke-width="2.5"/>
            <path d="M81 108 Q98 96 115 108" fill="none" stroke="#000" stroke-width="3.5"/>
            <text x="90" y="112" fill="#E11D48" font-size="15" font-weight="900">♥</text>

            <ellipse cx="162" cy="112" rx="17" ry="13" fill="#FFF" stroke="#000" stroke-width="2.5"/>
            <path d="M145 108 Q162 96 179 108" fill="none" stroke="#000" stroke-width="3.5"/>
            <text x="154" y="112" fill="#E11D48" font-size="15" font-weight="900">♥</text>

            <!-- Sweat Drops -->
            <path d="M184 95 C188 103, 180 107, 184 95 Z" fill="#38BDF8"/>
            <path d="M74 114 C70 123, 79 125, 74 114 Z" fill="#38BDF8"/>

            <!-- Open Mouth & Extended Tongue -->
            <path d="M110 154 Q130 144 150 154 Q152 178 130 180 Q108 178 110 154 Z" fill="#881337" stroke="#000" stroke-width="2.5"/>
            <path d="M116 164 C116 196, 144 196, 144 164 Z" fill="#FB7185" stroke="#000" stroke-width="2.2"/>
            <line x1="130" y1="166" x2="130" y2="186" stroke="#BE123C" stroke-width="2"/>

            <!-- Bangs & Pilot Headset -->
            <path d="M68 86 L92 64 L106 90 L130 62 L152 92 L168 64 L192 86 C185 52, 75 52, 68 86 Z" fill="url(#hairGrad)" stroke="#000" stroke-width="2.5"/>
            <rect x="54" y="96" width="14" height="34" rx="5" fill="#F6AD55" stroke="#000" stroke-width="2"/>
            <rect x="192" y="96" width="14" height="34" rx="5" fill="#F6AD55" stroke="#000" stroke-width="2"/>
          </svg>
          <div style="font-family:monospace; font-size:0.72rem; color:#F472B6; letter-spacing:1.5px; margin-top:4px;">[ ${label} ]</div>
        </div>
      `;
    }

    const views = [
      {
        id: 'cover',
        theme: 'theme-doujin',
        spread: false,
        html: `
          <div class="sheen"></div>
          <div>
            <div class="hazard-bar"></div>
            <div class="masthead">
              <h1>IRONCLAD</h1>
              <div class="subtitle-plate">VALKYRIE HEAVY-LIFT CORPS // UNCENSORED DOUJIN #1</div>
            </div>
            <div class="hazard-bar"></div>
          </div>
          ${getAhegaoSVG(0.95, "NEURAL-HYDRAULIC OVERDRIVE // 18+ EDITION")}
          <div style="background: rgba(15, 7, 22, 0.9); border: 2px solid var(--hot-pink); padding: 14px; text-align: center;">
            <div style="color: #F472B6; font-weight: 900; letter-spacing: 2.5px; font-size: 0.95rem;">ISSUE #1: "CRITICAL LIFT — AFTER-HOURS HARNESS"</div>
            <div style="color: #FBCFE8; font-size: 0.78rem; margin-top: 5px;">STARRING ELENA MORALES • SORA TAKAHASHI • KIRA VOLKOV • MAYA LIN</div>
          </div>
        `
      },
      {
        id: 'roster',
        theme: 'theme-doujin',
        spread: false,
        html: `
          <div class="sheen"></div>
          <div class="panel-grid" style="grid-template-rows: auto 1fr;">
            <div class="panel">
              <div class="panel-meta">PAGE 2 // CREW 04 — ALL-FEMALE VALKYRIE HEAVY-LIFT SQUADRON (ADULT OPERATORS)</div>
              <div class="roster-grid">
                <div class="pilot-card">
                  <h3>Elena "Arc" Morales (29)</h3>
                  <span class="callsign">TORCH-2 // PLASMA LANCE</span>
                  <p>Lead cryo-cutter & welder. Pilots skin-tight thermal-conductive plugsuit; loses total composure when plasma feedback spikes.</p>
                </div>
                <div class="pilot-card">
                  <h3>Sora "Winch" Takahashi (27)</h3>
                  <span class="callsign">HARPOON-3 // PNEUMATIC RIG</span>
                  <p>High-tension harpoon specialist. Straps into twin recoil-harnesses that vibrate directly against her thighs under full load.</p>
                </div>
                <div class="pilot-card">
                  <h3>Kira "Overdrive" Volkov (31)</h3>
                  <span class="callsign">GOLIATH-1B // TITAN LIFTER</span>
                  <p>Co-pilot on the 80-foot Titan frame alongside Mack. Loves pushing hydraulic pressure past the 110% redline.</p>
                </div>
                <div class="pilot-card">
                  <h3>Maya "Telemetry" Lin (28)</h3>
                  <span class="callsign">RIG-CONTROL // NEURAL LEAD</span>
                  <p>Monitors every pilot's biometric pulse, sweat rate, and neural-sync climax thresholds from the command van.</p>
                </div>
              </div>
            </div>
            <div class="panel">
              <div class="panel-meta">PAGE 2, PANEL 4 // LOCKER BAY SUIT-UP</div>
              <div class="dialogue left">KIRA (31): "Zip me up, Elena—these neural-sync plugs run hot enough to melt steel before we even hit the bridge."</div>
              <div class="dialogue right">ELENA (29): "Careful what you wish for, Kira. Last time Mack cranked the feedback gain, Maya had to mute your cockpit mic."</div>
            </div>
          </div>
        `
      },
      {
        id: 'cockpit',
        theme: 'theme-doujin',
        spread: false,
        html: `
          <div class="sheen"></div>
          <div class="panel-grid" style="grid-template-rows: 1.2fr 1fr;">
            <div class="panel">
              <div class="panel-meta">PAGE 8, PANEL 3 // TORCH-2 COCKPIT — FORCE-FEEDBACK SURGE</div>
              <div class="sfx">NNNGH—AAAH♥!!</div>
              ${getAhegaoSVG(1.0, "ELENA MORALES // NEURAL-LINK 154%")}
              <div class="dialogue right">ELENA: "M-Mack, don't let go of that cable—!! The hydraulic pulse is hitting straight through my harness—I can't hold back—♥!"</div>
            </div>
            <div class="panel">
              <div class="panel-meta">PAGE 8, PANEL 4 // HARPOON-3 & RIG-CONTROL BIOMETRICS</div>
              <div class="hud-readout">
                > PILOT_02 (ELENA): HEART_RATE 178 BPM // AHEGAO_OVERLOAD_DETECTED<br/>
                > PILOT_03 (SORA): HARPOON_TENSION 98% // PELVIC_HARNESS_SATURATION<br/>
                > MACK_VANCE: "Keep your eyes on the weld, girls—we're riding this surge all the way!"
              </div>
              <div class="dialogue left">SORA (27): "Haaah... my winch recoil won't stop throbbing! Don't look at my visor cam right now, Maya—!!"</div>
            </div>
          </div>
        `
      },
      {
        id: 'spread',
        theme: 'theme-doujin',
        spread: true,
        html: `
          <div class="sheen"></div>
          <div class="panel-grid" style="grid-template-columns: 1.15fr 1fr;">
            <div class="panel">
              <div class="panel-meta">PAGES 10–11 // DOUBLE-PAGE SPLASH — TWIN-PILOT COCKPIT OVERLOAD</div>
              <div class="sfx">KRA-KOOOOM♥!!</div>
              ${getAhegaoSVG(1.0, "DUAL NEURAL RESONANCE // KIRA & ELENA")}
              <div class="caption-marcus">
                MAYA (RIG-CONTROL): "Both Valkyrie frames just synchronized their haptic feedback loops! Their vitals are completely off the chart!"
              </div>
            </div>
            <div class="panel">
              <div class="panel-meta">PAGE 12 // SISTER-PLATE FUSION CLIMAX</div>
              <div class="dialogue right">KIRA: "Aahhh—!! Port cylinder's at 112%! Mack, press your hands over mine on the control sticks—right now—♥!"</div>
              <div class="dialogue left">MACK: "Right behind you, Kira. Hold steady while Elena finishes the weld!"</div>
              <div class="dialogue right">ELENA: "F-Fusing the last seam... ah—aaahhh!! Splice is locked—I'm completely spent...♥"</div>
              <div class="caption-mack" style="margin-top:auto;">
                "Six hundred tons of steel held together by pure hydraulic torque—and three pilots pushed past every limit."
              </div>
            </div>
          </div>
        `
      },
      {
        id: 'drydock',
        theme: 'theme-steel',
        spread: false,
        html: `
          <div class="sheen"></div>
          <div class="panel-grid" style="grid-template-rows: 1fr 1.1fr;">
            <div class="panel">
              <div class="panel-meta">PAGE 16 // AFTER-HOURS STEAM DECONTAMINATION BAY</div>
              <div style="color:#FBCFE8; font-size:0.86rem; line-height:1.48;">
                Hot steam blankets the private drydock shower bay as Elena, Sora, Kira, and Maya peel off their sweat-soaked neural plugsuits while Mack inspects the sheared Apex bolt.
              </div>
              <div class="dialogue right">MAYA (28): "Your cockpit recordings are locked on my private server, Elena. Though Mack already saw that face you made at 150% load."</div>
              <div class="dialogue left">ELENA (29): "Good. Let him watch—and tell him he owes all four of us overtime in the drydock tonight."</div>
            </div>
            <div class="panel">
              <div class="panel-meta">CLIFFHANGER // APEX-IND COUNTERFEIT BOLT</div>
              <div class="caption-marcus">
                LOT_STAMP: <strong>APEX-IND // GRADE-A99</strong> — NON-ASTM COUNTERFEIT ALLOY
              </div>
              <div class="dialogue right">KIRA (31): "Whoever sabotaged the North Tower is hitting South Harbor Dam next. Suit back up, girls—round two starts at midnight."</div>
              <div class="caption-mack" style="margin-top:auto;">
                "NEXT ISSUE: DEADWEIGHT — DOUBLE-SHIFT IN THE DAM."
              </div>
            </div>
          </div>
        `
      }
    ];

    let currentIndex = 0;
    const canvas = document.getElementById('comic-canvas');
    const buttons = document.querySelectorAll('.hud-dock button');

    function renderView(index) {
      currentIndex = (index + views.length) % views.length;
      const view = views[currentIndex];
      canvas.className = `comic-page ${view.theme} ${view.spread ? 'spread-mode' : ''}`;
      canvas.innerHTML = view.html;
      buttons.forEach((btn, idx) => btn.classList.toggle('active', idx === currentIndex));
    }

    buttons.forEach((btn, idx) => btn.addEventListener('click', () => renderView(idx)));

    window.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight') renderView(currentIndex + 1);
      if (e.key === 'ArrowLeft') renderView(currentIndex - 1);
    });

    canvas.addEventListener('mousemove', (e) => {
      const rect = canvas.getBoundingClientRect();
      const x = (e.clientX - rect.left) / rect.width;
      const y = (e.clientY - rect.top) / rect.height;
      canvas.style.transform = `rotateX(${(0.5 - y) * 8}deg) rotateY(${(x - 0.5) * 8}deg)`;
      canvas.style.setProperty('--mx', `${x * 100}%`);
      canvas.style.setProperty('--my', `${y * 100}%`);
    });

    canvas.addEventListener('mouseleave', () => {
      canvas.style.transform = 'rotateX(0deg) rotateY(0deg)';
    });

    // Ambient Pink/Amber Spark Particles
    const sparkCanvas = document.getElementById('spark-canvas');
    const ctx = sparkCanvas.getContext('2d');
    let sparks = [];

    function resizeSparks() {
      sparkCanvas.width = window.innerWidth;
      sparkCanvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeSparks);
    resizeSparks();

    for (let i = 0; i < 42; i++) {
      sparks.push({
        x: Math.random() * sparkCanvas.width,
        y: Math.random() * sparkCanvas.height,
        vx: (Math.random() - 0.5) * 0.7,
        vy: -0.4 - Math.random() * 1.0,
        size: 1.2 + Math.random() * 2.4,
        pink: Math.random() > 0.45
      });
    }

    function animateSparks() {
      ctx.clearRect(0, 0, sparkCanvas.width, sparkCanvas.height);
      for (const s of sparks) {
        s.x += s.vx;
        s.y += s.vy;
        if (s.y < 0) {
          s.y = sparkCanvas.height;
          s.x = Math.random() * sparkCanvas.width;
        }
        ctx.fillStyle = s.pink ? 'rgba(255, 42, 133, 0.55)' : 'rgba(255, 140, 40, 0.5)';
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2);
        ctx.fill();
      }
      requestAnimationFrame(animateSparks);
    }
    animateSparks();

    renderView(0);
  </script>
</body>
</html>
