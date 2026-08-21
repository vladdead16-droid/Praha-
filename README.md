koindex.html <!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<meta name="theme-color" content="#07111f">
<title>Slovní Cheat</title>

<style>
*{box-sizing:border-box}

body{
margin:0;
min-height:100vh;
background:#07111f;
color:#fff;
font-family:Arial,sans-serif
}

.app{
max-width:650px;
margin:auto;
padding:25px 18px 40px
}

header{text-align:center;margin-bottom:25px}

.logo{font-size:50px}

h1{
margin:5px 0;
font-size:32px
}

.subtitle{
color:#9ca9bd;
margin:0
}

.card{
background:#111c2e;
border:1px solid #263752;
border-radius:22px;
padding:20px;
margin-bottom:18px
}

label{
display:block;
color:#9ca9bd;
margin-bottom:10px
}

#letter{
width:100%;
height:90px;
border:2px solid #263752;
border-radius:18px;
background:#18263b;
color:#fff;
font-size:55px;
font-weight:bold;
text-align:center;
outline:none
}

#letter:focus{
border-color:#4d7cff
}

button{
width:100%;
min-height:50px;
margin-top:12px;
border:0;
border-radius:14px;
background:#4d7cff;
color:#fff;
font-size:17px;
font-weight:bold
}

button:active{
transform:scale(.98)
}

.secondary{
background:#263752
}

select{
width:100%;
height:48px;
margin-top:12px;
border:1px solid #263752;
border-radius:12px;
background:#18263b;
color:#fff;
padding:0 10px
}

.status{
text-align:center;
color:#9ca9bd;
margin:15px 0
}

.results{
display:grid;
grid-template-columns:1fr 1fr;
gap:10px
}

.word{
display:flex;
align-items:center;
justify-content:space-between;
gap:5px;
background:#111c2e;
border:1px solid #263752;
border-radius:13px;
padding:8px 8px 8px 14px
}

.word span{
font-weight:bold;
overflow:hidden;
text-overflow:ellipsis
}

.copy{
width:42px;
min-height:40px;
margin:0;
padding:0;
background:#263752
}

.empty{
grid-column:1/-1;
background:#111c2e;
border-radius:15px;
padding:25px;
text-align:center;
color:#9ca9bd
}

.secret{
text-align:center;
background:#111c2e;
border:2px solid #4d7cff;
border-radius:20px;
padding:25px
}

.secret-word{
font-size:42px;
font-weight:bold;
margin:15px 0
}

@media(max-width:420px){
.results{
grid-template-columns:1fr
}
}
</style>
</head>

<body>

<div class="app">

<header>
<div class="logo">⚽</div>
<h1>Slovní Cheat</h1>
<p class="subtitle">Pomocník pro slovní fotbálek</p>
</header>

<div class="card">

<label for="letter">
Zadej písmeno
</label>

<input
id="letter"
maxlength="1"
autocomplete="off"
placeholder="A"
>

<select id="length">
<option value="all">Všechny délky</option>
<option value="3">3 písmena</option>
<option value="4">4 písmena</option>
<option value="5">5 písmen</option>
<option value="6">6 písmen</option>
<option value="7">7 písmen</option>
<option value="8">8+ písmen</option>
</select>

<button onclick="findWords()">
🔎 Najít slova
</button>

<button class="secondary" onclick="secretWord()">
🎯 Nejlepší slovo
</button>

</div>

<div id="status" class="status">
Zadej písmeno.
</div>

<div id="results" class="results">
<div class="empty">
Zatím žádná slova.
</div>
</div>

</div>

<script>

const words = [

"auto","autobus","autor","avokádo","anděl","akce","album","ananas",
"babička","barva","báseň","běh","běžec","bratr","brambora","budova","bota",
"cesta","citron","čas","čáp","čaroděj","čelo","čepice","člověk","čokoláda",
"dům","dítě","deka","déšť","dveře","dopis","dort","doktor","drak","dřevo",
"energie","evropa","email","erb",
"fialka","film","fotbal","fotka","fazole","fén","firma",
"hra","hrad","hruška","had","houba","hotel","hokej","hodiny","holub","hory",
"igelit","injekce","internet","informace","idea",
"jahoda","jablko","jezero","jídlo","jelen","jaro","jiskra","jazyk","jezdec",
"kočka","kolo","kniha","kost","koule","kráva","král","kůň","klíč","klobouk",
"karta","kámen","kytara","květina","krokodýl","koberec","kuchyně","kuře",
"letadlo","lev","les","lampa","loď","lano","lavice","list","léto","led",
"lednice","lžíce","louka","luk","lyže",
"malina","město","medvěd","meloun","moře","most","mrak","mrkev","myš",
"mouka","motýl","motor","mráz","mamut","mapa","míč","mince","mobil","mléko",
"nos","noviny","noc","noha","nůž","nádraží","nápoj","nebe","netopýr",
"oko","okno","orel","ovoce","opice","obchod","obraz","ocas","ostrov","oheň",
"papír","pes","pero","pizza","počítač","pole","prase","prsten","pomeranč",
"polévka","písek","pták","pavouk","panenka","park","pytel","pátek","příroda",
"ruka","ryba","robot","raketa","růže","řeka","řemen","řepa","řetěz",
"řidič","ředitel","řešení","říjen","řízek","řada","řád","rádio","rak","rám",
"rohlík","rodina",
"sada","sýr","slon","slunce","sova","strom","stůl","škola","šnek","srdce",
"sníh","sukně","siréna","sopka","sůl","sešit","sedadlo","smetana","slepice",
"skříň","svíčka","svět","sport","sprcha",
"telefon","tráva","traktor","tulipán","tužka","talíř","taška","televize",
"tiger","tma","tělo","třešeň","tramvaj","tričko","tunel",
"ucho","ulice","uniforma","učitel","udice","uragan","úkol","úsměv","úřad",
"voda","vlak","vlk","včela","vůz","vlaštovka","vlas","vesnice","veverka",
"vítr","víno","vajíčko","váza","větev","věž","večer",
"zahrada","zebra","zelenina","země","zima","zámek","západ","zápis","zvíře",
"zmrzlina","zrcadlo","zvon","záda","zub","zápas",
"žába","židle","žirafa","žlutá","žebřík","život","žák","žalud","žvýkačka",
"ďábel","ďárek",
"ťuhýk","ťuknutí",
"ňouma",
"chata","chalupa","chléb","chobot","chodník","chobotnice","chvíle","chlad",
"guma","gorila","golf","guláš","gól","garáž","generál","geografie",
"housle","harmonika","hasič","hvězda","hroch","hřebík",
"jogurt","jméno","jízda","jízdenka","jistota",
"krab","krabice","krk","krkavec","křeček","koza","kozel","komár","kompas",
"koláč","mlýn","mládě","mluvit","panda","papoušek","pánev","poušť",
"pramen","práce","pracovník","slovo","slovník","sladkost","sněhulák",
"sněženka","tablet","teplota","tiskárna","tlačítko","trubka","učebnice",
"učebna","umění","umělec","věda","vědec","vězení","věc","věta","větrník",
"vtip","vítěz","vítězství","zvířátko","zvonek","zvuk","zkušenost","zelený",
"zlatý","zlato","žebřík","žert","žralok","žlutý"

];

function findWords(){

const letter =
document.getElementById("letter")
.value
.trim()
.toLocaleLowerCase("cs-CZ");

const length =
document.getElementById("length").value;

const results =
document.getElementById("results");

const status =
document.getElementById("status");

if(!letter){

status.textContent =
"Nejdřív zadej písmeno.";

return;
}

let found =
words.filter(word => {

if(!word.startsWith(letter))
return false;

if(length === "all")
return true;

if(length === "8")
return word.length >= 8;

return word.length === Number(length);

});

found.sort((a,b)=>b.length-a.length);

results.innerHTML = "";

if(!found.length){

results.innerHTML =
'<div class="empty">Žádné slovo jsem nenašel.</div>';

status.textContent =
"0 slov.";

return;
}

found.forEach(word=>{

const item =
document.createElement("div");

item.className="word";

const span =
document.createElement("span");

span.textContent=word;

const button =
document.createElement("button");

button.className="copy";
button.textContent="📋";

button.onclick=()=>{
copyWord(word);
};

item.appendChild(span);
item.appendChild(button);

results.appendChild(item);

});

status.textContent =
"Nalezeno " + found.length + " slov.";

}

function secretWord(){

const letter =
document.getElementById("letter")
.value
.trim()
.toLocaleLowerCase("cs-CZ");

if(!letter){

document.getElementById("status")
.textContent =
"Nejdřív zadej písmeno.";

return;
}

let found =
words.filter(word =>
word.startsWith(letter)
);

if(!found.length){

document.getElementById("results")
.innerHTML =
'<div class="empty">Na toto písmeno nemám slovo.</div>';

return;
}

found.sort((a,b)=>b.length-a.length);

const word=found[0];

document.getElementById("results")
.innerHTML=`

<div class="secret">

<div>🎯 NEJLEPŠÍ SLOVO</div>

<div class="secret-word">
${word}
</div>

<button onclick="copyWord('${word}')">
📋 Zkopírovat
</button>

</div>

`;

}

function copyWord(word){

if(navigator.clipboard){

navigator.clipboard.writeText(word);

}

document.getElementById("status")
.textContent =
"Zkopírováno: " + word;

}

document
.getElementById("letter")
.addEventListener("keydown",function(e){

if(e.key==="Enter"){
findWords();
}

});

document
.getElementById("letter")
.addEventListener("input",function(){

this.value =
this.value
.toLocaleLowerCase("cs-CZ")
.slice(0,1);

});

</script>

</body>
</html>