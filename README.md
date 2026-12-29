
<!DOCTYPE html>
<html lang="ne">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#087568">
<title>सजिलो नेपाल | Sajilo Nepal</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f4f8f6;color:#18352e;font-family:Arial,sans-serif}
header{background:white;padding:13px 5%;display:flex;justify-content:space-between;align-items:center;box-shadow:0 2px 10px #0001;position:sticky;top:0;z-index:5}
.logo{font-size:23px;font-weight:bold;color:#087568}
button{border:0;padding:11px 15px;border-radius:9px;cursor:pointer;font-weight:bold}
.green{background:#087568;color:white}
.light{background:#e5f5ef;color:#087568}
.hero{background:linear-gradient(120deg,#07564d,#0c9b7e);color:white;padding:35px 5%;text-align:center}
.hero h1{font-size:30px}
.hero p{line-height:1.7}
.search{width:min(650px,100%);padding:14px;border:0;border-radius:10px;font-size:16px}
.container{max-width:1150px;margin:auto;padding:22px 15px}
h2{font-size:20px}
.district{background:white;padding:18px;border-radius:14px;margin-bottom:22px}
input,select,textarea{width:100%;padding:12px;border:1px solid #d6e2dc;border-radius:9px;margin:7px 0 13px;font-size:15px}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.service{background:white;border:1px solid #e1ebe5;border-radius:13px;padding:18px 9px;text-align:center;cursor:pointer}
.service:hover{border-color:#087568}
.emoji{font-size:27px;display:block;margin-bottom:8px}
.service small{display:block;color:#71827b;margin-top:6px}
.products{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.product{background:white;border-radius:13px;padding:13px;border:1px solid #e3ebe6;overflow:hidden}
.product img{width:100%;height:160px;object-fit:cover;border-radius:9px}
.product h3{margin:10px 0}
.product p{color:#60736b;font-size:14px;line-height:1.6}
.price{color:#087568!important;font-weight:bold}
.tabs{display:flex;gap:7px;flex-wrap:wrap;margin:15px 0}
.tabs button{background:#e5f5ef;color:#087568}
.tabs button.active{background:#087568;color:white}
.panel{background:white;padding:20px;border-radius:14px;margin:15px 0}
.hidden{display:none}
footer{background:#07564d;color:white;text-align:center;padding:28px}
@media(max-width:700px){.grid{grid-template-columns:repeat(2,1fr)}.products{grid-template-columns:repeat(2,1fr)}header{padding:12px}.logo{font-size:19px}.hero h1{font-size:24px}}
@media(max-width:430px){.products{grid-template-columns:1fr 1fr}.product img{height:115px}}
</style>
</head>
<body>

<header>
 <div class="logo">🇳🇵 सजिलो नेपाल</div>
 <button class="green" onclick="openPost()">＋ पोस्ट राख्नुहोस्</button>
</header>

<section class="hero">
 <h1>नेपालको आफ्नै डिजिटल बजार</h1>
 <p>किनमेलदेखि सेवासम्म, नेपालका सबै जिल्लालाई एउटै ठाउँमा जोड्दै।</p>
 <input class="search" id="search" placeholder="सामान, होटल, खाना, जागिर खोज्नुहोस्..." oninput="showPosts()">
</section>

<main class="container">

<div class="district">
 <h2>📍 आफ्नो जिल्ला छान्नुहोस्</h2>
 <input id="districtSearch" placeholder="जिल्लाको नाम खोज्नुहोस्..." oninput="filterDistricts()">
 <select id="district" onchange="showPosts()">
  <option value="">सबै जिल्ला</option>
 </select>
</div>

<h2>तपाईंलाई के चाहियो?</h2>
<div class="grid">
 <div class="service" onclick="filterCategory('product')"><span class="emoji">🛍️</span><b>सामान किन्नुस्</b><small>सबै प्रकारका सामान</small></div>
 <div class="service" onclick="openPost('product')"><span class="emoji">🏪</span><b>सामान बेच्नुस्</b><small>आफ्नो सामान राख्नुहोस्</small></div>
 <div class="service" onclick="filterCategory('food')"><span class="emoji">🍲</span><b>भोक लाग्यो</b><small>खाना तथा रेस्टुरेन्ट</small></div>
 <div class="service" onclick="filterCategory('hotel')"><span class="emoji">🏨</span><b>होटल चाहियो</b><small>होटल तथा लज</small></div>
 <div class="service" onclick="filterCategory('taxi')"><span class="emoji">🚕</span><b>ट्याक्सी चाहियो</b><small>यातायात सेवा</small></div>
 <div class="service" onclick="filterCategory('job')"><span class="emoji">💼</span><b>जागिर चाहियो</b><small>काम खोज्नुहोस्</small></div>
 <div class="service" onclick="filterCategory('service')"><span class="emoji">🧰</span><b>सेवा चाहियो</b><small>मर्मत तथा अन्य सेवा</small></div>
 <div class="service" onclick="filterCategory('request')"><span class="emoji">📦</span><b>सामान माग गर्नुस्</b><small>आफ्नो माग राख्नुहोस्</small></div>
 <div class="service" onclick="filterCategory('news')"><span class="emoji">📰</span><b>समाचार</b><small>स्थानीय जानकारी</small></div>
 <div class="service" onclick="showAccount()"><span class="emoji">👤</span><b>मेरो खाता</b><small>प्रयोगकर्ता विवरण</small></div>
 <div class="service" onclick="showTracking()"><span class="emoji">📍</span><b>अर्डर ट्र्याकिङ</b><small>अर्डरको अवस्था</small></div>
 <div class="service" onclick="openPost()"><span class="emoji">➕</span><b>नयाँ पोस्ट</b><small>आफ्नो विज्ञापन राख्नुहोस्</small></div>
</div>

<h2 id="heading">नयाँ पोस्टहरू</h2>
<div class="tabs">
 <button class="active" onclick="filterCategory('all',this)">सबै</button>
 <button onclick="filterCategory('product',this)">सामान</button>
 <button onclick="filterCategory('food',this)">खाना</button>
 <button onclick="filterCategory('hotel',this)">होटल</button>
 <button onclick="filterCategory('taxi',this)">ट्याक्सी</button>
 <button onclick="filterCategory('job',this)">जागिर</button>
 <button onclick="filterCategory('service',this)">सेवा</button>
 <button onclick="filterCategory('request',this)">माग</button>
 <button onclick="filterCategory('news',this)">समाचार</button>
</div>

<div class="products" id="posts"></div>

<section id="postSection" class="panel hidden">
 <h2>नयाँ पोस्ट राख्नुहोस्</h2>
 <form id="postForm">
  <label>पोस्टको प्रकार</label>
  <select id="category">
   <option value="product">सामान बेच्ने</option>
   <option value="food">खाना / रेस्टुरेन्ट</option>
   <option value="hotel">होटल</option>
   <option value="taxi">ट्याक्सी</option>
   <option value="job">जागिर</option>
   <option value="service">सेवा</option>
   <option value="request">सामानको माग</option>
   <option value="news">समाचार</option>
  </select>
  <label>जिल्ला</label>
  <select id="postDistrict" required></select>
  <label>शीर्षक</label>
  <input id="title" required placeholder="सामान वा सेवाको नाम">
  <label>मूल्य</label>
  <input id="price" type="number" placeholder="मूल्य (रु.)">
  <label>सम्पर्क नम्बर</label>
  <input id="phone" placeholder="मोबाइल नम्बर">
  <label>विवरण</label>
  <textarea id="description" required placeholder="पूरा विवरण लेख्नुहोस्"></textarea>
  <label>फोटो अपलोड गर्नुहोस्</label>
  <input id="photo" type="file" accept="image/*">
  <img id="preview" style="display:none;width:100%;max-height:200px;object-fit:contain">
  <button class="green" type="submit">पोस्ट सुरक्षित गर्नुहोस्</button>
  <button type="button" class="light" onclick="closeSections()">रद्द गर्नुहोस्</button>
  <p id="message"></p>
 </form>
</section>

<section id="accountSection" class="panel hidden">
 <h2>मेरो खाता</h2>
 <p>वास्तविक मोबाइल लगइन र सुरक्षित OTP प्रणाली जडान गर्न बाँकी छ।</p>
 <input placeholder="मोबाइल नम्बर" disabled>
 <input placeholder="पासवर्ड" type="password" disabled>
 <p>खाता प्रणाली सक्रिय गर्न सुरक्षित ब्याकएन्ड आवश्यक हुन्छ।</p>
</section>

<section id="trackingSection" class="panel hidden">
 <h2>📦 अर्डर ट्र्याकिङ</h2>
 <input id="orderNumber" placeholder="अर्डर नम्बर">
 <button class="green" onclick="alert('अर्डर ट्र्याकिङ प्रणाली ब्याकएन्ड जडान भएपछि सक्रिय हुनेछ।')">अर्डर खोज्नुहोस्</button>
</section>

</main>

<footer>
 <h2>सजिलो नेपाल 🇳🇵</h2>
 <p>नेपालका ७७ जिल्लालाई जोड्ने डिजिटल बजार।</p>
 <p>© 2026 Sajilo Nepal</p>
</footer>

<script>
const districts=[
"ताप्लेजुङ","पाँचथर","इलाम","झापा","मोरङ","सुनसरी","धनकुटा","तेह्रथुम","संखुवासभा","भोजपुर","सोलुखुम्बु","ओखलढुङ्गा","खोटाङ","उदयपुर",
"सप्तरी","सिराहा","धनुषा","महोत्तरी","सर्लाही","रौतहट","बारा","पर्सा",
"दोलखा","सिन्धुपाल्चोक","रसुवा","धादिङ","नुवाकोट","काठमाडौं","भक्तपुर","ललितपुर","काभ्रेपलाञ्चोक","रामेछाप","सिन्धुली","मकवानपुर","चितवन",
"गोरखा","मनाङ","मुस्ताङ","म्याग्दी","कास्की","लमजुङ","तनहुँ","नवलपुर","स्याङ्जा","पर्वत","बागलुङ",
"रुकुम पूर्व","रोल्पा","प्युठान","गुल्मी","अर्घाखाँची","पाल्पा","रुपन्देही","कपिलवस्तु","दाङ","बाँके","बर्दिया",
"डोल्पा","मुगु","हुम्ला","जुम्ला","कालिकोट","दैलेख","जाजरकोट","रुकुम पश्चिम","सल्यान","सुर्खेत",
"बाजुरा","बझाङ","डोटी","अछाम","दार्चुला","बैतडी","डडेलधुरा","कञ्चनपुर","कैलाली"
];

let category="all";
const key="sajiloNepalPosts";
let posts=JSON.parse(localStorage.getItem(key)||"[]");

function setupDistricts(){
 const options=districts.map(d=>`<option value="${d}">${d}</option>`).join("");
 document.getElementById("district").innerHTML='<option value="">सबै जिल्ला</option>'+options;
 document.getElementById("postDistrict").innerHTML='<option value="">जिल्ला छान्नुहोस्</option>'+options;
}

function filterDistricts(){
 const q=document.getElementById("districtSearch").value.trim().toLowerCase();
 const select=document.getElementById("district");
 select.innerHTML='<option value="">सबै जिल्ला</option>';
 districts.filter(d=>d.toLowerCase().includes(q)).forEach(d=>{
  select.innerHTML+=`<option value="${d}">${d}</option>`;
 });
}

function filterCategory(c,btn){
 category=c;
 document.querySelectorAll(".tabs button").forEach(b=>b.classList.remove("active"));
 if(btn)btn.classList.add("active");
 showPosts();
}

function showPosts(){
 const q=document.getElementById("search").value.toLowerCase();
 const d=document.getElementById("district").value;
 const result=posts.filter(p=>
 (category==="all"||p.category===category)&&
 (!d||p.district===d)&&
 (p.title+" "+p.description+" "+p.district).toLowerCase().includes(q)
 );
 const box=document.getElementById("posts");
 if(!result.length){
  box.innerHTML='<p>अहिले पोस्ट उपलब्ध छैन। पहिलो पोस्ट तपाईं राख्न सक्नुहुन्छ।</p>';
  return;
 }
 box.innerHTML=result.map(p=>`
 <div class="product">
 ${p.photo?`<img src="${p.photo}">`:'<div style="height:100px;display:grid;place-items:center;font-size:35px">📦</div>'}
 <h3>${escapeHTML(p.title)}</h3>
 <p>${escapeHTML(p.description)}</p>
 <p class="price">${p.price?'रु. '+escapeHTML(p.price):'मूल्यका लागि सम्पर्क'}</p>
 <p>📍 ${escapeHTML(p.district)}</p>
 <p>☎ ${escapeHTML(p.phone||'सम्पर्क विवरण उपलब्ध छैन')}</p>
 </div>`).join("");
}

function escapeHTML(s){
 return String(s||"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

function openPost(c){
 closeSections();
 document.getElementById("postSection").classList.remove("hidden");
 if(c)document.getElementById("category").value=c;
 const d=document.getElementById("district").value;
 if(d)document.getElementById("postDistrict").value=d;
 window.scrollTo(0,document.body.scrollHeight);
}

function showAccount(){
 closeSections();
 document.getElementById("accountSection").classList.remove("hidden");
}
function showTracking(){
 closeSections();
 document.getElementById("trackingSection").classList.remove("hidden");
}
function closeSections(){
 ["postSection","accountSection","trackingSection"].forEach(id=>document.getElementById(id).classList.add("hidden"));
}
document.getElementById("photo").addEventListener("change",function(){
 const file=this.files[0];
 if(!file)return;
 if(!file.type.startsWith("image/")){alert("फोटो फाइल छान्नुहोस्");this.value="";return}
 if(file.size>1500000){alert("१.५ MB भन्दा सानो फोटो छान्नुहोस्");this.value="";return}
 const reader=new FileReader();
 reader.onload=e=>{
  const img=document.getElementById("preview");
  img.src=e.target.result;
  img.style.display="block";
 };
 reader.readAsDataURL(file);
});

document.getElementById("postForm").addEventListener("submit",function(e){
 e.preventDefault();
 const img=document.getElementById("preview");
 const post={
  category:document.getElementById("category").value,
  district:document.getElementById("postDistrict").value,
  title:document.getElementById("title").value.trim(),
  price:document.getElementById("price").value,
  phone:document.getElementById("phone").value.trim(),
  description:document.getElementById("description").value.trim(),
  photo:img.style.display==="block"?img.src:"",
  date:Date.now()
 };
 if(!post.district){alert("जिल्ला छान्नुहोस्");return}
 posts.unshift(post);
 try{
  localStorage.setItem(key,JSON.stringify(posts));
 }catch(err){
  posts.shift();
  alert("फोटो ठूलो भयो वा ब्राउजरको भण्डारण भरियो। सानो फोटो राख्नुहोस्।");
  return;
 }
 this.reset();
 img.style.display="none";
 document.getElementById("message").textContent="पोस्ट सुरक्षित भयो!";
 closeSections();
 showPosts();
 window.scrollTo(0,document.body.scrollHeight);
});

setupDistricts();
showPosts();
</script>
</body>
</html>
