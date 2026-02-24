<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rito Ventures v14 — Desktop</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=DM+Mono:wght@300;400;500&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
:root {
  --bg:        #0a0a0a;
  --bg2:       #0f0f0f;
  --surface:   #141414;
  --surface2:  #1a1a1a;
  --surface3:  #212121;
  --border:    rgba(255,255,255,0.06);
  --border2:   rgba(255,255,255,0.10);
  /* accent: cool near-white replaces gold */
  --accent:      #c8c8c8;
  --accent2:     #e8e8e8;
  --accent-dim:  rgba(200,200,200,0.07);
  --accent-glow: rgba(200,200,200,0.10);
  /* legacy aliases */
  --gold:      var(--accent);
  --gold2:     var(--accent2);
  --gold-dim:  var(--accent-dim);
  --gold-glow: var(--accent-glow);
  /* semantic — muted, professional */
  --green:     #4a9e74;
  --green-dim: rgba(74,158,116,0.08);
  --red:       #a84848;
  --red-dim:   rgba(168,72,72,0.08);
  --blue:      #4a7aa0;
  --blue-dim:  rgba(74,122,160,0.08);
  --amber:     #9e8044;
  --amber-dim: rgba(158,128,68,0.08);
  /* text — pure white hierarchy */
  --text:      #ffffff;
  --text2:     #999999;
  --text3:     #555555;
  --shadow:    0 2px 16px rgba(0,0,0,0.6);
  --shadow-lg: 0 8px 40px rgba(0,0,0,0.8);
}

*{margin:0;padding:0;box-sizing:border-box;}

body{
  background:var(--bg);
  color:#ffffff;
  font-family:'Arial',sans-serif;
  font-size:14px;
  min-height:100vh;
  overflow-x:hidden;
}

/* ── SIDEBAR ── */
.sidebar{
  position:fixed;
  left:0;top:0;bottom:0;
  width:260px;
  background:var(--surface);
  border-right:1px solid var(--border);
  display:flex;
  flex-direction:column;
  z-index:100;
  overflow-y:auto;
}


/* Brand */
.brand{
  padding:24px 20px 20px;
  border-bottom:1px solid var(--border);
}
.brand-inner{
  display:flex;
  align-items:center;
  gap:16px;
}
.brand-logo-wrap{
  display:flex;
  flex-direction:column;
  line-height:1;
}
.brand-rito{
  font-family:'Cormorant Garamond','Georgia',serif;
  font-size:26px;
  font-weight:600;
  color:#ffffff;
  letter-spacing:0.01em;
  display:flex;
  align-items:center;
  gap:4px;
}
.brand-diamond{
  color:#c8c8c8;
  font-size:8px;
  margin-top:-10px;
  opacity:0.7;
}
.brand-ventures{
  font-family:'Arial',sans-serif;
  font-size:9.5px;
  font-weight:400;
  color:var(--text3);
  letter-spacing:0.22em;
  text-transform:uppercase;
  margin-top:2px;
}
.brand-divider{
  width:1px;
  height:32px;
  background:var(--border2);
  flex-shrink:0;
}
.brand-product{
  font-family:'Arial',sans-serif;
  font-size:9px;
  color:var(--text3);
  letter-spacing:0.14em;
  text-transform:uppercase;
  line-height:1.7;
}


/* Nav */
.nav{padding:12px 8px;flex:1;}

.nav-section{
  font-family:'Arial',sans-serif;
  font-size:9px;
  letter-spacing:0.22em;
  text-transform:uppercase;
  color:var(--text3);
  padding:14px 14px 5px;
  margin-top:4px;
}

.nav-btn{
  display:flex;
  align-items:center;
  gap:11px;
  padding:8px 14px;
  border-radius:6px;
  border:none;
  border-left:2px solid transparent;
  background:transparent;
  color:var(--text2);
  font-size:12.5px;
  font-weight:400;
  font-family:'Arial',sans-serif;
  cursor:pointer;
  transition:all 0.15s;
  width:100%;
  text-align:left;
  margin-bottom:1px;
  letter-spacing:0.01em;
}

.nav-btn:hover{
  background:rgba(255,255,255,0.04);
  color:rgba(255,255,255,0.75);
  border-left-color:rgba(255,255,255,0.15);
}
.nav-btn.active{
  background:rgba(255,255,255,0.05);
  color:#ffffff;
  border-left-color:rgba(255,255,255,0.55);
}

.nav-icon{
  width:18px;height:18px;
  display:flex;align-items:center;justify-content:center;
  flex-shrink:0;
  opacity:0.35;
  transition:opacity 0.15s;
}
.nav-btn:hover .nav-icon,.nav-btn.active .nav-icon{opacity:0.75;}

/* Verdict */
.verdict-wrap{
  padding:16px;
  border-top:1px solid var(--border);
}

.verdict{
  padding:12px 14px;
  border-radius:10px;
  background:var(--surface2);
  border:1px solid var(--border);
  display:flex;
  align-items:center;
  gap:10px;
  transition:all 0.4s;
}

.verdict.viavel{background:rgba(74,158,116,0.06);border-color:rgba(74,158,116,0.18);}
.verdict.atencao{background:rgba(158,128,68,0.06);border-color:rgba(158,128,68,0.18);}
.verdict.inviavel{background:rgba(168,72,72,0.06);border-color:rgba(168,72,72,0.18);}

.v-dot{
  width:8px;height:8px;
  border-radius:50%;
  background:var(--text3);
  flex-shrink:0;
  transition:all 0.4s;
}
.verdict.viavel .v-dot{background:var(--green);animation:pulse 3s ease-in-out infinite;}
.verdict.atencao .v-dot{background:var(--amber);}
.verdict.inviavel .v-dot{background:var(--red);}

@keyframes pulse{0%,100%{opacity:1;}50%{opacity:0.35;}}

.v-text{font-size:12px;font-weight:500;color:var(--text2);transition:color 0.4s;}
.verdict.viavel .v-text{color:var(--green);}
.verdict.atencao .v-text{color:var(--amber);}
.verdict.inviavel .v-text{color:var(--red);}

/* ── MAIN ── */
.main{margin-left:260px;min-height:100vh;position:relative;z-index:1;}

.topbar{
  background:var(--surface);
  border-bottom:1px solid var(--border);
  padding:14px 28px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:16px;
  position:sticky;
  top:0;
  z-index:50;
  backdrop-filter:blur(12px);
}

.topbar-left{display:flex;align-items:center;gap:14px;}

.topbar-crumb{
  font-family:'Arial',sans-serif;
  font-size:10px;
  color:var(--text3);
  letter-spacing:0.1em;
  text-transform:uppercase;
}

.topbar-title{
  font-family:'Arial',sans-serif;
  font-size:20px;
  font-weight:600;
  color:var(--text);
}

.topbar-actions{display:flex;gap:8px;}

.btn{
  display:inline-flex;
  align-items:center;
  gap:6px;
  padding:8px 16px;
  border-radius:8px;
  font-size:12px;
  font-weight:500;
  cursor:pointer;
  border:none;
  transition:all 0.2s;
  font-family:'Arial',sans-serif;
  letter-spacing:0.01em;
}

.btn-ghost{background:transparent;color:var(--text2);border:1px solid var(--border2);}
.btn-ghost:hover{background:var(--surface2);color:var(--text);}
.btn-gold{background:var(--text);color:#0a0a0a;font-weight:600;}
.btn-gold:hover{background:var(--accent2);transform:translateY(-1px);box-shadow:0 4px 16px rgba(0,0,0,0.4);}

/* ── CONTENT ── */
.content{padding:24px 28px 80px;}
.section{display:none;}
.section.active{display:block;animation:fadeUp 0.35s ease both;}

@keyframes fadeUp{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}

.sec-header{margin-bottom:24px;}
.sec-title{
  font-family:'Arial',sans-serif;
  font-size:32px;
  font-weight:600;
  letter-spacing:-0.02em;
  color:var(--text);
  margin-bottom:4px;
}
.sec-sub{font-size:13px;color:var(--text2);}

/* ── GRID ── */
.g2{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px;}
.g4{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;}

/* ── CARD ── */
.card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:14px;
  padding:20px;
  box-shadow:var(--shadow);
}

.card+.card,.card+.g2,.g2+.card,.card+.g4,.g4+.card{margin-top:14px;}

.card-hd{
  font-family:'Arial',sans-serif;
  font-size:9px;
  letter-spacing:0.16em;
  text-transform:uppercase;
  color:var(--text3);
  padding-bottom:14px;
  margin-bottom:16px;
  border-bottom:1px solid var(--border);
  display:flex;
  align-items:center;
  gap:8px;
}

.card-hd-dot{
  width:4px;height:4px;
  border-radius:50%;
  background:var(--text3);
  flex-shrink:0;
}

/* ── KPI ── */
.kpi{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:12px;
  padding:20px;
  box-shadow:var(--shadow);
  transition:border-color 0.2s;
  position:relative;
}

.kpi:hover{border-color:var(--border2);}

.kpi-label{
  font-family:'Arial',sans-serif;
  font-size:8.5px;
  letter-spacing:0.16em;
  text-transform:uppercase;
  color:var(--text3);
  margin-bottom:10px;
}

.kpi-val{
  font-family:'Arial',sans-serif;
  font-size:28px;
  font-weight:600;
  line-height:1;
  letter-spacing:-0.01em;
  color:var(--kpi-color,var(--text));
  margin-bottom:8px;
}

.kpi-tag{
  font-size:10px;
  font-weight:400;
  font-family:'Arial',sans-serif;
  letter-spacing:0.04em;
  color:var(--text3);
}

/* ── FIELDS ── */
.field{margin-bottom:13px;}
.field label{display:block;font-size:11px;font-weight:500;color:var(--text2);margin-bottom:5px;letter-spacing:0.01em;}

.field input,.field select{
  width:100%;
  background:var(--bg2);
  border:1px solid var(--border);
  border-radius:8px;
  padding:9px 12px;
  color:var(--text);
  font-family:'Arial',sans-serif;
  font-size:12px;
  outline:none;
  transition:border-color 0.2s,box-shadow 0.2s;
  appearance:none;
}

.field input:focus,.field select:focus{
  border-color:rgba(200,200,200,0.25);
  box-shadow:0 0 0 3px rgba(200,200,200,0.05);
}

.field-hint{font-size:10px;color:var(--text3);margin-top:4px;}
.fr{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.fr3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;}

.group-lbl{
  font-family:'Arial',sans-serif;
  font-size:9px;
  letter-spacing:0.18em;
  text-transform:uppercase;
  color:var(--text2);
  margin:18px 0 10px;
  display:flex;
  align-items:center;
  gap:10px;
}
.group-lbl::after{content:'';flex:1;height:1px;background:var(--border);}

/* ── TABLE ── */
table{width:100%;border-collapse:collapse;font-size:13px;}
thead tr{background:var(--surface2);}
th{padding:10px 14px;text-align:left;font-family:'Arial',sans-serif;font-size:9px;letter-spacing:0.12em;text-transform:uppercase;color:var(--text3);font-weight:400;border-bottom:1px solid var(--border);}
td{padding:10px 14px;border-bottom:1px solid var(--border);color:var(--text2);}
tr:last-child td{border-bottom:none;}
tr:hover td{background:var(--surface2);}
td.num,th.num{font-family:'Arial',sans-serif;text-align:right;}
.tg{color:var(--green);font-weight:600;}
.tr{color:var(--red);font-weight:600;}
.ta{color:var(--amber);font-weight:600;}
.tb{color:var(--blue);}

/* ── SCENARIO BARS ── */
.sbar{display:flex;align-items:center;gap:14px;margin-bottom:10px;}
.sbar-lbl{font-size:12px;color:var(--text2);width:110px;flex-shrink:0;}
.sbar-track{flex:1;height:8px;background:var(--surface3);border-radius:100px;overflow:hidden;}
.sbar-fill{height:100%;border-radius:100px;transition:width 0.7s cubic-bezier(0.4,0,0.2,1);}
.sbar-val{font-family:'Arial',sans-serif;font-size:11px;width:100px;text-align:right;flex-shrink:0;}

/* ── CF ROWS ── */
.cf-hd{display:grid;grid-template-columns:56px 1fr 1fr 1fr 32px;gap:8px;margin-bottom:6px;}
.cf-hd span{font-family:'Arial',sans-serif;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;}
.cf-row{display:grid;grid-template-columns:56px 1fr 1fr 1fr 32px;gap:8px;align-items:center;margin-bottom:6px;}
.cf-period{font-family:'Arial',sans-serif;font-size:10px;color:var(--text3);text-align:center;background:var(--surface2);padding:9px 4px;border-radius:6px;border:1px solid var(--border);}
.cf-inp{background:var(--bg2);border:1px solid var(--border);border-radius:6px;padding:8px 10px;font-family:'Arial',sans-serif;font-size:12px;color:var(--text);outline:none;width:100%;transition:border-color 0.2s;}
.cf-inp:focus{border-color:rgba(200,200,200,0.2);}
.cf-del{background:none;border:1px solid var(--border);border-radius:6px;width:28px;height:36px;cursor:pointer;color:var(--text3);font-size:14px;display:flex;align-items:center;justify-content:center;transition:all 0.2s;}
.cf-del:hover{background:var(--red-dim);border-color:var(--red);color:var(--red);}

/* ── DEP ROWS ── */
.dep-hd{display:grid;grid-template-columns:1fr 1fr 1fr 1fr 28px;gap:8px;margin-bottom:6px;}
.dep-hd span{font-family:'Arial',sans-serif;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;}
.dep-row{display:grid;grid-template-columns:1fr 1fr 1fr 1fr 28px;gap:8px;align-items:center;margin-bottom:6px;}
.dep-inp{background:var(--bg2);border:1px solid var(--border);border-radius:6px;padding:7px 10px;font-family:'Arial',sans-serif;font-size:12px;color:var(--text);outline:none;width:100%;transition:border-color 0.2s;}
.dep-inp:focus{border-color:rgba(200,200,200,0.2);}

/* ── WACC ── */
.wacc-num{
  font-family:'Arial',sans-serif;
  font-size:60px;
  font-weight:700;
  color:var(--text);
  text-align:center;
  padding:20px 0 4px;
  letter-spacing:-0.03em;
}
.wacc-sub{text-align:center;font-family:'Arial',sans-serif;font-size:10px;color:var(--text3);margin-bottom:16px;}
.wacc-item{display:flex;align-items:center;justify-content:space-between;padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border);margin-bottom:6px;font-size:13px;}
.wacc-item-lbl{color:var(--text2);}
.wacc-item-val{font-family:'Arial',sans-serif;font-weight:500;}

/* ── SENS TABLE ── */
.sens-tbl{font-family:'Arial',sans-serif;font-size:10px;width:100%;border-collapse:collapse;}
.sens-tbl th{background:var(--surface2);padding:7px 9px;font-size:9px;color:var(--text3);letter-spacing:0.08em;text-transform:uppercase;border:1px solid var(--border);}
.sens-tbl td{padding:6px 9px;text-align:center;border:1px solid var(--border);}
.hg2{background:rgba(255,255,255,0.10);color:#b0b0b0;}
.hg1{background:rgba(255,255,255,0.05);color:#787878;}
.hn {background:var(--surface2);color:var(--text3);}
.hr1{background:rgba(0,0,0,0.20);color:#585858;}
.hr2{background:rgba(0,0,0,0.35);color:#404040;}

/* ── PROJ TABS ── */
.proj-tabs{display:flex;gap:4px;margin-bottom:18px;background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:4px;}
.proj-tab{flex:1;padding:8px 12px;border-radius:7px;border:none;background:transparent;font-size:12px;font-weight:500;cursor:pointer;color:var(--text3);transition:all 0.2s;font-family:'Arial',sans-serif;}
.proj-tab:hover{color:var(--text);}
.proj-tab.active{background:var(--surface);color:var(--text);box-shadow:var(--shadow);border:1px solid var(--border2);}

/* ── DIVIDER ── */
.div{height:1px;background:var(--border);margin:16px 0;}

/* ── CHART ── */
.chart-wrap{position:relative;height:240px;}
.chart-wrap.sm{height:180px;}
.chart-wrap.lg{height:300px;}

/* ── DRE TABLE ── */
#dre-tbl table td:first-child{font-size:12px;color:var(--text2);}
#dre-tbl table{font-size:12px;}

/* ── SCROLLBAR ── */
::-webkit-scrollbar{width:5px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:var(--border2);border-radius:3px;}

/* ── MOBILE RESPONSIVE ── */
@media(max-width:900px){
  .sidebar{width:220px;}.main{margin-left:220px;}.g4{grid-template-columns:1fr 1fr;}
}
@media(max-width:680px){
  .sidebar{
    transform:translateX(-100%);
    transition:transform 0.25s ease;
    width:260px;
    z-index:200;
  }
  .sidebar.open{transform:translateX(0);}
  .main{margin-left:0 !important;}
  .topbar{padding:10px 16px;}
  .content{padding:16px 14px 80px;}
  .g2{grid-template-columns:1fr;}
  .g4{grid-template-columns:1fr 1fr;}
  .g3{grid-template-columns:1fr 1fr;}
  .fr{grid-template-columns:1fr;}
  .fr3{grid-template-columns:1fr 1fr;}
  .hamburger{display:flex !important;}
  .overlay{display:block !important;}
  .sidebar.open~.overlay,.overlay.active{display:block;opacity:1;pointer-events:all;}
  .kpi-val{font-size:24px;}
  .sec-title{font-size:24px;}
}
.hamburger{
  display:none;align-items:center;justify-content:center;
  width:36px;height:36px;border-radius:8px;border:1px solid var(--border2);
  background:transparent;cursor:pointer;color:var(--text2);flex-shrink:0;
}
.hamburger:hover{background:var(--surface2);color:#fff;}
.overlay{
  display:none;position:fixed;inset:0;background:rgba(0,0,0,0.6);z-index:490;
  opacity:0;pointer-events:none;transition:opacity 0.2s;cursor:pointer;
}

/* ── REGIME OPTS ── */
.regime-opt{
  padding:14px 16px;border-radius:10px;border:1px solid var(--border);
  cursor:pointer;transition:all 0.2s;background:var(--surface2);
}
.regime-opt:hover{border-color:var(--border2);}
.regime-opt.active{border-color:rgba(255,255,255,0.25);background:var(--surface3);}

/* ── COST GROUPS ── */
.cost-group{
  background:var(--bg2);border:1px solid var(--border);border-radius:8px;
  padding:12px;margin-bottom:10px;
}
.cost-group:last-child{margin-bottom:0;}
.cost-group-title{
  font-size:10px;font-weight:600;color:var(--text2);margin-bottom:10px;
  display:flex;align-items:center;gap:6px;
}
.cost-group-title::before{
  content:'';width:4px;height:4px;border-radius:50%;background:var(--text3);display:inline-block;flex-shrink:0;
}

/* ── SPE REC CARD ── */
.spe-rec-card{transition:border-color 0.2s;}
.spe-rec-card:has(input[type=checkbox]:not(:checked)){opacity:0.45;}

/* ── fr3 4col ── */
.fr4{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:10px;}
@media(max-width:900px){.fr4{grid-template-columns:1fr 1fr;}}
@media(max-width:680px){.fr4{grid-template-columns:1fr;}}
@media(max-width:680px){#spe-rec-grid{grid-template-columns:1fr !important;}}

/* ── COST ROW (fixo/%) ── */
.cost-row{display:flex;align-items:flex-start;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border);gap:12px;}
.cost-row:last-child{border-bottom:none;padding-bottom:0;}
.cost-row-lbl{font-size:12px;color:var(--text2);flex:1;padding-top:2px;}
.cost-row-ctrl{display:flex;align-items:center;gap:6px;flex-shrink:0;}
.cost-type-toggle{display:flex;border:1px solid var(--border2);border-radius:6px;overflow:hidden;}
.ctt-btn{padding:4px 9px;font-size:10px;font-weight:600;letter-spacing:0.05em;background:transparent;border:none;cursor:pointer;color:var(--text3);transition:all 0.15s;}
.ctt-btn.active{background:var(--surface3);color:#fff;}
.ctt-btn:hover:not(.active){color:var(--text2);}
.cost-input-wrap{display:flex;align-items:center;border:1px solid var(--border2);border-radius:6px;overflow:hidden;background:var(--surface2);}
.cost-inp{width:90px;padding:5px 8px;background:transparent;border:none;outline:none;color:#fff;font-size:12px;text-align:right;}
.cost-unit{padding:5px 8px;font-size:11px;color:var(--text3);border-left:1px solid var(--border);background:var(--bg2);user-select:none;min-width:28px;text-align:center;}

/* ── INVESTOR REPORT TABLE ── */
.inv-table{width:100%;border-collapse:collapse;font-size:12px;}
.inv-table th{text-align:left;padding:8px 12px;color:var(--text3);font-size:9px;letter-spacing:0.12em;text-transform:uppercase;border-bottom:1px solid var(--border2);font-weight:500;}
.inv-table th.num,.inv-table td.num{text-align:right;}
.inv-table td{padding:8px 12px;border-bottom:1px solid var(--border);color:var(--text2);}
.inv-table tr.total td{font-weight:700;color:#fff;background:var(--surface2);}
.inv-table tr.ebitda td{font-weight:600;color:var(--green);border-top:1px solid var(--border2);}
.inv-table tr.subtotal td{color:#d0d0d0;font-weight:600;}

/* ── VALUATION ── */
.val-multiple-card{background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:16px;cursor:pointer;transition:all 0.2s;}
.val-multiple-card.active{border-color:rgba(200,200,200,0.3);background:var(--surface3);}
.val-multiple-card:hover:not(.active){border-color:var(--border2);}
.debt-row{display:grid;grid-template-columns:80px 1fr 1fr 1fr 1fr 1fr 36px;gap:8px;align-items:center;padding:8px 0;border-bottom:1px solid var(--border);}
.debt-row:last-child{border-bottom:none;}
.debt-lbl{font-size:11px;color:var(--text3);font-weight:600;}

/* ── CENÁRIOS ── */
.cenario-tab{padding:6px 14px;border-radius:6px;border:1px solid var(--border);font-size:11px;font-weight:600;cursor:pointer;background:transparent;color:var(--text3);transition:all 0.15s;}
.cenario-tab.active{background:var(--surface3);border-color:var(--border2);color:#fff;}
.cenario-tab:hover:not(.active){border-color:var(--border2);color:var(--text2);}

/* ── CURVA DE VENDAS ── */
.cv-bar-wrap{display:flex;align-items:flex-end;gap:4px;height:60px;padding-top:6px;}
.cv-bar{flex:1;background:var(--surface3);border-radius:3px 3px 0 0;transition:height 0.3s;cursor:pointer;min-height:4px;}
.cv-bar:hover{background:var(--surface2);}

/* ═══════ MOBILE RESPONSIVE ═══════ */
@media (max-width: 768px) {
  /* Layout */
  .main { margin-left: 0 !important; padding: 12px 10px !important; }
  .sidebar { transform: translateX(-100%); transition: transform 0.25s ease; z-index: 200; }
  .sidebar.open { transform: translateX(0); }
  .overlay { display: none; }
  .sidebar.open ~ .main .overlay, .overlay.active { display: block; }
  .top-bar { padding: 0 12px !important; }
  
  /* Grids */
  .g2 { grid-template-columns: 1fr !important; }
  .fr { flex-direction: column !important; gap: 8px !important; }
  .fr3 { grid-template-columns: 1fr 1fr !important; }
  .fr4 { grid-template-columns: 1fr 1fr !important; }
  
  /* KPI grids */
  #inv-kpis { grid-template-columns: 1fr 1fr !important; }
  #kpi-row  { grid-template-columns: 1fr 1fr !important; }
  
  /* Valuation method cards */
  #sec-valuation [style*="grid-template-columns:1fr 1fr 1fr 1fr"] {
    grid-template-columns: 1fr 1fr !important;
  }
  
  /* Charts */
  .chart-wrap { height: 180px !important; }
  .chart-wrap.lg { height: 220px !important; }
  
  /* Investor form */
  #sec-investidor .card > div[style*="grid-template-columns:1fr 1fr 1fr 1fr 1fr"] {
    grid-template-columns: 1fr 1fr !important;
  }
  
  /* Tables — horizontal scroll */
  .inv-table { font-size: 11px !important; }
  .inv-table td, .inv-table th { padding: 6px 8px !important; }
  
  /* Curva de vendas */
  #sec-premissas [style*="grid-template-columns:repeat(6,1fr)"] {
    grid-template-columns: repeat(4, 1fr) !important;
  }
  #sec-premissas [style*="grid-template-columns:repeat(12,1fr)"] {
    grid-template-columns: repeat(6, 1fr) !important;
  }
  
  /* Debt saldo 2025 grid */
  #sec-valuation [style*="grid-template-columns:1fr 1fr 1fr 1fr"] {
    grid-template-columns: 1fr 1fr !important;
  }
  
  /* Valuation method selector */
  #vm-ebitda, #vm-receita, #vm-lucro, #vm-fcl {
    padding: 8px !important;
  }
  
  /* Section header */
  .sec-header { padding: 16px 14px 10px !important; }
  .sec-title { font-size: 18px !important; }
  
  /* Cards */
  .card { padding: 14px !important; }
  .card-hd { font-size: 9px !important; }
  
  /* Nav toggle button — show hamburger */
  #mobile-menu-btn { display: flex !important; }
  
  /* Hide brand subtitle on mobile */
  .brand-product { display: none; }
  
  /* Cenário tabs */
  .cenario-tab { padding: 5px 10px !important; font-size: 10px !important; }
  
  /* Verdict wrap */
  .verdict-wrap { display: none; }
  
  /* Top bar title */
  #ttitle { font-size: 13px !important; }
}

@media (max-width: 480px) {
  .fr3 { grid-template-columns: 1fr !important; }
  #inv-kpis { grid-template-columns: 1fr !important; }
  .val-multiple-card { padding: 8px !important; }
  [style*="grid-template-columns:1fr 1fr 1fr 1fr"] { grid-template-columns: 1fr 1fr !important; }
}
</style>
</head>
<body>
<div class="overlay" id="overlay" onclick="closeMobileMenu()"></div>

<!-- ═══════════ SIDEBAR ═══════════ -->
<nav class="sidebar">
  <div class="brand">
    <div class="brand-inner">
      <div class="brand-logo-wrap">
        <div class="brand-rito">Rito<span class="brand-diamond">◆</span></div>
        <div class="brand-ventures">ventures</div>
      </div>
      <div class="brand-divider"></div>
      <div class="brand-product">Análise<br>Financeira</div>
    </div>
  </div>

  <div class="nav">
    <div class="nav-section">Premissas</div>
    <button class="nav-btn active" onclick="goTo('premissas',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M9 21V9"/></svg></span>Premissas Gerais
    </button>
    <button class="nav-btn" onclick="goTo('receita',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg></span>Projeção de Receita
    </button>
    <button class="nav-btn" onclick="goTo('impostos',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M9 13h6M9 17h4M14 2v6h6"/></svg></span>Impostos
    </button>
    <button class="nav-btn" onclick="goTo('custos',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4"/><path d="M7 8h10M7 12h6"/></svg></span>Custos & Despesas
    </button>
    <button class="nav-btn" onclick="goTo('fluxo',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"/><polyline points="16 7 22 7 22 13"/></svg></span>Fluxo de Caixa
    </button>
    <button class="nav-btn" onclick="goTo('depreciacao',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M3 3v18h18"/><polyline points="7 16 11 12 15 14 20 8"/></svg></span>Depreciação
    </button>
    <button class="nav-btn" onclick="goTo('wacc',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="12" cy="12" r="9"/><path d="M8 12h8M12 8v8"/></svg></span>Custo de Capital
    </button>

    <div class="nav-section">Análise</div>
    <button class="nav-btn" onclick="goTo('dashboard',this)">
      <span class="nav-icon">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
      </span>Dashboard
    </button>
    <button class="nav-btn" onclick="goTo('dre',this)">
      <span class="nav-icon">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="8" y1="13" x2="16" y2="13"/><line x1="8" y1="17" x2="16" y2="17"/></svg>
      </span>DRE — 5 Anos
    </button>
    <button class="nav-btn" onclick="goTo('sensibilidade',this)">
      <span class="nav-icon">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
      </span>Sensibilidade
    </button>
    <button class="nav-btn" onclick="goTo('comparativo',this)">
      <span class="nav-icon">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="18" cy="18" r="3"/><circle cx="6" cy="6" r="3"/><path d="M6 9v3a6 6 0 0 0 6 6h3"/></svg>
      </span>Comparativo
    </button>

    <div class="nav-section">Projetos</div>
    <button class="nav-btn" onclick="goTo('spe',this)">
      <span class="nav-icon">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="6" width="6" height="14" rx="1"/><rect x="9" y="2" width="6" height="18" rx="1"/><rect x="16" y="9" width="6" height="11" rx="1"/></svg>
      </span>Multi-SPE
    </button>

    <div class="nav-section">Valuation</div>
    <button class="nav-btn" onclick="goTo('valuation',this)">
      <span class="nav-icon"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M3 3v18h18"/><path d="M7 12l4-4 4 4 4-4"/><circle cx="18" cy="5" r="2"/></svg></span>Valuation
    </button>

    <div class="nav-section">Investidor</div>
    <button class="nav-btn" onclick="goTo('investidor',this)" id="nav-investidor">
      <span class="nav-icon">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M20 7H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="2"/><path d="M6 12h.01M18 12h.01"/></svg>
      </span>Painel do Investidor
    </button>
  </div>

  <div class="verdict-wrap">
    <div class="verdict" id="verdict">
      <div class="v-dot"></div>
      <div class="v-text" id="vtext">Aguardando dados</div>
    </div>
  </div>
</nav>

<!-- ═══════════ MAIN ═══════════ -->
<div class="main">
  <div class="topbar">
    <div class="topbar-left">
      <button class="hamburger" onclick="toggleMenu()" aria-label="Menu">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
      </button>
      <div class="topbar-crumb">Rito Ventures ◆</div>
      <div class="topbar-title" id="ttitle">Premissas Gerais</div>
    </div>
    <div class="topbar-actions">
      <button class="btn btn-ghost" onclick="resetAll()">Limpar</button>
      <button class="btn btn-ghost" onclick="goTo('dashboard',this)">Dashboard</button>
      <button class="btn btn-gold" onclick="exportPDF()">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
        Exportar PDF
      </button>
    </div>
  </div>

  <div class="content">

  <!-- ══════ PREMISSAS ══════ -->
  <div class="section active" id="sec-premissas">
    <div class="sec-header">
      <div class="sec-title">Características do Projeto</div>
      <div class="sec-sub">Identificação, descrição da empresa, cenários e premissas gerais</div>
    </div>

    <div class="g2" style="gap:20px">
      <!-- COL ESQUERDA -->
      <div>
        <!-- Identificação -->
        <div class="card" style="margin-bottom:16px">
          <div class="card-hd"><span class="card-hd-dot"></span>Identificação</div>
          <div class="field"><label>Nome do Projeto / Empresa</label><input type="text" id="p-nome" placeholder="ex: Rito Ventures — Expansão Sul" oninput="calcAll()"></div>
          <div class="fr">
            <div class="field"><label>Setor / Segmento</label><input type="text" id="p-setor" placeholder="ex: Tecnologia · SaaS" oninput="calcAll()"></div>
            <div class="field"><label>Ano Base (1º Projetado)</label><input type="number" id="p-anobase" value="2026" min="2000" max="2100" oninput="calcAll();calcValuation()"></div>
          </div>
          <div class="fr">
            <div class="field"><label>Horizonte de Análise (anos)</label><input type="number" id="p-horizonte" value="5" min="1" max="10" oninput="calcAll()"><div class="field-hint">Número de anos projetados</div></div>
            <div class="field"><label>TMA (%/ano)</label><input type="number" id="p-tma" placeholder="12" oninput="calcAll()"><div class="field-hint">Taxa mínima de atratividade</div></div>
          </div>
        </div>

        <!-- Cenários -->
        <div class="card" style="margin-bottom:16px">
          <div class="card-hd"><span class="card-hd-dot"></span>Cenário de Projeção</div>
          <div style="display:flex;gap:6px;margin-bottom:8px">
            <button class="cenario-tab" id="cen-conservador" onclick="setCenario('conservador')">Conservador</button>
            <button class="cenario-tab active" id="cen-moderado" onclick="setCenario('moderado')">Moderado</button>
            <button class="cenario-tab" id="cen-agressivo" onclick="setCenario('agressivo')">Agressivo</button>
          </div>
          <div id="cen-info" style="padding:8px 10px;background:var(--surface2);border-radius:6px;border:1px solid var(--border);font-size:11px;color:var(--text2)">
            Moderado: crescimento padrão conforme premissas inseridas
          </div>
        </div>

        <!-- Correção por Inflação -->
        <div class="card" style="margin-bottom:16px">
          <div class="card-hd"><span class="card-hd-dot"></span>Correção por Inflação
            <div style="margin-left:auto;display:flex;align-items:center;gap:8px">
              <label style="display:flex;align-items:center;gap:6px;cursor:pointer;font-size:11px;color:var(--text2)">
                <input type="checkbox" id="infl-ativo" onchange="toggleInflacao()" style="accent-color:#888;width:14px;height:14px">
                Ativar
              </label>
            </div>
          </div>
          <div id="infl-area" style="display:none">
            <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border);font-size:11px;color:var(--text2);margin-bottom:10px">
              📈 Quando ativado, receitas e despesas serão corrigidas pelo IPCA projetado a cada ano.
            </div>
            <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:8px" id="infl-anos-grid">
              <!-- preenchido por JS -->
            </div>
          </div>
          <div id="infl-off-msg" style="font-size:11px;color:var(--text3);padding:4px 0">
            Correção inflacionária desativada. Ative para projetar com IPCA por ano.
          </div>
        </div>

        <!-- Curva de maturação -->
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>Curva de Maturação de Vendas
            <span style="margin-left:auto;font-size:10px;color:var(--text3)">% do alvo mês a mês</span>
          </div>
          <div style="display:grid;grid-template-columns:repeat(6,1fr);gap:5px;margin-bottom:5px">
            <div class="field" style="margin:0"><label style="font-size:9px">M1</label><input type="number" class="cv-inp" id="cv-1" value="20" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M2</label><input type="number" class="cv-inp" id="cv-2" value="35" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M3</label><input type="number" class="cv-inp" id="cv-3" value="50" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M4</label><input type="number" class="cv-inp" id="cv-4" value="65" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M5</label><input type="number" class="cv-inp" id="cv-5" value="75" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M6</label><input type="number" class="cv-inp" id="cv-6" value="85" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
          </div>
          <div style="display:grid;grid-template-columns:repeat(6,1fr);gap:5px">
            <div class="field" style="margin:0"><label style="font-size:9px">M7</label><input type="number" class="cv-inp" id="cv-7" value="90" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M8</label><input type="number" class="cv-inp" id="cv-8" value="93" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M9</label><input type="number" class="cv-inp" id="cv-9" value="96" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M10</label><input type="number" class="cv-inp" id="cv-10" value="98" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M11</label><input type="number" class="cv-inp" id="cv-11" value="99" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
            <div class="field" style="margin:0"><label style="font-size:9px">M12</label><input type="number" class="cv-inp" id="cv-12" value="100" min="0" max="100" step="5" oninput="updateCurvaVendas()"></div>
          </div>
          <div id="cv-bars" class="cv-bar-wrap" style="margin-top:10px"></div>
        </div>
      </div>

      <!-- COL DIREITA -->
      <div>
        <!-- Descrição livre da empresa -->
        <div class="card" style="margin-bottom:16px">
          <div class="card-hd"><span class="card-hd-dot"></span>Descrição da Empresa</div>
          <div class="field" style="margin-bottom:10px">
            <label>Descrição / Tese de Investimento</label>
            <textarea id="p-descricao" rows="5" placeholder="Descreva o negócio, modelo de receita, diferenciais competitivos, mercado-alvo e tese de investimento..." style="width:100%;background:var(--surface2);border:1px solid var(--border2);border-radius:8px;padding:10px;color:#fff;font-size:12px;resize:vertical;font-family:inherit;line-height:1.6" oninput="calcAll()"></textarea>
          </div>
          <!-- Upload de fotos -->
          <div>
            <label style="font-size:10px;color:var(--text3);text-transform:uppercase;letter-spacing:0.1em;display:block;margin-bottom:8px">Fotos da Empresa</label>
            <div id="foto-preview" style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px"></div>
            <label style="display:flex;align-items:center;gap:8px;padding:10px 14px;background:var(--surface2);border:1px dashed var(--border2);border-radius:8px;cursor:pointer;font-size:12px;color:var(--text2);transition:border-color 0.2s" id="foto-label">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
              Adicionar fotos (JPG, PNG)
              <input type="file" id="foto-input" accept="image/*" multiple style="display:none" onchange="addFotos(this)">
            </label>
          </div>
        </div>

        <!-- Logo da empresa -->
        <div class="card" style="margin-bottom:16px">
          <div class="card-hd"><span class="card-hd-dot"></span>Logo da Empresa
            <span style="margin-left:auto;font-size:10px;color:var(--text3)">Aparece no relatório PDF</span>
          </div>
          <div style="display:flex;align-items:center;gap:14px">
            <div id="logo-preview" style="width:80px;height:60px;background:var(--surface2);border:1px solid var(--border);border-radius:8px;display:flex;align-items:center;justify-content:center;overflow:hidden;flex-shrink:0">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" opacity="0.3"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
            </div>
            <label style="flex:1;padding:10px 14px;background:var(--surface2);border:1px dashed var(--border2);border-radius:8px;cursor:pointer;font-size:12px;color:var(--text2);text-align:center">
              Clique para selecionar logo
              <input type="file" id="logo-input" accept="image/*" style="display:none" onchange="setLogo(this)">
            </label>
          </div>
        </div>

        <!-- Campos ocultos para compatibilidade -->
        <input type="hidden" id="p-invest" value="100000">
        <input type="hidden" id="p-equity" value="60000">
        <input type="hidden" id="p-debt" value="40000">
        <input type="hidden" id="p-receita" value="">
        <input type="hidden" id="p-g2" value="15">
        <input type="hidden" id="p-g3" value="12">
        <input type="hidden" id="p-g4" value="10">
        <input type="hidden" id="p-g5" value="8">
        <input type="hidden" id="p-preco" value="150">
        <input type="hidden" id="p-cvu" value="60">
        <input type="hidden" id="p-regime" value="simples">
        <input type="hidden" id="p-deduc" value="0">
        <input type="hidden" id="p-simples" value="0">
        <input type="hidden" id="p-presuncao-irpj" value="8">
        <input type="hidden" id="p-presuncao-csll" value="12">
        <input type="hidden" id="p-cmv" value="0">
        <input type="hidden" id="c-pessoas-sal" value="0">
        <input type="hidden" id="c-pessoas-ben" value="0">
        <input type="hidden" id="c-manut-prev" value="0">
        <input type="hidden" id="c-manut-cor" value="0">
        <input type="hidden" id="d-adm-aluguel" value="0">
        <input type="hidden" id="d-adm-contabil" value="0">
        <input type="hidden" id="d-adm-ti" value="0">
        <input type="hidden" id="d-adm-outras" value="0">
        <input type="hidden" id="d-pess-sal" value="0">
        <input type="hidden" id="d-pess-ben" value="0">
        <input type="hidden" id="d-pess-rh" value="0">
        <input type="hidden" id="d-pess-out" value="0">
        <input type="hidden" id="d-com-mkt" value="0">
        <input type="hidden" id="d-com-com" value="0">
        <input type="hidden" id="d-com-ev" value="0">
        <input type="hidden" id="d-com-out" value="0">
        <span id="pct-mkt" style="display:none"></span>
        <span id="pct-com" style="display:none"></span>
        <span id="pct-ev" style="display:none"></span>
        <span id="pct-out" style="display:none"></span>
        <span id="total-custos" style="display:none"></span>
        <span id="total-despesas" style="display:none"></span>
        <span id="total-desp-com-pct" style="display:none"></span>
        <span id="regime-simples-area" style="display:none"></span>
        <span id="regime-presumido-area" style="display:none"></span>
        <span id="regime-real-area" style="display:none"></span>
      </div>
    </div>
  </div>
    <!-- ══════ FLUXO ══════ -->
  <div class="section" id="sec-fluxo">
    <div class="sec-header">
      <div class="sec-title">Fluxo de Caixa</div>
      <div class="sec-sub">Entradas e saídas por período</div>
    </div>
    <div class="card" style="margin-bottom:14px">
      <div class="card-hd"><span class="card-hd-dot"></span>Modo de Entrada</div>
      <div style="display:flex;gap:8px">
        <button class="btn btn-ghost" id="btn-auto" onclick="setFMode('auto')" style="flex:1">🤖 Calcular das Premissas</button>
        <button class="btn btn-gold" id="btn-manual" onclick="setFMode('manual')" style="flex:1">✏️ Inserir Manualmente</button>
      </div>
      <div id="fauto-msg" style="display:none;font-size:13px;color:var(--text2);margin-top:12px;padding:10px 12px;background:var(--green-dim);border-radius:8px;border:1px solid rgba(62,207,142,0.2)">
        ✅ Fluxo calculado automaticamente das premissas. Veja o Dashboard para os resultados.
      </div>
    </div>
    <div class="card" id="fmanual-area">
      <div class="card-hd"><span class="card-hd-dot"></span>Períodos</div>
      <div class="cf-hd"><span>Período</span><span>Receitas (R$)</span><span>Saídas (R$)</span><span>FC Líquido</span><span></span></div>
      <div id="cf-rows"></div>
      <button class="btn btn-ghost" onclick="addCF()" style="width:100%;margin-top:8px">+ Adicionar Período</button>
    </div>
  </div>

  <!-- ══════ DEPRECIAÇÃO ══════ -->
  <div class="section" id="sec-depreciacao">
    <div class="sec-header">
      <div class="sec-title">Depreciação & Impostos</div>
      <div class="sec-sub">Ativos e impacto fiscal no resultado</div>
    </div>
    <div class="g2" style="gap:16px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Ativos Depreciáveis</div>
        <div class="dep-hd"><span>Descrição</span><span>Valor (R$)</span><span>Vida (anos)</span><span>Método</span><span></span></div>
        <div id="dep-rows"></div>
        <button class="btn btn-ghost" onclick="addDep()" style="width:100%;margin-top:8px">+ Adicionar Ativo</button>
      </div>
      <div>
        <div class="card" style="margin-bottom:14px">
          <div class="card-hd"><span class="card-hd-dot"></span>Resumo de Depreciação</div>
          <div id="dep-summary"><div style="color:var(--text3);font-size:13px;text-align:center;padding:20px">Adicione ativos</div></div>
        </div>
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>Carga Tributária Mensal</div>
          <div id="tax-summary"><div style="color:var(--text3);font-size:13px;text-align:center;padding:20px">Configure premissas</div></div>
        </div>
      </div>
    </div>
  </div>

  <!-- ══════ WACC ══════ -->
  <div class="section" id="sec-wacc">
    <div class="sec-header">
      <div class="sec-title">Custo de Capital — WACC</div>
      <div class="sec-sub">Weighted Average Cost of Capital</div>
    </div>
    <div class="g2" style="gap:16px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Parâmetros</div>
        <div class="group-lbl">Capital Próprio</div>
        <div class="field"><label>Retorno Exigido pelos Sócios — Ke (%/ano)</label><input type="number" id="w-ke" placeholder="18" oninput="calcWACC()"><div class="field-hint">Custo do equity. Use CAPM ou prêmio de risco.</div></div>
        <div class="group-lbl">Capital de Terceiros</div>
        <div class="fr">
          <div class="field"><label>Taxa de Juros da Dívida — Kd (%/ano)</label><input type="number" id="w-kd" placeholder="14" oninput="calcWACC()"></div>
          <div class="field"><label>Alíquota IR — Benefício Fiscal (%)</label><input type="number" id="w-ir" placeholder="25" oninput="calcWACC()"></div>
        </div>
        <div class="group-lbl">Pesos na Estrutura de Capital</div>
        <div class="fr">
          <div class="field"><label>% Capital Próprio — We</label><input type="number" id="w-we" placeholder="60" oninput="calcWACC()"></div>
          <div class="field"><label>% Capital de Terceiros — Wd</label><input type="number" id="w-wd" placeholder="40" oninput="calcWACC()"></div>
        </div>
      </div>
      <div>
        <div class="card" style="margin-bottom:14px;text-align:center">
          <div class="card-hd"><span class="card-hd-dot"></span>WACC Calculado</div>
          <div class="wacc-num" id="wacc-val">—</div>
          <div class="wacc-sub">ao ano &nbsp;|&nbsp; <span id="wacc-mes"></span> ao mês</div>
        </div>
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>Decomposição</div>
          <div id="wacc-bd"><div style="color:var(--text3);font-size:13px;text-align:center;padding:12px">Preencha os parâmetros</div></div>
        </div>
      </div>
    </div>
    <div class="card" style="margin-top:14px">
      <div class="card-hd"><span class="card-hd-dot"></span>Interpretação</div>
      <div id="wacc-interp" style="font-size:13px;color:var(--text2);line-height:1.8">Preencha os parâmetros para ver a interpretação.</div>
    </div>
  </div>

  <!-- ══════ DASHBOARD ══════ -->
  <div class="section" id="sec-dashboard">
    <div class="sec-header">
      <div class="sec-title">Dashboard Principal</div>
      <div class="sec-sub">Visão consolidada da viabilidade financeira do projeto</div>
    </div>

    <!-- KPIs row 1 -->
    <div class="g4" style="margin-bottom:14px">
      <div class="kpi" id="kpi-vpl">
        <div class="kpi-label">VPL</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Valor Presente Líquido</div>
      </div>
      <div class="kpi" id="kpi-tir">
        <div class="kpi-label">TIR / ano</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Taxa Interna de Retorno</div>
      </div>
      <div class="kpi" id="kpi-payback">
        <div class="kpi-label">Payback Simples</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Meses para recuperar</div>
      </div>
      <div class="kpi" id="kpi-roi">
        <div class="kpi-label">ROI Total</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Retorno sobre invest.</div>
      </div>
    </div>

    <!-- KPIs row 2 -->
    <div class="g4" style="margin-bottom:14px">
      <div class="kpi" id="kpi-paybd">
        <div class="kpi-label">Payback Descontado</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Considerando TMA</div>
      </div>
      <div class="kpi" id="kpi-be">
        <div class="kpi-label">Break-even</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Unid/mês para cobrir fixos</div>
      </div>
      <div class="kpi" id="kpi-ebitda">
        <div class="kpi-label">EBITDA Mensal — Ano 1</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Resultado operacional</div>
      </div>
      <div class="kpi" id="kpi-moic">
        <div class="kpi-label">MOIC</div>
        <div class="kpi-val">—</div>
        <div class="kpi-tag">Multiple on Invested Capital</div>
      </div>
    </div>

    <!-- Charts row 1 -->
    <div class="g2" style="margin-bottom:14px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Curva do Investimento — FC Acumulado</div>
        <div class="chart-wrap"><canvas id="ch-fc"></canvas></div>
      </div>
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Receita vs. Custos Totais</div>
        <div class="chart-wrap"><canvas id="ch-rc"></canvas></div>
      </div>
    </div>

    <!-- Charts row 2 -->
    <div class="g2" style="margin-bottom:14px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Evolução das Margens (%)</div>
        <div class="chart-wrap sm"><canvas id="ch-margens"></canvas></div>
      </div>
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Composição do Resultado Mensal</div>
        <div class="chart-wrap sm"><canvas id="ch-donut"></canvas></div>
      </div>
    </div>

    <!-- Scenarios -->
    <div class="card">
      <div class="card-hd"><span class="card-hd-dot"></span>Análise de Cenários — VPL Projetado</div>
      <div id="scenar-bars"></div>
    </div>
  </div>

  <!-- ══════ DRE ══════ -->
  <div class="section" id="sec-dre">
    <div class="sec-header">
      <div class="sec-title">DRE — Histórico + Projeção</div>
      <div class="sec-sub">Realizado (preenchimento manual) + Estimado (calculado pelas premissas) — compare o histórico com a projeção</div>
    </div>

    <!-- Histórico manual -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Realizado — Anos Históricos
        <span style="margin-left:auto;font-size:10px;color:var(--text3)">Preencha com os dados reais (R$/ano)</span>
      </div>
      <div style="font-size:10px;color:var(--text2);padding:8px 10px;background:var(--surface2);border-radius:8px;border:1px solid var(--border);margin-bottom:12px">
        📌 Preencha com os valores realizados para comparar com a projeção. Use o Ano Atual como ponto de ancoragem.
      </div>

      <!-- DRE histórica — linhas: cols = [Conta, H-2, H-1, Atual, ...] -->
      <div style="overflow-x:auto">
        <table id="dre-hist-tbl" style="width:100%;border-collapse:collapse;min-width:680px">
          <thead id="dre-hist-head"></thead>
          <tbody id="dre-hist-body"></tbody>
        </table>
      </div>
    </div>

    <!-- DRE projetado -->
    <div class="card" style="margin-bottom:14px">
      <div class="card-hd"><span class="card-hd-dot"></span>Estimado — Anos Projetados (Regime: <span id="dre-regime-lbl">—</span>)</div>
      <div style="overflow-x:auto" id="dre-tbl"><div style="color:var(--text3);text-align:center;padding:40px;font-size:13px">Configure as premissas na aba de Despesas para gerar o DRE</div></div>
    </div>

    <div class="g2" style="gap:14px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Evolução do Lucro Líquido</div>
        <div class="chart-wrap"><canvas id="ch-dre"></canvas></div>
      </div>
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Receita vs. Custos Totais</div>
        <div class="chart-wrap"><canvas id="ch-dre-rc"></canvas></div>
      </div>
    </div>
  </div>

  <!-- ══════ COMPARATIVO ══════ -->
  <div class="section" id="sec-comparativo">
    <div class="sec-header">
      <div class="sec-title">Comparativo de Projetos</div>
      <div class="sec-sub">Compare cenários e projetos lado a lado</div>
    </div>
    <div class="card" style="margin-bottom:14px">
      <div class="card-hd"><span class="card-hd-dot"></span>Projetos</div>
      <div class="proj-tabs" id="proj-tabs-main">
        <button class="proj-tab active" onclick="swProj(0,this)">Projeto A</button>
        <button class="proj-tab" onclick="swProj(1,this)">Projeto B</button>
        <button class="proj-tab" onclick="swProj(2,this)">Projeto C</button>
      </div>
      <div id="pf-form" style="margin-top:14px"></div>
    </div>
    <div class="g2" style="gap:14px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>VPL Comparativo</div>
        <div id="comp-tbl"><div style="color:var(--text3);text-align:center;padding:30px">Preencha os projetos</div></div>
      </div>
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Radar Comparativo</div>
        <div class="chart-wrap"><canvas id="ch-comp"></canvas></div>
      </div>
    </div>
  </div>

  <!-- ══════ SENSIBILIDADE ══════ -->
  <div class="section" id="sec-sensibilidade">
    <div class="sec-header">
      <div class="sec-title">Análise de Sensibilidade</div>
      <div class="sec-sub">Tabela what-if — como o resultado varia com as premissas</div>
    </div>
    <div class="card" style="margin-bottom:14px">
      <div class="card-hd"><span class="card-hd-dot"></span>Configurar Análise</div>
      <div class="fr3">
        <div class="field"><label>Variável X (Linhas)</label>
          <select id="sx" onchange="buildSens()">
            <option value="receita">Receita Mensal</option>
            <option value="cmv">% CMV</option>
            <option value="df">Despesas Fixas</option>
            <option value="invest">Investimento</option>
          </select>
        </div>
        <div class="field"><label>Variável Y (Colunas)</label>
          <select id="sy" onchange="buildSens()">
            <option value="tma">TMA %</option>
            <option value="cresc">Crescimento %</option>
            <option value="cmv">% CMV</option>
            <option value="df">Despesas Fixas</option>
          </select>
        </div>
        <div class="field"><label>Métrica</label>
          <select id="sm" onchange="buildSens()">
            <option value="vpl">VPL</option>
            <option value="tir">TIR (%)</option>
            <option value="pb">Payback (meses)</option>
          </select>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="card-hd"><span class="card-hd-dot"></span>Tabela What-If</div>
      <div style="overflow-x:auto" id="sens-wrap"><div style="color:var(--text3);text-align:center;padding:40px;font-size:13px">Configure as premissas para análise</div></div>
      <div style="margin-top:14px;display:flex;gap:14px;flex-wrap:wrap">
        <span style="display:flex;align-items:center;gap:5px;font-size:11px;color:var(--text2)"><span style="width:12px;height:12px;border-radius:2px;background:rgba(200,200,200,0.15);display:inline-block"></span>Muito favorável</span>
        <span style="display:flex;align-items:center;gap:5px;font-size:11px;color:var(--text2)"><span style="width:12px;height:12px;border-radius:2px;background:rgba(200,200,200,0.07);display:inline-block"></span>Favorável</span>
        <span style="display:flex;align-items:center;gap:5px;font-size:11px;color:var(--text2)"><span style="width:12px;height:12px;border-radius:2px;background:var(--surface2);display:inline-block"></span>Neutro</span>
        <span style="display:flex;align-items:center;gap:5px;font-size:11px;color:var(--text2)"><span style="width:12px;height:12px;border-radius:2px;background:rgba(80,80,80,0.5);display:inline-block"></span>Desfavorável</span>
        <span style="display:flex;align-items:center;gap:5px;font-size:11px;color:var(--text2)"><span style="width:12px;height:12px;border-radius:2px;background:rgba(50,50,50,0.8);display:inline-block"></span>Muito desfavorável</span>
      </div>
    </div>
  </div>

  <!-- ══════ SPE / PROJETOS ══════ -->
  <div class="section" id="sec-spe">
    <div class="sec-header">
      <div class="sec-title">Projetos & Consolidado</div>
      <div class="sec-sub">Analise múltiplas SPEs lado a lado e visualize o resultado consolidado do portfólio</div>
    </div>

    <!-- Tab bar + actions -->
    <div style="display:flex;align-items:center;gap:8px;margin-bottom:20px;flex-wrap:wrap">
      <div id="spe-tabs" style="display:flex;gap:4px;flex:1;flex-wrap:wrap"></div>
      <div style="display:flex;gap:6px;flex-shrink:0">
        <button class="btn btn-ghost" onclick="addSPE()" style="display:flex;align-items:center;gap:6px">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
          Nova SPE
        </button>
        <button class="btn btn-ghost" id="btn-rem-spe" onclick="removeSPE()" style="display:flex;align-items:center;gap:6px">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/><path d="M10 11v6M14 11v6"/></svg>
          Remover
        </button>
      </div>
    </div>

    <!-- SPE individual form -->
    <div id="spe-form" style="margin-bottom:20px"></div>

    <!-- ── CONSOLIDADO ── -->
    <div style="border:1px solid var(--border);border-radius:12px;overflow:hidden;margin-bottom:16px">
      <div style="background:var(--surface2);padding:14px 18px;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between">
        <div style="font-size:11px;font-weight:700;letter-spacing:0.14em;text-transform:uppercase;color:var(--text2)">Consolidado — Portfólio SPE</div>
        <div id="spe-count" style="font-size:10px;color:var(--text3);font-family:Arial"></div>
      </div>
      <div style="padding:16px 18px">
        <div id="spe-kpis" style="display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin-bottom:16px"></div>
        <!-- Consolidated DRE strip -->
        <div style="border-top:1px solid var(--border);padding-top:14px">
          <div style="font-size:9px;letter-spacing:0.14em;text-transform:uppercase;color:var(--text3);margin-bottom:10px">DRE Consolidado — Ano 1 (R$)</div>
          <div id="spe-dre-strip" style="display:grid;grid-template-columns:repeat(6,1fr);gap:8px"></div>
        </div>
      </div>
    </div>

    <!-- Comparativo table + bar chart -->
    <div class="g2" style="gap:14px;margin-bottom:14px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Indicadores por SPE</div>
        <div id="spe-tbl"><div style="color:var(--text3);text-align:center;padding:30px;font-size:13px">Preencha as SPEs para comparar</div></div>
      </div>
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>VPL Comparativo</div>
        <div class="chart-wrap"><canvas id="ch-spe-bar"></canvas></div>
      </div>
    </div>

    <!-- FC line chart -->
    <div class="card">
      <div class="card-hd"><span class="card-hd-dot"></span>Fluxo de Caixa Acumulado — Todas as SPEs</div>
      <div class="chart-wrap lg"><canvas id="ch-spe-fc"></canvas></div>
    </div>
  </div>

  <!-- ══════ INVESTIDOR ══════ -->
  <!-- ══════ PAINEL DO INVESTIDOR ══════ -->

  <!-- ══════ VALUATION ══════ -->
  <div class="section" id="sec-valuation">
    <div class="sec-header">
      <div class="sec-title">Valuation</div>
      <div class="sec-sub">Balanço Patrimonial · Imobilizado · FCFE · Dividendos · FFCF</div>
    </div>

    <!-- ══ 0. CONFIGURAÇÃO ══ -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Período de Análise</div>
      <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:14px;align-items:end">
        <div class="field" style="margin:0">
          <label>Ano Base (atual)</label>
          <input type="number" id="val-anobase" value="2025" min="2000" max="2100"
            oninput="buildValTables();calcValuation()">
          <div class="field-hint">2 reais antes + base + 4 projeções = 7 colunas</div>
        </div>
        <div class="field" style="margin:0">
          <label>Múltiplo EV/EBITDA</label>
          <input type="number" id="val-multiplo" placeholder="8" step="0.5" min="1"
            oninput="calcValuation()">
          <div class="field-hint">Referência setor: 6–12×</div>
        </div>
        <div class="field" style="margin:0">
          <label>% Distribuição Dividendos</label>
          <input type="number" id="val-distrib" placeholder="20" step="5" min="0" max="100" value="20"
            oninput="calcValuation()">
          <div class="field-hint">% do Lucro Líquido</div>
        </div>

        <div style="display:flex;align-items:center;padding-bottom:2px">
          <button class="btn btn-gold" onclick="buildValTables();calcValuation()"
            style="width:100%;justify-content:center">
            ↺ Gerar Tabelas
          </button>
        </div>
      </div>
      <!-- KPI Summary -->
      <div id="val-kpis" style="display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin-top:14px"></div>
    </div>

    <!-- ══ 1. BALANÇO PATRIMONIAL ══ -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Balanço Patrimonial
        <span style="margin-left:auto;font-size:10px;color:var(--text3)">Realizados e ano base: preencher manual · Projeções: preencher manual</span>
      </div>
      <div style="overflow-x:auto" id="bp-wrap">
        <p style="color:var(--text3);text-align:center;padding:30px;font-size:13px">Clique em "Gerar Tabelas" ou ajuste o Ano Base</p>
      </div>
    </div>

    <!-- ══ 2. IMOBILIZADO ══ -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Imobilizado — CAPEX & Depreciação
        <span style="margin-left:auto;font-size:10px;color:var(--text3)">Saldo Inicial + CAPEX − Depreciação = Saldo Final</span>
      </div>
      <div style="overflow-x:auto" id="imob-wrap">
        <p style="color:var(--text3);text-align:center;padding:30px;font-size:13px">Aguardando configuração</p>
      </div>
    </div>

    <!-- ══ 3. FREE CASH FLOW TO EQUITY ══ -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Fluxo de Caixa Livre do Equity (FCFE)
        <span style="margin-left:auto;font-size:10px;color:var(--text3)">EBITDA − Impostos − CAPEX + Dívida Emitida − Amortização</span>
      </div>
      <div style="overflow-x:auto" id="fcfe-wrap">
        <p style="color:var(--text3);text-align:center;padding:30px;font-size:13px">Aguardando configuração</p>
      </div>
      <div class="chart-wrap" style="height:200px;margin-top:14px"><canvas id="ch-fcfe"></canvas></div>
    </div>

    <!-- ══ 4. DIVIDENDOS ══ -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Dividendos
        <span style="margin-left:auto;font-size:10px;color:var(--text3)">Lucro Líquido × % distribuição</span>
      </div>
      <div style="overflow-x:auto" id="div-wrap">
        <p style="color:var(--text3);text-align:center;padding:30px;font-size:13px">Aguardando configuração</p>
      </div>
    </div>

    <!-- ══ 5. FREE FLOW CASH FLOW (FFCF) ══ -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Free Flow Cash Flow (FFCF)
        <span style="margin-left:auto;font-size:10px;color:var(--text3)">FCFE + Distribuição + Equity Captado</span>
      </div>

      <!-- 5 campos de captação por data/valor -->
      <div style="margin-bottom:14px">
        <div style="font-size:9px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:10px">Captações de Equity — Escolha o ano e valor (até 5 eventos)</div>
        <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:10px" id="eq-captacoes-grid">
          <!-- gerado por buildValTables() -->
        </div>
      </div>

      <div style="overflow-x:auto" id="ffcf-wrap">
        <p style="color:var(--text3);text-align:center;padding:30px;font-size:13px">Aguardando configuração</p>
      </div>
      <div class="chart-wrap" style="height:200px;margin-top:14px"><canvas id="ch-ffcf"></canvas></div>
    </div>

    <!-- ══ 6. ENDIVIDAMENTO ══ -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Quadro de Endividamento
        <button class="btn btn-ghost" onclick="addDebt()" style="margin-left:auto;font-size:11px;padding:4px 12px">+ Nova Captação</button>
      </div>
      <div style="background:var(--surface2);border:1px solid var(--border2);border-radius:10px;padding:14px;margin-bottom:14px">
        <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:10px">Posição Inicial — Ano Base</div>
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:10px">
          <div class="field" style="margin:0"><label>Saldo Devedor (R$)</label>
            <input type="number" id="debt-saldo2025" placeholder="0" step="10000" oninput="calcDebt();calcValuation()">
          </div>
          <div class="field" style="margin:0"><label>Captação no Ano Base (R$)</label>
            <input type="number" id="debt-cap2025" placeholder="0" step="10000" oninput="calcDebt();calcValuation()">
          </div>
          <div class="field" style="margin:0"><label>Taxa de Juros (%/ano)</label>
            <input type="number" id="debt-juros-pct" placeholder="12" step="0.5" oninput="calcDebt();calcValuation()">
          </div>
          <div class="field" style="margin:0"><label>% Amortização/ano</label>
            <input type="number" id="debt-amort-pct" placeholder="20" step="1" min="0" max="100" oninput="calcDebt();calcValuation()">
          </div>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:90px 1fr 110px 90px 36px;gap:8px;padding:4px 0 8px;border-bottom:1px solid var(--border2);margin-bottom:4px">
        <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase">Ano</div>
        <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase">Credor</div>
        <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;text-align:right">Captação (R$)</div>
        <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;text-align:right">Juros %/a</div>
        <div></div>
      </div>
      <div id="debt-rows" style="margin-bottom:14px"></div>
      <div id="debt-evolucao" style="overflow-x:auto;margin-bottom:12px"></div>
      <div class="chart-wrap" style="height:180px"><canvas id="ch-debt"></canvas></div>
    </div>

    <!-- hidden compat IDs used by legacy code -->
    <div style="display:none">
      <span id="val-hist-tbody"></span><span id="val-proj-table"></span>
      <span id="val-dividendos-table"></span><span id="val-resultado"></span>
      <span id="val-method-lbl"></span>
      <input id="val-capex" value="0">
      <span id="vm-ebitda"></span><span id="vm-receita"></span>
      <span id="vm-lucro"></span><span id="vm-fcl"></span>
      <!-- old hist inputs kept for compat -->
      <input id="val-h2023-ebitda" value="0"><input id="val-h2024-ebitda" value="0"><input id="val-h2025-ebitda" value="0">
      <input id="val-h2023-divida" value="0"><input id="val-h2024-divida" value="0"><input id="val-h2025-divida" value="0">
      <span id="val-h2023-ev"></span><span id="val-h2024-ev"></span><span id="val-h2025-ev"></span>
      <span id="val-h2023-eq"></span><span id="val-h2024-eq"></span><span id="val-h2025-eq"></span>
    </div>
  </div>
  <div class="section" id="sec-investidor">
    <div class="sec-header">
      <div class="sec-title">Painel do Investidor</div>
      <div class="sec-sub">Dividendos por ano · Equity Value na saída · DRE proporcional à participação</div>
    </div>

    <!-- Dados do Investidor -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Dados do Investidor
        <button class="btn btn-gold" onclick="exportPDFInvestidor()" style="margin-left:auto;height:30px;padding:0 14px;font-size:11px;white-space:nowrap">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          PDF
        </button>
      </div>
      <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-bottom:14px">
        <div class="field" style="margin:0"><label>Nome do Investidor</label><input type="text" id="inv-nome" placeholder="ex: Fundo Capital A" oninput="renderInvestidor()"></div>
        <div class="field" style="margin:0"><label>Participação Societária (%)</label><input type="number" id="inv-participacao" placeholder="20" min="0.1" max="100" step="0.1" oninput="renderInvestidor()"><div class="field-hint">% de participação no equity</div></div>
        <div class="field" style="margin:0"><label>Capital Investido (R$)</label><input type="number" id="inv-capital" placeholder="500000" min="0" step="1000" oninput="renderInvestidor()"><div class="field-hint">Aporte total realizado</div></div>
      </div>
      <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:14px">
        <div class="field" style="margin:0"><label>Tipo de Participação</label><select id="inv-tipo" onchange="renderInvestidor()"><option>Sócio Investidor</option><option>Sócio Operacional</option><option>Anjo / Seed</option><option>Fundo PE/VC</option></select></div>
        <div class="field" style="margin:0"><label>Data de Entrada</label><input type="text" id="inv-data" placeholder="ex: Jan/2026" oninput="renderInvestidor()"></div>
        <div class="field" style="margin:0">
          <label>% Distribuição de Dividendos</label>
          <input type="number" id="inv-distrib" placeholder="40" min="0" max="100" step="5" oninput="renderInvestidor()">
          <div class="field-hint">% do LL distribuído aos sócios/ano</div>
        </div>
        <div class="field" style="margin:0">
          <label>Horizonte de Saída (anos)</label>
          <input type="number" id="inv-horizonte-saida" placeholder="5" min="1" max="20" step="1" value="5" oninput="renderInvestidor()">
          <div class="field-hint">Ano em que calcula o Equity Value</div>
        </div>
      </div>
    </div>

    <!-- KPIs do investidor -->
    <div id="inv-kpis" style="display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:16px"></div>

    <!-- Conteúdo dinâmico -->
    <div id="inv-content">
      <div style="color:var(--text3);text-align:center;padding:60px 20px;font-size:13px;background:var(--surface);border-radius:12px;border:1px solid var(--border)">
        Preencha a participação e o capital investido para calcular os retornos
      </div>
    </div>
  </div>


  <!-- ══════ PROJEÇÃO DE RECEITA ══════ -->
  <div class="section" id="sec-receita">
    <div class="sec-header">
      <div class="sec-title">Projeção de Receita</div>
      <div class="sec-sub">Configure até 4 SPEs/linhas de receita — quantidade × valor × periodicidade</div>
    </div>

    <!-- Crescimento anual -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Crescimento Anual da Receita (%)</div>
      <div class="fr3" style="gap:12px">
        <div class="field" style="margin:0"><label>Ano 2</label><input type="number" id="rec-g2" placeholder="15" step="0.1" oninput="calcReceita()"></div>
        <div class="field" style="margin:0"><label>Ano 3</label><input type="number" id="rec-g3" placeholder="12" step="0.1" oninput="calcReceita()"></div>
        <div class="field" style="margin:0"><label>Ano 4</label><input type="number" id="rec-g4" placeholder="10" step="0.1" oninput="calcReceita()"></div>
        <div class="field" style="margin:0"><label>Ano 5</label><input type="number" id="rec-g5" placeholder="8" step="0.1" oninput="calcReceita()"></div>
      </div>
    </div>

    <!-- 4 SPE cards —— qty × valor × penetração, mensal ou anual -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:16px" id="spe-rec-grid">
      <!-- SPE 1 -->
      <div class="card spe-rec-card" id="spe-rec-1">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px">
          <div style="display:flex;align-items:center;gap:8px">
            <div style="width:8px;height:8px;border-radius:50%;background:#c8c8c8"></div>
            <input type="text" id="spe-rec-nome-1" value="SPE 1" oninput="calcReceita()"
              style="background:transparent;border:none;outline:none;color:#fff;font-family:Arial;font-size:13px;font-weight:600;width:140px">
          </div>
          <label style="display:flex;align-items:center;gap:6px;cursor:pointer;font-size:11px;color:var(--text2)">
            <input type="checkbox" id="spe-rec-ativa-1" checked onchange="calcReceita()" style="accent-color:#c8c8c8"> Ativa
          </label>
        </div>
        <!-- Periodicidade toggle -->
        <div style="display:flex;gap:6px;margin-bottom:12px">
          <button class="ctt-btn active" id="spe-per-btn-m-1" onclick="setSpePeriodicidade(1,'mensal',this)" style="flex:1;padding:5px 0;font-size:10px">Mensal</button>
          <button class="ctt-btn" id="spe-per-btn-a-1" onclick="setSpePeriodicidade(1,'anual',this)" style="flex:1;padding:5px 0;font-size:10px">Anual</button>
        </div>
        <div class="fr" style="gap:8px;margin-bottom:8px">
          <div class="field" style="margin:0"><label>Quantidade</label><input type="number" id="spe-rec-qty-1" placeholder="10" min="0" step="1" oninput="calcReceita()"><div class="field-hint">Unidades / clientes</div></div>
          <div class="field" style="margin:0"><label>Valor por unidade (R$)</label><input type="number" id="spe-rec-val-1" placeholder="300" min="0" step="0.01" oninput="calcReceita()"><div class="field-hint" id="spe-val-hint-1">R$ por unidade/mês</div></div>
        </div>
        <div class="field" style="margin-bottom:10px"><label>Penetração / Taxa de Conversão (%)</label><input type="number" id="spe-rec-pen-1" placeholder="100" min="0" max="100" step="1" value="100" oninput="calcReceita()"><div class="field-hint">% da quantidade que efetivamente gera receita (qty × valor × penetração)</div></div>
        <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border)">
          <div style="font-size:9px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:4px">Receita Mensal Equivalente</div>
          <div id="spe-rec-result-1" style="font-size:20px;font-weight:600;color:#ffffff;font-family:Arial">—</div>
        </div>
        <input type="hidden" id="spe-rec-per-1" value="mensal">
      </div>
      <!-- SPE 2 -->
      <div class="card spe-rec-card" id="spe-rec-2">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px">
          <div style="display:flex;align-items:center;gap:8px">
            <div style="width:8px;height:8px;border-radius:50%;background:#888888"></div>
            <input type="text" id="spe-rec-nome-2" value="SPE 2" oninput="calcReceita()"
              style="background:transparent;border:none;outline:none;color:#fff;font-family:Arial;font-size:13px;font-weight:600;width:140px">
          </div>
          <label style="display:flex;align-items:center;gap:6px;cursor:pointer;font-size:11px;color:var(--text2)">
            <input type="checkbox" id="spe-rec-ativa-2"  onchange="calcReceita()" style="accent-color:#c8c8c8"> Ativa
          </label>
        </div>
        <!-- Periodicidade toggle -->
        <div style="display:flex;gap:6px;margin-bottom:12px">
          <button class="ctt-btn active" id="spe-per-btn-m-2" onclick="setSpePeriodicidade(2,'mensal',this)" style="flex:1;padding:5px 0;font-size:10px">Mensal</button>
          <button class="ctt-btn" id="spe-per-btn-a-2" onclick="setSpePeriodicidade(2,'anual',this)" style="flex:1;padding:5px 0;font-size:10px">Anual</button>
        </div>
        <div class="fr" style="gap:8px;margin-bottom:8px">
          <div class="field" style="margin:0"><label>Quantidade</label><input type="number" id="spe-rec-qty-2" placeholder="10" min="0" step="1" oninput="calcReceita()"><div class="field-hint">Unidades / clientes</div></div>
          <div class="field" style="margin:0"><label>Valor por unidade (R$)</label><input type="number" id="spe-rec-val-2" placeholder="300" min="0" step="0.01" oninput="calcReceita()"><div class="field-hint" id="spe-val-hint-2">R$ por unidade/mês</div></div>
        </div>
        <div class="field" style="margin-bottom:10px"><label>Penetração / Taxa de Conversão (%)</label><input type="number" id="spe-rec-pen-2" placeholder="100" min="0" max="100" step="1" value="100" oninput="calcReceita()"><div class="field-hint">% da quantidade que efetivamente gera receita (qty × valor × penetração)</div></div>
        <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border)">
          <div style="font-size:9px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:4px">Receita Mensal Equivalente</div>
          <div id="spe-rec-result-2" style="font-size:20px;font-weight:600;color:#ffffff;font-family:Arial">—</div>
        </div>
        <input type="hidden" id="spe-rec-per-2" value="mensal">
      </div>
      <!-- SPE 3 -->
      <div class="card spe-rec-card" id="spe-rec-3">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px">
          <div style="display:flex;align-items:center;gap:8px">
            <div style="width:8px;height:8px;border-radius:50%;background:#666666"></div>
            <input type="text" id="spe-rec-nome-3" value="SPE 3" oninput="calcReceita()"
              style="background:transparent;border:none;outline:none;color:#fff;font-family:Arial;font-size:13px;font-weight:600;width:140px">
          </div>
          <label style="display:flex;align-items:center;gap:6px;cursor:pointer;font-size:11px;color:var(--text2)">
            <input type="checkbox" id="spe-rec-ativa-3"  onchange="calcReceita()" style="accent-color:#c8c8c8"> Ativa
          </label>
        </div>
        <!-- Periodicidade toggle -->
        <div style="display:flex;gap:6px;margin-bottom:12px">
          <button class="ctt-btn active" id="spe-per-btn-m-3" onclick="setSpePeriodicidade(3,'mensal',this)" style="flex:1;padding:5px 0;font-size:10px">Mensal</button>
          <button class="ctt-btn" id="spe-per-btn-a-3" onclick="setSpePeriodicidade(3,'anual',this)" style="flex:1;padding:5px 0;font-size:10px">Anual</button>
        </div>
        <div class="fr" style="gap:8px;margin-bottom:8px">
          <div class="field" style="margin:0"><label>Quantidade</label><input type="number" id="spe-rec-qty-3" placeholder="10" min="0" step="1" oninput="calcReceita()"><div class="field-hint">Unidades / clientes</div></div>
          <div class="field" style="margin:0"><label>Valor por unidade (R$)</label><input type="number" id="spe-rec-val-3" placeholder="300" min="0" step="0.01" oninput="calcReceita()"><div class="field-hint" id="spe-val-hint-3">R$ por unidade/mês</div></div>
        </div>
        <div class="field" style="margin-bottom:10px"><label>Penetração / Taxa de Conversão (%)</label><input type="number" id="spe-rec-pen-3" placeholder="100" min="0" max="100" step="1" value="100" oninput="calcReceita()"><div class="field-hint">% da quantidade que efetivamente gera receita (qty × valor × penetração)</div></div>
        <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border)">
          <div style="font-size:9px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:4px">Receita Mensal Equivalente</div>
          <div id="spe-rec-result-3" style="font-size:20px;font-weight:600;color:#ffffff;font-family:Arial">—</div>
        </div>
        <input type="hidden" id="spe-rec-per-3" value="mensal">
      </div>
      <!-- SPE 4 -->
      <div class="card spe-rec-card" id="spe-rec-4">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px">
          <div style="display:flex;align-items:center;gap:8px">
            <div style="width:8px;height:8px;border-radius:50%;background:#444444"></div>
            <input type="text" id="spe-rec-nome-4" value="SPE 4" oninput="calcReceita()"
              style="background:transparent;border:none;outline:none;color:#fff;font-family:Arial;font-size:13px;font-weight:600;width:140px">
          </div>
          <label style="display:flex;align-items:center;gap:6px;cursor:pointer;font-size:11px;color:var(--text2)">
            <input type="checkbox" id="spe-rec-ativa-4"  onchange="calcReceita()" style="accent-color:#c8c8c8"> Ativa
          </label>
        </div>
        <!-- Periodicidade toggle -->
        <div style="display:flex;gap:6px;margin-bottom:12px">
          <button class="ctt-btn active" id="spe-per-btn-m-4" onclick="setSpePeriodicidade(4,'mensal',this)" style="flex:1;padding:5px 0;font-size:10px">Mensal</button>
          <button class="ctt-btn" id="spe-per-btn-a-4" onclick="setSpePeriodicidade(4,'anual',this)" style="flex:1;padding:5px 0;font-size:10px">Anual</button>
        </div>
        <div class="fr" style="gap:8px;margin-bottom:8px">
          <div class="field" style="margin:0"><label>Quantidade</label><input type="number" id="spe-rec-qty-4" placeholder="10" min="0" step="1" oninput="calcReceita()"><div class="field-hint">Unidades / clientes</div></div>
          <div class="field" style="margin:0"><label>Valor por unidade (R$)</label><input type="number" id="spe-rec-val-4" placeholder="300" min="0" step="0.01" oninput="calcReceita()"><div class="field-hint" id="spe-val-hint-4">R$ por unidade/mês</div></div>
        </div>
        <div class="field" style="margin-bottom:10px"><label>Penetração / Taxa de Conversão (%)</label><input type="number" id="spe-rec-pen-4" placeholder="100" min="0" max="100" step="1" value="100" oninput="calcReceita()"><div class="field-hint">% da quantidade que efetivamente gera receita (qty × valor × penetração)</div></div>
        <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border)">
          <div style="font-size:9px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:4px">Receita Mensal Equivalente</div>
          <div id="spe-rec-result-4" style="font-size:20px;font-weight:600;color:#ffffff;font-family:Arial">—</div>
        </div>
        <input type="hidden" id="spe-rec-per-4" value="mensal">
      </div>
    </div><!-- /spe-rec-grid -->

    <!-- Consolidado -->
    <div class="card">
      <div class="card-hd"><span class="card-hd-dot"></span>Receita Consolidada — Projeção 5 Anos</div>
      <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:16px" id="rec-kpis-wrap">
        <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:16px">
          <div style="font-size:8.5px;color:var(--text3);letter-spacing:0.14em;text-transform:uppercase;margin-bottom:8px">Receita Mensal Total</div>
          <div id="rec-total-mes" style="font-size:24px;font-weight:600;color:#fff;font-family:Arial">—</div>
          <div style="font-size:10px;color:var(--text3);margin-top:4px" id="rec-spes-ativas">0 SPEs ativas</div>
        </div>
        <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:16px">
          <div style="font-size:8.5px;color:var(--text3);letter-spacing:0.14em;text-transform:uppercase;margin-bottom:8px">Receita Anual (Ano 1)</div>
          <div id="rec-total-ano1" style="font-size:24px;font-weight:600;color:#fff;font-family:Arial">—</div>
        </div>
        <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:16px">
          <div style="font-size:8.5px;color:var(--text3);letter-spacing:0.14em;text-transform:uppercase;margin-bottom:8px">Receita Ano 3 (proj.)</div>
          <div id="rec-total-ano3" style="font-size:24px;font-weight:600;color:#fff;font-family:Arial">—</div>
        </div>
        <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:16px">
          <div style="font-size:8.5px;color:var(--text3);letter-spacing:0.14em;text-transform:uppercase;margin-bottom:8px">Receita Acumulada 5A</div>
          <div id="rec-total-5a" style="font-size:24px;font-weight:600;color:#fff;font-family:Arial">—</div>
        </div>
      </div>
      <div class="chart-wrap" style="height:220px"><canvas id="ch-rec-projecao"></canvas></div>
      <div style="margin-top:12px;padding:10px 14px;background:var(--surface2);border-radius:8px;border:1px solid var(--border2);font-size:12px;color:var(--text2)">
        ✓ A <strong style="color:#fff">Receita Mensal Total</strong> é automaticamente aplicada ao campo <strong style="color:#fff">Receita Ano 1</strong> nas Premissas Gerais.
      </div>
    </div>
  </div>

  <!-- ══════ IMPOSTOS ══════ -->
  <div class="section" id="sec-impostos">
    <div class="sec-header">
      <div class="sec-title">Impostos & Tributação</div>
      <div class="sec-sub">Alíquotas por regime — Simples Nacional, Lucro Presumido ou Lucro Real</div>
    </div>

    <!-- Seletor de regime -->
    <div class="card" style="margin-bottom:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Regime Tributário</div>
      <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px" id="regime-cards">
        <div class="regime-opt active" id="ropt-simples" onclick="selectRegime('simples')">
          <div style="font-size:13px;font-weight:600;color:#fff;margin-bottom:4px">Simples Nacional</div>
          <div style="font-size:10px;color:var(--text2)">Receita bruta até R$ 4,8M/ano</div>
          <div style="font-size:9px;color:var(--text3);margin-top:6px">Alíquota única sobre faturamento</div>
        </div>
        <div class="regime-opt" id="ropt-presumido" onclick="selectRegime('presumido')">
          <div style="font-size:13px;font-weight:600;color:#fff;margin-bottom:4px">Lucro Presumido</div>
          <div style="font-size:10px;color:var(--text2)">Receita bruta até R$ 78M/ano</div>
          <div style="font-size:9px;color:var(--text3);margin-top:6px">IRPJ + CSLL s/ lucro presumido</div>
        </div>
        <div class="regime-opt" id="ropt-real" onclick="selectRegime('real')">
          <div style="font-size:13px;font-weight:600;color:#fff;margin-bottom:4px">Lucro Real</div>
          <div style="font-size:10px;color:var(--text2)">Sem limite de faturamento</div>
          <div style="font-size:9px;color:var(--text3);margin-top:6px">IRPJ + CSLL s/ lucro contábil</div>
        </div>
      </div>
    </div>

    <!-- Bloco Simples -->
    <div id="imp-simples-area">
      <div class="g2" style="gap:16px;margin-bottom:16px">
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>Simples Nacional — Alíquotas por Faixa</div>
          <div style="overflow-x:auto">
            <table style="width:100%;font-size:12px;border-collapse:collapse">
              <thead><tr>
                <th style="text-align:left;padding:8px 10px;color:var(--text3);font-size:9px;letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border)">Faixa de Receita Bruta/ano</th>
                <th class="num" style="padding:8px 10px;color:var(--text3);font-size:9px;letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border)">Alíq. Nominal</th>
                <th class="num" style="padding:8px 10px;color:var(--text3);font-size:9px;letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border)">Dedução (R$)</th>
              </tr></thead>
              <tbody id="simples-tabela">
                <tr><td style="padding:7px 10px;color:var(--text2);border-bottom:1px solid var(--border)">Até R$ 180.000</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border);color:var(--green)">4,00%</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border)">—</td></tr>
                <tr><td style="padding:7px 10px;color:var(--text2);border-bottom:1px solid var(--border)">R$ 180.001 – R$ 360.000</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border);color:var(--green)">7,30%</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border)">R$ 5.940</td></tr>
                <tr><td style="padding:7px 10px;color:var(--text2);border-bottom:1px solid var(--border)">R$ 360.001 – R$ 720.000</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border);color:#9e9e9e">9,50%</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border)">R$ 13.860</td></tr>
                <tr><td style="padding:7px 10px;color:var(--text2);border-bottom:1px solid var(--border)">R$ 720.001 – R$ 1.800.000</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border);color:#9e9e9e">10,70%</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border)">R$ 22.500</td></tr>
                <tr><td style="padding:7px 10px;color:var(--text2);border-bottom:1px solid var(--border)">R$ 1.800.001 – R$ 3.600.000</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border);color:#c0504a">14,30%</td><td class="num" style="padding:7px 10px;border-bottom:1px solid var(--border)">R$ 87.300</td></tr>
                <tr><td style="padding:7px 10px;color:var(--text2)">R$ 3.600.001 – R$ 4.800.000</td><td class="num" style="padding:7px 10px;color:#c0504a">19,00%</td><td class="num" style="padding:7px 10px">R$ 378.000</td></tr>
              </tbody>
            </table>
          </div>
          <div style="margin-top:14px">
            <div class="field"><label>Alíquota Efetiva Simples (%)</label><input type="number" id="imp-simples" placeholder="6" step="0.01" oninput="syncImpostos();calcAll()"><div class="field-hint">Informe a alíquota efetiva calculada pelo DAS</div></div>
          </div>
        </div>
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>Contribuições sobre Faturamento</div>
          <div class="field"><label>PIS (%)</label><input type="number" id="imp-pis" value="0.65" step="0.01" oninput="syncImpostos();calcAll()"><div class="field-hint">Regime cumulativo: 0,65% | Não-cumulativo: 1,65%</div></div>
          <div class="field"><label>COFINS (%)</label><input type="number" id="imp-cofins" value="3.00" step="0.01" oninput="syncImpostos();calcAll()"><div class="field-hint">Regime cumulativo: 3,00% | Não-cumulativo: 7,60%</div></div>
          <div class="field"><label>ISS (%)</label><input type="number" id="imp-iss" value="2.00" step="0.01" oninput="syncImpostos();calcAll()"><div class="field-hint">Serviços: 2–5% conforme município</div></div>
          <div class="field"><label>ICMS (%)</label><input type="number" id="imp-icms" value="0" step="0.01" oninput="syncImpostos();calcAll()"><div class="field-hint">Comércio/indústria: 12–18% conforme UF</div></div>
          <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border);font-size:12px">
            <div style="display:flex;justify-content:space-between"><span style="color:var(--text2)">Total Contribuições s/ Faturamento</span><strong id="imp-contrib-total" style="color:#fff">—</strong></div>
          </div>
        </div>
      </div>
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Carga Tributária Estimada (Ano 1)</div>
        <div id="imp-simples-carga" style="color:var(--text3);font-size:13px;padding:16px;text-align:center">Configure a receita e alíquotas para calcular</div>
      </div>
    </div>

    <!-- Bloco Presumido -->
    <div id="imp-presumido-area" style="display:none">
      <div class="g2" style="gap:16px;margin-bottom:16px">
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>IRPJ — Lucro Presumido</div>
          <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border);font-size:12px;color:var(--text2);margin-bottom:12px">
            Base de cálculo = Receita Bruta × % Presunção. IRPJ = Base × 15% + adicional 10% s/ excesso de R$ 20.000/mês.
          </div>
          <div class="fr">
            <div class="field"><label>% Presunção IRPJ</label><input type="number" id="imp-pres-irpj" placeholder="8" step="0.1" oninput="syncImpostos();calcAll()"><div class="field-hint">Serviços: 32% | Comércio: 8% | Transporte: 16%</div></div>
            <div class="field"><label>Alíquota IRPJ (%)</label><input type="number" id="imp-aliq-irpj" value="15" step="0.1" oninput="syncImpostos();calcAll()"><div class="field-hint">15% + adicional 10% s/ lucro > R$240k/ano</div></div>
          </div>
        </div>
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>CSLL — Lucro Presumido</div>
          <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border);font-size:12px;color:var(--text2);margin-bottom:12px">
            Base de cálculo = Receita Bruta × % Presunção CSLL. CSLL = Base × 9%.
          </div>
          <div class="fr">
            <div class="field"><label>% Presunção CSLL</label><input type="number" id="imp-pres-csll" placeholder="12" step="0.1" oninput="syncImpostos();calcAll()"><div class="field-hint">Serviços: 32% | Comércio: 12%</div></div>
            <div class="field"><label>Alíquota CSLL (%)</label><input type="number" id="imp-aliq-csll" value="9" step="0.1" oninput="syncImpostos();calcAll()"><div class="field-hint">Alíquota fixa 9%</div></div>
          </div>
        </div>
      </div>
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Contribuições sobre Faturamento (Presumido)</div>
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:12px">
          <div class="field" style="margin:0"><label>PIS (%)</label><input type="number" id="imp-pres-pis" value="0.65" step="0.01" oninput="syncImpostos();calcAll()"></div>
          <div class="field" style="margin:0"><label>COFINS (%)</label><input type="number" id="imp-pres-cofins" value="3.00" step="0.01" oninput="syncImpostos();calcAll()"></div>
          <div class="field" style="margin:0"><label>ISS (%)</label><input type="number" id="imp-pres-iss" value="2.00" step="0.01" oninput="syncImpostos();calcAll()"></div>
          <div class="field" style="margin:0"><label>ICMS (%)</label><input type="number" id="imp-pres-icms" value="0" step="0.01" oninput="syncImpostos();calcAll()"></div>
        </div>
      </div>
    </div>

    <!-- Bloco Real -->
    <div id="imp-real-area" style="display:none">
      <div class="g2" style="gap:16px">
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>IRPJ — Lucro Real</div>
          <div style="padding:10px 12px;background:var(--surface2);border-radius:8px;border:1px solid var(--border);font-size:12px;color:var(--text2);margin-bottom:12px">
            IRPJ incide diretamente sobre o lucro contábil (EBITDA − depreciação − ajustes). Alíquota 15% + adicional 10% sobre parcela do lucro que exceder R$ 20.000/mês.
          </div>
          <div class="fr">
            <div class="field"><label>Alíquota IRPJ Base (%)</label><input type="number" id="imp-real-irpj" value="15" step="0.1" oninput="syncImpostos();calcAll()"></div>
            <div class="field"><label>Adicional IRPJ (%)</label><input type="number" id="imp-real-irpj-ad" value="10" step="0.1" oninput="syncImpostos();calcAll()"><div class="field-hint">Sobre lucro > R$ 20.000/mês</div></div>
          </div>
        </div>
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>CSLL + Contribuições (Lucro Real)</div>
          <div class="field"><label>CSLL (%)</label><input type="number" id="imp-real-csll" value="9" step="0.1" oninput="syncImpostos();calcAll()"></div>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
            <div class="field" style="margin:0"><label>PIS (%)</label><input type="number" id="imp-real-pis" value="1.65" step="0.01" oninput="syncImpostos();calcAll()"><div class="field-hint">Não-cumulativo</div></div>
            <div class="field" style="margin:0"><label>COFINS (%)</label><input type="number" id="imp-real-cofins" value="7.60" step="0.01" oninput="syncImpostos();calcAll()"><div class="field-hint">Não-cumulativo</div></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ══════ CUSTOS & DESPESAS ══════ -->
  <div class="section" id="sec-custos">
    <div class="sec-header">
      <div class="sec-title">Custos & Despesas</div>
      <div class="sec-sub">Escolha entre valor fixo (R$/mês) ou percentual sobre a Receita Líquida para cada item</div>
    </div>

    <!-- Receita líquida referência -->
    <div style="padding:12px 16px;background:var(--surface2);border:1px solid var(--border2);border-radius:10px;display:flex;align-items:center;justify-content:space-between;margin-bottom:16px">
      <div style="font-size:11px;color:var(--text2)">Receita Líquida Mensal de Referência (Ano 1)</div>
      <div id="custo-rec-liq-ref" style="font-size:16px;font-weight:600;color:#fff;font-family:Arial">—</div>
    </div>

    <div class="g2" style="gap:16px">
      <!-- CUSTOS DIRETOS -->
      <div>
        <div class="card" style="margin-bottom:14px">
          <div class="card-hd"><span class="card-hd-dot"></span>Custos Diretos
            <span style="margin-left:auto;font-size:10px;color:var(--text2)">≈ Rec. Líq.: <strong id="ct-custo-total" style="color:#fff">—</strong></span>
          </div>
          <div class="cost-group">
            <div class="cost-group-title">CMV / CPV</div>
              <div class="cost-row"><div class="cost-row-lbl">CMV / Custo do Produto<div class="field-hint">Mercadorias, matéria-prima, serviços diretos</div></div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-cmv','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-cmv','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-cmv-val" placeholder="35" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-cmv-unit" class="cost-unit">%</span></div></div></div>
          </div>
          <div class="cost-group">
            <div class="cost-group-title">Pessoal Operacional</div>
              <div class="cost-row"><div class="cost-row-lbl">Salários & Encargos</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-pess-sal','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-pess-sal','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-pess-sal-val" placeholder="10" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-pess-sal-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Benefícios VT/VR</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-pess-ben','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-pess-ben','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-pess-ben-val" placeholder="2" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-pess-ben-unit" class="cost-unit">%</span></div></div></div>
          </div>
          <div class="cost-group">
            <div class="cost-group-title">Manutenção</div>
              <div class="cost-row"><div class="cost-row-lbl">Preventiva</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-manut-prev','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-manut-prev','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-manut-prev-val" placeholder="1" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-manut-prev-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Corretiva</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-manut-cor','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-manut-cor','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-manut-cor-val" placeholder="0.5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-manut-cor-unit" class="cost-unit">%</span></div></div></div>
          </div>
        </div>
      </div>
      <!-- DESPESAS OPERACIONAIS -->
      <div>
        <div class="card">
          <div class="card-hd"><span class="card-hd-dot"></span>Despesas Operacionais
            <span style="margin-left:auto;font-size:10px;color:var(--text2)">≈ Rec. Líq.: <strong id="ct-desp-total" style="color:#fff">—</strong></span>
          </div>
          <div class="cost-group">
            <div class="cost-group-title">Administrativas</div>
              <div class="cost-row"><div class="cost-row-lbl">Aluguel & Infraestrutura</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-adm-aluguel','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-adm-aluguel','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-adm-aluguel-val" placeholder="5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-adm-aluguel-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Contabilidade & Jurídico</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-adm-contabil','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-adm-contabil','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-adm-contabil-val" placeholder="1.5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-adm-contabil-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">TI & Sistemas</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-adm-ti','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-adm-ti','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-adm-ti-val" placeholder="1" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-adm-ti-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Outras Administrativas</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-adm-outras','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-adm-outras','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-adm-outras-val" placeholder="0.5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-adm-outras-unit" class="cost-unit">%</span></div></div></div>
          </div>
          <div class="cost-group">
            <div class="cost-group-title">Pessoal Administrativo</div>
              <div class="cost-row"><div class="cost-row-lbl">Salários Admin./Gestão</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-desp-pess-sal','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-desp-pess-sal','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-desp-pess-sal-val" placeholder="8" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-desp-pess-sal-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Benefícios Admin.</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-desp-pess-ben','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-desp-pess-ben','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-desp-pess-ben-val" placeholder="1.5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-desp-pess-ben-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Treinamento & RH</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-desp-rh','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-desp-rh','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-desp-rh-val" placeholder="0.5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-desp-rh-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Outros Pessoal</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-desp-pess-out','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-desp-pess-out','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-desp-pess-out-val" placeholder="0" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-desp-pess-out-unit" class="cost-unit">%</span></div></div></div>
          </div>
          <div class="cost-group">
            <div class="cost-group-title">Comerciais</div>
              <div class="cost-row"><div class="cost-row-lbl">Marketing & Publicidade</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-com-mkt','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-com-mkt','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-com-mkt-val" placeholder="3" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-com-mkt-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Comissões & Vendas</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-com-com','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-com-com','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-com-com-val" placeholder="2" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-com-com-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Eventos & Representação</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-com-ev','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-com-ev','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-com-ev-val" placeholder="0.5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-com-ev-unit" class="cost-unit">%</span></div></div></div>
              <div class="cost-row"><div class="cost-row-lbl">Outras Comerciais</div><div class="cost-row-ctrl"><div class="cost-type-toggle"><button class="ctt-btn active" onclick="setCostType('ct-com-out','pct',this)">%</button><button class="ctt-btn" onclick="setCostType('ct-com-out','fix',this)">R$</button></div><div class="cost-input-wrap"><input type="number" id="ct-com-out-val" placeholder="0.5" step="0.01" oninput="calcCustos()" class="cost-inp"><span id="ct-com-out-unit" class="cost-unit">%</span></div></div></div>
          </div>
        </div>
      </div>
    </div>

    <!-- Resumo -->
    <div class="card" style="margin-top:16px">
      <div class="card-hd"><span class="card-hd-dot"></span>Resumo da Estrutura de Custos</div>
      <div id="custo-resumo" style="display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:14px"></div>
      <div class="chart-wrap sm"><canvas id="ch-custos-pizza"></canvas></div>
    </div>
  </div>

  </div><!-- /content -->
</div><!-- /main -->

<script>
// ══════════════════════════════════════════
// HELPERS
// ══════════════════════════════════════════
const g = id => parseFloat(document.getElementById(id)?.value)||0;
const gs = id => document.getElementById(id)?.value||'';

// ── Formatadores ──
function fR(v,s=false){
  if(!isFinite(v)||isNaN(v)) return '—';
  const neg=v<0, abs=Math.abs(v);
  let str;
  if(s&&abs>=1e6) str='R$ '+(abs/1e6).toFixed(2).replace('.',',')+'M';
  else if(s&&abs>=1e3) str='R$ '+(abs/1e3).toFixed(1).replace('.',',')+'k';
  else str='R$ '+abs.toLocaleString('pt-BR',{minimumFractionDigits:2,maximumFractionDigits:2});
  return neg?`<span style="color:#c0504a;font-weight:500">(${str})</span>`:str;
}
function fRp(v,s=false){ // plain para PDF
  if(!isFinite(v)||isNaN(v)) return '—';
  const neg=v<0, abs=Math.abs(v);
  let str;
  if(s&&abs>=1e6) str='R$ '+(abs/1e6).toFixed(2).replace('.',',')+'M';
  else if(s&&abs>=1e3) str='R$ '+(abs/1e3).toFixed(1).replace('.',',')+'k';
  else str='R$ '+abs.toLocaleString('pt-BR',{minimumFractionDigits:2,maximumFractionDigits:2});
  return neg?`(${str})`:str;
}
function fP(v,d=2){ return isFinite(v)&&!isNaN(v)?Number(v).toFixed(d).replace('.',',')+'%':'—'; }
function fM(v){ return isFinite(v)&&!isNaN(v)?Number(v).toFixed(2).replace('.',',')+'x':'—'; } // MOIC

// Annual revenue for a given year (1-based), using per-year growth rates
function receitaAno(recAno1,p,ano){
  let r=recAno1;
  const rates=[0,0,p.g2,p.g3,p.g4,p.g5];
  for(let i=2;i<=ano;i++) r*=(1+(rates[i]||0)/100);
  return r;
}

// Tax computation by regime (annual figures in, annual tax out)
function computeTax(recLiqAnual, ebitdaAnual, p){
  const regime=p.regime;
  if(regime==='simples') return recLiqAnual*(p.simples/100);
  if(regime==='presumido'){
    const baseIRPJ=recLiqAnual*(p.presIRPJ/100);
    const baseCSLL=recLiqAnual*(p.presCSLL/100);
    const irpj=baseIRPJ*0.15+Math.max(0,(baseIRPJ-240000)*0.10);
    const csll=baseCSLL*0.09;
    return irpj+csll;
  }
  if(regime==='real'){
    if(ebitdaAnual<=0) return 0;
    const irpj=ebitdaAnual*0.15+Math.max(0,(ebitdaAnual-240000)*0.10);
    const csll=ebitdaAnual*0.09;
    return irpj+csll;
  }
  return 0;
}

// Build 5-year annual DRE rows
function buildDREAnos(p){
  const recAno1=p.receita*12;
  const anoBase = parseInt(document.getElementById('p-anobase')?.value)||2026;
  const nAnos = parseInt(document.getElementById('p-horizonte')?.value)||5;
  return Array.from({length:nAnos},(_,i)=>{
    const ano=i+1;
    const inflFator = getInflFactor(anoBase+i, anoBase);
    const recBruta  = receitaAno(recAno1,p,ano) * inflFator;
    const deducoes  = recBruta*(p.deduc/100);
    const recLiq    = recBruta-deducoes;
    // Custos por subtipo (% sobre recLiq)
    const cmv         = recLiq*(p.cmv/100);
    const cPessoasSal = recLiq*(p.cPessoasSal/100);
    const cPessoasBen = recLiq*(p.cPessoasBen/100);
    const cManutPrev  = recLiq*(p.cManutPrev/100);
    const cManutCor   = recLiq*(p.cManutCor/100);
    const totalCPessoas = cPessoasSal+cPessoasBen;
    const totalCManut   = cManutPrev+cManutCor;
    const totalCustos   = cmv+totalCPessoas+totalCManut;
    const lucroBruto    = recLiq-totalCustos;
    // Despesas operacionais por subtipo (R$/mês × 12)
    const despAdm  = p.despAdmMes*12 * inflFator;
    const despPess = p.despPessMes*12 * inflFator;
    const despCom  = p.despComMes*12 * inflFator;
    const totalDesp= despAdm+despPess+despCom;
    const ebitda   = lucroBruto-totalDesp;
    const imposto  = computeTax(recLiq, ebitda, p);
    const liq      = ebitda-imposto;
    const prevRec  = ano===1?recBruta:receitaAno(recAno1,p,ano-1);
    const crescRec = ano===1?null:(recBruta-prevRec)/prevRec*100;
    return{
      ano,recBruta,deducoes,recLiq,
      cmv,cPessoasSal,cPessoasBen,totalCPessoas,cManutPrev,cManutCor,totalCManut,totalCustos,
      lucroBruto,
      despAdm,despPess,despCom,totalDesp,
      ebitda,imposto,liq,crescRec
    };
  });
}


function buildCFs(p){
  const tmaMes=p.tma>0?Math.pow(1+p.tma/100,1/12)-1:0;
  const cfs=[-p.invest], recs=[], custs=[], lucros=[];
  const recAno1=p.receita*12;
  const meses=p.horizonte*12; for(let m=1;m<=meses;m++){
    const ano=Math.ceil(m/12);
    const recAnual=receitaAno(recAno1,p,ano);
    const recMes=recAnual/12;
    const dedMes=recMes*(p.deduc/100);
    const recLiq=recMes-dedMes;
    // All costs as % of net revenue (new typology)
    const custosPct=(p.totalCustosPct||0)/100;
    const custosV=recLiq*custosPct;
    const ebitda=recLiq-custosV-p.df;
    const taxAnual=computeTax(recLiq*12,ebitda*12,p);
    const liq=ebitda-taxAnual/12;
    cfs.push(liq); recs.push(recLiq); custs.push(custosV+p.df); lucros.push(liq);
  }
  return{cfs,recs,custs,lucros,tmaMes};
}

function vpl(cfs,r){ return cfs.reduce((a,cf,i)=>a+cf/Math.pow(1+r,i),0); }

function tir(cfs,g2=0.05){
  let r=g2;
  for(let i=0;i<2000;i++){
    const f=cfs.reduce((s,cf,i)=>s+cf/Math.pow(1+r,i),0);
    const df=cfs.reduce((s,cf,i)=>i===0?s:s-i*cf/Math.pow(1+r,i+1),0);
    if(Math.abs(df)<1e-12) break;
    const nr=r-f/df;
    if(Math.abs(nr-r)<1e-10){r=nr;break;}
    r=nr; if(r<-0.999) return null;
  }
  return isFinite(r)?r:null;
}

function payback(cfs){
  let a=0;
  for(let i=0;i<cfs.length;i++){
    const p=a; a+=cfs[i];
    if(a>=0&&i>0) return i-p/cfs[i];
  }
  return null;
}

function paybackD(cfs,r){
  let a=0;
  for(let i=0;i<cfs.length;i++){
    const v=cfs[i]/Math.pow(1+r,i), p=a; a+=v;
    if(a>=0&&i>0) return i-p/v;
  }
  return null;
}

// Chart instances
let chFC=null,chRC=null,chMG=null,chDN=null,chDRE=null,chRDR=null;

function mkChart(id,cfg){ return new Chart(document.getElementById(id).getContext('2d'),cfg); }

const COPTS={
  responsive:true,maintainAspectRatio:false,
  interaction:{mode:'index',intersect:false},
  plugins:{
    legend:{labels:{font:{family:'Arial',size:11},color:'#8a8680',boxWidth:10,padding:14}},
    tooltip:{
      backgroundColor:'#16161c',
      borderColor:'rgba(255,255,255,0.07)',
      borderWidth:1,
      titleColor:'#8a8680',titleFont:{family:'Arial',size:10},
      bodyColor:'#e8e6e0',bodyFont:{family:'Arial',size:12},
      padding:10
    }
  },
  scales:{
    x:{ticks:{font:{family:'Arial',size:9},color:'#444048',maxTicksLimit:10},grid:{color:'rgba(255,255,255,0.03)'},border:{color:'rgba(255,255,255,0.05)'}},
    y:{ticks:{font:{family:'Arial',size:9},color:'#444048',callback:v=>Math.abs(v)>=1e6?'R$'+(v/1e6).toFixed(1)+'M':Math.abs(v)>=1e3?'R$'+(v/1e3).toFixed(0)+'k':'R$'+v},grid:{color:'rgba(255,255,255,0.03)'},border:{color:'rgba(255,255,255,0.05)'}}
  }
};

// ══════════════════════════════════════════
// CALC ALL
// ══════════════════════════════════════════
function calcAll(){
  updateVerdict();
  calcWACC();
  renderDep();
  renderDRE();
  // Rebuild inflation grid when anoBase or horizonte change
  if(document.getElementById('infl-ativo')?.checked) buildInflacaoGrid();
  // Rebuild DRE hist headers when anoBase changes
  buildDREHistorico();
  setTimeout(()=>{ calcValuation(); renderInvestidor(); }, 0);
}

function getParams(){
  // ── Custos (% sobre Rec. Líq.) ──
  const cmv        = g('p-cmv');
  const cPessoasSal= g('c-pessoas-sal');
  const cPessoasBen= g('c-pessoas-ben');
  const cManutPrev = g('c-manut-prev');
  const cManutCor  = g('c-manut-cor');
  const totalCustosPct = cmv + cPessoasSal + cPessoasBen + cManutPrev + cManutCor;

  // ── Despesas Operacionais (R$/mês fixo) ──
  const dAdmAluguel = g('d-adm-aluguel');
  const dAdmContab  = g('d-adm-contabil');
  const dAdmTI      = g('d-adm-ti');
  const dAdmOutras  = g('d-adm-outras');
  const dPessSal    = g('d-pess-sal');
  const dPessBen    = g('d-pess-ben');
  const dPessRH     = g('d-pess-rh');
  const dPessOut    = g('d-pess-out');
  const dComMkt     = g('d-com-mkt');
  const dComCom     = g('d-com-com');
  const dComEv      = g('d-com-ev');
  const dComOut     = g('d-com-out');

  const totalDespMes = dAdmAluguel+dAdmContab+dAdmTI+dAdmOutras +
                       dPessSal+dPessBen+dPessRH+dPessOut +
                       dComMkt+dComCom+dComEv+dComOut;

  // Breakdown for DRE
  const despAdmMes  = dAdmAluguel+dAdmContab+dAdmTI+dAdmOutras;
  const despPessMes = dPessSal+dPessBen+dPessRH+dPessOut;
  const despComMes  = dComMkt+dComCom+dComEv+dComOut;

  return{
    invest:g('p-invest'), receita:g('p-receita'),
    // costs as % of net revenue
    cmv, cPessoasSal, cPessoasBen, cManutPrev, cManutCor,
    totalCustosPct,
    // legacy alias so buildCFs still works
    dv: 0, // variable costs now inside custos %
    // monthly fixed expenses
    df: totalDespMes,
    despAdmMes, despPessMes, despComMes,
    horizonte:g('p-horizonte')||5,  // anos
    g2:g('p-g2'), g3:g('p-g3'), g4:g('p-g4'), g5:g('p-g5'),
    regime:gs('p-regime')||'simples',
    deduc:g('p-deduc'), simples:g('p-simples'),
    presIRPJ:g('p-presuncao-irpj')||8, presCSLL:g('p-presuncao-csll')||12,
    tma:g('p-tma'), equity:g('p-equity'),
  };
}

function updateVerdict(){
  const p=getParams();
  if(!p.invest||!p.receita){setV('','Aguardando dados');return;}
  const{cfs,tmaMes}=buildCFs(p);
  const v=vpl(cfs,tmaMes);
  const tM=tir(cfs); const tA=tM!==null?(Math.pow(1+tM,12)-1)*100:null;
  if(v>0&&tA!==null&&tA>p.tma) setV('viavel','◆ Projeto Viável');
  else if(v>0) setV('atencao','◆ Atenção — Analise');
  else setV('inviavel','◆ Inviável');
}

function setV(cls,txt){
  const el=document.getElementById('verdict');
  el.className='verdict'+(cls?' '+cls:'');
  document.getElementById('vtext').textContent=txt;
}

// ══════════════════════════════════════════
// DASHBOARD
// ══════════════════════════════════════════
function renderDash(){
  const p=getParams();
  if(!p.invest||!p.receita) return;
  const{cfs,recs,custs,lucros,tmaMes}=buildCFs(p);
  const V=vpl(cfs,tmaMes);
  const tM=tir(cfs); const tA=tM!==null?(Math.pow(1+tM,12)-1)*100:null;
  const pb=payback(cfs);
  const pbD=tmaMes>0?paybackD(cfs,tmaMes):null;
  const totalL=lucros.reduce((a,b)=>a+b,0);
  const roi=p.invest>0?((totalL-p.invest)/p.invest)*100:null;
  // MOIC = total cash returned / invested capital
  const moic=p.invest>0?(totalL+p.invest)/p.invest:null;
  const preco=g('p-preco'),cvu=g('p-cvu');
  const mc=preco>0?preco-cvu:null;
  const be=mc&&mc>0?Math.ceil(p.df/mc):null;
  const ebitda1=recs[0]-custs[0];

  // KPI setters — neutral palette, color only on value
  const C_POS='var(--text)',  C_NEG='var(--red)',   C_NEU='var(--text2)';
  setKPI('kpi-vpl',     fR(V,true),                          V>0?C_POS:C_NEG,        V>0?'Cria valor':'Destrói valor');
  setKPI('kpi-tir',     tA!==null?fP(tA):'—',               tA&&tA>p.tma?C_POS:C_NEG, p.tma>0?`TMA: ${p.tma}%`:'Configure TMA');
  setKPI('kpi-payback', pb?pb.toFixed(2)+' meses':'—',       C_NEU,                  'Simples');
  setKPI('kpi-roi',     roi!==null?fP(roi):'—',              roi&&roi>0?C_POS:C_NEG, `Em ${p.horizonte} meses`);
  setKPI('kpi-paybd',   pbD?pbD.toFixed(2)+' meses':'—',    C_NEU,                  'Descontado pela TMA');
  setKPI('kpi-be',      be?be+' un/mês':'—',                 C_NEU,                  'Para cobrir fixos');
  setKPI('kpi-ebitda',  fR(ebitda1,true),                    ebitda1>0?C_POS:C_NEG, ebitda1>0?'Resultado positivo':'Negativo');
  setKPI('kpi-moic',    moic!==null?moic.toFixed(2)+'x':'—', moic>=1?C_POS:C_NEG,   moic>=2?'Retorno excelente':moic>=1?'Retorno positivo':'Abaixo do capital');

  // Build accumulated
  let running=-p.invest;
  const accum=[-p.invest];
  for(let i=1;i<cfs.length;i++){running+=cfs[i];accum.push(running);}
  const labels=['Início',...Array.from({length:p.horizonte},(_,i)=>`M${i+1}`)];
  const labelsM=Array.from({length:p.horizonte},(_,i)=>`M${i+1}`);

  // Chart FC
  if(chFC) chFC.destroy();
  chFC=mkChart('ch-fc',{type:'line',data:{labels,datasets:[
    {label:'FC Acumulado',data:accum,borderColor:'#c8c8c8',borderWidth:2.5,pointRadius:0,fill:true,
     backgroundColor:ctx=>{const gr=ctx.chart.ctx.createLinearGradient(0,0,0,240);gr.addColorStop(0,'rgba(200,200,200,0.1)');gr.addColorStop(1,'rgba(200,200,200,0)');return gr;},tension:0.35},
    {label:'Zero',data:Array(labels.length).fill(0),borderColor:'rgba(255,255,255,0.1)',borderDash:[5,5],borderWidth:1,pointRadius:0,fill:false}
  ]},options:{...COPTS,plugins:{...COPTS.plugins,tooltip:{...COPTS.plugins.tooltip,callbacks:{label:c=>` ${c.dataset.label}: ${fR(c.raw,true)}`}}}}});

  // Chart Receita vs Custos
  if(chRC) chRC.destroy();
  chRC=mkChart('ch-rc',{type:'line',data:{labels:labelsM,datasets:[
    {label:'Receita',data:recs,borderColor:'#d8d8d8',borderWidth:2,pointRadius:0,fill:false,tension:0.3},
    {label:'Custos Totais',data:custs,borderColor:'#585858',borderWidth:2,pointRadius:0,fill:false,tension:0.3}
  ]},options:COPTS});

  // Chart Margens
  const mMeses=[1,6,12,24,36,48,60].filter(m=>m<=p.horizonte);
  const mgData=mMeses.map(m=>{const r=recs[m-1]||0,c=custs[m-1]||0;return r>0?(r-c)/r*100:0;});
  if(chMG) chMG.destroy();
  chMG=mkChart('ch-margens',{type:'bar',data:{
    labels:mMeses.map(m=>`M${m}`),
    datasets:[{label:'Margem EBITDA %',data:mgData,backgroundColor:'rgba(180,180,180,0.5)',borderRadius:5,borderSkipped:false}]
  },options:{...COPTS,plugins:{...COPTS.plugins,legend:{display:false}},scales:{
    x:{...COPTS.scales.x},
    y:{...COPTS.scales.y,ticks:{...COPTS.scales.y.ticks,callback:v=>v.toFixed(0)+'%'}}
  }}});

  // Chart Donut — composição mês 12 ou último disponível
  const mx=Math.min(11,p.horizonte-1);
  const rD=recs[mx]||0, cD=custs[mx]||0, lD=lucros[mx]||0;
  const donutData=[Math.max(0,cD), Math.max(0,lD), Math.max(0,rD-cD-lD)].map(v=>parseFloat(v.toFixed(2)));
  if(chDN) chDN.destroy();
  chDN=mkChart('ch-donut',{type:'doughnut',data:{
    labels:['Custos Totais','Lucro Líquido','Impostos'],
    datasets:[{data:donutData,backgroundColor:['rgba(80,80,80,0.8)','rgba(200,200,200,0.6)','rgba(130,130,130,0.5)'],borderColor:'var(--surface)',borderWidth:2,hoverOffset:4}]
  },options:{responsive:true,maintainAspectRatio:false,cutout:'70%',
    plugins:{legend:{labels:{font:{family:'Arial',size:11},color:'#8a8680',boxWidth:10,padding:12}},
      tooltip:{backgroundColor:'#16161c',borderColor:'rgba(255,255,255,0.07)',borderWidth:1,titleColor:'#8a8680',bodyColor:'#e8e6e0',
        callbacks:{label:c=>` ${c.label}: ${fR(c.raw,true)}`}}}
  }});

  // Scenarios
  const scens=[
    {lbl:'Pessimista (−30%)',m:0.7,c:'#404040'},
    {lbl:'Conservador (−15%)',m:0.85,c:'#585858'},
    {lbl:'Realista',m:1,c:'#909090'},
    {lbl:'Otimista (+20%)',m:1.2,c:'#b4b4b4'},
    {lbl:'Muito Otimista (+40%)',m:1.4,c:'#d4d4d4'},
  ];
  const vVPLs=scens.map(s=>{
    const{cfs:c2}=buildCFs({...p,receita:p.receita*s.m});
    return vpl(c2,tmaMes);
  });
  const maxA=Math.max(...vVPLs.map(v=>Math.abs(v)),1);
  document.getElementById('scenar-bars').innerHTML=scens.map((s,i)=>{
    const pct=Math.min(100,Math.abs(vVPLs[i])/maxA*100);
    return`<div class="sbar">
      <div class="sbar-lbl">${s.lbl}</div>
      <div class="sbar-track"><div class="sbar-fill" style="width:${pct}%;background:${s.c}"></div></div>
      <div class="sbar-val" style="color:${s.c}">${fR(vVPLs[i],true)}</div>
    </div>`;
  }).join('');
}

function setKPI(id,val,color,tag){
  const el=document.getElementById(id);
  if(!el) return;
  el.style.setProperty('--kpi-color',color);
  el.querySelector('.kpi-val').innerHTML=val; // innerHTML to support <span> for negatives
  el.querySelector('.kpi-tag').textContent=tag;
}

// ══════════════════════════════════════════
// DRE — 5 ANOS FIXO
// ══════════════════════════════════════════
function renderDRE(){
  const p=getParams();
  const el=document.getElementById('dre-tbl');
  if(!p.receita){el.innerHTML='<div style="color:var(--text3);text-align:center;padding:40px">Configure as premissas para gerar o DRE</div>';return;}

  const regimeLabels={simples:'Simples Nacional',presumido:'Lucro Presumido',real:'Lucro Real'};
  document.getElementById('dre-regime-lbl').textContent=regimeLabels[p.regime]||p.regime;

  const rows=buildDREAnos(p);
  const anos=['Ano 1','Ano 2','Ano 3','Ano 4','Ano 5'];
  const pct=(v,base)=>base>0?v/base*100:0;

  // Full row: label, R$ values, % over recLiq
  const tr=(lbl, vals, pcts, cls='', bg='', bold=false, indent=0)=>`
    <tr style="${bg}">
      <td style="${bold?'font-weight:600;color:var(--text)':'color:var(--text2)'};padding-left:${14+indent*16}px;font-size:${bold?12:11}px">${lbl}</td>
      ${vals.map((v,i)=>`
        <td class="num">
          <span class="${cls}" style="${bold?'font-weight:600':''}">${fR(v,true)}</span>
          ${pcts?`<br><span style="font-size:9px;color:var(--text3);font-family:'Arial',sans-serif">${fP(pcts[i])}</span>`:''}
        </td>`).join('')}
    </tr>`;

  const trCresc=(lbl,vals)=>`
    <tr>
      <td style="color:var(--text3);font-size:10px;padding-left:30px">${lbl}</td>
      ${vals.map(v=>`<td class="num" style="font-size:10px;font-family:'Arial',sans-serif;color:${v===null?'var(--text3)':v>=0?'var(--green)':'var(--red)'}">${v===null?'—':(v>=0?'▲ ':'▼ ')+fP(Math.abs(v),1)}</td>`).join('')}
    </tr>`;

  const trSection=(lbl)=>`<tr><td colspan="6" style="padding:6px 14px 4px;font-family:'Arial',sans-serif;font-size:9px;color:var(--text2);letter-spacing:0.14em;text-transform:uppercase;background:var(--surface2);border-top:1px solid var(--border)">${lbl}</td></tr>`;
  const trSectionBlue=(lbl)=>`<tr><td colspan="6" style="padding:6px 14px 4px;font-family:'Arial',sans-serif;font-size:9px;color:var(--text2);letter-spacing:0.14em;text-transform:uppercase;background:var(--surface2);border-top:1px solid var(--border)">${lbl}</td></tr>`;

  document.getElementById('dre-tbl').innerHTML=`<div style="overflow-x:auto"><table>
    <thead>
      <tr>
        <th style="min-width:240px">Conta</th>
        ${anos.map(a=>`<th class="num" style="min-width:130px">${a}<br><span style="font-size:8px;font-weight:400;color:var(--text3)">R$ | % Rec. Líq.</span></th>`).join('')}
      </tr>
    </thead>
    <tbody>
      ${tr('(+) Receita Bruta', rows.map(r=>r.recBruta), null,'tg','',true)}
      ${trCresc('Crescimento vs. ano anterior', rows.map(r=>r.crescRec))}
      ${tr('(−) Deduções (ISS/PIS/COFINS)', rows.map(r=>-r.deducoes), rows.map(r=>pct(-r.deducoes,r.recLiq)),'tr','',false,1)}
      ${tr('(=) Receita Líquida', rows.map(r=>r.recLiq), rows.map(r=>100),'tb','background:var(--surface2)',true)}

      ${trSection('Custos')}
      ${tr('(−) CMV / CPV', rows.map(r=>-r.cmv), rows.map(r=>pct(-r.cmv,r.recLiq)),'tr','',false,1)}
      ${tr('(−) Custos com Pessoas', rows.map(r=>-r.totalCPessoas), rows.map(r=>pct(-r.totalCPessoas,r.recLiq)),'tr','',false,1)}
      ${tr('Salários & Encargos', rows.map(r=>-r.cPessoasSal), rows.map(r=>pct(-r.cPessoasSal,r.recLiq)),'','',false,2)}
      ${tr('Benefícios & VT/VR', rows.map(r=>-r.cPessoasBen), rows.map(r=>pct(-r.cPessoasBen,r.recLiq)),'','',false,2)}
      ${tr('(−) Custos com Manutenção', rows.map(r=>-r.totalCManut), rows.map(r=>pct(-r.totalCManut,r.recLiq)),'tr','',false,1)}
      ${tr('Manutenção Preventiva', rows.map(r=>-r.cManutPrev), rows.map(r=>pct(-r.cManutPrev,r.recLiq)),'','',false,2)}
      ${tr('Manutenção Corretiva', rows.map(r=>-r.cManutCor), rows.map(r=>pct(-r.cManutCor,r.recLiq)),'','',false,2)}
      ${tr('(=) Total Custos', rows.map(r=>-r.totalCustos), rows.map(r=>pct(-r.totalCustos,r.recLiq)),'ta','background:var(--surface2)',true)}
      ${tr('(=) Lucro Bruto', rows.map(r=>r.lucroBruto), rows.map(r=>pct(r.lucroBruto,r.recLiq)),'tg','background:var(--surface2)',true)}

      ${trSectionBlue('Despesas Operacionais')}
      ${tr('(−) Desp. Administrativas', rows.map(r=>-r.despAdm), rows.map(r=>pct(-r.despAdm,r.recLiq)),'tr','',false,1)}
      ${tr('(−) Desp. com Pessoas', rows.map(r=>-r.despPess), rows.map(r=>pct(-r.despPess,r.recLiq)),'tr','',false,1)}
      ${tr('(−) Desp. Comerciais', rows.map(r=>-r.despCom), rows.map(r=>pct(-r.despCom,r.recLiq)),'tr','',false,1)}
      ${tr('(=) Total Despesas Op.', rows.map(r=>-r.totalDesp), rows.map(r=>pct(-r.totalDesp,r.recLiq)),'ta','background:var(--surface2)',true)}

      ${tr('(=) EBITDA', rows.map(r=>r.ebitda), rows.map(r=>pct(r.ebitda,r.recLiq)),'ta','background:var(--surface2)',true)}
      ${tr(`(−) Impostos — ${regimeLabels[p.regime]}`, rows.map(r=>-r.imposto), rows.map(r=>pct(-r.imposto,r.recLiq)),'tr','',false,1)}
      ${tr('(=) Lucro Líquido', rows.map(r=>r.liq), rows.map(r=>pct(r.liq,r.recLiq)),'tg','background:var(--gold-dim)',true)}
    </tbody>
  </table></div>`;

  if(chDRE) chDRE.destroy();
  chDRE=mkChart('ch-dre',{type:'bar',data:{
    labels:anos,
    datasets:[
      {label:'EBITDA',data:rows.map(r=>r.ebitda),backgroundColor:'rgba(160,160,160,0.5)',borderRadius:5,borderSkipped:false},
      {label:'Lucro Líquido',data:rows.map(r=>r.liq),backgroundColor:'rgba(200,200,200,0.35)',borderRadius:5,borderSkipped:false}
    ]
  },options:{...COPTS}});

  const chDRERC2=document.getElementById('ch-dre-rc');
  if(chDRERC2._chartInst) chDRERC2._chartInst.destroy();
  chDRERC2._chartInst=new Chart(chDRERC2.getContext('2d'),{type:'line',data:{
    labels:anos,
    datasets:[
      {label:'Receita Líquida',data:rows.map(r=>r.recLiq),borderColor:'#c8c8c8',borderWidth:2,pointRadius:3,pointBackgroundColor:'#c8c8c8',fill:false,tension:0.3},
      {label:'Total Custos',data:rows.map(r=>r.totalCustos),borderColor:'#686868',borderWidth:2,pointRadius:3,pointBackgroundColor:'#686868',fill:false,tension:0.3},
      {label:'Total Despesas Op.',data:rows.map(r=>r.totalDesp),borderColor:'#484848',borderWidth:1.5,pointRadius:2,pointBackgroundColor:'#484848',fill:false,tension:0.3,borderDash:[4,3]},
      {label:'Impostos',data:rows.map(r=>r.imposto),borderColor:'#303030',borderWidth:1.5,pointRadius:2,fill:false,tension:0.3,borderDash:[2,4]}
    ]
  },options:COPTS});
}


// ══════════════════════════════════════════
// SENSIBILIDADE
// ══════════════════════════════════════════
function buildSens(){
  const p=getParams();
  if(!p.invest||!p.receita){return;}
  const xVar=gs('sx'),yVar=gs('sy'),metric=gs('sm');
  const pcts=[-0.4,-0.2,-0.1,0,0.1,0.2,0.4];
  const labs=[-40,-20,-10,0,10,20,40];

  const getRange=(key,base)=>pcts.map(d=>base[key]*(1+d));
  const xVals=getRange(xVar,p);
  const yVals=getRange(yVar,p);

  function compute(par){
    const{cfs,tmaMes}=buildCFs(par);
    if(metric==='vpl') return vpl(cfs,tmaMes);
    if(metric==='tir'){const t=tir(cfs);return t!==null?(Math.pow(1+t,12)-1)*100:null;}
    if(metric==='pb') return payback(cfs);
    return null;
  }

  const base=compute(p)||0;
  const lN={receita:'Receita',cmv:'% CMV',df:'Desp. Fixas',invest:'Investimento',tma:'TMA %',cresc:'Cresc. %'};

  let html=`<table class="sens-tbl"><thead><tr>
    <th>${lN[xVar]} ↓ / ${lN[yVar]} →</th>
    ${yVals.map((v,i)=>`<th>${labs[i]>0?'+':''}${labs[i]}%<br><small>${v.toFixed(0)}</small></th>`).join('')}
  </tr></thead><tbody>`;

  xVals.forEach((xv,xi)=>{
    html+=`<tr><td style="font-weight:600;text-align:left;padding-left:10px;color:var(--text2)">${labs[xi]>0?'+':''}${labs[xi]}%</td>`;
    yVals.forEach(yv=>{
      const par={...p,[xVar]:xv,[yVar]:yv};
      const val=compute(par);
      const diff=val!==null?val-base:null;
      const pct=base!==0&&diff!==null?diff/Math.abs(base)*100:0;
      let cls='hn',disp='—';
      if(val!==null){
        disp=metric==='vpl'?fR(val,true):metric==='tir'?fP(val):val?val.toFixed(1)+'m':'∞';
        const inv=metric==='pb';
        if(!inv){if(pct>20)cls='hg2';else if(pct>5)cls='hg1';else if(pct>-5)cls='hn';else if(pct>-20)cls='hr1';else cls='hr2';}
        else{if(pct<-20)cls='hg2';else if(pct<-5)cls='hg1';else if(pct<5)cls='hn';else if(pct<20)cls='hr1';else cls='hr2';}
      }
      html+=`<td class="${cls}">${disp}</td>`;
    });
    html+='</tr>';
  });
  html+='</tbody></table>';
  document.getElementById('sens-wrap').innerHTML=html;
}

// ══════════════════════════════════════════
// COMPARATIVO
// ══════════════════════════════════════════
let projs=[
  {nome:'Projeto A',invest:100000,receita:30000,cmv:35,df:8000,dv:10,horizonte:36,tma:12,cresc:1},
  {nome:'Projeto B',invest:80000, receita:25000,cmv:40,df:6000, dv:12,horizonte:36,tma:12,cresc:2},
  {nome:'Projeto C',invest:150000,receita:45000,cmv:30,df:12000,dv:8, horizonte:36,tma:12,cresc:1.5},
];
let curProj=0;

function swProj(i,btn){curProj=i;document.querySelectorAll('.proj-tab').forEach(b=>b.classList.remove('active'));btn.classList.add('active');renderPF();}

function renderComp(){renderPF();updateComp();}

function renderPF(){
  const p=projs[curProj];
  document.getElementById('proj-form').innerHTML=`<div class="card">
    <div class="card-hd"><span class="card-hd-dot"></span>${p.nome}</div>
    <div class="fr"><div class="field"><label>Nome</label><input type="text" value="${p.nome}" onchange="projs[${curProj}].nome=this.value;updateComp()"></div>
    <div class="field"><label>Investimento (R$)</label><input type="number" value="${p.invest}" onchange="projs[${curProj}].invest=+this.value;updateComp()"></div></div>
    <div class="fr3">
      <div class="field"><label>Receita Mensal (R$)</label><input type="number" value="${p.receita}" onchange="projs[${curProj}].receita=+this.value;updateComp()"></div>
      <div class="field"><label>CMV (%)</label><input type="number" value="${p.cmv}" onchange="projs[${curProj}].cmv=+this.value;updateComp()"></div>
      <div class="field"><label>Despesas Fixas (R$)</label><input type="number" value="${p.df}" onchange="projs[${curProj}].df=+this.value;updateComp()"></div>
    </div>
    <div class="fr3">
      <div class="field"><label>Horizonte (meses)</label><input type="number" value="${p.horizonte}" onchange="projs[${curProj}].horizonte=+this.value;updateComp()"></div>
      <div class="field"><label>TMA (%/ano)</label><input type="number" value="${p.tma}" onchange="projs[${curProj}].tma=+this.value;updateComp()"></div>
      <div class="field"><label>Crescimento (%/mês)</label><input type="number" value="${p.cresc}" step="0.1" onchange="projs[${curProj}].cresc=+this.value;updateComp()"></div>
    </div>
  </div>`;
}

function updateComp(){
  const res=projs.map(p=>{
    const par={...p,ir:0};
    const{cfs,tmaMes}=buildCFs(par);
    const V=vpl(cfs,tmaMes);
    const tM=tir(cfs); const tA=tM!==null?(Math.pow(1+tM,12)-1)*100:null;
    const pb=payback(cfs);
    const totalL=cfs.slice(1).reduce((a,b)=>a+b,0);
    const roi=p.invest>0?((totalL-p.invest)/p.invest)*100:null;
    return{nome:p.nome,V,tA,pb,roi};
  });

  const bV=Math.max(...res.map(r=>r.V||0));
  const bT=Math.max(...res.map(r=>r.tA||0));
  const bPB=Math.min(...res.map(r=>r.pb||999));
  const bR=Math.max(...res.map(r=>r.roi||0));

  const cell=(v,str,best,high=true)=>{
    const win=v!==null&&(high?v===best:v===best);
    return`<td class="num"><span style="${win?'color:var(--gold);font-weight:600':''}">${str}${win?' ◆':''}</span></td>`;
  };

  document.getElementById('comp-tbl').innerHTML=`<div style="overflow-x:auto"><table>
    <thead><tr><th>Indicador</th>${res.map(r=>`<th>${r.nome}</th>`).join('')}</tr></thead>
    <tbody>
    <tr><td>VPL</td>${res.map(r=>cell(r.V,fR(r.V,true),bV)).join('')}</tr>
    <tr><td>TIR / ano</td>${res.map(r=>cell(r.tA,r.tA!==null?fP(r.tA):'—',bT)).join('')}</tr>
    <tr><td>Payback (meses)</td>${res.map(r=>cell(r.pb,r.pb?r.pb.toFixed(1)+'m':'∞',bPB,false)).join('')}</tr>
    <tr><td>ROI Total</td>${res.map(r=>cell(r.roi,r.roi!==null?fP(r.roi):'—',bR)).join('')}</tr>
    </tbody></table></div>`;

  const vpls=res.map(r=>r.V||0), tirs=res.map(r=>r.tA||0), rois=res.map(r=>r.roi||0), pbs=res.map(r=>r.pb||999);
  const norm=(v,min,max)=>max>min?(v-min)/(max-min)*100:50;
  const minV=Math.min(...vpls),maxV=Math.max(...vpls);
  const minP=Math.min(...pbs),maxP=Math.max(...pbs);
  const cols=['rgba(220,220,220,0.7)','rgba(120,120,120,0.7)','rgba(70,70,70,0.8)'];

  if(chRDR) chRDR.destroy();
  chRDR=mkChart('ch-radar',{type:'radar',data:{
    labels:['VPL','TIR','ROI','Payback (inv.)'],
    datasets:res.map((r,i)=>({
      label:r.nome,
      data:[norm(r.V||0,minV,maxV)*100/100,Math.min(100,Math.max(0,(r.tA||0)/2)),Math.min(100,Math.max(0,(r.roi||0)/3)),norm(maxP-(r.pb||0),0,maxP-minP)*100/100],
      borderColor:cols[i],backgroundColor:cols[i].replace('0.7','0.1'),borderWidth:2,pointBackgroundColor:cols[i]
    }))
  },options:{responsive:true,maintainAspectRatio:false,
    plugins:{legend:{labels:{font:{family:'Arial',size:11},color:'#8a8680',boxWidth:10,padding:10}}},
    scales:{r:{ticks:{display:false},grid:{color:'rgba(255,255,255,0.06)'},pointLabels:{font:{family:'Arial',size:11},color:'#8a8680'},angleLines:{color:'rgba(255,255,255,0.06)'}}}
  }});
}

// ══════════════════════════════════════════
// WACC
// ══════════════════════════════════════════
function calcWACC(){
  const ke=g('w-ke'),kd=g('w-kd'),ir=g('w-ir'),we=g('w-we'),wd=g('w-wd');
  if(!ke||!kd||!we||!wd) return;
  const kdNet=kd*(1-ir/100);
  const wacc=(we/100)*ke+(wd/100)*kdNet;
  const wm=Math.pow(1+wacc/100,1/12)-1;
  document.getElementById('wacc-val').textContent=fP(wacc);
  document.getElementById('wacc-mes').textContent=fP(wm*100,3);
  document.getElementById('wacc-bd').innerHTML=[
    ['Ke (retorno sócios)',fP(ke)],['Kd bruto',fP(kd)],['Kd líq. IR',fP(kdNet)],['We',fP(we)],['Wd',fP(wd)],
  ].map(([l,v])=>`<div class="wacc-item"><span class="wacc-item-lbl">${l}</span><span class="wacc-item-val">${v}</span></div>`).join('')+
  `<div class="wacc-item" style="background:var(--surface3);border-color:var(--border2)"><span class="wacc-item-lbl" style="color:var(--text);font-weight:600">WACC Final</span><span class="wacc-item-val" style="color:var(--text);font-size:15px">${fP(wacc)}</span></div>`;

  const tma=g('p-tma');
  let txt=`O WACC calculado é <strong style="color:var(--text)">${fP(wacc)}/ano</strong> (${fP(wm*100,3)}/mês), considerando ${fP(we)} de capital próprio a ${fP(ke)} e ${fP(wd)} de dívida a ${fP(kdNet)} líquido de IR.`;
  if(tma>0) txt+=wacc<tma?` <br><br>⚠️ O WACC (${fP(wacc)}) é menor que a TMA configurada (${tma}%). Considere usar o WACC como taxa de desconto.`:` <br><br>✅ O WACC está em linha com a TMA configurada (${tma}%).`;
  document.getElementById('wacc-interp').innerHTML=txt;
}

// ══════════════════════════════════════════
// DEPRECIAÇÃO
// ══════════════════════════════════════════
let depRows=[];
function addDep(){
  const id=Date.now();
  depRows.push({id,desc:'',valor:0,vida:5,met:'linear'});
  renderDepRows();
}
function remDep(id){depRows=depRows.filter(r=>r.id!==id);renderDepRows();renderDep();}
function renderDepRows(){
  document.getElementById('dep-rows').innerHTML=depRows.map((r,i)=>`
    <div class="dep-row">
      <input class="dep-inp" placeholder="Descrição" value="${r.desc}" onchange="depRows[${i}].desc=this.value">
      <input class="dep-inp" type="number" placeholder="Valor" value="${r.valor||''}" onchange="depRows[${i}].valor=+this.value;renderDep()">
      <input class="dep-inp" type="number" placeholder="Anos" value="${r.vida||''}" onchange="depRows[${i}].vida=+this.value;renderDep()">
      <select class="dep-inp" onchange="depRows[${i}].met=this.value">
        <option value="linear">Linear</option><option value="acelerada">Acelerada</option>
      </select>
      <button class="cf-del" onclick="remDep(${r.id})">×</button>
    </div>`).join('');
}
function renderDep(){
  if(!depRows.length){document.getElementById('dep-summary').innerHTML='<div style="color:var(--text3);font-size:13px;text-align:center;padding:20px">Adicione ativos</div>';return;}
  const tot=depRows.reduce((a,r)=>a+r.valor,0);
  const dA=depRows.reduce((a,r)=>a+(r.vida>0?r.valor/r.vida:0),0);
  document.getElementById('dep-summary').innerHTML=[
    ['Total de Ativos',fR(tot,true),''],
    ['Depreciação Anual',fR(dA,true),''],
    ['Depreciação Mensal',fR(dA/12,true),'color:var(--amber)'],
  ].map(([l,v,s])=>`<div class="wacc-item"><span class="wacc-item-lbl">${l}</span><span class="wacc-item-val" style="${s}">${v}</span></div>`).join('');

  const rec=g('p-receita'),ir=g('p-ir'),cmv=g('p-cmv'),df=g('p-df'),dv=g('p-dv');
  if(rec&&ir){
    const ebitda=rec*(1-cmv/100-dv/100)-df;
    const ebit=ebitda-dA/12;
    const imp=Math.max(0,ebit*(ir/100));
    document.getElementById('tax-summary').innerHTML=[
      ['EBITDA Mensal',fR(ebitda,true),''],
      ['(−) Depreciação',fR(-dA/12,true),'color:var(--red)'],
      ['EBIT',fR(ebit,true),''],
      [`IR/CSLL (${ir}%)`,fR(-imp,true),'color:var(--red)'],
      ['Lucro Líquido',fR(ebit-imp,true),'color:var(--green)'],
    ].map(([l,v,s])=>`<div class="wacc-item"><span class="wacc-item-lbl">${l}</span><span class="wacc-item-val" style="${s}">${v}</span></div>`).join('');
  }
}

// ══════════════════════════════════════════
// FLUXO MANUAL
// ══════════════════════════════════════════
let cfMode='auto', cfRows=[];
function setFMode(m){
  cfMode=m;
  document.getElementById('fauto-msg').style.display=m==='auto'?'block':'none';
  document.getElementById('fmanual-area').style.display=m==='manual'?'block':'none';
  document.getElementById('btn-auto').className='btn '+(m==='auto'?'btn-gold':'btn-ghost');
  document.getElementById('btn-manual').className='btn '+(m==='manual'?'btn-gold':'btn-ghost');
}
function addCF(){
  const id=Date.now(),n=cfRows.length+1;
  cfRows.push({id,n,ent:0,sai:0});
  renderCF();
}
function renderCF(){
  document.getElementById('cf-rows').innerHTML=cfRows.map((r,i)=>`
    <div class="cf-row">
      <div class="cf-period">Mês ${i+1}</div>
      <input class="cf-inp" type="number" placeholder="0" value="${r.ent||''}" onchange="cfRows[${i}].ent=+this.value">
      <input class="cf-inp" type="number" placeholder="0" value="${r.sai||''}" onchange="cfRows[${i}].sai=+this.value">
      <input class="cf-inp" type="number" value="${r.ent&&r.sai?r.ent-r.sai:''}" readonly style="color:var(--text3)">
      <button class="cf-del" onclick="cfRows.splice(${i},1);renderCF()">×</button>
    </div>`).join('');
}
for(let i=0;i<6;i++) addCF();

// ══════════════════════════════════════════
// PDF
// ══════════════════════════════════════════
function pdfHeader(doc, nome, titulo, subtitulo=''){
  // Fundo header escuro
  doc.setFillColor(15,15,15); doc.rect(0,0,210,42,'F');
  // Faixa lateral branca para logo
  doc.setFillColor(255,255,255); doc.roundedRect(12,8,48,26,3,3,'F');
  // Texto "RITO ventures" em preto sobre branco
  doc.setFont('helvetica','bold'); doc.setFontSize(16); doc.setTextColor(10,10,10);
  doc.text('RITO',15,20);
  doc.setFontSize(7); doc.setFont('helvetica','normal'); doc.setTextColor(80,80,80);
  doc.text('ventures',15,26);
  doc.setFontSize(6.5); doc.setTextColor(60,60,60); doc.text('◆',33,20);
  // Título relatório
  doc.setFont('helvetica','bold'); doc.setFontSize(13); doc.setTextColor(230,230,230);
  doc.text(titulo,68,20);
  if(subtitulo){ doc.setFont('helvetica','normal'); doc.setFontSize(9); doc.setTextColor(140,140,140); doc.text(subtitulo,68,28);}
  // Info
  doc.setFont('helvetica','normal'); doc.setFontSize(8); doc.setTextColor(80,80,80);
  doc.text(`${nome}  ·  ${new Date().toLocaleDateString('pt-BR')}`,12,38);
  // Linha separadora
  doc.setDrawColor(40,40,40); doc.line(0,42,210,42);
}

function pdfHd(doc,t,y){ doc.setFont('helvetica','bold');doc.setFontSize(9);doc.setTextColor(180,180,180);doc.text(t.toUpperCase(),15,y);doc.setDrawColor(50,50,50);doc.line(15,y+2,195,y+2); return y+8; }
function pdfRow(doc,l,v,y,nc=[160,160,160],vc=[230,230,230]){
  doc.setFont('helvetica','normal');doc.setFontSize(10);doc.setTextColor(...nc);doc.text(String(l),15,y);
  doc.setFont('helvetica','bold');doc.setTextColor(...vc);doc.text(String(v),195,y,{align:'right'});
  return y+6.5;
}
function pdfRowColor(doc,l,v,y,pos){
  const vc=pos?[74,180,130]:[200,80,80];
  return pdfRow(doc,l,v,y,[160,160,160],vc);
}
function pdfCheck(doc,y){ if(y>270){doc.addPage();doc.setFillColor(15,15,15);doc.rect(0,0,210,297,'F');y=20;} return y;}

function exportPDF(){
  const{jsPDF}=window.jspdf;
  const nome=gs('p-nome')||'Projeto';
  const p=getParams();

  const doc=new jsPDF({orientation:'portrait',unit:'mm',format:'a4'});
  // Fundo escuro em todas as páginas é setado após addPage
  doc.setFillColor(15,15,15); doc.rect(0,0,210,297,'F');

  // ═══════ PÁGINA 1 — VISÃO DO PROJETO ═══════
  pdfHeader(doc, nome, 'Análise de Viabilidade', 'Visão Completa do Projeto');
  let y=52;

  // Premissas
  y=pdfHd(doc,'Premissas do Projeto',y);
  y=pdfRow(doc,'Nome do Projeto',nome,y);
  y=pdfRow(doc,'Investimento Inicial',fRp(g('p-invest')),y);
  y=pdfRow(doc,'Receita Mensal — Ano 1',fRp(g('p-receita')),y);
  y=pdfRow(doc,'CMV / CPV',fP(g('p-cmv')),y);
  y=pdfRow(doc,'TMA (%/ano)',fP(g('p-tma')),y);
  y=pdfRow(doc,'Horizonte',`${g('p-horizonte')} anos`,y);
  y=pdfRow(doc,'Regime Tributário',gs('p-regime')||'—',y);
  y+=4;

  if(p.invest&&p.receita){
    const{cfs,tmaMes}=buildCFs(p);
    const V=vpl(cfs,tmaMes);
    const tM=tir(cfs); const tA=tM!==null?(Math.pow(1+tM,12)-1)*100:null;
    const pb=payback(cfs); const pbD=tmaMes>0?paybackD(cfs,tmaMes):null;
    const totalL=cfs.slice(1).reduce((a,b)=>a+b,0);
    const roi=p.invest>0?((totalL-p.invest)/p.invest)*100:null;
    const moic=p.invest>0?totalL/p.invest:null;

    // Indicadores
    y=pdfCheck(doc,y);
    y=pdfHd(doc,'Indicadores Financeiros',y);
    y=pdfRowColor(doc,'VPL (Valor Presente Líquido)',fRp(V,true),y,V>0);
    y=pdfRowColor(doc,'TIR / ano',tA!==null?fP(tA):'—',y,tA&&tA>p.tma);
    y=pdfRow(doc,'Payback Simples',pb?`${pb.toFixed(2)} meses`:'Não recupera',y);
    y=pdfRow(doc,'Payback Descontado',pbD?`${pbD.toFixed(2)} meses`:'—',y);
    y=pdfRowColor(doc,'ROI Total (Horizonte)',roi!==null?fP(roi):'—',y,roi>0);
    y=pdfRowColor(doc,'MOIC',moic!==null?fM(moic):'—',y,moic&&moic>=1);
    y+=4;

    // DRE 5 anos
    y=pdfCheck(doc,y);
    y=pdfHd(doc,'DRE Projetada — 5 Anos',y);
    const dreRows=buildDREAnos(p);
    const anos=['Ano 1','Ano 2','Ano 3','Ano 4','Ano 5'];
    // Cabeçalho anos
    doc.setFont('helvetica','bold');doc.setFontSize(8);doc.setTextColor(120,120,120);
    const colW=34; const col0=50;
    anos.forEach((a,i)=>doc.text(a,col0+colW*i,y,{align:'right'})); y+=5;
    doc.setDrawColor(40,40,40); doc.line(15,y-1,195,y-1); y+=1;

    const dreRow=(lbl,vals,bold=false,clr=[200,200,200])=>{
      y=pdfCheck(doc,y);
      if(bold){doc.setFont('helvetica','bold');}else{doc.setFont('helvetica','normal');}
      doc.setFontSize(8.5); doc.setTextColor(...(bold?[230,230,230]:[150,150,150]));
      doc.text(lbl,15,y);
      doc.setFont('helvetica',bold?'bold':'normal');doc.setTextColor(...clr);
      vals.forEach((v,i)=>doc.text(String(v),col0+colW*i,y,{align:'right'}));
      y+=5.5;
    };
    dreRow('Receita Bruta',dreRows.map(r=>fRp(r.recBruta,true)));
    dreRow('(−) Deduções',dreRows.map(r=>'('+fRp(r.deducoes,true)+')'),false,[180,80,80]);
    dreRow('Receita Líquida',dreRows.map(r=>fRp(r.recLiq,true)),true);
    dreRow('(−) Custos',dreRows.map(r=>'('+fRp(r.totalCustos,true)+')'),false,[180,80,80]);
    dreRow('(−) Despesas Op.',dreRows.map(r=>'('+fRp(r.totalDesp,true)+')'),false,[180,80,80]);
    dreRow('EBITDA',dreRows.map(r=>fRp(r.ebitda,true)),true,dreRows.map(r=>r.ebitda>0?[74,180,130]:[200,80,80])[0]?[74,180,130]:[200,80,80]);
    dreRow('(−) Impostos',dreRows.map(r=>'('+fRp(r.imposto,true)+')'),false,[180,80,80]);
    dreRow('Lucro Líquido',dreRows.map(r=>fRp(r.liq,true)),true,dreRows.map(r=>r.liq>0)[0]?[74,180,130]:[200,80,80]);
    y+=4;

    // Veredicto
    y=pdfCheck(doc,y);
    y=pdfHd(doc,'Veredicto',y);
    const ok=V>0&&tA&&tA>p.tma, atw=V>0;
    const vt=ok?'PROJETO VIÁVEL':atw?'ATENÇÃO — REVISAR':'PROJETO INVIÁVEL';
    const vc=ok?[74,180,130]:atw?[220,160,60]:[200,80,80];
    doc.setFillColor(...vc.map(v=>Math.round(v*0.2)));
    doc.roundedRect(12,y-5,186,12,2,2,'F');
    doc.setFont('helvetica','bold');doc.setFontSize(11);doc.setTextColor(...vc);
    doc.text(vt,105,y+2,{align:'center'}); y+=14;
  }

  // Rodapé pág 1
  doc.setFont('helvetica','normal');doc.setFontSize(7);doc.setTextColor(60,60,60);
  doc.text('Rito Ventures — Análise de Viabilidade Financeira  |  Confidencial',105,290,{align:'center'});
  doc.text('1',195,290);

  // ═══════ PÁGINA 2 — VISÃO DO INVESTIDOR ═══════
  const part=g('inv-participacao');
  if(part>0&&p.invest&&p.receita){
    doc.addPage();
    doc.setFillColor(15,15,15); doc.rect(0,0,210,297,'F');

    const invNome=gs('inv-nome')||'Investidor';
    const invTipo=gs('inv-tipo')||'Sócio Investidor';
    pdfHeader(doc, nome, 'Relatório do Investidor', `${invNome} — Participação: ${fP(part,2)}`);
    y=52;

    const pct=part/100;
    const{cfs}=buildCFs(p);
    const tmaMes=p.tma>0?Math.pow(1+p.tma/100,1/12)-1:0;
    const cfsInv=cfs.map(v=>v*pct);
    const tirM=tir(cfsInv);
    const tirInv=tirM!==null?(Math.pow(1+tirM,12)-1)*100:null;
    const investInv=p.invest*pct;
    const retornoTotal=cfsInv.slice(1).reduce((a,c)=>a+c,0);
    const moicInv=investInv>0?retornoTotal/investInv:null;
    const V=vpl(cfs,tmaMes);
    const vplInv=V*pct;
    const dreRows=buildDREAnos(p);
    const lucroLiq5A=dreRows.reduce((a,r)=>a+r.liq,0)*pct;

    // Perfil do investidor
    y=pdfHd(doc,'Perfil do Investidor',y);
    y=pdfRow(doc,'Nome',invNome,y);
    y=pdfRow(doc,'Tipo de Participação',invTipo,y);
    y=pdfRow(doc,'Participação Societária',fP(part,2),y);
    y=pdfRow(doc,'Capital Aportado',fRp(investInv,true),y);
    y+=4;

    // Indicadores do investidor
    y=pdfCheck(doc,y);
    y=pdfHd(doc,'Indicadores do Investidor',y);
    y=pdfRowColor(doc,'TIR do Investidor / ano',tirInv!==null?fP(tirInv):'—',y,tirInv&&tirInv>p.tma);
    y=pdfRowColor(doc,'MOIC',moicInv!==null?fM(moicInv):'—',y,moicInv&&moicInv>=1);
    y=pdfRowColor(doc,'VPL Proporcional',fRp(vplInv,true),y,vplInv>0);
    y=pdfRowColor(doc,'Retorno Total (Caixa)',fRp(retornoTotal,true),y,retornoTotal>0);
    y=pdfRowColor(doc,'Lucro Líquido 5A',fRp(lucroLiq5A,true),y,lucroLiq5A>0);
    y+=4;

    // DRE proporcional
    y=pdfCheck(doc,y);
    y=pdfHd(doc,'DRE Proporcional — 5 Anos',y);
    const anos2=['Ano 1','Ano 2','Ano 3','Ano 4','Ano 5'];
    const colW2=34, col02=50;
    doc.setFont('helvetica','bold');doc.setFontSize(8);doc.setTextColor(120,120,120);
    anos2.forEach((a,i)=>doc.text(a,col02+colW2*i,y,{align:'right'})); y+=5;
    doc.setDrawColor(40,40,40); doc.line(15,y-1,195,y-1); y+=1;

    const dreRowI=(lbl,vals,bold=false,clr=[200,200,200])=>{
      y=pdfCheck(doc,y);
      doc.setFont('helvetica',bold?'bold':'normal');
      doc.setFontSize(8.5); doc.setTextColor(...(bold?[230,230,230]:[150,150,150]));
      doc.text(lbl,15,y);
      doc.setFont('helvetica',bold?'bold':'normal');doc.setTextColor(...clr);
      vals.forEach((v,i)=>doc.text(String(v),col02+colW2*i,y,{align:'right'}));
      y+=5.5;
    };
    dreRowI('Receita Bruta',dreRows.map(r=>fRp(r.recBruta*pct,true)));
    dreRowI('(−) Custos',dreRows.map(r=>'('+fRp(r.totalCustos*pct,true)+')'),false,[180,80,80]);
    dreRowI('(−) Despesas',dreRows.map(r=>'('+fRp(r.totalDesp*pct,true)+')'),false,[180,80,80]);
    dreRowI('EBITDA',dreRows.map(r=>fRp(r.ebitda*pct,true)),true,dreRows[0].ebitda*pct>0?[74,180,130]:[200,80,80]);
    dreRowI('(−) Impostos',dreRows.map(r=>'('+fRp(r.imposto*pct,true)+')'),false,[180,80,80]);
    dreRowI('Lucro Líquido',dreRows.map(r=>fRp(r.liq*pct,true)),true,dreRows.reduce((a,r)=>a+r.liq,0)*pct>0?[74,180,130]:[200,80,80]);
    y+=6;

    // Nota de rodapé
    y=pdfCheck(doc,y);
    doc.setFillColor(25,25,25); doc.roundedRect(12,y,186,18,2,2,'F');
    doc.setFont('helvetica','italic');doc.setFontSize(8);doc.setTextColor(100,100,100);
    doc.text('Este relatório apresenta os retornos proporcionais à participação societária do investidor.',17,y+7);
    doc.text('Os valores são projeções baseadas nas premissas definidas e não constituem garantia de resultado.',17,y+13);

    // Rodapé pág 2
    doc.setFont('helvetica','normal');doc.setFontSize(7);doc.setTextColor(60,60,60);
    doc.text('Rito Ventures — Relatório do Investidor  |  Confidencial',105,290,{align:'center'});
    doc.text('2',195,290);
  }

  doc.save(`Rito_${nome.replace(/\s/g,'_')}_Analise.pdf`);
}

function exportPDFInvestidor(){
  const{jsPDF}=window.jspdf;
  const nome=gs('p-nome')||'Projeto';
  const p=getParams();
  const part=g('inv-participacao');
  if(!part||!p.invest||!p.receita){alert('Preencha Premissas e a participação do investidor.');return;}

  const doc=new jsPDF({orientation:'portrait',unit:'mm',format:'a4'});
  doc.setFillColor(15,15,15); doc.rect(0,0,210,297,'F');

  const invNome=gs('inv-nome')||'Investidor';
  const invTipo=gs('inv-tipo')||'Sócio Investidor';
  pdfHeader(doc, nome, 'Relatório do Investidor', `${invNome} — Participação: ${fP(part,2)}`);
  let y=52;

  const pct=part/100;
  const{cfs}=buildCFs(p);
  const tmaMes=p.tma>0?Math.pow(1+p.tma/100,1/12)-1:0;
  const cfsInv=cfs.map(v=>v*pct);
  const tirM=tir(cfsInv);
  const tirInv=tirM!==null?(Math.pow(1+tirM,12)-1)*100:null;
  const investInv=p.invest*pct;
  const retornoTotal=cfsInv.slice(1).reduce((a,c)=>a+c,0);
  const moicInv=investInv>0?retornoTotal/investInv:null;
  const V=vpl(cfs,tmaMes);
  const vplInv=V*pct;
  const dreRows=buildDREAnos(p);
  const lucroLiq5A=dreRows.reduce((a,r)=>a+r.liq,0)*pct;

  y=pdfHd(doc,'Perfil do Investidor',y);
  y=pdfRow(doc,'Nome',invNome,y);
  y=pdfRow(doc,'Tipo',invTipo,y);
  y=pdfRow(doc,'Participação',fP(part,2),y);
  y=pdfRow(doc,'Capital Aportado',fRp(investInv,true),y);
  y+=4;
  y=pdfHd(doc,'Indicadores do Investidor',y);
  y=pdfRowColor(doc,'TIR do Investidor / ano',tirInv!==null?fP(tirInv):'—',y,tirInv&&tirInv>p.tma);
  y=pdfRowColor(doc,'MOIC',moicInv!==null?fM(moicInv):'—',y,moicInv&&moicInv>=1);
  y=pdfRowColor(doc,'VPL Proporcional',fRp(vplInv,true),y,vplInv>0);
  y=pdfRowColor(doc,'Retorno Total',fRp(retornoTotal,true),y,retornoTotal>0);
  y=pdfRowColor(doc,'Lucro Líquido 5A',fRp(lucroLiq5A,true),y,lucroLiq5A>0);
  y+=4;
  y=pdfHd(doc,'DRE Proporcional — 5 Anos',y);
  const colW=34,col0=50;
  doc.setFont('helvetica','bold');doc.setFontSize(8);doc.setTextColor(120,120,120);
  ['Ano 1','Ano 2','Ano 3','Ano 4','Ano 5'].forEach((a,i)=>doc.text(a,col0+colW*i,y,{align:'right'})); y+=5;
  doc.setDrawColor(40,40,40); doc.line(15,y-1,195,y-1); y+=1;
  const dR=(lbl,vals,bold,clr=[200,200,200])=>{
    doc.setFont('helvetica',bold?'bold':'normal');doc.setFontSize(8.5);
    doc.setTextColor(...(bold?[230,230,230]:[150,150,150]));doc.text(lbl,15,y);
    doc.setTextColor(...clr);vals.forEach((v,i)=>doc.text(String(v),col0+colW*i,y,{align:'right'}));y+=5.5;
  };
  dR('Receita Bruta',dreRows.map(r=>fRp(r.recBruta*pct,true)));
  dR('(−) Custos',dreRows.map(r=>'('+fRp(r.totalCustos*pct,true)+')'),false,[180,80,80]);
  dR('(−) Despesas',dreRows.map(r=>'('+fRp(r.totalDesp*pct,true)+')'),false,[180,80,80]);
  dR('EBITDA',dreRows.map(r=>fRp(r.ebitda*pct,true)),true,dreRows[0].ebitda*pct>0?[74,180,130]:[200,80,80]);
  dR('(−) Impostos',dreRows.map(r=>'('+fRp(r.imposto*pct,true)+')'),false,[180,80,80]);
  dR('Lucro Líquido',dreRows.map(r=>fRp(r.liq*pct,true)),true,lucroLiq5A>0?[74,180,130]:[200,80,80]);

  doc.setFont('helvetica','normal');doc.setFontSize(7);doc.setTextColor(60,60,60);
  doc.text('Rito Ventures — Relatório do Investidor  |  Confidencial',105,290,{align:'center'});
  doc.save(`Rito_${nome.replace(/\s/g,'_')}_Investidor.pdf`);
}


function resetAll(){
  document.querySelectorAll('input[type=number],input[type=text]').forEach(i=>{if(i.id)i.value='';});
  setV('','Aguardando dados');
}

// ══════════════════════════════════════════
// SPE — MULTI-PROJETO
// ══════════════════════════════════════════
let speList = [
  {id:1, nome:'SPE 1', invest:500000, receita:80000, cmv:35, df:15000, g2:15,g3:12,g4:10,g5:8, tma:12, horizonte:60, deduc:6, simples:6, regime:'simples', despAdm:5000, despPess:8000, despCom:3000},
  {id:2, nome:'SPE 2', invest:300000, receita:50000, cmv:30, df:10000, g2:20,g3:15,g4:12,g5:10, tma:12, horizonte:60, deduc:6, simples:6, regime:'simples', despAdm:3000, despPess:5000, despCom:2000},
];
let curSPE = 0;
let chSPEBar = null, chSPEFC = null;
let speIdCtr = 3;
const SPE_PAL = ['#d4d4d4','#888','#555','#333','#aaa','#c8c8c8'];

function getSPEParams(spe){
  const gS = id => { const el=document.getElementById(`s${spe.id}-${id}`); return el?parseFloat(el.value)||0:spe[id]||0; };
  const gsS = id => { const el=document.getElementById(`s${spe.id}-${id}`); return el?el.value:spe[id]||'simples'; };
  const p = {
    invest:gS('invest'), receita:gS('receita'), cmv:gS('cmv'), df:gS('df'),
    dv:0, g2:gS('g2'), g3:gS('g3'), g4:gS('g4'), g5:gS('g5'),
    tma:gS('tma'), horizonte:gS('horizonte')||60, deduc:gS('deduc')||6,
    simples:gS('simples')||6, regime:gsS('regime'), presIRPJ:8, presCSLL:12,
    totalCustosPct:gS('cmv'),
    despAdmMes:gS('despAdm'), despPessMes:gS('despPess'), despComMes:gS('despCom'),
  };
  return p;
}

function addSPE(){
  const id=speIdCtr++;
  speList.push({id, nome:`SPE ${id}`, invest:0, receita:0, cmv:35, df:0, g2:10,g3:8,g4:8,g5:5, tma:12, horizonte:60, deduc:6, simples:6, regime:'simples', despAdm:0, despPess:0, despCom:0});
  curSPE=speList.length-1;
  renderSPETabs(); renderSPEForm();
}

function removeSPE(){
  if(speList.length<=1){alert('Mínimo de 1 SPE');return;}
  speList.splice(curSPE,1);
  curSPE=Math.min(curSPE,speList.length-1);
  renderSPETabs(); renderSPEForm();
}

function switchSPE(i){ curSPE=i; renderSPETabs(); renderSPEForm(); }

function renderSPETabs(){
  document.getElementById('spe-tabs').innerHTML=speList.map((s,i)=>`
    <button onclick="switchSPE(${i})" style="padding:7px 16px;border-radius:6px;
      border:1px solid ${i===curSPE?'rgba(255,255,255,0.2)':'var(--border)'};
      background:${i===curSPE?'var(--surface3)':'transparent'};
      color:${i===curSPE?'#fff':'var(--text2)'};font-size:12px;font-family:Arial;cursor:pointer;white-space:nowrap;transition:all 0.15s">
      ${s.nome}</button>`).join('');
  const rb=document.getElementById('btn-rem-spe');
  if(rb) rb.style.display=speList.length>1?'flex':'none';
}

function renderSPEForm(){
  const spe=speList[curSPE];
  const fi=field=>`s${spe.id}-${field}`;
  const inp=(field,lbl,ph,step='')=>`<div class="field"><label>${lbl}</label>
    <input type="number" id="${fi(field)}" value="${spe[field]||''}" placeholder="${ph}" ${step?`step="${step}"`:''}
    oninput="speList[${curSPE}]['${field}']=+this.value||0;renderSPEConsolidado()"></div>`;

  document.getElementById('spe-form').innerHTML=`<div class="card">
    <div class="card-hd"><span class="card-hd-dot"></span>
      <input type="text" id="${fi('nome')}" value="${spe.nome}" style="background:transparent;border:none;outline:none;color:#fff;font-family:Arial;font-size:13px;font-weight:600;min-width:120px"
        oninput="speList[${curSPE}].nome=this.value;renderSPETabs();renderSPEConsolidado()">
    </div>
    <div class="g2" style="gap:20px">
      <div>
        <div class="group-lbl">Capital & Receita</div>
        <div class="fr">${inp('invest','Investimento Inicial (R$)','500000')}${inp('receita','Receita Mensal Ano 1 (R$)','80000')}</div>
        <div class="group-lbl">Crescimento Anual (%)</div>
        <div class="fr">${inp('g2','Ano 2','15','0.1')}${inp('g3','Ano 3','12','0.1')}${inp('g4','Ano 4','10','0.1')}${inp('g5','Ano 5','8','0.1')}</div>
        <div class="group-lbl">Parâmetros</div>
        <div class="fr">${inp('tma','TMA (%/ano)','12')}${inp('horizonte','Horizonte (meses)','60')}</div>
        <div class="fr">${inp('deduc','Deduções (%)','6')}${inp('simples','Alíq. Tributação (%)','6')}</div>
      </div>
      <div>
        <div class="group-lbl">Custos (% Rec. Líquida)</div>
        <div class="fr">${inp('cmv','CMV / CPV (%)','35')}${inp('df','Despesas Fixas (R$/mês)','15000')}</div>
        <div class="group-lbl">Despesas Operacionais (R$/mês)</div>
        ${inp('despAdm','Administrativas','5000')}
        ${inp('despPess','Com Pessoas','8000')}
        ${inp('despCom','Comerciais','3000')}
      </div>
    </div>
  </div>`;
  renderSPEConsolidado();
}

function renderSPEConsolidado(){
  const kpiEl=document.getElementById('spe-kpis');
  if(!kpiEl) return;

  const results=speList.map(spe=>{
    const p=getSPEParams(spe);
    if(!p.invest&&!p.receita) return {spe,p,V:0,tA:null,pb:null,ebitda1:0,liq1:0,recLiq1:0,cfs:[0]};
    const{cfs,tmaMes}=buildCFs(p);
    const V=vpl(cfs,tmaMes);
    const tM=tir(cfs); const tA=tM!==null?(Math.pow(1+tM,12)-1)*100:null;
    const pb=payback(cfs);
    const recBruta=p.receita, dedM=recBruta*(p.deduc/100), recLiq1=recBruta-dedM;
    const custos1=recLiq1*(p.totalCustosPct/100);
    const desp1=p.df+p.despAdmMes+p.despPessMes+p.despComMes;
    const ebitda1=recLiq1-custos1-desp1;
    const imp1=computeTax(recLiq1*12,ebitda1*12,p)/12;
    const liq1=ebitda1-imp1;
    return{spe,p,V,tA,pb,ebitda1,liq1,recLiq1,cfs};
  });

  const sumV=results.reduce((a,r)=>a+(r.V||0),0);
  const sumInv=results.reduce((a,r)=>a+(r.p.invest||0),0);
  const sumRL=results.reduce((a,r)=>a+(r.recLiq1||0),0);
  const sumEB=results.reduce((a,r)=>a+(r.ebitda1||0),0);
  const sumLL=results.reduce((a,r)=>a+(r.liq1||0),0);

  const mkKPI=(lbl,val)=>`<div style="background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:14px 16px">
    <div style="font-size:9px;letter-spacing:0.12em;text-transform:uppercase;color:var(--text3);margin-bottom:8px">${lbl}</div>
    <div style="font-family:Arial;font-size:20px;font-weight:700;color:#fff;line-height:1">${val}</div>
  </div>`;
  kpiEl.innerHTML=mkKPI('Invest. Total',fR(sumInv,true))+mkKPI('VPL Consolidado',fR(sumV,true))+mkKPI('Rec. Líq./Mês',fR(sumRL,true))+mkKPI('EBITDA/Mês',fR(sumEB,true))+mkKPI('Lucro Líq./Mês',fR(sumLL,true));

  const dreItems=[['Rec. Líquida',sumRL],['(−) Custos',-results.reduce((a,r)=>a+r.recLiq1*(r.p.totalCustosPct/100),0)],['(−) Despesas',-results.reduce((a,r)=>a+r.p.df+r.p.despAdmMes+r.p.despPessMes+r.p.despComMes,0)],['EBITDA',sumEB],['(−) Impostos',-results.reduce((a,r)=>a+r.ebitda1-r.liq1,0)],['Lucro Líquido',sumLL]];
  const dreEl=document.getElementById('spe-dre-strip');
  if(dreEl) dreEl.innerHTML=dreItems.map(([lbl,val])=>`<div style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:10px 12px;text-align:center">
    <div style="font-size:9px;color:var(--text3);font-family:Arial;margin-bottom:5px;text-transform:uppercase;letter-spacing:0.08em">${lbl}</div>
    <div style="font-family:Arial;font-size:13px;font-weight:700;color:${val>=0?'#fff':'var(--red)'}">${fR(Math.abs(val),true)}</div>
  </div>`).join('');

  const cntEl=document.getElementById('spe-count');
  if(cntEl) cntEl.textContent=`${speList.length} SPE${speList.length>1?'s':''} ativas`;

  // Per-SPE table
  const tblEl=document.getElementById('spe-tbl');
  if(tblEl) tblEl.innerHTML=`<div style="overflow-x:auto"><table>
    <thead><tr><th>SPE</th><th class="num">Invest.</th><th class="num">VPL</th><th class="num">TIR/ano</th><th class="num">Payback</th><th class="num">EBITDA/mês</th><th class="num">Lucro Líq./mês</th></tr></thead>
    <tbody>
    ${results.map((r,i)=>`<tr>
      <td style="font-weight:600;color:#fff;display:flex;align-items:center;gap:6px">
        <span style="width:8px;height:8px;border-radius:2px;background:${SPE_PAL[i%SPE_PAL.length]};display:inline-block;flex-shrink:0"></span>${r.spe.nome}</td>
      <td class="num">${fR(r.p.invest,true)}</td>
      <td class="num" style="color:${(r.V||0)>=0?'var(--green)':'var(--red)'};font-weight:600">${fR(r.V||0,true)}</td>
      <td class="num">${r.tA!==null?fP(r.tA):'—'}</td>
      <td class="num">${r.pb?r.pb.toFixed(1)+' m':'—'}</td>
      <td class="num">${fR(r.ebitda1,true)}</td>
      <td class="num" style="color:${r.liq1>=0?'var(--green)':'var(--red)'}">${fR(r.liq1,true)}</td>
    </tr>`).join('')}
    <tr style="border-top:1px solid var(--border2)">
      <td style="color:var(--text2);font-size:11px;letter-spacing:0.08em;text-transform:uppercase">Consolidado</td>
      <td class="num" style="font-weight:700">${fR(sumInv,true)}</td>
      <td class="num" style="color:${sumV>=0?'var(--green)':'var(--red)'};font-weight:700">${fR(sumV,true)}</td>
      <td class="num">—</td><td class="num">—</td>
      <td class="num" style="font-weight:700">${fR(sumEB,true)}</td>
      <td class="num" style="color:${sumLL>=0?'var(--green)':'var(--red)'};font-weight:700">${fR(sumLL,true)}</td>
    </tr>
    </tbody></table></div>`;

  // Bar chart
  const bEl=document.getElementById('ch-spe-bar');
  if(bEl){if(chSPEBar)chSPEBar.destroy();
    chSPEBar=new Chart(bEl.getContext('2d'),{type:'bar',data:{
      labels:results.map(r=>r.spe.nome),
      datasets:[{label:'VPL',data:results.map(r=>r.V||0),backgroundColor:results.map((_,i)=>SPE_PAL[i%SPE_PAL.length]+'cc'),borderRadius:6,borderSkipped:false}]
    },options:{...COPTS,plugins:{...COPTS.plugins,legend:{display:false}}}});}

  // FC line
  const hz=Math.max(...results.map(r=>r.p.horizonte||60));
  const fcEl=document.getElementById('ch-spe-fc');
  if(fcEl){if(chSPEFC)chSPEFC.destroy();
    chSPEFC=new Chart(fcEl.getContext('2d'),{type:'line',data:{
      labels:['Inv.',...Array.from({length:hz},(_,i)=>`M${i+1}`)],
      datasets:results.map((r,i)=>{
        const acc=r.cfs.reduce((arr,cf)=>{arr.push((arr[arr.length-1]||0)+cf);return arr;},[]);
        return{label:r.spe.nome,data:acc,borderColor:SPE_PAL[i%SPE_PAL.length],borderWidth:2,pointRadius:0,fill:false,tension:0.3};
      })
    },options:COPTS});}
}

function initSPE(){ renderSPETabs(); renderSPEForm(); }

// ══════════════════════════════════════════
// LIVE TOTALS
// ══════════════════════════════════════════
function updateCostTotals(){
  const totalCustosPct=(g('p-cmv')||0)+(g('c-pessoas-sal')||0)+(g('c-pessoas-ben')||0)+(g('c-manut-prev')||0)+(g('c-manut-cor')||0);
  const elC=document.getElementById('total-custos');
  if(elC){
    elC.textContent=totalCustosPct.toFixed(1).replace('.',',')+'%';
    elC.style.color=totalCustosPct>80?'var(--red)':totalCustosPct>60?'var(--amber)':'var(--green)';
  }
  const totalDespMes=(g('d-adm-aluguel')||0)+(g('d-adm-contabil')||0)+(g('d-adm-ti')||0)+(g('d-adm-outras')||0)+
                     (g('d-pess-sal')||0)+(g('d-pess-ben')||0)+(g('d-pess-rh')||0)+(g('d-pess-out')||0)+
                     (g('d-com-mkt')||0)+(g('d-com-com')||0)+(g('d-com-ev')||0)+(g('d-com-out')||0);
  const elD=document.getElementById('total-despesas');
  if(elD) elD.textContent='R$ '+totalDespMes.toLocaleString('pt-BR',{minimumFractionDigits:0,maximumFractionDigits:0});

  // % Despesas Comerciais sobre Receita Líquida Ano 1
  const rec=g('p-receita');
  const deduc=g('p-deduc');
  if(rec>0){
    const recLiqMes=rec*(1-deduc/100);
    const ss=(v,id)=>{const el=document.getElementById(id);if(el)el.textContent=recLiqMes>0?fP(v/recLiqMes*100,1):'—';};
    ss(g('d-com-mkt'),'pct-mkt');ss(g('d-com-com'),'pct-com');
    ss(g('d-com-ev'),'pct-ev');ss(g('d-com-out'),'pct-out');
    const totalCom=(g('d-com-mkt')||0)+(g('d-com-com')||0)+(g('d-com-ev')||0)+(g('d-com-out')||0);
    const elP=document.getElementById('total-desp-com-pct');
    if(elP) elP.textContent=recLiqMes>0?fP(totalCom/recLiqMes*100,1):'—';
  }
}

// ══════════════════════════════════════════
// INVESTIDOR
// ══════════════════════════════════════════
function renderInvestidor(){
  const p=getParams();
  const part=g('inv-participacao');
  const nome=gs('inv-nome')||'Investidor';
  const tipo=gs('inv-tipo')||'Sócio Investidor';

  const emptyMsg=(msg)=>{
    document.getElementById('inv-kpis').innerHTML='';
    document.getElementById('inv-content').innerHTML=`<div style="color:var(--text3);text-align:center;padding:60px 20px;font-size:13px;background:var(--surface);border-radius:12px;border:1px solid var(--border)">${msg}</div>`;
  };
  if(!p.receita||!p.invest) return emptyMsg('Configure as Premissas Gerais para calcular os retornos do investidor');
  if(!part) return emptyMsg('Informe a participação societária acima');

  const pct=part/100;
  const {cfs}=buildCFs(p);
  const tmaMes=p.tma>0?Math.pow(1+p.tma/100,1/12)-1:0;

  // Calcular TIR do investidor: fluxo proporcional
  const cfsInv=cfs.map(v=>v*pct);
  const tirM=tir(cfsInv);
  const tirInv_anual=tirM!==null?(Math.pow(1+tirM,12)-1)*100:null;

  // MOIC = soma de retornos / capital investido
  const investInv=p.invest*pct;
  const retornoTotal=cfsInv.slice(1).reduce((a,c)=>a+c,0);
  const moicInv=investInv>0?retornoTotal/investInv:null;

  // VPL proporcional
  const V=vpl(cfs,tmaMes);
  const vplInv=V*pct;

  // DRE proporcional
  const dreRows=buildDREAnos(p);
  const lucroLiq5A=dreRows.reduce((a,r)=>a+r.liq,0)*pct;

  // ROI
  const roiInv=investInv>0?(retornoTotal-investInv)/investInv*100:null;

  // ── KPIs principais ──
  const kpiHTML=(lbl,val,tag,color='#ffffff')=>`
    <div class="kpi" style="background:var(--surface2)">
      <div class="kpi-label">${lbl}</div>
      <div class="kpi-val" style="color:${color};font-size:28px">${val}</div>
      <div class="kpi-tag">${tag}</div>
    </div>`;

  const C_POS='var(--green)',C_NEG='#c0504a',C_WHT='#ffffff';
  document.getElementById('inv-kpis').innerHTML=
    kpiHTML('Aporte do Investidor', fR(investInv,true), `${fP(part,0)} do projeto`, C_WHT)+
    kpiHTML('TIR do Investidor', tirInv_anual!==null?fP(tirInv_anual):'—',
      tirInv_anual&&tirInv_anual>p.tma?'Acima da TMA':'Abaixo da TMA',
      tirInv_anual&&tirInv_anual>p.tma?C_POS:C_NEG)+
    kpiHTML('MOIC', moicInv!==null?fM(moicInv):'—',
      moicInv>=2?'Retorno excelente':moicInv>=1?'Retorno positivo':'Abaixo do aporte',
      moicInv&&moicInv>=1?C_POS:C_NEG)+
    kpiHTML('Lucro Líquido 5A', fR(lucroLiq5A,true), 'Proporcional à participação',
      lucroLiq5A>0?C_POS:C_NEG);

  // ── Conteúdo detalhado ──
  document.getElementById('inv-content').innerHTML=`
  <div class="g2" style="gap:14px;margin-bottom:14px">
    <div class="card">
      <div class="card-hd"><span class="card-hd-dot"></span>DRE Proporcional — 5 Anos (${fP(part,0)} do projeto)</div>
      <div style="overflow-x:auto"><table>
        <thead><tr><th>Conta</th>${dreRows.map(r=>`<th class="num">Ano ${r.ano}</th>`).join('')}</tr></thead>
        <tbody>
          <tr><td>Receita Bruta</td>${dreRows.map(r=>`<td class="num">${fR(r.recBruta*pct,true)}</td>`).join('')}</tr>
          <tr><td style="color:var(--text3)">(−) Deduções</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.deducoes*pct)})</td>`).join('')}</tr>
          <tr><td>Receita Líquida</td>${dreRows.map(r=>`<td class="num;font-weight:500">${fR(r.recLiq*pct,true)}</td>`).join('')}</tr>
          <tr><td style="color:var(--text3)">(−) Custos</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.totalCustos*pct,true)})</td>`).join('')}</tr>
          <tr><td style="color:var(--text3)">(−) Despesas Op.</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.totalDesp*pct,true)})</td>`).join('')}</tr>
          <tr style="border-top:1px solid var(--border2)"><td style="font-weight:600">EBITDA</td>${dreRows.map(r=>`<td class="num" style="font-weight:600;color:${r.ebitda*pct>0?'var(--green)':'#c0504a'}">${fR(r.ebitda*pct,true)}</td>`).join('')}</tr>
          <tr><td style="color:var(--text3)">(−) Impostos</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.imposto*pct,true)})</td>`).join('')}</tr>
          <tr style="background:var(--surface2)"><td style="font-weight:700">Lucro Líquido</td>${dreRows.map(r=>`<td class="num" style="font-weight:700;color:${r.liq*pct>0?'var(--green)':'#c0504a'}">${fR(r.liq*pct,true)}</td>`).join('')}</tr>
        </tbody>
      </table></div>
    </div>
    <div style="display:flex;flex-direction:column;gap:14px">
      <div class="card">
        <div class="card-hd"><span class="card-hd-dot"></span>Distribuição do Lucro Líquido 5A</div>
        <div class="chart-wrap sm"><canvas id="ch-inv-donut"></canvas></div>
      </div>
      <div class="card" style="flex:1">
        <div class="card-hd"><span class="card-hd-dot"></span>Resumo do Investidor</div>
        <div style="display:grid;gap:8px;font-size:12px">
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="color:var(--text2)">Investidor</span><strong>${nome}</strong></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="color:var(--text2)">Tipo</span><span>${tipo}</span></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="color:var(--text2)">Participação</span><strong>${fP(part,2)}</strong></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="color:var(--text2)">Aporte</span><strong>${fR(investInv,true)}</strong></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="color:var(--text2)">TIR/ano</span><strong style="color:${tirInv_anual&&tirInv_anual>p.tma?'var(--green)':'#c0504a'}">${tirInv_anual!==null?fP(tirInv_anual):'—'}</strong></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="color:var(--text2)">MOIC</span><strong style="color:${moicInv&&moicInv>=1?'var(--green)':'#c0504a'}">${moicInv!==null?fM(moicInv):'—'}</strong></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0"><span style="color:var(--text2)">Lucro 5A</span><strong style="color:${lucroLiq5A>0?'var(--green)':'#c0504a'}">${fR(lucroLiq5A,true)}</strong></div>
        </div>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="card-hd"><span class="card-hd-dot"></span>Fluxo de Caixa Acumulado — Investidor</div>
    <div class="chart-wrap lg"><canvas id="ch-inv-fc"></canvas></div>
  </div>`;

  // Donut
  const liqTotal=dreRows.reduce((a,r)=>a+r.liq,0);
  const liqInv=Math.max(0,liqTotal*pct);
  const liqDem=Math.max(0,liqTotal*(1-pct));
  const dn=document.getElementById('ch-inv-donut');
  if(dn){
    if(dn._ci) dn._ci.destroy();
    dn._ci=new Chart(dn.getContext('2d'),{type:'doughnut',data:{
      labels:[`${nome} (${fP(part,0)})`,`Demais (${fP(100-part,0)})`],
      datasets:[{data:[liqInv,liqDem],backgroundColor:['rgba(200,200,200,0.8)','rgba(50,50,50,0.9)'],borderColor:['#1a1a1a'],borderWidth:2,hoverOffset:4}]
    },options:{responsive:true,maintainAspectRatio:false,cutout:'65%',
      plugins:{legend:{labels:{font:{family:'Arial',size:11},color:'#999',boxWidth:10,padding:12}},
        tooltip:{backgroundColor:'#161616',borderColor:'rgba(255,255,255,0.08)',borderWidth:1,callbacks:{label:c=>` ${c.label}: ${fR(c.raw,true)}`}}}}});
  }

  // FC line chart
  let acc=0;
  const accInv=cfsInv.map(v=>{acc+=v;return acc;});
  const fcEl=document.getElementById('ch-inv-fc');
  if(fcEl){
    if(fcEl._ci) fcEl._ci.destroy();
    const labels=['Início',...Array.from({length:cfsInv.length-1},(_,i)=>`M${i+1}`)];
    fcEl._ci=new Chart(fcEl.getContext('2d'),{type:'line',data:{
      labels,datasets:[
        {label:'FC Acumulado',data:accInv,borderColor:'#c8c8c8',borderWidth:2,pointRadius:0,fill:true,
         backgroundColor:ctx=>{const g=ctx.chart.ctx.createLinearGradient(0,0,0,280);g.addColorStop(0,'rgba(200,200,200,0.12)');g.addColorStop(1,'rgba(200,200,200,0)');return g;},tension:0.35},
        {label:'Zero',data:Array(labels.length).fill(0),borderColor:'rgba(255,255,255,0.1)',borderDash:[4,4],borderWidth:1,pointRadius:0,fill:false}
      ]
    },options:COPTS});
  }
}
// ══════════════════════════════════════════
// NAVIGATION  (updated)
// ══════════════════════════════════════════
function goTo(id,btn){
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  const sec=document.getElementById('sec-'+id);
  if(!sec) return;
  sec.classList.add('active');
  if(btn) btn.classList.add('active');
  const T={
    premissas:'Premissas Gerais',
    receita:'Projeção de Receita',
    impostos:'Impostos & Tributação',
    custos:'Custos & Despesas',
    fluxo:'Fluxo de Caixa',
    depreciacao:'Depreciação & Impostos',
    wacc:'Custo de Capital — WACC',
    dashboard:'Dashboard',
    dre:'DRE — 5 Anos',
    sensibilidade:'Análise de Sensibilidade',
    comparativo:'Comparativo de Projetos',
    spe:'Projetos & Consolidado — SPE',
    valuation:'Valuation',
    investidor:'Painel do Investidor'
  };
  document.getElementById('ttitle').textContent=T[id]||id;
  if(id==='dashboard')    renderDash();
  if(id==='dre')          { renderDRE(); buildDREHistorico(); }
  if(id==='sensibilidade') buildSens();
  if(id==='comparativo')  renderComp();
  if(id==='depreciacao')  renderDep();
  if(id==='spe')          initSPE();
  if(id==='investidor')   renderInvestidor();
  if(id==='receita')      calcReceita();
  if(id==='custos')       calcCustos();
  if(id==='valuation')    { buildValTables(); calcDebt(); }
  // fechar menu mobile
  closeMobileMenu();
}

function toggleMenu(){
  const sb = document.querySelector('.sidebar');
  sb.classList.toggle('open');
  const isOpen = sb.classList.contains('open');
  const ov = document.getElementById('overlay');
  if(ov){
    ov.style.display  = isOpen ? 'block' : 'none';
    ov.style.opacity  = isOpen ? '1'     : '0';
    ov.style.pointerEvents = isOpen ? 'all' : 'none';
  }
  // prevent body scroll when menu open on mobile
  document.body.style.overflow = isOpen ? 'hidden' : '';
}
function closeMobileMenu(){
  const sb = document.querySelector('.sidebar');
  sb.classList.remove('open');
  const ov = document.getElementById('overlay');
  if(ov){ ov.style.display='none'; ov.style.opacity='0'; ov.style.pointerEvents='none'; }
  document.body.style.overflow = '';
}

// ══════════════════════════════════════════
// REGIME TRIBUTÁRIO
// ══════════════════════════════════════════
function onRegimeChange(){
  const r = document.getElementById('p-regime')?.value || 'simples';
  document.getElementById('regime-simples-area').style.display   = r==='simples'   ?'':'none';
  document.getElementById('regime-presumido-area').style.display = r==='presumido' ?'':'none';
  document.getElementById('regime-real-area').style.display      = r==='real'      ?'':'none';
  calcAll();
}


// ══════════════════════════════════════════
// PROJEÇÃO DE RECEITA — 4 SPEs
// ══════════════════════════════════════════
let chRecProj = null;

// calcReceita moved below


// ══════════════════════════════════════════
// IMPOSTOS — seleção e sincronização
// ══════════════════════════════════════════
function selectRegime(r){
  // Atualizar visual dos cards
  ['simples','presumido','real'].forEach(x=>{
    const el = document.getElementById('ropt-'+x);
    if(el) el.classList.toggle('active', x===r);
  });
  // Mostrar/esconder blocos
  const areas = {simples:'imp-simples-area', presumido:'imp-presumido-area', real:'imp-real-area'};
  Object.entries(areas).forEach(([k,id])=>{
    const el = document.getElementById(id);
    if(el) el.style.display = k===r ? '' : 'none';
  });
  // Sincronizar com p-regime nas Premissas
  const prReg = document.getElementById('p-regime');
  if(prReg){ prReg.value = r; onRegimeChange(); }
  syncImpostos();
}

function syncImpostos(){
  const regime = document.getElementById('p-regime')?.value || 'simples';

  if(regime==='simples'){
    const aliq = parseFloat(document.getElementById('imp-simples')?.value)||0;
    const pis  = parseFloat(document.getElementById('imp-pis')?.value)||0;
    const cof  = parseFloat(document.getElementById('imp-cofins')?.value)||0;
    const iss  = parseFloat(document.getElementById('imp-iss')?.value)||0;
    const icms = parseFloat(document.getElementById('imp-icms')?.value)||0;
    const total = pis+cof+iss+icms;
    const el = document.getElementById('imp-contrib-total');
    if(el) el.textContent = fP(total);
    // Sincronizar p-simples e p-deduc
    const ps = document.getElementById('p-simples'); if(ps) ps.value = aliq||'';
    const pd = document.getElementById('p-deduc');   if(pd) pd.value = total.toFixed(2);
    // Carga estimada
    const recMes = parseFloat(document.getElementById('p-receita')?.value)||0;
    const cargaEl = document.getElementById('imp-simples-carga');
    if(cargaEl && recMes>0){
      const recAnual = recMes*12;
      const contrib  = recAnual*total/100;
      const simplesT = recAnual*aliq/100;
      cargaEl.innerHTML = `
        <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px">
          <div style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:12px">
            <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:6px">Simples DAS / ano</div>
            <div style="font-size:18px;font-weight:600;color:#fff">${fR(simplesT,true)}</div>
          </div>
          <div style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:12px">
            <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:6px">Contribuições / ano</div>
            <div style="font-size:18px;font-weight:600;color:#fff">${fR(contrib,true)}</div>
          </div>
          <div style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:12px">
            <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:6px">Total Impostos / ano</div>
            <div style="font-size:18px;font-weight:600;color:#c0504a">${fR(simplesT+contrib,true)}</div>
          </div>
          <div style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:12px">
            <div style="font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:6px">Carga Efetiva</div>
            <div style="font-size:18px;font-weight:600;color:#c0504a">${fP((simplesT+contrib)/recAnual*100)}</div>
          </div>
        </div>`;
    }
  } else if(regime==='presumido'){
    const presIRPJ = parseFloat(document.getElementById('imp-pres-irpj')?.value)||8;
    const presCSLL = parseFloat(document.getElementById('imp-pres-csll')?.value)||12;
    const pis  = parseFloat(document.getElementById('imp-pres-pis')?.value)||0;
    const cof  = parseFloat(document.getElementById('imp-pres-cofins')?.value)||0;
    const iss  = parseFloat(document.getElementById('imp-pres-iss')?.value)||0;
    const icms = parseFloat(document.getElementById('imp-pres-icms')?.value)||0;
    const deduc= pis+cof+iss+icms;
    // Sincronizar
    const pd = document.getElementById('p-deduc'); if(pd) pd.value = deduc.toFixed(2);
    const pi = document.getElementById('p-presuncao-irpj'); if(pi) pi.value = presIRPJ;
    const pc = document.getElementById('p-presuncao-csll'); if(pc) pc.value = presCSLL;
  } else if(regime==='real'){
    const pis = parseFloat(document.getElementById('imp-real-pis')?.value)||0;
    const cof = parseFloat(document.getElementById('imp-real-cofins')?.value)||0;
    const deduc = pis+cof;
    const pd = document.getElementById('p-deduc'); if(pd) pd.value = deduc.toFixed(2);
  }
  calcAll();
}

// ══════════════════════════════════════════
// CUSTOS & DESPESAS — todos em % sobre Rec. Líq.
// ══════════════════════════════════════════
let chCustosPizza = null;

function calcCustos(){
  // getCostValue handles fixo/% conversion for each field
  const cmv      = getCostValue('ct-cmv');
  const pessSal  = getCostValue('ct-pess-sal');
  const pessBen  = getCostValue('ct-pess-ben');
  const manutPrev= getCostValue('ct-manut-prev');
  const manutCor = getCostValue('ct-manut-cor');
  const totalCusto = cmv+pessSal+pessBen+manutPrev+manutCor;

  const admAlug  = getCostValue('ct-adm-aluguel');
  const admCont  = getCostValue('ct-adm-contabil');
  const admTI    = getCostValue('ct-adm-ti');
  const admOut   = getCostValue('ct-adm-outras');
  const dPessSal = getCostValue('ct-desp-pess-sal');
  const dPessBen = getCostValue('ct-desp-pess-ben');
  const dRH      = getCostValue('ct-desp-rh');
  const dPessOut = getCostValue('ct-desp-pess-out');
  const comMkt   = getCostValue('ct-com-mkt');
  const comCom   = getCostValue('ct-com-com');
  const comEv    = getCostValue('ct-com-ev');
  const comOut   = getCostValue('ct-com-out');

  const totalAdm  = admAlug+admCont+admTI+admOut;
  const totalPess = dPessSal+dPessBen+dRH+dPessOut;
  const totalCom  = comMkt+comCom+comEv+comOut;
  const totalDesp = totalAdm+totalPess+totalCom;
  const totalGeral = totalCusto+totalDesp;

  // Atualizar totais
  const setEl = (id,v) => { const el=document.getElementById(id); if(el) el.textContent=v; };
  const rLiq=getRecLiqMensal();
  setEl('ct-custo-total', fP(totalCusto)+(rLiq>0?' ('+fR(rLiq*totalCusto/100)+'/m)':''));
  setEl('ct-desp-total',  fP(totalDesp)+(rLiq>0?' ('+fR(rLiq*totalDesp/100)+'/m)':''));

  // Sincronizar com campos antigos nas Premissas (p-cmv, c-pessoas-*, etc.)
  const sync = (id,val) => { const el=document.getElementById(id); if(el) el.value=val||''; };
  sync('p-cmv',          cmv);
  sync('c-pessoas-sal',  pessSal);
  sync('c-pessoas-ben',  pessBen);
  sync('c-manut-prev',   manutPrev);
  sync('c-manut-cor',    manutCor);

  // Para despesas fixas (R$/mês), calcular com base na receita líquida
  const recLiqMes = getRecLiqMensal();
  const toFixed = pct => (recLiqMes * pct/100);
  sync('d-adm-aluguel',  toFixed(admAlug).toFixed(2));
  sync('d-adm-contabil', toFixed(admCont).toFixed(2));
  sync('d-adm-ti',       toFixed(admTI).toFixed(2));
  sync('d-adm-outras',   toFixed(admOut).toFixed(2));
  sync('d-pess-sal',     toFixed(dPessSal).toFixed(2));
  sync('d-pess-ben',     toFixed(dPessBen).toFixed(2));
  sync('d-pess-rh',      toFixed(dRH).toFixed(2));
  sync('d-pess-out',     toFixed(dPessOut).toFixed(2));
  sync('d-com-mkt',      toFixed(comMkt).toFixed(2));
  sync('d-com-com',      toFixed(comCom).toFixed(2));
  sync('d-com-ev',       toFixed(comEv).toFixed(2));
  sync('d-com-out',      toFixed(comOut).toFixed(2));

  // Resumo cards
  const resumoEl = document.getElementById('custo-resumo');
  if(resumoEl){
    const card = (lbl,pct,cor='#fff') => `
      <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:14px">
        <div style="font-size:8.5px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:8px">${lbl}</div>
        <div style="font-size:22px;font-weight:600;font-family:Arial;color:${cor}">${fP(pct)}</div>
        <div style="font-size:10px;color:var(--text3);margin-top:4px">${fR(recLiqMes*pct/100)} / mês</div>
      </div>`;
    resumoEl.innerHTML =
      card('Custos Diretos',    totalCusto,'#c8c8c8') +
      card('Despesas Op.',      totalDesp, '#a0a0a0') +
      card('Total Geral',       totalGeral,totalGeral>70?'#c0504a':'#4a9e74') +
      card('Margem Bruta',      Math.max(0,100-totalGeral), (100-totalGeral)>20?'#4a9e74':'#c0504a');
  }

  // Atualizar receita líquida de referência
  const refEl = document.getElementById('custo-rec-liq-ref');
  if(refEl) refEl.innerHTML = recLiqMes>0 ? fR(recLiqMes) : '—';

  // Gráfico pizza
  const chEl = document.getElementById('ch-custos-pizza');
  if(chEl && totalGeral>0){
    if(chCustosPizza) chCustosPizza.destroy();
    chCustosPizza = new Chart(chEl.getContext('2d'),{
      type:'doughnut',
      data:{
        labels:['CMV/CPV','Pessoal Op.','Manutenção','Adm.','Pessoal Adm.','Comercial','Margem'],
        datasets:[{
          data:[cmv, pessSal+pessBen, manutPrev+manutCor, totalAdm, totalPess, totalCom, Math.max(0,100-totalGeral)],
          backgroundColor:['#5a5a5a','#4a4a4a','#3a3a3a','#666','#555','#444','rgba(74,158,116,0.7)'],
          borderColor:'var(--surface)',borderWidth:2,hoverOffset:4
        }]
      },
      options:{responsive:true,maintainAspectRatio:false,cutout:'60%',
        plugins:{legend:{labels:{font:{family:'Arial',size:10},color:'#888',boxWidth:10,padding:10}},
          tooltip:{backgroundColor:'#161616',callbacks:{label:c=>` ${c.label}: ${fP(c.raw)}`}}}}
    });
  }

  updateCostTotals();
  calcAll();
}

function getRecLiqMensal(){
  const recMes = parseFloat(document.getElementById('p-receita')?.value)||0;
  const deduc  = parseFloat(document.getElementById('p-deduc')?.value)||0;
  return recMes * (1 - deduc/100);
}


// ══════════════════════════════════════════
// CENÁRIOS E CURVA DE VENDAS
// ══════════════════════════════════════════
const CENARIOS = {
  conservador: { mult:0.7, g2:5,  g3:8,  g4:7,  g5:5,  label:'Conservador: receita base × 70%, crescimentos moderados (5–8%/a)' },
  moderado:    { mult:1.0, g2:15, g3:12, g4:10, g5:8,   label:'Moderado: premissas inseridas sem ajuste' },
  agressivo:   { mult:1.3, g2:25, g3:22, g4:18, g5:15,  label:'Agressivo: receita base × 130%, crescimentos acelerados (15–25%/a)' }
};
let curCenario = 'moderado';

function setCenario(c){
  curCenario = c;
  ['conservador','moderado','agressivo'].forEach(x=>{
    const el=document.getElementById('cen-'+x);
    if(el) el.classList.toggle('active', x===c);
  });
  const info = document.getElementById('cen-info');
  if(info) info.textContent = CENARIOS[c]?.label || '';
  // Aplicar multiplicador e crescimentos às premissas
  const cen = CENARIOS[c];
  if(!cen) return;
  const recBase = parseFloat(document.getElementById('p-receita')?.value)||0;
  // Só aplica crescimentos (não sobrescreve receita do usuário)
  const sg = (id,v) => { const el=document.getElementById(id); if(el && c!=='moderado') el.value=v; };
  sg('p-g2', cen.g2); sg('p-g3', cen.g3); sg('p-g4', cen.g4); sg('p-g5', cen.g5);
  calcAll();
}

function updateCurvaVendas(){
  const bars = document.getElementById('cv-bars');
  if(!bars) return;
  const vals = Array.from({length:12},(_,i)=>{
    const v = parseFloat(document.getElementById('cv-'+(i+1))?.value)||0;
    return Math.max(0,Math.min(100,v));
  });
  bars.innerHTML = vals.map((v,i)=>`
    <div title="M${i+1}: ${v}%" style="flex:1;display:flex;flex-direction:column;align-items:center;gap:2px">
      <div style="width:100%;background:rgba(200,200,200,${0.2+v/100*0.6});border-radius:3px 3px 0 0;height:${Math.max(3,v*0.55)}px;transition:height 0.3s"></div>
      <div style="font-size:8px;color:var(--text3)">${v}%</div>
    </div>`).join('');
}

// ══════════════════════════════════════════
// CUSTOS — toggle fixo/%
// ══════════════════════════════════════════
const costTypes = {}; // 'pct' or 'fix' per field

function setCostType(fieldId, type, btn){
  costTypes[fieldId] = type;
  // Toggle button states
  const toggleEl = btn.closest('.cost-type-toggle');
  if(toggleEl) toggleEl.querySelectorAll('.ctt-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  // Update unit label and placeholder
  const unitEl = document.getElementById(fieldId+'-unit');
  const inpEl  = document.getElementById(fieldId+'-val');
  if(unitEl) unitEl.textContent = type==='fix' ? 'R$/m' : '%';
  if(inpEl) inpEl.placeholder = type==='fix' ? '5000' : '10';
  calcCustos();
}

function getCostValue(fieldId){
  const val  = parseFloat(document.getElementById(fieldId+'-val')?.value)||0;
  const type = costTypes[fieldId]||'pct';
  const recLiq = getRecLiqMensal();
  if(type==='fix') return recLiq>0 ? (val/recLiq*100) : 0; // convert R$ to %
  return val; // already %
}

// ══════════════════════════════════════════
// VALUATION
// ══════════════════════════════════════════
let valMethod = 'ebitda';
let chDebt = null;

function setValMethod(m){
  valMethod = m;
  ['ebitda','receita','lucro','fcl'].forEach(x=>{
    const el=document.getElementById('vm-'+x);
    if(el) el.classList.toggle('active', x===m);
  });
  const lblMap = {ebitda:'EV/EBITDA',receita:'EV/Receita',lucro:'P/L',fcl:'EV/FCL'};
  const lbl=document.getElementById('val-method-lbl');
  if(lbl) lbl.textContent=lblMap[m]||m;
  calcValuation();
}



let debtIdCtr = 0;
let debtRows  = [];

function addDebt(){
  const id = ++debtIdCtr;
  const amortDefault = document.getElementById('debt-amort-pct')?.value || '20';
  const jurosDefault = document.getElementById('debt-juros-pct')?.value || '12';
  debtRows.push(id);
  const wrap = document.getElementById('debt-rows');
  if(!wrap) return;
  const row = document.createElement('div');
  row.id = 'debt-row-'+id;
  row.style.cssText='display:grid;grid-template-columns:100px 1fr 90px 90px 90px 90px 36px;gap:8px;align-items:center;padding:8px 0;border-bottom:1px solid var(--border)';
  const anoBase2 = parseInt(document.getElementById('p-anobase')?.value)||2026;
  const hz2 = parseInt(document.getElementById('p-horizonte')?.value)||5;
  row.style.cssText='display:grid;grid-template-columns:90px 1fr 110px 90px 36px;gap:8px;align-items:center;padding:8px 0;border-bottom:1px solid var(--border)';
  const yearOpts2 = Array.from({length:hz2},(_,i)=>`<option value="${i}">${anoBase2+i}.E</option>`).join('');
  row.innerHTML=`
    <select class="cost-inp" style="width:100%;padding:5px 6px" id="dr-ano-${id}" onchange="calcDebt()">
      ${yearOpts2}
    </select>
    <input type="text" class="cost-inp" style="width:100%" id="dr-desc-${id}" placeholder="Banco / Credor" oninput="calcDebt()">
    <input type="number" class="cost-inp debt-captacao-inp" id="dr-cap-${id}" placeholder="0" step="10000" style="text-align:right" oninput="calcDebt()">
    <input type="number" class="cost-inp" id="dr-juros-${id}" value="${jurosDefault}" step="0.5" style="text-align:right" oninput="calcDebt()">
    <button onclick="removeDebt(${id})" style="width:28px;height:28px;border-radius:6px;border:1px solid var(--border);background:transparent;color:var(--text3);cursor:pointer;font-size:14px;display:flex;align-items:center;justify-content:center">×</button>`;
  wrap.appendChild(row);
  calcDebt();
}

function removeDebt(id){
  const el=document.getElementById('debt-row-'+id);
  if(el) el.remove();
  debtRows=debtRows.filter(x=>x!==id);
  calcDebt();
}

function calcDebt(){
  const rows        = document.querySelectorAll('[id^="debt-row-"]');
  const defaultAmort= parseFloat(document.getElementById('debt-amort-pct')?.value)||20;
  const defaultJuros= parseFloat(document.getElementById('debt-juros-pct')?.value)||12;
  const saldo2025   = parseFloat(document.getElementById('debt-saldo2025')?.value)||0;
  const cap2025     = parseFloat(document.getElementById('debt-cap2025')?.value)||0;
  const anoBase     = parseInt(document.getElementById('p-anobase')?.value)||2026;

  // Saldo inicial = posição 2025
  let saldoAcum = saldo2025 + cap2025;
  // Aplicar amortização do ano 2025 para chegar ao início do primeiro ano projetado
  saldoAcum = Math.max(0, saldoAcum - saldoAcum * defaultAmort/100);

  // Build 5-year projected schedule
  const nAnos = 5;
  const schedule = Array.from({length:nAnos},(_,ai)=>{
    const anoLabel = `${anoBase+ai}.E`;
    let captacaoAno=0;
    rows.forEach(row=>{
      const id    = row.id.replace('debt-row-','');
      const rowAi = parseInt(document.getElementById('dr-ano-'+id)?.value||'0')||0;
      const cap   = parseFloat(document.getElementById('dr-cap-'+id)?.value)||0;
      if(rowAi===ai) captacaoAno += cap;
    });
    saldoAcum += captacaoAno;
    const jurosAno = saldoAcum * defaultJuros/100;
    const amortAno = saldoAcum * defaultAmort/100;
    saldoAcum  = Math.max(0, saldoAcum - amortAno);
    return { anoLabel, captacaoAno, jurosAno, amortAno, saldo:saldoAcum };
  });

  // Store for calcValuation
  window._debtSchedule = schedule;

  // Render tabela evolução
  const evEl = document.getElementById('debt-evolucao');
  if(evEl){
    const rowBg = i => i%2===0?'':'background:rgba(255,255,255,0.02)';
    evEl.innerHTML = `
      <table style="width:100%;border-collapse:collapse;min-width:560px">
        <thead><tr>
          <th style="text-align:left;padding:8px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2)">Ano</th>
          <th style="text-align:right;padding:8px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2)">Nova Captação</th>
          <th style="text-align:right;padding:8px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2)">Juros (${fP(defaultJuros)})</th>
          <th style="text-align:right;padding:8px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2)">Amortização (${fP(defaultAmort)})</th>
          <th style="text-align:right;padding:8px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2)">Saldo Final</th>
        </tr></thead>
        <tbody>
          <tr style="background:rgba(80,80,80,0.15)">
            <td style="padding:8px 10px;font-size:11px;color:#888;font-weight:600">2025.R (atual)</td>
            <td style="padding:8px 10px;text-align:right;font-size:12px;color:var(--green)">${cap2025>0?fR(cap2025,true):'—'}</td>
            <td style="padding:8px 10px;text-align:right;font-size:12px;color:#c0504a">—</td>
            <td style="padding:8px 10px;text-align:right;font-size:12px;color:#c0504a">—</td>
            <td style="padding:8px 10px;text-align:right;font-size:12px;font-weight:700;color:var(--text)">${fR(saldo2025+cap2025,true)}</td>
          </tr>
          ${schedule.map((s,i)=>`<tr style="border-bottom:1px solid var(--border);${rowBg(i)}">
            <td style="padding:8px 10px;font-size:11px;color:var(--green);font-weight:600">${s.anoLabel}</td>
            <td style="padding:8px 10px;text-align:right;font-size:12px;color:var(--green)">${s.captacaoAno>0?fR(s.captacaoAno,true):'—'}</td>
            <td style="padding:8px 10px;text-align:right;font-size:12px;color:#c0504a">${s.jurosAno>0?'('+fR(s.jurosAno,true)+')':'—'}</td>
            <td style="padding:8px 10px;text-align:right;font-size:12px;color:#c0504a">${s.amortAno>0?'('+fR(s.amortAno,true)+')':'—'}</td>
            <td style="padding:8px 10px;text-align:right;font-size:13px;font-weight:700;color:${s.saldo>0?'var(--text)':'var(--green)'}">${fR(s.saldo,true)}</td>
          </tr>`).join('')}
        </tbody>
      </table>`;
  }

  // Gráfico
  const chEl = document.getElementById('ch-debt');
  if(chEl){
    if(chDebt) chDebt.destroy();
    const allLabels = ['2025.R',...schedule.map(s=>s.anoLabel)];
    const saldoHist = [saldo2025+cap2025,...schedule.map(s=>s.saldo)];
    const jurosHist = [0,...schedule.map(s=>s.jurosAno)];
    chDebt = new Chart(chEl.getContext('2d'),{
      type:'bar',
      data:{
        labels:allLabels,
        datasets:[
          {label:'Saldo Devedor',data:saldoHist,backgroundColor:'rgba(160,160,160,0.3)',borderColor:'rgba(160,160,160,0.7)',borderWidth:1,borderRadius:4},
          {label:'Juros',data:jurosHist,backgroundColor:'rgba(192,80,74,0.45)',borderColor:'rgba(192,80,74,0.8)',borderWidth:1,borderRadius:4}
        ]
      },
      options:{...COPTS,plugins:{...COPTS.plugins,legend:{display:true,labels:{font:{family:'Arial',size:10},color:'#888',boxWidth:10,padding:12}}}}
    });
  }

  calcValuation();
}

// ══════════════════════════════════════════
// INVESTOR REPORT — refactored renderInvestidor
// ══════════════════════════════════════════
function renderInvestidor(){
  const p=getParams();
  const part   = parseFloat(document.getElementById('inv-participacao')?.value)||0;
  const nome   = document.getElementById('inv-nome')?.value||'Investidor';
  const tipo   = document.getElementById('inv-tipo')?.value||'Sócio Investidor';
  const capita = parseFloat(document.getElementById('inv-capital')?.value)||0;
  const data   = document.getElementById('inv-data')?.value||'—';

  const emptyMsg=(msg)=>{
    document.getElementById('inv-kpis').innerHTML='';
    document.getElementById('inv-content').innerHTML=
      `<div style="color:var(--text3);text-align:center;padding:60px 20px;font-size:13px;background:var(--surface);border-radius:12px;border:1px solid var(--border)">${msg}</div>`;
  };
  if(!p.receita||!p.invest) return emptyMsg('Configure as Premissas Gerais para calcular os retornos do investidor');
  if(!part) return emptyMsg('Informe a participação societária acima para calcular');

  const pct = part/100;
  const {cfs} = buildCFs(p);
  const tmaMes = p.tma>0?Math.pow(1+p.tma/100,1/12)-1:0;
  const dreRows = buildDREAnos(p);

  // Capital de referência: campo explícito ou proporcional ao invest
  const capitalRef = capita > 0 ? capita : p.invest*pct;

  // TIR do investidor (fluxo com capital real se informado)
  const cfsInv = [-capitalRef, ...cfs.slice(1).map(v=>v*pct)];
  const tirM   = tir(cfsInv);
  const tirA   = tirM!==null?(Math.pow(1+tirM,12)-1)*100:null;

  // MOIC
  const retorno = cfsInv.slice(1).reduce((a,c)=>a+c,0);
  const moic    = capitalRef>0?retorno/capitalRef:null;

  // VPL proporcional
  const V    = vpl(cfs,tmaMes);
  const vplI = V*pct;

  // Lucro 5A prop
  const liq5A = dreRows.reduce((a,r)=>a+r.liq,0)*pct;

  // Dividendos do valuation
  const val = window._valuation;
  const divInv = val ? val.dividendos.reduce((a,b)=>a+b,0)*pct : null;
  const divAnos = val ? val.dividendos.map(d=>d*pct) : null;

  // Valor de venda (equity value proporcional)
  const ventaInv = val?.equityVal ? val.equityVal*pct : null;

  // Retorno total
  const retTotalInv = retorno + (divInv||0) + (ventaInv||0);

  // ── KPIs (6 cartões) ──
  const kpi=(lbl,val,tag,col='#fff')=>`
    <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:16px">
      <div style="font-size:8.5px;color:var(--text3);letter-spacing:0.14em;text-transform:uppercase;margin-bottom:8px">${lbl}</div>
      <div style="font-size:22px;font-weight:700;font-family:Arial;color:${col};line-height:1.1">${val}</div>
      <div style="font-size:10px;color:var(--text3);margin-top:6px">${tag}</div>
    </div>`;

  const CP = 'var(--green)', CN = '#c0504a', CW = '#fff';
  document.getElementById('inv-kpis').innerHTML=
    kpi('Capital Investido',       fR(capitalRef,true), 'Aporte real no projeto', CW)+
    kpi('TIR do Investidor/ano',   tirA!==null?fP(tirA):'—',
        tirA&&tirA>p.tma?'▲ Acima da TMA':'▼ Abaixo da TMA',
        tirA&&tirA>p.tma?CP:CN)+
    kpi('MOIC',                    moic!==null?fM(moic):'—',
        moic&&moic>=2?'Excelente':moic&&moic>=1?'Positivo':'Negativo',
        moic&&moic>=1?CP:CN)+
    kpi('Dividendos 5A',           divInv!==null?fR(divInv,true):'—',
        divInv!==null?`${fP(part,2)} dos dividendos totais`:'Configure valuation',
        divInv>0?CP:CW)+
    kpi('Valor na Venda',          ventaInv!==null?fR(ventaInv,true):'—',
        ventaInv!==null?`${fP(part,2)} do Equity Value`:'Configure valuation',
        ventaInv>0?CP:CW)+
    kpi('Retorno Total',           fR(retTotalInv,true), 'FC + Dividendos + Venda', retTotalInv>capitalRef?CP:CN);

  // ── Conteúdo ──
  // DRE proporcional limpa
  const dreHTML = `
    <div class="card" style="margin-bottom:14px">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px">
        <div style="font-size:10px;font-weight:600;color:var(--text2);letter-spacing:0.1em;text-transform:uppercase">DRE Proporcional — ${fP(part,2)} do Projeto</div>
      </div>
      <div style="overflow-x:auto">
        <table class="inv-table">
          <thead><tr>
            <th>Conta</th>
            ${dreRows.map(r=>`<th class="num">Ano ${r.ano}</th>`).join('')}
            <th class="num">Total 5A</th>
          </tr></thead>
          <tbody>
            <tr><td>Receita Bruta</td>${dreRows.map(r=>`<td class="num">${fR(r.recBruta*pct,true)}</td>`).join('')}<td class="num">${fR(dreRows.reduce((a,r)=>a+r.recBruta*pct,0),true)}</td></tr>
            <tr><td style="color:var(--text3);padding-left:16px">(−) Deduções</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.deducoes*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(dreRows.reduce((a,r)=>a+r.deducoes*pct,0),true)})</td></tr>
            <tr class="subtotal"><td>Receita Líquida</td>${dreRows.map(r=>`<td class="num">${fR(r.recLiq*pct,true)}</td>`).join('')}<td class="num">${fR(dreRows.reduce((a,r)=>a+r.recLiq*pct,0),true)}</td></tr>
            <tr><td style="color:var(--text3);padding-left:16px">(−) Custos Totais</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.totalCustos*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(dreRows.reduce((a,r)=>a+r.totalCustos*pct,0),true)})</td></tr>
            <tr><td style="color:var(--text3);padding-left:16px">(−) Despesas Op.</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.totalDesp*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(dreRows.reduce((a,r)=>a+r.totalDesp*pct,0),true)})</td></tr>
            <tr class="ebitda"><td>EBITDA</td>${dreRows.map(r=>`<td class="num" style="color:${r.ebitda*pct>0?'var(--green)':'#c0504a'}">${fR(r.ebitda*pct,true)}</td>`).join('')}<td class="num">${fR(dreRows.reduce((a,r)=>a+r.ebitda*pct,0),true)}</td></tr>
            <tr><td style="color:var(--text3);padding-left:16px">(−) Impostos</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.imposto*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(dreRows.reduce((a,r)=>a+r.imposto*pct,0),true)})</td></tr>
            <tr class="total"><td>Lucro Líquido</td>${dreRows.map(r=>`<td class="num" style="color:${r.liq*pct>0?'var(--green)':'#c0504a'}">${fR(r.liq*pct,true)}</td>`).join('')}<td class="num" style="color:${liq5A>0?'var(--green)':'#c0504a'}">${fR(liq5A,true)}</td></tr>
          </tbody>
        </table>
      </div>
    </div>`;

  // Dividendos table if available
  const divHTML = divInv!==null ? `
    <div class="card" style="margin-bottom:14px">
      <div style="font-size:10px;font-weight:600;color:var(--text2);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:14px">Dividendos Recebidos — ${fP(part,2)} dos Distribuídos</div>
      <table class="inv-table">
        <thead><tr><th>Ano</th>${dreRows.map(r=>`<th class="num">Ano ${r.ano}</th>`).join('')}<th class="num">Total</th></tr></thead>
        <tbody>
          <tr class="subtotal"><td>Dividendos</td>${divAnos.map(d=>`<td class="num" style="color:var(--green)">${fR(d,true)}</td>`).join('')}<td class="num" style="color:var(--green)">${fR(divInv,true)}</td></tr>
        </tbody>
      </table>
    </div>` : `
    <div style="padding:12px 16px;background:var(--surface2);border:1px solid var(--border);border-radius:10px;font-size:12px;color:var(--text3);margin-bottom:14px">
      ℹ️ Configure a aba <strong style="color:var(--text2)">Valuation</strong> (% distribuição) para ver dividendos estimados.
    </div>`;

  // Venda / Exit
  const exitHTML = ventaInv!==null ? `
    <div style="padding:16px;background:var(--surface2);border:1px solid var(--border);border-radius:10px;margin-bottom:14px">
      <div style="font-size:9px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:10px">Valor de Saída (Exit) — ${fP(part,2)} do Equity Value</div>
      <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px">
        <div><div style="font-size:10px;color:var(--text3);margin-bottom:4px">Enterprise Value</div><div style="font-size:16px;font-weight:600;color:#fff">${fR(val.ev,true)}</div></div>
        <div><div style="font-size:10px;color:var(--text3);margin-bottom:4px">(−) Dívida</div><div style="font-size:16px;font-weight:600;color:#c0504a">${fR(val.totalDivida,true)}</div></div>
        <div><div style="font-size:10px;color:var(--text3);margin-bottom:4px">Valor p/ Investidor</div><div style="font-size:16px;font-weight:700;color:var(--green)">${fR(ventaInv,true)}</div></div>
      </div>
    </div>` : `
    <div style="padding:12px 16px;background:var(--surface2);border:1px solid var(--border);border-radius:10px;font-size:12px;color:var(--text3);margin-bottom:14px">
      ℹ️ Configure a aba <strong style="color:var(--text2)">Valuation</strong> (múltiplo) para calcular o valor de saída.
    </div>`;

  // Resumo investidor
  const resumoHTML = `
    <div class="card" style="margin-bottom:14px">
      <div style="font-size:10px;font-weight:600;color:var(--text2);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:14px">Perfil do Investidor</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:0">
        ${[
          ['Nome',          nome],
          ['Tipo',          tipo],
          ['Entrada',       data],
          ['Participação',  fP(part,2)],
          ['Capital',       fR(capitalRef,true)],
          ['TIR/ano',       tirA!==null?`<span style="color:${tirA>p.tma?'var(--green)':'#c0504a'}">${fP(tirA)}</span>`:'—'],
          ['MOIC',          moic!==null?`<span style="color:${moic>=1?'var(--green)':'#c0504a'}">${fM(moic)}</span>`:'—'],
          ['VPL Prop.',     fR(vplI,true)],
        ].map(([l,v])=>`<div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border);font-size:12px;grid-column:span 1"><span style="color:var(--text2)">${l}</span><strong>${v}</strong></div>`).join('')}
      </div>
    </div>`;

  // FC acumulado
  let acc=0;
  const accInv=cfsInv.map(v=>{acc+=v;return acc;});

  document.getElementById('inv-content').innerHTML = `
    <div class="g2" style="gap:14px;margin-bottom:14px">
      <div>${dreHTML}${divHTML}</div>
      <div>${exitHTML}${resumoHTML}</div>
    </div>
    <div class="card">
      <div style="font-size:10px;font-weight:600;color:var(--text2);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:14px">Fluxo de Caixa Acumulado — Investidor</div>
      <div class="chart-wrap lg"><canvas id="ch-inv-fc"></canvas></div>
    </div>`;

  // Donut não necessário — substituído por tabelas. Render FC:
  setTimeout(()=>{
    const fcEl=document.getElementById('ch-inv-fc');
    if(fcEl){
      if(fcEl._ci) fcEl._ci.destroy();
      const labels=['Aporte',...Array.from({length:cfsInv.length-1},(_,i)=>`M${i+1}`)];
      fcEl._ci=new Chart(fcEl.getContext('2d'),{type:'line',data:{
        labels,datasets:[
          {label:'FC Acumulado',data:accInv,borderColor:'#c8c8c8',borderWidth:2,pointRadius:0,fill:true,
           backgroundColor:ctx=>{const gr=ctx.chart.ctx.createLinearGradient(0,0,0,280);gr.addColorStop(0,'rgba(200,200,200,0.12)');gr.addColorStop(1,'rgba(200,200,200,0)');return gr;},tension:0.35},
          {label:'Zero',data:Array(labels.length).fill(0),borderColor:'rgba(255,255,255,0.1)',borderDash:[4,4],borderWidth:1,pointRadius:0,fill:false}
        ]
      },options:COPTS});
    }
  },80);
}


// ══════════════════════════════════════════════════════════════════════
// INFLAÇÃO
// ══════════════════════════════════════════════════════════════════════
function toggleInflacao(){
  const ativo = document.getElementById('infl-ativo')?.checked;
  const area  = document.getElementById('infl-area');
  const msg   = document.getElementById('infl-off-msg');
  if(area) area.style.display = ativo ? 'block' : 'none';
  if(msg)  msg.style.display  = ativo ? 'none'  : 'block';
  if(ativo) buildInflacaoGrid();
  calcAll();
}
function buildInflacaoGrid(){
  const anoBase = parseInt(document.getElementById('p-anobase')?.value)||2026;
  const horizonte = parseInt(document.getElementById('p-horizonte')?.value)||5;
  const grid = document.getElementById('infl-anos-grid');
  if(!grid) return;
  const anos = [];
  for(let i=0;i<horizonte;i++) anos.push(anoBase+i);
  grid.innerHTML = anos.map(a=>`
    <div class="field" style="margin:0">
      <label style="font-size:9px">${a}</label>
      <input type="number" id="infl-${a}" class="cost-inp" placeholder="4.5" step="0.1" min="0" value="4.5" oninput="calcAll()" style="text-align:right">
      <div class="field-hint" style="font-size:8px">% IPCA</div>
    </div>`).join('');
}
function getInflFactor(ano, anoBase){
  // Returns cumulative inflation factor from anoBase to ano
  const ativo = document.getElementById('infl-ativo')?.checked;
  if(!ativo) return 1;
  let fator = 1;
  for(let a=anoBase; a<=ano; a++){
    const pct = parseFloat(document.getElementById('infl-'+a)?.value)||0;
    fator *= (1 + pct/100);
  }
  return fator;
}

// ══════════════════════════════════════════════════════════════════════
// SPE PERIODICIDADE
// ══════════════════════════════════════════════════════════════════════
const spePeriodicidade = {1:'mensal',2:'mensal',3:'mensal',4:'mensal'};
function setSpePeriodicidade(n, tipo, btn){
  spePeriodicidade[n] = tipo;
  document.getElementById('spe-rec-per-'+n).value = tipo;
  // Toggle buttons
  ['m','a'].forEach(t=>{
    const b = document.getElementById('spe-per-btn-'+t+'-'+n);
    if(b) b.classList.toggle('active', (t==='m'&&tipo==='mensal')||(t==='a'&&tipo==='anual'));
  });
  const hint = document.getElementById('spe-val-hint-'+n);
  if(hint) hint.textContent = tipo==='mensal' ? 'R$ por unidade/mês' : 'R$ por unidade/ano';
  calcReceita();
}

// ══════════════════════════════════════════════════════════════════════
// FOTOS & LOGO
// ══════════════════════════════════════════════════════════════════════
function addFotos(input){
  const preview = document.getElementById('foto-preview');
  if(!preview) return;
  Array.from(input.files).forEach(file=>{
    const reader = new FileReader();
    reader.onload = e=>{
      const wrap = document.createElement('div');
      wrap.style.cssText = 'position:relative;width:80px;height:60px;border-radius:6px;overflow:hidden;border:1px solid var(--border)';
      const img = document.createElement('img');
      img.src = e.target.result;
      img.style.cssText = 'width:100%;height:100%;object-fit:cover';
      const del = document.createElement('button');
      del.textContent = '×';
      del.style.cssText = 'position:absolute;top:2px;right:2px;width:18px;height:18px;border-radius:50%;background:rgba(0,0,0,0.7);border:none;color:#fff;cursor:pointer;font-size:12px;display:flex;align-items:center;justify-content:center;line-height:1';
      del.onclick = ()=>wrap.remove();
      wrap.appendChild(img);
      wrap.appendChild(del);
      preview.appendChild(wrap);
    };
    reader.readAsDataURL(file);
  });
  input.value='';
}
function setLogo(input){
  if(!input.files[0]) return;
  const reader = new FileReader();
  reader.onload = e=>{
    const prev = document.getElementById('logo-preview');
    if(prev) prev.innerHTML = `<img src="${e.target.result}" style="width:100%;height:100%;object-fit:contain;padding:4px">`;
    window._logoDataUrl = e.target.result;
  };
  reader.readAsDataURL(input.files[0]);
}

// ══════════════════════════════════════════════════════════════════════
// CAPEX TABLE
// ══════════════════════════════════════════════════════════════════════

function buildDREHistorico(){
  const anoBase   = parseInt(document.getElementById('p-anobase')?.value)||2026;
  const histAnos  = [anoBase-3, anoBase-2, anoBase-1];

  const thSt = 'padding:8px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2)';
  const thead = document.getElementById('dre-hist-head');
  if(!thead) return;
  let thCols = '<th style="text-align:left;'+thSt+'">Conta (R$/ano)</th>';
  histAnos.forEach((a,i)=>{
    const tag = i===histAnos.length-1 ? ' <span style="color:var(--green);font-size:9px">(Atual)</span>' : '';
    thCols += '<th style="text-align:right;'+thSt+'">'+a+'.R'+tag+'</th>';
  });
  thead.innerHTML = '<tr>'+thCols+'</tr>';

  const tbody = document.getElementById('dre-hist-body');
  if(!tbody) return;
  tbody.innerHTML = DRE_HIST_ROWS.map(function(row){
    const pad = row.indent ? 'padding-left:18px' : '';
    const wt  = row.bold ? 'font-weight:700' : '';
    const bg  = (row.id==='ebitda'||row.id==='ll'||row.id==='rec-liq') ? 'background:rgba(74,158,116,0.04);' : '';
    let tdCols = '<td style="padding:7px 10px;font-size:11px;'+pad+';'+wt+';color:'+(row.color||'inherit')+'">'+row.label+'</td>';
    histAnos.forEach(function(a){
      tdCols += '<td style="padding:5px 8px;text-align:right">'
        + '<input type="number" id="drehist-'+row.id+'-'+a+'" class="cost-inp"'
        + ' placeholder="0" step="10000" style="width:110px;text-align:right;font-size:11px"'
        + ' oninput="onDREHistChange()">'
        + '</td>';
    });
    return '<tr style="'+bg+'border-bottom:1px solid var(--border)">'+tdCols+'</tr>';
  }).join('');
}
function onDREHistChange(){
  // Auto-calc derived rows if possible
  const anoBase = parseInt(document.getElementById('p-anobase')?.value)||2026;
  const histAnos = [anoBase-3, anoBase-2, anoBase-1];
  histAnos.forEach(a=>{
    const rb  = gid('drehist-rec-bruta-'+a);
    const ded = gid('drehist-deducoes-'+a);
    const cus = gid('drehist-custos-'+a);
    const des = gid('drehist-desp-'+a);
    const imp = gid('drehist-impostos-'+a);
    const rl  = document.getElementById('drehist-rec-liq-'+a);
    const eb  = document.getElementById('drehist-ebitda-'+a);
    const ll  = document.getElementById('drehist-ll-'+a);
    if(rb!==null && ded!==null && rl){
      rl.value = (rb-ded).toFixed(0);
    }
    if(rl!==null && cus!==null && des!==null && eb){
      const rlv = gid('drehist-rec-liq-'+a);
      eb.value = (rlv-cus-des).toFixed(0);
    }
    if(eb!==null && imp!==null && ll){
      const ebv = gid('drehist-ebitda-'+a);
      ll.value = (ebv-imp).toFixed(0);
    }
  });
  renderDREHistChart();
}
function gid(id){ return parseFloat(document.getElementById(id)?.value)||0; }
function renderDREHistChart(){
  // update ch-dre chart to include historical data if available
  renderDRE(); // re-render the main DRE to incorporate history in chart
}

// ══════════════════════════════════════════════════════════════════════
// renderInvestidor — FULL REWRITE with dividendos + equity value na saída
// ══════════════════════════════════════════════════════════════════════
function renderInvestidor(){
  const p = getParams();
  const part    = parseFloat(document.getElementById('inv-participacao')?.value)||0;
  const nome    = document.getElementById('inv-nome')?.value||'Investidor';
  const tipo    = document.getElementById('inv-tipo')?.value||'Sócio Investidor';
  const capital = parseFloat(document.getElementById('inv-capital')?.value)||0;
  const data    = document.getElementById('inv-data')?.value||'—';
  const distribPct = parseFloat(document.getElementById('inv-distrib')?.value)||40;
  const horizSaida = parseInt(document.getElementById('inv-horizonte-saida')?.value)||5;

  const emptyMsg = (msg)=>{
    document.getElementById('inv-kpis').innerHTML='';
    document.getElementById('inv-content').innerHTML=
      `<div style="color:var(--text3);text-align:center;padding:60px 20px;font-size:13px;background:var(--surface);border-radius:12px;border:1px solid var(--border)">${msg}</div>`;
  };
  if(!part) return emptyMsg('Informe a participação societária para calcular');

  const pct = part/100;
  const dreRows = buildDREAnos(p);
  const anoBase = parseInt(document.getElementById('p-anobase')?.value)||2026;

  // Capital de referência
  const capitalRef = capital > 0 ? capital : (p.invest||0)*pct;

  // Dividendos: LL × distribPct% × pct participação por ano
  const divAnos = dreRows.map(r=> Math.max(0, r.liq) * distribPct/100 * pct );
  const divTotal = divAnos.reduce((a,b)=>a+b,0);

  // Equity value no horizonte de saída escolhido
  const saidaIdx = Math.min(horizSaida-1, dreRows.length-1);
  const val = window._valuation;
  const projRows = val?.projRows || [];
  const exitRow  = projRows[saidaIdx] || projRows[projRows.length-1];
  const equityNaSaida = exitRow ? exitRow.equity * pct : null;

  // Retorno total
  const divAcumSaida = divAnos.slice(0, horizSaida).reduce((a,b)=>a+b,0);
  const retornoTotal = (equityNaSaida||0) + divAcumSaida;
  const moic = capitalRef > 0 ? retornoTotal / capitalRef : null;

  // TIR: FC do investidor = [-capital, div1, div2, ..., divN + equity]
  const tmaMes = p.tma>0 ? Math.pow(1+p.tma/100,1/12)-1 : 0;
  const cfsTIR  = [-capitalRef];
  for(let i=0;i<Math.max(dreRows.length, horizSaida);i++){
    const divAno = divAnos[i]||0;
    const exitVal = (i===horizSaida-1) ? (equityNaSaida||0) : 0;
    cfsTIR.push(divAno + exitVal);
  }
  const tirM = tir(cfsTIR);
  const tirA  = tirM!==null ? (Math.pow(1+tirM,12)-1)*100 : null;

  // ── KPIs ──
  const kpi = (lbl,val,tag,col='#fff')=>`
    <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:16px">
      <div style="font-size:8.5px;color:var(--text3);letter-spacing:0.14em;text-transform:uppercase;margin-bottom:8px">${lbl}</div>
      <div style="font-size:20px;font-weight:700;font-family:Arial;color:${col};line-height:1.1">${val}</div>
      <div style="font-size:10px;color:var(--text3);margin-top:6px">${tag}</div>
    </div>`;
  const CP='var(--green)', CN='#c0504a';
  document.getElementById('inv-kpis').innerHTML=
    kpi('Capital Investido', fR(capitalRef,true), nome+' · '+tipo, '#fff')+
    kpi('TIR do Investidor', tirA!==null?fP(tirA,2)+'/ano':'—',
        tirA&&tirA>p.tma?'▲ Acima da TMA':'▼ Abaixo da TMA',
        tirA&&tirA>(p.tma||0)?CP:CN)+
    kpi('MOIC', moic!==null?fM(moic):'—',
        moic&&moic>=2?'Excelente':moic&&moic>=1?'Positivo':'Negativo',
        moic&&moic>=1?CP:CN)+
    kpi('Dividendos Acumulados', fR(divAcumSaida,true),
        distribPct+'% LL · '+horizSaida+' anos · '+fP(part,2)+' participação',
        divAcumSaida>0?CP:'#fff')+
    kpi('Equity Value na Saída', equityNaSaida!==null?fR(equityNaSaida,true):'Configure Valuation',
        'Ano '+horizSaida+' · '+fP(part,2)+' do Equity Value total',
        equityNaSaida>0?CP:'#fff')+
    kpi('Retorno Total', fR(retornoTotal,true),
        'Dividendos + Equity na saída',
        retornoTotal>(capitalRef||0)?CP:CN);

  // ── Conteúdo ──
  // DRE proporcional
  const colsDRE = dreRows.map(r=>`<th class="num">${anoBase+r.ano-1}.E</th>`).join('');
  const tot5A = (fn)=> dreRows.reduce((a,r)=>a+fn(r),0)*pct;

  const dreHTML = `
    <div class="card" style="margin-bottom:14px">
      <div style="font-size:10px;font-weight:600;color:var(--text2);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:12px">
        DRE Proporcional — ${fP(part,2)} · ${distribPct}% distribuição
      </div>
      <div style="overflow-x:auto">
        <table class="inv-table">
          <thead><tr><th>Conta</th>${colsDRE}<th class="num">Total</th></tr></thead>
          <tbody>
            <tr><td>Receita Bruta</td>${dreRows.map(r=>`<td class="num">${fR(r.recBruta*pct,true)}</td>`).join('')}<td class="num">${fR(tot5A(r=>r.recBruta),true)}</td></tr>
            <tr><td style="padding-left:16px;color:var(--text3)">(−) Deduções</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.deducoes*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(tot5A(r=>r.deducoes),true)})</td></tr>
            <tr class="subtotal"><td>Receita Líquida</td>${dreRows.map(r=>`<td class="num">${fR(r.recLiq*pct,true)}</td>`).join('')}<td class="num">${fR(tot5A(r=>r.recLiq),true)}</td></tr>
            <tr><td style="padding-left:16px;color:var(--text3)">(−) Custos</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.totalCustos*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(tot5A(r=>r.totalCustos),true)})</td></tr>
            <tr><td style="padding-left:16px;color:var(--text3)">(−) Despesas</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.totalDesp*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(tot5A(r=>r.totalDesp),true)})</td></tr>
            <tr class="ebitda"><td>EBITDA</td>${dreRows.map(r=>`<td class="num" style="color:${r.ebitda>0?'var(--green)':'#c0504a'}">${fR(r.ebitda*pct,true)}</td>`).join('')}<td class="num">${fR(tot5A(r=>r.ebitda),true)}</td></tr>
            <tr><td style="padding-left:16px;color:var(--text3)">(−) Impostos</td>${dreRows.map(r=>`<td class="num" style="color:#c0504a">(${fR(r.imposto*pct,true)})</td>`).join('')}<td class="num" style="color:#c0504a">(${fR(tot5A(r=>r.imposto),true)})</td></tr>
            <tr class="total"><td>Lucro Líquido</td>${dreRows.map(r=>`<td class="num" style="color:${r.liq>0?'var(--green)':'#c0504a'}">${fR(r.liq*pct,true)}</td>`).join('')}<td class="num" style="color:${tot5A(r=>r.liq)>0?'var(--green)':'#c0504a'}">${fR(tot5A(r=>r.liq),true)}</td></tr>
          </tbody>
        </table>
      </div>
    </div>`;

  // Dividendos por ano
  const divHTML = `
    <div class="card" style="margin-bottom:14px">
      <div style="font-size:10px;font-weight:600;color:var(--text2);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:12px">
        Dividendos Recebidos — ${fP(distribPct,0)} do LL × ${fP(part,2)} participação
      </div>
      <div style="overflow-x:auto">
        <table class="inv-table">
          <thead><tr><th>Ano</th><th class="num">LL Proporcional</th><th class="num">% Distribuição</th><th class="num">Dividendos</th><th class="num">Acumulado</th></tr></thead>
          <tbody>
            ${dreRows.map((r,i)=>{
              const llProp = r.liq*pct;
              const div    = divAnos[i];
              const acum   = divAnos.slice(0,i+1).reduce((a,b)=>a+b,0);
              const isSaida= (i===saidaIdx);
              return `<tr style="${isSaida?'background:rgba(74,158,116,0.08);border:1px solid rgba(74,158,116,0.2)':''}">
                <td style="color:var(--green);font-weight:600">${anoBase+i}.E${isSaida?' 🏁':''}</td>
                <td class="num">${fR(llProp,true)}</td>
                <td class="num">${fP(distribPct)}</td>
                <td class="num" style="color:var(--green);font-weight:600">${fR(div,true)}</td>
                <td class="num">${fR(acum,true)}</td>
              </tr>`;
            }).join('')}
            <tr class="total">
              <td>Total ${horizSaida} anos</td>
              <td class="num">${fR(tot5A(r=>r.liq),true)}</td>
              <td class="num">—</td>
              <td class="num" style="color:var(--green)">${fR(divAcumSaida,true)}</td>
              <td class="num" style="color:var(--green)">${fR(divAcumSaida,true)}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>`;

  // Equity Value na saída
  const exitHTML = equityNaSaida !== null ? `
    <div class="card" style="margin-bottom:14px">
      <div style="font-size:10px;font-weight:600;color:var(--text2);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:14px">
        Equity Value na Saída — Ano ${horizSaida}
      </div>
      <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:12px">
        <div style="padding:14px;background:var(--surface2);border:1px solid var(--border);border-radius:10px">
          <div style="font-size:9px;color:var(--text3);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:6px">Enterprise Value</div>
          <div style="font-size:18px;font-weight:700;color:#fff">${fR(exitRow?.ev||0,true)}</div>
          <div style="font-size:10px;color:var(--text3)">100% da empresa</div>
        </div>
        <div style="padding:14px;background:var(--surface2);border:1px solid var(--border);border-radius:10px">
          <div style="font-size:9px;color:var(--text3);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:6px">(−) Dívida</div>
          <div style="font-size:18px;font-weight:700;color:#c0504a">${fR(exitRow?.divida||0,true)}</div>
          <div style="font-size:10px;color:var(--text3)">Saldo devedor Ano ${horizSaida}</div>
        </div>
        <div style="padding:14px;background:rgba(74,158,116,0.07);border:1px solid rgba(74,158,116,0.25);border-radius:10px">
          <div style="font-size:9px;color:var(--text3);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:6px">Sua Participação (${fP(part,2)})</div>
          <div style="font-size:22px;font-weight:800;color:var(--green)">${fR(equityNaSaida,true)}</div>
          <div style="font-size:10px;color:var(--text3)">Equity Value × ${fP(part,2)}</div>
        </div>
      </div>
      <div style="margin-top:12px;padding:12px 14px;background:var(--surface2);border-radius:8px;border:1px solid var(--border)">
        <div style="display:flex;justify-content:space-between;margin-bottom:6px"><span style="color:var(--text3)">Dividendos acumulados (${horizSaida}a)</span><span style="color:var(--green)">${fR(divAcumSaida,true)}</span></div>
        <div style="display:flex;justify-content:space-between;margin-bottom:6px"><span style="color:var(--text3)">Equity Value na saída</span><span style="color:var(--green)">${fR(equityNaSaida,true)}</span></div>
        <div style="display:flex;justify-content:space-between;border-top:1px solid var(--border);padding-top:6px;margin-top:4px"><strong style="color:var(--text)">Retorno Total</strong><strong style="color:var(--green)">${fR(retornoTotal,true)}</strong></div>
        ${capitalRef>0?`<div style="display:flex;justify-content:space-between;padding-top:4px"><span style="color:var(--text3)">MOIC (Retorno / Capital)</span><strong style="color:${moic>=1?'var(--green)':'#c0504a'}">${fM(moic)}×</strong></div>`:''}
      </div>
    </div>` : `<div class="card" style="margin-bottom:14px"><div style="color:var(--text3);text-align:center;padding:30px;font-size:13px">Configure a aba de Valuation para calcular o Equity Value na saída</div></div>`;

  document.getElementById('inv-content').innerHTML = dreHTML + divHTML + exitHTML;
}

// ══════════════════════════════════════════════════════════════════════
// calcReceita — updated to use penetração
// ══════════════════════════════════════════════════════════════════════
function calcReceita(){
  let totalMensal = 0;
  for(let n=1;n<=4;n++){
    const ativa = document.getElementById('spe-rec-ativa-'+n)?.checked;
    if(!ativa){ document.getElementById('spe-rec-result-'+n).textContent='Inativa'; continue; }
    const qty = parseFloat(document.getElementById('spe-rec-qty-'+n)?.value)||0;
    const val = parseFloat(document.getElementById('spe-rec-val-'+n)?.value)||0;
    const pen = parseFloat(document.getElementById('spe-rec-pen-'+n)?.value)||100;
    const per = document.getElementById('spe-rec-per-'+n)?.value || 'mensal';
    let recMes = qty * val * pen/100;
    if(per==='anual') recMes = recMes/12;
    const el = document.getElementById('spe-rec-result-'+n);
    if(el) el.textContent = fR(recMes,true)+'/mês';
    totalMensal += recMes;
  }
  // Sync with p-receita (hidden)
  const pr = document.getElementById('p-receita');
  if(pr) pr.value = totalMensal.toFixed(2);
  // Update total
  const tot = document.getElementById('rec-total');
  if(tot) tot.textContent = fR(totalMensal,true)+'/mês';
  calcAll();
}

// ══════════════════════════════════════════════════════════════════════
// addDebt — fix year selector to show anoBase..anoBase+horizonte
// ══════════════════════════════════════════════════════════════════════

// ══════════════════════════════════════════════════════════════════════
// VALUATION v13 — buildValTables + calcValuation
// ══════════════════════════════════════════════════════════════════════

let chFCFE = null, chFFCF = null;

// Helper: render a full-width table with inputs for given rows x year-columns
// rows = [{id, label, indent, bold, colorClass, readOnly, formula}]
// years = [{label:'2023.R', isReal:true}, ...]
function renderValTable(wrapperId, rows, years, tableId){
  const thSt = 'padding:7px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2);white-space:nowrap;';
  const th0  = `<th style="text-align:left;${thSt}min-width:180px">Conta</th>`;
  const thYrs = years.map(y=>`<th style="text-align:right;${thSt}min-width:110px">${y.label}</th>`).join('');

  const tbody = rows.map(row=>{
    const bg   = row.subtotal ? 'background:rgba(200,200,200,0.04);' : '';
    const bdr  = row.subtotal ? 'border-top:1px solid var(--border2);border-bottom:1px solid var(--border2);' : 'border-bottom:1px solid var(--border)';
    const fw   = row.bold    ? 'font-weight:700;' : '';
    const pl   = row.indent  ? 'padding-left:18px;' : '';
    const col  = row.color   ? `color:${row.color};` : '';

    const cells = years.map((y,yi)=>{
      const cellId = `vt-${tableId}-${row.id}-${yi}`;
      if(row.readOnly){
        return `<td style="text-align:right;padding:6px 10px;font-size:12px;${fw}" id="${cellId}">—</td>`;
      }
      const extraSt = row.inputColor ? `color:${row.inputColor};` : '';
      return `<td style="padding:4px 6px;text-align:right">
        <input type="number" id="${cellId}" class="cost-inp val-inp"
          placeholder="0" step="1000" style="width:100%;text-align:right;${extraSt}"
          oninput="onValInput('${tableId}')">
      </td>`;
    }).join('');

    return `<tr style="${bg}${bdr}">
      <td style="padding:6px 10px;font-size:11px;${pl}${fw}${col}">${row.label}</td>
      ${cells}
    </tr>`;
  }).join('');

  const wrap = document.getElementById(wrapperId);
  if(!wrap) return;
  wrap.innerHTML = `<table id="${tableId}" style="width:100%;border-collapse:collapse;min-width:700px">
    <thead><tr>${th0}${thYrs}</tr></thead>
    <tbody>${tbody}</tbody>
  </table>`;
}

// Build year columns from anoBase: [base-2, base-1, base(R), base+1, base+2, base+3, base+4]
function getValYears(){
  const ab = parseInt(document.getElementById('val-anobase')?.value)||2025;
  return [
    {label:`${ab-2}.R`, isReal:true,  idx:0, year:ab-2},
    {label:`${ab-1}.R`, isReal:true,  idx:1, year:ab-1},
    {label:`${ab}.R`,   isReal:true,  idx:2, year:ab, isBase:true},
    {label:`${ab+1}.E`, isReal:false, idx:3, year:ab+1},
    {label:`${ab+2}.E`, isReal:false, idx:4, year:ab+2},
    {label:`${ab+3}.E`, isReal:false, idx:5, year:ab+3},
    {label:`${ab+4}.E`, isReal:false, idx:6, year:ab+4},
  ];
}

// Balanço Patrimonial rows structure (CPC/IFRS padrão BR)
const BP_ROWS = [
  // ATIVO
  {id:'ativo-total',       label:'ATIVO TOTAL',                    bold:true, subtotal:true, readOnly:false},
  {id:'ativo-circ',        label:'Ativo Circulante',               bold:true, readOnly:false},
  {id:'caixa',             label:'Caixa e Equivalentes',           indent:true, readOnly:false},
  {id:'contas-rec',        label:'Contas a Receber',               indent:true, readOnly:false},
  {id:'estoques',          label:'Estoques',                       indent:true, readOnly:false},
  {id:'outros-circ',       label:'Outros Ativos Circulantes',      indent:true, readOnly:false},
  {id:'ativo-ncirc',       label:'Ativo Não Circulante',           bold:true, readOnly:false},
  {id:'realiz-lp',         label:'Realizável a Longo Prazo',       indent:true, readOnly:false},
  {id:'imobilizado-bp',    label:'Imobilizado Líquido',            indent:true, readOnly:false},
  {id:'intangivel',        label:'Intangível',                     indent:true, readOnly:false},
  {id:'outros-ncirc',      label:'Outros Ativos NC',               indent:true, readOnly:false},
  // SEPARADOR
  {id:'sep1', label:'', readOnly:true, subtotal:false},
  // PASSIVO + PL
  {id:'pass-total',        label:'PASSIVO + PATRIMÔNIO LÍQUIDO',   bold:true, subtotal:true, readOnly:false},
  {id:'pass-circ',         label:'Passivo Circulante',             bold:true, readOnly:false},
  {id:'forn',              label:'Fornecedores',                   indent:true, readOnly:false},
  {id:'emp-cp',            label:'Empréstimos CP',                 indent:true, readOnly:false},
  {id:'imp-pagar',         label:'Impostos a Pagar',               indent:true, readOnly:false},
  {id:'outros-pass-circ',  label:'Outros Passivos Circulantes',    indent:true, readOnly:false},
  {id:'pass-ncirc',        label:'Passivo Não Circulante',         bold:true, readOnly:false},
  {id:'emp-lp',            label:'Empréstimos LP',                 indent:true, readOnly:false},
  {id:'outros-pass-nc',    label:'Outros Passivos NC',             indent:true, readOnly:false},
  {id:'pl',                label:'Patrimônio Líquido',             bold:true, subtotal:true, readOnly:false},
  {id:'cap-social',        label:'Capital Social',                 indent:true, readOnly:false},
  {id:'reservas',          label:'Reservas de Lucros',             indent:true, readOnly:false},
  {id:'prej-acum',         label:'Prejuízos Acumulados',           indent:true, readOnly:false},
];

// Imobilizado rows
const IMOB_ROWS = [
  {id:'imob-si',    label:'Saldo Inicial',                  bold:true,  readOnly:false},
  {id:'imob-capex', label:'(+) CAPEX do Ano',               indent:true, readOnly:false},
  {id:'imob-dep',   label:'(−) Depreciação do Ano (calc.)', indent:true, readOnly:true, color:'#c0504a'},
  {id:'imob-sf',    label:'Saldo Final',                    bold:true,  subtotal:true, readOnly:true},
];

// FCFE rows
const FCFE_ROWS = [
  {id:'fcfe-ebitda', label:'EBITDA (auto — DRE)',              bold:true,  readOnly:true},
  {id:'fcfe-imp',    label:'(−) Impostos s/ Lucro (auto — DRE)', indent:true, readOnly:true, color:'#c0504a'},
  {id:'fcfe-capex',  label:'(−) CAPEX (auto — Imobilizado)',   indent:true, readOnly:true,  color:'#c0504a'},
  {id:'fcfe-captac', label:'(+) Dívida Emitida (Captações)',   indent:true, readOnly:false},
  {id:'fcfe-amort',  label:'(−) Amortização de Dívida',        indent:true, readOnly:false, color:'#c0504a'},
  {id:'fcfe-total',  label:'FCFE',                             bold:true, subtotal:true, readOnly:true},
];

// Dividendos rows
const DIV_ROWS = [
  {id:'div-ll',    label:'Lucro Líquido (auto — DRE)',  bold:true,  readOnly:true},
  {id:'div-pct',   label:'% Distribuição',               indent:true, readOnly:true},
  {id:'div-valor', label:'Dividendos Distribuídos',      bold:true, subtotal:true, readOnly:true},
];

// FFCF rows
const FFCF_ROWS = [
  {id:'ffcf-fcfe',   label:'(+) FCFE',               bold:false, readOnly:true},
  {id:'ffcf-div',    label:'(+) Distribuição',        indent:true, readOnly:true},
  {id:'ffcf-equity', label:'(+) Equity Investido',    indent:true, readOnly:true},
  {id:'ffcf-total',  label:'FFCF',                    bold:true, subtotal:true, readOnly:true},
];

function buildValTables(){
  const years = getValYears();

  // 1. BP
  renderValTable('bp-wrap', BP_ROWS, years, 'bp');

  // 2. Imobilizado (has 1 extra header row for % depreciação)
  renderImobTable(years);

  // 3. FCFE
  renderValTable('fcfe-wrap', FCFE_ROWS, years, 'fcfe');

  // 4. Dividendos
  renderValTable('div-wrap', DIV_ROWS, years, 'div');

  // 5. FFCF
  renderValTable('ffcf-wrap', FFCF_ROWS, years, 'ffcf');

  // 6. Equity captações grid (5 selects with year options + value)
  buildEqCaptacoesGrid(years);

  // After building, run calculations
  calcValuation();
}

// Imobilizado custom render — row for % depreciação above the table
function renderImobTable(years){
  const nY = years.length;
  const thSt = 'padding:7px 10px;font-size:9px;color:var(--text3);letter-spacing:0.1em;text-transform:uppercase;border-bottom:1px solid var(--border2);white-space:nowrap;';

  // Depreciation % fields (one per year)
  const depPctInputs = years.map((_,yi) =>
    `<div class="field" style="margin:0">
      <label style="font-size:9px">${years[yi].label}</label>
      <div style="display:flex;align-items:center;gap:4px">
        <input type="number" id="imob-dep-pct-${yi}" class="cost-inp"
          placeholder="20" step="1" min="0" max="100" value="20"
          style="text-align:right;flex:1" oninput="calcValuation()">
        <span style="color:var(--text3);font-size:11px">%</span>
      </div>
    </div>`
  ).join('');

  const th0   = `<th style="text-align:left;${thSt}min-width:180px">Conta</th>`;
  const thYrs = years.map(y=>`<th style="text-align:right;${thSt}min-width:110px">${y.label}</th>`).join('');

  const tbody = IMOB_ROWS.map(row => {
    const bg  = row.subtotal ? 'background:rgba(200,200,200,0.04);' : '';
    const bdr = row.subtotal ? 'border-top:1px solid var(--border2);border-bottom:1px solid var(--border2);' : 'border-bottom:1px solid var(--border)';
    const fw  = row.bold ? 'font-weight:700;' : '';
    const pl  = row.indent ? 'padding-left:18px;' : '';
    const col = row.color ? `color:${row.color};` : '';

    const cells = years.map((_,yi) => {
      const cellId = `vt-imob-${row.id}-${yi}`;
      if(row.readOnly){
        return `<td style="text-align:right;padding:6px 10px;font-size:12px;${fw}" id="${cellId}">—</td>`;
      }
      return `<td style="padding:4px 6px;text-align:right">
        <input type="number" id="${cellId}" class="cost-inp val-inp"
          placeholder="0" step="1000" style="width:100%;text-align:right"
          oninput="onValInput('imob')">
      </td>`;
    }).join('');

    return `<tr style="${bg}${bdr}">
      <td style="padding:6px 10px;font-size:11px;${pl}${fw}${col}">${row.label}</td>
      ${cells}
    </tr>`;
  }).join('');

  const wrap = document.getElementById('imob-wrap');
  if(!wrap) return;
  wrap.innerHTML = `
    <div style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:12px;margin-bottom:12px">
      <div style="font-size:9px;color:var(--text3);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:10px">
        Taxa de Depreciação por Ano (% do Saldo Bruto = Saldo Inicial + CAPEX)
      </div>
      <div style="display:grid;grid-template-columns:repeat(${nY},1fr);gap:8px">
        ${depPctInputs}
      </div>
    </div>
    <table id="tbl-imob" style="width:100%;border-collapse:collapse;min-width:700px">
      <thead><tr>${th0}${thYrs}</tr></thead>
      <tbody>${tbody}</tbody>
    </table>`;
}

// Build 5 equity captação selects
function buildEqCaptacoesGrid(years){
  const grid = document.getElementById('eq-captacoes-grid');
  if(!grid) return;
  const yearOpts = ['— Nenhum —', ...years.map(y=>y.label)];
  grid.innerHTML = Array.from({length:5},(_,i)=>`
    <div style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:10px">
      <div style="font-size:9px;color:var(--text3);text-transform:uppercase;letter-spacing:0.1em;margin-bottom:8px">Captação ${i+1}</div>
      <div class="field" style="margin:0 0 8px">
        <label style="font-size:9px">Ano</label>
        <select id="eq-ano-${i}" class="cost-inp" style="width:100%" onchange="calcValuation()">
          ${yearOpts.map((y,j)=>`<option value="${j-1}">${y}</option>`).join('')}
        </select>
      </div>
      <div class="field" style="margin:0">
        <label style="font-size:9px">Valor (R$)</label>
        <input type="number" id="eq-val-${i}" class="cost-inp" placeholder="0" step="50000"
          style="width:100%;text-align:right" oninput="calcValuation()">
      </div>
    </div>`).join('');
}

// Triggered on any input in a valuation table
function onValInput(tblId){
  calcValuation();
}

// Get value from a valuation table cell
function vGet(tableId, rowId, yi){
  return parseFloat(document.getElementById(`vt-${tableId}-${rowId}-${yi}`)?.value)||0;
}
// Set display value in a read-only cell
function vSet(tableId, rowId, yi, val, colored){
  const el = document.getElementById(`vt-${tableId}-${rowId}-${yi}`);
  if(!el) return;
  const fmt = fR(Math.abs(val),true);
  const neg = val < 0;
  const col = colored ? (neg ? '#c0504a' : 'var(--green)') : '#fff';
  el.innerHTML = neg ? `<span style="color:#c0504a">(${fmt})</span>` : `<span style="color:${col}">${fmt}</span>`;
}

function calcValuation(){
  const years   = getValYears();
  const nYears  = years.length;
  const multiplo   = parseFloat(document.getElementById('val-multiplo')?.value)||0;
  const distribPct = parseFloat(document.getElementById('val-distrib')?.value)||20;
  const debtSched  = window._debtSchedule || [];

  // ── Pull DRE data (EBITDA, impostos, LL) from buildDREAnos ──
  const p = getParams();
  const dreRows = (p && p.receita > 0) ? buildDREAnos(p) : [];
  // dreRows are indexed from 0 = projeção ano 1 (= val-anobase+1)
  // years[0..2] = realizados (manual), years[3..6] = projeções
  // We map: projected year index yi in [3..6] → dreRow index (yi-3)
  const REL_PROJ = 3; // first projected col index in years[]

  // ── Build equity captação schedule per year ──
  // equityByYear[yi] = soma de captações cujo ano selecionado === yi
  const equityByYear = Array(nYears).fill(0);
  for(let i=0; i<5; i++){
    const anoIdx = parseInt(document.getElementById(`eq-ano-${i}`)?.value ?? '-1');
    const val    = parseFloat(document.getElementById(`eq-val-${i}`)?.value)||0;
    if(anoIdx >= 0 && anoIdx < nYears) equityByYear[anoIdx] += val;
  }

  const fcfeArr = [], ffcfArr = [], labels = years.map(y=>y.label);

  for(let yi=0; yi<nYears; yi++){
    // ── A: IMOBILIZADO — depreciação = % × (SI + CAPEX) ──
    const imobSI    = vGet('imob','imob-si',   yi);
    const imobCapex = vGet('imob','imob-capex',yi);
    const depPct    = parseFloat(document.getElementById(`imob-dep-pct-${yi}`)?.value)||0;
    const imobBruto = imobSI + imobCapex;
    const imobDep   = imobBruto * depPct / 100;
    const imobSF    = imobBruto - imobDep;
    // Show computed depreciation
    vSet('imob','imob-dep',yi, imobDep, false);
    vSet('imob','imob-sf', yi, imobSF,  true);

    // ── B: FCFE — EBITDA e Impostos da DRE ──
    let dreEBITDA = 0, dreImposto = 0;
    if(yi >= REL_PROJ){
      const dreIdx = yi - REL_PROJ;
      if(dreRows[dreIdx]){
        dreEBITDA  = dreRows[dreIdx].ebitda  || 0;
        dreImposto = dreRows[dreIdx].imposto || 0;
      }
    } else {
      // Realized cols: EBITDA came from user via FCFE table — leave editable
      // But since we set readOnly:true in rows, we just read 0
    }
    vSet('fcfe','fcfe-ebitda',yi, dreEBITDA,  false);
    vSet('fcfe','fcfe-imp',   yi, dreImposto, false);
    // Show depreciation cell value for CAPEX
    vSet('fcfe','fcfe-capex', yi, -imobCapex, false);

    const fcfeCaptac = vGet('fcfe','fcfe-captac',yi);
    const fcfeAmort  = vGet('fcfe','fcfe-amort', yi);
    const fcfeTotal  = dreEBITDA - dreImposto - imobCapex + fcfeCaptac - fcfeAmort;
    vSet('fcfe','fcfe-total',yi, fcfeTotal, true);
    fcfeArr.push(fcfeTotal);

    // ── C: DIVIDENDOS — LL da DRE ──
    let dreLL = 0;
    if(yi >= REL_PROJ){
      const dreIdx = yi - REL_PROJ;
      if(dreRows[dreIdx]) dreLL = dreRows[dreIdx].liq || 0;
    }
    const divVal = Math.max(0, dreLL) * distribPct / 100;
    vSet('div','div-ll',   yi, dreLL,  false);
    const dpEl = document.getElementById(`vt-div-div-pct-${yi}`);
    if(dpEl) dpEl.textContent = distribPct.toFixed(1) + '%';
    vSet('div','div-valor',yi, divVal, true);

    // ── D: FFCF — equity per year ──
    const eqThisYear = equityByYear[yi];
    vSet('ffcf','ffcf-fcfe',   yi, fcfeTotal,   false);
    vSet('ffcf','ffcf-div',    yi, divVal,       false);
    vSet('ffcf','ffcf-equity', yi, eqThisYear,  eqThisYear>0);
    const ffcfTotal = fcfeTotal + divVal + eqThisYear;
    vSet('ffcf','ffcf-total',  yi, ffcfTotal,   true);
    ffcfArr.push(ffcfTotal);
  }

  // ── KPI Summary ──
  const lastFCFE    = fcfeArr[fcfeArr.length-1] || 0;
  const lastFFCF    = ffcfArr[ffcfArr.length-1] || 0;
  const lastImobSF  = (() => {
    const el = document.getElementById(`vt-imob-imob-sf-${nYears-1}`);
    return el ? parseFloat(el.textContent.replace(/[^0-9.-]/g,''))||0 : 0;
  })();
  const lastDreRow  = dreRows[dreRows.length-1];
  const lastEBITDA  = lastDreRow?.ebitda || 0;
  const ev = lastEBITDA * multiplo;
  const debtFinal = debtSched[debtSched.length-1]?.saldo
    || vGet('bp','emp-lp', nYears-1) || 0;
  const equityVal = ev - debtFinal;
  const totalEquity = equityByYear.reduce((a,b)=>a+b,0);

  // Store for investor panel
  const divVals = Array.from({length:nYears},(_,yi)=>{
    let ll = 0;
    if(yi >= REL_PROJ){ const di=yi-REL_PROJ; if(dreRows[di]) ll=dreRows[di].liq||0; }
    return Math.max(0,ll)*distribPct/100;
  });
  const projRows = Array.from({length:nYears},(_,yi)=>{
    let eb=0; if(yi>=REL_PROJ){const di=yi-REL_PROJ;if(dreRows[di])eb=dreRows[di].ebitda||0;}
    const evY = eb * multiplo;
    const dbt = debtSched[yi]?.saldo || vGet('bp','emp-lp',yi) || 0;
    return { label:years[yi].label, ev:evY, divida:dbt, equity:evY-dbt, dividendo:divVals[yi] };
  });
  window._valuation = {
    ev, equityVal, totalDivida:debtFinal,
    dividendos: divVals, distribPct, multiplo, projRows
  };

  const kpiEl = document.getElementById('val-kpis');
  if(kpiEl){
    const kp = (l,v,t,c='#fff')=>`
      <div style="background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:12px 14px">
        <div style="font-size:8px;color:var(--text3);text-transform:uppercase;letter-spacing:0.12em;margin-bottom:6px">${l}</div>
        <div style="font-size:19px;font-weight:700;font-family:Arial;color:${c};line-height:1">${v}</div>
        <div style="font-size:9px;color:var(--text3);margin-top:5px">${t}</div>
      </div>`;
    const G='var(--green)', R='#c0504a';
    kpiEl.innerHTML =
      kp('Enterprise Value',    multiplo>0&&lastEBITDA>0?fR(ev,true):'—',   `EBITDA × ${multiplo}×`,'#fff') +
      kp('Equity Value',        equityVal?fR(equityVal,true):'—',            'EV − Dívida', equityVal>0?G:R) +
      kp('FCFE (último ano)',   fR(lastFCFE,true), years[nYears-1].label,   lastFCFE>=0?G:R) +
      kp('FFCF (último ano)',   fR(lastFFCF,true), 'FCFE + Div + Equity',   lastFFCF>=0?G:R) +
      kp('Equity Total Captado',fR(totalEquity,true),'Soma das 5 captações', totalEquity>0?G:'#fff');
  }

  _renderFCFEChart(labels, fcfeArr);
  _renderFFCFChart(labels, ffcfArr);
}

function _renderFCFEChart(labels, data){
  const ctx = document.getElementById('ch-fcfe');
  if(!ctx) return;
  if(chFCFE){ chFCFE.destroy(); chFCFE=null; }
  chFCFE = new Chart(ctx.getContext('2d'),{
    type:'bar',
    data:{
      labels,
      datasets:[{
        label:'FCFE (R$)',
        data,
        backgroundColor: data.map(v=>v>=0?'rgba(74,158,116,0.55)':'rgba(168,72,72,0.55)'),
        borderColor:     data.map(v=>v>=0?'#4a9e74':'#a84848'),
        borderWidth:1, borderRadius:4
      }]
    },
    options:{...COPTS, plugins:{...COPTS.plugins, legend:{display:false}}}
  });
}

function _renderFFCFChart(labels, data){
  const ctx = document.getElementById('ch-ffcf');
  if(!ctx) return;
  if(chFFCF){ chFFCF.destroy(); chFFCF=null; }
  chFFCF = new Chart(ctx.getContext('2d'),{
    type:'bar',
    data:{
      labels,
      datasets:[{
        label:'FFCF (R$)',
        data,
        backgroundColor: data.map(v=>v>=0?'rgba(200,200,200,0.35)':'rgba(168,72,72,0.55)'),
        borderColor:     data.map(v=>v>=0?'rgba(200,200,200,0.8)':'#a84848'),
        borderWidth:1, borderRadius:4
      }]
    },
    options:{...COPTS, plugins:{...COPTS.plugins, legend:{display:false}}}
  });
}

// Legacy compatibility stubs
function setValMethod(m){ /* no-op */ }
// ch-val-equity kept for investor panel compat
let chValEquity = null;

// Init
setFMode('auto');
renderPF();
updateCostTotals();
// Inicializar novas abas
setTimeout(()=>{ 
  calcReceita(); 
  calcCustos(); 
  syncImpostos(); 
  updateCurvaVendas();
  buildInflacaoGrid();
  buildDREHistorico();
  // Sync p-receita from SPE cards on first load
  let tot=0;
  for(let n=1;n<=4;n++){
    if(document.getElementById('spe-rec-ativa-'+n)?.checked){
      const qty=parseFloat(document.getElementById('spe-rec-qty-'+n)?.value)||0;
      const val=parseFloat(document.getElementById('spe-rec-val-'+n)?.value)||0;
      const pen=parseFloat(document.getElementById('spe-rec-pen-'+n)?.value)||100;
      tot += qty*val*pen/100;
    }
  }
  const pr=document.getElementById('p-receita');
  if(pr&&tot>0) pr.value=tot.toFixed(2);
}, 150);
</script>
</body>
</html>
