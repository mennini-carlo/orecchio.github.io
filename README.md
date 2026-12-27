# orecchio.github.io
App v2
<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="robots" content="noindex">
<meta name="referrer" content="no-referrer">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src https: data:; connect-src https://api.spotify.com https://accounts.spotify.com https://ws.audioscrobbler.com https://api.listenbrainz.org; frame-src https://open.spotify.com; base-uri 'none'">
<title>Orecchio</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='7' fill='%2314213a'/%3E%3Ccircle cx='16' cy='16' r='9' fill='none' stroke='%23ff7a50' stroke-width='4'/%3E%3C/svg%3E">
<style>
:root{--bg:#eef1f5;--card:#fff;--ink:#14213a;--soft:#56627a;--line:#d5dbe5;--acc:#c23a14;--on:#fff;color-scheme:light dark}
@media(prefers-color-scheme:dark){:root{--bg:#0f1727;--card:#19233a;--ink:#edf1f8;--soft:#a3afc5;--line:#2c3854;--acc:#ff8a63;--on:#14213a}}
*{box-sizing:border-box}
[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 "Avenir Next",Avenir,"Segoe UI",Roboto,sans-serif;padding-bottom:calc(84px + env(safe-area-inset-bottom))}
main{max-width:720px;margin:0 auto;padding:22px 16px}
h1{font-size:30px;line-height:1.1;margin:0 0 6px;letter-spacing:-.02em;text-wrap:balance}
h2{font-size:18px;margin:30px 0 10px}
p{margin:0 0 12px}.soft{color:var(--soft)}.small{font-size:14px}
a{color:var(--acc)}
button,.btn{font:inherit;font-weight:600;min-height:44px;padding:9px 16px;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer;text-decoration:none;display:inline-flex;align-items:center;justify-content:center}
button.pri{background:var(--acc);border-color:var(--acc);color:var(--on)}
button:disabled{opacity:.55;cursor:default}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin:14px 0}
label{display:block;font-weight:600;margin:16px 0 5px}
label.chk{display:flex;gap:10px;align-items:center;font-weight:500;margin:0;min-height:44px}
input[type=text]{font:inherit;width:100%;min-height:46px;padding:9px 12px;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink)}
input[type=checkbox]{width:20px;height:20px;accent-color:var(--acc)}
ol.steps{padding-left:22px}ol.steps li{margin-bottom:10px}
code{background:var(--card);border:1px solid var(--line);border-radius:6px;padding:2px 6px;word-break:break-all;font-size:14px}
ul.list{list-style:none;margin:0;padding:0}
.item{display:grid;grid-template-columns:72px 1fr;gap:2px 14px;padding:14px 0;border-top:1px solid var(--line)}
.item:first-child{border-top:0}
.cov{width:72px;height:72px;border-radius:6px;object-fit:cover;background:var(--line);display:block}
.t{font-weight:700;overflow-wrap:anywhere}.why{font-size:14px;color:var(--soft);margin-top:4px;overflow-wrap:anywhere}
.acts{grid-column:1/-1;display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
.acts button,.acts .btn{padding:6px 13px;font-size:14px}
.new{display:inline-block;background:var(--acc);color:var(--on);font-size:12px;font-weight:700;border-radius:5px;padding:1px 7px;margin-right:6px}
iframe{grid-column:1/-1;border:0;width:100%;height:80px;border-radius:12px;margin-top:8px}
.bar{display:grid;grid-template-columns:minmax(0,1fr) 44px;gap:0 10px;padding:7px 0}
.bar i{grid-column:1/-1;display:block;height:5px;border-radius:3px;background:var(--acc)}
.bar b{text-align:right;font-variant-numeric:tabular-nums}
#msg{position:sticky;top:0;z-index:2;background:var(--ink);color:var(--bg);padding:10px 16px;text-align:center;font-size:15px}
#msg.err{background:#a3211a;color:#fff}
nav{position:fixed;inset:auto 0 0;background:var(--card);border-top:1px solid var(--line);padding-bottom:env(safe-area-inset-bottom);display:flex;justify-content:center;z-index:3}
nav button{flex:1;max-width:180px;border:0;border-radius:0;background:none;min-height:60px;padding:6px 2px;color:var(--soft);font-size:14px;border-top:3px solid transparent}
nav button[aria-current=page]{color:var(--ink);border-top-color:var(--acc)}
nav span{background:var(--acc);color:var(--on);border-radius:9px;padding:0 7px;margin-left:5px;font-size:12px}
</style>
</head>
<body>
<div id="msg" role="status" hidden></div>
<main id="app"></main>
<nav id="nav" aria-label="Sezioni" hidden></nav>
<script>
"use strict";
/* ---------- archivio locale ---------- */
const $=s=>document.querySelector(s);
const ls={get(k){try{return JSON.parse(localStorage.getItem("orecchio."+k))}catch{return null}},set(k,v){localStorage.setItem("orecchio."+k,JSON.stringify(v))},del(k){localStorage.removeItem("orecchio."+k)}};
const dbp=new Promise((ok,no)=>{const r=indexedDB.open("orecchio",1);r.onupgradeneeded=()=>r.result.createObjectStore("kv");r.onsuccess=()=>ok(r.result);r.onerror=()=>no(r.error)});
const dbGet=async k=>{const d=await dbp;return new Promise((ok,no)=>{const r=d.transaction("kv").objectStore("kv").get(k);r.onsuccess=()=>ok(r.result);r.onerror=()=>no(r.error)})};
const dbSet=async(k,v)=>{const d=await dbp;return new Promise((ok,no)=>{const t=d.transaction("kv","readwrite");t.objectStore("kv").put(v,k);t.oncomplete=()=>ok();t.onerror=()=>no(t.error)})};
const dbClear=async()=>{const d=await dbp;return new Promise(ok=>{const t=d.transaction("kv","readwrite");t.objectStore("kv").clear();t.oncomplete=()=>ok()})};

/* ---------- utilità ---------- */
const DAY=864e5,esc=s=>String(s??"").replace(/[&<>"']/g,c=>"&#"+c.charCodeAt(0)+";");
const url=u=>/^https:\/\//.test(u||"")?esc(u):"";
const wait=ms=>new Promise(r=>setTimeout(r,ms));
const EXTRA="feat|ft|with|remaster|version|versione|edit|mono|stereo|live|mix|deluxe|bonus|from|dal";
function norm(s){
  s=String(s||"").toLowerCase().normalize("NFD").replace(/\p{M}/gu,"");
  const base=s.replace(new RegExp("[([][^)\\]]*\\b("+EXTRA+")\\w*[^)\\]]*[)\\]]","g"),"").replace(new RegExp(" - .*\\b("+EXTRA+")\\w*.*$"),"").replace(/\s(feat|ft)\.? .*$/,"");
  return (base.replace(/&/g," and ").replace(/[^\p{L}\p{N}]+/gu,"")||s.trim());
}
const key=(a,t)=>norm(a)+"|"+norm(t);
const isoDay=t=>{const d=new Date(t);return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")};
const itDate=d=>{const x=new Date(d+"T12:00");return isNaN(x)?d:x.toLocaleDateString("it-IT",{day:"numeric",month:"long"})};
async function pool(list,n,fn){let i=0;await Promise.all(Array.from({length:n},async()=>{while(i<list.length){const j=i++;await fn(list[j],j)}}))}
let msgT;function msg(t,err){clearTimeout(msgT);const m=$("#msg");m.hidden=!t;m.textContent=t||"";m.className=err?"err":"";if(err)msgT=setTimeout(()=>msg(""),12000)}

/* ---------- Spotify ---------- */
const REDIRECT=location.origin+location.pathname;
const SCOPES="user-library-read user-top-read user-follow-read playlist-read-private playlist-read-collaborative";
const b64=b=>btoa(String.fromCharCode(...new Uint8Array(b))).replace(/\+/g,"-").replace(/\//g,"_").replace(/=+$/,"");
async function login(){
  const v=b64(crypto.getRandomValues(new Uint8Array(64))),st=b64(crypto.getRandomValues(new Uint8Array(16)));
  const ch=b64(await crypto.subtle.digest("SHA-256",new TextEncoder().encode(v)));
  ls.set("pkce",{v,st});
  location.href="https://accounts.spotify.com/authorize?"+new URLSearchParams({client_id:S.cfg.cid,response_type:"code",redirect_uri:REDIRECT,scope:SCOPES,state:st,code_challenge_method:"S256",code_challenge:ch});
}
async function token(body){
  const r=await fetch("https://accounts.spotify.com/api/token",{method:"POST",body:new URLSearchParams({client_id:S.cfg.cid,...body})});
  const j=await r.json().catch(()=>({}));
  if(!r.ok){const e=new Error("Accesso a Spotify non riuscito: "+(j.error_description||j.error||r.status));e.denied=r.status===400;throw e}
  S.tok={a:j.access_token,r:j.refresh_token||S.tok?.r,x:Date.now()+(j.expires_in-60)*1000};ls.set("tok",S.tok);
}
let refreshing=null;
function refresh(){return refreshing??=token({grant_type:"refresh_token",refresh_token:S.tok.r}).catch(e=>{if(e.denied){S.tok=null;ls.del("tok");e=new Error("La sessione di Spotify è scaduta: accedi di nuovo.");e.fatal=true}throw e}).finally(()=>refreshing=null)}
let gate=Promise.resolve();
async function sp(path){
  for(let n=0;;n++){
    if(!S.tok){const e=new Error("Accedi di nuovo a Spotify.");e.fatal=true;throw e}
    if(Date.now()>S.tok.x)await refresh();
    const turn=gate;gate=gate.then(()=>wait(110));await turn;
    const r=await fetch(path.startsWith("https://api.spotify.com/")?path:"https://api.spotify.com/v1"+path,{headers:{Authorization:"Bearer "+S.tok.a}});
    if(r.ok)return r.json();
    if(r.status===401&&n<2){await refresh();continue}
    if(r.status===429){
      const s=+(r.headers.get("Retry-After")||5);
      if(s<=30&&n<4){await wait((s+1)*1000);continue}
      const e=new Error("Spotify ha raggiunto il limite di richieste. Riprova più tardi.");e.fatal=true;throw e;
    }
    if(r.status>=500&&n<2){await wait(1500);continue}
    const j=await r.json().catch(()=>({}));const e=new Error("Spotify: "+(j.error?.message||"errore "+r.status));e.status=r.status;throw e;
  }
}
async function pages(path,each,note){let u=path,n=0;while(u){const p=await sp(u);for(const x of p.items||[]){each(x);n++}note?.(n,p.total);u=p.next}}

/* ---------- Last.fm ---------- */
async function fm(params){
  const r=await fetch("https://ws.audioscrobbler.com/2.0/?"+new URLSearchParams({...params,api_key:S.cfg.fm,format:"json",autocorrect:"1"}));
  const j=await r.json().catch(()=>({error:-1,message:"risposta non valida"}));
  if(j.error===6)return {};
  if(j.error){const e=new Error([10,26].includes(j.error)?"La chiave Last.fm non è valida: controllala in Impostazioni.":"Last.fm: "+j.message);e.fatal=[10,26,29].includes(j.error);throw e}
  return j;
}
const arr=x=>Array.isArray(x)?x:x?[x]:[];

/* ---------- stato ---------- */
const S={cfg:ls.get("cfg")||{cid:"",fm:"",pl:true,onlyNew:false},tok:ls.get("tok"),lib:null,recs:null,rel:null,no:[],chk:{}};
let view="scopri",busy=false;

/* ---------- 1. libreria ---------- */
async function syncLibrary(){
  const T=new Map(),A=new Map();
  const add=(t,at,src)=>{
    if(!t||!t.id||(t.type&&t.type!=="track")||t.is_local)return;
    const o=T.get(t.id);if(o){if(src==="l")o.l=1;return}
    T.set(t.id,{id:t.id,n:t.name,a:(t.artists||[]).map(a=>({id:a.id,n:a.name})),at:Date.parse(at)||0,l:src==="l"?1:0});
  };
  await pages("/me/tracks?limit=50",x=>add(x.track||x.item,x.added_at,"l"),(n,t)=>msg("Leggo i brani che ti piacciono: "+n+" di "+t));
  if(S.cfg.pl){
    const me=await sp("/me"),pls=[];
    await pages("/me/playlists?limit=50",p=>{if(p&&p.owner?.id===me.id)pls.push(p)});
    for(let i=0;i<pls.length;i++){
      msg("Leggo le tue playlist: "+(i+1)+" di "+pls.length);
      try{await pages("/playlists/"+pls[i].id+"/items?limit=50",x=>add(x.item||x.track,x.added_at,"p"))}
      catch(e){if(e.fatal||![403,404].includes(e.status))throw e}
    }
  }
  const bump=(id,n,w,c)=>{if(!id)return;const o=A.get(id)||{id,n,w:0,c:0};o.w+=w;o.c+=c;A.set(id,o)};
  for(const t of T.values())t.a.forEach((a,i)=>bump(a.id,a.n,i?0.4:1,1));
  msg("Guardo che cosa ascolti di più");
  const top=[];
  for(const r of ["short_term","medium_term"]){
    const p=await sp("/me/top/tracks?limit=50&time_range="+r);
    (p.items||[]).forEach((t,i)=>{top.push({id:t.id,n:t.name,a:t.artists.map(a=>({id:a.id,n:a.name})),b:1.6-i/60});bump(t.artists[0]?.id,t.artists[0]?.name,2-i/40,0)});
  }
  let after="";
  do{const p=(await sp("/me/following?type=artist&limit=50"+(after&&"&after="+after))).artists;(p?.items||[]).forEach(a=>bump(a.id,a.name,3,0));after=p?.cursors?.after||""}while(after);
  S.lib={at:Date.now(),tracks:[...T.values()],artists:[...A.values()].sort((a,b)=>b.w-a.w),top};
  await dbSet("lib",S.lib);
}

/* ---------- 2. suggerimenti ---------- */
function seeds(n){
  const w=new Map(S.lib.artists.map(a=>[a.id,a.w])),m=new Map(),now=Date.now();
  for(const t of S.lib.tracks){if(!t.a[0])continue;
    const fresh=Math.max(0,1-(now-t.at)/(180*DAY));
    m.set(key(t.a[0].n,t.n),{n:t.n,a:t.a[0],s:.5+fresh*.6+Math.min(.5,Math.log1p(w.get(t.a[0].id)||0)/8)+t.l*.1});}
  for(const t of S.lib.top){if(!t.a[0])continue;const k=key(t.a[0].n,t.n),o=m.get(k)||{n:t.n,a:t.a[0],s:.5};o.s=Math.max(o.s,t.b);m.set(k,o)}
  // un po' di caso: a ogni aggiornamento cambiano i brani di partenza
  const L=[...m.values()].map(o=>({...o,r:o.s*(.45+Math.random())})).sort((a,b)=>b.r-a.r),per={},out=[];
  for(const o of L){if((per[o.a.id]=(per[o.a.id]||0)+1)>2)continue;out.push(o);if(out.length>=n)break}
  return out;
}
async function makeRecs(){
  const sd=seeds(45);if(!sd.length)throw new Error("Nella libreria non ho trovato brani da cui partire.");
  const have=new Set(),known=new Set(S.lib.artists.map(a=>norm(a.n))),no=new Set(S.no),C=new Map(),near=new Map();
  for(const t of [...S.lib.tracks,...S.lib.top])for(const a of t.a)have.add(key(a.n,t.n));
  const vote=(an,tn,sc,why)=>{const k=key(an,tn);if(have.has(k)||no.has(k))return;if(S.cfg.onlyNew&&known.has(norm(an)))return;
    const o=C.get(k)||{k,a:an,t:tn,s:0,why:{}};o.s+=sc;o.why[why]=(o.why[why]||0)+sc;C.set(k,o)};
  let done=0,fail=0,lastErr;
  await pool(sd,4,async s=>{
    try{
      const j=await fm({method:"track.getSimilar",artist:s.a.n,track:s.n,limit:"40"}),L=arr(j.similartracks?.track);
      if(L.length)for(const x of L)vote(x.artist?.name,x.name,(+x.match||.05)*s.s,"“"+s.n+"” di "+s.a.n);
      else for(const x of arr((await fm({method:"artist.getSimilar",artist:s.a.n,limit:"4"})).similarartists?.artist)){
        const tt=arr((await fm({method:"artist.getTopTracks",artist:x.name,limit:"3"})).toptracks?.track);
        tt.forEach((y,i)=>vote(x.name,y.name,(+x.match||.05)*s.s*(.5-i*.1),s.a.n));
      }
    }catch(e){if(e.fatal)throw e;fail++;lastErr=e}
    msg("Cerco brani affini: "+(++done)+" di "+sd.length);
  });
  if(fail===sd.length)throw lastErr;
  const per={},pick=[];
  for(const o of [...C.values()].sort((a,b)=>b.s-a.s)){
    const n=norm(o.a);if(!known.has(n))near.set(n,o.a);
    if(pick.length<45&&(per[n]=(per[n]||0)+1)<=2)pick.push(o);
  }
  const out=[],ids=new Set(S.lib.tracks.map(t=>t.id));
  for(const o of pick){
    if(out.length>=30)break;
    msg("Li cerco su Spotify: "+(out.length+1)+" di 30");
    let hit;
    try{const q=await sp("/search?type=track&limit=5&q="+encodeURIComponent('track:"'+o.t.replace(/"/g,"")+'" artist:"'+o.a.replace(/"/g,"")+'"'));
      hit=(q.tracks?.items||[]).find(t=>t&&norm(t.name)===norm(o.t)&&t.artists.some(a=>norm(a.name)===norm(o.a)));
    }catch(e){if(e.fatal&&!out.length)throw e;if(e.fatal)break;continue}
    if(!hit||ids.has(hit.id))continue;ids.add(hit.id);
    out.push({k:o.k,id:hit.id,t:hit.name,a:hit.artists.map(a=>a.name).join(", "),img:(hit.album?.images||[]).at(-2)?.url||hit.album?.images?.[0]?.url,why:Object.entries(o.why).sort((a,b)=>b[1]-a[1]).slice(0,2).map(x=>x[0]),n:Object.keys(o.why).length});
  }
  S.recs={at:Date.now(),items:out,near:[...near.values()].slice(0,250)};
  await dbSet("recs",S.recs);
}

/* ---------- 3. nuove uscite ---------- */
const KEEP=60;
async function checkReleases(){
  const old=S.rel?.items||[],M=new Map(old.map(r=>[r.k,r])),errs=[];
  const put=r=>{const o=M.get(r.k);M.set(r.k,o?{...o,...r,id:r.id||o.id,img:r.img||o.img,seen:o.seen,g:o.g==="lib"?"lib":r.g}:{...r,seen:false})};
  const min=isoDay(Date.now()-KEEP*DAY);
  msg("Controllo le nuove uscite");
  const mine=new Map(S.lib.artists.map(a=>[norm(a.n),a.n])),near=new Map((S.recs?.near||[]).map(n=>[norm(n),n]));
  try{
    const r=await fetch("https://api.listenbrainz.org/1/explore/fresh-releases/?days=14&sort=release_date&past=true&future=true");
    if(!r.ok)throw new Error("ListenBrainz non risponde ("+r.status+")");
    const j=await r.json();
    const all=[j,j.payload,j.payload?.releases,j.releases].find(Array.isArray);if(!all)throw new Error("ListenBrainz ha risposto in un formato inatteso");
    for(const x of all){
      const c=x.artist_credit_name||"",names=[c,...c.split(/ (?:feat\.?|ft\.?|with|vs\.?|x|&|e) |, /i)].map(norm);
      const hit=names.find(n=>mine.has(n)),nh=hit?null:names.find(n=>near.has(n));if(!hit&&!nh)continue;
      if(!/^\d{4}-\d\d-\d\d$/.test(x.release_date||""))continue;
      put({k:key(c,x.release_name),a:c,t:x.release_name,d:x.release_date,ty:x.release_group_primary_type||"",g:hit?"lib":"near",img:x.caa_id&&x.caa_release_mbid?"https://coverartarchive.org/release/"+x.caa_release_mbid+"/"+x.caa_id+"-250.jpg":""});
    }
  }catch(e){errs.push(e.message==="Failed to fetch"||e.name==="TypeError"?"ListenBrainz non è raggiungibile":e.message)}
  // Spotify: 40 artisti per volta, prima i più ascoltati e quelli non controllati da più tempo
  const now=Date.now(),pri=a=>a.w*Math.min(30,(now-(S.chk[a.id]||0))/DAY);
  const due=S.lib.artists.filter(a=>now-(S.chk[a.id]||0)>.8*DAY).sort((a,b)=>pri(b)-pri(a)).slice(0,40);
  try{for(let i=0;i<due.length;i++){
    msg("Controllo i tuoi artisti: "+(i+1)+" di "+due.length);
    try{for(const g of ["album","single"]){
      const p=await sp("/artists/"+due[i].id+"/albums?include_groups="+g+"&limit=5");
      for(const x of p.items||[]){if(!x||x.release_date_precision!=="day"||x.release_date<min)continue;
        const an=x.artists.map(a=>a.name).join(", ");
        put({k:key(x.artists[0].name,x.name),id:x.id,a:an,t:x.name,d:x.release_date,ty:x.album_type==="single"?"Single":x.album_type==="compilation"?"Raccolta":"Album",g:"lib",img:(x.images||[]).at(-2)?.url||x.images?.[0]?.url});}
    }}catch(e){if(e.fatal)throw e;if(e.status!==404)throw e}
    S.chk[due[i].id]=now;
  }}catch(e){errs.push(e.message)}
  S.rel={at:now,items:[...M.values()].filter(r=>r.d>=min).sort((a,b)=>a.d<b.d?1:-1)};
  await dbSet("rel",S.rel);await dbSet("chk",S.chk);
  if(errs.length)throw new Error("Controllo parziale: "+errs.join("; "));
}

/* ---------- esecuzione ---------- */
async function run(...jobs){
  if(busy)return;busy=true;draw();let bad;
  for(const j of jobs){try{await j();draw()}catch(e){bad=e;if(j===syncLibrary)break}}
  busy=false;draw();
  if(bad)msg(bad.name==="TypeError"&&/fetch|load|network/i.test(bad.message)?"Connessione non riuscita. Controlla la rete e riprova.":bad.message,true);else msg("");
}
function auto(){
  const j=[],n=Date.now();
  if(!S.lib||n-S.lib.at>7*DAY)j.push(syncLibrary);
  if(!S.recs||n-S.recs.at>7*DAY)j.push(makeRecs);
  if(!S.rel||isoDay(S.rel.at)!==isoDay(n))j.push(checkReleases);
  if(j.length)run(...j);
}

/* ---------- schermate ---------- */
const dis=()=>busy?" disabled":"";
const when=t=>t?"Aggiornato il "+new Date(t).toLocaleString("it-IT",{day:"numeric",month:"long",hour:"2-digit",minute:"2-digit"}):"";
const link=r=>r.id?"https://open.spotify.com/"+(r.ty!==undefined?"album":"track")+"/"+encodeURIComponent(r.id):"https://open.spotify.com/search/"+encodeURIComponent(r.a+" "+r.t);
const cover=u=>url(u)?`<img class="cov" src="${url(u)}" alt="" loading="lazy">`:`<div class="cov"></div>`;
const V={
  setup(){return `<h1>Orecchio</h1><p class="soft">Suggerimenti e nuove uscite a partire dalla tua libreria Spotify.</p>
  ${location.protocol==="file:"?`<p><b>Hai aperto il file direttamente.</b> Per accedere a Spotify la pagina deve stare su un indirizzo https: pubblicala, poi apri quell'indirizzo.</p>`:""}
  <ol class="steps"><li>Nella <a href="https://developer.spotify.com/dashboard" target="_blank" rel="noopener">dashboard Spotify</a> crea un'app con l'opzione Web API e aggiungi questo Redirect URI:<br><code>${esc(REDIRECT)}</code> <button id="copy" type="button">Copia</button></li>
  <li>Crea una chiave su <a href="https://www.last.fm/api/account/create" target="_blank" rel="noopener">Last.fm</a>.</li>
  <li>Incolla qui sotto il Client ID e la chiave API. Non serve nessun “secret”.</li></ol>
  <label for="cid">Client ID di Spotify</label><input type="text" id="cid" autocomplete="off" autocapitalize="off" spellcheck="false" value="${esc(S.cfg.cid)}">
  <label for="fm">Chiave API di Last.fm</label><input type="text" id="fm" autocomplete="off" autocapitalize="off" spellcheck="false" value="${esc(S.cfg.fm)}">
  <div class="row"><button class="pri" id="save">Salva e accedi a Spotify</button></div>
  <p class="small soft">Le chiavi e la libreria restano in questo browser. A Last.fm vengono inviati solo titolo e artista dei brani usati per la ricerca. L'app può leggere la tua libreria, non modificarla.</p>`},
  scopri(){const L=S.recs?.items||[];return `<h1>Scopri</h1><p class="soft">${L.length?L.length+" brani che non hai ancora. "+when(S.recs.at)+".":busy?"Sto preparando i primi suggerimenti. La prima volta può richiedere qualche minuto.":"Nessun suggerimento, per ora."}</p>
  <div class="row"><button class="pri" data-run="recs"${dis()}>Nuovi suggerimenti</button><label class="chk"><input type="checkbox" id="onlyNew"${S.cfg.onlyNew?" checked":""}${dis()}>Solo artisti nuovi</label></div>
  <ul class="list">${L.map(r=>`<li class="item">${cover(r.img)}<div><div class="t">${esc(r.t)}</div><div>${esc(r.a)}</div><div class="why">Perché ascolti ${esc(r.why.join(" e "))}${r.n>2?" e altri "+(r.n-2):""}</div></div>
  <div class="acts"><button data-play="${esc(r.id)}">Ascolta</button><a class="btn" href="${esc(link(r))}" target="_blank" rel="noopener">Apri in Spotify</a><button data-no="${esc(r.k)}">Non mi interessa</button></div></li>`).join("")}</ul>`},
  uscite(){const L=S.rel?.items||[],t=isoDay(Date.now()),sec=(h,X)=>X.length?`<h2>${h}</h2><ul class="list">${X.map(r=>`<li class="item">${cover(r.img)}<div><div class="t">${r.seen?"":`<span class="new">Nuovo</span>`}${esc(r.t)}</div><div>${esc(r.a)}</div><div class="why">${esc([({Album:"Album",Single:"Singolo",EP:"EP"})[r.ty]||r.ty,itDate(r.d)].filter(Boolean).join(", "))}</div></div><div class="acts"><a class="btn" href="${esc(link(r))}" target="_blank" rel="noopener">${r.id?"Apri in Spotify":"Cerca su Spotify"}</a></div></li>`).join("")}</ul>`:"";
  return `<h1>Nuove uscite</h1><p class="soft">${S.rel?when(S.rel.at)+".":busy?"Controllo in corso.":"Non ho ancora controllato."}</p><div class="row"><button class="pri" data-run="rel"${dis()}>Controlla ora</button></div>
  ${sec("In arrivo",L.filter(r=>r.d>t).reverse())}${sec("Dai tuoi artisti",L.filter(r=>r.d<=t&&r.g==="lib"))}${sec("Da artisti affini",L.filter(r=>r.d<=t&&r.g==="near"))}${S.rel&&!L.length?"<p>Nessuna uscita recente dai tuoi artisti.</p>":""}`},
  libreria(){const A=S.lib?.artists||[],T=A.filter(a=>a.c).sort((a,b)=>b.c-a.c).slice(0,20),mx=T[0]?.c||1;return `<h1>Libreria</h1><p class="soft">${S.lib?S.lib.tracks.length.toLocaleString("it-IT")+" brani, "+A.length.toLocaleString("it-IT")+" artisti. "+when(S.lib.at)+".":busy?"Lettura in corso.":"Non ancora letta."}</p>
  <div class="row"><button class="pri" data-run="lib"${dis()}>Aggiorna libreria</button><label class="chk"><input type="checkbox" id="pl"${S.cfg.pl?" checked":""}${dis()}>Includi le mie playlist</label></div>
  ${T.length?`<h2>Artisti più presenti</h2>${T.map(a=>`<div class="bar"><span>${esc(a.n)}</span><b>${a.c}</b><i style="width:${Math.max(2,a.c/mx*100)}%"></i></div>`).join("")}`:""}
  <h2>Impostazioni</h2><div class="row"><button id="keys"${dis()}>Cambia chiavi</button><button id="reset"${dis()}>Cancella tutti i dati</button></div>`}
};
function draw(){
  const ready=S.tok&&S.cfg.cid&&S.cfg.fm&&view!=="setup",n=(S.rel?.items||[]).filter(r=>!r.seen).length;
  $("#app").innerHTML=V[ready?view:"setup"]();
  $("#nav").hidden=!ready;
  $("#nav").innerHTML=[["scopri","Scopri"],["uscite","Uscite"],["libreria","Libreria"]].map(([k,l])=>`<button data-go="${k}"${view===k?' aria-current="page"':""}>${l}${k==="uscite"&&n?`<span aria-label="${n} nuove">${n}</span>`:""}</button>`).join("");
  document.title=(n?"("+n+") ":"")+"Orecchio";
}
const saveCfg=()=>ls.set("cfg",S.cfg);
document.addEventListener("click",async ev=>{
  const b=ev.target.closest("button");if(!b)return;const d=b.dataset;
  if(d.go){
    if(view==="uscite"&&d.go!=="uscite"&&S.rel&&!busy){S.rel.items.forEach(r=>r.seen=true);dbSet("rel",S.rel).catch(()=>{})}
    view=d.go;draw();scrollTo(0,0);
  }else if(d.run)run({recs:makeRecs,rel:checkReleases,lib:syncLibrary}[d.run]);
  else if(d.play){const li=b.closest("li"),f=li.querySelector("iframe");if(f){f.remove();b.textContent="Ascolta"}else{const i=document.createElement("iframe");i.src="https://open.spotify.com/embed/track/"+encodeURIComponent(d.play);i.title="Lettore Spotify";i.allow="encrypted-media; autoplay";li.append(i);b.textContent="Chiudi"}}
  else if(d.no){S.no.push(d.no);S.recs.items=S.recs.items.filter(r=>r.k!==d.no);b.closest("li").remove();await dbSet("no",S.no);await dbSet("recs",S.recs)}
  else if(b.id==="copy"){try{await navigator.clipboard.writeText(REDIRECT);b.textContent="Copiato"}catch{msg("Copia non riuscita: seleziona l'indirizzo a mano.",true)}}
  else if(b.id==="save"){
    const c=$("#cid").value.trim(),f=$("#fm").value.trim();
    if(!/^[0-9a-f]{32}$/i.test(c)||!/^[0-9a-f]{32}$/i.test(f))return msg("Client ID e chiave devono avere 32 caratteri, solo cifre e lettere da a ad f.",true);
    S.cfg.cid=c;S.cfg.fm=f;saveCfg();
    if(!crypto.subtle)return msg("Per accedere serve un indirizzo https.",true);
    login().catch(e=>msg(e.message,true));
  }else if(b.id==="keys"){view="setup";draw()}
  else if(b.id==="reset"&&confirm("Cancello chiavi, libreria e suggerimenti da questo browser?")){await dbClear();["cfg","tok","pkce"].forEach(ls.del);location.replace(REDIRECT)}
});
document.addEventListener("change",ev=>{const i=ev.target;if(i.id==="onlyNew"||i.id==="pl"){S.cfg[i.id]=i.checked;saveCfg();run(i.id==="pl"?syncLibrary:makeRecs)}});

(async()=>{
  try{for(const [k,d] of [["lib",null],["recs",null],["rel",null],["no",[]],["chk",{}]])S[k]=await dbGet(k)??d}catch{msg("Il browser blocca l'archivio locale: esci dalla navigazione privata.",true)}
  const q=new URLSearchParams(location.search);let err;
  if(q.has("code")||q.has("error")){
    history.replaceState(null,"",REDIRECT);const p=ls.get("pkce");ls.del("pkce");
    if(q.has("error"))err="Accesso a Spotify annullato.";
    else if(!p||p.st!==q.get("state"))err="Accesso non verificato: riprova.";
    else try{await token({grant_type:"authorization_code",code:q.get("code"),redirect_uri:REDIRECT,code_verifier:p.v})}catch(e){err=e.message}
  }
  draw();if(err)msg(err,true);else if(S.tok&&S.cfg.cid&&S.cfg.fm)auto();
})();
document.addEventListener("visibilitychange",()=>{if(!document.hidden&&S.tok&&S.lib&&!busy&&view!=="setup"&&isoDay(S.rel?.at||0)!==isoDay(Date.now()))auto()});
</script>
</body>
</html>