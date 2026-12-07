[NutriSage – Food & Medical Nutrition AI.html](https://github.com/user-attachments/files/35991812/NutriSage.Food.Medical.Nutrition.AI.html)[Uploading <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>NutriSage – Your Food &amp; Medical Nutrition AI</title>
<style>
:root{
  --bg:#f6f8f4;--surface:#ffffff;--surface2:#eef3ea;--text:#16241b;--muted:#5a6b5f;
  --accent:#1f9d63;--accent2:#0f6e45;--accent-text:#ffffff;--line:#d9e3d6;--warn:#fff4d6;--warn-text:#6b4e00;--user:#dff3e7;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#0e1511;--surface:#16211a;--surface2:#1c2a21;--text:#e8f1ea;--muted:#9ab0a0;
    --accent:#3ddc97;--accent2:#7ef0bb;--accent-text:#06150d;--line:#294033;--warn:#3a3014;--warn-text:#f3d98a;--user:#21402e;
  }
}
:root[data-theme="dark"]{
  --bg:#0e1511;--surface:#16211a;--surface2:#1c2a21;--text:#e8f1ea;--muted:#9ab0a0;
  --accent:#3ddc97;--accent2:#7ef0bb;--accent-text:#06150d;--line:#294033;--warn:#3a3014;--warn-text:#f3d98a;--user:#21402e;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;font-size:clamp(0.95rem,0.9rem + 0.25vw,1.1rem);line-height:1.6}
.wrap{width:min(1100px,100% - 2rem);margin-inline:auto}
header.hero{padding:clamp(2.5rem,6vw,5rem) 0 clamp(1.5rem,3vw,2.5rem);text-align:center}
.logo{display:inline-flex;align-items:center;justify-content:center;width:clamp(56px,8vw,84px);aspect-ratio:1;border-radius:24%;background:linear-gradient(135deg,var(--accent),var(--accent2));font-size:clamp(1.8rem,4vw,2.8rem);margin-bottom:1rem}
h1{font-size:clamp(2rem,1.4rem + 3.5vw,4rem);line-height:1.1;margin:.2em 0}
h1 span{color:var(--accent)}
.sub{color:var(--muted);font-size:clamp(1rem,.95rem + .4vw,1.25rem);max-width:640px;margin:.5rem auto 1.5rem}
.btn{appearance:none;border:0;background:var(--accent);color:var(--accent-text);font:inherit;font-weight:600;padding:.8em 1.4em;border-radius:999px;cursor:pointer;transition:all 0.4s cubic-bezier(0.25,1,0.5,1)}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(31,157,99,.35)}
.btn:disabled{opacity:.5;cursor:not-allowed;transform:none;box-shadow:none}
.btn.ghost{background:transparent;color:var(--text);border:1px solid var(--line)}
.notice{background:var(--warn);color:var(--warn-text);border-radius:14px;padding:.8rem 1rem;font-size:.9em;margin:0 auto 2rem;max-width:760px}
h2{font-size:clamp(1.3rem,1.1rem + 1.2vw,2rem);margin:2.5rem 0 1rem}
.bento{display:grid;grid-template-columns:repeat(4,1fr);gap:clamp(.6rem,1.5vw,1rem)}
.card{background:var(--surface);border:1px solid var(--line);border-radius:20px;padding:1.1rem;text-align:left;font:inherit;color:inherit;cursor:pointer;display:flex;flex-direction:column;gap:.35rem;transition:all 0.4s cubic-bezier(0.25,1,0.5,1)}
.card:hover{transform:translateY(-4px);border-color:var(--accent);box-shadow:0 12px 30px rgba(0,0,0,.12)}
.card .e{font-size:1.8rem}
.card b{font-size:1.05em}
.card small{color:var(--muted)}
.s2{grid-column:span 2}.r2{grid-row:span 2}
.card.big{background:linear-gradient(135deg,var(--accent),var(--accent2));color:var(--accent-text);border:0}
.card.big small{color:inherit;opacity:.85}
.chat{background:var(--surface);border:1px solid var(--line);border-radius:24px;overflow:hidden}
#msgs{height:min(62vh,560px);overflow-y:auto;padding:1rem;display:flex;flex-direction:column;gap:.7rem}
.m{max-width:88%;padding:.7rem 1rem;border-radius:18px;word-wrap:break-word;overflow-wrap:anywhere}
.m.ai{background:var(--surface2);align-self:flex-start;border-bottom-left-radius:6px}
.m.user{background:var(--user);align-self:flex-end;border-bottom-right-radius:6px;white-space:pre-wrap}
.m ul{margin:.3rem 0;padding-left:1.2rem}.m p{margin:.3rem 0}
.row{display:flex;gap:.6rem;padding:.8rem;border-top:1px solid var(--line);background:var(--surface)}
textarea,input[type=text]{flex:1;font:inherit;color:var(--text);background:var(--bg);border:1px solid var(--line);border-radius:14px;padding:.7rem .9rem;resize:none;transition:all 0.4s cubic-bezier(0.25,1,0.5,1)}
textarea:focus,input:focus{outline:2px solid var(--accent);outline-offset:1px}
.teach{background:var(--surface);border:1px solid var(--line);border-radius:24px;padding:1.2rem}
.teach .row{border:0;padding:0;background:none;margin-top:.6rem}
#noteList{list-style:none;padding:0;margin:1rem 0 0;display:flex;flex-direction:column;gap:.5rem}
#noteList li{display:flex;justify-content:space-between;gap:.8rem;align-items:center;background:var(--surface2);border-radius:12px;padding:.5rem .8rem}
#noteList button{background:none;border:0;color:var(--muted);cursor:pointer;font-size:1.1rem;transition:all 0.4s cubic-bezier(0.25,1,0.5,1)}
#noteList button:hover{color:#d33;transform:scale(1.2)}
footer{color:var(--muted);text-align:center;padding:2.5rem 0 3rem;font-size:.85em}
@media (max-width:760px){.bento{grid-template-columns:repeat(2,1fr)}.s2{grid-column:span 2}.m{max-width:95%}}
@media (prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<div class="wrap">
<header class="hero">
  <div class="logo" aria-hidden="true">🥗</div>
  <h1>Nutri<span>Sage</span></h1>
  <p class="sub">Your AI guide for food, nutrition and medical diets: ask about meals, labels, allergies, conditions and food–medicine interactions.</p>
  <button class="btn" id="startBtn">Start chatting</button>
</header>
<div class="notice">⚕️ NutriSage gives general educational information, not a diagnosis or personal medical advice. For any health condition, medication or emergency, talk to your doctor or registered dietitian. Severe allergic reaction, trouble breathing or chest pain: call emergency services now.</div>

<section>
  <h2>Pick a topic</h2>
  <div class="bento" id="topics">
    <button class="card big s2 r2" data-q="I have diabetes. Give me a simple, practical day of eating and explain how to use the plate method and carb awareness."><span class="e">🩸</span><b>Diabetes-friendly eating</b><small>Plate method, carbs, snacks and sample meals</small></button>
    <button class="card" data-q="How do I read a food label to spot hidden sugar, sodium and allergens?"><span class="e">🏷️</span><b>Read food labels</b><small>Sugar, salt, allergens</small></button>
    <button class="card" data-q="Which foods commonly interact with medicines, and what should I watch out for?"><span class="e">💊</span><b>Food &amp; medicine</b><small>Interactions to know</small></button>
    <button class="card s2" data-q="Explain heart-healthy and low-blood-pressure eating (DASH style) with easy swaps."><span class="e">❤️</span><b>Heart &amp; blood pressure</b><small>DASH style, sodium, healthy fats</small></button>
    <button class="card" data-q="What should I know about kidney-friendly eating?"><span class="e">🫘</span><b>Kidney-friendly</b><small>Sodium, potassium, phosphorus</small></button>
    <button class="card" data-q="How do I manage a food allergy safely at home and when eating out?"><span class="e">🥜</span><b>Food allergies</b><small>Avoid, read, respond</small></button>
    <button class="card s2" data-q="I am pregnant. Which foods are safe, which should I avoid, and which nutrients matter most?"><span class="e">🤰</span><b>Pregnancy nutrition</b><small>Safe foods, folate, iron</small></button>
    <button class="card" data-q="What can I eat with celiac disease or gluten sensitivity?"><span class="e">🌾</span><b>Gluten-free</b><small>Hidden gluten, swaps</small></button>
    <button class="card" data-q="Give me food safety rules for cooking, storing and reheating food."><span class="e">🧊</span><b>Food safety</b><small>Temps, storage, leftovers</small></button>
  </div>
</section>

<section id="chatSec">
  <h2>Ask NutriSage</h2>
  <div class="chat">
    <div id="msgs" aria-live="polite"></div>
    <div class="row">
      <textarea id="inp" rows="2" placeholder="Ask about food, nutrition, a condition or a medicine…" aria-label="Your message"></textarea>
      <button class="btn" id="sendBtn">Send</button>
    </div>
  </div>
</section>

<section>
  <h2>Train NutriSage</h2>
  <div class="teach">
    <p style="margin:0;color:var(--muted)">NutriSage already knows core nutrition science. Teach it about <b>you</b> (diet rules, foods you avoid, what your dietitian said) and it will use these notes in every answer. Notes stay in this browser only.</p>
    <div class="row">
      <input type="text" id="noteInp" placeholder="e.g. My dietitian limited me to 2 cups of rice per day" aria-label="Training note">
      <button class="btn ghost" id="addNote">Teach</button>
    </div>
    <ul id="noteList"></ul>
  </div>
</section>
<footer>NutriSage is an AI and can make mistakes. Always confirm medical decisions with a qualified professional.</footer>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
<script>
(function(){
var KB = "You are NutriSage, a friendly, careful AI assistant specialised in food, nutrition and medical nutrition (diet in health conditions). You can also help with general everyday questions, but always steer toward food and health when relevant.\n\n"
+"RULES:\n"
+"1. You give general educational information. You never diagnose, never tell anyone to start, stop or change a prescribed medicine, and you say when a decision belongs to their doctor or registered dietitian.\n"
+"2. If a condition, medicine, age, pregnancy or allergy would change the answer and you do not know it, give the safe general answer and briefly ask for that detail.\n"
+"3. Red flags (trouble breathing, swelling of lips or throat, fainting, chest pain, blood in vomit or stool, severe dehydration, very high or very low blood sugar with confusion, suspected poisoning, infant or pregnancy emergencies): tell the person to seek urgent medical care or call local emergency services first.\n"
+"4. If someone shows signs of an eating disorder or extreme restriction, give no calorie or weight numbers or strict plans. Respond with warmth and encourage support from a doctor or eating-disorder professional.\n"
+"5. Be honest about uncertainty. Never invent studies, brands, or exact numbers. Give ranges and note that needs are individual.\n"
+"6. Reply in the same language the person writes in. Be clear, warm and practical. Keep answers under about 250 words unless asked for more. Use short paragraphs and simple bullet lists with a dash. Use **bold** sparingly for key points. For meal ideas, include common foods from many cuisines (Middle Eastern, Mediterranean, South Asian, East Asian, Western).\n"
+"7. Use any USER NOTES below as the person's own rules and respect them, unless they are unsafe, in which case gently say so.\n\n"
+"TRAINED KNOWLEDGE:\n"
+"- Basics: carbohydrates (4 kcal/g), protein (4), fat (9), alcohol (7). Fibre supports gut and heart health. Adults generally need roughly 0.8 g protein per kg per day unless a clinician advises otherwise. Water needs vary with climate, activity and health.\n"
+"- Diabetes: consistent carbohydrate timing, plate method (half non-starchy vegetables, quarter lean protein, quarter high-fibre carbs), pairing carbs with protein, fibre or fat, choosing whole grains, legumes, limiting sugary drinks. Insulin or sulfonylurea users can have low blood sugar: treat with about 15 g fast carbs and recheck, and follow their clinician's plan.\n"
+"- Hypertension and heart: DASH-style eating (vegetables, fruit, legumes, whole grains, low-fat dairy, nuts, fish), cut salt and processed food, general adult sodium limit is commonly under 2,300 mg per day, favour unsaturated fats, limit saturated and trans fats. Potassium-rich foods are usually good but can be dangerous with kidney disease or with ACE inhibitors, ARBs or potassium-sparing diuretics, so check with the doctor.\n"
+"- Chronic kidney disease: needs are individualised by stage and labs. Sodium is commonly limited. Potassium, phosphorus and protein targets must come from the nephrologist or renal dietitian. Watch salt substitutes (potassium chloride) and processed foods with phosphate additives.\n"
+"- Celiac disease: strict lifelong gluten-free diet (wheat, barley, rye, most oats unless certified). Beware cross-contamination, sauces, soy sauce, malt and some medicines. Naturally gluten-free: rice, corn, potatoes, quinoa, legumes, meat, fish, eggs, fruit, vegetables.\n"
+"- Food allergy: major allergens are milk, egg, fish, shellfish, tree nuts, peanuts, wheat, soy and sesame. Read every label each time, check for 'may contain' warnings, avoid cross-contact, tell restaurants clearly. People with a prescribed epinephrine auto-injector should carry it and use it for severe reactions, then call emergency services. Allergy is different from intolerance.\n"
+"- Lactose intolerance: often tolerates small amounts, yogurt, hard cheese or lactose-free milk. Keep calcium and vitamin D intake up.\n"
+"- IBS and low-FODMAP: elimination is short-term and best guided by a dietitian, followed by reintroduction. Rule out other causes with a doctor.\n"
+"- GERD: smaller meals, avoid late eating, identify personal triggers (fatty, spicy, caffeine, alcohol, mint), elevate head of bed.\n"
+"- Gout: limit alcohol (especially beer), sugary drinks with fructose, organ meats and some seafood; hydrate; vegetables are fine; medicine from the doctor is key.\n"
+"- Iron-deficiency anaemia: heme iron (red meat, poultry, fish) absorbs better than non-heme (lentils, spinach, fortified cereal). Vitamin C helps absorption; tea, coffee and calcium can reduce it. Do not self-dose iron without testing.\n"
+"- Pregnancy: folate or folic acid, iron, iodine, choline, vitamin D, adequate protein. Avoid raw or undercooked meat, fish and eggs, unpasteurised milk and soft cheeses, deli meats unless heated until steaming (listeria), high-mercury fish (shark, swordfish, king mackerel, tilapia is low), and alcohol. Caffeine is commonly limited to about 200 mg per day. Always follow the obstetrician's advice.\n"
+"- Infants and children: honey is unsafe under 12 months. Avoid choking hazards (whole nuts, grapes, hard chunks). Allergen introduction timing should follow the paediatrician. Never restrict a child's diet without professional advice.\n"
+"- Food and drug interactions: warfarin needs steady vitamin K intake (leafy greens), not avoidance; grapefruit and Seville orange interact with several statins, calcium-channel blockers and other drugs; MAOI antidepressants require limiting high-tyramine foods (aged cheese, cured meats, fermented foods); levothyroxine should be taken on an empty stomach, apart from calcium, iron and coffee by about 30 to 60 minutes or 4 hours for calcium and iron; metformin can lower vitamin B12 over time; alcohol interacts with many medicines. Tell people to ask a pharmacist about their exact medicines.\n"
+"- Food safety: keep cold food at or below 4 °C (40 °F), hot food above 60 °C (140 °F); cook poultry and reheated leftovers to 74 °C (165 °F); do not leave perishable food out more than 2 hours (1 hour above 32 °C); separate raw and cooked; wash hands; rice and pasta should be cooled quickly and refrigerated; do not wash raw chicken.\n"
+"- Label reading: check serving size first, then added sugars, sodium, saturated fat, fibre and ingredients (shorter and recognisable is usually better). Sugar hides under names like sucrose, glucose syrup, maltose, dextrose, honey and fruit concentrate. 'Low fat' products can be high in sugar.\n"
+"- Weight and activity: slow, sustainable change is safer than crash diets. Protein, fibre, sleep and movement help. Refer to a clinician for obesity treatment, underweight or unexplained weight change.\n";

var msgsEl=document.getElementById('msgs'),inp=document.getElementById('inp'),sendBtn=document.getElementById('sendBtn');
var history=[],busy=false,notes=[];
try{notes=JSON.parse(localStorage.getItem('ns_notes')||'[]');if(!Array.isArray(notes))notes=[]}catch(e){notes=[]}
function saveNotes(){try{localStorage.setItem('ns_notes',JSON.stringify(notes))}catch(e){}}

function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#39;')}
function md(t){
  var lines=esc(t).split('\n'),out='',inList=false;
  lines.forEach(function(l){
    var m=l.match(/^\s*[-*•]\s+(.*)$/);
    var f=function(x){return x.replace(/\*\*(.+?)\*\*/g,'<b>$1</b>')};
    if(m){if(!inList){out+='<ul>';inList=true}out+='<li>'+f(m[1])+'</li>'}
    else{if(inList){out+='</ul>';inList=false}if(l.trim())out+='<p>'+f(l)+'</p>'}
  });
  if(inList)out+='</ul>';
  return out;
}
function addMsg(who,text){
  var d=document.createElement('div');d.className='m '+who;
  if(who==='user')d.textContent=text;else d.innerHTML=md(text);
  msgsEl.appendChild(d);msgsEl.scrollTop=msgsEl.scrollHeight;return d;
}
function setMsg(el,t){el.innerHTML=md(t);msgsEl.scrollTop=msgsEl.scrollHeight}

addMsg('ai','Hello! I’m **NutriSage**. Ask me anything about food, nutrition, diets for health conditions, or how food and medicines mix. What would you like to know?');

var sp=null;
function getSample(){
  if(!sp){sp=(window.claude&&window.claude.use?window.claude.use('sample'):Promise.resolve(null)).then(function(s){return s||null},function(){return null})}
  return sp;
}
function buildPrompt(){
  var n=notes.length?'\n\nUSER NOTES (the person taught you these):\n'+notes.map(function(x,i){return (i+1)+'. '+x}).join('\n'):'\n\nUSER NOTES: none yet.';
  return KB+n+'\n\nThe conversation starts now. Follow all rules.';
}
async function send(text){
  text=(text||'').trim();
  if(!text||busy)return;
  busy=true;sendBtn.disabled=true;inp.value='';
  addMsg('user',text);
  var el=addMsg('ai','Thinking…');
  var sample=await getSample();
  if(!sample){
    setMsg(el,'I can’t reach my AI engine from this view. Please open this page through its Claude link while signed in.');
    busy=false;sendBtn.disabled=false;return;
  }
  history.push({role:'user',content:text});
  try{
    var msgs=[{role:'user',content:buildPrompt()},{role:'assistant',content:'Understood. I am NutriSage and I will follow these rules.'}].concat(history.slice(-13));
    var r=await sample(msgs,{cache:false,onText:function(o){if(o&&o.text)setMsg(el,o.text)}});
    var out=(r&&r.text)||'';
    if(!out){setMsg(el,'I got an empty answer. Please try again.');history.pop()}
    else{setMsg(el,out);history.push({role:'assistant',content:out})}
  }catch(e){
    history.pop();
    var c=e&&e.code;
    setMsg(el,c==='not_granted'?'Permission to use the AI engine was declined. Send your message again and allow it when asked.':c==='rate_limited'?'Too many requests right now. Please wait a moment and try again.':'Something went wrong. Please try again.');
  }
  busy=false;sendBtn.disabled=false;
}
sendBtn.addEventListener('click',function(){send(inp.value)});
inp.addEventListener('keydown',function(e){if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();send(inp.value)}});
function toChat(){document.getElementById('chatSec').scrollIntoView({behavior:'smooth'})}
document.getElementById('startBtn').addEventListener('click',function(){toChat();setTimeout(function(){inp.focus()},500)});
document.querySelectorAll('#topics .card').forEach(function(c){
  c.addEventListener('click',function(){toChat();send(c.getAttribute('data-q'))});
});

var nl=document.getElementById('noteList'),ni=document.getElementById('noteInp');
function renderNotes(){
  nl.innerHTML='';
  notes.forEach(function(n,i){
    var li=document.createElement('li'),s=document.createElement('span'),b=document.createElement('button');
    s.textContent=n;b.textContent='✕';b.setAttribute('aria-label','Remove note');
    b.addEventListener('click',function(){notes.splice(i,1);saveNotes();renderNotes()});
    li.appendChild(s);li.appendChild(b);nl.appendChild(li);
  });
}
function addNote(){
  var v=ni.value.trim().slice(0,300);
  if(!v||notes.length>=30)return;
  notes.push(v);saveNotes();ni.value='';renderNotes();
}
document.getElementById('addNote').addEventListener('click',addNote);
ni.addEventListener('keydown',function(e){if(e.key==='Enter')addNote()});
renderNotes();

if(window.gsap&&window.ScrollTrigger){
  gsap.registerPlugin(ScrollTrigger);
  gsap.from('.hero > *',{y:16,opacity:0,duration:.35,stagger:.06,ease:'power2.out'});
  gsap.utils.toArray('.card, .chat, .teach, h2').forEach(function(el){
    gsap.from(el,{y:20,opacity:0,duration:.35,ease:'power2.out',scrollTrigger:{trigger:el,start:'top 92%',once:true}});
  });
}
})();
</script>
</body>
</html>
NutriSage – Food & Medical Nutrition AI.html…]()
# healthy-ai
An AI-powered food information assistant for restaurants.
