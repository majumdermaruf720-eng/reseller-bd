# reseller-bd<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>রিসেলার পোর্টাল</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&display=swap">
<style>
:root{--bg:#f2f4f1;--surf:#fff;--ink:#16231f;--mut:#5d6b66;--line:#d9dfdb;--pri:#0b6b57;--pri-t:#fff;--warn:#b45309;--warnbg:#fef3c7;--okbg:#d7f0e6;--blue:#1d4ed8;--bluebg:#dbeafe;--redbg:#fee2e2;--red:#b91c1c;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1714;--surf:#17211d;--ink:#e8efec;--mut:#9aaaa4;--line:#2a3833;--pri:#3ecfa8;--pri-t:#06241c;--warn:#fbbf24;--warnbg:#3a2c0a;--okbg:#12362b;--blue:#93b4ff;--bluebg:#16264d;--redbg:#3d1616;--red:#fca5a5}}
:root[data-theme="dark"]{--bg:#0f1714;--surf:#17211d;--ink:#e8efec;--mut:#9aaaa4;--line:#2a3833;--pri:#3ecfa8;--pri-t:#06241c;--warn:#fbbf24;--warnbg:#3a2c0a;--okbg:#12362b;--blue:#93b4ff;--bluebg:#16264d;--redbg:#3d1616;--red:#fca5a5}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Hind Siliguri",system-ui,sans-serif;font-size:16px;line-height:1.5}
.wrap{max-width:980px;margin:0 auto;padding:16px}
header{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:12px}
h1{font-size:22px;margin:0}
.me{color:var(--mut);font-size:14px}
.bal{background:var(--pri);color:var(--pri-t);border-radius:10px;padding:10px 16px;text-align:right}
.bal b{font-size:24px;display:block;line-height:1.2}
nav{display:flex;gap:4px;border-bottom:2px solid var(--line);margin-bottom:16px;overflow-x:auto}
nav button{background:none;border:0;padding:10px 16px;font:inherit;font-weight:600;color:var(--mut);cursor:pointer;border-bottom:3px solid transparent;margin-bottom:-2px;white-space:nowrap}
nav button.on{color:var(--pri);border-color:var(--pri)}
button:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid var(--pri);outline-offset:2px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:12px}
.card{background:var(--surf);border:1px solid var(--line);border-radius:10px;padding:14px}
.thumb{height:110px;overflow:hidden;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:34px;margin-bottom:10px;background:var(--okbg)}
.p-name{font-weight:600}
.row{display:flex;justify-content:space-between;gap:8px;font-size:14px;color:var(--mut)}
.row b{color:var(--ink)}
.btn{background:var(--pri);color:var(--pri-t);border:0;border-radius:8px;padding:9px 14px;font:inherit;font-weight:600;cursor:pointer}
.btn.ghost{background:none;color:var(--pri);border:1px solid var(--pri)}
.btn[disabled]{opacity:.45;cursor:not-allowed}
.full{width:100%;margin-top:10px}
label{display:block;font-size:14px;font-weight:600;margin:10px 0 3px}
input,select{width:100%;padding:9px 10px;font:inherit;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink)}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;align-items:flex-start;justify-content:center;padding:16px;overflow:auto;z-index:20}
.modal.on{display:flex}
.modal .card{max-width:440px;width:100%;margin-top:4vh}
.calc{background:var(--okbg);border-radius:8px;padding:10px;margin-top:12px;font-size:15px}
.calc b{color:var(--pri)}
.tag{display:inline-block;padding:2px 10px;border-radius:99px;font-size:13px;font-weight:600}
.s-new{background:var(--warnbg);color:var(--warn)}.s-confirmed,.s-packed{background:var(--bluebg);color:var(--blue)}
.s-shipped{background:var(--bluebg);color:var(--blue)}.s-delivered{background:var(--okbg);color:var(--pri)}.s-returned{background:var(--redbg);color:var(--red)}
.steps{display:flex;gap:4px;margin:10px 0 6px}
.steps i{flex:1;height:6px;border-radius:3px;background:var(--line)}
.steps i.f{background:var(--pri)}
.ord{margin-bottom:10px}
.ord-h{display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.note{font-size:13px;color:var(--mut);background:var(--surf);border:1px dashed var(--line);border-radius:8px;padding:8px 12px;margin-bottom:14px}
.empty{text-align:center;color:var(--mut);padding:30px}
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 18px;border-radius:8px;display:none;z-index:30}
.toast.on{display:block}
.err{color:var(--red);font-size:14px;margin-top:6px;min-height:20px}
.tbl{overflow-x:auto}
.search{position:relative;margin-bottom:10px}
.search input{padding:11px 14px 11px 40px;border-radius:10px;background:var(--surf)}
.search i{position:absolute;left:13px;top:11px;font-style:normal}
.chips{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:14px}
.chip{border:1px solid var(--line);background:var(--surf);color:var(--ink);border-radius:99px;padding:5px 14px;font:inherit;font-size:14px;cursor:pointer}
.chip.on{background:var(--pri);color:var(--pri-t);border-color:var(--pri)}


@media(max-width:520px){.two{grid-template-columns:1fr}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="wrap">
<header>
<div><h1>রিসেলার পোর্টাল</h1><div class="me" id="who">স্বাগতম, রহিম ভাই (রিসেলার আইডি R-0042)</div></div>
<div class="bal"><span style="font-size:13px">উইথড্র করা যাবে</span><b id="bal">৳০</b></div>
</header>
<nav id="nav">
<button data-t="cat" class="on">পণ্য ও অর্ডার</button>
<button data-t="ord">আমার অর্ডার</button>
<button data-t="wal">লাভ ও উইথড্র</button>
<button data-t="pro">আমার প্রোফাইল</button>
</nav>
<div class="note">ডেমো: এই পেজে নমুনা পণ্য ও অর্ডার আছে। অর্ডারের স্ট্যাটাস শুধু অ্যাডমিন বদলাতে পারেন, রিসেলার শুধু দেখতে পারে।</div>
<main id="main"></main>
</div>

<div class="modal" id="m-order"><div class="card">
<h2 style="margin:0 0 4px;font-size:19px">অর্ডার দিন</h2>
<div id="m-prod" class="me"></div>
<label>কাস্টমারের নাম</label><input id="f-name">
<div class="two"><div><label>মোবাইল নম্বর</label><input id="f-phone" inputmode="numeric" placeholder="01XXXXXXXXX"></div>
<div><label>পরিমাণ</label><input id="f-qty" type="number" min="1" value="1"></div></div>
<label>ঠিকানা</label><input id="f-addr">
<label>কাস্টমারের কাছ থেকে নেবেন (প্রতি পিস, ৳)</label><input id="f-price" type="number" min="0"><div class="me" id="mk" style="margin-top:4px"></div>
<div class="calc" id="calc"></div>
<div class="err" id="o-err"></div>
<div class="two"><button class="btn ghost" id="o-cancel">বাতিল</button><button class="btn" id="o-ok">অর্ডার নিশ্চিত করুন</button></div>
</div></div>
<div class="modal on" id="m-login"><div class="card"><h2 style="margin:0 0 4px;font-size:19px">রিসেলার লগইন</h2><div class="me">মোবাইল নম্বর দিয়ে ঢুকুন। নতুন হলে নম্বর দিলেই অ্যাকাউন্ট খোলা হবে।</div><label>মোবাইল নম্বর</label><input id="l-ph" inputmode="numeric" placeholder="01XXXXXXXXX"><div id="l-otp" style="display:none"><label>৪ ডিজিটের কোড</label><input id="l-code" inputmode="numeric" maxlength="4" placeholder="ডেমো কোড: ১২৩৪"></div><div class="err" id="l-err"></div><button class="btn full" id="l-go">কোড পাঠান</button><div class="me" style="text-align:center;margin:10px 0">অথবা</div><button class="btn ghost full" id="l-g" style="margin-top:0">গুগল দিয়ে ঢুকুন</button></div></div>
<div class="toast" id="toast"></div>

<script>
var DEL=60;
var bn=function(n){return String(n).replace(/\d/g,function(d){return "০১২৩৪৫৬৭৮৯"[d]})};
var tk=function(n){return "৳"+bn(Math.round(n).toLocaleString("en-US"))};
var P=[
{id:1,n:"ক্যাজুয়াল পোলো শার্ট",e:"👕",w:420,sug:650,lo:600,hi:750,st:34},
{id:2,n:"ওয়্যারলেস ইয়ারবাড",e:"🎧",w:780,sug:1150,lo:1050,hi:1300,st:12},
{id:3,n:"ফেস ওয়াশ ১০০ মি.লি.",e:"🧴",w:190,sug:320,lo:290,hi:360,st:80},
{id:4,n:"স্মার্ট ফিটনেস ব্যান্ড",e:"⌚",w:950,sug:1450,lo:1350,hi:1650,st:7},
{id:5,n:"লেডিস হ্যান্ডব্যাগ",e:"👜",w:560,sug:890,lo:800,hi:1000,st:0},
{id:6,n:"স্টিলের পানির বোতল",e:"🥤",w:240,sug:420,lo:380,hi:480,st:45}];
var CATS=["পোশাক","গ্যাজেট","বিউটি ও কেয়ার","ব্যাগ ও এক্সেসরিজ","ঘড়ি","ঘর ও কিচেন"];
var CM={1:0,2:1,3:2,4:4,5:3,6:5};
P.forEach(function(p){p.c=CM[p.id]});
P.push({id:7,n:"কটন টি-শার্ট",c:0,e:"👕",w:280,sug:490,lo:450,hi:550,st:60},{id:8,n:"পাওয়ার ব্যাংক ১০০০০ mAh",c:1,e:"🔋",w:720,sug:1050,lo:980,hi:1200,st:25},{id:9,n:"ক্লাসিক এনালগ ঘড়ি",c:4,e:"⌚",w:480,sug:820,lo:750,hi:950,st:18},{id:10,n:"নন-স্টিক ফ্রাইপ্যান",c:5,e:"🍳",w:390,sug:680,lo:600,hi:780,st:22});
var cq="",cc=-1;
function loadP(){try{var sv=JSON.parse(localStorage.getItem("rp_products")||"null");if(Array.isArray(sv)&&sv.length){P=sv.map(function(x){return {id:x.id,n:x.n,c:x.c,e:x.e,img:x.img||"",d:x.d||"",w:x.w,lo:x.lo,hi:x.hi,sug:x.sug,st:x.s,hid:x.st!="active"}});return true}}catch(e){}return false}
loadP();
window.addEventListener("storage",function(e){if(e.key=="rp_products"&&loadP())render()});
var nrm=function(s){return String(s).replace(/[০-৯]/g,function(d){return "০১২৩৪৫৬৭৮৯".indexOf(d)}).toLowerCase().replace(/\s/g,"")};
function vis(){return P.filter(function(p){return !p.hid&&(cc<0||p.c==cc)&&nrm(p.n+CATS[p.c]).indexOf(nrm(cq))>-1}).sort(function(a,b){return a.c-b.c||a.id-b.id})}
function catBar(){return '<div class="search"><i>🔍</i><input id="cq" placeholder="পণ্য খুঁজুন, যেমন: শার্ট, ইয়ারবাড, ঘড়ি" value="'+esc(cq)+'"></div><div class="chips"><button class="chip'+(cc<0?' on':'')+'" data-cc="-1">সব ('+bn(P.length)+')</button>'+CATS.map(function(c,i){return '<button class="chip'+(cc==i?' on':'')+'" data-cc="'+i+'">'+c+' ('+bn(P.filter(function(p){return p.c==i}).length)+')</button>'}).join("")+'</div>'}
document.addEventListener("click",function(ev){var c=ev.target.dataset.cc;if(c!==undefined){cc=+c;render()}});
document.addEventListener("input",function(ev){if(ev.target.id=="cq"){cq=ev.target.value;document.getElementById("cgrid").innerHTML=catGrid()}});
var STEPS=["new","confirmed","packed","shipped","delivered"];
var LBL={new:"নতুন",confirmed:"কনফার্মড",packed:"প্যাক হয়েছে",shipped:"কুরিয়ারে",delivered:"ডেলিভারড",returned:"ফেরত"};
var O=[
{id:1001,pid:3,q:2,cust:"সুমি আক্তার",ph:"01711000001",ad:"কুমিল্লা",price:320,st:"delivered",trk:"SF-884201"},
{id:1002,pid:1,q:1,cust:"জামাল হোসেন",ph:"01811000002",ad:"চট্টগ্রাম",price:680,st:"shipped",trk:"SF-884377"},
{id:1003,pid:1,q:1,cust:"নাসির উদ্দিন",ph:"01911000003",ad:"ফেনী",price:650,st:"packed",trk:""}];
var nextId=1004,tab="cat",sel=null;
var W=[{id:1,amt:0,m:"",st:"",d:""}];W=[];
var pname=function(id){return P.filter(function(p){return p.id==id})[0]};
function profit(o){return (o.price-pname(o.pid).w)*o.q}
function earned(){return O.filter(function(o){return o.st=="delivered"}).reduce(function(s,o){return s+profit(o)},0)}
function withdrawn(){return W.reduce(function(s,w){return s+w.amt},0)}
function avail(){return earned()-withdrawn()}
function toast(t){var e=document.getElementById("toast");e.textContent=t;e.className="toast on";setTimeout(function(){e.className="toast"},2600)}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}

function render(){
document.getElementById("bal").textContent=tk(avail());
var b=document.querySelectorAll("#nav button");for(var i=0;i<b.length;i++)b[i].className=b[i].dataset.t==tab?"on":"";
var m=document.getElementById("main");
if(tab=="cat")m.innerHTML=cat();else if(tab=="ord")m.innerHTML=ord();else if(tab=="pro")m.innerHTML=pro();else m.innerHTML=wal();
}
function cat(){return catBar()+'<div id="cgrid">'+catGrid()+'</div>'}
function catGrid(){return vis().length?catGrid0():'<div class="empty">এই নামে কোনো পণ্য পাওয়া যায়নি। অন্য শব্দ বা ক্যাটাগরি দিয়ে খুঁজুন।</div>'}
function catGrid0(){
return '<div class="grid">'+vis().map(function(p){
return '<div class="card"><div class="thumb">'+(p.img?'<img src="'+esc(p.img)+'" alt="" style="width:100%;height:100%;object-fit:cover">':p.e)+'</div><div class="p-name">'+p.n+'</div><div class="me" style="margin-bottom:4px">'+CATS[p.c]+'</div>'+(p.d?'<div class="me" style="margin-bottom:6px">'+esc(p.d)+'</div>':'')+
'<div class="row"><span>আপনার কেনা দাম</span><b>'+tk(p.w)+'</b></div>'+
'<div class="row"><span>বাজারদর</span><b>'+tk(p.lo)+' – '+tk(p.hi)+'</b></div>'+'<div class="row"><span>প্রস্তাবিত দাম</span><b>'+tk(p.sug)+'</b></div>'+
'<div class="row"><span>স্টক</span><b>'+(p.st?bn(p.st)+' পিস':'নেই')+'</b></div>'+
'<button class="btn full" '+(p.st?'':'disabled')+' data-order="'+p.id+'">'+(p.st?'অর্ডার দিন':'স্টক শেষ')+'</button></div>'}).join("")+'</div>';
}
function ord(){
if(!O.length)return '<div class="empty">এখনও কোনো অর্ডার নেই। “পণ্য ও অর্ডার” থেকে প্রথম অর্ডার দিন।</div>';
return O.slice().reverse().map(function(o){
var p=pname(o.pid),idx=STEPS.indexOf(o.st);
var bar=o.st=="returned"?'':'<div class="steps">'+STEPS.map(function(s,i){return '<i class="'+(i<=idx?'f':'')+'"></i>'}).join("")+'</div>';
var adv='';
return '<div class="card ord"><div class="ord-h"><b>অর্ডার #'+bn(o.id)+'</b><span class="tag s-'+o.st+'">'+LBL[o.st]+'</span></div>'+bar+
'<div class="row"><span>পণ্য</span><b>'+p.n+' × '+bn(o.q)+'</b></div>'+
'<div class="row"><span>কাস্টমার</span><b>'+esc(o.cust)+', '+esc(o.ad)+'</b></div>'+
'<div class="row"><span>মোবাইল</span><b>'+bn(esc(o.ph))+'</b></div>'+
'<div class="row"><span>ক্যাশ কালেক্ট হবে</span><b>'+tk(o.price*o.q+DEL)+'</b></div>'+
'<div class="row"><span>আপনার লাভ</span><b>'+tk(profit(o))+(o.st=="delivered"?' (জমা হয়েছে)':' (ডেলিভারির পর)')+'</b></div>'+
'<div class="row"><span>ট্র্যাকিং</span><b>'+(o.trk||'কুরিয়ারে দেওয়ার পর আসবে')+'</b></div>'+
(adv?'<div style="margin-top:10px">'+adv+'</div>':'')+'</div>'}).join("");
}
function wal(){
var pend=O.filter(function(o){return o.st!="delivered"&&o.st!="returned"}).reduce(function(s,o){return s+profit(o)},0);
var h='<div class="grid" style="margin-bottom:14px">'+
'<div class="card"><div class="me">মোট আয় (ডেলিভারড)</div><b style="font-size:22px">'+tk(earned())+'</b></div>'+
'<div class="card"><div class="me">অপেক্ষমাণ লাভ</div><b style="font-size:22px">'+tk(pend)+'</b></div>'+
'<div class="card"><div class="me">উইথড্র করা যাবে</div><b style="font-size:22px">'+tk(avail())+'</b></div></div>';
h+='<div class="card" style="max-width:460px;margin-bottom:14px"><b>উইথড্রর অনুরোধ</b>'+
'<label>মাধ্যম</label><select id="w-m"><option>বিকাশ</option><option>নগদ</option><option>রকেট</option></select>'+
'<label>মোবাইল নম্বর</label><input id="w-n" inputmode="numeric" placeholder="01XXXXXXXXX" value="'+esc(PR.pay)+'">'+
'<label>পরিমাণ (সর্বনিম্ন ৳১০০)</label><input id="w-a" type="number" min="100">'+
'<div class="calc" id="w-pv">প্রতি উইথড্রতে সেন্ড মানি চার্জ ৳৫ কাটা হবে। পরিমাণ লিখলে এখানে দেখাবে আপনি কত পাবেন।</div><div class="err" id="w-err"></div><button class="btn full" id="w-ok">উইথড্র করুন</button></div>';
h+='<b>উইথড্রর ইতিহাস</b>';
if(!W.length)h+='<div class="empty">এখনও কোনো উইথড্র নেই।</div>';
else h+='<div class="tbl">'+W.slice().reverse().map(function(w){return '<div class="card" style="margin-top:8px"><div class="ord-h"><b>'+tk(w.amt)+' → '+w.m+' '+bn(w.n)+'</b><span class="tag '+(w.st=="paid"?'s-delivered':'s-new')+'">'+(w.st=="paid"?'পেইড':'পেন্ডিং')+'</span></div><div class="me">আপনি পাবেন '+tk(w.amt-FEE)+' (চার্জ '+tk(FEE)+' বাদে)। '+(w.st=="paid"?'টাকা পাঠানো হয়েছে।':w.d)+'</div></div>'}).join("")+'</div>';
return h;
}
var PR={id:"R-0042",nm:"রহিম উদ্দিন",ph:"01712345678",fb:"",ad:"",pay:"",join:"১২ নভেম্বর ২০২৬"};
function pro(){var d=O.filter(function(o){return o.st=="delivered"}).length;
return '<div class="card" style="max-width:520px"><div class="ord-h"><div><b style="font-size:19px">'+esc(PR.nm)+'</b><div class="me">রিসেলার আইডি: <b>'+PR.id+'</b></div></div><span class="tag s-delivered">অনুমোদিত</span></div>'+
'<div class="two" style="margin-top:12px"><div class="calc" style="margin:0">মোট অর্ডার<br><b>'+bn(O.length)+'</b></div><div class="calc" style="margin:0">ডেলিভারড<br><b>'+bn(d)+'</b></div></div>'+
'<div class="me" style="margin-top:8px">যোগ দিয়েছেন: '+PR.join+'</div>'+
'<label>পুরো নাম</label><input id="p-nm" value="'+esc(PR.nm)+'">'+
'<label>মোবাইল নম্বর (লগইন নম্বর, বদলানো যাবে না)</label><input value="'+esc(PR.ph)+'" readonly>'+
'<label>ফেসবুক পেজ বা প্রোফাইলের লিংক</label><input id="p-fb" value="'+esc(PR.fb)+'" placeholder="facebook.com/...">'+
'<label>জেলা ও ঠিকানা</label><input id="p-ad" value="'+esc(PR.ad)+'">'+
'<label>উইথড্রের বিকাশ/নগদ নম্বর</label><input id="p-pay" inputmode="numeric" value="'+esc(PR.pay)+'" placeholder="01XXXXXXXXX">'+
'<div class="err" id="p-err"></div><button class="btn full" id="p-save">প্রোফাইল সেভ করুন</button>'+
'<div class="note" style="margin:12px 0 0">অ্যাডমিন এই আইডি দিয়ে আপনাকে খুঁজে পাবেন। আপনার প্রতিটা অর্ডার ও উইথড্রে এই আইডি যুক্ত থাকবে।</div></div>';}
var FEE=5;
document.addEventListener("input",function(ev){if(ev.target.id=="w-a"){var a=+ev.target.value,p=document.getElementById("w-pv");p.innerHTML=a>=100?'আপনার ব্যালেন্স থেকে <b>'+tk(a)+'</b> কাটবে, সেন্ড মানি চার্জ '+tk(FEE)+' বাদে আপনি পাবেন <b>'+tk(a-FEE)+'</b>।':'সর্বনিম্ন ৳১০০ তোলা যাবে।'}});
function calc(){
var p=sel,q=+document.getElementById("f-qty").value||0,pr=+document.getElementById("f-price").value||0;
var pf=(pr-p.w)*q;var st=pr>p.hi?'<br><b style="color:var(--red)">বাজারের সর্বোচ্চ দামের ('+tk(p.hi)+') বেশি। এ দামে কাস্টমার নেবে না, অর্ডারও নেওয়া হবে না।</b>':pr<p.lo?'<br><b style="color:var(--warn)">বাজারের চেয়ে কম, আপনার লাভ অযথা কমে যাচ্ছে।</b>':'<br><b style="color:var(--pri)">দাম বাজারের মধ্যে আছে।</b>';document.getElementById("mk").innerHTML='বাজারে এই পণ্য '+tk(p.lo)+' থেকে '+tk(p.hi)+' এ বিক্রি হয়। প্রস্তাবিত দাম '+tk(p.sug)+'.'+st;
document.getElementById("calc").innerHTML='কাস্টমার দেবে: <b>'+tk(pr*q+DEL)+'</b> (ডেলিভারি '+tk(DEL)+' সহ)<br>আপনার লাভ: <b>'+tk(pf)+'</b> <span class="me">(ডেলিভারির পর ওয়ালেটে জমা হবে)</span>';
}
function openOrder(id){
sel=pname(id);
document.getElementById("m-prod").textContent=sel.n+" · আপনার কেনা দাম "+tk(sel.w);
["f-name","f-phone","f-addr"].forEach(function(i){document.getElementById(i).value=""});
document.getElementById("f-qty").value=1;document.getElementById("f-qty").max=sel.st;
document.getElementById("f-price").value=sel.sug;
document.getElementById("o-err").textContent="";calc();
document.getElementById("m-order").className="modal on";
document.getElementById("f-name").focus();
}
function closeM(){document.getElementById("m-order").className="modal"}
function submitOrder(){
var n=document.getElementById("f-name").value.trim(),ph=document.getElementById("f-phone").value.trim(),
ad=document.getElementById("f-addr").value.trim(),q=+document.getElementById("f-qty").value,pr=+document.getElementById("f-price").value,e=document.getElementById("o-err");
if(!n||!ad){e.textContent="কাস্টমারের নাম ও ঠিকানা লিখুন।";return}
if(!/^01\d{9}$/.test(ph)){e.textContent="মোবাইল নম্বর ১১ ডিজিটের হতে হবে, যেমন 01712345678।";return}
if(!(q>=1)||q>sel.st){e.textContent="পরিমাণ ১ থেকে "+bn(sel.st)+" এর মধ্যে দিন।";return}
if(pr<=sel.w){e.textContent="বিক্রির দাম আপনার কেনা দামের ("+tk(sel.w)+") বেশি হতে হবে।";return}
if(pr>sel.hi){e.textContent="বাজারের সর্বোচ্চ দাম "+tk(sel.hi)+"। এর বেশি দামে অর্ডার দেওয়া যাবে না।";return}
sel.st-=q;
O.push({id:nextId++,pid:sel.id,q:q,cust:n,ph:ph,ad:ad,price:pr,st:"new",trk:""});
closeM();tab="ord";render();toast("অর্ডার #"+bn(nextId-1)+" নেওয়া হয়েছে");
}
function withdraw(){
var m=document.getElementById("w-m").value,n=document.getElementById("w-n").value.trim(),a=+document.getElementById("w-a").value,e=document.getElementById("w-err");
if(!/^01\d{9}$/.test(n)){e.textContent="সঠিক মোবাইল নম্বর দিন।";return}
if(a<100){e.textContent="সর্বনিম্ন উইথড্র ৳১০০।";return}
if(a>avail()){e.textContent="আপনার ব্যালেন্সে "+tk(avail())+" আছে, এর বেশি তোলা যাবে না।";return}
W.push({id:W.length+1,amt:a,m:m,n:n,st:"pending",d:"অনুরোধ করা হয়েছে, অ্যাডমিন অনুমোদনের অপেক্ষায়"});
render();toast("উইথড্রর অনুরোধ জমা হয়েছে");
}
document.addEventListener("click",function(ev){
var t=ev.target;
if(t.dataset.t){tab=t.dataset.t;render()}
else if(t.dataset.order)openOrder(+t.dataset.order);
else if(t.id=="o-cancel")closeM();
else if(t.id=="o-ok")submitOrder();
else if(t.id=="w-ok")withdraw();
});
document.addEventListener("click",function(ev){var t=ev.target,e=document.getElementById("l-err");
if(t.id=="l-go"){var ph=document.getElementById("l-ph").value.trim();
if(document.getElementById("l-otp").style.display!="block"){if(!/^01\d{9}$/.test(ph)){e.textContent="সঠিক ১১ ডিজিটের নম্বর দিন।";return}document.getElementById("l-otp").style.display="block";e.textContent="";t.textContent="লগইন করুন";toast("কোড পাঠানো হয়েছে (ডেমো)")}
else if(document.getElementById("l-code").value.trim()!="1234"){e.textContent="কোড ভুল। ডেমোতে কোড ১২৩৪।"}
else{PR.ph=ph;document.getElementById("who").textContent="স্বাগতম, "+bn(ph);document.getElementById("m-login").className="modal"}}
else if(t.id=="l-g"){document.getElementById("who").textContent="স্বাগতম, রহিম (গুগল)";document.getElementById("m-login").className="modal";toast("ডেমো: আসল সিস্টেমে গুগল অ্যাকাউন্ট যাচাই হবে")}});
document.addEventListener("click",function(ev){if(ev.target.id!="p-save")return;
var nm=document.getElementById("p-nm").value.trim(),pay=document.getElementById("p-pay").value.trim(),e=document.getElementById("p-err");
if(!nm){e.textContent="নাম লিখুন।";return}
if(pay&&!/^01\d{9}$/.test(pay)){e.textContent="বিকাশ/নগদ নম্বর ১১ ডিজিটের হতে হবে।";return}
PR.nm=nm;PR.fb=document.getElementById("p-fb").value.trim();PR.ad=document.getElementById("p-ad").value.trim();PR.pay=pay;
document.getElementById("who").textContent="স্বাগতম, "+nm+" ("+PR.id+")";render();toast("প্রোফাইল সেভ হয়েছে");});
document.addEventListener("input",function(ev){if(sel&&(ev.target.id=="f-qty"||ev.target.id=="f-price"))calc()});
render();
</script>
</body>
</html>
