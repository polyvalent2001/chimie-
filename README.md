<!DOCTYPE html>
<html lang="fr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Mon Livre de Chimie BPJEPS AAN</title>
<style>
:root{--bg:#04121f;--panel:#0b2338;--panel2:#10304b;--txt:#e8f6ff;--mut:#9dc0d8;--a:#22d3ee;--b:#3b82f6;--ok:#34d399;--ko:#fb7185;--warn:#fbbf24}
*{box-sizing:border-box}html{scroll-behavior:smooth}
body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;color:var(--txt);line-height:1.6;background:radial-gradient(1200px 700px at 80% -10%,#0e4a6e,transparent),radial-gradient(900px 600px at -10% 40%,#10336b,transparent),var(--bg);background-attachment:fixed;min-height:100vh}
.wrap{max-width:980px;margin:auto;padding:16px}
nav{position:sticky;top:0;z-index:9;background:rgba(4,18,31,.92);backdrop-filter:blur(10px);border-bottom:1px solid #1d4766}
.tabs{display:flex;gap:8px;overflow-x:auto;max-width:980px;margin:auto;padding:10px 16px}
button{font:inherit;cursor:pointer;color:var(--txt);background:var(--panel2);border:1px solid #2a5a7e;border-radius:12px;padding:9px 14px;box-shadow:0 4px 0 #061a2b;transition:transform .12s}
button:active{transform:translateY(3px);box-shadow:0 1px 0 #061a2b}
button.on,button.main{background:linear-gradient(135deg,var(--a),var(--b));color:#02121f;font-weight:700;border-color:transparent}
.bar{height:6px;background:#0a2035}.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--a),var(--ok));transition:width .4s}
section{display:none}section.on{display:block}
.hero{display:flex;flex-wrap:wrap;gap:30px;align-items:center;justify-content:center;padding:26px 0;perspective:1200px}
.book{width:210px;height:280px;position:relative;transform-style:preserve-3d;transform:rotateY(-28deg) rotateX(6deg);animation:float 6s ease-in-out infinite}
.book .f{position:absolute;inset:0;border-radius:4px 14px 14px 4px;background:linear-gradient(150deg,#0891b2,#1d4ed8 60%,#172554);transform:translateZ(22px);padding:22px;display:flex;flex-direction:column;justify-content:space-between;box-shadow:inset 10px 0 18px rgba(0,0,0,.35)}
.book .f b{font-size:28px;line-height:1.15}
.book .p{position:absolute;top:6px;bottom:6px;right:-22px;width:44px;transform:rotateY(90deg);background:repeating-linear-gradient(90deg,#f1f5f9 0 2px,#cbd5e1 2px 3px)}
.book .d{position:absolute;inset:0;background:#0f1f4d;transform:translateZ(-22px);border-radius:4px 14px 14px 4px;box-shadow:30px 30px 50px rgba(0,0,0,.55)}
@keyframes float{50%{transform:rotateY(-18deg) rotateX(2deg) translateY(-12px)}}
h1{font-size:clamp(28px,5vw,42px);margin:0 0 8px;line-height:1.15}h2{margin:.2em 0 .6em}h3{color:var(--a);margin:1.2em 0 .4em}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:16px;perspective:900px}
.tile{text-align:left;padding:16px;border-radius:18px;background:linear-gradient(160deg,#133a5a,#0a2035);box-shadow:0 8px 0 #051524,0 18px 30px rgba(0,0,0,.35);min-height:110px}
.tile:hover{transform:rotateX(7deg) rotateY(-6deg) translateY(-4px)}
.tile small{color:var(--mut);display:block}.tile.done{border-color:var(--ok)}
.card{background:linear-gradient(160deg,var(--panel2),var(--panel));border:1px solid #23506f;border-radius:18px;padding:20px;margin:16px 0;box-shadow:0 14px 34px rgba(0,0,0,.35)}
.tw{overflow-x:auto}table{border-collapse:collapse;width:100%;font-size:15px}th,td{border:1px solid #2a5a7e;padding:8px 10px;text-align:left;vertical-align:top}th{background:#0e3b5c}
.key,.trap,.oral{border-left:5px solid var(--a);background:rgba(34,211,238,.09);padding:10px 14px;border-radius:8px;margin:12px 0}
.trap{border-color:var(--warn);background:rgba(251,191,36,.1)}.oral{border-color:var(--ok);background:rgba(52,211,153,.1)}
textarea,input{width:100%;font:inherit;background:#061a2b;color:var(--txt);border:1px solid #2a5a7e;border-radius:10px;padding:10px}
textarea{min-height:100px}
.row{display:flex;gap:10px;flex-wrap:wrap;margin:10px 0}
.fields{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px}
.res{font-weight:700;color:var(--a);margin-top:10px}
.flip{perspective:1200px;height:270px;margin:16px auto;max-width:520px;cursor:pointer}
.in{position:relative;width:100%;height:100%;transform-style:preserve-3d;transition:transform .6s}
.flip.t .in{transform:rotateY(180deg)}
.face{position:absolute;inset:0;backface-visibility:hidden;-webkit-backface-visibility:hidden;display:flex;align-items:center;justify-content:center;text-align:center;padding:24px;border-radius:22px;font-size:20px;background:linear-gradient(145deg,#155e8a,#10295c);box-shadow:0 20px 40px rgba(0,0,0,.45)}
.face.back{transform:rotateY(180deg);background:linear-gradient(145deg,#0f766e,#0b3b4a)}
.opt{display:block;width:100%;text-align:left;margin:8px 0}
.opt.good{background:#065f46;border-color:var(--ok)}.opt.bad{background:#7f1d2d;border-color:var(--ko)}
.exp{color:var(--mut)}a{color:var(--a)}
@media (prefers-reduced-motion:reduce){.book{animation:none}}
@media print{body{background:#fff;color:#000}nav,button,textarea,.noprint{display:none!important}section{display:none!important}section#cours,section#tableau{display:block!important}
.chap{display:block!important}.card{background:#fff;box-shadow:none;border-color:#999;color:#000}th{background:#ddd}h3{color:#035}.key,.trap,.oral{background:#fff}.printnote{display:block!important;white-space:pre-wrap}}
.printnote{display:none}
</style></head><body>
<nav><div class="bar"><i id="pg"></i></div><div class="tabs" id="tabs"></div></nav>
<main class="wrap">
<section id="accueil">
 <div class="hero"><div class="book" aria-hidden="true"><div class="d"></div><div class="p"></div><div class="f"><span>BPJEPS AAN</span><b>MON LIVRE<br>DE CHIMIE</b><span>Maître-nageur sauveteur</span></div></div>
 <div style="max-width:460px"><h1>Réussir la chimie de l'eau de piscine</h1><p>10 chapitres, calculateurs, 30 flashcards et un examen blanc de 30 questions.</p><p id="stats" class="res"></p><button class="main" onclick="go('cours')">Commencer le cours</button></div></div>
 <div class="grid" id="tiles"></div>
</section>
<section id="cours"><div class="row noprint" id="chnav"></div><div id="chaps"></div></section>
<section id="calculs"><h2>Calculs corrigés</h2><div id="exos"></div><h2>Calculateurs</h2><div id="calc"></div></section>
<section id="tableau"></section>
<section id="cartes"><h2>30 flashcards</h2><p class="exp">Touchez la carte pour la retourner.</p><div class="flip" id="flip" tabindex="0" role="button"><div class="in"><div class="face"><div id="q"></div></div><div class="face back"><div id="r"></div></div></div></div>
<p id="fc" style="text-align:center"></p><div class="row" style="justify-content:center"><button onclick="mark(false)">À revoir</button><button class="main" onclick="mark(true)">Je sais</button><button onclick="shuffleCards()">Mélanger</button></div></section>
<section id="examen"><h2>Examen blanc : 30 questions</h2><p class="exp">Entraînement personnel, ce n'est pas un sujet officiel. Objectif conseillé : 24/30.</p><div id="quiz"></div><div class="row"><button class="main" onclick="correct()">Corriger</button><button onclick="newExam()">Recommencer</button></div><div id="score" class="card" hidden></div></section>
<section id="notes"><h2>Mes notes</h2><textarea id="gen" style="min-height:240px" placeholder="Vos remarques, les consignes de votre formateur..."></textarea><div class="row"><button onclick="exportNotes()">Afficher toutes mes notes (à copier)</button></div><textarea id="exp" hidden readonly></textarea><p class="exp">Les notes restent dans ce navigateur, sur cet appareil. Gardez une copie des plus importantes.</p></section>
<p class="exp noprint" style="font-size:13px">Sources réglementaires : <a href="https://aida.ineris.fr/node/45265" target="_blank" rel="noopener">limites et références de qualité (arrêté du 26 mai 2021 modifié)</a> et <a href="https://aida.ineris.fr/reglementation/arrete-191225-relatif-dispositions-techniques-applicables-piscines-mentionnees-a" target="_blank" rel="noopener">dispositions techniques (arrêté du 19 décembre 2025)</a>. Consultées en décembre 2026. Les valeurs « d'usage » ne sont pas réglementaires : suivez celles de votre formateur et le POSS de l'établissement.</p>
</main>
<script>
const T=(h,rows)=>'<div class="tw"><table><tr>'+h.map(x=>'<th>'+x+'</th>').join('')+'</tr>'+rows.map(r=>'<tr>'+r.map(x=>'<td>'+x+'</td>').join('')+'</tr>').join('')+'</table></div>';
const U=a=>'<ul>'+a.map(x=>'<li>'+x+'</li>').join('')+'</ul>';
const K=x=>'<div class="key"><b>À retenir.</b> '+x+'</div>',P=x=>'<div class="trap"><b>Piège d\'examen.</b> '+x+'</div>',O=(q,a)=>'<div class="oral"><b>À l\'oral : '+q+'</b><br>'+a+'</div>',H=x=>'<h3>'+x+'</h3>';
const CH=[
["Le pH et l'équilibre de l'eau",
"Le pH mesure l'acidité de l'eau sur une échelle de 0 à 14 : 7 est neutre, en dessous l'eau est acide, au-dessus elle est basique. L'échelle est logarithmique : une unité d'écart correspond à un facteur 10."
+H("Valeurs réglementaires")+T(["Eau","pH"],[["Eau douce traitée au chlore","6,9 à 7,7"],["Eau de mer ou fortement minéralisée, au chlore","7,5 à 8,2"]])
+H("Le pH commande l'efficacité du chlore")+T(["pH","Chlore sous forme active HOCl (environ, à 25 °C)"],[["6,9","80 %"],["7,2","67 %"],["7,4","56 %"],["7,5","50 %"],["7,7","39 %"],["8,0","24 %"]])
+H("Conséquences")+T(["pH trop bas","pH trop haut"],[["Irritations, corrosion des métaux, attaque des joints","Désinfection faible, tartre, eau trouble, irritations"]])
+H("Corriger")+U(["pH trop haut : pH moins (acide sulfurique, bisulfate de sodium) ou injection de CO₂.","pH trop bas : pH plus (carbonate de sodium).","Vérifier d'abord le TAC, puis corriger progressivement et recontrôler."])
+K("On règle le pH avant de juger le chlore.")+P("Beaucoup de chlore ne veut pas dire eau bien désinfectée : avec un pH haut, il agit mal.")
+O("Pourquoi surveiller le pH ?","Il conditionne l'efficacité du désinfectant, le confort des baigneurs et la durée de vie des installations.")],
["Le chlore et ses différentes formes",
"Le chlore désinfecte (il détruit les micro-organismes), oxyde les matières organiques et laisse un effet rémanent dans le bassin."
+H("Les formes à connaître")+T(["Nom","Définition"],[["Chlore libre","Disponible pour désinfecter : HOCl + OCl⁻ (et la part liée au stabilisant)"],["Chlore libre actif (HOCl)","La forme la plus désinfectante"],["Ion hypochlorite (OCl⁻)","Désinfecte beaucoup moins vite"],["Chlore combiné","Chloramines : chlore fixé sur des matières azotées"],["Chlore total","Chlore libre + chlore combiné"]])
+H("Valeurs réglementaires")+T(["Situation","Exigence"],[["Stabilisant < 15 mg/L","Chlore libre actif : 0,4 à 1,4 mg/L"],["Stabilisant ≥ 15 mg/L","Chlore disponible : 2 à 5 mg/L"],["Tous bassins au chlore","Chlore combiné : 0,6 mg/L maximum"]])
+'<p>Les bassins alimentés en eau de mer ont des règles à part.</p>'
+H("Comment obtenir le chlore libre actif")+'<p>Sans stabilisant : <b>chlore actif = chlore libre × fraction HOCl</b> (voir chapitre 1). Exemple : 1,5 mg/L à pH 7,4 donne environ 0,84 mg/L.</p>'
+K("CT = CL + CC, donc CC = CT − CL.")+P("La plage 0,4 à 1,4 mg/L concerne le chlore <b>actif</b>, pas le chlore libre lu avec la DPD1.")
+O("Que faire si le chlore est insuffisant ?","Vérifier le pH, la régulation, l'injection, le stock de produit et la filtration ; prévenir le responsable ; recontrôler. Selon la gravité, faire évacuer le bassin.")],
["Les analyses DPD1 et DPD3",
"La DPD est un réactif qui colore l'eau en rose : plus la teinte est forte, plus il y a de chlore. On lit avec un photomètre ou un comparateur."
+H("Méthode pas à pas")+'<ol><li>Rincer la cuve avec l\'eau du bassin.</li><li>Prélever à distance des arrivées d\'eau, environ 30 cm sous la surface.</li><li>Ajouter la <b>DPD1</b>, dissoudre, lire tout de suite : <b>chlore libre</b>.</li><li>Garder la même cuve, ajouter la <b>DPD3</b>, attendre le temps de la notice (souvent 2 minutes) : <b>chlore total</b>.</li><li>Calculer CC = CT − CL.</li><li>Noter les résultats dans le carnet sanitaire.</li></ol>'
+H("Les erreurs qui faussent tout")+U(["Toucher la pastille avec les doigts.","Cuve sale ou avec des traces de DPD3 (elle fait réagir le chlore combiné dès la mesure DPD1).","Lire trop tard.","Réactif périmé ou non adapté à l'appareil.","Chlore très élevé : la couleur peut disparaître et faire croire à zéro. Refaire avec une dilution."])
+K("DPD1 = libre. DPD1 + DPD3 = total.")+P("La DPD3 ne donne pas directement le chlore combiné : il faut faire la soustraction.")
+O("Vous lisez CL = 1,6 et CT = 2,4. Conclusion ?","CC = 0,8 mg/L : au-dessus de la limite de 0,6 mg/L. Il faut agir sur l'hygiène, l'eau neuve, la filtration et la ventilation.")],
["Les chloramines et le NCl₃",
"Le chlore réagit avec l'azote apporté par les baigneurs (sueur, urine, cosmétiques, peaux mortes) et forme des chloramines."
+T(["Chloramine","Formule","Particularité"],[["Monochloramine","NH₂Cl","Reste surtout dans l'eau"],["Dichloramine","NHCl₂","Odeur, irritation"],["Trichloramine","NCl₃","Très volatile, passe dans l'air, irrite yeux et voies respiratoires"]])
+H("Signes d'alerte")+U(["Forte « odeur de chlore ».","Yeux rouges, toux, gêne respiratoire, surtout chez les maîtres-nageurs et les enfants."])
+H("Prévenir et réduire")+U(["Douche savonnée, passage aux toilettes, bonnet, pédiluve.","Apport d'eau neuve et bonne filtration.","Ventilation et renouvellement d'air du hall.","Déchloraminateur UV si l'installation en possède un."])
+'<p>Repère d\'usage pour l\'air : viser moins de 0,3 mg/m³ de trichloramine (valeur de confort souvent citée par l\'INRS).</p>'
+K("Chlore combiné dans l'eau : 0,6 mg/L maximum.")+P("L'odeur forte signale plutôt des chloramines qu'un excès de bon chlore.")
+O("Quelle est la première prévention ?","L'hygiène des baigneurs, car elle limite l'azote apporté dans l'eau.")],
["Le TAC (titre alcalimétrique complet)",
"Le TAC mesure surtout les bicarbonates et carbonates. C'est le <b>tampon</b> qui stabilise le pH. Il s'exprime en degrés français : 1 °f = 10 mg/L de CaCO₃."
+T(["TAC","Effet"],[["Trop bas","pH instable qui varie brusquement, eau agressive"],["Trop haut","pH difficile à corriger, tendance au tartre et au trouble"]])
+'<p>Plage d\'usage (non réglementaire) : environ <b>10 à 20 °f</b>. Certains formateurs donnent 8 à 15 °f.</p>'
+H("Corriger")+U(["Augmenter : bicarbonate de sodium.","Diminuer : apport d'acide fractionné, ou dilution avec une eau moins alcaline."])
+K("TAC d'abord, pH ensuite.")+P("Le TAC n'est pas le TH : le TAC concerne l'alcalinité, le TH la dureté.")
+O("Votre pH bouge sans cesse, que vérifiez-vous ?","Le TAC, puis la régulation, les sondes et l'injection.")],
["Le TH (titre hydrotimétrique)",
"Le TH mesure la dureté, c'est-à-dire surtout le calcium et le magnésium. 1 °f = 10 mg/L de CaCO₃."
+T(["TH","Eau","Risque"],[["Bas (< 10 °f)","Douce","Corrosion, attaque des joints"],["Moyen (10 à 25 °f)","Équilibrée","Zone de confort"],["Élevé (> 25 °f)","Dure","Tartre sur les parois, filtres et échangeurs"]])
+'<p>Ces seuils sont des repères d\'usage, pas des limites réglementaires.</p>'
+H("Corriger")+U(["Augmenter : chlorure de calcium.","Diminuer : dilution avec une eau plus douce, adoucissement de l'eau d'appoint, détartrage des équipements."])
+H("Équilibre de l'eau")+'<p>pH, TAC, TH et température s\'étudient ensemble (balance de Taylor) pour savoir si l\'eau est agressive, équilibrée ou entartrante.</p>'
+K("TH haut = tartre. TH bas = eau agressive.")+P("La température joue aussi : une eau chaude entartre plus facilement.")
+O("Quel produit chloré fait monter le TH ?","L'hypochlorite de calcium.")],
["Le stabilisant (acide isocyanurique)",
"Il protège le chlore des rayons UV. Il est utile surtout en plein air, mais il <b>retient une partie du chlore</b> et ralentit la désinfection."
+T(["Repère","Valeur"],[["Limite maximale","75 mg/L"],["Seuil qui change la règle du chlore","15 mg/L"],["Chlore disponible si ≥ 15 mg/L","2 à 5 mg/L"]])
+H("D'où vient-il ?")+'<p>Des chlores stabilisés (dichloro et trichloroisocyanuriques) ou d\'un ajout volontaire d\'acide isocyanurique. Il s\'accumule dans l\'eau.</p>'
+H("En cas d'excès")+'<p>La filtration et le chlore ne l\'éliminent pas. Il faut <b>renouveler une partie de l\'eau</b> et utiliser un chlore non stabilisé.</p><p><b>Volume à remplacer = V × (1 − valeur visée / valeur mesurée)</b></p>'
+K("75 mg/L maximum, et on le baisse par dilution.")+P("En intérieur, sans UV, le stabilisant a peu d'intérêt.")
+O("Qu'est-ce que la surstabilisation ?","Un excès de stabilisant : le test montre du chlore mais il agit trop lentement.")],
["La turbidité",
"La turbidité mesure le trouble de l'eau dû aux particules en suspension. Unité : NFU."
+T(["Critère","Exigence"],[["Turbidité en sortie de filtre","0,5 NFU (référence de qualité)"],["Transparence du bassin","On voit parfaitement les lignes de nage, ou un repère sombre de 0,30 m de côté au point le plus profond"]])
+H("Causes")+U(["Filtre encrassé ou défaillant, temps de recyclage trop long.","Forte fréquentation, hygiène insuffisante.","pH, TAC ou TH déséquilibrés.","Manque de désinfectant, développement d'algues."])
+H("Conduite à tenir")+U(["Si le fond n'est plus parfaitement visible : <b>faire sortir les baigneurs</b>, car une noyade pourrait passer inaperçue.","Alerter le responsable, contrôler eau et filtration.","Laver le filtre et floculer si nécessaire.","Rouvrir seulement quand la transparence est revenue."])
+K("La transparence est d'abord une question de sécurité.")+P("Le 0,5 NFU se mesure en sortie de filtre, pas au milieu du bassin.")
+O("Pourquoi le MNS est-il concerné ?","La surveillance impose de voir le fond et tout corps immergé.")],
["Le traitement de l'eau",
"Le circuit classique : reprise (goulottes, bonde de fond) → bac tampon → préfiltre → pompes → floculant → filtre → chauffage → désinfectant → refoulement vers le bassin."
+H("Règles réglementaires")+U(["Au moins une filtration et une désinfection.","Désinfectant injecté <b>après</b> la filtration, asservi aux pompes de recyclage.","Jamais d'injection directement dans le bassin.","Au moins <b>30 L d'eau neuve par jour et par baigneur</b> (50 L recommandés)."])
+H("Durées maximales de recyclage (bassins ouverts ou rénovés depuis 2022)")+T(["Bassin","Durée"],[["Plongeon, fosse de plongée","8 h"],["Autres bassins de plus de 1,50 m","4 h"],["Autres bassins jusqu'à 1,50 m","1 h 30"],["Réception de toboggan","1 h"],["Bain à remous ≥ 10 m³","30 min"],["Pataugeoire, bain à remous < 10 m³","15 min"]])
+'<p>Pour les bassins ouverts avant 2022 : pataugeoire 30 min ; les durées de 8 h, 4 h et 1 h 30 restent les mêmes.</p>'
+H("Étapes clés")+T(["Étape","Rôle"],[["Préfiltration","Arrêter cheveux et gros débris"],["Floculation","Regrouper les fines particules pour que le filtre les retienne"],["Filtration","Retirer les particules"],["Lavage du filtre","Nettoyer à contre-courant"],["Désinfection","Détruire les micro-organismes"]])
+H("Autres références à connaître")+T(["Paramètre","Valeur"],[["Trihalométhanes (THM)","100 µg/L maximum (20 µg/L en référence pour les bains à remous)"],["Carbone organique total","5 mg/L"],["Chlorures","250 mg/L"],["Température des bains à remous","36 °C maximum, 33 °C en référence"],["E. coli, entérocoques, Pseudomonas, staphylocoques pathogènes","Absence dans 100 mL"]])
+K("Débit de recyclage = volume ÷ durée.")+P("Recycler n'est pas renouveler : l'eau neuve est un apport en plus.")
+O("À quoi sert le floculant ?","Il agglomère les particules trop fines pour être retenues par le filtre.")],
["Les produits chimiques et la sécurité",
"Lire l'étiquette et la <b>fiche de données de sécurité (FDS)</b> avant toute manipulation. Seules les personnes formées et habilitées manipulent les produits."
+T(["Produit","Usage","Danger principal"],[["Hypochlorite de sodium (javel)","Désinfection","Corrosif ; gaz chlore au contact d'un acide"],["Hypochlorite de calcium","Désinfection","Comburant ; incendie ou explosion avec des matières organiques ou un chlore stabilisé"],["Chlore gazeux","Désinfection","Gaz toxique"],["Acide sulfurique / bisulfate","pH moins","Brûlures"],["Carbonate de sodium","pH plus","Irritant"]])
+H("Règles d'or")+U(["<b>Ne jamais mélanger</b> chlore et acide, ni deux types de chlore.","Stocker séparément, dans un local ventilé, fermé, avec bacs de rétention.","Gants, lunettes ou écran, vêtements et protection respiratoire adaptés.","Toujours verser le produit dans l'eau, jamais l'eau sur l'acide."])
+H("En cas d'accident")+U(["Se protéger, faire évacuer, ne pas s'exposer pour secourir.","Alerter : 18 ou 112 (pompiers), 15 (SAMU), centre antipoison.","Peau ou yeux : rincer abondamment au moins 15 minutes.","Inhalation : amener à l'air libre si c'est sans danger pour vous.","Ingestion : ne pas faire vomir."])
+K("Protéger, alerter, secourir.")+P("Neutraliser un acide avec de la javel est très dangereux : cela libère du chlore gazeux.")
+O("Fuite de chlore : première action ?","Se mettre en sécurité, faire évacuer dos au vent ou hors de la zone, puis alerter. Suivre le POSS.")]
];
const FC=[["pH réglementaire en eau douce chlorée ?","6,9 à 7,7"],["pH en eau de mer chlorée ?","7,5 à 8,2"],["Que se passe-t-il pour le chlore si le pH monte ?","La part active HOCl diminue"],["Forme la plus désinfectante ?","L'acide hypochloreux HOCl"],["Formule du chlore total ?","CT = chlore libre + chlore combiné"],["Que mesure la DPD1 ?","Le chlore libre"],["Que mesurent DPD1 + DPD3 ?","Le chlore total"],["Comment calculer le chlore combiné ?","CT − CL"],["Limite du chlore combiné ?","0,6 mg/L"],["Chlore actif sans stabilisant ?","0,4 à 1,4 mg/L"],["Chlore disponible avec stabilisant ≥ 15 mg/L ?","2 à 5 mg/L"],["Limite du stabilisant ?","75 mg/L"],["Comment baisser le stabilisant ?","En renouvelant de l'eau"],["Rôle du stabilisant ?","Protéger le chlore des UV"],["Formule de la trichloramine ?","NCl₃"],["Source principale des chloramines ?","L'azote apporté par les baigneurs"],["Que signifie TAC ?","Titre alcalimétrique complet"],["Rôle du TAC ?","Stabiliser le pH (effet tampon)"],["Produit pour augmenter le TAC ?","Bicarbonate de sodium"],["Que mesure le TH ?","La dureté : calcium et magnésium"],["1 °f équivaut à ?","10 mg/L de CaCO₃"],["Turbidité de référence en sortie de filtre ?","0,5 NFU"],["Fond du bassin invisible : que faire ?","Faire sortir les baigneurs et alerter"],["Apport minimal d'eau neuve ?","30 L par jour et par baigneur"],["Recyclage d'un bassin de plus de 1,50 m ?","4 h maximum"],["Recyclage d'un bassin jusqu'à 1,50 m ?","1 h 30 maximum"],["Où injecter le désinfectant ?","Après la filtration, jamais dans le bassin"],["Rôle du floculant ?","Agglomérer les fines particules"],["Chlore + acide donne ?","Un gaz toxique : le chlore"],["Document de sécurité d'un produit ?","La FDS, fiche de données de sécurité"]];
/* [question, bonne réponse, fausse, fausse, explication] */
const QZ=[
["Quel pH est conforme en eau douce chlorée ?","7,3","6,6","8,0","La plage est 6,9 à 7,7."],
["Quand le pH passe de 7,2 à 8,0, la désinfection :","devient moins efficace","devient plus efficace","reste identique","HOCl passe d'environ 67 % à 24 %."],
["Pour baisser le pH, on utilise :","un acide ou du CO₂","du carbonate de sodium","du bicarbonate de sodium","Le carbonate fait monter le pH."],
["Un pH trop bas favorise surtout :","la corrosion","le tartre","la formation de calcaire sur les filtres","Une eau acide attaque métaux et joints."],
["Le chlore total est égal à :","chlore libre + chlore combiné","chlore actif + stabilisant","chlore libre − chlore combiné","Définition du chlore total."],
["La forme la plus désinfectante est :","HOCl","OCl⁻","NH₂Cl","L'acide hypochloreux agit le plus vite."],
["Sans stabilisant, le chlore libre actif doit être :","entre 0,4 et 1,4 mg/L","entre 2 et 5 mg/L","inférieur à 0,6 mg/L","2 à 5 concerne le chlore disponible en bassin stabilisé."],
["Avec 30 mg/L de stabilisant, on contrôle :","le chlore disponible, de 2 à 5 mg/L","le chlore actif, de 0,4 à 1,4 mg/L","seulement le chlore combiné","Au-delà de 15 mg/L, on raisonne en chlore disponible."],
["La DPD1 seule indique :","le chlore libre","le chlore total","le chlore combiné","La DPD3 est nécessaire pour le total."],
["CL = 1,2 et CT = 1,5 mg/L. Le chlore combiné vaut :","0,3 mg/L","2,7 mg/L","1,5 mg/L","1,5 − 1,2 = 0,3."],
["CL = 2,0 et CT = 2,9 mg/L. La situation est :","non conforme : CC trop élevé","conforme pour le chlore combiné","impossible à juger","CC = 0,9, supérieur à 0,6."],
["Une cuve contaminée par la DPD3 risque de :","fausser le chlore libre vers le haut","fausser le pH vers le bas","effacer le chlore total","L'iodure de la DPD3 fait réagir le combiné."],
["La chloramine la plus volatile est :","NCl₃","NH₂Cl","HOCl","La trichloramine passe dans l'air."],
["Pour limiter les chloramines, il faut d'abord :","renforcer l'hygiène des baigneurs","ajouter du stabilisant","couper la ventilation","Moins d'azote apporté, moins de chloramines."],
["Le TAC sert surtout à :","stabiliser le pH","désinfecter","filtrer","C'est le pouvoir tampon."],
["Un TAC très bas entraîne :","un pH instable","un pH bloqué","un excès de stabilisant","Sans tampon, le pH varie vite."],
["Le TH mesure :","la dureté de l'eau","le trouble de l'eau","la quantité de chlore","Calcium et magnésium."],
["Un TH élevé favorise :","le tartre","la corrosion","la baisse du stabilisant","Le calcaire se dépose."],
["La limite du stabilisant est :","75 mg/L","15 mg/L","150 mg/L","15 mg/L est le seuil qui change la règle du chlore."],
["Pour réduire un excès de stabilisant :","renouveler une partie de l'eau","laver seulement le filtre","ajouter du chlore stabilisé","Il n'est ni filtré ni détruit par le chlore."],
["La référence de turbidité en sortie de filtre est :","0,5 NFU","5 NFU","0,05 NFU","Référence de qualité."],
["On ne voit plus le fond du grand bassin :","on fait sortir les baigneurs","on attend le contrôle de l'ARS","on poursuit en surveillant mieux","La sécurité des personnes prime."],
["L'apport minimal d'eau neuve est de :","30 L par jour et par baigneur","30 L par semaine et par baigneur","3 L par jour et par baigneur","50 L sont recommandés."],
["Durée maximale de recyclage d'un bassin de 2 m de profondeur (hors fosse) :","4 h","1 h 30","8 h","Profondeur supérieure à 1,50 m."],
["Le désinfectant s'injecte :","après la filtration","directement dans le bassin","avant le préfiltre","Règle réglementaire."],
["Le floculant permet de :","retenir les particules très fines","augmenter le pH","neutraliser le stabilisant","Il les agglomère avant le filtre."],
["Mélanger javel et acide :","libère du chlore gazeux","améliore la désinfection","neutralise sans risque","Accident grave classique."],
["Une projection de produit dans l'œil :","rincer au moins 15 minutes et alerter","frotter puis attendre","mettre un neutralisant acide","Rinçage abondant immédiat."],
["La limite des THM est de :","100 µg/L","100 mg/L","5 µg/L","Somme de quatre composés."],
["Un bassin de 300 m³ recyclé en 1 h 30 demande un débit de :","200 m³/h","450 m³/h","300 m³/h","300 ÷ 1,5 = 200."]];
const EX=[
["Chlore combiné","CL = 1,4 mg/L, CT = 2,1 mg/L. CC ?","CC = 2,1 − 1,4 = <b>0,7 mg/L</b>. Au-dessus de 0,6 : non conforme."],
["Chlore libre actif","Sans stabilisant, CL = 1,2 mg/L, pH 7,5 (25 °C).","Fraction HOCl ≈ 50 %. Actif ≈ 1,2 × 0,50 = <b>0,6 mg/L</b>. Conforme."],
["Volume d'un bassin","25 m × 12,5 m, profondeur moyenne 1,8 m.","V = 25 × 12,5 × 1,8 = <b>562,5 m³</b>."],
["Débit de recyclage","Ce bassin doit être recyclé en 4 h au plus.","Q = 562,5 ÷ 4 = <b>140,6 m³/h</b> minimum."],
["Eau neuve","400 baigneurs dans la journée.","400 × 30 = 12 000 L = <b>12 m³</b> minimum (20 m³ si 50 L)."],
["Excès de stabilisant","V = 500 m³, mesuré 100 mg/L, objectif 50 mg/L (eau neuve sans stabilisant).","500 × (1 − 50/100) = <b>250 m³</b> à remplacer, progressivement."],
["Dilution d'une mesure","5 mL d'eau du bassin + 5 mL d'eau déminéralisée, lecture 3,2 mg/L.","3,2 × 2 = <b>6,4 mg/L</b>."]];
const $=s=>document.querySelector(s);
let S={read:{},known:{},best:null,notes:{}};
try{Object.assign(S,JSON.parse(localStorage.getItem('livrechimie')||'{}'))}catch(e){}
const save=()=>{try{localStorage.setItem('livrechimie',JSON.stringify(S))}catch(e){}progress()};
const TABS=[['accueil','Accueil'],['cours','Cours'],['calculs','Calculs'],['tableau','Tableau'],['cartes','Flashcards'],['examen','Examen blanc'],['notes','Notes']];
$('#tabs').innerHTML=TABS.map(t=>`<button data-t="${t[0]}" onclick="go('${t[0]}')">${t[1]}</button>`).join('')+'<button onclick="print()">Imprimer</button>';
function go(id){document.querySelectorAll('section').forEach(s=>s.classList.toggle('on',s.id===id));document.querySelectorAll('[data-t]').forEach(b=>b.classList.toggle('on',b.dataset.t===id));scrollTo(0,0)}
let cur=0;
$('#chaps').innerHTML=CH.map((c,i)=>`<article class="card chap" id="ch${i}" style="display:none"><h2>${i+1}. ${c[0]}</h2><p>${c[1]}</p><h3 class="noprint">Mes notes sur ce chapitre</h3><textarea data-n="${i}"></textarea><div class="printnote"></div><div class="row noprint"><button onclick="chapter(${i-1})" ${i?'':'disabled'}>Précédent</button><button class="main" onclick="done(${i})">J'ai compris ce chapitre</button><button onclick="chapter(${i+1})" ${i<9?'':'disabled'}>Suivant</button></div></article>`).join('');
$('#chnav').innerHTML=CH.map((c,i)=>`<button data-c="${i}" title="${c[0]}" onclick="chapter(${i})">${i+1}</button>`).join('');
function chapter(i){if(i<0||i>9)return;cur=i;CH.forEach((c,k)=>$('#ch'+k).style.display=k===i?'block':'none');document.querySelectorAll('[data-c]').forEach(b=>b.classList.toggle('on',+b.dataset.c===i));scrollTo(0,0)}
function done(i){S.read[i]=1;save();if(i<9)chapter(i+1);else go('cartes')}
document.querySelectorAll('textarea[data-n],#gen').forEach(t=>{const k=t.dataset.n??'gen';t.value=S.notes[k]||'';const pn=t.parentNode.querySelector('.printnote');if(pn&&t.value)pn.textContent='Mes notes : '+t.value;t.oninput=()=>{S.notes[k]=t.value;if(pn)pn.textContent=t.value?'Mes notes : '+t.value:'';save()}});
function exportNotes(){const e=$('#exp');e.hidden=false;e.value=Object.entries(S.notes).filter(x=>x[1]).map(([k,v])=>(k==='gen'?'Notes générales':'Chapitre '+(+k+1))+' :\n'+v).join('\n\n')||'Aucune note pour le moment.';e.select()}
function progress(){const r=Object.keys(S.read).length,k=Object.values(S.known).filter(Boolean).length,b=S.best;
const p=Math.round(r/10*50+k/30*25+(b||0)/30*25);$('#pg').style.width=p+'%';
$('#stats').textContent=`Progression ${p} % · ${r}/10 chapitres · ${k}/30 cartes · meilleur examen : ${b===null?'pas encore passé':b+'/30'}`;
$('#tiles').innerHTML=CH.map((c,i)=>`<button class="tile ${S.read[i]?'done':''}" onclick="go('cours');chapter(${i})"><small>Chapitre ${i+1}${S.read[i]?' · validé ✓':''}</small><b>${c[0]}</b></button>`).join('')}
$('#tableau').innerHTML='<h2>Tableau récapitulatif</h2><div class="card">'+T(["Paramètre","Valeur","Nature","Si problème"],[
["pH (eau douce au chlore)","6,9 à 7,7","Limite","Vérifier TAC, corriger"],["pH (eau de mer au chlore)","7,5 à 8,2","Limite","Corriger"],["Chlore libre actif (stabilisant < 15)","0,4 à 1,4 mg/L","Limite","pH, injection, régulation"],["Chlore disponible (stabilisant ≥ 15)","2 à 5 mg/L","Limite","Injection, régulation"],["Chlore combiné","≤ 0,6 mg/L","Limite","Hygiène, eau neuve, air"],["Stabilisant","≤ 75 mg/L","Limite","Renouveler l'eau"],["THM","≤ 100 µg/L","Limite","Eau neuve, filtration"],["Turbidité sortie filtre","0,5 NFU","Référence","Lavage, floculation"],["Carbone organique total","5 mg/L","Référence","Eau neuve, filtration"],["Chlorures","250 mg/L","Référence","Eau neuve"],["Eau neuve","≥ 30 L/jour/baigneur","Obligation","Augmenter l'apport"],["Transparence","Fond parfaitement visible","Limite","Évacuer le bassin"],["TAC","≈ 10 à 20 °f","Usage","Bicarbonate ou acide"],["TH","≈ 10 à 25 °f","Usage","Calcium ou dilution"]])+'</div>';
$('#exos').innerHTML=EX.map((e,i)=>`<div class="card"><b>Exercice ${i+1} : ${e[0]}</b><p>${e[1]}</p><details><summary>Voir la correction</summary><p>${e[2]}</p></details></div>`).join('');
const n=v=>parseFloat(String(v).replace(',','.')),f=x=>x.toLocaleString('fr-FR',{maximumFractionDigits:2});
const CALC=[
["Chlore combiné et actif",["Chlore libre (mg/L)","Chlore total (mg/L)","pH (25 °C, sans stabilisant)"],([l,t,p])=>t<l?"Le total doit être au moins égal au libre.":`Combiné : ${f(t-l)} mg/L. Actif estimé : ${f(l/(1+Math.pow(10,p-7.5)))} mg/L.`],
["Volume et débit",["Longueur (m)","Largeur (m)","Profondeur moyenne (m)","Durée de recyclage (h)"],([a,b,c,h])=>h>0?`Volume : ${f(a*b*c)} m³. Débit : ${f(a*b*c/h)} m³/h.`:"La durée doit être supérieure à 0."],
["Eau neuve du jour",["Nombre de baigneurs"],([b])=>`Minimum : ${f(b*.03)} m³ (conseillé : ${f(b*.05)} m³).`],
["Eau à remplacer (stabilisant)",["Volume (m³)","Mesuré (mg/L)","Visé (mg/L)"],([v,m,c])=>m>c?`${f(v*(1-c/m))} m³`:"Aucun remplacement nécessaire."]];
$('#calc').innerHTML=CALC.map((c,i)=>`<div class="card"><b>${c[0]}</b><div class="fields">${c[1].map(l=>`<label>${l}<input inputmode="decimal" data-k="${i}"></label>`).join('')}</div><div class="res" id="res${i}" aria-live="polite"></div></div>`).join('');
$('#calc').oninput=e=>{const i=+e.target.dataset.k,v=[...document.querySelectorAll(`[data-k="${i}"]`)].map(x=>n(x.value));$('#res'+i).textContent=v.every(x=>x>=0)?CALC[i][2](v):''};
const mix=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
let order=FC.map((x,i)=>i),pos=0;
function card(){$('#flip').classList.remove('t');const i=order[pos];$('#q').textContent=FC[i][0];$('#r').textContent=FC[i][1];$('#fc').textContent=`Carte ${pos+1}/30${S.known[i]?' · acquise ✓':''}`}
function mark(v){S.known[order[pos]]=v;save();pos=(pos+1)%30;card()}
function shuffleCards(){order=mix(order);pos=0;card()}
$('#flip').onclick=()=>$('#flip').classList.toggle('t');
$('#flip').onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();$('#flip').click()}};
let exam=[],ans={},checked=false;
function newExam(){ans={};checked=false;$('#score').hidden=true;exam=mix(QZ).map(q=>({q:q[0],good:q[1],e:q[4],o:mix(q.slice(1,4))}));
$('#quiz').innerHTML=exam.map((x,i)=>`<div class="card" id="qq${i}"><b>${i+1}. ${x.q}</b>${x.o.map((o,k)=>`<button class="opt" onclick="pick(${i},${k})">${o}</button>`).join('')}<div class="exp"></div></div>`).join('')}
function pick(i,k){if(checked)return;ans[i]=k;document.querySelectorAll(`#qq${i} .opt`).forEach((b,j)=>b.classList.toggle('on',j===k))}
function correct(){if(checked)return;const miss=30-Object.keys(ans).length;if(miss&&!correct.warned){correct.warned=true;$('#score').hidden=false;$('#score').textContent=`Il reste ${miss} question(s) sans réponse. Touchez « Corriger » à nouveau pour corriger quand même.`;return}
checked=true;correct.warned=false;let s=0;exam.forEach((x,i)=>{const ok=x.o[ans[i]]===x.good;if(ok)s++;document.querySelectorAll(`#qq${i} .opt`).forEach((b,j)=>{b.classList.remove('on');if(x.o[j]===x.good)b.classList.add('good');else if(ans[i]===j)b.classList.add('bad')});$(`#qq${i} .exp`).textContent=(ok?'Juste. ':'À revoir. ')+x.e});
S.best=Math.max(S.best||0,s);save();$('#score').hidden=false;$('#score').innerHTML=`<h2>Votre note : ${s}/30</h2><p>${s>=24?'Très bon niveau, continuez.':'Relisez les chapitres liés à vos erreurs puis recommencez.'}</p>`;$('#score').scrollIntoView()}
newExam();card();chapter(0);progress();go('accueil');
</script></body></html>
