<!doctype html>
<html lang="ko"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>dy/dx = xy 시뮬레이터</title>
<style>
:root{--t:#1b1b1b;--s:#666;--b:#fff}
body{margin:0;padding:12px;background:var(--b);color:var(--t);font:14px/1.5 system-ui,sans-serif}
label{display:flex;gap:10px;align-items:center}input{flex:1}span{min-width:36px}
svg text{fill:var(--t);font-size:12px}svg .th{font-size:14px;font-weight:600}
</style></head><body>
<label>단위 dx<input type="range" id="h" min="0" max="5" value="2"><span id="hv"></span></label>
<label>x<input type="range" id="s" min="0" max="2" step="0.01" value="1"><span id="xv"></span></label>
<p id="o" aria-live="polite"></p>
<div style="overflow-x:auto"><svg id="g" width="100%" viewBox="0 0 890 480" style="min-width:640px" role="img" aria-label="x쪽 막대, y쪽 막대, ln y 그래프, y 그래프"></svg></div>
<script>
const H=[0.5,0.2,0.1,0.05,0.02,0.01],$=i=>document.getElementById(i),id=v=>v;
function P(ox,u){return {X:v=>ox+v*u,Y:v=>450-v*u}}
const tx=(x,y,t,a='middle',c='')=>`<text class="${c}" x="${x}" y="${y}" text-anchor="${a}">${t}</text>`;
function frame(p,title,xl,yl,xm,ym){const x0=p.X(0),y0=p.Y(0),xe=p.X(xm)+12,ye=p.Y(ym)-12;
let h=tx(x0-14,18,title,'start','th')+`<path d="M${x0} ${ye}V${y0}H${xe}M${x0-5} ${ye+8}L${x0} ${ye}L${x0+5} ${ye+8}M${xe-8} ${y0-5}L${xe} ${y0}L${xe-8} ${y0+5}" fill="none" stroke="var(--t)" stroke-width="1.5"/>`+tx(x0,ye-8,yl,'middle','th');
h+=xl==='frac'?tx(xe+18,y0-4,'x²')+`<path d="M${xe+8} ${y0+1}h20" stroke="var(--t)"/>`+tx(xe+18,y0+15,'2'):tx(xe+8,y0+5,xl,'start','th');
const st=xm>4?2:xl==='frac'?0.5:1,sy=xl==='frac'?0.5:1;
for(let v=st;v<=xm+0.01;v+=st)h+=tx(p.X(v),466,v);
for(let v=sy;v<=ym+0.01;v+=sy)h+=tx(x0-7,p.Y(v)+4,v,'end');
return h+tx(x0,466,0)}
function curve(p,f,a,b,c){let d='';for(let i=0;i<=100;i++){const v=a+(b-a)*i/100;d+=(i?'L':'M')+p.X(v)+' '+p.Y(f(v))}return `<path d="${d}" fill="none" stroke="${c}" stroke-width="1.5"/>`}
const bar=(p,a,b,v)=>`M${p.X(a)} ${p.Y(0)}V${p.Y(v)}H${p.X(b)}V${p.Y(0)}Z`;
function draw(){const h=H[+$('h').value],n=Math.floor(+$('s').value/h+1e-9),xe=n*h;
const ys=[1];for(let i=0;i<n;i++)ys.push(ys[i]*(1+i*h*h));
const y=ys[n],M=Math.max(2,Math.ceil(y)),a=P(30,75),b=P(245,160/M),c=P(480,75),d=P(725,55);
let b1='',b2='',p3='M'+c.X(0)+' '+c.Y(0),p4='M'+d.X(0)+' '+d.Y(1);
for(let i=0;i<n;i++){const x=(i+1)*h;b1+=bar(a,i*h,x,i*h);b2+=bar(b,ys[i],ys[i+1],1/ys[i]);p3+=`L${c.X(x*x/2)} ${c.Y(Math.log(ys[i+1]))}`;p4+=`L${d.X(x)} ${d.Y(ys[i+1])}`}
const bars=(q,col)=>`<path d="${q}" fill="${col}" fill-opacity="0.35" stroke="${col}" stroke-width="${n>50?0:0.8}"/>`;
const line=q=>`<path d="${q}" fill="none" stroke="#1D9E75" stroke-width="2"/>`;
$('hv').textContent=h;$('xv').textContent=xe.toFixed(2);
$('o').textContent=`ln y ≈ ${Math.log(y).toFixed(3)}, x²/2 = ${(xe*xe/2).toFixed(3)}, y ≈ ${y.toFixed(3)}`;
$('g').innerHTML=frame(a,'① x쪽 막대','x','x',2,2)+bars(b1,'#378ADD')+curve(a,id,0,2,'#378ADD')
+frame(b,'② y쪽 막대','y','1/y',M,1)+bars(b2,'#D85A30')+curve(b,v=>1/v,1,M,'#D85A30')
+frame(c,'③','frac','ln y',2,2)+curve(c,id,0,2,'var(--s)')+line(p3)
+frame(d,'④','x','y',2,7)+curve(d,v=>Math.exp(v*v/2),0,2,'var(--s)')+line(p4)}
$('h').oninput=$('s').oninput=draw;draw();
</script></body></html>
