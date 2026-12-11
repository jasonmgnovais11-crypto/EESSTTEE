<!doctype html>
<html lang="pt-BR"><head><meta charset="utf-8"><title>MineJS</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>html,body{margin:0;height:100%;background:#000;overflow:hidden}</style></head>
<body>
<script>
/* MineJS v2 - clone de Minecraft em um único arquivo (WebGL2, sem dependências).
   Cole no console do Chrome (de preferência numa aba about:blank) e aperte Enter.
   Parar: __mcStop()  |  Seed fixa: window.MC_SEED=123 antes de colar
   Teclas extras: K = importar skin (PNG 64x32/64x64) · O = carregar pasta de texturas (resource pack seu) · V = câmera 3ª pessoa */
(()=>{'use strict';
let LSOK=true;const MEMSTORE={};const lsh=(()=>{try{const t=window.localStorage;t.setItem('__mc','1');t.removeItem('__mc');return t}catch(e){LSOK=false;return{getItem:k=>k in MEMSTORE?MEMSTORE[k]:null,setItem:(k,v)=>{MEMSTORE[k]=String(v)},removeItem:k=>{delete MEMSTORE[k]},key:i=>Object.keys(MEMSTORE)[i]||null,get length(){return Object.keys(MEMSTORE).length}}}})();
if(window.__mcStop){try{window.__mcStop()}catch(e){}}
let SEED=(window.MC_SEED??Math.random()*1e9)|0;const H=80,SEA=22,IB=1000;
let RD=5;
const LS=[],on=(t,e,f,o)=>{t.addEventListener(e,f,o);LS.push([t,e,f,o])};
let raf=0;
const gc=document.createElement('canvas'),hc=document.createElement('canvas');
for(const c of[gc,hc])c.style.cssText='position:fixed;left:0;top:0;width:100vw;height:100vh;z-index:2147483647;background:#000;';
hc.style.background='transparent';
document.body.append(gc,hc);
const gl=gc.getContext('webgl2',{antialias:false,alpha:false});
if(!gl){gc.remove();hc.remove();alert('WebGL2 não suportado');return}
const hud=hc.getContext('2d');
let W=0,HH=0;
let RSC=.85;function resize(){W=hc.width=innerWidth;HH=hc.height=innerHeight;gc.width=Math.floor(W*RSC);gc.height=Math.floor(HH*RSC);gl.viewport(0,0,gc.width,gc.height)}
on(window,'resize',resize);resize();
window.__mcStop=()=>{cancelAnimationFrame(raf);for(const[t,e,f,o]of LS)t.removeEventListener(e,f,o);gc.remove();hc.remove();if(document.pointerLockElement)document.exitPointerLock();delete window.__mcStop};

/* ================= ATLAS DE TEXTURAS (32x32 tiles de 16px) ================= */
const TPR=64;
const AT=document.createElement('canvas');AT.width=AT.height=TPR*16;const ac=AT.getContext('2d');
let rs=1234567;const rnd=()=>(rs=(rs*1664525+1013904223)>>>0)/4294967296;
const TN={},FILES={};let tc=0;
function tile(name,fn,file){const i=tc++;TN[name]=i;if(file)FILES[name]=file;const ox=(i%TPR)*16,oy=(i/TPR|0)*16;
 fn((x,y,r,g,b,a=255)=>{ac.fillStyle=`rgba(${r|0},${g|0},${b|0},${a/255})`;ac.fillRect(ox+x,oy+y,1,1)});return i}
const dk=(c,d)=>[c[0]-d,c[1]-d,c[2]-d,255];
function nt(name,file,c,v,ex){return tile(name,p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++){const n=(rnd()-.5)*v;let col=[c[0]+n,c[1]+n,c[2]+n,255];if(ex){const r=ex(x,y,col);if(r)col=r}p(x,y,col[0],col[1],col[2],col[3])}},file)}
const cobP=(x,y,c)=>(y%5==0||(x+(y/5|0)*3)%6==0)?dk(c,45):null;
const brkP=(m)=>(x,y)=>(y%4==3||(x+(((y>>2)&1)*4))%8==7)?m:null;
const plank=(n,f,c)=>nt(n,f,c,12,(x,y,cc)=>y%4==3?dk(cc,30):null);
const bark=(n,f,c)=>nt(n,f,c,16,(x,y,cc)=>x%4==0?dk(cc,22):null);
const rings=(n,f,c)=>nt(n,f,c,12,(x,y,cc)=>{const d=Math.max(Math.abs(x-7.5),Math.abs(y-7.5));return d>6?dk(c,50):(d|0)%2?dk(cc,18):null});
function oreT(name,file,c,base=[125,125,125],vv=26){const sp=[];for(let i=0;i<7;i++)sp.push([2+rnd()*12,2+rnd()*12]);
 return nt(name,file,base,vv,(x,y)=>sp.some(s=>Math.hypot(s[0]-x,s[1]-y)<1.7)?[c[0]+(rnd()-.5)*30,c[1]+(rnd()-.5)*30,c[2]+(rnd()-.5)*30,255]:null)}
const metal=(n,f,c)=>nt(n,f,c,10,(x,y,cc)=>(x==0||y==0||x==15||y==15)?dk(cc,22):((x+y)%6==0?[Math.min(255,cc[0]+20),Math.min(255,cc[1]+20),Math.min(255,cc[2]+20),255]:null));
// --- blocos base
nt('white',null,[255,255,255],0);
nt('gt','grass_block_top',[200,200,200],34);
nt('gs','grass_block_side',[134,96,67],26,(x,y)=>y<3+(rnd()<.4?1:0)?[100+rnd()*20,165+rnd()*25,65,255]:null);
nt('dirt','dirt',[134,96,67],30);nt('stone','stone',[125,125,125],26);nt('cobble','cobblestone',[118,118,118],44,cobP);
nt('sand','sand',[219,207,142],14);nt('gravel','gravel',[130,125,122],56);
bark('logs','oak_log',[102,81,50]);rings('logt','oak_log_top',[160,130,80]);
nt('leaves','oak_leaves',[205,205,205],80);plank('planks','oak_planks',[170,135,80]);
nt('water','water_still',[40,90,200],20,(x,y,c)=>[c[0],c[1],c[2],150]);
nt('bedrock','bedrock',[60,60,60],70);nt('snow','snow',[245,248,250],8);
nt('snows','grass_block_snow',[134,96,67],26,(x,y)=>y<4?[240,245,250,255]:null);
nt('ice','ice',[150,200,240],20,(x,y,c)=>[c[0],c[1],c[2],200]);
nt('cacs','cactus_side',[30,120,40],25,(x,y)=>(x%5==2)?[190,225,170,255]:null);
nt('cact','cactus_top',[40,140,50],15,(x,y)=>(x==0||y==0||x==15||y==15)?[20,90,30,255]:null);
oreT('coal','coal_ore',[25,25,25]);oreT('iron','iron_ore',[215,170,140]);oreT('gold','gold_ore',[250,215,50]);oreT('dia','diamond_ore',[80,230,230]);
tile('glass',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++){if(x==0||y==0||x==15||y==15)p(x,y,200,230,240);else if((x+y)%7==0&&x<9)p(x,y,230,245,255,200);else p(x,y,0,0,0,0)}},'glass');
nt('bricks','bricks',[150,70,55],20,brkP([190,185,180,255]));
nt('sands','sandstone',[216,203,150],14,(x,y,c)=>y%8==7?dk(c,30):null);
nt('ctop','crafting_table_top',[160,120,70],14,(x,y)=>(x%5==0||y%5==0)?[90,60,30,255]:null);
nt('cside','crafting_table_side',[160,120,70],14,(x,y)=>y<4?[120,85,45,255]:(x>3&&x<12&&y>5&&y<12)?[60,60,70,255]:null);
nt('tnts','tnt_side',[200,50,40],10,(x,y)=>(y>5&&y<10)?[235,235,235,255]:null);
nt('tntt','tnt_top',[190,160,110],10,(x,y)=>(x==7||x==8||y==7||y==8)?[60,60,60,255]:null);
nt('obs','obsidian',[20,12,35],14);
nt('glow','glowstone',[240,200,110],40,(x,y,c)=>(x+y)%5==0?[255,240,170,255]:null);
nt('lava','lava_still',[230,90,20],50,()=>rnd()<.2?[255,200,50,255]:null);
// --- madeiras
const WOODS={birch:['Bétula',[215,215,205],[195,175,120],215],spruce:['Pinheiro',[60,45,30],[115,85,50],150],jungle:['Selva',[85,70,35],[160,115,80],190],acacia:['Acácia',[105,100,90],[170,90,50],210],dark_oak:['Carvalho escuro',[45,35,20],[65,43,20],175]};
for(const w in WOODS){const[,b,pl,lg]=WOODS[w];bark(w+'_log',w+'_log',b);rings(w+'_logt',w+'_log_top',pl);plank(w+'_planks',w+'_planks',pl);nt(w+'_leaves',w+'_leaves',[lg,lg,lg],80)}
// --- pedras e terrenos
nt('smooth_stone','smooth_stone',[160,160,160],8);
nt('stonebr','stone_bricks',[125,125,125],14,(x,y,c)=>(y%8==7||(x+(y>>3)*4)%8==7)?dk(c,40):null);
nt('mcobble','mossy_cobblestone',[110,125,100],44,cobP);
nt('mstonebr','mossy_stone_bricks',[110,125,100],14,(x,y,c)=>(y%8==7||(x+(y>>3)*4)%8==7)?dk(c,40):null);
nt('granite','granite',[150,105,90],30);nt('diorite','diorite',[190,190,190],30,()=>rnd()<.1?[110,110,110,255]:null);nt('andesite','andesite',[135,135,135],30);
nt('cdirt','coarse_dirt',[120,85,60],44);
nt('podt','podzol_top',[95,70,40],30);nt('pods','podzol_side',[134,96,67],26,(x,y)=>y<4?[100,72,40,255]:null);
nt('myct','mycelium_top',[110,95,115],24);nt('mycs','mycelium_side',[134,96,67],26,(x,y)=>y<4?[115,100,120,255]:null);
nt('clay','clay',[160,165,180],10);nt('rsand','red_sand',[190,105,50],14);
nt('rsandt','red_sandstone_top',[180,95,40],10);nt('rsandb','red_sandstone_bottom',[180,95,40],10);nt('rsands','red_sandstone',[185,100,45],14,(x,y,c)=>y%8==7?dk(c,30):null);
nt('sandt','sandstone_top',[216,203,150],10);nt('sandb','sandstone_bottom',[216,203,150],10);
nt('terra','terracotta',[150,92,66],10);nt('pice','packed_ice',[140,180,235],20);
metal('coalb','coal_block',[25,25,25]);metal('ironb','iron_block',[220,220,220]);metal('goldb','gold_block',[250,215,60]);metal('diab','diamond_block',[90,230,220]);
metal('emb','emerald_block',[60,210,100]);metal('lapb','lapis_block',[40,70,170]);metal('redb','redstone_block',[190,20,10]);metal('copb','copper_block',[200,110,75]);
nt('qside','quartz_block_side',[235,230,224],8);nt('qtop','quartz_block_top',[238,233,227],6);nt('qbot','quartz_block_bottom',[232,227,221],6);
nt('nrack','netherrack',[110,40,40],40);nt('ssand','soul_sand',[85,65,50],24);
nt('nbricks','nether_bricks',[45,20,25],10,brkP([25,10,14,255]));nt('endst','end_stone',[220,220,160],20);
nt('sponge','sponge',[200,200,70],24,(x,y)=>((x*7+y*3)%11==0)?[150,150,40,255]:null);
nt('bookshelf','bookshelf',[170,135,80],12,(x,y)=>{if((y>2&&y<7)||(y>8&&y<13)){const k=[[150,40,40],[40,90,150],[60,130,60],[160,130,40]][(x>>1)%4];return[k[0],k[1],k[2],255]}return null});
nt('furnf','furnace_front',[118,118,118],30,(x,y)=>(x>3&&x<12&&y>7&&y<13)?[35,35,35,255]:(x>3&&x<12&&y>2&&y<6)?[60,60,60,255]:null);
nt('furns','furnace_side',[118,118,118],30,cobP);nt('furnt','furnace_top',[105,105,105],20);
nt('pumps','pumpkin_side',[215,125,20],16,(x,y,c)=>x%4==0?dk(c,30):null);nt('pumpt','pumpkin_top',[190,110,20],14,(x,y)=>(x>6&&x<9&&y>6&&y<9)?[90,110,30,255]:null);
nt('melons','melon_side',[120,170,40],20,(x,y,c)=>x%5<2?[80,130,30,255]:null);nt('melont','melon_top',[100,150,35],16);
nt('hays','hay_block_side',[205,170,30],24,(x,y,c)=>(x%4==0)?dk(c,40):(y>5&&y<10)?[120,80,30,255]:null);nt('hayt','hay_block_top',[200,165,35],20);
oreT('redore','redstone_ore',[210,20,20]);oreT('lapore','lapis_ore',[40,70,190]);oreT('emore','emerald_ore',[30,200,90]);oreT('copore','copper_ore',[210,120,80]);
oreT('nqore','nether_quartz_ore',[235,230,224],[110,40,40],40);
nt('deep','deepslate',[75,75,80],20,(x,y,c)=>(y%6==0)?dk(c,12):null);
nt('magma','magma',[140,40,10],30,()=>rnd()<.25?[255,150,30,255]:null);
nt('slant','sea_lantern',[180,215,205],20,(x,y)=>(x%8==0||y%8==0)?[90,140,130,255]:null);
nt('prism','prismarine',[90,160,145],30);
nt('bones','bone_block_side',[225,220,195],14,(x,y,c)=>x%5==0?dk(c,25):null);nt('bonet','bone_block_top',[225,220,195],14,(x,y,c)=>(Math.abs(x-7.5)+Math.abs(y-7.5)<4)?dk(c,25):null);
const WCOL={white:[233,236,236],orange:[240,118,19],magenta:[189,68,179],light_blue:[58,175,217],yellow:[248,198,39],lime:[112,185,25],pink:[237,141,172],gray:[62,68,71],light_gray:[142,142,134],cyan:[21,137,145],purple:[121,42,172],blue:[53,57,157],brown:[114,71,40],green:[84,109,27],red:[160,39,34],black:[20,21,25]};
const WPT={white:'branca',orange:'laranja',magenta:'magenta',light_blue:'azul-claro',yellow:'amarela',lime:'verde-limão',pink:'rosa',gray:'cinza',light_gray:'cinza-claro',cyan:'ciano',purple:'roxa',blue:'azul',brown:'marrom',green:'verde',red:'vermelha',black:'preta'};
for(const c in WCOL){nt('wool_'+c,c+'_wool',WCOL[c],18);nt('conc_'+c,c+'_concrete',WCOL[c],4)}
// plantas (cruzadas)
tile('torch',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,0,0,0,0);for(let y=6;y<16;y++){p(7,y,120,85,45);p(8,y,100,70,35)}for(let y=3;y<6;y++){p(7,y,255,210,60);p(8,y,255,170,30)}p(7,2,255,240,150)},'torch');
tile('tgrass',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,0,0,0,0);for(const x of[3,5,7,9,11,13]){const h=6+((x*7)%7);for(let y=16-h;y<16;y++)p(x,y,170+rnd()*30,170+rnd()*30,170+rnd()*30);}},'short_grass');
tile('dande',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,0,0,0,0);for(let y=7;y<16;y++)p(8,y,60,140,50);for(let y=4;y<8;y++)for(let x=6;x<=10;x++)p(x,y,250,225,40)},'dandelion');
tile('poppy',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,0,0,0,0);for(let y=7;y<16;y++)p(8,y,60,140,50);for(let y=3;y<8;y++)for(let x=6;x<=10;x++)p(x,y,205,30,30);p(8,5,30,20,20)},'poppy');
tile('dbush',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,0,0,0,0);for(let i=0;i<16;i++){p(8,15-i/1.6|0,120,85,45);p(3+(i>>1),6+(i>>2),120,85,45);p(13-(i>>1),5+(i>>2),120,85,45)}},'dead_bush');
// rostos de mobs
tile('cface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,150+rnd()*20,150+rnd()*15,60);
 for(const[cx,cy]of[[4,6],[11,6]])for(let y=-2;y<=2;y++)for(let x=-2;x<=2;x++)if(x*x+y*y<=5)p(cx+x,cy+y,230,120,30);
 for(let x=3;x<=12;x++)p(x,11+((x%2)?1:0),50,35,15)});
tile('zface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,90+rnd()*15,150+rnd()*15,80);
 for(const[a,b,c,d]of[[3,6,5,7],[10,6,12,7]])for(let y=b;y<=d;y++)for(let x=a;x<=c;x++)p(x,y,30,30,130);for(let x=5;x<=10;x++)p(x,11,40,60,40)});
tile('pface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,240,160+rnd()*10,170);
 for(let y=9;y<=12;y++)for(let x=5;x<=10;x++)p(x,y,220,120,130);p(6,10,80,30,40);p(9,10,80,30,40);p(3,5,0,0,0);p(12,5,0,0,0)});
tile('face',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,235,235,235);
 for(let y=10;y<=13;y++)for(let x=4;x<=11;x++)p(x,y,255,225,205);p(3,6,0,0,0);p(12,6,0,0,0);p(4,6,0,0,0);p(11,6,0,0,0)});
tile('sface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,205,205,198);
 for(const[a,b,c,d]of[[3,5,5,7],[10,5,12,7],[7,9,8,10]])for(let y=b;y<=d;y++)for(let x=a;x<=c;x++)p(x,y,40,40,40);for(let x=4;x<=11;x++)p(x,12,60,60,60)});
tile('spface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,60+rnd()*15,45,40);for(const[x,y]of[[3,5],[4,5],[3,6],[4,6],[11,5],[12,5],[11,6],[12,6],[6,4],[9,4]])p(x,y,220,30,30);for(let x=6;x<=9;x++)p(x,11,20,10,10)});
{const ord=[...Array(256).keys()].sort(()=>rnd()-.5);
 for(let k=0;k<10;k++)tile('crack'+k,p=>{for(let i=0;i<(k+1)*22&&i<256;i++)p(ord[i]&15,ord[i]>>4,0,0,0,170)})}

/* ---------- pintores de ícones (itens) ---------- */
const rc=(p,x0,y0,x1,y1,c,v=0)=>{for(let y=y0;y<=y1;y++)for(let x=x0;x<=x1;x++){const n=(rnd()-.5)*v;p(x,y,c[0]+n,c[1]+n,c[2]+n)}};
const line=(p,x0,y0,x1,y1,c,w=1)=>{const n=Math.max(Math.abs(x1-x0),Math.abs(y1-y0),1);for(let i=0;i<=n;i++){const x=Math.round(x0+(x1-x0)*i/n),y=Math.round(y0+(y1-y0)*i/n);for(let k=0;k<w;k++)p(x+k,y,c[0],c[1],c[2])}};
const el=(p,cx,cy,rx,ry,c,v=20)=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)if(((x-cx)/rx)**2+((y-cy)/ry)**2<=1){const n=(rnd()-.5)*v;p(x,y,c[0]+n,c[1]+n,c[2]+n)}};
const sd=(c,d)=>[c[0]+d,c[1]+d,c[2]+d];
const WD=[120,85,45];
const toolP=(k,c)=>p=>{const d=sd(c,-45);
 if(k=='sword'){line(p,13,2,6,9,c,2);line(p,12,2,5,9,d,1);line(p,4,8,8,12,[90,60,30],1);line(p,5,8,9,12,[110,75,40],1);line(p,3,13,5,11,WD,1);line(p,4,13,6,11,[95,65,35],1);return}
 line(p,2,14,11,5,WD,1);line(p,3,14,12,5,[95,65,35],1);
 if(k=='pickaxe'){for(let x=4;x<=13;x++){p(x,3,...c);p(x,4,...d)}for(let y=3;y<=10;y++){p(12,y,...c);p(13,y,...d)}}
 else if(k=='axe'){for(let y=3;y<=7;y++){const a=y==3?9:y==7?10:8,b=y==3?12:y==7?11:13;for(let x=a;x<=b;x++)p(x,y,...(x==a?d:c))}}
 else if(k=='shovel')el(p,12,4,2.6,3.2,c,12);
 else if(k=='hoe'){for(let x=7;x<=12;x++){p(x,3,...c);p(x,4,...d)}p(7,5,...c);p(7,6,...d)}};
const armorP=(i,c)=>p=>{const d=sd(c,-50),l=sd(c,25);
 if(i==0){rc(p,3,4,12,9,c,18);rc(p,5,8,10,9,[0,0,0,0].slice(0,3));for(let y=7;y<=9;y++)for(let x=5;x<=10;x++)p(x,y,0,0,0,0);rc(p,3,4,12,4,l);rc(p,3,8,4,9,d);rc(p,11,8,12,9,d)}
 else if(i==1){rc(p,2,3,13,5,c,18);rc(p,4,6,11,13,c,18);rc(p,2,6,3,9,d);rc(p,12,6,13,9,d);rc(p,6,3,9,4,[0,0,0]);for(let y=3;y<=4;y++)for(let x=6;x<=9;x++)p(x,y,0,0,0,0);rc(p,7,6,8,13,d)}
 else if(i==2){rc(p,4,3,11,6,c,18);rc(p,4,7,7,13,c,18);rc(p,8,7,11,13,c,18);rc(p,4,3,11,3,l);rc(p,7,7,8,13,d);for(let y=7;y<=13;y++)p(7,y,0,0,0,0)}
 else{rc(p,3,8,6,12,c,18);rc(p,9,8,12,12,c,18);rc(p,2,12,6,13,d);rc(p,9,12,13,13,d);rc(p,3,8,6,8,l);rc(p,9,8,12,8,l)}};
const ingotP=c=>p=>{for(let y=6;y<11;y++)for(let x=3+(10-y);x<10+(10-y);x++)p(x,y,c[0]-(y-6)*10,c[1]-(y-6)*10,c[2]-(y-6)*10)};
const gemP=c=>p=>{for(let y=3;y<13;y++){const w=y<8?y-3:12-y;for(let x=8-w;x<=8+w;x++)p(x,y,c[0]+(x*7%30)-15,c[1]+(y*5%20)-10,c[2])}};
const dustP=c=>p=>{for(let i=0;i<46;i++)p(3+(rnd()*10|0),6+(rnd()*6|0),c[0]+(rnd()-.5)*30,c[1]+(rnd()-.5)*30,c[2]+(rnd()-.5)*30)};
const blobP=(c,c2)=>p=>{el(p,8,8,5.5,4.5,c);el(p,8,8,3.5,2.5,c2||sd(c,25))};
const roundP=c=>p=>{el(p,8,8,5,5,c,10);p(6,6,...sd(c,60))};
const nugP=c=>p=>el(p,8,8,2.2,2.2,c,10);
const stickP=p=>{for(let i=0;i<10;i++){p(3+i,12-i,130,95,50);p(4+i,12-i,100,70,35)}};
const coalP=c=>p=>{el(p,8,8,5,4.5,c);p(6,6,...sd(c,40));p(10,9,...sd(c,30))};
const strP=p=>{for(let i=0;i<14;i++)p(2+i,13-i+((i%4<2)?0:1),235,235,235)};
const featP=p=>{line(p,3,13,12,3,[240,240,240],2);line(p,3,13,8,8,[200,200,200],1)};
const boneP=p=>{line(p,3,13,12,4,[230,228,215],2);for(const[x,y]of[[2,12],[3,14],[11,3],[13,5]])p(x,y,230,228,215)};
const paperP=p=>rc(p,4,3,11,12,[240,240,235],10);
const bookP=p=>{rc(p,3,3,12,13,[120,60,30],12);rc(p,4,4,11,12,[235,225,200]);rc(p,3,3,4,13,[90,40,20])};
const brickP=p=>rc(p,3,6,12,10,[160,70,55],18);
const rodP=c=>p=>{line(p,3,13,12,4,c,2)};
const wheatP=p=>{for(let i=0;i<4;i++)line(p,4+i*2,14,5+i*2,3,[210,175,70]);};
const bowlP=p=>{for(let y=7;y<12;y++){const w=y-7;for(let x=3+w*.5;x<=12-w*.5;x++)p(x|0,y,120,85,50)}};
const bucketP=(c,f)=>p=>{for(let y=4;y<13;y++){const w=(y-4)*.3;for(let x=4+w|0;x<=11-w|0;x++)p(x,y,c[0]-(x%2)*10,c[1],c[2])}if(f)rc(p,5,5,10,6,f)};
const bowP=p=>{for(let i=0;i<12;i++){p(3+(i<6?i*.6:(11-i)*.6)|0,2+i,120,85,45)}line(p,4,2,4,13,[220,220,220])};
const arrowP=p=>{line(p,3,13,12,4,[130,95,50]);rc(p,11,2,13,4,[150,150,150]);line(p,2,12,4,14,[230,230,230])};
const shearsP=p=>{line(p,4,13,10,5,[200,200,200]);line(p,10,13,4,5,[200,200,200]);rc(p,3,12,5,14,[160,40,40]);rc(p,9,12,11,14,[160,40,40])};
const compP=p=>{el(p,8,8,6,6,[180,180,185]);el(p,8,8,4,4,[190,50,50]);p(8,8,20,20,20)};
const clockP=p=>{el(p,8,8,6,6,[240,200,60]);el(p,8,8,4,4,[30,30,60]);line(p,8,8,8,5,[255,255,255]);line(p,8,8,10,8,[255,255,255])};
const fsP=p=>{rc(p,3,8,9,13,[170,170,170],10);rc(p,9,4,13,9,[70,70,75],10)};
const fishRodP=p=>{line(p,3,14,12,3,WD);line(p,12,3,13,11,[230,230,230])};
const meatP=(c,c2)=>p=>{el(p,8,8,6,4.5,c);el(p,8,8,4,3,c2);for(let i=0;i<3;i++)p(11+i,3+i,235,235,225)};
const breadP=p=>{rc(p,3,6,12,10,[200,150,70],14);rc(p,3,6,12,7,[225,175,90])};
const carrotP=c=>p=>{for(let i=0;i<8;i++)for(let k=0;k<(8-i)/2+1;k++)p(4+i+(k>>1),13-i-k,c[0],c[1]+k*4,c[2]);line(p,10,4,13,2,[60,150,50]);line(p,10,4,12,5,[60,150,50])};
const cookieP=p=>{el(p,8,8,5,5,[200,140,70],12);for(const[x,y]of[[6,6],[9,7],[7,10],[10,10]])p(x,y,70,40,20)};
const melonP=p=>{for(let y=4;y<12;y++){const w=y-4;for(let x=4;x<=12-0;x++)if(x-4<=w+1)p(x,y,y>9?60:230,y>9?130:80,y>9?40:80)}};
const pieP=p=>{el(p,8,9,6,4,[210,130,40]);el(p,8,8,4,2.5,[230,170,70])};
const berryP=p=>{for(const[x,y]of[[5,6],[9,5],[7,9],[10,10],[4,11]])el(p,x,y,1.8,1.8,[190,30,50])};
const fishP=c=>p=>{el(p,7,8,5,3,c);for(let i=0;i<4;i++)p(12+(i>>1),6+i,c[0]-30,c[1]-30,c[2]-30);p(4,7,0,0,0)};
const appleP=c=>p=>{el(p,8,9,5,5,c);p(8,3,100,70,30);p(9,3,60,150,50);p(10,4,60,150,50)};
const eyeP=p=>{el(p,8,8,5,4,[110,30,40]);el(p,8,8,2,2,[220,60,60])};
// ---- registro de itens
let NI=IB;const I={},IT={};
function defItem(key,name,file,painter,o={}){tile('i_'+key,painter,file);const id=NI++;I[key]=id;IT[id]={n:name,tile:TN['i_'+key],key,...o};return id}
const TM={wooden:{n:'madeira',t:0,spd:2,c:[160,120,60],dm:0},stone:{n:'pedra',t:1,spd:4,c:[130,130,130],dm:1},iron:{n:'ferro',t:2,spd:6,c:[222,222,222],dm:2},golden:{n:'ouro',t:0,spd:12,c:[250,215,60],dm:0},diamond:{n:'diamante',t:3,spd:8,c:[80,230,230],dm:3}};
const TK=[['pickaxe','Picareta','p',2],['axe','Machado','a',3],['shovel','Pá','s',1],['hoe','Enxada','h',1],['sword','Espada','w',4]];
for(const m in TM)for(const[k,pt,code,base]of TK)defItem(m+'_'+k,pt+' de '+TM[m].n,m+'_'+k,toolP(k,TM[m].c),{tool:code,tier:TM[m].t,spd:TM[m].spd,dmg:base+TM[m].dm});
const AM={leather:{n:'couro',c:[150,90,50],p:[1,3,2,1]},chainmail:{n:'malha',c:[170,170,175],p:[2,5,4,1]},iron:{n:'ferro',c:[222,222,222],p:[2,6,5,2]},golden:{n:'ouro',c:[250,215,60],p:[2,5,3,1]},diamond:{n:'diamante',c:[80,230,230],p:[3,8,6,3]}};
const AK=[['helmet','Capacete'],['chestplate','Peitoral'],['leggings','Calças'],['boots','Botas']];
for(const m in AM)AK.forEach(([k,pt],i)=>defItem(m+'_'+k,pt+' de '+AM[m].n,m+'_'+k,armorP(i,AM[m].c),{armor:i,pts:AM[m].p[i],ac:AM[m].c.map(v=>v/255)}));
defItem('stick','Graveto','stick',stickP);defItem('coal','Carvão','coal',coalP([35,35,35]));defItem('charcoal','Carvão vegetal','charcoal',coalP([60,50,45]));
defItem('iron_ingot','Barra de ferro','iron_ingot',ingotP([215,215,215]));defItem('gold_ingot','Barra de ouro','gold_ingot',ingotP([250,215,60]));defItem('copper_ingot','Barra de cobre','copper_ingot',ingotP([200,110,75]));
defItem('iron_nugget','Pepita de ferro','iron_nugget',nugP([215,215,215]));defItem('gold_nugget','Pepita de ouro','gold_nugget',nugP([250,215,60]));
defItem('diamond','Diamante','diamond',gemP([80,230,230]));defItem('emerald','Esmeralda','emerald',gemP([40,200,90]));defItem('quartz','Quartzo do Nether','quartz',gemP([235,230,224]));
defItem('lapis','Lápis-lazúli','lapis_lazuli',blobP([40,70,190]));defItem('redstone','Redstone','redstone',dustP([200,20,20]));defItem('glowdust','Pó de glowstone','glowstone_dust',dustP([240,200,90]));
defItem('gunpowder','Pólvora','gunpowder',dustP([90,90,95]));defItem('sugar','Açúcar','sugar',dustP([240,240,240]));
defItem('string','Linha','string',strP);defItem('feather','Pena','feather',featP);defItem('leather','Couro','leather',blobP([150,90,50]));defItem('bone','Osso','bone',boneP);
defItem('flint','Sílex','flint',blobP([60,60,65]));defItem('clay_ball','Bola de argila','clay_ball',roundP([160,165,180]));defItem('brick','Tijolo','brick',brickP);
defItem('paper','Papel','paper',paperP);defItem('book','Livro','book',bookP);defItem('slime','Bola de slime','slime_ball',roundP([110,190,90]));
defItem('ender_pearl','Pérola do Ender','ender_pearl',roundP([20,110,95]));defItem('blaze_rod','Vara de blaze','blaze_rod',rodP([240,170,30]));
defItem('egg','Ovo','egg',roundP([225,205,170]));defItem('wheat','Trigo','wheat',wheatP);defItem('snowball','Bola de neve','snowball',roundP([240,245,250]));defItem('bowl','Tigela','bowl',bowlP);
defItem('bucket','Balde','bucket',bucketP([190,190,195]));defItem('water_bucket','Balde de água','water_bucket',bucketP([190,190,195],[40,90,220]));defItem('lava_bucket','Balde de lava','lava_bucket',bucketP([190,190,195],[240,100,20]));
defItem('flint_steel','Isqueiro','flint_and_steel',fsP);defItem('bow','Arco','bow',bowP);defItem('arrow','Flecha','arrow',arrowP);defItem('shears','Tesoura','shears',shearsP);
defItem('fishing_rod','Vara de pescar','fishing_rod',fishRodP);defItem('compass','Bússola','compass',compP);defItem('clock','Relógio','clock',clockP);
defItem('apple','Maçã','apple',appleP([205,30,30]),{food:4});defItem('golden_apple','Maçã dourada','golden_apple',appleP([250,210,60]),{food:4,heal:6});
defItem('bread','Pão','bread',breadP,{food:5});defItem('carrot','Cenoura','carrot',carrotP([240,130,20]),{food:3});defItem('golden_carrot','Cenoura dourada','golden_carrot',carrotP([250,210,50]),{food:6});
defItem('potato','Batata','potato',blobP([200,160,90]),{food:1});defItem('baked_potato','Batata assada','baked_potato',blobP([190,130,60],[240,220,150]),{food:5});
defItem('beef','Carne crua','beef',meatP([235,225,220],[170,50,45]),{food:3});defItem('cooked_beef','Bife','cooked_beef',meatP([130,80,40],[110,60,30]),{food:8});
defItem('porkchop','Porco cru','porkchop',meatP([255,215,215],[240,140,150]),{food:3});defItem('cooked_porkchop','Porco assado','cooked_porkchop',meatP([190,130,70],[150,95,50]),{food:8});
defItem('chicken','Frango cru','chicken',meatP([240,225,210],[225,170,160]),{food:2});defItem('cooked_chicken','Frango assado','cooked_chicken',meatP([210,150,70],[170,110,50]),{food:6});
defItem('mutton','Carneiro cru','mutton',meatP([235,215,210],[200,80,90]),{food:2});defItem('cooked_mutton','Carneiro assado','cooked_mutton',meatP([160,95,60],[130,70,40]),{food:6});
defItem('rotten','Carne podre','rotten_flesh',meatP([110,120,60],[90,100,50]),{food:4});defItem('cookie','Biscoito','cookie',cookieP,{food:2});defItem('melon_slice','Fatia de melancia','melon_slice',melonP,{food:2});
defItem('pumpkin_pie','Torta de abóbora','pumpkin_pie',pieP,{food:8});defItem('berries','Frutas silvestres','sweet_berries',berryP,{food:2});defItem('spider_eye','Olho de aranha','spider_eye',eyeP,{food:2});
defItem('cod','Bacalhau cru','cod',fishP([190,160,120]),{food:2});defItem('cooked_cod','Bacalhau assado','cooked_cod',fishP([170,120,70]),{food:5});
defItem('salmon','Salmão cru','salmon',fishP([210,100,90]),{food:2});defItem('cooked_salmon','Salmão assado','cooked_salmon',fishP([200,120,80]),{food:6});
defItem('stew','Ensopado de cogumelos','mushroom_stew',bowlP,{food:6});

/* ================= BLOCOS ================= */
const BL=[];
function blk(id,n,t,o={}){const R=x=>typeof x=='string'?TN[x]:x;t=Array.isArray(t)?t.map(R):[R(t),R(t),R(t)];BL[id]={n,t,s:1,hard:1,...o}}
blk(0,'Ar',0,{s:0});BL[0].air=1;
const RK=(h,need=0,o={})=>({hard:h,mat:'r',need,...o}),WDm=h=>({hard:h,mat:'w'}),DT=h=>({hard:h,mat:'d'});
blk(1,'Grama',['gt','dirt','gs'],{tint:1,...DT(.6)});blk(2,'Terra','dirt',DT(.5));blk(3,'Pedra','stone',RK(1.5,0,{drop:4}));blk(4,'Pedregulho','cobble',RK(2));
blk(5,'Areia','sand',DT(.5));blk(6,'Cascalho','gravel',DT(.6));blk(7,'Tronco de carvalho',['logt','logt','logs'],WDm(2));
blk(8,'Folhas de carvalho','leaves',{tint:1,leaf:1,...WDm(.2)});blk(9,'Tábuas de carvalho','planks',WDm(2));
blk(10,'Água','water',{s:0,tr:1,liq:1,hard:1e9});blk(11,'Bedrock','bedrock',{hard:1e9});
blk(12,'Grama nevada',['snow','dirt','snows'],{...DT(.6),drop:2});blk(13,'Gelo','ice',{tr:1,...RK(.5,-1),drop:0});blk(14,'Cacto',['cact','cact','cacs'],DT(.4));
blk(15,'Minério de carvão','coal',RK(3,0,{drop:I.coal}));blk(16,'Minério de ferro','iron',RK(3,1,{drop:I.iron_ingot}));
blk(17,'Minério de ouro','gold',RK(3,2,{drop:I.gold_ingot}));blk(18,'Minério de diamante','dia',RK(3,2,{drop:I.diamond}));
blk(19,'Vidro','glass',{tr:1,...DT(.3),drop:0});blk(20,'Tijolos','bricks',RK(2));blk(21,'Arenito',['sandt','sandb','sands'],RK(.8));
blk(22,'Mesa de trabalho',['ctop','planks','cside'],WDm(2.5));blk(23,'TNT',['tntt','tntt','tnts'],{hard:0});
blk(24,'Obsidiana','obs',RK(50,3));blk(25,'Pedra luminosa','glow',{...DT(.3),em:1,emit:1});blk(26,'Lava','lava',{s:0,liq:1,hard:1e9,em:1});blk(27,'Neve','snow',DT(.2));
let NB=28;const B={};
function nbk(key,n,t,o){B[key]=NB;blk(NB,n,t,o);return NB++}
const LEAFC={birch:[.5,.68,.3],spruce:[.36,.58,.36],jungle:[.3,.78,.2],acacia:[.62,.75,.25],dark_oak:[.3,.55,.2]};
for(const w in WOODS){const n=WOODS[w][0];nbk(w+'_log','Tronco de '+n.toLowerCase(),[w+'_logt',w+'_logt',w+'_log'],WDm(2));nbk(w+'_planks','Tábuas de '+n.toLowerCase(),w+'_planks',WDm(2));nbk(w+'_leaves','Folhas de '+n.toLowerCase(),w+'_leaves',{tint:1,tc:LEAFC[w],leaf:1,...WDm(.2)})}
nbk('smooth_stone','Pedra lisa','smooth_stone',RK(2));nbk('stonebr','Tijolos de pedra','stonebr',RK(1.5));nbk('mcobble','Pedregulho musgoso','mcobble',RK(2));nbk('mstonebr','Tijolos de pedra musgosos','mstonebr',RK(1.5));
nbk('granite','Granito','granite',RK(1.5));nbk('diorite','Diorito','diorite',RK(1.5));nbk('andesite','Andesito','andesite',RK(1.5));
nbk('cdirt','Terra grossa','cdirt',DT(.5));nbk('podzol','Podzol',['podt','dirt','pods'],{...DT(.5),drop:2});nbk('mycelium','Micélio',['myct','dirt','mycs'],{...DT(.6),drop:2});
nbk('clay','Argila','clay',{...DT(.6),drop:I.clay_ball});nbk('red_sand','Areia vermelha','rsand',DT(.5));nbk('red_sandstone','Arenito vermelho',['rsandt','rsandb','rsands'],RK(.8));
nbk('terracotta','Terracota','terra',RK(1.25));nbk('packed_ice','Gelo compactado','pice',RK(.5,-1,{drop:0}));
nbk('coal_block','Bloco de carvão','coalb',RK(5));nbk('iron_block','Bloco de ferro','ironb',RK(5,1));nbk('gold_block','Bloco de ouro','goldb',RK(3,2));nbk('diamond_block','Bloco de diamante','diab',RK(5,2));
nbk('emerald_block','Bloco de esmeralda','emb',RK(5,2));nbk('lapis_block','Bloco de lápis-lazúli','lapb',RK(3,1));nbk('redstone_block','Bloco de redstone','redb',RK(5));nbk('copper_block','Bloco de cobre','copb',RK(3,1));
nbk('quartz_block','Bloco de quartzo',['qtop','qbot','qside'],RK(.8));nbk('netherrack','Netherrack','nrack',RK(.4));nbk('soul_sand','Areia de almas','ssand',DT(.5));
nbk('nether_bricks','Tijolos do Nether','nbricks',RK(2));nbk('end_stone','Pedra do End','endst',RK(3));nbk('sponge','Esponja','sponge',DT(.6));
nbk('bookshelf','Estante de livros',['planks','planks','bookshelf'],{...WDm(1.5),drop:I.book});nbk('furnace','Fornalha',['furnt','furnt','furnf'],RK(3.5));
nbk('pumpkin','Abóbora',['pumpt','pumpt','pumps'],WDm(1));nbk('melon','Melancia',['melont','melont','melons'],WDm(1));nbk('hay','Fardo de feno',['hayt','hayt','hays'],DT(.5));
nbk('redstone_ore','Minério de redstone','redore',RK(3,2,{drop:I.redstone,dropn:[4,5]}));nbk('lapis_ore','Minério de lápis-lazúli','lapore',RK(3,1,{drop:I.lapis,dropn:[4,8]}));
nbk('emerald_ore','Minério de esmeralda','emore',RK(3,2,{drop:I.emerald}));nbk('copper_ore','Minério de cobre','copore',RK(3,1,{drop:I.copper_ingot,dropn:[2,3]}));
nbk('quartz_ore','Minério de quartzo','nqore',RK(3,0,{drop:I.quartz}));nbk('deepslate','Ardósia profunda','deep',RK(3,0,{drop:4}));
nbk('magma','Bloco de magma','magma',{...RK(.5),em:1});nbk('sea_lantern','Lanterna do mar','slant',{...DT(.3),em:1,emit:1,drop:I.quartz});nbk('prismarine','Prismarinho','prism',RK(1.5));
nbk('bone_block','Bloco de osso',['bonet','bonet','bones'],RK(2));
for(const c in WCOL)nbk('wool_'+c,'Lã '+WPT[c],'wool_'+c,{...DT(.8),drop:undefined});
for(const c in WCOL)nbk('conc_'+c,'Concreto '+WPT[c],'conc_'+c,RK(1.8));
nbk('torch','Tocha','torch',{cross:1,s:0,hard:0,mat:'d',em:1,emit:1});
nbk('tallgrass','Grama alta','tgrass',{cross:1,s:0,hard:0,mat:'d',tint:1,dropf:()=>Math.random()<.12?I.wheat:0});
nbk('dandelion','Dente-de-leão','dande',{cross:1,s:0,hard:0,mat:'d'});nbk('poppy','Papoula','poppy',{cross:1,s:0,hard:0,mat:'d'});nbk('deadbush','Arbusto seco','dbush',{cross:1,s:0,hard:0,mat:'d',dropf:()=>Math.random()<.4?I.stick:0});
BL[8].dropf=BL[B.birch_leaves].dropf=()=>{const r=Math.random();return r<.05?I.apple:r<.15?I.stick:0};
for(const w in WOODS)BL[B[w+'_leaves']].dropf=BL[8].dropf;
const nameOf=id=>id<IB?BL[id].n:IT[id].n;
const tileOf=id=>id<IB?BL[id].t[2]:IT[id].tile;
const ALLIDS=[];for(let i=1;i<NB;i++)if(i!=11&&BL[i])ALLIDS.push(i);for(let i=IB;i<NI;i++)ALLIDS.push(i);
const TAG={planks:[9,...Object.keys(WOODS).map(w=>B[w+'_planks'])],cobble:[4,B.mcobble],coalany:[I.coal,I.charcoal]};
const TAGN={planks:'Tábuas (qualquer)',cobble:'Pedregulho',coalany:'Carvão'};
const RECIPES=[];const rec=(o,n,ing)=>RECIPES.push([o,n,ing]);
rec(9,4,[[7,1]]);for(const w in WOODS)rec(B[w+'_planks'],4,[[B[w+'_log'],1]]);
rec(I.stick,4,[['planks',2]]);rec(B.torch,4,[[I.stick,1],['coalany',1]]);rec(22,1,[['planks',4]]);rec(B.furnace,1,[['cobble',8]]);rec(B.bookshelf,1,[['planks',6],[I.leather,3]]);
const MATS={wooden:'planks',stone:'cobble',iron:I.iron_ingot,golden:I.gold_ingot,diamond:I.diamond},TC=[3,3,1,2,2],SC=[2,2,2,2,1];
for(const m in MATS)TK.forEach(([k],i)=>rec(I[m+'_'+k],1,[[MATS[m],TC[i]],[I.stick,SC[i]]]));
const AMAT={leather:I.leather,iron:I.iron_ingot,golden:I.gold_ingot,diamond:I.diamond},AC=[5,8,7,4];
for(const m in AMAT)AK.forEach(([k],i)=>rec(I[m+'_'+k],1,[[AMAT[m],AC[i]]]));
rec(3,1,[['cobble',1]]);rec(B.smooth_stone,1,[[3,1]]);rec(B.stonebr,4,[[3,4]]);rec(19,2,[[5,2]]);rec(21,1,[[5,4]]);rec(B.red_sandstone,1,[[B.red_sand,4]]);
rec(I.brick,1,[[I.clay_ball,1]]);rec(20,1,[[I.brick,4]]);rec(I.clay_ball,4,[[B.clay,1]]);rec(B.quartz_block,1,[[I.quartz,4]]);rec(25,1,[[I.glowdust,4]]);rec(23,1,[[I.gunpowder,5],[5,4]]);
rec(I.bread,1,[[I.wheat,3]]);rec(B.hay,1,[[I.wheat,9]]);rec(I.golden_apple,1,[[I.apple,1],[I.gold_ingot,8]]);rec(B.wool_white,1,[[I.string,4]]);
for(const[b,i]of[['iron_block','iron_ingot'],['gold_block','gold_ingot'],['diamond_block','diamond'],['emerald_block','emerald'],['lapis_block','lapis'],['redstone_block','redstone'],['coal_block','coal'],['copper_block','copper_ingot']]){rec(B[b],1,[[I[i],9]]);rec(I[i],9,[[B[b],1]])}
for(const[a,b]of[['beef','cooked_beef'],['porkchop','cooked_porkchop'],['chicken','cooked_chicken'],['mutton','cooked_mutton'],['cod','cooked_cod'],['salmon','cooked_salmon'],['potato','baked_potato']])rec(I[b],1,[[I[a],1]]);
const ARM={};for(let i=IB;i<NI;i++)if(IT[i].armor!==undefined)ARM[i]=IT[i];

/* ================= TEXTURA GL + SHADERS ================= */
const VS=`#version 300 es
layout(location=0) in vec3 p;layout(location=1) in vec2 uv;layout(location=2) in vec3 col;layout(location=3) in vec2 lt;
uniform mat4 M;uniform vec3 eye;out vec2 vuv;out vec3 vc;out vec2 vl;out float vd;
void main(){gl_Position=M*vec4(p,1.);vuv=uv;vc=col;vl=lt;vd=length(p-eye);}`;
const FS=`#version 300 es
precision mediump float;in vec2 vuv;in vec3 vc;in vec2 vl;in float vd;uniform sampler2D T;uniform float day,fn,ff,amb,dark;uniform vec3 fog,stint;float cv(float l){float f=1.-l/15.;return(1.-f)/(f*3.+1.);}out vec4 o;
void main(){vec4 t=texture(T,vuv);if(t.a<.05)discard;float sl=max(vl.x*15.-dark,0.),bl=vl.y*15.;vec3 br=max(max(cv(sl)*stint,cv(bl)*vec3(1.,.85,.68)),vec3(amb));vec3 c=t.rgb*vc*br;float f=clamp((vd-fn)/(ff-fn),0.,1.);o=vec4(mix(c,fog,f),t.a);}`;
function shd(t,s){const x=gl.createShader(t);gl.shaderSource(x,s);gl.compileShader(x);if(!gl.getShaderParameter(x,gl.COMPILE_STATUS))console.error(gl.getShaderInfoLog(x));return x}
const prog=gl.createProgram();gl.attachShader(prog,shd(gl.VERTEX_SHADER,VS));gl.attachShader(prog,shd(gl.FRAGMENT_SHADER,FS));gl.linkProgram(prog);gl.useProgram(prog);
const U={};for(const n of['M','eye','T','day','fn','ff','fog','amb','dark','stint'])U[n]=gl.getUniformLocation(prog,n);
function mkTex(unit){const t=gl.createTexture();gl.activeTexture(gl.TEXTURE0+unit);gl.bindTexture(gl.TEXTURE_2D,t);
 gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MIN_FILTER,gl.NEAREST);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MAG_FILTER,gl.NEAREST);
 gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_S,gl.CLAMP_TO_EDGE);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE);return t}
const tex=mkTex(0),skinTex=mkTex(1);
function uploadAtlas(){gl.activeTexture(gl.TEXTURE0);gl.bindTexture(gl.TEXTURE_2D,tex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,AT)}
uploadAtlas();gl.activeTexture(gl.TEXTURE0);
gl.uniform1i(U.T,0);gl.enable(gl.DEPTH_TEST);gl.blendFunc(gl.SRC_ALPHA,gl.ONE_MINUS_SRC_ALPHA);
function attribs(){const S=40;gl.enableVertexAttribArray(0);gl.vertexAttribPointer(0,3,gl.FLOAT,false,S,0);gl.enableVertexAttribArray(1);gl.vertexAttribPointer(1,2,gl.FLOAT,false,S,12);
 gl.enableVertexAttribArray(2);gl.vertexAttribPointer(2,3,gl.FLOAT,false,S,20);gl.enableVertexAttribArray(3);gl.vertexAttribPointer(3,2,gl.FLOAT,false,S,32)}
function mkMesh(v,i){if(!i.length)return null;const vao=gl.createVertexArray();gl.bindVertexArray(vao);const vb=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,vb);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(v),gl.STATIC_DRAW);
 const ib=gl.createBuffer();gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,ib);gl.bufferData(gl.ELEMENT_ARRAY_BUFFER,new Uint32Array(i),gl.STATIC_DRAW);attribs();return{vao,vb,ib,n:i.length}}
const freeMesh=m=>{if(m){gl.deleteVertexArray(m.vao);gl.deleteBuffer(m.vb);gl.deleteBuffer(m.ib)}};
const dyn={vao:gl.createVertexArray(),vb:gl.createBuffer(),ib:gl.createBuffer()};
gl.bindVertexArray(dyn.vao);gl.bindBuffer(gl.ARRAY_BUFFER,dyn.vb);gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,dyn.ib);attribs();
let DV=[],DI=[],DN=0;
function dflush(mode){if(DI.length){gl.bindVertexArray(dyn.vao);gl.bindBuffer(gl.ARRAY_BUFFER,dyn.vb);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(DV),gl.DYNAMIC_DRAW);
 gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,dyn.ib);gl.bufferData(gl.ELEMENT_ARRAY_BUFFER,new Uint32Array(DI),gl.DYNAMIC_DRAW);gl.drawElements(mode||gl.TRIANGLES,DI.length,gl.UNSIGNED_INT,0)}DV=[];DI=[];DN=0}
function persp(fov,a,n,f){const t=1/Math.tan(fov/2);return[t/a,0,0,0,0,t,0,0,0,0,(f+n)/(n-f),-1,0,0,2*f*n/(n-f),0]}
function mul(a,b){const o=new Array(16);for(let c=0;c<4;c++)for(let r=0;r<4;r++){let s=0;for(let k=0;k<4;k++)s+=a[k*4+r]*b[c*4+k];o[c*4+r]=s}return o}
function look(e,f){let zx=-f[0],zy=-f[1],zz=-f[2];let xx=zz,xy=0,xz=-zx;let l=Math.hypot(xx,xz)||1;xx/=l;xz/=l;const yx=zy*xz-zz*xy,yy=zz*xx-zx*xz,yz=zx*xy-zy*xx;
 return[xx,yx,zx,0,xy,yy,zy,0,xz,yz,zz,0,-(xx*e[0]+xy*e[1]+xz*e[2]),-(yx*e[0]+yy*e[1]+yz*e[2]),-(zx*e[0]+zy*e[1]+zz*e[2]),1]}

/* ================= EXTRA: tiles, itens e blocos com formas ================= */
const NB0=NB,NI0=NI;
const clr=p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,0,0,0,0)};
const DW={oak:[170,135,80],spruce:[115,85,50],birch:[195,175,120],jungle:[160,115,80],acacia:[170,90,50],dark_oak:[65,43,20]};
const WPTN={oak:'carvalho',spruce:'pinheiro',birch:'bétula',jungle:'selva',acacia:'acácia',dark_oak:'carvalho escuro'};
for(const w in DW){const c=DW[w];
 nt('dr_'+w+'_b',w+'_door_bottom',c,12,(x,y,cc)=>(x<2||x>13||y>13)?dk(cc,35):((x>3&&x<12&&y>2&&y<7)?dk(cc,22):((x>=11&&x<=12&&y>7&&y<10)?[210,210,210,255]:null)));
 nt('dr_'+w+'_t',w+'_door_top',c,12,(x,y,cc)=>(x<2||x>13||y<2)?dk(cc,35):((x>3&&x<12&&y>2&&y<9)?[160,205,230,255]:null));
 nt('tr_'+w,w+'_trapdoor',c,12,(x,y,cc)=>((x%8<2)||(y%8<2))?dk(cc,30):null)}
nt('dr_iron_b','iron_door_bottom',[210,210,215],8,(x,y,cc)=>(x<2||x>13||y>13)?dk(cc,30):((x>3&&x<12&&y>2&&y<7)?dk(cc,18):null));
nt('dr_iron_t','iron_door_top',[210,210,215],8,(x,y,cc)=>(x<2||x>13||y<2)?dk(cc,30):((x>3&&x<12&&y>2&&y<9)?[160,205,230,255]:null));
nt('tr_iron','iron_trapdoor',[205,205,210],8,(x,y,cc)=>((x%8<2)||(y%8<2))?dk(cc,30):null);
tile('ladder',p=>{clr(p);for(let y=0;y<16;y++){p(2,y,120,85,45);p(13,y,120,85,45);p(3,y,100,70,35);p(12,y,100,70,35)}for(const y of[2,6,10,14])for(let x=3;x<13;x++){p(x,y,130,95,50);p(x,y+1,110,78,40)}},'ladder');
nt('chest_s','chest_front',[160,110,50],14,(x,y,cc)=>(x==0||y==0||x==15||y==15)?dk(cc,45):((x>6&&x<9&&y>4&&y<8)?[200,200,200,255]:(y==5?dk(cc,25):null)));
nt('chest_t','chest_top',[160,110,50],14,(x,y,cc)=>(x==0||y==0||x==15||y==15)?dk(cc,45):null);
nt('furnf_on','furnace_front_on',[118,118,118],30,(x,y)=>(x>3&&x<12&&y>7&&y<13)?[240,150+((x*7+y)%40),30,255]:(x>3&&x<12&&y>2&&y<6)?[60,60,60,255]:null);
nt('bed_t','bed_top',[190,40,40],14,(x,y)=>y<4?[240,240,240,255]:null);
nt('bed_s','bed_side',[150,110,60],12,(x,y)=>y<9?[190,40,40,255]:null);
nt('farm_d','farmland',[110,75,45],16);nt('farm_w','farmland_moist',[70,45,28],16);
for(let k=0;k<8;k++)tile('wheat_'+k,p=>{clr(p);const h=2+k*2;for(const x of[2,5,8,11,14])for(let y=16-h;y<16;y++)p(x,y,k==7?200:70+k*10,k==7?170:150-k*5,k==7?70:50)},'wheat_stage'+k);
tile('sapling',p=>{clr(p);for(let y=7;y<16;y++)p(8,y,100,70,35);for(let y=2;y<9;y++)for(let x=5;x<12;x++)if(Math.hypot(x-8,y-5)<3.4)p(x,y,60+rnd()*30,150+rnd()*30,50)},'oak_sapling');
nt('rs_dot','redstone_dust_dot',[220,220,220],30);
nt('lamp_off','redstone_lamp',[100,70,40],20,(x,y,c)=>(x%5==0||y%5==0)?dk(c,30):[150,110,60,255]);
nt('lamp_on','redstone_lamp_on',[255,215,120],30,(x,y,c)=>(x%5==0||y%5==0)?[200,150,70,255]:[255,230,150,255]);
tile('rtorch_on',p=>{clr(p);for(let y=6;y<16;y++){p(7,y,120,85,45);p(8,y,100,70,35)}for(let y=3;y<6;y++){p(7,y,255,40,30);p(8,y,200,20,20)}p(7,2,255,120,100)},'redstone_torch');
tile('rtorch_off',p=>{clr(p);for(let y=6;y<16;y++){p(7,y,120,85,45);p(8,y,100,70,35)}for(let y=3;y<6;y++){p(7,y,90,30,30);p(8,y,70,20,20)}},'redstone_torch_off');
nt('pis_s','piston_side',[160,120,70],12,(x,y)=>y<4?[130,130,130,255]:null);
nt('pis_t','piston_top',[160,120,70],12,(x,y)=>(x<3||x>12||y<3||y>12)?[130,130,130,255]:null);
nt('pis_b','piston_bottom',[130,130,130],14);
tile('portal',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++){const v=Math.sin(x*.7+y*.3)*.5+.5;p(x,y,90+v*70,20+v*30,170+v*60,200)}},'nether_portal');
const doorP=c=>p=>{clr(p);rc(p,4,1,11,14,c,12);rc(p,6,3,9,6,[160,205,230]);p(10,9,220,220,220)};
defItem('seeds','Sementes de trigo','wheat_seeds',dustP([120,170,60]));
defItem('saddle','Sela','saddle',blobP([120,70,40]));
defItem('ender_eye','Olho do Ender','ender_eye',roundP([40,120,100]));
for(const w in DW)defItem('door_'+w,'Porta de '+WPTN[w],w+'_door',doorP(DW[w]),{door:w});
defItem('door_iron','Porta de ferro','iron_door',doorP([210,210,215]),{door:'iron'});

/* ---------- formas de bloco ---------- */
const attach=(n,w,d)=>[[0,.5-w,.5-w,d,.5+w,.5+w],[1-d,.5-w,.5-w,1,.5+w,.5+w],[.5-w,0,.5-w,.5+w,d,.5+w],[.5-w,1-d,.5-w,.5+w,1,.5+w],[.5-w,.5-w,0,.5+w,.5+w,d],[.5-w,.5-w,1-d,.5+w,.5+w,1]][n];
const slabBox=mt=>mt&1?[[0,.5,0,1,1,1]]:[[0,0,0,1,.5,1]];
const SD4=[[1,0],[-1,0],[0,1],[0,-1]],ccwI=f=>{const[dx,dz]=SD4[f];return SD4.findIndex(a=>a[0]==dz&&a[1]==-dx)};
const stairAt=(x,y,z,up)=>{const b=getBlock(x,y,z);if(!b||!BL[b].stairs)return -1;const m=getMeta(x,y,z);return(m&4)==up?(m&3):-1};
const stairBox=(mt,x,y,z)=>{const f=mt&3,up=mt&4,y0=up?0:.5,y1=up?.5:1,base=up?[0,.5,0,1,1,1]:[0,0,0,1,.5,1],[fx,fz]=SD4[f],lf=ccwI(f),[lx,lz]=SD4[lf];let shape=0,left=true;
 if(x!==undefined){const take=face=>{const o=stairAt(x+SD4[face][0],y,z+SD4[face][1],up);return o<0||o!=f},opp=[1,0,3,2],ob=stairAt(x+fx,y,z+fz,up);
  if(ob>=0&&(SD4[ob][0]!=0)!=(fx!=0)&&take(opp[ob])){shape=1;left=ob==lf}
  else{const of=stairAt(x-fx,y,z-fz,up);if(of>=0&&(SD4[of][0]!=0)!=(fx!=0)&&take(of)){shape=2;left=of==lf}}}
 const r=[base];for(let qx=0;qx<2;qx++)for(let qz=0;qz<2;qz++){const cx=qx?.25:-.25,cz=qz?.25:-.25,back=cx*fx+cz*fz>0,lq=cx*lx+cz*lz>0,sd=left?lq:!lq,inc=shape==0?back:shape==1?(back&&sd):(back||sd);if(inc)r.push([qx*.5,y0,qz*.5,qx*.5+.5,y1,qz*.5+.5])}
 return r};
const doorBox=mt=>{const f=mt&3,ff=(mt&4)?(f+1)&3:f;return[[[0,0,0,1,1,.1875],[.8125,0,0,1,1,1],[0,0,.8125,1,1,1],[0,0,0,.1875,1,1]][ff]]};
const trapBox=mt=>{const f=mt&3;if(mt&4)return[[[0,0,0,1,1,.1875],[.8125,0,0,1,1,1],[0,0,.8125,1,1,1],[0,0,0,.1875,1,1]][f]];return mt&8?[[0,.8125,0,1,1,1]]:[[0,0,0,1,.1875,1]]};
const ladBox=mt=>[[[0,0,0,.125,1,1]],[[.875,0,0,1,1,1]],[[0,0,0,1,1,.125]],[[0,0,0,1,1,.125]],[[0,0,0,1,1,.125]],[[0,0,.875,1,1,1]]][mt&7].slice(0,1).map(b=>b);
const LADB=[[0,0,0,.125,1,1],[.875,0,0,1,1,1],0,0,[0,0,0,1,1,.125],[0,0,.875,1,1,1]];
const ladBox2=mt=>[LADB[mt&7]||LADB[4]];
const fenceBox=(post,arm)=>(mt,x,y,z)=>{const r=[post],cn=(dx,dz)=>{const b=getBlock(x+dx,y,z+dz);if(!b)return false;const q=BL[b];return q.fence||(q.s&&!q.box&&!q.tr&&!q.cross)};
 if(cn(1,0))r.push(arm[0]);if(cn(-1,0))r.push(arm[1]);if(cn(0,1))r.push(arm[2]);if(cn(0,-1))r.push(arm[3]);return r};
const FENCE=fenceBox([.375,0,.375,.625,1,.625],[[.625,.375,.4375,1,.9375,.5625],[0,.375,.4375,.375,.9375,.5625],[.4375,.375,.625,.5625,.9375,1],[.4375,.375,0,.5625,.9375,.375]]);
const WALL=fenceBox([.25,0,.25,.75,1,.75],[[.75,0,.3125,1,.8125,.6875],[0,0,.3125,.25,.8125,.6875],[.3125,0,.75,.6875,.8125,1],[.3125,0,0,.6875,.8125,.25]]);
const wireBox=(mt,x,y,z)=>{const r=[[.3125,0,.3125,.6875,.03,.6875]],cn=(dx,dz)=>{const b=getBlock(x+dx,y,z+dz);return b&&BL[b].rs};
 if(cn(1,0))r.push([.6875,0,.3125,1,.03,.6875]);if(cn(-1,0))r.push([0,0,.3125,.3125,.03,.6875]);if(cn(0,1))r.push([.3125,0,.6875,.6875,.03,1]);if(cn(0,-1))r.push([.3125,0,0,.6875,.03,.3125]);return r};
const leverBox=mt=>{const n=mt&7;return[[...attach(n,.25,.125),TN.cobble],[...attach(n,.0625,.5),TN.planks]]};
const buttonBox=mt=>[[...attach(mt&7,.1875,(mt&8)?.0625:.125),TN.stone]];
const plateBox=mt=>[[.0625,0,.0625,.9375,(mt&8)?.03:.0625,.9375,TN.stone]];
const headBox=n=>[[.75,0,0,1,1,1],[0,0,0,.25,1,1],[0,.75,0,1,1,1],[0,0,0,1,.25,1],[0,0,.75,1,1,1],[0,0,0,1,1,.25]][n];
const SLABM=[[4,'pedregulho'],[3,'pedra'],[B.smooth_stone,'pedra lisa'],[20,'tijolos'],[B.stonebr,'tijolos de pedra'],[21,'arenito'],[9,'carvalho'],[B.spruce_planks,'pinheiro'],[B.birch_planks,'bétula'],[B.jungle_planks,'selva'],[B.acacia_planks,'acácia'],[B.dark_oak_planks,'carvalho escuro'],[B.quartz_block,'quartzo'],[B.nether_bricks,'tijolos do Nether'],[B.red_sandstone,'arenito vermelho'],[B.mcobble,'pedregulho musgoso']];
const SLAB={},STAIR={};
for(const[m,n]of SLABM){const b=BL[m],o={hard:b.hard,mat:b.mat,need:b.need};
 SLAB[m]=nbk('slab_'+m,'Laje de '+n,b.t.slice(),{...o,box:slabBox,slab:m});STAIR[m]=nbk('stair_'+m,'Escada de '+n,b.t.slice(),{...o,box:stairBox,stairs:1})}
for(const[m,n]of[[9,'carvalho'],[B.spruce_planks,'pinheiro'],[B.birch_planks,'bétula'],[B.jungle_planks,'selva'],[B.acacia_planks,'acácia'],[B.dark_oak_planks,'carvalho escuro']])nbk('fence_'+m,'Cerca de '+n,BL[m].t.slice(),{hard:2,mat:'w',box:FENCE,fence:1,tall:1});
nbk('wall_cobble','Muro de pedregulho',BL[4].t.slice(),{hard:2,mat:'r',need:0,box:WALL,fence:1,tall:1});
nbk('wall_mossy','Muro de pedregulho musgoso',BL[B.mcobble].t.slice(),{hard:2,mat:'r',need:0,box:WALL,fence:1,tall:1});
for(const w of[...Object.keys(DW),'iron']){const tb=TN['dr_'+w+'_b'],tt=TN['dr_'+w+'_t'],ir=w=='iron';
 nbk('door_'+w,'Porta ('+w+')',[tb,tb,tb],{box:doorBox,door:1,iron:ir,tmeta:mt=>mt&8?tt:tb,hard:ir?5:3,mat:ir?'r':'w',need:ir?0:undefined,rs:'use',hide:1,dropm:mt=>(mt&8)?[]:[[I['door_'+w],1]]});
 const tr=TN['tr_'+w];nbk('trap_'+w,'Alçapão ('+w+')',[tr,tr,tr],{box:trapBox,trap:1,iron:ir,hard:ir?5:3,mat:ir?'r':'w',need:ir?0:undefined,rs:'use'})}
nbk('ladder','Escada de mão','ladder',{box:ladBox2,nocol:1,climb:1,s:0,hard:.4,mat:'w'});
nbk('chest','Baú',['chest_t','chest_t','chest_s'],{box:[[.0625,0,.0625,.9375,.875,.9375]],cont:'chest',hard:2.5,mat:'w'});
nbk('furnace_on','Fornalha (acesa)',['furnt','furnt','furnf_on'],{hard:3.5,mat:'r',need:0,cont:'furnace',em:1,emit:1,drop:B.furnace,hide:1});
BL[B.furnace].cont='furnace';
nbk('bed','Cama',['bed_t','planks','bed_s'],{box:[[0,0,0,1,.5625,1]],bed:1,hard:.2,mat:'w'});
nbk('farmland','Terra arada',['farm_d','dirt','dirt'],{box:[[0,0,0,1,.9375,1]],hard:.6,mat:'d',drop:2,ttop:mt=>mt&1?TN.farm_w:TN.farm_d,tick:1,hide:1});
nbk('wheat','Trigo','wheat_0',{cross:1,s:0,hard:0,mat:'d',tmeta:mt=>TN['wheat_'+(mt&7)],tick:1,hide:1,dropm:mt=>mt>=7?[[I.wheat,1],[I.seeds,1+(Math.random()*3|0)]]:[[I.seeds,1]]});
nbk('sapling','Muda de carvalho','sapling',{cross:1,s:0,hard:0,mat:'d',tick:1});
nbk('rs_wire','Pó de redstone','rs_dot',{box:wireBox,nocol:1,s:0,rs:'wire',hard:0,mat:'d',tf:mt=>[.3+((mt&15)/15)*.7,.03,.03],dropm:()=>[[I.redstone,1]]});
nbk('lever','Alavanca','cobble',{box:leverBox,nocol:1,s:0,rs:'lever',hard:.5,mat:'r',tf:mt=>(mt&8)?[1.3,1.05,1.05]:[1,1,1]});
nbk('button','Botão de pedra','stone',{box:buttonBox,nocol:1,s:0,rs:'button',hard:.5,mat:'r'});
nbk('plate','Placa de pressão','stone',{box:plateBox,nocol:1,s:0,rs:'plate',hard:.5,mat:'r'});
nbk('rtorch','Tocha de redstone','rtorch_on',{cross:1,s:0,hard:0,mat:'d',rs:'torch_on',em:1,emit:1});
nbk('rtorch_off','Tocha de redstone (apagada)','rtorch_off',{cross:1,s:0,hard:0,mat:'d',rs:'torch_off',drop:B.rtorch,hide:1});
nbk('lamp','Lâmpada de redstone','lamp_off',{hard:.3,mat:'d',rs:'lamp'});
nbk('lamp_on','Lâmpada de redstone (acesa)','lamp_on',{hard:.3,mat:'d',rs:'lamp',em:1,emit:1,drop:B.lamp,hide:1});
nbk('piston','Pistão',['pis_t','pis_b','pis_s'],{hard:1.5,mat:'r',rs:'piston'});
nbk('pistonhead','Cabeça de pistão','pis_t',{box:mt=>[headBox(mt&7)],hard:1.5,mat:'r',drop:0,hide:1});
nbk('portal','Portal do Nether','portal',{box:mt=>mt?[[.375,0,0,.625,1,1]]:[[0,0,.375,1,1,.625]],s:0,tr:1,nocol:1,em:1,hard:0,drop:0,hide:1});
BL[B.redstone_block].rs='block';BL[23].rs='use';BL[22].craft=1;
BL[5].fall=BL[6].fall=BL[B.red_sand].fall=1;
for(const i of[15,16,17,18,B.redstone_ore,B.lapis_ore,B.emerald_ore,B.copper_ore,B.quartz_ore])BL[i].oreXp=1;
BL[8].dropf=()=>{const r=Math.random();return r<.05?I.apple:r<.1?B.sapling:r<.2?I.stick:0};
for(const w in WOODS)BL[B[w+'_leaves']].dropf=BL[8].dropf;
for(let i=NB0;i<NB;i++)if(!BL[i].hide)ALLIDS.push(i);
for(let i=NI0;i<NI;i++)ALLIDS.push(i);
// receitas extras
for(const[m]of SLABM){rec(SLAB[m],2,[[m,1]]);rec(STAIR[m],4,[[m,3]])}
for(const m of[9,B.spruce_planks,B.birch_planks,B.jungle_planks,B.acacia_planks,B.dark_oak_planks])rec(B['fence_'+m],3,[[m,2],[I.stick,2]]);
for(const w in DW){const pl=w=='oak'?9:B[w+'_planks'];rec(I['door_'+w],1,[[pl,6]]);rec(B['trap_'+w],2,[[pl,6]])}
rec(I.door_iron,1,[[I.iron_ingot,6]]);rec(B.trap_iron,1,[[I.iron_ingot,4]]);rec(B.wall_cobble,3,[[4,3]]);
rec(B.ladder,3,[[I.stick,7]]);rec(B.chest,1,[['planks',8]]);rec(B.bed,1,[[B.wool_white,3],['planks',3]]);
rec(B.rs_wire,1,[[I.redstone,1]]);rec(B.lever,1,[[I.stick,1],['cobble',1]]);rec(B.button,1,[[3,1]]);rec(B.plate,1,[[3,2]]);
rec(B.rtorch,1,[[I.stick,1],[I.redstone,1]]);rec(B.lamp,1,[[I.redstone,4],[25,1]]);rec(B.piston,1,[['planks',3],['cobble',4],[I.iron_ingot,1],[I.redstone,1]]);
rec(I.bucket,1,[[I.iron_ingot,3]]);rec(I.flint_steel,1,[[I.iron_ingot,1],[I.flint,1]]);rec(I.shears,1,[[I.iron_ingot,2]]);
rec(I.ender_eye,1,[[I.ender_pearl,1],[I.blaze_rod,1]]);rec(I.sugar,1,[[I.wheat,1]]);rec(I.cookie,8,[[I.wheat,2],[I.sugar,1]]);

/* ================= P1D: famílias de blocos (madeiras, cores, pedras, utilidades) ================= */
const NB1=NB,NI1=NI;
const PAT={
 brick:(x,y,c)=>(y%4==3||(x+(((y>>2)&1)*4))%8==7)?dk(c,40):null,
 tile:(x,y,c)=>(x%8==0||y%8==0)?dk(c,32):null,
 pol:(x,y,c)=>(x==0||y==0)?[Math.min(255,c[0]+22),Math.min(255,c[1]+22),Math.min(255,c[2]+22),255]:(x==15||y==15)?dk(c,22):null,
 chis:(x,y,c)=>{const d=Math.max(Math.abs(x-7.5),Math.abs(y-7.5));return d>5&&d<7?dk(c,38):null},
 cut:(x,y,c)=>(y%8==7||(x%8==7&&y%16<8))?dk(c,28):null,
 dot:(x,y,c)=>((x*5+y*3)%11==0)?dk(c,30):null,
 crack:(x,y,c)=>(((x*7+y*13)%17<2))?dk(c,45):null,
 pil:(x,y,c)=>(x%8<2)?dk(c,25):((x%8>5)?[Math.min(255,c[0]+15),Math.min(255,c[1]+15),Math.min(255,c[2]+15),255]:null),
 strip2:(x,y,c)=>(x%4==0)?dk(c,22):null,cobp:cobP,
 met:(x,y,cc)=>(x==0||y==0||x==15||y==15)?dk(cc,22):((x+y)%6==0?[Math.min(255,cc[0]+20),Math.min(255,cc[1]+20),Math.min(255,cc[2]+20),255]:null)};
const TT=(name,file,c,v,p)=>nt(name,file,c,v==null?14:v,PAT[p]);
const lite=(c,d)=>[Math.min(255,c[0]+d),Math.min(255,c[1]+d),Math.min(255,c[2]+d)];
const BX=(a,b)=>({...a,...b});
/* ---------- plantas cruzadas ---------- */
function crossT(name,file,shape,c,c2){c2=c2||sd(c,-50);return tile(name,p=>{clr(p);const g=[60,140,50];
 if(shape=='flower'){for(let y=7;y<16;y++)p(8,y,...g);for(let y=3;y<8;y++)for(let x=5;x<=11;x++)if(Math.abs(x-8)+Math.abs(y-5)<=3)p(x,y,...c);p(8,5,...c2)}
 else if(shape=='tall'){for(let y=2;y<16;y++)p(8,y,...g);for(let y=0;y<6;y++)for(let x=4;x<=12;x++)if(Math.abs(x-8)+Math.abs(y-2.5)<=4)p(x,y,...c);p(8,3,...c2)}
 else if(shape=='tuft'){for(const x of[3,5,7,9,11,13]){const h=5+((x*5)%7);for(let y=16-h;y<16;y++)p(x,y,c[0]+rnd()*20,c[1]+rnd()*20,c[2]+rnd()*20)}}
 else if(shape=='vine'){for(const x of[3,7,12]){const h=7+((x*3)%9);for(let y=0;y<h;y++)p(x,y,c[0]+rnd()*15,c[1]+rnd()*15,c[2]+rnd()*15)}}
 else if(shape=='mush'){for(let y=10;y<16;y++){p(7,y,200,190,170);p(8,y,190,180,160)}for(let y=5;y<10;y++)for(let x=3;x<=12;x++)if(Math.hypot(x-7.5,(y-9)*1.4)<5)p(x,y,...c)}
 else if(shape=='bush'){for(let y=4;y<16;y++)for(let x=2;x<14;x++)if(Math.hypot(x-7.5,y-10)<5.5&&rnd()<.85)p(x,y,c[0]+rnd()*25,c[1]+rnd()*25,c[2]+rnd()*20);for(let i=0;i<8;i++)p(3+(rnd()*10|0),5+(rnd()*8|0),...c2)}
 else if(shape=='reed'){for(const x of[4,8,12])for(let y=0;y<16;y++)p(x,y,c[0]+(y%5==0?-30:0),c[1]+(y%5==0?-30:0),c[2])}
 else if(shape=='web'){for(let i=0;i<16;i++){p(i,i,230,230,230);p(15-i,i,230,230,230);p(8,i,210,210,210);p(i,8,210,210,210)}}
 else if(shape=='crystal'){for(const[x,h]of[[5,7],[8,11],[11,6]])for(let y=15-h;y<16;y++)for(let k=0;k<3;k++)p(x+k-1,y,c[0]+(y*3%20),c[1],c[2]+(y*5%25))}
 else if(shape=='stalag'){for(let y=0;y<16;y++){const w=Math.max(0,(15-y)/5|0);for(let x=8-w;x<=8+w;x++)p(x,y,c[0]+(x*9%15),c[1],c[2])}}
 else if(shape=='coral'){for(let a=-4;a<=4;a++)for(let y=3;y<16;y++){const x=Math.round(8+a*Math.max(0,(16-y))/12);if(Math.abs(a)<=(16-y))p(x,y,c[0]+rnd()*20,c[1],c[2]+rnd()*20)}}
 else if(shape=='lichen'){for(let i=0;i<30;i++)p(rnd()*16|0,rnd()*16|0,c[0]+rnd()*20,c[1]+rnd()*30,c[2]+rnd()*20)}
 else if(shape=='torch'){for(let y=6;y<16;y++){p(7,y,100,100,110);p(8,y,80,80,90)}for(let y=3;y<6;y++){p(7,y,...c);p(8,y,...sd(c,-40))}}
 else if(shape=='rod'){for(let y=2;y<16;y++){p(7,y,235,235,225);p(8,y,210,210,200)}for(let y=0;y<3;y++){p(7,y,...c);p(8,y,...c)}}
 },file)}
const crossB=(key,name,shape,c,o,c2,file)=>{crossT('x_'+key,file||key,shape,c,c2);return nbk(key,name,'x_'+key,BX({cross:1,s:0,hard:0,mat:'d'},o||{}))};
/* ---------- madeiras (12 conjuntos completos) ---------- */
const ALLW=['oak','spruce','birch','jungle','acacia','dark_oak','mangrove','cherry','poplar','pale_oak','bamboo','crimson','warped'];
const WN2={oak:'carvalho',spruce:'pinheiro',birch:'bétula',jungle:'selva',acacia:'acácia',dark_oak:'carvalho escuro',mangrove:'mangue',cherry:'cerejeira',pale_oak:'carvalho pálido',bamboo:'bambu',crimson:'carmesim',warped:'distorcido',poplar:'álamo'};
const NEWW={mangrove:[[95,45,45],[120,55,50],200,[.45,.72,.3]],cherry:[[85,45,60],[225,170,175],235,[1,.7,.85]],pale_oak:[[225,220,210],[230,222,210],225,[.75,.8,.7]],bamboo:[[200,190,70],[215,200,100]],crimson:[[120,40,70],[110,50,70]],warped:[[40,110,110],[40,120,115]],poplar:[[182,176,150],[205,190,125],205,[.6,.78,.32]]};
const BARKC={oak:[102,81,50]},PLANKC={oak:[170,135,80]};
for(const w in WOODS){BARKC[w]=WOODS[w][1];PLANKC[w]=WOODS[w][2]}for(const w in NEWW){BARKC[w]=NEWW[w][0];PLANKC[w]=NEWW[w][1]}
const WS={oak:{log:7,planks:9,leaves:8,bark:TN.logs,top:TN.logt}};
for(const w in WOODS)WS[w]={log:B[w+'_log'],planks:B[w+'_planks'],leaves:B[w+'_leaves'],bark:TN[w+'_log'],top:TN[w+'_logt']};
const nethW=w=>w=='crimson'||w=='warped';
for(const w in NEWW){const[bk,pl,lg,lt]=NEWW[w],nm=WN2[w],ne=nethW(w),bm=w=='bamboo';
 bark(w+'_log',w+(ne?'_stem':bm?'_block':'_log'),bk);rings(w+'_logt',w+(ne?'_stem_top':bm?'_block_top':'_log_top'),pl);plank(w+'_planks',w+'_planks',pl);
 const lgI=nbk(w+'_log',ne?'Caule '+nm:bm?'Bloco de bambu':'Tronco de '+nm,[w+'_logt',w+'_logt',w+'_log'],BX(WDm(2),{axis:1}));
 const plI=nbk(w+'_planks','Tábuas de '+nm,w+'_planks',WDm(2));let lfI=0;
 if(lg){nt(w+'_leaves',w+'_leaves',[lg,lg,lg],80);lfI=nbk(w+'_leaves','Folhas de '+nm,w+'_leaves',{tint:1,tc:lt,leaf:1,...WDm(.2)})}
 WS[w]={log:lgI,planks:plI,leaves:lfI,bark:TN[w+'_log'],top:TN[w+'_logt']}}
const doorP2=c=>p=>{clr(p);rc(p,4,1,11,14,c,12);rc(p,6,3,9,6,[160,205,230]);p(10,9,220,220,220)};
function mkDoorSet(w,c){const ir=w=='iron',tb=nt('dr_'+w+'_b',w+'_door_bottom',c,12,(x,y,cc)=>(x<2||x>13||y>13)?dk(cc,35):((x>3&&x<12&&y>2&&y<7)?dk(cc,22):((x>=11&&x<=12&&y>7&&y<10)?[210,210,210,255]:null))),
 tt=nt('dr_'+w+'_t',w+'_door_top',c,12,(x,y,cc)=>(x<2||x>13||y<2)?dk(cc,35):((x>3&&x<12&&y>2&&y<9)?[160,205,230,255]:null)),
 tr=nt('tr_'+w,w+'_trapdoor',c,12,(x,y,cc)=>((x%8<2)||(y%8<2))?dk(cc,30):null);
 nbk('door_'+w,'Porta ('+w+')',[tb,tb,tb],{box:doorBox,door:1,iron:ir,tmeta:mt=>mt&8?tt:tb,hard:3,mat:'w',rs:'use',hide:1,dropm:mt=>(mt&8)?[]:[[I['door_'+w],1]]});
 nbk('trap_'+w,'Alçapão ('+w+')',[tr,tr,tr],{box:trapBox,trap:1,hard:3,mat:'w',rs:'use'})}
const gateBox=mt=>{const f=mt&3,op=mt&4,x=f<2;if(!op)return[x?[.375,.3125,0,.625,1,1]:[0,.3125,.375,1,1,.625]];return x?[[.375,.3125,0,.625,1,.125],[.375,.3125,.875,.625,1,1]]:[[0,.3125,.375,.125,1,.625],[.875,.3125,.375,1,1,.625]]};
const btnT=t=>mt=>[[...attach(mt&7,.1875,(mt&8)?.0625:.125),t]],plateT=t=>mt=>[[.0625,0,.0625,.9375,(mt&8)?.03:.0625,.9375,t]];
const signBox=mt=>(mt&8)?[attach(mt&7,.4,.0625)]:((mt&3)<2?[[.4375,0,.4375,.5625,.55,.5625],[.4375,.5,.0625,.5625,1,.9375]]:[[.4375,0,.4375,.5625,.55,.5625],[.0625,.5,.4375,.9375,1,.5625]]);
const hsignBox=mt=>(mt&1)?[[.4375,.25,.0625,.5625,.75,.9375],[.45,.75,.2,.55,1,.25],[.45,.75,.75,.55,1,.8]]:[[.0625,.25,.4375,.9375,.75,.5625],[.2,.75,.45,.25,1,.55],[.75,.75,.45,.8,1,.55]];
for(const w of ALLW){const S=WS[w],nm=WN2[w],ne=nethW(w),bm=w=='bamboo',pl=S.planks,pc=PLANKC[w],bc=BARKC[w],tl=BL[pl].t.slice();
 bark('s'+w+'_log','stripped_'+w+(ne?'_stem':bm?'_block':'_log'),lite(bc,38));rings('s'+w+'_logt','stripped_'+w+(ne?'_stem_top':bm?'_block_top':'_log_top'),lite(pc,10));
 const sl=nbk('stripped_'+w+'_log',ne?'Caule descascado '+nm:bm?'Bloco de bambu descascado':'Tronco descascado de '+nm,['s'+w+'_logt','s'+w+'_logt','s'+w+'_log'],BX(WDm(2),{axis:1}));
 const wd=nbk(w+'_wood',ne?'Hifa '+nm:bm?'Bambu (madeira)':'Madeira de '+nm,[S.bark,S.bark,S.bark],BX(WDm(2),{axis:1}));
 const sw=nbk('stripped_'+w+'_wood',ne?'Hifa descascada '+nm:bm?'Bambu descascado':'Madeira descascada de '+nm,['s'+w+'_log','s'+w+'_log','s'+w+'_log'],BX(WDm(2),{axis:1}));
 BL[S.log].strip=sl;BL[wd].strip=sw;S.slog=sl;S.wood=wd;S.swood=sw;
 for(const l of[S.log,sl,wd,sw])rec(pl,4,[[l,1]]);
 if(SLAB[pl]===undefined){SLAB[pl]=nbk('slab_'+pl,'Laje de '+nm,tl,{hard:2,mat:'w',box:slabBox,slab:pl});STAIR[pl]=nbk('stair_'+pl,'Escada de '+nm,tl,{hard:2,mat:'w',box:stairBox,stairs:1});rec(SLAB[pl],2,[[pl,1]]);rec(STAIR[pl],4,[[pl,3]])}
 if(B['fence_'+pl]===undefined){nbk('fence_'+pl,'Cerca de '+nm,tl,{hard:2,mat:'w',box:FENCE,fence:1,tall:1,lt:1});rec(B['fence_'+pl],3,[[pl,2],[I.stick,2]])}
 nbk('gate_'+w,'Portão de '+nm,tl,{box:gateBox,gate:1,tall:1,rs:'use',hard:2,mat:'w',lt:1});rec(B['gate_'+w],1,[[pl,2],[I.stick,4]]);
 nbk('wbutton_'+w,'Botão de '+nm,tl,{box:btnT(tl[0]),nocol:1,s:0,rs:'button',hard:.5,mat:'w'});rec(B['wbutton_'+w],1,[[pl,1]]);
 nbk('wplate_'+w,'Placa de pressão de '+nm,tl,{box:plateT(tl[0]),nocol:1,s:0,rs:'plate',hard:.5,mat:'w'});rec(B['wplate_'+w],1,[[pl,2]]);
 nbk('sign_'+w,'Placa de '+nm,tl,{box:signBox,nocol:1,s:0,sign:1,use:1,hard:1,mat:'w',lt:1});rec(B['sign_'+w],3,[[pl,6],[I.stick,1]]);
 nbk('hsign_'+w,'Placa suspensa de '+nm,tl,{box:hsignBox,nocol:1,s:0,sign:1,use:1,hard:1,mat:'w',lt:1});rec(B['hsign_'+w],2,[[sl,6],[I.stick,2]]);
 if(B['door_'+w]===undefined)mkDoorSet(w,pc);
 if(I['door_'+w]===undefined){defItem('door_'+w,'Porta de '+nm,w+'_door',doorP2(pc),{door:w});rec(I['door_'+w],3,[[pl,6]])}
 if(!RECIPES.some(r=>r[0]==B['trap_'+w]))rec(B['trap_'+w],2,[[pl,6]]);
 if(!ne&&!bm&&w!='oak'){const key=w=='mangrove'?'propagule':w+'_sapling';crossB(key,w=='mangrove'?'Propágulo de mangue':'Muda de '+nm,'bush',w=='cherry'?[240,160,190]:[60,150,50],{tick:1,sapling:w,lt:1},null,w=='mangrove'?'mangrove_propagule':w+'_sapling')}
 if(bm)crossB('bamboo_plant','Bambu (planta)','reed',[120,170,40],{lt:1},null,'bamboo')}
BL[B.sapling].sapling='oak';
TT('mosaic','bamboo_mosaic',[215,200,100],10,'brick');const mos=nbk('bamboo_mosaic','Mosaico de bambu','mosaic',WDm(2));
SLAB[mos]=nbk('slab_'+mos,'Laje de mosaico de bambu',BL[mos].t.slice(),{hard:2,mat:'w',box:slabBox,slab:mos});STAIR[mos]=nbk('stair_'+mos,'Escada de mosaico de bambu',BL[mos].t.slice(),{hard:2,mat:'w',box:stairBox,stairs:1});
rec(mos,1,[[SLAB[WS.bamboo.planks],2]]);
nbk('scaffolding','Andaime','tr_oak',{box:[[0,.875,0,1,1,1],[0,0,0,.125,1,.125],[.875,0,0,1,1,.125],[0,0,.875,.125,1,1],[.875,0,.875,1,1,1]],climb:1,s:1,lt:1,hard:0,mat:'w',tmeta:()=>TN.dr_bamboo_b});
TT('nylc','crimson_nylium',[130,35,45],20);TT('nylw','warped_nylium',[40,125,105],20);
nbk('crimson_nylium','Nylium carmesim',['nylc','nrack','nylc'],{...RK(.4),drop:B.netherrack});nbk('warped_nylium','Nylium distorcido',['nylw','nrack','nylw'],{...RK(.4),drop:B.netherrack});
TT('nwart','nether_wart_block',[120,20,25],30,'dot');TT('wwart','warped_wart_block',[25,120,115],30,'dot');
nbk('nether_wart_block','Bloco de verruga do Nether','nwart',{leaf:1,...WDm(1)});nbk('warped_wart_block','Bloco de verruga distorcida','wwart',{leaf:1,...WDm(1)});
TT('shroom','shroomlight',[240,150,70],30,'dot');nbk('shroomlight','Luz-cogumelo','shroom',{...DT(1),lum:15,em:1,emit:1});
crossB('crimson_roots','Raízes carmesim','tuft',[170,30,50]);crossB('warped_roots','Raízes distorcidas','tuft',[30,150,130]);
crossB('crimson_fungus','Fungo carmesim','mush',[190,40,50]);crossB('warped_fungus','Fungo distorcido','mush',[40,160,150]);
crossB('weeping_vines','Trepadeira chorosa','vine',[170,30,50]);crossB('twisting_vines','Trepadeira retorcida','tuft',[40,150,130]);
TT('mroots','mangrove_roots',[90,60,50],20,'strip2');nbk('mangrove_roots','Raízes de mangue','mroots',WDm(.7));
TT('soulsoil','soul_soil',[75,58,46],20);nbk('soul_soil','Solo de almas','soulsoil',DT(.5));
BL[7].axis=1;for(const w in WOODS)BL[B[w+'_log']].axis=1;BL[B.bone_block].axis=1;BL[B.hay].axis=1;
BL[B.furnace].t=[TN.furnt,TN.furnt,TN.furns];BL[B.furnace].facing=1;BL[B.furnace].front=TN.furnf;BL[B.furnace_on].t=[TN.furnt,TN.furnt,TN.furns];BL[B.furnace_on].facing=1;BL[B.furnace_on].front=TN.furnf_on;
BL[B.pumpkin].facing=1;BL[22].facing=1;BL[22].front=TN.cside;
/* ---------- cores (16) ---------- */
const PANE=(mt,x,y,z)=>{const r=[[.4375,0,.4375,.5625,1,.5625]],cn=(dx,dz)=>{const b=getBlock(x+dx,y,z+dz);if(!b)return false;const q=BL[b];return q.pane||(q.s&&!q.box&&!q.tr&&!q.cross)};
 if(cn(1,0))r.push([.5625,0,.4375,1,1,.5625]);if(cn(-1,0))r.push([0,0,.4375,.4375,1,.5625]);if(cn(0,1))r.push([.4375,0,.5625,.5625,1,1]);if(cn(0,-1))r.push([.4375,0,0,.5625,1,.4375]);return r};
const candleBox=mt=>{const n=(mt&3)+1,P=[[.4375,0,.4375,.5625,.375,.5625],[.25,0,.5,.375,.3,.625],[.6,0,.3,.725,.3,.425],[.35,0,.2,.475,.25,.325]];return P.slice(0,n)};
for(const c in WCOL){const col=WCOL[c],pt=WPT[c];
 TT('cp_'+c,c+'_concrete_powder',col,26);nbk('cpowder_'+c,'Concreto em pó '+pt,'cp_'+c,BX(DT(.5),{fall:1,powder:B['conc_'+c],tick:1}));
 TT('tc_'+c,c+'_terracotta',sd(col,-30),10);nbk('terra_'+c,'Terracota '+pt,'tc_'+c,RK(1.25));
 nt('gl_'+c,c+'_glazed_terracotta',col,10,(x,y,cc)=>((x+y)%8<2||(x-y+16)%8<2)?lite(cc,45).concat(255):((x>5&&x<10&&y>5&&y<10)?dk(cc,45):null));nbk('glazed_'+c,'Terracota vitrificada '+pt,'gl_'+c,RK(1.4));
 tile('sg_'+c,p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++){if(x==0||y==0||x==15||y==15)p(x,y,col[0],col[1],col[2],230);else p(x,y,col[0],col[1],col[2],110+((x+y)%7==0?40:0))}},c+'_stained_glass');
 nbk('sglass_'+c,'Vidro '+pt,'sg_'+c,{tr:1,...DT(.3),drop:0});
 nbk('spane_'+c,'Painel de vidro '+pt,'sg_'+c,{box:PANE,pane:1,tr:1,lt:1,hard:.3,mat:'d',drop:0});
 nbk('carpet_'+c,'Tapete '+pt,'wool_'+c,{box:[[0,0,0,1,.0625,1]],hard:.1,mat:'d',lt:1});
 nt('bed_'+c,c+'_bed',col,14,(x,y)=>y<4?[240,240,240,255]:null);nbk('bed_'+c,'Cama '+pt,['bed_'+c,'planks','bed_'+c],{box:[[0,0,0,1,.5625,1]],bed:1,hard:.2,mat:'w'});
 TT('cd_'+c,c+'_candle',col,10);nbk('candle_'+c,'Vela '+pt,'cd_'+c,{box:candleBox,nocol:1,s:0,lum:3,hard:.1,candle:1,lt:1});
 TT('sh_'+c,c+'_shulker_box',col,12,'tile');nbk('shulker_'+c,'Caixa de shulker '+pt,'sh_'+c,{cont:'shulker',hard:2,mat:'r',need:-1});
 rec(B['carpet_'+c],3,[[B['wool_'+c],2]]);rec(B['conc_'+c],1,[[B['cpowder_'+c],1]]);rec(B['terra_'+c],1,[[B.terracotta,1]]);rec(B['glazed_'+c],1,[[B['terra_'+c],1]]);rec(B['sglass_'+c],1,[[19,1]]);rec(B['spane_'+c],4,[[B['sglass_'+c],3]]);rec(B['bed_'+c],1,[[B['wool_'+c],3],['planks',3]])}
TT('cd_plain','candle',[235,225,190],10);nbk('candle','Vela','cd_plain',{box:candleBox,nocol:1,s:0,lum:3,hard:.1,candle:1,lt:1});
/* ---------- famílias de pedra (base + laje + escada + muro) ---------- */
const WALLS={};
const STN=[['polished_granite','granito polido',[155,105,90],'pol',8,1,1,0],['polished_diorite','diorito polido',[195,195,195],'pol',8,1,1,0],['polished_andesite','andesito polido',[135,135,135],'pol',8,1,1,0],
['cobbled_deepslate','ardósia profunda lapidada',[70,70,75],'tile',20,1,1,1],['polished_deepslate','ardósia profunda polida',[72,72,77],'pol',8,1,1,1],['deepslate_bricks','tijolos de ardósia profunda',[70,70,75],'brick',10,1,1,1],
['cracked_deepslate_bricks','tijolos de ardósia profunda rachados',[68,68,72],'crack',12,0,0,0],['deepslate_tiles','ladrilhos de ardósia profunda',[62,62,68],'tile',10,1,1,1],['cracked_deepslate_tiles','ladrilhos de ardósia profunda rachados',[60,60,66],'crack',12,0,0,0],
['chiseled_deepslate','ardósia profunda talhada',[70,70,76],'chis',8,0,0,0],['blackstone','pedra negra',[40,36,42],'n',16,1,1,1],['polished_blackstone','pedra negra polida',[44,40,48],'pol',8,1,1,1],
['polished_blackstone_bricks','tijolos de pedra negra polida',[44,40,48],'brick',8,1,1,1],['cracked_polished_blackstone_bricks','tijolos de pedra negra polida rachados',[42,38,46],'crack',10,0,0,0],['chiseled_polished_blackstone','pedra negra polida talhada',[44,40,48],'chis',8,0,0,0],
['gilded_blackstone','pedra negra dourada',[44,40,48],'dot',10,0,0,0],['cracked_stone_bricks','tijolos de pedra rachados',[125,125,125],'crack',12,0,0,0],['chiseled_stone_bricks','tijolos de pedra talhados',[125,125,125],'chis',12,0,0,0],
['cut_sandstone','arenito cortado',[216,203,150],'cut',8,1,1,0],['smooth_sandstone','arenito liso',[220,208,155],'n',6,1,1,0],['chiseled_sandstone','arenito talhado',[216,203,150],'chis',8,0,0,0],
['cut_red_sandstone','arenito vermelho cortado',[185,100,45],'cut',8,1,1,0],['smooth_red_sandstone','arenito vermelho liso',[190,105,50],'n',6,1,1,0],['chiseled_red_sandstone','arenito vermelho talhado',[185,100,45],'chis',8,0,0,0],
['smooth_quartz','quartzo liso',[236,232,226],'n',4,1,1,0],['chiseled_quartz','quartzo talhado',[236,232,226],'chis',6,0,0,0],['quartz_bricks','tijolos de quartzo',[234,229,222],'brick',6,0,0,0],
['purpur_block','bloco de purpur',[170,126,170],'tile',10,1,1,0],['end_stone_bricks','tijolos de pedra do End',[222,222,165],'brick',10,1,1,1],['mud_bricks','tijolos de lama',[138,104,82],'brick',10,1,1,1],
['packed_mud','lama compactada',[142,106,79],'n',16,0,0,0],['red_nether_bricks','tijolos vermelhos do Nether',[75,22,26],'brick',10,1,1,1],['cracked_nether_bricks','tijolos do Nether rachados',[45,20,25],'crack',10,0,0,0],
['chiseled_nether_bricks','tijolos do Nether talhados',[45,20,25],'chis',10,0,0,0],['prismarine_bricks','tijolos de prismarinho',[99,171,158],'brick',8,1,1,1],['dark_prismarine','prismarinho escuro',[58,100,86],'n',14,1,1,0],
['tuff','tufo',[108,109,102],'n',22,1,1,1],['polished_tuff','tufo polido',[110,111,104],'pol',8,1,1,1],['tuff_bricks','tijolos de tufo',[108,109,102],'brick',8,1,1,1],['chiseled_tuff','tufo talhado',[108,109,102],'chis',8,0,0,0],
['calcite','calcita',[222,222,218],'n',10,0,0,0],['smooth_basalt','basalto liso',[72,72,78],'n',6,0,0,0],['exposed_copper','cobre exposto',[185,125,100],'met',10,0,0,0],['weathered_copper','cobre oxidado',[110,150,110],'met',10,0,0,0],['oxidized_copper','cobre oxidado total',[70,160,140],'met',10,0,0,0],
['cut_copper','cobre cortado',[195,110,75],'cut',8,1,1,0],['exposed_cut_copper','cobre cortado exposto',[185,125,100],'cut',8,1,1,0],['weathered_cut_copper','cobre cortado oxidado',[110,150,110],'cut',8,1,1,0],['oxidized_cut_copper','cobre cortado oxidado total',[70,160,140],'cut',8,1,1,0]];
function stoneFam(key,name,slab,stair,wall){const id=B[key],b=BL[id],o={hard:b.hard,mat:b.mat,need:b.need},t=b.t.slice();
 if(slab&&SLAB[id]===undefined){SLAB[id]=nbk('slab_'+key,'Laje de '+name,t,BX(o,{box:slabBox,slab:id}));rec(SLAB[id],2,[[id,1]])}
 if(stair&&STAIR[id]===undefined){STAIR[id]=nbk('stair_'+key,'Escada de '+name,t,BX(o,{box:stairBox,stairs:1}));rec(STAIR[id],4,[[id,3]])}
 if(wall&&WALLS[id]===undefined){WALLS[id]=nbk('wall_'+key,'Muro de '+name,t,BX(o,{box:WALL,fence:1,tall:1,lt:1}));rec(WALLS[id],3,[[id,3]])}}
for(const[k,n,c,p,v,s,st,w]of STN){TT('m_'+k,k,c,v,p);nbk(k,n[0].toUpperCase()+n.slice(1),'m_'+k,RK(k.includes('deepslate')?3.5:1.8,0));stoneFam(k,n,s,st,w)}
for(const[k,n]of[['granite','granito'],['diorite','diorito'],['andesite','andesito'],['mstonebr','tijolos de pedra musgosos'],['prismarine','prismarinho'],['nether_bricks','tijolos do Nether'],['end_stone','pedra do End']])stoneFam(k,n,1,1,1);
for(const[id,n]of[[4,'pedregulho'],[20,'tijolos'],[B.stonebr,'tijolos de pedra'],[21,'arenito'],[B.red_sandstone,'arenito vermelho'],[B.mcobble,'pedregulho musgoso']]){WALLS[id]=nbk('wall2_'+id,'Muro de '+n,BL[id].t.slice(),{hard:2,mat:'r',need:0,box:WALL,fence:1,tall:1,lt:1});rec(WALLS[id],3,[[id,3]])}
function pillar(key,name,c,top){TT(key+'_s',null,c,8,'pil');TT(key+'_t',null,top||c,8,'pol');return nbk(key,name,[key+'_t',key+'_t',key+'_s'],BX(RK(1.5),{axis:1}))}
pillar('quartz_pillar','Pilar de quartzo',[236,232,226],[238,233,227]);pillar('purpur_pillar','Pilar de purpur',[170,126,170],[175,130,175]);
pillar('basalt','Basalto',[72,72,78],[80,80,86]);pillar('polished_basalt','Basalto polido',[78,78,84],[86,86,92]);
/* ---------- utilidades, decoração, naturais ---------- */
const cb=(key,name,c,p,v,o,file)=>{TT('c_'+key,file||key,c,v,p);return nbk(key,name,'c_'+key,o||{})};
cb('netherite_block','Bloco de netherite',[60,55,60],'met',8,RK(50,3));cb('ancient_debris','Detritos antigos',[95,65,50],'dot',20,RK(30,3));
cb('crying_obsidian','Obsidiana chorosa',[40,15,70],'dot',10,BX(RK(50,3),{lum:10,em:1,emit:1}));cb('respawn_anchor','Âncora de renascimento',[30,15,40],'tile',8,BX(RK(50,3),{lum:6,em:1,emit:1}));
cb('lodestone','Magnetita',[130,130,135],'pol',8,RK(3.5));cb('honey_block','Bloco de mel',[240,170,40],'tile',6,BX(DT(.5),{slow:.4,tr:1}));cb('honeycomb_block','Bloco de favo',[230,160,40],'tile',10,DT(.6));
cb('slime_block','Bloco de slime',[110,190,90],'tile',10,BX(DT(.2),{bounce:1,tr:1}));cb('sculk','Sculk',[15,45,55],'dot',16,DT(.6));cb('sculk_catalyst','Catalisador de sculk',[20,55,65],'tile',16,DT(.6));
cb('moss_block','Bloco de musgo',[90,110,50],'n',24,DT(.1));cb('rooted_dirt','Terra com raízes',[125,90,65],'dot',24,DT(.5));cb('mud','Lama',[60,55,60],'n',10,BX(DT(.5),{slow:.5}));
cb('blue_ice','Gelo azul',[110,170,240],'n',16,BX(RK(2.8,-1),{slip:.02,drop:0}));cb('amethyst_block','Bloco de ametista',[140,100,190],'tile',20,RK(1.5));cb('budding_amethyst','Ametista brotante',[135,95,185],'dot',20,RK(1.5,-1));
cb('ochre_froglight','Luz de sapo ocre',[250,215,130],'tile',10,BX(DT(.3),{lum:15,em:1,emit:1}));cb('verdant_froglight','Luz de sapo verde',[170,240,160],'tile',10,BX(DT(.3),{lum:15,em:1,emit:1}));cb('pearlescent_froglight','Luz de sapo perolada',[230,180,240],'tile',10,BX(DT(.3),{lum:15,em:1,emit:1}));
cb('tinted_glass','Vidro opaco',[50,40,55],'tile',8,BX(DT(.3),{tr:1,drop:0,opa:15}));cb('target','Alvo',[230,230,225],'dot',8,DT(.5));cb('chiseled_bookshelf','Estante talhada',[170,135,80],'tile',12,BX(WDm(1.5),{drop:I.book}));
cb('dried_kelp_block','Bloco de alga seca',[50,60,40],'strip2',12,DT(.5));cb('wet_sponge','Esponja molhada',[170,170,60],'dot',24,DT(.6));
cb('dripstone_block','Bloco de pingente',[135,105,90],'n',22,RK(1.5));
cb('carved_pumpkin','Abóbora talhada',[215,125,20],'dot',14,BX(WDm(1),{facing:1}));cb('jack_o_lantern','Abóbora iluminada',[230,150,30],'dot',14,BX(WDm(1),{facing:1,lum:15,em:1,emit:1}));
BL[B.carved_pumpkin].t=[TN.pumpt,TN.pumpt,TN.pumps];BL[B.jack_o_lantern].t=[TN.pumpt,TN.pumpt,TN.pumps];
tile('pumpface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,215,125,20);for(const[a,b,c,d]of[[3,4,6,7],[9,4,12,7],[4,10,11,12]])for(let y=b;y<=d;y++)for(let x=a;x<=c;x++)p(x,y,50,25,5)},'carved_pumpkin');
tile('pumpfacel',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,240,170,40);for(const[a,b,c,d]of[[3,4,6,7],[9,4,12,7],[4,10,11,12]])for(let y=b;y<=d;y++)for(let x=a;x<=c;x++)p(x,y,255,235,150)},'jack_o_lantern');
BL[B.carved_pumpkin].front=TN.pumpface;BL[B.jack_o_lantern].front=TN.pumpfacel;
for(const[k,n,c]of[['tube','de tubo',[50,70,200]],['brain','de cérebro',[210,90,160]],['bubble','de bolhas',[170,50,170]],['fire','de fogo',[200,40,40]],['horn','de chifre',[210,190,60]]]){
 cb('coral_'+k,'Bloco de coral '+n,c,'dot',24,DT(.5));cb('dead_coral_'+k,'Bloco de coral morto '+n,[120,115,110],'dot',16,DT(.5));crossB('coral_fan_'+k,'Coral '+n,'coral',c)}
const lanBox=mt=>(mt&1)?[[.3125,.125,.3125,.6875,.5,.6875],[.375,.5,.375,.625,.625,.625],[.4375,.625,.4375,.5625,1,.5625]]:[[.3125,0,.3125,.6875,.375,.6875],[.375,.375,.375,.625,.5,.625]];
cb('lantern','Lanterna',[240,170,60],'dot',10,{box:lanBox,nocol:1,s:0,lum:15,hard:.4,mat:'r',lt:1});cb('soul_lantern','Lanterna de almas',[60,190,200],'dot',10,{box:lanBox,nocol:1,s:0,lum:10,hard:.4,mat:'r',lt:1});
crossB('soul_torch','Tocha de almas','torch',[80,200,220],{lum:10,em:1,emit:1,lt:1});crossB('end_rod','Bastão do End','rod',[230,200,255],{lum:14,em:1,emit:1,lt:1});
cb('campfire','Fogueira',[110,70,35],'strip2',16,{box:[[0,0,0,1,.4375,1]],lum:15,s:1,hard:2,mat:'w',lt:1,dmgS:1});cb('soul_campfire','Fogueira de almas',[70,120,130],'strip2',16,{box:[[0,0,0,1,.4375,1]],lum:10,s:1,hard:2,mat:'w',lt:1,dmgS:1});
cb('hopper','Funil',[70,70,75],'met',10,{box:[[0,.625,0,1,1,1],[.25,.25,.25,.75,.625,.75],[.375,0,.375,.625,.25,.625]],cont:'hopper',hard:3,mat:'r',lt:1});
cb('dispenser','Dispensador',[120,120,120],'cobp',20,BX(RK(3.5),{cont:'dropper',facing6:1,rs:'dropper'}));cb('dropper','Soltador',[125,125,125],'cobp',20,BX(RK(3.5),{cont:'dropper',facing6:1,rs:'dropper'}));
cb('barrel','Barril',[150,110,60],'strip2',14,BX(WDm(2.5),{cont:'barrel',facing6:1}));cb('smoker','Defumador',[110,100,90],'tile',14,BX(RK(3.5),{cont:'furnace',facing:1,fast:2}));cb('blast_furnace','Alto-forno',[90,90,95],'met',10,BX(RK(3.5),{cont:'furnace',facing:1,fast:2}));
BL[B.smoker].front=TN.furnf;BL[B.blast_furnace].front=TN.furnf;BL[B.smoker].t=[TN.furnt,TN.furnt,TN.furns];BL[B.blast_furnace].t=[TN.furnt,TN.furnt,TN.furns];
cb('ender_chest','Baú do Ender',[20,50,55],'tile',10,{box:[[.0625,0,.0625,.9375,.875,.9375]],cont:'ender',hard:22,mat:'r',lt:1,lum:7});cb('trapped_chest','Baú com armadilha',[160,110,50],'tile',14,{box:[[.0625,0,.0625,.9375,.875,.9375]],cont:'chest',hard:2.5,mat:'w',lt:1});
cb('composter','Composteira',[130,95,50],'strip2',14,{box:[[0,0,0,1,.125,1],[0,0,0,.125,1,1],[.875,0,0,1,1,1],[0,0,0,1,1,.125],[0,0,.875,1,1,1]],hard:.6,mat:'w',use:1,composter:1,lt:1});
cb('cauldron','Caldeirão',[60,60,65],'met',10,{box:[[0,.1875,0,1,1,1],[.125,0,.125,.375,.1875,.375],[.625,0,.125,.875,.1875,.375],[.125,0,.625,.375,.1875,.875],[.625,0,.625,.875,.1875,.875]],hard:2,mat:'r',use:1,cauldron:1,lt:1});
cb('enchanting_table','Mesa de encantamentos',[90,20,40],'dot',10,{box:[[0,0,0,1,.75,1]],hard:5,mat:'r',use:1,station:'Encantamentos ainda não implementados',lt:1,lum:7});
cb('anvil','Bigorna',[70,70,75],'met',10,{box:[[.125,0,.125,.875,.25,.875],[.25,.25,.1875,.75,.5,.8125],[.1875,.5,0,.8125,1,1]],fall:1,hard:5,mat:'r',use:1,station:'Reparo ainda não implementado',lt:1});
cb('grindstone','Rebolo',[120,120,120],'tile',10,{box:[[.125,.125,.25,.875,.875,.75],[.25,0,.25,.75,.125,.75]],hard:2,mat:'r',use:1,station:'Rebolo (sem encantamentos para remover)',lt:1});
cb('stonecutter','Cortador de pedra',[125,125,125],'cut',10,{box:[[0,0,0,1,.5625,1]],hard:3.5,mat:'r',use:1,craft:1,lt:1});
cb('lectern','Atril',[160,120,70],'strip2',12,{box:[[.25,0,.25,.75,.125,.75],[.375,.125,.375,.625,.875,.625],[0,.875,0,1,1,1]],hard:2.5,mat:'w',use:1,station:'Atril (sem livros)',lt:1});
for(const[k,n,c]of[['loom','Tear',[190,170,140]],['cartography_table','Mesa de cartografia',[150,110,70]],['fletching_table','Mesa de flechas',[190,160,100]],['smithing_table','Mesa de ferraria',[60,60,70]]]){cb(k,n,c,'tile',10,{...WDm(2.5),use:1,craft:1,facing:1});BL[B[k]].front=TN.cside}
cb('jukebox','Jukebox',[110,70,40],'tile',10,{...WDm(2),use:1,juke:1});cb('note_block','Bloco musical',[120,80,50],'dot',10,{...WDm(.8),use:1,note:1});
cb('daylight_detector','Sensor de luz do dia',[170,150,110],'cut',10,{box:[[0,0,0,1,.375,1]],rs:'daylight',hard:.2,mat:'w',lt:1});
cb('bell','Sino',[240,200,60],'dot',10,{box:[[.3125,.3125,.3125,.6875,.8125,.6875],[.1875,.8125,.1875,.8125,1,.8125]],hard:5,mat:'r',use:1,bell:1,lt:1});
cb('cake','Bolo',[245,235,220],'dot',10,{box:[[.0625,0,.0625,.9375,.5,.9375]],hard:.5,mat:'d',use:1,cake:1,lt:1});
cb('snow_layer','Camada de neve',[245,248,250],'n',6,{box:mt=>[[0,0,0,1,((mt&7)+1)*.125,1]],hard:.1,mat:'d',snowlayer:1,lt:1,drop:I.snowball});
cb('dirt_path','Caminho de terra',[150,120,70],'dot',12,{box:[[0,0,0,1,.9375,1]],hard:.65,mat:'d',drop:2});
cb('lily_pad','Vitória-régia',[40,120,40],'dot',20,{box:[[0,0,0,1,.015,1]],nocol:1,s:0,hard:0,lt:1});
cb('item_frame','Moldura',[160,110,60],'tile',10,{box:mt=>[attach(mt&7,.4,.0625)],nocol:1,s:0,hard:.1,mat:'w',use:1,frame:1,lt:1});
cb('painting','Pintura',[110,160,200],'tile',10,{box:mt=>[attach(mt&7,.45,.0625)],nocol:1,s:0,hard:.1,mat:'w',lt:1});
cb('armor_stand','Suporte de armadura',[170,140,90],'strip2',10,{box:[[.4375,.0625,.4375,.5625,1.6,.5625],[.125,.0625,.125,.875,.125,.875]],hard:.5,mat:'w',lt:1});
cb('iron_bars','Grades de ferro',[160,160,165],'tile',10,{box:PANE,pane:1,tr:1,lt:1,hard:5,mat:'r',need:-1});
cb('chain','Corrente',[70,70,80],'dot',10,{box:[[.4375,0,.4375,.5625,1,.5625]],nocol:1,s:0,hard:5,mat:'r',lt:1});
crossB('cobweb','Teia de aranha','web',[230,230,230],{slow:.15,hard:4,mat:'w',lt:1});crossB('fire','Fogo','torch',[255,140,30],{lum:15,em:1,emit:1,fire:1,hard:0,hide:1});
crossB('sweet_berry_bush','Arbusto de frutas silvestres','bush',[40,110,50],{dmgB:1,dropm:()=>[[I.berries,1+(Math.random()*2|0)]]},[200,40,60]);
crossB('vine','Trepadeira','vine',[50,130,40],{climb:1,tint:1,lt:1});crossB('sugar_cane','Cana-de-açúcar','reed',[130,190,90],{dropm:()=>[[I.sugar,1]]});
crossB('glow_lichen','Líquen luminoso','lichen',[120,200,150],{lum:7,em:1,emit:1,lt:1});crossB('spore_blossom','Flor de esporos','flower',[230,100,190]);crossB('hanging_roots','Raízes pendentes','vine',[130,90,60]);
crossB('azalea','Azaleia','bush',[70,130,50]);crossB('flowering_azalea','Azaleia florida','bush',[70,130,50],{},[240,130,190]);crossB('pointed_dripstone','Pingente','stalag',[135,105,90]);
for(const[k,n,c]of[['amethyst_cluster','Aglomerado de ametista',[150,110,200]],['large_amethyst_bud','Broto grande de ametista',[145,105,195]]])crossB(k,n,'crystal',c,{lum:5,em:1,emit:1,lt:1});
crossB('chorus_plant','Planta de córus','reed',[130,80,140]);crossB('chorus_flower','Flor de córus','flower',[220,200,230]);crossB('moss_carpet','Tapete de musgo','tuft',[90,110,50]);
for(const[k,n,c,s]of[['azure_bluet','Margarida azulada',[230,235,240],'flower'],['blue_orchid','Orquídea azul',[50,170,220],'flower'],['allium','Alho-silvestre',[190,120,220],'flower'],['red_tulip','Tulipa vermelha',[220,50,40],'flower'],['orange_tulip','Tulipa laranja',[240,140,40],'flower'],['white_tulip','Tulipa branca',[240,240,235],'flower'],['pink_tulip','Tulipa rosa',[240,150,190],'flower'],
 ['oxeye_daisy','Margarida',[240,240,235],'flower'],['cornflower','Centáurea',[80,100,220],'flower'],['lily_of_the_valley','Lírio-do-vale',[240,245,240],'flower'],['wither_rose','Rosa sombria',[30,25,30],'flower'],['torchflower','Flor-tocha',[240,120,40],'flower'],
 ['sunflower','Girassol',[245,210,40],'tall'],['lilac','Lilás',[190,150,220],'tall'],['rose_bush','Roseira',[210,40,60],'tall'],['peony','Peônia',[240,170,200],'tall'],['fern','Samambaia',[70,150,60],'tuft'],['large_fern','Samambaia grande',[60,140,55],'tuft'],
 ['brown_mushroom','Cogumelo marrom',[150,110,80],'mush'],['red_mushroom','Cogumelo vermelho',[210,50,40],'mush']])crossB(k,n,s,c,{tint:(k=='fern'||k=='large_fern')?1:0});
for(const[k,n,c]of[['mushroom_stem','Haste de cogumelo',[210,205,190]],['brown_mushroom_block','Bloco de cogumelo marrom',[150,110,80]],['red_mushroom_block','Bloco de cogumelo vermelho',[200,50,45]]])cb(k,n,c,'dot',14,WDm(.2));
const DORE=[['deepslate_coal_ore','carvão',[25,25,25],'coal'],['deepslate_iron_ore','ferro',[215,170,140],'iron_ingot'],['deepslate_copper_ore','cobre',[210,120,80],'copper_ingot'],['deepslate_gold_ore','ouro',[250,215,50],'gold_ingot'],['deepslate_redstone_ore','redstone',[210,20,20],'redstone'],['deepslate_lapis_ore','lápis-lazúli',[40,70,190],'lapis'],['deepslate_diamond_ore','diamante',[80,230,230],'diamond'],['deepslate_emerald_ore','esmeralda',[30,200,90],'emerald'],['nether_gold_ore','ouro do Nether',[250,215,50],'gold_nugget']];
for(const[k,n,c,d]of DORE){oreT('o_'+k,k,c,k=='nether_gold_ore'?[110,40,40]:[72,72,78],20);const id=nbk(k,'Minério de '+n+(k.startsWith('deep')?' (ardósia)':''),'o_'+k,RK(4.5,(k.includes('diamond')||k.includes('emerald')||k.includes('gold')||k.includes('redstone'))?2:1,{drop:I[d],oreXp:1}));
 if(k=='deepslate_redstone_ore'||k=='deepslate_lapis_ore')BL[id].dropn=[4,5]}
BL[B.deepslate].drop=B.cobbled_deepslate;
/* ---------- itens de madeira e utilidades ---------- */
const boatP=c=>p=>{clr(p);rc(p,2,9,13,12,c,10);rc(p,1,6,2,9,c);rc(p,13,6,14,9,c);rc(p,3,12,12,13,sd(c,-35))};
for(const w of ALLW){if(nethW(w))continue;const nm=WN2[w],c=PLANKC[w],bm=w=='bamboo';
 defItem('boat_'+w,bm?'Jangada de bambu':'Barco de '+nm,w+(bm?'_raft':'_boat'),boatP(c),{boat:w});defItem('cboat_'+w,bm?'Jangada de bambu com baú':'Barco com baú de '+nm,w+(bm?'_chest_raft':'_chest_boat'),boatP(sd(c,-15)),{boat:w,chest:1});
 rec(I['boat_'+w],1,[[WS[w].planks,5]]);rec(I['cboat_'+w],1,[[I['boat_'+w],1],[B.chest,1]])}
defItem('bone_meal','Farinha de osso','bone_meal',dustP([235,235,225]));defItem('music_disc','Disco de música','music_disc_cat',roundP([40,40,45]));
defItem('shield','Escudo','shield',p=>{clr(p);rc(p,3,2,12,13,[150,110,60],12);rc(p,3,2,12,3,[110,110,115]);rc(p,7,2,8,13,[110,110,115])});defItem('crossbow','Besta','crossbow',bowP);
defItem('carrot_stick','Cenoura no palito','carrot_on_a_stick',fishRodP);defItem('warped_stick','Fungo distorcido no palito','warped_fungus_on_a_stick',fishRodP);
TAG.torchany=[B.torch,B.soul_torch];TAGN.torchany='Tocha';TAG.logsany=[];for(const w of ALLW)TAG.logsany.push(WS[w].log,WS[w].slog,WS[w].wood,WS[w].swood);TAGN.logsany='Tronco/Madeira';
for(const w of ALLW){const p=WS[w].planks;if(!TAG.planks.includes(p))TAG.planks.push(p)}
rec(I.bone_meal,3,[[I.bone,1]]);rec(I.shield,1,[['planks',6],[I.iron_ingot,1]]);rec(I.crossbow,1,[[I.stick,3],[I.string,2],[I.iron_ingot,1]]);rec(B.jukebox,1,[['planks',8],[I.diamond,1]]);rec(B.note_block,1,[['planks',8],[I.redstone,1]]);
rec(B.barrel,1,[['planks',6],[SLAB[9],2]]);rec(B.hopper,1,[[I.iron_ingot,5],[B.chest,1]]);rec(B.dropper,1,[['cobble',7],[I.redstone,1]]);rec(B.dispenser,1,[['cobble',7],[I.bow,1]]);rec(B.composter,1,[[SLAB[9],7]]);
rec(B.loom,1,[['planks',2],[I.string,2]]);rec(B.lectern,1,[[SLAB[9],4],[B.bookshelf,1]]);rec(B.cartography_table,1,[['planks',4],[I.paper,2]]);rec(B.fletching_table,1,[['planks',4],[I.flint,2]]);rec(B.smithing_table,1,[['planks',4],[I.iron_ingot,2]]);
rec(B.stonecutter,1,[[I.iron_ingot,1],[3,3]]);rec(B.lantern,1,[[I.iron_nugget,8],['torchany',1]]);rec(B.campfire,1,[[I.stick,3],['logsany',3],['coalany',1]]);rec(B.item_frame,1,[[I.stick,8],[I.leather,1]]);rec(B.armor_stand,1,[[I.stick,6],[3,1]]);
rec(B.candle,1,[[I.string,1],[I.sugar,1]]);rec(B.iron_bars,16,[[I.iron_ingot,6]]);rec(B.chain,1,[[I.iron_ingot,1],[I.iron_nugget,2]]);rec(B.cauldron,1,[[I.iron_ingot,7]]);rec(B.bell,1,[[I.gold_ingot,4],[I.stick,1]]);rec(B.anvil,1,[[B.iron_block,3],[I.iron_ingot,4]]);
rec(B.daylight_detector,1,[[19,3],[I.quartz,3],[SLAB[9],3]]);rec(B.jack_o_lantern,1,[[B.carved_pumpkin,1],['torchany',1]]);rec(B.carved_pumpkin,1,[[B.pumpkin,1],[I.shears,1]]);rec(B.sea_lantern,1,[[B.prismarine,5],[I.glowdust,2]]);
rec(B.scaffolding,6,[[WS.bamboo.log,6],[I.string,1]]);
for(let i=NB1;i<NB;i++)if(!BL[i].hide)ALLIDS.push(i);for(let i=NI1;i<NI;i++)ALLIDS.push(i);
/* ---------- biomas ---------- */
const BIO=[];function defBio(n,cls,tint,o){BIO.push({n,cls,tint,...(o||{})})}
const GR=[.55,.82,.33],CL=[.6,.75,.65];
defBio('Oceano',0,GR,{water:[.9,.95,1]});defBio('Planície',1,GR,{tree:'oak',td:.004,veg:[[B.tallgrass,.1],[B.dandelion,.011],[B.poppy,.011],[B.azure_bluet,.006],[B.oxeye_daisy,.006],[B.red_tulip,.003],[B.cornflower,.003]]});
defBio('Floresta',2,[.4,.7,.25],{tree:'oak',td:.045,veg:[[B.tallgrass,.08],[B.poppy,.005],[B.dandelion,.005],[B.fern,.01]],top:B.podzol,topP:.2});defBio('Deserto',3,[.75,.78,.4],{veg:[[B.deadbush,.01]],cactus:.012});
defBio('Planície nevada',4,CL,{tree:'spruce',td:.006,snow:1,top:12});defBio('Picos pedregosos',5,[.5,.75,.4],{tree:'spruce',td:.01,top:3});defBio('Praia',6,GR,{});
defBio('Terras devastadas do Nether',0,[.5,.5,.5],{});defBio('O End',0,[.5,.5,.5],{});
defBio('Oceano profundo',0,GR,{water:[.8,.9,1]});defBio('Oceano congelado',0,CL,{water:[.75,.8,1]});defBio('Oceano morno',0,[.6,.9,.4],{water:[.6,1,1],coral:1});defBio('Rio',0,GR,{water:[.85,.9,1]});defBio('Rio congelado',0,CL,{water:[.75,.8,1]});
defBio('Praia nevada',6,CL,{snow:1});defBio('Costa rochosa',6,[.5,.75,.4],{top:3});defBio('Floresta de bétulas',2,[.5,.78,.3],{tree:'birch',td:.04,veg:[[B.tallgrass,.08]]});defBio('Floresta sombria',2,[.3,.5,.2],{tree:'dark_oak',td:.05,veg:[[B.brown_mushroom,.01],[B.red_mushroom,.01],[B.tallgrass,.04]]});
defBio('Taiga',2,[.5,.72,.45],{tree:'spruce',td:.04,veg:[[B.fern,.1],[B.sweet_berry_bush,.01]],top:B.podzol,topP:.12});defBio('Taiga nevada',4,CL,{tree:'spruce',td:.04,snow:1,top:12});
defBio('Selva',2,[.3,.78,.2],{tree:'jungle',td:.06,veg:[[B.fern,.12],[B.tallgrass,.08],[B.bamboo_plant,.01]]});defBio('Selva de bambu',2,[.3,.8,.2],{tree:'jungle',td:.015,veg:[[B.bamboo_plant,.12],[B.fern,.05]]});
defBio('Savana',1,[.7,.75,.25],{tree:'acacia',td:.012,veg:[[B.tallgrass,.18]]});defBio('Badlands',3,[.75,.7,.3],{veg:[[B.deadbush,.015]],cactus:.015,badlands:1});defBio('Pântano',1,[.4,.5,.3],{tree:'oak',td:.02,veg:[[B.blue_orchid,.01],[B.tallgrass,.08]],swamp:1,water:[.4,.55,.35]});
defBio('Pântano de mangue',1,[.5,.6,.3],{tree:'mangrove',td:.05,top:B.mud,fill:B.mud,swamp:1,water:[.35,.6,.4]});defBio('Bosque de cerejeiras',2,[.55,.85,.4],{tree:'cherry',td:.03,veg:[[B.tallgrass,.05]]});defBio('Prado',1,[.5,.85,.4],{tree:'oak',td:.0008,veg:[[B.tallgrass,.1],[B.cornflower,.02],[B.azure_bluet,.015],[B.allium,.01]]});
defBio('Floresta de flores',2,GR,{tree:'oak',td:.02,veg:[[B.poppy,.03],[B.dandelion,.03],[B.allium,.025],[B.azure_bluet,.02],[B.red_tulip,.02],[B.orange_tulip,.02],[B.white_tulip,.02],[B.pink_tulip,.02],[B.oxeye_daisy,.02],[B.cornflower,.02],[B.lily_of_the_valley,.02],[B.lilac,.01],[B.rose_bush,.01],[B.peony,.01]]});
defBio('Planície de girassóis',1,GR,{tree:'oak',td:.002,veg:[[B.sunflower,.1],[B.tallgrass,.06]]});defBio('Picos de gelo',4,CL,{snow:1,top:27,spikes:1});defBio('Colinas ventosas',1,[.5,.75,.4],{tree:'spruce',td:.004});defBio('Floresta ventosa',1,[.5,.75,.4],{tree:'spruce',td:.03});
defBio('Encostas nevadas',5,CL,{snow:1,top:27});defBio('Picos congelados',5,CL,{snow:1,top:27});defBio('Picos irregulares',5,CL,{snow:1,top:27});defBio('Bosque nevado',4,CL,{tree:'spruce',td:.03,snow:1,top:12});
defBio('Campos de cogumelos',1,[.5,.7,.5],{top:B.mycelium,fill:2,veg:[[B.red_mushroom,.02],[B.brown_mushroom,.02]]});defBio('Taiga ancestral',2,[.5,.72,.45],{tree:'spruce',td:.06,veg:[[B.fern,.14]],top:B.podzol,topP:.5});
defBio('Floresta carmesim',0,[.5,.5,.5],{});defBio('Floresta distorcida',0,[.5,.5,.5],{});defBio('Vale de areia de almas',0,[.5,.5,.5],{});defBio('Deltas de basalto',0,[.5,.5,.5],{});
defBio('Terras altas do End',0,[.5,.5,.5],{});defBio('Ilhas pequenas do End',0,[.5,.5,.5],{});defBio('Terras médias do End',0,[.5,.5,.5],{});defBio('Terras estéreis do End',0,[.5,.5,.5],{});
defBio('Bosque de álamos',2,[.5,.8,.3],{tree:'poplar',td:.04,veg:[[B.tallgrass,.08],[B.dandelion,.01]]});
const BANDS=[B.terra_orange,B.terracotta,B.terra_white,B.terra_red,B.terra_brown,B.terracotta,B.terra_yellow,B.terra_light_gray];
BL[B.magma].lum=3;BL[B.portal].lum=11;BL[B.rtorch].lum=7;BL[B.lamp_on].lum=15;BL[B.furnace_on].lum=13;BL[B.torch].lum=14;BL[26].lum=15;BL[25].lum=15;BL[B.sea_lantern].lum=15;BL[13].opa=1;

/* ================= TEXTURAS EXTRAS (rostos) ================= */
tile('eface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,15+rnd()*8,10,20);for(const[a,b,c,d]of[[2,7,5,8],[10,7,13,8]])for(let y=b;y<=d;y++)for(let x=a;x<=c;x++)p(x,y,230,60,230)});
tile('slface',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,90+rnd()*20,200+rnd()*20,80+rnd()*20,230);for(const[a,b,c,d]of[[3,5,5,7],[10,5,12,7],[7,10,8,11]])for(let y=b;y<=d;y++)for(let x=a;x<=c;x++)p(x,y,20,60,20)});
uploadAtlas();gl.activeTexture(gl.TEXTURE0);

/* ================= RUÍDO / TERRENO ================= */
const imul=Math.imul;
function hs(x,y,z){let h=imul(x|0,374761393)^imul(y|0,668265263)^imul(z|0,1442695041)^imul(SEED,1274126177);h=imul(h^(h>>>13),1274126177);h^=h>>>16;return(h>>>0)/4294967296}
const sm=t=>t*t*(3-2*t),lp=(a,b,t)=>a+(b-a)*t;
function n2(x,y,s=0){const ix=Math.floor(x),iy=Math.floor(y),fx=sm(x-ix),fy=sm(y-iy);return lp(lp(hs(ix,iy,s),hs(ix+1,iy,s),fx),lp(hs(ix,iy+1,s),hs(ix+1,iy+1,s),fx),fy)}
function n3(x,y,z,s=0){const ix=Math.floor(x),iy=Math.floor(y),iz=Math.floor(z),fx=sm(x-ix),fy=sm(y-iy),fz=sm(z-iz),a=ix+s*57;const g=(i,j,k)=>hs(a+i,iy+j,iz+k);
 return lp(lp(lp(g(0,0,0),g(1,0,0),fx),lp(g(0,1,0),g(1,1,0),fx),fy),lp(lp(g(0,0,1),g(1,0,1),fx),lp(g(0,1,1),g(1,1,1),fx),fy),fz)}
function fbm(x,y,o,s){let a=1,f=1,t=0,m=0;for(let i=0;i<o;i++){t+=n2(x*f,y*f,s+i)*a;m+=a;a*=.5;f*=2}return t/m}
const BIOMES=BIO.map(b=>b.n);
const cave=(x,y,z)=>(Math.abs(n3(x/22,y/11,z/22,31)-.5)<.055&&Math.abs(n3(x/22+40,y/11+40,z/22,37)-.5)<.055)||(y<40&&n3(x/26,y/14,z/26,41)>.75);
const mkD=()=>({chunks:new Map(),mods:new Map(),conts:new Map(),rss:new Set(),flq:new Set(),tks:new Set()});
const DIMS=[mkD(),mkD(),mkD()];
let dim=0,chunks=DIMS[0].chunks,mods=DIMS[0].mods,conts=DIMS[0].conts;
const lightBlock=t=>t&&BL[t].s&&!BL[t].tr&&!BL[t].leaf;
function genChunk(cx,cz){
 const d=new Uint16Array(256*H),mt_=new Uint8Array(256*H),hm=new Uint8Array(256),bio=new Uint8Array(256);let top=0;
 if(dim)top=genDim(d,bio,cx,cz);
 for(let z=0;z<(dim?0:16);z++)for(let x=0;x<16;x++){
  const wx=cx*16+x,wz=cz*16+z,[h,b,tp,bi]=col(wx,wz);bio[x+z*16]=bi;
  for(let y=0;y<=(WTYPE==1?FLAT.n-1:Math.max(h,SEA));y++){
   let id=0;
   if(WTYPE==1){id=FLAT.ids[y]|0;if(FLAT.vd&&y==FLAT.n-1&&wx>=-1&&wx<=1&&wz>=-1&&wz<=1)id=3}
   else if(y==0)id=11;
   else if(y<=h){const dp=h-y;
    if(b==0||b==6){id=dp<3?(b==6||n2(wx/25,wz/25,3)<.55?5:6):3;if(b==0&&dp<3&&n2(wx/9,wz/9,5)>.74)id=B.clay}
    else if(b==3)id=bi==23?(dp<1?B.red_sand:bandBlock(y,wx,wz)):(dp<4?5:dp<7?21:3);
    else if(dp==0)id=surfTop(bi,b,h,wx,wz);
    else if(dp<4)id=(b==5&&h>50)?3:(BIO[bi].fill||2);
    else id=3;
    if(id==3){const r=hs(wx,y,wz^555);
     if(r<.0025&&y<14)id=18;else if(r<.005&&y<16)id=B.redstone_ore;else if(r<.0075&&y<28)id=17;else if(r<.0095&&y<30)id=B.lapis_ore;
     else if(b==5&&r<.0115&&y<40)id=B.emerald_ore;else if(r<.025&&y<48)id=16;else if(r<.035&&y<56)id=B.copper_ore;else if(r<.055&&y<64)id=15;
     else if(n3(wx/12,y/12,wz/12,61)>.8)id=B.granite;else if(n3(wx/12,y/12,wz/12,67)>.8)id=B.diorite;else if(n3(wx/12,y/12,wz/12,71)>.8)id=B.andesite;
     if(id==3&&y<9)id=B.deepslate}
    if(y>2&&(b==5?dp>=1:dp>=3)&&cave(wx,y,wz))id=y<7?26:0;
   }else if(y<=SEA)id=(y==SEA&&tp<.35&&b==0)?13:10;
   d[x+16*(z+16*y)]=id;if(id&&y>top)top=y}
  if(WTYPE!=1||FLAT.deco)top=Math.max(top,decorate(d,x,z,h,bi,b,wx,wz,top));
 }
 const put=(wx,y,wz,id,f)=>{const lx=wx-cx*16,lz=wz-cz*16;if(lx<0||lx>15||lz<0||lz>15||y<0||y>=H)return;const i=lx+16*(lz+16*y);if(f||!d[i]||BL[d[i]].cross){d[i]=id;if(y>top)top=y}};
 for(let tz=cz*16-2;tz<cz*16+(dim?-2:18);tz++)for(let tx=cx*16-2;tx<cx*16+18;tx++){
  const r=hs(tx,tz,51);if(r>.07)continue;
  const[h,b,,bi]=col(tx,tz),Bo=BIO[bi];if(!Bo.tree||(WTYPE==1?!(FLAT.deco&&FLAT.treeOK):h<=SEA+1)||b==0||b==6||(b==5&&h>=50)||r>=Bo.td)continue;
  placeTree(Bo.tree,put,tx,tz,h,k=>hs(tx*3+k,tz*5+k*7,57))}
 if(!dim&&(WTYPE!=1||FLAT.dung))top=Math.max(top,dungeon(d,mt_,cx,cz));
 if(!dim&&WTYPE==1&&(FLAT.lake||FLAT.lava))flatLakes(d,cx,cz);
 const c={cx,cz,d,m:mt_,hm,bio,top,dirty:true,em:[],mo:null,mt:null};
 if(dim)for(let i=0;i<d.length;i++){const q=d[i];if(q&&BL[q].emit)c.em.push([cx*16+(i&15),i>>8,cz*16+((i>>4)&15)])}
 const m=mods.get(cx+','+cz);
 if(m)for(const[i,v]of m){const id=v&4095;d[i]=id;mt_[i]=v>>12;const y=(i>>8);if(y>c.top)c.top=y;if(BL[id]&&BL[id].emit)c.em.push([cx*16+(i&15),y,cz*16+((i>>4)&15)]);rsReg(cx*16+(i&15),y,cz*16+((i>>4)&15),id)}
 for(let z=0;z<16;z++)for(let x=0;x<16;x++){let y=c.top;while(y>0&&!lightBlock(d[x+16*(z+16*y)]))y--;hm[x+z*16]=y}
 return c}
function getBlock(x,y,z){if(y<0)return WTYPE==1&&FLAT&&FLAT.pit?0:3;if(y>=H)return 0;const c=chunks.get((x>>4)+','+(z>>4));return c?c.d[(x&15)+16*((z&15)+16*y)]:0}
const chunkAt=(x,z)=>chunks.get((Math.floor(x)>>4)+','+(Math.floor(z)>>4));
function dirtyC(cx,cz){const c=chunks.get(cx+','+cz);if(c)c.dirty=true}
function setBlock(x,y,z,id,meta=0){
 if(y<0||y>=H)return;const cx=x>>4,cz=z>>4,k=cx+','+cz,c=chunks.get(k);if(!c)return;
 const lx=x&15,lz=z&15,i=lx+16*(lz+16*y),old=c.d[i],om=c.m[i];if(old===id&&om===meta)return;c.d[i]=id;c.m[i]=meta;rsReg(x,y,z,id);fluidNote(x,y,z);if(old!==id&&c.sl)relight(x,y,z,old,id);
 let m=mods.get(k);if(!m)mods.set(k,m=new Map());m.set(i,id|(meta<<12));if(y>c.top)c.top=y;
 const hi=c.hm[lx+lz*16],pass=lightBlock(id);
 if(pass&&y>hi)c.hm[lx+lz*16]=y;else if(!pass&&y==hi){let yy=y-1;while(yy>0&&!lightBlock(c.d[lx+16*(lz+16*yy)]))yy--;c.hm[lx+lz*16]=yy}
 c.dirty=true;if(lx==0)dirtyC(cx-1,cz);if(lx==15)dirtyC(cx+1,cz);if(lz==0)dirtyC(cx,cz-1);if(lz==15)dirtyC(cx,cz+1);
 if((old&&BL[old].emit)||(id&&BL[id].emit)){c.em=c.em.filter(e=>!(e[0]==x&&e[1]==y&&e[2]==z));if(id&&BL[id].emit)c.em.push([x,y,z]);for(let a=-1;a<=1;a++)for(let b=-1;b<=1;b++)dirtyC(cx+a,cz+b)}}
const hasNb=c=>{for(let a=-1;a<=1;a++)for(let b=-1;b<=1;b++)if((a||b)&&!chunks.has((c.cx+a)+','+(c.cz+b)))return false;return true};
function edit(x,y,z,id,meta=0){setBlock(x,y,z,id,meta);const cx=x>>4,cz=z>>4,lx=x&15,lz=z&15,l=[[0,0]];if(lx==0)l.push([-1,0]);if(lx==15)l.push([1,0]);if(lz==0)l.push([0,-1]);if(lz==15)l.push([0,1]);for(const[a,b]of l){const c=chunks.get((cx+a)+','+(cz+b));if(c&&c.dirty&&hasNb(c))meshChunk(c)}}

/* ================= MESH ================= */
const DIRS=[[1,0,0],[-1,0,0],[0,1,0],[0,-1,0],[0,0,1],[0,0,-1]];
const FC=[[[1,0,1],[1,0,0],[1,1,0],[1,1,1]],[[0,0,0],[0,0,1],[0,1,1],[0,1,0]],[[0,1,1],[1,1,1],[1,1,0],[0,1,0]],[[0,0,0],[1,0,0],[1,0,1],[0,0,1]],[[0,0,1],[1,0,1],[1,1,1],[0,1,1]],[[1,0,0],[0,0,0],[0,1,0],[1,1,0]]];
const CROSS=[[[0,0,0],[1,0,1],[1,1,1],[0,1,0]],[[1,0,0],[0,0,1],[0,1,1],[1,1,0]]];
const SHD=[.82,.82,1,.5,.68,.68],UVC=[[0,1],[1,1],[1,0],[0,0]],AOF=[.5,.68,.84,1];
const TINT=[[.55,.82,.33],[.55,.82,.33],[.4,.7,.25],[.75,.78,.4],[.6,.75,.65],[.5,.75,.4],[.55,.82,.33],[.5,.5,.5],[.5,.5,.5]];
const tu=(t,u)=>((t&(TPR-1))+.004+u*.992)/TPR,tv=(t,v)=>((t/TPR|0)+.004+v*.992)/TPR;
function meshChunk(c){
 c.dirty=false;
 const cs=[];for(let dz=-1;dz<=1;dz++)for(let dx=-1;dx<=1;dx++)cs.push(chunks.get((c.cx+dx)+','+(c.cz+dz)));
 const gc9=(x,z)=>cs[(z<0?0:z>15?2:1)*3+(x<0?0:x>15?2:1)];
 const gb=(x,y,z)=>{if(y<0)return 3;if(y>=H)return 0;const ch=gc9(x,z);return ch?ch.d[(x&15)+16*((z&15)+16*y)]:3};
 const LG=(x,y,z)=>{if(y>=H)return dim==0?240:0;if(y<0)return 0;const ch=gc9(x,z);if(!ch||!ch.sl)return 0;const i=(x&15)+16*((z&15)+16*y);return(ch.sl[i]<<4)|ch.bl[i]};
 const LGB=(x,y,z)=>{const a=LG(x,y,z),u=LG(x,y+1,z);return(Math.max(a>>4,u>>4)<<4)|Math.max(a&15,u&15)};
 const opq=(x,y,z)=>{const n=gb(x,y,z);return n&&BL[n].s&&!BL[n].tr&&!BL[n].box?1:0};
 const ems=[];
 const ov=[],oi=[],tvv=[],ti=[];let on_=0,tn=0;const bx=c.cx*16,bz=c.cz*16;
 for(let y=0;y<=c.top;y++)for(let z=0;z<16;z++)for(let x=0;x<16;x++){
  const id=c.d[x+16*(z+16*y)];if(!id)continue;const b=BL[id],T=b.tr;
  const meta=c.m[x+16*(z+16*y)];
  if(b.box){const bxs=typeof b.box=='function'?b.box(meta,bx+x,y,bz+z):b.box,tf=b.tf?b.tf(meta):[1,1,1],lg0=LGB(x,y,z),sky0=(lg0>>4)/15;let bl0=(lg0&15)/15;
   if(!bl0&&ems.length){for(const e of ems){const qd=Math.hypot(bx+x+.5-e[0],y+.5-e[1],bz+z+.5-e[2]),v=1-qd/9;if(v>bl0)bl0=v}}
   const V=T?tvv:ov,I_=T?ti:oi;
   for(const q of bxs){for(let f=0;f<6;f++){const d=DIRS[f];
     if((f==0&&q[3]>=1)||(f==1&&q[0]<=0)||(f==2&&q[4]>=1)||(f==3&&q[1]<=0)||(f==4&&q[5]>=1)||(f==5&&q[2]<=0)){const nid=gb(x+d[0],y+d[1],z+d[2]);if(nid&&(nid==id||(BL[nid].s&&!BL[nid].tr&&!BL[nid].box&&!BL[nid].cross)))continue}
     const tl=q[6]!==undefined?q[6]:(b.ttop&&f==2?b.ttop(meta):(b.tmeta?b.tmeta(meta):(f==2?b.t[0]:f==3?b.t[1]:b.t[2]))),sh=SHD[f]*.92,base=T?tn:on_;
     for(let k=0;k<4;k++){const cc=FC[f][k],px=cc[0]?q[3]:q[0],py=cc[1]?q[4]:q[1],pz=cc[2]?q[5]:q[2];let u,v;
      if(f==0){u=1-pz;v=1-py}else if(f==1){u=pz;v=1-py}else if(f==2){u=px;v=pz}else if(f==3){u=px;v=1-pz}else if(f==4){u=px;v=1-py}else{u=1-px;v=1-py}
      V.push(bx+x+px,y+py,bz+z+pz,tu(tl,u),tv(tl,v),tf[0]*sh,tf[1]*sh,tf[2]*sh,sky0,bl0)}
     I_.push(base,base+1,base+2,base,base+2,base+3);if(T)tn+=4;else on_+=4}}
   continue}
  if(b.cross){const tl=b.tmeta?b.tmeta(meta):b.t[2],tc_=b.tint?BIO[c.bio[x+z*16]].tint:[1,1,1],lgx=LGB(x,y,z),sky=(lgx>>4)/15,blx=(lgx&15)/15;
   for(const pl of CROSS){for(let k=0;k<4;k++){const q=pl[k];ov.push(bx+x+q[0],y+q[1],bz+z+q[2],tu(tl,UVC[k][0]),tv(tl,UVC[k][1]),tc_[0]*.9,tc_[1]*.9,tc_[2]*.9,sky,blx)}oi.push(on_,on_+1,on_+2,on_,on_+2,on_+3);on_+=4}continue}
  for(let f=0;f<6;f++){
   const d=DIRS[f],nx=x+d[0],ny=y+d[1],nz=z+d[2],nid=gb(nx,ny,nz);
   if(nid&&(nid==id||(BL[nid].s&&!BL[nid].tr&&!BL[nid].box)))continue;
   let tl=f==2?b.t[0]:f==3?b.t[1]:b.t[2],rotUV=false;
   if(b.axis){const ax=meta&3,end=ax==0?(f==2||f==3):ax==1?(f==0||f==1):(f==4||f==5);tl=end?b.t[0]:b.t[2];rotUV=!end&&ax!=0}
   else if(b.facing||b.facing6){const fr=b.facing6?meta%6:[1,0,5,4][meta&3];if(f==fr&&b.front!==undefined)tl=b.front}
   let tn_=(b.tint&&(f==2||b.leaf))?(b.tc||BIO[c.bio[x+z*16]].tint):[1,1,1];
   if(id==10&&BIO[c.bio[x+z*16]].water)tn_=BIO[c.bio[x+z*16]].water;
   const a=f>>1,a1=a==0?1:0,a2=a==2?1:2,lc0=LG(nx,ny,nz),ao=[],ls=[],lb=[];
   for(let k=0;k<4;k++){const cc=FC[f][k],s1=cc[a1]?1:-1,s2=cc[a2]?1:-1;let q1x=0,q1y=0,q1z=0,q2x=0,q2y=0,q2z=0;
    if(a1==0)q1x=s1;else q1y=s1;if(a2==2)q2z=s2;else q2y=s2;
    const o1=opq(nx+q1x,ny+q1y,nz+q1z),o2=opq(nx+q2x,ny+q2y,nz+q2z),ok=opq(nx+q1x+q2x,ny+q1y+q2y,nz+q1z+q2z);
    ao.push(OPT.ao?(o1&&o2?0:3-(o1+o2+ok)):3);
    const l1=o1?lc0:LG(nx+q1x,ny+q1y,nz+q1z),l2=o2?lc0:LG(nx+q2x,ny+q2y,nz+q2z),lk=((o1&&o2)||ok)?lc0:LG(nx+q1x+q2x,ny+q1y+q2y,nz+q1z+q2z);
    ls.push(OPT.smooth?((lc0>>4)+(l1>>4)+(l2>>4)+(lk>>4))/60:(lc0>>4)/15);lb.push(OPT.smooth?((lc0&15)+(l1&15)+(l2&15)+(lk&15))/60:(lc0&15)/15)}
   const V=T?tvv:ov,I_=T?ti:oi,base=T?tn:on_,up=(id==10||id==26)&&gb(x,y+1,z)!=id,fl=(meta>0&&meta<8)?.12+meta*.1:.12;
    const heights=[];
    for(let k=0;k<4;k++){const cc=FC[f][k],s=SHD[f]*AOF[ao[k]],uu=rotUV?UVC[k][1]:UVC[k][0],vv=rotUV?UVC[k][0]:UVC[k][1];let py=cc[1];if(up&&cc[1]){let sum=0,count=0;for(const dx of(cc[0]?[0,1]:[-1,0]))for(const dz of(cc[2]?[0,1]:[-1,0])){const fx=x+dx,fz=z+dz;if(gb(fx,y,fz)==id){const mm=getMeta(fx,y,fz);sum+=gb(fx,y+1,fz)==id?1:1-(mm>0&&mm<8?.12+mm*.1:.12);count++}}py=count?sum/count:1-fl}heights.push(py);V.push(bx+x+cc[0],y+py,bz+z+cc[2],tu(tl,uu),tv(tl,vv),tn_[0]*s,tn_[1]*s,tn_[2]*s,ls[k],lb[k])}
    if(Math.abs(heights[0]-heights[2])<=Math.abs(heights[1]-heights[3]))I_.push(base,base+1,base+2,base,base+2,base+3);else I_.push(base+1,base+2,base+3,base+1,base+3,base);
   if(T)tn+=4;else on_+=4}}
 freeMesh(c.mo);freeMesh(c.mt);c.mo=mkMesh(ov,oi);c.mt=mkMesh(tvv,ti)}

/* ================= ESTADO ================= */
const P={x:.5,y:80,z:.5,vx:0,vy:0,vz:0,yaw:0,pitch:0,w:.6,h:1.8,onGround:false,hp:20,food:20,air:10,fly:false,sprint:false,peak:80,mine:null,target:null,walkT:0,walkAmp:0,fx:{}};
let gm=1,dead=false,peace=false,tod=.3,dayF=1,flash=0,spawned=false,showDbg=false,locked=false,invOpen=false,msgs=[],fps=60,swing=0,view=0;
const keys={},mouse={l:false,r:false};
const inv=Array(36).fill(null),armor=[0,0,0,0];let sel=0;
const mobs=[],items=[],parts=[],tnts=[],arrows=[];
function addInv(id,n){const mx=64;for(let i=0;i<36&&n>0;i++){const s=inv[i];if(s&&s.id==id&&s.n<mx){const a=Math.min(n,mx-s.n);s.n+=a;n-=a}}
 for(let i=0;i<36&&n>0;i++)if(!inv[i]){const a=Math.min(n,mx);inv[i]={id,n:a};n-=a}return n}
const cntT=i=>typeof i=='string'?TAG[i].reduce((a,t)=>a+cntT(t),0):inv.reduce((a,s)=>a+(s&&s.id==i?s.n:0),0);
function takeT(i,n){if(typeof i=='string'){for(const t of TAG[i]){const h=Math.min(n,cntT(t));if(h){takeT(t,h);n-=h}}return}for(let k=35;k>=0&&n>0;k--){const s=inv[k];if(s&&s.id==i){const a=Math.min(n,s.n);s.n-=a;n-=a;if(!s.n)inv[k]=null}}}
const msg=t=>{msgs.push({t:performance.now(),s:t});if(msgs.length>100)msgs.shift()};
const armorPts=()=>armor.reduce((a,i)=>a+(i?ARM[i].pts:0),0);
let SP=null;
for(let r=0;r<900&&!SP;r+=6)for(let a=0;a<(r?8:1)&&!SP;a++){const x=Math.round(Math.cos(a*.785)*r),z=Math.round(Math.sin(a*.785)*r),[h,b]=col(x,z);if(h>SEA+1&&b!=0&&b!=5&&b!=6)SP=[x+.5,h+2,z+.5]}
if(!SP)SP=[.5,SEA+4,.5];
[P.x,P.y,P.z]=SP;
function placeSpawn(){if(!chunkAt(SP[0],SP[2]))return false;
 for(let t=0;t<30;t++){const x=Math.floor(SP[0])+t,z=Math.floor(SP[2]);if(!chunkAt(x,z))continue;
  for(let y=H-1;y>0;y--){const b=getBlock(x,y,z);if((WTYPE==1&&b==10)||(b&&BL[b].s&&!BL[b].leaf&&!(b>=7&&b<=8))){if(!getBlock(x,y+1,z)&&!getBlock(x,y+2,z)){SP=[x+.5,y+1.01,z+.5];[P.x,P.y,P.z]=SP;P.vy=0;P.peak=P.y;spawned=true;return true}break}}}
 return false}

/* ================= SKIN (jogador) ================= */
const skinCv=document.createElement('canvas');skinCv.width=skinCv.height=64;const sg=skinCv.getContext('2d');let SKH=64;
function paintBox(u,v,w,h,d,c){sg.fillStyle=c;for(const r of[[u+d,v,w,d],[u+d+w,v,w,d],[u,v+d,d,h],[u+d,v+d,w,h],[u+d+w,v+d,d,h],[u+2*d+w,v+d,w,h]])sg.fillRect(...r)}
function defaultSkin(){skinCv.width=skinCv.height=64;SKH=64;sg.clearRect(0,0,64,64);
 const sk='rgb(224,172,129)',hr='rgb(74,50,30)',sh='rgb(58,110,190)',pn='rgb(48,52,110)',so='rgb(40,40,45)';
 paintBox(0,0,8,8,8,sk);sg.fillStyle=hr;for(const r of[[8,0,8,8],[24,8,8,8],[0,8,8,3],[16,8,8,3],[8,8,8,2]])sg.fillRect(...r);
 sg.fillStyle='#fff';sg.fillRect(9,12,2,1);sg.fillRect(13,12,2,1);sg.fillStyle='#2a4aa0';sg.fillRect(10,12,1,1);sg.fillRect(13,12,1,1);sg.fillStyle='#a05050';sg.fillRect(10,14,4,1);
 paintBox(16,16,8,12,4,sh);
 for(const[u,v]of[[40,16],[32,48]]){paintBox(u,v,4,12,4,sh);sg.fillStyle=sk;for(const r of[[u+4,v+12,4,4],[u+8,v+12,4,4],[u+12,v+12,4,4],[u+16,v+12,4,4]])sg.fillRect(r[0],r[1]+4-4+0,r[2],r[3]);sg.fillRect(u+4,v+4,4,4);sg.fillStyle=sk;sg.fillRect(u,v+4+8,4,4)}
 for(const[u,v]of[[0,16],[16,48]]){paintBox(u,v,4,12,4,pn);sg.fillStyle=so;for(const r of[[u,v+4+9,4,3],[u+4,v+4+9,4,3],[u+8,v+4+9,4,3],[u+12,v+4+9,4,3]])sg.fillRect(...r)}
 upSkin()}
function upSkin(){gl.activeTexture(gl.TEXTURE1);gl.bindTexture(gl.TEXTURE_2D,skinTex);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,skinCv);gl.activeTexture(gl.TEXTURE0)}
function setSkin(img,save){skinCv.width=img.width;skinCv.height=img.height;sg.clearRect(0,0,img.width,img.height);sg.drawImage(img,0,0);SKH=img.height*64/img.width;upSkin();
 if(save){try{lsh.setItem('mcjs_skin',skinCv.toDataURL())}catch(e){}}}
defaultSkin();
try{const s=lsh.getItem('mcjs_skin');if(s){const im=new Image();im.onload=()=>setSkin(im,false);im.src=s}}catch(e){}
// texturas de entidades vindas do pacote do usuário (zombie, skeleton, creeper, steve...)
const ENT={};
function addEntTex(name,img){gl.activeTexture(gl.TEXTURE2);const t=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,t);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MIN_FILTER,gl.NEAREST);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MAG_FILTER,gl.NEAREST);
 gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_S,gl.CLAMP_TO_EDGE);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE);gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,img);gl.activeTexture(gl.TEXTURE0);
 ENT[name]={tex:t,th:img.height*64/img.width,legacy:img.height*2<=img.width}}
function bindUnit(u,t){gl.activeTexture(gl.TEXTURE0+u);gl.bindTexture(gl.TEXTURE_2D,t);gl.uniform1i(U.T,u)}

/* ================= FÍSICA ================= */
function collides(e){const w=e.w/2;for(let y=Math.floor(e.y);y<=Math.floor(e.y+e.h-1e-3);y++)for(let z=Math.floor(e.z-w);z<=Math.floor(e.z+w-1e-4);z++)for(let x=Math.floor(e.x-w);x<=Math.floor(e.x+w-1e-4);x++){const b=getBlock(x,y,z);if(!b)continue;const q=BL[b];
 if(q.box){if(q.nocol)continue;const mt=getMeta(x,y,z),bx=typeof q.box=='function'?q.box(mt,x,y,z):q.box;for(const o of bx){const hh=q.tall&&o[4]>=.99?1.5:o[4];if(e.x+w>x+o[0]&&e.x-w<x+o[3]&&e.z+w>z+o[2]&&e.z-w<z+o[5]&&e.y+e.h>y+o[1]&&e.y<y+hh)return true}}
 else if(q.s)return true}return false}
function moveEnt(e,dx,dy,dz){
 const n=Math.max(1,Math.ceil(Math.max(Math.abs(dx),Math.abs(dy),Math.abs(dz))/.25));dx/=n;dy/=n;dz/=n;const wasG=e.onGround;e.hitX=false;e.hitZ=false;e.onGround=false;
 for(let i=0;i<n;i++){
  if(dx){e.x+=dx;if(collides(e)){if(wasG&&e.stepUp!==0){e.y+=.6;if(collides(e)){e.y-=.6;e.x-=dx;dx=0;e.hitX=true}}else{e.x-=dx;dx=0;e.hitX=true}}}
  if(dz){e.z+=dz;if(collides(e)){if(wasG&&e.stepUp!==0){e.y+=.6;if(collides(e)){e.y-=.6;e.z-=dz;dz=0;e.hitZ=true}}else{e.z-=dz;dz=0;e.hitZ=true}}}
  if(dy){e.y+=dy;if(collides(e)){e.y-=dy;if(dy<0)e.onGround=true;dy=0;e.vy=0}}}}
const blockAt=(x,y,z)=>getBlock(Math.floor(x),Math.floor(y),Math.floor(z));
function hurtP(n,dx=0,dz=0){if(gm!=0||dead)return;n*=(1-Math.min(20,armorPts())/25)*[0,.6,1,1.4][diff]*(P.fx.resist?.8:1);P.hp-=n;flash=.35;const l=Math.hypot(dx,dz)||1;P.vx=-dx/l*4;P.vz=-dz/l*4;P.vy=Math.max(P.vy,4);if(P.hp<=0)die()}
function die(){dead=true;mouse.l=mouse.r=false;msg('Você morreu! Pressione R para renascer.');
 const dr=(id,n)=>items.push({x:P.x,y:P.y+1,z:P.z,vx:(Math.random()-.5)*4,vy:4,vz:(Math.random()-.5)*4,id,n,age:0,w:.25,h:.25});
 if(!RULES.keepInventory){for(let i=0;i<36;i++)if(inv[i]){dr(inv[i].id,inv[i].n);inv[i]=null}for(let i=0;i<4;i++)if(armor[i]){dr(armor[i],1);armor[i]=0}}}
function respawn(){dead=false;P.hp=20;P.food=20;P.air=10;P.fx={};if(dim!=0)goDim(0,SP[0],SP[2],false);else[P.x,P.y,P.z]=SP;P.vx=P.vy=P.vz=0;P.peak=P.y;if(gm==0)addInv(I.wooden_pickaxe,1)}
function updPlayer(dt){
 if(!chunkAt(P.x,P.z))return;
 if(P.ride){const m=P.ride;if(m.dead||m.dying>0||keys.ShiftLeft){m.rider=false;P.ride=null}else{m.rider=true;P.x=m.x;P.y=m.y+m.h*.75;P.z=m.z;P.vx=P.vy=P.vz=0;P.peak=P.y;return}}
 const fly=P.fly||gm==2;
 const fw=(keys.KeyW?1:0)-(keys.KeyS?1:0),rt=(keys.KeyD?1:0)-(keys.KeyA?1:0),l=Math.hypot(fw,rt)||1;
 P.sprint=(keys.ControlLeft||P.spr)&&fw>0&&(gm!=0||P.food>6);
 let sp=4.3*(P.sprint?1.5:1)*(keys.ShiftLeft&&!fly?.4:1)*(P.fx.speed?1+.2*(P.fx.speed.a||1):1)*(P.speedMul||1)*slowMul();if(fly)sp*=P.sprint?3:2.2;
 const sy=Math.sin(P.yaw),cy=Math.cos(P.yaw);
 let wx=(-sy*fw/l+cy*rt/l)*sp,wz=(-cy*fw/l-sy*rt/l)*sp;
 const inW=blockAt(P.x,P.y+.4,P.z)==10,inL=blockAt(P.x,P.y+.4,P.z)==26||blockAt(P.x,P.y+1,P.z)==26;
 if(inW||inL){wx*=.6;wz*=.6}
 const bq=BL[blockAt(P.x,P.y-.1,P.z)],k=Math.min(1,dt*(P.onGround||fly?((bq&&bq.slip)?bq.slip*60:12):3));P.vx+=(wx-P.vx)*k;P.vz+=(wz-P.vz)*k;
 if(fly)P.vy=((keys.Space?1:0)-(keys.ShiftLeft?1:0))*(P.sprint?12:8);
 else if(ladderAt(P)){P.vy=(keys.Space||fw>0)?3.2:(keys.ShiftLeft?0:-2);P.peak=P.y}
 else if(inW||inL){P.vy+=(keys.Space?18:-9)*dt;P.vy=Math.max(-3,Math.min(keys.Space?3.5:1,P.vy));if(inL)P.vy=Math.max(P.vy,-1.5);if((inW||inL)&&(P.hitX||P.hitZ)&&(fw>0||keys.Space))P.vy=Math.max(P.vy,inL?6.4:7.4)}
 else{P.vy-=28*dt;if(P.vy<-50)P.vy=-50;if(keys.Space&&P.onGround)P.vy=8.6*(P.fx.jump?1.3:1);if(P.fx.slowfall)P.vy=Math.max(P.vy,-2)}
 if(gm==2){P.x+=P.vx*dt;P.y+=P.vy*dt;P.z+=P.vz*dt}else{const wasG=P.onGround,vy0=P.vy;moveEnt(P,P.vx*dt,P.vy*dt,P.vz*dt);{const bq2=BL[blockAt(P.x,P.y-.1,P.z)];if(P.onGround&&vy0<-4&&bq2&&bq2.bounce&&!keys.ShiftLeft){P.vy=-vy0*.8;P.onGround=false;P.peak=P.y}}
  if(P.hitX&&P.onGround&&!fly)P.vx=0;
  if(!P.onGround&&!inW&&!fly){if(P.y>P.peak)P.peak=P.y}
  else{if(P.onGround&&!wasG&&!fly&&gm==0&&RULES.fallDamage&&!P.fx.slowfall&&P.peak-P.y>3.4)hurtP(Math.floor(P.peak-P.y-3));P.peak=P.y}
  if(inW||fly)P.peak=P.y}
 const spd=Math.hypot(P.vx,P.vz);P.walkT+=spd*dt*2.2;P.walkAmp+=(Math.min(1,spd/3)*(P.onGround||fly?1:.3)-P.walkAmp)*Math.min(1,dt*10);
 if(P.y<-30)voidFall();
 if(gm==0){
  if(inL&&!P.fx.fireres)hurtP(12*dt);
  if(blockAt(P.x,P.y+1.62,P.z)==10&&!P.fx.waterb){P.air-=dt;if(P.air<=0){P.air=0;P.drown=(P.drown||0)+dt;if(P.drown>1){P.drown=0;hurtP(2)}}}else P.air=Math.min(10,P.air+dt*4);
  P.food=Math.max(0,P.food-dt*(.02+(P.sprint?.12:0)+(mouse.l?.03:0)));
  P.reg=(P.reg||0)+dt;if(P.reg>4){P.reg=0;if(P.food>=18&&P.hp<20)P.hp++;else if(P.food<=0)hurtP(1)}
 }else{P.hp=20;P.food=20;P.air=10}
}

/* ================= RAIO / INTERAÇÃO ================= */
function ray(ox,oy,oz,dx,dy,dz,max,solidOnly,liq){
 let x=Math.floor(ox),y=Math.floor(oy),z=Math.floor(oz);
 const sx=dx>0?1:-1,sy=dy>0?1:-1,sz=dz>0?1:-1;
 const tdx=Math.abs(1/(dx||1e-9)),tdy=Math.abs(1/(dy||1e-9)),tdz=Math.abs(1/(dz||1e-9));
 let tx=(dx>0?x+1-ox:ox-x)*tdx,ty=(dy>0?y+1-oy:oy-y)*tdy,tz=(dz>0?z+1-oz:oz-z)*tdz,t=0;
 for(let i=0;i<64;i++){
  const id=getBlock(x,y,z);
  if(id&&(liq||!BL[id].liq)&&(!solidOnly||BL[id].s)){
   const b=BL[id],mt=getMeta(x,y,z);
   const boxes=b.box?(typeof b.box=='function'?b.box(mt,x,y,z):b.box):[[0,0,0,1,1,1]];
   let hit=null;
   for(const box of boxes){
    const mn=[x+box[0],y+box[1],z+box[2]],mx=[x+box[3],y+box[4],z+box[5]];
    const o=[ox,oy,oz],d=[dx,dy,dz];
    let near=0,far=max,n=[0,0,0],ok=true;
    for(let a=0;a<3;a++){
     if(Math.abs(d[a])<1e-9){if(o[a]<mn[a]||o[a]>mx[a]){ok=false;break}}
     else{
      let p=(mn[a]-o[a])/d[a],q=(mx[a]-o[a])/d[a],sign=-1;
      if(p>q){[p,q]=[q,p];sign=1}
      if(p>near){near=p;n=[0,0,0];n[a]=sign}
      far=Math.min(far,q);
      if(near>far){ok=false;break}
     }
    }
    if(ok&&far>=0&&near<=max&&(!hit||near<hit.t))
     hit={x,y,z,id,nx:n[0],ny:n[1],nz:n[2],t:Math.max(0,near)};
   }
   const exit=Math.min(tx,ty,tz);
   if(hit&&hit.t<=exit+0.0001)return hit;
  }
  if(tx<ty&&tx<tz){x+=sx;t=tx;tx+=tdx}
  else if(ty<tz){y+=sy;t=ty;ty+=tdy}
  else{z+=sz;t=tz;tz+=tdz}
  if(t>max)break;
 }
 return null;
}
function rayMob(ox,oy,oz,dx,dy,dz,max){let best=null;
 for(const m of mobs){if(m.dying>0)continue;const w=m.w/2,mn=[m.x-w,m.y,m.z-w],mx=[m.x+w,m.y+m.h,m.z+w],o=[ox,oy,oz],d=[dx,dy,dz];let t0=0,t1=max,ok=true;
  for(let i=0;i<3;i++){if(Math.abs(d[i])<1e-9){if(o[i]<mn[i]||o[i]>mx[i]){ok=false;break}}else{let a=(mn[i]-o[i])/d[i],b=(mx[i]-o[i])/d[i];if(a>b)[a,b]=[b,a];t0=Math.max(t0,a);t1=Math.min(t1,b);if(t0>t1){ok=false;break}}}
  if(ok&&(!best||t0<best.t))best={m,t:t0}}
 return best}
const toolOf=id=>IT[id]&&IT[id].tool?IT[id]:null;
function mineInfo(b,held){const tl=toolOf(held),kind=b.mat=='r'?'p':b.mat=='w'?'a':'s';let sp=1;if(tl&&tl.tool==kind)sp=tl.spd;
 const ok=b.need===undefined||b.need<0||(tl&&tl.tool=='p'&&tl.tier>=b.need);return{t:Math.max(.05,b.hard*(ok?1.5:5)/sp),ok}}
function spawnItem(x,y,z,id,n){items.push({x,y,z,vx:(Math.random()-.5)*2,vy:3,vz:(Math.random()-.5)*2,id,n,age:0,w:.25,h:.25})}
function burst(x,y,z,tl,n,col){n=(OPT.part==2?0:OPT.part==1?Math.ceil(n/3):n);for(let i=0;i<n;i++)parts.push({x,y,z,vx:(Math.random()-.5)*4,vy:Math.random()*4,vz:(Math.random()-.5)*4,life:.5+Math.random()*.5,tl,col})}
function ignite(x,y,z,t=3){edit(x,y,z,0);tnts.push({x:x+.5,y:y+.5,z:z+.5,t,vy:2,w:.98,h:.98})}
function explode(x,y,z,r,pw,nb){
 for(let dx=-r;dx<=r;dx++)for(let dy=-r;dy<=r;dy++)for(let dz=-r;dz<=r;dz++){
  if(nb)continue;const q=Math.hypot(dx,dy,dz);if(q>r+Math.random()*.6-.3)continue;
  const bx=Math.floor(x)+dx,by=Math.floor(y)+dy,bz=Math.floor(z)+dz,id=getBlock(bx,by,bz);
  if(!id||id==11||id==24||BL[id].liq)continue;
  if(id==23){setBlock(bx,by,bz,0);tnts.push({x:bx+.5,y:by+.5,z:bz+.5,t:.4+Math.random()*.8,vy:0,w:.98,h:.98});continue}
  if(Math.random()<.12&&gm==0&&!BL[id].leaf){const dd=BL[id].drop!==undefined?BL[id].drop:id;if(dd)spawnItem(bx+.5,by+.5,bz+.5,dd,1)}
  setBlock(bx,by,bz,0)}
 burst(x,y,z,TN.white,30,[1,.6,.1]);
 for(const m of mobs){const d=Math.hypot(m.x-x,m.y+.5-y,m.z-z);if(d<r*2)hurtMob(m,(1-d/(r*2))*pw,m.x-x,m.z-z,true)}
 const d=Math.hypot(P.x-x,P.y+1-y,P.z-z);if(d<r*2){hurtP((1-d/(r*2))*pw,x-P.x,z-P.z);if(gm!=2)P.vy+=6*(1-d/(r*2))}}
function attack(mb){const s=inv[sel],it=s&&IT[s.id];let dmg=(it&&it.dmg?it.dmg:1)+(P.fx.strength?3:0);if(gm==1)dmg=100;hurtMob(mb,dmg,mb.x-P.x,mb.z-P.z,false,true)}
function equip(id){const a=ARM[id].armor,old=armor[a];armor[a]=id;return old}
/* ================= MOBS (modelos, IA, animações) ================= */
const W1=[1,1,1];
function human(skin,shirt,pants,face,th){const a=th?.125:.25,bx=th?.3125:.375,lx=th?.125:.125;return[
 {s:[.5,.5,.5],o:[0,1.75,0],c:skin,f:TN[face],pv:-.25,hd:1,uv:[0,0,8,8,8]},{s:[.5,.75,.25],o:[0,1.125,0],c:shirt,uv:[16,16,8,12,4]},
 {s:[a,.75,a],o:[-bx,1.125,0],c:th?shirt:skin,sw:.15,ph:1,ang:-1.4,uv:[40,16,th?2:4,12,th?2:4]},{s:[a,.75,a],o:[bx,1.125,0],c:th?shirt:skin,sw:.15,ph:-1,ang:-1.4,uv:[32,48,th?2:4,12,th?2:4],uvL:[40,16,th?2:4,12,th?2:4]},
 {s:[a,.75,a],o:[-lx,.375,0],c:pants,sw:.8,ph:1,uv:[0,16,th?2:4,12,th?2:4]},{s:[a,.75,a],o:[lx,.375,0],c:pants,sw:.8,ph:-1,uv:[16,48,th?2:4,12,th?2:4],uvL:[0,16,th?2:4,12,th?2:4]}]}
function quad(c1,c2,c3,L,Wd,Hb,lh,face,hs_=.45){const g=[[1,1],[-1,-1],[1,-1],[-1,1]].map((q,i)=>({s:[.2,lh,.2],o:[q[0]*(Wd/2-.1),lh/2,q[1]*(L/2-.15)],c:c3,sw:.7,ph:i<2?1:-1}));
 return[{s:[Wd,Hb,L],o:[0,lh+Hb/2,0],c:c1},{s:[hs_,hs_,hs_],o:[0,lh+Hb*.7,L/2+.2],c:c2,f:TN[face],pv:-hs_/2,hd:1},...g]}
const MT={
 pig:{hp:10,w:.8,h:.9,sp:1.6,kind:'p',parts:quad([1,.75,.8],W1,[.95,.7,.75],.85,.55,.5,.35,'pface'),drops:[[I.porkchop,1,2]]},
 cow:{hp:10,w:.9,h:1.4,sp:1.4,kind:'p',parts:quad([.38,.24,.14],[.33,.22,.14],[.3,.2,.12],1.1,.7,.7,.6,'face'),drops:[[I.beef,1,2],[I.leather,0,2]]},
 sheep:{hp:8,w:.9,h:1.3,sp:1.4,kind:'p',parts:quad([.95,.95,.95],[.4,.35,.32],[.75,.65,.55],.95,.65,.6,.45,'face'),drops:[[I.mutton,1,2],[B.wool_white,1,1]]},
 chicken:{hp:4,w:.4,h:.7,sp:1.3,kind:'p',flap:1,parts:[{s:[.3,.3,.45],o:[0,.4,0],c:[.95,.95,.95]},{s:[.2,.25,.2],o:[0,.62,.27],c:[.95,.95,.95],pv:-.12,hd:1},{s:[.1,.06,.12],o:[0,.58,.4],c:[.95,.6,.1]},{s:[.05,.1,.05],o:[0,.5,.4],c:[.8,.1,.1]},
  {s:[.06,.25,.06],o:[-.08,.125,0],c:[.9,.7,.15],sw:.9,ph:1},{s:[.06,.25,.06],o:[.08,.125,0],c:[.9,.7,.15],sw:.9,ph:-1},
  {s:[.05,.2,.3],o:[-.19,.45,0],c:[.9,.9,.9],wing:1},{s:[.05,.2,.3],o:[.19,.45,0],c:[.9,.9,.9],wing:-1}],drops:[[I.chicken,1,1],[I.feather,0,2]]},
 villager:{hp:20,w:.6,h:1.95,sp:1.3,kind:'v',parts:[{s:[.5,.65,.5],o:[0,1.7,0],c:[.9,.7,.6],f:TN.face,pv:-.3,hd:1},{s:[.12,.22,.12],o:[0,1.65,.3],c:[.75,.55,.45]},{s:[.55,.9,.3],o:[0,1.05,0],c:[.45,.3,.2]},
  {s:[.65,.22,.22],o:[0,1.15,.18],c:[.45,.3,.2]},{s:[.22,.6,.25],o:[-.12,.3,0],c:[.35,.25,.15],sw:.8,ph:1},{s:[.22,.6,.25],o:[.12,.3,0],c:[.35,.25,.15],sw:.8,ph:-1}],drops:[[I.emerald,0,1],[I.bread,0,1]]},
 wolf:{hp:8,w:.6,h:.85,sp:1.9,kind:'n',range:20,dmg:3,parts:[...quad([.8,.8,.8],[.85,.85,.85],[.75,.75,.75],.7,.35,.4,.4,'face',.35),{s:[.1,.1,.35],o:[0,.72,-.45],c:[.78,.78,.78],tail:1}],drops:[[I.bone,0,1]]},
 zombie:{hp:20,w:.6,h:1.95,sp:2.3,kind:'h',range:30,dmg:3,burn:1,ent:'zombie',parts:human([.55,.75,.45],[.2,.35,.6],[.25,.25,.55],'zface'),drops:[[I.rotten,0,2],[I.carrot,0,1],[I.potato,0,1],[I.iron_ingot,0,1]]},
 skeleton:{hp:20,w:.6,h:1.95,sp:2.1,kind:'h',range:30,burn:1,ent:'skeleton',parts:human([.82,.82,.78],[.75,.75,.72],[.7,.7,.66],'sface',1),drops:[[I.bone,0,2],[I.arrow,0,2]]},
 bomber:{hp:20,w:.6,h:1.7,sp:2.2,kind:'h',range:30,ent:'creeper',parts:[{s:[.5,.5,.5],o:[0,1.375,0],c:W1,f:TN.cface,pv:-.25,hd:1,uv:[0,0,8,8,8]},{s:[.5,.75,.25],o:[0,.75,0],c:[.3,.7,.3],uv:[16,16,8,12,4]},
  ...[[-1,1],[1,1],[-1,-1],[1,-1]].map((q,i)=>({s:[.25,.375,.25],o:[q[0]*.125,.19,q[1]*.2],c:[.25,.6,.25],sw:.7,ph:i%2?1:-1,uv:[0,16,4,6,4]}))],drops:[[I.gunpowder,0,2]]},
 spider:{hp:16,w:1,h:.7,sp:3,kind:'h',range:25,dmg:2,parts:[{s:[.7,.4,.5],o:[0,.45,-.1],c:[.25,.2,.18]},{s:[.4,.35,.4],o:[0,.45,.35],c:W1,f:TN.spface,pv:-.17,hd:1},
  ...[0,1,2,3].flatMap(i=>[-1,1].map(sg_=>({s:[.8,.07,.07],o:[sg_*.55,.38,-.3+i*.22],c:[.2,.16,.14],sw:.3,ph:(i%2?1:-1)*sg_})))],drops:[[I.string,0,2],[I.spider_eye,0,1]]},
 stalker:{hp:40,w:.6,h:2.8,sp:3.2,kind:'n',range:30,dmg:6,tp:1,parts:[{s:[.5,.5,.5],o:[0,2.0,0],c:[.5,.5,.5],f:TN.eface,pv:-.25,hd:1},{s:[.5,.75,.25],o:[0,1.375,0],c:[.1,.07,.13]},
  {s:[.15,1,.15],o:[-.325,1.25,0],c:[.1,.07,.13],sw:.15,ph:1},{s:[.15,1,.15],o:[.325,1.25,0],c:[.1,.07,.13],sw:.15,ph:-1},{s:[.2,1,.2],o:[-.1,.5,0],c:[.1,.07,.13],sw:.8,ph:1},{s:[.2,1,.2],o:[.1,.5,0],c:[.1,.07,.13],sw:.8,ph:-1}],drops:[[I.ender_pearl,0,1]]},
 slime:{hp:4,w:.8,h:.8,sp:3,kind:'h',range:20,dmg:2,slime:1,parts:[],drops:[[I.slime,0,2]]}};
for(const k in MT)MT[k].host=MT[k].kind=='h';
function slimeParts(m){const z=m.size*.5+.3,sq=m.squish||0;return[{s:[z*(1-sq*.2),z*(1+sq*.35),z*(1-sq*.2)],o:[0,z*(1+sq*.35)/2,0],c:MT[m.t].col||W1,f:TN.slface,all:undefined,pv:0}]}
function spawnMob(t,x,y,z,size){const T=MT[t];if(!T)return null;const m={t,x,y,z,vx:0,vy:0,vz:0,w:T.w,h:T.h,yaw:Math.random()*6.28,hp:T.hp,sw:0,st:0,tm:0,walk:0,hurt:0,cd:1,fuse:0,flee:0,fire:0,kx:0,kz:0,shoot:2,ang:0,hy:0,roll:0,dying:0,hop:0,squish:0,flapT:0,tpT:5};
 if(T.slime){m.size=size||(1+Math.floor(Math.random()*3));m.hp=[0,4,8,16][m.size];m.w=m.h=m.size*.5+.3}mobs.push(m);return m}
function groundY(x,z){if(!chunkAt(x,z))return -1;for(let y=H-1;y>0;y--){const b=getBlock(Math.floor(x),y,Math.floor(z));if(b&&(BL[b].s||BL[b].liq))return BL[b].liq?-1:y+1}return -1}
function hurtMob(m,dmg,dx,dz,expl,byP){if(m.dying>0)return;m.hp-=dmg;m.hurt=.35;const l=Math.hypot(dx,dz)||1;m.kx=dx/l*(expl?9:5);m.kz=dz/l*(expl?9:5);m.vy=expl?7:4.5;m.tm=0;
 const T=MT[m.t];if(T.kind=='p'||T.kind=='v'){m.flee=4;m.yaw=Math.atan2(dx,dz)}else if(byP&&(T.kind=='n'||m.t=='spider'))m.ang=25;
 if(T.tp&&byP&&Math.random()<.5)tpMob(m,10)}
function tpMob(m,r){for(let i=0;i<12;i++){const a=Math.random()*6.283,x=m.x+Math.cos(a)*r,z=m.z+Math.sin(a)*r,y=groundY(x,z);if(y>0){burst(m.x,m.y+1,m.z,TN.white,12,[.7,.2,.9]);m.x=x;m.y=y;m.z=z;burst(x,y+1,z,TN.white,12,[.7,.2,.9]);return}}}
function finishMob(m){const T=MT[m.t];
 if(m.dropId)spawnItem(m.x,m.y+.5,m.z,m.dropId,1);if(!m.noDrop)for(const d of T.drops){const n=d[1]+Math.floor(Math.random()*(d[2]-d[1]+1));if(n&&(d[2]-d[1]<2||Math.random()<.9))spawnItem(m.x,m.y+.5,m.z,d[0],n)}
 if(T.slime&&m.size>1)for(let i=0;i<2+(Math.random()<.5?1:0);i++){const c=spawnMob('slime',m.x+(Math.random()-.5),m.y+.3,m.z+(Math.random()-.5),m.size-1);if(c)c.vy=5}
 burst(m.x,m.y+.7,m.z,TN.white,10,[.8,.1,.1]);m.dead=true;if(!m.noDrop)addXp(T.host?5:2)}
function updMob(m,dt){
 if(!chunkAt(m.x,m.z))return;
 const T=MT[m.t],K=T.kind;if(T.boat&&!(m.dying>0)){boatTick(m,dt);if(m.hp<=0)m.dying=.01;return}
 if(m.dying>0){m.dying-=dt;m.roll=Math.min(1.57,(1-m.dying/.6)*1.57);if(m.dying<=0)finishMob(m);m.vy-=26*dt;moveEnt(m,0,m.vy*dt,0);return}
 const dx=P.x-m.x,dz=P.z-m.z,dist=Math.hypot(dx,dz);let sp=0;
 m.hurt=Math.max(0,m.hurt-dt);m.cd-=dt;m.tm-=dt;m.flee=Math.max(0,m.flee-dt);m.ang=Math.max(0,m.ang-dt);m.hop-=dt;
 const canT=gm==0&&!dead,hostileNow=T.host&&!peace&&!(m.t=='spider'&&dayF>.5&&m.ang<=0);
 const aggro=canT&&dist<(T.range||0)&&(hostileNow||m.ang>0);
 if(m===P.ride){m.yaw=P.yaw+Math.PI;sp=((keys.KeyW?1:0)-(keys.KeyS?.5:0))*T.sp*2.4;if(keys.Space&&m.onGround)m.vy=9}
 else if(aggro){m.yaw=Math.atan2(dx,dz);sp=T.sp;
  if(m.t=='skeleton'||m.t=='wisp'){if(dist<5)sp=-T.sp;else if(dist<11)sp=0;m.shoot-=dt;
   if(dist<18&&m.shoot<=0){m.shoot=2;const ex=m.x,ey=m.y+1.5,ez=m.z,tx=P.x-ex,ty=P.y+1.2-ey,tz=P.z-ez,l=Math.hypot(tx,ty,tz);arrows.push({fire:m.t=='wisp',x:ex,y:ey,z:ez,vx:tx/l*22,vy:ty/l*22+dist*.18,vz:tz/l*22,life:4})}}
  else if(m.t=='bomber'){if(dist<3){m.fuse+=dt;sp=0}else m.fuse=Math.max(0,m.fuse-dt*2);if(m.fuse>1.5){explode(m.x,m.y+.5,m.z,3,14,!RULES.mobGriefing);m.noDrop=true;m.dead=true;return}}
  else if(T.slime){const dm=Math.max(2,m.size);if(m.onGround){sp=0;if(m.hop<=0){m.vy=6.5+m.size*.4;m.hop=.9+Math.random()*.5;m.hopV=T.sp*.8}}else sp=m.hopV||0;
   if(dist<m.w+.6&&Math.abs(P.y-m.y)<1.6&&m.cd<=0){m.cd=1;hurtP(dm,dx,dz)}}
  else if(m.t=='stalker'){m.tpT-=dt;if(m.tpT<=0){m.tpT=3+Math.random()*3;if(dist>5)tpMob(m,3)}if(dist<2&&m.cd<=0){m.cd=1;hurtP(T.dmg,dx,dz)}}
  else if(dist<1.4&&Math.abs(P.y-m.y)<1.6&&m.cd<=0){m.cd=1;hurtP(T.dmg||3,dx,dz)}
 }else{m.fuse=Math.max(0,m.fuse-dt);
  if(m.tm<=0){m.tm=1.5+Math.random()*3;m.walk=Math.random()<.55?1:0;m.yaw=Math.random()*6.283}
  sp=m.flee>0?T.sp*2:m.walk?T.sp*.7:0;
  if(K=='v'&&m.flee<=0){let zb=null,zd=9;for(const o of mobs)if(o.t=='zombie'){const d=Math.hypot(o.x-m.x,o.z-m.z);if(d<zd){zd=d;zb=o}}if(zb){m.yaw=Math.atan2(m.x-zb.x,m.z-zb.z);m.flee=1;}}
  if(T.slime&&m.onGround){sp=0;if(m.hop<=0){m.hop=1.2+Math.random()*1.5;m.vy=5.5;m.hopV=T.sp*.5;m.yaw=Math.random()*6.28}}else if(T.slime)sp=m.hopV||0;
  if(T.tp&&Math.random()<dt*.05)tpMob(m,8)}
 // olhar para o jogador (cabeça)
 const want=(dist<7&&!aggro&&m.flee<=0)?Math.max(-.9,Math.min(.9,((Math.atan2(dx,dz)-m.yaw+9.4248)%6.2832)-3.1416)):(aggro?0:0);
 m.hy+=(want-m.hy)*Math.min(1,dt*6);
 if(T.swim&&blockAt(m.x+Math.sin(m.yaw)*.9,m.y+.2,m.z+Math.cos(m.yaw)*.9)!=10)m.yaw+=2.2+Math.random();
 const fx=Math.sin(m.yaw)*sp+m.kx,fz=Math.cos(m.yaw)*sp+m.kz;{const sb=BL[blockAt(m.x,m.y-.1,m.z)],f=sb&&sb.slip?Math.pow(.5,dt):Math.pow(.02,dt);m.kx*=f;m.kz*=f}
 const inW=blockAt(m.x,m.y+.3,m.z)==10;
 if(T.swim)m.vy=inW?Math.sin(m.st*.7+m.x)*.5:Math.max(m.vy-26*dt,-40);else if(T.fly){m.fy=m.fy||0;m.vy+=(m.fy-m.vy)*Math.min(1,dt*3)}else if(inW)m.vy=Math.min(1.8,m.vy+30*dt);else{m.vy=Math.max(-40,m.vy-26*dt);if(T.flap&&m.vy<-2){m.vy=-2;m.flapT=.2}}
 if(T.fly){if(aggro)m.fy=Math.max(-3,Math.min(3,(P.y+2.5-m.y)*1.5));else if(Math.random()<dt*.8)m.fy=(Math.random()-.5)*4}
 moveEnt(m,fx*dt,m.vy*dt,fz*dt);
 if((m.hitX||m.hitZ)&&(m.onGround||m.t=='spider')&&sp)m.vy=m.t=='spider'?5:8;
 m.flapT=Math.max(0,m.flapT-dt);if(T.flapAlways)m.flapT=.2;
 const spd=Math.hypot(fx,fz);m.st+=spd*dt*2.5;m.sw+=(Math.min(1,spd/2)-m.sw)*Math.min(1,dt*8);
 if(T.slime)m.squish+=((m.onGround?.35:-.3)-m.squish)*Math.min(1,dt*10);
 if(T.burn&&dayF>.6&&!inW){const c=chunkAt(m.x,m.z),yy=c.hm[(Math.floor(m.x)&15)+(Math.floor(m.z)&15)*16];if(m.y>=yy){m.hp-=dt*2;if(Math.random()<.2)burst(m.x,m.y+1,m.z,TN.white,1,[1,.5,0])}}
 if(m.t=='stalker'&&inW){m.hp-=dt*4;tpMob(m,8)}
 if(m.y<-10||dist>80){m.dead=true;m.noDrop=true;return}
 if(m.hp<=0){m.dying=.6;m.fuse=0}}
function drawBox(ox,oy,oz,yaw,pt,ang,tn,lt,roll,hy,uv,thU,grow){
 grow=grow||1;const sx=pt.s[0]*grow,sy=pt.s[1]*grow,sz=pt.s[2]*grow,px=pt.o[0],py=pt.o[1],pz=pt.o[2],pv=pt.pv!==undefined?pt.pv:sy/2;
 const cy=Math.cos(yaw),sy_=Math.sin(yaw),ca=Math.cos(ang),sa=Math.sin(ang),ch=Math.cos(hy||0),sh_=Math.sin(hy||0),cr=Math.cos(roll||0),sr=Math.sin(roll||0);
 let R=null;if(uv){const[u,v,w,h,d]=uv;R=[[u+d+w,v+d,d,h],[u,v+d,d,h],[u+d,v,w,d],[u+d+w,v,w,d],[u+d,v+d,w,h],[u+2*d+w,v+d,w,h]]}
 for(let f=0;f<6;f++){
  const own=pt.all!=null||(f==4&&pt.f!=null),tl=pt.all!=null?pt.all:(f==4&&pt.f!=null?pt.f:TN.white),cl=pt.c||W1,s=SHD[f];
  for(let k=0;k<4;k++){const cc=FC[f][k];let lx=(cc[0]-.5)*sx,ly=(cc[1]-.5)*sy,lz=(cc[2]-.5)*sz;
   if(ang){const yy=ly-pv;ly=yy*ca-lz*sa+pv;lz=yy*sa+lz*ca}
   if(pt.hd&&hy){const a=lx*ch+lz*sh_;lz=-lx*sh_+lz*ch;lx=a}
   let x1=px+lx,y1=py+ly;const z1=pz+lz;
   if(roll){const a=x1*cr-y1*sr;y1=x1*sr+y1*cr;x1=a}
   let u_,v_;if(R){const r=R[f];u_=(r[0]+UVC[k][0]*r[2])/64;v_=(r[1]+UVC[k][1]*r[3])/thU}else{u_=tu(tl,UVC[k][0]);v_=tv(tl,UVC[k][1])}
   const c0=uv?1:cl[0],c1=uv?1:cl[1],c2=uv?1:cl[2];
   DV.push(ox+x1*cy+z1*sy_,oy+y1,oz-x1*sy_+z1*cy,u_,v_,c0*s*tn[0],c1*s*tn[1],c2*s*tn[2],lt[0],lt[1])}
  DI.push(DN,DN+1,DN+2,DN,DN+2,DN+3);DN+=4}}
const LT=[1,.3];
function mobTint(m){return m.hurt>0?[1.5,.5,.5]:(m.fuse>0&&Math.floor(m.fuse*8)%2?[3,3,3]:(m.ang>0&&MT[m.t].kind=='n'?[1.2,.8,.8]:W1))}
function mobAng(m,pt){let a=(pt.ang||0)+(pt.sw?Math.sin(m.st)*pt.sw*m.sw*pt.ph:0);
 if(pt.wing)a=0;if(pt.tail)a=Math.sin(m.st*.5)*.2;return a}
function drawMobs(){
 const skinned={};
 for(const m of mobs){const T=MT[m.t],tn=mobTint(m),en=T.ent&&ENT[T.ent];const lq=lightAt(m.x,m.y+.5,m.z);LT[0]=lq[0];LT[1]=lq[1];
  if(T.slime){for(const pt of slimeParts(m))drawBox(m.x,m.y,m.z,m.yaw,pt,0,tn,LT,m.roll,0);continue}
  if(en){(skinned[T.ent]=skinned[T.ent]||[]).push(m);continue}
  for(const pt of (m.parts2||T.parts)){let ang=mobAng(m,pt);if(T.flap&&pt.wing)ang=0;
   if(pt.wing&&m.flapT>0){drawBox(m.x,m.y,m.z,m.yaw,{...pt,o:[pt.o[0]+pt.wing*.08,pt.o[1]+.05,pt.o[2]]},0,tn,LT,m.roll+pt.wing*.5*Math.sin(performance.now()*.03),0)}
   else drawBox(m.x,m.y,m.z,m.yaw,pt,ang,tn,LT,m.roll,m.hy)}}
 dflush();
 for(const n in skinned){const en=ENT[n];bindUnit(2,en.tex);
  for(const m of skinned[n]){const T=MT[m.t],tn=mobTint(m);const lq=lightAt(m.x,m.y+.5,m.z);LT[0]=lq[0];LT[1]=lq[1];for(const pt of T.parts){const uv=en.legacy&&pt.uvL?pt.uvL:pt.uv;drawBox(m.x,m.y,m.z,m.yaw,pt,mobAng(m,pt),tn,LT,m.roll,m.hy,uv,en.th)}}
  dflush();bindUnit(0,tex)}}
const id2t=id=>id<IB?(BL[id].t[0]==TN.gt?TN.gs:BL[id].t[2]):IT[id].tile;
function drawPlayerModel(){
 const yaw=P.yaw+Math.PI,w=P.walkAmp,st=P.walkT,tn=W1,lt=lightAt(P.x,P.y+1,P.z),th=SKH,leg=SKH<=32;
 const ar=Math.sin(st)*.9*w,mining=mouse.l&&(locked||NOLOCK);
 const rA=mining?-1.1+Math.sin(swing)*.7:-ar,lA=ar;
 const x=P.x,y=P.y,z=P.z,pit=-P.pitch;
 const body=[
  [{s:[.5,.5,.5],o:[0,1.75,0],pv:-.25,hd:1},pit,[0,0,8,8,8],0],
  [{s:[.5,.75,.25],o:[0,1.125,0]},0,[16,16,8,12,4],0],
  [{s:[.25,.75,.25],o:[-.375,1.125,0]},rA,[40,16,4,12,4],0],
  [{s:[.25,.75,.25],o:[.375,1.125,0]},lA,leg?[40,16,4,12,4]:[32,48,4,12,4],0],
  [{s:[.25,.75,.25],o:[-.125,.375,0]},ar,[0,16,4,12,4],0],
  [{s:[.25,.75,.25],o:[.125,.375,0]},-ar,leg?[0,16,4,12,4]:[16,48,4,12,4],0]];
 bindUnit(1,skinTex);
 for(const[pt,a,uv]of body)drawBox(x,y,z,yaw,pt,a,tn,lt,0,0,uv,th);
 const ov=[[0,[32,0,8,8,8],1.12],...(leg?[]:[[1,[16,32,8,12,4],1.06],[2,[40,32,4,12,4],1.06],[3,[48,48,4,12,4],1.06],[4,[0,32,4,12,4],1.06],[5,[0,48,4,12,4],1.06]])];
 for(const[i,uv,g]of ov.filter(o=>[OPT.hat,OPT.jacket,OPT.rsl,OPT.lsl,OPT.rpt,OPT.lpt][o[0]])){const[pt,a]=body[i];drawBox(x,y,z,yaw,pt,a,tn,lt,0,0,uv,th,g)}
 dflush();bindUnit(0,tex);
 // armadura sobre o modelo
 const A=(i)=>armor[i]?ARM[armor[i]].ac:null,g=1.14;
 let c=A(0);if(c)drawBox(x,y,z,yaw,{s:[.5*g,.5*g,.5*g],o:[0,1.75,0],pv:-.25,hd:1,c},pit,[1,1,1],lt,0,0);
 c=A(1);if(c){drawBox(x,y,z,yaw,{s:[.5*g,.75*g,.25*g],o:[0,1.125,0],c},0,W1,lt,0,0);
  drawBox(x,y,z,yaw,{s:[.3,.45,.3],o:[-.375,1.275,0],c},rA,W1,lt,0,0);drawBox(x,y,z,yaw,{s:[.3,.45,.3],o:[.375,1.275,0],c},lA,W1,lt,0,0)}
 c=A(2);if(c){drawBox(x,y,z,yaw,{s:[.5*g,.2,.25*g],o:[0,.8,0],c},0,W1,lt,0,0);drawBox(x,y,z,yaw,{s:[.3,.5,.3],o:[-.125,.5,0],c},ar,W1,lt,0,0);drawBox(x,y,z,yaw,{s:[.3,.5,.3],o:[.125,.5,0],c},-ar,W1,lt,0,0)}
 if(armor[3]){c=A(3);drawBox(x,y,z,yaw,{s:[.31,.3,.31],o:[-.125,.15,0],pv:.6,c},ar,W1,lt,0,0);drawBox(x,y,z,yaw,{s:[.31,.3,.31],o:[.125,.15,0],pv:.6,c},-ar,W1,lt,0,0)}
 dflush()}
function drawEntities(){
 drawMobs();
 for(const it of items){drawBox(it.x,it.y+.15+Math.sin(it.age*3)*.05,it.z,it.age*1.5,{s:[.3,.3,.3],o:[0,0,0],all:id2t(it.id),c:it.id<IB&&BL[it.id].tint?(BL[it.id].tc||[.45,.75,.3]):W1},0,W1,lightAt(it.x,it.y+.2,it.z))}
 for(const t of tnts){const f=Math.floor(t.t*5)%2?[3,3,3]:W1,sc=1+(t.t<.5?.1:0);drawBox(t.x,t.y,t.z,0,{s:[sc,sc,sc],o:[0,0,0],all:TN.tnts},0,f,[1,.5])}
 for(const p of parts)drawBox(p.x,p.y,p.z,0,{s:[.12,.12,.12],o:[0,0,0],all:p.tl,c:p.col},0,W1,[1,.5]);
 for(const a of arrows)drawBox(a.x,a.y,a.z,Math.atan2(a.vx,a.vz),{s:a.fire?[.2,.2,.2]:[.08,.08,.6],o:[0,0,0],c:a.fire?[1,.5,.1]:[.6,.45,.25]},0,W1,[1,.5]);
 drawFrames();drawSpawners();drawFallers();dflush();drawRemotePlayers();
 if(view>0&&gm!=2&&!dead)drawPlayerModel()}
let spawnT=1,initMobs=false;
function updEntities(dt){
 for(const m of mobs)updMob(m,dt);for(let i=mobs.length-1;i>=0;i--)if(mobs[i].dead)mobs.splice(i,1);
 for(let i=items.length-1;i>=0;i--){const it=items[i];it.age+=dt;it.vy-=22*dt;if(chunkAt(it.x,it.z)){moveEnt(it,it.vx*dt,it.vy*dt,it.vz*dt);if(it.onGround){it.vx*=.8;it.vz*=.8}}
  if(!dead&&it.age>.6&&Math.hypot(it.x-P.x,it.y-P.y-.8,it.z-P.z)<1.6&&gm!=2){const left=addInv(it.id,it.n);if(left<it.n){it.n=left;if(!left)items.splice(i,1)}continue}
  if(it.age>300)items.splice(i,1)}
 for(let i=parts.length-1;i>=0;i--){const p=parts[i];p.vy-=14*dt;p.x+=p.vx*dt;p.y+=p.vy*dt;p.z+=p.vz*dt;p.life-=dt;if(p.life<=0)parts.splice(i,1)}
 for(let i=tnts.length-1;i>=0;i--){const t=tnts[i];t.t-=dt;t.vy-=20*dt;if(chunkAt(t.x,t.z)){const q={x:t.x,y:t.y-.5,z:t.z,w:.9,h:.9,vy:t.vy};moveEnt(q,0,t.vy*dt,0);t.y=q.y+.5;t.vy=q.vy}
  if(t.t<=0){explode(t.x,t.y,t.z,4,18);tnts.splice(i,1)}}
 for(let i=arrows.length-1;i>=0;i--){const a=arrows[i];a.vy-=9*dt;a.x+=a.vx*dt;a.y+=a.vy*dt;a.z+=a.vz*dt;a.life-=dt;
  const b=blockAt(a.x,a.y,a.z);let rm=a.life<=0||(b&&BL[b].s);
  if(!rm&&!dead&&gm==0&&Math.abs(a.x-P.x)<.4&&Math.abs(a.z-P.z)<.4&&a.y>P.y&&a.y<P.y+1.8){hurtP(3,a.vx,a.vz);rm=true}
  if(rm)arrows.splice(i,1)}
 spawnTick(dt);
}

/* ================= SISTEMAS EXTRAS ================= */
const DN_=['Overworld','Nether','End'];
const N6=[[1,0,0],[-1,0,0],[0,1,0],[0,-1,0],[0,0,1],[0,0,-1]],H4=[[1,0],[-1,0],[0,1],[0,-1]];
const kk=(x,y,z)=>x+','+y+','+z;
const getMeta=(x,y,z)=>{if(y<0||y>=H)return 0;const c=chunks.get((x>>4)+','+(z>>4));return c?c.m[(x&15)+16*((z&15)+16*y)]:0};
let pend=null,diff=2,xp=0,weather=0,wT=200,lightning=0,lt_=10,flT=0,flWT=0,flLT=0,rsT=0,tkT=0,animT=0,SENS=.0022,FOVB=70;
const RULES={keepInventory:0,doDaylightCycle:1,mobGriefing:1,doMobSpawning:1,doWeatherCycle:1,fallDamage:1};
let RSS=DIMS[0].rss,FLQ=DIMS[0].flq,TKS=DIMS[0].tks;
const RSTIME=new Map(),rsLast=new Map();
function rsReg(x,y,z,id){const k=kk(x,y,z),b=BL[id];if(b&&b.rs)RSS.add(k);else RSS.delete(k);if(b&&b.tick)TKS.add(k);else TKS.delete(k)}
function fluidNote(x,y,z){for(const[dx,dy,dz]of[[0,0,0],...N6]){const b=getBlock(x+dx,y+dy,z+dz);if(b==10||b==26)FLQ.add(kk(x+dx,y+dy,z+dz))}}
function fluidInto(x,y,z,id,meta){if(dim==1&&id==10){burst(x+.5,y+.5,z+.5,TN.white,8,[.85,.85,.85]);return}const opp=id==10?26:10;
 for(const[dx,dy,dz]of N6){const b=getBlock(x+dx,y+dy,z+dz);if(b==opp){if(id==10){const mm=getMeta(x+dx,y+dy,z+dz);setBlock(x+dx,y+dy,z+dz,mm==0?24:4)}else{setBlock(x,y,z,4);return}}}
 setBlock(x,y,z,id,meta)}
function fluidTick(dt){
 flT+=dt;if(flT<.05)return;
 const ticks=Math.min(4,Math.floor(flT/.05));flT-=ticks*.05;
 flWT+=ticks;flLT+=ticks;
 const waterDue=flWT>=5,lavaDelay=dim==1?10:30,lavaDue=flLT>=lavaDelay;
 if(waterDue)flWT%=5;if(lavaDue)flLT%=lavaDelay;
 if((!waterDue&&!lavaDue)||!FLQ.size)return;
 const list=[...FLQ].slice(0,500);for(const k of list)FLQ.delete(k);
 for(const k of list){
  const[x,y,z]=k.split(',').map(Number);if(!chunkAt(x,z))continue;
  const id=getBlock(x,y,z);if(id!=10&&id!=26)continue;
  const lava=id==26;if(lava?!lavaDue:!waterDue){FLQ.add(k);continue}
  const m=getMeta(x,y,z),maxL=lava?(dim==1?6:3):7;
  if(m!=0){let ok=false;if(getBlock(x,y+1,z)==id)ok=true;else if(m!=8)for(const[dx,dz]of H4){if(getBlock(x+dx,y,z+dz)==id){const nm=getMeta(x+dx,y,z+dz);if(nm==8||nm<m){ok=true;break}}}
   if(!ok){setBlock(x,y,z,0);continue}}
  const lvl=m==8?0:m,below=getBlock(x,y-1,z);
  if(!below||BL[below].cross){fluidInto(x,y-1,z,id,8);continue}
  if(below==id)continue;
  if(lvl<maxL)for(const[dx,dz]of H4){const n=getBlock(x+dx,y,z+dz);if(!n||BL[n].cross)fluidInto(x+dx,y,z+dz,id,lvl+1)}
 }
}
function settle(x,y,z){const id=getBlock(x,y,z);if(!id||!BL[id].fall)return;let yy=y;while(yy>0&&!getBlock(x,yy-1,z))yy--;if(yy!=y){setBlock(x,y,z,0);setBlock(x,yy,z,id)}}
function settleUp(x,y,z){for(let k=1;k<=8;k++){const b=getBlock(x,y+k,z);if(b&&BL[b].fall)settle(x,y+k,z);else break}}
/* ---------- redstone ---------- */
function powerAt(x,y,z){for(const[dx,dy,dz]of N6){const b=getBlock(x+dx,y+dy,z+dz);if(!b)continue;const R=BL[b].rs;if(!R)continue;const mt=getMeta(x+dx,y+dy,z+dz);
 if(R=='wire'&&(mt&15)>0)return true;if((R=='lever'||R=='button'||R=='plate')&&(mt&8))return true;if(R=='block')return true;if(R=='daylight'&&dayF>.5)return true;if(R=='torch_on'&&dy!=1)return true}return false}
function entOn(x,y,z){const h=(e,w)=>Math.abs(e.x-x-.5)<.5+w&&Math.abs(e.z-z-.5)<.5+w&&e.y>=y-.2&&e.y<y+.6;
 if(gm!=2&&h(P,.2))return true;for(const m of mobs)if(h(m,m.w/2))return true;for(const it of items)if(h(it,.1))return true;return false}
const IMM=id=>BL[id].hard>=1e8||id==24||BL[id].cont||id==B.piston||id==B.pistonhead;
function pistonExtend(x,y,z,n){const d=N6[n];let cx=x+d[0],cy=y+d[1],cz=z+d[2];const chain=[];
 for(;;){const b=getBlock(cx,cy,cz);if(!b||BL[b].liq||BL[b].cross)break;if(IMM(b)||chain.length>=12)return false;chain.push([cx,cy,cz,b,getMeta(cx,cy,cz)]);cx+=d[0];cy+=d[1];cz+=d[2]}
 for(let i=chain.length-1;i>=0;i--){const c=chain[i];setBlock(c[0]+d[0],c[1]+d[1],c[2]+d[2],c[3],c[4])}
 setBlock(x+d[0],y+d[1],z+d[2],B.pistonhead,n);return true}
function rsTick(){
 const now=performance.now(),wires=[];
 for(const k of RSS){const[x,y,z]=k.split(',').map(Number),b=getBlock(x,y,z),R=b&&BL[b].rs;if(!R){RSS.delete(k);continue}if(R=='wire')wires.push([x,y,z])}
 const pw=new Map(),q=[];
 for(const[x,y,z]of wires){let p=0;for(const[dx,dy,dz]of N6){const b=getBlock(x+dx,y+dy,z+dz);if(!b)continue;const R=BL[b].rs;if(!R||R=='wire')continue;const mt=getMeta(x+dx,y+dy,z+dz);
  if(((R=='lever'||R=='button'||R=='plate')&&(mt&8))||R=='block'||R=='torch_on'||(R=='daylight'&&dayF>.5))p=15}
  if(p){pw.set(kk(x,y,z),15);q.push([x,y,z,15])}}
 const NW=[[1,0,0],[-1,0,0],[0,0,1],[0,0,-1],[1,1,0],[-1,1,0],[0,1,1],[0,1,-1],[1,-1,0],[-1,-1,0],[0,-1,1],[0,-1,-1]];
 for(let qi=0;qi<q.length;qi++){const[x,y,z,p]=q[qi];if(p<=1)continue;for(const[dx,dy,dz]of NW){const nx=x+dx,ny=y+dy,nz=z+dz,nb=getBlock(nx,ny,nz);
  if(nb&&BL[nb].rs=='wire'){const kn=kk(nx,ny,nz);if((pw.get(kn)||0)<p-1){pw.set(kn,p-1);q.push([nx,ny,nz,p-1])}}}}
 for(const[x,y,z]of wires){const m=pw.get(kk(x,y,z))||0;if(getMeta(x,y,z)!==m)setBlock(x,y,z,B.rs_wire,m)}
 for(const k of[...RSS]){const[x,y,z]=k.split(',').map(Number),id=getBlock(x,y,z),R=id&&BL[id].rs,mt=getMeta(x,y,z);if(!R)continue;
  if(R=='lamp'){const want=powerAt(x,y,z)?B.lamp_on:B.lamp;if(id!=want)setBlock(x,y,z,want)}
  else if(R=='torch_on'||R=='torch_off'){const want=powerAt(x,y-1,z)?B.rtorch_off:B.rtorch;if(id!=want)setBlock(x,y,z,want)}
  else if(R=='button'){if((mt&8)&&now>(RSTIME.get(k)||0))setBlock(x,y,z,id,mt&~8)}
  else if(R=='plate'){const on=entOn(x,y,z);if(on!=!!(mt&8))setBlock(x,y,z,id,on?mt|8:mt&~8)}
  else if(R=='piston'){const p=powerAt(x,y,z),n=mt&7,ext=mt&8;
   if(p&&!ext){if(pistonExtend(x,y,z,n))setBlock(x,y,z,B.piston,n|8)}
   else if(!p&&ext){const d=N6[n];if(getBlock(x+d[0],y+d[1],z+d[2])==B.pistonhead)setBlock(x+d[0],y+d[1],z+d[2],0);setBlock(x,y,z,B.piston,n)}}
  else if(R=='dropper')dropperTick(x,y,z,mt,k);
  else if(R=='use'){const b=BL[id];if(b.door&&(mt&8))continue;const p=b.door?(powerAt(x,y,z)||powerAt(x,y+1,z)):powerAt(x,y,z),last=rsLast.get(k)||false;
   if(p!=last){rsLast.set(k,p);if(id==23){if(p)ignite(x,y,z)}else if(b.door){const lm=(mt&~4)|(p?4:0);setBlock(x,y,z,id,lm);setBlock(x,y+1,z,id,lm|8)}else if(b.trap||b.gate)setBlock(x,y,z,id,(mt&~4)|(p?4:0))}}}}
function toggleDoor(x,y,z){const mt=getMeta(x,y,z),id=getBlock(x,y,z);if(BL[id].iron)return;const ly=(mt&8)?y-1:y,mm=getMeta(x,ly,z)^4;edit(x,ly,z,getBlock(x,ly,z),mm);edit(x,ly+1,z,getBlock(x,ly+1,z),mm|8)}
/* ---------- contêineres e fornalha ---------- */
const SMELT={[I.beef]:[I.cooked_beef,1],[I.porkchop]:[I.cooked_porkchop,1],[I.chicken]:[I.cooked_chicken,1],[I.mutton]:[I.cooked_mutton,1],[I.cod]:[I.cooked_cod,1],[I.salmon]:[I.cooked_salmon,1],[I.potato]:[I.baked_potato,1],
 5:[19,1],4:[3,1],[I.clay_ball]:[I.brick,1],7:[I.charcoal,1],[B.birch_log]:[I.charcoal,1],[B.clay]:[B.terracotta,1],[B.netherrack]:[I.brick,1]};
const FUEL={[I.coal]:80,[I.charcoal]:80,9:15,7:15,[I.stick]:5,[I.blaze_rod]:120,[I.lava_bucket]:1000,[B.coal_block]:800};
for(const w in WOODS){FUEL[B[w+'_planks']]=15;FUEL[B[w+'_log']]=15}
function getCont(x,y,z,t){const k=kk(x,y,z);let c=conts.get(k);if(!c){c=t=='furnace'?{t,s:[null,null,null],burn:0,bm:1,prog:0,x,y,z}:{t,s:Array(({hopper:5,dropper:9,dchest:54})[t]||27).fill(null),x,y,z};conts.set(k,c)}return c}
function openCont(c){UI.cont=c;invOpen=true;UI.held=null;document.exitPointerLock()}
function furnaceTick(dt){for(const c of conts.values()){if(c.t!='furnace')continue;const inp=c.s[0],r=inp&&SMELT[inp.id],out=c.s[2],can=r&&(!out||(out.id==r[0]&&out.n+r[1]<=64));
 if(c.burn<=0&&can&&c.s[1]&&FUEL[c.s[1].id]){c.bm=c.burn=FUEL[c.s[1].id];c.s[1].n--;if(!c.s[1].n)c.s[1]=null}
 if(c.burn>0){c.burn-=dt;if(can){c.prog+=dt;if(c.prog>=10){c.prog=0;inp.n--;if(!inp.n)c.s[0]=null;if(out)out.n+=r[1];else c.s[2]={id:r[0],n:r[1]};xp+=1}}else c.prog=Math.max(0,c.prog-dt*2)}else c.prog=0;
 const lit=c.burn>0;if(c.lit!==lit){c.lit=lit;const b=getBlock(c.x,c.y,c.z);if(b==B.furnace||b==B.furnace_on)setBlock(c.x,c.y,c.z,lit?B.furnace_on:B.furnace)}}}
/* ---------- dimensões ---------- */
function genDim(d,bio,cx,cz){
 let top=0;const I3=(x,y,z)=>x+16*(z+16*y);
 if(dim==1){bio.fill(7);
  for(let z=0;z<16;z++)for(let x=0;x<16;x++){const wx=cx*16+x,wz=cz*16+z;
   for(let y=0;y<80;y++){let id=0;
    if(y==0||y==79)id=11;
    else if(y<=2||y>=77)id=hs(wx,y,wz)<(y<=2?(3-y)*.3:(y-76)*.3)?11:B.netherrack;
    else{const base=n3(wx/30,y/18,wz/30,81)*.65+n3(wx/11,y/9,wz/11,83)*.35,edge=Math.min(y,79-y)/14,dens=base+(1-Math.min(1,edge))*.32;if(dens>.55)id=B.netherrack}
    if(!id&&y<=18)id=26;
    d[I3(x,y,z)]=id;if(id&&y>top)top=y}}
  for(let z=0;z<16;z++)for(let x=0;x<16;x++){const wx=cx*16+x,wz=cz*16+z;
   for(let y=3;y<77;y++){const i=I3(x,y,z);if(d[i]!=B.netherrack)continue;const up=d[I3(x,y+1,z)];
    if(up==0)netherFloor(d,i,x,y,z,wx,wz,bio);
    else if(up==26&&y<=20)d[i]=B.magma;
    else if(y<22&&hs(wx,y,wz^79)<.004)d[i]=B.ancient_debris;else if(hs(wx,y,wz^77)<.01)d[i]=B.quartz_ore}}
  for(let z=0;z<16;z++)for(let x=0;x<16;x++){const wx=cx*16+x,wz=cz*16+z;
   for(let y=8;y<76;y++){if(d[I3(x,y,z)]==0&&d[I3(x,y+1,z)]==B.netherrack&&hs(wx,y,wz^33)<.006){
    for(let dx=-1;dx<=1;dx++)for(let dy=-1;dy<=0;dy++)for(let dz=-1;dz<=1;dz++){const a=x+dx,b=y+dy,c=z+dz;if(a>=0&&a<16&&c>=0&&c<16&&d[I3(a,b,c)]==0)d[I3(a,b,c)]=25}}}}
  return 79}
 bio.fill(8);
 for(let z=0;z<16;z++)for(let x=0;x<16;x++){const wx=cx*16+x,wz=cz*16+z,dist=Math.hypot(wx,wz);let topY=-1,bot=0;
  if(dist<60){topY=64+Math.round(n2(wx/12,wz/12,95)*2);bot=64-Math.round((60-dist)*.32)-Math.round(n2(wx/9,wz/9,96)*4)}
  else if(dist>150&&dist<400){const q=n2(wx/38,wz/38,97);if(q>.72){topY=52+Math.round(n2(wx/8,wz/8,98)*3);bot=topY-Math.round((q-.72)*48)-2}}
  bio[x+z*16]=dist<60?8:(n2(wx/60,wz/60,99)>.6?43:n2(wx/60,wz/60,98)>.5?45:n2(wx/50,wz/50,97)>.4?44:46);
  if(topY>=0){for(let y=Math.max(1,bot);y<=Math.min(topY,78);y++){d[I3(x,y,z)]=B.end_stone;if(y>top)top=y}
   if(dist>=42&&hs(wx,wz,88)<.02&&topY<70){const n=2+(hs(wx,wz,89)*4|0);for(let k=1;k<=n;k++)d[I3(x,topY+k,z)]=B.chorus_plant;d[I3(x,topY+n+1,z)]=B.chorus_flower;top=Math.max(top,topY+n+1)}}
  for(let p=0;p<10;p++){const a=p/10*6.2832,px=Math.round(Math.cos(a)*32),pz=Math.round(Math.sin(a)*32),ht=70+((p*5)%9);
   if(Math.hypot(wx-px,wz-pz)<=2.6)for(let y=60;y<=ht;y++){d[I3(x,y,z)]=24;if(y>top)top=y}}}
 return top}
const endTop=(wx,wz)=>Math.hypot(wx,wz)<60?64+Math.round(n2(wx/12,wz/12,95)*2):64;
function goDim(n,x,z,viaPortal){
 for(const c of chunks.values()){freeMesh(c.mo);freeMesh(c.mt);c.mo=c.mt=null;c.dirty=true}
 dim=n;lightReset();chunks=DIMS[n].chunks;mods=DIMS[n].mods;conts=DIMS[n].conts;RSS=DIMS[n].rss;FLQ=DIMS[n].flq;TKS=DIMS[n].tks;
 mobs.length=0;items.length=0;arrows.length=0;tnts.length=0;parts.length=0;
 P.x=x;P.z=z;P.y=n==0?70:H-2;P.vx=P.vy=P.vz=0;P.mine=null;P.ride=null;P.fly=gm==2;spawned=false;initMobs=true;pend={dim:n,x,z,portal:viaPortal};msg('Dimensão: '+DN_[n])}
function buildPortal(x,y,z){for(let i=-1;i<=2;i++)for(let h=-1;h<=3;h++){const edge=i==-1||i==2||h==-1||h==3;setBlock(x+i,y+h,z,edge?24:B.portal,0)}
 for(let dz=-1;dz<=1;dz+=2)for(let i=-1;i<=2;i++){setBlock(x+i,y-1,z+dz,24);for(let h=0;h<3;h++)setBlock(x+i,y+h,z+dz,0)}}
function resolvePend(){const p=pend;if(!chunkAt(p.x,p.z))return;const X=Math.floor(p.x),Z=Math.floor(p.z);let y=-1;
 if(p.dim==0){y=groundY(p.x,p.z);if(y<0)y=SEA+2}
 else if(p.dim==1){for(let yy=76;yy>20;yy--)if(!getBlock(X,yy,Z)&&!getBlock(X,yy+1,Z)&&getBlock(X,yy-1,Z)&&BL[getBlock(X,yy-1,Z)].s){y=yy;break}
  if(y<0){y=40;for(let i=-2;i<=2;i++)for(let k=-2;k<=2;k++){setBlock(X+i,39,Z+k,B.netherrack);for(let h=0;h<4;h++)setBlock(X+i,40+h,Z+k,0)}}}
 else{y=endTop(X,Z)+1;for(let i=-2;i<=2;i++)for(let k=-2;k<=2;k++){setBlock(X+i,y-1,Z+k,24);setBlock(X+i,y,Z+k,0);setBlock(X+i,y+1,Z+k,0)}}
 let px=X+.5,pz=Z+.5;
 if(p.portal){let fp=null;for(let dx=-8;dx<=8&&!fp;dx++)for(let dz=-8;dz<=8&&!fp;dz++)for(let yy=2;yy<H-2;yy++)if(getBlock(X+dx,yy,Z+dz)==B.portal){fp=[X+dx,yy,Z+dz];break}
  if(fp){let yy=fp[1];while(getBlock(fp[0],yy-1,fp[2])==B.portal)yy--;px=fp[0]+.5;pz=fp[2]+1.6;y=yy}else{buildPortal(X,y,Z);pz=Z+1.6}}
 P.x=px;P.y=y+.01;P.z=pz;P.vy=0;P.peak=P.y;P.portalCd=5;spawned=true;pend=null}
function tryPortal(x,y,z){for(const ax of[0,1]){const dx=ax==0?1:0,dz=ax==0?0:1;
 let l=0;while(l<10&&getBlock(x-dx*(l+1),y,z-dz*(l+1))==0&&getBlock(x-dx*(l+1),y-1,z-dz*(l+1))==24)l++;
 let r=0;while(r<10&&getBlock(x+dx*(r+1),y,z+dz*(r+1))==0&&getBlock(x+dx*(r+1),y-1,z+dz*(r+1))==24)r++;
 const w=l+r+1;if(w<2||w>10)continue;const x0=x-dx*l,z0=z-dz*l;
 if(getBlock(x0-dx,y,z0-dz)!=24||getBlock(x0+dx*w,y,z0+dz*w)!=24)continue;
 let h=0;while(h<21){let ok=true;for(let i=0;i<w;i++)if(getBlock(x0+dx*i,y+h,z0+dz*i)!=0){ok=false;break}if(!ok)break;if(getBlock(x0-dx,y+h,z0-dz)!=24||getBlock(x0+dx*w,y+h,z0+dz*w)!=24)break;h++}
 if(h<3)continue;let top=true;for(let i=0;i<w;i++)if(getBlock(x0+dx*i,y+h,z0+dz*i)!=24){top=false;break}if(!top)continue;
 for(let hh=0;hh<h;hh++)for(let i=0;i<w;i++)setBlock(x0+dx*i,y+hh,z0+dz*i,B.portal,ax);portalReg(x0,y,z0,ax,w,h);return true}return false}
function voidFall(){if(dim==2){P.x=.5;P.z=.5;P.y=endTop(0,0)+3;P.vy=0;P.peak=P.y;hurtP(6)}else{P.y=60;P.vy=0;if(gm==0)hurtP(10)}}
const ladderAt=e=>{for(let y=Math.floor(e.y);y<=Math.floor(e.y+1);y++){const b=getBlock(Math.floor(e.x),y,Math.floor(e.z));if(b&&BL[b].climb)return true}return false};
/* ---------- efeitos, xp, clima, animação ---------- */
function effectsTick(dt){const f=P.fx;for(const k in f){f[k].t-=dt;if(f[k].t<=0){delete f[k];continue}
 if(k=='regen'&&gm==0){f[k].c=(f[k].c||0)+dt;if(f[k].c>1.5){f[k].c=0;P.hp=Math.min(20,P.hp+1)}}
 if(k=='poison'&&gm==0&&P.hp>1){f[k].c=(f[k].c||0)+dt;if(f[k].c>1.2){f[k].c=0;P.hp-=1;flash=.2}}
 if(k=='hunger'&&gm==0)P.food=Math.max(0,P.food-dt*.3);
 if(k=='lev')P.vy=Math.max(P.vy,2.5)}}
const addXp=n=>{xp+=n};
function growTree(x,y,z){const th=4+(Math.random()*2|0);for(let k=1;k<=th;k++){const b=getBlock(x,y+k,z);if(b&&!BL[b].cross)return}
 for(let k=0;k<=th;k++)setBlock(x,y+k,z,7);
 for(let dy=th-2;dy<=th+1;dy++){const rad=dy>=th?1:2;for(let dz=-rad;dz<=rad;dz++)for(let dx=-rad;dx<=rad;dx++){if(Math.abs(dx)==rad&&Math.abs(dz)==rad&&Math.random()<.5)continue;if(dx==0&&dz==0&&dy<=th)continue;if(!getBlock(x+dx,y+dy,z+dz))setBlock(x+dx,y+dy,z+dz,8)}}}
function randTick(){let n=0;for(const k of TKS){if(++n>400)break;const[x,y,z]=k.split(',').map(Number),id=getBlock(x,y,z),b=BL[id];if(!b||!b.tick){TKS.delete(k);continue}
 const mt=getMeta(x,y,z);
 if(id==B.wheat){if(mt<7&&Math.random()<.25)setBlock(x,y,z,id,mt+1)}
 else if(b.sapling){if(Math.random()<.06)growSapling(x,y,z,b.sapling)}
 else if(b.powder){for(const[dx,dy,dz]of N6)if(getBlock(x+dx,y+dy,z+dz)==10){setBlock(x,y,z,b.powder);break}}
 else if(b.fire){fireTick(x,y,z,mt)}
 else if(b.spawner){spawnerTick(x,y,z,mt)}
 else if(id==B.farmland){let wet=weather>0;for(let dx=-4;dx<=4&&!wet;dx++)for(let dz=-4;dz<=4;dz++)if(getBlock(x+dx,y,z+dz)==10||getBlock(x+dx,y+1,z+dz)==10){wet=true;break}
  const crop=getBlock(x,y+1,z)==B.wheat;if(wet!=!!(mt&1))setBlock(x,y,z,id,wet?1:0);if(!wet&&!crop&&Math.random()<.1)setBlock(x,y,z,2)}}}
const PK=new Set(),ANIM={};
function animProc(nm,t){const i=TN[nm],ox=(i%TPR)*16,oy=(i/TPR|0)*16,im=ac.createImageData(16,16);
 for(let y=0;y<16;y++)for(let x=0;x<16;x++){const v=Math.sin(x*.7+t*2+Math.sin(y*.5+t))*.5+Math.sin(y*.8-t*1.5+Math.cos(x*.4))*.5,o=(y*16+x)*4,d=im.data;
  if(nm=='water'){const w2=v*.5+.5;d[o]=38+w2*14;d[o+1]=96+w2*22;d[o+2]=205+w2*18;d[o+3]=172}
  else if(nm=='lava'){const w=v*.5+.5;d[o]=215+w*40;d[o+1]=70+w*110;d[o+2]=15+w*30;d[o+3]=255}
  else{const w=v*.5+.5;d[o]=90+w*70;d[o+1]=20+w*30;d[o+2]=170+w*60;d[o+3]=200}}
 ac.putImageData(im,ox,oy)}
function animTick(dt){animT+=dt;if(animT<.25)return;animT=0;const t=performance.now()/1000;
 for(const nm of['water','lava','portal']){const a=ANIM[nm];if(a)paintTile(nm,a.bm,null,Math.floor(t*(nm=='water'?6:3))%a.n);else if(!PK.has(nm))animProc(nm,t*(nm=='lava'?.5:1))}
 gl.activeTexture(gl.TEXTURE0);gl.bindTexture(gl.TEXTURE_2D,tex);for(const nm of['water','lava','portal']){const i=TN[nm],ox=(i%TPR)*16,oy=(i/TPR|0)*16;gl.texSubImage2D(gl.TEXTURE_2D,0,ox,oy,gl.RGBA,gl.UNSIGNED_BYTE,ac.getImageData(ox,oy,16,16))}}
function worldTick(dt){
 effectsTick(dt);fluidTick(dt);furnaceTick(dt);animTick(dt);hopperTick(dt);hazardTick(dt);p4Tick(dt);
 rsT+=dt;if(rsT>.1){rsT=0;if(RSS.size)rsTick()}
 tkT+=dt;if(tkT>1){tkT=0;randTick()}
if(dim==0&&RULES.doWeatherCycle){wT-=dt;if(wT<=0){const r=Math.random();weather=r<.55?0:r<.85?1:2;wT=100+Math.random()*400}
  if(weather==2){lt_-=dt;if(lt_<=0){lt_=6+Math.random()*14;lightning=.7;strikeBolt()}}}else if(dim)weather=0;
 lightning=Math.max(0,lightning-dt*1.5);
 P.portalCd=Math.max(0,(P.portalCd||0)-dt);
 if(!dead&&gm!=2&&(blockAt(P.x,P.y+.5,P.z)==B.portal||blockAt(P.x,P.y+1.5,P.z)==B.portal)){P.portalT=(P.portalT||0)+dt;
  if(P.portalT>(gm==1?.3:2)&&P.portalCd<=0){P.portalT=0;P.portalCd=5;if(dim==0)goDim(1,P.x/8,P.z/8,true);else if(dim==1)goDim(0,P.x*8,P.z*8,true)}}else P.portalT=0}
function hudExtra(g,hg){
 if(gm==0){const lv=Math.floor(Math.sqrt(xp/4)),pr=(xp-4*lv*lv)/(4*(2*lv+1));g.fillStyle='rgba(0,0,0,.6)';g.fillRect(hg.x0,hg.y0-6,hg.w,4);g.fillStyle='#7f3';g.fillRect(hg.x0,hg.y0-6,hg.w*Math.max(0,Math.min(1,pr)),4);if(lv>0)txt(''+lv,W/2,hg.y0-9,14,'#7f3','center')}
 if(OPT.showfps)txt(Math.round(fps)+' fps',W-8,16,13,'#fff','right');
 let y=40;for(const k in P.fx){txt(`${k} ${Math.ceil(P.fx[k].t)}s`,W-8,y,13,'#fc8','right');y+=16}
 txt(['SOBREVIVÊNCIA','CRIATIVO','ESPECTADOR'][gm]+' · '+DN_[dim]+(view?' · 3ª pessoa':'')+(weather?(weather==2?' · tempestade':' · chuva'):''),8,HH-8,13,'#ccc')}
function drawWeather(g){if(!weather||dim)return;g.fillStyle=weather==2?'rgba(20,25,40,.16)':'rgba(40,50,70,.07)';g.fillRect(0,0,W,HH)}
/* ---------- uso de itens / quebra de blocos ---------- */
const fdir=()=>{const fx=-Math.sin(P.yaw),fz=-Math.cos(P.yaw);return Math.abs(fx)>Math.abs(fz)?(fx>0?0:1):(fz>0?2:3)};
const nIdx=(nx,ny,nz)=>nx==1?0:nx==-1?1:ny==1?2:ny==-1?3:nz==1?4:5;
function sleepBed(t){if(dim!=0){msg('Você não pode dormir aqui');return}SP=[t.x+.5,t.y+1.01,t.z+.5];if(dayF<.4||weather==2){tod=.3;weather=0;msg('Você dormiu. Bom dia!')}else msg('Ponto de renascimento definido (só dá pra dormir à noite)')}
function useItem(){
 if(gm==2)return;
 const s=inv[sel],t=P.target,it=s&&IT[s.id],ex=P.x,ey=P.y+1.62,ez=P.z,cp=Math.cos(P.pitch),d=[-Math.sin(P.yaw)*cp,Math.sin(P.pitch),-Math.cos(P.yaw)*cp];
 const consume=()=>{if(gm==0){s.n--;if(!s.n)inv[sel]=null}};
 const mh=rayMob(ex,ey,ez,d[0],d[1],d[2],3.5);
 if(mh&&(mh.m.t=='horse'||mh.m.t=='boat')&&(!t||mh.t<t.t)){P.ride=mh.m;msg('Montado! (Shift desmonta)');return}
 if(t&&!keys.ShiftLeft){const id=t.id,b=BL[id],mt=getMeta(t.x,t.y,t.z);
  if(b.cont){openContBlock(t);return}
  if(b.door){toggleDoor(t.x,t.y,t.z);return}
  if(b.trap||b.gate){if(!b.iron)edit(t.x,t.y,t.z,id,mt^4);return}
  if(b.rs=='lever'){edit(t.x,t.y,t.z,id,mt^8);return}
  if(b.rs=='button'){if(!(mt&8)){edit(t.x,t.y,t.z,id,mt|8);RSTIME.set(kk(t.x,t.y,t.z),performance.now()+1000)}return}
  if(b.bed){sleepBed(t);return}
  if(b.use&&blockUse(t,b,s,mt))return;
  if(id==22){openInv('table');return}}
 if(!s)return;
 if(it&&it.armor!==undefined){const old=equip(s.id);s.n--;if(!s.n)inv[sel]=null;if(old)addInv(old,1);return}
 if(it&&it.food&&(P.food<20||gm!=0)){if(gm==0){P.food=Math.min(20,P.food+it.food);if(it.heal)P.fx.regen={t:it.heal,a:1};s.n--;if(!s.n)inv[sel]=null}burst(P.x,P.y+1.4,P.z,it.tile,6);return}
 if(it&&it.key=='bucket'){const r=ray(ex,ey,ez,d[0],d[1],d[2],5,false,true);if(r&&(r.id==10||r.id==26)&&getMeta(r.x,r.y,r.z)==0){setBlock(r.x,r.y,r.z,0);if(gm==0){s.n--;if(!s.n)inv[sel]=null;addInv(r.id==10?I.water_bucket:I.lava_bucket,1)}}return}
 if(it&&(it.key=='water_bucket'||it.key=='lava_bucket')){if(t){fluidInto(t.x+t.nx,t.y+t.ny,t.z+t.nz,it.key=='water_bucket'?10:26,0);if(gm==0){inv[sel]={id:I.bucket,n:1}}}return}
 if(it&&it.key=='flint_steel'){if(t){const px=t.x+t.nx,py=t.y+t.ny,pz=t.z+t.nz;if(t.id==23)ignite(t.x,t.y,t.z);else if(!tryPortal(px,py,pz)&&!getBlock(px,py,pz))edit(px,py,pz,B.fire,0)}return}
 if(it&&it.tool=='a'&&t&&BL[t.id].strip){edit(t.x,t.y,t.z,BL[t.id].strip,getMeta(t.x,t.y,t.z));return}
 if(it&&it.tool=='s'&&t&&(t.id==1||t.id==2)&&!getBlock(t.x,t.y+1,t.z)){edit(t.x,t.y,t.z,B.dirt_path,0);return}
 if(it&&it.key=='bone_meal'){if(t&&boneMeal(t))consume();return}
 if(it&&it.boat){placeBoat(s.id,it,ex,ey,ez,d);consume();return}
 if(it&&it.egg){if(useEgg(it,t))consume();return}
 if(it&&it.key=='music_disc')return;
 if(it&&it.tool=='h'){if(t&&(t.id==1||t.id==2)&&!getBlock(t.x,t.y+1,t.z))edit(t.x,t.y,t.z,B.farmland,0);return}
 if(it&&it.key=='seeds'){if(t&&t.id==B.farmland&&!getBlock(t.x,t.y+1,t.z)){edit(t.x,t.y+1,t.z,B.wheat,0);consume()}return}
 if(it&&it.door){if(!t)return;const x=t.x+t.nx,y=t.y+t.ny,z=t.z+t.nz;if(getBlock(x,y,z)||getBlock(x,y+1,z))return;const bid=B['door_'+it.door],f=fdir();edit(x,y,z,bid,f);edit(x,y+1,z,bid,f|8);consume();return}
 if(!t||s.id>=IB)return;
 const b=BL[s.id],x=t.x+t.nx,y=t.y+t.ny,z=t.z+t.nz,cur=getBlock(x,y,z);
 if(b.slab&&t.id==s.id){const tm=getMeta(t.x,t.y,t.z);if((t.ny==1&&tm==0)||(t.ny==-1&&tm==1)){edit(t.x,t.y,t.z,b.slab,0);consume();return}}
 if(b.candle&&t.id==s.id&&(getMeta(t.x,t.y,t.z)&3)<3){edit(t.x,t.y,t.z,s.id,getMeta(t.x,t.y,t.z)+1);consume();return}
 if(cur&&!BL[cur].liq&&!BL[cur].cross)return;
 const hy=ey+d[1]*t.t,fy=hy-Math.floor(hy),upper=t.ny==-1||(t.ny==0&&fy>.5);let meta=0;
 if(b.slab)meta=upper?1:0;else if(b.stairs)meta=fdir()|(upper?4:0);else if(b.trap)meta=fdir()|(upper?8:0);else if(b.axis)meta=t.nx?1:t.nz?2:0;else if(b.facing||b.gate||b.cont=='chest'||b.cont=='barrel'||b.sign&&t.ny!=0)meta=fdir();else if(b.facing6){const ax=Math.abs(d[0]),ay=Math.abs(d[1]),az=Math.abs(d[2]),li=ay>ax&&ay>az?(d[1]>0?2:3):ax>az?(d[0]>0?0:1):(d[2]>0?4:5);meta=li^1}else if(b.sign)meta=8|nIdx(t.nx,0,t.nz);else if(b.frame||b.cont=='x')meta=nIdx(t.nx,t.ny,t.nz);
 else if(b.climb){if(t.ny!=0)return;meta=nIdx(t.nx,0,t.nz)}
 else if(b.rs=='lever'||b.rs=='button')meta=nIdx(t.nx,t.ny,t.nz);
 else if(b.rs=='plate'&&t.ny!=1)return;
 else if(b.rs=='piston'){const ax=Math.abs(d[0]),ay=Math.abs(d[1]),az=Math.abs(d[2]);meta=ay>ax&&ay>az?(d[1]>0?2:3):ax>az?(d[0]>0?0:1):(d[2]>0?4:5)}
 if(gm!=2&&(b.s||(b.box&&!b.nocol))){const w=P.w/2;if(x+1>P.x-w&&x<P.x+w&&y+1>P.y&&y<P.y+P.h&&z+1>P.z-w&&z<P.z+w)return}
 edit(x,y,z,s.id,meta);afterPlace(x,y,z,s.id,meta);settle(x,y,z);consume()}
function breakBlock(x,y,z,drop){
 const id=getBlock(x,y,z),b=BL[id];if(!id||b.hard>=1e8)return;const mt=getMeta(x,y,z);
 burst(x+.5,y+.5,z+.5,b.t[2],10,b.tint?(b.tc||[.45,.75,.3]):undefined);
 if(b.cont)breakCont(x,y,z,b,mt);
 edit(x,y,z,0);if(id==13&&dim!=1&&getBlock(x,y-1,z))setBlock(x,y,z,10,0);
 if(b.door){const oy=(mt&8)?y-1:y+1,ob=getBlock(x,oy,z);if(ob&&BL[ob].door)edit(x,oy,z,0)}
 if(drop){if(b.dropm){for(const[di,dn]of b.dropm(mt))if(di)spawnItem(x+.5,y+.5,z+.5,di,dn)}
  else{const dd=b.dropf?b.dropf():(b.drop!==undefined?b.drop:id);let n=1;if(b.dropn)n=b.dropn[0]+Math.floor(Math.random()*(b.dropn[1]-b.dropn[0]+1));if(dd)spawnItem(x+.5,y+.5,z+.5,dd,n)}
  if(b.oreXp)addXp(1+(Math.random()*3|0))}
 settleUp(x,y,z);const up=getBlock(x,y+1,z);if(up&&BL[up].cross)breakBlock(x,y+1,z,true)}
/* ---------- spawn por dimensão ---------- */
function spawnTick(dt){spawnT-=dt;if(spawnT>0)return;spawnT=1;if(!RULES.doMobSpawning)return;
 const hostile=mobs.filter(m=>MT[m.t].host).length,pass=mobs.length-hostile,a=Math.random()*6.283,r=16+Math.random()*16,x=P.x+Math.cos(a)*r,z=P.z+Math.sin(a)*r,c=chunkAt(x,z);if(!c)return;
 const X=Math.floor(x),Z=Math.floor(z);
 if(dim==1){if(gm==0&&!peace&&hostile<8){const yy=Math.floor(P.y-10+Math.random()*20);if(yy>20&&!getBlock(X,yy,Z)&&!getBlock(X,yy+1,Z)&&getBlock(X,yy-1,Z)&&BL[getBlock(X,yy-1,Z)].s)spawnMob(['emberling','wisp','wisp','zombie'][Math.random()*4|0],x,yy,z)}return}
 if(dim==2){if(gm==0&&!peace&&hostile<6){const y=endTop(x,z);if(getBlock(X,y,Z)==B.end_stone&&!getBlock(X,y+1,Z))spawnMob('stalker',x,y+1,z)}return}
 const bio=BIO[c.bio[(X&15)+(Z&15)*16]].cls;
 if(gm==0&&!peace&&hostile<8){
  if(dayF<.35){const y=groundY(x,z);if(y>0)spawnMob(['zombie','zombie','skeleton','bomber','spider','stalker'][Math.random()*6|0],x,y,z)}
  else{const y=Math.floor(P.y-8+Math.random()*14);if(!getBlock(X,y,Z)&&!getBlock(X,y+1,Z)&&getBlock(X,y-1,Z)&&BL[getBlock(X,y-1,Z)].s&&y<c.hm[(X&15)+(Z&15)*16]-3)spawnMob(['zombie','skeleton','bomber','spider','slime','bat'][Math.random()*6|0],x,y,z)}}
 if(pass<10&&dayF>.4){const y=groundY(x,z);if(y>0&&getBlock(X,y-1,Z)==1){let t=['pig','cow','sheep','chicken','rabbit','horse'][Math.random()*6|0];if((bio==2||bio==4)&&Math.random()<.2)t='wolf';if(bio==1&&Math.random()<.06)t='villager';spawnMob(t,x,y,z)}}
 if(pass<10&&bio==0&&getBlock(X,SEA-2,Z)==10)spawnMob('fish',x,SEA-2,z)}
/* ---------- mobs extras (criaturas genéricas/originais) ---------- */
Object.assign(MT,{
 rabbit:{hp:3,w:.4,h:.5,sp:2.4,kind:'p',parts:[...quad([.65,.5,.35],[.65,.5,.35],[.55,.42,.3],.4,.25,.25,.15,'face',.22),{s:[.05,.2,.05],o:[-.06,.5,.26],c:[.65,.5,.35]},{s:[.05,.2,.05],o:[.06,.5,.26],c:[.65,.5,.35]}],drops:[[I.chicken,0,1],[I.leather,0,1]]},
 horse:{hp:20,w:1,h:1.6,sp:2.2,kind:'p',parts:[...quad([.55,.38,.22],[.5,.33,.2],[.3,.2,.12],1.5,.65,.7,.8,'face',.5),{s:[.1,.5,.25],o:[0,1.7,.55],c:[.2,.13,.08]},{s:[.1,.1,.6],o:[0,1.05,-.95],c:[.2,.13,.08],tail:1}],drops:[[I.leather,0,2]]},
 bat:{hp:6,w:.4,h:.5,sp:2.5,kind:'p',fly:1,flapAlways:1,parts:[{s:[.2,.25,.15],o:[0,.3,0],c:[.2,.15,.18]},{s:[.2,.18,.18],o:[0,.5,.05],c:[.25,.2,.22],pv:-.09,hd:1},{s:[.4,.02,.25],o:[-.3,.35,0],c:[.15,.1,.12],wing:1},{s:[.4,.02,.25],o:[.3,.35,0],c:[.15,.1,.12],wing:-1}],drops:[]},
 fish:{hp:3,w:.4,h:.3,sp:1.2,kind:'p',swim:1,parts:[{s:[.2,.2,.5],o:[0,.15,0],c:[.85,.5,.3]},{s:[.03,.22,.18],o:[0,.15,-.32],c:[.8,.4,.25],tail:1}],drops:[[I.cod,1,1]]},
 emberling:{hp:4,w:.8,h:.8,sp:3,kind:'h',range:20,dmg:2,slime:1,col:[1,.45,.1],parts:[],drops:[[I.glowdust,0,2]]},
 wisp:{hp:10,w:.6,h:1.2,sp:2,kind:'h',range:30,fly:1,parts:[{s:[.5,.5,.5],o:[0,.9,0],c:[1,.7,.2],f:TN.eface,pv:-.25,hd:1},{s:[.3,.3,.3],o:[0,.9,0],c:[1,.9,.4]},
  ...[[-1,-1],[1,-1],[-1,1],[1,1]].map((q,i)=>({s:[.08,.5,.08],o:[q[0]*.2,.45,q[1]*.2],c:[1,.5,.1],sw:.3,ph:i%2?1:-1}))],drops:[[I.blaze_rod,0,1]]}});
for(const k in MT)MT[k].host=MT[k].kind=='h';
/* ---------- interface de inventário/contêiner ---------- */
function slotS(st,x,y,s,hl,bare){if(!bare){hud.fillStyle=hl?'rgba(255,255,255,.35)':'rgba(30,30,30,.7)';hud.fillRect(x,y,s,s);hud.strokeStyle=hl?'#fff':'#666';hud.lineWidth=hl?3:1;hud.strokeRect(x+.5,y+.5,s-1,s-1)}else if(hl){hud.fillStyle='rgba(255,255,255,.4)';hud.fillRect(x,y,s,s)}
 if(st){icon(st.id,x+(bare?0:4),y+(bare?0:4),s-(bare?0:8));if(st.n>1&&gm!=1)txt(''+st.n,x+s-3,y+s-4,Math.max(10,Math.floor(s/3)),'#fff','right')}}
function slotClick(a,i){const Hd=UI.held;
 if(!Hd){if(a[i])UI.held={a,i};return}
 const src=Hd.a,si=Hd.i,A=src[si],Bb=a[i];UI.held=null;if(!A||(src===a&&si===i))return;
 const cf=UI.cont&&UI.cont.t=='furnace'?UI.cont.s:null;
 if(cf&&a===cf&&i==2)return;
 if(cf&&src===cf&&si==2&&Bb&&Bb.id!=A.id)return;
 if(Bb&&Bb.id==A.id){const m=Math.min(A.n,64-Bb.n);Bb.n+=m;A.n-=m;if(!A.n)src[si]=null}else{a[i]=A;src[si]=Bb}}
function drawInv(){
 const g=hud,sz=sizeS(),cont=UI.cont;g.fillStyle='rgba(0,0,0,.7)';g.fillRect(0,0,W,HH);
 let hover=-1;const over=(x,y,w,h)=>UI.mx>x&&UI.mx<x+w&&UI.my>y&&UI.my<y+h;
 const S=(arr,i,x,y,s,bare)=>{const st=arr[i],hl=UI.held&&UI.held.a===arr&&UI.held.i==i;slotS(st,x,y,s,hl,bare);UI.rects.push({x,y,w:s,h:s,fn:()=>slotClick(arr,i)});if(st&&over(x,y,s,s))hover=st.id};
 let gx=Math.floor(W/2-4.5*sz),gy=Math.floor(HH*.08),cs=sz,bare=false,armPos;
 if(!cont&&(gm==1||gm==2)){txt('Itens (clique = slot selecionado · botão direito = vestir)',gx,gy-8,15);
  const rows=Math.max(3,Math.floor((HH-gy-sz*3)/sz));
  for(let k=0;k<rows*9;k++){const idx=k+UI.scroll*9;if(idx>=ALLIDS.length)break;const id=ALLIDS[idx],x=gx+(k%9)*sz,y=gy+Math.floor(k/9)*sz;
   g.fillStyle='rgba(40,40,40,.8)';g.fillRect(x,y,sz,sz);g.strokeStyle='#666';g.strokeRect(x+.5,y+.5,sz-1,sz-1);icon(id,x+4,y+4,sz-8);
   if(over(x,y,sz,sz)){hover=id;g.strokeStyle='#fff';g.strokeRect(x+1,y+1,sz-2,sz-2)}
   UI.rects.push({x,y,w:sz,h:sz,fn:()=>{inv[sel]={id,n:64}}})}
  armPos=i=>({x:gx-sz-14,y:gy+i*sz})}
 else if(cont){txt(({chest:'Baú',dchest:'Baú grande',furnace:'Fornalha',hopper:'Funil',dropper:'Soltador/Dispensador',barrel:'Barril',shulker:'Caixa de shulker',ender:'Baú do Ender'})[cont.t]||'Contêiner',gx,gy-8,15);let my;
  if(cont.t!='furnace'){const nn=cont.s.length;for(let k=0;k<nn;k++)S(cont.s,k,gx+(k%9)*sz,gy+(k/9|0)*sz,sz);my=gy+Math.ceil(nn/9)*sz+16}
  else{S(cont.s,0,gx+3*sz,gy,sz);S(cont.s,1,gx+3*sz,gy+2*sz,sz);S(cont.s,2,gx+5.5*sz,gy+sz,sz);
   g.fillStyle='#444';g.fillRect(gx+3*sz+4,gy+sz+4,sz-8,sz*.25);g.fillStyle='#fa3';g.fillRect(gx+3*sz+4,gy+sz+4,(sz-8)*Math.min(1,cont.prog/10),sz*.25);
   g.fillStyle='#d62';g.fillRect(gx+3*sz+4,gy+sz*1.6,(sz-8)*Math.max(0,Math.min(1,cont.burn/cont.bm)),sz*.2);my=gy+3.4*sz}
  for(let k=9;k<36;k++)S(inv,k,gx+((k-9)%9)*sz,my+((k-9)/9|0)*sz,sz);for(let i=0;i<9;i++)S(inv,i,gx+i*sz,my+3*sz+10,sz);
  armPos=i=>({x:-999,y:-999})}
 else{const im=GUI.inv;let mainPos,hotPos,rx;
  if(im){const sc=Math.max(1,Math.min(W/176,HH/166)*.8),ox=(W-176*sc)/2,oy=(HH-166*sc)/2;g.drawImage(im,0,0,176,166,ox,oy,176*sc,166*sc);cs=16*sc;bare=true;
   mainPos=k=>({x:ox+(8+(k%9)*18)*sc,y:oy+(84+(k/9|0)*18)*sc});hotPos=i=>({x:ox+(8+i*18)*sc,y:oy+142*sc});armPos=i=>({x:ox+8*sc,y:oy+(8+i*18)*sc});rx=ox+176*sc+16;gx=ox;gy=oy}
  else{gx=Math.floor(W/2-4.5*sz-sz*4.5);txt('Inventário',gx,gy-8,15);mainPos=k=>({x:gx+(k%9)*sz,y:gy+Math.floor(k/9)*sz});hotPos=i=>({x:gx+i*sz,y:gy+3*sz+10});armPos=i=>({x:gx-sz-14,y:gy+i*sz});rx=gx+9*sz+24}
  for(let i=9;i<36;i++){const p=mainPos(i-9);S(inv,i,p.x,p.y,cs,bare)}for(let i=0;i<9;i++){const p=hotPos(i);S(inv,i,p.x,p.y,cs,bare)}
  const rw=Math.min(360,W-rx-10),rh=Math.max(20,Math.floor(sz*.6));txt('Receitas (clique para criar · roda rola)',rx,gy-8,15);
  const rows=Math.floor((HH-gy-20)/rh);
  for(let k=0;k<rows;k++){const ri=k+UI.scroll;if(ri>=RECIPES.length)break;const r=RECIPES[ri],y=gy+k*rh,can=r[2].every(q=>cntT(q[0])>=q[1]);
   g.fillStyle=can?'rgba(60,140,60,.6)':'rgba(40,40,40,.6)';g.fillRect(rx,y,rw,rh-2);icon(r[0],rx+2,y+1,rh-4);
   const nm=q=>typeof q=='string'?TAGN[q]:nameOf(q);
   txt(`${nameOf(r[0])} x${r[1]} ← ${r[2].map(q=>q[1]+' '+nm(q[0])).join(', ')}`,rx+rh+4,y+rh*.65,Math.max(10,Math.floor(rh*.5)),can?'#fff':'#999');
   UI.rects.push({x:rx,y,w:rw,h:rh-2,fn:()=>{if(r[2].every(q=>cntT(q[0])>=q[1])){for(const q of r[2])takeT(q[0],q[1]);if(addInv(r[0],r[1])>0)spawnItem(P.x,P.y+1,P.z,r[0],r[1])}}})}}
 if(!cont){const lbl=['Capacete','Peitoral','Calças','Botas'];
  for(let i=0;i<4;i++){const p=armPos(i);if(!bare){g.fillStyle='rgba(30,30,60,.8)';g.fillRect(p.x,p.y,cs,cs);g.strokeStyle='#88a';g.strokeRect(p.x+.5,p.y+.5,cs-1,cs-1)}
   if(armor[i])icon(armor[i],p.x+(bare?0:4),p.y+(bare?0:4),cs-(bare?0:8));else if(!bare)txt(lbl[i][0],p.x+cs/2,p.y+cs*.68,cs*.45,'#668','center');
   if(armor[i]&&over(p.x,p.y,cs,cs))hover=armor[i];const ii=i;
   UI.rects.push({x:p.x,y:p.y,w:cs,h:cs,fn:()=>{const hd=UI.held&&UI.held.a[UI.held.i];if(hd&&IT[hd.id]&&IT[hd.id].armor===ii){const old=armor[ii];armor[ii]=hd.id;hd.n--;if(!hd.n)UI.held.a[UI.held.i]=null;if(old)addInv(old,1);UI.held=null}else if(armor[ii]&&addInv(armor[ii],1)==0)armor[ii]=0}})}
  txt('Armadura: '+armorPts(),armPos(0).x,armPos(0).y-8,13,'#9bf')}
 if(UI.held){const st=UI.held.a[UI.held.i];if(st)icon(st.id,UI.mx-sz/2,UI.my-sz/2,sz)}
 const hg=hotG();for(let i=0;i<9;i++){const r=hg.rx(i);UI.rects.push({x:r.x,y:r.y,w:r.w,h:r.h,fn:()=>{if(gm==0||cont)slotClick(inv,i);else sel=i}})}
 if(hover>=0)txt(nameOf(hover),UI.mx+14,UI.my-6,15,'#ff8')}
/* ---------- comandos ---------- */
const nzs=s=>s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');
function locate(name){const q=nzs(name),bi=BIOMES.findIndex(b=>nzs(b).includes(q));if(bi<0||dim)return null;
 for(let r=16;r<5000;r+=32){const n=Math.max(8,r/16|0);for(let a=0;a<n;a++){const th=a/n*6.2832,x=Math.round(P.x+Math.cos(th)*r),z=Math.round(P.z+Math.sin(th)*r);if(col(x,z)[3]==bi)return[x,z]}}return null}
function saveWorld(){try{const o={v:3,seed:SEED,tod,dim,xp,gm,pos:[P.x,P.y,P.z],inv,armor,sp:SP,dims:DIMS.map(D=>({mods:[...D.mods].map(([k,m])=>[k,[...m]]),conts:[...D.conts]}))};const s=JSON.stringify(o);lsh.setItem('mcjs_save',s);msg('Mundo salvo ('+(s.length/1024|0)+' KB)')}catch(e){msg('Falha ao salvar (cota cheia?)')}}
function loadWorld(){try{const o=JSON.parse(lsh.getItem('mcjs_save'));if(!o){msg('Nenhum save encontrado');return}
 if(o.seed!==SEED)msg('Aviso: seed do save = '+o.seed+'. Defina window.MC_SEED='+o.seed+' e cole de novo para o mesmo terreno.');
 DIMS.forEach((D,i)=>{for(const c of D.chunks.values()){freeMesh(c.mo);freeMesh(c.mt)}D.chunks.clear();D.rss.clear();D.flq.clear();D.tks.clear();D.mods=new Map(o.dims[i].mods.map(([k,m])=>[k,new Map(m)]));D.conts=new Map(o.dims[i].conts)});
 dim=o.dim;chunks=DIMS[dim].chunks;mods=DIMS[dim].mods;conts=DIMS[dim].conts;RSS=DIMS[dim].rss;FLQ=DIMS[dim].flq;TKS=DIMS[dim].tks;
 tod=o.tod;xp=o.xp;SP=o.sp;inv.fill(null);o.inv.forEach((s,i)=>inv[i]=s);o.armor.forEach((a,i)=>armor[i]=a);[P.x,P.y,P.z]=o.pos;mobs.length=0;msg('Mundo carregado')}catch(e){msg('Falha ao carregar')}}
const HELP=['/gamemode 0|1|2 · /time set|add dia|noite|n · /weather clear|rain|thunder · /tp x y z (aceita ~) · /give item [n] · /summon mob [n]','/kill · /heal · /feed · /clear · /difficulty peaceful|easy|normal|hard · /gamerule regra 0|1 · /effect nome seg [amp]','/xp add n · /setblock x y z bloco · /fill x1 y1 z1 x2 y2 z2 bloco · /clone x1 y1 z1 x2 y2 z2 dx dy dz','/dimension overworld|nether|end · /locate bioma · /biome · /spawnpoint · /fly · /speed n · /fov n · /sens n · /rd n','/save · /load · /skin · /pack [arquivos] · /view · /armor · /say txt · /me txt · /list · /seed · /summon (lista mobs)'];
function cmd(s){s=(s||'').trim();if(!s)return;if(s[0]!='/'){msg('<Você> '+s);return}
 const a=cmdNorm(s.slice(1).split(/\s+/)),c=a[0].toLowerCase(),num=(v,b)=>v&&v[0]=='~'?b+(+v.slice(1)||0):+v;
 const blockId=q=>{const id=findItem(q||'');return id!=null&&id<IB?id:null};
 if(c=='kill'&&a[1]&&/^@e/i.test(a[1])){const ty=((a[1].match(/type=(?:minecraft:)?(\w+)/)||[])[1]||'').toLowerCase();let n=0;for(let i=mobs.length-1;i>=0;i--)if(!ty||mobs[i].t==ty){mobs.splice(i,1);n++}msg('Entidades mortas: '+n);return}
 switch(c){
 case'execute':{const i=a.indexOf('run');if(i<0){msg('§cUso: /execute ... run <comando>');break}cmd('/'+a.slice(i+1).join(' '));break}
 case'worldborder':{const v=(a[1]||'').toLowerCase();if(v=='set'&&+a[2]>0){WBSIZE=+a[2];msg('Borda do mundo: '+WBSIZE+' blocos')}else if(v=='add'&&isFinite(+a[2])){WBSIZE=Math.max(1,(WBSIZE||60000)+ +a[2]);msg('Borda do mundo: '+WBSIZE+' blocos')}else if(v=='get')msg('Borda do mundo: '+(WBSIZE||60000)+' blocos');else msg('§cUso: /worldborder set|add|get <tamanho>');break}
 case'particle':{burst(P.x,P.y+1,P.z,TN.white,24,[1,.8,.3]);msg('Partículas criadas');break}
 case'gamemode':case'gm':{const m={0:0,s:0,survival:0,sobrevivencia:0,1:1,c:1,creative:1,criativo:1,2:2,sp:2,spectator:2,espectador:2}[(a[1]||'').toLowerCase()];if(m===undefined)msg('Uso: /gamemode 0|1|2');else setGM(m);break}
 case'time':{const v=(a[2]||a[1]||'').toLowerCase(),T={day:.3,dia:.3,noon:.25,meio:.25,night:.75,noite:.75,midnight:.75};
  if(a[1]=='add')tod=(tod+(+a[2]||0)/24000)%1;else if(a[1]=='query')msg('Hora: '+Math.floor(tod*24000));else tod=T[v]!==undefined?T[v]:isNaN(+v)?tod:(+v>1?+v/24000:+v)%1;msg('Hora ajustada');break}
 case'weather':{const v=(a[1]||'').toLowerCase();weather=v=='rain'||v=='chuva'?1:v=='thunder'||v=='tempestade'?2:0;wT=a[2]&&+a[2]>0?+a[2]/20:300;msg('Clima: '+['limpo','chuva','tempestade'][weather]);break}
 case'tp':case'teleport':{const x=num(a[1],P.x),y=num(a[2],P.y),z=num(a[3],P.z);if([x,y,z].some(isNaN))msg('Uso: /tp x y z');else{P.x=x;P.y=y;P.z=z;P.vy=0}break}
 case'give':{const id=findItem(a[1]||'');if(id==null)msg('Item não encontrado');else{addInv(id,+a[2]||64);msg('Recebeu '+nameOf(id))}break}
 case'summon':{const t=(a[1]||'').toLowerCase();if(MT[t]){for(let i=0;i<Math.min(20,+a[2]||1);i++)spawnMob(t,P.x-Math.sin(P.yaw)*3+(Math.random()-.5)*2,P.y+1,P.z-Math.cos(P.yaw)*3+(Math.random()-.5)*2)}else msg('Mobs: '+Object.keys(MT).join(', '));break}
 case'kill':mobs.length=0;msg('Mobs removidos');break;
 case'heal':P.hp=20;break;case'feed':P.food=20;break;
 case'clear':inv.fill(null);armor.fill(0);break;
 case'peaceful':case'difficulty':{const v=(a[1]||'').toLowerCase();diff=v=='peaceful'||c=='peaceful'?0:v=='easy'?1:v=='hard'?3:2;peace=diff==0;if(peace)mobs.splice(0,mobs.length,...mobs.filter(m=>!MT[m.t].host));msg('Dificuldade: '+['pacífico','fácil','normal','difícil'][diff]);break}
 case'gamerule':{const r=Object.keys(RULES).find(k=>k.toLowerCase()==(a[1]||'').toLowerCase());if(!r)msg('Regras: '+Object.keys(RULES).join(', '));else{RULES[r]=(a[2]=='false'||a[2]=='0')?0:1;msg(r+' = '+RULES[r])}break}
 case'effect':{const n=(a[1]||'').toLowerCase();const N={speed:'speed',velocidade:'speed',jump:'jump',pulo:'jump',regen:'regen',regeneration:'regen',resistance:'resist',resist:'resist',strength:'strength',forca:'strength',haste:'haste',night_vision:'nv',nv:'nv',slow_falling:'slowfall',slowfall:'slowfall',fire_resistance:'fireres',fireres:'fireres',water_breathing:'waterb',waterb:'waterb',levitation:'lev',lev:'lev',poison:'poison',hunger:'hunger'}[n];
  if(n=='clear'){P.fx={};msg('Efeitos removidos')}else if(!N)msg('Efeitos: speed jump regen resist strength haste nv slowfall fireres waterb lev poison hunger clear');else{P.fx[N]={t:+a[2]||30,a:+a[3]||1};msg('Efeito '+N)}break}
 case'xp':case'experience':{if(a[1]=='add'||!isNaN(+a[1])){xp+=+(a[2]||a[1]);msg('XP: '+xp)}else if(a[1]=='set'){xp=+a[2]||0}break}
 case'setblock':{const x=Math.floor(num(a[1],P.x)),y=Math.floor(num(a[2],P.y)),z=Math.floor(num(a[3],P.z)),id=a[4]=='air'?0:blockId(a[4]);if(id==null||isNaN(x+y+z))msg('Uso: /setblock x y z bloco [meta]');else edit(x,y,z,id,+a[5]||0);break}
 case'fill':{const v=a.slice(1,7).map((s,i)=>Math.floor(num(s,[P.x,P.y,P.z][i%3]))),id=a[7]=='air'?0:blockId(a[7]);if(v.some(isNaN)||id==null){msg('Uso: /fill x1 y1 z1 x2 y2 z2 bloco');break}
  const[x1,y1,z1,x2,y2,z2]=v;let n=0;for(let x=Math.min(x1,x2);x<=Math.max(x1,x2);x++)for(let y=Math.min(y1,y2);y<=Math.max(y1,y2);y++)for(let z=Math.min(z1,z2);z<=Math.max(z1,z2);z++){if(++n>32768){msg('Área grande demais (máx 32768)');return}setBlock(x,y,z,id)}msg(n+' blocos');break}
 case'clone':{const v=a.slice(1,10).map((s,i)=>Math.floor(num(s,[P.x,P.y,P.z][i%3])));if(v.length<9||v.some(isNaN)){msg('Uso: /clone x1 y1 z1 x2 y2 z2 dx dy dz');break}
  const[x1,y1,z1,x2,y2,z2,dx,dy,dz]=v,xs=Math.min(x1,x2),ys=Math.min(y1,y2),zs=Math.min(z1,z2),w=Math.abs(x2-x1)+1,h=Math.abs(y2-y1)+1,l=Math.abs(z2-z1)+1;if(w*h*l>32768){msg('Área grande demais');break}
  const buf=[];for(let x=0;x<w;x++)for(let y=0;y<h;y++)for(let z=0;z<l;z++)buf.push([x,y,z,getBlock(xs+x,ys+y,zs+z),getMeta(xs+x,ys+y,zs+z)]);for(const b of buf)setBlock(dx+b[0],dy+b[1],dz+b[2],b[3],b[4]);msg(buf.length+' blocos clonados');break}
 case'fly':if(gm==2)break;P.fly=!P.fly;msg('Voo: '+P.fly);break;
 case'speed':P.speedMul=Math.max(.2,Math.min(8,+a[1]||1));msg('Velocidade x'+P.speedMul);break;
 case'fov':FOVB=Math.max(40,Math.min(110,+a[1]||70));break;
 case'sens':SENS=Math.max(.0005,Math.min(.01,(+a[1]||2.2)/1000));break;
 case'spawnpoint':case'setworldspawn':if(!dim){SP=[P.x,P.y,P.z];msg('Spawn definido')}break;
 case'dimension':case'dim':{const v=(a[1]||'').toLowerCase(),n=v=='nether'||v=='1'?1:v=='end'||v=='2'?2:v=='overworld'||v=='0'?0:-1;if(n<0)msg('Uso: /dimension overworld|nether|end');else if(n!=dim)goDim(n,n==2?.5:(dim==1?P.x*8:P.x),n==2?.5:(dim==1?P.z*8:P.z),false);break}
 case'locate':{const r=locate(a.slice(1).join(' ')||'');msg(r?'Encontrado em x='+r[0]+' z='+r[1]:'Bioma não encontrado (só no Overworld). Biomas: '+BIOMES.slice(0,7).join(', '));break}
 case'biome':{const cc=chunkAt(P.x,P.z);msg('Bioma: '+(cc?BIOMES[cc.bio[(Math.floor(P.x)&15)+(Math.floor(P.z)&15)*16]]:'?'));break}
 case'enchant':msg('Encantamentos ainda não existem nesta versão');break;
 case'say':case'tellraw':case'title':msg('[Servidor] '+a.slice(1).join(' '));break;
 case'me':msg('* Você '+a.slice(1).join(' '));break;
 case'list':msg('Jogadores: 1/1 (você)');break;
 case'rd':RD=Math.max(2,Math.min(10,+a[1]||RD));msg('Distância: '+RD);break;
 case'save':saveWorld();break;case'load':loadWorld();break;
 case'skin':importSkin();break;case'pack':case'texturas':importPack(a[1]=='arquivos');break;
 case'view':view=(view+1)%3;break;
 case'armor':AK.forEach(([k],i)=>armor[i]=I['diamond_'+k]);msg('Armadura de diamante equipada');break;
 case'seed':msg('Seed: '+SEED);break;
 case'help':case'?':for(const l of HELP)msg(l);break;
 default:msg('Comando desconhecido. /help')}}

/* ================= P2C: iluminação estilo Minecraft, biomas, árvores, lógica de blocos ================= */
/* --- tabelas de luz: emissão (0-15) e opacidade (0 = transparente, 1 = filtra, 15 = opaco) --- */
const LV=new Uint8Array(4096),OPQ=new Uint8Array(4096);
for(let id=1;id<NB;id++){const b=BL[id];if(!b)continue;LV[id]=b.lum!==undefined?b.lum:(b.em?15:0);
 OPQ[id]=b.opa!==undefined?b.opa:b.liq?1:b.leaf?1:(b.cross||b.nocol||(!b.s&&!b.box))?0:b.tr?0:b.box?((b.slab||b.stairs||b.opq)?15:0):15}
BL[B.fire].tick=1;BL[B.magma].dmgS=1;BL[B.soul_sand].slow=.5;
let lcx=1e9,lcz=1e9,lc=null,VPM=null;
function lightReset(){lcx=1e9;lcz=1e9;lc=null}
function CH(x,z){const cx=x>>4,cz=z>>4;if(cx!==lcx||cz!==lcz){lcx=cx;lcz=cz;lc=chunks.get(cx+','+cz)||null}return lc}
const DX6=[1,-1,0,0,0,0],DY6=[0,0,1,-1,0,0],DZ6=[0,0,0,0,1,-1],LTOUCH=new Set();
/* propagação (BFS): a luz perde 1 por bloco (distância "táxi"); a luz do céu 15 desce sem perder; filtros (água/folha) perdem mais */
function lightAdd(q,sky){for(let h=0;h<q.length;h+=3){const x=q[h],y=q[h+1],z=q[h+2],c=CH(x,z);if(!c)continue;const arr=sky?c.sl:c.bl,l=arr[(x&15)+16*((z&15)+16*y)];if(l<=1)continue;
  for(let d=0;d<6;d++){const ny=y+DY6[d];if(ny<0||ny>=H)continue;const nx=x+DX6[d],nz=z+DZ6[d],nc=((nx>>4)==(x>>4)&&(nz>>4)==(z>>4))?c:CH(nx,nz);if(!nc)continue;
   const ni=(nx&15)+16*((nz&15)+16*ny),o=OPQ[nc.d[ni]];if(o>=15)continue;const nl=(sky&&d==3&&l==15&&o==0)?15:l-Math.max(1,o),na=sky?nc.sl:nc.bl;
   if(nl>na[ni]){na[ni]=nl;LTOUCH.add(nc);q.push(nx,ny,nz)}}}}
function lightRemove(q,sky){const add=[];for(let h=0;h<q.length;h+=4){const x=q[h],y=q[h+1],z=q[h+2],l=q[h+3],c=CH(x,z);
  for(let d=0;d<6;d++){const ny=y+DY6[d];if(ny<0||ny>=H)continue;const nx=x+DX6[d],nz=z+DZ6[d],nc=((nx>>4)==(x>>4)&&(nz>>4)==(z>>4))?c:CH(nx,nz);if(!nc)continue;
   const ni=(nx&15)+16*((nz&15)+16*ny),na=sky?nc.sl:nc.bl,nl=na[ni];if(!nl)continue;
   if(nl<l||(sky&&d==3&&l==15)){na[ni]=0;LTOUCH.add(nc);q.push(nx,ny,nz,nl);if(!sky){const e=LV[nc.d[ni]];if(e){na[ni]=e;add.push(nx,ny,nz)}}}else add.push(nx,ny,nz)}}
 lightAdd(add,sky)}
function relight(x,y,z,oid,nid){const oo=OPQ[oid],no=OPQ[nid],oe=LV[oid],ne=LV[nid];if(oo===no&&oe===ne)return;const c=CH(x,z);if(!c||!c.sl)return;const i=(x&15)+16*((z&15)+16*y);
 for(const sky of[true,false]){if(sky&&dim!=0)continue;const arr=sky?c.sl:c.bl,prev=arr[i];
  if(prev>0&&(no>oo||(!sky&&ne<oe))){arr[i]=0;lightRemove([x,y,z,prev],sky)}
  let cand=sky?0:ne;
  if(no<15)for(let d=0;d<6;d++){const ny=y+DY6[d];let ln;if(ny>=H)ln=sky?15:0;else if(ny<0)ln=0;else{const nx=x+DX6[d],nz=z+DZ6[d],nc=CH(nx,nz);if(!nc)continue;ln=(sky?nc.sl:nc.bl)[(nx&15)+16*((nz&15)+16*ny)]}
   let v=ln-Math.max(1,no);if(sky&&d==2&&ln==15&&no==0)v=15;if(v>cand)cand=v}
  if(cand>arr[i]){arr[i]=cand;LTOUCH.add(c);lightAdd([x,y,z],sky)}}
 LTOUCH.add(c);for(const k of LTOUCH)k.dirty=true;LTOUCH.clear()}
function initLight(c){const d=c.d,n=256*H;c.sl=new Uint8Array(n);c.bl=new Uint8Array(n);const sq=[],bq=[];lcx=1e9;
 if(dim==0)for(let z=0;z<16;z++)for(let x=0;x<16;x++){let l=15;for(let y=H-1;y>=0&&l>0;y--){const i=x+16*(z+16*y),o=OPQ[d[i]];if(o>=15)break;if(o>0)l-=o;if(l<=0)break;c.sl[i]=l}}
 const bx=c.cx*16,bz=c.cz*16;
 for(let y=0;y<H;y++)for(let z=0;z<16;z++)for(let x=0;x<16;x++){const i=x+16*(z+16*y),l=c.sl[i];
  if(l>1){let need=x==0||x==15||z==0||z==15;if(!need)for(const j of[i-1,i+1,i-16,i+16])if(c.sl[j]<l-1&&OPQ[d[j]]<15){need=true;break}if(need)sq.push(bx+x,y,bz+z)}
  if(y<=c.top){const e=LV[d[i]];if(e){c.bl[i]=e;bq.push(bx+x,y,bz+z)}}}
 // sementes dos vizinhos já gerados (luz entra no novo chunk)
 for(const[dx,dz,ex,ez]of[[-1,0,15,0],[1,0,0,0],[0,-1,0,15],[0,1,0,0]]){const nc=chunks.get((c.cx+dx)+','+(c.cz+dz));if(!nc||!nc.sl)continue;
  for(let y=0;y<H;y++)for(let k=0;k<16;k++){const lx=dx?ex:k,lz=dz?ez:k,i=lx+16*(lz+16*y);if(nc.sl[i]>1)sq.push(nc.cx*16+lx,y,nc.cz*16+lz);if(nc.bl[i]>1)bq.push(nc.cx*16+lx,y,nc.cz*16+lz)}}
 lightAdd(sq,true);lightAdd(bq,false);LTOUCH.add(c);for(const k of LTOUCH)k.dirty=true;LTOUCH.clear()}
function lightAt(x,y,z){const X=Math.floor(x),Y=Math.floor(y),Z=Math.floor(z);if(Y>=H)return[dim==0?1:0,0];if(Y<0)return[0,0];const c=CH(X,Z);if(!c||!c.sl)return[.5,.2];const i=(X&15)+16*((Z&15)+16*Y);return[c.sl[i]/15,c.bl[i]/15]}
/* --- terreno: biomas por clima --- */
function col(wx,wz){if(WTYPE==1){const F=FLAT||(FLAT=flatBuild(null));return[F.top,F.cls,.5,F.bi]}
 const e=fbm(wx/140,wz/140,4,1),mt=fbm(wx/80,wz/80,3,5),tp=fbm(wx/260+9,wz/260,2,9),hu=fbm(wx/200,wz/200+4,2,13);
 let h=SEA+5+(e-.5)*50+(fbm(wx/18,wz/18,2,17)-.5)*5;
 if(e>.55)h+=Math.max(0,mt-.45)*Math.min(1,(e-.55)*6)*80;
 h=Math.max(3,Math.min(H-6,Math.floor(h)));
 const rv=Math.abs(n2(wx/170,wz/170,121)-.5);let river=false;if(rv<.02&&h>=SEA-1&&h<SEA+14){h=SEA-3;river=true}
 let mush=false;if(h<SEA-2&&n2(wx/260,wz/260,131)>.9){h=SEA+2+Math.floor(n2(wx/20,wz/20,132)*3);mush=true}
 const wd=n2(wx/120,wz/120,133),ws=fbm(wx/110,wz/110,3,33),ch=n2(wx/200,wz/200,134);let bi;
 if(mush)bi=37;
 else if(river)bi=tp<.25?13:12;
 else if(h<SEA)bi=tp<.22?10:tp>.78?11:h<SEA-10?9:0;
 else if(h<=SEA+1)bi=tp<.25?14:(mt>.62?15:6);
 else if(h>46)bi=h>=64&&tp<.45?35:(h>=56&&tp<.35?34:(tp<.4&&h<52?33:5));
 else if(h>38&&e>.6&&mt>.55)bi=tp<.3?36:(ch>.6?26:27);
 else if(ws>.64&&h>30)bi=hu>.5?32:31;
 else if(tp>.74)bi=hu<.3?(wd>.6?23:3):hu<.56?22:hu>.8?21:20;
 else if(tp>.6)bi=hu>.8?(tp>.67?25:24):hu>.62?(wd>.6?17:(wd<.3?28:2)):hu>.3?(wd>.7?29:1):22;
 else if(tp>.38)bi=hu>.62?(wd>.55?16:(wd<.25?28:(wd>.4&&wd<=.47?47:2))):(wd>.82?27:1);
 else if(tp>.22)bi=hu>.5?(wd>.7?38:18):(ws>.55?31:1);
 else bi=hu>.5?19:(wd>.88?30:4);
 if(BIO[bi].swamp&&h>=SEA&&n2(wx/16,wz/16,141)>.62)h=SEA-1;
 return[h,BIO[bi].cls,tp,bi]}
function surfTop(bi,b,h,wx,wz){const Bo=BIO[bi];
 if(b==5)return h>58?27:(h>50?3:(Bo.top||1));
 if(bi==31||bi==32)return n2(wx/12,wz/12,140)>.6?3:1;
 if(Bo.topP)return n2(wx/9,wz/9,8)>1-Bo.topP*1.25?Bo.top:1;
 return Bo.top||(b==4?12:1)}
const bandBlock=(y,wx,wz)=>BANDS[((y+(hs(wx>>3,wz>>3,95)*3|0))>>1)%BANDS.length];
function caveDeco(d,x,z,h,wx,wz){const zn=n2(wx/70,wz/70,150);if(zn>.34&&zn<.64&&!(zn>.44&&zn<.5))return;
 const I3=y=>x+16*(z+16*y),lush=zn>=.64,deepz=zn>.44&&zn<=.5;
 for(let y=6;y<Math.min(h-4,58);y++){const i=I3(y);if(d[i]!==0)continue;const below=d[i-256],above=d[i+256];
  if(deepz){if(y<16&&(below==3||below==B.deepslate))d[i-256]=B.sculk;continue}
  if(lush){if(below==3||below==B.deepslate||below==2){d[i-256]=B.moss_block;const r=hs(wx,y,wz^3);if(r<.18&&!above)d[i]=B.moss_carpet;else if(r<.22)d[i]=B.azalea}
   if((above==3||above==B.deepslate)&&hs(wx,y,wz^4)<.1)d[i]=B.glow_lichen}
  else{if(below==3||below==B.deepslate){if(hs(wx,y,wz^5)<.5)d[i-256]=B.dripstone_block;if(hs(wx,y,wz^6)<.12)d[i]=B.pointed_dripstone}
   else if((above==3||above==B.deepslate)&&hs(wx,y,wz^7)<.12)d[i]=B.pointed_dripstone}}}
function decorate(d,x,z,h,bi,b,wx,wz,top){const Bo=BIO[bi],I3=y=>x+16*(z+16*y),r2=hs(wx,wz,71);
 if(h+4>=H)return top;if(WTYPE!=1)caveDeco(d,x,z,h,wx,wz);
 const g=d[I3(h)];
 if(h<=SEA&&WTYPE!=1){
  if(Bo.coral&&hs(wx,wz,81)<.05){const cid=B['coral_'+['tube','brain','bubble','fire','horn'][hs(wx,wz,82)*5|0]];d[I3(h)]=cid;if(hs(wx,wz,83)<.5&&h+1<=SEA)d[I3(h+1)]=cid}
  if(Bo.swamp&&h<SEA&&hs(wx,wz,84)<.04&&d[I3(SEA)]==10&&!d[I3(SEA+1)]){d[I3(SEA+1)]=B.lily_pad;top=Math.max(top,SEA+1)}
  return top}
 if(d[I3(h+1)])return top;
 if(Bo.spikes&&hs(wx,wz,91)<.004){const n=5+(hs(wx,wz,92)*12|0);for(let k=1;k<=n&&h+k<H-1;k++)d[I3(h+k)]=B.packed_ice;return Math.max(top,h+n)}
 if(Bo.cactus&&(g==5||g==B.red_sand)&&hs(wx,wz,21)<Bo.cactus){const n=1+(hs(wx,wz,22)*3|0);for(let k=1;k<=n;k++)d[I3(h+k)]=14;return Math.max(top,h+n)}
 let id=0;
 if(Bo.veg&&(g==1||g==B.podzol||g==B.mycelium||g==5||g==B.red_sand||g==B.moss_block)){let acc=0;for(const[v,p]of Bo.veg){acc+=p;if(r2<acc){id=v;break}}}
 if(!id&&Bo.snow&&r2>.3&&(g==12||g==27||g==1||g==3))id=B.snow_layer;
 if(id){d[I3(h+1)]=id;top=Math.max(top,h+1)}
 return top}
function placeTree(type,put,x,z,y,R){const W=WS[type]||WS.oak,lg=W.log;let lf=W.leaves||8;
 if(type=='crimson')lf=B.nether_wart_block;if(type=='warped')lf=B.warped_wart_block;
 const L=(dx,dy,dz)=>put(x+dx,y+dy,z+dz,lf,false),T=(dx,dy,dz)=>put(x+dx,y+dy,z+dz,lg,true);
 const disc=(dy,r,skipC,ox=0,oz=0)=>{for(let dz=-r;dz<=r;dz++)for(let dx=-r;dx<=r;dx++){if(Math.abs(dx)==r&&Math.abs(dz)==r&&r>1&&R(dx*9+dz*13+dy)<.5)continue;if(skipC&&dx==0&&dz==0)continue;L(ox+dx,dy,oz+dz)}};
 switch(type){
 case'spruce':{const th=6+(R(1)*5|0);for(let k=1;k<=th;k++)T(0,k,0);for(let dy=th+1;dy>=3;dy--){const i=th+1-dy;let r=Math.min(3,(i+1)>>1);if(i%4==3)r=Math.max(1,r-1);disc(dy,r,dy<=th)}break}
 case'jungle':{const th=8+(R(1)*6|0);for(let k=1;k<=th;k++)T(0,k,0);disc(th-1,3,true);disc(th,2,true);disc(th+1,1,false);disc(th-3,2,true);break}
 case'acacia':{const th=5+(R(1)*3|0);for(let k=1;k<=th;k++)T(k>th-3?1:0,k,0);disc(th,3,false,1,0);disc(th+1,2,false,1,0);break}
 case'dark_oak':case'pale_oak':{const th=6+(R(1)*2|0);for(let k=1;k<=th;k++){T(0,k,0);T(1,k,0);T(0,k,1);T(1,k,1)}for(let dy=th-1;dy<=th+1;dy++){const r=dy==th+1?2:3;for(let dz=-r+1;dz<=r;dz++)for(let dx=-r+1;dx<=r;dx++){if(Math.abs(dx-.5)>r-.5&&Math.abs(dz-.5)>r-.5&&R(dx*7+dz+dy)<.6)continue;L(dx,dy,dz)}}break}
 case'mangrove':{const th=6+(R(1)*4|0);for(const[a,c]of[[1,0],[-1,0],[0,1],[0,-1],[1,1],[-1,-1]])if(R(a*5+c*3)<.7){put(x+a,y+1,z+c,B.mangrove_roots,false);put(x+a,y,z+c,B.mangrove_roots,false)}
  for(let k=1;k<=th;k++)T(0,k,0);disc(th-1,2,true);disc(th,3,true);disc(th+1,2,false);break}
 case'cherry':{const th=5+(R(1)*3|0);for(let k=1;k<=th;k++)T(0,k,0);T(1,th-2,0);T(1,th-1,0);T(2,th,0);disc(th-1,2,true);disc(th,3,true,1,0);disc(th+1,2,false,1,0);break}
 case'crimson':case'warped':{const th=5+(R(1)*5|0);for(let k=1;k<=th;k++)T(0,k,0);for(let dy=th-1;dy<=th+1;dy++){const r=dy==th+1?1:3;for(let dz=-r;dz<=r;dz++)for(let dx=-r;dx<=r;dx++){if(dx==0&&dz==0&&dy<=th)continue;put(x+dx,y+dy,z+dz,R(dx*11+dz*5+dy)<.12?B.shroomlight:lf,false)}}break}
 case'poplar':{const th=9+(R(1)*5|0);for(let k=1;k<=th;k++)T(0,k,0);for(let dy=th-6;dy<=th+1;dy++){const r=dy>=th?1:(dy>th-3?2:1+((dy+th)%2));disc(dy,r,dy<=th)}break}
 default:{const th=4+(R(2)*3|0);for(let k=1;k<=th;k++)T(0,k,0);for(let dy=th-2;dy<=th+1;dy++){const r=dy>=th?1:2;for(let dz=-r;dz<=r;dz++)for(let dx=-r;dx<=r;dx++){if(Math.abs(dx)==r&&Math.abs(dz)==r&&(dy>=th||R(dx*3+dz*5+dy)<.5))continue;if(dx==0&&dz==0&&dy<=th)continue;L(dx,dy,dz)}}}}}
function growSapling(x,y,z,type){const gy=y-1;for(let k=0;k<=6;k++){const b=getBlock(x,y+k,z);if(k>0&&b&&!BL[b].cross)return}
 setBlock(x,y,z,0);const put=(px,py,pz,id,f)=>{const b=getBlock(px,py,pz);if(f||!b||BL[b].cross)setBlock(px,py,pz,id)};placeTree(type,put,x,z,gy,()=>Math.random())}
function netherFloor(d,i,x,y,z,wx,wz,bio){const nb=n2(wx/70,wz/70,201);let bi=7;if(nb<.18)bi=39;else if(nb<.36)bi=40;else if(nb>.78)bi=42;else if(nb>.62)bi=41;bio[x+z*16]=bi;
 if(bi==39||bi==40){d[i]=bi==39?B.crimson_nylium:B.warped_nylium;const r=hs(wx,y,wz^21);if(r<.12)d[i+256]=bi==39?B.crimson_roots:B.warped_roots;else if(r<.15)d[i+256]=bi==39?B.crimson_fungus:B.warped_fungus;else if(r<.156)hugeFungus(d,x,y,z,bi)}
 else if(bi==41){d[i]=hs(wx,y,wz^24)<.35?B.soul_soil:B.soul_sand;if(hs(wx,y,wz^25)<.01)d[i+256]=B.bone_block}
 else if(bi==42){d[i]=hs(wx,y,wz^26)<.5?B.basalt:B.blackstone;if(y<22&&hs(wx,y,wz^28)<.2)d[i]=B.magma}
 else{if(y>19&&n2(wx/9,wz/9,7)>.68)d[i]=B.soul_sand;else if(hs(wx,y,wz^9)<.05)d[i]=6}}
function hugeFungus(d,x,y,z,bi){const th=4+(hs(x*7+y,z,29)*4|0),st=bi==39?B.crimson_log:B.warped_log,cap=bi==39?B.nether_wart_block:B.warped_wart_block;
 for(let k=1;k<=th&&y+k<77;k++)d[x+16*(z+16*(y+k))]=st;
 for(let dy=th-1;dy<=th+1;dy++){const r=dy==th+1?1:2;for(let dz=-r;dz<=r;dz++)for(let dx=-r;dx<=r;dx++){const a=x+dx,c=z+dz,yy=y+dy;if(a<0||a>15||c<0||c>15||yy>=78)continue;const ii=a+16*(c+16*yy);if(!d[ii])d[ii]=(hs(a*5+yy,c,31)<.12)?B.shroomlight:cap}}}
/* --- baús (duplo), funil, soltador --- */
const ENDER={t:'ender',s:Array(27).fill(null)},signs=new Map(),frames=new Map();
const chestBox=mt=>{const f=mt&3,ty=(mt>>2)&3,b=[.0625,0,.0625,.9375,.875,.9375];if(ty==1){if(f<2)b[5]=1;else b[3]=1}else if(ty==2){if(f<2)b[2]=0;else b[0]=0}return[b]};
BL[B.chest].box=chestBox;BL[B.trapped_chest].box=chestBox;
function resolveCont(x,y,z){const id=getBlock(x,y,z),b=BL[id];if(!b||!b.cont)return null;const mt=getMeta(x,y,z);
 if(b.cont=='ender')return ENDER;
 if(b.cont=='chest'){const ty=(mt>>2)&3;if(!ty)return getCont(x,y,z,'chest');const f=mt&3,ax=f<2?[0,0,1]:[1,0,0],px=ty==1?x:x-ax[0],pz=ty==1?z:z-ax[2];let c=conts.get(kk(px,y,pz));
  if(!c||c.t!='dchest'){c={t:'dchest',s:Array(54).fill(null),x:px,y,z:pz};conts.set(kk(px,y,pz),c)}return c}
 return getCont(x,y,z,b.cont)}
function openContBlock(t){const c=resolveCont(t.x,t.y,t.z);if(c)openCont(c)}
function linkChest(x,y,z,id,f){const ax=f<2?[0,0,1]:[1,0,0];
 for(const sg of[1,-1]){const nx=x+ax[0]*sg,nz=z+ax[2]*sg;if(getBlock(nx,y,nz)!=id)continue;const nm=getMeta(nx,y,nz);if((nm&3)!=f||((nm>>2)&3))continue;
  const px=sg==1?x:nx,pz=sg==1?z:nz,sx=sg==1?nx:x,sz=sg==1?nz:z,a=conts.get(kk(px,y,pz)),b2=conts.get(kk(sx,y,sz));
  const dc={t:'dchest',s:[...(a?a.s:Array(27).fill(null)),...(b2?b2.s:Array(27).fill(null))],x:px,y,z:pz};conts.delete(kk(sx,y,sz));conts.set(kk(px,y,pz),dc);
  edit(x,y,z,id,f|((sg==1?1:2)<<2));edit(nx,y,nz,id,f|((sg==1?2:1)<<2));return}}
function breakCont(x,y,z,b,mt){if(b.cont=='ender')return;
 if(b.cont=='chest'&&((mt>>2)&3)){const f=mt&3,ty=(mt>>2)&3,ax=f<2?[0,0,1]:[1,0,0],prx=ty==1?x:x-ax[0],prz=ty==1?z:z-ax[2],sx=ty==1?x+ax[0]:x,sz=ty==1?z+ax[2]:z,dc=conts.get(kk(prx,y,prz));
  if(dc){const mine=ty==1?dc.s.slice(0,27):dc.s.slice(27),keep=ty==1?dc.s.slice(27):dc.s.slice(0,27);for(const st of mine)if(st)spawnItem(x+.5,y+.5,z+.5,st.id,st.n);
   conts.delete(kk(prx,y,prz));const px=ty==1?sx:prx,pz=ty==1?sz:prz;getCont(px,y,pz,'chest').s=keep;const om=getMeta(px,y,pz);setBlock(px,y,pz,getBlock(px,y,pz),om&3)}return}
 const k=kk(x,y,z),c=conts.get(k);if(c){for(const st of c.s)if(st)spawnItem(x+.5,y+.5,z+.5,st.id,st.n);conts.delete(k)}}
function addArr(arr,id,n){for(let i=0;i<arr.length&&n>0;i++){const s=arr[i];if(s&&s.id==id&&s.n<64){const a=Math.min(n,64-s.n);s.n+=a;n-=a}}for(let i=0;i<arr.length&&n>0;i++)if(!arr[i]){arr[i]={id,n:Math.min(n,64)};n-=Math.min(n,64)}return n}
function takeOne(c){const arr=c.t=='furnace'?[null,null,c.s[2]]:c.s;for(let i=0;i<arr.length;i++)if(arr[i]){const id=arr[i].id;c.s[i].n--;if(!c.s[i].n)c.s[i]=null;return id}return 0}
function giveOne(c,id){if(c.t=='furnace'){const i=FUEL[id]&&!SMELT[id]?1:0;return addArr([c.s[i]],id,1)==0?(c.s[i]=c.s[i]?(c.s[i].n++,c.s[i]):{id,n:1},true):false}return addArr(c.s,id,1)==0}
let hpT=0;
function hopperTick(dt){hpT+=dt;if(hpT<.4)return;hpT=0;for(const c of conts.values()){if(c.t!='hopper')continue;const{x,y,z}=c;
 const up=resolveCont(x,y+1,z);if(up&&up!==c){const free=c.s.some(s=>!s||s.n<64);if(free){const id=takeOne(up);if(id)addArr(c.s,id,1)}}
 else for(let i=items.length-1;i>=0;i--){const it=items[i];if(Math.abs(it.x-x-.5)<.6&&Math.abs(it.z-z-.5)<.6&&it.y>y+.9&&it.y<y+2.2){const left=addArr(c.s,it.id,it.n);if(left<it.n){it.n=left;if(!left)items.splice(i,1)}break}}
 const dn=resolveCont(x,y-1,z);if(dn&&dn!==c){const i=c.s.findIndex(s=>s);if(i>=0&&giveOne(dn,c.s[i].id)){c.s[i].n--;if(!c.s[i].n)c.s[i]=null}}}}
function dropperTick(x,y,z,mt,k){const p=powerAt(x,y,z),last=rsLast.get(k)||false;rsLast.set(k,p);if(!p||last)return;const c=getCont(x,y,z,'dropper'),idx=[];c.s.forEach((s,i)=>{if(s)idx.push(i)});if(!idx.length)return;
 const i=idx[Math.random()*idx.length|0],st=c.s[i],d=N6[mt%6];st.n--;const id=st.id;if(!st.n)c.s[i]=null;
 items.push({x:x+.5+d[0]*.8,y:y+.5+d[1]*.8,z:z+.5+d[2]*.8,vx:d[0]*4,vy:d[1]*4+1,vz:d[2]*4,id,n:1,age:0,w:.25,h:.25})}
/* --- áudio simples (bloco musical, sino, jukebox) --- */
let AC_=null,MELT=0;function beep(f,d,ty){d=d||.25;try{AC_=AC_||new(window.AudioContext||window.webkitAudioContext)();const o=AC_.createOscillator(),g=AC_.createGain();o.type=ty||'triangle';o.frequency.value=f;g.gain.value=.12*(OPT.vol/100);o.connect(g);g.connect(AC_.destination);o.start();g.gain.exponentialRampToValueAtTime(.001,AC_.currentTime+d);o.stop(AC_.currentTime+d)}catch(e){}}
const MEL=[0,4,7,4,0,7,12,7,5,9,12,9,4,7,11,7];
function playMelody(){stopMelody();let i=0;MELT=setInterval(()=>{beep(261.6*Math.pow(2,MEL[i%16]/12),.35);i++},320)}function stopMelody(){if(MELT){clearInterval(MELT);MELT=0}}
/* --- uso de blocos especiais --- */
function promptSign(x,y,z){document.exitPointerLock();setTimeout(()=>{const t=prompt('Texto da placa (use | para quebrar linhas)',signs.get(kk(x,y,z))||'');if(t!==null)signs.set(kk(x,y,z),t);for(const k in keys)keys[k]=false},60)}
const compostable=id=>{const it=IT[id];return (it&&(it.food||it.key=='seeds'||it.key=='wheat'))||(id<IB&&(BL[id].leaf||(BL[id].cross&&!BL[id].hide)))};
function blockUse(t,b,s,mt){const x=t.x,y=t.y,z=t.z,k=kk(x,y,z);
 if(b.sign){promptSign(x,y,z);return true}
 if(b.note){const n=(mt+1)%25;edit(x,y,z,t.id,n);beep(261.6*Math.pow(2,n/12),.4);return true}
 if(b.bell){beep(880,.9,'sine');beep(1320,.7,'sine');return true}
 if(b.juke){if(s&&s.id==I.music_disc){msg('♪ tocando disco');playMelody();if(gm==0){s.n--;if(!s.n)inv[sel]=null}}else stopMelody();return true}
 if(b.cauldron){const it=s&&IT[s.id];if(it&&it.key=='water_bucket'&&mt<3){edit(x,y,z,t.id,3);if(gm==0)inv[sel]={id:I.bucket,n:1}}
  else if(it&&it.key=='bucket'&&mt==3){edit(x,y,z,t.id,0);if(gm==0){s.n--;if(!s.n)inv[sel]=null;addInv(I.water_bucket,1)}}return true}
 if(b.composter){if(mt>=7){edit(x,y,z,t.id,0);spawnItem(x+.5,y+1.1,z+.5,I.bone_meal,1);return true}
  if(s&&compostable(s.id)){if(Math.random()<.5)edit(x,y,z,t.id,mt+1);if(gm==0){s.n--;if(!s.n)inv[sel]=null}burst(x+.5,y+1,z+.5,tileOf(s.id),4)}return true}
 if(b.cake){if(P.food<20||gm!=0){P.food=Math.min(20,P.food+2);if(mt>=5)edit(x,y,z,0);else edit(x,y,z,t.id,mt+1)}return true}
 if(b.frame){const f=frames.get(k);if(f&&!s){addInv(f.id,1);frames.delete(k)}else if(s&&!f){frames.set(k,{id:s.id});if(gm==0){s.n--;if(!s.n)inv[sel]=null}}return true}
 if(b.craft){openInv('table');return true}
 if(b.station){msg(b.station);return true}
 return false}
function afterPlace(x,y,z,id,meta){
 const b=BL[id];
 if(id==B.sponge){
  const queue=[],seen=new Set();
  for(const[dx,dy,dz]of N6)queue.push([x+dx,y+dy,z+dz,1]);
  let absorbed=0;
  while(queue.length&&absorbed<64){
   const[a,c,d,dist]=queue.shift(),k=kk(a,c,d);
   if(seen.has(k)||dist>7)continue;
   seen.add(k);
   if(getBlock(a,c,d)!=10)continue;
   edit(a,c,d,0);absorbed++;
   for(const[dx,dy,dz]of N6)queue.push([a+dx,c+dy,d+dz,dist+1]);
  }
  if(absorbed)edit(x,y,z,B.wet_sponge,meta);
 }
 if(b.cont=='chest')linkChest(x,y,z,id,meta&3);
 if(b.cont&&b.cont!='ender')resolveCont(x,y,z);
 if(b.sign)promptSign(x,y,z)
}
function boneMeal(t){const id=t.id;
 if(id==B.wheat){setBlock(t.x,t.y,t.z,id,7);return true}
 if(BL[id].sapling){growSapling(t.x,t.y,t.z,BL[id].sapling);return true}
 if(id==1){for(let dx=-2;dx<=2;dx++)for(let dz=-2;dz<=2;dz++){const gx=t.x+dx,gz=t.z+dz;for(let yy=t.y+1;yy>=t.y-1;yy--){if(getBlock(gx,yy,gz)==1&&!getBlock(gx,yy+1,gz)&&Math.random()<.45){const c=chunkAt(gx,gz),Bo=c?BIO[c.bio[(gx&15)+(gz&15)*16]]:BIO[1];let v=B.tallgrass;if(Bo.veg&&Math.random()<.3)v=Bo.veg[Math.random()*Bo.veg.length|0][0];setBlock(gx,yy+1,gz,v);break}}}burst(t.x+.5,t.y+1,t.z+.5,TN.white,10,[.3,1,.3]);return true}
 return false}
/* --- barcos --- */
const boatParts=w=>{const c=PLANKC[w]||PLANKC.oak,k=c.map(v=>v/255),d2=k.map(v=>v*.7);return[{s:[1.1,.1,1.6],o:[0,.1,0],c:k},{s:[.1,.4,1.6],o:[-.5,.3,0],c:k},{s:[.1,.4,1.6],o:[.5,.3,0],c:k},{s:[1.1,.4,.1],o:[0,.3,.75],c:k},{s:[1.1,.4,.1],o:[0,.3,-.75],c:k},{s:[.9,.05,.3],o:[0,.25,-.1],c:d2}]};
MT.boat={hp:4,w:1.2,h:.5,sp:0,kind:'p',boat:1,host:false,parts:boatParts('oak'),drops:[]};
function placeBoat(sid,it,ex,ey,ez,d){const r=ray(ex,ey,ez,d[0],d[1],d[2],5,false,true);if(!r||r.id!=10)return;const m=spawnMob('boat',r.x+.5,r.y+.85,r.z+.5);if(m){m.parts2=boatParts(it.boat);m.dropId=sid;m.yaw=P.yaw+Math.PI}}
function boatTick(m,dt){const inW=blockAt(m.x,m.y+.15,m.z)==10,high=blockAt(m.x,m.y+.7,m.z)==10;
 if(inW)m.vy=high?Math.min(2,m.vy+25*dt):m.vy*.8;else m.vy=Math.max(-30,m.vy-25*dt);
 let sp=0;if(m===P.ride){m.yaw=P.yaw+Math.PI;sp=((keys.KeyW?1:0)-(keys.KeyS?.5:0))*(inW?6:1.2)}
 moveEnt(m,(Math.sin(m.yaw)*sp+m.kx)*dt,m.vy*dt,(Math.cos(m.yaw)*sp+m.kz)*dt);m.kx*=Math.pow(.02,dt);m.kz*=Math.pow(.02,dt);m.hurt=Math.max(0,m.hurt-dt)}
/* --- física extra e perigos --- */
function slowMul(){const a=BL[blockAt(P.x,P.y+.1,P.z)],b2=BL[blockAt(P.x,P.y-.1,P.z)];let m=1;if(a&&a.slow)m=Math.min(m,a.slow);if(b2&&b2.slow)m=Math.min(m,b2.slow);return m}
let hzT=0;
function hazardTick(dt){hzT+=dt;if(hzT<.5)return;hzT=0;if(dead||gm!=0)return;const f=BL[blockAt(P.x,P.y+.3,P.z)],u=BL[blockAt(P.x,P.y-.1,P.z)];let dmg=0;
 if(f&&(f.dmgB||f.fire))dmg=1;if(u&&u.dmgS&&P.onGround&&!keys.ShiftLeft)dmg=1;
 for(const[dx,dz]of[[.35,0],[-.35,0],[0,.35],[0,-.35]])if(blockAt(P.x+dx,P.y+.5,P.z+dz)==14)dmg=1;if(dmg)hurtP(dmg)}
function drawFrames(){for(const[k,f]of frames){const[x,y,z]=k.split(',').map(Number);if(getBlock(x,y,z)!=B.item_frame){frames.delete(k);continue}if(Math.hypot(x-P.x,z-P.z)>40)continue;const d=N6[getMeta(x,y,z)&7];
 drawBox(x+.5+d[0]*.18,y+.5+d[1]*.18,z+.5+d[2]*.18,0,{s:[.3,.3,.3],o:[0,0,0],all:id2t(f.id)},0,W1,lightAt(x,y,z))}}
function drawSigns(g){if(!VPM)return;for(const[k,t]of signs){const[x,y,z]=k.split(',').map(Number),b=getBlock(x,y,z);if(!b||!BL[b].sign){signs.delete(k);continue}if(Math.hypot(x-P.x,z-P.z)>12)continue;
 const px=x+.5,py=y+.75,pz=z+.5,M=VPM,cx=M[0]*px+M[4]*py+M[8]*pz+M[12],cy=M[1]*px+M[5]*py+M[9]*pz+M[13],cw=M[3]*px+M[7]*py+M[11]*pz+M[15];if(cw<.2)continue;
 const sx=(cx/cw*.5+.5)*W,sy=(1-(cy/cw*.5+.5))*HH,fs=Math.max(9,Math.min(16,160/cw));String(t).split('|').forEach((l,i)=>txt(l,sx,sy+i*fs*1.1,fs,'#fff','center'))}}

/* ================= CARREGADORES (seus arquivos locais, sem rede) ================= */
const GUI={};let skinUser=false;
function pickFiles(accept,multi,dir,cb){const i=document.createElement('input');i.type='file';i.accept=accept;if(multi)i.multiple=true;if(dir)i.webkitdirectory=true;i.style.display='none';document.body.append(i);
 i.onchange=()=>{const f=[...i.files];i.remove();cb(f)};i.click()}
const loadImg=f=>new Promise((res,rej)=>{const im=new Image(),u=URL.createObjectURL(f);im.onload=()=>{URL.revokeObjectURL(u);res(im)};im.onerror=rej;im.src=u});
function paintTile(t,bm,over,fr){const i=TN[t],ox=(i%TPR)*16,oy=(i/TPR|0)*16;ac.imageSmoothingEnabled=false;ac.clearRect(ox,oy,16,16);ac.drawImage(bm,0,(fr||0)*bm.width,bm.width,Math.min(bm.height,bm.width),ox,oy,16,16);
 if(t=='water'){const d=ac.getImageData(ox,oy,16,16);for(let k=0;k<d.data.length;k+=4){d.data[k]*=.25;d.data[k+1]*=.46;d.data[k+2]*=.9;d.data[k+3]=165}ac.putImageData(d,ox,oy)}
 if(t=='gs'&&over){const tmp=document.createElement('canvas');tmp.width=tmp.height=16;const g=tmp.getContext('2d');g.imageSmoothingEnabled=false;g.drawImage(over,0,0,over.width,over.width,0,0,16,16);
  const d=g.getImageData(0,0,16,16);for(let k=0;k<d.data.length;k+=4){d.data[k]*=.5;d.data[k+1]*=.8;d.data[k+2]*=.3}g.putImageData(d,0,0);ac.drawImage(tmp,ox,oy)}}
const GUIRX={hf:/hud\/heart\/full\.png$/,hh:/hud\/heart\/half\.png$/,hc:/hud\/heart\/container\.png$/,ff:/hud\/food_full\.png$/,fh:/hud\/food_half\.png$/,fe:/hud\/food_empty\.png$/,af:/hud\/armor_full\.png$/,ah:/hud\/armor_half\.png$/,ae:/hud\/armor_empty\.png$/,
 hb:/hud\/hotbar\.png$/,hs:/hud\/hotbar_selection\.png$/,ic:/gui\/icons\.png$/,wg:/gui\/widgets\.png$/,inv:/container\/inventory\.png$/};
Object.assign(GUIRX,{optbg:/gui\/options_background\.png$/,bn:/widget\/button\.png$/,bh:/widget\/button_highlighted\.png$/,bd:/widget\/button_disabled\.png$/});
function importSkin(){document.exitPointerLock();pickFiles('image/png',false,false,async fs=>{if(!fs[0])return;try{setSkin(await loadImg(fs[0]),true);skinUser=true;msg('Skin importada! Aperte V para ver seu personagem.')}catch(e){msg('Falha ao ler a skin')}})}

/* ================= HUD ================= */
const UI={rects:[],scroll:0,held:null,cont:null,mx:0,my:0};
const sizeS=()=>Math.max(28,Math.min(46,Math.floor(W/20)));
function icon(id,x,y,s){const t=tileOf(id);hud.drawImage(AT,(t&(TPR-1))*16,(t/TPR|0)*16,16,16,x,y,s,s);
 if(id<IB&&BL[id].leaf){hud.globalCompositeOperation='multiply';const c=BL[id].tc||[.45,.75,.3];hud.fillStyle=`rgb(${c[0]*255|0},${c[1]*255|0},${c[2]*255|0})`;hud.fillRect(x,y,s,s);hud.globalCompositeOperation='source-over'}}
function txt(s,x,y,fs,col='#fff',al='left'){hud.font=`bold ${fs}px monospace`;hud.textAlign=al;hud.fillStyle='#000';hud.fillText(s,x+1,y+1);hud.fillStyle=col;hud.fillText(s,x,y)}
function slot(i,x,y,sz,hl,bare){if(!bare){hud.fillStyle=hl?'rgba(255,255,255,.35)':'rgba(30,30,30,.7)';hud.fillRect(x,y,sz,sz);hud.strokeStyle=hl?'#fff':'#666';hud.lineWidth=hl?3:1;hud.strokeRect(x+.5,y+.5,sz-1,sz-1)}else if(hl){hud.fillStyle='rgba(255,255,255,.4)';hud.fillRect(x,y,sz,sz)}
 const s=inv[i];if(s){icon(s.id,x+(bare?0:4),y+(bare?0:4),sz-(bare?0:8));if(s.n>1&&gm!=1)txt(''+s.n,x+sz-3,y+sz-4,Math.max(10,Math.floor(sz/3)),'#fff','right')}}
// ícones de status (usam o pacote se existir)
function stIcon(kind,state,x,y,s){const g=hud,L=GUI.ic;
 const sp={h:{e:'hc',h:'hh',f:'hf'},f:{e:'fe',h:'fh',f:'ff'},a:{e:'ae',h:'ah',f:'af'}}[kind];
 if(GUI[sp.f]){const im=GUI[state==2?sp.f:state==1?sp.h:sp.e]||GUI[sp.f];if(kind=='h'&&GUI.hc)g.drawImage(GUI.hc,x,y,s,s);if(state>0||kind!='h')g.drawImage(im,x,y,s,s);return}
 if(L){const o={h:[[16,0],[61,0],[52,0]],f:[[16,27],[61,27],[52,27]],a:[[16,9],[25,9],[34,9]]}[kind];g.drawImage(L,o[0][0],o[0][1],9,9,x,y,s,s);if(state>0)g.drawImage(L,o[state][0],o[state][1],9,9,x,y,s,s);return}
 g.fillStyle=kind=='h'?(state==2?'#e22':state==1?'#e92':'#333'):kind=='f'?(state==2?'#d82':state==1?'#a62':'#333'):(state==2?'#ccd':state==1?'#889':'#333');g.fillRect(x,y,s*.8,s*.8)}
function hotG(){const sz=sizeS();if(GUI.hb||GUI.wg){const sc=sz/20,x0=W/2-91*sc,y0=HH-22*sc-6;return{gui:1,sc,x0,y0,w:182*sc,rx:i=>({x:x0+(3+20*i)*sc,y:y0+3*sc,w:16*sc,h:16*sc})}}
 const x0=Math.floor((W-9*sz)/2),y0=HH-sz-8;return{gui:0,sz,x0,y0,w:9*sz,rx:i=>({x:x0+i*sz,y:y0,w:sz,h:sz})}}
function drawHUD(now){
 const g=hud;g.clearRect(0,0,W,HH);g.imageSmoothingEnabled=false;UI.rects=[];
 if(!started){drawScreen(g,now);return}if(screen=='none'&&curFilter){gc.style.filter='';curFilter=''}
 const sz=sizeS(),hg=hotG(),y0=hg.gui?hg.y0:hg.y0,x0=hg.x0;
 if(flash>0&&OPT.flash){g.fillStyle=`rgba(200,0,0,${Math.min(.5,flash)})`;g.fillRect(0,0,W,HH)}
 if(blockAt(P.x,P.y+1.62,P.z)==10){g.fillStyle='rgba(20,60,160,.3)';g.fillRect(0,0,W,HH)}
 drawWeather(g);
 if(!invOpen&&!dead&&gm!=2){g.fillStyle='#fff';g.fillRect(W/2-1,HH/2-9,2,18);g.fillRect(W/2-9,HH/2-1,18,2);
  if(P.mine&&P.mine.p>0){g.fillStyle='rgba(0,0,0,.5)';g.fillRect(W/2-30,HH/2+20,60,6);g.fillStyle='#fff';g.fillRect(W/2-30,HH/2+20,60*Math.min(1,P.mine.p),6)}}
 const hs_=inv[sel];if(hs_&&!invOpen&&!dead&&gm!=2&&view==0){g.save();g.translate(W-sz*3,HH-sz*2.4);g.rotate(-.3+Math.sin(swing)*.5);icon(hs_.id,-sz*.8,-sz*.8,sz*2.2);g.restore()}
 if(gm!=2){
  if(hg.gui){const im=GUI.hb||GUI.wg;if(GUI.hb)g.drawImage(GUI.hb,hg.x0,hg.y0,hg.w,22*hg.sc);else g.drawImage(GUI.wg,0,0,182,22,hg.x0,hg.y0,hg.w,22*hg.sc);
   const sx=hg.x0+(-1+20*sel)*hg.sc,sy=hg.y0-1*hg.sc;if(GUI.hs)g.drawImage(GUI.hs,sx,sy,24*hg.sc,24*hg.sc);else if(GUI.wg)g.drawImage(GUI.wg,0,22,24,24,sx,sy,24*hg.sc,24*hg.sc)}
  for(let i=0;i<9;i++){const r=hg.rx(i);if(hg.gui){const s=inv[i];if(s){icon(s.id,r.x,r.y,r.w);if(s.n>1&&gm!=1)txt(''+s.n,r.x+r.w,r.y+r.h,Math.max(10,r.w/2.2|0),'#fff','right')}}else slot(i,r.x,r.y,r.w,i==sel);
   const ii=i;UI.rects.push({x:r.x,y:r.y,w:r.w,h:r.h,fn:()=>{sel=ii}})}}
 const top=y0-4,s9=sz*.4;
 if(gm==0){
  for(let i=0;i<10;i++)stIcon('h',P.hp>=i*2+2?2:P.hp>=i*2+1?1:0,x0+i*s9*1.02,top-s9,s9);
  for(let i=0;i<10;i++)stIcon('f',P.food>=i*2+2?2:P.food>=i*2+1?1:0,x0+hg.w-(i+1)*s9*1.02,top-s9,s9);
  const ap=armorPts();if(ap>0)for(let i=0;i<10;i++)stIcon('a',ap>=i*2+2?2:ap>=i*2+1?1:0,x0+i*s9*1.02,top-s9*2.1,s9);
  if(P.air<9.9)for(let i=0;i<Math.ceil(P.air);i++){if(GUI.ic)g.drawImage(GUI.ic,16,18,9,9,x0+hg.w-(i+1)*s9*1.02,top-s9*2.1,s9,s9);else{g.fillStyle='#8cf';g.beginPath();g.arc(x0+hg.w-i*s9*1.02-s9*.4,top-s9*1.6,s9*.35,0,7);g.fill()}}}
 hudExtra(g,hg);drawSigns(g);drawNametags(g);
 if(hs_&&!invOpen&&gm!=2)txt(nameOf(hs_.id),W/2,top-(gm==0?s9*2.6:s9*.6),Math.floor(sz*.4),'#fff','center');
 drawChat(g,now);hudP4(g);
 if(showDbg){const c=chunkAt(P.x,P.z),b=c?BIOMES[c.bio[(Math.floor(P.x)&15)+(Math.floor(P.z)&15)*16]]:'-';
  txt(`FPS ${fps|0}  XYZ ${P.x.toFixed(1)} ${P.y.toFixed(1)} ${P.z.toFixed(1)}  Bioma: ${b}  Chunks ${chunks.size}  Mobs ${mobs.length}  Armadura ${armorPts()}  Hora ${(tod*24).toFixed(1)}  Seed ${SEED}`,8,HH-26,13,'#ff8')}
 if(invOpen)drawInv();
 if(dead){g.fillStyle='rgba(120,0,0,.6)';g.fillRect(0,0,W,HH);txt('VOCÊ MORREU',W/2,HH/2-10,48,'#fff','center');txt('Pressione R ou clique para renascer',W/2,HH/2+30,20,'#fff','center');UI.rects.push({x:0,y:0,w:W,h:HH,fn:respawn})}
 else if(!spawned){txt(TL('Generating world...','Gerando mundo...'),W/2,HH/2,20,'#fff','center')}
 if(screen!='none')drawScreen(g,now);drawToasts(g,now);
}
/* ================= COMANDOS ================= */
function findItemPT(q){if(/^\d+$/.test(q)){const n=+q;return(BL[n]&&n>0)||IT[n]?n:null}const nz=s=>s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');q=nz(q);
 for(const id of ALLIDS)if(nz(nameOf(id)).includes(q))return id;return null}
function setGM(n){gm=n;P.fly=n==2;P.mine=null;msg('Modo: '+['sobrevivência','criativo','espectador'][n]);if(n==0&&!inv.some(s=>s))addInv(I.wooden_pickaxe,1)}
/* ================= INPUT ================= */
const GAMEKEYS=new Set(['Tab','ArrowLeft','ArrowRight','ArrowUp','ArrowDown','KeyW','KeyA','KeyS','KeyD','Space','ShiftLeft','ControlLeft','KeyE','KeyG','KeyQ','KeyT','KeyR','KeyK','KeyO','KeyV','F3','Slash',...'123456789'.split('').map(i=>'Digit'+i)]);
on(document,'keydown',ev=>{
 if(screen!='none'){menuKey(ev);return}
 if(CHAT.open){chatKey(ev);return}
 if(invOpen&&invText(ev))return;
 const code0=canon(ev.code);if(!code0)return;
 const e={code:code0,repeat:ev.repeat,preventDefault:()=>ev.preventDefault(),stopPropagation:()=>ev.stopPropagation()};
 if(e.code=='Escape'&&invOpen){closeInv();return}
 if(!started&&!invOpen&&!dead&&e.code!='F3')return;
 if(GAMEKEYS.has(e.code)){e.preventDefault();e.stopPropagation()}
 if(e.repeat)return;keys[e.code]=true;const now=performance.now();
 if(e.code=='KeyR'&&dead)respawn();
 if(dead)return;
 if(e.code.startsWith('Digit')){if(invOpen&&invHoverKey(+e.code[5]-1))return;sel=+e.code[5]-1}
 if(e.code=='KeyE'){if(invOpen)closeInv();else openInv()}
 if(e.code=='KeyG'){if(WORLD&&!WORLD.cheats)msg(TL('Game mode switching is disabled in this world.','Troca de modo desativada neste mundo.'));else setGM((gm+1)%3)}
 if(e.code=='KeyV')view=(view+1)%3;
 if(e.code=='KeyK')importSkin();
 if(e.code=='KeyO')importPack(false);
 if(e.code=='F3')showDbg=!showDbg;
 if(e.code=='KeyQ'&&invOpen){invDropKey(ev.ctrlKey);return}
 if(e.code=='KeyQ'&&inv[sel]&&gm!=2){const s=inv[sel];spawnItem(P.x-Math.sin(P.yaw)*.8,P.y+1.4,P.z-Math.cos(P.yaw)*.8,s.id,1);items[items.length-1].age=-1;if(gm==0){s.n--;if(!s.n)inv[sel]=null}}
 if(e.code=='Space'){if(gm==1&&now-(P.lastSp||0)<300)P.fly=!P.fly;P.lastSp=now}
 if(e.code=='KeyW'){if(now-(P.lastW||0)<300)P.spr=true;P.lastW=now}
 if(e.code=='KeyT'||e.code=='Slash'){openChat(e.code=='Slash'?'/':'');return}
},true);
on(document,'keyup',ev=>{const c=canon(ev.code);if(!c)return;keys[c]=false;if(c=='KeyW')P.spr=false},true);
on(document,'mousemove',e=>{UI.mx=e.clientX;UI.my=e.clientY;if(drag)dragMove();if(locked){P.yaw-=e.movementX*SENS;P.pitch=Math.max(-1.55,Math.min(1.55,P.pitch-e.movementY*SENS*(OPT.invert?-1:1)))}});
on(hc,'mousedown',e=>{e.preventDefault();
 if(screen!='none'){menuClick(e.clientX,e.clientY,e.button);return}
 if(invOpen){invMouse(e);return}
 if(invOpen&&e.button==2&&gm!=0){/* botão direito na paleta: vestir direto */for(let i=UI.rects.length-1;i>=0;i--){const r=UI.rects[i];if(e.clientX>=r.x&&e.clientX<=r.x+r.w&&e.clientY>=r.y&&e.clientY<=r.y+r.h){const prev=inv[sel];r.fn();const s=inv[sel];if(s&&s!==prev&&IT[s.id]&&IT[s.id].armor!==undefined){const old=equip(s.id);inv[sel]=prev;if(old)addInv(old,1)}break}}return}
 if(invOpen||dead){for(let i=UI.rects.length-1;i>=0;i--){const r=UI.rects[i];if(e.clientX>=r.x&&e.clientX<=r.x+r.w&&e.clientY>=r.y&&e.clientY<=r.y+r.h){r.fn();break}}return}
 if(!locked){if(spawned)hc.requestPointerLock();if(!NOLOCK)return}
 if(e.button==0)mouse.l=true;if(e.button==2){mouse.r=true;P.placeCd=0}});
on(document,'mouseup',e=>{drag=null;if(e.button==0){mouse.l=false;P.mine=null}if(e.button==2)mouse.r=false});
on(hc,'contextmenu',e=>e.preventDefault());
on(hc,'wheel',e=>{e.preventDefault();if(screen!='none'){menuWheel(e);return}if(invOpen){invWheel(e);return}if(invOpen){const mx=gm==0?RECIPES.length-3:Math.floor(ALLIDS.length/9)-1;UI.scroll=Math.max(0,Math.min(mx,UI.scroll+Math.sign(e.deltaY)*(gm==0?2:1)))}else sel=(sel+Math.sign(e.deltaY)+9)%9},{passive:false});
let NOLOCK=false;on(document,'pointerlockerror',()=>{if(!NOLOCK){NOLOCK=true;msg(TL('Mouse capture blocked by the browser. Use the arrow keys to look around; WASD, E, G and clicks still work.','O navegador bloqueou a captura do mouse. Use as setas para olhar; WASD, E, G e cliques continuam funcionando.'))}});
on(document,'pointerlockchange',()=>{locked=document.pointerLockElement===hc;if(!locked){mouse.l=mouse.r=false;if(started&&screen=='none'&&!invOpen&&!dead&&performance.now()-lastExit>450)openPause()}});
on(window,'blur',()=>{for(const k in keys)keys[k]=false});

/* ================= RENDER ================= */
const SKYN=[.02,.03,.09],SKYD=[.53,.74,.93];
function render(now){
 const eyeY=P.y+1.62,e=[P.x,eyeY,P.z],cp=Math.cos(P.pitch),f=[-Math.sin(P.yaw)*cp,Math.sin(P.pitch),-Math.cos(P.yaw)*cp];
 let cam=e,cdir=f;if(OPT.bob&&started&&screen=='none'&&P.onGround&&view==0)cam=[e[0],e[1]+Math.sin(P.walkT*2)*.03*P.walkAmp,e[2]];
 if(view>0&&gm!=2){const s=view==1?-1:1,r=ray(e[0],e[1],e[2],f[0]*s,f[1]*s,f[2]*s,4.2,true),d=r?Math.max(.4,r.t-.3):4.2;cam=[e[0]+f[0]*s*d,e[1]+f[1]*s*d,e[2]+f[2]*s*d];cdir=view==1?f:[-f[0],-f[1],-f[2]]}
 const sa=Math.sin(tod*6.2832);dayF=dim==0?sm(Math.max(0,Math.min(1,(sa+.12)/.42))):(dim==1?.55:.35);if(dim==0&&weather)dayF*=weather==2?.55:.75;
 let sk=[0,1,2].map(i=>SKYN[i]+(SKYD[i]-SKYN[i])*dayF);
 const ss=Math.max(0,1-Math.abs(sa)/.3)*.5;if(ss>0)sk=[lp(sk[0],.95,ss),lp(sk[1],.5,ss),lp(sk[2],.3,ss)];
 const under=blockAt(cam[0],cam[1],cam[2])==10,lava=blockAt(cam[0],cam[1],cam[2])==26;
 let fogc=sk,fn=RD*16*.55,ff=RD*16-6;
 if(dim==1){fogc=[.22,.04,.03];fn=6;ff=RD*16*.7}else if(dim==2){fogc=[.07,.03,.12]}
 if(weather&&!dim){fogc=fogc.map(v=>v*(weather==2?.5:.7));ff*=.75}
 if(lightning>0&&!dim)fogc=fogc.map(v=>Math.min(1,v+lightning*.6));
 if(under){const q=.3+dayF*.7;fogc=[.08*q,.2*q,.5*q];fn=0;ff=22}if(lava){fogc=[.8,.25,.05];fn=0;ff=3}
 gl.clearColor(fogc[0],fogc[1],fogc[2],1);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
 const asp=gc.width/gc.height,fov=(FOVB+(P.sprint?10:0))*Math.PI/180,M=mul(persp(fov,asp,.08,600),look(cam,cdir));VPM=M;
 gl.useProgram(prog);bindUnit(0,tex);gl.uniformMatrix4fv(U.M,false,new Float32Array(M));gl.uniform3f(U.eye,cam[0],cam[1],cam[2]);{const dr=dim==0?sm(Math.max(0,Math.min(1,(sa+.12)/.42))):1,dk_=dim==0?Math.min(11,Math.max(11*(1-dr),dr*(weather==2?5:weather?3:0))):0;gl.uniform1f(U.dark,dk_);gl.uniform3f(U.stint,.75+.25*dr,.82+.18*dr,1);gl.uniform1f(U.amb,(dim==1?.1:dim==2?.18:(P.fx.nv?.35:.02))+OPT.bright/100*.08)}gl.uniform3f(U.fog,fogc[0],fogc[1],fogc[2]);
 gl.disable(gl.DEPTH_TEST);gl.depthMask(false);gl.uniform1f(U.fn,1e8);gl.uniform1f(U.ff,2e8);
 if(!under&&!lava&&dim==0)for(const[sg_,c]of[[1,[1,.95,.6]],[-1,[.85,.9,1]]]){let dx=Math.cos(tod*6.2832)*sg_,dy=sa*sg_,dz=.3*sg_;const l=Math.hypot(dx,dy,dz);dx/=l;dy/=l;dz/=l;
  if(dy<-.15)continue;let rx=dz,rz=-dx;const rl=Math.hypot(rx,rz)||1;rx/=rl;rz/=rl;const ux=-dy*rz,uy=dx*rz-dz*rx,uz=dy*rx,ul=Math.hypot(ux,uy,uz)||1;
  const cx=cam[0]+dx*100,cy=cam[1]+dy*100,cz=cam[2]+dz*100,S=sg_>0?9:6;
  {const ET=sg_>0?TN.env_sun:TN.env_moon,EC=(sg_>0?ENVP.sun:ENVP.moon)?[1,1,1]:c;for(let k=0;k<4;k++){const a=[[-1,-1],[1,-1],[1,1],[-1,1]][k];DV.push(cx+rx*S*a[0]+ux/ul*S*a[1],cy+uy/ul*S*a[1],cz+rz*S*a[0]+uz/ul*S*a[1],tu(ET,UVC[k][0]),tv(ET,UVC[k][1]),EC[0],EC[1],EC[2],1,1)}}
  DI.push(DN,DN+1,DN+2,DN,DN+2,DN+3);DN+=4}
 if(!under&&!lava&&dim==0)drawClouds(cam,fogc);
dflush();gl.depthMask(true);
 gl.enable(gl.DEPTH_TEST);gl.uniform1f(U.fn,fn);gl.uniform1f(U.ff,ff);
 const vis=[];for(const c of chunks.values()){if(!c.mo&&!c.mt)continue;const cx=c.cx*16+8-cam[0],cz=c.cz*16+8-cam[2],d=Math.hypot(cx,cz);if(d>RD*16+10)continue;
  if(d>24&&cx*cdir[0]+cz*cdir[2]<-d*.45)continue;c.dd=d;vis.push(c)}
 for(const c of vis)if(c.mo){gl.bindVertexArray(c.mo.vao);gl.drawElements(gl.TRIANGLES,c.mo.n,gl.UNSIGNED_INT,0)}
 drawEntities();
   const t=P.target;
  if(t&&gm!=2){
   const b=BL[t.id],mt=getMeta(t.x,t.y,t.z);
   const boxes=b.box?(typeof b.box=='function'?b.box(mt,t.x,t.y,t.z):b.box):[[0,0,0,1,1,1]];
   const edges=[0,1,1,2,2,3,3,0,4,5,5,6,6,7,7,4,0,4,1,5,2,6,3,7];
   for(const box of boxes){
    const o=.003,base=DV.length/10;
    const v=[[box[0],box[1],box[2]],[box[3],box[1],box[2]],[box[3],box[1],box[5]],[box[0],box[1],box[5]],[box[0],box[4],box[2]],[box[3],box[4],box[2]],[box[3],box[4],box[5]],[box[0],box[4],box[5]]];
    for(const q of v)DV.push(t.x+q[0]+(q[0]>.5?o:-o),t.y+q[1]+(q[1]>.5?o:-o),t.z+q[2]+(q[2]>.5?o:-o),.001,.001,0,0,0,1,1);
    for(const i of edges)DI.push(base+i);
    DN=base+8;
   }
   dflush(gl.LINES)
  }
 gl.enable(gl.BLEND);gl.depthMask(false);vis.sort((a,b)=>b.dd-a.dd);
 for(const c of vis)if(c.mt){gl.bindVertexArray(c.mt.vao);gl.drawElements(gl.TRIANGLES,c.mt.n,gl.UNSIGNED_INT,0)}
 if(P.mine&&P.mine.p>0&&t){const k=Math.min(9,Math.floor(P.mine.p*10)),tl=TN['crack'+k],o=-.004;
  for(let f2=0;f2<6;f2++){for(let q=0;q<4;q++){const cc=FC[f2][q];DV.push(t.x+cc[0]+(cc[0]?-o:o),t.y+cc[1]+(cc[1]?-o:o),t.z+cc[2]+(cc[2]?-o:o),tu(tl,UVC[q][0]),tv(tl,UVC[q][1]),1,1,1,1,1)}DI.push(DN,DN+1,DN+2,DN,DN+2,DN+3);DN+=4}dflush()}
 drawWeather3D(cam);
 gl.depthMask(true);gl.disable(gl.BLEND);
}

/* ================= LOOP ================= */
let last=performance.now(),atkCd=0;
function update(dt,now){
 if(dim==0&&RULES.doDaylightCycle&&!(started&&screen!='none'))tod=(tod+dt/600)%1;flash=Math.max(0,flash-dt);
 if(!spawned){if(pend)resolvePend();else placeSpawn()}
 const pcx=Math.floor(P.x/16),pcz=Math.floor(P.z/16),t0=performance.now(),budget=!spawned?34:(started&&screen!='none'?12:6);let g=0,me=0;const R2=(RD+1)*(RD+1);
 for(const[dx,dz]of ORDER){if(dx*dx+dz*dz>R2)break;const cx=pcx+dx,cz=pcz+dz,k=cx+','+cz;if(!chunks.has(k)){if(g>0&&performance.now()-t0>budget)break;const nc=genChunk(cx,cz);chunks.set(k,nc);initLight(nc);g++}}
 for(const[dx,dz]of ORDER){if(dx*dx+dz*dz>RD*RD)break;const c=chunks.get((pcx+dx)+','+(pcz+dz));if(c&&c.dirty&&hasNb(c)){if(me>0&&performance.now()-t0>budget)break;meshChunk(c);me++}}
 if(Math.floor(now/1000)!=Math.floor((now-dt*1000)/1000))for(const[k,c]of chunks)if((c.cx-pcx)**2+(c.cz-pcz)**2>(RD+4)**2){freeMesh(c.mo);freeMesh(c.mt);chunks.delete(k);lightReset()}
 if(!spawned)return;
 if(screen!='none'){if(!started){panoUpdate(dt);menuMusic(dt)}return}
 statsTick(dt);autosave(dt);
 if(!dead){
  updPlayer(dt);
  const ex=P.x,ey=P.y+1.62,ez=P.z,cp=Math.cos(P.pitch),dx=-Math.sin(P.yaw)*cp,dy=Math.sin(P.pitch),dz=-Math.cos(P.yaw)*cp,reach=gm==1?6:5;
  P.target=(gm==2||invOpen)?null:ray(ex,ey,ez,dx,dy,dz,reach);
  atkCd-=dt;P.placeCd=(P.placeCd||0)-dt;P.mineCd=(P.mineCd||0)-dt;
  if((locked||NOLOCK)&&!invOpen&&gm!=2){
   if(mouse.l){swing+=dt*14;const mh=rayMob(ex,ey,ez,dx,dy,dz,reach),t=P.target;
    if(mh&&(!t||mh.t<t.t)){P.mine=null;if(atkCd<=0){attack(mh.m);atkCd=.45}}
    else if(t){const b=BL[t.id];
     if(t.id==23)ignite(t.x,t.y,t.z);
     else if(b.hard<1e8){if(!P.mine||P.mine.x!=t.x||P.mine.y!=t.y||P.mine.z!=t.z)P.mine={x:t.x,y:t.y,z:t.z,p:0};
      const s=inv[sel],mi=mineInfo(b,s&&s.id);
      if(gm==1){if(P.mineCd<=0){breakBlock(t.x,t.y,t.z,false);P.mineCd=.2}}
      else{P.mine.p+=dt/mi.t*(P.fx.haste?1.5:1);if(P.mine.p>=1){breakBlock(t.x,t.y,t.z,mi.ok);P.mine=null}}}}
    else P.mine=null}
   else swing=0;
   if(mouse.r&&P.placeCd<=0){useItem();P.placeCd=.25}}
 }  if(!WORLD||!WORLD.mp||NET.addr!='LAN'||LANH.on){
   updEntities(dt);
   worldTick(dt);
  }
 if(!initMobs&&spawned&&chunkAt(P.x,P.z)){initMobs=true;for(let i=0;i<8;i++){const a=Math.random()*6.28,r=6+Math.random()*22,x=P.x+Math.cos(a)*r,z=P.z+Math.sin(a)*r,y=groundY(x,z);if(y>0&&getBlock(Math.floor(x),y-1,Math.floor(z))==1)spawnMob(['pig','cow','sheep','chicken'][i%4],x,y,z)}}
}
const ORDER=[];for(let x=-12;x<=12;x++)for(let z=-12;z<=12;z++)ORDER.push([x,z]);ORDER.sort((a,b)=>a[0]*a[0]+a[1]*a[1]-b[0]*b[0]-b[1]*b[1]);
function frame(now){

raf=requestAnimationFrame(frame);if(OPT.fpsCap&&now-last<1000/OPT.fpsCap-2)return;const dt=Math.min(.05,(now-last)/1000);last=now;fps+=(1/Math.max(dt,.001)-fps)*.05;if(started&&screen=='none'&&spawned&&ST.time>10){lowT=fps<26?lowT+dt:0;if(lowT>3.5){lowT=0;if(RD>3){RD--;OPT.rd=RD;saveOpts();msg(TL('Low FPS: render distance lowered to '+RD,'FPS baixo: distância reduzida para '+RD))}else if(RSC>.55){RSC=Math.max(.55,RSC-.1);OPT.scale=Math.round(RSC*100);resize();saveOpts()}}}
 update(dt,now);render(now);drawHUD(now)}

/* ================= MENUS (título, mundos, pausa, opções) ================= */
let lowT=0,started=false,screen='title',WORLD=null,drag=null,focus=null,lastExit=0,hardDead=false,curFilter='',gs=1,scrollY=0,scrollMax=0,selWorld=null,srch='',binding=null,lastRow=null,CONFIRM=null,audioOK=false,splashI=(Math.random()*10)|0,bgSrc=null,bgPat=null;
var WTYPE=0,PACKINFO='',FLAT=null;
const scrStack=[],MW=[],THUMBS={};
const DEFRULES={keepInventory:0,doDaylightCycle:1,mobGriefing:1,doMobSpawning:1,doWeatherCycle:1,fallDamage:1};
const OPT=Object.assign({fov:70,rd:4,gui:0,scale:75,bright:50,smooth:1,ao:1,full:0,showfps:0,fpsCap:0,bob:1,part:0,sens:22,invert:0,vol:100,mus:60,sfx:100,lang:'pt',chat:1,chatSize:100,flash:1,bigtext:0,hat:1,jacket:1,lsl:1,rsl:1,lpt:1,rpt:1},(()=>{try{return JSON.parse(lsh.getItem('mcjs_opts'))||{}}catch(e){return{}}})());
const saveOpts=()=>{try{lsh.setItem('mcjs_opts',JSON.stringify(OPT))}catch(e){}};
const TL=(en,pt)=>OPT.lang=='en'?en:pt;
const DEMO_SEED=SEED;
const ST={mined:0,placed:0,kills:0,deaths:0,dist:0,time:0},ADVD={};
function applyOpts(){FOVB=OPT.fov;SENS=OPT.sens/10000;RSC=OPT.scale/100;resize();if(started)RD=OPT.rd;saveOpts()}
function remeshAll(){for(const D of DIMS)for(const c of D.chunks.values())c.dirty=true}
/* --- teclas configuráveis --- */
const ACTIONS=[['forward','KeyW','Forward','Andar para frente'],['back','KeyS','Back','Andar para trás'],['left','KeyA','Left','Esquerda'],['right','KeyD','Right','Direita'],['jump','Space','Jump','Pular'],['sneak','ShiftLeft','Sneak','Agachar/Descer'],['sprint','ControlLeft','Sprint','Correr'],['inv','KeyE','Inventory','Inventário'],['drop','KeyQ','Drop Item','Soltar item'],['cmd','KeyT','Command','Comando'],['gm','KeyG','Game Mode','Modo de jogo'],['view','KeyV','Perspective','Perspectiva'],['skin','KeyK','Skin','Importar skin'],['pack','KeyO','Textures','Texturas'],['debug','F3','Debug','Depuração']];
const BINDS=Object.assign(Object.fromEntries(ACTIONS.map(a=>[a[0],a[1]])),(()=>{try{return JSON.parse(lsh.getItem('mcjs_binds'))||{}}catch(e){return{}}})());
const DEFC=new Set(ACTIONS.map(a=>a[1]));let INV_={};
function rebuildBinds(){INV_={};for(const a of ACTIONS)INV_[BINDS[a[0]]]=a[1];try{lsh.setItem('mcjs_binds',JSON.stringify(BINDS))}catch(e){}}
function canon(code){if(INV_[code])return INV_[code];if(DEFC.has(code))return null;return code}
const keyName=c=>c.replace('Key','').replace('Digit','').replace('ShiftLeft','Shift').replace('ControlLeft','Ctrl').replace('Space','Espaço');
rebuildBinds();
/* --- sons --- */
function sfx(k){const v=OPT.vol/100*OPT.sfx/100;if(v<=0)return;try{AC_=AC_||new(window.AudioContext||window.webkitAudioContext)();const a=AC_,dur=k=='explode'?.6:k=='hurt'?.25:.12,n=Math.floor(a.sampleRate*dur),buf=a.createBuffer(1,n,a.sampleRate),d=buf.getChannelData(0);
 for(let i=0;i<n;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/n,k=='explode'?1.5:3);const s=a.createBufferSource(),g2=a.createGain(),f=a.createBiquadFilter();f.type='lowpass';f.frequency.value=k=='explode'?300:k=='break'?1800:k=='place'?900:k=='hurt'?500:2500;g2.gain.value=v*(k=='explode'?.9:.3);s.buffer=buf;s.connect(f);f.connect(g2);g2.connect(a.destination);s.start()}catch(e){}}
let menuMusT=0;function menuMusic(dt){if(!audioOK||OPT.mus<=0||started)return;menuMusT-=dt;if(menuMusT<=0){menuMusT=1.1+Math.random()*1.3;const p=[0,3,5,7,10,12,15][(Math.random()*7)|0];beep(220*Math.pow(2,p/12)*(OPT.mus/100),1.4,'sine')}}
{const _ex=document.exitPointerLock.bind(document);document.exitPointerLock=()=>{lastExit=performance.now();_ex()}}
/* --- conquistas e estatísticas --- */
/* --- AVANÇOS (estilo Java: abas, árvore, avisos, ocultos, progresso) --- */
const EV={killed:new Set(),ate:new Set(),placed:new Set(),mined:new Set(),biomes:new Set(),have:new Set(),visited:new Set(),flags:{}};
const EVK=['killed','ate','placed','mined','biomes','have','visited'];
function evReset(){for(const k of EVK)EV[k].clear();EV.flags={}}
const evSave=()=>{const o={flags:EV.flags};for(const k of EVK)o[k]=[...EV[k]];return o};
function evLoad(o){evReset();if(!o)return;for(const k of EVK)for(const v of o[k]||[])EV[k].add(v);EV.flags=o.flags||{}}
const evHas=id=>EV.have.has(id),evAny=ids=>ids.some(evHas),evCnt=(set,ids)=>ids.filter(i=>EV[set].has(i)).length;
const HOST=['zombie','skeleton','bomber','spider','stalker','slime'],ANIMALS=['pig','cow','sheep','chicken'],NBIO=[7,39,40,41,42],EBIO=[8,43,44,45,46];
const ADVT=[['game','Jogo|Game',22],['nether','Nether|Nether',B.netherrack],['end','End|End',B.end_stone],['adv','Aventura|Adventure',I.compass],['farm','Fazenda|Farm',I.wheat]];
const AD=[];function A(id,tab,parent,frame,icon,t,d,test,o){AD.push({id,tab,parent,frame,icon,t,d,test,...(o||{})})}
const hv=id=>()=>evHas(id),hva=ids=>()=>evAny(ids),HOES=['wooden','stone','iron','golden','diamond'].map(m=>I[m+'_hoe']),LOGS=TAG.logsany;
// ---- Jogo
A('start','game',null,'task',22,'Bem-vindo ao mundo|Welcome to the world','Sua jornada começa aqui|Your journey starts here',()=>true,{silent:1});
A('wood','game','start','task',7,'Lenhador|Woodcutter','Pegue um tronco de qualquer árvore|Grab a log from any tree',hva(LOGS));
A('table','game','wood','task',22,'Bancada|Workbench','Monte uma mesa de trabalho|Build a crafting table',hv(22));
A('torch','game','wood','task',B.torch,'Faça-se a luz|Let there be light','Tenha uma tocha|Own a torch',hv(B.torch));
A('chest','game','table','task',B.chest,'Armazenamento|Storage','Tenha um baú|Own a chest',hv(B.chest));
A('woodpick','game','table','task',I.wooden_pickaxe,'Primeira ferramenta|First tool','Crie uma picareta de madeira|Craft a wooden pickaxe',hv(I.wooden_pickaxe));
A('cobble','game','woodpick','task',4,'Era da Pedra|Stone Era','Colete pedregulho|Collect cobblestone',hv(4));
A('stonepick','game','cobble','task',I.stone_pickaxe,'Upgrade de pedra|Stone upgrade','Crie uma picareta de pedra|Craft a stone pickaxe',hv(I.stone_pickaxe));
A('furnace','game','cobble','task',B.furnace,'Hora de aquecer|Heat it up','Monte uma fornalha|Build a furnace',hv(B.furnace));
A('glass','game','furnace','task',19,'Cristalino|Crystal clear','Funda areia em vidro|Smelt sand into glass',hv(19));
A('iron','game','furnace','task',I.iron_ingot,'Ferro na mão|Iron in hand','Obtenha uma barra de ferro|Get an iron ingot',hv(I.iron_ingot));
A('ironarmor','game','iron','task',I.iron_chestplate,'Armadura de ferro|Iron suit','Vista uma peça de ferro|Wear an iron piece',()=>armor.some(x=>x&&IT[x].key.startsWith('iron_')));
A('ironpick','game','iron','task',I.iron_pickaxe,'Picareta de ferro|Iron pickaxe','Crie uma picareta de ferro|Craft an iron pickaxe',hv(I.iron_pickaxe));
A('bucket','game','iron','task',I.bucket,'Balde|Bucket','Crie um balde|Craft a bucket',hv(I.bucket));
A('lava','game','bucket','goal',I.lava_bucket,'Quente demais|Too hot','Encha um balde de lava|Fill a bucket with lava',hv(I.lava_bucket));
A('obsidian','game','lava','goal',24,'Água encontra lava|Water meets lava','Obtenha obsidiana|Get obsidian',hv(24));
A('dia','game','ironpick','goal',I.diamond,'Brilho azul|Blue gleam','Encontre um diamante|Find a diamond',hv(I.diamond),{xp:1});
A('diatools','game','dia','goal',I.diamond_sword,'Arsenal de diamante|Diamond arsenal','Tenha espada e picareta de diamante|Own a diamond sword and pickaxe',()=>evHas(I.diamond_sword)&&evHas(I.diamond_pickaxe));
A('diaarmor','game','dia','challenge',I.diamond_chestplate,'Cobertos de diamante|Covered in diamonds','Vista armadura de diamante completa|Wear a full diamond set',()=>armor.every(x=>x&&IT[x].key.startsWith('diamond_')));
A('sleep','game','start','task',B.bed_red,'Bons sonhos|Sweet dreams','Durma numa cama à noite|Sleep in a bed at night',()=>!!EV.flags.slept);
A('xp10','game','start','goal',I.emerald,'Aprendiz|Apprentice','Chegue ao nível 10|Reach level 10',()=>Math.floor(Math.sqrt(xp/4))>=10);
A('poplar','game','wood','goal',WS.poplar.log,'Fã de álamo|Poplar fan','Obtenha madeira de álamo|Obtain poplar wood',hva([WS.poplar.log,WS.poplar.planks,WS.poplar.slog]));
A('woods12','game','poplar','challenge',WS.cherry.log,'Todas as florestas|Every forest','Obtenha um tronco de cada madeira|Obtain a log of every wood',()=>ALLW.every(w=>evAny([WS[w].log,WS[w].slog,WS[w].wood])),{need:()=>[ALLW.filter(w=>evAny([WS[w].log,WS[w].slog,WS[w].wood])).length,ALLW.length]});
// ---- Nether
A('nth','nether',null,'task',B.netherrack,'Para o Nether|Into the Nether','Entre no Nether|Enter the Nether',()=>EV.visited.has(1),{silent:0});
A('quartz','nether','nth','task',I.quartz,'Cristal de quartzo|Quartz crystal','Obtenha quartzo|Get quartz',hv(I.quartz));
A('glowd','nether','nth','task',25,'Brilho infernal|Hellish glow','Obtenha pedra luminosa|Get glowstone',hva([25,I.glowdust]));
A('soul','nether','nth','task',B.soul_sand,'Areia de almas|Soul sand','Obtenha areia ou solo de almas|Get soul sand or soil',hva([B.soul_sand,B.soul_soil]));
A('black','nether','nth','task',B.blackstone,'Pedra escura|Dark stone','Obtenha pedra negra|Get blackstone',hv(B.blackstone));
A('fungus','nether','nth','task',B.crimson_fungus,'Fungos coloridos|Colorful fungi','Obtenha um fungo do Nether|Get a Nether fungus',hva([B.crimson_fungus,B.warped_fungus]));
A('shroom','nether','fungus','task',B.shroomlight,'Luz viva|Living light','Obtenha uma luz-cogumelo|Get a shroomlight',hv(B.shroomlight));
A('wispk','nether','nth','goal',I.blaze_rod,'Caça-fogo|Fire hunter','Derrote um fogo-fátuo|Defeat a wisp',()=>EV.killed.has('wisp'));
A('embk','nether','nth','task',I.glowdust,'Esmague a brasa|Crush the ember','Derrote uma criatura de brasa|Defeat an emberling',()=>EV.killed.has('emberling'));
A('debris','nether','nth','goal',B.ancient_debris,'Relíquia antiga|Ancient relic','Obtenha detritos antigos|Get ancient debris',hv(B.ancient_debris));
A('netherite','nether','debris','challenge',B.netherite_block,'Cobertura rara|Rare cover','Obtenha um bloco de netherite|Get a netherite block',hv(B.netherite_block));
A('cry','nether','black','goal',B.crying_obsidian,'Lágrimas de pedra|Stone tears','Obtenha obsidiana chorosa|Get crying obsidian',hv(B.crying_obsidian));
A('nbio','nether','nth','challenge',B.warped_nylium,'Turismo infernal|Hellish tourism','Visite todos os biomas do Nether|Visit every Nether biome',()=>evCnt('biomes',NBIO)>=NBIO.length,{need:()=>[evCnt('biomes',NBIO),NBIO.length]});
// ---- End
A('endr','end',null,'task',B.end_stone,'O Fim|The End','Chegue ao End|Reach the End',()=>EV.visited.has(2));
A('pearl','end','endr','task',I.ender_pearl,'Pérola misteriosa|Mysterious pearl','Obtenha uma pérola do Ender|Get an ender pearl',hv(I.ender_pearl));
A('eye','end','pearl','goal',I.ender_eye,'Olho que vê|The seeing eye','Crie um olho do Ender|Craft an eye of ender',hv(I.ender_eye));
A('purpur','end','endr','task',B.purpur_block,'Roxo real|Royal purple','Obtenha purpur|Get purpur',hva([B.purpur_block,B.purpur_pillar]));
A('chorus','end','endr','task',B.chorus_flower,'Flor estranha|Strange flower','Obtenha uma flor de córus|Get a chorus flower',hv(B.chorus_flower));
A('endrod','end','chorus','task',B.end_rod,'Bastão brilhante|Shining rod','Obtenha um bastão do End|Get an end rod',hv(B.end_rod));
A('ebricks','end','endr','task',B.end_stone_bricks,'Tijolos claros|Pale bricks','Obtenha tijolos de pedra do End|Get end stone bricks',hv(B.end_stone_bricks));
A('shulk','end','purpur','goal',B.shulker_purple,'Caixa roxa|Purple box','Obtenha uma caixa de shulker|Get a shulker box',()=>[...EV.have].some(i=>i<IB&&BL[i]&&BL[i].cont=='shulker'));
A('ebio','end','endr','challenge',B.end_stone,'Ilhas distantes|Distant islands','Visite todos os biomas do End|Visit every End biome',()=>evCnt('biomes',EBIO)>=EBIO.length,{need:()=>[evCnt('biomes',EBIO),EBIO.length]});
// ---- Aventura
A('adv','adv',null,'task',I.compass,'Aventura|Adventure','Explore e enfrente o perigo|Explore and face danger',()=>true,{silent:1});
A('hunt','adv','adv','task',I.stone_sword,'Caçador de monstros|Monster hunter','Derrote um monstro hostil|Defeat a hostile mob',()=>HOST.some(h=>EV.killed.has(h))||EV.killed.has('wisp')||EV.killed.has('emberling'));
A('bombk','adv','hunt','task',I.gunpowder,'Sem fusível|No fuse','Derrote um bomber|Defeat a bomber',()=>EV.killed.has('bomber'));
A('hunts','adv','hunt','challenge',I.diamond_sword,'Caçador completo|Full hunter','Derrote todos os monstros comuns|Defeat every common monster',()=>evCnt('killed',HOST)>=HOST.length,{need:()=>[evCnt('killed',HOST),HOST.length]});
A('shield','adv','hunt','task',I.shield,'Defesa|Defence','Tenha um escudo|Own a shield',hv(I.shield));
A('bow','adv','hunt','task',I.bow,'Distância segura|Safe distance','Tenha um arco|Own a bow',hv(I.bow));
A('tnt','adv','adv','task',23,'Cuidado, explosivo|Careful, explosive','Coloque TNT|Place TNT',()=>EV.placed.has(23));
A('portal','adv','adv','goal',B.portal,'Abra o portal|Open the portal','Acenda um portal do Nether|Light a Nether portal',()=>!!EV.flags.portal);
A('boat','adv','adv','task',I.boat_oak,'Marujo|Sailor','Navegue num barco|Ride a boat',()=>!!EV.flags.boat);
A('horse','adv','adv','task',I.saddle,'Cavaleiro|Rider','Monte num cavalo|Ride a horse',()=>!!EV.flags.ride_horse);
A('bell','adv','adv','task',B.bell,'Dlim-dlom|Ding-dong','Toque um sino|Ring a bell',()=>!!EV.flags.bell);
A('music','adv','bell','task',B.note_block,'Som e ritmo|Sound and rhythm','Toque um bloco musical ou jukebox|Play a note block or jukebox',()=>!!EV.flags.music);
A('explore','adv','adv','goal',I.map||I.compass,'Explorador|Explorer','Visite 10 biomas|Visit 10 biomes',()=>EV.biomes.size>=10,{need:()=>[Math.min(EV.biomes.size,10),10]});
A('explore2','adv','explore','challenge',B.cherry_log,'Cartógrafo de biomas|Biome cartographer','Visite 25 biomas|Visit 25 biomes',()=>EV.biomes.size>=25,{need:()=>[Math.min(EV.biomes.size,25),25]});
A('walk','adv','adv','goal',I.leather,'Andarilho|Wanderer','Ande 1000 blocos|Walk 1000 blocks',()=>ST.dist>=1000,{need:()=>[Math.min(Math.round(ST.dist),1000),1000]});
A('walk2','adv','walk','challenge',I.diamond_boots,'Maratonista|Marathoner','Ande 5000 blocos|Walk 5000 blocks',()=>ST.dist>=5000,{need:()=>[Math.min(Math.round(ST.dist),5000),5000]});
A('learn','adv','adv','task',I.bone,'Aprendendo com os erros|Learning from mistakes','Morra pela primeira vez|Die for the first time',()=>ST.deaths>=1,{hidden:1});
A('builder','adv','adv','goal',9,'Construtor|Builder','Coloque 100 blocos|Place 100 blocks',()=>ST.placed>=100,{need:()=>[Math.min(ST.placed,100),100]});
A('miner','adv','adv','goal',I.iron_pickaxe,'Minerador|Miner','Quebre 200 blocos|Break 200 blocks',()=>ST.mined>=200,{need:()=>[Math.min(ST.mined,200),200]});
// ---- Fazenda
A('farm','farm',null,'task',I.wheat,'Fazenda|Farm','Cultive, cozinhe e crie animais|Grow, cook and raise animals',()=>true,{silent:1});
A('seeds','farm','farm','task',I.seeds,'Sementes|Seeds','Obtenha sementes|Get seeds',hv(I.seeds));
A('hoe','farm','seeds','task',I.iron_hoe,'Hora de arar|Time to till','Tenha uma enxada|Own a hoe',()=>evAny(HOES));
A('plant','farm','hoe','task',B.wheat,'Plantador|Planter','Plante trigo|Plant wheat',()=>EV.placed.has(B.wheat));
A('wheat','farm','plant','task',I.wheat,'Colheita|Harvest','Colha trigo|Harvest wheat',hv(I.wheat));
A('bread','farm','wheat','task',I.bread,'Pão quentinho|Fresh bread','Faça pão|Make bread',hv(I.bread));
A('bonem','farm','plant','task',I.bone_meal,'Crescimento rápido|Fast growth','Use farinha de osso|Use bone meal',()=>!!EV.flags.bonemeal);
A('compost','farm','farm','task',B.composter,'Reciclagem|Recycling','Use uma composteira|Use a composter',()=>!!EV.flags.compost);
A('carrot','farm','farm','task',I.carrot,'Laranja crocante|Crunchy orange','Obtenha uma cenoura|Get a carrot',hva([I.carrot,I.golden_carrot]));
A('potato','farm','farm','task',I.potato,'Batatinha|Little potato','Obtenha uma batata|Get a potato',hva([I.potato,I.baked_potato]));
A('cooked','farm','farm','task',I.cooked_beef,'Cozinheiro|Cook','Coma algo cozido|Eat something cooked',()=>[I.cooked_beef,I.cooked_porkchop,I.cooked_chicken,I.cooked_mutton,I.cooked_cod,I.cooked_salmon,I.baked_potato,I.bread].some(i=>EV.ate.has(i)));
A('diet','farm','cooked','challenge',I.golden_apple,'Dieta variada|Varied diet','Coma 10 alimentos diferentes|Eat 10 different foods',()=>EV.ate.size>=10,{need:()=>[Math.min(EV.ate.size,10),10]});
A('rancher','farm','farm','goal',I.beef,'Pecuarista|Rancher','Abata porco, vaca, ovelha e galinha|Slay a pig, cow, sheep and chicken',()=>evCnt('killed',ANIMALS)>=4,{need:()=>[evCnt('killed',ANIMALS),4]});
A('berries','farm','farm','task',I.berries,'Frutas silvestres|Wild berries','Colha frutas silvestres|Gather wild berries',hv(I.berries));
A('sugar','farm','farm','task',I.sugar,'Doçura|Sweetness','Obtenha açúcar|Get sugar',hv(I.sugar));
let ADL=null,advTab=0,advHover=null;const advPan={x:0,y:0},TOASTS=[];
const advT=s=>{const p=s.split('|');return OPT.lang=='en'?p[1]:p[0]};
function advLayout(){const L={};for(const t of ADVT){const nodes=AD.filter(a=>a.tab==t[0]),kids={};nodes.forEach(a=>{(kids[a.parent||'']=kids[a.parent||'']||[]).push(a)});let row=0;
 const place=(a,d)=>{const ch=kids[a.id]||[];if(!ch.length){L[a.id]={x:d,y:row++};return}const ys=[];ch.forEach(c=>{place(c,d+1);ys.push(L[c.id].y)});L[a.id]={x:d,y:(ys[0]+ys[ys.length-1])/2}};(kids['']||[]).forEach(r=>place(r,0));L['#'+t[0]]=row}return L}
function toast(a){TOASTS.push({a,t:performance.now()});if(TOASTS.length>4)TOASTS.shift()}
const FRC={task:['#9a9a9a',TL=>TL('Advancement made!','Avanço feito!')],goal:['#e6c445',TL=>TL('Goal reached!','Objetivo alcançado!')],challenge:['#b56bff',TL=>TL('Challenge complete!','Desafio concluído!')]};
function drawToasts(g,now){const s=GS(),gw=W/s;g.save();g.setTransform(s,0,0,s,0,0);g.imageSmoothingEnabled=false;
 for(let i=TOASTS.length-1;i>=0;i--)if(now-TOASTS[i].t>5400)TOASTS.splice(i,1);
 TOASTS.forEach((o,i)=>{const dt=now-o.t,sl=dt<350?1-dt/350:dt>5000?(dt-5000)/400:0,x=gw-160+sl*170,y=4+i*34,fr=FRC[o.a.frame];g.globalAlpha=1;g.fillStyle='#000';g.fillRect(x,y,156,30);g.fillStyle='#202020';g.fillRect(x+1,y+1,154,28);g.strokeStyle=fr[0];g.lineWidth=1;g.strokeRect(x+1.5,y+1.5,153,27);
  icon(o.a.icon,x+7,y+7,16);mtx(g,fr[1]((en,pt)=>OPT.lang=='en'?en:pt),x+30,y+11,fr[0],null,8);mtx(g,advT(o.a.t),x+30,y+23,'#fff',null,8)});g.restore()}
function advTick(){for(const s of inv)if(s)EV.have.add(s.id);for(const a of armor)if(a)EV.have.add(a);EV.visited.add(dim);const c=chunkAt(P.x,P.z);if(c)EV.biomes.add(c.bio[(Math.floor(P.x)&15)+(Math.floor(P.z)&15)*16]);
 if(P.ride)EV.flags[P.ride.t=='boat'?'boat':'ride_'+P.ride.t]=1;
 for(const a of AD)if(!ADVD[a.id]&&a.test()){ADVD[a.id]=Date.now();if(!a.silent){xp+=({task:3,goal:10,challenge:50})[a.frame];toast(a);beep(784,.15,'sine');beep(1047,.3,'sine');msg('§e★ '+advT(a.t)+' — '+FRC[a.frame][1]((en,pt)=>OPT.lang=='en'?en:pt))}}}
let advT_=0;
function statsTick(dt){ST.time+=dt;ST.dist+=Math.hypot(P.vx,P.vz)*dt;advT_+=dt;if(advT_>1){advT_=0;advTick()}}
{const _u=useItem;useItem=function(){const s=inv[sel],id=s&&s.id,n=s&&s.n;_u();const s2=inv[sel];if(id&&IT[id]&&IT[id].food&&gm==0&&(!s2||s2.id!=id||s2.n<n))EV.ate.add(id)};
 const _sb=sleepBed;sleepBed=function(t){const b=tod;_sb(t);if(dim==0&&tod!=b)EV.flags.slept=1};
 const _tp=tryPortal;tryPortal=function(x,y,z){const r=_tp(x,y,z);if(r)EV.flags.portal=1;return r};
 const _bu=blockUse;blockUse=function(t,b,s,mt){const r=_bu(t,b,s,mt);if(r){if(b.bell)EV.flags.bell=1;if(b.juke||b.note)EV.flags.music=1;if(b.composter)EV.flags.compost=1}return r};
 const _bm=boneMeal;boneMeal=function(t){const r=_bm(t);if(r)EV.flags.bonemeal=1;return r}}
let asT=0,lastSaveN=-1;function autosave(dt){if(!WORLD)return;asT+=dt;if(asT>25){asT=0;const n=ST.mined+ST.placed;if(n!=lastSaveN){lastSaveN=n;saveWorld(true)}}}
{const _bb=breakBlock;breakBlock=function(a,b,c,d){ST.mined++;EV.mined.add(getBlock(a,b,c));sfx('break');return _bb(a,b,c,d)};const _ap=afterPlace;afterPlace=function(a,b,c,d,e){ST.placed++;EV.placed.add(d);sfx('place');return _ap(a,b,c,d,e)};
 const _hp=hurtP;hurtP=function(a,b,c){const h=P.hp;_hp(a,b,c);if(P.hp<h)sfx('hurt')};const _fm=finishMob;finishMob=function(m){ST.kills++;EV.killed.add(m.t);return _fm(m)};const _ex2=explode;explode=function(a,b,c,d,e,f){sfx('explode');return _ex2(a,b,c,d,e,f)};
 const _die=die;die=function(){ST.deaths++;_die();if(WORLD&&WORLD.mode==1){hardDead=true;msg(TL('Hardcore: your world will be deleted.','Hardcore: seu mundo será apagado.'))}};
 const _rs=respawn;respawn=function(){if(hardDead){hardDead=false;deleteWorld(WORLD.id);goTitle(false);return}_rs()};
 const _cmd=cmd;cmd=function(s){s=(s||'').trim();if(s&&s[0]=='/'&&WORLD&&!WORLD.cheats){const c=s.slice(1).split(/\s+/)[0].toLowerCase();if(!['help','?','seed','save','skin','pack','texturas','view','rd','fov','sens','biome','list','say','me'].includes(c)){msg(TL('Commands are disabled in this world.','Comandos desativados neste mundo (Permitir comandos: OFF).'));return}}_cmd(s)}}
/* --- mundos salvos --- */
const loadWorlds=()=>{try{return JSON.parse(lsh.getItem('mcjs_worlds'))||[]}catch(e){return[]}};
const saveWorlds=a=>{try{lsh.setItem('mcjs_worlds',JSON.stringify(a))}catch(e){}};
function saveWorld(quiet){if(!WORLD||WORLD.mp)return;try{const o={v:4,seed:SEED,tod,dim,xp,gm,pos:[P.x,P.y,P.z],inv,armor,sp:SP,hp:P.hp,food:P.food,weather,st:ST,adv:ADVD,ev:evSave(),por:PORTALS,
 dims:DIMS.map(D=>({mods:[...D.mods].map(([k,m])=>[k,[...m]]),conts:[...D.conts]}))};
 lsh.setItem('mcjs_ws_'+WORLD.id,JSON.stringify(o));const ws=loadWorlds(),i=ws.findIndex(w=>w.id==WORLD.id);WORLD.played=Date.now();if(i>=0)ws[i]=WORLD;else ws.push(WORLD);saveWorlds(ws);if(!quiet)msg(TL('World saved','Mundo salvo'))}catch(e){msg(TL('Save failed (storage full?)','Falha ao salvar (armazenamento cheio?)'))}}
function applySave(o){DIMS.forEach((D,i)=>{D.mods=new Map(o.dims[i].mods.map(([k,m])=>[k,new Map(m)]));D.conts=new Map(o.dims[i].conts)});
 dim=o.dim;chunks=DIMS[dim].chunks;mods=DIMS[dim].mods;conts=DIMS[dim].conts;RSS=DIMS[dim].rss;FLQ=DIMS[dim].flq;TKS=DIMS[dim].tks;lightReset();
 tod=o.tod;xp=o.xp;SP=o.sp;inv.fill(null);o.inv.forEach((s,i)=>inv[i]=s);o.armor.forEach((a,i)=>armor[i]=a);[P.x,P.y,P.z]=o.pos;P.hp=o.hp;P.food=o.food;weather=o.weather||0;
 Object.assign(ST,o.st||{});for(const k in o.adv||{})ADVD[k]=1;evLoad(o.ev);PORTALS.forEach((a,i)=>{a.length=0;((o.por&&o.por[i])||[]).forEach(q=>a.push(q))});spawned=true}
function loadWorld(){if(!WORLD)return;try{const o=JSON.parse(lsh.getItem('mcjs_ws_'+WORLD.id));if(!o){msg(TL('No save found','Nenhum save'));return}for(const D of DIMS){for(const c of D.chunks.values()){freeMesh(c.mo);freeMesh(c.mt)}D.chunks.clear();D.rss.clear();D.flq.clear();D.tks.clear()}applySave(o);mobs.length=0;msg(TL('World loaded','Mundo carregado'))}catch(e){msg('Falha ao carregar')}}
function deleteWorld(id){saveWorlds(loadWorlds().filter(w=>w.id!=id));try{lsh.removeItem('mcjs_ws_'+id)}catch(e){}}
function findSpawn(){SP=null;if(WTYPE==1&&FLAT){SP=[.5,FLAT.vd?52:FLAT.hi+2,.5];[P.x,P.y,P.z]=SP;P.peak=P.y;return}for(let r=0;r<900&&!SP;r+=6)for(let a=0;a<(r?8:1)&&!SP;a++){const x=Math.round(Math.cos(a*.785)*r),z=Math.round(Math.sin(a*.785)*r),[h,b]=col(x,z);if(h>SEA+1&&b!=0&&b!=5&&b!=6)SP=[x+.5,h+2,z+.5]}if(!SP)SP=[.5,SEA+4,.5];[P.x,P.y,P.z]=SP}
function resetWorldState(){for(const D of DIMS){for(const c of D.chunks.values()){freeMesh(c.mo);freeMesh(c.mt)}D.chunks.clear();D.mods.clear();D.conts.clear();D.rss.clear();D.flq.clear();D.tks.clear()}
 dim=0;chunks=DIMS[0].chunks;mods=DIMS[0].mods;conts=DIMS[0].conts;RSS=DIMS[0].rss;FLQ=DIMS[0].flq;TKS=DIMS[0].tks;lightReset();
 mobs.length=0;items.length=0;parts.length=0;tnts.length=0;arrows.length=0;signs.clear();frames.clear();ENDER.s.fill(null);inv.fill(null);armor.fill(0);xp=0;weather=0;tod=.3;lightning=0;
 P.hp=20;P.food=20;P.air=10;P.fx={};P.fly=false;P.vx=P.vy=P.vz=0;P.mine=null;P.ride=null;dead=false;pend=null;initMobs=false;sel=0;view=0;hardDead=false;
 Object.assign(ST,{mined:0,placed:0,kills:0,deaths:0,dist:0,time:0});for(const k in ADVD)delete ADVD[k];evReset();PORTALS.forEach(a=>a.length=0);FALLERS.length=0;findSpawn();spawned=false}
function startWorld(w){WORLD=w;SEED=w.seed;WTYPE=w.wtype||0;FLAT=WTYPE==1?flatBuild(w.flat||flatLegacy()):null;resetWorldState();Object.assign(RULES,DEFRULES,w.rules||{});diff=w.mode==1?3:w.diff;peace=diff==0;gm=w.mode==2?1:0;
 let sv=null;try{sv=JSON.parse(lsh.getItem('mcjs_ws_'+w.id))}catch(e){}
if(sv){applySave(sv);gm=sv.gm!=null?sv.gm:gm}else if(gm!=1&&w.bonus){addInv(I.wooden_pickaxe,1);addInv(9,16);addInv(I.bread,8)}
 started=true;screen='none';scrStack.length=0;RD=OPT.rd;applyOpts();hc.requestPointerLock();saveNow()}
function goTitle(save){if(!LSOK&&save&&WORLD&&!WORLD.mp)exportWorld();hostStop();netDisconnect();if(save&&WORLD&&!WORLD.mp)saveWorld(true);started=false;WORLD=null;screen='title';scrStack.length=0;focus=null;document.exitPointerLock();SEED=DEMO_SEED;WTYPE=0;FLAT=null;resetWorldState();Object.assign(RULES,DEFRULES);RD=3;gm=1;peace=true;diff=0}
function panoUpdate(dt){if(!spawned)return;P.yaw-=dt*.045;P.pitch=-.16;const gy=groundY(P.x,P.z);P.y=Math.max(SEA+5,(gy>0?gy:SEA+3)+9);P.vx=P.vy=P.vz=0}
const parseSeed=s=>{s=s.trim();if(!s)return(Math.random()*4294967296)|0;if(/^-?\d+$/.test(s))return(+s)|0;let h=0;for(const ch of s)h=(Math.imul(31,h)+ch.charCodeAt(0))|0;return h};
let CW={name:'New World',mode:0,diff:2,cheats:false,seed:'',wtype:0,bonus:0,rules:{...DEFRULES},tab:0};
function createWorld(){const ws=loadWorlds(),name=CW.name.trim()||'New World',names=new Set(ws.map(w=>w.name));let nm=name,i=1;while(names.has(nm))nm=name+' ('+(i++)+')';
 const w={id:Date.now().toString(36)+(Math.random()*1e4|0),name:nm,seed:parseSeed(CW.seed),mode:CW.mode,diff:CW.mode==1?3:CW.diff,cheats:CW.mode==1?false:CW.cheats,wtype:CW.wtype,flat:CW.wtype==1?flatClone(CW.flat):null,bonus:CW.bonus,rules:{...CW.rules},created:Date.now(),played:Date.now(),ver:'MineJS 3.0'};
 ws.push(w);saveWorlds(ws);startWorld(w)}
/* --- navegação --- */
function go(s){scrStack.push(screen);screen=s;focus=null;scrollY=0}
function menuBack(){if(screen=='pause'){resumeGame();return}if(scrStack.length){screen=scrStack.pop();focus=null;scrollY=0;saveOpts()}else if(started)resumeGame()}
function openPause(){saveNow();screen='pause';scrStack.length=0;mouse.l=mouse.r=false;focus=null}
function resumeGame(){screen='none';scrStack.length=0;saveOpts();hc.requestPointerLock()}
/* --- widgets --- */
const GS=()=>OPT.gui||Math.max(1,Math.min(4,Math.floor(Math.min(W/320,HH/240))));
function mtx(g,s,x,y,col,al,sz){g.font='bold '+((sz||9)*(OPT.bigtext?1.15:1))+'px "Courier New",monospace';g.textAlign=al||'left';g.textBaseline='alphabetic';g.fillStyle='#262626';g.fillText(s,x+1,y+1);g.fillStyle=col||'#fff';g.fillText(s,x,y)}
function nine(g,im,x,y,w,h){const b=3,sw=im.width,sh=im.height;g.drawImage(im,0,0,b,b,x,y,b,b);g.drawImage(im,sw-b,0,b,b,x+w-b,y,b,b);g.drawImage(im,0,sh-b,b,b,x,y+h-b,b,b);g.drawImage(im,sw-b,sh-b,b,b,x+w-b,y+h-b,b,b);
 g.drawImage(im,b,0,sw-2*b,b,x+b,y,w-2*b,b);g.drawImage(im,b,sh-b,sw-2*b,b,x+b,y+h-b,w-2*b,b);g.drawImage(im,0,b,b,sh-2*b,x,y+b,b,h-2*b);g.drawImage(im,sw-b,b,b,sh-2*b,x+w-b,y+b,b,h-2*b);g.drawImage(im,b,b,sw-2*b,sh-2*b,x+b,y+b,w-2*b,h-2*b)}
function drawBtnBox(g,x,y,w,h,hv,dis){const im=dis?GUI.bd:hv?GUI.bh:GUI.bn;
 if(im){nine(g,im,x,y,w,h);return}
 g.fillStyle='#000';g.fillRect(x,y,w,h);g.fillStyle=dis?'#4a4a4a':hv?'#7d7d92':'#6b6b6b';g.fillRect(x+1,y+1,w-2,h-2);g.fillStyle=dis?'#5a5a5a':'#a9a9a9';g.fillRect(x+1,y+1,w-2,1);g.fillRect(x+1,y+1,1,h-2);g.fillStyle='#363636';g.fillRect(x+1,y+h-2,w-2,1);g.fillRect(x+w-2,y+1,1,h-2);
 if(hv&&!dis){g.strokeStyle='#fff';g.lineWidth=1;g.strokeRect(x+.5,y+.5,w-1,h-1)}}
const inB=(x,y,w,h)=>{const mx=UI.mx/gs,my=UI.my/gs;return mx>=x&&mx<x+w&&my>=y&&my<y+h};
function wBtn(g,x,y,w,label,fn,o){o=o||{};const h=o.h||20,dis=o.dis,hv=!dis&&inB(x,y,w,h);MW.push({k:'b',x,y,w,h,fn,dis});drawBtnBox(g,x,y,w,h,hv,dis);if(label)mtx(g,label,x+w/2,y+h/2+3,dis?'#a0a0a0':hv?'#ffffa0':'#fff','center');return hv}
function wSlider(g,x,y,w,label,v,set,fmt){const h=20,hv=inB(x,y,w,h)||(drag&&drag.x==x&&drag.y==y);MW.push({k:'s',x,y,w,h,set});
 g.fillStyle='#000';g.fillRect(x,y,w,h);g.fillStyle='#333';g.fillRect(x+1,y+1,w-2,h-2);g.fillStyle='#1c1c1c';g.fillRect(x+1,y+h-2,w-2,1);
 const hx=x+v*(w-8);drawBtnBox(g,hx,y,8,h,hv,false);mtx(g,label+': '+fmt(),x+w/2,y+h/2+3,hv?'#ffffa0':'#fff','center')}
function wText(g,x,y,w,get,set,ph,max){const h=20,f=focus&&focus.x==x&&focus.y==y;MW.push({k:'t',x,y,w,h,get,set,max});g.fillStyle=f?'#fff':'#a0a0a0';g.fillRect(x,y,w,h);g.fillStyle='#000';g.fillRect(x+1,y+1,w-2,h-2);
 const v=get();if(v||f)mtx(g,v+(f&&Math.floor(performance.now()/450)%2?'_':''),x+4,y+h/2+3,'#fff','left');else mtx(g,ph||'',x+4,y+h/2+3,'#777','left')}
const wTog=(g,x,y,w,label,key,after)=>wBtn(g,x,y,w,label+': '+(OPT[key]?TL('ON','LIGA'):TL('OFF','DESL')),()=>{OPT[key]=OPT[key]?0:1;if(after)after();saveOpts()});
const wCyc=(g,x,y,w,label,list,get,set)=>wBtn(g,x,y,w,label+': '+list[get()],()=>{set((get()+1)%list.length);saveOpts()});
const wDone=(g,gw,gh,lbl)=>wBtn(g,gw/2-100,gh-28,200,lbl||TL('Done','Concluído'),menuBack);
function dragMove(){if(drag&&drag.k=='p'){advPan.x+=(UI.mx-drag.lx)/gs;advPan.y+=(UI.my-drag.ly)/gs;drag.lx=UI.mx;drag.ly=UI.my;return}if(!drag||drag.k!='s')return;drag.set(Math.max(0,Math.min(1,(UI.mx/gs-drag.x-4)/(drag.w-8))))}
function menuClick(px,py,btn){audioOK=true;if(btn!=0)return;const x=px/gs,y=py/gs;focus=null;
 for(let i=MW.length-1;i>=0;i--){const w=MW[i];if(x>=w.x&&x<w.x+w.w&&y>=w.y&&y<w.y+w.h){if(w.k=='b'){if(!w.dis){sfx('click');w.fn()}}else if(w.k=='s'){drag=w;dragMove()}else if(w.k=='t')focus=w;else if(w.k=='r')w.fn(x,y);else if(w.k=='p')drag={k:'p',lx:UI.mx,ly:UI.my};return}}}
function menuWheel(e){if(screen=='adv'){advPan.y-=Math.sign(e.deltaY)*20;return}scrollY=Math.max(0,Math.min(scrollMax,scrollY+Math.sign(e.deltaY)*20))}
function menuKey(ev){audioOK=true;const c=ev.code;
 if(binding){ev.preventDefault();if(c!='Escape'){BINDS[binding]=c;rebuildBinds()}binding=null;return}
 if(focus&&focus.k=='t'){if(c=='Backspace'){focus.set(focus.get().slice(0,-1));ev.preventDefault();return}if(c=='Enter'||c=='Escape'){focus=null;return}
  if(ev.key&&ev.key.length==1&&!ev.ctrlKey&&focus.get().length<(focus.max||32)){focus.set(focus.get()+ev.key);ev.preventDefault()}return}
 if(c=='Escape'){ev.preventDefault();if(screen=='title')return;menuBack()}
 else if(c=='Enter'&&screen=='select'&&selWorld)playSelected()}
/* --- visual: logo, fundo, miniaturas --- */
const LOGO={M:['10001','11011','10101','10001','10001','10001','10001'],I:['11111','00100','00100','00100','00100','00100','11111'],N:['10001','11001','10101','10011','10001','10001','10001'],E:['11111','10000','11110','10000','10000','10000','11111'],J:['00111','00010','00010','00010','00010','10010','01100'],S:['01111','10000','10000','01110','00001','00001','11110']};
const SPLASH=['Feito em JavaScript!','Agora com álamo!','Sem instalação!','Cole no console!','100% procedural!','Tente /rd 4!','Luz estilo bloco!','Tem Nether e End!','Aperte K para skin!','Menus que funcionam!'];
function drawLogo(g,cx,y){const s=5,txt_='MINEJS',x0=cx-Math.floor(txt_.length*6*s/2)+2;
 for(let li=0;li<txt_.length;li++){const bm=LOGO[txt_[li]];for(let r=0;r<7;r++)for(let c=0;c<5;c++)if(bm[r][c]=='1'){const px=x0+li*6*s+c*s,py=y+r*s,n=((li*7+r*13+c*5)%5)*5;
  g.fillStyle='rgba(0,0,0,.45)';g.fillRect(px+2,py+2,s,s);g.fillStyle=`rgb(${190-r*9+n},${190-r*9+n},${196-r*9+n})`;g.fillRect(px,py,s,s);g.fillStyle='rgba(255,255,255,.35)';g.fillRect(px,py,s,1);g.fillRect(px,py,1,s);g.fillStyle='rgba(0,0,0,.35)';g.fillRect(px,py+s-1,s,1);g.fillRect(px+s-1,py,1,s)}}
 mtx(g,'~ '+TL('BROWSER EDITION','EDIÇÃO NAVEGADOR')+' ~',cx,y+7*s+12,'#ffaa33','center',9)}
function drawSplash(g,cx,y,now){g.save();g.translate(cx+84,y+30);g.rotate(-.35);const sc=1+Math.abs(Math.sin(now/300))*.06;g.scale(sc,sc);mtx(g,SPLASH[splashI],0,0,'#ffff55','center',9);g.restore()}
function bgFor(g,gw,gh){if(GUI.pano&&!started){const im=GUI.pano,sc=Math.max(gw/im.width*1.3,gh/im.height*1.3),w=im.width*sc,h=im.height*sc,off=(performance.now()/90)%Math.max(1,w-gw);g.drawImage(im,-off,(gh-h)/2,w,h);g.fillStyle='rgba(0,0,0,.35)';g.fillRect(0,0,gw,gh);return}
 if(GUI.optbg&&!started&&screen!='title'){if(GUI.optbg!==bgSrc){bgSrc=GUI.optbg;bgPat=null}if(!bgPat){const c=document.createElement('canvas');c.width=c.height=32;const k=c.getContext('2d');k.imageSmoothingEnabled=false;k.drawImage(GUI.optbg,0,0,32,32);bgPat=g.createPattern(c,'repeat')}
  g.fillStyle=bgPat;g.fillRect(0,0,gw,gh);g.fillStyle='rgba(0,0,0,.6)';g.fillRect(0,0,gw,gh);return}
 g.fillStyle=started?'rgba(8,8,12,.55)':'rgba(0,0,0,.42)';g.fillRect(0,0,gw,gh)}
function thumb(w){if(THUMBS[w.id])return THUMBS[w.id];const c=document.createElement('canvas');c.width=c.height=32;const g=c.getContext('2d');let h=w.seed|0;const r=()=>{h=Math.imul(h^(h>>>15),0x2c1b3c6d);h^=h>>>12;return((h>>>0)%1000)/1000};
 g.fillStyle='#6fa6e8';g.fillRect(0,0,32,20);g.fillStyle='#fff';for(let i=0;i<3;i++)g.fillRect(r()*26,r()*10,6,2);g.fillStyle=['#5a9b3a','#c9b66b','#7a8f9a','#3f7f3a'][(r()*4)|0];g.fillRect(0,18,32,14);g.fillStyle='#6b4a2a';g.fillRect(0,25,32,7);
 const tx=6+r()*18|0;g.fillStyle='#4a3520';g.fillRect(tx,11,3,8);g.fillStyle='#2f7a2f';g.fillRect(tx-3,6,9,6);THUMBS[w.id]=c;return c}
/* --- telas --- */
const SCR={};
SCR.title=(g,gw,gh,now)=>{const cx=gw/2,y0=Math.floor(gh/4)+8;drawLogo(g,cx,22);drawSplash(g,cx,22,now);
 wBtn(g,cx-100,y0+32,200,TL('Singleplayer','Um jogador'),()=>{selWorld=null;go('select')});wBtn(g,cx-100,y0+56,200,TL('Multiplayer','Multijogador'),()=>{SERVERS.forEach((s,i)=>pingServer(i));go('mp')});
 wBtn(g,cx-100,y0+80,200,TL('Skins & Textures','Skins e texturas'),()=>go('resource'));
 wBtn(g,cx-34,y0+104,20,'',()=>go('lang'));mtx(g,'A',cx-24,y0+118,'#fff','center');
 wBtn(g,cx-10,y0+104,20,'',()=>go('skin'));{const k=skinCv.width/64;g.drawImage(skinCv,8*k,8*k,8*k,8*k,cx-6,y0+108,12,12)}
 wBtn(g,cx+14,y0+104,20,'',()=>go('access'));mtx(g,'+',cx+24,y0+118,'#fff','center');
 wBtn(g,cx-100,y0+128,98,TL('Options...','Opções...'),()=>go('options'));wBtn(g,cx+2,y0+128,98,TL('Quit Game','Sair do jogo'),()=>{window.__mcStop&&window.__mcStop()});
 mtx(g,'MineJS 3.0',4,gh-4,'#fff','left',8);mtx(g,TL('Fan project. Not affiliated with Mojang or Microsoft.','Projeto de fã. Sem afiliação com Mojang/Microsoft.'),gw-4,gh-4,'#ddd','right',8)};
function playSelected(){const w=loadWorlds().find(x=>x.id==selWorld);if(w)startWorld(w)}
SCR.select=(g,gw,gh)=>{const ws=loadWorlds().filter(w=>w.name.toLowerCase().includes(srch.toLowerCase())).sort((a,b)=>b.played-a.played);
 mtx(g,TL('Select World','Selecionar mundo'),gw/2,14,'#fff','center');wText(g,gw/2-130,20,260,()=>srch,v=>{srch=v},TL('Search...','Pesquisar...'));
 const ly=48,lh=gh-48-58;g.fillStyle='rgba(0,0,0,.4)';g.fillRect(0,ly,gw,lh);g.fillStyle='rgba(255,255,255,.35)';g.fillRect(0,ly,gw,1);g.fillRect(0,ly+lh,gw,1);
 scrollMax=Math.max(0,ws.length*36-lh+8);g.save();g.beginPath();g.rect(0,ly,gw,lh);g.clip();
 if(!ws.length)mtx(g,TL('No worlds yet. Create one!','Nenhum mundo ainda. Crie um!'),gw/2,ly+lh/2,'#aaa','center');
 ws.forEach((w,i)=>{const x=gw/2-140,y=ly+4+i*36-scrollY;if(y>ly+lh||y<ly-36)return;if(selWorld==w.id){g.strokeStyle='#fff';g.lineWidth=1;g.strokeRect(x-1.5,y-1.5,283,35)}
  g.drawImage(thumb(w),x,y,32,32);mtx(g,w.name,x+36,y+8,'#fff');mtx(g,w.name+' ('+new Date(w.created).toLocaleString()+')',x+36,y+18,'#8a8a8a',null,8);
  let cx2=x+36;const seg=(t,c)=>{mtx(g,t,cx2,y+28,c,null,8);cx2+=g.measureText(t).width+1};
  if(w.mode==1)seg('Hardcore','#ff4444');else seg(w.mode==2?TL('Creative Mode','Modo Criativo'):TL('Survival Mode','Modo Sobrevivência'),'#8a8a8a');if(w.cheats)seg(TL(', Commands',', Comandos'),'#8a8a8a');if(w.wtype==1)seg(TL(', Superflat',', Plano'),'#ffff55');seg(', Version: '+w.ver,'#8a8a8a');
  MW.push({k:'r',x:x,y:Math.max(y,ly),w:280,h:34,fn:(mx,my)=>{if(my<ly||my>ly+lh)return;const t=performance.now();if(lastRow&&lastRow.id==w.id&&t-lastRow.t<400){selWorld=w.id;playSelected()}selWorld=w.id;lastRow={id:w.id,t}}})});
 g.restore();const has=!!selWorld&&ws.some(w=>w.id==selWorld),W_=ws.find(w=>w.id==selWorld);
 wBtn(g,gw/2-154,gh-52,150,TL('Play Selected World','Jogar mundo selecionado'),playSelected,{dis:!has});wBtn(g,gw/2+4,gh-52,150,TL('Create New World','Criar novo mundo'),()=>{CW={name:'New World',mode:0,diff:2,cheats:false,seed:'',wtype:0,bonus:0,rules:{...DEFRULES},tab:0};go('create')});
 wBtn(g,gw/2-154,gh-28,72,TL('Edit','Editar'),()=>{const n=prompt(TL('World name','Nome do mundo'),W_.name);if(n){const a=loadWorlds(),w=a.find(x=>x.id==W_.id);w.name=n;saveWorlds(a)}},{dis:!has});
 wBtn(g,gw/2-76,gh-28,72,TL('Delete','Excluir'),()=>{CONFIRM={msg:TL('Delete this world forever?','Excluir este mundo para sempre?'),yes:()=>{deleteWorld(W_.id);selWorld=null}};go('confirm')},{dis:!has});
 wBtn(g,gw/2+4,gh-28,72,TL('Re-Create','Recriar'),()=>{CW={name:W_.name,mode:W_.mode,diff:W_.diff,cheats:W_.cheats,seed:String(W_.seed),wtype:W_.wtype||0,flat:W_.flat?flatClone(W_.flat):null,bonus:0,rules:{...DEFRULES,...(W_.rules||{})},tab:0};go('create')},{dis:!has});
 wBtn(g,gw/2+82,gh-28,72,TL('Back','Voltar'),menuBack)};
SCR.confirm=(g,gw,gh)=>{mtx(g,CONFIRM?CONFIRM.msg:'',gw/2,gh/2-20,'#fff','center');wBtn(g,gw/2-102,gh/2,100,TL('Yes','Sim'),()=>{CONFIRM&&CONFIRM.yes();CONFIRM=null;menuBack()});wBtn(g,gw/2+2,gh/2,100,TL('No','Não'),menuBack)};
SCR.create=(g,gw,gh)=>{const cx=gw/2,x=cx-105,tabs=[TL('Game','Jogo'),TL('World','Mundo'),TL('More','Mais')];
 tabs.forEach((t,i)=>{const bx=cx-155+i*104;wBtn(g,bx,8,100,t,()=>{CW.tab=i;focus=null},{h:22});if(CW.tab==i){g.fillStyle='#fff';g.fillRect(bx+2,28,96,2)}});
 if(CW.tab==0){mtx(g,TL('World Name','Nome do mundo'),x,56,'#bbb');wText(g,x,60,210,()=>CW.name,v=>{CW.name=v},'',32);
  wBtn(g,x,92,210,TL('Game Mode','Modo de jogo')+': '+[TL('Survival','Sobrevivência'),'Hardcore',TL('Creative','Criativo')][CW.mode],()=>{CW.mode=(CW.mode+1)%3;if(CW.mode==2)CW.cheats=true;if(CW.mode==1){CW.diff=3;CW.cheats=false}});
  wBtn(g,x,116,210,TL('Difficulty','Dificuldade')+': '+[TL('Peaceful','Pacífico'),TL('Easy','Fácil'),'Normal',TL('Hard','Difícil')][CW.mode==1?3:CW.diff],()=>{if(CW.mode!=1)CW.diff=(CW.diff+1)%4},{dis:CW.mode==1});
  wBtn(g,x,140,210,TL('Allow Commands','Permitir comandos')+': '+(CW.cheats?TL('ON','LIGA'):TL('OFF','DESL')),()=>{if(CW.mode!=1)CW.cheats=!CW.cheats},{dis:CW.mode==1});
  mtx(g,[TL('Search for resources, craft, fight and survive.','Procure recursos, crie, lute e sobreviva.'),TL('Same as survival, but one life only!','Como sobrevivência, mas com uma só vida!'),TL('Unlimited resources, free flying.','Recursos infinitos e voo livre.')][CW.mode],cx,176,'#999','center',8)}
 else if(CW.tab==1){mtx(g,TL('Seed for the World Generator','Semente do gerador de mundo'),x,56,'#bbb');wText(g,x,60,210,()=>CW.seed,v=>{CW.seed=v},TL('Leave blank for a random seed','Deixe vazio para aleatória'),24);
  wBtn(g,x,92,210,TL('World Type','Tipo de mundo')+': '+[TL('Default','Padrão'),TL('Superflat','Plano')][CW.wtype],()=>{CW.wtype=(CW.wtype+1)%2});
  wBtn(g,x,116,210,TL('Bonus Chest','Baú bônus')+': '+(CW.bonus?TL('ON','LIGA'):TL('OFF','DESL')),()=>{CW.bonus=CW.bonus?0:1});
  wBtn(g,x,140,210,TL('Customize...','Personalizar...'),()=>{CW.flat=CW.flat||flatPresetCfg(0);FLBAK=flatClone(CW.flat);FLSEL=CW.flat.layers.length-1;FLTAB=0;go('flat')},{dis:CW.wtype!=1})}
 else{wBtn(g,x,60,210,TL('Game Rules...','Regras do jogo...'),()=>go('rules'));wBtn(g,x,92,210,TL('Data Packs...','Pacotes de dados...'),()=>{},{dis:1});wBtn(g,x,116,210,TL('Experiments...','Experimentos...'),()=>{},{dis:1})}
 wBtn(g,cx-154,gh-28,150,TL('Create New World','Criar novo mundo'),createWorld);wBtn(g,cx+4,gh-28,150,TL('Cancel','Cancelar'),menuBack)};
SCR.rules=(g,gw,gh)=>{mtx(g,TL('Game Rules','Regras do jogo'),gw/2,16,'#fff','center');const names={keepInventory:TL('Keep Inventory','Manter inventário'),doDaylightCycle:TL('Daylight Cycle','Ciclo do dia'),mobGriefing:TL('Mob Griefing','Mobs destroem blocos'),doMobSpawning:TL('Mob Spawning','Surgimento de mobs'),doWeatherCycle:TL('Weather Cycle','Ciclo do clima'),fallDamage:TL('Fall Damage','Dano de queda')};
 Object.keys(names).forEach((k,i)=>wBtn(g,gw/2-100,36+i*24,200,names[k]+': '+(CW.rules[k]?TL('ON','LIGA'):TL('OFF','DESL')),()=>{CW.rules[k]=CW.rules[k]?0:1}));wDone(g,gw,gh)};

/* ================= SUPERPLANO: predefinições, compilação, lagos e telas ================= */
let FLSEL=0,FLTAB=0,FLBAK=null,FLPICK=0,FLSRCH='',FLPOOL=null,FLPQ=null;
function flatPresetList(){const S=B.snow_layer;return[
 ['classic','Plano clássico','Classic Flat',[[11,1],[2,2],[1,1]],1,{}],
 ['tunnel','Sonho do mineiro',"Tunnelers' Dream",[[11,1],[3,58],[2,5],[1,1]],31,{deco:1,lava:1}],
 ['water','Mundo aquático','Water World',[[11,1],[82,5],[3,38],[6,5],[2,3],[5,4],[10,6]],9,{}],
 ['over','Sobrevivência','Overworld Survival',[[11,1],[3,50],[2,3],[1,1]],1,{dung:1,deco:1,lake:1,lava:1}],
 ['snow','Reino nevado','Snowy Kingdom',[[11,1],[3,50],[2,3],[1,1],[S,1]],4,{deco:1}],
 ['pit','Poço sem fundo','Bottomless Pit',[[4,2],[2,2],[1,1]],1,{}],
 ['desert','Deserto','Desert',[[11,1],[3,3],[21,40],[5,8]],3,{dung:1,deco:1}],
 ['redstone','Pronto para redstone','Redstone Ready',[[11,1],[3,3],[21,52]],3,{}],
 ['void','O vazio','The Void',[[0,1]],1,{}]]}
function flatPresetCfg(i){const p=flatPresetList()[i]||flatPresetList()[0];return{p:p[0],layers:p[3].map(a=>a.slice()),bi:p[4],dung:0,deco:0,lake:0,lava:0,...p[5]}}
function flatLegacy(){return{p:'legacy',layers:[[11,1],[3,21],[2,3],[1,1]],bi:1,dung:0,deco:1,lake:0,lava:0}}
function flatClone(c){return JSON.parse(JSON.stringify(c||flatPresetCfg(0)))}
function flatBuild(cfg){cfg=cfg||flatPresetCfg(0);const ids=new Uint16Array(H);let y=0;
 for(const[id,n]of cfg.layers||[])for(let k=0;k<n&&y<H-1;k++)ids[y++]=id;
 let n=y,vd=0;if(!n||ids.every(v=>!v)){vd=1;n=51}
 const solid=id=>id&&id<IB&&BL[id]&&BL[id].s&&!BL[id].box&&!BL[id].liq;
 let top=0;for(let i=n-1;i>=0;i--)if(solid(ids[i])){top=i;break}
 if(vd)top=50;
 let run=0;for(let i=top;i>=0&&solid(ids[i]);i--)run++;
 let hi=Math.min(n,H)-1;while(hi>0&&!ids[hi])hi--;
 const bi=Math.max(0,Math.min(BIO.length-1,cfg.bi|0));
 let dung=0;if(cfg.dung&&!vd){dung=1;for(let i=12;i<40;i++)if(!solid(ids[i])){dung=0;break}}
 return{ids,n,top,run,hi,vd,bi,cls:BIO[bi].cls,deco:cfg.deco?1:0,dung,lake:cfg.lake?1:0,lava:cfg.lava?1:0,pit:ids[0]!==11,treeOK:!vd&&[1,2,12,50,51,52].includes(ids[top])}}
function flatLakes(d,cx,cz){const F=FLAT;if(F.run<4||F.vd)return;const t=F.top;
 for(const[ch,id,sd]of[[F.lake?.05:0,10,301],[F.lava?.02:0,26,311]]){if(!ch||hs(cx,cz,sd)>ch)continue;
  const ox=6+(hs(cx,cz,sd+1)*5|0),oz=6+(hs(cx,cz,sd+2)*5|0),r=2.2+hs(cx,cz,sd+3)*2.4;
  for(let dz=-6;dz<=6;dz++)for(let dx=-6;dx<=6;dx++){const q=Math.hypot(dx,dz*1.15),x=ox+dx,z=oz+dz;if(x<1||x>14||z<1||z>14||q>r+1.2)continue;
   if(q>r){if(id==10&&d[x+16*(z+16*t)]==1)d[x+16*(z+16*t)]=5;continue}
   const dep=q<r*.5?3:q<r*.8?2:1;for(let k=0;k<dep;k++)d[x+16*(z+16*(t-k))]=id;d[x+16*(z+16*(t+1))]=0}}}
function gTile(g,id,x,y,w,h){const t=tileOf(id);g.drawImage(AT,(t&(TPR-1))*16,(t/TPR|0)*16,16,16,x,y,w,h||w)}
const flName=id=>id==0?TL('Air','Ar'):(BL[id]&&BL[id].n)||'?';
function flatSummary(L){const s=L.slice().reverse().map(l=>(l[1]>1?l[1]+'× ':'')+flName(l[0])).join(', ');return s.length>96?s.slice(0,93)+'...':s}
function flatPool(q){const nz=t=>t.normalize('NFD').replace(/[\u0300-\u036f]/g,'').toLowerCase();q=nz(q);const out=[];if(!q||'ar air'.includes(q))out.push(0);
 for(let i=1;i<BL.length;i++){const b=BL[i];if(!b||!b.n)continue;if(q&&!nz(b.n).includes(q))continue;out.push(i)}return out}
function flatPick(id){const L=CW.flat.layers;if(FLPICK&&L[FLSEL])L[FLSEL][0]=id;else{L.splice(FLSEL+1,0,[id,1]);FLSEL=Math.min(FLSEL+1,L.length-1)}menuBack()}
SCR.flat=(g,gw,gh)=>{const F=CW.flat||(CW.flat=flatPresetCfg(0)),cx=gw/2,L=F.layers;if(FLSEL>=L.length)FLSEL=L.length-1;if(FLSEL<0)FLSEL=0;
 mtx(g,TL('Customize Superflat World','Personalizar mundo superplano'),cx,12,'#fff','center');
 [TL('Layers','Camadas'),TL('Options','Opções')].forEach((t,i)=>{const bx=cx-104+i*108;wBtn(g,bx,18,100,t,()=>{FLTAB=i;scrollY=0},{h:20});if(FLTAB==i){g.fillStyle='#fff';g.fillRect(bx+2,39,96,2)}});
 if(FLTAB==0){const lx=cx-155,lw=158,ly=52,lh=Math.max(60,gh-28-8-ly),RH=20,tot=L.reduce((a,l)=>a+l[1],0),sel=L[FLSEL],rx=cx+26,rw=130;
  mtx(g,TL('Layers','Camadas')+' '+tot+'/'+(H-2),lx,ly-3,'#bbb','left',7);
  g.fillStyle='rgba(0,0,0,.6)';g.fillRect(lx,ly,lw,lh);scrollMax=Math.max(0,L.length*RH+4-lh);
  g.save();g.beginPath();g.rect(lx,ly,lw,lh);g.clip();
  for(let r=0;r<L.length;r++){const i=L.length-1-r,l=L[i],y=ly+2+r*RH-scrollY;if(y+RH<ly||y>ly+lh)continue;
   if(i==FLSEL){g.fillStyle='rgba(255,255,255,.28)';g.fillRect(lx+1,y,lw-2,RH-2)}
   if(l[0])gTile(g,l[0],lx+3,y+1,16);else{g.fillStyle='#222';g.fillRect(lx+3,y+1,16,16);mtx(g,'×',lx+11,y+13,'#c44','center')}
   mtx(g,l[1]+'× '+flName(l[0]),lx+24,y+13,i==FLSEL?'#ffff80':'#fff');
   const y1=Math.max(y,ly),y2=Math.min(y+RH,ly+lh);if(y2>y1)MW.push({k:'r',x:lx,y:y1,w:lw,h:y2-y1,fn:()=>{FLSEL=i}})}
  if(!L.length)mtx(g,TL('(void: no layers)','(vazio: sem camadas)'),lx+lw/2,ly+lh/2,'#aaa','center',8);
  g.restore();
  const sx=cx+8,sw=14;g.fillStyle='rgba(0,0,0,.6)';g.fillRect(sx-1,ly,sw+2,lh);let yb=ly+lh;
  L.forEach((l,i)=>{const hh=l[1]*lh/H;yb-=hh;if(l[0]&&hh>0)gTile(g,l[0],sx,yb,sw,hh);if(i==FLSEL){g.strokeStyle='#ffff55';g.lineWidth=1;g.strokeRect(sx-.5,yb-.5,sw+1,Math.max(hh,1)+1)}});
  wBtn(g,rx,ly,rw,TL('Add Layer','Adicionar camada'),()=>{FLPICK=0;FLSRCH='';go('flatpick')},{dis:tot>=H-2});
  wBtn(g,rx,ly+22,rw,TL('Change Block','Trocar bloco'),()=>{FLPICK=1;FLSRCH='';go('flatpick')},{dis:!sel});
  [[-5,'-5'],[-1,'-1'],[1,'+1'],[5,'+5']].forEach(([dn,lb],k)=>wBtn(g,rx+k*33,ly+44,31,lb,()=>{if(sel)sel[1]=Math.max(1,Math.min(sel[1]+dn,sel[1]+(H-2-tot)))},{dis:!sel}));
  mtx(g,TL('Thickness','Espessura')+': '+(sel?sel[1]:'-'),rx+rw/2,ly+76,'#ddd','center',8);
  wBtn(g,rx,ly+82,63,TL('Up','Subir'),()=>{if(sel&&FLSEL<L.length-1){[L[FLSEL],L[FLSEL+1]]=[L[FLSEL+1],L[FLSEL]];FLSEL++}},{dis:!sel||FLSEL>=L.length-1});
  wBtn(g,rx+67,ly+82,63,TL('Down','Descer'),()=>{if(sel&&FLSEL>0){[L[FLSEL],L[FLSEL-1]]=[L[FLSEL-1],L[FLSEL]];FLSEL--}},{dis:!sel||FLSEL<=0});
  wBtn(g,rx,ly+104,rw,TL('Remove Layer','Remover camada'),()=>{if(sel){L.splice(FLSEL,1);FLSEL=Math.max(0,FLSEL-1)}},{dis:!sel})}
 else{const x=cx-105,C=flatBuild(F);scrollMax=0;
  mtx(g,TL('Biome','Bioma'),x,54,'#bbb','left',8);
  wBtn(g,x,58,22,'<',()=>{F.bi=(F.bi+BIO.length-1)%BIO.length});wBtn(g,x+24,58,162,BIO[F.bi].n,()=>{F.bi=(F.bi+1)%BIO.length});wBtn(g,x+188,58,22,'>',()=>{F.bi=(F.bi+1)%BIO.length});
  const T_=(y,k,lb)=>wBtn(g,x,y,210,lb+': '+(F[k]?TL('ON','LIGA'):TL('OFF','DESL')),()=>{F[k]=F[k]?0:1});
  T_(110,'lake',TL('Lakes','Lagos'));T_(132,'lava',TL('Lava Lakes','Lagos de lava'));T_(154,'deco',TL('Decoration (trees, plants)','Decoração (árvores, plantas)'));
  if(F.dung&&!C.dung)mtx(g,TL('Dungeons need solid blocks up to layer 40','Masmorras precisam de blocos sólidos até a camada 40'),cx,gh-58,'#ffcc66','center',7);
  else if((F.lake||F.lava)&&C.run<4)mtx(g,TL('Lakes need 4 solid layers at the top','Lagos precisam de 4 camadas sólidas no topo'),cx,gh-58,'#ffcc66','center',7);
  else if(F.deco&&!C.treeOK)mtx(g,TL('Trees only grow on grass or dirt','Árvores só crescem sobre grama ou terra'),cx,gh-58,'#aaa','center',7);
  wBtn(g,x,gh-52,102,TL('Presets...','Predefinições...'),()=>go('flatpre'));wBtn(g,x+108,gh-52,102,TL('Reset','Restaurar'),()=>{CW.flat=flatPresetCfg(0);FLSEL=CW.flat.layers.length-1})}
 wBtn(g,cx-154,gh-28,150,TL('Done','Concluído'),menuBack);wBtn(g,cx+4,gh-28,150,TL('Cancel','Cancelar'),()=>{if(FLBAK)CW.flat=flatClone(FLBAK);menuBack()})};
SCR.flatpre=(g,gw,gh)=>{const cx=gw/2,PL=flatPresetList();mtx(g,TL('Presets','Predefinições'),cx,16,'#fff','center');let hov=-1;
 PL.forEach((p,i)=>{const x=cx-155+(i%2)*160,y=26+(i>>1)*24;if(wBtn(g,x,y,150,TL(p[2],p[1]),()=>{CW.flat=flatPresetCfg(i);FLSEL=CW.flat.layers.length-1;menuBack()}))hov=i});
 if(hov>=0){const p=PL[hov];mtx(g,p[0]=='void'?TL('No layers (empty world)','Nenhuma camada (mundo vazio)'):flatSummary(p[3]),cx,gh-44,'#ddd','center',7);mtx(g,TL('Biome','Bioma')+': '+BIO[p[4]].n,cx,gh-34,'#aaa','center',7)}
 wBtn(g,cx-100,gh-28,200,TL('Cancel','Cancelar'),menuBack)};
SCR.flatpick=(g,gw,gh)=>{const cx=gw/2;mtx(g,FLPICK?TL('Choose the new block','Escolha o novo bloco'):TL('Choose a block for the new layer','Escolha o bloco da nova camada'),cx,12,'#fff','center');
 wText(g,cx-105,18,210,()=>FLSRCH,v=>{FLSRCH=v;scrollY=0},TL('Search...','Buscar...'),24);
 if(FLPQ!==FLSRCH||!FLPOOL){FLPOOL=flatPool(FLSRCH);FLPQ=FLSRCH}
 const gx=12,gy=46,cell=22,cols=Math.max(4,Math.floor((gw-24)/cell)),gH=gh-gy-40,rows=Math.ceil(FLPOOL.length/cols);
 g.fillStyle='rgba(0,0,0,.55)';g.fillRect(gx-2,gy-2,cols*cell+4,gH+4);scrollMax=Math.max(0,rows*cell-gH);
 g.save();g.beginPath();g.rect(gx-2,gy,cols*cell+4,gH);g.clip();let hv=-1;
 FLPOOL.forEach((id,k)=>{const x=gx+(k%cols)*cell,y=gy+((k/cols)|0)*cell-scrollY;if(y+cell<gy||y>gy+gH)return;
  const y1=Math.max(y,gy),y2=Math.min(y+cell,gy+gH);if(inB(x,y1,cell,y2-y1)){hv=id;g.fillStyle='rgba(255,255,255,.3)';g.fillRect(x,y,cell,cell)}
  if(id)gTile(g,id,x+3,y+3,16);else{g.fillStyle='#222';g.fillRect(x+3,y+3,16,16);mtx(g,'×',x+11,y+15,'#c44','center',10)}
  MW.push({k:'r',x,y:y1,w:cell,h:y2-y1,fn:()=>flatPick(id)})});
 g.restore();if(!FLPOOL.length)mtx(g,TL('No blocks found','Nenhum bloco encontrado'),cx,gy+30,'#aaa','center');
 mtx(g,hv>=0?flName(hv):'',cx,gh-34,'#ffff80','center',8);
 wBtn(g,cx-100,gh-28,200,TL('Cancel','Cancelar'),menuBack)};
SCR.options=(g,gw,gh)=>{const cx=gw/2,a=cx-155,b=cx+5;mtx(g,TL('Options','Opções'),cx,16,'#fff','center');
 wSlider(g,a,24,150,'FOV',(OPT.fov-30)/80,v=>{OPT.fov=Math.round(30+v*80);applyOpts()},()=>OPT.fov==70?'Normal':OPT.fov>=110?'Quake Pro':OPT.fov);wBtn(g,b,24,150,'Online...',()=>{},{dis:1});
 const R=[[TL('Skin Customization...','Personalizar skin...'),'skin',TL('Music & Sounds...','Música e sons...'),'sounds'],[TL('Video Settings...','Vídeo...'),'video',TL('Controls...','Controles...'),'controls'],[TL('Language...','Idioma...'),'lang',TL('Chat Settings...','Chat...'),'chat'],[TL('Resource Packs...','Pacotes de recursos...'),'resource',TL('Accessibility Settings...','Acessibilidade...'),'access']];
 R.forEach((r,i)=>{wBtn(g,a,60+i*24,150,r[0],()=>go(r[1]));wBtn(g,b,60+i*24,150,r[2],()=>go(r[3]))});
 wBtn(g,a,156,150,TL('Telemetry Data...','Dados de telemetria...'),()=>{},{dis:1});wBtn(g,b,156,150,TL('Credits & Attribution...','Créditos...'),()=>go('credits'));wDone(g,gw,gh)};
SCR.video=(g,gw,gh)=>{const cx=gw/2,a=cx-155,b=cx+5;mtx(g,TL('Video Settings','Configurações de vídeo'),cx,14,'#fff','center');
 wSlider(g,a,24,150,TL('Render Distance','Distância'),(OPT.rd-2)/10,v=>{OPT.rd=Math.round(2+v*10);RD=OPT.rd;saveOpts()},()=>OPT.rd+' chunks');
 wTog(g,b,144,150,TL('Clouds','Nuvens'),'clouds');
 wCyc(g,b,24,150,TL('GUI Scale','Escala da GUI'),[TL('Auto','Auto'),'1','2','3','4'],()=>OPT.gui,v=>{OPT.gui=v});
 wTog(g,a,48,150,TL('Smooth Lighting','Luz suave'),'smooth',remeshAll);wTog(g,b,48,150,TL('Ambient Occlusion','Oclusão ambiente'),'ao',remeshAll);
 wSlider(g,a,72,150,TL('Brightness','Brilho'),OPT.bright/100,v=>{OPT.bright=Math.round(v*100);saveOpts()},()=>OPT.bright==0?TL('Moody','Sombrio'):OPT.bright==100?TL('Bright','Claro'):OPT.bright+'%');
 wSlider(g,b,72,150,TL('Resolution','Resolução'),(OPT.scale-40)/60,v=>{OPT.scale=Math.round(40+v*60);applyOpts()},()=>OPT.scale+'%');
 wTog(g,a,96,150,TL('Fullscreen','Tela cheia'),'full',()=>{try{if(OPT.full)document.documentElement.requestFullscreen();else if(document.fullscreenElement)document.exitFullscreen()}catch(e){}});wTog(g,b,96,150,TL('Show FPS','Mostrar FPS'),'showfps');
 wSlider(g,a,120,150,TL('Max Framerate','FPS máximo'),OPT.fpsCap?(OPT.fpsCap-20)/220:1,v=>{const f=Math.round(20+v*220);OPT.fpsCap=f>=240?0:f;saveOpts()},()=>OPT.fpsCap?OPT.fpsCap+' fps':TL('Unlimited','Ilimitado'));
 wTog(g,b,120,150,TL('View Bobbing','Balanço da câmera'),'bob');wCyc(g,a,144,150,TL('Particles','Partículas'),[TL('All','Todas'),TL('Decreased','Reduzidas'),TL('Minimal','Mínimas')],()=>OPT.part,v=>{OPT.part=v});wDone(g,gw,gh)};
SCR.sounds=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Music & Sound Options','Música e sons'),cx,16,'#fff','center');
 [['vol',TL('Master Volume','Volume principal')],['mus',TL('Music','Música')],['sfx',TL('Blocks & Effects','Blocos e efeitos')]].forEach((r,i)=>wSlider(g,cx-100,28+i*24,200,r[1],OPT[r[0]]/100,v=>{OPT[r[0]]=Math.round(v*100);saveOpts()},()=>OPT[r[0]]+'%'));
 wBtn(g,cx-100,108,200,TL('Test sound','Testar som'),()=>{sfx('break');beep(440,.3)});wDone(g,gw,gh)};
SCR.controls=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Controls','Controles'),cx,14,'#fff','center');
 wSlider(g,cx-155,22,150,TL('Mouse Sensitivity','Sensibilidade'),(OPT.sens-5)/60,v=>{OPT.sens=Math.round(5+v*60);applyOpts()},()=>Math.round(OPT.sens*100/44)+'%');wTog(g,cx+5,22,150,TL('Invert Mouse','Inverter mouse'),'invert');
 const ly=48,lh=gh-48-30;scrollMax=Math.max(0,ACTIONS.length*22-lh+4);g.save();g.beginPath();g.rect(0,ly,gw,lh);g.clip();
 ACTIONS.forEach((a,i)=>{const y=ly+2+i*22-scrollY;if(y<ly-22||y>ly+lh)return;mtx(g,TL(a[2],a[3]),cx-150,y+13,'#fff');
  const k=BINDS[a[0]],act=binding==a[0],dis=y<ly||y+20>ly+lh;wBtn(g,cx+20,y,130,act?'> '+keyName(k)+' <':keyName(k),()=>{binding=a[0]},{h:20,dis});if(k!=a[1]&&!act)mtx(g,'*',cx+142,y+13,'#ffff55','center')});
 g.restore();wBtn(g,cx-154,gh-26,150,TL('Reset Keys','Restaurar teclas'),()=>{for(const a of ACTIONS)BINDS[a[0]]=a[1];rebuildBinds()});wBtn(g,cx+4,gh-26,150,TL('Done','Concluído'),menuBack)};
SCR.skin=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Skin Customization','Personalizar skin'),cx,14,'#fff','center');
 [['hat',TL('Hat','Chapéu')],['jacket',TL('Jacket','Jaqueta')],['lsl',TL('Left Sleeve','Manga esquerda')],['rsl',TL('Right Sleeve','Manga direita')],['lpt',TL('Left Pants Leg','Perna esquerda')],['rpt',TL('Right Pants Leg','Perna direita')]].forEach((r,i)=>wBtn(g,cx-160,24+i*24,150,r[1]+': '+(OPT[r[0]]?TL('ON','LIGA'):TL('OFF','DESL')),()=>{OPT[r[0]]=OPT[r[0]]?0:1;saveOpts()}));
 wBtn(g,cx-160,172,150,TL('Import Skin (PNG)...','Importar skin (PNG)...'),importSkin);wBtn(g,cx-160,196,150,TL('Reset Skin','Skin padrão'),()=>{defaultSkin();try{lsh.removeItem('mcjs_skin')}catch(e){}skinUser=false});
 g.fillStyle='#000';g.fillRect(cx+10,24,140,140);g.fillStyle='#222';g.fillRect(cx+11,25,138,138);g.drawImage(skinCv,0,0,skinCv.width,skinCv.height,cx+15,24+(140-128*skinCv.height/skinCv.width)/2,128,128*skinCv.height/skinCv.width);
 mtx(g,TL('Skin sheet (64x64)','Folha da skin (64x64)'),cx+80,178,'#aaa','center',8);wBtn(g,cx+10,196,140,TL('Done','Concluído'),menuBack)};
SCR.lang=(g,gw,gh)=>{mtx(g,TL('Language','Idioma'),gw/2,16,'#fff','center');wBtn(g,gw/2-100,34,200,(OPT.lang=='pt'?'✓ ':'')+'Português (Brasil)',()=>{OPT.lang='pt';saveOpts()});wBtn(g,gw/2-100,58,200,(OPT.lang=='en'?'✓ ':'')+'English (US)',()=>{OPT.lang='en';saveOpts()});wDone(g,gw,gh)};
SCR.chat=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Chat Settings','Configurações de chat'),cx,16,'#fff','center');wTog(g,cx-100,34,200,TL('Chat','Chat'),'chat');wSlider(g,cx-100,58,200,TL('Text Size','Tamanho do texto'),(OPT.chatSize-60)/100,v=>{OPT.chatSize=Math.round(60+v*100);saveOpts()},()=>OPT.chatSize+'%');wDone(g,gw,gh)};
SCR.access=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Accessibility Settings','Acessibilidade'),cx,16,'#fff','center');wTog(g,cx-100,34,200,TL('Large Menu Text','Texto grande nos menus'),'bigtext');wTog(g,cx-100,58,200,TL('Damage Flash','Flash de dano'),'flash');wTog(g,cx-100,82,200,TL('View Bobbing','Balanço da câmera'),'bob');wDone(g,gw,gh)};
SCR.resource=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Resource Packs & Skins','Pacotes de recursos e skins'),cx,16,'#fff','center');
 wBtn(g,cx-120,26,240,TL('Load pack (.zip / .mcpack)...','Carregar pacote (.zip / .mcpack)...'),()=>importPack('zip'));
 wBtn(g,cx-120,50,118,TL('Folder...','Pasta...'),()=>importPack(false));wBtn(g,cx+2,50,118,TL('PNG files...','Arquivos PNG...'),()=>importPack(true));
 wBtn(g,cx-120,74,240,TL('Import skin (PNG)...','Importar skin (PNG)...'),importSkin);
 wBtn(g,cx-120,98,240,TL('Restore default textures','Restaurar texturas padrão'),resetPacks,{dis:!PACKS.length});
 mtx(g,PACKS.length?TL('Loaded: ','Carregado: ')+PACKS.slice(-3).join(' + '):TL('No external pack loaded (procedural textures).','Nenhum pacote externo (texturas procedurais).'),cx,134,'#bbb','center',8);
 if(PACKINFO)mtx(g,PACKINFO,cx,146,'#8f8','center',8);
 mtx(g,TL('Java or Bedrock packs: .zip, .mcpack, a folder or loose PNGs. Packs stack in order.','Pacotes Java ou Bedrock: .zip, .mcpack, pasta ou PNGs soltos. Os pacotes se empilham.'),cx,162,'#888','center',7);wDone(g,gw,gh)};
SCR.credits=(g,gw,gh)=>{const cx=gw/2,t=[TL('MineJS 3.0 - a fan-made voxel game in pure JavaScript.','MineJS 3.0 - jogo voxel de fã em JavaScript puro.'),TL('Textures, models and sounds are generated by the code itself.','Texturas, modelos e sons são gerados pelo próprio código.'),TL('Not affiliated with Mojang Studios or Microsoft.','Sem afiliação com Mojang Studios ou Microsoft.'),TL('Minecraft is a trademark of its owners.','Minecraft é marca registrada de seus donos.')];
 mtx(g,TL('Credits & Attribution','Créditos'),cx,16,'#fff','center');t.forEach((s,i)=>mtx(g,s,cx,48+i*14,'#ccc','center',8));wDone(g,gw,gh)};
SCR.pause=(g,gw,gh)=>{const cx=gw/2,y0=Math.floor(gh/4)+8;mtx(g,TL('Game Menu','Menu do jogo'),cx,y0-2,'#fff','center');
 wBtn(g,cx-102,y0+14,204,TL('Back to Game','Voltar ao jogo'),resumeGame);
 wBtn(g,cx-102,y0+38,100,TL('Advancements','Avanços'),()=>go('adv'));wBtn(g,cx+2,y0+38,100,TL('Statistics','Estatísticas'),()=>go('stats'));
 wBtn(g,cx-102,y0+62,100,TL('Friends','Amigos'),()=>go('friends'));wBtn(g,cx+2,y0+62,100,TL('Export world','Exportar mundo'),exportWorld);
 wBtn(g,cx-102,y0+86,100,TL('Options...','Opções...'),()=>go('options'));wBtn(g,cx+2,y0+86,100,LANH.on?TL('LAN: ON','LAN: LIGADA'):TL('Open to LAN','Abrir para LAN'),()=>go('lan'),{dis:WORLD&&WORLD.mp});
 wBtn(g,cx-102,y0+110,204,TL('Save and Quit to Title','Salvar e sair para o título'),()=>goTitle(true))};
SCR.stats=(g,gw,gh)=>{const cx=gw/2,fmt=s=>Math.floor(s/60)+'min '+Math.floor(s%60)+'s',rows=[[TL('Time played','Tempo jogado'),fmt(ST.time)],[TL('Distance walked','Distância andada'),Math.round(ST.dist)+' m'],[TL('Blocks mined','Blocos quebrados'),ST.mined],[TL('Blocks placed','Blocos colocados'),ST.placed],[TL('Mobs killed','Mobs derrotados'),ST.kills],[TL('Deaths','Mortes'),ST.deaths],[TL('World','Mundo'),WORLD?WORLD.name:'-'],['Seed',SEED]];
 mtx(g,TL('Statistics','Estatísticas'),cx,16,'#fff','center');rows.forEach((r,i)=>{mtx(g,r[0],cx-110,44+i*16,'#ddd');mtx(g,''+r[1],cx+110,44+i*16,'#ff8','right')});wDone(g,gw,gh)};
SCR.adv=(g,gw,gh)=>{if(!ADL)ADL=advLayout();const px=8,py=34,pw=gw-16,ph=gh-34-30,tw=Math.min(54,pw/ADVT.length-2);advHover=null;
 ADVT.forEach((t,i)=>{const x=px+i*(tw+2);wBtn(g,x,4,tw,'',()=>{advTab=i;advPan.x=0;advPan.y=0},{h:26});icon(t[2],x+tw/2-8,9,16);if(inB(x,4,tw,26))mtx(g,advT(t[1]),x,40,'#ff8',null,8);if(i==advTab){g.fillStyle='#fff';g.fillRect(x+2,29,tw-4,2)}});
 const tab=ADVT[advTab],nodes=AD.filter(a=>a.tab==tab[0]),done=nodes.filter(a=>ADVD[a.id]).length;
 mtx(g,advT(tab[1])+'  '+done+'/'+nodes.length,gw-10,22,'#ddd','right');
 g.fillStyle='#000';g.fillRect(px-1,py-1,pw+2,ph+2);g.fillStyle='#17171c';g.fillRect(px,py,pw,ph);
 MW.push({k:'p',x:px,y:py,w:pw,h:ph});
 g.save();g.beginPath();g.rect(px,py,pw,ph);g.clip();
 const rows=ADL['#'+tab[0]],DX=38,DY=32,bx=px+20+advPan.x,by=py+ph/2-rows*DY/2+10+advPan.y,pos=a=>[bx+ADL[a.id].x*DX,by+ADL[a.id].y*DY];
 const vis=a=>{if(ADVD[a.id])return true;if(a.hidden)return false;if(!a.parent)return true;const p=AD.find(x=>x.id==a.parent);if(ADVD[p.id])return true;if(!p.parent)return false;return !!ADVD[p.parent]};
 nodes.forEach(a=>{if(!a.parent||!vis(a))return;const p=AD.find(x=>x.id==a.parent);if(!vis(p))return;const[x1,y1]=pos(p),[x2,y2]=pos(a),mid=x1+26+(x2-x1-26)/2,c=ADVD[a.id]&&ADVD[p.id]?'#fff':'#555';
  g.fillStyle=c;g.fillRect(x1+26,y1+12,mid-x1-26,2);g.fillRect(mid,Math.min(y1,y2)+12,2,Math.abs(y2-y1)+2);g.fillRect(mid,y2+12,x2-mid,2)});
 nodes.forEach(a=>{if(!vis(a))return;const[x,y]=pos(a),ok=!!ADVD[a.id],fr=a.frame,col=ok?FRC[fr][0]:'#4a4a4a';
  g.fillStyle='#000';g.fillRect(x-1,y-1,28,28);g.fillStyle=ok?(fr=='challenge'?'#4b2a78':fr=='goal'?'#6b5a1e':'#555'):'#262626';g.fillRect(x,y,26,26);g.strokeStyle=col;g.lineWidth=2;g.strokeRect(x+1,y+1,24,24);
  if(fr!='task'){g.fillStyle=col;g.fillRect(x-2,y-2,4,4);g.fillRect(x+24,y-2,4,4);g.fillRect(x-2,y+24,4,4);g.fillRect(x+24,y+24,4,4)}
  g.globalAlpha=ok?1:.45;icon(a.icon,x+5,y+5,16);g.globalAlpha=1;if(inB(x,y,26,26)&&inB(px,py,pw,ph))advHover=a});
 g.restore();
 if(advHover){const a=advHover,ok=!!ADVD[a.id],pr=a.need?a.need():null,lines=[],words=advT(a.d).split(' ');let cur='';for(const w of words){if((cur+' '+w).length>26){lines.push(cur);cur=w}else cur=(cur?cur+' ':'')+w}lines.push(cur);
  if(pr)lines.push(TL('Progress: ','Progresso: ')+pr[0]+'/'+pr[1]);lines.push(ok?TL('Completed','Concluído'):TL('Locked','Bloqueado'));
  const tw2=170,th=26+lines.length*10,mx=Math.min(UI.mx/gs+8,gw-tw2-4),my=Math.min(UI.my/gs+8,gh-th-4);g.fillStyle='#000';g.fillRect(mx,my,tw2,th);g.fillStyle='#1a1224';g.fillRect(mx+1,my+1,tw2-2,th-2);g.strokeStyle=FRC[a.frame][0];g.lineWidth=1;g.strokeRect(mx+1.5,my+1.5,tw2-3,th-3);
  mtx(g,advT(a.t),mx+6,my+13,FRC[a.frame][0],null,9);lines.forEach((l,i)=>mtx(g,l,mx+6,my+25+i*10,i==lines.length-1?(ok?'#7f7':'#f88'):'#ccc',null,8))}
 wDone(g,gw,gh)};
function drawScreen(g,now){gs=GS();MW.length=0;const gw=W/gs,gh=HH/gs,f=started?'blur(1.2px) brightness(.55)':'blur(3px) brightness(.7)';if(f!==curFilter){gc.style.filter=f;curFilter=f}
 g.save();g.setTransform(gs,0,0,gs,0,0);g.imageSmoothingEnabled=false;bgFor(g,gw,gh);(SCR[screen]||SCR.title)(g,gw,gh,now);g.restore()}
applyOpts();RD=3;gm=1;peace=true;diff=0;
/* ================= P4A: correções, spawner/ovos, fogo real, blocos que caem, portais ligados ================= */
/* ---- novos tiles e blocos ---- */
tile('flame',p=>{clr(p);for(let x=1;x<15;x++){const h=3+((x*7+3)%9)+(x>4&&x<11?4:0);for(let y=16-h;y<16;y++){const t=(y-(16-h))/h;p(x,y,255,Math.round(70+t*170),Math.round(t*t*60),235)}}},null);
tile('spcage',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++){const b=(x%5==0||y%5==0||x==15||y==15);if(b)p(x,y,70+((x+y)%3)*10,72,80);else p(x,y,0,0,0,0)}},null);
tile('spdark',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,14+((x*3+y)%4)*3,12,22)},null);
const SPAWN_LIST=['zombie','skeleton','spider','bomber','slime','stalker','pig','cow','sheep','chicken',...Object.keys(MT).filter(k=>!['zombie','skeleton','spider','bomber','slime','stalker','pig','cow','sheep','chicken','boat'].includes(k))];
const MOBN={pig:'Porco',cow:'Vaca',sheep:'Ovelha',chicken:'Galinha',villager:'Aldeão',wolf:'Lobo',zombie:'Zumbi',skeleton:'Esqueleto',bomber:'Bomber',spider:'Aranha',stalker:'Stalker',slime:'Slime',rabbit:'Coelho',horse:'Cavalo',bat:'Morcego',fish:'Peixe',emberling:'Brasinha',wisp:'Fogo-fátuo'};
const eggP=(c1,c2)=>p=>{el(p,8,8,5,6.5,c1,14);for(const[x,y]of[[6,5],[9,7],[7,10],[10,11],[5,8]])el(p,x,y,1.4,1.4,c2,0)};
const mobCol=k=>{const pt=MT[k].parts&&MT[k].parts[0],c=pt&&pt.c?pt.c:[.7,.7,.7];return c.map(v=>Math.max(30,Math.min(235,v*255|0)))};
for(const k of SPAWN_LIST){const c=mobCol(k),c2=c.map(v=>255-v);defItem('egg_'+k,'Ovo gerador: '+(MOBN[k]||k),null,eggP(c,c2),{egg:k})}
nbk('spawner','Gerador de monstros','spcage',{box:[[0,0,0,1,1,1],[.12,.12,.12,.88,.88,.88,TN.spdark]],hard:5,mat:'r',need:-1,spawner:1,tick:1,opa:1,drop:0,lt:1});
for(let i=NB1;i<NB;i++)if(BL[i]&&OPQ[i]===0&&LV[i]===0&&!BL[i].hide){/* mantém opacidade já calculada */}
for(let id=1;id<NB;id++){const b=BL[id];if(!b||LV[id]||OPQ[id])continue;LV[id]=b.lum!==undefined?b.lum:(b.em?15:0);OPQ[id]=b.opa!==undefined?b.opa:b.liq?1:b.leaf?1:(b.cross||b.nocol||(!b.s&&!b.box))?0:b.tr?0:b.box?((b.slab||b.stairs||b.opq)?15:0):15}
OPQ[B.spawner]=1;BL[B.fire].t=[TN.flame,TN.flame,TN.flame];
ALLIDS.push(B.spawner);for(const k of SPAWN_LIST)ALLIDS.push(I['egg_'+k]);
uploadAtlas();gl.activeTexture(gl.TEXTURE0);
/* ---- ovos e gerador ---- */
function useEgg(it,t){if(!t)return false;const k=it.egg;
 if(BL[t.id].spawner){edit(t.x,t.y,t.z,t.id,SPAWN_LIST.indexOf(k));msg('§a'+'Gerador agora gera: '+(MOBN[k]||k));return true}
 const m=spawnMob(k,t.x+t.nx+.5,t.y+t.ny+.01,t.z+t.nz+.5);if(m)m.yaw=P.yaw+Math.PI;return !!m}
function spawnerTick(x,y,z,mt){if(Math.hypot(P.x-x-.5,P.z-z-.5)>16||Math.abs(P.y-y)>10||dead||!started)return;const k=SPAWN_LIST[mt]||'zombie';if(MT[k].host&&peace)return;
 let near=0;for(const m of mobs)if(m.t==k&&Math.hypot(m.x-x,m.z-z)<9)near++;if(near>=6)return;
 for(let i=0;i<3;i++){const nx=x+.5+(Math.random()-.5)*8,nz=z+.5+(Math.random()-.5)*8,ny=y+Math.floor(Math.random()*3)-1,X=Math.floor(nx),Z=Math.floor(nz);
  if(!getBlock(X,ny,Z)&&!getBlock(X,ny+1,Z)&&getBlock(X,ny-1,Z)){spawnMob(k,nx,ny,nz);burst(x+.5,y+1,z+.5,TN.white,6,[.5,.2,.8])}}}
function drawSpawners(){const t=performance.now()/1000;for(const k of TKS){const[x,y,z]=k.split(',').map(Number);if(getBlock(x,y,z)!=B.spawner||Math.hypot(x-P.x,z-P.z)>24)continue;const mk=SPAWN_LIST[getMeta(x,y,z)]||'zombie',c=mobCol(mk).map(v=>v/255);
 drawBox(x+.5,y+.2,z+.5,t*1.2,{s:[.35,.5,.35],o:[0,0,0],c},0,W1,[1,.6])}}
/* ---- masmorras com gerador e baú ---- */
const LOOT=[[I.bread,1,3,10],[I.iron_ingot,1,3,6],[I.gold_ingot,1,2,4],[I.seeds,2,5,10],[I.string,1,4,8],[I.bone,1,4,8],[I.gunpowder,1,4,8],[I.saddle,1,1,2],[I.diamond,1,1,1],[I.music_disc,1,1,1],[I.apple,1,2,5],[I.coal,2,5,8],[I.redstone,1,4,5]];
function dungeon(d,mt_,cx,cz){return 0;/* masmorras removidas */if(hs(cx,cz,111)>.09)return 0;const I3=(x,y,z)=>x+16*(z+16*y);
 const solid=id=>id&&id!=10&&id!=26&&BL[id]&&BL[id].s&&!BL[id].cross&&!BL[id].leaf&&!BL[id].box&&!BL[id].liq;
 for(let t=0;t<8;t++){const x0=3+(hs(cx,cz,112+t*5)*6|0),z0=3+(hs(cx,cz,113+t*5)*6|0);
  let tmin=H;for(let x=-1;x<=5;x++)for(let z=-1;z<=5;z++){let y=H-1;while(y>0&&!d[I3(x0+x,y,z0+z)])y--;if(y<tmin)tmin=y}
  const ymax=tmin-9;if(ymax<9)continue;const y0=6+(hs(cx,cz,114+t*5)*(ymax-6)|0);
  let bad=0,floorBad=0;for(let x=-1;x<=5;x++)for(let y=-1;y<=4;y++)for(let z=-1;z<=5;z++)if(!solid(d[I3(x0+x,y0+y,z0+z)])){bad++;if(y==-1)floorBad++}
  if(bad>10||floorBad>2)continue; /* só gera dentro de rocha maciça e bem abaixo da superfície */
  for(let x=-1;x<=5;x++)for(let y=-1;y<=4;y++)for(let z=-1;z<=5;z++){const edge=x<0||x>4||z<0||z>4||y<0||y>3;if(edge){if(solid(d[I3(x0+x,y0+y,z0+z)])||y==-1)d[I3(x0+x,y0+y,z0+z)]=hs(x0+x,y0+y,z0+z)<.55?B.mcobble:4}else d[I3(x0+x,y0+y,z0+z)]=0}
  const sx=x0+2,sz=z0+2,type=['zombie','skeleton','spider','zombie'][hs(cx,cz,115)*4|0];d[I3(sx,y0,sz)]=B.spawner;mt_[I3(sx,y0,sz)]=SPAWN_LIST.indexOf(type);TKS.add(kk(cx*16+sx,y0,cz*16+sz));
  for(const[cxo,czo,f]of[[0,0,2],[4,4,3]]){const ix=I3(x0+cxo,y0,z0+czo);d[ix]=B.chest;mt_[ix]=f;const ch={t:'chest',s:Array(27).fill(null),x:cx*16+x0+cxo,y:y0,z:cz*16+z0+czo};
   for(let n=0;n<6;n++){const e=LOOT[hs(cx*7+n,cz*3+cxo,116)*LOOT.length|0];if(hs(cx+n,cz,117)*10<e[3]){ch.s[hs(cx*5+n,cz,118)*27|0]={id:e[0],n:e[1]+(hs(cx+n,cz*2,119)*(e[2]-e[1]+1)|0)}}}
   conts.set(kk(ch.x,ch.y,ch.z),ch)}
  return y0+4}
 return 0}
/* ---- blocos com gravidade (entidades que caem de verdade) ---- */
const FALLERS=[];
function settle(x,y,z){const id=getBlock(x,y,z);if(!id||!BL[id].fall)return;const b=getBlock(x,y-1,z);if(b&&!BL[b].cross&&!BL[b].liq&&!(BL[b].box&&BL[b].nocol))return;
 for(let k=0;k<12;k++){const c=getBlock(x,y+k,z);if(!c||!BL[c].fall)break;const m=getMeta(x,y+k,z);setBlock(x,y+k,z,0);FALLERS.push({x:x+.5,y:y+k,z:z+.5,vy:0,id:c,m})}}
function fallersTick(dt){for(let i=FALLERS.length-1;i>=0;i--){const f=FALLERS[i];if(!chunkAt(f.x,f.z))continue;f.vy=Math.max(f.vy-26*dt,-40);const ny=f.y+f.vy*dt,bx=Math.floor(f.x),bz=Math.floor(f.z),by=Math.floor(ny),below=getBlock(bx,by,bz),bb=BL[below];
  if(f.id==B.anvil&&!dead&&gm==0&&Math.abs(P.x-f.x)<.6&&Math.abs(P.z-f.z)<.6&&P.y+1.8>ny&&P.y<ny+1&&f.vy<-4){hurtP(Math.min(14,2+Math.abs(f.vy)*.4));f.vy=-4}
  if(below&&bb.s&&!bb.cross&&!(bb.box&&bb.nocol)){FALLERS.splice(i,1);const ly=by+1,cur=getBlock(bx,ly,bz);if(!cur||BL[cur].cross||BL[cur].liq)edit(bx,ly,bz,f.id,f.m);else spawnItem(bx+.5,ly+.2,bz+.5,BL[f.id].drop!==undefined?(BL[f.id].drop||f.id):f.id,1);sfx('place');continue}
  if(ny<-4){FALLERS.splice(i,1);continue}f.y=ny}}
function drawFallers(){for(const f of FALLERS){const t=BL[f.id];drawBox(f.x,f.y,f.z,0,{s:[.98,.98,.98],o:[0,.49,0],all:t.t[2]},0,W1,lightAt(f.x,f.y,f.z))}}
/* ---- fogo de verdade ---- */
const FLAM={};
for(let id=1;id<NB;id++){const b=BL[id];if(!b||b.hide)continue;if(b.leaf)FLAM[id]=[30,60];else if(b.cross&&!b.fire&&!b.sapling)FLAM[id]=[60,100];else if(b.mat=='w'&&!b.cont&&!b.nocol&&!b.liq&&b.hard<4)FLAM[id]=[5,20]}
for(const k in B)if(/^(wool_|carpet_)/.test(k))FLAM[B[k]]=[30,60];
FLAM[B.hay]=[60,20];FLAM[B.bookshelf]=[30,20];FLAM[B.scaffolding]=[60,60];
for(const w of ALLW)if(nethW(w))for(const id of[WS[w].log,WS[w].slog,WS[w].wood,WS[w].swood,WS[w].planks,WS[w].leaves])delete FLAM[id];
function fireTick(x,y,z,age){
 for(const[dx,dy,dz]of N6)if(getBlock(x+dx,y+dy,z+dz)==10){setBlock(x,y,z,0);return}
 const c=chunkAt(x,z),rain=dim==0&&weather>0&&c&&c.hm[(x&15)+(z&15)*16]<=y;if(rain&&Math.random()<.5){setBlock(x,y,z,0);return}
 const below=getBlock(x,y-1,z),eternal=below==B.netherrack||below==B.magma;let near=0;for(const[dx,dy,dz]of N6){const n=getBlock(x+dx,y+dy,z+dz);if(FLAM[n])near=Math.max(near,FLAM[n][1])}
 const fb=below&&FLAM[below];
 if(!eternal&&!near&&!fb&&(!below||!BL[below].s||age>3)){setBlock(x,y,z,0);return}
 if(age<15&&Math.random()<.6)setBlock(x,y,z,B.fire,age+1);
 if(!eternal&&!near&&!fb&&age>=15&&Math.random()<.5){setBlock(x,y,z,0);return}
 for(const[dx,dy,dz]of N6){const nx=x+dx,ny=y+dy,nz=z+dz,n=getBlock(nx,ny,nz);if(n==23){ignite(nx,ny,nz,1.5);continue}const fl=FLAM[n];
  if(fl&&Math.random()*100<fl[0]*(dy==0?1:.8)*(rain?.2:1)){if(Math.random()<.3)setBlock(nx,ny,nz,0);else setBlock(nx,ny,nz,B.fire,Math.min(15,age+1));burst(nx+.5,ny+.5,nz+.5,TN.white,4,[1,.5,.1])}}
 for(let dx=-1;dx<=1;dx++)for(let dz=-1;dz<=1;dz++)for(let dy=-1;dy<=3;dy++){if(!dx&&!dz&&!dy)continue;const nx=x+dx,ny=y+dy,nz=z+dz;if(getBlock(nx,ny,nz))continue;let best=0;
  for(const[ax,ay,az]of N6){const n=getBlock(nx+ax,ny+ay,nz+az);if(FLAM[n])best=Math.max(best,FLAM[n][1])}
  if(best&&Math.random()*(dy>1?100+(dy-1)*100:100)<(best+40)*.12*(rain?.2:1))setBlock(nx,ny,nz,B.fire,Math.min(15,age>>1))}}
function hazardTick(dt){hzT+=dt;if(hzT<.5)return;hzT=0;if(dead||gm!=0)return;const f=BL[blockAt(P.x,P.y+.3,P.z)],u=BL[blockAt(P.x,P.y-.1,P.z)];let dmg=0;
 if(f&&f.fire)P.burn=Math.max(P.burn||0,5);if(blockAt(P.x,P.y+.3,P.z)==26&&!P.fx.fireres)P.burn=Math.max(P.burn||0,8);
 if(blockAt(P.x,P.y+.3,P.z)==10||blockAt(P.x,P.y+1.2,P.z)==10)P.burn=0;
 if(f&&f.dmgB)dmg=1;if(u&&u.dmgS&&P.onGround&&!keys.ShiftLeft)dmg=1;
 for(const[dx,dz]of[[.35,0],[-.35,0],[0,.35],[0,-.35]])if(blockAt(P.x+dx,P.y+.5,P.z+dz)==14)dmg=1;
 if(P.burn>0){P.burn-=.5;if(!P.fx.fireres)dmg=Math.max(dmg,1)}if(dmg)hurtP(dmg)}
function burnMobs(dt){for(const m of mobs){if(m.dying>0)continue;const b=blockAt(m.x,m.y+.3,m.z);if(b==B.fire||b==26)m.burn=5;if(b==10)m.burn=0;if(m.burn>0){m.burn-=dt;m.hp-=dt*1.1;if(Math.random()<dt*4)burst(m.x,m.y+m.h*.6,m.z,TN.white,1,[1,.5,.1])}}}
/* ---- portais ligados (registro por dimensão, busca por proximidade) ---- */
const PORTALS=[[],[],[]];
function portalReg(x,y,z,ax,w,h){if(!PORTALS[dim].some(q=>q.x==x&&q.y==y&&q.z==z))PORTALS[dim].push({x,y,z,ax,w,h})}
{const _bp=buildPortal;buildPortal=function(x,y,z){_bp(x,y,z);portalReg(x,y,z,0,2,3)}}
function portalCollapse(x,y,z){const seen=new Set(),q=[];for(const[dx,dy,dz]of[[0,0,0],...N6])if(getBlock(x+dx,y+dy,z+dz)==B.portal)q.push([x+dx,y+dy,z+dz]);
 while(q.length&&seen.size<400){const[a,b,c]=q.pop(),k=kk(a,b,c);if(seen.has(k)||getBlock(a,b,c)!=B.portal)continue;seen.add(k);setBlock(a,b,c,0);for(const[dx,dy,dz]of N6)q.push([a+dx,b+dy,c+dz])}
 PORTALS[dim]=PORTALS[dim].filter(p=>{for(let i=0;i<p.w;i++)for(let j=0;j<p.h;j++)if(getBlock(p.x+(p.ax==0?i:0),p.y+j,p.z+(p.ax==0?0:i))==B.portal)return true;return false})}
{const _br=breakBlock;breakBlock=function(x,y,z,d){const id=getBlock(x,y,z);_br(x,y,z,d);if(id==24||id==B.portal)portalCollapse(x,y,z)}}
function resolvePend(){const p=pend;
 if(p.portal&&!p.checked){let best=null,bd=1e18;const R=p.dim==1?16:128;for(const q of PORTALS[p.dim]){const d=Math.hypot(q.x-p.x,q.z-p.z);if(d<=R&&d<bd){bd=d;best=q}}if(best){p.x=best.x+.5;p.z=best.z+.5;p.q=best}p.checked=true}
 if(!chunkAt(p.x,p.z))return;const X=Math.floor(p.x),Z=Math.floor(p.z);let y=-1,px=X+.5,pz=Z+.5;
 if(p.portal&&p.q&&getBlock(p.q.x,p.q.y,p.q.z)==B.portal){const q=p.q;let yy=q.y;while(getBlock(q.x,yy-1,q.z)==B.portal)yy--;y=yy;if(q.ax==0){px=q.x+q.w/2;pz=q.z+1.6}else{px=q.x+1.6;pz=q.z+q.w/2}if(getBlock(Math.floor(px),y,Math.floor(pz))&&BL[getBlock(Math.floor(px),y,Math.floor(pz))].s){if(q.ax==0)pz=q.z-.6;else px=q.x-.6}}
 else{if(p.q)PORTALS[p.dim]=PORTALS[p.dim].filter(a=>a!==p.q);
  if(p.dim==0){y=groundY(p.x,p.z);if(y<0)y=SEA+2}
  else if(p.dim==1){for(let yy=76;yy>20;yy--)if(!getBlock(X,yy,Z)&&!getBlock(X,yy+1,Z)&&getBlock(X,yy-1,Z)&&BL[getBlock(X,yy-1,Z)].s){y=yy;break}
   if(y<0){y=40;for(let i=-2;i<=2;i++)for(let k=-2;k<=2;k++){setBlock(X+i,39,Z+k,B.netherrack);for(let h=0;h<4;h++)setBlock(X+i,40+h,Z+k,0)}}}
  else{y=endTop(X,Z)+1;for(let i=-2;i<=2;i++)for(let k=-2;k<=2;k++){setBlock(X+i,y-1,Z+k,24);setBlock(X+i,y,Z+k,0);setBlock(X+i,y+1,Z+k,0)}}
  if(p.portal){buildPortal(X,y,Z);px=X+1;pz=Z+1.6}}
 P.x=px;P.y=y+.01;P.z=pz;P.vy=0;P.peak=P.y;P.portalCd=5;spawned=true;pend=null}
/* ---- salvamento contínuo ---- */
function saveNow(){if(WORLD&&started&&!WORLD.mp&&!dead){try{saveWorld(true)}catch(e){}}}
on(document,'visibilitychange',()=>{if(document.hidden)saveNow()});on(window,'pagehide',saveNow);on(window,'beforeunload',saveNow);
function p4Tick(dt){fallersTick(dt);burnMobs(dt);netTick(dt);iceTick(dt)}
function hudP4(g){if(P.burn>0&&gm==0){g.fillStyle='rgba(255,110,0,.16)';g.fillRect(0,0,W,HH)}}
/* ---- lógica do gelo: derrete com luz, congela em biomas frios, vira água ao quebrar, escorrega ---- */
BL[13].slip=.06;BL[B.packed_ice].slip=.04;
function meltIce(x,y,z){const id=getBlock(x,y,z);if(id==13){if(dim==1||!getBlock(x,y-1,z))setBlock(x,y,z,0);else setBlock(x,y,z,10,0)}else if(id==B.snow_layer)setBlock(x,y,z,0)}
const blAt=(x,y,z)=>Math.round(lightAt(x,y,z)[1]*15);
function thawAround(x,y,z){for(let dx=-5;dx<=5;dx++)for(let dy=-5;dy<=5;dy++)for(let dz=-5;dz<=5;dz++){const id=getBlock(x+dx,y+dy,z+dz);if((id==13||id==B.snow_layer)&&blAt(x+dx,y+dy,z+dz)>=12)meltIce(x+dx,y+dy,z+dz)}}
{const _ap2=afterPlace;afterPlace=function(x,y,z,id,meta){_ap2(x,y,z,id,meta);if(id<IB&&BL[id]&&BL[id].lum>=12)thawAround(x,y,z)}}
let iceT=0;const COLDB=[10,13,14,19,30,33,34,35,36,4];
function iceTick(dt){iceT+=dt;if(iceT<1.5||!started||screen!='none'||dim!=0)return;iceT=0;
 for(let i=0;i<10;i++){const x=Math.floor(P.x+(Math.random()-.5)*48),z=Math.floor(P.z+(Math.random()-.5)*48),c=chunkAt(x,z);if(!c)continue;const bid=c.bio[(x&15)+(z&15)*16],cold=COLDB.includes(bid)||BIO[bid].cls==4;
  let y=Math.min(H-2,c.top+1);while(y>0&&!getBlock(x,y,z))y--;const id=getBlock(x,y,z),exposed=c.hm[(x&15)+(z&15)*16]<=y;
  if(id==13||id==B.snow_layer){if(blAt(x,y,z)>=12){meltIce(x,y,z);continue}}
  if(!cold||!exposed)continue;
  if(id==10&&getMeta(x,y,z)==0&&(dayF<.5||weather>0)&&blAt(x,y,z)<12&&Math.random()<.4)setBlock(x,y,z,13);
  else if(weather>0&&id&&BL[id].s&&!BL[id].box&&!BL[id].liq&&id!=13&&!getBlock(x,y+1,z))setBlock(x,y+1,z,B.snow_layer,0);
  else if(id==B.snow_layer&&weather>0&&(getMeta(x,y,z)&7)<2&&Math.random()<.5)setBlock(x,y,z,id,(getMeta(x,y,z)&7)+1)}}


/* ================= P4B: inventário estilo MC, sistema de crafting, chat ================= */
function maxStack(id){if(id<IB)return 64;const it=IT[id];if(!it)return 64;
 if(it.tool||it.armor!==undefined||it.boat||['bow','crossbow','shield','shears','flint_steel','fishing_rod','carrot_stick','warped_stick','water_bucket','lava_bucket','saddle','golden_apple'].includes(it.key))return 1;
 if(['bucket','snowball','egg','ender_pearl'].includes(it.key))return 16;return 64}
function addInv(id,n){const mx=maxStack(id);for(let i=0;i<36&&n>0;i++){const s=inv[i];if(s&&s.id==id&&s.n<mx){const a=Math.min(n,mx-s.n);s.n+=a;n-=a}}
 for(let i=0;i<36&&n>0;i++)if(!inv[i]){const a=Math.min(n,mx);inv[i]={id,n:a};n-=a}return n}
/* ---------- receitas em grade (formas/sem forma, 2x2 e 3x3, espelhadas) ---------- */
const CR=[];
const shaped=(out,n,rows,map)=>{if(out===undefined)return;const h=rows.length,w=rows[0].length;CR.push({k:'s',w,h,pat:rows.map(r=>[...r].map(c=>c==' '?null:map[c])),out,n})};
const shapeless=(out,n,ing)=>{if(out===undefined)return;CR.push({k:'l',ing,out,n})};
const ingOk=(ing,id)=>ing==null?id==null:id==null?false:(typeof ing=='number'?ing===id:typeof ing=='string'?(TAG[ing]||[]).includes(id):ing.includes(id));
function craftMatch(cells,gw){let minx=9,maxx=-1,miny=9,maxy=-1,cnt=0;cells.forEach((s,i)=>{if(s){const x=i%gw,y=(i/gw)|0;minx=Math.min(minx,x);maxx=Math.max(maxx,x);miny=Math.min(miny,y);maxy=Math.max(maxy,y);cnt++}});if(!cnt)return null;
 const w=maxx-minx+1,h=maxy-miny+1,get=(x,y)=>{const s=cells[(y+miny)*gw+x+minx];return s?s.id:null};
 for(const r of CR){if(r.k=='s'){if(r.w!=w||r.h!=h)continue;for(const mir of[false,true]){let ok=true;for(let y=0;y<h&&ok;y++)for(let x=0;x<w;x++){if(!ingOk(r.pat[y][mir?w-1-x:x],get(x,y))&&!(r.pat[y][mir?w-1-x:x]==null&&get(x,y)==null)){ok=false;break}}if(ok)return r}}
  else{if(r.ing.length!=cnt)continue;const used=Array(cnt).fill(false);let ok=true;for(const s of cells){if(!s)continue;let f=-1;for(let j=0;j<cnt;j++)if(!used[j]&&ingOk(r.ing[j],s.id)){f=j;break}if(f<0){ok=false;break}used[f]=true}if(ok)return r}}
 return null}
const crCache=new Map();
function craftOut(cells,gw){const key=gw+':'+cells.map(s=>s?s.id:0).join(',');let r=crCache.get(key);if(r===undefined){r=craftMatch(cells,gw)||null;crCache.set(key,r)}return r?{id:r.out,n:r.n}:null}
function craftTake(cells){for(let i=0;i<cells.length;i++){const s=cells[i];if(s){s.n--;if(!s.n)cells[i]=null}}}
function buildRecipes(){
 TAG.wslab=ALLW.map(w=>SLAB[WS[w].planks]).filter(x=>x);const ST=I.stick,IR=I.iron_ingot;
 for(const w of ALLW){const S=WS[w],pl=S.planks;shapeless(pl,4,[[S.log,S.slog,S.wood,S.swood]]);
  shaped(SLAB[pl],6,['ppp'],{p:pl});shaped(STAIR[pl],4,['p  ','pp ','ppp'],{p:pl});shaped(B['fence_'+pl],3,['psp','psp'],{p:pl,s:ST});shaped(B['gate_'+w],1,['sps','sps'],{p:pl,s:ST});
  shaped(I['door_'+w],3,['pp','pp','pp'],{p:pl});shaped(B['trap_'+w],2,['ppp','ppp'],{p:pl});shapeless(B['wbutton_'+w],1,[pl]);shaped(B['wplate_'+w],1,['pp'],{p:pl});
  shaped(B['sign_'+w],3,['ppp','ppp',' s '],{p:pl,s:ST});shaped(B['hsign_'+w],2,['c c','sss','sss'],{c:B.chain,s:S.slog});if(I['boat_'+w]!==undefined){shaped(I['boat_'+w],1,['p p','ppp'],{p:pl});shapeless(I['cboat_'+w],1,[I['boat_'+w],B.chest])}}
 shaped(ST,4,['p','p'],{p:'planks'});shaped(22,1,['pp','pp'],{p:'planks'});shaped(B.chest,1,['ppp','p p','ppp'],{p:'planks'});shaped(B.barrel,1,['psp','p p','psp'],{p:'planks',s:'wslab'});
 shaped(B.furnace,1,['ccc','c c','ccc'],{c:'cobble'});shaped(B.torch,4,['c','s'],{c:'coalany',s:ST});shaped(B.ladder,3,['s s','sss','s s'],{s:ST});shaped(I.bowl,4,['p p',' p '],{p:'planks'});
 for(const[m,ing]of[['wooden','planks'],['stone','cobble'],['iron',IR],['golden',I.gold_ingot],['diamond',I.diamond]]){const o={m:ing,s:ST};
  shaped(I[m+'_pickaxe'],1,['mmm',' s ',' s '],o);shaped(I[m+'_axe'],1,['mm','ms',' s'],o);shaped(I[m+'_shovel'],1,['m','s','s'],o);shaped(I[m+'_hoe'],1,['mm',' s',' s'],o);shaped(I[m+'_sword'],1,['m','m','s'],o)}
 for(const[m,ing]of[['leather',I.leather],['iron',IR],['golden',I.gold_ingot],['diamond',I.diamond]]){const o={m:ing};shaped(I[m+'_helmet'],1,['mmm','m m'],o);shaped(I[m+'_chestplate'],1,['m m','mmm','mmm'],o);shaped(I[m+'_leggings'],1,['mmm','m m','m m'],o);shaped(I[m+'_boots'],1,['m m','m m'],o)}
 shaped(I.bucket,1,['i i',' i '],{i:IR});shaped(I.shears,1,[' i','i '],{i:IR});shapeless(I.flint_steel,1,[IR,I.flint]);shaped(I.bow,1,[' sw','s w',' sw'],{s:ST,w:I.string});shaped(I.arrow,4,['f','s','e'],{f:I.flint,s:ST,e:I.feather});
 shaped(I.bread,1,['www'],{w:I.wheat});shapeless(I.sugar,1,[B.sugar_cane]);shaped(I.paper,3,['sss'],{s:B.sugar_cane});shapeless(I.book,1,[I.paper,I.paper,I.paper,I.leather]);shaped(B.bookshelf,1,['ppp','bbb','ppp'],{p:'planks',b:I.book});shapeless(I.bone_meal,3,[I.bone]);
 shaped(25,1,['dd','dd'],{d:I.glowdust});shaped(21,1,['ss','ss'],{s:5});shaped(B.stonebr,4,['ss','ss'],{s:3});shaped(20,1,['bb','bb'],{b:I.brick});shaped(B.quartz_block,1,['qq','qq'],{q:I.quartz});
 for(const[a,b]of[['polished_granite','granite'],['polished_diorite','diorite'],['polished_andesite','andesite']])shaped(B[a],4,['ss','ss'],{s:B[b]});
 for(const[b,i]of[['iron_block','iron_ingot'],['gold_block','gold_ingot'],['diamond_block','diamond'],['emerald_block','emerald'],['lapis_block','lapis'],['redstone_block','redstone'],['coal_block','coal'],['copper_block','copper_ingot']]){shaped(B[b],1,['iii','iii','iii'],{i:I[i]});shapeless(I[i],9,[B[b]])}
 shaped(23,1,['gsg','sgs','gsg'],{g:I.gunpowder,s:5});shaped(B.lever,1,['s','c'],{s:ST,c:'cobble'});shapeless(B.button,1,[3]);shaped(B.plate,1,['ss'],{s:3});shaped(B.rtorch,1,['r','s'],{r:I.redstone,s:ST});
 shaped(B.lamp,1,[' r ','rgr',' r '],{r:I.redstone,g:25});shaped(B.piston,1,['ppp','cic','crc'],{p:'planks',c:'cobble',i:IR,r:I.redstone});shaped(B.hopper,1,['i i','ici',' i '],{i:IR,c:B.chest});
 shaped(B.dropper,1,['ccc','c c','crc'],{c:'cobble',r:I.redstone});shaped(B.dispenser,1,['ccc','cbc','crc'],{c:'cobble',b:I.bow,r:I.redstone});shaped(B.daylight_detector,1,['ggg','qqq','sss'],{g:19,q:I.quartz,s:'wslab'});
 shaped(B.jukebox,1,['ppp','pdp','ppp'],{p:'planks',d:I.diamond});shaped(B.note_block,1,['ppp','prp','ppp'],{p:'planks',r:I.redstone});shaped(B.composter,1,['s s','s s','sss'],{s:'wslab'});shaped(B.cauldron,1,['i i','i i','iii'],{i:IR});
 shaped(B.anvil,1,['bbb',' i ','iii'],{b:B.iron_block,i:IR});shaped(B.lantern,1,['nnn','ntn','nnn'],{n:I.iron_nugget,t:'torchany'});shaped(B.campfire,1,[' s ','scs','lll'],{s:ST,c:'coalany',l:'logsany'});
 shaped(B.armor_stand,1,['sss',' s ','sbs'],{s:ST,b:SLAB[3]});shaped(B.item_frame,1,['sss','sls','sss'],{s:ST,l:I.leather});shaped(B.scaffolding,6,['bsb','b b','b b'],{b:WS.bamboo.log,s:I.string});
 shaped(B.iron_bars,16,['iii','iii'],{i:IR});shaped(B.chain,1,['n','i','n'],{n:I.iron_nugget,i:IR});shaped(B.wool_white,1,['ss','ss'],{s:I.string});shaped(B.loom,1,['ss','pp'],{s:I.string,p:'planks'});
 shaped(B.lectern,1,['sss',' b ',' s '],{s:'wslab',b:B.bookshelf});shaped(B.cartography_table,1,['pp','pp','pp'],{p:'planks'});shaped(B.smithing_table,1,['ii','pp','pp'],{i:IR,p:'planks'});shaped(B.fletching_table,1,['ff','pp','pp'],{f:I.flint,p:'planks'});
 shaped(B.stonecutter,1,[' i ','sss'],{i:IR,s:3});shaped(I.golden_apple,1,['ggg','gag','ggg'],{g:I.gold_ingot,a:I.apple});shaped(I.golden_carrot,1,['ggg','gcg','ggg'],{g:I.gold_nugget,c:I.carrot});
 shapeless(B.jack_o_lantern,1,[B.carved_pumpkin,'torchany']);shapeless(B.carved_pumpkin,1,[B.pumpkin,I.shears]);shapeless(I.ender_eye,1,[I.ender_pearl,I.blaze_rod]);shapeless(I.chest_dummy,1,[]);
 for(const c in WCOL){shaped(B['bed_'+c],1,['www','ppp'],{w:B['wool_'+c],p:'planks'});shaped(B['carpet_'+c],3,['ww'],{w:B['wool_'+c]});shaped(B['spane_'+c],16,['ggg','ggg'],{g:B['sglass_'+c]})}
 for(const id in SLAB){shaped(SLAB[id],6,['bbb'],{b:+id})}for(const id in STAIR){shaped(STAIR[id],4,['b  ','bb ','bbb'],{b:+id})}for(const id in WALLS){shaped(WALLS[id],6,['bbb','bbb'],{b:+id})}
 // reservas: receitas antigas ainda sem grade viram "sem forma" quando couberem em 9 espaços
 const have=new Set(CR.map(r=>r.out));for(const[o,n,ing]of RECIPES){if(have.has(o))continue;const flat=[];for(const[x,k]of ing)for(let i=0;i<k;i++)flat.push(x);if(flat.length&&flat.length<=9)shapeless(o,n,flat)}}
CR.length=0;
/* ---------- interface de inventário ---------- */
let INVM='survival',cursor=null,hoverSl=null,ISL=[],ITB=[],crTab=0,crScroll=0,crSearch='',lastClk={t:0,sl:null},IPR={x:0,y:0,w:0,h:0};
const CT=Array(9).fill(null),CI=Array(4).fill(null),OFF=[null];
function openInv(mode){invOpen=true;INVM=mode||(gm==1?'creative':'survival');UI.cont=null;UI.held=null;cursor=null;document.exitPointerLock();for(const k in keys)keys[k]=false}
function openCont(c){openInv('cont');UI.cont=c}
function closeInv(){for(const a of[CT,CI]){for(let i=0;i<a.length;i++)if(a[i]){const s=a[i];a[i]=null;if(addInv(s.id,s.n)>0)spawnItem(P.x,P.y+1.2,P.z,s.id,s.n)}}
 if(cursor){if(addInv(cursor.id,cursor.n)>0)spawnItem(P.x,P.y+1.2,P.z,cursor.id,cursor.n);cursor=null}invOpen=false;UI.cont=null;INVM='survival';hc.requestPointerLock()}
const KEYOF={};for(const k in B)KEYOF[B[k]]=k;
const COLRX=/^(wool_|carpet_|conc_|terra_|glazed_|sglass_|spane_|bed_|candle|shulker_|cpowder_)/;
function catOf(id){if(id<IB){const b=BL[id],k=KEYOF[id]||'';if(id==B.spawner)return 7;if(COLRX.test(k)||b.bed||b.sign||b.frame||b.candle||b.pane||k=='tinted_glass'||k=='painting')return 1;
  if(b.rs||b.cont||b.door||b.trap||b.gate||id==23||b.station||b.craft||b.juke||b.note||b.bell||b.composter||b.cauldron)return 3;if(b.cross||b.leaf||b.oreXp||(b.mat=='d'&&b.s&&!b.box)||b.liq||/coral|ice|snow|mushroom|moss|amethyst|sculk|mud|clay|sapling/.test(k))return 2;
  if(b.box&&!b.slab&&!b.stairs&&!b.fence)return 1;return 0}
 const it=IT[id];if(it.egg)return 7;if(it.key=='redstone'||it.key=='glowdust'||it.key=='music_disc')return 3;
 if(it.tool||it.armor!==undefined||it.boat||['bow','crossbow','shield','shears','flint_steel','fishing_rod','bucket','water_bucket','lava_bucket','arrow','compass','clock','saddle','carrot_stick','warped_stick'].includes(it.key))return 5;return 6}
let crLists=null;const crCats=()=>{if(!crLists){crLists=[[],[],[],[],[],[],[],[]];for(const id of ALLIDS){const c=catOf(id);if(c>=0)crLists[c].push(id)}}return crLists};
const CRTABS=[['Blocos de construção|Building blocks',()=>B.stonebr,1,0],['Decoração|Decoration',()=>B.glazed_red,1,1],['Natureza|Nature',()=>1,1,2],['Redstone e funcionais|Redstone',()=>I.redstone,1,3],['Busca|Search',()=>I.compass,1,4],
 ['Ferramentas e combate|Tools & combat',()=>I.iron_pickaxe,0,5],['Alimentos e materiais|Food & materials',()=>I.apple,0,6],['Ovos geradores|Spawn eggs',()=>I.egg_pig,0,7],['Inventário|Inventory',()=>22,0,8]];
const nz2=s=>s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');
function panelBox(g,x,y,w,h){g.fillStyle='#000';g.fillRect(x,y,w,h);g.fillStyle='#c6c6c6';g.fillRect(x+1,y+1,w-2,h-2);g.fillStyle='#fff';g.fillRect(x+1,y+1,w-3,2);g.fillRect(x+1,y+1,2,h-3);g.fillStyle='#555';g.fillRect(x+2,y+h-3,w-3,2);g.fillRect(x+w-3,y+2,2,h-3)}
function slotBox(g,x,y){g.fillStyle='#373737';g.fillRect(x,y,18,18);g.fillStyle='#fff';g.fillRect(x+1,y+17,17,1);g.fillRect(x+17,y+1,1,17);g.fillStyle='#8b8b8b';g.fillRect(x+1,y+1,16,16)}
const addSlot=(g,x,y,sl)=>{if(!IMGP)slotBox(g,x,y);sl.x=x;sl.y=y;ISL.push(sl)};
function drawPreview(g,cx,y,sc){const k=skinCv.width/64,leg=SKH<=32,sub=(u,v,w,h,dx,dy,flip)=>{g.save();if(flip){g.translate(dx+w*sc,dy);g.scale(-1,1);g.drawImage(skinCv,u*k,v*k,w*k,h*k,0,0,w*sc,h*sc)}else g.drawImage(skinCv,u*k,v*k,w*k,h*k,dx,dy,w*sc,h*sc);g.restore()},bx=cx-4*sc;
 sub(8,8,8,8,bx,y);sub(40,8,8,8,bx,y);sub(20,20,8,12,bx,y+8*sc);sub(44,20,4,12,bx-4*sc,y+8*sc);if(leg)sub(44,20,4,12,bx+8*sc,y+8*sc,true);else sub(36,52,4,12,bx+8*sc,y+8*sc);
 sub(4,20,4,12,bx,y+20*sc);if(leg)sub(4,20,4,12,bx+4*sc,y+20*sc,true);else sub(20,52,4,12,bx+4*sc,y+20*sc)}
function invRows(g,ox,oy,x0,yMain,yHot){for(let r=0;r<3;r++)for(let c=0;c<9;c++){const i=9+9*r+c;addSlot(g,ox+x0+18*c,oy+yMain+18*r,{kind:'inv',i,get:()=>inv[i],set:v=>{inv[i]=v}})}
 for(let c=0;c<9;c++)addSlot(g,ox+x0+18*c,oy+yHot,{kind:'inv',i:c,get:()=>inv[c],set:v=>{inv[c]=v}})}
function armorSlots(g,x,y,vert){for(let i=0;i<4;i++)addSlot(g,vert?x:x+18*i,vert?y+18*i:y,{kind:'armor',i,get:()=>armor[i]?{id:armor[i],n:1}:null,set:v=>{armor[i]=v?v.id:0},accept:s=>ARM[s.id]&&ARM[s.id].armor==i})}
function arrowGlyph(g,x,y,fill){if(IMGP){if(fill>0){g.fillStyle='rgba(255,255,255,.6)';g.fillRect(x,y+5,Math.round(22*fill),6)}return}g.fillStyle='#8b8b8b';g.fillRect(x,y+5,22,6);g.fillRect(x+16,y+1,2,14);g.fillRect(x+18,y+3,2,10);g.fillRect(x+20,y+5,2,6);if(fill>0){g.fillStyle='#fff';g.fillRect(x,y+5,Math.round(22*fill),6)}}
function buildSurvival(g,ox,oy){bgPanel(g,'inv',ox,oy,176,166);armorSlots(g,ox+8,oy+8,true);if(!IMGP){g.fillStyle='#000';g.fillRect(ox+26,oy+8,51,70);g.fillStyle='#2a2a2e';g.fillRect(ox+27,oy+9,49,68)}drawPreview(g,ox+51,oy+14,2.1);
 addSlot(g,ox+77,oy+62,{kind:'off',get:()=>OFF[0],set:v=>{OFF[0]=v}});mtx(g,TL('Crafting','Criação'),ox+97,oy+14,'#404040');
 for(let i=0;i<4;i++)addSlot(g,ox+98+18*(i%2),oy+18+18*(i>>1),{kind:'craft',get:()=>CI[i],set:v=>{CI[i]=v}});arrowGlyph(g,ox+127,oy+28,0);
 addSlot(g,ox+154,oy+28,{kind:'out',get:()=>craftOut(CI,2),take:()=>craftTake(CI)});invRows(g,ox,oy,8,84,142);return{w:176,h:166}}
function buildTable(g,ox,oy){bgPanel(g,'crafting',ox,oy,176,166);mtx(g,TL('Crafting','Criação'),ox+28,oy+14,'#404040');
 for(let i=0;i<9;i++)addSlot(g,ox+30+18*(i%3),oy+17+18*((i/3)|0),{kind:'craft',get:()=>CT[i],set:v=>{CT[i]=v}});arrowGlyph(g,ox+90,oy+35,0);
 addSlot(g,ox+124,oy+35,{kind:'out',get:()=>craftOut(CT,3),take:()=>craftTake(CT)});mtx(g,TL('Inventory','Inventário'),ox+8,oy+80,'#404040');invRows(g,ox,oy,8,84,142);return{w:176,h:166}}
function buildCont(g,ox,oy){const c=UI.cont;if(!c){return buildSurvival(g,ox,oy)}const N={chest:'Baú',dchest:'Baú grande',furnace:'Fornalha',hopper:'Funil',dropper:'Soltador/Dispensador',barrel:'Barril',shulker:'Caixa de shulker',ender:'Baú do Ender'};
 if(c.t=='furnace'){bgPanel(g,'furnace',ox,oy,176,166);mtx(g,N.furnace,ox+60,oy+14,'#404040');
  addSlot(g,ox+56,oy+17,{kind:'in',get:()=>c.s[0],set:v=>{c.s[0]=v}});addSlot(g,ox+56,oy+53,{kind:'fuel',get:()=>c.s[1],set:v=>{c.s[1]=v},accept:s=>!!FUEL[s.id]});
  addSlot(g,ox+116,oy+35,{kind:'fout',get:()=>c.s[2],set:v=>{c.s[2]=v},noPlace:true});{const pr=Math.min(1,c.prog/10),fl=c.burn>0?Math.max(0,Math.min(1,c.burn/c.bm)):0;
  if(IMGP){const k=GUI.furnace.width/256;if(pr>0)g.drawImage(GUI.furnace,176*k,14*k,Math.round(24*pr)*k,17*k,ox+79,oy+34,Math.round(24*pr),17);if(fl>0){const h=Math.ceil(14*fl);g.drawImage(GUI.furnace,176*k,(14-h)*k,14*k,h*k,ox+56,oy+36+14-h,14,h)}}
  else{arrowGlyph(g,ox+79,oy+34,pr);g.fillStyle='#3a3a3a';g.fillRect(ox+57,oy+37,14,14);if(fl>0){g.fillStyle='#ff9a1f';g.fillRect(ox+57,oy+37+Math.round(14*(1-fl)),14,Math.ceil(14*fl))}}}
  mtx(g,TL('Inventory','Inventário'),ox+8,oy+80,'#404040');invRows(g,ox,oy,8,84,142);return{w:176,h:166}}
 if(c.t=='hopper'){bgPanel(g,'hopper',ox,oy,176,133);mtx(g,N.hopper,ox+8,oy+14,'#404040');for(let i=0;i<5;i++)addSlot(g,ox+44+18*i,oy+20,{kind:'cont',get:()=>c.s[i],set:v=>{c.s[i]=v}});mtx(g,TL('Inventory','Inventário'),ox+8,oy+44,'#404040');invRows(g,ox,oy,8,51,109);return{w:176,h:133}}
 if(c.t=='dropper'){bgPanel(g,'dispenser',ox,oy,176,166);mtx(g,N.dropper,ox+62,oy+14,'#404040');for(let i=0;i<9;i++)addSlot(g,ox+62+18*(i%3),oy+17+18*((i/3)|0),{kind:'cont',get:()=>c.s[i],set:v=>{c.s[i]=v}});mtx(g,TL('Inventory','Inventário'),ox+8,oy+72,'#404040');invRows(g,ox,oy,8,84,142);return{w:176,h:166}}
 const n=Math.ceil(c.s.length/9),h=114+18*n;bgPanel(g,'g54',ox,oy,176,h,n);mtx(g,N[c.t]||'Contêiner',ox+8,oy+14,'#404040');
 for(let i=0;i<c.s.length;i++)addSlot(g,ox+8+18*(i%9),oy+18+18*((i/9)|0),{kind:'cont',get:()=>c.s[i],set:v=>{c.s[i]=v}});mtx(g,TL('Inventory','Inventário'),ox+8,oy+18*n+28,'#404040');invRows(g,ox,oy,8,18*n+31,18*n+89);return{w:176,h}}
function buildCreative(g,ox,oy){const tab=CRTABS[crTab];ITB=[];bgPanel(g,'ctab',ox,oy,195,136);
 CRTABS.forEach((t,i)=>{const top=t[2],tx=top?ox+29*t[3]:(i==8?ox+195-29:ox+29*(i-5)),y=top?oy-26:oy+132,sel=crTab==i,nm=t[0].split('|');g.fillStyle='#000';g.fillRect(tx,y,28,28);g.fillStyle=sel?'#c6c6c6':'#7b7b7b';g.fillRect(tx+1,y+1,26,26);icon(t[1](),tx+6,y+6,16);ITB.push({x:tx,y,w:28,h:28,fn:()=>{crTab=i;crScroll=0},tip:OPT.lang=='en'?nm[1]:nm[0]})});
 {const nm=CRTABS[crTab][0].split('|');mtx(g,OPT.lang=='en'?nm[1]:nm[0],ox+8,oy+14,'#404040')}
 if(tab[3]==8){armorSlots(g,ox+9,oy+6,false);addSlot(g,ox+81,oy+6,{kind:'off',get:()=>OFF[0],set:v=>{OFF[0]=v}});g.fillStyle='#000';g.fillRect(ox+120,oy+4,60,48);g.fillStyle='#2a2a2e';g.fillRect(ox+121,oy+5,58,46);drawPreview(g,ox+150,oy+7,2.1);
  for(let r=0;r<3;r++)for(let c=0;c<9;c++){const i=9+9*r+c;addSlot(g,ox+9+18*c,oy+54+18*r,{kind:'inv',i,get:()=>inv[i],set:v=>{inv[i]=v}})}addSlot(g,ox+173-9+9,oy+112,{kind:'trash',get:()=>null,set:()=>{}})}
 else{const lists=crCats();let list;if(tab[3]==4){const q=nz2(crSearch);list=ALLIDS.filter(id=>!q||nz2(nameOf(id)).includes(q));g.fillStyle='#000';g.fillRect(ox+80,oy+4,106,12);g.fillStyle='#fff';g.fillRect(ox+81,oy+5,104,10);g.fillStyle='#000';g.fillRect(ox+82,oy+6,102,8);mtx(g,crSearch+(Math.floor(performance.now()/450)%2?'_':''),ox+84,oy+13,'#fff','left',8)}else list=lists[tab[3]];
  const rows=Math.ceil(list.length/9),maxS=Math.max(0,rows-5);crScroll=Math.max(0,Math.min(maxS,crScroll));
  for(let r=0;r<5;r++)for(let c=0;c<9;c++){const idx=(r+crScroll)*9+c;addSlot(g,ox+9+18*c,oy+18+18*r,{kind:'pal',get:()=>list[idx]?{id:list[idx],n:1}:null,set:()=>{}})}
  g.fillStyle='#8b8b8b';g.fillRect(ox+175,oy+18,12,90);const hh=maxS?Math.max(15,Math.round(90*5/rows)):90,hy=maxS?Math.round((90-hh)*crScroll/maxS):0;g.fillStyle='#c6c6c6';g.fillRect(ox+176,oy+19+hy,10,hh-2);g.fillStyle='#fff';g.fillRect(ox+176,oy+19+hy,10,1)}
 if(tab[3]!=8)for(let c=0;c<9;c++)addSlot(g,ox+9+18*c,oy+112,{kind:'inv',i:c,get:()=>inv[c],set:v=>{inv[c]=v}});
 return{w:195,h:136}}
function drawInv(){const g=hud,s=GS(),gw=W/s,gh=HH/s;ISL=[];ITB=[];hoverSl=null;g.save();g.setTransform(s,0,0,s,0,0);g.imageSmoothingEnabled=false;g.fillStyle='rgba(0,0,0,.6)';g.fillRect(0,0,gw,gh);
 const dims=INVM=='creative'?{w:195,h:136}:INVM=='table'?{w:176,h:166}:INVM=='cont'&&UI.cont?{w:176,h:UI.cont.t=='hopper'?133:UI.cont.t=='furnace'||UI.cont.t=='dropper'?166:114+18*Math.ceil(UI.cont.s.length/9)}:{w:176,h:166};
 const ox=Math.floor((gw-dims.w)/2),oy=Math.floor((gh-dims.h)/2);IPR={x:ox,y:oy,w:dims.w,h:dims.h};
 if(INVM=='creative')buildCreative(g,ox,oy);else if(INVM=='table')buildTable(g,ox,oy);else if(INVM=='cont')buildCont(g,ox,oy);else buildSurvival(g,ox,oy);
 const mx=UI.mx/s,my=UI.my/s;let tip=null;
 for(const sl of ISL){const st=sl.get();if(mx>=sl.x&&mx<sl.x+18&&my>=sl.y&&my<sl.y+18){hoverSl=sl;g.fillStyle='rgba(255,255,255,.5)';g.fillRect(sl.x+1,sl.y+1,16,16);if(st)tip=nameOf(st.id)}
  if(st){icon(st.id,sl.x+1,sl.y+1,16);if(st.n>1&&sl.kind!='pal')mtx(g,''+st.n,sl.x+18,sl.y+17,'#fff','right',8)}}
 for(const t of ITB)if(mx>=t.x&&mx<t.x+t.w&&my>=t.y&&my<t.y+t.h)tip=t.tip;
 if(cursor){icon(cursor.id,mx-8,my-8,16);if(cursor.n>1)mtx(g,''+cursor.n,mx+9,my+9,'#fff','right',8)}
 else if(tip){const tw=Math.max(40,tip.length*5+10),tx=Math.min(mx+10,gw-tw-2),ty=Math.max(2,my-6);g.fillStyle='#100010';g.fillRect(tx,ty,tw,14);g.strokeStyle='#2d0a63';g.lineWidth=1;g.strokeRect(tx+.5,ty+.5,tw-1,13);mtx(g,tip,tx+5,ty+10,'#fff','left',8)}
 g.restore()}
/* ---------- cliques (esquerdo/direito/shift/duplo/teclas numéricas) ---------- */
function putArr(arr,idxs,st){const mx=maxStack(st.id);for(const i of idxs){const t=arr[i];if(t&&t.id==st.id&&t.n<mx){const a=Math.min(st.n,mx-t.n);t.n+=a;st.n-=a;if(!st.n)return 0}}for(const i of idxs)if(!arr[i]){const a=Math.min(st.n,mx);arr[i]={id:st.id,n:a};st.n-=a;if(!st.n)return 0}return st.n}
const range=(a,b)=>{const r=[];for(let i=a;i<b;i++)r.push(i);return r};
function moveToInv(st){let l=putArr(inv,range(9,36),st);if(l)l=putArr(inv,range(0,9),st);return l}
function quickMove(sl){const st=sl.get();if(!st)return;let left=st.n;
 if(sl.kind=='pal'){addInv(st.id,maxStack(st.id));return}
 if(sl.kind!='inv'){const t={id:st.id,n:st.n};left=moveToInv(t);if(left<=0)sl.set(null);else st.n=left;return}
 const t={id:st.id,n:st.n};
 if(INVM=='cont'&&UI.cont){const c=UI.cont;if(c.t=='furnace'){const i=SMELT[t.id]?0:FUEL[t.id]?1:-1;left=i>=0?putArr(c.s,[i],t):(sl.i<9?putArr(inv,range(9,36),t):putArr(inv,range(0,9),t))}else left=putArr(c.s,range(0,c.s.length),t)}
 else if(INVM=='survival'&&ARM[t.id]&&!armor[ARM[t.id].armor]){armor[ARM[t.id].armor]=t.id;left=0}
 else left=sl.i<9?putArr(inv,range(9,36),t):putArr(inv,range(0,9),t);
 if(left<=0)sl.set(null);else st.n=left}
function outputClick(sl,btn,shift){const r=sl.get();if(!r)return;
 if(shift){for(let n=0;n<64;n++){const rr=sl.get();if(!rr)break;const probe={id:rr.id,n:rr.n};const room=inv.reduce((a,x)=>a+(!x?maxStack(rr.id):x.id==rr.id?maxStack(rr.id)-x.n:0),0);if(room<rr.n)break;addInv(rr.id,rr.n);sl.take()}return}
 if(cursor&&(cursor.id!=r.id||cursor.n+r.n>maxStack(r.id)))return;if(cursor)cursor.n+=r.n;else cursor={id:r.id,n:r.n};sl.take();sfx('place')}
function invSlotClick(sl,btn,shift){const cur=sl.get();
 if(sl.kind=='out'){outputClick(sl,btn,shift);return}
 if(sl.kind=='trash'){if(cursor)cursor=null;return}
 if(sl.kind=='pal'){if(!cur)return;if(shift){addInv(cur.id,maxStack(cur.id));return}if(btn==0){if(cursor)cursor=null;else cursor={id:cur.id,n:maxStack(cur.id)}}else{if(cursor&&cursor.id==cur.id)cursor.n=Math.min(maxStack(cur.id),cursor.n+1);else cursor={id:cur.id,n:1}}return}
 if(sl.noPlace){if(cur&&!cursor){cursor=cur;sl.set(null)}else if(cur&&cursor&&cursor.id==cur.id&&cursor.n+cur.n<=maxStack(cur.id)){cursor.n+=cur.n;sl.set(null)}return}
 if(shift){quickMove(sl);return}
 const acc=v=>!sl.accept||sl.accept(v);
 if(btn==0){if(!cursor){if(cur){cursor=cur;sl.set(null)}}else{if(!acc(cursor))return;
   if(!cur){sl.set(cursor);cursor=null}else if(cur.id==cursor.id){const a=Math.min(cursor.n,maxStack(cur.id)-cur.n);cur.n+=a;cursor.n-=a;if(!cursor.n)cursor=null}else{sl.set(cursor);cursor=cur}}}
 else if(btn==2){if(!cursor){if(cur){const h=Math.ceil(cur.n/2);cursor={id:cur.id,n:h};cur.n-=h;if(!cur.n)sl.set(null)}}else{if(!acc(cursor))return;
   if(!cur){sl.set({id:cursor.id,n:1});cursor.n--;if(!cursor.n)cursor=null}else if(cur.id==cursor.id&&cur.n<maxStack(cur.id)){cur.n++;cursor.n--;if(!cursor.n)cursor=null}else{sl.set(cursor);cursor=cur}}}}
function collectAll(){if(!cursor)return;const mx=maxStack(cursor.id);for(const sl of ISL){if(cursor.n>=mx)break;if(sl.kind=='out'||sl.kind=='pal'||sl.kind=='trash'||sl.noPlace)continue;const st=sl.get();if(st&&st.id==cursor.id){const a=Math.min(mx-cursor.n,st.n);cursor.n+=a;st.n-=a;if(!st.n)sl.set(null)}}}
function invMouse(e){const s=GS(),mx=UI.mx/s,my=UI.my/s;
 for(const t of ITB)if(mx>=t.x&&mx<t.x+t.w&&my>=t.y&&my<t.y+t.h){t.fn();sfx('click');return}
 for(let i=ISL.length-1;i>=0;i--){const sl=ISL[i];if(mx>=sl.x&&mx<sl.x+18&&my>=sl.y&&my<sl.y+18){const now=performance.now();
   if(e.button==0&&!e.shiftKey&&cursor&&lastClk.sl===sl&&now-lastClk.t<350&&!['out','pal','trash'].includes(sl.kind)){collectAll();lastClk={t:0,sl:null};return}
   lastClk={t:now,sl};invSlotClick(sl,e.button,e.shiftKey);return}}
 if(cursor&&!(mx>=IPR.x&&mx<IPR.x+IPR.w&&my>=IPR.y&&my<IPR.y+IPR.h)){if(e.button==0){spawnItem(P.x-Math.sin(P.yaw)*.8,P.y+1.4,P.z-Math.cos(P.yaw)*.8,cursor.id,cursor.n);cursor=null}else{spawnItem(P.x-Math.sin(P.yaw)*.8,P.y+1.4,P.z-Math.cos(P.yaw)*.8,cursor.id,1);cursor.n--;if(!cursor.n)cursor=null}}}
function invWheel(e){if(INVM=='creative'&&CRTABS[crTab][3]!=8)crScroll=Math.max(0,crScroll+Math.sign(e.deltaY))}
function invHoverKey(n){const sl=hoverSl;if(!sl)return false;
 if(sl.kind=='pal'){const st=sl.get();if(st)inv[n]={id:st.id,n:maxStack(st.id)};return true}if(sl.kind=='out'||sl.kind=='trash'||sl.noPlace)return true;if(sl.kind=='inv'&&sl.i==n)return true;
 const a=inv[n],b=sl.get();if(a&&sl.accept&&!sl.accept(a))return true;sl.set(a);inv[n]=b;return true}
function invDropKey(ctrl){const sl=hoverSl;if(!sl||sl.kind=='pal'||sl.kind=='trash'||sl.kind=='out')return true;const st=sl.get();if(!st)return true;const n=ctrl?st.n:1;spawnItem(P.x-Math.sin(P.yaw)*.8,P.y+1.4,P.z-Math.cos(P.yaw)*.8,st.id,n);st.n-=n;if(st.n<=0)sl.set(null);return true}
function invText(ev){if(!(INVM=='creative'&&CRTABS[crTab][3]==4))return false;if(ev.code=='Backspace'){crSearch=crSearch.slice(0,-1);crScroll=0;ev.preventDefault();return true}if(ev.code=='Escape')return false;if(ev.key&&ev.key.length==1&&!ev.ctrlKey){crSearch+=ev.key;crScroll=0;ev.preventDefault();return true}return false}
/* ---------- chat estilo Minecraft ---------- */
let PNAME=(()=>{try{return lsh.getItem('mcjs_name')||'Jogador'}catch(e){return'Jogador'}})();
const CHAT={open:false,text:'',hist:[],hi:-1,scroll:0,tabi:0,tabBase:''};
const CMDS=['execute','worldborder','particle','help','gamemode','time','weather','tp','give','summon','kill','heal','feed','clear','peaceful','difficulty','gamerule','effect','xp','setblock','fill','clone','fly','speed','fov','sens','spawnpoint','dimension','locate','biome','enchant','say','me','list','rd','save','load','skin','pack','view','armor','seed','msg','friend','connect','disconnect','server'];
function openChat(pre){CHAT.open=true;CHAT.text=pre||'';CHAT.hi=-1;CHAT.scroll=0;CHAT.tabi=0;document.exitPointerLock();for(const k in keys)keys[k]=false}
function closeChat(){CHAT.open=false;hc.requestPointerLock()}
function tabComplete(){const t=CHAT.text;if(t[0]=='/'&&!t.includes(' ')){if(!CHAT.tabBase||!t.startsWith('/'+CHAT.tabBase)&&CHAT.tabi==0)CHAT.tabBase=t.slice(1);const m=CMDS.filter(c=>c.startsWith(CHAT.tabBase));if(m.length){CHAT.text='/'+m[CHAT.tabi%m.length];CHAT.tabi++}}
 else{const w=t.split(' '),last=w[w.length-1].toLowerCase(),names=[...FRIENDS.map(f=>f.name),...Object.values(NET.players).map(p=>p.name)].filter(n=>n.toLowerCase().startsWith(last));if(names.length){w[w.length-1]=names[CHAT.tabi%names.length];CHAT.text=w.join(' ');CHAT.tabi++}}}
function chatKey(ev){const c=ev.code,k=ev.key;ev.preventDefault();
 if(c=='Escape'){closeChat();return}
 if(c=='Enter'||c=='NumpadEnter'){const t=CHAT.text.trim();if(t){CHAT.hist.unshift(t);if(CHAT.hist.length>50)CHAT.hist.pop();sendChat(t)}closeChat();return}
 if(c=='Backspace'){CHAT.text=CHAT.text.slice(0,-1);CHAT.tabi=0;CHAT.tabBase='';return}
 if(c=='ArrowUp'){if(CHAT.hi<CHAT.hist.length-1)CHAT.hi++;CHAT.text=CHAT.hist[CHAT.hi]||CHAT.text;return}
 if(c=='ArrowDown'){if(CHAT.hi>=0)CHAT.hi--;CHAT.text=CHAT.hi<0?'':CHAT.hist[CHAT.hi];return}
 if(c=='PageUp'){CHAT.scroll=Math.min(msgs.length,CHAT.scroll+5);return}if(c=='PageDown'){CHAT.scroll=Math.max(0,CHAT.scroll-5);return}
 if(c=='Tab'){tabComplete();return}
 if(ev.ctrlKey&&(k=='v'||k=='V')){try{navigator.clipboard.readText().then(s=>{CHAT.text=(CHAT.text+s.replace(/\n/g,' ')).slice(0,256)})}catch(e){}return}
 if(k&&k.length==1&&!ev.ctrlKey&&CHAT.text.length<256){CHAT.text+=k;CHAT.tabi=0;CHAT.tabBase=''}}
function sendChat(t){if(t[0]=='/'){cmd(t)}else{msg('<'+PNAME+'> '+t);if(NET.open)netSend({t:'chat',text:t})}}
const CCOL={'0':'#000','1':'#00a','2':'#0a0','3':'#0aa','4':'#a00','5':'#a0a','6':'#fa0','7':'#aaa','8':'#555','9':'#55f',a:'#5f5',b:'#5ff',c:'#f55',d:'#f5f',e:'#ff5',f:'#fff'};
function drawChat(g,now){if(!OPT.chat&&!CHAT.open)return;const s=GS(),gw=W/s,gh=HH/s,sz=8*OPT.chatSize/100;g.save();g.setTransform(s,0,0,s,0,0);g.imageSmoothingEnabled=false;
 const maxw=Math.min(320,gw-8),cw=sz*.62,per=Math.max(20,Math.floor(maxw/cw)),lines=[];
 for(const m of msgs){const age=(now-m.t)/1000;if(!CHAT.open&&age>10)continue;let txt_=m.s,col='#fff';if(txt_[0]=='§'&&CCOL[txt_[1]]){col=CCOL[txt_[1]];txt_=txt_.slice(2)}
  const alpha=CHAT.open?1:Math.max(0,Math.min(1,(10-age)));for(let i=0;i<txt_.length;i+=per)lines.push({s:txt_.slice(i,i+per),col,a:alpha})}
 const vis=CHAT.open?20:10,start=Math.max(0,lines.length-vis-CHAT.scroll),show=lines.slice(start,start+vis),base=gh-(CHAT.open?16:40)-1;
 show.forEach((l,i)=>{const y=base-(show.length-1-i)*9;g.globalAlpha=l.a;g.fillStyle='rgba(0,0,0,.45)';g.fillRect(2,y-8,Math.min(maxw,l.s.length*cw+4),9);mtx(g,l.s,4,y,l.col,'left',sz)});g.globalAlpha=1;
 if(CHAT.open){g.fillStyle='rgba(0,0,0,.55)';g.fillRect(2,gh-13,gw-4,11);const t=CHAT.text.slice(-Math.floor((gw-12)/cw));mtx(g,'> '+t+(Math.floor(now/450)%2?'_':''),5,gh-5,'#fff','left',sz);
  if(CHAT.text[0]=='/'&&!CHAT.text.includes(' ')){const sg=CMDS.filter(c=>c.startsWith(CHAT.text.slice(1))).slice(0,6);if(sg.length){g.fillStyle='rgba(0,0,0,.6)';g.fillRect(2,gh-14-sg.length*9,70,sg.length*9+1);sg.forEach((c,i)=>mtx(g,'/'+c,4,gh-14-(sg.length-1-i)*9-1,i==0?'#ff5':'#aaa','left',8))}}
  if(CHAT.scroll>0)mtx(g,'▲',gw-10,gh-18,'#fff','left',8)}
 g.restore()}
buildRecipes();


/* ================= P4C: servidores, amizades, jogadores remotos, nomes de textura ================= */
const ld_=(k,d)=>{try{return JSON.parse(lsh.getItem(k))||d}catch(e){return d}};
const NET={ws:null,open:false,addr:'',id:null,players:{},roster:[],applying:false,posT:0,status:''};
let SERVERS=ld_('mcjs_servers',[{name:'Servidor local',addr:'localhost:8080'}]),FRIENDS=ld_('mcjs_friends',[]),FREQ=[],SRVSTAT={},mpSel=-1,editIdx=-1,srvName='',srvAddr='',dirAddr=ld_('mcjs_lastaddr','localhost:8080'),frSel=-1,frInput='';
const sv_=(k,v)=>{try{lsh.setItem(k,JSON.stringify(v))}catch(e){}};

/* ================= TEXTURAS v2: .zip/.mcpack, Java + Bedrock, GUI, partículas, céu ================= */
const PACKS=[];let ENVP={sun:0,moon:0},PARTP=0,CLOUDM=null,ATBAK=null,IMGP=false;
/*CANON_BEGIN*/
const IGN_=new Set(['block','blocks','colored','normal','stained','still','flowing','carried','opaque','off','new']);
const SYN_=[[/light_gray/g,'silver'],[/dark_oak/g,'big_oak'],[/wooden/g,'wood'],[/golden/g,'gold'],[/stone_bricks?/g,'stonebrick'],[/hardened_clay/g,'terracotta'],[/stone_(granite|diorite|andesite)/g,'$1'],[/dirt_podzol/g,'podzol'],[/grass_block/g,'grass'],[/farmland_dry/g,'farmland'],[/farmland_wet/g,'farmland_moist'],[/stage_(\d)/g,'stage$1'],[/door_wood/g,'oak_door'],[/_lower$/,'_bottom'],[/_upper$/,'_top']];
const BEDI_={fish_raw:'cod',fish_cooked:'cooked_cod',salmon_raw:'salmon',beef_raw:'beef',porkchop_raw:'porkchop',mutton_raw:'mutton',chicken_raw:'chicken',rabbit_raw:'rabbit',melon:'melon_slice',slimeball:'slime_ball',bucket_empty:'bucket',bow_standby:'bow',fishing_rod_uncast:'fishing_rod',compass_item:'compass',clock_item:'clock',dye_powder_blue:'lapis_lazuli',netherbrick:'nether_brick',apple_golden:'golden_apple',carrot_golden:'golden_carrot'};
const BEDB_={flower_dandelion:'dandelion',flower_rose:'poppy',tallgrass:'short_grass',deadbush:'dead_bush',portal:'nether_portal',torch_on:'torch',redstone_torch_on:'redstone_torch',redstone_dust_cross:'redstone_dust_dot'};
function texCanon(n,kind){n=n.toLowerCase();const A=kind=='i'?BEDI_:kind=='b'?BEDB_:null;if(A&&A[n])n=A[n];for(const[r,s]of SYN_)n=n.replace(r,s);return n.split('_').filter(x=>x&&!IGN_.has(x)).map(x=>x.length>3&&x.endsWith('s')?x.slice(0,-1):x).sort().join('_')}
/*CANON_END*/
Object.assign(GUIRX,{hf:/(hud\/heart\/full|ui\/heart)\.png$/,hh:/(hud\/heart\/half|ui\/heart_half)\.png$/,hc:/(hud\/heart\/container|ui\/heart_background)\.png$/,
 ff:/(hud\/food_full|ui\/hunger_full)\.png$/,fh:/(hud\/food_half|ui\/hunger_half)\.png$/,fe:/(hud\/food_empty|ui\/hunger_background)\.png$/,
 af:/(hud\/armor_full|ui\/armor_full)\.png$/,ah:/(hud\/armor_half|ui\/armor_half)\.png$/,ae:/(hud\/armor_empty|ui\/armor_empty)\.png$/,
 crafting:/container\/crafting_table\.png$/,furnace:/container\/furnace\.png$/,hopper:/container\/hopper\.png$/,dispenser:/container\/dispenser\.png$/,
 g54:/container\/generic_54\.png$/,ctab:/creative_inventory\/tab_items\.png$/,pano:/panorama_0\.png$/});
/* partículas e céu: tiles brancos por padrão (aparência antiga), trocados pelo pacote quando existir */
for(const n of['p_flame','p_smoke','p_bubble','env_sun','env_moon'])tile(n,p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,255,255,255)});
tile('env_cloud',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,255,255,255,235)});
uploadAtlas();
if(OPT.clouds==null)OPT.clouds=1;
{const _burst=burst;burst=function(x,y,z,tl,n,col){if(PARTP&&tl===TN.white&&col){const r=col[0],g=col[1],b=col[2];
 const t2=(r>.75&&g>.35&&g<.85&&b<.5)?TN.p_flame:(b>.6&&b>=r&&b>=g&&r<.75)?TN.p_bubble:(Math.abs(r-g)<.12&&Math.abs(g-b)<.12&&r>.3)?TN.p_smoke:0;if(t2){tl=t2;col=null}}_burst(x,y,z,tl,n,col)}}

/* ---------- leitor de .zip / .mcpack (sem bibliotecas) ---------- */
async function readZip(file){const buf=new Uint8Array(await file.arrayBuffer()),dv=new DataView(buf.buffer);let e=buf.length-22;while(e>=0&&dv.getUint32(e,true)!==0x06054b50)e--;if(e<0)throw new Error('zip');
 const n=dv.getUint16(e+10,true);let p=dv.getUint32(e+16,true);const out=[],dec=new TextDecoder();
 for(let i=0;i<n;i++){if(dv.getUint32(p,true)!==0x02014b50)break;const meth=dv.getUint16(p+10,true),csz=dv.getUint32(p+20,true),nl=dv.getUint16(p+28,true),xl=dv.getUint16(p+30,true),cl=dv.getUint16(p+32,true),lo=dv.getUint32(p+42,true),name=dec.decode(buf.subarray(p+46,p+46+nl));p+=46+nl+xl+cl;
  if(name.endsWith('/')||!/\.png$/i.test(name))continue;
  const ds=lo+30+dv.getUint16(lo+26,true)+dv.getUint16(lo+28,true),raw=buf.subarray(ds,ds+csz);let data;
  if(meth===0)data=raw;else if(meth===8)data=new Uint8Array(await new Response(new Blob([raw]).stream().pipeThrough(new DecompressionStream('deflate-raw'))).arrayBuffer());else continue;
  const f=new File([data],name.split('/').pop(),{type:'image/png'});Object.defineProperty(f,'webkitRelativePath',{value:name});out.push(f)}
 return out}
async function expandFiles(fs0){const out=[];for(const f of fs0){if(/\.(zip|mcpack|mcaddon|jar)$/i.test(f.name))out.push(...await readZip(f));else out.push(f)}return out}
function packLabel(fs0){const a=fs0.find(f=>/\.(zip|mcpack|mcaddon|jar)$/i.test(f.name));if(a)return a.name;const d=fs0.find(f=>f.webkitRelativePath);return d?d.webkitRelativePath.split('/')[0]:fs0.length+' PNG'}

function bgPanel(g,key,ox,oy,w,h,rows){const im=GUI[key];if(!im){IMGP=false;panelBox(g,ox,oy,w,h);return}IMGP=true;const k=im.width/256;
 if(key=='g54'){const top=17+18*rows;g.drawImage(im,0,0,176*k,top*k,ox,oy,176,top);g.drawImage(im,0,126*k,176*k,96*k,ox,oy+top,176,96)}
 else if(key=='ctab')g.drawImage(im,0,0,195*k,136*k,ox,oy,195,136);
 else g.drawImage(im,0,0,w*k,h*k,ox,oy,w,h)}

async function loadPack(files0){
 let files;try{files=await expandFiles(files0)}catch(e){msg('§cNão consegui abrir o arquivo do pacote (zip inválido?).');return}
 if(!ATBAK){ATBAK=document.createElement('canvas');ATBAK.width=AT.width;ATBAK.height=AT.height;ATBAK.getContext('2d').drawImage(AT,0,0)}
 const m={},gi={},en={},pm={},ev={};
 for(const f of files){const path='/'+(f.webkitRelativePath||f.name).toLowerCase().replace(/\\/g,'/');if(!/\.png$/.test(path))continue;const name=path.split('/').pop().slice(0,-4);
  if(/\/entity\//.test(path)){if(['zombie','skeleton','creeper','steve'].includes(name)&&(!en[name]||path.includes('/'+name+'/')))en[name]=f;continue}
  if(/\/particle\//.test(path)){pm[name]=f;continue}
  if(/\/environment\//.test(path)){ev[name]=f;continue}
  for(const k in GUIRX)if(GUIRX[k].test(path))gi[k]=f;
  const kind=/\/blocks?\//.test(path)?'b':/\/items?\//.test(path)?'i':null;
  if(kind||!/\/(gui|ui|map|painting|misc|models|trims|colormap)\//.test(path)){if(!m[name]||kind=='b')m[name]=f;const c='~'+texCanon(name,kind);if(!m[c]||kind=='b')m[c]=f}}
 let n=0;const over=m['grass_block_side_overlay']?await createImageBitmap(m['grass_block_side_overlay']):null;
 for(const[t,file]of Object.entries(FILES)){const f=m[file]||m['~'+texCanon(file)];if(!f)continue;try{const bm=await createImageBitmap(f);paintTile(t,bm,over);if(t=='water'||t=='lava'||t=='portal'){PK.add(t);if(bm.height>bm.width)ANIM[t]={bm,n:Math.floor(bm.height/bm.width)}}n++}catch(e){}}
 let x2=0;
 try{if(ev.sun){paintTile('env_sun',await createImageBitmap(ev.sun));ENVP.sun=1;x2++}
  const mf=ev.moon_phases||ev.moon;if(mf){const bm=await createImageBitmap(mf),ph=!!ev.moon_phases,i=TN.env_moon;ac.imageSmoothingEnabled=false;ac.clearRect((i%TPR)*16,(i/TPR|0)*16,16,16);ac.drawImage(bm,0,0,ph?bm.width/4:bm.width,ph?bm.height/2:bm.height,(i%TPR)*16,(i/TPR|0)*16,16,16);ENVP.moon=1;x2++}
  if(ev.clouds){const bm=await createImageBitmap(ev.clouds),cv=document.createElement('canvas');cv.width=bm.width;cv.height=bm.height;const cc=cv.getContext('2d');cc.drawImage(bm,0,0);const id=cc.getImageData(0,0,bm.width,bm.height).data,a=new Uint8Array(bm.width*bm.height);for(let i=0;i<a.length;i++)a[i]=id[i*4+3]>8?1:0;CLOUDM={w:bm.width,h:bm.height,a};x2++}
  for(const[t,f]of Object.entries({p_flame:'flame',p_smoke:'generic_3',p_bubble:'bubble'}))if(pm[f]){paintTile(t,await createImageBitmap(pm[f]));PARTP=1;x2++}}catch(e){}
 uploadAtlas();gl.activeTexture(gl.TEXTURE0);
 let g=0;for(const k in gi){try{GUI[k]=await createImageBitmap(gi[k]);g++}catch(e){}}
 let e2=0;for(const k in en){try{const im=await loadImg(en[k]);if(k=='steve'){if(!skinUser)setSkin(im,false)}else addEntTex(k,im);e2++}catch(e){}}
 for(const c of chunks.values())c.dirty=true;
 PACKINFO=`${n} blocos/itens, ${g} interface, ${e2} entidades, ${x2} céu/partículas`;PACKS.push(packLabel(files0));
 msg(`Pacote carregado: ${n} texturas de blocos/itens, ${g} de interface, ${e2} de entidades, ${x2} de céu/partículas.`);if(!n)msg('Nada reconhecido: use um pacote Java (assets/minecraft/textures) ou Bedrock (textures/blocks).')}
function importPack(mode){document.exitPointerLock();if(mode===true||mode==='zip')pickFiles('image/png,.zip,.mcpack,.mcaddon,.jar',true,false,loadPack);else pickFiles('image/png',false,true,loadPack)}
function resetPacks(){if(!ATBAK)return;ac.clearRect(0,0,AT.width,AT.height);ac.drawImage(ATBAK,0,0);uploadAtlas();gl.activeTexture(gl.TEXTURE0);
 for(const k in GUI)delete GUI[k];PK.clear();for(const k in ANIM)delete ANIM[k];for(const k in ENT)delete ENT[k];ENVP.sun=ENVP.moon=0;PARTP=0;CLOUDM=null;PACKS.length=0;PACKINFO='';
 for(const c of chunks.values())c.dirty=true;msg('Texturas restauradas para o padrão.')}

/* ---------- nuvens (usa clouds.png do pacote como máscara, células de 12 blocos como no Java) ---------- */
function drawClouds(cam,fogc){if(!OPT.clouds)return;const cs=12,R=Math.min(13,RD+6),y0=H+12,y1=y0+4,dr=performance.now()/1000*1.4,u0=Math.floor((cam[0]-dr)/cs),v0=Math.floor(cam[2]/cs);
 const has=(u,v)=>{if(CLOUDM){const M=CLOUDM;return M.a[(((v%M.h)+M.h)%M.h)*M.w+(((u%M.w)+M.w)%M.w)]===1}return(hs(u>>1,v>>1,77)*.65+hs(u,v,78)*.35)>.57};
 const wt=weather==2?.5:weather==1?.72:1,T=TN.env_cloud,fr=R*cs;
 const q=(pts,sh,cx0,cz0)=>{const d=Math.hypot(cx0-cam[0],cz0-cam[2]),f=Math.max(0,Math.min(1,(d-fr*.55)/(fr*.45))),k=sh*wt;
  const r=k*(1-f)+fogc[0]*f,g=k*(1-f)+fogc[1]*f,b=k*(1-f)+fogc[2]*f;
  for(let i=0;i<4;i++){const p=pts[i];DV.push(p[0],p[1],p[2],tu(T,UVC[i][0]),tv(T,UVC[i][1]),r,g,b,1,0)}DI.push(DN,DN+1,DN+2,DN,DN+2,DN+3);DN+=4};
 for(let i=-R;i<=R;i++)for(let j=-R;j<=R;j++){const u=u0+i,v=v0+j;if(!has(u,v))continue;const x0=u*cs+dr,z0=v*cs,x1=x0+cs,z1=z0+cs,mx=x0+cs/2,mz=z0+cs/2;
  q([[x0,y1,z0],[x1,y1,z0],[x1,y1,z1],[x0,y1,z1]],1,mx,mz);q([[x0,y0,z0],[x1,y0,z0],[x1,y0,z1],[x0,y0,z1]],.7,mx,mz);
  if(!has(u-1,v))q([[x0,y0,z0],[x0,y0,z1],[x0,y1,z1],[x0,y1,z0]],.85,mx,mz);if(!has(u+1,v))q([[x1,y0,z0],[x1,y0,z1],[x1,y1,z1],[x1,y1,z0]],.85,mx,mz);
  if(!has(u,v-1))q([[x0,y0,z0],[x1,y0,z0],[x1,y1,z0],[x0,y1,z0]],.8,mx,mz);if(!has(u,v+1))q([[x0,y0,z1],[x1,y0,z1],[x1,y1,z1],[x0,y1,z1]],.8,mx,mz)}}


/* ================= CLIMA 3D: chuva, neve e raios no mundo ================= */
let BOLT=null,WBSIZE=0;
tile('rain_t',p=>{for(let y=0;y<16;y++)for(let x=7;x<9;x++)p(x,y,190,205,255,70+y*7)});
tile('snow_t',p=>{for(let y=0;y<16;y++)for(let x=0;x<16;x++)p(x,y,255,255,255,235)});
uploadAtlas();
function cmdNorm(a){const c=(a[0]||'').toLowerCase();if(['msg','tell','w','tellraw','say','me','title','friend','connect','server','skin','pack'].includes(c))return a;
 const o=[a[0]];for(let i=1;i<a.length;i++){const x=a[i];if(/^@[psar](\[.*\])?$/i.test(x))continue;if(i==1&&c=='effect'&&x.toLowerCase()=='give')continue;o.push(x.replace(/^minecraft:/i,''))}return o}
const _updWB=update;update=function(dt,now){_updWB(dt,now);if(started&&screen=='none'&&!invOpen&&!dead&&!CHAT.open){const d=dt*2.2;if(keys.ArrowLeft)P.yaw+=d;if(keys.ArrowRight)P.yaw-=d;if(keys.ArrowUp)P.pitch=Math.min(1.55,P.pitch+d);if(keys.ArrowDown)P.pitch=Math.max(-1.55,P.pitch-d)}if(WBSIZE&&started){const h=WBSIZE/2;P.x=Math.max(-h+.3,Math.min(h-.3,P.x));P.z=Math.max(-h+.3,Math.min(h-.3,P.z))}};
function precipAt(x,z){const c=chunkAt(x,z);if(!c)return null;const b=BIO[c.bio[(x&15)+(z&15)*16]];if(b.cactus)return null;return{snow:!!b.snow,top:c.hm[(x&15)+(z&15)*16]+1}}
function strikeBolt(){if(dim)return;const a=Math.random()*6.283,d=12+Math.random()*30,x=Math.floor(P.x+Math.cos(a)*d),z=Math.floor(P.z+Math.sin(a)*d),c=chunkAt(x,z);if(!c)return;
 const gy=c.hm[(x&15)+(z&15)*16]+1,pts=[[x+.5,H+30,z+.5]];for(let i=1;i<8;i++)pts.push([x+.5+(Math.random()-.5)*4,H+30-(H+30-gy)*i/8,z+.5+(Math.random()-.5)*4]);pts.push([x+.5,gy,z+.5]);
 BOLT={pts,until:performance.now()+380};sfx('explode');
 if(!getBlock(x,gy,z)&&getBlock(x,gy-1,z))setBlock(x,gy,z,B.fire,0);
 for(const m of mobs)if(Math.hypot(m.x-x-.5,m.z-z-.5)<4)hurtMob(m,5,m.x-x,m.z-z,1,false);
 if(gm==0&&!dead&&Math.hypot(P.x-x-.5,P.z-z-.5)<3.5){hurtP(5);P.burn=Math.max(P.burn||0,5)}}
function drawWeather3D(cam){if(dim)return;const now=performance.now(),t=now/1000;
 const vq=(x,y0,y1,z,hw,tile,r,g,b,lt)=>{const dx=cam[0]-x,dz=cam[2]-z,l=Math.hypot(dx,dz)||1,rx=-dz/l*hw,rz=dx/l*hw,P4=[[x-rx,y0,z-rz],[x+rx,y0,z+rz],[x+rx,y1,z+rz],[x-rx,y1,z-rz]];
  for(let k=0;k<4;k++)DV.push(P4[k][0],P4[k][1],P4[k][2],tu(tile,UVC[k][0]),tv(tile,UVC[k][1]),r,g,b,lt,lt==1?1:0);DI.push(DN,DN+1,DN+2,DN,DN+2,DN+3);DN+=4};
 if(weather){const R=Math.min(10,RD+3),cxp=Math.floor(cam[0]),czp=Math.floor(cam[2]),ytop=cam[1]+16,ybot=cam[1]-16,dens=weather==2?.8:.62;
  for(let dz=-R;dz<=R;dz++)for(let dx=-R;dx<=R;dx++){if(dx*dx+dz*dz>R*R)continue;const x=cxp+dx,z=czp+dz,h1=hs(x,z,501);if(h1>dens)continue;const p=precipAt(x,z);if(!p)continue;
   const lo=Math.max(p.top,ybot);if(lo>=ytop)continue;const xc=x+.2+h1*.6,zc=z+.2+hs(x,z,502)*.6;
   if(p.snow){const y=lo+(((hs(x,z,503)*20-t*1.8)%20)+20)%20;if(y>ytop)continue;vq(xc+Math.sin(t*.9+h1*9)*.35,y,y+.14,zc+Math.cos(t*.7+h1*7)*.35,.07,TN.snow_t,1,1,1,1)}
   else{const len=1.6,y=lo+(((hs(x,z,503)*24-t*(12+h1*4))%24)+24)%24;if(y>ytop)continue;vq(xc,y,y+len,zc,.25,TN.rain_t,.75,.82,1,1)}}
  if(Math.random()<.7){const x=Math.floor(P.x+(Math.random()-.5)*16),z=Math.floor(P.z+(Math.random()-.5)*16),p=precipAt(x,z);if(p&&!p.snow)burst(x+.5,p.top+.05,z+.5,TN.white,2,[.72,.8,1])}}
 if(BOLT){if(now>BOLT.until)BOLT=null;else if(now%110<80){const pts=BOLT.pts;for(let i=0;i<pts.length-1;i++){const a=pts[i],b=pts[i+1],mx=(a[0]+b[0])/2,mz=(a[2]+b[2])/2;
   for(const w of[.32,.14])vq(mx,Math.min(a[1],b[1]),Math.max(a[1],b[1]),mz,w,TN.white,.92,.94,1,1)}}}
 dflush()}

/* ===== /give e afins: aceita ids em inglês do Minecraft (minecraft:iron_sword, diamond, oak_planks...) ===== */
const ENID={};'grass_block dirt stone cobblestone sand gravel oak_log oak_leaves oak_planks water bedrock - ice cactus coal_ore iron_ore gold_ore diamond_ore glass bricks sandstone crafting_table tnt obsidian glowstone lava snow_block birch_log birch_planks birch_leaves spruce_log spruce_planks spruce_leaves jungle_log jungle_planks jungle_leaves acacia_log acacia_planks acacia_leaves dark_oak_log dark_oak_planks dark_oak_leaves smooth_stone stone_bricks mossy_cobblestone mossy_stone_bricks granite diorite andesite coarse_dirt podzol mycelium clay red_sand red_sandstone terracotta packed_ice coal_block iron_block gold_block diamond_block emerald_block lapis_block redstone_block copper_block quartz_block netherrack soul_sand nether_bricks end_stone sponge bookshelf furnace pumpkin'.split(' ').forEach((k,i)=>{if(k!='-')ENID[k]=i+1});
function findItem(q){q=String(q||'');if(/^\d+$/.test(q))return findItemPT(q);const k=q.toLowerCase().replace(/^minecraft:/,'').replace(/[\s-]+/g,'_');if(!k)return null;
 if(ENID[k]!=null)return ENID[k];for(const o of[I,B])if(typeof o[k]=='number')return o[k];
 for(const o of[ENID,I,B])for(const key in o)if(typeof o[key]=='number'&&key.startsWith(k))return o[key];
 for(const o of[ENID,I,B])for(const key in o)if(typeof o[key]=='number'&&key.includes(k))return o[key];
 return findItemPT(q)}

function normTok(n){return n.toLowerCase().split('_').filter(x=>x&&!['block','blocks','colored','normal','stained','still','flowing','carried'].includes(x)).map(x=>x.length>3&&x.endsWith('s')?x.slice(0,-1):x).sort().join('_')}
function netSend(o){if(LANH.on){hostSelf(o);return}if(NET.ws&&NET.open){try{NET.ws.send(JSON.stringify(o))}catch(e){}}}
function netDisconnect(){try{if(NET.ws)NET.ws.close()}catch(e){}NET.ws=null;NET.open=false;NET.players={};NET.roster=[]}
function netConnect(addr,cb){let url=addr.trim();if(!/^wss?:\/\//.test(url))url='ws://'+url;netDisconnect();NET.status=TL('Connecting...','Conectando...');let ws;
 try{ws=new WebSocket(url)}catch(e){NET.status='✗ '+e.message;cb&&cb(false);return}NET.ws=ws;NET.addr=addr;sv_('mcjs_lastaddr',addr);
 ws.onopen=()=>{NET.open=true;netSend({t:'hello',name:PNAME,v:3})};
 ws.onmessage=ev=>{let m;try{m=JSON.parse(ev.data)}catch(e){return}netRecv(m,cb)};
 ws.onclose=()=>{const was=NET.open;NET.open=false;NET.players={};if(was&&started&&WORLD&&WORLD.mp)msg('§c'+TL('Disconnected from the server.','Desconectado do servidor.'))};
 ws.onerror=()=>{NET.status='✗ '+TL('Could not connect to ','Não foi possível conectar a ')+addr;cb&&cb(false)}}
function startMP(m){WORLD={id:'mp-'+NET.addr,name:NET.addr,seed:m.seed|0,mode:m.mode||0,diff:2,cheats:true,wtype:m.wtype||0,mp:1,ver:'MP',rules:{}};SEED=WORLD.seed;WTYPE=WORLD.wtype;FLAT=WTYPE==1?flatBuild(m.flat||null):null;resetWorldState();Object.assign(RULES,DEFRULES);diff=2;peace=false;gm=m.mode==1?1:0;
if(gm!=1){addInv(I.wooden_pickaxe,1);addInv(I.bread,6)}started=true;screen='none';scrStack.length=0;RD=OPT.rd;applyOpts();hc.requestPointerLock()}
function applyBlk(b){NET.applying=true;try{const k=(b.x>>4)+','+(b.z>>4),c=chunks.get(k);if(c&&dim==0)setBlock(b.x,b.y,b.z,b.id,b.m||0);else{let mm=mods.get(k);if(!mm)mods.set(k,mm=new Map());mm.set((b.x&15)+16*((b.z&15)+16*b.y),b.id|((b.m||0)<<12))}}finally{NET.applying=false}}
function addFriend(n){if(n&&!FRIENDS.some(f=>f.name==n)&&n!=PNAME){FRIENDS.push({name:n,added:Date.now()});sv_('mcjs_friends',FRIENDS)}}
function netRecv(m,cb){switch(m.t){
 case'welcome':NET.id=m.id;NET.roster=m.roster||[];NET.players={};for(const p of m.players||[])if(p.id!=m.id)NET.players[p.id]={...p,tx:p.x,ty:p.y,tz:p.z,wt:0,amp:0};startMP(m);for(const b of m.blocks||[])applyBlk(b);cb&&cb(true);msg('§e'+TL('Connected to ','Conectado a ')+NET.addr);break;
 case'chat':msg('<'+m.from+'> '+m.text);break;case'sys':msg('§e'+m.text);break;
 case'join':NET.players[m.id]={id:m.id,name:m.name,x:0,y:80,z:0,tx:0,ty:80,tz:0,yaw:0,pitch:0,wt:0,amp:0,fresh:1};NET.roster=m.roster||NET.roster;msg('§e'+m.name+TL(' joined the game',' entrou no jogo'));break;
 case'leave':{const p=NET.players[m.id];if(p)msg('§e'+p.name+TL(' left the game',' saiu do jogo'));delete NET.players[m.id];NET.roster=m.roster||NET.roster;break}
 case'pos':{const p=NET.players[m.id];if(p){p.tx=m.x;p.ty=m.y;p.tz=m.z;p.yaw=m.yaw;p.pitch=m.pitch;if(p.fresh){p.x=m.x;p.y=m.y;p.z=m.z;p.fresh=0}}break}
  case'blk':applyBlk(m);break;
  case'state':{
   if(NET.addr!='LAN'||!WORLD||!WORLD.mp)break;
   const copy=(src,dst)=>{
    if(!Array.isArray(src)||src.length>2000)return;
    dst.length=0;
    for(const v of src)dst.push(v);
   };
   copy(m.mobs,mobs);
   copy(m.items,items);
   copy(m.tnts,tnts);
   copy(m.arrows,arrows);
   break
  }
  case'whisper':msg('§7'+m.from+TL(' whispers to you: ',' sussurra: ')+m.text);break;
 case'freq':if(!FREQ.includes(m.from)&&!FRIENDS.some(f=>f.name==m.from)){FREQ.push(m.from);msg('§e'+m.from+TL(' sent you a friend request (open Friends).',' enviou um pedido de amizade (abra Amigos).'))}break;
 case'facc':addFriend(m.from);msg('§a'+m.from+TL(' accepted your friend request!',' aceitou seu pedido de amizade!'));break;
 case'invite':msg('§e'+m.from+TL(' invited you to ',' convidou você para ')+m.addr+'  (/connect '+m.addr+')');break;
 case'roster':NET.roster=m.roster||[];break}}
function netTick(dt){
 if(!NET.open)return;
 NET.posT+=dt;
 if(NET.posT>.1&&started&&screen=='none'&&WORLD&&(WORLD.mp||LANH.on)){
  NET.posT=0;
  netSend({t:'pos',x:+P.x.toFixed(2),y:+P.y.toFixed(2),z:+P.z.toFixed(2),yaw:+P.yaw.toFixed(2),pitch:+P.pitch.toFixed(2)});
 }
 if(LANH.on&&started&&screen=='none'){
  netTick.stateT=(netTick.stateT||0)+dt;
  if(netTick.stateT>=.25){
   netTick.stateT=0;
   hostBcast({t:'state',mobs:mobs,items:items,tnts:tnts,arrows:arrows});
  }
 }
 for(const id in NET.players){
  const p=NET.players[id],k=Math.min(1,dt*10),ox=p.x,oz=p.z;
  p.x+=(p.tx-p.x)*k;p.y+=(p.ty-p.y)*k;p.z+=(p.tz-p.z)*k;
  const sp=Math.hypot(p.x-ox,p.z-oz)/Math.max(dt,.001);
  p.wt+=sp*dt*2.2;p.amp+=(Math.min(1,sp/3)-p.amp)*Math.min(1,dt*8);
 }
}
{
 const _sb=setBlock;
 setBlock=function(x,y,z,id,meta=0){
  if(y<0||y>=H)return;
  if(NET.open&&!NET.applying&&dim==0&&WORLD&&WORLD.mp&&NET.addr=='LAN'){
   if(!Number.isInteger(x)||!Number.isInteger(y)||!Number.isInteger(z))return;
   netSend({t:'blk',x,y,z,id,m:meta});
   return;
  }
  const old=getBlock(x,y,z),oldMeta=getMeta(x,y,z);
  _sb(x,y,z,id,meta);
  if(old!==id||oldMeta!==meta){
   if(NET.open&&!NET.applying&&dim==0&&WORLD&&(WORLD.mp||LANH.on)){
    netSend({t:'blk',x,y,z,id,m:meta});
   }
  }
 }
}
/* ---- jogadores remotos ---- */
function drawPlayerAt(x,y,z,yawP,pit,wt,amp,tint){const yaw=yawP+Math.PI,ar=Math.sin(wt)*.9*amp,lt=lightAt(x,y+1,z),th=SKH,leg=SKH<=32;
 const parts=[[{s:[.5,.5,.5],o:[0,1.75,0],pv:-.25,hd:1},-pit,[0,0,8,8,8]],[{s:[.5,.75,.25],o:[0,1.125,0]},0,[16,16,8,12,4]],[{s:[.25,.75,.25],o:[-.375,1.125,0]},-ar,[40,16,4,12,4]],[{s:[.25,.75,.25],o:[.375,1.125,0]},ar,leg?[40,16,4,12,4]:[32,48,4,12,4]],
  [{s:[.25,.75,.25],o:[-.125,.375,0]},ar,[0,16,4,12,4]],[{s:[.25,.75,.25],o:[.125,.375,0]},-ar,leg?[0,16,4,12,4]:[16,48,4,12,4]]];
 for(const[pt,a,uv]of parts)drawBox(x,y,z,yaw,pt,a,tint,lt,0,0,uv,th);drawBox(x,y,z,yaw,parts[0][0],-pit,tint,lt,0,0,[32,0,8,8,8],th,1.12)}
function drawRemotePlayers(){const ids=Object.keys(NET.players);if(!ids.length||!started)return;bindUnit(1,skinTex);
 for(const id of ids){const p=NET.players[id];if(dim!=0)continue;let h=0;for(const ch of p.name)h=(h*31+ch.charCodeAt(0))>>>0;drawPlayerAt(p.x,p.y,p.z,p.yaw||0,p.pitch||0,p.wt,p.amp,[.75+(h%50)/200,.75+((h>>3)%50)/200,.75+((h>>6)%50)/200])}
 dflush();bindUnit(0,tex)}
function drawNametags(g){if(!VPM||!started||screen!='none')return;for(const id in NET.players){const p=NET.players[id],M=VPM,px=p.x,py=p.y+2.2,pz=p.z,cx=M[0]*px+M[4]*py+M[8]*pz+M[12],cy=M[1]*px+M[5]*py+M[9]*pz+M[13],cw=M[3]*px+M[7]*py+M[11]*pz+M[15];if(cw<.3||cw>60)continue;
 const sx=(cx/cw*.5+.5)*W,sy=(1-(cy/cw*.5+.5))*HH,fs=Math.max(10,Math.min(18,220/cw)),w=p.name.length*fs*.6+8;g.fillStyle='rgba(0,0,0,.45)';g.fillRect(sx-w/2,sy-fs,w,fs+4);txt(p.name,sx,sy,fs,'#fff','center')}}
/* ---- telas: servidores e amigos ---- */
function pingServer(i){const s=SERVERS[i];if(!s)return;SRVSTAT[i]={t:'...'};let url=s.addr.trim();if(!/^wss?:\/\//.test(url))url='ws://'+url;const t0=performance.now();let ws;try{ws=new WebSocket(url)}catch(e){SRVSTAT[i]={ok:false};return}
 const to=setTimeout(()=>{try{ws.close()}catch(e){}if(!SRVSTAT[i]||SRVSTAT[i].t=='...')SRVSTAT[i]={ok:false}},3500);ws.onopen=()=>{clearTimeout(to);SRVSTAT[i]={ok:true,ms:Math.round(performance.now()-t0)};try{ws.close()}catch(e){}};ws.onerror=()=>{clearTimeout(to);SRVSTAT[i]={ok:false}}}
function netJoin(addr){go('connecting');netConnect(addr,ok=>{if(ok)scrStack.length=0})}
SCR.mp=(g,gw,gh)=>{mtx(g,TL('Play Multiplayer','Jogar em rede'),gw/2,13,'#fff','center');mtx(g,TL('Player name:','Nome:'),gw/2-150,30,'#bbb',null,8);wText(g,gw/2-100,22,200,()=>PNAME,v=>{PNAME=v;try{lsh.setItem('mcjs_name',v)}catch(e){}},'',16);
 const ly=48,lh=gh-48-58;g.fillStyle='rgba(0,0,0,.4)';g.fillRect(0,ly,gw,lh);g.fillStyle='rgba(255,255,255,.35)';g.fillRect(0,ly,gw,1);g.fillRect(0,ly+lh,gw,1);scrollMax=Math.max(0,SERVERS.length*36-lh+8);g.save();g.beginPath();g.rect(0,ly,gw,lh);g.clip();
 if(!SERVERS.length)mtx(g,TL('No servers. Add one!','Nenhum servidor. Adicione um!'),gw/2,ly+lh/2,'#aaa','center');
 SERVERS.forEach((s,i)=>{const x=gw/2-150,y=ly+4+i*36-scrollY;if(y>ly+lh||y<ly-36)return;if(mpSel==i){g.strokeStyle='#fff';g.strokeRect(x-1.5,y-1.5,303,35)}
  g.fillStyle='#223';g.fillRect(x,y,32,32);mtx(g,'⛁',x+16,y+22,'#8cf','center',16);mtx(g,s.name,x+38,y+10,'#fff');mtx(g,s.addr,x+38,y+22,'#8a8a8a',null,8);const st=SRVSTAT[i];
  mtx(g,!st?'':st.t=='...'?'…':st.ok?'● '+st.ms+' ms':'✗ '+TL('offline','offline'),x+298,y+10,st&&st.ok?'#5f5':'#f55','right',8);
  MW.push({k:'r',x,y:Math.max(y,ly),w:300,h:34,fn:(mx,my)=>{if(my<ly||my>ly+lh)return;const t=performance.now();if(lastRow&&lastRow.id=='s'+i&&t-lastRow.t<400)netJoin(s.addr);mpSel=i;lastRow={id:'s'+i,t}}})});g.restore();
 const has=mpSel>=0&&!!SERVERS[mpSel];
 wBtn(g,gw/2-154,gh-52,100,TL('Join Server','Entrar'),()=>netJoin(SERVERS[mpSel].addr),{dis:!has});wBtn(g,gw/2-52,gh-52,100,TL('Direct Connection','Conexão direta'),()=>go('direct'));wBtn(g,gw/2+54,gh-52,100,TL('Add Server','Adicionar'),()=>{editIdx=-1;srvName='Servidor';srvAddr='';go('srvedit')});
 wBtn(g,gw/2-154,gh-28,72,TL('Edit','Editar'),()=>{editIdx=mpSel;srvName=SERVERS[mpSel].name;srvAddr=SERVERS[mpSel].addr;go('srvedit')},{dis:!has});wBtn(g,gw/2-76,gh-28,72,TL('Delete','Excluir'),()=>{SERVERS.splice(mpSel,1);mpSel=-1;sv_('mcjs_servers',SERVERS)},{dis:!has});
 wBtn(g,gw/2+4,gh-28,72,TL('Refresh','Atualizar'),()=>SERVERS.forEach((s,i)=>pingServer(i)));wBtn(g,gw/2+82,gh-28,72,TL('Back','Voltar'),menuBack)};
SCR.srvedit=(g,gw,gh)=>{const x=gw/2-100;mtx(g,editIdx<0?TL('Add Server','Adicionar servidor'):TL('Edit Server','Editar servidor'),gw/2,16,'#fff','center');mtx(g,TL('Server name','Nome do servidor'),x,44,'#bbb',null,8);wText(g,x,48,200,()=>srvName,v=>{srvName=v},'',24);
 mtx(g,TL('Server address','Endereço do servidor'),x,84,'#bbb',null,8);wText(g,x,88,200,()=>srvAddr,v=>{srvAddr=v},'localhost:8080',60);
 wBtn(g,gw/2-102,gh-28,100,TL('Done','Concluído'),()=>{if(srvAddr.trim()){const o={name:srvName||'Servidor',addr:srvAddr.trim()};if(editIdx<0)SERVERS.push(o);else SERVERS[editIdx]=o;sv_('mcjs_servers',SERVERS);pingServer(editIdx<0?SERVERS.length-1:editIdx)}menuBack()});wBtn(g,gw/2+2,gh-28,100,TL('Cancel','Cancelar'),menuBack)};
SCR.direct=(g,gw,gh)=>{const x=gw/2-100;mtx(g,TL('Direct Connection','Conexão direta'),gw/2,16,'#fff','center');mtx(g,TL('Server address','Endereço do servidor'),x,44,'#bbb',null,8);wText(g,x,48,200,()=>dirAddr,v=>{dirAddr=v},'localhost:8080',60);
 wBtn(g,gw/2-102,gh-28,100,TL('Join Server','Entrar'),()=>{if(dirAddr.trim())netJoin(dirAddr)});wBtn(g,gw/2+2,gh-28,100,TL('Cancel','Cancelar'),menuBack)};
SCR.connecting=(g,gw,gh)=>{mtx(g,TL('Connecting to the server...','Conectando ao servidor...'),gw/2,gh/2-16,'#fff','center');mtx(g,NET.status,gw/2,gh/2,NET.status[0]=='✗'?'#f66':'#aaa','center',8);wBtn(g,gw/2-100,gh/2+16,200,TL('Cancel','Cancelar'),()=>{netDisconnect();menuBack()})};
SCR.friends=(g,gw,gh)=>{const lx=gw/2-155,rx=gw/2+5;mtx(g,TL('Friends','Amigos'),gw/2,14,'#fff','center');
 mtx(g,TL('Your friends','Seus amigos')+' ('+FRIENDS.length+')',lx,34,'#bbb',null,8);const ly=40,lh=gh-40-58;g.fillStyle='rgba(0,0,0,.4)';g.fillRect(lx,ly,150,lh);
 FRIENDS.slice(0,Math.floor(lh/16)).forEach((f,i)=>{const y=ly+2+i*16,on=NET.open&&NET.roster.includes(f.name);if(frSel==i){g.fillStyle='rgba(255,255,255,.2)';g.fillRect(lx,y,150,15)}mtx(g,(on?'● ':'○ ')+f.name,lx+4,y+11,on?'#5f5':'#999');MW.push({k:'r',x:lx,y,w:150,h:15,fn:()=>{frSel=i}})});
 mtx(g,TL('Add friend','Adicionar amigo'),rx,34,'#bbb',null,8);wText(g,rx,38,150,()=>frInput,v=>{frInput=v},TL('Player name','Nome do jogador'),16);
 wBtn(g,rx,62,150,NET.open?TL('Send request','Enviar pedido'):TL('Add (offline)','Adicionar (offline)'),()=>{const n=frInput.trim();if(!n)return;if(NET.open)netSend({t:'freq',to:n});else addFriend(n);frInput=''});
 mtx(g,TL('Requests','Pedidos')+' ('+FREQ.length+')',rx,96,'#bbb',null,8);FREQ.slice(0,4).forEach((n,i)=>{const y=100+i*22;mtx(g,n,rx,y+14,'#ff8',null,8);wBtn(g,rx+68,y,40,'✓',()=>{addFriend(n);netSend({t:'facc',to:n});FREQ.splice(i,1)},{h:18});wBtn(g,rx+110,y,40,'✗',()=>{FREQ.splice(i,1)},{h:18})});
 const has=frSel>=0&&!!FRIENDS[frSel];
 wBtn(g,gw/2-154,gh-52,100,TL('Message','Mensagem'),()=>{const n=FRIENDS[frSel].name;scrStack.length=0;screen='none';if(started){openChat('/msg '+n+' ')}},{dis:!has||!started});
 wBtn(g,gw/2-52,gh-52,100,TL('Invite','Convidar'),()=>{netSend({t:'invite',to:FRIENDS[frSel].name,addr:NET.addr});msg('§7'+TL('Invite sent.','Convite enviado.'))},{dis:!has||!NET.open});
 wBtn(g,gw/2+54,gh-52,100,TL('Remove','Remover'),()=>{FRIENDS.splice(frSel,1);frSel=-1;sv_('mcjs_friends',FRIENDS)},{dis:!has});wBtn(g,gw/2-100,gh-28,200,TL('Done','Concluído'),menuBack)};
/* ---- comandos de rede/amigos ---- */
{const _c=cmd;cmd=function(s){s=(s||'').trim();if(s[0]!='/')return _c(s);const a=s.slice(1).split(/\s+/),c=a[0].toLowerCase();
  if(c=='msg'||c=='tell'||c=='w'){const to=a[1],text=a.slice(2).join(' ');if(!to||!text){msg('§cUso: /msg <jogador> <texto>');return}if(NET.open){netSend({t:'whisper',to,text});msg('§7'+TL('You whisper to ','Você sussurra para ')+to+': '+text)}else msg('§c'+TL('Not connected to a server.','Não conectado a um servidor.'));return}
  if(c=='friend'||c=='amigo'){const sub=(a[1]||'list').toLowerCase(),n=a[2];if(sub=='add'&&n){if(NET.open){netSend({t:'freq',to:n});msg('§7'+TL('Request sent to ','Pedido enviado para ')+n)}else{addFriend(n);msg('§a'+n+TL(' added.',' adicionado.'))}}
   else if(sub=='accept'&&n&&FREQ.includes(n)){addFriend(n);netSend({t:'facc',to:n});FREQ.splice(FREQ.indexOf(n),1);msg('§a'+TL('Friend added: ','Amigo adicionado: ')+n)}
   else if(sub=='remove'&&n){FRIENDS=FRIENDS.filter(f=>f.name!=n);sv_('mcjs_friends',FRIENDS);msg('§7'+TL('Removed ','Removido ')+n)}
   else msg('§e'+TL('Friends: ','Amigos: ')+(FRIENDS.map(f=>(NET.roster.includes(f.name)?'●':'○')+f.name).join(', ')||'-'));return}
  if(c=='connect'||c=='join'){if(a[1]){if(started){goTitle(true)}netJoin(a[1])}else msg('§cUso: /connect <endereço>');return}
  if(c=='disconnect'){netDisconnect();msg('§7'+TL('Disconnected.','Desconectado.'));return}
  if(c=='server'||c=='players'){msg('§e'+(NET.open?TL('Server: ','Servidor: ')+NET.addr+' — '+NET.roster.join(', '):TL('Offline','Desconectado')));return}
  return _c(s)}}
HELP.push('/msg <jogador> <texto> · /friend add|remove|accept|list · /connect <endereço> · /disconnect · /server');
/* ================= MULTIPLAYER WebRTC: sem servidor e sem instalar nada ================= */
/* O anfitrião roda dentro do próprio navegador (como "Abrir para LAN"); os amigos entram trocando um código de convite/resposta. */
const LANH={on:false,peers:new Map(),next:1,pending:null,waiting:null,stun:1,busy:false,status:''};let RTCG=null;
const iceCfg=()=>({iceServers:LANH.stun?[{urls:'stun:stun.l.google.com:19302'}]:[]});
async function packSDP(o){const st=new Blob([JSON.stringify(o)]).stream().pipeThrough(new CompressionStream('deflate-raw'));const u=new Uint8Array(await new Response(st).arrayBuffer());let s='';for(const c of u)s+=String.fromCharCode(c);return'MJ1:'+btoa(s).replace(/\+/g,'-').replace(/\//g,'_').replace(/=+$/,'')}
async function unpackSDP(t){t=String(t||'').trim().replace(/\s+/g,'');if(!t.startsWith('MJ1:'))throw new Error(TL('Invalid code.','Código inválido.'));let b=t.slice(4).replace(/-/g,'+').replace(/_/g,'/');while(b.length%4)b+='=';const bin=atob(b),u=new Uint8Array(bin.length);for(let i=0;i<bin.length;i++)u[i]=bin.charCodeAt(i);
 return JSON.parse(await new Response(new Blob([u]).stream().pipeThrough(new DecompressionStream('deflate-raw'))).text())}
function waitIce(pc){return new Promise(res=>{if(pc.iceGatheringState=='complete')return res();const f=()=>{if(pc.iceGatheringState=='complete'){pc.removeEventListener('icegatheringstatechange',f);res()}};pc.addEventListener('icegatheringstatechange',f);setTimeout(res,4500)})}
function copyFB(t){try{const a=document.createElement('textarea');a.value=t;a.style.cssText='position:fixed;opacity:0';document.body.appendChild(a);a.select();const ok=document.execCommand('copy');a.remove();if(ok)return true}catch(e){}prompt(TL('Copy with Ctrl+C:','Copie com Ctrl+C:'),t);return false}
function copyText(t){try{navigator.clipboard.writeText(t).catch(()=>copyFB(t))}catch(e){copyFB(t)}}
const cleanN=n=>(String(n||'').replace(/[^\w\-.À-ÿ ]/g,'').trim().slice(0,16))||'Jogador';
function hostSendTo(p,o){if(p.dc&&p.dc.readyState=='open')try{p.dc.send(JSON.stringify(o))}catch(e){}}
function hostBcast(o,except){const f=JSON.stringify(o);for(const p of LANH.peers.values())if(p!==except&&p.dc.readyState=='open')try{p.dc.send(f)}catch(e){}}
const hostRoster=()=>[PNAME,...[...LANH.peers.values()].map(p=>p.name)];
function hostFind(n){n=String(n||'').toLowerCase();for(const p of LANH.peers.values())if(p.name.toLowerCase()==n)return p;return null}
function hostBlocks(){const out=[];for(const[k,mm]of DIMS[0].mods){const[cx,cz]=k.split(',').map(Number);for(const[idx,val]of mm)out.push({x:cx*16+(idx&15),y:idx>>8,z:cz*16+((idx>>4)&15),id:val&4095,m:val>>12})}return out}
function hostWire(peer){const{pc,dc}=peer;dc.onmessage=ev=>{let m;try{m=JSON.parse(ev.data)}catch(e){return}hostRecv(peer,m)};dc.onclose=()=>hostLeave(peer);
 pc.onconnectionstatechange=()=>{if(['failed','closed'].includes(pc.connectionState))hostLeave(peer)}}
async function hostInvite(){if(LANH.busy)return;LANH.busy=true;LANH.status=TL('Creating invite...','Gerando convite...');
 try{LANH.on=true;NET.open=true;const pc=new RTCPeerConnection(iceCfg()),dc=pc.createDataChannel('mc');const peer={pc,dc,id:0,name:'',x:0,y:80,z:0,code:''};hostWire(peer);
  await pc.setLocalDescription(await pc.createOffer());await waitIce(pc);peer.code=await packSDP({t:'o',s:pc.localDescription.sdp});LANH.pending=peer;LANH.status=TL('Invite ready: copy it and send it to your friend.','Convite pronto: copie e envie ao seu amigo.')}
 catch(e){LANH.status='✗ '+(e.message||e)}LANH.busy=false}
async function hostAccept(txt){const peer=LANH.pending;if(!peer)return;
 try{const o=await unpackSDP(txt);if(o.t!='a')throw new Error(TL('That code is not an answer.','Esse código não é uma resposta.'));await peer.pc.setRemoteDescription({type:'answer',sdp:o.s});LANH.status=TL('Connecting... (the friend appears in the list)','Conectando... (o amigo aparece na lista)');LANH.waiting=peer;LANH.pending=null}
 catch(e){LANH.status='✗ '+(e.message||e)}}
function hostRecv(p,m){
 if(!p.id){if(m.t!='hello')return;if(LANH.peers.size>=15){hostSendTo(p,{t:'sys',text:'§cServidor cheio.'});try{p.dc.close()}catch(e){}return}
  let b=cleanN(m.name),n=b,i=2;while(n==PNAME||hostFind(n))n=b.slice(0,13)+'_'+i++;p.name=n;p.id=LANH.next++;
  const others=[{id:0,name:PNAME,x:P.x,y:P.y,z:P.z,yaw:P.yaw,pitch:P.pitch},...[...LANH.peers.values()].map(q=>({id:q.id,name:q.name,x:q.x,y:q.y,z:q.z,yaw:0,pitch:0}))];
  LANH.peers.set(p.id,p);const bl=hostBlocks();
  hostSendTo(p,{t:'welcome',id:p.id,roster:hostRoster(),players:others,blocks:bl.slice(0,500),seed:SEED,mode:gm==1?1:0,wtype:WTYPE,flat:WTYPE==1&&WORLD?WORLD.flat||null:null});
  for(let k=500;k<bl.length;k+=300){const part=bl.slice(k,k+300);setTimeout(()=>{for(const q of part)hostSendTo(p,{t:'blk',...q})},40*(k/300))}
  hostSendTo(p,{t:'sys',text:'Bem-vindo ao mundo de '+PNAME+'!'});hostBcast({t:'join',id:p.id,name:p.name,roster:hostRoster()},p);
  NET.players[p.id]={id:p.id,name:p.name,x:0,y:80,z:0,tx:0,ty:80,tz:0,yaw:0,pitch:0,wt:0,amp:0,fresh:1};msg('§e'+p.name+TL(' joined the game',' entrou no jogo'));LANH.status=p.name+TL(' connected!',' conectou!');if(LANH.waiting===p)LANH.waiting=null;return}
 const num=(v,l)=>typeof v=='number'&&isFinite(v)&&Math.abs(v)<=l?v:null;
 switch(m.t){
  case'pos':{const x=num(m.x,3e7),y=num(m.y,1e4),z=num(m.z,3e7);if(x===null||y===null||z===null)return;p.x=x;p.y=y;p.z=z;const q=NET.players[p.id];if(q){q.tx=x;q.ty=y;q.tz=z;q.yaw=+m.yaw||0;q.pitch=+m.pitch||0;if(q.fresh){q.x=x;q.y=y;q.z=z;q.fresh=0}}
   hostBcast({t:'pos',id:p.id,x,y,z,yaw:+m.yaw||0,pitch:+m.pitch||0},p);break}
   case'blk':{
    const ok=[m.x,m.y,m.z,m.id].every(Number.isInteger)
     &&Math.abs(m.x)<=30000000
     &&Math.abs(m.z)<=30000000
     &&m.y>=0&&m.y<H
     &&m.id>=0&&m.id<BL.length;
    if(!ok)return;
    const b={x:m.x,y:m.y,z:m.z,id:m.id,m:(m.m|0)&15};
    applyBlk(b);
    hostBcast({t:'blk',...b});
    break
   }
  case'chat':{const text=String(m.text||'').replace(/[\u0000-\u001f]/g,'').slice(0,256).trim();if(!text)return;msg('<'+p.name+'> '+text);hostBcast({t:'chat',from:p.name,text},p);break}
  case'whisper':case'freq':case'facc':case'invite':{const to=String(m.to||'');const text=String(m.text||'').slice(0,256);const out=m.t=='whisper'?{t:'whisper',from:p.name,text}:m.t=='invite'?{t:'invite',from:p.name,addr:'LAN'}:{t:m.t,from:p.name};
   if(to.toLowerCase()==PNAME.toLowerCase())netRecv(out);else{const q=hostFind(to);if(q)hostSendTo(q,out);else hostSendTo(p,{t:'sys',text:'§c'+to.slice(0,16)+TL(' is not online.',' não está online.')})}break}
 }}
function hostLeave(p){if(p.left)return;p.left=true;if(!p.id)return;LANH.peers.delete(p.id);delete NET.players[p.id];hostBcast({t:'leave',id:p.id,roster:hostRoster()});msg('§e'+p.name+TL(' left the game',' saiu do jogo'))}
function hostSelf(o){switch(o.t){
 case'pos':hostBcast({t:'pos',id:0,x:o.x,y:o.y,z:o.z,yaw:o.yaw,pitch:o.pitch});break;
 case'blk':hostBcast({t:'blk',x:o.x,y:o.y,z:o.z,id:o.id,m:o.m||0});break;
 case'chat':hostBcast({t:'chat',from:PNAME,text:o.text});break;
 case'whisper':case'freq':case'facc':case'invite':{const q=hostFind(o.to);if(!q){msg('§c'+String(o.to).slice(0,16)+TL(' is not online.',' não está online.'));break}
  hostSendTo(q,o.t=='whisper'?{t:'whisper',from:PNAME,text:o.text}:o.t=='invite'?{t:'invite',from:PNAME,addr:'LAN'}:{t:o.t,from:PNAME});break}}}
function hostStop(){if(!LANH.on&&!LANH.pending)return;for(const p of LANH.peers.values()){try{p.dc.close();p.pc.close()}catch(e){}}for(const p of[LANH.pending,LANH.waiting])if(p){try{p.pc.close()}catch(e){}}
 LANH.peers.clear();LANH.pending=LANH.waiting=null;if(LANH.on){LANH.on=false;NET.open=false;NET.players={}}LANH.status='';LANH.busy=false}
async function guestJoin(txt){RTCG={status:TL('Creating answer...','Gerando resposta...'),code:'',pc:null};
 try{const o=await unpackSDP(txt);if(o.t!='o')throw new Error(TL('That code is not an invite.','Esse código não é um convite.'));const pc=new RTCPeerConnection(iceCfg());RTCG.pc=pc;
  pc.ondatachannel=ev=>{const dc=ev.channel;dc.onopen=()=>{netDisconnect();NET.ws=dc;NET.open=true;NET.addr='LAN';
   dc.onmessage=mm=>{let j;try{j=JSON.parse(mm.data)}catch(e){return}netRecv(j,ok=>{if(ok){scrStack.length=0;RTCG=null}})};
   dc.onclose=()=>{const was=NET.open;NET.open=false;NET.players={};if(was&&started&&WORLD&&WORLD.mp)msg('§c'+TL('Disconnected from the host.','Desconectado do anfitrião.'))};
   netSend({t:'hello',name:PNAME,v:3});if(RTCG)RTCG.status=TL('Connected! Loading the world...','Conectado! Carregando o mundo...')}};
  await pc.setRemoteDescription({type:'offer',sdp:o.s});await pc.setLocalDescription(await pc.createAnswer());await waitIce(pc);
  RTCG.code=await packSDP({t:'a',s:pc.localDescription.sdp});RTCG.status=TL('Answer ready: copy it and send it to the host.','Resposta pronta: copie e envie ao anfitrião.')}
 catch(e){RTCG={status:'✗ '+(e.message||e),code:'',pc:null}}}
const askCode=(msgTxt,cb)=>{document.exitPointerLock&&document.exitPointerLock();setTimeout(()=>{const t=prompt(msgTxt,'');if(t&&t.trim())cb(t)},30)};
/* ---- telas ---- */
function wrapTxt(g,t,x,y,w,col,sz,lh){const words=String(t).split(' ');let line='';for(const wd of words){const test=line?line+' '+wd:wd;if(test.length*(sz||8)*.56>w&&line){mtx(g,line,x,y,col,'center',sz||8);y+=lh||10;line=wd}else line=test}if(line)mtx(g,line,x,y,col,'center',sz||8);return y+(lh||10)}
SCR.lan=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Open to LAN / Host a server','Abrir para LAN / Criar servidor'),cx,12,'#fff','center');
 if(!started||!WORLD||WORLD.mp){wrapTxt(g,TL('Open a single-player world first, then use this screen from the pause menu.','Abra primeiro um mundo (modo um jogador) e use esta tela pelo menu de pausa.'),cx,50,gw-40,'#faa',8);wBtn(g,cx-100,gh-28,200,TL('Back','Voltar'),menuBack);return}
 mtx(g,LANH.on?TL('Server ON - players online: ','Servidor LIGADO - jogadores online: ')+(LANH.peers.size+1):TL('Server OFF','Servidor DESLIGADO'),cx,26,LANH.on?'#7f7':'#ccc','center',8);
 wBtn(g,cx-110,32,220,LANH.on?TL('New invite (for another friend)','Novo convite (para outro amigo)'):TL('Start server and create invite','Iniciar servidor e gerar convite'),hostInvite,{dis:LANH.busy});
 let y=58;if(LANH.status)y=wrapTxt(g,LANH.status,cx,y+8,gw-40,LANH.status[0]=='✗'?'#f88':'#ff8',8);
 if(LANH.pending&&LANH.pending.code){const yy=Math.max(y+2,72);wBtn(g,cx-110,yy,108,TL('Copy invite','Copiar convite'),()=>{copyText(LANH.pending.code);LANH.status=TL('Invite copied! Send it to your friend.','Convite copiado! Envie ao seu amigo.')});
  wBtn(g,cx+2,yy,108,TL('Paste reply...','Colar resposta...'),()=>askCode(TL('Paste the REPLY code your friend generated:','Cole o código de RESPOSTA que seu amigo gerou:'),hostAccept));
  y=wrapTxt(g,TL('Your friend: Multiplayer > Join by code > paste your invite > sends you a reply code.','Seu amigo: Multiplayer > Entrar por código > cola o seu convite > te devolve um código de resposta.'),cx,yy+34,gw-40,'#aaa',7,9)}
 const ty=Math.max(y+6,112);wBtn(g,cx-110,ty,220,TL('Internet (Google STUN): ','Internet (STUN do Google): ')+(LANH.stun?TL('ON','LIGADO'):TL('OFF','DESLIGADO')),()=>{LANH.stun=LANH.stun?0:1});
 let py=ty+28;mtx(g,TL('Players:','Jogadores:'),cx-110,py+8,'#bbb',null,8);py+=12;mtx(g,PNAME+' ('+TL('host','anfitrião')+')',cx-104,py+8,'#fff',null,8);py+=12;
 for(const p of[...LANH.peers.values()].slice(0,4)){mtx(g,p.name,cx-104,py+8,'#fff',null,8);wBtn(g,cx+70,py-2,40,TL('Kick','Expulsar'),()=>{try{p.dc.close()}catch(e){}},{h:14});py+=16}
 if(LANH.on)wBtn(g,cx-154,gh-28,150,TL('Stop server','Desligar servidor'),hostStop);wBtn(g,LANH.on?cx+4:cx-100,gh-28,LANH.on?150:200,TL('Done','Concluído'),menuBack)};
SCR.joinrtc=(g,gw,gh)=>{const cx=gw/2;mtx(g,TL('Join by invite code','Entrar com código de convite'),cx,12,'#fff','center');
 let y=wrapTxt(g,TL('Ask the host for an invite code (Pause menu > Open to LAN). No server or download needed.','Peça ao anfitrião o código de convite (menu de pausa > Abrir para LAN). Não precisa de servidor nem de download.'),cx,34,gw-40,'#bbb',8);
 wBtn(g,cx-110,y+4,220,TL('1) Paste the host invite...','1) Colar o convite do anfitrião...'),()=>askCode(TL('Paste the INVITE code from the host:','Cole o código de CONVITE do anfitrião:'),guestJoin));
 y+=34;if(RTCG){y=wrapTxt(g,RTCG.status,cx,y+8,gw-40,RTCG.status[0]=='✗'?'#f88':'#ff8',8);
  if(RTCG.code){wBtn(g,cx-110,y+2,220,TL('2) Copy my reply code','2) Copiar meu código de resposta'),()=>{copyText(RTCG.code);RTCG.status=TL('Reply copied! Send it to the host and wait.','Resposta copiada! Envie ao anfitrião e aguarde.')});
   y=wrapTxt(g,TL('The host pastes your reply; when the link opens you join automatically.','O anfitrião cola a sua resposta; quando a ligação abrir, você entra sozinho.'),cx,y+34,gw-40,'#aaa',7,9)}}
 mtx(g,TL('Player name: ','Seu nome: ')+PNAME,cx,gh-44,'#888','center',8);wBtn(g,cx-100,gh-28,200,TL('Back','Voltar'),()=>{if(RTCG&&RTCG.pc)try{RTCG.pc.close()}catch(e){}RTCG=null;menuBack()})};
{const _mp=SCR.mp;SCR.mp=(g,gw,gh,now)=>{_mp(g,gw,gh,now);wBtn(g,gw-124,6,118,TL('Join by code','Entrar por código'),()=>go('joinrtc'),{h:16});
  mtx(g,TL('Play with friends, no server: a host uses Pause > Open to LAN, you use "Join by code".','Jogar com amigos sem servidor: um deles usa Pausa > Abrir para LAN e você usa "Entrar por código".'),gw/2,gh-40,'#9c9','center',7)}}
{const _sel=SCR.select;SCR.select=(g,gw,gh,now)=>{_sel(g,gw,gh,now);wBtn(g,gw-106,6,100,TL('Import world...','Importar mundo...'),importWorldFile,{h:16});if(!LSOK)mtx(g,TL('Storage blocked in this tab: worlds are lost when you close it. Use Export world.','Armazenamento bloqueado nesta aba: mundos se perdem ao fechar. Use Exportar mundo.'),gw/2,gh-38,'#f88','center',7)}}
{const _tt=SCR.title;SCR.title=(g,gw,gh,now)=>{_tt(g,gw,gh,now);if(!LSOK)mtx(g,TL('Warning: this tab blocks storage (about:blank). Worlds will NOT persist. Open minecraft.html instead.','Aviso: esta aba bloqueia o armazenamento (about:blank). Os mundos NÃO serão salvos. Abra o minecraft.html.'),gw/2,gh-14,'#f88','center',7)}}
/* ---- exportar / importar mundo em arquivo ---- */
function exportWorld(){if(!WORLD||WORLD.mp){msg('§c'+TL('Open a single-player world first.','Abra primeiro um mundo (um jogador).'));return}saveWorld(true);
 const data=lsh.getItem('mcjs_ws_'+WORLD.id);if(!data){msg('§c'+TL('Nothing to export yet.','Nada para exportar ainda.'));return}
 const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify({mcjs:1,meta:WORLD,data})],{type:'application/json'}));a.download=String(WORLD.name||'mundo').replace(/[^\w\-]+/g,'_')+'.mcjs.json';document.body.appendChild(a);a.click();setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove()},800);msg('§a'+TL('World exported to a file.','Mundo exportado para um arquivo.'))}
function importWorldFile(){document.exitPointerLock&&document.exitPointerLock();pickFiles('.json,application/json',false,false,async fs=>{try{const o=JSON.parse(await fs[0].text());if(!o.mcjs||!o.meta||!o.data)throw 0;const w=o.meta;w.id='w'+Date.now().toString(36);lsh.setItem('mcjs_ws_'+w.id,o.data);const ws=loadWorlds();ws.push(w);saveWorlds(ws);msg('§a'+TL('World imported: ','Mundo importado: ')+w.name)}catch(e){msg('§c'+TL('Invalid world file.','Arquivo de mundo inválido.'))}})}

function drawTabList(g){if(!keys.Tab||!NET.open||!started||screen!='none')return;const names=[PNAME+(LANH.on?' (host)':''),...Object.values(NET.players).map(p=>p.name)];
 const w=170,h=24+names.length*13,x=W/2-w/2,y=34;g.fillStyle='rgba(0,0,0,.6)';g.fillRect(x,y,w,h);txt(TL('Players online','Jogadores online')+' ('+names.length+')',W/2,y+13,11,'#ff8','center');names.forEach((n,i)=>txt(n,W/2,y+27+i*13,11,'#fff','center'))}
{const _dn=drawNametags;drawNametags=function(g){_dn(g);drawTabList(g)}}

raf=requestAnimationFrame(frame);
console.log('%cMineJS iniciado. Clique na tela para jogar. Pare com __mcStop()','color:#7d7;font-size:14px');
})();

</script>
</body></html>
