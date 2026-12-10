# Amr
Hi 👋 you can play with other 
<!DOCTYPE html>
<html lang="en" dir="ltr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Shadow Game</title>
<style>
:root{--bg:#f6f3ff;--card:#fff;--tx:#1e1b3a;--mu:#6b6890;--pr:#6c3ce9;--ok:#1f9d55;--no:#d93636;--gold:#e6a700;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d0b1a;--card:#181532;--tx:#f1efff;--mu:#a9a5d6;--pr:#8f6bff;--gold:#ffc83d;color-scheme:dark}}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;font-family:system-ui,"Segoe UI",Tahoma,sans-serif;background:var(--bg);color:var(--tx);max-width:560px;margin:auto;padding:14px}
.card{background:var(--card);border-radius:16px;padding:16px;margin:10px 0;box-shadow:0 2px 8px #0002}
button,input{font:inherit}
button{background:var(--pr);color:#fff;border:0;border-radius:12px;padding:10px 14px;cursor:pointer;margin:3px}
button.alt{background:transparent;color:var(--pr);border:2px solid var(--pr)}
button:disabled{opacity:.5}
input{width:100%;padding:11px;margin:6px 0;border-radius:10px;border:2px solid var(--mu);background:var(--bg);color:var(--tx)}
.top{display:flex;justify-content:space-between;align-items:center}
.coin{background:var(--card);padding:6px 12px;border-radius:20px;color:var(--gold);font-weight:700}
.tabs{display:flex;gap:4px}.tabs button{flex:1;padding:9px 4px}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}
.opt{display:block;width:100%;text-align:start;background:var(--bg);color:var(--tx);border:2px solid var(--mu)}
.opt.ok{border-color:var(--ok);background:#1f9d5533}.opt.no{border-color:var(--no);background:#d9363633}
.mc{height:64px;font-size:28px;background:var(--pr);border-radius:12px;display:flex;align-items:center;justify-content:center;cursor:pointer;color:#fff}
.mc.f{background:var(--card);border:2px solid var(--pr)}.mc.d{background:#1f9d5555;border:2px solid var(--ok)}
.av{font-size:64px;text-align:center}.err{color:var(--no)}.rtl{direction:rtl;text-align:right}.mu{color:var(--mu)}
.row{display:flex;justify-content:space-between;align-items:center;gap:8px}
.lA,.rA,.lL,.rL,.fl{transform-box:fill-box;transform-origin:50% 0}.fl{transform-origin:50% 100%;animation:fk .3s infinite alternate}
@keyframes fk{from{transform:scaleY(1)}to{transform:scaleY(1.18)}}
@keyframes swA{0%,100%{transform:rotate(25deg)}50%{transform:rotate(-25deg)}}@keyframes swB{0%,100%{transform:rotate(-25deg)}50%{transform:rotate(25deg)}}
@keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-1.5px)}}@keyframes hop{0%,100%{transform:translateY(0)}40%{transform:translateY(-10px)}}
@keyframes wv{0%,100%{transform:rotate(-140deg)}50%{transform:rotate(-95deg)}}@keyframes upR{0%,100%{transform:rotate(-150deg)}50%{transform:rotate(-30deg)}}@keyframes upL{0%,100%{transform:rotate(150deg)}50%{transform:rotate(30deg)}}
@keyframes dn{0%,100%{transform:rotate(-8deg) translateY(0)}50%{transform:rotate(8deg) translateY(-3px)}}@keyframes spn{0%,100%{transform:scaleX(1)}50%{transform:scaleX(-1)}}
.an-idle .bd,.an-wave .bd{animation:bob 2s infinite ease-in-out}
.an-walk .lA,.an-walk .rL{animation:swA .8s infinite ease-in-out}.an-walk .rA,.an-walk .lL{animation:swB .8s infinite ease-in-out}
.an-wave .rA{animation:wv .6s infinite ease-in-out}
.an-dance .bd{transform-box:fill-box;transform-origin:50% 100%;animation:dn .5s infinite ease-in-out}.an-dance .rA{animation:upR .5s infinite}.an-dance .lA{animation:upL .5s infinite}
.an-jump .bd{animation:hop .7s infinite}.an-spin .bd{transform-box:fill-box;transform-origin:50% 50%;animation:spn 1.2s infinite}
.hd{display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap}.hd .who{display:flex;align-items:center;gap:8px;font-weight:700}
.nav{display:flex;gap:6px;overflow-x:auto;position:sticky;top:0;z-index:5;background:var(--bg);padding:8px 0;margin:6px 0;scrollbar-width:none}.nav::-webkit-scrollbar{display:none}
.ni{flex:0 0 auto;min-width:66px;display:flex;flex-direction:column;align-items:center;gap:2px;padding:7px 8px;border-radius:14px;background:var(--card);color:var(--tx);font-size:11px;margin:0;box-shadow:0 1px 4px #0002}.ni b{font-size:20px;line-height:1}.ni.on{background:var(--pr);color:#fff}
body{background-image:radial-gradient(circle at 50% -10%,#8f6bff22,transparent 55%);background-attachment:fixed}
.card{border:1px solid #8f6bff26}
.hero{text-align:center;padding:22px 8px 8px}.hero h1{margin:6px 0 4px;font-size:36px;letter-spacing:1px;background:linear-gradient(90deg,var(--pr),var(--gold));-webkit-background-clip:text;background-clip:text;color:transparent}
details.card summary{cursor:pointer;font-weight:700}
#app{position:relative;z-index:1}#ghosts{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:0;display:none}#ghosts span{position:absolute;bottom:-60px;opacity:.2;animation:gup linear infinite}@keyframes gup{from{transform:translateY(0) rotate(-8deg)}to{transform:translateY(-125vh) rotate(8deg)}}
</style></head><body>
<div id="app"></div>
<script>
const SUBJ={sci:"🔬 Science",eng:"🔤 English",math:"➗ Math",ar:"📖 Arabic (عربي)",soc:"🌍 Social Studies (دراسات)",life:"🧭 Life Skills",rel:"📿 Religion (الدين)"};
const SHOP=[
{id:"t1",t:"tone",n:"Light Skin",e:"\u{1F3FB}",p:50},{id:"t2",t:"tone",n:"Light Wheat",e:"\u{1F3FC}",p:50},{id:"t3",t:"tone",n:"Wheat Skin",e:"\u{1F3FD}",p:50},{id:"t4",t:"tone",n:"Bronze Skin",e:"\u{1F3FE}",p:50},{id:"t5",t:"tone",n:"Dark Skin",e:"\u{1F3FF}",p:50},
{id:"skin",t:"fx",n:"Zombie Skin",e:"🧟",p:50},{id:"robot",t:"fx",n:"Robot Skin",e:"🤖",p:300},{id:"alien",t:"fx",n:"Alien Skin",e:"👽",p:500},{id:"ghost",t:"fx",n:"Ghost Skin",e:"👻",p:800},
{id:"leg",t:"fx",n:"Severed Leg",e:"🦵",p:12000},{id:"head",t:"fx",n:"Severed Head",e:"💀",p:17000},
{id:"h1",t:"hair",n:"Curly Hair",e:"\u{1F9B1}",p:40},{id:"h2",t:"hair",n:"Red Hair",e:"\u{1F9B0}",p:40},{id:"h3",t:"hair",n:"White Hair",e:"\u{1F9B3}",p:60},{id:"h4",t:"hair",n:"Bald",e:"\u{1F9B2}",p:20},{id:"h5",t:"hair",n:"Blond Hair",e:"b",p:40},
{id:"calc",t:"power",n:"Calculator (100 👻 per answer)",e:"🧮",p:5000},{id:"x4",t:"power",n:"4x Multiplier (rewards ×4)",e:"✖️4",p:10000},{id:"subway",t:"power",n:"Subway Runner game",e:"🚇",p:1000},
{id:"b1",t:"blk",n:"Blocky Builder",p:100,c:["#f5cd30","#2f7bd8","#4aa84a",""]},
{id:"b7",t:"blk",n:"Blocky Zombie",p:500,c:["#7bbf6a","#4e6b8a","#3b3b4f","🧠"]},
{id:"b2",t:"blk",n:"Blocky Ninja",p:300,c:["#e9c39b","#1c1c1c","#1c1c1c","🥷"]},
{id:"b3",t:"blk",n:"Blocky Pirate",p:400,c:["#e0ac69","#b22222","#3a2a1a","🏴‍☠️"]},
{id:"b4",t:"blk",n:"Blocky Knight",p:600,c:["#f0d0b0","#9aa5b1","#6c7683","🛡️"]},
{id:"b6",t:"blk",n:"Blocky Princess",p:600,c:["#f6d3c0","#e75fb0","#f7a8d6","👑"]},
{id:"b8",t:"blk",n:"Blocky Robot",p:700,c:["#b8c2cc","#5b6b7a","#3c4753","⚙️"]},
{id:"b5",t:"blk",n:"Blocky Astronaut",p:800,c:["#f2d2b6","#f2f2f2","#c9c9e0","⭐"]},
{id:"b9",t:"blk",n:"Blocky Gold",p:3000,c:["#ffd24a","#e6a700","#c98f00","✨"]},
{id:"b10",t:"blk",n:"Blocky Rainbow",p:5000,c:["#f5cd30","url(#rg)","#4a3bd8","🌈"]},
{id:"bh1",t:"bh",n:"Brown Short Hair",p:100,k:"short",c:"#5a3825"},{id:"bh2",t:"bh",n:"Black Spiky Hair",p:150,k:"spiky",c:"#1a1a1a"},{id:"bh3",t:"bh",n:"Blond Long Hair",p:200,k:"long",c:"#e8c547"},{id:"bh4",t:"bh",n:"Pink Ponytail",p:300,k:"pony",c:"#ff7eb6"},{id:"bh5",t:"bh",n:"Blue Mohawk",p:400,k:"mohawk",c:"#2f7bd8"},{id:"bh6",t:"bh",n:"Red Afro",p:500,k:"afro",c:"#c0392b"},{id:"bh7",t:"bh",n:"Purple Bun",p:600,k:"bun",c:"#8e44ad"},{id:"bh8",t:"bh",n:"Rainbow Spiky Hair",p:5000,k:"spiky",c:"url(#rg)"},{id:"bh9",t:"bh",n:"Golden Long Hair",p:25000,k:"long",c:"#ffd24a"},{id:"bh10",t:"bh",n:"Legendary Flame Hair 🔥",p:500000,k:"flame",c:"#ff6a00"},
{id:"bs1",t:"bs",n:"Plain Red Tee",p:50,c:["#d93636",""]},{id:"bs2",t:"bs",n:"Smiley Tee",p:100,c:["#2f7bd8","😊"]},{id:"bs3",t:"bs",n:"Heart Tee",p:150,c:["#ff9ec7","❤️"]},{id:"bs4",t:"bs",n:"Star Tee",p:200,c:["#222","⭐"]},{id:"bs5",t:"bs",n:"Lightning Tee",p:300,c:["#f5cd30","⚡"]},{id:"bs6",t:"bs",n:"Skull Tee",p:400,c:["#333","💀"]},{id:"bs7",t:"bs",n:"Soccer Tee",p:500,c:["#fff","⚽"]},{id:"bs8",t:"bs",n:"Rocket Tee",p:800,c:["#1c2a6b","🚀"]},{id:"bs10",t:"bs",n:"Rainbow Tee",p:3000,c:["url(#rg)","🌈"]},{id:"bs9",t:"bs",n:"Royal Tee",p:5000,c:["#6c3ce9","👑"]},
{id:"bp1",t:"bp",n:"Blue Jeans",p:50,c:"#3b5ba5"},{id:"bp2",t:"bp",n:"Black Pants",p:80,c:"#222"},{id:"bp3",t:"bp",n:"Red Pants",p:100,c:"#c0392b"},{id:"bp4",t:"bp",n:"Khaki Pants",p:120,c:"#c9b37e"},{id:"bp6",t:"bp",n:"Pink Pants",p:150,c:"#f48fb1"},{id:"bp5",t:"bp",n:"Camo Pants",p:200,c:"#4b6b3a"},{id:"bp7",t:"bp",n:"Neon Green Pants",p:300,c:"#39ff14"},{id:"bp8",t:"bp",n:"Rainbow Pants",p:3000,c:"url(#rg)"},{id:"bp9",t:"bp",n:"Gold Pants",p:4000,c:"#e6a700"},
{id:"an1",t:"an",n:"Walk Animation",p:200,k:"walk"},{id:"an2",t:"an",n:"Wave Animation",p:300,k:"wave"},{id:"an3",t:"an",n:"Jump Animation",p:500,k:"jump"},{id:"an4",t:"an",n:"Spin Animation",p:800,k:"spin"},{id:"an5",t:"an",n:"Dance Animation",p:1000,k:"dance"},
{id:"bs11",t:"bs",n:"Classic T-Shirt",p:150,c:["#ffffff","CLASSIC"]},{id:"bp10",t:"bp",n:"Classic Pants",p:150,c:"#2b4f9e",l:"CLASSIC"}
,{id:"b11",t:"blk",n:"Blocky Chef",p:700,c:["#f0d0b0","#ffffff","#333333","🍳"]},{id:"b12",t:"blk",n:"Blocky Doctor",p:900,c:["#f0d0b0","#e8f4ff","#3b7ddd","🩺"]},{id:"b13",t:"blk",n:"Blocky Cowboy",p:1000,c:["#e0ac69","#8b5a2b","#3b5ba5","🤠"]},{id:"b14",t:"blk",n:"Blocky Wizard",p:1200,c:["#f2d2b6","#4b2a8a","#2b1b5a","🔮"]},{id:"b15",t:"blk",n:"Blocky Vampire",p:1500,c:["#e8e0e0","#5a0f1f","#1a1a1a","🦇"]},{id:"b16",t:"blk",n:"Shadow King Skin",p:50000,c:["#2a2438","#111111","#111111","👑"]},
{id:"bh11",t:"bh",n:"Shadow Long Hair",p:8000,k:"long",c:"#3b1d6e"},
{id:"bs12",t:"bs",n:"Fire Tee",p:600,c:["#d93636","🔥"]},{id:"bs13",t:"bs",n:"Shadow Tee",p:1000,c:["#111111","🌑"]},{id:"bs14",t:"bs",n:"King Tee",p:6000,c:["#2a2438","👑"]},
{id:"bp11",t:"bp",n:"Purple Pants",p:400,c:"#6c3ce9"},{id:"bp12",t:"bp",n:"Shadow Pants",p:1200,c:"#15101f"},
{id:"ac1",t:"ac",n:"Cap",p:150,e:"🧢",pos:"top"},{id:"ac2",t:"ac",n:"Sunglasses",p:200,e:"🕶️",pos:"face"},{id:"ac3",t:"ac",n:"Top Hat",p:300,e:"🎩",pos:"top"},{id:"ac4",t:"ac",n:"Goggles",p:350,e:"🥽",pos:"face"},{id:"ac5",t:"ac",n:"Headphones",p:400,e:"🎧",pos:"top"},{id:"ac6",t:"ac",n:"Graduation Cap",p:500,e:"🎓",pos:"top"},{id:"ac7",t:"ac",n:"Shadow Halo",p:800,e:"🌑",pos:"top"},{id:"ac8",t:"ac",n:"Crown",p:1500,e:"👑",pos:"top"},{id:"ac9",t:"ac",n:"Bat Wings",p:2500,e:"🦇",pos:"back"},{id:"ac10",t:"ac",n:"Trident Crown",p:4000,e:"🔱",pos:"top"},{id:"ac11",t:"ac",n:"Dragon Wings",p:6000,e:"🐉",pos:"back"},{id:"ac12",t:"ac",n:"Shadow Flame Crown",p:80000,e:"🔥",pos:"top"},
{id:"x2",t:"power",n:"2x ShadowKing (rewards x2)",e:"✖️2",p:3000},{id:"time",t:"power",n:"Time Boost (+10 sec per question)",e:"⏳",p:2000},{id:"shield",t:"power",n:"Shield (no -50 penalty)",e:"🛡️",p:3000},{id:"studio",t:"power",n:"Shadow Studio (create your own games)",e:"🎬",p:800}];
const HC=[['Black','#1a1a1a'],['Brown','#5a3825'],['Dark Brown','#3b2416'],['Chestnut','#7b4a2d'],['Auburn','#8d3b1e'],['Ginger','#c8561f'],['Blond','#e8c547'],['Platinum','#efe7c8'],['White','#f5f5f5'],['Silver','#b9bcc4'],['Gray','#7a7f8a'],['Red','#c0392b'],['Pink','#ff7eb6'],['Hot Pink','#ff3d9a'],['Purple','#8e44ad'],['Violet','#5b2c8f'],['Blue','#2f7bd8'],['Navy','#1e2f6b'],['Teal','#1aa6a0'],['Green','#2ecc71']];
const HS=[['short','Short',100],['spiky','Spiky',150],['long','Long',200],['pony','Ponytail',300],['mohawk','Mohawk',400],['afro','Afro',500],['bun','Bun',600],['bob','Bob',250],['twin','Twin Tails',350],['mop','Mop',200]];
HS.forEach(([k,n,p])=>HC.forEach(([cn,c],i)=>SHOP.push({id:`gh_${k}_${i}`,t:'bh',n:`${cn} ${n} Hair`,p:p+(i>=11?100:0)+i*5,k,c})));
const SC=[['Red','#d93636'],['Blue','#2f7bd8'],['Green','#1f9d55'],['Yellow','#f5cd30'],['Orange','#f28c28'],['Purple','#8e44ad'],['Pink','#ff9ec7'],['Black','#222222'],['White','#ffffff'],['Gray','#8a8f98'],['Navy','#1c2a6b'],['Teal','#1aa6a0'],['Brown','#7b4a2d'],['Lime','#9acd32'],['Maroon','#7a1f2b'],['Sky','#7ec8ff'],['Gold','#e6a700'],['Mint','#7fe0b5'],['Lavender','#b7a7ff'],['Coral','#ff7f6e']];
const SG=[['',''],['⭐','Star'],['❤️','Heart'],['⚡','Bolt'],['🔥','Fire'],['💀','Skull'],['⚽','Soccer'],['🚀','Rocket'],['🎮','Gamer'],['🐱','Cat'],['🐶','Dog'],['🌈','Rainbow'],['🎵','Music'],['🌙','Moon'],['💎','Diamond']];
SG.forEach(([g,gn],j)=>SC.forEach(([cn,c],i)=>SHOP.push({id:`gs_${j}_${i}`,t:'bs',n:`${cn} ${gn?gn+' ':''}Tee`,p:50+j*20+i*2,c:[c,g]})));
['','SHADOW','KING','COOL'].forEach((l,j)=>SC.forEach(([cn,c],i)=>SHOP.push({id:`gp_${j}_${i}`,t:'bp',n:`${cn} ${l?l[0]+l.slice(1).toLowerCase()+' ':''}Pants`,p:60+j*60+i*3,c,...(l?{l}:{})})));
[['🪩','Disco Ball'],['🧸','Teddy Hat'],['🎪','Circus Tent'],['🏰','Castle'],['🗻','Mountain'],['🌋','Volcano'],['🛸','UFO'],['🎡','Ferris Wheel'],['🍕','Pizza Hat'],['🍩','Donut'],['🍉','Melon Hat'],['🍦','Ice Cream'],['🧢','Cap'],['🎩','Top Hat'],['👒','Sun Hat'],['🎓','Grad Cap'],['⛑️','Helmet'],['🪖','Army Helmet'],['🎀','Bow'],['🌸','Flower'],['🌻','Sunflower'],['🍀','Clover'],['🎧','Headphones'],['🌟','Star'],['✨','Sparkles'],['☁️','Cloud'],['🌈','Rainbow'],['🌙','Moon'],['☄️','Comet'],['🔔','Bell'],['🎈','Balloon'],['🪄','Magic Wand'],['🧿','Evil Eye'],['🪐','Planet'],['🍄','Mushroom'],['🎃','Pumpkin'],['🎄','Tree'],['❄️','Snowflake'],['💫','Dizzy'],['🔮','Crystal Ball'],['🥇','Gold Medal'],['🏅','Medal']].forEach(([e,n],i)=>SHOP.push({id:`ga_t${i}`,t:'ac',n,e,pos:'top',p:100+i*60}));
[['🕶️','Sunglasses'],['🥽','Goggles'],['👓','Glasses'],['😷','Mask'],['🤿','Diving Mask'],['🎭','Theater Mask'],['🥸','Disguise'],['👺','Oni Mask'],['🧐','Monocle'],['🤡','Clown Nose'],['🐽','Pig Nose'],['💋','Kiss'],['🏴‍☠️','Pirate Patch'],['⭐','Star Eyes'],['❤️','Heart Eyes'],['🔥','Fire Eyes'],['⚡','Lightning Eyes'],['💎','Gem Eyes']].forEach(([e,n],i)=>SHOP.push({id:`ga_f${i}`,t:'ac',n,e,pos:'face',p:120+i*70}));
[['🦋','Butterfly Wings'],['🪁','Kite'],['🎒','Backpack'],['🛡️','Back Shield'],['⚔️','Swords'],['🏹','Bow and Arrow'],['🎸','Guitar'],['🦅','Eagle'],['🦜','Parrot'],['🐙','Octopus'],['🌀','Portal'],['☂️','Umbrella'],['🪂','Parachute'],['🚀','Jetpack'],['🔥','Flame Aura'],['⚡','Storm Aura'],['❄️','Frost Aura'],['🌑','Shadow Aura']].forEach(([e,n],i)=>SHOP.push({id:`ga_b${i}`,t:'ac',n,e,pos:'back',p:300+i*150}));
const TA=['Swift','Brave','Silent','Mighty','Lucky','Cosmic','Golden','Frozen','Wild','Legendary'],TN=['Ninja','Wizard','Knight','Ghost','Dragon','Hunter','Pilot','Scholar','Racer','King'];
TA.forEach((a,i)=>TN.forEach((n,j)=>SHOP.push({id:`gt_${i}_${j}`,t:'tt',n:`Title: ${a} ${n}`,tt:`${a} ${n}`,p:200+i*80+j*40})));
[['🐶','Puppy'],['🐱','Kitten'],['🐰','Bunny'],['🦊','Fox'],['🐻','Bear'],['🐼','Panda'],['🐨','Koala'],['🐯','Tiger'],['🦁','Lion'],['🐮','Cow'],['🐷','Piglet'],['🐸','Frog'],['🐵','Monkey'],['🐔','Chick'],['🐧','Penguin'],['🐦','Birdie'],['🦆','Duckling'],['🦉','Owl'],['🦇','Bat'],['🐺','Wolf'],['🐗','Boar'],['🐴','Pony'],['🦄','Unicorn'],['🐝','Bee'],['🦋','Butterfly'],['🐌','Snail'],['🐞','Ladybug'],['🐢','Turtle'],['🐍','Snake'],['🦎','Lizard'],['🐙','Octopus'],['🦑','Squid'],['🦀','Crab'],['🐠','Fish'],['🐬','Dolphin'],['🐳','Whale'],['🦈','Shark'],['🐊','Crocodile'],['🦒','Giraffe'],['🐘','Elephant'],['🦛','Hippo'],['🦏','Rhino'],['🐪','Camel'],['🦘','Kangaroo'],['🦥','Sloth'],['🦦','Otter'],['🦔','Hedgehog'],['🐿️','Squirrel'],['🦚','Peacock'],['🦩','Flamingo'],['🦢','Swan'],['🐲','Dragon'],['🦖','T-Rex'],['👻','Little Ghost'],['👽','Alien Buddy'],['🤖','Robot Buddy'],['🐉','Big Dragon'],['🔥','Fire Spirit'],['🌑','Shadow Orb'],['🦅','Eagle']].forEach(([e,n],i)=>SHOP.push({id:`gq_${i}`,t:'pt',n:`Pet: ${n}`,e,p:250+i*40}));
const BT=[['Porcelain','#f6dfd0'],['Light','#f0d0b0'],['Fair','#e8c39e'],['Olive','#d5a074'],['Tan','#c68642'],['Bronze','#a8693a'],['Brown','#8d5524'],['Deep','#6f4a2f'],['Alien Green','#7bd88f'],['Sky Blue','#6ec1ff']];
[['Casual','#2f7bd8','#3b3b4f',''],['Sporty','#d93636','#222222','⚽'],['Student','#ffffff','#2b4f9e','📚'],['Hero','#1f3bd8','#d93636','🦸'],['Ninja','#1c1c1c','#1c1c1c','🥷'],['Royal','#6c3ce9','#2a2438','👑'],['Pirate','#b22222','#3a2a1a','🏴‍☠️'],['Space','#f2f2f2','#c9c9e0','🚀'],['Chef','#ffffff','#333333','🍳'],['Wizard','#4b2a8a','#2b1b5a','🔮']].forEach(([o,s1,p1,a1],j)=>BT.forEach(([tn,tc],i)=>SHOP.push({id:`gb_${j}_${i}`,t:'blk',n:`${tn} ${o} Blocky`,p:400+j*100+i*20,c:[tc,s1,p1,a1]})));
let spg=0,sq2='';
const shopList=()=>SHOP.filter(inCat).filter(x=>!sq2||x.n.toLowerCase().includes(sq2.toLowerCase())).sort((a,b)=>a.p-b.p);
function shopPage(){const L=shopList();spg=Math.min(spg,Math.max(0,Math.ceil(L.length/20)-1));return L.slice(spg*20,spg*20+20)}
function shopPager(){const n=Math.max(1,Math.ceil(shopList().length/20));return `<div class="row"><button class="alt" ${spg<=0?'disabled':''} onclick="spg--;render()">◀ Prev</button><span class="mu">Page ${spg+1}/${n} · ${shopList().length} items</span><button class="alt" ${spg>=n-1?'disabled':''} onclick="spg++;render()">Next ▶</button></div>`}
const ttl=()=>{const t=SHOP.find(x=>x.id==U().tt);return t?` <small class="mu">«${t.tt}»</small>`:''};
const petE=()=>{const p=SHOP.find(x=>x.id==U().pt);return p?`<span style="font-size:.55em;margin-left:4px">${p.e}</span>`:''};
// [subject, band(0:1-3,1:4-6,2:7-8), question, options, correct]
const QB=[
["sci",0,"How many legs does an insect have?",["4","6","8"],1],["sci",0,"Which organ do we smell with?",["Nose","Eye","Ear"],0],
["sci",1,"Which planet is the Red Planet?",["Venus","Mars","Saturn"],1],["sci",1,"Water boils at...?",["50°C","100°C","200°C"],1],
["sci",2,"What is the chemical formula of water?",["CO2","H2O","O2"],1],["sci",2,"Which organ pumps blood?",["Liver","Lung","Heart"],2],
["eng",0,"Apple is a ...?",["fruit","animal","color"],0],["eng",0,"The sun is ...?",["blue","yellow","black"],1],
["eng",1,"Past of go?",["goed","went","gone"],1],["eng",1,"Opposite of big?",["small","tall","long"],0],
["eng",2,"She ___ to school every day.",["go","goes","going"],1],["eng",2,"Plural of child?",["childs","childes","children"],2],
["ar",0,"جمع كلمة كتاب؟",["كتب","كتابات","كاتبون"],0],["ar",0,"عكس كلمة كبير؟",["طويل","صغير","قصير"],1],
["ar",1,"مفرد كلمة رجال؟",["رجل","رجلان","راجل"],0],["ar",1,"الفعل في: كتب الولد الدرس؟",["الولد","الدرس","كتب"],2],
["ar",2,"حكم الفاعل في الإعراب؟",["مرفوع","منصوب","مجرور"],0],["ar",2,"حكم المفعول به؟",["مرفوع","منصوب","مجرور"],1],
["soc",0,"عاصمة مصر؟",["الإسكندرية","القاهرة","أسوان"],1],["soc",0,"أطول نهر في مصر؟",["النيل","الفرات","الأمازون"],0],
["soc",1,"أكبر قارة في العالم؟",["أفريقيا","أوروبا","آسيا"],2],["soc",1,"من بنى الأهرامات؟",["الرومان","المصريون القدماء","اليونان"],1],
["soc",2,"كم عدد قارات العالم؟",["5","7","9"],1],["soc",2,"قناة السويس تربط؟",["المتوسط والأحمر","الأطلسي والهادي","الأحمر والهندي"],0],
["life",0,"When should we wash our hands?",["Before eating","Never","Only after sleeping"],0],["life",0,"Where should we cross the street?",["Anywhere","At the crosswalk","Between cars"],1],
["life",1,"What is the best way to manage your time?",["A schedule","Forgetting tasks","Staying up late"],0],["life",1,"When angry, it is best to...?",["Shout","Breathe deeply","Hit"],1],
["life",2,"Saving means...?",["Spending all your money","Keeping part of your money","Borrowing money"],1],["life",2,"What is the ambulance number in Egypt?",["122","123","126"],1],
["rel",0,"كم عدد الصلوات المفروضة في اليوم؟",["3","5","7"],1],["rel",0,"ماذا نقول قبل الأكل؟",["بسم الله","لا نقول شيئًا","الحمد لله فقط"],0],
["rel",1,"كم عدد أركان الإسلام؟",["4","5","6"],1],["rel",1,"في أي شهر نصوم؟",["شعبان","رمضان","رجب"],1],
["rel",2,"ما أطول سورة في القرآن الكريم؟",["البقرة","الكهف","يس"],0],["rel",2,"ما الغزوة التي سُمّيت يوم الفرقان؟",["بدر","أحد","الخندق"],0]];
const DIFF=[{n:"🟢 Easy",r:3,s:-2},{n:
