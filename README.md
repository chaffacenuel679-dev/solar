<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SOLARA – Projet de création d'entreprise photovoltaïque</title>
<style>
  :root{
    --sun:#f59e0b; --sun-dark:#b45309; --sky:#0f3d5e; --sky-light:#e8f1f8;
    --green:#15803d; --text:#1f2937; --muted:#6b7280; --line:#e5e7eb; --bg:#fafaf7;
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:"Segoe UI",Roboto,Arial,sans-serif;color:var(--text);background:var(--bg);line-height:1.65;font-size:16px}
  .page{max-width:900px;margin:0 auto;background:#fff;padding:0 0 48px;box-shadow:0 0 24px rgba(0,0,0,.06)}
  header.cover{background:linear-gradient(135deg,var(--sky) 0%,#1d5f8a 60%,var(--sun) 140%);color:#fff;padding:56px 48px 44px;position:relative;overflow:hidden}
  header.cover .sun{position:absolute;right:-40px;top:-40px;width:220px;height:220px;border-radius:50%;background:radial-gradient(circle,#fde68a 0%,var(--sun) 55%,rgba(245,158,11,0) 72%);opacity:.9}
  header.cover h1{font-size:54px;letter-spacing:6px;margin:0 0 6px;position:relative}
  header.cover .tag{font-size:19px;font-weight:600;color:#fde68a;margin:0 0 18px;position:relative}
  header.cover p{margin:4px 0;position:relative;max-width:560px}
  main{padding:0 48px}
  h2{color:var(--sky);font-size:26px;border-bottom:3px solid var(--sun);padding-bottom:6px;margin-top:48px}
  h3{color:var(--sky);font-size:20px;margin-top:32px}
  h4{color:var(--sun-dark);font-size:17px;margin:22px 0 6px}
  ul{padding-left:22px} li{margin:4px 0}
  .toc{background:var(--sky-light);border-radius:10px;padding:18px 26px;margin-top:32px}
  .toc h2{border:none;margin:0 0 6px;font-size:20px}
  .toc ol{margin:0;padding-left:20px} .toc a{color:var(--sky);text-decoration:none}
  .box{border-left:5px solid var(--sun);background:#fffbeb;padding:12px 18px;border-radius:6px;margin:16px 0}
  .box.blue{border-color:var(--sky);background:var(--sky-light)}
  .box.green{border-color:var(--green);background:#f0fdf4}
  table{border-collapse:collapse;width:100%;margin:14px 0;font-size:15px}
  th,td{border:1px solid var(--line);padding:9px 11px;text-align:left;vertical-align:top}
  th{background:var(--sky);color:#fff}
  tr:nth-child(even) td{background:#f9fafb}
  .stats{display:flex;gap:14px;flex-wrap:wrap;margin:16px 0}
  .stat{flex:1;min-width:170px;background:var(--sky-light);border-radius:10px;padding:14px;text-align:center}
  .stat b{display:block;font-size:30px;color:var(--sky)}
  .stat span{font-size:14px;color:var(--muted)}
  .org{width:100%;height:auto;margin:10px 0}
  .grid2{display:grid;grid-template-columns:1fr 1fr;gap:16px}
  .card{border:1px solid var(--line);border-radius:10px;padding:12px 16px}
  .card h4{margin-top:4px}
  .src{font-size:14px;color:var(--muted)}
  footer{text-align:center;color:var(--muted);font-size:13px;margin-top:40px}
  @media (max-width:640px){main{padding:0 20px}header.cover{padding:40px 22px}header.cover h1{font-size:40px}.grid2{grid-template-columns:1fr}}
  @media print{body{background:#fff}.page{box-shadow:none}h2{page-break-after:avoid}.card,.box,table,svg{page-break-inside:avoid}}
</style>
</head>
<body>
<div class="page">

<header class="cover">
  <div class="sun"></div>
  <h1>SOLARA</h1>
  <p class="tag">Vente et installation d'équipements solaires photovoltaïques</p>
  <p>Projet de création d'entreprise</p>
  <p>Lokossa, Bénin</p>
</header>

<main>

<nav class="toc">
  <h2>Sommaire</h2>
  <ol>
    <li><a href="#intro">Introduction</a></li>
    <li><a href="#p1">Présentation générale de l'entreprise</a></li>
    <li><a href="#p2">Objectifs de l'entreprise</a></li>
    <li><a href="#p3">Organigramme de l'entreprise</a></li>
    <li><a href="#p4">Activités de l'entreprise</a></li>
    <li><a href="#p5">Les problèmes rencontrés</a></li>
    <li><a href="#p6">Approches de solutions</a></li>
    <li><a href="#p7">Perspectives de l'entreprise</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
  </ol>
</nav>

<!-- ===================== INTRODUCTION ===================== -->
<h2 id="intro">INTRODUCTION</h2>

<h4>Contexte et justification du projet</h4>
<p>Au Bénin, une grande partie de la population n'a pas encore accès à l'électricité, surtout en zone rurale. Ceux qui sont raccordés au réseau de la SBEE (Société Béninoise d'Énergie Électrique) subissent encore des coupures et des factures élevées. Dans le même temps, le pays reçoit un fort ensoleillement toute l'année. Il existe donc un besoin réel et une ressource gratuite pour y répondre : c'est le point de départ du projet SOLARA.</p>

<div class="stats">
  <div class="stat"><b>42,57 %</b><span>des Béninois ont accès à l'électricité (2024)</span></div>
  <div class="stat"><b>71,2 %</b><span>en zone urbaine (2024)</span></div>
  <div class="stat"><b>13,1 %</b><span>en zone rurale (2024)</span></div>
  <div class="stat"><b>70 %</b><span>objectif national d'accès des ménages en 2030</span></div>
</div>
<p class="src">Source : Gouvernement du Bénin / Banque mondiale, <em>Pacte national pour l'énergie – Mission 300</em>, 2025.</p>

<h4>Importance de l'énergie électrique dans la société</h4>
<p>L'électricité est à la base de presque toutes les activités modernes :</p>
<ul>
  <li><b>Ménages :</b> éclairage, conservation des aliments, recharge des téléphones, télévision.</li>
  <li><b>Éducation :</b> les élèves peuvent étudier le soir, les écoles peuvent utiliser des ordinateurs.</li>
  <li><b>Santé :</b> les centres de santé conservent les vaccins au froid et éclairent les salles de soins.</li>
  <li><b>Économie :</b> soudure, menuiserie, couture, moulins, salons de coiffure, boutiques et cybercafés dépendent du courant.</li>
</ul>

<h4>Problématique liée à l'accès à l'électricité</h4>
<p>Le problème se résume en trois points :</p>
<ul>
  <li><b>Absence de réseau :</b> beaucoup de villages ne sont pas encore raccordés.</li>
  <li><b>Instabilité :</b> là où le réseau existe, les coupures font perdre du temps et de l'argent aux commerces.</li>
  <li><b>Coût :</b> les groupes électrogènes consomment du carburant cher, sont bruyants et polluent.</li>
</ul>
<div class="box blue"><b>Question centrale :</b> comment fournir aux ménages, commerces et institutions une électricité fiable, durable et accessible, là où le réseau est absent ou insuffisant ?</div>

<h4>L'énergie solaire photovoltaïque comme solution</h4>
<p>Un système photovoltaïque transforme directement la lumière du soleil en électricité. Il se compose de quatre éléments principaux :</p>
<table>
  <tr><th>Élément</th><th>Rôle concret</th></tr>
  <tr><td>Panneau solaire</td><td>Capte la lumière et produit un courant continu.</td></tr>
  <tr><td>Régulateur de charge</td><td>Contrôle la charge de la batterie pour éviter la surcharge et la décharge profonde.</td></tr>
  <tr><td>Batterie</td><td>Stocke l'énergie produite le jour pour l'utiliser la nuit.</td></tr>
  <tr><td>Onduleur</td><td>Transforme le courant continu (12/24/48 V) en courant alternatif 230 V pour les appareils ordinaires.</td></tr>
</table>
<p>Ses avantages : aucune facture mensuelle de carburant, pas de bruit, installation possible partout, et extension facile en ajoutant des panneaux ou des batteries.</p>

<h4>Présentation générale du projet</h4>
<p>SOLARA est un projet de création d'une entreprise spécialisée dans la <b>vente</b> et l'<b>installation</b> d'équipements solaires photovoltaïques, avec un service de <b>maintenance</b>. L'entreprise accompagne le client de l'étude de ses besoins jusqu'à l'entretien de son installation.</p>

<h4>Annonce du plan</h4>
<p>Ce travail présente d'abord l'entreprise (identité, objectifs, organisation et activités), puis les problèmes qu'elle peut rencontrer et les solutions envisagées, avant de terminer par ses perspectives de développement et une conclusion.</p>

<!-- ===================== I. PRÉSENTATION ===================== -->
<h2 id="p1">I. PRÉSENTATION DE L'ENTREPRISE</h2>
<h3>1. Présentation générale de l'entreprise</h3>

<table>
  <tr><th style="width:32%">Rubrique</th><th>Description</th></tr>
  <tr><td>Dénomination</td><td><b>SOLARA</b></td></tr>
  <tr><td>Nature et domaine d'activité</td><td>Entreprise commerciale et de services dans le secteur des énergies renouvelables (solaire photovoltaïque).</td></tr>
  <tr><td>Localisation</td><td>Siège à Lokossa (département du Mono).</td></tr>
  <tr><td>Zone d'intervention</td><td>Départements du Mono et du Couffo au démarrage, puis extension progressive vers les autres départements du Bénin.</td></tr>
  <tr><td>Statut juridique envisagé</td><td>Société à Responsabilité Limitée (SARL), selon le droit OHADA applicable au Bénin. Ce statut limite la responsabilité des associés à leurs apports et rassure les fournisseurs et les banques.</td></tr>
</table>

<h4>Description du projet</h4>
<p>SOLARA achète des équipements photovoltaïques auprès de fournisseurs fiables, les revend aux particuliers et aux professionnels, puis les installe chez eux. Chaque installation est précédée d'une étude des besoins et suivie d'un service après-vente.</p>

<h4>Produits et services proposés</h4>
<div class="grid2">
  <div class="card">
    <h4>Produits</h4>
    <ul>
      <li>Panneaux solaires photovoltaïques</li>
      <li>Batteries solaires</li>
      <li>Onduleurs et régulateurs de charge</li>
      <li>Kits solaires prêts à l'emploi</li>
      <li>Lampadaires solaires</li>
      <li>Câbles, disjoncteurs, supports et accessoires</li>
    </ul>
  </div>
  <div class="card">
    <h4>Services</h4>
    <ul>
      <li>Étude des besoins énergétiques</li>
      <li>Dimensionnement des installations</li>
      <li>Installation et mise en service</li>
      <li>Entretien et maintenance</li>
      <li>Dépannage et remplacement de pièces</li>
      <li>Conseil et formation à l'utilisation</li>
    </ul>
  </div>
</div>

<h4>Clientèle cible</h4>
<ul>
  <li><b>Ménages</b> en zone rurale non raccordée et en ville (secours en cas de coupure).</li>
  <li><b>Commerçants et artisans :</b> boutiques, cybercafés, salons, ateliers.</li>
  <li><b>Institutions :</b> écoles, centres de santé, mairies, lieux de culte.</li>
  <li><b>Agriculteurs :</b> pompage solaire pour l'irrigation et l'eau du bétail.</li>
  <li><b>ONG et projets de développement</b> qui équipent des villages.</li>
</ul>

<!-- ===================== 2. OBJECTIFS ===================== -->
<h3 id="p2">2. Objectifs de l'entreprise</h3>

<h4>2.1. Objectif général</h4>
<div class="box"><b>Mission de SOLARA :</b> fournir aux populations du Bénin une électricité solaire fiable, durable et à un coût accessible, grâce à des équipements de qualité et un service technique de proximité.</div>

<h4>2.2. Objectifs spécifiques</h4>
<table>
  <tr><th>Objectif</th><th>Ce que cela signifie concrètement</th></tr>
  <tr><td>Vendre des panneaux solaires</td><td>Proposer des panneaux de différentes puissances adaptées à chaque budget.</td></tr>
  <tr><td>Commercialiser batteries, onduleurs et régulateurs</td><td>Disposer en stock de tous les composants pour livrer un système complet.</td></tr>
  <tr><td>Installer des systèmes photovoltaïques</td><td>Réaliser des installations propres, sécurisées et conformes aux règles de l'art.</td></tr>
  <tr><td>Entretenir et maintenir les installations</td><td>Assurer des visites régulières et intervenir rapidement en cas de panne.</td></tr>
  <tr><td>Développer la clientèle</td><td>Gagner chaque année de nouveaux clients et garder les anciens.</td></tr>
  <tr><td>Promouvoir les énergies renouvelables</td><td>Expliquer aux populations les avantages du solaire par rapport au groupe électrogène.</td></tr>
  <tr><td>Créer des emplois et contribuer au développement local</td><td>Recruter et former des jeunes techniciens de la région.</td></tr>
</table>

<!-- ===================== 3. ORGANIGRAMME ===================== -->
<h3 id="p3">3. Organigramme de l'entreprise</h3>
<h4>3.1. Organisation structurelle</h4>
<p>SOLARA est organisée autour d'une direction générale qui coordonne cinq services.</p>

<svg class="org" viewBox="0 0 900 380" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Organigramme de SOLARA">
  <defs>
    <linearGradient id="dg" x1="0" x2="0" y1="0" y2="1"><stop offset="0" stop-color="#0f3d5e"/><stop offset="1" stop-color="#1d5f8a"/></linearGradient>
  </defs>
  <!-- DG -->
  <rect x="330" y="15" width="240" height="64" rx="10" fill="url(#dg)"/>
  <text x="450" y="44" text-anchor="middle" fill="#fff" font-size="18" font-weight="700" font-family="Segoe UI,Arial">Direction générale</text>
  <text x="450" y="66" text-anchor="middle" fill="#fde68a" font-size="13" font-family="Segoe UI,Arial">Directeur général</text>
  <!-- lines -->
  <line x1="450" y1="79" x2="450" y2="120" stroke="#9ca3af" stroke-width="2"/>
  <line x1="90" y1="120" x2="810" y2="120" stroke="#9ca3af" stroke-width="2"/>
  <g stroke="#9ca3af" stroke-width="2">
    <line x1="90" y1="120" x2="90" y2="150"/><line x1="270" y1="120" x2="270" y2="150"/>
    <line x1="450" y1="120" x2="450" y2="150"/><line x1="630" y1="120" x2="630" y2="150"/>
    <line x1="810" y1="120" x2="810" y2="150"/>
  </g>
  <!-- services -->
  <g font-family="Segoe UI,Arial" text-anchor="middle">
    <rect x="12" y="150" width="156" height="78" rx="9" fill="#fffbeb" stroke="#f59e0b" stroke-width="2"/>
    <text x="90" y="180" font-size="14" font-weight="700" fill="#0f3d5e">Administratif</text>
    <text x="90" y="198" font-size="14" font-weight="700" fill="#0f3d5e">et financier</text>
    <text x="90" y="218" font-size="11" fill="#6b7280">Resp. adm. et financier</text>

    <rect x="192" y="150" width="156" height="78" rx="9" fill="#fffbeb" stroke="#f59e0b" stroke-width="2"/>
    <text x="270" y="180" font-size="14" font-weight="700" fill="#0f3d5e">Commercial</text>
    <text x="270" y="198" font-size="14" font-weight="700" fill="#0f3d5e">et marketing</text>
    <text x="270" y="218" font-size="11" fill="#6b7280">Resp. commercial</text>

    <rect x="372" y="150" width="156" height="78" rx="9" fill="#fffbeb" stroke="#f59e0b" stroke-width="2"/>
    <text x="450" y="180" font-size="14" font-weight="700" fill="#0f3d5e">Technique</text>
    <text x="450" y="198" font-size="14" font-weight="700" fill="#0f3d5e">et installation</text>
    <text x="450" y="218" font-size="11" fill="#6b7280">Resp. technique</text>

    <rect x="552" y="150" width="156" height="78" rx="9" fill="#fffbeb" stroke="#f59e0b" stroke-width="2"/>
    <text x="630" y="180" font-size="14" font-weight="700" fill="#0f3d5e">Approvisionnement</text>
    <text x="630" y="198" font-size="14" font-weight="700" fill="#0f3d5e">et stocks</text>
    <text x="630" y="218" font-size="11" fill="#6b7280">Resp. approvisionnements</text>

    <rect x="732" y="150" width="156" height="78" rx="9" fill="#fffbeb" stroke="#f59e0b" stroke-width="2"/>
    <text x="810" y="180" font-size="14" font-weight="700" fill="#0f3d5e">Après-vente</text>
    <text x="810" y="198" font-size="14" font-weight="700" fill="#0f3d5e">et maintenance</text>
    <text x="810" y="218" font-size="11" fill="#6b7280">Techniciens SAV</text>
  </g>
  <!-- techniciens sous technique -->
  <line x1="450" y1="228" x2="450" y2="268" stroke="#9ca3af" stroke-width="2"/>
  <rect x="362" y="268" width="176" height="58" rx="9" fill="#f0fdf4" stroke="#15803d" stroke-width="2"/>
  <text x="450" y="294" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d" font-family="Segoe UI,Arial">Techniciens</text>
  <text x="450" y="313" text-anchor="middle" font-size="14" font-weight="700" fill="#15803d" font-family="Segoe UI,Arial">installateurs</text>
  <text x="450" y="360" text-anchor="middle" font-size="12" fill="#6b7280" font-family="Segoe UI,Arial">Figure 1 : Organigramme de SOLARA</text>
</svg>

<div class="box blue">Au démarrage, une petite entreprise ne peut pas payer six responsables. Certains postes sont donc cumulés : par exemple, le directeur général peut aussi assurer le service commercial, et le responsable technique peut superviser le service après-vente. Les services se séparent au fur et à mesure que l'activité grandit.</div>

<h4>3.2. Attributions et responsabilités</h4>
<table>
  <tr><th style="width:28%">Poste</th><th>Responsabilités</th></tr>
  <tr><td><b>Directeur général</b></td><td>Définit la stratégie, prend les grandes décisions, coordonne tous les services, représente l'entreprise auprès des banques, partenaires et autorités, et valide les gros devis.</td></tr>
  <tr><td><b>Responsable administratif et financier</b></td><td>Tient la comptabilité, gère la trésorerie, établit les factures et les fiches de paie, suit les dettes et créances, et s'occupe des déclarations fiscales et sociales.</td></tr>
  <tr><td><b>Responsable commercial</b></td><td>Recherche les clients, présente les offres, prépare les devis avec le service technique, négocie les ventes, gère la publicité et les réseaux sociaux de l'entreprise.</td></tr>
  <tr><td><b>Responsable technique</b></td><td>Réalise ou valide les études et le dimensionnement, planifie les chantiers, encadre les techniciens, contrôle la qualité et la sécurité des installations.</td></tr>
  <tr><td><b>Responsable des approvisionnements</b></td><td>Choisit les fournisseurs, passe les commandes, contrôle les livraisons, gère le magasin et déclenche les réapprovisionnements avant la rupture de stock.</td></tr>
  <tr><td><b>Techniciens installateurs</b></td><td>Posent les panneaux et supports, câblent et raccordent les équipements, mettent en service, expliquent l'utilisation au client et interviennent en maintenance.</td></tr>
</table>

<!-- ===================== 4. ACTIVITÉS ===================== -->
<h3 id="p4">4. Activités de l'entreprise</h3>

<h4>4.1. Activités commerciales</h4>
<ul>
  <li><b>Achat et vente des équipements photovoltaïques :</b> achat en gros auprès des fournisseurs, revente au détail avec une marge.</li>
  <li><b>Distribution des kits solaires :</b> kits complets prêts à installer (panneau, batterie, régulateur, lampes, prises USB) pour les petits besoins.</li>
  <li><b>Vente des accessoires et matériels électriques :</b> câbles, connecteurs, disjoncteurs, fusibles, coffrets, supports de fixation.</li>
</ul>

<h4>4.2. Activités techniques</h4>
<p>Une installation suit toujours les mêmes étapes :</p>
<table>
  <tr><th>Étape</th><th>Ce que fait le technicien</th></tr>
  <tr><td>1. Étude des besoins</td><td>Liste avec le client tous les appareils, leur puissance et leur durée d'utilisation par jour.</td></tr>
  <tr><td>2. Dimensionnement</td><td>Calcule la puissance des panneaux, la capacité des batteries, le calibre du régulateur et de l'onduleur.</td></tr>
  <tr><td>3. Installation des panneaux</td><td>Fixe les supports et les panneaux, orientés vers le sud et inclinés, sans ombre.</td></tr>
  <tr><td>4. Raccordement</td><td>Câble panneaux → régulateur → batteries → onduleur → tableau électrique, avec les protections.</td></tr>
  <tr><td>5. Mise en service</td><td>Vérifie les tensions, teste chaque circuit et explique au client comment utiliser le système.</td></tr>
</table>

<div class="box green">
<b>Exemple concret de dimensionnement (méthode simplifiée)</b><br>
Une boutique utilise : 4 lampes LED de 10 W pendant 5 h, un réfrigérateur de 100 W (fonctionnement réel estimé à 10 h/jour), un ventilateur de 50 W pendant 6 h.
<ul>
  <li>Énergie par jour : (4 × 10 × 5) + (100 × 10) + (50 × 6) = 200 + 1 000 + 300 = <b>1 500 Wh/jour</b>.</li>
  <li>Puissance des panneaux : on divise par les heures d'ensoleillement utiles retenues (ici 5 h) et par un rendement global d'environ 0,7 → 1 500 ÷ (5 × 0,7) ≈ <b>430 Wc</b>, soit par exemple 2 panneaux de 250 Wc.</li>
  <li>Batterie (système 24 V, 1 jour d'autonomie, décharge limitée à 50 %) : 1 500 ÷ (24 × 0,5) ≈ <b>125 Ah</b>, soit par exemple 2 batteries 12 V – 150 Ah en série.</li>
  <li>Onduleur : puissance totale des appareils = 40 + 100 + 50 = 190 W ; on prend une marge pour le démarrage du réfrigérateur → onduleur d'au moins <b>500 VA</b>.</li>
</ul>
Les heures d'ensoleillement et les rendements réels doivent être vérifiés pour le site et les équipements choisis avant tout devis.
</div>

<h4>4.3. Activités de maintenance</h4>
<ul>
  <li><b>Entretien des panneaux :</b> nettoyage de la poussière et des feuilles, contrôle des fixations et des câbles.</li>
  <li><b>Vérification des batteries et onduleurs :</b> mesure des tensions, contrôle des bornes, ventilation et voyants d'alarme.</li>
  <li><b>Dépannage :</b> recherche de la cause d'une panne (câble, fusible, régulateur, batterie usée) et réparation.</li>
  <li><b>Remplacement des équipements défectueux :</b> changement de la pièce en panne, sous garantie si possible.</li>
</ul>

<h4>4.4. Activités de communication et de prospection</h4>
<ul>
  <li><b>Publicité et promotion des produits :</b> affiches, radio locale, pages Facebook et WhatsApp, démonstrations sur les marchés.</li>
  <li><b>Recherche de nouveaux clients :</b> visites des villages, des commerçants, des écoles et des centres de santé.</li>
  <li><b>Sensibilisation aux avantages du solaire :</b> comparaison concrète entre le coût du carburant d'un groupe électrogène et celui d'une installation solaire sur plusieurs années.</li>
  <li><b>Fidélisation de la clientèle :</b> suivi après installation, contrats d'entretien, réductions pour les clients qui recommandent SOLARA.</li>
</ul>

<!-- ===================== 5. PROBLÈMES ===================== -->
<h2 id="p5">5. LES PROBLÈMES RENCONTRÉS</h2>

<h4>5.1. Problèmes financiers</h4>
<ul>
  <li><b>Coût élevé des équipements :</b> panneaux, batteries et onduleurs demandent un gros investissement de départ.</li>
  <li><b>Difficultés d'accès au financement :</b> les banques demandent des garanties qu'une jeune entreprise n'a pas toujours.</li>
  <li><b>Insuffisance du fonds de roulement :</b> l'entreprise manque d'argent pour acheter le stock en attendant d'être payée par les clients.</li>
</ul>

<h4>5.2. Problèmes techniques</h4>
<ul>
  <li><b>Manque de techniciens qualifiés :</b> peu de jeunes sont formés spécifiquement au photovoltaïque.</li>
  <li><b>Difficultés de dimensionnement :</b> un système mal calculé donne des batteries vides le soir ou des équipements surdimensionnés trop chers.</li>
  <li><b>Pannes et défaillances :</b> certains équipements bas de gamme tombent en panne rapidement.</li>
</ul>

<h4>5.3. Problèmes commerciaux</h4>
<ul>
  <li><b>Forte concurrence :</b> de nombreux vendeurs proposent du matériel solaire, parfois à très bas prix.</li>
  <li><b>Difficulté à trouver des clients</b> au démarrage, quand l'entreprise n'est pas encore connue.</li>
  <li><b>Méfiance de certains consommateurs</b> qui ont déjà acheté des produits de mauvaise qualité.</li>
</ul>

<h4>5.4. Problèmes d'approvisionnement</h4>
<ul>
  <li><b>Retards de livraison</b> des équipements importés.</li>
  <li><b>Fluctuation des prix</b> liée au taux de change et aux coûts de transport.</li>
  <li><b>Difficulté à trouver des fournisseurs fiables</b> qui livrent du matériel conforme à ce qui est annoncé.</li>
</ul>

<h4>5.5. Problèmes liés à la clientèle</h4>
<ul>
  <li><b>Méconnaissance du fonctionnement</b> des systèmes photovoltaïques.</li>
  <li><b>Faible pouvoir d'achat</b> d'une partie des clients, surtout en zone rurale.</li>
  <li><b>Mauvaise utilisation des installations :</b> branchement d'appareils trop puissants, batteries vidées complètement, panneaux jamais nettoyés.</li>
</ul>

<!-- ===================== 6. SOLUTIONS ===================== -->
<h2 id="p6">6. APPROCHES DE SOLUTIONS</h2>
<p>Le tableau suivant relie chaque type de problème aux solutions retenues.</p>
<table>
  <tr><th style="width:22%">Domaine</th><th style="width:34%">Problème principal</th><th>Solutions</th></tr>
  <tr><td><b>6.1. Financier</b></td><td>Investissement élevé, financement difficile, fonds de roulement faible</td><td>Recherche de partenaires financiers (banques, microfinance, ONG, programmes d'appui aux jeunes entrepreneurs) ; réinvestissement des bénéfices ; facilités de paiement adaptées (acompte puis paiement échelonné).</td></tr>
  <tr><td><b>6.2. Technique</b></td><td>Manque de compétences, erreurs de dimensionnement, pannes</td><td>Recrutement de techniciens compétents ; formation continue du personnel ; utilisation d'équipements fiables et certifiés avec garantie.</td></tr>
  <tr><td><b>6.3. Commercial</b></td><td>Concurrence, clients difficiles à trouver, méfiance</td><td>Stratégie marketing (réseaux sociaux, radio, démonstrations) ; amélioration de la qualité des services ; promotions ; fidélisation des clients.</td></tr>
  <tr><td><b>6.4. Approvisionnement</b></td><td>Retards, prix instables, fournisseurs peu fiables</td><td>Collaboration avec plusieurs fournisseurs ; constitution d'un stock de sécurité ; choix de fournisseurs au bon rapport qualité-prix.</td></tr>
  <tr><td><b>6.5. Clientèle</b></td><td>Méconnaissance, faible pouvoir d'achat, mauvaise utilisation</td><td>Sensibilisation et accompagnement ; conseils sur le choix des équipements ; service après-vente efficace avec une fiche d'utilisation remise à chaque client.</td></tr>
</table>

<!-- ===================== 7. PERSPECTIVES ===================== -->
<h2 id="p7">7. PERSPECTIVES DE L'ENTREPRISE</h2>
<div class="grid2">
  <div class="card">
    <h4>7.1. Court terme</h4>
    <ul>
      <li>Faire connaître l'entreprise.</li>
      <li>Attirer les premiers clients.</li>
      <li>Développer les ventes et les installations.</li>
      <li>Établir des relations avec des fournisseurs.</li>
    </ul>
  </div>
  <div class="card">
    <h4>7.2. Moyen terme</h4>
    <ul>
      <li>Augmenter le chiffre d'affaires.</li>
      <li>Élargir la clientèle.</li>
      <li>Recruter du personnel qualifié.</li>
      <li>Étendre les activités à d'autres localités.</li>
    </ul>
  </div>
</div>
<div class="card" style="margin-top:16px">
  <h4>7.3. Long terme</h4>
  <ul>
    <li>Devenir une entreprise de référence dans le secteur photovoltaïque.</li>
    <li>Ouvrir des agences dans plusieurs villes.</li>
    <li>Développer un réseau de distribution.</li>
    <li>Établir des partenariats internationaux.</li>
    <li>Participer au développement des énergies renouvelables.</li>
  </ul>
</div>

<!-- ===================== CONCLUSION ===================== -->
<h2 id="conclusion">II. CONCLUSION</h2>
<p>Le projet SOLARA part d'un constat simple : au Bénin, l'accès à l'électricité reste insuffisant, surtout en zone rurale, alors que le soleil est une ressource abondante et gratuite. L'entreprise propose d'en tirer profit en vendant, en installant et en entretenant des systèmes solaires photovoltaïques.</p>
<p>Ses objectifs sont clairs : fournir des équipements de qualité, réaliser des installations bien dimensionnées, assurer un service après-vente sérieux et faire grandir sa clientèle.</p>
<p>Sur le plan économique, SOLARA crée des emplois pour des jeunes techniciens et permet aux commerces et artisans de travailler sans interruption. Sur le plan social, elle améliore l'éclairage des foyers, les conditions d'étude des élèves et le fonctionnement des centres de santé.</p>
<p>En faisant connaître les avantages du solaire, l'entreprise contribue aussi à réduire l'usage des groupes électrogènes et participe à l'effort national pour élargir l'accès à l'électricité d'ici 2030.</p>
<p>Malgré les difficultés financières, techniques et commerciales identifiées, les solutions proposées permettent d'envisager une croissance progressive : d'abord s'implanter à Lokossa, puis s'étendre à d'autres villes et devenir une référence du photovoltaïque au Bénin. <b>SOLARA, c'est l'ambition d'apporter la lumière là où elle manque encore.</b></p>

<h3>Source</h3>
<p class="src">Gouvernement de la République du Bénin, <em>Pacte national pour l'énergie (Mission 300)</em>, publié par la Banque mondiale, 2025 : taux d'accès à l'électricité 2024 (national, urbain, rural) et objectif 2030.<br>
https://thedocs.worldbank.org/en/doc/bc5566963af7f243d2a3ea5fdf22f05a-0010012025/original/Benin-National-Energy-Compact-Mission-300.pdf</p>

<footer>SOLARA – Projet de création d'entreprise – Lokossa, Bénin</footer>
</main>
</div>
</body>
</html>
