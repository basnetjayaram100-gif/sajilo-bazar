
<!DOCTYPE html>
<html lang="ne">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#15803d">
<title>सजिलो गोर्खा | Sajilo Gorkha</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f5f8f5;color:#183323}
header{background:#fff;padding:14px 5%;display:flex;justify-content:space-between;align-items:center;box-shadow:0 2px 10px #0001;position:sticky;top:0;z-index:10}
.logo{font-size:23px;font-weight:bold;color:#15803d}
button{cursor:pointer;border:0;border-radius:8px;padding:11px 17px;font-weight:bold}
.green{background:#15803d;color:white}
.white{background:white;color:#15803d;border:1px solid #15803d}
.hero{background:linear-gradient(120deg,#166534,#22a052);padding:45px 6%;color:white;text-align:center}
.hero h1{font-size:32px;margin-bottom:12px}
.hero p{margin-bottom:22px}
.search{width:min(600px,100%);padding:15px;border:0;border-radius:10px;font-size:16px}
.container{max-width:1100px;margin:auto;padding:25px 16px}
h2{margin-bottom:18px;color:#166534}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:14px}
.service{background:white;border-radius:13px;padding:22px 10px;text-align:center;box-shadow:0 2px 9px #0000000b;cursor:pointer;border:1px solid #e5eee5}
.service:hover{border-color:#15803d;transform:translateY(-2px)}
.service .emoji{font-size:30px;margin-bottom:9px}
.service b{display:block}
.service small{color:#64748b;display:block;margin-top:6px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:15px}
.product{background:white;border-radius:12px;padding:15px;border:1px solid #e5eee5}
.product img{width:100%;height:145px;object-fit:cover;border-radius:8px;background:#eee}
.product h3{margin:10px 0}
.product p{color:#64748b;font-size:14px;margin:7px 0}
.price{color:#15803d;font-weight:bold}
input,textarea,select{width:100%;padding:12px;margin:7px 0 13px;border:1px solid #cbd5d1;border-radius:8px;font-size:15px}
textarea{min-height:90px}
.panel{background:white;padding:20px;border-radius:12px;margin:15px 0}
.hidden{display:none!important}
.status{font-size:12px;padding:5px 9px;border-radius:15px;background:#fef3c7}
footer{text-align:center;padding:30px;background:#14532d;color:white;margin-top:30px}
nav{display:flex;gap:8px;flex-wrap:wrap}
nav button{padding:9px}
@media(max-width:600px){header{padding:12px}.logo{font-size:19px}.hero h1{font-size:26px}.container{padding:20px 12px}}
</style>
</head>
<body>

<header>
 <div class="logo">🟢 सजिलो गोर्खा</div>
 <nav>
  <button class="white" onclick="showSection('home')">होम</button>
  <button class="white" onclick="showSection('login')">लगइन</button>
  <button class="green" onclick="showSection('post')">+ पोस्ट राख्नुहोस्</button>
 </nav>
</header>

<section class="hero">
 <h1>तपाईंको आफ्नै डिजिटल बजार</h1>
 <p>किनमेलदेखि सेवासम्म, सबै कुरा एउटै ठाउँमा।</p>
 <input class="search" id="search" placeholder="सामान वा सेवा खोज्नुहोस्..." oninput="renderPosts()">
</section>

<main class="container" id="home">
 <h2>हाम्रा मुख्य सेवाहरू</h2>
 <div class="grid">
  <div class="service" onclick="filterCategory('product')"><div class="emoji">🛍️</div><b>सामान किन्नुहोस्</b><small>अनलाइन बजार</small></div>
  <div class="service" onclick="showSection('post')"><div class="emoji">🏪</div><b>सामान बेच्नुहोस्</b><small>आफ्नो सामान राख्नुहोस्</small></div>
  <div class="service" onclick="filterCategory('taxi')"><div class="emoji">🚕</div><b>ट्याक्सी चाहियो</b><small>यातायात सेवा</small></div>
  <div class="service" onclick="filterCategory('hotel')"><div class="emoji">🏨</div><b>होटल चाहियो</b><small>होटल खोज्नुहोस्</small></div>
  <div class="service" onclick="filterCategory('request')"><div class="emoji">📦</div><b>सामान माग गर्नुहोस्</b><small>आफ्नो माग राख्नुहोस्</small></div>
  <div class="service" onclick="filterCategory('news')"><div class="emoji">📰</div><b>ताजा समाचार</b><small>समाचार पढ्नुहोस्</small></div>
  <div class="service" onclick="filterCategory('job')"><div class="emoji">💼</div><b>जागिर चाहियो</b><small>जागिर खोज्नुहोस्</small></div>
  <div class="service" onclick="showSection('tracking')"><div class="emoji">📍</div><b>अर्डर ट्र्याकिङ</b><small>सामानको अवस्था हेर्नुहोस्</small></div>
 </div>

 <div class="container">
  <h2 id="listTitle">नयाँ सामान तथा सेवाहरू</h2>
  <div class="products" id="posts">
   <p>सामानहरू लोड हुँदैछन्...</p>
  </div>
 </div>
</main>

<section class="container hidden" id="login">
 <div class="panel">
  <h2>प्रयोगकर्ता लगइन / दर्ता</h2>
  <label>मोबाइल नम्बर</label>
  <input id="phone" placeholder="+97798XXXXXXXX">
  <label>पासवर्ड</label>
  <input id="password" type="password" placeholder="पासवर्ड">
  <button class="green" onclick="loginUser()">लगइन</button>
  <button class="white" onclick="registerUser()">नयाँ खाता खोल्नुहोस्</button>
  <p id="loginMessage"></p>
  <hr style="margin:18px 0">
  <h3>पासवर्ड बिर्सनुभयो?</h3>
  <p>मोबाइल नम्बरबाट सुरक्षित OTP प्रमाणीकरण गरेर पासवर्ड परिवर्तन गर्न सकिन्छ।</p>
  <button class="white" onclick="resetPassword()">OTP पठाउनुहोस्</button>
 </div>
</section>

<section class="container hidden" id="post">
 <div class="panel">
  <h2>नयाँ पोस्ट राख्नुहोस्</h2>
  <label>पोस्टको शीर्षक</label>
  <input id="postTitle" placeholder="सामान वा सेवाको नाम">
  <label>श्रेणी</label>
  <select id="category">
   <option value="product">सामान</option>
   <option value="job">जागिर</option>
   <option value="hotel">होटल</option>
   <option value="taxi">ट्याक्सी</option>
   <option value="news">समाचार</option>
   <option value="request">सामानको माग</option>
  </select>
  <label>विवरण</label>
  <textarea id="description" placeholder="विस्तृत जानकारी लेख्नुहोस्"></textarea>
  <label>मूल्य (लागू भएमा)</label>
  <input id="price" type="number" placeholder="मूल्य">
  <button class="green" onclick="submitPost()">पोस्ट पठाउनुहोस्</button>
  <p id="postMessage"></p>
  <p><small>तपाईंको पोस्ट Admin ले स्वीकृत गरेपछि मात्र सार्वजनिक हुनेछ।</small></p>
 </div>
</section>

<section class="container hidden" id="tracking">
 <div class="panel">
  <h2>📦 अर्डर ट्र्याकिङ</h2>
  <p>आफ्नो अर्डर नम्बर राखेर अवस्था हेर्नुहोस्।</p>
  <input id="orderNumber" placeholder="अर्डर नम्बर">
  <button class="green" onclick="trackOrder()">अर्डर खोज्नुहोस्</button>
  <div id="trackingResult"></div>
 </div>
</section>

<section class="container hidden" id="admin">
 <div class="panel">
  <h2>🛡️ Admin Dashboard</h2>
  <p>स्वीकृतिका लागि आएका पोस्टहरू</p>
  <div id="pendingPosts"></div>
 </div>
</section>

<footer>
 <h3>सजिलो गोर्खा</h3>
 <p>किनमेलदेखि सेवासम्म, सबै कुरा एउटै ठाउँमा।</p>
 <p>© 2026 Sajilo Gorkha</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_KEY = "YOUR_SUPABASE_ANON_KEY";

let db = null;
let currentCategory = "all";

if(SUPABASE_URL.startsWith("https://") &&
   SUPABASE_KEY !== "YOUR_SUPABASE_ANON_KEY"){
 db = window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
}

function showSection(id){
 ["home","login","post","tracking","admin"].forEach(x=>{
  document.getElementById(x).classList.add("hidden");
 });
 document.getElementById(id).classList.remove("hidden");
 if(id==="admin") loadAdmin();
 window.scrollTo(0,0);
}

function filterCategory(category){
 currentCategory=category;
 showSection("home");
 renderPosts();
}

async function loginUser(){
 if(!db)return alert("पहिले Supabase Configuration राख्नुहोस्");
 const phone=document.getElementById("phone").value.trim();
 const password=document.getElementById("password").value;
 const {data,error}=await db.auth.signInWithPassword({
  phone,password
 });
 document.getElementById("loginMessage").textContent=
  error?error.message:"लगइन सफल भयो!";
 if(data.user) showSection("home");
}

async function registerUser(){
 if(!db)return alert("पहिले Supabase Configuration राख्नुहोस्");
 const phone=document.getElementById("phone").value.trim();
 const password=document.getElementById("password").value;
 const {error}=await db.auth.signUp({
  phone,password
 });
 document.getElementById("loginMessage").textContent=
  error?error.message:"दर्ता प्रक्रिया सुरु भयो। फोन प्रमाणीकरण पूरा गर्नुहोस्।";
}

async function resetPassword(){
 if(!db)return alert("Supabase जोड्नुहोस्");
 const phone=document.getElementById("phone").value.trim();
 const {error}=await db.auth.resetPasswordForEmail(phone);
 alert(error?error.message:"पासवर्ड रिसेट सेवा तपाईंको Auth सेटिङअनुसार कन्फिगर हुनुपर्छ।");
}

async function submitPost(){
 if(!db)return alert("Supabase Configuration राख्नुहोस्");
 const {data:{user}}=await db.auth.getUser();
 if(!user)return alert("पहिले लगइन गर्नुहोस्");
 const title=document.getElementById("postTitle").value.trim();
 const description=document.getElementById("description").value.trim();
 const category=document.getElementById("category").value;
 const price=document.getElementById("price").value;
 if(!title)return alert("शीर्षक लेख्नुहोस्");
 const {error}=await db.from("posts").insert({
  user_id:user.id,title,description,category,
  price:price?Number(price):null,status:"pending"
 });
 document.getElementById("postMessage").textContent=
  error?error.message:"पोस्ट Admin को स्वीकृतिका लागि पठाइयो!";
}

async function renderPosts(){
 const box=document.getElementById("posts");
 if(!db){
  box.innerHTML="<p>वेबसाइटको Database जडान गर्न बाँकी छ।</p>";
  return;
 }
 let query=db.from("posts").select("*").eq("status","approved").order("created_at",{ascending:false});
 if(currentCategory!=="all")query=query.eq("category",currentCategory);
 const search=document.getElementById("search").value.trim();
 if(search)query=query.ilike("title","%"+search+"%");
 const {data,error}=await query;
 if(error){box.textContent="लोड गर्न समस्या भयो";return}
 box.innerHTML="";
 if(!data.length){box.textContent="अहिले कुनै पोस्ट उपलब्ध छैन।";return}
 data.forEach(p=>{
  const item=document.createElement("div");
  item.className="product";
  const title=document.createElement("h3");
  title.textContent=p.title;
  const desc=document.createElement("p");
  desc.textContent=p.description||"";
  const price=document.createElement("p");
  price.className="price";
  price.textContent=p.price!=null?"रु. "+p.price:"मूल्यका लागि सम्पर्क गर्नुहोस्";
  item.append(title,desc,price);
  box.appendChild(item);
 });
}

async function loadAdmin(){
 const {data:{user}}=await db.auth.getUser();
 if(!user)return alert("पहिले Admin लगइन गर्नुहोस्");
 const {data:profile}=await db.from("profiles").select("role").eq("id",user.id).single();
 if(profile?.role!=="admin"){alert("Admin अनुमति छैन");showSection("home");return}
 const {data,error}=await db.from("posts").select("*").eq("status","pending");
 const box=document.getElementById("pendingPosts");
 box.innerHTML="";
 if(error){box.textContent=error.message;return}
 data.forEach(p=>{
  const card=document.createElement("div");
  card.className="panel";
  const heading=document.createElement("h3");
  heading.textContent=p.title;
  const desc=document.createElement("p");
  desc.textContent=p.description||"";
  const approve=document.createElement("button");
  approve.className="green";
  approve.textContent="Approve";
  approve.onclick=()=>updateStatus(p.id,"approved");
  const reject=document.createElement("button");
  reject.className="white";
  reject.textContent="Reject";
  reject.onclick=()=>updateStatus(p.id,"rejected");
  card.append(heading,desc,approve,reject);
  box.append(card);
 });
}

async function updateStatus(id,status){
 const {error}=await db.from("posts").update({status}).eq("id",id);
 if(error)alert(error.message);
 else loadAdmin();
}

async function trackOrder(){
 document.getElementById("trackingResult").textContent=
 "अर्डर ट्र्याकिङको सुरक्षित Backend जडान गर्न बाँकी छ।";
}

if(db){
 db.auth.onAuthStateChange(()=>renderPosts());
 renderPosts();
}
</script>
</body>
</html>
