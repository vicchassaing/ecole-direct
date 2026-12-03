
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Écol Directe - Démo</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f3f5f8;color:#18365d}
header{height:65px;background:#07366e;color:white;display:flex;align-items:center;justify-content:space-between;padding:0 22px}
.logo{font-size:23px;font-weight:bold}
.logo span{color:#8fc5ff}
.user{background:white;color:#12396b;padding:10px 16px;border-radius:22px;font-weight:bold}
.layout{display:flex;min-height:calc(100vh - 65px)}
aside{width:112px;background:#103d73;color:white;display:flex;flex-direction:column;align-items:center;padding-top:12px}
.nav{width:100%;border:0;background:transparent;color:white;padding:13px 3px;cursor:pointer;font-size:12px}
.nav .ico{display:block;font-size:25px;margin-bottom:5px}
.nav:hover,.nav.active{background:white;color:#123e76}
main{flex:1;padding:25px;min-width:0}
h1{font-size:27px;font-weight:normal;margin-top:0}
h2{font-size:21px;font-weight:normal}
.columns{display:grid;grid-template-columns:1fr 1fr;gap:22px}
.panel{background:white;border-radius:8px;padding:20px;margin-bottom:20px;box-shadow:0 2px 8px #0000000c}
.news{border-left:4px solid #1c6bb5;padding:12px;margin:15px 0;background:#f7f9fc}
.date{font-size:12px;color:#77869a}
.lesson{padding:13px;margin:10px 0;border-radius:5px;background:#e6efff;border-left:5px solid #3979c4}
.lesson:nth-child(odd){background:#f0e8ff;border-color:#9670cf}
.grade{display:flex;justify-content:space-between;padding:14px;border-bottom:1px solid #e6eaf0}
.grade strong{color:#1761a5}
button{font-family:inherit}
.notice{font-size:12px;color:#63748b;text-align:center;padding:15px}
@media(max-width:700px){
 aside{width:75px}
 .nav{font-size:10px}
 .nav .ico{font-size:22px}
 main{padding:13px}
 .columns{grid-template-columns:1fr}
 .user{font-size:11px}
}
</style>
</head>
<body>
<header>
 <div class="logo">écol <span>directe</span></div>
 <div class="user">👤 Élève démo　⌄</div>
</header>
<div class="layout">
<aside>
 <button class="nav active" onclick="showPage('Accueil',this)"><span class="ico">⌂</span>Accueil</button>
 <button class="nav" onclick="showPage('Notes',this)"><span class="ico">▤</span>Notes</button>
 <button class="nav" onclick="showPage('Messages',this)"><span class="ico">✉</span>Messages</button>
 <button class="nav" onclick="showPage('Emploi du temps',this)"><span class="ico">▦</span>Emploi du temps</button>
 <button class="nav" onclick="showPage('Cahier de textes',this)"><span class="ico">▣</span>Cahier de textes</button>
 <button class="nav" onclick="showPage('Absences',this)"><span class="ico">✓</span>Absences</button>
 <button class="nav" onclick="showPage('Documents',this)"><span class="ico">▤</span>Documents</button>
</aside>
<main id="content">
 <h1>Quoi de neuf ?</h1>
 <div class="columns">
  <section class="panel">
   <h2>Informations</h2>
   <div class="news"><strong>Bienvenue sur votre espace élève</strong><p>Retrouvez ici vos informations scolaires.</p><span class="date">Aujourd'hui</span></div>
   <div class="news"><strong>Nouvelles évaluations</strong><p>Consultez régulièrement vos résultats et devoirs.</p><span class="date">Cette semaine</span></div>
   <div class="news"><strong>Rappel</strong><p>Pensez à vérifier votre cahier de textes.</p></div>
  </section>
  <section class="panel">
   <h2>Emploi du temps</h2>
   <p class="date">Aujourd'hui</p>
   <div class="lesson"><strong>08:00 - 09:00</strong><br>Mathématiques<br><small>Salle 12</small></div>
   <div class="lesson"><strong>09:00 - 10:00</strong><br>Français<br><small>Salle 08</small></div>
   <div class="lesson"><strong>10:00 - 11:00</strong><br>Histoire-Géographie<br><small>Salle 15</small></div>
   <div class="lesson"><strong>14:00 - 15:00</strong><br>Anglais<br><small>Salle 06</small></div>
  </section>
 </div>
 <div class="panel">
  <h2>Mon espace scolaire</h2>
  <p>Accédez rapidement à vos notes, messages, devoirs et documents.</p>
 </div>
 <p class="notice">Démo indépendante non officielle — données entièrement fictives.</p>
</main>
</div>
<script>
function showPage(page,button){
 document.querySelectorAll('.nav').forEach(n=>n.classList.remove('active'));
 button.classList.add('active');
 const content=document.getElementById('content');
 let html='';
 if(page==='Accueil'){
  location.reload();
  return;
 }
 if(page==='Notes'){
  html='<h1>Mes notes</h1><div class="panel"><h2>Résultats scolaires</h2>'+
  '<div class="grade">Mathématiques <strong>15/20</strong></div>'+
  '<div class="grade">Français <strong>14/20</strong></div>'+
  '<div class="grade">Histoire-Géographie <strong>16/20</strong></div>'+
  '<div class="grade">Anglais <strong>17/20</strong></div>'+
  '<div class="grade">Sciences <strong>13/20</strong></div></div>';
 }else if(page==='Messages'){
  html='<h1>Messagerie</h1><div class="panel"><h2>Mes messages</h2><div class="news"><strong>Bienvenue !</strong><p>Votre messagerie de démonstration est prête.</p></div><p>Aucun autre message.</p></div>';
 }else if(page==='Emploi du temps'){
  html='<h1>Mon emploi du temps</h1><div class="panel"><h2>Aujourd’hui</h2>'+
  '<div class="lesson">08:00 - 09:00 — Mathématiques</div>'+
  '<div class="lesson">09:00 - 10:00 — Français</div>'+
  '<div class="lesson">10:00 - 11:00 — Histoire-Géographie</div>'+
  '<div class="lesson">14:00 - 15:00 — Anglais</div></div>';
 }else if(page==='Cahier de textes'){
  html='<h1>Cahier de textes</h1><div class="panel"><h2>Travail à faire</h2><div class="news">Mathématiques — Exercices 1 à 5</div><div class="news">Français — Lire le chapitre 3</div><div class="news">Anglais — Apprendre le vocabulaire</div></div>';
 }else if(page==='Absences'){
  html='<h1>Absences et retards</h1><div class="panel"><h2>Mon suivi</h2><p>Aucune absence enregistrée dans cette démo.</p></div>';
 }else if(page==='Documents'){
  html='<h1>Mes documents</h1><div class="panel"><h2>Documents scolaires</h2><div class="news">📄 Bulletin scolaire — Démo</div><div class="news">📄 Informations de rentrée — Démo</div></div>';
 }
 content.innerHTML=html+'<p class="notice">Démo indépendante non officielle — données fictives.</p>';
}
</script>
</body>
</html>

