<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Diagramma di manovra V-n</title>
<!--
 DIAGRAMMA DI MANOVRA V-n – FORMULE E IPOTESI SEMPLIFICATIVE
 ISA (troposfera): T=288,15−0,0065·h ; ρ=ρ0·(T/288,15)^4,2559 ; σ=ρ/ρ0 ; TAS=EAS/√σ
 Stallo:   n = ρ0·V²·S·CLmax/(2W) = (V/Vs1)² ; Vs1=√(2W/(ρ0·S·CLmax)) ; ramo negativo con CLmax negativo
 VA = Vs1·√n+ ; VC = max(27,67·√(W/S) km/h [30,19 acrobatica], VA) ; VD = k·VC (1,40 / 1,50 / 1,55) ; VNE = 0,9·VD
 Raffica:  Δn = ρ0·Kg·Ude·V·a/(2·W/S)  (W/S in N/m²) ; Kg = 0,88·μ/(5,3+μ) ; μ = 2(W/S)/(ρ·c̄·a·g)
 VB = intersezione tra curva di stallo e retta di raffica a 66 ft/s (limitata a VC)
 Ipotesi: n limite fissi per categoria; n ultimo = 1,5·n limite; n− costante fino a VC, poi lineare fino a
 0 (Normale) o −1 (Utility/Acrobatica) a VD (FAR 23); Ude = 66/50/25 ft/s a VB/VC/VD; EAS usato per stallo
 e raffica (la quota agisce su μ e sulla TAS); CLmax negativo = 0,5625·CLmax (−0,9 per 1,6); c̄=1,5 m, a=5,0/rad;
 flap: CLmax+0,7, n ≤ 2,0, VFE = max(1,4·Vs1 ; 1,8·Vs1,flap) (inviluppo flap semplificato).
-->
<style>
:root{--bg:#0b1220;--p:#131c31;--tx:#e6edf7;--mu:#93a4c3;--ac:#38bdf8;--bd:#263353}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(1200px 600px at 20% -10%,#16264a,var(--bg));color:var(--tx);font:15px/1.5 system-ui,Segoe UI,sans-serif}
header,main{max-width:1280px;margin:auto;padding:14px 16px}
h1{margin:.2em 0;font-size:clamp(1.4rem,3vw,2rem)}h1 span{color:var(--ac)}h2{font-size:1.05rem;margin:.2em 0 .6em}
header p{color:var(--mu);max-width:80ch;margin:.3em 0}
.app{display:grid;grid-template-columns:290px 1fr;gap:16px;margin-bottom:16px;animation:in .6s both}
@media(max-width:900px){.app{grid-template-columns:1fr}}
@keyframes in{from{opacity:0;transform:translateY(12px)}}
.panel{background:var(--p);border:1px solid var(--bd);border-radius:14px;padding:14px;margin-bottom:16px}
.app .panel{margin:0}
label{display:flex;justify-content:space-between;color:var(--mu);font-size:.85rem;margin-top:10px}
output{color:var(--tx);font-weight:600}
input[type=range]{width:100%;accent-color:var(--ac)}
select,button{width:100%;margin-top:6px;padding:8px;border-radius:8px;border:1px solid var(--bd);background:#1b2748;color:var(--tx);font:inherit}
button{cursor:pointer;transition:.2s;background:var(--ac);color:#04121f;font-weight:700}button:hover{transform:translateY(-2px);filter:brightness(1.1)}button.g{background:#1b2748;color:var(--tx)}
.sw label{justify-content:flex-start;gap:8px;color:var(--tx)}.bt{display:grid;grid-template-columns:1fr 1fr;gap:8px}
svg{width:100%;height:auto;display:block;border-radius:10px}
.tk{fill:#93a4c3;font-size:11px}.sm{font-size:11px}
.hit{fill:none;stroke:transparent;stroke-width:14;pointer-events:stroke}
[data-k]{cursor:help}
.halo{animation:pl 1.4s infinite;transform-box:fill-box;transform-origin:center}@keyframes pl{50%{transform:scale(1.6);opacity:.05}}
.legend{display:flex;flex-wrap:wrap;gap:6px 16px;font-size:.8rem;color:var(--mu);margin:8px 2px}
.legend i{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:5px;vertical-align:-2px}
.box{margin-top:8px;padding:10px 12px;border:1px solid var(--bd);border-left-width:4px;border-radius:10px;background:#0f1830;transition:border-color .3s}
.box p{margin:.2em 0;color:var(--mu);font-size:.9rem}#st{display:flex;flex-direction:column}#st small{color:var(--mu)}
.tw{overflow-x:auto}table{border-collapse:collapse;width:100%;font-size:.88rem}td,th{padding:6px 10px;border-bottom:1px solid var(--bd);text-align:left}th{color:var(--mu)}
.ok{color:#34d399}.no{color:#f43f5e}#chk{margin-top:8px;font-size:.85rem;display:flex;gap:14px;flex-wrap:wrap}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.card{background:var(--p);border:1px solid var(--bd);border-radius:12px;padding:14px;cursor:pointer;text-align:left;color:var(--tx);transition:.25s;font-weight:400}
.card:hover{transform:translateY(-4px);border-color:var(--ac);box-shadow:0 8px 24px #0006}.card b{display:block;color:var(--ac)}.card span{color:var(--mu);font-size:.85rem}
#bk{position:fixed;inset:0;background:#0009;opacity:0;pointer-events:none;transition:.3s}#bk.on{opacity:1;pointer-events:auto}
#md{position:fixed;top:0;right:0;height:100%;width:min(480px,100%);background:#101a30;border-left:1px solid var(--bd);padding:20px;overflow:auto;transform:translateX(105%);transition:transform .35s cubic-bezier(.2,.8,.2,1)}#md.on{transform:none}
#md code{background:#1b2748;padding:1px 6px;border-radius:5px;color:#7dd3fc}#md p,#md li{color:#c7d3ea}#x{width:auto;float:right;padding:4px 10px}
</style>
</head>
<body>
<header><h1>Diagramma di manovra <span>V-n</span></h1>
<p>Il diagramma V-n mostra, in funzione della velocità equivalente, il fattore di carico n = L/W che l'aereo può raggiungere e che la struttura deve sopportare. Cambia i parametri, trascina il punto bianco e passa il mouse (o tocca) su curve e vertici per capirne il significato.</p></header>
<main>
<div class="app">
 <section class="panel" id="ctl"></section>
 <section class="panel">
  <svg id="g" viewBox="0 0 900 560" role="img" aria-label="Diagramma V-n"></svg>
  <div class="legend"><span><i style="background:#34d39966"></i>Inviluppo (sicura)</span><span><i style="background:#a78bfa66"></i>Stallo</span><span><i style="background:#fb923c66"></i>Oltre il limite</span><span><i style="background:#f43f5e66"></i>Oltre l'ultimo</span><span><i style="background:#c084fc"></i>Raffica B</span><span><i style="background:#22d3ee"></i>Raffica C</span><span><i style="background:#f472b6"></i>Raffica D</span></div>
  <div class="box" id="info"><b>Esplora il grafico</b><p>Passa sopra una curva, un vertice o un'etichetta di velocità per leggerne il significato fisico.</p></div>
  <div class="box" id="st"></div>
 </section>
</div>
<section class="panel"><h2>Valori calcolati</h2><div class="tw"><table id="tb"></table></div><div id="chk"></div></section>
<h2>Approfondimenti</h2><div class="cards" id="cards"></div>
</main>
<div id="bk"></div><aside id="md"><button id="x">✕</button><div id="mb"></div></aside>
<script>
"use strict";
/* ---------- Costanti e categorie ---------- */
const RHO0=1.225,KT=0.514444,G=9.80665,FT=0.3048,CMAC=1.5,A=5.0,KN=0.5625;
const CAT={normale:{n:3.8,nm:-1.52,vd:1.40,k:27.67,fin:0},utility:{n:4.4,nm:-1.76,vd:1.50,k:27.67,fin:-1},acro:{n:6,nm:-3,vd:1.55,k:30.19,fin:-1}};
const $=s=>document.querySelector(s),nf=(x,d=1)=>x.toFixed(d).replace('.',','),lerp=(a,b,u)=>a+(b-a)*u;
const DEF={W:1100,h:0,CL:1.6,S:16.2},tgt={...DEF},cur={...DEF};
let cat='normale',tas=false,flap=false,op={V:85,n:1},R,GR,FA=1,sc=null,raf=0,drag=0;
const svg=$('#g');

/* ---------- Fisica ---------- */
function isaDensity(hm){const T=288.15-0.0065*hm;return RHO0*Math.pow(T/288.15,4.2559);}
function interp(P,V){for(let i=1;i<P.length;i++)if(V<=P[i][0]){const a=P[i-1],b=P[i];return lerp(a[1],b[1],(V-a[0])/((b[0]-a[0])||1));}return P[P.length-1][1];}
function calc(p){
 const c=CAT[p.cat],WS=p.W*G/p.S,mS=p.W/p.S,rho=isaDensity(p.h*FT),sig=rho/RHO0,CLn=p.CL*KN;
 const Vs1=Math.sqrt(2*WS/(RHO0*p.CL))/KT,VsN=Math.sqrt(2*WS/(RHO0*CLn))/KT;
 const VA=Vs1*Math.sqrt(c.n),VAn=VsN*Math.sqrt(-c.nm);
 const VC=Math.max(c.k*Math.sqrt(mS)/1.852,VA),VD=c.vd*VC,VNE=0.9*VD;      // VA ≤ VC garantita
 const mu=2*mS/(rho*CMAC*A),Kg=0.88*mu/(5.3+mu);
 const gk=U=>RHO0*Kg*U*FT*KT*A/(2*WS);                                      // Δn per kt di EAS
 const b=Vs1*Vs1*gk(66),VB=Math.min((b+Math.sqrt(b*b+4*Vs1*Vs1))/2,VC);
 const gB=gk(66)*VB,gC=gk(50)*VC,gD=gk(25)*VD;
 const Vs1f=Math.sqrt(2*WS/(RHO0*(p.CL+0.7)))/KT,VFE=Math.max(1.4*Vs1,1.8*Vs1f);
 return{...p,c,WS,mS,rho,sig,CLn,Vs1,VsN,VA,VAn,VC,VD,VNE,mu,Kg,VB,gB,gC,gD,Vs1f,VFE,
  posG:[[0,1],[VB,1+gB],[VC,1+gC],[VD,1+gD]],negG:[[0,1],[VB,1-gB],[VC,1-gC],[VD,1-gD]],nUlt:1.5*c.n,nUltN:1.5*c.nm};
}
const stallCurve=(V,r)=>(V/r.Vs1)**2,stallNeg=(V,r)=>-((V/r.VsN)**2);
const nNegLim=(V,r)=>V<=r.VC?r.c.nm:lerp(r.c.nm,r.c.fin,(V-r.VC)/(r.VD-r.VC));
function gustLine(r,sg){return sg>0?r.posG:r.negG;}
const topN=(V,r)=>{const s=stallCurve(V,r);return Math.max(Math.min(s,r.c.n),Math.min(s,interp(gustLine(r,1),V)));};
const botN=(V,r)=>{const s=stallNeg(V,r);return Math.min(Math.max(s,nNegLim(V,r)),Math.max(s,interp(gustLine(r,-1),V)));};
function buildEnvelope(r){
 const Vs=[];for(let i=0;i<=240;i++)Vs.push(r.VD*i/240);
 [r.VA,r.VAn,r.VB,r.VC].forEach(v=>{if(v<=r.VD)Vs.push(v)});Vs.sort((a,b)=>a-b);
 return{top:Vs.map(V=>[V,topN(V,r)]),bot:Vs.map(V=>[V,botN(V,r)])};
}
function zone(V,n,r){
 if(n>r.nUlt||n<r.nUltN)return['#f43f5e','Oltre il fattore di carico ultimo','Rottura strutturale: il carico supera 1,5 volte il limite.'];
 if(V>r.VD)return['#f43f5e','Oltre VD – fuori inviluppo','Velocità superiore a quella di progetto: rischio di flutter e collasso.'];
 if(n>stallCurve(V,r)||n<stallNeg(V,r))return['#a78bfa','Stallo','L’ala non riesce a generare questo n: oltre la curva di stallo il flusso si stacca.'];
 if(n>topN(V,r)+1e-6||n<botN(V,r)-1e-6)return['#fb923c','Oltre il limite – fuori inviluppo','Il carico supera il limite: possibili deformazioni permanenti.'];
 if(V>r.VNE)return['#fbbf24','Oltre VNE','Zona da evitare: solo aria calma e manovre dolci.'];
 if(V>r.VA)return['#fbbf24','Oltre VA (limite strutturale)','Dentro l’inviluppo, ma comandi a fondo corsa o raffiche forti possono superare il limite.'];
 return['#34d399','Zona sicura','Sotto VA lo stallo interviene prima del superamento del carico limite.'];
}

/* ---------- Testi informativi (hover/click) ---------- */
const sp=V=>nf(V*FA,0)+' kt '+(tas?'TAS':'EAS');
const GI=(n,u,fV,fg)=>r=>['Raffica a '+n,`Δn = ρ₀·Kg·Ude·V·a/(2·W/S), con Ude = ${u} ft/s a ${sp(fV(r))}: Δn = ${nf(fg(r),2)}, quindi n = 1 ± Δn (${nf(1+fg(r),2)} / ${nf(1-fg(r),2)}). Kg = ${nf(r.Kg,2)}, μ = ${nf(r.mu,1)}.`];
const INFO={
 env:r=>['Inviluppo combinato','Contorno finale: per ogni V si prende il carico più gravoso tra manovra (stallo + n limite) e raffica. È il campo dei carichi che la struttura deve poter sostenere.'],
 stallP:r=>['Curva di stallo positiva',`n = ρ₀·V²·S·CLmax/(2W) = (V/Vs1)². Con CLmax = ${nf(r.CL,2)} l’ala stalla lungo questa parabola: sotto la curva si può volare, sopra no.`],
 stallN:r=>['Curva di stallo negativa',`Stessa formula con CLmax negativo (−${nf(r.CLn,2)}): n = −(V/Vs,neg)², con Vs,neg = ${sp(r.VsN)}.`],
 Vs1:r=>['Vs1 – stallo a n = 1',`Vs1 = √(2W/(ρ₀·S·CLmax)) = ${sp(r.Vs1)}. Sotto questa velocità l’ala non sostiene il peso in volo livellato.`],
 VA:r=>['VA – velocità di manovra',`VA = Vs1·√n+ = ${sp(r.VA)}. Qui la curva di stallo incontra n+: sotto VA l’aereo stalla prima di superare il limite; sopra VA un comando a fondo corsa può danneggiare la struttura.`],
 A:r=>['Punto A (VA, n+)',`Intersezione tra stallo positivo e n limite: ${sp(r.VA)}, n = ${nf(r.c.n,2)}.`],
 An:r=>['VA negativa',`Intersezione stallo negativo / n−: V = Vs,neg·√|n−| = ${sp(r.VAn)}, n = ${nf(r.c.nm,2)}.`],
 VB:r=>['VB – velocità di massima raffica',`Dove la retta di raffica a 66 ft/s incontra la curva di stallo (${sp(r.VB)}): oltre VB l’ala non stalla più prima di subire il carico di raffica.`],
 VC:r=>['VC – crociera di progetto',`VC ≥ ${nf(r.c.k,2)}·√(W/S) km/h (FAR 23). Qui ${sp(r.VC)}. È la velocità di riferimento per la raffica a 50 ft/s.`],
 VD:r=>['VD – velocità di picchiata',`VD = ${nf(r.c.vd,2)}·VC = ${sp(r.VD)}. Limite massimo di progetto: a destra di VD il diagramma si chiude.`],
 VNE:r=>['VNE – mai superare',`VNE = 0,9·VD = ${sp(r.VNE)}: limite operativo da non superare mai, con margine rispetto a VD.`],
 VFE:r=>['VFE – massima con flap',`VFE = max(1,4·Vs1; 1,8·Vs1,flap) = ${sp(r.VFE)}. Con flap estesi CLmax cresce ma n è limitato a 2,0.`],
 gB:GI('VB',66,r=>r.VB,r=>r.gB),gC:GI('VC',50,r=>r.VC,r=>r.gC),gD:GI('VD',25,r=>r.VD,r=>r.gD),
 nlim:r=>['Fattore di carico limite',`Massimo carico atteso in servizio (n+ = ${nf(r.c.n,2)}, n− = ${nf(r.c.nm,2)}): la struttura lo sopporta senza deformazioni permanenti. Oltre si entra nella zona arancione.`],
 nult:r=>['Fattore di carico ultimo',`n ultimo = 1,5 · n limite = ${nf(r.nUlt,2)} / ${nf(r.nUltN,2)}. Con coefficiente di sicurezza 1,5 la struttura deve reggere senza rompersi; oltre, zona rossa.`]
};

/* ---------- Disegno ---------- */
function render(){
 const r=R=calc({...cur,cat}),c=r.c;FA=tas?1/Math.sqrt(r.sig):1;
 const ml=58,mt=48,pw=822,ph=466,xm=r.VD*1.12,ym1=r.nUlt+.7,ym0=r.nUltN-.7;GR={ml,mt,pw,ph,xm,ym0,ym1};
 const X=V=>ml+V/xm*pw,Y=n=>mt+(ym1-n)/(ym1-ym0)*ph;
 const P=a=>a.map((p,i)=>(i?'L':'M')+X(p[0]).toFixed(1)+' '+Y(p[1]).toFixed(1)).join('');
 const arc=(f,Vm)=>{const a=[];for(let i=0;i<=40;i++){const V=Vm*i/40;a.push([V,f(V,r)])}return a};
 const band=(a,b,f)=>`<rect x="${ml}" y="${Y(Math.max(a,b))}" width="${pw}" height="${Math.abs(Y(a)-Y(b))}" fill="${f}"/>`;
 let s=`<rect width="900" height="560" rx="10" fill="#0d1526"/>`;
 s+=band(ym1,r.nUlt,'rgba(244,63,94,.17)')+band(r.nUlt,c.n,'rgba(251,146,60,.13)')+band(ym0,r.nUltN,'rgba(244,63,94,.17)')+band(r.nUltN,c.nm,'rgba(251,146,60,.13)');
 for(let n=Math.ceil(ym0);n<=ym1;n++)s+=`<line x1="${ml}" x2="${ml+pw}" y1="${Y(n)}" y2="${Y(n)}" stroke="${n?'#22304f':'#64748b'}"/><text x="${ml-8}" y="${Y(n)+4}" text-anchor="end" class="tk">${n}</text>`;
 const stp=xm*FA>260?50:20;
 for(let d=0;d<=xm*FA;d+=stp)s+=`<line x1="${X(d/FA)}" x2="${X(d/FA)}" y1="${mt}" y2="${mt+ph}" stroke="#22304f"/><text x="${X(d/FA)}" y="${mt+ph+16}" text-anchor="middle" class="tk">${d}</text>`;
 s+=`<path d="${P(arc(stallCurve,r.VA))}L${X(r.VA)} ${Y(ym1)}L${X(0)} ${Y(ym1)}Z" fill="rgba(167,139,250,.16)"/><path d="${P(arc(stallNeg,r.VAn))}L${X(r.VAn)} ${Y(ym0)}L${X(0)} ${Y(ym0)}Z" fill="rgba(167,139,250,.16)"/>`;
 [[c.n,'#fb923c','nlim','n lim'],[c.nm,'#fb923c','nlim','n lim'],[r.nUlt,'#f43f5e','nult','n ult'],[r.nUltN,'#f43f5e','nult','n ult']].forEach(([n,col,k,t])=>{
  s+=`<line data-k="${k}" x1="${ml}" x2="${ml+pw}" y1="${Y(n)}" y2="${Y(n)}" stroke="${col}" stroke-dasharray="8 5" opacity=".8"/><line class="hit" data-k="${k}" x1="${ml}" x2="${ml+pw}" y1="${Y(n)}" y2="${Y(n)}"/><text x="${ml+pw-4}" y="${Y(n)-4}" text-anchor="end" fill="${col}" class="sm">${t} = ${nf(n,2)}</text>`});
 const E=buildEnvelope(r);
 s+=`<path data-k="env" d="${P(E.top)}${P(E.bot.slice().reverse()).replace('M','L')}Z" fill="rgba(52,211,153,.2)" stroke="#6ee7b7" stroke-width="2.6" stroke-linejoin="round"/>`;
 if(flap){const a=[];for(let i=0;i<=30;i++){const V=r.VFE*i/30;a.push([V,Math.min((V/r.Vs1f)**2,2)])}
  s+=`<path d="${P(a)}L${X(r.VFE)} ${Y(0)}L${X(0)} ${Y(0)}Z" fill="rgba(250,204,21,.1)" stroke="#facc15" stroke-dasharray="5 3"/>`;}
 [['stallP',stallCurve,r.VA,'#60a5fa'],['stallN',stallNeg,r.VAn,'#60a5fa']].forEach(([k,f,Vm,col])=>{const d=P(arc(f,Vm));s+=`<path d="${d}" fill="none" stroke="${col}" stroke-width="2.6"/><path class="hit" data-k="${k}" d="${d}"/>`});
 [['gB',r.VB,r.gB,'#c084fc',66],['gC',r.VC,r.gC,'#22d3ee',50],['gD',r.VD,r.gD,'#f472b6',25]].forEach(([k,V,g,col,u])=>{
  [1,-1].forEach(sg=>{const d=`M${X(0)} ${Y(1)}L${X(V)} ${Y(1+sg*g)}`;
   s+=`<path d="${d}" stroke="${col}" stroke-width="1.6" stroke-dasharray="6 4" fill="none"/><path class="hit" data-k="${k}" d="${d}"/><circle data-k="${k}" cx="${X(V)}" cy="${Y(1+sg*g)}" r="5" fill="${col}" stroke="#0d1526" stroke-width="1.5"/>`});
  s+=`<text x="${X(V)-6}" y="${Y(1+g)-9}" text-anchor="end" fill="${col}" class="sm">Ude ${u} ft/s</text>`});
 [['A',r.VA,c.n],['An',r.VAn,c.nm]].forEach(([k,V,n])=>s+=`<circle data-k="${k}" cx="${X(V)}" cy="${Y(n)}" r="6" fill="#38bdf8" stroke="#fff" stroke-width="1.5"/>`);
 const vl=[['Vs1',r.Vs1,'#94a3b8'],['VA',r.VA,'#38bdf8'],['VB',r.VB,'#c084fc'],['VC',r.VC,'#22d3ee'],['VD',r.VD,'#f472b6'],['VNE',r.VNE,'#f43f5e']];
 if(flap)vl.push(['VFE',r.VFE,'#facc15']);
 vl.forEach(([k,V,col],i)=>{s+=`<line x1="${X(V)}" x2="${X(V)}" y1="${mt-4}" y2="${mt+ph}" stroke="${col}" stroke-dasharray="3 5" opacity=".7"/><line class="hit" data-k="${k}" x1="${X(V)}" x2="${X(V)}" y1="${mt-4}" y2="${mt+ph}"/><text data-k="${k}" x="${X(V)}" y="${12+(i%3)*12}" text-anchor="middle" fill="${col}" class="sm">${k} ${nf(V*FA,0)}</text>`});
 const z=zone(op.V,op.n,r),ox=X(op.V),oy=Y(op.n);
 s+=`<circle class="halo" cx="${ox}" cy="${oy}" r="13" fill="${z[0]}" opacity=".3"/><circle cx="${ox}" cy="${oy}" r="8" fill="${z[0]}" stroke="#fff" stroke-width="2.5"/><circle id="op" cx="${ox}" cy="${oy}" r="18" fill="transparent" style="cursor:grab;touch-action:none"/>`;
 s+=`<text x="${ml+pw/2}" y="548" text-anchor="middle" fill="#93a4c3" font-size="13">Velocità ${tas?'vera TAS':'equivalente EAS'} [kt]</text><text transform="translate(16 ${mt+ph/2}) rotate(-90)" text-anchor="middle" fill="#93a4c3" font-size="13">Fattore di carico n [g]</text>`;
 svg.innerHTML=s;
 const st=$('#st');st.style.borderColor=z[0];
 st.innerHTML=`<b style="color:${z[0]}">● ${z[1]}</b><span>V = ${nf(op.V,0)} kt EAS · ${nf(op.V/Math.sqrt(r.sig),0)} kt TAS · n = ${nf(op.n,2)} g</span><small>${z[2]}</small>`;
 table(r);
}
function table(r){
 const c=r.c,T=a=>`<tr>${a.map(x=>`<td>${x}</td>`).join('')}</tr>`,v=(k,V,f)=>T([k,nf(V,1),nf(V/Math.sqrt(r.sig),1),f]);
 $('#tb').innerHTML=`<tr><th>Simbolo</th><th>EAS [kt]</th><th>TAS [kt]</th><th>Come si calcola</th></tr>`+
  v('Vs1',r.Vs1,'√(2W/(ρ₀·S·CLmax))')+v('VA',r.VA,'Vs1·√n+')+v('VB',r.VB,'stallo ∩ raffica 66 ft/s')+v('VC',r.VC,'≥ k·√(W/S)')+v('VD',r.VD,'k·VC')+v('VNE',r.VNE,'0,9·VD')+
  T(['n+ / n−',nf(c.n,2)+' / '+nf(c.nm,2),'—','limiti di categoria'])+T(['n ultimo',nf(r.nUlt,2)+' / '+nf(r.nUltN,2),'—','1,5 · n limite'])+
  T(['Kg · μ',nf(r.Kg,3)+' · '+nf(r.mu,1),'—','fattore di attenuazione raffica'])+T(['ρ · σ',nf(r.rho,3)+' kg/m³ · '+nf(r.sig,3),'—','atmosfera ISA']);
 const ck=[['VA ≤ VC',r.VA<=r.VC+1e-9],['stallo = n+ in VA',Math.abs(stallCurve(r.VA,r)-c.n)<1e-6],['stallo neg. = n− in VA neg.',Math.abs(stallNeg(r.VAn,r)-c.nm)<1e-6],['inviluppo chiuso',Math.abs(topN(0,r))<1e-9&&Math.abs(botN(0,r))<1e-9&&r.VD>r.VC]];
 $('#chk').innerHTML=ck.map(([t,o])=>`<span class="${o?'ok':'no'}">${o?'✔':'✘'} ${t}</span>`).join('');
}

/* ---------- Animazione parametri e scenario ---------- */
function animate(){cancelAnimationFrame(raf);(function f(){let mv=0;for(const k in tgt){const d=tgt[k]-cur[k];if(Math.abs(d)>1e-3*(Math.abs(tgt[k])+1)){cur[k]+=d*.25;mv=1}else cur[k]=tgt[k]}render();if(mv)raf=requestAnimationFrame(f)})();}
function scenario(){
 const r=R,L=[['Crociera livellata a VC',r.VC,1],['Rallentamento fino a VA',r.VA,1],['Richiamata a n alto: si raggiunge n+ in VA',r.VA,r.c.n],['Rilascio: ritorno in crociera a n = 1',r.VC,1],['Raffica ascendente a VC (50 ft/s)',r.VC,1+r.gC],['Raffica discendente a VC',r.VC,1-r.gC],['Ritorno a n = 1',r.VC,1],['Picchiata fino a VD',r.VD,1],['Raffica ascendente a VD (25 ft/s)',r.VD,1+r.gD]];
 op={V:L[0][1],n:L[0][2]};sc={L,t0:performance.now()};requestAnimationFrame(stepSc);
}
function stepSc(t){
 if(!sc)return;const k=(t-sc.t0)/1300,i=Math.floor(k),L=sc.L;
 if(i>=L.length-1){sc=null;return}
 const u=k-i,e=u*u*(3-2*u),a=L[i],b=L[i+1];op={V:lerp(a[1],b[1],e),n:lerp(a[2],b[2],e)};
 $('#info').innerHTML=`<b>Scenario (${i+1}/${L.length-1})</b><p>${b[0]}</p>`;render();requestAnimationFrame(stepSc);
}

/* ---------- Interfaccia ---------- */
const SL=[['W','Peso W','kg',600,1800,10,0],['h','Quota','ft',0,15000,100,0],['CL','CLmax (pulito)','',1,2.2,.01,2],['S','Superficie alare S','m²',10,25,.1,1]];
function buildUI(){
 $('#ctl').innerHTML='<h2>Comandi</h2>'+SL.map(([k,l,u,a,b,s])=>`<label>${l}<output id="o${k}"></output></label><input type="range" id="s${k}" min="${a}" max="${b}" step="${s}" value="${tgt[k]}">`).join('')+
 `<label>Categoria</label><select id="cat"><option value="normale">Normale (n+ 3,8)</option><option value="utility">Utility (n+ 4,4)</option><option value="acro">Acrobatica (n+ 6,0)</option></select>
 <div class="sw"><label><input type="checkbox" id="tas"> Asse X in TAS (EAS ⇄ TAS)</label><label><input type="checkbox" id="flp"> Flap estesi (VFE)</label></div>
 <div class="bt"><button id="bsc">▶ Scenario</button><button id="brs" class="g">↺ Reset</button></div>`;
 const out=()=>SL.forEach(([k,,u,,,,d])=>$('#o'+k).textContent=nf(tgt[k],d)+' '+u);
 SL.forEach(([k])=>$('#s'+k).oninput=e=>{tgt[k]=+e.target.value;out();animate()});
 $('#cat').onchange=e=>{cat=e.target.value;animate()};$('#tas').onchange=e=>{tas=e.target.checked;animate()};$('#flp').onchange=e=>{flap=e.target.checked;animate()};
 $('#bsc').onclick=scenario;
 $('#brs').onclick=()=>{Object.assign(tgt,DEF);SL.forEach(([k])=>$('#s'+k).value=DEF[k]);op={V:85,n:1};sc=null;out();animate()};
 out();
}
function toData(e){const q=svg.createSVGPoint();q.x=e.clientX;q.y=e.clientY;const p=q.matrixTransform(svg.getScreenCTM().inverse());
 return{V:Math.min(GR.xm,Math.max(0,(p.x-GR.ml)/GR.pw*GR.xm)),n:Math.min(GR.ym1,Math.max(GR.ym0,GR.ym1-(p.y-GR.mt)/GR.ph*(GR.ym1-GR.ym0)))};}
svg.addEventListener('pointerdown',e=>{if(e.target.id==='op'){sc=null;drag=1;e.preventDefault()}});
addEventListener('pointermove',e=>{if(drag){op=toData(e);render()}});
addEventListener('pointerup',()=>drag=0);
const showK=e=>{const t=e.target.closest&&e.target.closest('[data-k]');if(t&&INFO[t.dataset.k]&&!sc&&!drag){const a=INFO[t.dataset.k](R);$('#info').innerHTML=`<b>${a[0]}</b><p>${a[1]}</p>`}};
svg.addEventListener('pointerover',showK);svg.addEventListener('click',showK);

/* ---------- Schede e modali ---------- */
const CARDS=[
['Cos’è il diagramma V-n','Carichi ammessi in funzione della velocità',`<p>Il <b>diagramma di manovra</b> riporta in ascisse la velocità e in ordinate il fattore di carico (coefficiente di contingenza) <code>n = L/W</code>.</p><p>Due archi di parabola (stallo positivo e negativo) e la retta V = V<sub>lim</sub> formano il <b>campo di sicurezza assoluto</b>: un velivolo progettato per tutto il campo sarebbe indistruttibile ma troppo pesante per decollare.</p><p>I regolamenti lo riducono nel <b>diagramma di sicurezza regolamentare</b>: ogni punto dentro o sul contorno è una condizione di carico effettiva di volo.</p>`],
['Fattore di carico','n, limite e ultimo',`<p><code>n = L/W</code>. In volo livellato n = 1; in virata coordinata <code>n = 1/cos φ</code>; in richiamata o raffica n cresce.</p><p>Il <b>fattore di carico limite</b> è il massimo atteso in servizio (nessuna deformazione permanente). Il <b>fattore ultimo</b> vale <code>1,5 · limite</code>: la struttura deve reggerlo senza rompersi.</p><ul><li>Normale: n+ = 3,8 · n− = −0,4·n+ = −1,52</li><li>Utility (semiacrobatica): 4,4 · −1,76</li><li>Acrobatica: 6,0 · −0,5·n+ = −3,0</li></ul>`],
['Velocità caratteristiche','Vs1, VA, VB, VC, VD, VNE, VFE',`<ul><li><code>Vs1 = √(2W/(ρ₀·S·CLmax))</code>: stallo a n = 1.</li><li><code>VA = Vs1·√n+</code>: sopra VA un comando a fondo corsa può superare il limite.</li><li><code>VB</code>: velocità di massima raffica (stallo ∩ retta di raffica a 66 ft/s).</li><li><code>VC ≥ 27,67·√(W/S)</code> km/h (30,19 acrobatica), W/S in kg/m².</li><li><code>VD ≥ 1,40 · 1,50 · 1,55 · VC</code> (normale · semiacrobatica · acrobatica).</li><li><code>VNE = 0,9·VD</code> e <code>VFE</code> con flap estesi.</li></ul>`],
['Raffiche','Inviluppo di raffica',`<p>Una raffica verticale Ude modifica l’angolo d’attacco e quindi il carico:</p><p><code>Δn = ρ₀·Kg·Ude·V·a / (2·W/S)</code></p><p><code>Kg = 0,88·μ/(5,3+μ)</code>, <code>μ = 2(W/S)/(ρ·c̄·a·g)</code>.</p><p>Ude vale 66 ft/s a VB, 50 ft/s a VC, 25 ft/s a VD. Le rette partono da n = 1 e si estendono sopra e sotto. Più l’ala è carica (μ grande) e meno la raffica pesa; in quota ρ cala, μ cresce e Kg sale.</p>`],
['Normativa CS-23 / FAR-23','Categorie e condizioni di carico',`<p>La FAR 23 vale per velivoli sotto 5760 kg (oltre si applica la FAR 25).</p><ul><li>n+ normale = 2,1 + 10886/(Q+4536) (Q in kg), non oltre 3,8: per 1100 kg dà 4,03, quindi si adotta 3,8.</li><li>n+ semiacrobatica 4,4; acrobatica 6,0.</li><li>n− esteso fino a VC; tra VC e VD varia linearmente fino a 0 (normale) o −1,0 (semiacrobatica e acrobatica).</li><li>Volo asimmetrico: raffica con 100% del carico su una semiala e 80% sull’altra.</li><li>Rollio: fattore di carico nullo e 2/3 di quello positivo di manovra.</li></ul>`]];
$('#cards').innerHTML=CARDS.map((c,i)=>`<button class="card" data-i="${i}"><b>${c[0]}</b><span>${c[1]}</span></button>`).join('');
const closeM=()=>{$('#md').classList.remove('on');$('#bk').classList.remove('on')};
$('#cards').onclick=e=>{const b=e.target.closest('.card');if(!b)return;const c=CARDS[b.dataset.i];$('#mb').innerHTML=`<h2>${c[0]}</h2>${c[2]}`;$('#md').classList.add('on');$('#bk').classList.add('on')};
$('#x').onclick=closeM;$('#bk').onclick=closeM;addEventListener('keydown',e=>{if(e.key==='Escape')closeM()});

buildUI();render();
</script>
</body>
</html>
