# RECYCLE
# Proyecto Recycle aplicaicon para intercambio de productos reciclables
<style>
*{box-sizing:border-box;margin:0;padding:0;}
:root{
  --g:#1BA97A;--gl:#E1F5EE;--gd:#0F6E56;
  --p:#7F77DD;--pl:#EEEDFE;--pd:#3C3489;
  --bg:#F7F7F5;--white:#fff;--text:#1a1a1a;
  --muted:#888;--border:rgba(0,0,0,0.1);
  --star:#F59E0B;--red:#E24B4A;--amber:#BA7517;
}
body{font-family:'Segoe UI',system-ui,sans-serif;}

.wrap{display:flex;flex-direction:column;align-items:center;padding:1rem 0;}

.tab-bar{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;margin-bottom:1rem;}
.tab{padding:5px 12px;border-radius:16px;border:1.5px solid var(--border);
  background:var(--white);font-size:12px;cursor:pointer;color:var(--muted);
  font-family:inherit;transition:all .2s;}
.tab.on{background:var(--g);color:#fff;border-color:var(--g);}
.tab.pu{background:var(--p);color:#fff;border-color:var(--p);}

.hu-badge{font-size:10px;padding:2px 6px;border-radius:8px;font-weight:600;margin-left:4px;}
.must{background:#fce8e8;color:#a32d2d;}
.should{background:#faeeda;color:#854f0b;}
.could{background:#eaf3de;color:#3b6d11;}

/* phone */
.phone{width:310px;min-height:600px;background:var(--white);
  border-radius:36px;border:2px solid var(--border);overflow:hidden;
  display:flex;flex-direction:column;position:relative;
  box-shadow:0 4px 20px rgba(0,0,0,0.08);}

.screen{display:none;flex-direction:column;flex:1;}
.screen.on{display:flex;}

/* ── TOP BAR ── */
.topbar{display:flex;align-items:center;justify-content:space-between;
  padding:14px 16px 10px;border-bottom:.5px solid var(--border);}
.topbar-logo{font-size:15px;font-weight:800;color:var(--g);letter-spacing:1.5px;}
.topbar-title{font-size:14px;font-weight:600;color:var(--text);}
.icon-btn{background:none;border:none;cursor:pointer;font-size:20px;
  color:var(--muted);position:relative;font-family:inherit;}

/* ── NOTIF BADGE ── */
.notif-dot{position:absolute;top:-2px;right:-2px;width:8px;height:8px;
  border-radius:50%;background:var(--red);border:1.5px solid var(--white);}

/* ── LOGIN / REGISTER ── */
.auth-bg{background:linear-gradient(160deg,#EEEDFE,#E1F5EE);
  padding:28px 20px 24px;display:flex;flex-direction:column;
  align-items:center;flex:1;}
.auth-logo{font-size:24px;font-weight:800;color:var(--pd);letter-spacing:2px;margin-bottom:2px;}
.auth-tag{font-size:11px;color:var(--muted);margin-bottom:20px;}
.auth-card{background:var(--white);border-radius:20px;padding:22px 18px;
  width:100%;border:.5px solid var(--border);}
.auth-title{font-size:19px;font-weight:700;color:var(--pd);text-align:center;margin-bottom:2px;}
.auth-sub{font-size:11px;color:var(--muted);text-align:center;margin-bottom:14px;}
.g-btn{display:flex;align-items:center;justify-content:center;gap:8px;
  width:100%;padding:9px;border-radius:10px;border:1.5px solid var(--border);
  background:var(--white);font-size:13px;cursor:pointer;font-family:inherit;
  color:var(--text);margin-bottom:12px;}
.g-btn:hover{background:#f5f5f3;}
.divider{display:flex;align-items:center;gap:8px;margin-bottom:12px;}
.dline{flex:1;height:.5px;background:var(--border);}
.dtxt{font-size:10px;color:var(--muted);}
.flabel{font-size:10px;font-weight:600;color:var(--pd);margin-bottom:3px;}
.finput{display:flex;align-items:center;gap:7px;width:100%;padding:8px 10px;
  border-radius:9px;border:1.5px solid var(--border);font-size:12px;
  font-family:inherit;margin-bottom:10px;}
.finput input,.finput select{border:none;outline:none;background:transparent;
  font-size:12px;color:var(--text);font-family:inherit;flex:1;}
.finput i{color:var(--muted);font-size:14px;}
.forgot{font-size:10px;color:var(--p);text-align:right;margin-bottom:12px;cursor:pointer;}
.pbtn{width:100%;padding:10px;border-radius:10px;border:none;color:#fff;
  font-size:13px;font-weight:700;cursor:pointer;font-family:inherit;transition:filter .15s;}
.pbtn:hover{filter:brightness(0.9);}
.pbtn.green{background:var(--g);}
.pbtn.purple{background:var(--p);}
.auth-foot{font-size:10px;color:var(--muted);text-align:center;margin-top:12px;}
.auth-foot a{color:var(--p);cursor:pointer;}
.err-msg{font-size:11px;color:var(--red);text-align:center;margin-bottom:8px;display:none;}

/* ── FEED ── */
.search-bar{margin:8px 12px;display:flex;align-items:center;gap:7px;
  background:var(--bg);border-radius:10px;padding:7px 10px;}
.search-bar i{color:var(--muted);font-size:14px;}
.search-bar input{border:none;background:transparent;outline:none;
  font-size:12px;color:var(--text);font-family:inherit;flex:1;}
.cat-scroll{display:flex;gap:6px;padding:0 12px 8px;overflow-x:auto;}
.cat-scroll::-webkit-scrollbar{display:none;}
.cat-chip{padding:4px 10px;border-radius:12px;border:1.5px solid var(--border);
  font-size:11px;white-space:nowrap;cursor:pointer;background:var(--white);
  color:var(--muted);font-family:inherit;transition:all .15s;}
.cat-chip.on{background:var(--gl);color:var(--gd);border-color:var(--g);}

.pgrid{display:grid;grid-template-columns:1fr 1fr;gap:10px;
  padding:0 10px;overflow-y:auto;flex:1;padding-bottom:72px;}
.pcard{background:var(--white);border-radius:14px;border:.5px solid var(--border);
  overflow:hidden;cursor:pointer;transition:border-color .15s;}
.pcard:hover{border-color:var(--g);}
.pcard-img{height:88px;display:flex;align-items:center;justify-content:center;font-size:34px;}
.pcard-body{padding:7px;}
.pcard-name{font-size:11px;font-weight:600;line-height:1.3;color:var(--text);}
.pcard-meta{font-size:10px;color:var(--muted);margin-top:2px;}
.pcard-row{display:flex;align-items:center;justify-content:space-between;margin-top:4px;}
.stars{display:flex;align-items:center;gap:2px;font-size:10px;color:var(--muted);}
.stars i{color:var(--star);font-size:10px;}
.pcard-type{font-size:9px;padding:2px 5px;border-radius:6px;font-weight:600;}
.type-v{background:#e6f1fb;color:#185fa5;}
.type-d{background:#eaf3de;color:#3b6d11;}
.type-i{background:#faeeda;color:#854f0b;}
.unavail{opacity:.5;}
.unavail-tag{font-size:9px;color:var(--red);font-weight:600;}

/* ── BOTTOM NAV ── */
.bnav{display:flex;align-items:center;justify-content:space-around;
  padding:8px 0 12px;border-top:.5px solid var(--border);background:var(--white);
  position:absolute;bottom:0;left:0;right:0;}
.bitem{display:flex;flex-direction:column;align-items:center;gap:2px;cursor:pointer;}
.bitem i{font-size:20px;color:var(--muted);}
.bitem.on i{color:var(--g);}
.bitem span{font-size:9px;color:var(--muted);}
.bitem.on span{color:var(--g);}
.bupload{width:42px;height:42px;border-radius:50%;background:var(--g);
  display:flex;align-items:center;justify-content:center;cursor:pointer;
  margin-top:-16px;border:3px solid var(--white);}
.bupload i{color:#fff;font-size:20px;}

/* ── PUBLISH ── */
.pub-body{padding:14px;display:flex;flex-direction:column;gap:10px;
  flex:1;overflow-y:auto;padding-bottom:20px;}
.pinput{width:100%;padding:9px 11px;border-radius:9px;
  border:1.5px solid var(--border);font-size:12px;font-family:inherit;
  color:var(--text);outline:none;resize:none;}
.pinput:focus{border-color:var(--g);}
.pinput::placeholder{color:var(--muted);}
textarea.pinput{height:60px;}
.pselect{width:100%;padding:9px 11px;border-radius:9px;
  border:1.5px solid var(--border);font-size:12px;font-family:inherit;
  color:var(--text);appearance:none;background:var(--white);outline:none;}
.type-row{display:flex;gap:6px;}
.type-opt{flex:1;padding:7px 4px;border-radius:9px;border:1.5px solid var(--border);
  font-size:11px;text-align:center;cursor:pointer;color:var(--muted);
  font-family:inherit;background:var(--white);}
.type-opt.on{border-color:var(--g);background:var(--gl);color:var(--gd);font-weight:600;}
.img-zone{border:2px dashed var(--border);border-radius:12px;padding:20px;
  text-align:center;cursor:pointer;background:var(--bg);}
.img-zone i{font-size:26px;color:var(--muted);display:block;margin-bottom:4px;}
.img-zone span{font-size:11px;color:var(--muted);}
.img-zone:hover{border-color:var(--g);}

/* ── CHAT ── */
.chat-list{flex:1;overflow-y:auto;padding:10px 12px;display:flex;flex-direction:column;gap:8px;}
.chat-item{display:flex;align-items:center;gap:10px;padding:8px;border-radius:12px;
  cursor:pointer;border:.5px solid var(--border);background:var(--white);}
.chat-item:hover{border-color:var(--g);}
.avatar{width:38px;height:38px;border-radius:50%;background:var(--gl);
  display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;color:var(--gd);flex-shrink:0;}
.chat-info{flex:1;}
.chat-name{font-size:12px;font-weight:600;color:var(--text);}
.chat-preview{font-size:11px;color:var(--muted);}
.chat-time{font-size:10px;color:var(--muted);}
.unread{width:18px;height:18px;border-radius:50%;background:var(--g);
  color:#fff;font-size:10px;display:flex;align-items:center;justify-content:center;font-weight:600;}

/* chat open */
.chat-msgs{flex:1;overflow-y:auto;padding:10px 12px;display:flex;flex-direction:column;gap:8px;}
.msg{max-width:75%;padding:8px 10px;border-radius:14px;font-size:12px;line-height:1.4;}
.msg.them{background:var(--bg);color:var(--text);align-self:flex-start;border-radius:4px 14px 14px 14px;}
.msg.me{background:var(--g);color:#fff;align-self:flex-end;border-radius:14px 14px 4px 14px;}
.msg-time{font-size:9px;opacity:.7;margin-top:3px;}
.chat-input-bar{display:flex;align-items:center;gap:8px;padding:10px 12px;
  border-top:.5px solid var(--border);}
.chat-input-bar input{flex:1;padding:8px 12px;border-radius:20px;
  border:1.5px solid var(--border);font-size:12px;font-family:inherit;outline:none;}
.send-btn{width:34px;height:34px;border-radius:50%;background:var(--g);
  border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;}
.send-btn i{color:#fff;font-size:16px;}

/* ── MAP ── */
.map-view{flex:1;display:flex;flex-direction:column;}
.map-placeholder{flex:1;background:linear-gradient(135deg,#d4e8d4,#b8d4c8);
  display:flex;flex-direction:column;align-items:center;justify-content:center;position:relative;overflow:hidden;}
.map-grid{position:absolute;inset:0;opacity:.3;
  background-image:linear-gradient(#888 1px,transparent 1px),linear-gradient(90deg,#888 1px,transparent 1px);
  background-size:40px 40px;}
.map-pin{position:absolute;display:flex;flex-direction:column;align-items:center;cursor:pointer;}
.pin-dot{width:32px;height:32px;border-radius:50% 50% 50% 0;transform:rotate(-45deg);
  background:var(--g);display:flex;align-items:center;justify-content:center;border:2px solid var(--white);}
.pin-dot i{transform:rotate(45deg);font-size:14px;color:#fff;}
.pin-label{font-size:9px;background:var(--white);padding:2px 5px;border-radius:4px;
  margin-top:4px;font-weight:600;color:var(--gd);white-space:nowrap;border:.5px solid var(--border);}
.map-legend{padding:10px 12px;background:var(--white);border-top:.5px solid var(--border);}
.map-legend p{font-size:11px;color:var(--muted);}

/* ── PROFILE ── */
.profile-body{flex:1;overflow-y:auto;padding-bottom:72px;}
.profile-header{padding:20px 16px;text-align:center;border-bottom:.5px solid var(--border);}
.profile-avatar{width:64px;height:64px;border-radius:50%;background:var(--gl);
  display:flex;align-items:center;justify-content:center;font-size:24px;
  font-weight:700;color:var(--gd);margin:0 auto 8px;}
.profile-name{font-size:16px;font-weight:700;color:var(--text);}
.profile-sub{font-size:11px;color:var(--muted);margin-top:2px;}
.profile-stars{display:flex;align-items:center;justify-content:center;gap:2px;margin-top:6px;}
.profile-stars i{font-size:16px;color:var(--star);}
.profile-stars span{font-size:12px;color:var(--muted);}
.green-badge{display:inline-flex;align-items:center;gap:4px;padding:4px 10px;
  border-radius:12px;background:var(--gl);color:var(--gd);font-size:11px;
  font-weight:600;margin-top:6px;}
.profile-stats{display:grid;grid-template-columns:1fr 1fr 1fr;gap:1px;
  border-top:.5px solid var(--border);border-bottom:.5px solid var(--border);}
.stat-box{padding:12px;text-align:center;}
.stat-num{font-size:18px;font-weight:700;color:var(--g);}
.stat-lbl{font-size:10px;color:var(--muted);}
.my-products{padding:12px 14px;}
.section-title{font-size:13px;font-weight:600;color:var(--text);margin-bottom:10px;}
.my-pcard{display:flex;align-items:center;gap:10px;padding:8px;
  border-radius:12px;border:.5px solid var(--border);margin-bottom:6px;background:var(--white);}
.my-pcard-img{width:44px;height:44px;border-radius:10px;display:flex;
  align-items:center;justify-content:center;font-size:22px;flex-shrink:0;}
.my-pcard-info{flex:1;}
.my-pcard-name{font-size:12px;font-weight:600;color:var(--text);}
.my-pcard-meta{font-size:10px;color:var(--muted);}
.status-toggle{padding:4px 8px;border-radius:8px;border:.5px solid var(--border);
  font-size:10px;cursor:pointer;font-family:inherit;background:var(--white);}
.status-avail{color:var(--gd);border-color:var(--g);}
.status-unavail{color:var(--red);border-color:var(--red);}

/* ── NOTIFS ── */
.notif-list{flex:1;overflow-y:auto;padding:10px 12px;display:flex;flex-direction:column;gap:6px;}
.notif-item{display:flex;align-items:flex-start;gap:10px;padding:10px;
  border-radius:12px;border:.5px solid var(--border);background:var(--white);}
.notif-item.unread-bg{background:var(--gl);border-color:var(--g);}
.notif-icon{width:32px;height:32px;border-radius:50%;display:flex;align-items:center;
  justify-content:center;flex-shrink:0;}
.ni-g{background:var(--gl);}
.ni-p{background:var(--pl);}
.ni-a{background:#faeeda;}
.notif-txt{flex:1;}
.notif-main{font-size:12px;color:var(--text);line-height:1.4;}
.notif-time{font-size:10px;color:var(--muted);margin-top:2px;}

/* ── TOAST ── */
.toast{display:none;position:absolute;bottom:80px;left:50%;transform:translateX(-50%);
  background:var(--gd);color:#fff;padding:8px 16px;border-radius:18px;
  font-size:11px;white-space:nowrap;z-index:10;
  animation:fio 2.5s forwards;}
@keyframes fio{0%{opacity:0;transform:translateX(-50%) translateY(6px)}
  15%{opacity:1;transform:translateX(-50%) translateY(0)}75%{opacity:1}100%{opacity:0}}

/* ── BACK ROW ── */
.back-row{display:flex;align-items:center;gap:8px;padding:12px 14px 8px;
  border-bottom:.5px solid var(--border);}
.back-btn{background:none;border:none;cursor:pointer;font-size:18px;color:var(--text);font-family:inherit;}
.back-title{font-size:14px;font-weight:600;color:var(--text);}
</style>

<h2 class="sr-only">Prototipo RECYCLE — Product Backlog HU1–HU13</h2>

<div class="wrap">
<div class="tab-bar">
  <button class="tab" onclick="go('login')">HU1-2 Registro/Login</button>
  <button class="tab" onclick="go('feed')">HU4-5 Feed</button>
  <button class="tab" onclick="go('publish')">HU3 Publicar</button>
  <button class="tab" onclick="go('chat-list')">HU6 Chat</button>
  <button class="tab" onclick="go('map')">HU8 Mapa</button>
  <button class="tab" onclick="go('notifs')">HU9 Notific.</button>
  <button class="tab" onclick="go('profile')">HU7-13 Perfil</button>
</div>

<div class="phone">

<!-- ══ HU1 REGISTRO ══ -->
<div class="screen" id="s-register">
  <div class="auth-bg">
    <div class="auth-logo">♻ RECYCLE</div>
    <div class="auth-tag">Economía circular para todos</div>
    <div class="auth-card">
      <div class="auth-title">Crear cuenta</div>
      <div class="auth-sub">Únete a la comunidad</div>
      <div id="reg-err" class="err-msg">Completa todos los campos correctamente.</div>
      <div class="flabel">Nombre completo</div>
      <div class="finput"><i class="ti ti-user" aria-hidden="true"></i><input type="text" id="reg-name" placeholder="Tu nombre"></div>
      <div class="flabel">Email</div>
      <div class="finput"><i class="ti ti-mail" aria-hidden="true"></i><input type="email" id="reg-email" placeholder="tu@email.com"></div>
      <div class="flabel">Contraseña</div>
      <div class="finput"><i class="ti ti-lock" aria-hidden="true"></i><input type="password" id="reg-pass" placeholder="Mínimo 6 caracteres"></div>
      <div class="flabel">Confirmar contraseña</div>
      <div class="finput"><i class="ti ti-lock-check" aria-hidden="true"></i><input type="password" id="reg-pass2" placeholder="Repite tu contraseña"></div>
      <button class="pbtn purple" onclick="doRegister()">Crear cuenta</button>
      <div class="auth-foot">¿Ya tienes cuenta? <a onclick="go('login')">Inicia sesión</a></div>
    </div>
  </div>
</div>

<!-- ══ HU2 LOGIN ══ -->
<div class="screen on" id="s-login">
  <div class="auth-bg">
    <div class="auth-logo">♻ RECYCLE</div>
    <div class="auth-tag">Economía circular para todos</div>
    <div class="auth-card">
      <div class="auth-title">Iniciar Sesión</div>
      <div class="auth-sub">Bienvenido de nuevo</div>
      <div id="login-err" class="err-msg">Credenciales incorrectas. Intenta de nuevo.</div>
      <button class="g-btn"><i class="ti ti-brand-google" aria-hidden="true"></i> Continuar con Google</button>
      <div class="divider"><div class="dline"></div><span class="dtxt">O continúa con email</span><div class="dline"></div></div>
      <div class="flabel">Email</div>
      <div class="finput"><i class="ti ti-mail" aria-hidden="true"></i><input type="email" id="l-email" placeholder="tu@email.com" value="usuario@recycle.co"></div>
      <div class="flabel">Contraseña</div>
      <div class="finput"><i class="ti ti-lock" aria-hidden="true"></i><input type="password" id="l-pass" placeholder="••••••••" value="123456"></div>
      <div class="forgot">¿Olvidaste tu contraseña?</div>
      <button class="pbtn purple" onclick="doLogin()">Iniciar Sesión</button>
      <div class="auth-foot">¿No tienes cuenta? <a onclick="go('register')">Regístrate</a></div>
    </div>
  </div>
</div>

<!-- ══ HU4+HU5 FEED ══ -->
<div class="screen" id="s-feed">
  <div class="topbar">
    <button class="icon-btn" aria-label="Menú"><i class="ti ti-menu-2"></i></button>
    <span class="topbar-logo">RECYCLE</span>
    <button class="icon-btn" onclick="go('notifs')" aria-label="Notificaciones" style="position:relative">
      <i class="ti ti-bell"></i><span class="notif-dot"></span>
    </button>
  </div>
  <div class="search-bar">
    <i class="ti ti-search" aria-hidden="true"></i>
    <input type="text" placeholder="Buscar productos..." id="feed-search" oninput="filterFeed()">
  </div>
  <div class="cat-scroll" id="cat-row"></div>
  <div class="pgrid" id="pgrid"></div>
  <nav class="bnav">
    <div class="bitem on" onclick="go('feed')"><i class="ti ti-home"></i><span>Inicio</span></div>
    <div class="bitem" onclick="go('map')"><i class="ti ti-map-pin"></i><span>Mapa</span></div>
    <div class="bupload" onclick="go('publish')"><i class="ti ti-upload"></i></div>
    <div class="bitem" onclick="go('chat-list')"><i class="ti ti-message"></i><span>Chat</span></div>
    <div class="bitem" onclick="go('profile')"><i class="ti ti-user"></i><span>Perfil</span></div>
  </nav>
</div>

<!-- ══ HU3 PUBLICAR ══ -->
<div class="screen" id="s-publish">
  <div class="back-row">
    <button class="back-btn" onclick="go('feed')"><i class="ti ti-arrow-left"></i></button>
    <span class="back-title">Publicar producto</span>
    <span class="hu-badge must" style="margin-left:auto">HU3 Must</span>
  </div>
  <div class="pub-body">
    <div class="flabel">Nombre del producto *</div>
    <input class="pinput" type="text" placeholder="Ej: Botellas de vidrio reutilizables" id="p-name">
    <div class="flabel">Descripción *</div>
    <textarea class="pinput" placeholder="Estado, características, motivo de venta/donación..." id="p-desc"></textarea>
    <div class="flabel">Precio (COP) — pon 0 si es donación</div>
    <input class="pinput" type="number" placeholder="0" min="0" id="p-price">
    <div class="flabel">Categoría *</div>
    <select class="pselect" id="p-cat">
      <option value="">Selecciona una categoría</option>
      <option>Botellas y envases</option>
      <option>Papel y cartón</option>
      <option>Metales</option>
      <option>Plásticos</option>
      <option>Muebles y hogar</option>
      <option>Electrónicos</option>
      <option>Ropa y textiles</option>
      <option>Plantas y macetas</option>
      <option>Otros</option>
    </select>
    <div class="flabel">Tipo de transacción *</div>
    <div class="type-row">
      <button class="type-opt on" onclick="setType(this,'Venta')">💰 Venta</button>
      <button class="type-opt" onclick="setType(this,'Donación')">🎁 Donación</button>
      <button class="type-opt" onclick="setType(this,'Trueque')">🔄 Trueque</button>
    </div>
    <div class="img-zone" onclick="document.getElementById('file-in').click()">
      <i class="ti ti-camera" aria-hidden="true"></i>
      <span>Subir imagen (máx. 3 fotos)</span>
      <input type="file" id="file-in" accept="image/*" style="display:none" onchange="previewImg(event)">
    </div>
    <div id="img-prev" style="display:none">
      <img id="prev-img" src="" alt="Vista previa" style="width:100%;border-radius:10px">
    </div>
    <button class="pbtn green" onclick="publishProd()">
      <i class="ti ti-plant-2" aria-hidden="true"></i> PUBLICAR PRODUCTO
    </button>
  </div>
  <div class="toast" id="pub-toast">✅ ¡Producto publicado exitosamente!</div>
</div>

<!-- ══ HU6 CHAT LIST ══ -->
<div class="screen" id="s-chat-list">
  <div class="topbar">
    <button class="back-btn" onclick="go('feed')"><i class="ti ti-arrow-left"></i></button>
    <span class="topbar-title">Mensajes</span>
    <span class="hu-badge should">HU6 Must</span>
  </div>
  <div class="chat-list">
    <div class="chat-item" onclick="go('chat-open')">
      <div class="avatar">RC</div>
      <div class="chat-info">
        <div class="chat-name">Roberto C. <span style="font-size:10px;color:var(--muted)">· Botellas reutilizables</span></div>
        <div class="chat-preview">¿Sigue disponible el producto?</div>
      </div>
      <div style="display:flex;flex-direction:column;align-items:flex-end;gap:4px">
        <span class="chat-time">10:32</span>
        <span class="unread">2</span>
      </div>
    </div>
    <div class="chat-item" onclick="go('chat-open')">
      <div class="avatar" style="background:var(--pl);color:var(--pd)">AL</div>
      <div class="chat-info">
        <div class="chat-name">Ana L. <span style="font-size:10px;color:var(--muted)">· Macetas</span></div>
        <div class="chat-preview">Perfecto, nos vemos mañana</div>
      </div>
      <span class="chat-time">Ayer</span>
    </div>
    <div class="chat-item" onclick="go('chat-open')">
      <div class="avatar" style="background:#faeeda;color:#854f0b">PM</div>
      <div class="chat-info">
        <div class="chat-name">Pedro M. <span style="font-size:10px;color:var(--muted)">· Estantería</span></div>
        <div class="chat-preview">¿Aceptas trueque por libros?</div>
      </div>
      <span class="chat-time">Lun</span>
    </div>
  </div>
  <nav class="bnav">
    <div class="bitem" onclick="go('feed')"><i class="ti ti-home"></i><span>Inicio</span></div>
    <div class="bitem" onclick="go('map')"><i class="ti ti-map-pin"></i><span>Mapa</span></div>
    <div class="bupload" onclick="go('publish')"><i class="ti ti-upload"></i></div>
    <div class="bitem on"><i class="ti ti-message"></i><span>Chat</span></div>
    <div class="bitem" onclick="go('profile')"><i class="ti ti-user"></i><span>Perfil</span></div>
  </nav>
</div>

<!-- chat abierto -->
<div class="screen" id="s-chat-open">
  <div class="topbar">
    <button class="back-btn" onclick="go('chat-list')"><i class="ti ti-arrow-left"></i></button>
    <div style="display:flex;align-items:center;gap:8px">
      <div class="avatar" style="width:28px;height:28px;font-size:11px">RC</div>
      <div><div style="font-size:13px;font-weight:600">Roberto C.</div>
      <div style="font-size:10px;color:var(--muted)">Botellas reutilizables</div></div>
    </div>
    <button class="icon-btn"><i class="ti ti-dots-vertical"></i></button>
  </div>
  <div class="chat-msgs" id="chat-msgs">
    <div class="msg them">Hola, ¿el producto sigue disponible?<div class="msg-time">10:30</div></div>
    <div class="msg me">Sí, está disponible. ¿Te interesa?<div class="msg-time">10:31</div></div>
    <div class="msg them">¿Cuál es tu precio mínimo?<div class="msg-time">10:32</div></div>
  </div>
  <div class="chat-input-bar">
    <input type="text" id="chat-in" placeholder="Escribe un mensaje..." onkeypress="if(event.key==='Enter')sendMsg()">
    <button class="send-btn" onclick="sendMsg()"><i class="ti ti-send"></i></button>
  </div>
</div>

<!-- ══ HU8 MAPA ══ -->
<div class="screen" id="s-map">
  <div class="topbar">
    <button class="back-btn" onclick="go('feed')"><i class="ti ti-arrow-left"></i></button>
    <span class="topbar-title">Productos cercanos</span>
    <span class="hu-badge should">HU8 Should</span>
  </div>
  <div class="map-view">
    <div class="map-placeholder">
      <div class="map-grid"></div>
      <div class="map-pin" style="top:35%;left:45%">
        <div class="pin-dot"><i class="ti ti-home" style="color:#fff;font-size:14px;transform:rotate(45deg)"></i></div>
        <div class="pin-label">📍 Tú</div>
      </div>
      <div class="map-pin" style="top:22%;left:28%" onclick="showMapPin('Botellas reutilizables — Roberto C. · 1.5km')">
        <div class="pin-dot" style="background:var(--p)"><i class="ti ti-recycle" style="color:#fff;font-size:13px;transform:rotate(45deg)"></i></div>
        <div class="pin-label">🍶 1.5km</div>
      </div>
      <div class="map-pin" style="top:55%;left:65%" onclick="showMapPin('Macetas con plantas — Ana L. · 0.8km')">
        <div class="pin-dot" style="background:var(--amber)"><i class="ti ti-plant-2" style="color:#fff;font-size:13px;transform:rotate(45deg)"></i></div>
        <div class="pin-label">🪴 0.8km</div>
      </div>
      <div class="map-pin" style="top:70%;left:30%" onclick="showMapPin('Contenedores metálicos — Carlos R. · 2.5km')">
        <div class="pin-dot" style="background:#E24B4A"><i class="ti ti-box" style="color:#fff;font-size:13px;transform:rotate(45deg)"></i></div>
        <div class="pin-label">🥫 2.5km</div>
      </div>
      <div id="map-popup" style="display:none;position:absolute;bottom:10px;left:10px;right:10px;
        background:var(--white);border-radius:12px;padding:10px;border:.5px solid var(--border);font-size:12px;color:var(--text)"></div>
    </div>
    <div class="map-legend"><p style="font-size:11px;color:var(--muted)">📍 Radio máx. 20 km · Toca un pin para ver detalles</p></div>
  </div>
  <nav class="bnav">
    <div class="bitem" onclick="go('feed')"><i class="ti ti-home"></i><span>Inicio</span></div>
    <div class="bitem on"><i class="ti ti-map-pin"></i><span>Mapa</span></div>
    <div class="bupload" onclick="go('publish')"><i class="ti ti-upload"></i></div>
    <div class="bitem" onclick="go('chat-list')"><i class="ti ti-message"></i><span>Chat</span></div>
    <div class="bitem" onclick="go('profile')"><i class="ti ti-user"></i><span>Perfil</span></div>
  </nav>
</div>

<!-- ══ HU9 NOTIFICACIONES ══ -->
<div class="screen" id="s-notifs">
  <div class="topbar">
    <button class="back-btn" onclick="go('feed')"><i class="ti ti-arrow-left"></i></button>
    <span class="topbar-title">Notificaciones</span>
    <span class="hu-badge could">HU9 Could</span>
  </div>
  <div class="notif-list">
    <div class="notif-item unread-bg">
      <div class="notif-icon ni-p"><i class="ti ti-message" style="color:var(--pd);font-size:16px"></i></div>
      <div class="notif-txt">
        <div class="notif-main"><b>Roberto C.</b> te envió un mensaje sobre <b>Botellas reutilizables</b></div>
        <div class="notif-time">Hace 5 min</div>
      </div>
    </div>
    <div class="notif-item unread-bg">
      <div class="notif-icon ni-a"><i class="ti ti-star" style="color:var(--amber);font-size:16px"></i></div>
      <div class="notif-txt">
        <div class="notif-main"><b>Ana L.</b> te calificó con ⭐ 5.0 después del intercambio</div>
        <div class="notif-time">Hace 30 min</div>
      </div>
    </div>
    <div class="notif-item">
      <div class="notif-icon ni-g"><i class="ti ti-tag" style="color:var(--gd);font-size:16px"></i></div>
      <div class="notif-txt">
        <div class="notif-main">Nuevo producto en tu categoría: <b>Estantería organizadora</b></div>
        <div class="notif-time">Hace 2 horas</div>
      </div>
    </div>
    <div class="notif-item">
      <div class="notif-icon ni-g"><i class="ti ti-check" style="color:var(--gd);font-size:16px"></i></div>
      <div class="notif-txt">
        <div class="notif-main">Tu producto <b>Ropa vintage</b> fue marcado como no disponible</div>
        <div class="notif-time">Ayer</div>
      </div>
    </div>
  </div>
  <nav class="bnav">
    <div class="bitem" onclick="go('feed')"><i class="ti ti-home"></i><span>Inicio</span></div>
    <div class="bitem" onclick="go('map')"><i class="ti ti-map-pin"></i><span>Mapa</span></div>
    <div class="bupload" onclick="go('publish')"><i class="ti ti-upload"></i></div>
    <div class="bitem" onclick="go('chat-list')"><i class="ti ti-message"></i><span>Chat</span></div>
    <div class="bitem on" onclick="go('profile')"><i class="ti ti-user"></i><span>Perfil</span></div>
  </nav>
</div>

<!-- ══ HU7+HU13 PERFIL ══ -->
<div class="screen" id="s-profile">
  <div class="topbar">
    <button class="back-btn" onclick="go('feed')"><i class="ti ti-arrow-left"></i></button>
    <span class="topbar-title">Mi perfil</span>
    <span class="hu-badge should" style="margin-left:auto">HU7·HU13</span>
  </div>
  <div class="profile-body">
    <div class="profile-header">
      <div class="profile-avatar">MR</div>
      <div class="profile-name" id="prof-name">María Rodríguez</div>
      <div class="profile-sub">Palmira, Valle · Miembro desde 2024</div>
      <div class="profile-stars">
        <i class="ti ti-star-filled"></i><i class="ti ti-star-filled"></i>
        <i class="ti ti-star-filled"></i><i class="ti ti-star-filled"></i>
        <i class="ti ti-star-half-filled"></i>
        <span>4.8 (23 reseñas)</span>
      </div>
      <div><span class="green-badge"><i class="ti ti-leaf" style="font-size:13px"></i> Perfil verde · 15 reciclajes</span></div>
    </div>
    <div class="profile-stats">
      <div class="stat-box"><div class="stat-num">12</div><div class="stat-lbl">Publicados</div></div>
      <div class="stat-box"><div class="stat-num">8</div><div class="stat-lbl">Intercambiados</div></div>
      <div class="stat-box"><div class="stat-num">23 kg</div><div class="stat-lbl">CO₂ evitado</div></div>
    </div>
    <div class="my-products">
      <div class="section-title">Mis publicaciones <span class="hu-badge could">HU13</span></div>
      <div id="my-prods-list"></div>
    </div>
  </div>
  <nav class="bnav">
    <div class="bitem" onclick="go('feed')"><i class="ti ti-home"></i><span>Inicio</span></div>
    <div class="bitem" onclick="go('map')"><i class="ti ti-map-pin"></i><span>Mapa</span></div>
    <div class="bupload" onclick="go('publish')"><i class="ti ti-upload"></i></div>
    <div class="bitem" onclick="go('chat-list')"><i class="ti ti-message"></i><span>Chat</span></div>
    <div class="bitem on"><i class="ti ti-user"></i><span>Perfil</span></div>
  </nav>
</div>

</div><!-- phone -->
</div><!-- wrap -->

<script>
const CATS = ['Todos','Botellas','Metales','Plantas','Muebles','Ropa','Papel','Electrónicos'];
const PRODUCTS = [
  {name:'Botellas reutilizables',seller:'Roberto C.',dist:'1.5 km',stars:4.8,emoji:'🍶',bg:'#E1F5EE',cat:'Botellas',type:'Venta',avail:true},
  {name:'Contenedores metálicos',seller:'Carlos R.',dist:'2.5 km',stars:4.9,emoji:'🥫',bg:'#E6F1FB',cat:'Metales',type:'Trueque',avail:true},
  {name:'Macetas con plantas',seller:'Ana L.',dist:'0.8 km',stars:5.0,emoji:'🪴',bg:'#EAF3DE',cat:'Plantas',type:'Donación',avail:true},
  {name:'Estantería organizadora',seller:'Pedro M.',dist:'3.1 km',stars:4.6,emoji:'🗂️',bg:'#FAEEDA',cat:'Muebles',type:'Venta',avail:true},
  {name:'Ropa vintage',seller:'Laura P.',dist:'2.0 km',stars:4.5,emoji:'👗',bg:'#FBEAF0',cat:'Ropa',type:'Donación',avail:false},
  {name:'Libros usados',seller:'María G.',dist:'1.2 km',stars:4.7,emoji:'📚',bg:'#EEEDFE',cat:'Papel',type:'Trueque',avail:true},
];
let extraProds = [];
let curCat = 'Todos';
let pubType = 'Venta';

const typeClass = {Venta:'type-v',Donación:'type-d',Trueque:'type-i'};

function go(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('on'));
  document.getElementById('s-'+id).classList.add('on');
  document.querySelectorAll('.tab').forEach((t,i)=>{
    const ids=['login','feed','publish','chat-list','map','notifs','profile'];
    t.classList.toggle('on',ids[i]===id);
  });
  if(id==='feed'){renderFeed();renderCats();}
  if(id==='profile'){renderMyProds();}
}

function renderCats(){
  const row=document.getElementById('cat-row');
  row.innerHTML=CATS.map(c=>`<button class="cat-chip${c===curCat?' on':''}" onclick="setCat('${c}')">${c}</button>`).join('');
}
function setCat(c){curCat=c;renderCats();filterFeed();}

function renderFeed(list){
  const all=[...PRODUCTS,...extraProds];
  const q=(document.getElementById('feed-search')||{}).value||'';
  let shown=all.filter(p=>{
    const matchQ=p.name.toLowerCase().includes(q.toLowerCase());
    const matchC=curCat==='Todos'||p.cat===curCat;
    return matchQ&&matchC;
  });
  const grid=document.getElementById('pgrid');
  if(!shown.length){grid.innerHTML='<div style="grid-column:1/-1;text-align:center;padding:20px;color:var(--muted);font-size:12px">Sin resultados</div>';return;}
  grid.innerHTML=shown.map(p=>`
    <div class="pcard${p.avail?'':' unavail'}">
      <div class="pcard-img" style="background:${p.bg}">${p.emoji}</div>
      <div class="pcard-body">
        <div class="pcard-name">${p.name}</div>
        <div class="pcard-meta">${p.seller} · ${p.dist}</div>
        <div class="pcard-row">
          <div class="stars"><i class="ti ti-star-filled"></i> ${p.stars.toFixed(1)}</div>
          ${p.avail?`<span class="pcard-type ${typeClass[p.type]||'type-v'}">${p.type}</span>`:'<span class="unavail-tag">No disponible</span>'}
        </div>
      </div>
    </div>`).join('');
}
function filterFeed(){renderFeed();}

function doLogin(){
  const e=document.getElementById('l-email').value;
  const p=document.getElementById('l-pass').value;
  const err=document.getElementById('login-err');
  if(!e||!p){err.style.display='block';return;}
  err.style.display='none';
  go('feed');
}
function doRegister(){
  const n=document.getElementById('reg-name').value;
  const e=document.getElementById('reg-email').value;
  const p=document.getElementById('reg-pass').value;
  const p2=document.getElementById('reg-pass2').value;
  const err=document.getElementById('reg-err');
  if(!n||!e||!p||p!==p2){err.style.display='block';return;}
  err.style.display='none';
  document.getElementById('prof-name').textContent=n;
  go('feed');
}

const emojis={'Botellas y envases':'🍶','Papel y cartón':'📚','Metales':'🥫','Plásticos':'🧴','Muebles y hogar':'🗂️','Electrónicos':'💡','Ropa y textiles':'👗','Plantas y macetas':'🪴','Otros':'♻️'};
const bgMap={'Botellas y envases':'#E1F5EE','Metales':'#E6F1FB','Plantas y macetas':'#EAF3DE','Muebles y hogar':'#FAEEDA','Ropa y textiles':'#FBEAF0','Papel y cartón':'#EEEDFE','Otros':'#F1EFE8','Plásticos':'#FCEBEB','Electrónicos':'#E6F1FB'};
const catMap={'Botellas y envases':'Botellas','Metales':'Metales','Plantas y macetas':'Plantas','Muebles y hogar':'Muebles','Ropa y textiles':'Ropa','Papel y cartón':'Papel','Plásticos':'Papel','Electrónicos':'Electrónicos','Otros':'Papel'};

function setType(btn,t){pubType=t;document.querySelectorAll('.type-opt').forEach(b=>b.classList.remove('on'));btn.classList.add('on');}
function previewImg(e){const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>{document.getElementById('prev-img').src=ev.target.result;document.getElementById('img-prev').style.display='block';};r.readAsDataURL(f);}

function publishProd(){
  const n=document.getElementById('p-name').value.trim();
  const d=document.getElementById('p-desc').value.trim();
  const c=document.getElementById('p-cat').value;
  if(!n||!d||!c){alert('Completa nombre, descripción y categoría.');return;}
  const price=parseInt(document.getElementById('p-price').value)||0;
  extraProds.unshift({name:n,seller:'Tú',dist:'0.0 km',stars:5.0,emoji:emojis[c]||'♻️',bg:bgMap[c]||'#E1F5EE',cat:catMap[c]||'Papel',type:pubType,avail:true,mine:true});
  document.getElementById('p-name').value='';document.getElementById('p-desc').value='';
  document.getElementById('p-price').value='';document.getElementById('p-cat').value='';
  document.getElementById('img-prev').style.display='none';document.getElementById('file-in').value='';
  const t=document.getElementById('pub-toast');t.style.display='block';
  setTimeout(()=>{t.style.display='none';go('feed');},2500);
}

function renderMyProds(){
  const all=[...PRODUCTS,...extraProds];
  const mine=all.filter((_,i)=>i<3).concat(extraProds);
  const uniq=[{name:'Botellas reutilizables',emoji:'🍶',bg:'#E1F5EE',type:'Venta',avail:true},
               {name:'Ropa vintage',emoji:'👗',bg:'#FBEAF0',type:'Donación',avail:false},
               ...extraProds];
  const el=document.getElementById('my-prods-list');
  el.innerHTML=uniq.map((p,i)=>`
    <div class="my-pcard">
      <div class="my-pcard-img" style="background:${p.bg}">${p.emoji}</div>
      <div class="my-pcard-info">
        <div class="my-pcard-name">${p.name}</div>
        <div class="my-pcard-meta">${p.type} · ${p.avail?'Disponible':'No disponible'}</div>
      </div>
      <button class="status-toggle ${p.avail?'status-avail':'status-unavail'}"
        onclick="toggleStatus(this,${i})">${p.avail?'Disponible':'No disp.'}</button>
    </div>`).join('');
}

let myProdsData=[{avail:true},{avail:false}];
function toggleStatus(btn,i){
  const isAvail=btn.textContent.trim()==='Disponible';
  btn.textContent=isAvail?'No disp.':'Disponible';
  btn.className='status-toggle '+(isAvail?'status-unavail':'status-avail');
  const row=btn.closest('.my-pcard');
  row.querySelector('.my-pcard-meta').textContent=
    row.querySelector('.my-pcard-meta').textContent.replace(/Disponible|No disponible/,isAvail?'No disponible':'Disponible');
}

function sendMsg(){
  const inp=document.getElementById('chat-in');
  const txt=inp.value.trim();
  if(!txt)return;
  const msgs=document.getElementById('chat-msgs');
  const d=document.createElement('div');
  d.className='msg me';
  const now=new Date();
  d.innerHTML=txt+'<div class="msg-time">'+now.getHours()+':'+String(now.getMinutes()).padStart(2,'0')+'</div>';
  msgs.appendChild(d);
  inp.value='';
  msgs.scrollTop=msgs.scrollHeight;
  setTimeout(()=>{
    const r=document.createElement('div');
    r.className='msg them';
    r.innerHTML='Entendido, te confirmo en un momento 👍<div class="msg-time">'+now.getHours()+':'+String(now.getMinutes()+1).padStart(2,'0')+'</div>';
    msgs.appendChild(r);msgs.scrollTop=msgs.scrollHeight;
  },1200);
}

function showMapPin(txt){
  const p=document.getElementById('map-popup');
  p.style.display='block';p.textContent='📦 '+txt;
  setTimeout(()=>p.style.display='none',3000);
}

renderCats();renderFeed();renderMyProds();
</script>
