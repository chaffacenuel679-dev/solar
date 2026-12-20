<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SOLARA – Projet de création d'entreprise photovoltaïque</title>
<meta name="claude:search" content="Projet de création d'entreprise SOLARA à Lokossa (Bénin) : vente, installation et maintenance d'équipements solaires photovoltaïques. La page présente l'entreprise, ses objectifs, un organigramme cliquable, ses activités, un simulateur de dimensionnement, des prix indicatifs du marché béninois, les problèmes, les solutions et les perspectives.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@500;600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --sun:#F4A51C; --sun-2:#FFC94A; --sun-soft:#FFF4DC;
  --ink:#0C1B33; --ink-2:#33415C; --muted:#5B6B82;
  --bg:#FBFAF7; --card:#FFFFFF; --line:#E6E2D8;
  --green:#1F8A5B; --green-soft:#E3F4EC; --red:#C2413A; --red-soft:#FBE9E7;
  --navy:#0C1B33; --shadow:0 10px 30px rgba(12,27,51,.08);
  --radius:18px;
}
[data-theme="dark"]{
  --ink:#F2EEE6; --ink-2:#D3CCBF; --muted:#A49C8F;
  --bg:#0E1320; --card:#161D2E; --line:#283149;
  --sun-soft:#2A2414; --green-soft:#12291F; --red-soft:#2E1717;
  --shadow:0 10px 30px rgba(0,0,0,.35);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:Inter,system-ui,sans-serif;color:var(--ink);background:var(--bg);line-height:1.6;font-size:16.5px}
h1,h2,h3,h4{font-family:Sora,Inter,sans-serif;line-height:1.2;margin:0 0 .5em}
h2{font-size:clamp(1.7rem,3.2vw,2.5rem);letter-spacing:-.01em}
h3{font-size:1.25rem}
p{margin:0 0 1em}
a{color:inherit}
img{max-width:100%;display:block}
.wrap{max-width:1160px;margin:0 auto;padding:0 22px}
section{padding:84px 0;scroll-margin-top:64px}
.eyebrow{display:inline-block;font:600 .8rem/1 Sora,sans-serif;letter-spacing:.14em;text-transform:uppercase;color:var(--sun);margin-bottom:14px}
.lead{font-size:1.12rem;color:var(--ink-2);max-width:760px}
.muted{color:var(--muted)}
.note{font-size:.88rem;color:var(--muted)}

/* nav */
.nav{position:sticky;top:0;z-index:50;background:color-mix(in srgb,var(--bg) 86%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
.nav .wrap{display:flex;align-items:center;gap:18px;height:62px}
.logo{display:flex;align-items:center;gap:9px;font:800 1.15rem Sora,sans-serif;text-decoration:none;letter-spacing:.04em}
.logo svg{width:28px;height:28px}
.nav ul{display:flex;gap:4px;list-style:none;margin:0 0 0 auto;padding:0;overflow-x:auto;scrollbar-width:none}
.nav ul::-webkit-scrollbar{display:none}
.nav ul a{display:block;padding:10px 11px;border-radius:10px;text-decoration:none;font-size:.9rem;color:var(--ink-2);white-space:nowrap}
.nav ul a:hover,.nav ul a.on{background:var(--sun-soft);color:var(--ink)}
.theme{min-width:44px;height:44px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer;display:grid;place-items:center}
.theme svg{width:20px;height:20px}
@media (max-width:860px){.nav ul{display:none}.theme{margin-left:auto}}

/* hero */
.hero{position:relative;min-height:min(88vh,760px);display:flex;align-items:flex-end;color:#fff;padding:0;overflow:hidden}
.hero img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;transform:scale(1.04);animation:zoom 18s ease-out forwards}
@keyframes zoom{to{transform:scale(1)}}
.hero:after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(8,16,30,.15) 0%,rgba(8,16,30,.35) 40%,rgba(8,16,30,.88) 100%)}
.hero .wrap{position:relative;z-index:2;padding-bottom:56px;padding-top:120px;width:100%}
.hero .tag{display:inline-flex;align-items:center;gap:8px;background:rgba(255,255,255,.14);border:1px solid rgba(255,255,255,.28);padding:7px 14px;border-radius:99px;font-size:.88rem;backdrop-filter:blur(6px)}
.hero h1{font-size:clamp(3rem,9vw,6.6rem);letter-spacing:.02em;margin:18px 0 6px;font-weight:800}
.hero h1 span{color:var(--sun-2)}
.hero p.sub{font-size:clamp(1.1rem,2.2vw,1.45rem);max-width:640px;color:#EDEBE6}
.cta{display:flex;gap:12px;flex-wrap:wrap;margin-top:24px}
.btn{display:inline-flex;align-items:center;gap:8px;min-height:48px;padding:0 22px;border-radius:14px;font:600 1rem Sora,sans-serif;text-decoration:none;border:0;cursor:pointer}
.btn.pri{background:var(--sun);color:#1b1404}
.btn.pri:hover{background:var(--sun-2)}
.btn.ghost{background:rgba(255,255,255,.12);color:#fff;border:1px solid rgba(255,255,255,.35)}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-top:42px}
.stat{background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);border-radius:16px;padding:16px 18px;backdrop-filter:blur(8px)}
.stat b{display:block;font:800 clamp(1.6rem,3.6vw,2.4rem) Sora,sans-serif;color:var(--sun-2)}
.stat small{font-size:.88rem;color:#E4E1DA}
.hero .credit{position:absolute;right:14px;bottom:10px;z-index:3;font-size:.72rem;color:rgba(255,255,255,.7)}
@media (max-width:760px){.stats{grid-template-columns:repeat(2,1fr)}}

/* generic cards */
.grid{display:grid;gap:18px}
.g2{grid-template-columns:repeat(2,1fr)}.g3{grid-template-columns:repeat(3,1fr)}.g4{grid-template-columns:repeat(4,1fr)}
@media (max-width:900px){.g3,.g4{grid-template-columns:repeat(2,1fr)}}
@media (max-width:620px){.g2,.g3,.g4{grid-template-columns:1fr}}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);padding:24px;box-shadow:var(--shadow)}
.card h3{margin-bottom:.35em}
.ico{width:52px;height:52px;border-radius:14px;background:var(--sun-soft);display:grid;place-items:center;margin-bottom:14px;color:var(--sun)}
.ico svg{width:30px;height:30px;stroke:currentColor;fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.band{background:var(--navy);color:#F3EFE7}
.band .lead,.band .muted{color:#C9C3B6}
.band .card{background:#14233F;border-color:#22345A;color:#F3EFE7;box-shadow:none}
.band .card p{color:#CFC9BC}
.soft{background:var(--sun-soft)}
[data-theme="dark"] .band{background:#0A0F1A}

/* split with photo */
.split{display:grid;grid-template-columns:1.05fr .95fr;gap:44px;align-items:center}
.split.rev{grid-template-columns:.95fr 1.05fr}
.split.rev .ph{order:-1}
@media (max-width:900px){.split,.split.rev{grid-template-columns:1fr}.split.rev .ph{order:0}}
figure{margin:0}
.ph{position:relative;border-radius:22px;overflow:hidden;box-shadow:var(--shadow)}
.ph img{width:100%;height:100%;object-fit:cover;aspect-ratio:4/3}
.ph figcaption{position:absolute;left:0;right:0;bottom:0;padding:28px 16px 12px;background:linear-gradient(transparent,rgba(0,0,0,.75));color:#fff;font-size:.88rem}

/* facts */
.facts{display:grid;gap:10px;margin-top:18px}
.fact{display:grid;grid-template-columns:170px 1fr;gap:14px;padding:14px 0;border-bottom:1px solid var(--line)}
.fact b{font-family:Sora,sans-serif;font-weight:600}
@media (max-width:560px){.fact{grid-template-columns:1fr;gap:2px}}
.hypo{display:inline-block;font-size:.72rem;background:var(--sun-soft);color:var(--ink);border:1px solid var(--sun);padding:1px 8px;border-radius:99px;margin-left:6px;vertical-align:middle}

/* people */
.people .card{transition:transform .25s ease,box-shadow .25s ease}
.people .card:hover{transform:translateY(-4px)}
.people .need{font-size:.9rem;color:var(--muted);margin:0}
.chiplist{display:flex;flex-wrap:wrap;gap:6px;margin-top:12px}
.chip{font-size:.8rem;background:var(--sun-soft);border-radius:99px;padding:3px 10px}

/* how it works diagram */
.flow{background:var(--card);border:1px solid var(--line);border-radius:22px;padding:22px;box-shadow:var(--shadow)}
.flow svg{width:100%;height:auto;display:block}
.node{cursor:pointer}
.node rect{fill:var(--card);stroke:var(--line);stroke-width:2;transition:stroke .2s,fill .2s}
.node.on rect,.node:hover rect{stroke:var(--sun);fill:var(--sun-soft)}
.node text{fill:var(--ink);font:600 15px Sora,sans-serif}
.node .pic{stroke:var(--ink);fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.node .pic .f{fill:var(--sun);stroke:none}
.wire{stroke:var(--sun);stroke-width:4;fill:none;stroke-dasharray:10 9;animation:flow 1.2s linear infinite}
@keyframes flow{to{stroke-dashoffset:-19}}
.flowinfo{margin-top:16px;padding:16px 18px;border-radius:14px;background:var(--sun-soft);min-height:84px}
.flowinfo b{font-family:Sora,sans-serif}
.nodebtns{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}
.nodebtns button{min-height:44px;padding:0 14px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:500 .92rem Inter,sans-serif;cursor:pointer}
.nodebtns button.on{border-color:var(--sun);background:var(--sun-soft)}

/* objectives */
.goal{display:flex;gap:14px;align-items:flex-start}
.goal .n{flex:0 0 40px;height:40px;border-radius:12px;background:var(--sun);color:#1b1404;font:800 1rem Sora,sans-serif;display:grid;place-items:center}
.mission{font:600 clamp(1.2rem,2.4vw,1.6rem)/1.45 Sora,sans-serif;max-width:860px}
.mission em{font-style:normal;color:var(--sun-2)}

/* org chart */
.org{display:grid;gap:26px;justify-items:center;margin-top:30px}
.org .lvl{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;position:relative}
.org button.pos{min-height:56px;min-width:170px;padding:10px 16px;border-radius:14px;border:2px solid var(--line);background:var(--card);color:var(--ink);font:600 .95rem Sora,sans-serif;cursor:pointer;box-shadow:var(--shadow);transition:border-color .2s,transform .2s}
.org button.pos:hover{transform:translateY(-2px)}
.org button.pos.on{border-color:var(--sun);background:var(--sun-soft)}
.org button.dg{background:var(--navy);color:#fff;border-color:var(--navy);min-width:230px}
.org button.dg.on{background:var(--sun);color:#1b1404;border-color:var(--sun)}
.org .stem{width:2px;height:26px;background:var(--line);margin:-26px auto 0}
.orgline{height:2px;background:var(--line);width:min(900px,90%);margin:-14px auto -12px}
.orgpanel{margin-top:26px;background:var(--card);border:1px solid var(--line);border-left:5px solid var(--sun);border-radius:16px;padding:20px 22px;box-shadow:var(--shadow)}
.orgpanel h3{margin-bottom:.3em}
.orgpanel ul{margin:.4em 0 0;padding-left:20px}

/* tabs */
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:26px 0 20px}
.tabs button{min-height:46px;padding:0 18px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:600 .95rem Sora,sans-serif;cursor:pointer}
.tabs button[aria-selected="true"]{background:var(--sun);border-color:var(--sun);color:#1b1404}
.panel[hidden]{display:none}
.panel ul{padding-left:20px;margin:0}
.panel li{margin-bottom:.6em}
.steps{counter-reset:s;list-style:none;padding:0!important;display:grid;gap:12px}
.steps li{counter-increment:s;display:grid;grid-template-columns:46px 1fr;gap:12px;align-items:start;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px}
.steps li:before{content:counter(s);width:46px;height:46px;border-radius:12px;background:var(--sun-soft);color:var(--ink);display:grid;place-items:center;font:800 1.1rem Sora,sans-serif}

/* simulator */
.sim{display:grid;grid-template-columns:1.25fr .75fr;gap:22px;align-items:start}
@media (max-width:900px){.sim{grid-template-columns:1fr}}
.apps{display:grid;gap:8px}
.app{display:grid;grid-template-columns:28px 1fr 84px 84px 84px;gap:10px;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:12px;padding:8px 12px}
.app.head{background:transparent;border:0;font-size:.8rem;color:var(--muted);padding:0 12px}
.app input[type=checkbox]{width:22px;height:22px;accent-color:var(--sun)}
.app input[type=number]{width:100%;min-height:40px;border:1px solid var(--line);border-radius:10px;padding:0 8px;background:var(--bg);color:var(--ink);font:500 .95rem Inter}
.app label{font-size:.95rem}
@media (max-width:560px){.app{grid-template-columns:26px 1fr 62px 62px 62px;gap:6px;padding:8px}}
.result{position:sticky;top:80px;background:var(--navy);color:#F3EFE7;border-radius:20px;padding:22px}
[data-theme="dark"] .result{background:#1B2640}
.result h3{color:#fff}
.rrow{display:flex;justify-content:space-between;gap:12px;padding:10px 0;border-bottom:1px solid rgba(255,255,255,.12)}
.rrow span{color:#C9C3B6;font-size:.92rem}
.rrow b{font:700 1.15rem Sora,sans-serif;color:var(--sun-2);text-align:right}
.opts{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:14px 0 4px}
.opts label{font-size:.82rem;color:#C9C3B6;display:grid;gap:4px}
.opts select{min-height:42px;border-radius:10px;border:1px solid #33456B;background:#14233F;color:#fff;padding:0 8px;font:500 .92rem Inter}

/* prices */
.filters{display:flex;gap:8px;flex-wrap:wrap;margin:18px 0}
.filters button{min-height:42px;padding:0 15px;border-radius:99px;border:1px solid var(--line);background:var(--card);color:var(--ink);font:500 .9rem Inter;cursor:pointer}
.filters button.on{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.tablewrap{overflow-x:auto;border:1px solid var(--line);border-radius:16px;background:var(--card)}
table{width:100%;border-collapse:collapse;font-size:.95rem}
th,td{text-align:left;padding:12px 14px;border-bottom:1px solid var(--line);vertical-align:top}
th{font:600 .82rem Sora,sans-serif;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);background:var(--bg)}
td.p{font:700 1rem Sora,sans-serif;white-space:nowrap}
tr:last-child td{border-bottom:0}
.src{font-size:.82rem;color:var(--muted)}
.tarifs{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-top:18px}
@media (max-width:760px){.tarifs{grid-template-columns:repeat(2,1fr)}}
.tarif{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px}
.tarif b{display:block;font:800 1.5rem Sora,sans-serif;color:var(--sun)}
.tarif span{font-size:.86rem;color:var(--muted)}

/* packs */
.pack{position:relative;overflow:hidden}
.pack .tagp{position:absolute;top:16px;right:16px;font-size:.75rem;background:var(--green-soft);color:var(--green);padding:3px 10px;border-radius:99px;font-weight:600}
.pack ul{padding-left:18px;margin:.6em 0 0;font-size:.93rem}

/* accordions */
details{background:var(--card);border:1px solid var(--line);border-radius:14px;margin-bottom:10px;overflow:hidden}
summary{list-style:none;cursor:pointer;padding:16px 18px;display:flex;align-items:center;gap:12px;font:600 1.02rem Sora,sans-serif;min-height:56px}
summary::-webkit-details-marker{display:none}
summary .b{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;flex:0 0 34px;font-size:.85rem;font-weight:800}
.pb summary .b{background:var(--red-soft);color:var(--red)}
.sol summary .b{background:var(--green-soft);color:var(--green)}
summary:after{content:"+";margin-left:auto;font-size:1.4rem;color:var(--muted);transition:transform .2s}
details[open] summary:after{transform:rotate(45deg)}
details .in{padding:0 18px 16px 64px}
details .in ul{margin:0;padding-left:18px}
details .in li{margin-bottom:.45em}
.pair{display:grid;grid-template-columns:1fr 1fr;gap:22px}
@media (max-width:900px){.pair{grid-template-columns:1fr}}
.colhead{display:flex;align-items:center;gap:10px;margin-bottom:14px;font:700 1.1rem Sora,sans-serif}
.dot{width:12px;height:12px;border-radius:99px}

/* timeline perspectives */
.horizon{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;position:relative}
@media (max-width:900px){.horizon{grid-template-columns:1fr}}
.horizon .card{border-top:5px solid var(--sun)}
.horizon .card:nth-child(2){border-top-color:#E07B24}
.horizon .card:nth-child(3){border-top-color:var(--green)}
.horizon ul{padding-left:18px;margin:.5em 0 0}
.when{font-size:.8rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.08em}

/* gallery */
.gal{display:flex;gap:16px;overflow-x:auto;scroll-snap-type:x mandatory;scroll-behavior:smooth;padding-bottom:8px;scrollbar-width:thin}
.gal figure{flex:0 0 min(78%,560px);scroll-snap-align:start;border-radius:18px;overflow:hidden;position:relative;background:#000}
.gal img{width:100%;height:380px;object-fit:cover}
.gal figcaption{position:absolute;left:0;right:0;bottom:0;padding:30px 16px 14px;background:linear-gradient(transparent,rgba(0,0,0,.78));color:#fff;font-size:.92rem}
.galnav{display:flex;gap:10px;justify-content:flex-end;margin-top:12px}
.galnav button{width:48px;height:48px;border-radius:14px;border:1px solid var(--line);background:var(--card);color:var(--ink);font-size:1.2rem;cursor:pointer}

/* conclusion */
.concl{position:relative;color:#fff;overflow:hidden}
.concl img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.concl:after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,rgba(8,16,30,.92) 0%,rgba(8,16,30,.78) 55%,rgba(8,16,30,.45) 100%)}
.concl .wrap{position:relative;z-index:2}
.concl p{color:#E6E2DA;max-width:720px}
.concl h2 span{color:var(--sun-2)}

footer{padding:48px 0;border-top:1px solid var(--line);font-size:.88rem;color:var(--muted)}
footer h4{color:var(--ink);font-size:1rem;margin-top:1.4em}
footer ul{padding-left:18px}
footer a{word-break:break-all}

/* reveal */
.js .reveal{opacity:0;transform:translateY(24px);transition:opacity .7s ease,transform .7s ease}
.js .reveal.seen{opacity:1;transform:none}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  .hero img{animation:none;transform:none}
  .wire{animation:none}
  .js .reveal{opacity:1;transform:none;transition:none}
  .people .card,.org button.pos{transition:none}
  .gal{scroll-behavior:auto}
}
</style>
</head>
<body>

<nav class="nav" aria-label="Navigation principale">
  <div class="wrap">
    <a class="logo" href="#top">
      <svg viewBox="0 0 32 32" aria-hidden="true"><circle cx="16" cy="16" r="7" fill="#F4A51C"/><g stroke="#F4A51C" stroke-width="2.4" stroke-linecap="round"><path d="M16 2v4M16 26v4M2 16h4M26 16h4M6 6l2.8 2.8M23.2 23.2 26 26M6 26l2.8-2.8M23.2 8.8 26 6"/></g></svg>
      SOLARA
    </a>
    <ul>
      <li><a href="#intro">Introduction</a></li>
      <li><a href="#entreprise">L'entreprise</a></li>
      <li><a href="#organigramme">Organigramme</a></li>
      <li><a href="#activites">Activités</a></li>
      <li><a href="#simulateur">Simulateur</a></li>
      <li><a href="#prix">Prix</a></li>
      <li><a href="#problemes">Problèmes &amp; solutions</a></li>
      <li><a href="#perspectives">Perspectives</a></li>
    </ul>
    <button class="theme" id="themeBtn" aria-label="Changer de thème clair ou sombre">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4.5"/><path d="M12 2v2M12 20v2M2 12h2M20 12h2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/></svg>
    </button>
  </div>
</nav>

<header class="hero" id="top">
  <img src="img/techniciens.jpg" alt="Techniciens en harnais fixant les rails de panneaux solaires sur un toit">
  <div class="wrap">
    <span class="tag">Projet de création d'entreprise · Lokossa, Bénin</span>
    <h1>SOLA<span>RA</span></h1>
    <p class="sub">Vente, installation et maintenance d'équipements solaires photovoltaïques pour les ménages, les commerces, les écoles, les centres de santé et les agriculteurs.</p>
    <div class="cta">
      <a class="btn pri" href="#simulateur">Calculer une installation</a>
      <a class="btn ghost" href="#entreprise">Découvrir l'entreprise</a>
    </div>
    <div class="stats" aria-label="Chiffres clés de l'accès à l'électricité au Bénin">
      <div class="stat"><b data-count="42.57" data-dec="2">42,57 %</b><small>des Béninois ont accès à l'électricité (2024)</small></div>
      <div class="stat"><b data-count="71.2" data-dec="1">71,2 %</b><small>en ville (2024)</small></div>
      <div class="stat"><b data-count="13.1" data-dec="1">13,1 %</b><small>en zone rurale (2024)</small></div>
      <div class="stat"><b data-count="70" data-dec="0">70 %</b><small>des ménages visés en 2030</small></div>
    </div>
  </div>
  <span class="credit">Photo : SAgbley, CC BY-SA 4.0</span>
</header>

<!-- INTRODUCTION -->
<section id="intro">
  <div class="wrap">
    <span class="eyebrow">Introduction</span>
    <h2>Un besoin réel, une ressource gratuite</h2>
    <p class="lead">Au Bénin, une grande partie de la population n'a pas encore accès à l'électricité, surtout en zone rurale. Ceux qui sont raccordés au réseau de la SBEE (Société Béninoise d'Énergie Électrique) subissent encore des coupures et des factures élevées. Dans le même temps, le pays reçoit un fort ensoleillement toute l'année. C'est le point de départ du projet SOLARA.</p>

    <div class="grid g3 reveal" style="margin-top:30px">
      <div class="card">
        <div class="ico"><svg viewBox="0 0 24 24"><path d="M3 12h4l3-8 4 16 3-8h4"/></svg></div>
        <h3>Absence de réseau</h3>
        <p class="muted">Beaucoup de villages ne sont pas encore raccordés.</p>
      </div>
      <div class="card">
        <div class="ico"><svg viewBox="0 0 24 24"><path d="M13 2 4 14h7l-1 8 9-12h-7z"/></svg></div>
        <h3>Instabilité</h3>
        <p class="muted">Là où le réseau existe, les coupures font perdre du temps et de l'argent aux commerces.</p>
      </div>
      <div class="card">
        <div class="ico"><svg viewBox="0 0 24 24"><rect x="3" y="8" width="13" height="11" rx="2"/><path d="M16 11h3l2 3v5h-5M7 8V5h5v3M8 13h5"/></svg></div>
        <h3>Coût du groupe électrogène</h3>
        <p class="muted">Carburant cher, bruit et pollution.</p>
      </div>
    </div>

    <div class="card reveal" style="margin-top:22px;border-left:5px solid var(--sun)">
      <p style="margin:0"><b>Question centrale :</b> comment fournir aux ménages, commerces et institutions une électricité fiable, durable et accessible, là où le réseau est absent ou insuffisant ?</p>
    </div>

    <div class="split" style="margin-top:56px">
      <div class="reveal">
        <h3>Pourquoi l'électricité compte</h3>
        <ul>
          <li><b>Ménages :</b> éclairage, conservation des aliments, recharge des téléphones, télévision.</li>
          <li><b>Éducation :</b> les élèves peuvent étudier le soir, les écoles peuvent utiliser des ordinateurs.</li>
          <li><b>Santé :</b> les centres de santé conservent les vaccins au froid et éclairent les salles de soins.</li>
          <li><b>Économie :</b> soudure, menuiserie, couture, moulins, salons de coiffure, boutiques et cybercafés dépendent du courant.</li>
        </ul>
        <h3 style="margin-top:1.2em">Le projet en une phrase</h3>
        <p>SOLARA est une entreprise spécialisée dans la vente et l'installation d'équipements solaires photovoltaïques, avec un service de maintenance. Elle accompagne le client de l'étude de ses besoins jusqu'à l'entretien de son installation.</p>
        <p class="muted">Plan : l'entreprise (identité, objectifs, organisation, activités), puis les problèmes et les solutions, enfin les perspectives et la conclusion.</p>
      </div>
      <figure class="ph reveal">
        <img src="img/village.jpg" alt="Château d'eau alimenté par des panneaux solaires, avec des villageois rassemblés autour">
        <figcaption>Le solaire au service d'un village : pompage et eau potable. Photo : Wikimedia Commons, CC0</figcaption>
      </figure>
    </div>
  </div>
</section>

<!-- WHO -->
<section class="soft" id="pour-qui">
  <div class="wrap">
    <span class="eyebrow">Les personnes concernées</span>
    <h2>Pour qui travaille SOLARA ?</h2>
    <p class="lead">Chaque client a un besoin différent. SOLARA part toujours de ce besoin pour proposer la bonne installation.</p>
    <div class="grid g3 people" style="margin-top:28px">
      <div class="card reveal">
        <div class="ico"><svg viewBox="0 0 24 24"><path d="M3 11 12 4l9 7"/><path d="M5 10v10h14V10"/><path d="M10 20v-6h4v6"/></svg></div>
        <h3>Ménages</h3>
        <p class="need">En zone rurale non raccordée, ou en ville comme secours pendant les coupures.</p>
        <div class="chiplist"><span class="chip">Éclairage</span><span class="chip">Téléphones</span><span class="chip">TV</span><span class="chip">Ventilateur</span></div>
      </div>
      <div class="card reveal">
        <div class="ico"><svg viewBox="0 0 24 24"><path d="M3 9l2-5h14l2 5"/><path d="M3 9h18v2a3 3 0 0 1-6 0 3 3 0 0 1-6 0 3 3 0 0 1-6 0z"/><path d="M5 13v7h14v-7"/></svg></div>
        <h3>Commerçants et artisans</h3>
        <p class="need">Boutiques, cybercafés, salons de coiffure, ateliers de couture ou de soudure légère.</p>
        <div class="chiplist"><span class="chip">Réfrigérateur</span><span class="chip">Tondeuse</span><span class="chip">Ordinateurs</span></div>
      </div>
      <div class="card reveal">
        <div class="ico"><svg viewBox="0 0 24 24"><path d="M12 3c3 4 6 7.5 6 11a6 6 0 0 1-12 0c0-3.5 3-7 6-11z"/><path d="M9 15a3 3 0 0 0 3 3"/></svg></div>
        <h3>Agriculteurs</h3>
        <p class="need">Pompage solaire pour l'irrigation des cultures et l'abreuvement du bétail.</p>
        <div class="chiplist"><span class="chip">Pompe</span><span class="chip">Irrigation</span><span class="chip">Forage</span></div>
      </div>
      <div class="card reveal">
        <div class="ico"><svg viewBox="0 0 24 24"><path d="M2 9l10-5 10 5-10 5z"/><path d="M6 11v5c3 2 9 2 12 0v-5"/><path d="M22 9v6"/></svg></div>
        <h3>Écoles</h3>
        <p class="need">Salles éclairées pour les cours du soir et salle informatique.</p>
        <div class="chiplist"><span class="chip">Éclairage</span><span class="chip">Ordinateurs</span><span class="chip">Vidéoprojecteur</span></div>
      </div>
      <div class="card reveal">
        <div class="ico"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="4"/><path d="M12 8v8M8 12h8"/></svg></div>
        <h3>Centres de santé</h3>
        <p class="need">Froid pour les vaccins et lumière fiable dans les salles de soins, même la nuit.</p>
        <div class="chiplist"><span class="chip">Réfrigérateur vaccins</span><span class="chip">Éclairage</span></div>
      </div>
      <div class="card reveal">
        <div class="ico"><svg viewBox="0 0 24 24"><path d="M12 22V9"/><path d="M8 22h8"/><path d="M12 9c0-3 2-5 6-5"/><rect x="15" y="3" width="6" height="3" rx="1"/></svg></div>
        <h3>Mairies et ONG</h3>
        <p class="need">Lampadaires solaires dans les rues et équipement de villages entiers.</p>
        <div class="chiplist"><span class="chip">Lampadaires</span><span class="chip">Mini-réseaux</span><span class="chip">Lieux de culte</span></div>
      </div>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section id="fonctionnement">
  <div class="wrap">
    <span class="eyebrow">Le domaine</span>
    <h2>Comment marche une installation solaire ?</h2>
    <p class="lead">Un système photovoltaïque transforme directement la lumière du soleil en électricité. Touchez chaque élément pour voir son rôle.</p>
    <div class="split" style="margin-top:28px;align-items:start">
      <div class="flow reveal">
        <svg viewBox="0 0 720 300" role="img" aria-label="Schéma : panneau, régulateur, batterie, onduleur, appareils">
          <path class="wire" d="M138 110 H222"/>
          <path class="wire" d="M318 110 H402"/>
          <path class="wire" d="M450 165 V205"/>
          <path class="wire" d="M498 110 H582"/>
          <g class="node" data-k="0" tabindex="-1">
            <rect x="20" y="50" width="118" height="120" rx="16"/>
            <g class="pic" transform="translate(44 66)"><circle class="f" cx="60" cy="6" r="9"/><path d="M8 52 L20 20 H62 L74 52 Z M14 36 H68 M41 20 V52"/></g>
            <text x="79" y="155" text-anchor="middle">Panneau</text>
          </g>
          <g class="node" data-k="1">
            <rect x="222" y="50" width="96" height="120" rx="16"/>
            <g class="pic" transform="translate(246 70)"><rect x="2" y="2" width="44" height="52" rx="6"/><rect class="f" x="10" y="10" width="28" height="12" rx="2"/><circle cx="16" cy="38" r="4"/><circle cx="32" cy="38" r="4"/></g>
            <text x="270" y="155" text-anchor="middle">Régulateur</text>
          </g>
          <g class="node" data-k="2">
            <rect x="394" y="205" width="112" height="86" rx="16"/>
            <g class="pic" transform="translate(424 216)"><rect x="2" y="8" width="48" height="30" rx="4"/><path d="M12 8V3h8v5M32 8V3h8v5M10 23h8M14 19v8M34 23h8"/></g>
            <text x="450" y="278" text-anchor="middle">Batterie</text>
          </g>
          <g class="node" data-k="3">
            <rect x="402" y="50" width="96" height="120" rx="16"/>
            <g class="pic" transform="translate(426 70)"><rect x="2" y="2" width="44" height="52" rx="6"/><path d="M10 26 q5 -10 10 0 t10 0 t10 0"/><path class="f" d="M20 40h8l-3 6z"/></g>
            <text x="450" y="155" text-anchor="middle">Onduleur</text>
          </g>
          <g class="node" data-k="4">
            <rect x="582" y="50" width="118" height="120" rx="16"/>
            <g class="pic" transform="translate(612 68)"><path d="M14 4a12 12 0 0 1 8 21v6h-16v-6a12 12 0 0 1 8-21z"/><path d="M8 35h12"/><rect x="34" y="10" width="22" height="34" rx="4"/><path d="M40 18h10"/></g>
            <text x="641" y="155" text-anchor="middle">Appareils</text>
          </g>
        </svg>
        <div class="nodebtns" role="tablist" aria-label="Éléments du système">
          <button data-k="0" class="on">Panneau solaire</button>
          <button data-k="1">Régulateur</button>
          <button data-k="2">Batterie</button>
          <button data-k="3">Onduleur</button>
          <button data-k="4">Appareils</button>
        </div>
        <div class="flowinfo" id="flowInfo" aria-live="polite"></div>
      </div>
      <figure class="ph reveal">
        <img src="img/onduleur-batterie.jpg" alt="Onduleur hybride 5 kW fixé au mur au-dessus d'une batterie lithium de 5,8 kWh et d'un coffret de disjoncteurs" style="aspect-ratio:3/4">
        <figcaption>Onduleur hybride, batterie lithium et coffret de protection posés au mur. Photo : Wikimedia Commons, CC BY-SA 4.0</figcaption>
      </figure>
    </div>
    <p class="note" style="margin-top:18px">Avantages : aucune facture de carburant, pas de bruit, installation possible partout, extension facile en ajoutant des panneaux ou des batteries.</p>
  </div>
</section>

<!-- 1. PRESENTATION -->
<section class="soft" id="entreprise">
  <div class="wrap">
    <span class="eyebrow">I. Présentation · 1</span>
    <h2>Présentation générale de l'entreprise</h2>
    <div class="split rev" style="margin-top:20px">
      <div class="reveal">
        <div class="facts">
          <div class="fact"><b>Dénomination</b><span>SOLARA</span></div>
          <div class="fact"><b>Domaine</b><span>Entreprise commerciale et de services dans le secteur des énergies renouvelables (solaire photovoltaïque).</span></div>
          <div class="fact"><b>Localisation</b><span>Siège à Lokossa (département du Mono). <span class="hypo">hypothèse</span></span></div>
          <div class="fact"><b>Zone d'intervention</b><span>Mono et Couffo au démarrage, puis extension progressive aux autres départements du Bénin.</span></div>
          <div class="fact"><b>Statut juridique</b><span>SARL (droit OHADA). La responsabilité des associés est limitée à leurs apports, ce qui rassure fournisseurs et banques. <span class="hypo">hypothèse</span></span></div>
        </div>
        <p style="margin-top:18px">SOLARA achète des équipements photovoltaïques auprès de fournisseurs fiables, les revend aux particuliers et aux professionnels, puis les installe chez eux. Chaque installation est précédée d'une étude des besoins et suivie d'un service après-vente.</p>
      </div>
      <figure class="ph reveal">
        <img src="img/coffrets.jpg" alt="Coffret onduleur et coffret de commande de pompe installés sous des panneaux solaires">
        <figcaption>Coffrets onduleur et commande de pompe sous les panneaux. Photo : Wikimedia Commons, CC BY-SA 4.0</figcaption>
      </figure>
    </div>

    <div class="grid g2" style="margin-top:34px">
      <div class="card reveal">
        <h3>Produits</h3>
        <div class="chiplist">
          <span class="chip">Panneaux solaires</span><span class="chip">Batteries solaires</span><span class="chip">Onduleurs</span><span class="chip">Régulateurs de charge</span><span class="chip">Kits solaires prêts à l'emploi</span><span class="chip">Lampadaires solaires</span><span class="chip">Câbles, disjoncteurs, supports</span>
        </div>
      </div>
      <div class="card reveal">
        <h3>Services</h3>
        <div class="chiplist">
          <span class="chip">Étude des besoins</span><span class="chip">Dimensionnement</span><span class="chip">Installation et mise en service</span><span class="chip">Entretien</span><span class="chip">Dépannage</span><span class="chip">Remplacement de pièces</span><span class="chip">Conseil et formation</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- 2. OBJECTIFS -->
<section class="band" id="objectifs">
  <div class="wrap">
    <span class="eyebrow">2 · Objectifs</span>
    <h2>Ce que SOLARA veut atteindre</h2>
    <p class="mission reveal">Mission : fournir aux populations du Bénin une électricité solaire <em>fiable, durable et à un coût accessible</em>, grâce à des équipements de qualité et un service technique de proximité.</p>
    <div class="grid g2" style="margin-top:34px">
      <div class="card goal reveal"><span class="n">1</span><div><h3>Vendre des panneaux solaires</h3><p>Des puissances adaptées à chaque budget.</p></div></div>
      <div class="card goal reveal"><span class="n">2</span><div><h3>Commercialiser batteries, onduleurs, régulateurs</h3><p>Tout en stock pour livrer un système complet.</p></div></div>
      <div class="card goal reveal"><span class="n">3</span><div><h3>Installer des systèmes photovoltaïques</h3><p>Des installations propres, sûres et conformes aux règles de l'art.</p></div></div>
      <div class="card goal reveal"><span class="n">4</span><div><h3>Entretenir et maintenir</h3><p>Visites régulières et intervention rapide en cas de panne.</p></div></div>
      <div class="card goal reveal"><span class="n">5</span><div><h3>Développer la clientèle</h3><p>Gagner de nouveaux clients chaque année et garder les anciens.</p></div></div>
      <div class="card goal reveal"><span class="n">6</span><div><h3>Promouvoir les énergies renouvelables</h3><p>Montrer les avantages du solaire face au groupe électrogène.</p></div></div>
      <div class="card goal reveal"><span class="n">7</span><div><h3>Créer des emplois</h3><p>Recruter et former des jeunes techniciens de la région.</p></div></div>
    </div>
  </div>
</section>

<!-- 3. ORGANIGRAMME -->
<section id="organigramme">
  <div class="wrap">
    <span class="eyebrow">3 · Organigramme</span>
    <h2>Qui fait quoi chez SOLARA ?</h2>
    <p class="lead">Une direction générale coordonne cinq services. Touchez un poste pour voir ses responsabilités.</p>
    <div class="org">
      <div class="lvl"><button class="pos dg on" data-r="dg">Directeur général</button></div>
      <div class="orgline" aria-hidden="true"></div>
      <div class="lvl">
        <button class="pos" data-r="af">Administratif et financier</button>
        <button class="pos" data-r="co">Commercial</button>
        <button class="pos" data-r="te">Technique</button>
        <button class="pos" data-r="ap">Approvisionnements</button>
        <button class="pos" data-r="sav">Service après-vente</button>
      </div>
      <div class="lvl"><button class="pos" data-r="tech">Techniciens installateurs</button></div>
    </div>
    <div class="orgpanel" id="orgPanel" aria-live="polite"></div>
    <p class="note" style="margin-top:16px">Au démarrage, certains postes sont cumulés : le directeur général peut assurer le service commercial, et le responsable technique peut superviser le service après-vente. Les services se séparent quand l'activité grandit.</p>
  </div>
</section>

<!-- 4. ACTIVITES -->
<section class="soft" id="activites">
  <div class="wrap">
    <span class="eyebrow">4 · Activités</span>
    <h2>Les activités de l'entreprise</h2>
    <div class="tabs" role="tablist" aria-label="Types d'activités">
      <button role="tab" aria-selected="true" aria-controls="t1" id="b1">4.1 Commerciales</button>
      <button role="tab" aria-selected="false" aria-controls="t2" id="b2">4.2 Techniques</button>
      <button role="tab" aria-selected="false" aria-controls="t3" id="b3">4.3 Maintenance</button>
      <button role="tab" aria-selected="false" aria-controls="t4" id="b4">4.4 Communication</button>
    </div>
    <div class="panel card" role="tabpanel" id="t1" aria-labelledby="b1">
      <ul>
        <li><b>Achat et vente des équipements photovoltaïques :</b> achat en gros auprès des fournisseurs, revente au détail avec une marge.</li>
        <li><b>Distribution des kits solaires :</b> kits complets prêts à installer (panneau, batterie, régulateur, lampes, prises USB) pour les petits besoins.</li>
        <li><b>Vente des accessoires et matériels électriques :</b> câbles, connecteurs, disjoncteurs, fusibles, coffrets, supports de fixation.</li>
      </ul>
    </div>
    <div class="panel" role="tabpanel" id="t2" aria-labelledby="b2" hidden>
      <p>Une installation suit toujours les mêmes étapes :</p>
      <ol class="steps">
        <li><div><b>Étude des besoins</b><br>Le technicien liste avec le client tous les appareils, leur puissance et leur durée d'utilisation par jour.</div></li>
        <li><div><b>Dimensionnement</b><br>Il calcule la puissance des panneaux, la capacité des batteries, le calibre du régulateur et de l'onduleur. <a href="#simulateur">Essayer le simulateur</a></div></li>
        <li><div><b>Installation des panneaux</b><br>Il fixe les supports et les panneaux, orientés vers le sud et inclinés, sans ombre.</div></li>
        <li><div><b>Raccordement</b><br>Panneaux → régulateur → batteries → onduleur → tableau électrique, avec les protections.</div></li>
        <li><div><b>Mise en service</b><br>Il vérifie les tensions, teste chaque circuit et explique au client comment utiliser le système.</div></li>
      </ol>
    </div>
    <div class="panel card" role="tabpanel" id="t3" aria-labelledby="b3" hidden>
      <ul>
        <li><b>Entretien des panneaux :</b> nettoyage de la poussière et des feuilles, contrôle des fixations et des câbles.</li>
        <li><b>Vérification des batteries et onduleurs :</b> mesure des tensions, contrôle des bornes, ventilation et voyants d'alarme.</li>
        <li><b>Dépannage :</b> recherche de la cause d'une panne (câble, fusible, régulateur, batterie usée) et réparation.</li>
        <li><b>Remplacement des équipements défectueux :</b> changement de la pièce en panne, sous garantie si possible.</li>
      </ul>
    </div>
    <div class="panel card" role="tabpanel" id="t4" aria-labelledby="b4" hidden>
      <ul>
        <li><b>Publicité et promotion des produits :</b> affiches, radio locale, pages Facebook et WhatsApp, démonstrations sur les marchés.</li>
        <li><b>Recherche de nouveaux clients :</b> visites des villages, des commerçants, des écoles et des centres de santé.</li>
        <li><b>Sensibilisation aux avantages du solaire :</b> comparaison concrète entre le coût du carburant d'un groupe électrogène et celui d'une installation solaire sur plusieurs années.</li>
        <li><b>Fidélisation de la clientèle :</b> suivi après installation, contrats d'entretien, réductions pour les clients qui recommandent SOLARA.</li>
      </ul>
    </div>
  </div>
</section>

<!-- SIMULATEUR -->
<section id="simulateur">
  <div class="wrap">
    <span class="eyebrow">Outil · Dimensionnement</span>
    <h2>Simulateur : de quelle installation ai-je besoin ?</h2>
    <p class="lead">Cochez les appareils, ajustez le nombre, la puissance et les heures d'utilisation. Le résultat se met à jour tout seul.</p>
    <div class="sim" style="margin-top:26px">
      <div>
        <div class="app head"><span></span><span>Appareil</span><span>Nombre</span><span>Watts</span><span>Heures/jour</span></div>
        <div class="apps" id="apps"></div>
        <p class="note" style="margin-top:12px">Pour un réfrigérateur, comptez les heures où le compresseur tourne vraiment (souvent 8 à 12 h sur 24).</p>
      </div>
      <aside class="result" aria-live="polite">
        <h3>Votre installation</h3>
        <div class="opts">
          <label>Panneau choisi<select id="panel"><option value="250">250 Wc</option><option value="400">400 Wc</option><option value="550" selected>550 Wc</option></select></label>
          <label>Type de batterie<select id="batt"><option value="0.5">Plomb (décharge 50 %)</option><option value="0.8" selected>Lithium (décharge 80 %)</option></select></label>
        </div>
        <div class="rrow"><span>Énergie par jour</span><b id="rWh">0 Wh</b></div>
        <div class="rrow"><span>Puissance de panneaux</span><b id="rWc">0 Wc</b></div>
        <div class="rrow"><span>Nombre de panneaux</span><b id="rNb">0</b></div>
        <div class="rrow"><span>Tension du système</span><b id="rV">12 V</b></div>
        <div class="rrow"><span>Batterie (1 jour d'autonomie)</span><b id="rAh">0 Ah</b></div>
        <div class="rrow"><span>Onduleur conseillé</span><b id="rVA">0 VA</b></div>
        <div class="rrow" style="border:0"><span>Même usage au tarif SBEE (125 FCFA/kWh)</span><b id="rSbee">0 FCFA/mois</b></div>
        <p class="note" style="color:#B9B2A4;margin:10px 0 0">Hypothèses : 5 h d'ensoleillement utile, rendement global 0,7, 1 jour d'autonomie. C'est une estimation : un technicien vérifie le site avant tout devis. Le coût SBEE exclut la redevance mensuelle.</p>
      </aside>
    </div>
  </div>
</section>

<!-- PRIX -->
<section class="soft" id="prix">
  <div class="wrap">
    <span class="eyebrow">Le marché</span>
    <h2>Prix indicatifs au Bénin</h2>
    <p class="lead">Prix relevés le 18 décembre 2026 dans des annonces et boutiques en ligne béninoises. Ils changent selon la marque, le vendeur et le taux de change : ils servent de repère pour préparer un devis, pas de prix de vente SOLARA.</p>
    <div class="filters" id="filters">
      <button class="on" data-f="all">Tout</button>
      <button data-f="pan">Panneaux</button>
      <button data-f="bat">Batteries</button>
      <button data-f="ond">Onduleurs</button>
      <button data-f="kit">Kits</button>
      <button data-f="pom">Pompage</button>
    </div>
    <div class="tablewrap reveal">
      <table>
        <thead><tr><th>Équipement</th><th>Prix indicatif</th><th>Où</th></tr></thead>
        <tbody id="priceBody">
          <tr data-c="pan"><td>Panneau solaire 600 W (JA)</td><td class="p">70 000 FCFA</td><td class="src">Annonce CoinAfrique, Cotonou</td></tr>
          <tr data-c="bat"><td>Batterie lithium 12 V – 100 Ah</td><td class="p">120 000 FCFA</td><td class="src">Annonce CoinAfrique, Cotonou</td></tr>
          <tr data-c="bat"><td>Batterie lithium Dyness 51,2 V – 50 Ah (2,56 kWh)</td><td class="p">338 000 FCFA</td><td class="src">Annonce CoinAfrique, Cotonou</td></tr>
          <tr data-c="bat"><td>Batterie lithium Felicity 15 kWh</td><td class="p">1 200 000 FCFA</td><td class="src">Besta Solar, Parakou</td></tr>
          <tr data-c="ond"><td>Onduleur hybride Felicity IVEM 8 kVA</td><td class="p">445 000 FCFA</td><td class="src">Besta Solar, Parakou</td></tr>
          <tr data-c="ond"><td>Onduleur hybride Deye 6 kVA (SUN-6K)</td><td class="p">675 000 FCFA</td><td class="src">Besta Solar, Parakou</td></tr>
          <tr data-c="ond"><td>Onduleur hybride Deye 6 kVA monophasé</td><td class="p">850 000 FCFA</td><td class="src">Annonce CoinAfrique, Cotonou</td></tr>
          <tr data-c="ond"><td>Onduleur Deye 8 kVA triphasé</td><td class="p">900 000 FCFA</td><td class="src">Annonce CoinAfrique, Cotonou</td></tr>
          <tr data-c="kit"><td>Kit solaire 3 ampoules</td><td class="p">35 000 FCFA</td><td class="src">Annonce CoinAfrique, Cotonou</td></tr>
          <tr data-c="kit"><td>Kit solaire Lanx 150 W</td><td class="p">45 000 FCFA</td><td class="src">Annonce CoinAfrique, Abomey-Calavi</td></tr>
          <tr data-c="kit"><td>Kit solaire 1 kVA</td><td class="p">348 000 FCFA</td><td class="src">Annonce CoinAfrique, Cotonou</td></tr>
          <tr data-c="kit"><td>Station portable EcoFlow DELTA 2</td><td class="p">349 000 FCFA</td><td class="src">Besta Solar, Parakou</td></tr>
          <tr data-c="pom"><td>Kit pompe hybride 1 100 W</td><td class="p">570 000 FCFA</td><td class="src">Besta Solar, Parakou</td></tr>
          <tr data-c="pom"><td>Kit pompe hybride 1 500 W</td><td class="p">720 000 FCFA</td><td class="src">Besta Solar, Parakou</td></tr>
        </tbody>
      </table>
    </div>
    <p class="note" style="margin-top:10px">Le même modèle d'onduleur Deye 6 kVA va de 675 000 à 850 000 FCFA selon le vendeur : comparer plusieurs fournisseurs fait partie du métier.</p>

    <h3 style="margin-top:40px">Ce que coûte le courant SBEE</h3>
    <p class="muted">Tarifs basse tension relevés sur la grille SBEE par un article du 12 août 2026 (source secondaire, à vérifier auprès de la SBEE).</p>
    <div class="tarifs reveal">
      <div class="tarif"><b>88</b><span>FCFA/kWh, tranche sociale (moins de 20 kWh)</span></div>
      <div class="tarif"><b>125</b><span>FCFA/kWh, de 0 à 250 kWh et prépayé</span></div>
      <div class="tarif"><b>148</b><span>FCFA/kWh au-delà de 250 kWh</span></div>
      <div class="tarif"><b>500</b><span>FCFA par kVA et par mois de redevance</span></div>
    </div>
  </div>
</section>

<!-- OFFRES -->
<section id="offres">
  <div class="wrap">
    <span class="eyebrow">Proposition</span>
    <h2>Des offres claires pour chaque client</h2>
    <p class="lead">Exemples de packs que SOLARA peut proposer. Le prix final dépend de l'étude des besoins.</p>
    <div class="grid g4" style="margin-top:26px">
      <div class="card pack reveal"><span class="tagp">Débutant</span><div class="ico"><svg viewBox="0 0 24 24"><path d="M9 18h6M10 21h4M12 3a6 6 0 0 1 4 10.5V16H8v-2.5A6 6 0 0 1 12 3z"/></svg></div><h3>Kit éclairage</h3><ul><li>3 à 4 ampoules LED</li><li>Recharge de téléphones</li><li>Pour une maison non raccordée</li></ul></div>
      <div class="card pack reveal"><span class="tagp">Commerce</span><div class="ico"><svg viewBox="0 0 24 24"><rect x="5" y="3" width="14" height="18" rx="2"/><path d="M5 10h14M9 6v1M9 13v3"/></svg></div><h3>Pack boutique</h3><ul><li>Éclairage et réfrigérateur</li><li>Ventilateur, caisse, téléphones</li><li>Travail sans coupure</li></ul></div>
      <div class="card pack reveal"><span class="tagp">Famille</span><div class="ico"><svg viewBox="0 0 24 24"><path d="M3 11 12 4l9 7"/><path d="M5 10v10h14V10"/></svg></div><h3>Pack maison</h3><ul><li>Toute la maison en 230 V</li><li>TV, congélateur, ventilateurs</li><li>Secours pendant les coupures SBEE</li></ul></div>
      <div class="card pack reveal"><span class="tagp">Agriculture</span><div class="ico"><svg viewBox="0 0 24 24"><path d="M12 3c3 4 6 7.5 6 11a6 6 0 0 1-12 0c0-3.5 3-7 6-11z"/></svg></div><h3>Pompage solaire</h3><ul><li>Pompe de surface ou immergée</li><li>Irrigation et bétail</li><li>Pas de carburant à acheter</li></ul></div>
    </div>
  </div>
</section>

<!-- 5 & 6 PROBLEMES / SOLUTIONS -->
<section class="soft" id="problemes">
  <div class="wrap">
    <span class="eyebrow">5 · Problèmes &amp; 6 · Solutions</span>
    <h2>Les difficultés et les réponses de SOLARA</h2>
    <p class="lead">Ouvrez chaque domaine. À gauche le problème, à droite la solution correspondante.</p>
    <div class="pair" style="margin-top:26px">
      <div class="pb">
        <div class="colhead"><span class="dot" style="background:var(--red)"></span>Problèmes rencontrés</div>
        <details open><summary><span class="b">5.1</span>Problèmes financiers</summary><div class="in"><ul><li>Coût élevé des équipements : gros investissement de départ.</li><li>Difficultés d'accès au financement : les banques demandent des garanties.</li><li>Fonds de roulement insuffisant pour acheter le stock en attendant le paiement des clients.</li></ul></div></details>
        <details><summary><span class="b">5.2</span>Problèmes techniques</summary><div class="in"><ul><li>Manque de techniciens qualifiés en photovoltaïque.</li><li>Erreurs de dimensionnement : batteries vides le soir ou équipements trop chers.</li><li>Pannes de certains équipements bas de gamme.</li></ul></div></details>
        <details><summary><span class="b">5.3</span>Problèmes commerciaux</summary><div class="in"><ul><li>Forte concurrence, parfois à très bas prix.</li><li>Difficulté à trouver des clients au démarrage.</li><li>Méfiance des consommateurs déçus par du matériel de mauvaise qualité.</li></ul></div></details>
        <details><summary><span class="b">5.4</span>Problèmes d'approvisionnement</summary><div class="in"><ul><li>Retards de livraison des équipements importés.</li><li>Prix qui varient avec le taux de change et le transport.</li><li>Fournisseurs fiables difficiles à trouver.</li></ul></div></details>
        <details><summary><span class="b">5.5</span>Problèmes liés à la clientèle</summary><div class="in"><ul><li>Méconnaissance du fonctionnement des systèmes.</li><li>Faible pouvoir d'achat, surtout en zone rurale.</li><li>Mauvaise utilisation : appareils trop puissants, batteries vidées, panneaux jamais nettoyés.</li></ul></div></details>
      </div>
      <div class="sol">
        <div class="colhead"><span class="dot" style="background:var(--green)"></span>Approches de solutions</div>
        <details open><summary><span class="b">6.1</span>Solutions financières</summary><div class="in"><ul><li>Recherche de partenaires financiers : banques, microfinance, ONG, programmes d'appui aux jeunes entrepreneurs.</li><li>Réinvestissement des bénéfices.</li><li>Facilités de paiement : acompte puis paiement échelonné.</li></ul></div></details>
        <details><summary><span class="b">6.2</span>Solutions techniques</summary><div class="in"><ul><li>Recrutement de techniciens compétents.</li><li>Formation continue du personnel.</li><li>Équipements fiables et certifiés, avec garantie.</li></ul></div></details>
        <details><summary><span class="b">6.3</span>Solutions commerciales</summary><div class="in"><ul><li>Stratégie marketing : réseaux sociaux, radio, démonstrations.</li><li>Amélioration de la qualité des services.</li><li>Promotions et fidélisation des clients.</li></ul></div></details>
        <details><summary><span class="b">6.4</span>Solutions d'approvisionnement</summary><div class="in"><ul><li>Collaboration avec plusieurs fournisseurs.</li><li>Stock de sécurité.</li><li>Choix de fournisseurs au bon rapport qualité-prix.</li></ul></div></details>
        <details><summary><span class="b">6.5</span>Solutions pour la clientèle</summary><div class="in"><ul><li>Sensibilisation et accompagnement.</li><li>Conseils sur le choix des équipements.</li><li>Service après-vente efficace, avec une fiche d'utilisation remise à chaque client.</li></ul></div></details>
      </div>
    </div>
  </div>
</section>

<!-- GALERIE -->
<section id="terrain">
  <div class="wrap">
    <span class="eyebrow">Sur le terrain</span>
    <h2>Le métier en images</h2>
    <div class="gal" id="gal" tabindex="0" aria-label="Galerie de photos">
      <figure><img src="img/techniciens.jpg" alt="Techniciens posant des rails de panneaux sur un toit" loading="lazy"><figcaption>Pose des supports de panneaux, en harnais de sécurité.</figcaption></figure>
      <figure><img src="img/onduleur-batterie.jpg" alt="Onduleur hybride et batterie lithium au mur" loading="lazy"><figcaption>Local technique : onduleur, batterie et protections.</figcaption></figure>
      <figure><img src="img/coffrets.jpg" alt="Coffrets électriques sous des panneaux" loading="lazy"><figcaption>Coffrets de commande pour un système de pompage.</figcaption></figure>
      <figure><img src="img/village.jpg" alt="Château d'eau solaire dans un village" loading="lazy"><figcaption>L'eau et la lumière arrivent au village grâce au solaire.</figcaption></figure>
    </div>
    <div class="galnav"><button id="gPrev" aria-label="Photo précédente">‹</button><button id="gNext" aria-label="Photo suivante">›</button></div>
  </div>
</section>

<!-- 7 PERSPECTIVES -->
<section class="soft" id="perspectives">
  <div class="wrap">
    <span class="eyebrow">7 · Perspectives</span>
    <h2>Où va SOLARA ?</h2>
    <div class="horizon" style="margin-top:26px">
      <div class="card reveal"><span class="when">Court terme</span><h3>S'implanter</h3><ul><li>Faire connaître l'entreprise.</li><li>Attirer les premiers clients.</li><li>Développer les ventes et les installations.</li><li>Établir des relations avec des fournisseurs.</li></ul></div>
      <div class="card reveal"><span class="when">Moyen terme</span><h3>Grandir</h3><ul><li>Augmenter le chiffre d'affaires.</li><li>Élargir la clientèle.</li><li>Recruter du personnel qualifié.</li><li>Étendre les activités à d'autres localités.</li></ul></div>
      <div class="card reveal"><span class="when">Long terme</span><h3>Devenir une référence</h3><ul><li>Être une entreprise de référence du photovoltaïque.</li><li>Ouvrir des agences dans plusieurs villes.</li><li>Développer un réseau de distribution.</li><li>Établir des partenariats internationaux.</li><li>Participer au développement des énergies renouvelables.</li></ul></div>
    </div>
    <div class="card reveal" style="margin-top:22px">
      <h3>Un contexte national favorable</h3>
      <p style="margin:0">Le Pacte national pour l'énergie prévoit des kits solaires pour 60 886 ménages d'ici 2026, après 45 mini-réseaux construits entre 2022 et 2024. Ces programmes ont besoin d'installateurs et de techniciens de maintenance locaux : c'est une place à prendre pour SOLARA.</p>
    </div>
  </div>
</section>

<!-- CONCLUSION -->
<section class="concl" id="conclusion">
  <img src="img/village.jpg" alt="" aria-hidden="true">
  <div class="wrap">
    <span class="eyebrow">II · Conclusion</span>
    <h2>Apporter la lumière <span>là où elle manque encore</span></h2>
    <p>Le projet SOLARA part d'un constat simple : au Bénin, l'accès à l'électricité reste insuffisant, surtout en zone rurale, alors que le soleil est une ressource abondante et gratuite. L'entreprise en tire profit en vendant, en installant et en entretenant des systèmes solaires photovoltaïques.</p>
    <p>Ses objectifs sont clairs : des équipements de qualité, des installations bien dimensionnées, un service après-vente sérieux et une clientèle qui grandit.</p>
    <p>Sur le plan économique, SOLARA crée des emplois pour de jeunes techniciens et permet aux commerces et artisans de travailler sans interruption. Sur le plan social, elle améliore l'éclairage des foyers, les conditions d'étude des élèves et le fonctionnement des centres de santé. Elle réduit aussi l'usage des groupes électrogènes et participe à l'effort national d'accès à l'électricité d'ici 2030.</p>
    <p>Malgré les difficultés financières, techniques et commerciales, les solutions proposées permettent une croissance progressive : s'implanter à Lokossa, s'étendre à d'autres villes, puis devenir une référence du photovoltaïque au Bénin.</p>
  </div>
</section>

<footer>
  <div class="wrap">
    <p><b style="color:var(--ink)">SOLARA</b> · Projet de création d'entreprise · Lokossa, Bénin</p>
    <h4>Sources</h4>
    <ul>
      <li>Gouvernement du Bénin, Pacte national pour l'énergie (Mission 300), Banque mondiale, 2025 : <a href="https://thedocs.worldbank.org/en/doc/bc5566963af7f243d2a3ea5fdf22f05a-0010012025/original/Benin-National-Energy-Compact-Mission-300.pdf">thedocs.worldbank.org</a></li>
      <li>Annonces CoinAfrique Bénin, rubrique énergie et panneaux solaires, consultées le 18/12/2026 : <a href="https://bj.coinafrique.com/categorie/energie-groupes-electrogene-et-panneaux-solaires">bj.coinafrique.com</a></li>
      <li>Besta Solar (Parakou), boutique en ligne, consultée le 18/12/2026 : <a href="https://www.bestasolar.com/">bestasolar.com</a></li>
      <li>Tarifs SBEE cités par I am Beezy, article du 12/08/2026 : <a href="https://blog.iambeezy.app/fr/solaire-domestique-benin-rentabilite-2026/">blog.iambeezy.app</a></li>
    </ul>
    <h4>Crédits photos (Wikimedia Commons)</h4>
    <ul id="credits">
      <li>Techniciens sur un toit : <a href="https://commons.wikimedia.org/wiki/File:Solar_technicians.jpg">« Solar technicians »</a>, SAgbley, CC BY-SA 4.0</li>
      <li>Onduleur et batterie : <a href="https://commons.wikimedia.org/wiki/File:5.8kwh_Lithium_battery_wall_mounted_with_5kw_hybrid_inverter.jpg">« 5.8kwh Lithium battery wall mounted with 5kw hybrid inverter »</a>, auteur indiqué sur la page de la photo, CC BY-SA 4.0</li>
      <li>Coffrets sous panneaux : <a href="https://commons.wikimedia.org/wiki/File:Solaire_Lubour1.jpg">« Solaire Lubour1 »</a>, auteur indiqué sur la page de la photo, CC BY-SA 4.0</li>
      <li>Château d'eau solaire : <a href="https://commons.wikimedia.org/wiki/File:Innovation_Africa_-_Solar_powered_clean_water.jpg">« Innovation Africa – Solar powered clean water »</a>, CC0</li>
    </ul>
  </div>
</footer>

<script>
{
  document.documentElement.classList.add('js');
  const root=document.documentElement;
  const reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  // theme
  if(!root.dataset.theme){root.dataset.theme=window.matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light';}
  document.getElementById('themeBtn').addEventListener('click',()=>{root.dataset.theme=root.dataset.theme==='dark'?'light':'dark';});

  // reveal
  const io=new IntersectionObserver(es=>{es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('seen');io.unobserve(e.target);}})},{threshold:.12});
  document.querySelectorAll('.reveal').forEach(el=>io.observe(el));

  // counters
  const fmt=(v,d)=>v.toFixed(d).replace('.',',')+' %';
  const cio=new IntersectionObserver(es=>{es.forEach(e=>{
    if(!e.isIntersecting)return; cio.unobserve(e.target);
    const el=e.target,to=+el.dataset.count,d=+el.dataset.dec;
    if(reduce){el.textContent=fmt(to,d);return;}
    const t0=performance.now(),dur=1600;
    const step=t=>{const k=Math.min(1,(t-t0)/dur),v=to*(1-Math.pow(1-k,3));el.textContent=fmt(v,d);if(k<1)requestAnimationFrame(step);};
    requestAnimationFrame(step);
  })},{threshold:.5});
  document.querySelectorAll('[data-count]').forEach(el=>cio.observe(el));

  // nav active
  const links=[...document.querySelectorAll('.nav ul a')];
  const sio=new IntersectionObserver(es=>{es.forEach(e=>{if(e.isIntersecting){links.forEach(a=>a.classList.toggle('on',a.getAttribute('href')==='#'+e.target.id));}})},{rootMargin:'-45% 0px -50% 0px'});
  document.querySelectorAll('section[id]').forEach(s=>sio.observe(s));

  // how it works
  const roles=[
    ['Panneau solaire','Capte la lumière du soleil et produit un courant continu. On l\'oriente vers le sud, incliné, sans ombre. Sa puissance s\'exprime en watts-crête (Wc).'],
    ['Régulateur de charge','Contrôle la charge de la batterie pour éviter la surcharge et la décharge profonde. Il protège la batterie et allonge sa durée de vie.'],
    ['Batterie','Stocke l\'énergie produite le jour pour l\'utiliser la nuit. Sa capacité s\'exprime en ampères-heures (Ah) ou en kilowattheures (kWh).'],
    ['Onduleur','Transforme le courant continu (12, 24 ou 48 V) en courant alternatif 230 V pour les appareils ordinaires. Les onduleurs hybrides intègrent souvent le régulateur.'],
    ['Appareils','Lampes, téléphones, TV, ventilateurs, réfrigérateurs, ordinateurs, pompes. Leur puissance et leurs heures d\'utilisation décident de la taille de l\'installation.']
  ];
  const info=document.getElementById('flowInfo');
  const nodes=document.querySelectorAll('.node'),nbtn=document.querySelectorAll('.nodebtns button');
  const showNode=k=>{info.innerHTML='<b>'+roles[k][0]+'</b><br>'+roles[k][1];nodes.forEach(n=>n.classList.toggle('on',n.dataset.k==k));nbtn.forEach(b=>b.classList.toggle('on',b.dataset.k==k));};
  nodes.forEach(n=>n.addEventListener('click',()=>showNode(n.dataset.k)));
  nbtn.forEach(b=>b.addEventListener('click',()=>showNode(b.dataset.k)));
  showNode(0);

  // org chart
  const org={
    dg:['Directeur général',['Définit la stratégie et prend les grandes décisions.','Coordonne tous les services.','Représente l\'entreprise auprès des banques, partenaires et autorités.','Valide les gros devis.']],
    af:['Responsable administratif et financier',['Tient la comptabilité et gère la trésorerie.','Établit les factures et les fiches de paie.','Suit les dettes et les créances.','S\'occupe des déclarations fiscales et sociales.']],
    co:['Responsable commercial',['Recherche les clients et présente les offres.','Prépare les devis avec le service technique.','Négocie les ventes.','Gère la publicité et les réseaux sociaux.']],
    te:['Responsable technique',['Réalise ou valide les études et le dimensionnement.','Planifie les chantiers.','Encadre les techniciens.','Contrôle la qualité et la sécurité des installations.']],
    ap:['Responsable des approvisionnements',['Choisit les fournisseurs et passe les commandes.','Contrôle les livraisons.','Gère le magasin.','Réapprovisionne avant la rupture de stock.']],
    sav:['Service après-vente',['Reçoit les appels de panne et planifie les interventions.','Suit les garanties des équipements.','Organise les visites d\'entretien.','Recueille la satisfaction des clients.']],
    tech:['Techniciens installateurs',['Posent les panneaux et les supports.','Câblent et raccordent les équipements.','Mettent en service et expliquent l\'utilisation au client.','Interviennent en maintenance.']]
  };
  const op=document.getElementById('orgPanel'),pos=document.querySelectorAll('.org .pos');
  const showOrg=r=>{op.innerHTML='<h3>'+org[r][0]+'</h3><ul>'+org[r][1].map(x=>'<li>'+x+'</li>').join('')+'</ul>';pos.forEach(p=>p.classList.toggle('on',p.dataset.r===r));};
  pos.forEach(p=>p.addEventListener('click',()=>showOrg(p.dataset.r)));
  showOrg('dg');

  // tabs
  const tabs=document.querySelectorAll('[role=tab]');
  tabs.forEach(t=>t.addEventListener('click',()=>{tabs.forEach(x=>{x.setAttribute('aria-selected',x===t);document.getElementById(x.getAttribute('aria-controls')).hidden=x!==t;});}));

  // simulator
  const list=[
    ['Lampe LED',4,10,5,true],['Téléphone (recharge)',3,10,2,true],['Ventilateur',1,50,6,true],['Télévision',1,80,4,true],
    ['Réfrigérateur',1,100,10,false],['Congélateur',1,150,12,false],['Ordinateur portable',1,60,4,false],['Tondeuse (salon)',2,15,6,false],
    ['Machine à coudre',1,100,4,false],['Pompe de surface',1,750,3,false]
  ];
  const apps=document.getElementById('apps');
  list.forEach((a,i)=>{
    const d=document.createElement('div');d.className='app';
    d.innerHTML='<input type="checkbox" id="c'+i+'" '+(a[4]?'checked':'')+' aria-label="Inclure '+a[0]+'"><label for="c'+i+'">'+a[0]+'</label>'+
      '<input type="number" min="0" max="50" value="'+a[1]+'" aria-label="Nombre de '+a[0]+'">'+
      '<input type="number" min="0" max="5000" value="'+a[2]+'" aria-label="Puissance en watts de '+a[0]+'">'+
      '<input type="number" min="0" max="24" step="0.5" value="'+a[3]+'" aria-label="Heures par jour de '+a[0]+'">';
    apps.appendChild(d);
  });
  const nf=n=>Math.round(n).toLocaleString('fr-FR');
  const calc=()=>{
    let wh=0,p=0;
    apps.querySelectorAll('.app').forEach(r=>{const i=r.querySelectorAll('input');if(!i[0].checked)return;const n=+i[1].value||0,w=+i[2].value||0,h=+i[3].value||0;wh+=n*w*h;p+=n*w;});
    const wc=wh/(5*0.7);const pan=+document.getElementById('panel').value;const nb=wh?Math.max(1,Math.ceil(wc/pan)):0;
    const v=wh<=1200?12:(wh<=4000?24:48);const dod=+document.getElementById('batt').value;const ah=wh/(v*dod);
    const sizes=[300,500,1000,1500,2000,3000,5000,6000,8000,10000];const need=p*1.5;const va=p?(sizes.find(s=>s>=need)||Math.ceil(need/1000)*1000):0;
    const sbee=wh*30/1000*125;
    document.getElementById('rWh').textContent=nf(wh)+' Wh';
    document.getElementById('rWc').textContent=nf(wc)+' Wc';
    document.getElementById('rNb').textContent=nb+' × '+pan+' Wc';
    document.getElementById('rV').textContent=v+' V';
    document.getElementById('rAh').textContent=nf(ah)+' Ah';
    document.getElementById('rVA').textContent=nf(va)+' VA';
    document.getElementById('rSbee').textContent=nf(sbee)+' FCFA/mois';
  };
  apps.addEventListener('input',calc);document.getElementById('panel').addEventListener('change',calc);document.getElementById('batt').addEventListener('change',calc);
  calc();

  // price filters
  const fb=document.querySelectorAll('#filters button'),rows=document.querySelectorAll('#priceBody tr');
  fb.forEach(b=>b.addEventListener('click',()=>{fb.forEach(x=>x.classList.toggle('on',x===b));rows.forEach(r=>r.hidden=!(b.dataset.f==='all'||r.dataset.c===b.dataset.f));}));

  // gallery
  const gal=document.getElementById('gal');
  const move=dir=>{const w=gal.querySelector('figure').offsetWidth+16;gal.scrollBy({left:dir*w,behavior:reduce?'auto':'smooth'});};
  document.getElementById('gPrev').addEventListener('click',()=>move(-1));
  document.getElementById('gNext').addEventListener('click',()=>move(1));
}
</script>
</body>
</html>
