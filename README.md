# Recepcion-de-cargas
Recepcion de cargas
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Recepción de Cargas</title>
<style>
  :root{
    --bg:#ffffff; --surface:#f7f7f7; --surface-2:#efefef; --border:#e0e0e0;
    --text:#18181b; --text-muted:#6b6b6f; --text-soft:#98989c;
    --line:#e4e4e7; --accent-red:#c0272d; --accent-red-bg:#fbe9e9; --accent-red-dark:#7a1a1e;
    --primary:#9a2226; --primary-hover:#7d1b1e; --on-primary:#ffffff;
    --seg-done:#d9a3a4; --seg-current:#c0272d;
    --gray-1:#3f3f42; --gray-2:#6b6b6f; --gray-3:#98989c;
    --shadow: 0 1px 2px rgba(0,0,0,0.04);
    --radius:10px;
    --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    --mono: "SF Mono", SFMono-Regular, ui-monospace, Menlo, Consolas, monospace;
  }
  [data-theme="dark"]{
    --bg:#111113; --surface:#19191c; --surface-2:#202024; --border:#2a2a2e;
    --text:#f2f2f3; --text-muted:#a3a3a7; --text-soft:#717176;
    --line:#28282c; --accent-red:#e0484d; --accent-red-bg:#3a1517; --accent-red-dark:#f5a4a7;
    --primary:#c8464a; --primary-hover:#d8595d; --on-primary:#1a0a0a;
    --seg-done:#5c2325; --seg-current:#e0484d;
    --gray-1:#e4e4e6; --gray-2:#a3a3a7; --gray-3:#717176;
    --shadow: 0 1px 3px rgba(0,0,0,0.4);
  }
  *{box-sizing:border-box;}
  body{margin:0;font-family:var(--font);background:var(--bg);color:var(--text);
    -webkit-font-smoothing:antialiased;}
  ::selection{background:var(--accent-red-bg);color:var(--accent-red-dark);}
  .app{max-width:1240px;margin:0 auto;padding:20px 24px 60px;}

  /* HEADER */
  .topbar{display:flex;align-items:center;justify-content:space-between;gap:16px;
    padding-bottom:18px;margin-bottom:20px;border-bottom:1px solid var(--line);}
  .brand{display:flex;align-items:center;gap:12px;}
  .brand-mark{width:36px;height:36px;border-radius:8px;background:var(--primary);color:var(--on-primary);
    display:flex;align-items:center;justify-content:center;font-weight:700;font-size:14px;
    letter-spacing:-0.5px;flex-shrink:0;}
  .brand-text h1{font-size:16px;margin:0;font-weight:700;letter-spacing:-0.2px;}
  .brand-text p{font-size:12px;margin:1px 0 0;color:var(--text-muted);font-family:var(--mono);}
  .top-actions{display:flex;align-items:center;gap:10px;}
  .user-chip{display:flex;align-items:center;gap:6px;font-size:12.5px;color:var(--text-muted);
    background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:5px 10px 5px 6px;cursor:pointer;}
  .user-dot{width:18px;height:18px;border-radius:50%;background:var(--primary);color:var(--on-primary);
    font-size:9px;display:flex;align-items:center;justify-content:center;font-weight:700;flex-shrink:0;}
  .theme-btn{width:32px;height:32px;border-radius:50%;border:1px solid var(--border);background:var(--surface);
    display:flex;align-items:center;justify-content:center;cursor:pointer;color:var(--text);}
  .theme-btn:hover{background:var(--surface-2);}

  /* STATS */
  .stats{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin-bottom:22px;}
  .stat-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);
    padding:12px 14px;}
  .stat-card .n{font-size:22px;font-weight:700;font-family:var(--mono);letter-spacing:-0.5px;}
  .stat-card .l{font-size:11.5px;color:var(--text-muted);margin-top:2px;}
  .stat-card.alert{background:var(--accent-red-bg);border-color:var(--accent-red);}
  .stat-card.alert .n{color:var(--accent-red);}
  .stat-card.alert .l{color:var(--accent-red-dark);}

  /* TABS */
  .tabs{display:flex;gap:4px;margin-bottom:16px;border-bottom:1px solid var(--line);}
  .tab{padding:9px 14px;font-size:13.5px;font-weight:600;color:var(--text-muted);cursor:pointer;
    border-bottom:2px solid transparent;margin-bottom:-1px;}
  .tab.active{color:var(--text);border-bottom-color:var(--text);}
  .tab .badge{display:inline-block;margin-left:6px;background:var(--surface-2);color:var(--text-muted);
    font-size:10.5px;padding:1px 6px;border-radius:20px;font-family:var(--mono);}

  /* TOOLBAR */
  .toolbar{display:flex;align-items:center;gap:8px;margin-bottom:14px;flex-wrap:wrap;}
  .search-wrap{position:relative;flex:1;min-width:180px;}
  .search-wrap svg{position:absolute;left:10px;top:50%;transform:translateY(-50%);opacity:0.4;}
  input, select, textarea{font-family:var(--font);font-size:13.5px;color:var(--text);
    background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:8px 10px;outline:none;}
  input:focus, select:focus, textarea:focus{border-color:var(--gray-2);}
  .search-wrap input{width:100%;padding-left:32px;}
  select.filter{min-width:150px;}
  .btn{display:inline-flex;align-items:center;gap:6px;font-size:13px;font-weight:600;
    border-radius:8px;padding:8px 13px;cursor:pointer;border:1px solid var(--border);
    background:var(--surface);color:var(--text);white-space:nowrap;}
  .btn:hover{background:var(--surface-2);}
  .btn-dark{background:var(--primary);color:var(--on-primary);border-color:var(--primary);}
  .btn-dark:hover{background:var(--primary-hover);border-color:var(--primary-hover);}
  .btn-red{background:var(--accent-red);color:#fff;border-color:var(--accent-red);}
  .btn-red:hover{opacity:0.88;}
  .btn-ghost{background:transparent;border-color:transparent;}
  .btn-ghost:hover{background:var(--surface);}
  .btn-sm{padding:5px 9px;font-size:12px;}
  .btn:disabled{opacity:0.4;cursor:not-allowed;}

  /* TABLE */
  .table-wrap{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;}
  table{width:100%;border-collapse:collapse;font-size:13px;}
  thead th{text-align:left;font-size:10.5px;text-transform:uppercase;letter-spacing:0.04em;
    color:var(--text-soft);font-weight:700;padding:10px 12px;border-bottom:1px solid var(--line);
    background:var(--surface-2);}
  tbody td{padding:11px 12px;border-bottom:1px solid var(--line);vertical-align:middle;}
  tbody tr:last-child td{border-bottom:none;}
  tbody tr:hover{background:var(--surface-2);cursor:pointer;}
  .ref{font-family:var(--mono);font-weight:600;font-size:12.5px;}
  .prov{font-weight:500;}
  .muted{color:var(--text-muted);font-size:12px;}
  .empty{padding:60px 20px;text-align:center;color:var(--text-muted);}
  .empty svg{opacity:0.3;margin-bottom:10px;}
  .empty h3{margin:0 0 4px;color:var(--text);font-size:14px;}
  .empty p{margin:0 0 16px;font-size:13px;}

  /* progress pill (secuencia real de estados) */
  .progress{display:flex;align-items:center;gap:3px;}
  .progress .seg{width:14px;height:5px;border-radius:3px;background:var(--line);}
  .progress .seg.done{background:var(--seg-done);}
  .progress .seg.current{background:var(--seg-current);}
  .status-label{font-size:11.5px;font-weight:600;margin-top:3px;color:var(--text-muted);}

  .tag{display:inline-flex;align-items:center;gap:4px;font-size:11px;font-weight:700;
    padding:3px 8px;border-radius:20px;text-transform:uppercase;letter-spacing:0.02em;}
  .tag-red{background:var(--accent-red-bg);color:var(--accent-red-dark);}
  .tag-gray{background:var(--surface-2);color:var(--text-muted);}
  .tag-dot{width:6px;height:6px;border-radius:50%;background:currentColor;}

  /* MODAL */
  .overlay{position:fixed;inset:0;background:rgba(0,0,0,0.45);display:none;
    align-items:flex-start;justify-content:center;z-index:50;padding:40px 16px;overflow-y:auto;}
  .overlay.open{display:flex;}
  .modal{background:var(--bg);border-radius:14px;width:100%;max-width:640px;border:1px solid var(--border);
    box-shadow:0 10px 40px rgba(0,0,0,0.2);}
  .modal-head{display:flex;align-items:center;justify-content:space-between;padding:16px 20px;
    border-bottom:1px solid var(--line);}
  .modal-head h2{font-size:15px;margin:0;font-weight:700;}
  .modal-body{padding:18px 20px;max-height:70vh;overflow-y:auto;}
  .modal-foot{display:flex;align-items:center;justify-content:space-between;padding:14px 20px;
    border-top:1px solid var(--line);}
  .close-x{width:28px;height:28px;border-radius:50%;border:none;background:transparent;color:var(--text-muted);
    cursor:pointer;display:flex;align-items:center;justify-content:center;}
  .close-x:hover{background:var(--surface-2);}

  .fgrid{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
  .field{margin-bottom:14px;}
  .field.full{grid-column:1/-1;}
  .field label{display:block;font-size:11.5px;font-weight:700;color:var(--text-muted);
    text-transform:uppercase;letter-spacing:0.03em;margin-bottom:5px;}
  .field input, .field select, .field textarea{width:100%;}
  .field textarea{resize:vertical;min-height:56px;}
  .section-title{font-size:12px;font-weight:700;color:var(--text-soft);text-transform:uppercase;
    letter-spacing:0.04em;margin:20px 0 10px;padding-top:14px;border-top:1px solid var(--line);}
  .section-title:first-child{margin-top:0;padding-top:0;border-top:none;}
  .duration-box{background:var(--surface);border:1px dashed var(--border);border-radius:8px;
    padding:10px 12px;font-family:var(--mono);font-size:13px;display:flex;justify-content:space-between;
    align-items:center;margin-top:2px;}
  .duration-box .val{font-weight:700;}
  .incidence-pills{display:flex;gap:6px;flex-wrap:wrap;}
  .ipill{padding:7px 12px;border-radius:20px;font-size:12.5px;font-weight:600;border:1px solid var(--border);
    cursor:pointer;background:var(--surface);color:var(--text-muted);}
  .ipill.active{background:var(--accent-red);border-color:var(--accent-red);color:#fff;}
  .ipill.active.ok{background:var(--gray-1);border-color:var(--gray-1);}

  .citas-list{display:flex;flex-direction:column;gap:8px;}
  .cita-row{display:flex;align-items:center;gap:14px;background:var(--surface);border:1px solid var(--border);
    border-radius:10px;padding:12px 14px;}
  .cita-row.overdue{border-color:var(--accent-red);background:var(--accent-red-bg);}
  .cita-date{font-family:var(--mono);font-size:13px;font-weight:700;min-width:118px;}
  .cita-row.overdue .cita-date{color:var(--accent-red-dark);}
  .cita-mid{flex:1;}
  .cita-mid .p{font-weight:600;font-size:13.5px;}
  .cita-mid .r{font-size:11.5px;color:var(--text-muted);font-family:var(--mono);}

  .toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:var(--primary);
    color:var(--on-primary);padding:10px 18px;border-radius:8px;font-size:13px;font-weight:600;z-index:100;
    opacity:0;pointer-events:none;transition:opacity 0.2s, transform 0.2s;box-shadow:0 6px 20px rgba(0,0,0,0.2);}
  .toast.show{opacity:1;transform:translateX(-50%) translateY(-4px);}

  .import-drop{border:1.5px dashed var(--border);border-radius:10px;padding:24px;text-align:center;
    color:var(--text-muted);font-size:13px;margin-bottom:12px;}
  .import-drop input{display:block;margin:10px auto 0;}
  .csv-preview{max-height:200px;overflow:auto;font-family:var(--mono);font-size:11px;
    background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:8px;white-space:pre;}

  @media (max-width:800px){
    .stats{grid-template-columns:repeat(2,1fr);}
    .fgrid{grid-template-columns:1fr;}
    table{font-size:12px;}
    thead th:nth-child(5), tbody td:nth-child(5){display:none;}
  }
</style>
</head>
<body>
<div class="app" id="app"></div>
<div class="toast" id="toast"></div>
<script>
/* ---------- Config ---------- */
const ESTADOS = ["Tránsito","Pendiente descarga","En puerto","A recibir","En proceso de recepción","Completa"];
const INCIDENCIAS = ["Ninguna","Faltante","Sobrante","Avería"];
const STORAGE_KEY = "cargas_data_v1";
const THEME_KEY = "theme_pref";
const USER_KEY = "user_name";

let state = {
  cargas: [],
  tab: "cargas",
  search: "",
  filterEstado: "",
  filterIncidencia: "",
  theme: "light",
  userName: "",
  editingId: null,
};

/* ---------- Storage helpers ---------- */
async function loadAll(){
  try{
    const r = await window.storage.get(STORAGE_KEY, true);
    state.cargas = r && r.value ? JSON.parse(r.value) : [];
  }catch(e){ state.cargas = []; }
  try{
    const t = await window.storage.get(THEME_KEY, false);
    state.theme = t && t.value ? t.value : "light";
  }catch(e){ state.theme = "light"; }
  try{
    const u = await window.storage.get(USER_KEY, false);
    state.userName = u && u.value ? u.value : "";
  }catch(e){ state.userName = ""; }
}

async function saveCargas(){
  try{
    await window.storage.set(STORAGE_KEY, JSON.stringify(state.cargas), true);
  }catch(e){ showToast("No se pudo guardar. Intenta de nuevo."); }
}
async function saveTheme(){ try{ await window.storage.set(THEME_KEY, state.theme, false); }catch(e){} }
async function saveUser(){ try{ await window.storage.set(USER_KEY, state.userName, false); }catch(e){} }

/* ---------- Utils ---------- */
function uid(){ return Date.now().toString(36) + Math.random().toString(36).slice(2,7); }
function esc(s){ return (s==null?"":String(s)).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c])); }
function initials(name){
  if(!name) return "?";
  const parts = name.trim().split(/\s+/);
  return (parts[0][0] + (parts[1]?parts[1][0]:"")).toUpperCase();
}
function combineDT(fecha, hora){
  if(!fecha) return null;
  const d = new Date(fecha + "T" + (hora || "00:00") + ":00");
  return isNaN(d.getTime()) ? null : d;
}
function fmtDT(fecha, hora){
  if(!fecha) return "—";
  return fecha.slice(5).replace("-","/") + (hora ? " · " + hora : "");
}
function fmtDuration(ms){
  if(ms == null || ms < 0) return "—";
  const totalMin = Math.round(ms/60000);
  const d = Math.floor(totalMin/1440);
  const h = Math.floor((totalMin%1440)/60);
  const m = totalMin%60;
  let out = "";
  if(d>0) out += d + "d ";
  if(h>0 || d>0) out += h + "h ";
  out += m + "m";
  return out.trim();
}
function computeDuration(c){
  const a = combineDT(c.llegada_fecha, c.llegada_hora);
  const s = combineDT(c.salida_fecha, c.salida_hora);
  if(!a || !s) return null;
  return s.getTime() - a.getTime();
}
function showToast(msg){
  const t = document.getElementById("toast");
  t.textContent = msg;
  t.classList.add("show");
  clearTimeout(showToast._tid);
  showToast._tid = setTimeout(()=> t.classList.remove("show"), 2400);
}
function todayISO(){ return new Date().toISOString().slice(0,10); }
function nowHM(){ const d=new Date(); return String(d.getHours()).padStart(2,"0")+":"+String(d.getMinutes()).padStart(2,"0"); }

/* ---------- Icons (inline svg, minimal) ---------- */
const ICONS = {
  sun: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/></svg>',
  moon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M20 14.5A8.5 8.5 0 1 1 9.5 4a7 7 0 0 0 10.5 10.5z"/></svg>',
  search: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></svg>',
  plus: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>',
  upload: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M12 16V4M6 10l6-6 6 6M4 20h16"/></svg>',
  download: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M12 4v12M6 10l6 6 6-6M4 20h16"/></svg>',
  inbox: '<svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 12h-6l-2 3h-4l-2-3H2"/><path d="M5.45 5.11L2 12v6a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2v-6l-3.45-6.89A2 2 0 0 0 16.76 4H7.24a2 2 0 0 0-1.79 1.11z"/></svg>',
  x: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg>',
  trash: '<svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2m3 0-1 14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2L4 6"/></svg>',
};

/* ---------- Render root ---------- */
function render(){
  document.documentElement.setAttribute("data-theme", state.theme);
  const app = document.getElementById("app");
  app.innerHTML = `
    ${renderTopbar()}
    ${renderStats()}
    ${renderTabs()}
    ${state.tab === "cargas" ? renderCargasView() : renderCitasView()}
    ${renderModals()}
  `;
  bindEvents();
}

function renderTopbar(){
  const name = state.userName || "";
  return `
  <div class="topbar">
    <div class="brand">
      <div class="brand-mark">RC</div>
      <div class="brand-text">
        <h1>Recepción de Cargas</h1>
        <p>Control de importaciones · almacén</p>
      </div>
    </div>
    <div class="top-actions">
      <div class="user-chip" id="btn-user">
        <span class="user-dot">${esc(initials(name))}</span>
        <span>${name ? esc(name) : "Identifícate"}</span>
      </div>
      <button class="theme-btn" id="btn-theme" title="Cambiar tema" aria-label="Cambiar tema">
        ${state.theme === "dark" ? ICONS.sun : ICONS.moon}
      </button>
    </div>
  </div>`;
}

function renderStats(){
  const cargas = state.cargas;
  const enCamino = cargas.filter(c => ["Tránsito","Pendiente descarga","En puerto","A recibir"].includes(c.estado)).length;
  const enProceso = cargas.filter(c => c.estado === "En proceso de recepción").length;
  const completas = cargas.filter(c => c.estado === "Completa").length;
  const incidencias = cargas.filter(c => c.incidencia_tipo && c.incidencia_tipo !== "Ninguna").length;
  return `
  <div class="stats">
    <div class="stat-card"><div class="n">${cargas.length}</div><div class="l">Total registradas</div></div>
    <div class="stat-card"><div class="n">${enCamino}</div><div class="l">En camino / puerto</div></div>
    <div class="stat-card"><div class="n">${enProceso}</div><div class="l">En proceso de recepción</div></div>
    <div class="stat-card"><div class="n">${completas}</div><div class="l">Completadas</div></div>
    <div class="stat-card ${incidencias?'alert':''}"><div class="n">${incidencias}</div><div class="l">Con incidencia</div></div>
  </div>`;
}

function renderTabs(){
  const citasPend = state.cargas.filter(c => c.cita_fecha).length;
  return `
  <div class="tabs">
    <div class="tab ${state.tab==='cargas'?'active':''}" data-tab="cargas">Cargas <span class="badge">${state.cargas.length}</span></div>
    <div class="tab ${state.tab==='citas'?'active':''}" data-tab="citas">Citas y llegadas <span class="badge">${citasPend}</span></div>
  </div>`;
}

/* ---------- Cargas view ---------- */
function filteredCargas(){
  let list = [...state.cargas];
  if(state.search){
    const q = state.search.toLowerCase();
    list = list.filter(c => (c.referencia||"").toLowerCase().includes(q) || (c.proveedor||"").toLowerCase().includes(q));
  }
  if(state.filterEstado) list = list.filter(c => c.estado === state.filterEstado);
  if(state.filterIncidencia === "con") list = list.filter(c => c.incidencia_tipo && c.incidencia_tipo !== "Ninguna");
  list.sort((a,b) => (b.actualizado_en||b.creado_en||"").localeCompare(a.actualizado_en||a.creado_en||""));
  return list;
}

function renderCargasView(){
  const list = filteredCargas();
  return `
  <div class="toolbar">
    <div class="search-wrap">${ICONS.search}<input id="inp-search" placeholder="Buscar referencia o proveedor..." value="${esc(state.search)}"></div>
    <select class="filter" id="sel-estado-filter">
      <option value="">Todos los estados</option>
      ${ESTADOS.map(e => `<option value="${esc(e)}" ${state.filterEstado===e?'selected':''}>${esc(e)}</option>`).join("")}
    </select>
    <select class="filter" id="sel-inc-filter">
      <option value="">Todas</option>
      <option value="con" ${state.filterIncidencia==='con'?'selected':''}>Solo con incidencia</option>
    </select>
    <button class="btn" id="btn-export">${ICONS.download} Exportar CSV</button>
    <button class="btn" id="btn-import">${ICONS.upload} Importar histórico</button>
    <button class="btn btn-dark" id="btn-new">${ICONS.plus} Registrar carga</button>
  </div>
  <div class="table-wrap">
    ${list.length === 0 ? renderEmpty() : `
    <table>
      <thead><tr>
        <th>Referencia</th><th>Proveedor</th><th>Estado</th><th>Cita</th><th>Llegada</th><th>Salida</th><th>Duración</th><th>Incidencia</th>
      </tr></thead>
      <tbody>
        ${list.map(rowHtml).join("")}
      </tbody>
    </table>`}
  </div>`;
}

function renderEmpty(){
  return `<div class="empty">${ICONS.inbox}
    <h3>Sin cargas registradas</h3>
    <p>Registra una carga nueva o importa tu histórico en Excel/CSV.</p>
  </div>`;
}

function rowHtml(c){
  const idx = ESTADOS.indexOf(c.estado);
  const dur = computeDuration(c);
  const inc = c.incidencia_tipo && c.incidencia_tipo !== "Ninguna";
  return `
  <tr data-open="${c.id}">
    <td class="ref">${esc(c.referencia || "—")}</td>
    <td class="prov">${esc(c.proveedor || "—")}</td>
    <td>
      <div class="progress">${ESTADOS.map((e,i)=>`<div class="seg ${i<idx?'done':''} ${i===idx?'current':''}"></div>`).join("")}</div>
      <div class="status-label">${esc(c.estado)}</div>
    </td>
    <td class="muted">${fmtDT(c.cita_fecha, c.cita_hora)}</td>
    <td class="muted">${fmtDT(c.llegada_fecha, c.llegada_hora)}</td>
    <td class="muted">${fmtDT(c.salida_fecha, c.salida_hora)}</td>
    <td class="muted">${fmtDuration(dur)}</td>
    <td>${inc ? `<span class="tag tag-red"><span class="tag-dot"></span>${esc(c.incidencia_tipo)}</span>` : `<span class="tag tag-gray">Sin novedad</span>`}</td>
  </tr>`;
}

/* ---------- Citas view ---------- */
function renderCitasView(){
  const now = new Date();
  const withCitas = state.cargas.filter(c => c.cita_fecha).map(c => ({
    ...c, _dt: combineDT(c.cita_fecha, c.cita_hora)
  })).sort((a,b) => (a._dt?.getTime()||0) - (b._dt?.getTime()||0));

  if(withCitas.length === 0){
    return `<div class="table-wrap">${renderEmpty()}</div>`;
  }
  return `
  <div class="citas-list">
    ${withCitas.map(c => {
      const overdue = c._dt && c._dt < now && !c.llegada_fecha;
      return `
      <div class="cita-row ${overdue?'overdue':''}" data-open="${c.id}">
        <div class="cita-date">${fmtDT(c.cita_fecha, c.cita_hora)}</div>
        <div class="cita-mid">
          <div class="p">${esc(c.proveedor || "Proveedor sin nombre")}</div>
          <div class="r">${esc(c.referencia || "—")} · ${esc(c.estado)}</div>
        </div>
        ${c.cita_confirmada ? `<span class="tag tag-gray">Confirmada</span>` : ""}
        ${overdue ? `<span class="tag tag-red"><span class="tag-dot"></span>Sin llegada registrada</span>` :
          c.llegada_fecha ? `<span class="tag tag-gray">Llegó ${fmtDT(c.llegada_fecha,c.llegada_hora)}</span>` :
          `<span class="tag tag-gray">Programada</span>`}
        <button class="btn btn-sm" data-confirm="${c.id}">Confirmar cita</button>
      </div>`;
    }).join("")}
  </div>`;
}

/* ---------- Modals ---------- */
function renderModals(){
  return `
  ${renderFormModal()}
  ${renderImportModal()}
  ${renderUserModal()}
  ${renderConfirmModal()}
  `;
}

function renderConfirmModal(){
  return `
  <div class="overlay" id="overlay-confirm">
    <div class="modal">
      <div class="modal-head"><h2>Confirmación de cita</h2><button class="close-x" id="close-confirm">${ICONS.x}</button></div>
      <div class="modal-body" id="confirm-body"></div>
      <div class="modal-foot">
        <div id="confirm-status" class="muted" style="font-size:12px;"></div>
        <button class="btn" id="cancel-confirm">Cerrar</button>
      </div>
    </div>
  </div>`;
}

function renderFormModal(){
  const c = state.editingId ? state.cargas.find(x => x.id === state.editingId) : emptyCarga();
  const isEdit = !!state.editingId;
  const dur = computeDuration(c);
  return `
  <div class="overlay" id="overlay-form">
    <div class="modal">
      <div class="modal-head">
        <h2>${isEdit ? "Editar carga" : "Registrar carga"}</h2>
        <button class="close-x" id="close-form">${ICONS.x}</button>
      </div>
      <div class="modal-body">
        <div class="section-title">Identificación</div>
        <div class="fgrid">
          <div class="field"><label>Referencia / contenedor / BL</label><input id="f-referencia" value="${esc(c.referencia)}" placeholder="Ej. MSCU1234567"></div>
          <div class="field"><label>Proveedor</label><input id="f-proveedor" value="${esc(c.proveedor)}" placeholder="Nombre del proveedor"></div>
        </div>
        <div class="field full"><label>Estado</label>
          <select id="f-estado">${ESTADOS.map(e => `<option value="${esc(e)}" ${c.estado===e?'selected':''}>${esc(e)}</option>`).join("")}</select>
        </div>

        <div class="section-title">Cita con proveedor local</div>
        <div class="fgrid">
          <div class="field"><label>Fecha de cita</label><input type="date" id="f-cita-fecha" value="${esc(c.cita_fecha)}"></div>
          <div class="field"><label>Hora de cita</label><input type="time" id="f-cita-hora" value="${esc(c.cita_hora)}"></div>
          <div class="field"><label>Correo del proveedor</label><input type="email" id="f-proveedor-email" value="${esc(c.proveedor_email)}" placeholder="contacto@proveedor.com"></div>
          <div class="field"><label>Teléfono / WhatsApp del proveedor</label><input id="f-proveedor-telefono" value="${esc(c.proveedor_telefono)}" placeholder="+1 809 000 0000"></div>
        </div>
        <div class="field full" style="margin-top:-4px;">
          <button type="button" class="btn btn-sm" id="btn-gen-confirm">Generar confirmación de cita</button>
          ${c.cita_confirmada ? `<span class="tag tag-gray" style="margin-left:8px;">Cita confirmada</span>` : ""}
          ${!isEdit ? `<p class="muted" style="font-size:11.5px;margin-top:8px;">Puedes generar el mensaje ahora; para marcarla como confirmada, guarda la carga primero.</p>` : ""}
        </div>

        <div class="section-title">Llegada y salida</div>
        <div class="fgrid">
          <div class="field"><label>Fecha de llegada</label><input type="date" id="f-llegada-fecha" value="${esc(c.llegada_fecha)}"></div>
          <div class="field"><label>Hora de llegada</label><input type="time" id="f-llegada-hora" value="${esc(c.llegada_hora)}"></div>
          <div class="field"><label>Fecha de salida</label><input type="date" id="f-salida-fecha" value="${esc(c.salida_fecha)}"></div>
          <div class="field"><label>Hora de salida</label><input type="time" id="f-salida-hora" value="${esc(c.salida_hora)}"></div>
        </div>
        <div class="field full">
          <label>Duración en almacén (automático)</label>
          <div class="duration-box"><span>Llegada → salida</span><span class="val" id="dur-preview">${fmtDuration(dur)}</span></div>
        </div>

        <div class="section-title">Incidencia</div>
        <div class="field full">
          <div class="incidence-pills" id="incidence-pills">
            ${INCIDENCIAS.map(i => `<div class="ipill ${c.incidencia_tipo===i?'active '+(i==='Ninguna'?'ok':''):''}" data-inc="${esc(i)}">${esc(i)}</div>`).join("")}
          </div>
        </div>
        <div class="field full" id="wrap-inc-detalle" style="${c.incidencia_tipo && c.incidencia_tipo!=='Ninguna' ? '' : 'display:none'}">
          <label>Detalle de la incidencia</label>
          <textarea id="f-inc-detalle" placeholder="Describe qué ocurrió...">${esc(c.incidencia_detalle)}</textarea>
        </div>

        <div class="section-title">Notas</div>
        <div class="field full"><textarea id="f-notas" placeholder="Notas adicionales...">${esc(c.notas)}</textarea></div>
      </div>
      <div class="modal-foot">
        <div>${isEdit ? `<button class="btn btn-ghost" id="btn-delete" style="color:var(--accent-red)">${ICONS.trash} Eliminar</button>` : ""}</div>
        <div style="display:flex;gap:8px;">
          <button class="btn" id="cancel-form">Cancelar</button>
          <button class="btn btn-dark" id="save-form">${isEdit ? "Guardar cambios" : "Registrar carga"}</button>
        </div>
      </div>
    </div>
  </div>`;
}

function renderImportModal(){
  return `
  <div class="overlay" id="overlay-import">
    <div class="modal">
      <div class="modal-head"><h2>Importar histórico</h2><button class="close-x" id="close-import">${ICONS.x}</button></div>
      <div class="modal-body">
        <div class="import-drop">
          Exporta tu tabla de Excel como CSV y súbela aquí.<br>
          Columnas esperadas: <span class="muted">referencia, proveedor, proveedor_email, proveedor_telefono, estado, cita_fecha, cita_hora, llegada_fecha, llegada_hora, salida_fecha, salida_hora, incidencia_tipo, incidencia_detalle, notas</span>
          <input type="file" id="csv-file" accept=".csv,text/csv">
        </div>
        <button class="btn btn-sm" id="btn-template">${ICONS.download} Descargar plantilla CSV</button>
        <div id="csv-preview-wrap" style="margin-top:12px;display:none;">
          <div class="muted" style="margin-bottom:6px;" id="csv-count"></div>
          <div class="csv-preview" id="csv-preview"></div>
        </div>
      </div>
      <div class="modal-foot">
        <div class="muted" style="font-size:12px;">Fechas en formato AAAA-MM-DD, horas HH:MM</div>
        <div style="display:flex;gap:8px;">
          <button class="btn" id="cancel-import">Cancelar</button>
          <button class="btn btn-dark" id="confirm-import" disabled>Importar</button>
        </div>
      </div>
    </div>
  </div>`;
}

function renderUserModal(){
  return `
  <div class="overlay" id="overlay-user">
    <div class="modal" style="max-width:380px;">
      <div class="modal-head"><h2>¿Quién eres?</h2><button class="close-x" id="close-user">${ICONS.x}</button></div>
      <div class="modal-body">
        <div class="field full">
          <label>Tu nombre</label>
          <input id="f-username" placeholder="Ej. Ana Martínez" value="${esc(state.userName)}">
        </div>
        <p class="muted" style="font-size:12px;">Se usará para identificar quién crea o edita cada registro. Este dato queda solo en tu dispositivo.</p>
      </div>
      <div class="modal-foot">
        <div></div>
        <button class="btn btn-dark" id="save-user">Guardar</button>
      </div>
    </div>
  </div>`;
}

function emptyCarga(){
  return {
    id: null, referencia:"", proveedor:"", proveedor_email:"", proveedor_telefono:"", estado: ESTADOS[0],
    cita_fecha:"", cita_hora:"", cita_confirmada:false, cita_confirmada_en:"",
    llegada_fecha:"", llegada_hora:"",
    salida_fecha:"", salida_hora:"", incidencia_tipo:"Ninguna", incidencia_detalle:"",
    notas:"", creado_por:"", creado_en:"", actualizado_por:"", actualizado_en:""
  };
}

/* ---------- Confirmación de citas ---------- */
function formatDateLong(fecha){
  if(!fecha) return "(fecha por confirmar)";
  try{
    const d = new Date(fecha + "T00:00:00");
    return d.toLocaleDateString("es-ES", {day:"2-digit", month:"long", year:"numeric"});
  }catch(e){ return fecha; }
}
function buildConfirmationText(c){
  const fecha = formatDateLong(c.cita_fecha);
  const hora = c.cita_hora || "(hora por confirmar)";
  return `Estimado/a ${c.proveedor || "proveedor"},

Le escribimos para confirmar la cita de recepción de su carga en nuestro almacén.

Referencia: ${c.referencia || "—"}
Fecha propuesta: ${fecha}
Hora propuesta: ${hora}

Le agradecemos confirmar su disponibilidad respondiendo este mensaje. Si necesita reprogramar, por favor avísenos con anticipación.

Saludos cordiales,
${state.userName || "Equipo de recepción de almacén"}`;
}
function openConfirmModal(carga){
  const bodyEl = document.getElementById("confirm-body");
  const statusEl = document.getElementById("confirm-status");
  const text = buildConfirmationText(carga);
  bodyEl.innerHTML = `
    <div class="field full"><label>Mensaje para el proveedor</label><textarea id="confirm-text" style="min-height:180px;">${esc(text)}</textarea></div>
    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:6px;">
      <button class="btn btn-sm" id="btn-copy-confirm">Copiar mensaje</button>
      <a class="btn btn-sm" id="btn-mail-confirm" href="javascript:void(0)" target="_blank" rel="noopener">Abrir en correo</a>
      <a class="btn btn-sm" id="btn-wa-confirm" href="javascript:void(0)" target="_blank" rel="noopener">Abrir en WhatsApp</a>
      ${carga.id ? `<button class="btn btn-sm ${carga.cita_confirmada?'btn-dark':''}" id="btn-toggle-confirmed">${carga.cita_confirmada ? "Cita confirmada ✓" : "Marcar cita como confirmada"}</button>` : ""}
    </div>
    ${!carga.proveedor_email ? '<p class="muted" style="font-size:11.5px;margin-top:10px;">Agrega el correo del proveedor en el formulario de la carga para habilitar el envío directo por correo.</p>' : ""}
    ${!carga.proveedor_telefono ? '<p class="muted" style="font-size:11.5px;">Agrega el teléfono del proveedor para habilitar el envío por WhatsApp.</p>' : ""}
  `;
  const updateLinks = () => {
    const msg = document.getElementById("confirm-text").value;
    const subject = encodeURIComponent("Confirmación de cita - " + (carga.referencia || carga.proveedor || ""));
    const mailA = document.getElementById("btn-mail-confirm");
    const waA = document.getElementById("btn-wa-confirm");
    if(carga.proveedor_email){
      mailA.href = `mailto:${encodeURIComponent(carga.proveedor_email)}?subject=${subject}&body=${encodeURIComponent(msg)}`;
    }
    if(carga.proveedor_telefono){
      const digits = carga.proveedor_telefono.replace(/[^0-9]/g,"");
      waA.href = `https://wa.me/${digits}?text=${encodeURIComponent(msg)}`;
    }
  };
  updateLinks();
  document.getElementById("confirm-text").oninput = updateLinks;
  document.getElementById("btn-copy-confirm").onclick = async () => {
    try{
      await navigator.clipboard.writeText(document.getElementById("confirm-text").value);
      showToast("Mensaje copiado.");
    }catch(e){ showToast("No se pudo copiar. Selecciona el texto manualmente."); }
  };
  const toggleBtn = document.getElementById("btn-toggle-confirmed");
  if(toggleBtn){
    toggleBtn.onclick = async () => {
      const idx = state.cargas.findIndex(x => x.id === carga.id);
      if(idx > -1){
        state.cargas[idx].cita_confirmada = !state.cargas[idx].cita_confirmada;
        state.cargas[idx].cita_confirmada_en = new Date().toISOString();
        await saveCargas();
        showToast(state.cargas[idx].cita_confirmada ? "Cita marcada como confirmada." : "Confirmación retirada.");
        closeOverlays();
        state.editingId = null;
        render();
      }
    };
  }
  statusEl.textContent = carga.id ? "" : "Guarda la carga primero para poder marcarla como confirmada.";
  openOverlay("overlay-confirm");
}

/* ---------- Events ---------- */
let pendingImportRows = null;

function bindEvents(){
  const app = document.getElementById("app");

  document.getElementById("btn-theme").onclick = async () => {
    state.theme = state.theme === "dark" ? "light" : "dark";
    await saveTheme();
    render();
  };
  document.getElementById("btn-user").onclick = () => openOverlay("overlay-user");

  if(state.tab === "cargas"){
    document.getElementById("inp-search").oninput = (e) => { state.search = e.target.value; render(); };
    document.getElementById("sel-estado-filter").onchange = (e) => { state.filterEstado = e.target.value; render(); };
    document.getElementById("sel-inc-filter").onchange = (e) => { state.filterIncidencia = e.target.value; render(); };
    document.getElementById("btn-new").onclick = () => { state.editingId = null; openOverlay("overlay-form"); };
    document.getElementById("btn-export").onclick = exportCSV;
    document.getElementById("btn-import").onclick = () => openOverlay("overlay-import");
    app.querySelectorAll("tbody tr[data-open]").forEach(tr => {
      tr.onclick = () => { state.editingId = tr.getAttribute("data-open"); openOverlay("overlay-form"); };
    });
  } else {
    app.querySelectorAll(".cita-row[data-open]").forEach(row => {
      row.onclick = () => { state.editingId = row.getAttribute("data-open"); openOverlay("overlay-form"); };
    });
    app.querySelectorAll("[data-confirm]").forEach(btn => {
      btn.onclick = (e) => {
        e.stopPropagation();
        const carga = state.cargas.find(c => c.id === btn.getAttribute("data-confirm"));
        if(carga) openConfirmModal(carga);
      };
    });
  }

  app.querySelectorAll(".tab").forEach(t => {
    t.onclick = () => { state.tab = t.getAttribute("data-tab"); render(); };
  });

  bindFormModal();
  bindImportModal();
  bindUserModal();
  bindConfirmModal();

  document.querySelectorAll(".overlay").forEach(ov => {
    ov.onclick = (e) => { if(e.target === ov) closeOverlays(); };
  });
}

function openOverlay(id){
  closeOverlays();
  document.getElementById(id).classList.add("open");
}
function closeOverlays(){
  document.querySelectorAll(".overlay").forEach(ov => ov.classList.remove("open"));
}

function bindFormModal(){
  const closeBtn = document.getElementById("close-form");
  const cancelBtn = document.getElementById("cancel-form");
  if(closeBtn) closeBtn.onclick = closeOverlays;
  if(cancelBtn) cancelBtn.onclick = closeOverlays;

  const pills = document.getElementById("incidence-pills");
  if(pills){
    pills.querySelectorAll(".ipill").forEach(p => {
      p.onclick = () => {
        pills.querySelectorAll(".ipill").forEach(x => x.classList.remove("active","ok"));
        p.classList.add("active");
        if(p.getAttribute("data-inc") === "Ninguna") p.classList.add("ok");
        document.getElementById("wrap-inc-detalle").style.display = p.getAttribute("data-inc") === "Ninguna" ? "none" : "";
      };
    });
  }

  ["f-llegada-fecha","f-llegada-hora","f-salida-fecha","f-salida-hora"].forEach(id => {
    const el = document.getElementById(id);
    if(el) el.oninput = updateDurationPreview;
  });

  const saveBtn = document.getElementById("save-form");
  if(saveBtn) saveBtn.onclick = onSaveForm;

  const delBtn = document.getElementById("btn-delete");
  if(delBtn) delBtn.onclick = onDeleteCarga;

  const genConfirmBtn = document.getElementById("btn-gen-confirm");
  if(genConfirmBtn){
    genConfirmBtn.onclick = () => {
      const saved = state.editingId ? state.cargas.find(x => x.id === state.editingId) : null;
      const draft = {
        id: state.editingId,
        referencia: document.getElementById("f-referencia").value.trim(),
        proveedor: document.getElementById("f-proveedor").value.trim(),
        proveedor_email: document.getElementById("f-proveedor-email").value.trim(),
        proveedor_telefono: document.getElementById("f-proveedor-telefono").value.trim(),
        cita_fecha: document.getElementById("f-cita-fecha").value,
        cita_hora: document.getElementById("f-cita-hora").value,
        cita_confirmada: saved ? saved.cita_confirmada : false,
      };
      openConfirmModal(draft);
    };
  }
}

function updateDurationPreview(){
  const draft = {
    llegada_fecha: document.getElementById("f-llegada-fecha").value,
    llegada_hora: document.getElementById("f-llegada-hora").value,
    salida_fecha: document.getElementById("f-salida-fecha").value,
    salida_hora: document.getElementById("f-salida-hora").value,
  };
  document.getElementById("dur-preview").textContent = fmtDuration(computeDuration(draft));
}

async function onSaveForm(){
  const referencia = document.getElementById("f-referencia").value.trim();
  const proveedor = document.getElementById("f-proveedor").value.trim();
  if(!referencia && !proveedor){
    showToast("Agrega al menos una referencia o proveedor.");
    return;
  }
  if(!state.userName){
    openOverlay("overlay-user");
    showToast("Primero indica tu nombre para continuar.");
    return;
  }
  const activePill = document.querySelector("#incidence-pills .ipill.active");
  const incTipo = activePill ? activePill.getAttribute("data-inc") : "Ninguna";
  const nowIso = new Date().toISOString();

  const data = {
    referencia, proveedor,
    proveedor_email: document.getElementById("f-proveedor-email").value.trim(),
    proveedor_telefono: document.getElementById("f-proveedor-telefono").value.trim(),
    estado: document.getElementById("f-estado").value,
    cita_fecha: document.getElementById("f-cita-fecha").value,
    cita_hora: document.getElementById("f-cita-hora").value,
    llegada_fecha: document.getElementById("f-llegada-fecha").value,
    llegada_hora: document.getElementById("f-llegada-hora").value,
    salida_fecha: document.getElementById("f-salida-fecha").value,
    salida_hora: document.getElementById("f-salida-hora").value,
    incidencia_tipo: incTipo,
    incidencia_detalle: incTipo !== "Ninguna" ? document.getElementById("f-inc-detalle").value.trim() : "",
    notas: document.getElementById("f-notas").value.trim(),
    actualizado_por: state.userName,
    actualizado_en: nowIso,
  };

  if(state.editingId){
    const idx = state.cargas.findIndex(c => c.id === state.editingId);
    if(idx > -1) state.cargas[idx] = { ...state.cargas[idx], ...data };
    showToast("Carga actualizada.");
  } else {
    state.cargas.push({
      ...emptyCarga(), ...data,
      id: uid(), creado_por: state.userName, creado_en: nowIso,
    });
    showToast("Carga registrada.");
  }
  await saveCargas();
  closeOverlays();
  state.editingId = null;
  render();
}

async function onDeleteCarga(){
  if(!state.editingId) return;
  if(!confirm("¿Eliminar esta carga? Esta acción no se puede deshacer.")) return;
  state.cargas = state.cargas.filter(c => c.id !== state.editingId);
  await saveCargas();
  closeOverlays();
  state.editingId = null;
  showToast("Carga eliminada.");
  render();
}

function bindConfirmModal(){
  const closeBtn = document.getElementById("close-confirm");
  const cancelBtn = document.getElementById("cancel-confirm");
  if(closeBtn) closeBtn.onclick = closeOverlays;
  if(cancelBtn) cancelBtn.onclick = closeOverlays;
}

function bindUserModal(){
  const closeBtn = document.getElementById("close-user");
  if(closeBtn) closeBtn.onclick = closeOverlays;
  const saveBtn = document.getElementById("save-user");
  if(saveBtn) saveBtn.onclick = async () => {
    const v = document.getElementById("f-username").value.trim();
    if(!v){ showToast("Escribe tu nombre."); return; }
    state.userName = v;
    await saveUser();
    closeOverlays();
    render();
  };
}

/* ---------- CSV import/export ---------- */
const CSV_COLS = ["referencia","proveedor","proveedor_email","proveedor_telefono","estado","cita_fecha","cita_hora","llegada_fecha","llegada_hora","salida_fecha","salida_hora","incidencia_tipo","incidencia_detalle","notas"];

function parseCSV(text){
  const lines = text.replace(/\r/g,"").split("\n").filter(l => l.trim().length);
  if(lines.length < 2) return [];
  const headers = splitCSVLine(lines[0]).map(h => h.trim().toLowerCase());
  const rows = [];
  for(let i=1;i<lines.length;i++){
    const cells = splitCSVLine(lines[i]);
    const row = {};
    headers.forEach((h,idx) => row[h] = (cells[idx] || "").trim());
    rows.push(row);
  }
  return rows;
}
function splitCSVLine(line){
  const out = []; let cur = ""; let inQ = false;
  for(let i=0;i<line.length;i++){
    const ch = line[i];
    if(ch === '"'){
      if(inQ && line[i+1] === '"'){ cur += '"'; i++; } else { inQ = !inQ; }
    } else if(ch === "," && !inQ){
      out.push(cur); cur = "";
    } else { cur += ch; }
  }
  out.push(cur);
  return out;
}

function bindImportModal(){
  const closeBtn = document.getElementById("close-import");
  const cancelBtn = document.getElementById("cancel-import");
  if(closeBtn) closeBtn.onclick = () => { pendingImportRows = null; closeOverlays(); };
  if(cancelBtn) cancelBtn.onclick = () => { pendingImportRows = null; closeOverlays(); };

  const fileInput = document.getElementById("csv-file");
  if(fileInput){
    fileInput.onchange = async (e) => {
      const file = e.target.files[0];
      if(!file) return;
      const text = await file.text();
      const rows = parseCSV(text);
      pendingImportRows = rows;
      const wrap = document.getElementById("csv-preview-wrap");
      const preview = document.getElementById("csv-preview");
      const count = document.getElementById("csv-count");
      wrap.style.display = "";
      count.textContent = rows.length + " fila(s) detectada(s)";
      preview.textContent = rows.slice(0,8).map(r => JSON.stringify(r)).join("\n") + (rows.length>8 ? "\n..." : "");
      document.getElementById("confirm-import").disabled = rows.length === 0;
    };
  }

  const templateBtn = document.getElementById("btn-template");
  if(templateBtn){
    templateBtn.onclick = () => {
      const csv = CSV_COLS.join(",") + "\n" + "MSCU1234567,Proveedor Ejemplo,contacto@proveedor.com,+18090000000,Completa,2026-06-01,09:00,2026-06-01,10:15,2026-06-01,13:40,Ninguna,,Ejemplo de fila\n";
      downloadFile("plantilla_cargas.csv", csv);
    };
  }

  const confirmBtn = document.getElementById("confirm-import");
  if(confirmBtn){
    confirmBtn.onclick = async () => {
      if(!pendingImportRows || pendingImportRows.length === 0) return;
      if(!state.userName){
        openOverlay("overlay-user");
        showToast("Primero indica tu nombre para continuar.");
        return;
      }
      const nowIso = new Date().toISOString();
      let added = 0;
      pendingImportRows.forEach(r => {
        if(!r.referencia && !r.proveedor) return;
        const estado = ESTADOS.includes(r.estado) ? r.estado : ESTADOS[ESTADOS.length-1];
        const inc = INCIDENCIAS.includes(r.incidencia_tipo) ? r.incidencia_tipo : "Ninguna";
        state.cargas.push({
          ...emptyCarga(),
          id: uid(),
          referencia: r.referencia || "",
          proveedor: r.proveedor || "",
          proveedor_email: r.proveedor_email || "",
          proveedor_telefono: r.proveedor_telefono || "",
          estado,
          cita_fecha: r.cita_fecha || "",
          cita_hora: r.cita_hora || "",
          llegada_fecha: r.llegada_fecha || "",
          llegada_hora: r.llegada_hora || "",
          salida_fecha: r.salida_fecha || "",
          salida_hora: r.salida_hora || "",
          incidencia_tipo: inc,
          incidencia_detalle: r.incidencia_detalle || "",
          notas: r.notas || "",
          creado_por: state.userName, creado_en: nowIso,
          actualizado_por: state.userName, actualizado_en: nowIso,
        });
        added++;
      });
      await saveCargas();
      pendingImportRows = null;
      closeOverlays();
      showToast(added + " carga(s) importada(s).");
      render();
    };
  }
}

function exportCSV(){
  const rows = filteredCargas();
  const lines = [CSV_COLS.join(",")];
  rows.forEach(c => {
    lines.push(CSV_COLS.map(col => csvEscape(c[col] ?? "")).join(","));
  });
  downloadFile("cargas_export_" + todayISO() + ".csv", lines.join("\n"));
}
function csvEscape(v){
  const s = String(v);
  if(s.includes(",") || s.includes('"') || s.includes("\n")) return '"' + s.replace(/"/g,'""') + '"';
  return s;
}
function downloadFile(filename, content){
  const blob = new Blob([content], {type:"text/csv;charset=utf-8;"});
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url; a.download = filename;
  document.body.appendChild(a); a.click(); document.body.removeChild(a);
  URL.revokeObjectURL(url);
}

/* ---------- Init ---------- */
(async function init(){
  await loadAll();
  render();
  if(!state.userName){
    setTimeout(() => openOverlay("overlay-user"), 300);
  }
})();

</script>
</body>
</html>