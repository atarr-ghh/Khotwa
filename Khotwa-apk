<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#12372e">
<title>خطوة</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Alexandria:wght@400;500;600;700&family=Noto+Naskh+Arabic:wght@500;600;700&display=swap" rel="stylesheet">
<style>
:root{--g:#12372e;--g2:#205543;--cream:#f5f0e5;--paper:#fffdf8;--gold:#c8a76b;--ink:#18382e;--muted:#7e8980;--line:#e9e2d4;--soft:#edf3ec;--shadow:0 16px 48px #17332812}
*{box-sizing:border-box}body{margin:0;background:var(--cream);color:var(--ink);font-family:Alexandria,sans-serif}
button,input,select{font:inherit}button{cursor:pointer}.app{max-width:1120px;margin:auto;padding:18px}
header{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:8px 2px 20px}
.brand{display:flex;align-items:center;gap:12px}.mark{width:49px;height:49px;border-radius:17px;background:var(--g);color:var(--gold);display:grid;place-items:center;font:700 29px "Noto Naskh Arabic";box-shadow:0 7px 20px #12372e22}
.brand h1{font:700 28px "Noto Naskh Arabic";margin:0;line-height:1}.brand small{font-size:11px;color:var(--muted)}
.tools{display:flex;gap:8px}.control,.btn{border:1px solid var(--line);background:var(--paper);color:var(--ink);border-radius:13px;padding:10px 13px}
.hero{position:relative;overflow:hidden;background:linear-gradient(125deg,var(--g),var(--g2));border-radius:28px;padding:27px;color:#fffdf7;box-shadow:var(--shadow)}
.hero:after{content:"۞";position:absolute;left:18px;top:-58px;font-size:220px;color:#ffffff0a;pointer-events:none}
.hero h2{font:600 29px "Noto Naskh Arabic";margin:0}.hero p{margin:3px 0 0;color:#d5e1d8;font-size:13px}
.herobottom{display:flex;justify-content:space-between;align-items:end;gap:14px;flex-wrap:wrap;margin-top:20px}
.date{color:#e3d8bb;font-size:12px;line-height:1.9}.summary{background:#ffffff12;border:1px solid #ffffff20;border-radius:16px;padding:12px 16px;min-width:170px}
.summary small{color:#d7e0d8}.summary b{display:block;font-size:20px;margin-top:4px}
nav{display:flex;gap:8px;overflow:auto;padding:17px 0 13px;scrollbar-width:none}
nav button{white-space:nowrap;border:1px solid var(--line);background:transparent;color:var(--ink);border-radius:13px;padding:10px 14px}
nav button.active{background:var(--g);border-color:var(--g);color:white}
.page{display:none}.page.active{display:block}.grid{display:grid;grid-template-columns:1.2fr .8fr;gap:16px}
.card{background:var(--paper);border:1px solid #eee7d9;border-radius:23px;padding:20px;box-shadow:var(--shadow);margin-bottom:16px}
.card h3{font:600 21px "Noto Naskh Arabic";margin:0 0 14px}
.prayers{display:grid;grid-template-columns:repeat(5,1fr);gap:8px}
.prayer{background:white;border:1px solid var(--line);border-radius:16px;padding:12px 7px;text-align:center}
.prayer.done{background:var(--soft);border-color:#c4d6c4}.prayer b{display:block;font-size:12px}
.prayer time{display:block;color:var(--muted);font-size:11px;margin:8px 0}
.prayer button{border:0;border-radius:10px;padding:7px 9px;background:var(--g);color:white;font-size:11px}
.prayer.done button{background:#dce9dc;color:var(--g)}
.goal{background:#f7f2e8;border-radius:17px;padding:15px}.goal p{font-size:12px;color:var(--muted);line-height:1.8}
.primary{border:0;border-radius:12px;background:var(--g);color:white;padding:11px 15px}
.progress{height:8px;background:#e9e5da;border-radius:10px;overflow:hidden;margin:13px 0}
.progress span{display:block;height:100%;width:0;background:var(--gold);transition:.2s}
.stack{display:grid;gap:7px}.row{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:12px 0;border-bottom:1px solid var(--line)}
.row:last-child{border:0}.muted{font-size:12px;color:var(--muted)}
.form{display:flex;gap:8px;flex-wrap:wrap}.form input{flex:1;min-width:170px}
input,select{border:1px solid var(--line);background:white;color:var(--ink);border-radius:12px;padding:11px}
.stickers{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}.sticker{background:#f7f2e8;border-radius:16px;padding:18px;text-align:center;font-size:30px}
.sticker small{display:block;font-size:11px;color:var(--muted);margin-top:6px}
.dhikr{font:500 19px/2.1 "Noto Naskh Arabic";white-space:pre-line}
footer{text-align:center;color:var(--muted);font-size:11px;padding:8px}
@media(max-width:760px){.app{padding:12px}.grid{grid-template-columns:1fr}.hero{padding:22px}.hero h2{font-size:25px}.prayers{grid-template-columns:repeat(2,1fr)}.prayer:last-child{grid-column:1/-1}.tools select{max-width:145px}.card{padding:17px}}
</style>
</head>
<body>
<div class="app">
<header>
  <div class="brand"><div class="mark">خ</div><div><h1>خطوة</h1><small>عبادتك، يومًا بيوم</small></div></div>
  <div class="tools">
    <select class="control" id="city" aria-label="المدينة"></select>
    <button class="btn" id="locate" title="استخدم موقعي">⌖</button>
  </div>
</header>

<section class="hero">
  <h2 id="greet">أهلًا بيوم جديد</h2><p>كل خطوة خير، حتى لو كانت صغيرة.</p>
  <div class="herobottom"><div class="date"><div id="greg"></div><div id="hijri"></div></div>
    <div class="summary"><small>صلوات اليوم المكتملة</small><b id="count">٠ من ٥</b></div>
  </div>
</section>

<nav id="nav">
  <button class="active" data-page="today">اليوم</button><button data-page="journey">رحلتي</button>
  <button data-page="collection">مجموعتي</button><button data-page="goals">أهدافي</button>
  <button data-page="adhkar">الأذكار</button><button data-page="settings">الإعدادات</button>
</nav>

<main>
<section class="page active" id="today">
  <div class="grid">
    <article class="card"><h3>صلوات اليوم</h3><div class="prayers" id="prayers"></div></article>
    <article class="card"><h3>هدفك اليومي</h3><div class="goal">
      <b id="goalName">قراءة القرآن</b><p>عادة بسيطة تثبت عليها يومًا بعد يوم.</p>
      <button class="primary" id="goalDone">أنجزت الهدف</button>
    </div><div class="progress"><span id="bar"></span></div><div class="muted" id="rewardMsg"></div></article>
  </div>
  <article class="card"><h3>النوافل</h3><div id="nafl" class="stack"></div><p class="muted">الأوقات المذكورة تقريبية. تجنب أوقات النهي عن الصلاة.</p></article>
</section>
<section class="page" id="journey"><article class="card"><h3>رحلتي</h3><div id="history" class="stack"></div></article></section>
<section class="page" id="collection"><article class="card"><h3>مجموعتي</h3><div id="collection" class="stickers"></div></article></section>
<section class="page" id="goals"><article class="card"><h3>تعديل الهدف اليومي</h3><div class="form"><input id="goalInput" maxlength="70" placeholder="مثال: قراءة صفحة من القرآن"><button class="primary" id="saveGoal">حفظ الهدف</button></div></article></section>
<section class="page" id="adhkar"><article class="card"><h3>الأذكار</h3>
  <select id="dhikrType"><option value="morning">أذكار الصباح</option><option value="evening">أذكار المساء</option><option value="after">أذكار بعد الصلاة</option></select>
  <div class="dhikr" id="dhikrText"></div></article></section>
<section class="page" id="settings"><article class="card"><h3>الإعدادات</h3>
  <div class="stack"><button class="primary" id="notify">تفعيل التنبيهات</button><button class="btn" id="reset">إعادة ضبط التطبيق ومسح بياناته</button></div>
  <p class="muted">بيانات التتبع محفوظة محليًا على هذا الجهاز. التنبيهات تحتاج بقاء الصفحة مفتوحة، وقد تختلف حسب المتصفح.</p>
</article></section>
</main>
<footer>خطوة</footer>
</div>

<script>
"use strict";
const CITIES=["طرابلس","بنغازي","مصراتة","الزاوية","سبها","طبرق","درنة","البيضاء","زليتن","الخمس","غريان","سرت","اجدابيا","الكفرة","غدامس","يفرن","نالوت","ترهونة","بني وليد","زوارة","صبراتة","صرمان","مسلاتة","تاجوراء","جنزور","قصر بن غشير","المرج","شحات","أمساعد","البريقة","جالو","أوجلة","مرادة","هون","ودان","سوكنة","غات","أوباري","مرزق","تراغن","القطرون","الجفرة","تازربو","رقدالين","العجيلات","الجميل","الماية","العزيزية","الرجبان","ككلة","مزدة","القبة","الأبيار","سلوق","توكرة","قمينس","شحات","مسوس","البردية","الجغبوب","زمزم","تاورغاء","العربان","الرياينة","كاباو","وازن","تيجي","الحرابة","جادو","الرحيبات","نالوت","براك","الشويرف","القرضة","أدري","أم الأرانب","تهالة","العوينات","غات","السرير","رأس لانوف","النوفلية","بن جواد","قصر الأخيار"];
const PRAYERS=[["Fajr","الفجر"],["Dhuhr","الظهر"],["Asr","العصر"],["Maghrib","المغرب"],["Isha","العشاء"]];
const STICKERS=["🌙","🌿","✨","🤍","🌟","🕌","🌸","💫","🍃","⭐"];
const todayKey=new Date().toLocaleDateString("en-CA");
let data={};try{data=JSON.parse(localStorage.getItem("khotwaData")||"{}")}catch{}
function save(){localStorage.setItem("khotwaData",JSON.stringify(data))}
if(data.day!==todayKey){data.day=todayKey;data.prayers={};data.goalDone=false;data.rewardDay="";data.naflDone={};save()}
const citySel=document.querySelector("#city");
CITIES.forEach(c=>citySel.add(new Option(c,c)));
citySel.add(new Option("اكتب مدينة أخرى…","__custom"));
if(data.city&&CITIES.includes(data.city))citySel.value=data.city;
function selectCity(){
  if(citySel.value==="__custom"){let c=prompt("اكتب اسم المدينة الليبية:");if(c){data.city=c.trim();save();loadCity(data.city)}else citySel.value=data.city||"طرابلس"}
  else{data.city=citySel.value;save();loadCity(data.city)}
}
citySel.onchange=selectCity;
document.querySelector("#greg").textContent=new Intl.DateTimeFormat("ar-LY",{weekday:"long",day:"numeric",month:"long",year:"numeric"}).format(new Date());
document.querySelector("#goalName").textContent=data.goal||"قراءة القرآن";
document.querySelector("#goalInput").value=data.goal||"قراءة القرآن";
document.querySelector("#greet").textContent="أهلًا بيوم جديد";
let currentTimes={};
function renderPrayers(){
  const root=document.querySelector("#prayers");root.innerHTML="";
  PRAYERS.forEach(([key,label])=>{let done=!!data.prayers?.[key],time=currentTimes[key]||"—";
    root.insertAdjacentHTML("beforeend",`<div class="prayer ${done?"done":""}"><b>${label}</b><time>${time}</time><button data-prayer="${key}">${done?"تمت ✓":"صليت"}</button></div>`)});
  root.onclick=e=>{let k=e.target.dataset.prayer;if(!k)return;data.prayers=data.prayers||{};data.prayers[k]=!data.prayers[k];save();renderPrayers();update()};
}
async function loadCity(city){
 try{
  const u="https://api.aladhan.com/v1/timingsByCity?city="+encodeURIComponent(city)+"&country=Libya&method=3";
  const r=await fetch(u);const j=await r.json();if(j.code!==200)throw Error();
  currentTimes=j.data.timings;document.querySelector("#hijri").textContent=`${j.data.date.hijri.day} ${j.data.date.hijri.month.ar} ${j.data.date.hijri.year} هـ`;
  renderPrayers()
 }catch{currentTimes={};document.querySelector("#hijri").textContent="تعذر جلب التاريخ الهجري";renderPrayers()}
}
document.querySelector("#locate").onclick=()=>{
 if(!navigator.geolocation){alert("تحديد الموقع غير متاح في هذا المتصفح.");return}
 navigator.geolocation.getCurrentPosition(async p=>{
  try{let u=`https://api.aladhan.com/v1/timings?latitude=${p.coords.latitude}&longitude=${p.coords.longitude}&method=3`;
   let j=await(await fetch(u)).json();currentTimes=j.data.timings;
   document.querySelector("#hijri").textContent=`${j.data.date.hijri.day} ${j.data.date.hijri.month.ar} ${j.data.date.hijri.year} هـ`;renderPrayers()
  }catch{alert("تعذر تحميل المواقيت. اختار مدينتك من القائمة.")}
 },()=>alert("اسمح باستخدام الموقع أو اختار مدينتك يدويًا."))
};
document.querySelector("#nav").onclick=e=>{
 const b=e.target.closest("button[data-page]");if(!b)return;
 document.querySelectorAll("nav button,.page").forEach(x=>x.classList.remove("active"));
 b.classList.add("active");document.querySelector("#"+b.dataset.page).classList.add("active");
 renderHistory();renderCollection()
};
const naflItems=[["السنن الرواتب","قبل/بعد بعض الصلوات المفروضة"],["صلاة الضحى","بعد الشروق وارتفاع الشمس إلى قبل الظهر"],["الوتر","بعد العشاء إلى طلوع الفجر"],["قيام الليل","بعد العشاء، وأفضله آخر الليل"]];
document.querySelector("#nafl").innerHTML=naflItems.map((x,i)=>`<label class="row"><span>${x[0]}<br><small class="muted">${x[1]}</small></span><input type="checkbox" data-nafl="${i}"></label>`).join("");
document.querySelector("#nafl").onchange=e=>{let i=e.target.dataset.nafl;if(i===undefined)return;data.naflDone=data.naflDone||{};data.naflDone[i]=e.target.checked;save()};
document.querySelectorAll("[data-nafl]").forEach(x=>x.checked=!!data.naflDone?.[x.dataset.nafl]);
document.querySelector("#saveGoal").onclick=()=>{let v=document.querySelector("#goalInput").value.trim();if(!v)return;data.goal=v;save();document.querySelector("#goalName").textContent=v};
document.querySelector("#goalDone").onclick=()=>{data.goalDone=!data.goalDone;save();update()};
function update(){
 const n=Object.values(data.prayers||{}).filter(Boolean).length;
 document.querySelector("#count").textContent=`${n} من ٥`;
 document.querySelector("#goalDone").textContent=data.goalDone?"أنجزت الهدف ✓":"أنجزت الهدف";
 document.querySelector("#bar").style.width=((n+(data.goalDone?1:0))/6*100)+"%";
 if(n===5&&data.goalDone&&data.rewardDay!==todayKey){
  data.rewardDay=todayKey;data.stickers=data.stickers||[];
  for(let i=0;i<3;i++)data.stickers.push(STICKERS[Math.floor(Math.random()*STICKERS.length)]);
  data.history=data.history||[];data.history.push({date:todayKey,complete:true});save();
  alert("ما شاء الله! أكملت يومك وربحت ٣ ملصقات 🎉")
 }
 document.querySelector("#rewardMsg").textContent=n===5&&data.goalDone?"أحسنت! ملصقاتك في مجموعتك.":"أكمل الصلوات والهدف لتحصل على ٣ ملصقات.";
 renderHistory();renderCollection()
}
function renderHistory(){let h=document.querySelector("#history");if(!h)return;let a=(data.history||[]).slice().reverse();h.innerHTML=a.length?a.map(x=>`<div class="row"><span>${x.date}</span><b>يوم مكتمل ✓</b></div>`).join(""):'<div class="muted">تبدأ رحلتك من أول إنجاز تسجله.</div>'}
function renderCollection(){let c=document.querySelector("#collection");if(!c)return;c.innerHTML=(data.stickers||[]).map((s,i)=>`<div class="sticker">${s}<small>ملصق ${i+1}</small></div>`).join("")||'<div class="muted">ملصقاتك تظهر هنا عند إكمال يومك.</div>'}
const adhkar={
 morning:[
 "أَصْبَحْنا وأَصْبَحَ المُلكُ لله، والحمدُ لله، لا إلهَ إلا الله وحده لا شريك له، له الملك وله الحمد وهو على كل شيء قدير. ربِّ أسألك خير ما في هذا اليوم وخير ما بعده، وأعوذ بك من شر ما في هذا اليوم وشر ما بعده.",
 "اللهم بك أصبحنا، وبك أمسينا، وبك نحيا، وبك نموت، وإليك النشور.",
 "اللهم أنت ربي لا إله إلا أنت، خلقتني وأنا عبدك، وأنا على عهدك ووعدك ما استطعت، أعوذ بك من شر ما صنعت، أبوء لك بنعمتك عليَّ، وأبوء بذنبي فاغفر لي، فإنه لا يغفر الذنوب إلا أنت.",
 "رضيت بالله ربًا، وبالإسلام دينًا، وبمحمد ﷺ نبيًا.",
 "اللهم إني أصبحت أُشهدك، وأُشهد حملة عرشك، وملائكتك وجميع خلقك، أنك أنت الله لا إله إلا أنت وحدك لا شريك لك، وأن محمدًا عبدك ورسولك.",
 "حسبي الله لا إله إلا هو عليه توكلت وهو رب العرش العظيم.",
 "بسم الله الذي لا يضر مع اسمه شيء في الأرض ولا في السماء وهو السميع العليم.",
 "سبحان الله وبحمده."
 ],
 evening:[
 "أَمْسَيْنا وأَمْسَى المُلكُ لله، والحمدُ لله، لا إلهَ إلا الله وحده لا شريك له، له الملك وله الحمد وهو على كل شيء قدير. ربِّ أسألك خير ما في هذه الليلة وخير ما بعدها، وأعوذ بك من شر ما في هذه الليلة وشر ما بعدها.",
 "اللهم بك أمسينا، وبك أصبحنا، وبك نحيا، وبك نموت، وإليك المصير.",
 "اللهم أنت ربي لا إله إلا أنت، خلقتني وأنا عبدك، وأنا على عهدك ووعدك ما استطعت، أعوذ بك من شر ما صنعت، أبوء لك بنعمتك عليَّ، وأبوء بذنبي فاغفر لي، فإنه لا يغفر الذنوب إلا أنت.",
 "رضيت بالله ربًا، وبالإسلام دينًا، وبمحمد ﷺ نبيًا.",
 "حسبي الله لا إله إلا هو عليه توكلت وهو رب العرش العظيم.",
 "بسم الله الذي لا يضر مع اسمه شيء في الأرض ولا في السماء وهو السميع العليم.",
 "أعوذ بكلمات الله التامات من شر ما خلق.",
 "سبحان الله وبحمده."
 ],
 after:[
 "أستغفر الله (ثلاثًا).",
 "اللهم أنت السلام ومنك السلام، تباركت يا ذا الجلال والإكرام.",
 "لا إله إلا الله وحده لا شريك له، له الملك وله الحمد وهو على كل شيء قدير. اللهم لا مانع لما أعطيت ولا معطي لما منعت، ولا ينفع ذا الجد منك الجد.",
 "سبحان الله (٣٣ مرة)، الحمد لله (٣٣ مرة)، الله أكبر (٣٣ مرة)، ثم: لا إله إلا الله وحده لا شريك له، له الملك وله الحمد وهو على كل شيء قدير.",
 "اللهم أعني على ذكرك وشكرك وحسن عبادتك."
 ]};
function showDhikr(){let type=document.querySelector("#dhikrType").value;document.querySelector("#dhikrText").innerHTML=adhkar[type].map((t,i)=>`<p>${i+1}. ${t}</p>`).join("")}
document.querySelector("#dhikrType").onchange=showDhikr;showDhikr();
document.querySelector("#notify").onclick=async()=>{
 if(!("Notification"in window)){alert("التنبيهات غير مدعومة في هذا المتصفح.");return}
 let p=await Notification.requestPermission();alert(p==="granted"?"تم السماح بالتنبيهات. اترك الصفحة مفتوحة حتى تعمل.":"لم يتم السماح بالتنبيهات.")
};
let lastActivity=Date.now();["click","keydown","touchstart"].forEach(ev=>addEventListener(ev,()=>lastActivity=Date.now(),{passive:true}));
setInterval(()=>{if(Notification.permission==="granted"&&Date.now()-lastActivity>3600000){new Notification("خطوة",{body:"خذ لحظة للذكر أو لمراجعة صلاتك."});lastActivity=Date.now()}},60000);
document.querySelector("#reset").onclick=()=>{if(confirm("هل تريد مسح كل بيانات خطوة من هذا الجهاز؟")){localStorage.removeItem("khotwaData");location.reload()}};
renderPrayers();renderHistory();renderCollection();update();
loadCity(data.city||"طرابلس");
</script>
</body>
</html>
