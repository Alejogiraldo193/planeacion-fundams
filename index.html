<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FUNDAMÁS — Sistema de Gestión 2026</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600&family=DM+Serif+Display&display=swap" rel="stylesheet">
<style>
:root{
  --red:#C53030;--red-dark:#8B1A1A;--red-light:#FAECE7;
  --green:#2D6A4F;--green-light:#EAF3DE;
  --amber:#854F0B;--amber-light:#FAEEDA;
  --blue:#185FA5;--blue-light:#E6F1FB;
  --purple:#534AB7;--purple-light:#EEEDFE;
  --gray-50:#FAFAFA;--gray-100:#F4F4F4;--gray-200:#E8E8E8;
  --gray-400:#A0A0A0;--gray-600:#555;--gray-900:#111;
  --white:#fff;
  --font-head:'DM Serif Display',serif;
  --font-body:'DM Sans',sans-serif;
  --radius:10px;--radius-lg:16px;
  --shadow-lg:0 8px 32px rgba(0,0,0,.14);
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:var(--font-body);background:var(--gray-100);color:var(--gray-900);min-height:100vh}

/* LOGIN */
#login-screen{display:flex;align-items:center;justify-content:center;min-height:100vh;background:var(--red-dark);position:relative;overflow:hidden}
#login-screen::before{content:'';position:absolute;inset:0;background:repeating-linear-gradient(45deg,transparent,transparent 40px,rgba(255,255,255,.02) 40px,rgba(255,255,255,.02) 41px)}
.login-card{background:var(--white);border-radius:var(--radius-lg);padding:2.5rem;width:380px;box-shadow:var(--shadow-lg);position:relative;z-index:1}
.login-logo{font-family:var(--font-head);font-size:34px;color:var(--red);margin-bottom:2px}
.login-org{font-size:12px;color:var(--gray-400);margin-bottom:6px}
.login-divider{height:1px;background:var(--gray-200);margin-bottom:1.75rem}
.login-label{font-size:11px;font-weight:600;color:var(--gray-600);text-transform:uppercase;letter-spacing:.07em;margin-bottom:5px;display:block}
.login-input{width:100%;height:44px;border:1.5px solid var(--gray-200);border-radius:var(--radius);font-family:var(--font-body);font-size:14px;padding:0 14px;color:var(--gray-900);margin-bottom:16px;transition:border-color .15s;background:var(--white)}
.login-input:focus{outline:none;border-color:var(--red)}
.login-btn{width:100%;height:46px;background:var(--red);color:var(--white);border:none;border-radius:var(--radius);font-family:var(--font-body);font-size:14px;font-weight:600;cursor:pointer;letter-spacing:.02em;transition:background .15s}
.login-btn:hover{background:var(--red-dark)}
.login-err{font-size:12px;color:var(--red);background:var(--red-light);padding:9px 12px;border-radius:8px;margin-bottom:14px;display:none;border-left:3px solid var(--red)}
.login-footer{font-size:11px;color:var(--gray-400);margin-top:20px;text-align:center}

/* APP */
#app{display:none;flex-direction:column;min-height:100vh}
.topnav{background:var(--white);border-bottom:1px solid var(--gray-200);padding:0 1.5rem;height:56px;display:flex;align-items:center;gap:14px;position:sticky;top:0;z-index:100}
.nav-logo{font-family:var(--font-head);font-size:22px;color:var(--red);flex:1}
.nav-avatar{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:600;flex-shrink:0;color:var(--white)}
.nav-name{font-size:13px;font-weight:500;color:var(--gray-900)}
.nav-role-pill{font-size:10px;padding:1px 7px;border-radius:20px;font-weight:500;width:fit-content;margin-top:1px}
.logout-btn{font-size:12px;padding:5px 14px;border:1px solid var(--gray-200);border-radius:8px;background:var(--white);color:var(--gray-600);cursor:pointer;font-family:var(--font-body)}
.logout-btn:hover{background:var(--gray-100)}
.app-body{flex:1;padding:1.5rem;max-width:1100px;margin:0 auto;width:100%}

/* SCREENS */
.screen{display:none}.screen.active{display:block}

/* TYPOGRAPHY */
.page-title{font-family:var(--font-head);font-size:28px;color:var(--gray-900);margin-bottom:4px}
.page-sub{font-size:13px;color:var(--gray-400);margin-bottom:1.5rem}
.sec{font-size:11px;font-weight:600;color:var(--gray-400);text-transform:uppercase;letter-spacing:.07em;margin:18px 0 8px}
.sec:first-child{margin-top:0}

/* STATS */
.stats-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px;margin-bottom:1.5rem}
.stat-card{background:var(--white);border-radius:var(--radius);padding:14px 16px;border:1px solid var(--gray-200)}
.stat-label{font-size:11px;color:var(--gray-400);font-weight:500;text-transform:uppercase;letter-spacing:.05em;margin-bottom:4px}
.stat-val{font-size:26px;font-weight:600;color:var(--gray-900)}
.stat-val.red{color:var(--red)}

/* EXPANDABLE CARD */
.card{background:var(--white);border-radius:var(--radius-lg);border:1px solid var(--gray-200);margin-bottom:10px;overflow:hidden}
.card-hdr{display:flex;align-items:center;gap:10px;padding:13px 16px;cursor:pointer;user-select:none}
.card-hdr:hover{background:var(--gray-50)}
.card-dot{width:10px;height:10px;border-radius:50%;background:var(--red);flex-shrink:0}
.card-name{font-size:14px;font-weight:500;flex:1}
.card-meta{font-size:12px;color:var(--gray-400)}
.card-chev{font-size:11px;color:var(--gray-400);transition:transform .2s}
.card-chev.open{transform:rotate(180deg)}
.card-body{display:none;border-top:1px solid var(--gray-100);padding:16px}
.card-body.open{display:block}

/* CRONOGRAMA */
.crono-wrap{background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius);padding:12px;margin-bottom:4px}
.crono{display:grid;grid-template-columns:56px repeat(9,minmax(0,1fr));gap:3px;font-size:11px}
.crono-h{text-align:center;color:var(--gray-400);font-weight:500;padding:2px}
.crono-c{border-radius:3px;height:20px;background:var(--gray-100)}
.crono-c.act{background:var(--red)}
.crono-l{color:var(--gray-400);padding:2px 4px;align-self:center;font-size:11px}
.crono-leg{display:flex;gap:14px;margin-top:8px;font-size:11px;color:var(--gray-400)}
.leg-sq{width:9px;height:9px;border-radius:2px;display:inline-block;margin-right:4px;vertical-align:middle}

/* TERRITORIO */
.tbox{background:var(--gray-50);border:1px solid var(--gray-200);border-radius:var(--radius);padding:14px}
.t-hint{font-size:12px;color:var(--gray-400);margin-bottom:12px;line-height:1.5}
.zona-card{background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius);margin-bottom:10px}
.zona-card:last-child{margin-bottom:0}
.zona-header{display:flex;align-items:center;justify-content:space-between;padding:10px 14px;border-bottom:1px solid var(--gray-100)}
.zona-num{font-size:11px;font-weight:600;color:var(--gray-400);text-transform:uppercase;letter-spacing:.05em}
.zona-del{font-size:12px;color:var(--gray-400);cursor:pointer;border:none;background:none;padding:2px 6px;border-radius:6px}
.zona-del:hover{color:var(--red);background:var(--red-light)}
.zona-fields{padding:12px 14px}
.zr{display:grid;gap:8px;margin-bottom:8px}
.zr:last-child{margin-bottom:0}
.zr2{grid-template-columns:1fr 1fr}
.zr4{grid-template-columns:1fr 1fr 1fr 1fr}
.fl{display:flex;flex-direction:column;gap:3px}
.fl-lbl{font-size:11px;color:var(--gray-400);font-weight:500}
.fl input,.fl select,.fl textarea{width:100%;border:1px solid var(--gray-200);border-radius:8px;font-family:var(--font-body);font-size:12px;padding:0 10px;color:var(--gray-900);background:var(--white);height:32px;transition:border-color .15s}
.fl textarea{height:68px;padding:8px 10px;resize:vertical;line-height:1.5}
.fl input:focus,.fl select:focus,.fl textarea:focus{outline:none;border-color:var(--red)}

/* NOTA ZONA */
.zona-notas{display:grid;grid-template-columns:1fr 1fr;gap:10px;padding:12px 14px;border-top:1px solid var(--gray-100);background:var(--gray-50)}
.nota-log{background:var(--white);border:1px solid #EDBB6A;border-radius:8px;padding:10px 12px}
.nota-com{background:var(--white);border:1px solid #B5D4F4;border-radius:8px;padding:10px 12px}
.nota-zona-title{font-size:11px;font-weight:600;margin-bottom:6px;display:flex;align-items:center;gap:5px}
.nota-zona-title.log-color{color:var(--amber)}
.nota-zona-title.com-color{color:var(--blue)}
.nota-log .fl textarea{border-color:#EDBB6A;height:62px}
.nota-com .fl textarea{border-color:#B5D4F4;height:62px}

.t-actions{display:flex;justify-content:space-between;align-items:center;margin-top:12px}

/* BUTTONS */
.btn{font-size:12px;padding:0 14px;border-radius:8px;cursor:pointer;font-family:var(--font-body);font-weight:500;height:34px;display:inline-flex;align-items:center;gap:6px;border:none}
.btn-ghost{background:var(--white);border:1px solid var(--gray-200);color:var(--gray-600)}
.btn-ghost:hover{background:var(--gray-100)}
.btn-red{background:var(--red);color:var(--white)}
.btn-red:hover{background:var(--red-dark)}
.save-grp{display:flex;align-items:center;gap:10px}
.saved-tag{font-size:11px;color:var(--green);background:var(--green-light);padding:4px 12px;border-radius:20px;display:none;font-weight:500}

/* KPI EDITABLES */
.kpi-section-label{font-size:12px;font-weight:500;color:var(--gray-600);margin:14px 0 8px;padding-bottom:6px;border-bottom:1px solid var(--gray-200)}
.kpi-section-label:first-child{margin-top:0}
.kpi-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-bottom:4px}
.kpi{background:var(--gray-50);border:1px solid var(--gray-200);border-radius:var(--radius);padding:12px;transition:border-color .15s}
.kpi:hover{border-color:var(--gray-400)}
.kpi-top{display:flex;align-items:flex-start;justify-content:space-between;gap:6px;margin-bottom:6px}
.kpi-lbl{font-size:11px;color:var(--gray-400);flex:1;line-height:1.4}
.kpi-lbl-ed{font-size:11px;border:1px solid var(--red);border-radius:6px;padding:3px 7px;color:var(--gray-900);flex:1;background:var(--white);font-family:var(--font-body);height:26px}
.kpi-edit-btn{font-size:10px;padding:2px 8px;border:1px solid var(--gray-200);border-radius:20px;background:var(--white);color:var(--gray-400);cursor:pointer;white-space:nowrap;flex-shrink:0}
.kpi-edit-btn:hover{border-color:var(--red);color:var(--red)}
.kpi-val{font-size:19px;font-weight:600;color:var(--gray-900)}
.kpi-val-ed{font-size:16px;font-weight:600;border:1px solid var(--red);border-radius:6px;padding:5px 9px;color:var(--gray-900);background:var(--white);font-family:var(--font-body);width:100%;height:38px;margin-top:6px}
.kpi-orig{font-size:10px;color:var(--gray-400);margin-top:4px}
.kpi-dot{display:inline-block;width:5px;height:5px;border-radius:50%;background:var(--red);margin-left:5px;vertical-align:middle}
.kpi-btns{display:flex;gap:6px;margin-top:8px}
.kpi-ok{font-size:11px;padding:4px 12px;border:none;border-radius:6px;background:var(--red);color:var(--white);cursor:pointer;font-family:var(--font-body)}
.kpi-cancel{font-size:11px;padding:4px 10px;border:1px solid var(--gray-200);border-radius:6px;background:var(--white);color:var(--gray-400);cursor:pointer;font-family:var(--font-body)}

/* RESPONSABLE */
.resp-wrap{background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius);padding:14px}
.resp-row{display:flex;align-items:center;gap:10px}
.resp-av{width:32px;height:32px;border-radius:50%;background:var(--red-light);display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:600;color:var(--red-dark);flex-shrink:0}
.resp-name{font-size:13px;font-weight:500}
.resp-role{font-size:11px;color:var(--gray-400)}
.badge-lider{font-size:10px;padding:2px 8px;border-radius:20px;background:var(--red-light);color:var(--red-dark);margin-left:auto}
.rec-txt{font-size:12px;color:var(--gray-400);margin-top:10px;line-height:1.6;padding-top:10px;border-top:1px solid var(--gray-100)}

/* ADMIN GRID */
.prog-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px;margin-bottom:1.5rem}
.prog-mini{background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius);padding:14px}
.prog-mini-top{display:flex;align-items:center;gap:7px;margin-bottom:5px}
.status-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0}

/* TABLES */
.export-bar{display:flex;justify-content:flex-end;margin-bottom:12px;gap:8px}
.tbl-wrap{overflow-x:auto;background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius-lg);margin-bottom:1.5rem}
.log-table{width:100%;border-collapse:collapse;font-size:12px}
.log-table th{text-align:left;padding:8px 10px;background:var(--gray-100);color:var(--gray-400);font-weight:600;font-size:11px;text-transform:uppercase;letter-spacing:.05em;border-bottom:1px solid var(--gray-200);white-space:nowrap}
.log-table td{padding:9px 10px;border-bottom:1px solid var(--gray-100);vertical-align:top}
.log-table tr:last-child td{border-bottom:none}
.log-table tr:hover td{background:var(--gray-50)}
.tag-debil{font-size:10px;padding:2px 7px;border-radius:20px;background:#FCEBEB;color:#A32D2D}
.tag-media{font-size:10px;padding:2px 7px;border-radius:20px;background:var(--amber-light);color:var(--amber)}
.tag-fuerte{font-size:10px;padding:2px 7px;border-radius:20px;background:var(--green-light);color:var(--green)}
.nota-pill-log{font-size:11px;color:var(--amber);background:var(--amber-light);padding:3px 8px;border-radius:6px;display:block;max-width:160px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;margin-bottom:3px}
.nota-pill-com{font-size:11px;color:var(--blue);background:var(--blue-light);padding:3px 8px;border-radius:6px;display:block;max-width:160px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.empty-log{text-align:center;padding:2.5rem;color:var(--gray-400);font-size:13px;background:var(--gray-50);border-radius:var(--radius);border:1px dashed var(--gray-200)}
.dir-txt{font-size:11px;color:var(--gray-600);max-width:150px;line-height:1.4}

/* NOTAS PANEL */
.notas-panel{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:10px}
.nota-block{border-radius:var(--radius);padding:14px}
.nota-block.log-bg{background:var(--amber-light);border:1px solid #EDBB6A}
.nota-block.com-bg{background:var(--blue-light);border:1px solid #85B7EB}
.nota-block-title{font-size:12px;font-weight:600;margin-bottom:6px}
.nota-block.log-bg .nota-block-title{color:var(--amber)}
.nota-block.com-bg .nota-block-title{color:var(--blue)}
.nota-block p{font-size:13px;line-height:1.6;color:var(--gray-900)}
</style>
</head>
<body>

<!-- LOGIN -->
<div id="login-screen">
  <div class="login-card">
    <div class="login-logo">FUNDAMÁS</div>
    <div class="login-org">Fundación Amigos Solidarios · Buga, Valle del Cauca</div>
    <div class="login-divider"></div>
    <div class="login-err" id="login-err">Usuario o contraseña incorrectos. Intenta de nuevo.</div>
    <label class="login-label">Usuario</label>
    <input class="login-input" id="inp-user" type="text" autocomplete="username" placeholder="Tu usuario...">
    <label class="login-label">Contraseña</label>
    <input class="login-input" id="inp-pass" type="password" autocomplete="current-password" placeholder="Tu contraseña...">
    <button class="login-btn" onclick="doLogin()">Ingresar al sistema</button>
    <div class="login-footer">Sistema de Gestión 2026 — Acceso restringido</div>
  </div>
</div>

<!-- APP -->
<div id="app">
  <nav class="topnav">
    <div class="nav-logo">FUNDAMÁS</div>
    <div style="display:flex;align-items:center;gap:10px">
      <div class="nav-avatar" id="nav-av"></div>
      <div>
        <div class="nav-name" id="nav-name"></div>
        <div class="nav-role-pill" id="nav-role"></div>
      </div>
      <button class="logout-btn" onclick="doLogout()">Cerrar sesión</button>
    </div>
  </nav>
  <div class="app-body">
    <div class="screen" id="screen-lider"></div>
    <div class="screen" id="screen-admin"></div>
    <div class="screen" id="screen-logistica"></div>
    <div class="screen" id="screen-comunicaciones"></div>
  </div>
</div>

<script>
const ML=['Ene','Feb','Mar','Abr','May','Jun','Jul','Ago','Sep','Oct','Nov','Dic'];
const MS=[3,4,5,6,7,8,9,10,11];
const COM=[
  {val:'c1',label:'C1 — Débil (10.4%)'},{val:'c2',label:'C2 — Débil (10.9%)'},
  {val:'c3',label:'C3 — Media (11.3%)'},{val:'c4',label:'C4 — Fuerte (18.8%)'},
  {val:'c5',label:'C5 — Fuerte (17.7%)'},{val:'c6',label:'C6 — Fuerte (20.5%)'},
];
const FZ={c1:'debil',c2:'debil',c3:'media',c4:'fuerte',c5:'fuerte',c6:'fuerte'};
const CS={c1:'C1',c2:'C2',c3:'C3',c4:'C4',c5:'C5',c6:'C6'};

const ROLE_COLORS={
  admin:{bg:'#C53030',pill:'background:var(--red-light);color:var(--red-dark)'},
  logistica:{bg:'#854F0B',pill:'background:var(--amber-light);color:var(--amber)'},
  comunicaciones:{bg:'#185FA5',pill:'background:var(--blue-light);color:var(--blue)'},
  lider:{bg:'#2D6A4F',pill:'background:var(--green-light);color:var(--green)'},
};

const USERS={
  admin:{role:'admin',display:'Administrador',name:'Admin'},
  logistica:{role:'logistica',display:'Jefe de Logística',name:'Logística'},
  comunicaciones:{role:'comunicaciones',display:'Dir. Comunicaciones',name:'Comunicaciones'},
  katherine:{role:'lider',pid:'brigadas',display:'Katherine Jiménez',name:'Katherine'},
  julian:{role:'lider',pid:'festival',display:'Julián Arce',name:'Julián'},
  luz:{role:'lider',pid:'late',display:'Luz Stella Marín',name:'Luz'},
  adrian:{role:'lider',pid:'comunarte',display:'Adrián Agudelo',name:'Adrián'},
  miyerlandy:{role:'lider',pid:'mercaton',display:'Miyerlandy Segura',name:'Miyerlandy'},
  johan:{role:'lider',pid:'acciones',display:'Johan Lozano',name:'Johan'},
  laionel:{role:'lider',pid:'semillero',display:'Laionel Ramírez',name:'Laionel'},
  claudia:{role:'lider',pid:'padrinos',display:'Claudia Martínez',name:'Claudia'},
  carol:{role:'lider',pid:'escuela',display:'Carol Suarez',name:'Carol'},
};

const PROGS=[
  {id:'brigadas',name:'Brigadas integrales de la solidaridad',resp:'Katherine Jiménez',meta:950,
   meses:[0,0,0,1,1,1,1,1,1,1,1,1],
   kpis:[
     {n:'Servicios prestados',v:'950',fixed:true},
     {n:'Barrios atendidos',v:'9',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Voluntarios de salud, IPS aliadas, insumos médicos'},
  {id:'festival',name:'Festival Kanino & Felino',resp:'Julián Arce',meta:1200,
   meses:[0,0,0,1,1,1,1,1,1,1,1,1],
   kpis:[
     {n:'Animales atendidos',v:'1.200',fixed:true},
     {n:'Festivales realizados',v:'9',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Voluntarios veterinarios, insumos, alimento donado'},
  {id:'late',name:'Late Chocolate',resp:'Luz Stella Marín',meta:550,
   meses:[0,0,0,1,1,1,1,1,1,1,1,1],
   kpis:[
     {n:'Personas beneficiadas',v:'550',fixed:true},
     {n:'Recorridos semanales',v:'36',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Alimentos, ropa, higiene, cocinas comunitarias'},
  {id:'comunarte',name:'Comunarte',resp:'Adrián Agudelo',meta:1000,
   meses:[0,0,0,0,1,0,1,0,1,0,1,0],
   kpis:[
     {n:'Beneficiarios',v:'1.000',fixed:true},
     {n:'Jornadas realizadas',v:'6',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Materiales artísticos, espacios, equipo audiovisual'},
  {id:'mercaton',name:'Mercatón Solidaria',resp:'Miyerlandy Segura',meta:240,
   meses:[0,0,0,0,0,1,1,0,0,0,1,1],
   kpis:[
     {n:'Familias beneficiadas',v:'240',fixed:true},
     {n:'Prendas entregadas',v:'300',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Alimentos, vestido, juguetes, transporte'},
  {id:'acciones',name:'Acciones Solidarias',resp:'Johan Lozano',meta:2000,
   meses:[0,0,0,1,1,1,1,1,1,1,1,1],
   kpis:[
     {n:'Personas beneficiadas',v:'2.000',fixed:true},
     {n:'Organizaciones aliadas',v:'5',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Red voluntarios, comunicaciones'},
  {id:'semillero',name:'Semillero de Liderazgo',resp:'Laionel Ramírez',meta:35,
   meses:[0,0,0,1,1,1,1,0,1,1,1,0],
   kpis:[
     {n:'Jóvenes beneficiados',v:'35',fixed:true},
     {n:'Encuentros realizados',v:'27',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Facilitadores, materiales, espacio de reunión'},
  {id:'padrinos',name:'Padrinos Solidarios',resp:'Claudia Martínez',meta:520,
   meses:[0,0,0,0,0,0,0,1,1,0,1,1],
   kpis:[
     {n:'Niños apadrinados',v:'520',fixed:true},
     {n:'Juguetes entregados',v:'600',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Padrinos voluntarios, juguetes y ropa donados'},
  {id:'escuela',name:'Escuela de Liderazgo Social',resp:'Carol Suarez',meta:500,
   meses:[0,0,0,1,1,1,1,1,1,1,1,1],
   kpis:[
     {n:'Voluntarios formados',v:'500',fixed:true},
     {n:'Temas abordados',v:'45',fixed:true},
     {n:'Hito 3',v:'Meta...',fixed:false},
     {n:'Hito 4',v:'Meta...',fixed:false}
   ],
   rec:'Facilitadores, plataforma virtual, universidades aliadas'},
];

// Estado global
const GS={};
PROGS.forEach(p=>{
  GS[p.id]={
    saved:false,
    zonas:[newZona()],
    kpis:p.kpis.map(k=>({n:k.n,origN:k.n,v:k.v,origV:k.v,ed:false,fixed:k.fixed}))
  };
});

function newZona(){
  return {com:'c1',barrio:'',direccion:'',fecha:'',hi:'',hf:'',notaLog:'',notaCom:''};
}

let CU=null;

// AUTH
function doLogin(){
  const u=document.getElementById('inp-user').value.trim().toLowerCase();
  const p=document.getElementById('inp-pass').value.trim().toLowerCase();
  const err=document.getElementById('login-err');
  if(USERS[u]&&p===u){
    err.style.display='none';
    CU={...USERS[u],key:u};
    startApp();
  } else {
    err.style.display='block';
    document.getElementById('inp-pass').value='';
  }
}
document.getElementById('inp-pass').addEventListener('keydown',e=>{if(e.key==='Enter')doLogin()});
document.getElementById('inp-user').addEventListener('keydown',e=>{if(e.key==='Enter')document.getElementById('inp-pass').focus()});

function doLogout(){
  CU=null;
  document.getElementById('app').style.display='none';
  document.getElementById('login-screen').style.display='flex';
  document.getElementById('inp-user').value='';
  document.getElementById('inp-pass').value='';
  document.getElementById('login-err').style.display='none';
}

function startApp(){
  document.getElementById('login-screen').style.display='none';
  document.getElementById('app').style.display='flex';
  const rc=ROLE_COLORS[CU.role]||ROLE_COLORS.lider;
  const av=document.getElementById('nav-av');
  av.textContent=CU.name.substring(0,2).toUpperCase();
  av.style.background=rc.bg;
  document.getElementById('nav-name').textContent=CU.display;
  const rp=document.getElementById('nav-role');
  rp.style.cssText=rc.pill;
  rp.textContent=CU.role==='admin'?'Administrador':CU.role==='logistica'?'Jefe de Logística':CU.role==='comunicaciones'?'Dir. Comunicaciones':'Líder de programa';
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  if(CU.role==='lider'){buildLider(CU.pid);document.getElementById('screen-lider').classList.add('active');}
  else if(CU.role==='admin'){buildAdmin();document.getElementById('screen-admin').classList.add('active');}
  else if(CU.role==='logistica'){buildLogistica();document.getElementById('screen-logistica').classList.add('active');}
  else if(CU.role==='comunicaciones'){buildComunicaciones();document.getElementById('screen-comunicaciones').classList.add('active');}
}

// HELPERS
function ini(n){return n.split(' ').slice(0,2).map(w=>w[0]).join('').toUpperCase()}
function cOpts(s){return COM.map(c=>`<option value="${c.val}"${s===c.val?' selected':''}>${c.label}</option>`).join('')}
function ff(f){if(!f)return '—';const[y,mo,d]=f.split('-');return`${d}/${mo}/${y}`}
function fh(h){return h||'—'}
function dr(hi,hf){
  if(!hi||!hf)return '—';
  const[ah,am]=hi.split(':').map(Number),[bh,bm]=hf.split(':').map(Number);
  const m=(bh*60+bm)-(ah*60+am);if(m<=0)return '—';
  const h=Math.floor(m/60),r=m%60;return h>0?(r>0?`${h}h ${r}min`:`${h}h`):`${r}min`;
}
function tc(c){return 'tag-'+(FZ[c]||'media')}
function tl(c){const f=FZ[c]||'media';return f==='debil'?'Débil':f==='media'?'Media':'Fuerte'}

// ZONA
function uz(pid,i,f,v){GS[pid].zonas[i][f]=v}
function az(pid){
  GS[pid].zonas.push(newZona());
  document.getElementById('zr-'+pid).innerHTML=GS[pid].zonas.map((_,i)=>zHTML(pid,i)).join('');
}
function dz(pid,i){
  if(GS[pid].zonas.length===1)return;
  GS[pid].zonas.splice(i,1);
  document.getElementById('zr-'+pid).innerHTML=GS[pid].zonas.map((_,i)=>zHTML(pid,i)).join('');
}

function zHTML(pid,i){
  const z=GS[pid].zonas[i];
  const cd=GS[pid].zonas.length>1;
  return `<div class="zona-card">
    <div class="zona-header">
      <span class="zona-num">Zona ${i+1}</span>
      ${cd?`<button class="zona-del" onclick="dz('${pid}',${i})">Eliminar zona</button>`:''}
    </div>
    <div class="zona-fields">
      <div class="zr zr2">
        <div class="fl"><span class="fl-lbl">Comuna</span>
          <select onchange="uz('${pid}',${i},'com',this.value)">${cOpts(z.com)}</select></div>
        <div class="fl"><span class="fl-lbl">Barrio o sector</span>
          <input type="text" placeholder="Ej: Barrio Las Américas" value="${z.barrio}" oninput="uz('${pid}',${i},'barrio',this.value)"></div>
      </div>
      <div class="zr" style="grid-template-columns:1fr">
        <div class="fl"><span class="fl-lbl">Dirección exacta de la actividad</span>
          <input type="text" placeholder="Ej: Cra 14 # 16-67, Parque Central, Sede Guadalajara..." value="${z.direccion}" oninput="uz('${pid}',${i},'direccion',this.value)"></div>
      </div>
      <div class="zr zr4">
        <div class="fl"><span class="fl-lbl">Fecha</span>
          <input type="date" value="${z.fecha}" oninput="uz('${pid}',${i},'fecha',this.value)"></div>
        <div class="fl"><span class="fl-lbl">Hora inicio</span>
          <input type="time" value="${z.hi}" oninput="uz('${pid}',${i},'hi',this.value)"></div>
        <div class="fl"><span class="fl-lbl">Hora fin</span>
          <input type="time" value="${z.hf}" oninput="uz('${pid}',${i},'hf',this.value)"></div>
        <div></div>
      </div>
    </div>
    <div class="zona-notas">
      <div class="nota-log">
        <div class="nota-zona-title log-color">Nota para logística</div>
        <div class="fl"><textarea placeholder="Transporte, carpas, sillas, refrigerios, insumos especiales..." oninput="uz('${pid}',${i},'notaLog',this.value)">${z.notaLog}</textarea></div>
      </div>
      <div class="nota-com">
        <div class="nota-zona-title com-color">descripción de la actividad</div>
        <div class="fl"><textarea placeholder="objetivos de la actividad a realizar..." oninput="uz('${pid}',${i},'notaCom',this.value)">${z.notaCom}</textarea></div>
      </div>
    </div>
  </div>`;
}

// KPI
function ek(pid,i){GS[pid].kpis[i].ed=true;document.getElementById('kpis-'+pid).innerHTML=kHTML(pid);}
function ck(pid,i){
  const n=document.getElementById(`kn-${pid}-${i}`);
  const v=document.getElementById(`kv-${pid}-${i}`);
  if(n&&n.value.trim())GS[pid].kpis[i].n=n.value.trim();
  if(v&&v.value.trim())GS[pid].kpis[i].v=v.value.trim();
  GS[pid].kpis[i].ed=false;
  document.getElementById('kpis-'+pid).innerHTML=kHTML(pid);
}
function xk(pid,i){GS[pid].kpis[i].ed=false;document.getElementById('kpis-'+pid).innerHTML=kHTML(pid);}

function kHTML(pid){
  const kpis=GS[pid].kpis;
  const fixed=kpis.filter(k=>k.fixed);
  const libre=kpis.filter(k=>!k.fixed);
  let html='';
  // Primeros 2 — fijos (solo editar valor)
  html+=`<div class="kpi-section-label">Indicadores de seguimiento — define tus propias metas</div>`;
  html+=`<div class="kpi-grid" style="margin-bottom:14px">`;
  fixed.forEach((k,fi)=>{
    const i=kpis.indexOf(k);
    const ch=k.v!==k.origV;
    if(k.ed) {
      html+=`<div class="kpi">
        <div class="kpi-top"><span class="kpi-lbl">${k.n}</span></div>
        <input class="kpi-val-ed" id="kv-${pid}-${i}" value="${k.v}" placeholder="Tu meta...">
        <div class="kpi-btns">
          <button class="kpi-ok" onclick="ck('${pid}',${i})">Confirmar</button>
          <button class="kpi-cancel" onclick="xk('${pid}',${i})">Cancelar</button>
        </div>
        ${ch?`<div class="kpi-orig">Original: ${k.origV}</div>`:''}
      </div>`;
    } else {
      html+=`<div class="kpi">
        <div class="kpi-top">
          <span class="kpi-lbl">${k.n}${ch?'<span class="kpi-dot"></span>':''}</span>
          <button class="kpi-edit-btn" onclick="ek('${pid}',${i})">Editar meta</button>
        </div>
        <div class="kpi-val">${k.v}</div>
        ${ch?`<div class="kpi-orig">Original: ${k.origV}</div>`:''}
      </div>`;
    }
  });
  html+=`</div>`;
  // Últimos 2 — hitos libres (editar nombre y valor)
  html+=`<div class="kpi-section-label">Hitos del programa</div>`;
  html+=`<div class="kpi-grid">`;
  libre.forEach((k)=>{
    const i=kpis.indexOf(k);
    const ch=k.n!==k.origN||k.v!==k.origV;
    if(k.ed){
      html+=`<div class="kpi">
        <div class="kpi-top">
          <input class="kpi-lbl-ed" id="kn-${pid}-${i}" value="${k.n}" placeholder="Nombre del hito...">
        </div>
        <input class="kpi-val-ed" id="kv-${pid}-${i}" value="${k.v}" placeholder="Tu meta...">
        <div class="kpi-btns">
          <button class="kpi-ok" onclick="ck('${pid}',${i})">Confirmar</button>
          <button class="kpi-cancel" onclick="xk('${pid}',${i})">Cancelar</button>
        </div>
        ${ch?`<div class="kpi-orig">Original: ${k.origN} / ${k.origV}</div>`:''}
      </div>`;
    } else {
      html+=`<div class="kpi">
        <div class="kpi-top">
          <span class="kpi-lbl">${k.n}${ch?'<span class="kpi-dot"></span>':''}</span>
          <button class="kpi-edit-btn" onclick="ek('${pid}',${i})">Editar</button>
        </div>
        <div class="kpi-val">${k.v}</div>
        ${ch?`<div class="kpi-orig">Original: ${k.origN} / ${k.origV}</div>`:''}
      </div>`;
    }
  });
  html+=`</div>`;
  return html;
}

// ── URL DEL APPS SCRIPT — pega aquí tu Web App URL ────────
const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbzCrgVexakWY7cOcg3pqGLbyEyP1rmkSpr6mNIQwOC5sXLvkcbVfS5kdNJOwcwXo0oD/exec';

// ── ENVÍO A GOOGLE SHEETS ──────────────────────────────────
async function enviarASheets(pid){
  if(!APPS_SCRIPT_URL || APPS_SCRIPT_URL === 'PEGA_AQUI_TU_WEB_APP_URL'){
    console.warn('Apps Script URL no configurada. Los datos se guardan solo localmente.');
    return {ok:false, local:true};
  }
  const p   = PROGS.find(x=>x.id===pid);
  const gs  = GS[pid];
  const ke  = gs.kpis.filter(k=>k.n!==k.origN||k.v!==k.origV).length;
  const payload = {
    type      : 'full',
    programa  : p.name,
    lider     : p.resp,
    metasEditadas: ke,
    zonas     : gs.zonas,
    kpis      : gs.kpis
  };
  try {
    const res = await fetch(APPS_SCRIPT_URL, {
      method : 'POST',
      mode   : 'no-cors',
      headers: {'Content-Type':'application/json'},
      body   : JSON.stringify(payload)
    });
    return {ok:true};
  } catch(err){
    console.error('Error enviando a Sheets:', err);
    return {ok:false, error:err.message};
  }
}

// SAVE
async function sv(pid){
  GS[pid].saved = true;
  const t = document.getElementById('stag-'+pid);
  const btn = document.querySelector(`button[onclick="sv('${pid}')"]`);

  // Estado visual: enviando
  if(btn){ btn.textContent='Guardando...'; btn.disabled=true; }

  const result = await enviarASheets(pid);

  // Estado visual: resultado
  if(btn){ btn.textContent='Guardar y reportar'; btn.disabled=false; }
  if(t){
    if(result.local){
      t.textContent = 'Guardado localmente (configura Sheets para sincronizar)';
      t.style.background = 'var(--amber-light)';
      t.style.color = 'var(--amber)';
    } else if(result.ok){
      t.textContent = 'Guardado y enviado a Google Sheets ✓';
      t.style.background = 'var(--green-light)';
      t.style.color = 'var(--green)';
    } else {
      t.textContent = 'Guardado local (error de conexión con Sheets)';
      t.style.background = 'var(--amber-light)';
      t.style.color = 'var(--amber)';
    }
    t.style.display='inline-block';
    setTimeout(()=>{t.style.display='none';},4000);
  }
}
function tg(id){
  document.getElementById('body-'+id).classList.toggle('open');
  document.getElementById('chev-'+id).classList.toggle('open');
}

// BUILD LÍDER
function buildLider(pid){
  const p=PROGS.find(x=>x.id===pid);
  const gs=GS[pid];
  const zf=gs.zonas.filter(z=>z.barrio||z.fecha||z.direccion).length;
  const ke=gs.kpis.filter(k=>k.n!==k.origN||k.v!==k.origV).length;
  document.getElementById('screen-lider').innerHTML=`
    <div class="page-title">${p.name}</div>
    <div class="page-sub">Tu panel de gestión · Abril – Diciembre 2026</div>
    <div class="stats-grid">
      <div class="stat-card"><div class="stat-label">Meta principal</div><div class="stat-val red">${p.meta.toLocaleString()}</div></div>
      <div class="stat-card"><div class="stat-label">Zonas registradas</div><div class="stat-val">${zf}</div></div>
      <div class="stat-card"><div class="stat-label">Metas/hitos editados</div><div class="stat-val">${ke}</div></div>
      <div class="stat-card"><div class="stat-label">Estado</div><div class="stat-val" style="font-size:14px;color:${gs.saved?'var(--green)':'var(--amber)'}">${gs.saved?'Guardado':'Pendiente'}</div></div>
    </div>

    <div class="sec">Cronograma abril – diciembre 2026</div>
    <div class="crono-wrap" style="margin-bottom:18px">
      <div class="crono">
        <div class="crono-l">Actividad</div>
        ${MS.map(i=>`<div class="crono-h">${ML[i]}</div>`).join('')}
        <div class="crono-l"></div>
        ${MS.map(i=>`<div class="crono-c${p.meses[i]?' act':''}"></div>`).join('')}
      </div>
      <div class="crono-leg">
        <span><span class="leg-sq" style="background:var(--red)"></span>Mes activo</span>
        <span><span class="leg-sq" style="background:var(--gray-100);border:1px solid var(--gray-200)"></span>Sin actividad</span>
      </div>
    </div>

    <div class="sec">Zonas de intervención</div>
    <div class="tbox" style="margin-bottom:18px">
      <div class="t-hint">Por cada zona registra: la comuna, el barrio, la dirección exacta, fecha y horario. Agrega también las notas para logística y para comunicaciones.</div>
      <div id="zr-${pid}">${gs.zonas.map((_,i)=>zHTML(pid,i)).join('')}</div>
      <div class="t-actions">
        <button class="btn btn-ghost" onclick="az('${pid}')">+ Agregar zona</button>
      </div>
    </div>

    <div id="kpis-${pid}">${kHTML(pid)}</div>

    <div class="sec" style="margin-top:18px">Responsable del programa</div>
    <div class="resp-wrap" style="margin-bottom:24px">
      <div class="resp-row">
        <div class="resp-av">${ini(p.resp)}</div>
        <div><div class="resp-name">${p.resp}</div><div class="resp-role">Director/a del programa</div></div>
        <span class="badge-lider">Líder</span>
      </div>
      <div class="rec-txt">${p.rec}</div>
    </div>

    <div style="display:flex;justify-content:flex-end;gap:10px;padding-bottom:2rem">
      <span class="saved-tag" id="stag-${pid}">Guardado correctamente</span>
      <button class="btn btn-red" onclick="sv('${pid}')">Guardar y reportar</button>
    </div>`;
}

// BUILD ADMIN
function buildAdmin(){
  const total=PROGS.reduce((a,p)=>a+(GS[p.id].saved?1:0),0);
  const zonas=PROGS.reduce((a,p)=>a+GS[p.id].zonas.filter(z=>z.barrio||z.fecha||z.direccion).length,0);
  const metas=PROGS.reduce((a,p)=>a+GS[p.id].kpis.filter(k=>k.n!==k.origN||k.v!==k.origV).length,0);
  document.getElementById('screen-admin').innerHTML=`
    <div class="page-title">Panel administrativo</div>
    <div class="page-sub">Visión general · Dir. Planeación: Camilo Campo</div>
    <div class="stats-grid">
      <div class="stat-card"><div class="stat-label">Programas totales</div><div class="stat-val">9</div></div>
      <div class="stat-card"><div class="stat-label">Reportes guardados</div><div class="stat-val red">${total}</div></div>
      <div class="stat-card"><div class="stat-label">Zonas registradas</div><div class="stat-val">${zonas}</div></div>
      <div class="stat-card"><div class="stat-label">Metas/hitos editados</div><div class="stat-val">${metas}</div></div>
    </div>
    <div class="prog-grid">
      ${PROGS.map(p=>{
        const gs=GS[p.id];
        const ed=gs.kpis.filter(k=>k.n!==k.origN||k.v!==k.origV).length;
        const zf=gs.zonas.filter(z=>z.barrio||z.fecha||z.direccion).length;
        const hasLog=gs.zonas.some(z=>z.notaLog);
        const hasCom=gs.zonas.some(z=>z.notaCom);
        return `<div class="prog-mini">
          <div class="prog-mini-top">
            <div class="status-dot" style="background:${gs.saved?'var(--green)':'var(--gray-200)'}"></div>
            <div style="font-size:13px;font-weight:500;line-height:1.3">${p.name}</div>
          </div>
          <div style="font-size:11px;color:var(--gray-400)">${p.resp}</div>
          <div style="font-size:11px;color:var(--gray-400);margin-top:6px">${gs.saved?'<span style="color:var(--green);font-weight:500">Reportado</span>':'<span style="color:var(--amber)">Pendiente</span>'} · ${zf} zonas · ${ed} editados</div>
          <div style="display:flex;gap:5px;margin-top:6px;flex-wrap:wrap">
            ${hasLog?`<span style="font-size:10px;background:var(--amber-light);color:var(--amber);padding:2px 7px;border-radius:20px">Nota logística</span>`:''}
            ${hasCom?`<span style="font-size:10px;background:var(--blue-light);color:var(--blue);padding:2px 7px;border-radius:20px">Nota comunicaciones</span>`:''}
          </div>
        </div>`;
      }).join('')}
    </div>
    <div class="sec">Detalle completo</div>
    ${PROGS.map(p=>`
    <div class="card">
      <div class="card-hdr" onclick="tg('adm-${p.id}')">
        <div class="card-dot"></div>
        <div class="card-name">${p.name}</div>
        <div class="card-meta">${p.resp} · ${GS[p.id].saved?'<span style="color:var(--green);font-weight:500">Reportado</span>':'<span style="color:var(--amber)">Pendiente</span>'}</div>
        <div class="card-chev" id="chev-adm-${p.id}">▼</div>
      </div>
      <div class="card-body" id="body-adm-${p.id}">
        <div class="sec">Indicadores y hitos</div>
        <div class="kpi-grid" style="margin-bottom:14px">
          ${GS[p.id].kpis.map(k=>`<div class="kpi">
            <div class="kpi-top"><span class="kpi-lbl">${k.n}${k.n!==k.origN||k.v!==k.origV?'<span class="kpi-dot"></span>':''}</span></div>
            <div class="kpi-val">${k.v}</div>
            ${k.n!==k.origN||k.v!==k.origV?`<div class="kpi-orig">Original: ${k.origN} / ${k.origV}</div>`:''}
          </div>`).join('')}
        </div>
        <div class="sec">Zonas de intervención</div>
        ${GS[p.id].zonas.map((z,i)=>`
        <div style="background:var(--gray-50);border:1px solid var(--gray-200);border-radius:8px;margin-bottom:8px;overflow:hidden">
          <div style="padding:10px 14px;border-bottom:1px solid var(--gray-100)">
            <div style="font-size:10px;font-weight:600;color:var(--gray-400);text-transform:uppercase;letter-spacing:.05em;margin-bottom:8px">Zona ${i+1}</div>
            <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr 1fr;gap:10px;font-size:12px">
              <div><span style="color:var(--gray-400);font-size:11px;display:block;margin-bottom:2px">Comuna</span>${CS[z.com]||z.com} <span class="${tc(z.com)}">${tl(z.com)}</span></div>
              <div><span style="color:var(--gray-400);font-size:11px;display:block;margin-bottom:2px">Barrio</span>${z.barrio||'—'}</div>
              <div><span style="color:var(--gray-400);font-size:11px;display:block;margin-bottom:2px">Dirección</span>${z.direccion||'—'}</div>
              <div><span style="color:var(--gray-400);font-size:11px;display:block;margin-bottom:2px">Fecha</span>${ff(z.fecha)}</div>
              <div><span style="color:var(--gray-400);font-size:11px;display:block;margin-bottom:2px">Horario</span>${fh(z.hi)} – ${fh(z.hf)} <span style="color:var(--gray-400)">${dr(z.hi,z.hf)}</span></div>
            </div>
          </div>
          ${z.notaLog||z.notaCom?`<div class="notas-panel" style="padding:10px 14px;background:var(--white)">
            ${z.notaLog?`<div class="nota-block log-bg"><div class="nota-block-title">Nota logística</div><p>${z.notaLog}</p></div>`:'<div></div>'}
            ${z.notaCom?`<div class="nota-block com-bg"><div class="nota-block-title">Nota comunicaciones</div><p>${z.notaCom}</p></div>`:'<div></div>'}
          </div>`:''}
        </div>`).join('')}
      </div>
    </div>`).join('')}`;
}

// BUILD LOGÍSTICA
function buildLogistica(){
  const rows=getRows();
  document.getElementById('screen-logistica').innerHTML=`
    <div class="page-title">Panel de logística</div>
    <div class="page-sub">Jornadas, fechas, direcciones y necesidades de todos los programas</div>
    ${statsHTML(rows)}
    <div class="export-bar"><button class="btn btn-ghost" onclick="exportCSV('log')">Exportar CSV</button></div>
    ${rows.length===0?`<div class="empty-log">Ningún líder ha guardado su reporte aún.</div>`:`
    <div class="tbl-wrap"><table class="log-table">
      <thead><tr>
        <th>Programa</th><th>Líder</th><th>Zona</th><th>Comuna</th><th>Barrio</th><th>Dirección</th>
        <th>Fecha</th><th>Inicio</th><th>Fin</th><th>Duración</th><th>Prioridad</th>
        <th>KPI 1</th><th>Meta</th><th>KPI 2</th><th>Meta</th>
        <th>Hito 1</th><th>Meta</th><th>Hito 2</th><th>Meta</th>
        <th>Nota logística</th>
      </tr></thead>
      <tbody>${rows.map((r,idx)=>`<tr>
        <td>${r.prog}</td><td>${r.resp}</td><td style="font-size:11px;color:var(--gray-400)">Zona ${r.zIdx+1}</td>
        <td>${CS[r.com]||r.com}</td><td>${r.barrio||'—'}</td>
        <td class="dir-txt">${r.direccion||'—'}</td>
        <td>${ff(r.fecha)}</td><td>${fh(r.hi)}</td><td>${fh(r.hf)}</td>
        <td>${dr(r.hi,r.hf)}</td>
        <td><span class="${tc(r.com)}">${tl(r.com)}</span></td>
        ${r.kpis.map(k=>`<td style="font-size:11px;color:var(--gray-400)">${k.n}</td><td><strong>${k.v}</strong></td>`).join('')}
        <td>${r.notaLog?`<span class="nota-pill-log" title="${r.notaLog}">${r.notaLog}</span>`:'—'}</td>
      </tr>`).join('')}</tbody>
    </table></div>`}
    ${notasPorProg('log')}`;
}

// BUILD COMUNICACIONES
function buildComunicaciones(){
  const rows=getRows();
  document.getElementById('screen-comunicaciones').innerHTML=`
    <div class="page-title">Panel de comunicaciones</div>
    <div class="page-sub">Cobertura, material gráfico y necesidades de comunicación por programa</div>
    ${statsHTML(rows)}
    <div class="export-bar"><button class="btn btn-ghost" onclick="exportCSV('com')">Exportar CSV</button></div>
    ${rows.length===0?`<div class="empty-log">Ningún líder ha guardado su reporte aún.</div>`:`
    <div class="tbl-wrap"><table class="log-table">
      <thead><tr>
        <th>Programa</th><th>Líder</th><th>Zona</th><th>Comuna</th><th>Barrio</th><th>Dirección</th>
        <th>Fecha</th><th>Inicio</th><th>Fin</th><th>Duración</th><th>Prioridad</th>
        <th>KPI 1</th><th>Meta</th><th>KPI 2</th><th>Meta</th>
        <th>Hito 3</th><th>Meta</th><th>Hito 4</th><th>Meta</th>
        <th>Nota comunicaciones</th>
      </tr></thead>
      <tbody>${rows.map(r=>`<tr>
        <td>${r.prog}</td><td>${r.resp}</td><td style="font-size:11px;color:var(--gray-400)">Zona ${r.zIdx+1}</td>
        <td>${CS[r.com]||r.com}</td><td>${r.barrio||'—'}</td>
        <td class="dir-txt">${r.direccion||'—'}</td>
        <td>${ff(r.fecha)}</td><td>${fh(r.hi)}</td><td>${fh(r.hf)}</td>
        <td>${dr(r.hi,r.hf)}</td>
        <td><span class="${tc(r.com)}">${tl(r.com)}</span></td>
        ${r.kpis.map(k=>`<td style="font-size:11px;color:var(--gray-400)">${k.n}</td><td><strong>${k.v}</strong></td>`).join('')}
        <td>${r.notaCom?`<span class="nota-pill-com" title="${r.notaCom}">${r.notaCom}</span>`:'—'}</td>
      </tr>`).join('')}</tbody>
    </table></div>`}
    ${notasPorProg('com')}`;
}

function getRows(){
  const rows=[];
  PROGS.forEach(p=>{
    if(!GS[p.id].saved)return;
    GS[p.id].zonas.forEach((z,zIdx)=>{
      rows.push({prog:p.name,resp:p.resp,kpis:GS[p.id].kpis,zIdx,...z});
    });
  });
  return rows.sort((a,b)=>{if(a.fecha&&b.fecha)return a.fecha.localeCompare(b.fecha);if(a.fecha)return -1;if(b.fecha)return 1;return 0;});
}

function statsHTML(rows){
  return `<div class="stats-grid">
    <div class="stat-card"><div class="stat-label">Jornadas reportadas</div><div class="stat-val red">${rows.length}</div></div>
    <div class="stat-card"><div class="stat-label">Programas guardados</div><div class="stat-val">${PROGS.filter(p=>GS[p.id].saved).length}</div></div>
    <div class="stat-card"><div class="stat-label">Con nota</div><div class="stat-val">${rows.filter(r=>r.notaLog||r.notaCom).length}</div></div>
    <div class="stat-card"><div class="stat-label">Período</div><div class="stat-val" style="font-size:14px">Abr–Dic 2026</div></div>
  </div>`;
}

function notasPorProg(tipo){
  const key=tipo==='log'?'notaLog':'notaCom';
  const cls=tipo==='log'?'log-bg nota-block':'com-bg nota-block';
  const ttl=tipo==='log'?'Nota de logística':'Nota de comunicaciones';
  const hayNotas=PROGS.some(p=>GS[p.id].zonas.some(z=>z[key]));
  if(!hayNotas) return `<div class="sec">Notas por programa</div><div class="empty-log">No hay notas registradas aún.</div>`;
  let html=`<div class="sec">Notas por programa</div>`;
  PROGS.forEach(p=>{
    const zonas=GS[p.id].zonas.filter(z=>z[key]);
    if(!zonas.length)return;
    html+=`<div style="background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius);padding:14px;margin-bottom:8px">
      <div style="display:flex;align-items:center;gap:8px;margin-bottom:10px">
        <div class="resp-av" style="width:28px;height:28px;font-size:10px">${ini(p.resp)}</div>
        <div><div style="font-size:13px;font-weight:500">${p.name}</div>
        <div style="font-size:11px;color:var(--gray-400)">${p.resp}</div></div>
      </div>
      ${zonas.map((z,i)=>`<div class="${cls}" style="margin-bottom:6px">
        <div class="nota-block-title">${ttl} — Zona ${GS[p.id].zonas.indexOf(z)+1}${z.fecha?` · ${ff(z.fecha)}`:''}</div>
        <p>${z[key]}</p>
      </div>`).join('')}
    </div>`;
  });
  return html;
}

function exportCSV(tipo){
  const key=tipo==='log'?'notaLog':'notaCom';
  const rows=[['Programa','Líder','Zona','Comuna','Barrio','Dirección','Fecha','Inicio','Fin','Duración','Prioridad',
    'KPI 1','Meta 1','KPI 2','Meta 2','Hito 3','Meta 3','Hito 4','Meta 4',tipo==='log'?'Nota logística':'Nota comunicaciones']];
  PROGS.forEach(p=>{
    if(!GS[p.id].saved)return;
    const kpis=GS[p.id].kpis;
    GS[p.id].zonas.forEach((z,zIdx)=>{
      const f=FZ[z.com]||'media';
      rows.push([p.name,p.resp,`Zona ${zIdx+1}`,CS[z.com]||z.com,z.barrio||'',z.direccion||'',
        ff(z.fecha),fh(z.hi),fh(z.hf),dr(z.hi,z.hf),
        f==='debil'?'Alta':f==='media'?'Media':'Normal',
        kpis[0]?.n||'',kpis[0]?.v||'',kpis[1]?.n||'',kpis[1]?.v||'',
        kpis[2]?.n||'',kpis[2]?.v||'',kpis[3]?.n||'',kpis[3]?.v||'',
        z[key]||''
      ]);
    });
  });
  if(rows.length<=1){alert('No hay datos guardados para exportar.');return;}
  const csv=rows.map(r=>r.map(c=>`"${String(c).replace(/"/g,'""')}"`).join(',')).join('\n');
  const blob=new Blob(['\uFEFF'+csv],{type:'text/csv;charset=utf-8'});
  const url=URL.createObjectURL(blob);
  const a=document.createElement('a');a.href=url;a.download=`fundamas_2026_${tipo}.csv`;a.click();
  URL.revokeObjectURL(url);
}
</script>
</body>
</html>
