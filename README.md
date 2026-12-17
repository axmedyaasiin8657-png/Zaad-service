# Zaad-service
Zaad-sevice web app

<!DOCTYPE html>
<html lang="so">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ZAAD Services</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;font-family:Arial,sans-serif;
 background:#f1f5f3;color:#18352b
}
header{
 background:#008b55;color:white;padding:24px 18px;
 border-radius:0 0 25px 25px
}
.logo{font-size:30px;font-weight:bold;letter-spacing:2px}
header p{margin-bottom:0}
nav{
 display:flex;gap:10px;padding:14px;
 overflow-x:auto;background:white
}
nav button{
 border:0;background:#e4f4eb;padding:11px 16px;
 border-radius:20px;color:#087c4b;font-weight:bold;
 white-space:nowrap
}
main{padding:16px;max-width:700px;margin:auto}
.welcome{
 background:#008b55;color:white;padding:22px;
 border-radius:18px;margin-bottom:18px
}
h2{font-size:21px}
.grid{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:12px
}
.card{
 background:white;padding:18px 12px;
 border-radius:15px;box-shadow:0 2px 8px #00000010;
 cursor:pointer;border:1px solid #e1eee6
}
.card span{font-size:28px}
.card h3{font-size:15px;margin:10px 0 5px}
.card p{font-size:12px;color:#64756d}
.section{
 background:white;padding:17px;border-radius:15px;
 margin-top:18px
}
.service{
 padding:12px 0;border-bottom:1px solid #e5eee9
}
.service:last-child{border:0}
.code{
 background:#e8f5ed;padding:10px;
 border-radius:8px;color:#007746;
 font-weight:bold;display:inline-block;
 margin-top:5px;overflow-wrap:anywhere
}
button.action{
 background:#008b55;color:white;border:0;
 padding:11px 16px;border-radius:9px;
 cursor:pointer
}
#details{display:none}
footer{
 text-align:center;padding:25px;color:#65756c;
 font-size:13px
}
a{color:#008b55}
</style>
</head>
<body>

<header>
 <div class="logo">ZAAD</div>
 <h2>ZAAD SERVICES</h2>
 <p>Ku soo dhawoow adeegyada ZAAD</p>
</header>

<nav>
 <button onclick="home()">Home</button>
 <button onclick="showServices()">Services</button>
 <button onclick="showHelp()">Help</button>
</nav>

<main>
<div id="home">
 <div class="welcome">
  <h2>Hal meel, adeegyo badan!</h2>
  <p>Baro adeegyada ZAAD iyo sida loo isticmaalo.</p>
  <button class="action" onclick="showServices()">
   Eeg adeegyada
  </button>
 </div>

 <h2>Adeegyada muhiimka ah</h2>
 <div class="grid">
  <div class="card" onclick="detail('Lacag diris','Dirista lacagta akoon shakhsi ama ganacsi. Ka hubi koodhka rasmiga ah Telesom.')">
   <span>💸</span><h3>Lacag Diris</h3>
   <p>Send Money</p>
  </div>
  <div class="card" onclick="detail('Lacag qaadasho','Waxaad lacagta ka heli kartaa akoonkaaga ZAAD.')">
   <span>💰</span><h3>Lacag Qaadasho</h3>
   <p>Receive Money</p>
  </div>
  <div class="card" onclick="detail('Biilasha','Macluumaadka bixinta biilasha kala duwan.')">
   <span>🧾</span><h3>Biilasha</h3>
   <p>Bill Payments</p>
  </div>
  <div class="card" onclick="detail('Ku shubasho','Macluumaadka airtime iyo data bundles.')">
   <span>📱</span><h3>Ku Shubasho</h3>
   <p>Airtime & Data</p>
  </div>
  <div class="card" onclick="detail('Ganacsatada','ZAAD Merchant iyo adeegyada ganacsiga.')">
   <span>🏪</span><h3>Ganacsatada</h3>
   <p>Merchant Services</p>
  </div>
  <div class="card" onclick="detail('KAAFI Banking','Adeegyada bangiga ee KAAFI.')">
   <span>🏦</span><h3>KAAFI Banking</h3>
   <p>Mobile Banking</p>
  </div>
 </div>
</div>

<div id="services" style="display:none">
 <h2>ZAAD Short Codes</h2>
 <div class="section">
  <div class="service">
   <b>U dir Shilin akoon shakhsi</b><br>
   <span class="code">*220*Number*Amount#</span>
  </div>
  <div class="service">
   <b>U dir Dollar akoon shakhsi</b><br>
   <span class="code">*880*Number*Amount#</span>
  </div>
  <div class="service">
   <b>Ku shub Airtime (Shilin)</b><br>
   <span class="code">*221*Number*Amount#</span>
  </div>
  <div class="service">
   <b>Data Bundles (Shilin)</b><br>
   <span class="code">*225#</span>
  </div>
  <div class="service">
   <b>Data Bundles (Dollar)</b><br>
   <span class="code">*885#</span>
  </div>
  <div class="service">
   <b>ZAAD Main Menu</b><br>
   <span class="code">*888#</span>
  </div>
 </div>
 <p>Fadlan ka hubi koodhadhka iyo shuruudaha Telesom ka hor macaamil kasta.</p>
</div>

<div id="details" class="section">
 <h2 id="detailTitle"></h2>
 <p id="detailText"></p>
 <button class="action" onclick="home()">Dib ugu noqo</button>
</div>

<div id="help" style="display:none">
 <div class="section">
  <h2>Caawimada ZAAD</h2>
  <p>Waxaad macluumaadka rasmiga ah ka heli kartaa Telesom.</p>
  <a href="https://www.telesom.net/personal/zaad" target="_blank">
   Website-ka rasmiga ah ee ZAAD
  </a>
 </div>
</div>

</main>

<footer>
 <b>ZAAD SERVICES</b>
 <p>Informational Web App</p>
 <p>Ma aha website rasmi ah oo Telesom leedahay.</p>
</footer>

<script>
function hideAll(){
 ['home','services','details','help'].forEach(id=>{
  document.getElementById(id).style.display='none';
 });
}
function home(){
 hideAll();
 document.getElementById('home').style.display='block';
}
function showServices(){
 hideAll();
 document.getElementById('services').style.display='block';
}
function showHelp(){
 hideAll();
 document.getElementById('help').style.display='block';
}
function detail(title,text){
 hideAll();
 document.getElementById('details').style.display='block';
 document.getElementById('detailTitle').textContent=title;
 document.getElementById('detailText').textContent=text;
}
</script>
</body>
</html>
