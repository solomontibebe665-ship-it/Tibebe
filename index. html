<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>IPC Cleaning Supervision</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root{--n:#0a3281;--d:#0e1f45;--o:#e8a21a;--r:#c62828;--g:#1b7f50;--bg:#f2f5fb;--l:#dbe4f6;--m:#5b6785}
*{box-sizing:border-box}
body{margin:0;font:15px/1.45 system-ui,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--d);padding-bottom:calc(80px + env(safe-area-inset-bottom))}
header{background:linear-gradient(135deg,var(--n),var(--d));color:#fff;padding:16px;border-radius:0 0 20px 20px}
header small{opacity:.85;display:block}header h1{margin:4px 0 0;font-size:21px}
main{padding:12px;max-width:620px;margin:auto}
h2{font-size:16px;margin:18px 4px 8px}
.c{background:#fff;border-radius:14px;padding:12px;margin:8px 0;box-shadow:0 1px 4px #0e1f4518}
.g{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.s{background:#fff;border-radius:14px;padding:12px;color:var(--m);font-size:13px;box-shadow:0 1px 4px #0e1f4518}
.s b{display:block;font-size:26px;color:var(--d)}
.dep{border:0;border-left:5px solid var(--l);text-align:left;font:inherit;color:inherit;margin:0;font-weight:600}
.dep small{display:block;font-weight:400;color:var(--m)}
input,select,textarea{width:100%;font:inherit;padding:11px;border:1px solid #bac7e2;border-radius:10px;background:#fff;color:var(--d);margin:4px 0 8px}
textarea{min-height:70px}label{font-weight:700;font-size:13px;color:var(--m)}
.btn{width:100%;border:0;border-radius:12px;padding:13px;font:inherit;font-weight:700;background:var(--n);color:#fff;margin:5px 0}
.btn.o{background:var(--o);color:#161616}.btn.w{background:#fff;color:var(--n);border:1px solid var(--n)}.btn.x{background:#fff;color:var(--r);border:1px solid var(--r)}
.yn,.row{display:flex;gap:7px}.row>*{flex:1;min-width:0}
.yn{margin-top:8px}.yn button{flex:1;padding:10px;border-radius:10px;border:1px solid #bac7e2;background:#fff;font:inherit;font-weight:700;color:var(--d)}
.yn .Yes.on{background:var(--g);color:#fff}.yn .No.on{background:var(--r);color:#fff}.yn .NA.on{background:var(--m);color:#fff}
.bar{height:9px;background:var(--l);border-radius:6px;overflow:hidden;margin-top:6px}.bar i{display:block;height:100%}
.tag{float:right;color:#fff;border-radius:12px;padding:2px 9px;font-size:12px;font-weight:700;margin-left:6px}
.t{display:flex;gap:10px;align-items:flex-start;padding:8px 0;border-bottom:1px solid var(--l)}.t input{width:22px;height:22px;margin:0;flex:none}
.t.ok span{text-decoration:line-through;color:var(--m)}
details summary{font-weight:700;color:var(--n)}
pre{white-space:pre-wrap;word-break:break-word;font:12px/1.5 ui-monospace,monospace;margin:0}
nav{position:fixed;bottom:0;left:0;right:0;display:flex;background:#fff;border-top:1px solid var(--l);padding-bottom:env(safe-area-inset-bottom)}
nav button{flex:1;border:0;background:none;font:inherit;font-size:12px;color:var(--m);padding:8px 0}
nav button span{display:block;font-size:20px}nav button.on{color:var(--n);font-weight:800;box-shadow:inset 0 3px var(--o)}
#toast{position:fixed;left:50%;transform:translateX(-50%);bottom:90px;background:var(--d);color:#fff;padding:10px 16px;border-radius:20px;display:none;width:max-content;max-width:90%}
@media print{header,nav,.np,#toast{display:none!important}}
</style></head><body>
<header><small id="fac"></small><h1 id="ttl"></h1><small id="sub"></small></header>
<main id="app"></main><nav id="nav"></nav><div id="toast"></div>
<script>
const $=i=>document.getElementById(i),tg=window.Telegram&&Telegram.WebApp;
const p=n=>String(n).padStart(2,'0'),iso=d=>d.getFullYear()+'-'+p(d.getMonth()+1)+'-'+p(d.getDate()),today=()=>iso(new Date());
const addD=(s,n)=>{const d=new Date(s+'T00:00:00');d.setDate(d.getDate()+n);return iso(d)};
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const avg=a=>a.length?a.reduce((x,y)=>x+y,0)/a.length:null,pc=v=>v==null?'–':Math.round(v*20)+'%';
const col=v=>v==null?'#8a94a8':v>=4?'var(--g)':v>=3?'#a97800':'var(--r)';
const G=['Floor clean','Surfaces and furniture wiped','Dustbins emptied and cleaned','Waste segregated correctly','Soap and water or hand rub available','Cleaning materials available','Cleaner using proper PPE'];
const TOIL=['Toilet and floor clean','No bad odour','Handwashing water and soap available','Dustbin emptied','Cleaner using proper PPE'];
const SPECIAL={'Toilets and bathrooms':TOIL,'Cafeteria-side toilet':TOIL,
'Wards: bed making':['Beds made properly','Clean linen used','Dirty linen removed safely'],
'Linen area':['Clean and dirty linen separated','Linen handled safely','Area clean','Cleaner using proper PPE'],
'Incinerator area':['Area clean','No scattered waste or sharps','Waste stored safely','Cleaner using proper PPE'],
'Corridor: Block 1':['Floor clean and dry','Walls and handrails clean','Dustbins emptied','Cleaner using proper PPE'],
'Corridor: Block 2':['Floor clean and dry','Walls and handrails clean','Dustbins emptied','Cleaner using proper PPE']};
const DEPS=['Emergency Department','Adult OPD','Card room','Labor and Delivery','Post-natal','NICU','Pediatric Ward','Gynecology Ward','Wards: bed making','Laboratory','Pharmacy','TMD','Linen area','Waiting areas','Offices','Corridor: Block 1','Corridor: Block 2','Toilets and bathrooms','Cafeteria-side toilet','Incinerator area'];
const SCH=[['08:00','Receive handover from night duty cleaner'],['08:15','Supervise bed making in wards'],['08:45','Move to linen area and note problems'],['09:00','Linen handling; Card room, Adult OPD, cafeteria toilet, offices, TMD, incinerator, lab'],['10:00','Corridors: Block 2, Post-natal, Block 1'],['10:30','Tea break'],['11:00','Confirm cleaners are back; general cleaning and dustbins'],['11:30','Follow-up rounds'],['13:00','Lunch'],['14:00','Confirm staff availability; check Adult OPD lunchtime cleaning'],['14:30','Office work and next week plan'],['15:30','Prepare for final round'],['16:00','Final check of all work areas']];
const KEY='ipc2';let db={};
try{db=JSON.parse(localStorage.getItem(KEY))||{}}catch{}
function init(){db.fac=db.fac||'Bushulo MNCH Specialty Center';db.au=(db.au||[]).filter(x=>!x.d);db.ac=(db.ac||[]).filter(x=>!x.d);db.list=db.list||[...DEPS];db.tick=db.tick||{};db.draft=db.draft||{};db.aud=db.aud||''}
init();
let warned=0;const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(db))}catch{if(!warned++)alertT('Storage is unavailable. Records will be lost on closing.')}};
let tt;function alertT(m){const e=$('toast');e.textContent=m;e.style.display='block';clearTimeout(tt);tt=setTimeout(()=>e.style.display='none',3000)}
const S={tab:'home',dep:null,date:today(),per:1,end:today()};
const items=d=>SPECIAL[d]||G;
const rec=(d,dt)=>db.au.filter(a=>a.dep===d&&a.date===dt&&a.lvl==='Daily').sort((a,b)=>b.ts-a.ts)[0];
const late=x=>x.st!=='Verified'&&x.st!=='Completed'&&x.dl&&x.dl<today();
const opts=(a,v)=>a.map(x=>`<option ${x===v?'selected':''}>${esc(x)}</option>`).join('');
function home(){const t=today(),r=db.list.map(d=>rec(d,t)).filter(Boolean),open=db.ac.filter(x=>x.st!=='Verified'),tk=db.tick[t]||[];
return `<div class=g><div class=s>Audited today<b>${r.length}/${db.list.length}</b></div><div class=s>Today's score<b style="color:${col(avg(r.map(a=>a.sc)))}">${pc(avg(r.map(a=>a.sc)))}</b></div><div class=s>Open gaps<b>${open.length}</b></div><div class=s>Overdue<b style="color:var(--r)">${db.ac.filter(late).length}</b></div></div>
<button class="btn o" onclick="go('audit')">Start department audit</button>
<h2>Today's schedule (${tk.length}/${SCH.length})</h2><div class=c>${SCH.map((s,i)=>`<label class="t ${tk.includes(i)?'ok':''}"><input type=checkbox ${tk.includes(i)?'checked':''} onchange="tick(${i})"><span><b>${s[0]}</b> ${s[1]}</span></label>`).join('')}</div>`}
function tick(i){const t=today(),a=db.tick[t]||[];db.tick[t]=a.includes(i)?a.filter(x=>x!==i):[...a,i];save();draw()}
const dkey=()=>S.date+'|'+S.dep;
function draft(){const r=rec(S.dep,S.date);return db.draft[dkey()]||(r?{a:{...r.a},cl:r.cl||'',note:r.note,resp:r.resp,dl:r.dl,act:r.act,aud:r.aud}:{a:{},cl:'',note:'',resp:'',dl:addD(S.date,1),act:'',aud:db.aud})}
function set(k,v){const d=draft();d[k]=v;db.draft[dkey()]=d;save()}
function audit(){if(!S.dep)return `<label>Audit date</label><input type=date value="${S.date}" max="${today()}" onchange="S.date=this.value||today();draw()"><div class=g>${db.list.map((d,i)=>{const r=rec(d,S.date);return `<button class="c dep" style="border-color:${r?col(r.sc):'var(--l)'}" onclick="openD(${i})">${esc(d)}<small>${r?'✔ '+pc(r.sc):db.draft[S.date+'|'+d]?'Draft':'Not audited'}</small></button>`}).join('')}</div>`;
const d=draft(),it=items(S.dep),n=it.filter(q=>d.a[q]).length;
return `<button class="btn w" onclick="S.dep=null;draw()">← All departments</button><h2>${esc(S.dep)} • ${S.date}</h2><label>Supervisor</label><input value="${esc(d.aud)}" oninput="set('aud',this.value)" placeholder="Your name"><label>Cleaner on duty</label><input value="${esc(d.cl)}" oninput="set('cl',this.value)" placeholder="Cleaner name">
<b>${n}/${it.length} answered</b><div class=bar><i style="width:${n/it.length*100}%;background:var(--o)"></i></div>
${it.map((q,i)=>`<div class=c>${esc(q)}<div class=yn>${['Yes','No','N/A'].map(v=>`<button class="${v.replace('/','')} ${d.a[q]===v?'on':''}" onclick="ans(${i},'${v}')">${v}</button>`).join('')}</div></div>`).join('')}
<label>Problems observed</label><textarea oninput="set('note',this.value)">${esc(d.note)}</textarea><label>Action to be taken</label><textarea oninput="set('act',this.value)">${esc(d.act)}</textarea><div class=row><div><label>Responsible person</label><input value="${esc(d.resp)}" oninput="set('resp',this.value)"></div><div><label>Follow-up date</label><input type=date value="${d.dl||''}" onchange="set('dl',this.value)"></div></div><button class="btn o" onclick="saveAud()">Save audit</button><small>Do not enter patient names.</small>`}
function openD(i){S.dep=db.list[i];draw();scrollTo(0,0)}
function ans(i,v){const d=draft(),q=items(S.dep)[i];d.a[q]=v;set('a',d.a);draw()}
function saveAud(){const d=draft(),it=items(S.dep),left=it.filter(q=>!d.a[q]).length;if(!d.aud.trim())return alertT('Enter the supervisor name');if(left)return alertT(left+' item(s) not answered');
const y=it.filter(q=>d.a[q]==='Yes').length,no=it.filter(q=>d.a[q]==='No');if(!(y+no.length))return alertT('All items are N/A. Answer at least one Yes or No');
const old=rec(S.dep,S.date),id=old?old.id:uid(),sc=y/(y+no.length)*5;
const r={id,ts:Date.now(),lvl:'Daily',dep:S.dep,date:S.date,aud:d.aud.trim(),cl:d.cl,a:d.a,sc,auto:sc,posN:y,gapN:no.length,gaps:no,note:d.note,act:d.act,resp:d.resp,dl:d.dl,pos:old?old.pos||'':'',st:'Open'};
db.au=db.au.filter(a=>a.id!==id).concat(r);
db.ac=db.ac.filter(x=>x.src!==id||x.st!=='Not Started'||no.includes(x.prob));
no.forEach(q=>{let x=db.ac.find(c=>c.src===id&&c.prob===q);if(!x){x={id:uid(),src:id,prob:q,dep:S.dep,date:S.date,st:'Not Started'};db.ac.push(x)}else if(x.st!=='Not Started')x.st='In Progress';x.act=d.act||'Correct and re-check';x.resp=d.resp;x.dl=d.dl;x.pr=/soap|water|sharps|handwashing/i.test(q)?'Critical':'Medium'});
db.aud=r.aud;delete db.draft[dkey()];S.dep=null;save();draw();scrollTo(0,0);alertT('Saved: '+r.dep+' '+pc(sc))}
function gaps(){const open=db.ac.filter(x=>x.st!=='Verified').sort((a,b)=>late(b)-late(a)||(b.pr==='Critical')-(a.pr==='Critical')),done=db.ac.filter(x=>x.st==='Verified');
const card=x=>`<div class=c>${x.pr==='Critical'?'<span class=tag style="background:var(--r)">Critical</span>':''}${late(x)?'<span class=tag style="background:#b35c00">Overdue</span>':''}<b>${esc(x.prob)}</b><br>${esc(x.dep)}<br><small>Found ${x.date} • Due ${x.dl||'–'} • ${esc(x.resp||'No responsible person')}<br>Action: ${esc(x.act)}</small><label><br>Status</label><select onchange="status('${x.id}',this.value)">${opts(['Not Started','In Progress','Completed','Verified'],x.st)}</select></div>`;
return (open.map(card).join('')||'<div class=c>No open gaps. Items answered “No” in an audit appear here.</div>')+(done.length?`<details class=c><summary>Verified (${done.length})</summary>${done.map(card).join('')}</details>`:'')}
function status(id,v){const x=db.ac.find(a=>a.id===id);x.st=v;x.vd=v==='Verified'?today():'';save();draw()}
function text(){const f=addD(S.end,1-S.per),a=db.au.filter(x=>x.date>=f&&x.date<=S.end&&x.sc!=null),ids=a.map(x=>x.id),g=db.ac.filter(x=>x.st!=='Verified'||ids.includes(x.src));
let t=db.fac+'\nIPC CLEANING SUPERVISION REPORT\n'+(S.per==1?'Date: '+S.end:'Period: '+f+' to '+S.end)+'\n\nOverall score: '+pc(avg(a.map(x=>x.sc)))+'\nAudits done: '+a.length+'\n\nDEPARTMENT SCORES';
const names=[...new Set(a.map(x=>x.dep))];names.forEach(n=>{const l=a.filter(x=>x.dep===n);t+='\n• '+n+': '+pc(avg(l.map(x=>x.sc)))});if(!names.length)t+='\nNo audits in this period.';
t+='\n\nFINDINGS';let any=0;a.sort((x,y)=>x.date<y.date?-1:1).forEach(x=>{if(!x.gaps.length&&!x.note)return;any=1;t+='\n'+x.date+' '+x.dep+(x.cl?' (cleaner: '+x.cl+')':'');x.gaps.forEach(q=>t+='\n  - Gap: '+q);if(x.note)t+='\n  - Observed: '+x.note;if(x.act)t+='\n  - Action: '+x.act});if(!any)t+='\nNone recorded.';
t+='\n\nOPEN GAPS (all dates)';const op=g.filter(x=>x.st!=='Verified');op.forEach(x=>t+='\n• '+x.dep+': '+x.prob+' ['+x.st+', due '+(x.dl||'–')+']');if(!op.length)t+='\nNone.';
if(S.per==1){const m=db.list.filter(n=>!names.includes(n));t+='\n\nNOT AUDITED: '+(m.join(', ')||'None')}
return t+'\n\nPrepared by: '+(db.aud||'________')+'\nSignature: ________'}
function report(){return `<div class="np"><div class=row>${[[1,'Daily'],[7,'Weekly'],[30,'Monthly']].map(([n,l])=>`<button class="btn ${S.per==n?'':'w'}" onclick="S.per=${n};draw()">${l}</button>`).join('')}</div><label>Report ending date</label><input type=date value="${S.end}" onchange="S.end=this.value||today();draw()"></div><div class=c><pre id=rt>${esc(text())}</pre></div><button class="btn o np" onclick="copy($('rt').textContent)">Copy report</button>${tg&&tg.initData?'':'<button class="btn w np" onclick="print()">Print / Save PDF</button>'}`}
async function copy(t){try{await navigator.clipboard.writeText(t);alertT('Copied. Paste it in Telegram or Word.')}catch{alertT('Press and hold the text to copy')}}
function setup(){return `<div class=c><label>Facility name</label><input value="${esc(db.fac)}" onchange="db.fac=this.value.trim()||db.fac;save();draw()"><label>Supervisor name</label><input value="${esc(db.aud)}" onchange="db.aud=this.value.trim();save()"></div>
<details class=c><summary>Departments (${db.list.length})</summary><input id=nd placeholder="New department"><button class=btn onclick="addDep()">Add</button>${db.list.map((d,i)=>`<div class="t row"><span>${esc(d)}</span><button class="btn x" style="flex:0 0 90px;padding:6px" onclick="delDep(${i})">Remove</button></div>`).join('')}</details>
<details class=c><summary>Backup and restore</summary><button class=btn onclick="$('bk').value=JSON.stringify(db);copy($('bk').value)">Copy backup</button><textarea id=bk placeholder="Paste a backup here to restore"></textarea><button class="btn x" onclick="restore()">Restore</button></details>
<small>Records stay on this phone only. Back up every week.</small>`}
function addDep(){const n=$('nd').value.trim();if(!n||db.list.includes(n))return alertT('Enter a new name');db.list.push(n);save();draw()}
function delDep(i){if(confirmx('Remove '+db.list[i]+'? Saved records stay.',()=>{db.list.splice(i,1);save();draw()}));}
function confirmx(m,f){if(tg&&tg.initData&&tg.showConfirm)tg.showConfirm(m,ok=>ok&&f());else if(confirm(m))f()}
function restore(){let o;try{o=JSON.parse($('bk').value)}catch{return alertT('Invalid backup text')}if(!o||!Array.isArray(o.au)||!Array.isArray(o.ac))return alertT('This is not a backup of this app');confirmx('Replace all current records?',()=>{db=o;init();save();draw();alertT('Restored')})}
const T={home:['🏠','Home','Today at a glance'],audit:['✅','Audit','Daily cleaner supervision'],gaps:['⚠️','Gaps','Follow-up of problems'],report:['📄','Report','Ready to share'],setup:['⚙️','Settings','Facility and departments']};
const PG={home,audit,gaps,report,setup};
function draw(){const y=scrollY;$('fac').textContent=db.fac;$('ttl').textContent=T[S.tab][1]==='Home'?'IPC Cleaning Supervision':T[S.tab][1];$('sub').textContent=T[S.tab][2]+' • '+new Date().toDateString();
$('app').innerHTML=PG[S.tab]();$('nav').innerHTML=Object.entries(T).map(([k,v])=>`<button class="${k===S.tab?'on':''}" onclick="go('${k}')"><span>${v[0]}</span>${v[1]}</button>`).join('');scrollTo(0,y)}
function go(t){if(t===S.tab&&t==='audit')S.dep=null;if(t==='audit'&&S.tab!=='audit')S.date=today();if(t==='report'&&S.tab!=='report')S.end=today();S.tab=t;draw();scrollTo(0,0)}
if(tg){tg.ready();tg.expand();try{tg.setHeaderColor('#0a3281')}catch{}}
draw();
</script></body></html>
