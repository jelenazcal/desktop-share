
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600&display=swap');

  * { box-sizing: border-box; margin: 0; padding: 0; }

  #app {
    font-family: 'Space Grotesk', var(--font-sans), sans-serif;
    background: #0F1629;
    min-height: 600px;
    color: #E2E8F0;
    border-radius: var(--border-radius-lg);
    overflow: hidden;
    position: relative;
  }

  .header {
    background: #1E2D4A;
    padding: 16px 24px;
    display: flex;
    align-items: center;
    gap: 10px;
    border-bottom: 1px solid #243554;
  }

  .logo-dot {
    width: 10px; height: 10px;
    background: #3B82F6;
    border-radius: 50%;
    animation: pulse-dot 2s ease-in-out infinite;
  }

  @keyframes pulse-dot {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.8); }
  }

  .logo-text {
    font-size: 15px;
    font-weight: 600;
    color: #E2E8F0;
    letter-spacing: 0.5px;
  }

  .logo-text span { color: #3B82F6; }

  .header-right {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .badge-status {
    font-size: 11px;
    padding: 3px 10px;
    border-radius: 20px;
    background: #0D2137;
    color: #60A5FA;
    border: 1px solid #1E3A5F;
  }

  .badge-status.connected {
    background: #0D2218;
    color: #4ADE80;
    border-color: #1A4A2E;
  }

  .section-landing {
    padding: 40px 24px 24px;
  }

  .hero-title {
    font-size: 26px;
    font-weight: 600;
    color: #F1F5F9;
    line-height: 1.3;
    margin-bottom: 6px;
  }

  .hero-sub {
    font-size: 14px;
    color: #64748B;
    margin-bottom: 32px;
  }

  .cards-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 24px;
  }

  @media (max-width: 480px) {
    .cards-grid { grid-template-columns: 1fr; }
  }

  .action-card {
    background: #1E2D4A;
    border: 1px solid #243554;
    border-radius: 12px;
    padding: 20px;
    cursor: pointer;
    transition: border-color 0.2s, background 0.2s;
    text-align: left;
  }

  .action-card:hover {
    border-color: #3B82F6;
    background: #1A2840;
  }

  .action-card.active {
    border-color: #3B82F6;
    background: #162136;
  }

  .card-icon {
    width: 40px; height: 40px;
    border-radius: 10px;
    background: #0F1629;
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 12px;
    font-size: 20px;
    color: #3B82F6;
  }

  .card-title {
    font-size: 14px;
    font-weight: 600;
    color: #E2E8F0;
    margin-bottom: 4px;
  }

  .card-desc {
    font-size: 12px;
    color: #64748B;
    line-height: 1.5;
  }

  .panel {
    background: #162033;
    border: 1px solid #243554;
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 16px;
    display: none;
  }

  .panel.visible { display: block; }

  .panel-label {
    font-size: 11px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #475569;
    margin-bottom: 10px;
  }

  .session-code-box {
    background: #0F1629;
    border: 1.5px dashed #3B82F6;
    border-radius: 10px;
    padding: 14px 18px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 12px;
  }

  .session-code {
    font-size: 22px;
    font-weight: 600;
    letter-spacing: 4px;
    color: #60A5FA;
    font-family: monospace;
  }

  .copy-btn {
    background: #1E3A5F;
    border: 1px solid #2A4A70;
    color: #60A5FA;
    padding: 6px 12px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 12px;
    font-family: inherit;
    transition: background 0.15s;
  }

  .copy-btn:hover { background: #243554; }

  .share-hint {
    font-size: 12px;
    color: #475569;
    line-height: 1.5;
    margin-bottom: 16px;
  }

  .share-hint strong { color: #93C5FD; }

  .input-row {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
  }

  .code-input {
    flex: 1;
    background: #0F1629;
    border: 1px solid #243554;
    border-radius: 8px;
    padding: 10px 14px;
    color: #E2E8F0;
    font-size: 16px;
    letter-spacing: 3px;
    font-family: monospace;
    outline: none;
    transition: border-color 0.2s;
  }

  .code-input::placeholder { letter-spacing: 1px; color: #334155; font-size: 13px; }
  .code-input:focus { border-color: #3B82F6; }

  .btn-primary {
    background: #3B82F6;
    border: none;
    color: white;
    padding: 10px 20px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 14px;
    font-weight: 600;
    font-family: inherit;
    transition: background 0.15s;
    white-space: nowrap;
  }

  .btn-primary:hover { background: #2563EB; }
  .btn-primary:disabled { background: #1E3A5F; color: #475569; cursor: not-allowed; }

  .btn-secondary {
    background: transparent;
    border: 1px solid #243554;
    color: #94A3B8;
    padding: 10px 20px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 14px;
    font-family: inherit;
    transition: all 0.15s;
  }

  .btn-secondary:hover { border-color: #3B82F6; color: #60A5FA; }

  .video-area {
    background: #0A0F1E;
    border-radius: 10px;
    margin-bottom: 12px;
    overflow: hidden;
    position: relative;
    min-height: 240px;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 1px solid #1E2D4A;
  }

  .video-area video {
    width: 100%;
    max-height: 300px;
    display: block;
    object-fit: contain;
  }

  .video-placeholder {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
    color: #334155;
  }

  .video-placeholder i { font-size: 36px; color: #1E3A5F; }
  .video-placeholder p { font-size: 13px; }

  .video-label {
    position: absolute;
    top: 10px;
    left: 10px;
    background: rgba(0,0,0,0.6);
    border-radius: 6px;
    padding: 4px 10px;
    font-size: 11px;
    color: #94A3B8;
  }

  .conn-status {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    color: #64748B;
    margin-bottom: 12px;
    padding: 10px 14px;
    background: #0F1629;
    border-radius: 8px;
    border: 1px solid #1E2D4A;
  }

  .conn-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: #334155;
    flex-shrink: 0;
  }
  .conn-dot.waiting { background: #F59E0B; animation: pulse-dot 1.5s infinite; }
  .conn-dot.connected { background: #4ADE80; animation: none; }
  .conn-dot.error { background: #EF4444; }

  .btn-row {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
  }

  .btn-danger {
    background: transparent;
    border: 1px solid #3A1A1A;
    color: #F87171;
    padding: 10px 20px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 14px;
    font-family: inherit;
    transition: all 0.15s;
  }

  .btn-danger:hover { background: #200A0A; border-color: #EF4444; }

  .register-section {
    margin-top: 8px;
    padding-top: 16px;
    border-top: 1px solid #1E2D4A;
  }

  .register-toggle {
    font-size: 12px;
    color: #475569;
    cursor: pointer;
    text-decoration: underline;
    background: none;
    border: none;
    font-family: inherit;
    padding: 0;
  }

  .register-toggle:hover { color: #60A5FA; }

  .register-form {
    display: none;
    margin-top: 12px;
    padding: 16px;
    background: #0F1629;
    border-radius: 10px;
    border: 1px solid #1E2D4A;
  }

  .register-form.open { display: block; }

  .form-field {
    margin-bottom: 10px;
  }

  .form-label {
    font-size: 11px;
    color: #475569;
    margin-bottom: 4px;
    display: block;
  }

  .form-input {
    width: 100%;
    background: #162033;
    border: 1px solid #243554;
    border-radius: 7px;
    padding: 9px 12px;
    color: #E2E8F0;
    font-size: 13px;
    font-family: inherit;
    outline: none;
    transition: border-color 0.2s;
  }

  .form-input:focus { border-color: #3B82F6; }

  .toast {
    position: absolute;
    top: 14px;
    right: 14px;
    background: #1E3A5F;
    border: 1px solid #2A4A70;
    color: #93C5FD;
    padding: 8px 16px;
    border-radius: 8px;
    font-size: 13px;
    opacity: 0;
    transition: opacity 0.3s;
    pointer-events: none;
    z-index: 10;
  }

  .toast.show { opacity: 1; }

  .waiting-anim {
    display: flex;
    align-items: center;
    gap: 4px;
    margin-top: 4px;
  }

  .waiting-anim span {
    width: 5px; height: 5px;
    border-radius: 50%;
    background: #F59E0B;
    animation: bounce 1.2s infinite;
  }

  .waiting-anim span:nth-child(2) { animation-delay: 0.2s; }
  .waiting-anim span:nth-child(3) { animation-delay: 0.4s; }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); opacity: 0.6; }
    50% { transform: translateY(-4px); opacity: 1; }
  }

  .section-active {
    padding: 16px 24px 24px;
    display: none;
  }

  .section-active.visible { display: block; }

  .active-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 14px;
  }

  .active-title {
    font-size: 14px;
    font-weight: 600;
    color: #4ADE80;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .active-title i { font-size: 16px; }

  .timer {
    font-size: 13px;
    color: #475569;
    font-variant-numeric: tabular-nums;
  }

  #remoteVideo, #localPreview {
    width: 100%;
    display: block;
  }
</style>

<div id="app">
  <div class="toast" id="toast"></div>

  <div class="header">
    <div class="logo-dot"></div>
    <span class="logo-text">Ekran<span>Deli</span></span>
    <div class="header-right">
      <span class="badge-status" id="globalStatus">Offline</span>
    </div>
  </div>

  <div class="section-landing" id="sectionLanding">
    <h1 class="hero-title">Delite ekran<br>za sekunde</h1>
    <p class="hero-sub">Bez instalacije. Bez naloga. Samo link.</p>

    <div class="cards-grid">
      <div class="action-card" id="cardShare" onclick="selectMode('share')">
        <div class="card-icon"><i class="ti ti-screen-share" aria-hidden="true"></i></div>
        <div class="card-title">Podelite moj ekran</div>
        <div class="card-desc">Generišite kod i pošaljite ga osobi kojoj delite</div>
      </div>
      <div class="action-card" id="cardView" onclick="selectMode('view')">
        <div class="card-icon"><i class="ti ti-device-desktop" aria-hidden="true"></i></div>
        <div class="card-title">Gledam tuđi ekran</div>
        <div class="card-desc">Unesite kod koji ste primili i povežite se</div>
      </div>
    </div>

    <div class="panel" id="panelShare">
      <div class="panel-label">Vaš kod sesije</div>
      <div class="session-code-box">
        <span class="session-code" id="myCode">------</span>
        <button class="copy-btn" onclick="copyCode()"><i class="ti ti-copy" aria-hidden="true"></i> Kopiraj</button>
      </div>
      <p class="share-hint">
        Pošaljite ovaj kod osobi sa kojom želite da delite ekran.<br>
        <strong>Čekamo na vezu...</strong>
      </p>

      <div class="conn-status" id="shareStatus">
        <div class="conn-dot waiting" id="shareDot"></div>
        <span id="shareStatusText">Inicijalizacija... Čekamo na povezivanje</span>
        <div class="waiting-anim" id="waitingAnim">
          <span></span><span></span><span></span>
        </div>
      </div>

      <div class="btn-row">
        <button class="btn-primary" id="btnStartShare" onclick="startSharing()" disabled>
          <i class="ti ti-screen-share" aria-hidden="true"></i> Počni deljenje
        </button>
        <button class="btn-secondary" onclick="cancelMode()">Odustani</button>
      </div>
    </div>

    <div class="panel" id="panelView">
      <div class="panel-label">Unesite kod sesije</div>
      <div class="input-row">
        <input type="text" class="code-input" id="codeInput" placeholder="npr. 123456" maxlength="10"
               oninput="this.value=this.value.replace(/[^0-9a-zA-Z]/g,'').toUpperCase()"
               onkeydown="if(event.key==='Enter') connectToPeer()">
        <button class="btn-primary" onclick="connectToPeer()" id="btnConnect">
          <i class="ti ti-plug-connected" aria-hidden="true"></i> Poveži
        </button>
      </div>

      <div class="conn-status" id="viewStatus" style="display:none">
        <div class="conn-dot waiting" id="viewDot"></div>
        <span id="viewStatusText">Povezivanje...</span>
      </div>
    </div>

    <div class="register-section">
      <button class="register-toggle" onclick="toggleRegister()">Opciona registracija / prijava</button>
      <div class="register-form" id="registerForm">
        <div class="form-field">
          <label class="form-label">Email</label>
          <input type="email" class="form-input" placeholder="vas@email.com" id="regEmail">
        </div>
        <div class="form-field">
          <label class="form-label">Lozinka</label>
          <input type="password" class="form-input" placeholder="••••••••" id="regPass">
        </div>
        <div class="btn-row" style="margin-top: 4px;">
          <button class="btn-primary" style="font-size:13px; padding: 8px 16px;" onclick="fakeLogin()">Prijava</button>
          <button class="btn-secondary" style="font-size:13px; padding: 8px 16px;" onclick="fakeRegister()">Registracija</button>
        </div>
      </div>
    </div>
  </div>

  <div class="section-active" id="sectionActive">
    <div class="active-bar">
      <div class="active-title">
        <i class="ti ti-circle-check" aria-hidden="true"></i>
        <span id="activeLabel">Sesija aktivna</span>
      </div>
      <span class="timer" id="sessionTimer">00:00</span>
    </div>

    <div class="video-area" id="remoteArea">
      <span class="video-label" id="remoteLabel">Udaljeni ekran</span>
      <video id="remoteVideo" autoplay playsinline style="display:none"></video>
      <div class="video-placeholder" id="remotePlaceholder">
        <i class="ti ti-loader" aria-hidden="true"></i>
        <p>Čekamo video stream...</p>
      </div>
    </div>

    <div class="video-area" id="localArea" style="min-height: 100px; display:none">
      <span class="video-label">Vaš ekran (pregled)</span>
      <video id="localPreview" autoplay playsinline muted style="max-height:140px"></video>
    </div>

    <div class="btn-row" style="margin-top: 12px;">
      <button class="btn-danger" onclick="endSession()">
        <i class="ti ti-phone-off" aria-hidden="true"></i> Završi sesiju
      </button>
      <button class="btn-secondary" onclick="copyCode()" id="btnCopyActive" style="display:none">
        <i class="ti ti-copy" aria-hidden="true"></i> Kopiraj kod
      </button>
    </div>
  </div>
</div>

<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
  let peer = null;
  let conn = null;
  let mediaConn = null;
  let localStream = null;
  let mode = null;
  let myPeerId = null;
  let sessionStartTime = null;
  let timerInterval = null;

  function showToast(msg, duration = 2500) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), duration);
  }

  function generateCode() {
    return Math.random().toString(36).substring(2, 8).toUpperCase();
  }

  function initPeer(customId) {
    const id = customId || generateCode();
    peer = new Peer(id, {
      host: '0.peerjs.com',
      port: 443,
      path: '/',
      secure: true,
      debug: 0
    });

    peer.on('open', (pid) => {
      myPeerId = pid;
      document.getElementById('myCode').textContent = pid;
      document.getElementById('globalStatus').textContent = 'Online';
      document.getElementById('globalStatus').classList.remove('connected');

      if (mode === 'share') {
        document.getElementById('shareStatusText').textContent = 'Spreman — čekamo na gledaoca';
        document.getElementById('btnStartShare').disabled = false;
      }
    });

    peer.on('error', (err) => {
      if (err.type === 'unavailable-id') {
        peer.destroy();
        initPeer(generateCode());
        return;
      }
      setShareStatus('error', 'Greška: ' + err.type);
    });

    peer.on('connection', (c) => {
      conn = c;
      conn.on('open', () => {
        setShareStatus('connected', 'Gledalac je povezan!');
        showToast('✓ Neko se povezao');
      });
      conn.on('close', () => {
        if (mode === 'share') setShareStatus('waiting', 'Gledalac se isključio');
      });
    });

    peer.on('call', (call) => {
      mediaConn = call;
      call.answer();
      call.on('stream', (remoteStream) => {
        showActiveSession('view', remoteStream);
      });
      call.on('close', () => endSession());
    });
  }

  function selectMode(m) {
    mode = m;
    document.getElementById('cardShare').classList.toggle('active', m === 'share');
    document.getElementById('cardView').classList.toggle('active', m === 'view');
    document.getElementById('panelShare').classList.toggle('visible', m === 'share');
    document.getElementById('panelView').classList.toggle('visible', m === 'view');

    if (m === 'share' && !peer) {
      document.getElementById('shareStatusText').textContent = 'Inicijalizacija...';
      initPeer();
    }
  }

  function cancelMode() {
    mode = null;
    if (peer) { peer.destroy(); peer = null; }
    document.getElementById('cardShare').classList.remove('active');
    document.getElementById('cardView').classList.remove('active');
    document.getElementById('panelShare').classList.remove('visible');
    document.getElementById('panelView').classList.remove('visible');
    document.getElementById('myCode').textContent = '------';
    document.getElementById('btnStartShare').disabled = true;
    document.getElementById('globalStatus').textContent = 'Offline';
    setShareStatus('idle', 'Inicijalizacija...');
  }

  function setShareStatus(state, text) {
    const dot = document.getElementById('shareDot');
    const txt = document.getElementById('shareStatusText');
    const anim = document.getElementById('waitingAnim');
    dot.className = 'conn-dot ' + (state === 'connected' ? 'connected' : state === 'error' ? 'error' : 'waiting');
    txt.textContent = text;
    anim.style.display = (state === 'waiting' || state === 'idle') ? 'flex' : 'none';
  }

  async function startSharing() {
    try {
      localStream = await navigator.mediaDevices.getDisplayMedia({
        video: { cursor: 'always' },
        audio: false
      });

      if (!conn) {
        showToast('Čekamo gledaoca da se poveže...');
        setShareStatus('waiting', 'Ekran spreman — čekamo gledaoca...');
        peer.on('connection', (c) => {
          conn = c;
          conn.on('open', () => {
            const call = peer.call(c.peer, localStream);
            mediaConn = call;
            call.on('close', () => endSession());
            showActiveSession('share', localStream);
          });
        });
      } else {
        const call = peer.call(conn.peer, localStream);
        mediaConn = call;
        call.on('close', () => endSession());
        showActiveSession('share', localStream);
      }

      localStream.getTracks()[0].onended = () => endSession();
    } catch (e) {
      showToast('Deljenje ekrana otkazano ili nije dozvoljeno');
    }
  }

  function connectToPeer() {
    const code = document.getElementById('codeInput').value.trim();
    if (!code) { showToast('Unesite kod sesije'); return; }

    document.getElementById('viewStatus').style.display = 'flex';
    document.getElementById('viewDot').className = 'conn-dot waiting';
    document.getElementById('viewStatusText').textContent = 'Povezivanje sa ' + code + '...';

    if (!peer) {
      peer = new Peer({
        host: 'stun:stun.l.google.com:19302',
        port: 443,
        path: '/',
        secure: true,
        debug: 0
      });
      peer.on('open', () => doConnect(code));
    } else {
      doConnect(code);
    }
  }

  function doConnect(code) {
    conn = peer.connect(code);
    conn.on('open', () => {
      document.getElementById('viewDot').className = 'conn-dot connected';
      document.getElementById('viewStatusText').textContent = 'Povezano! Čekamo video...';
    });
    conn.on('error', () => {
      document.getElementById('viewDot').className = 'conn-dot error';
      document.getElementById('viewStatusText').textContent = 'Nije moguće povezati — proverite kod';
    });

    peer.on('call', (call) => {
      mediaConn = call;
      call.answer();
      call.on('stream', (s) => showActiveSession('view', s));
      call.on('close', () => endSession());
    });
  }

  function showActiveSession(role, stream) {
    document.getElementById('sectionLanding').style.display = 'none';
    document.getElementById('sectionActive').classList.add('visible');
    document.getElementById('globalStatus').textContent = 'Povezano';
    document.getElementById('globalStatus').classList.add('connected');

    if (role === 'view') {
      document.getElementById('activeLabel').textContent = 'Gledate tuđi ekran';
      document.getElementById('remoteLabel').textContent = 'Udaljeni ekran';
      document.getElementById('localArea').style.display = 'none';
      const v = document.getElementById('remoteVideo');
      v.srcObject = stream;
      v.style.display = 'block';
      document.getElementById('remotePlaceholder').style.display = 'none';
    } else {
      document.getElementById('activeLabel').textContent = 'Delite vaš ekran';
      document.getElementById('remoteLabel').textContent = 'Vaš ekran (što gledaoci vide)';
      document.getElementById('remoteArea').style.display = 'none';
      document.getElementById('localArea').style.display = 'flex';
      const lp = document.getElementById('localPreview');
      lp.srcObject = stream;
      document.getElementById('btnCopyActive').style.display = 'inline-flex';
    }

    sessionStartTime = Date.now();
    timerInterval = setInterval(updateTimer, 1000);
  }

  function updateTimer() {
    if (!sessionStartTime) return;
    const s = Math.floor((Date.now() - sessionStartTime) / 1000);
    const m = Math.floor(s / 60);
    const sec = s % 60;
    document.getElementById('sessionTimer').textContent =
      String(m).padStart(2,'0') + ':' + String(sec).padStart(2,'0');
  }

  function endSession() {
    clearInterval(timerInterval);
    if (localStream) { localStream.getTracks().forEach(t => t.stop()); localStream = null; }
    if (mediaConn) { mediaConn.close(); mediaConn = null; }
    if (conn) { conn.close(); conn = null; }
    if (peer) { peer.destroy(); peer = null; }

    document.getElementById('sectionActive').classList.remove('visible');
    document.getElementById('sectionLanding').style.display = 'block';
    document.getElementById('remoteVideo').srcObject = null;
    document.getElementById('remoteVideo').style.display = 'none';
    document.getElementById('remotePlaceholder').style.display = 'flex';
    document.getElementById('remoteArea').style.display = 'flex';
    document.getElementById('localArea').style.display = 'none';
    document.getElementById('globalStatus').textContent = 'Offline';
    document.getElementById('globalStatus').classList.remove('connected');
    document.getElementById('viewStatus').style.display = 'none';

    cancelMode();
    showToast('Sesija završena');
  }

  function copyCode() {
    const code = document.getElementById('myCode').textContent;
    if (code && code !== '------') {
      navigator.clipboard.writeText(code).then(() => showToast('✓ Kod kopiran'));
    }
  }

  function toggleRegister() {
    document.getElementById('registerForm').classList.toggle('open');
  }

  function fakeLogin() {
    const e = document.getElementById('regEmail').value;
    if (e) {
      showToast('✓ Prijavljen kao ' + e);
      document.getElementById('registerForm').classList.remove('open');
    } else {
      showToast('Unesite email');
    }
  }

  function fakeRegister() {
    const e = document.getElementById('regEmail').value;
    if (e) {
      showToast('✓ Nalog kreiran za ' + e);
      document.getElementById('registerForm').classList.remove('open');
    } else {
      showToast('Unesite email');
    }
  }
</script>
